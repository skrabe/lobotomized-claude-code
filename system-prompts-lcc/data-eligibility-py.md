<!--
name: 'Data: eligibility.py'
description: Text asset eligibility.py that Claude Code loads by path from its bundle.
ccVersion: 2.1.340
-->
#!/usr/bin/env python3
"""eligibility.py - the steps of the ZDR eligibility check that handle customer names or Anthropic's list.

Run it in your own terminal, from the project's root folder, not in Claude Code. Needs only Python 3.8+.

    eligibility.py get-list [FILE]     download the newest list, or take the file from your account team
    eligibility.py export              run the application's export and keep its result as customers.csv
    eligibility.py match [--by-hand]   match customers.csv against the list and write review.csv
                                       (--by-hand: leave every decision to you, for another matching tool)
    eligibility.py record              open review.csv while you review it, then turn your decisions into results.csv after you type yes
    eligibility.py load [--write]      after you type yes, try results.csv on the application's loader (--write: for real)
    eligibility.py mark [COUNT]        after you type yes, mark the customers you found on the list (or only COUNT of them)
    eligibility.py unmark              after you type moved and yes, remove the marks of customers no longer eligible
    eligibility.py done WHAT           after you type yes, note that you finished terms, workspaces, access or profiles

Its files are in ~/zdr-eligibility-private/. On macOS and Linux, between runs it removes read permission from those
with names (chmod 600 opens one). It also writes the project's
zdr-eligibility/status.txt, which has counts and the next step.
It uses ANTHROPIC_API_KEY (with ANTHROPIC_WORKSPACE_ID) if set, otherwise your ant sign-in, and ANTHROPIC_BASE_URL if set.
It doesn't pass ANTHROPIC_ or CLAUDE_ keys, tokens and headers to the application's commands.

It reads the project's zdr-eligibility/api.json and the commands in zdr-eligibility/plan.json.

names.csv is optional: your own file, where the application lacks these values. Its rows replace the export's:
    customer_id, legal_name, domain (the company's primary domain), confirmed (yes only if the row is one legal
    entity and both values come from your agreement or your own verification; otherwise no)
"""
import sys

if not (sys.flags.isolated or getattr(sys.flags, "safe_path", False)):
    del sys.path[0]  # a file beside this script must not replace a standard module
import collections, csv, datetime, hashlib, http.client, io, json, os, re, secrets, signal, subprocess, time, traceback, unicodedata
import urllib.error, urllib.request
from urllib.parse import urlsplit

API = "https://api.anthropic.com"
DOCS = "https://platform.claude.com/docs/en/manage-claude/user-profiles"
PROJECT = "zdr-eligibility"
PRIVATE = os.path.join(os.path.expanduser("~"), "zdr-eligibility-private")
CUSTOMERS = ["customer_id", "profile_id", "legal_name", "domain", "confirmed"]
RESULTS = ["customer_id", "eligible", "basis", "reference", "decided_on"]
REVIEW = ["row", "decision", "criteria", "why", "customer_id", "legal_name", "domain", "name_on_list", "domain_on_list"]
PERSONAL = set("gmail.com googlemail.com outlook.com hotmail.com live.com msn.com yahoo.com ymail.com icloud.com me.com mac.com "
               "aol.com proton.me protonmail.com pm.me gmx.com gmx.de gmx.net web.de mail.com mail.ru yandex.ru yandex.com "
               "zoho.com fastmail.com hey.com qq.com 163.com 126.com naver.com".split())
FORMS = r"(?: (?:inc|incorporated|llc|llp|lp|ltd|limited|corp|corporation|co|company|plc|gmbh|ag|sa|sas|bv|nv|ab|oy|pty|pte|kk))+$"
BOTH, OTHER_NAME, NAME_ONLY, NONE = "domain and name match", "domain matches but name differs", "only the name matches", "no match"
OWN_TOOL, DROPPED, GONE = "your own match", "no longer on the list", "no longer in your export"
STRAIGHT = {0x2018: "'", 0x2019: "'", 0x201c: '"', 0x201d: '"', 0x2013: "-", 0x2014: "-"}
FINISHED = "checklist step 8, on a new list version or for new customers"
SAID = {"terms": "you accepted the terms for your customers' traffic", "workspaces": "you set up the workspaces as the docs or your account team say",
        "profiles": "your engineer cleared the calls with no profile ID", "access": "your account team gave the go-ahead to offer ZDR"}
HELP = {400: "the version isn't published, your organization has no access to the list, or it's a test organization",
        401: "the credential was refused or lacks the developer scope, so sign in again with the right workspace or check the key",
        403: "your organization doesn't have access to this yet, or the credential lacks the developer role, so ask your account team",
        404: "Anthropic found no such version or profile, so run it again, then ask your account team",
        429: "too many requests, so wait a minute and run it again", 503: "Anthropic was unavailable, so run it again"}
WAIT = time.sleep


def private(name):
    return os.path.join(PRIVATE, name)


def write(path, data):
    """Replaces the file in one step, readable by its owner only."""
    if os.path.lexists(path + ".new"):
        os.remove(path + ".new")
    with open(os.open(path + ".new", os.O_WRONLY | os.O_CREAT | os.O_EXCL | getattr(os, "O_BINARY", 0), 0o600), "wb") as f:
        f.write(data)
    os.replace(path + ".new", path)


def save(state):
    write(private("state.json"), json.dumps(state).encode())


def read_csv(name, columns=None):
    """Returns the header and rows, however a spreadsheet or shell saved the file."""
    try:
        with open(private(name), "rb") as f:
            raw = f.read()
    except FileNotFoundError:
        sys.exit("%s is missing." % private(name))
    try:
        text = raw.decode("utf-16" if raw[:2] in (b"\xff\xfe", b"\xfe\xff") else "utf-8-sig")
    except UnicodeDecodeError:
        sys.exit("%s isn't UTF-8. Save it as CSV UTF-8." % name)
    first = text.split("\n", 1)[0]
    lines = list(filter(any, ([cell.strip() for cell in line] for line in csv.reader(
        io.StringIO(text, newline=""), delimiter=max(",;\t", key=first.count)))))
    header = lines[0] if lines else []
    if not header or set(columns or []) - set(header):
        sys.exit("The first line of %s must name its columns%s." % (name, ": " + ",".join(columns) if columns else ""))
    return header, [collections.defaultdict(str, zip(header, line)) for line in lines[1:]]


def csv_bytes(columns, rows, spreadsheet=False):
    out = io.StringIO(newline="")
    writer = csv.writer(out, lineterminator="\n")
    for row in [dict(zip(columns, columns))] + rows:  # a spreadsheet runs a cell that starts with = + - or @
        writer.writerow([re.sub(r"^(?=[=+@-])", "'", row[c]) if spreadsheet else row[c] for c in columns])
    return out.getvalue().encode("utf-8-sig" if spreadsheet else "utf-8")


def exact(name):
    return " ".join(re.sub(r"[\W_]+", " ", unicodedata.normalize("NFKC", name).casefold().replace(".", "")).split())


def domains(text):
    found = set()
    for one in re.split(r"[\s,;|]+", text.lower()):
        one = re.sub(r"^www\.", "", re.split(r"[/:?#]", re.sub(r"^\w+://", "", one).rsplit("@", 1)[-1])[0]).strip(".")
        try:
            one = one.encode("idna").decode()
        except UnicodeError:
            continue
        if "." in one and one not in PERSONAL:
            found.add(one)
    return found


def an_id(value):
    return isinstance(value, str) and re.fullmatch(r"[\w-]{1,80}", value, re.A) is not None


def ask(text, word):
    if input("%s\nType %s to go on: " % (text, word)).strip().lower() != word:
        sys.exit("Stopped. Nothing was changed.")


class NoRedirect(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, *args):
        return None


class Api:
    def __init__(self, state):
        try:
            with open(os.path.join(PROJECT, "api.json"), encoding="utf-8-sig") as f:
                values = json.load(f)
            if not (values["policy"] and values["beta"]):  # the docs have no sample requests
                values["policy"] = input("Policy name of the list, from your account team: ").strip()
                values["beta"] = input("Beta header for the list, from your account team: ").strip()
                if not (an_id(values["policy"]) and an_id(values["beta"])):
                    sys.exit("Those aren't a policy name and a beta header. Ask your account team for them. With a list file "
                             "from them, run get-list FILE.")
                write(os.path.join(PROJECT, "api.json"), json.dumps(values, indent=1).encode())
                print("Saved in zdr-eligibility/api.json. Commit and deploy it, so that the watch can read it.")
            self.policy, self.beta, self.version = values["policy"], values["beta"], values["version"]
        except (OSError, ValueError, KeyError, TypeError, AttributeError):
            self.policy = self.beta = self.version = None
        if not all(map(an_id, (self.policy, self.beta, self.version))):
            sys.exit("zdr-eligibility/api.json needs policy, beta and version from the docs page. Ask Claude to write it.")
        if state["marks"] and state["policy"] != self.policy:
            sys.exit("Your marks were made under policy %s, but api.json has %s. Ask your account team." % (state["policy"], self.policy))
        state["policy"] = self.policy
        self.base = re.sub(r"(/v1)?/*$", "", os.environ.get("ANTHROPIC_BASE_URL") or API)
        url, self.key, self.token, self.fetched = urlsplit(self.base), os.environ.get("ANTHROPIC_API_KEY", "").strip(), "", 0
        self.sign_in, local = [], url.hostname in ("localhost", "127.0.0.1", "::1")
        if url.username or url.query or not (url.scheme == "https" or (url.scheme == "http" and local)):
            sys.exit("ANTHROPIC_BASE_URL must be a plain https address.")
        self.shown = "%s, policy %s, with %s" % (self.base, self.policy, "the key in ANTHROPIC_API_KEY" if self.key else "your ant sign-in")
        self.opener = urllib.request.build_opener(NoRedirect, *([urllib.request.ProxyHandler({})] if local else []))
        if self.base != API:
            ask("ANTHROPIC_BASE_URL sends your credential to %s, not %s." % (self.base, API), "yes")

    def credential(self):
        if self.key:
            workspace = os.environ.get("ANTHROPIC_WORKSPACE_ID", "").strip()  # a key for the whole organization needs one
            return dict({"x-api-key": self.key}, **({"anthropic-workspace-id": workspace} if workspace else {}))
        if time.time() - self.fetched > 240:  # a long run outlasts one token
            try:
                ant = [os.path.join(d, n) for d in os.get_exec_path() for n in ("ant", "ant.exe")  # never the current folder's
                       if os.path.isabs(d) and os.path.isfile(os.path.join(d, n))]
                self.token = subprocess.run([ant[0], "auth", "print-credentials", "--access-token"], check=True,
                                            stdout=subprocess.PIPE, text=True).stdout.strip()
            except (IndexError, OSError, subprocess.CalledProcessError):
                sys.exit("No credential: run ant auth login, or set ANTHROPIC_API_KEY to a key with the developer role.")
            self.fetched = time.time()
        return {"authorization": "Bearer " + self.token}

    def call(self, path, body=None, most=1 << 22):
        """Returns the status (0 if unknown) and the reply's bytes. The reply can hold a name, so it is never printed."""
        status, reply = 0, b""
        if not re.fullmatch(r"/[\w-]+|/eligibility_lists(/[\w-]+/content|\?policy=[\w-]+&limit=1)", path, re.A):
            sys.exit("Stopped, because an ID in state.json is damaged.")
        for attempt in range(3):
            self.tries = attempt + 1
            headers = dict(self.credential(), **{"anthropic-version": self.version, "anthropic-beta": ",".join([self.beta] + self.sign_in)})
            data = None if body is None else json.dumps(body).encode()
            headers.update({"content-type": "application/json"} if data else {})
            wait = 2 << attempt
            try:
                with self.opener.open(urllib.request.Request(self.base + "/v1/user_profiles" + path, data, headers), timeout=120) as r:
                    return r.status, r.read(most)
            except urllib.error.HTTPError as e:
                status, after = e.code, e.headers.get("retry-after", "")
                if status == 401 and not self.key and not self.sign_in:  # some routes want this beta with a sign-in token
                    self.sign_in = ["oauth-2025-04-20"]
                    return self.call(path, body, most)
                if status != 429 and status < 500:
                    break
                wait = min(int(after), 300) if after.isdigit() else 60 if status == 429 else wait
            except (OSError, http.client.HTTPException):
                status = 0
            if attempt < 2:
                WAIT(wait)
        return status, reply

    def json(self, path, **options):
        status, reply = self.call(path, **options)
        try:
            body = json.loads(reply)
        except ValueError:
            body = None
        return (status, body) if isinstance(body, dict) else (0 if status == 200 else status, {})

    def newest(self):
        status, body = self.json("/eligibility_lists?policy=%s&limit=1" % self.policy)
        if status == 404:
            sys.exit("Your organization doesn't have access to the list yet (404). Ask your account team for access, or for the list as a file.")
        if status == 200 and not body.get("data"):
            sys.exit("No list is published for your organization. Ask your account team.")
        if status != 200 or not an_id(body["data"][0].get("id")):
            sys.exit("Couldn't find the newest version: " + problem(status))
        return body["data"][0]


def quote(heading, name="eligib"):
    """One section of a page that the docs link to, as it reads now, without code samples. None if it can't be read."""
    fetch = lambda url: urllib.request.build_opener(NoRedirect).open(url + ".md", timeout=30).read(1 << 20).decode("utf-8", "replace")
    try:
        url = re.search(re.escape(DOCS) + r"/[\w-]*%s[\w-]*" % name, fetch(DOCS), re.A)[0]
        page = fetch(url)
    except (OSError, http.client.HTTPException, TypeError):
        return None
    page = re.sub(r"(?ms)^ *```.*?^ *```[^\n]*$|^ *</?[A-Za-z][^\n]*>[ \t]*$", "", page)
    found = re.search(r"(?ims)^#+ [^\n]*%s[^\n]*\n(.+?)(?=^#|\Z)" % heading, page)
    text = re.sub(r"[^\n\x20-\x7e]", "?", re.sub(r"\n\s*\n", "\n\n", found[1].strip().translate(STRAIGHT))) if found else ""
    return text and "From %s:\n\n%s\n" % (url, text if len(text) <= 3000 else text[:3000] + " ... (the rest is on the page)")


def problem(status):
    return "%s (%s)" % (HELP.get(status, "no usable reply, so run it again"), status or "no HTTP status")


def many(number, noun="customer"):
    return "%d %s%s" % (number, noun, "" if number == 1 else "s")


def get_list(state, args):
    if args:
        try:
            with open(args[0], "rb") as f:
                data = f.read()
        except OSError:
            sys.exit("Can't read that file. Check the path.")
        label = input("Version of this file, as your account team named it (or the date you got it): ").strip()
        held = {"version": "%s (file, SHA-256 %s)" % (label, hashlib.sha256(data).hexdigest()[:12]), "api": False}
    else:
        api = Api(state)
        print("Asking " + api.shown)
        newest = api.newest()
        held, state["newest"] = {"version": newest["id"], "api": True}, newest["id"]
        if held == state.get("list") and os.path.exists(private("list.csv")):
            return print("You already have the newest version, %s." % newest["id"])
        for attempt in range(2):
            status, data = api.call("/eligibility_lists/%s/content" % newest["id"], most=newest["file"]["size_bytes"] + 1)
            if status != 200:
                sys.exit("Couldn't download the list: " + problem(status))
            if len(data) == newest["file"]["size_bytes"] and hashlib.sha256(data).hexdigest() == newest["file"]["sha256"]:
                break
        else:
            sys.exit("The download's size or SHA-256 hash was wrong twice, so it wasn't kept. Run it again.")
    write(private("list.csv"), data)
    state.update({"list": held, "match": None})
    print("Saved version %s. Handle it, and the files made from it, as your terms say." % held["version"])


def run(state, name, given):
    """Runs one of the application's commands, after a typed yes. Returns its output."""
    try:
        with open(os.path.join(PROJECT, "plan.json"), encoding="utf-8-sig") as f:
            line = json.load(f)["commands"][name].replace("{env}", "")
    except (OSError, ValueError, KeyError, TypeError, AttributeError):
        sys.exit("zdr-eligibility/plan.json has no %s command. Ask Claude to write it." % name)
    ask("This runs %s%s" % (ascii(line), " and changes the application's record." * (name == "load_write")), "yes")
    lock(0)
    env = {k: v for k, v in os.environ.items() if k != "ANTHROPIC_WORKSPACE_ID" and not re.fullmatch(r"(ANTHROPIC|CLAUDE)_\w*(KEY|TOKEN|HEADERS)", k)}
    done = subprocess.run(line, shell=True, input=given, stdout=subprocess.PIPE, env=env)
    lock(0o600)
    out = done.stdout.decode(errors="replace")
    print(re.sub(r"(?m)^zdr:[0-9a-fA-F]+\s*\n?", "", out), end="")
    counts = re.findall(r"(?m)^zdr:((?: [a-z_]{1,20}=\d{1,9})+)\s*$", out)
    if name != "export" and not counts or done.returncode:
        sys.exit("The %s command exited with code %d, or didn't end with its counts. Tell Claude only its last line, with any "
                 "customer's name taken out." % (name, done.returncode))
    state["counts"][name] = " ".join(re.findall(r"(?<= )(?:rows|gain|lose)=\d+", "".join(counts[-1:])))
    return out


def export(state, args):
    key = secrets.token_bytes(32)  # without it, the export's output can't be read
    data = bytes.fromhex("".join(re.findall(r"(?m)^zdr:([0-9a-fA-F]+)\s*$", run(state, "export", key.hex().encode() + b"\n"))))
    if not data:
        sys.exit("The export printed no zdr: lines. If it runs in a container, give it standard input (docker exec -i).")
    pad = b"".join(hashlib.sha256(key + n.to_bytes(4, "big")).digest() for n in range(len(data) // 32 + 1))
    write(private("customers.csv"), (int.from_bytes(data, "big") ^ int.from_bytes(pad[:len(data)], "big")).to_bytes(len(data), "big"))
    rows = read_csv("customers.csv", CUSTOMERS)[1]
    state["nameless"] = sum(1 for r in rows if not r["legal_name"]) > len(rows) / 2
    print("Saved %s." % many(len(rows)))


def load(state, args):
    if not (state.get("match") or {}).get("recorded"):
        sys.exit("Run match and record first.")
    with open(private("results.csv"), "rb") as f:
        run(state, "load_write" if args else "load", f.read())


def index_list(state):
    header, rows = read_csv("list.csv")
    if {"legal_name", "domains"} <= set(header):
        state["columns"] = ["legal_name", "domains"]
    if not set(state.get("columns") or [None]) <= set(header):
        print("Columns in the list (don't paste them into a chat):" + "".join("\n  %d %s" % (n + 1, ascii(c)) for n, c in enumerate(header)))
        picked = [input("Number of the column with the %s: " % what).strip() for what in ("legal name", "domain")]
        if not all(p.isdigit() and 0 < int(p) <= len(header) for p in picked) or picked[0] == picked[1]:
            sys.exit("Give two different numbers from that list.")
        state["columns"] = [header[int(p) - 1] for p in picked]
    by_domain, by_name = collections.defaultdict(list), collections.defaultdict(list)
    for row in rows:
        entry = tuple(row[c] for c in state["columns"])
        for domain in domains(entry[1]):
            by_domain[domain].append(entry)
        by_name[re.sub(FORMS, "", exact(entry[0]))].append(entry)
    by_name.pop("", None)
    return by_domain, by_name


def match(state, args):
    if not state.get("list"):
        sys.exit("Run get-list first.")
    customers, earlier, by_hand = read_csv("customers.csv", CUSTOMERS)[1], state["results"], args == ["--by-hand"]
    ids = [c["customer_id"] for c in customers]
    if not ids or "" in ids or len(set(ids)) < len(ids) or not all(an_id(c["profile_id"]) for c in customers if c["profile_id"]):
        sys.exit("customers.csv needs one row per customer, each with its own customer_id and at most one profile_id, in letters, digits, - or _.")
    if os.path.exists(private("names.csv")):
        lines = read_csv("names.csv", CUSTOMERS[:1] + CUSTOMERS[2:])[1]
        names = {n["customer_id"]: n for n in lines}
        if len(names) < len(lines):
            sys.exit("names.csv repeats a customer_id.")
        customers = [dict(c, **{k: names.get(c["customer_id"], c)[k] for k in CUSTOMERS[2:]}) for c in customers]
        print("names.csv covers %d of %s." % (len(set(names) & set(ids)), many(len(ids))))
    by_domain, by_name = ({}, {}) if by_hand else index_list(state)
    rows = []
    for c in customers:
        own = domains(c["domain"])
        hits = by_domain.get(min(own), []) if len(own) == 1 else []
        same = [h for h in hits if exact(h[0]) == exact(c["legal_name"]) != ""]
        named = by_name.get(re.sub(FORMS, "", exact(c["legal_name"])), [])
        why = OWN_TOOL if by_hand else BOTH if same else OTHER_NAME if hits else NAME_ONLY if named else NONE
        found = (same or hits or named)[:3]
        rows.append(dict({k: c[k] for k in CUSTOMERS}, why=why, name_on_list=" | ".join(h[0] for h in found),
                         domain_on_list=" | ".join(h[1] for h in found)))
    rows += [dict(earlier[key], why=GONE, name_on_list="", domain_on_list="") for key in sorted(set(earlier) - set(ids))
             if earlier[key]["eligible"] == "yes"]
    companies = collections.Counter(r["name_on_list"] for r in rows if r["name_on_list"])
    profiles, tag = collections.Counter(r["profile_id"] for r in rows), secrets.token_hex(2)
    for r in rows:
        old = earlier.get(r["customer_id"], {})
        r["shared"] = bool(r["profile_id"]) and profiles[r["profile_id"]] > 1
        notes = [text for text, found in (("not confirmed as one legal entity", r["confirmed"].lower() != "yes"),
                                          ("several customers match this company", companies[r["name_on_list"]] > 1),
                                          ("shares its profile, so it can't be marked", r["shared"])) if found]
        r["ask"] = r["why"] == GONE or (r["why"] == NONE and old.get("basis") == "list")
        r["why"] = DROPPED if r["ask"] and r["why"] == NONE else r["why"]
        r["facts"] = [r[k] for k in ("why", "legal_name", "domain", "name_on_list", "domain_on_list")] + notes
        r["decision"], r["criteria"] = "yes" if r["why"] == BOTH and not notes else "", ""
        current = not by_hand or old.get("basis") == "criteria" or old.get("reference") == state["list"]["version"]
        if old.get("facts") == r["facts"] and current and not r["ask"]:
            r["decision"], r["criteria"] = old["decision"], old["criteria"]
        r["listed"] = by_hand and r["why"] != GONE or bool(r["name_on_list"] or r["domain_on_list"])
        r["why"] = "; ".join([r["why"]] + notes * r["listed"])
    rows.sort(key=lambda r: (not r["ask"], bool(r["decision"]), not r["listed"]))
    for number, r in enumerate(rows):
        r["row"] = "r%s-%d" % (tag, number + 1)
    write(private("review.csv"), csv_bytes(REVIEW, rows, True))
    state["match"] = {"rows": rows, "earlier": earlier, "by_hand": by_hand, "recorded": False}
    print("Wrote review.csv. Run record to review it.")


def review():
    """Only review.csv is readable, and only while this waits."""
    print("Open %s in a spreadsheet on this machine (not an online one, and not an editor connected to Claude).\n"
          "In the decision column write:\n"
          "  yes       the company on the list is the legal entity that has the agreement with you. A parent company's\n"
          "            match doesn't cover a related entity unless Anthropic confirmed it in writing\n"
          "  criteria  it meets other criteria Anthropic gave you in writing. Name them in the criteria column\n"
          "  no        not eligible. An empty cell means the same\n"
          "  keep      leave the last result as it is while you ask your account team. A customer no longer on the list\n"
          "            or in your export needs keep or no. With --by-hand, keep works for any customer with a result\n"
          "Empty rows come first. The script filled in the others, from your last decision or because the domain and legal\n"
          "name match and your export confirms them, so read those too." % private("review.csv"))
    lock(0, "review.csv")
    input("Save it as CSV UTF-8, then press Enter. To finish later, save it, press Ctrl-C and run record again: ")
    lock(0o600)


def record(state, args):
    if not state.get("match"):
        sys.exit("Run match first.")
    review()
    lines = read_csv("review.csv", REVIEW[:3])[1]
    given, rows, earlier, wrong, results = {r["row"]: r for r in lines}, state["match"]["rows"], state["match"]["earlier"], [], {}
    if set(given) - {r["row"] for r in rows} or not given or len(given) < len(lines):
        sys.exit("review.csv is from another match, or repeats a row. Use the newest one, or run match again.")
    for r in rows:
        cells = given.get(r["row"], {"decision": "", "criteria": ""})
        decision, criteria = cells["decision"].lower(), cells["criteria"].lstrip("'")
        allowed = ["no"] + ["keep" if r["ask"] else ""] + ["yes"] * r["listed"] + ["criteria"] * bool(criteria)
        if state["match"]["by_hand"] and not r["ask"] and r["customer_id"] in earlier:
            allowed.append("keep")
        if decision not in allowed:
            wrong.append("%s (%s)" % (r["row"], " or ".join(filter(None, allowed))))
        elif decision == "keep":
            results[r["customer_id"]] = dict(earlier[r["customer_id"]], kept=True, why="kept", profile_id=r["profile_id"], shared=r["shared"])
        else:
            basis = {"yes": "list", "criteria": "criteria"}.get(decision, "")
            results[r["customer_id"]] = dict(
                r, decision=decision, criteria=criteria, basis=basis, eligible="yes" if basis else "no", kept=False,
                reference=criteria if basis == "criteria" else state["list"]["version"], decided_on=datetime.date.today().isoformat())
    if wrong:
        sys.exit("Nothing recorded. These rows need another decision (criteria also needs the criteria column):\n  " + "\n  ".join(wrong[:20]))
    lost = [key for key, r in results.items() if r["eligible"] == "no" and state["results"].get(key, {}).get("eligible") == "yes"]
    yes = [r for r in rows if results[r["customer_id"]]["eligible"] == "yes"]
    ask("This records %s as eligible (%d filled in by the script) and %d as not eligible.%s" % (
        many(len(yes)), sum(1 for r in yes if r["decision"]), len(rows) - len(yes), " %s no longer eligible, so once you load this with "
        "routing on, their requests stop going through the ZDR workspace." % many(len(lost)) if lost else ""), "yes")
    write(private("results.csv"), csv_bytes(RESULTS, list(results.values())))
    write(private("record-%s.csv" % time.strftime("%Y%m%d-%H%M%S")), csv_bytes(RESULTS + CUSTOMERS[1:2] + REVIEW[1:4] + REVIEW[5:], list(results.values()), True))
    state["results"], state["match"]["recorded"] = results, True
    print("Wrote results.csv and a dated record. To change a decision, run match again.")


def to_mark(state):
    return [r for r in state["results"].values() if r["basis"] == "list" and r["reference"] == state["list"]["version"]
            and r["profile_id"] and not (r["shared"] or r["kept"]) and state["marks"].get(r["profile_id"]) != ["marked", r["customer_id"]]]


def to_unmark(state):
    right = {(r["profile_id"], r["customer_id"]) for r in state["results"].values() if r["eligible"] == "yes" and not r["shared"]}
    again = {r["profile_id"] for r in to_mark(state) if state["list"]["api"]}
    return [(profile, customer) for profile, (_, customer) in sorted(state["marks"].items())
            if (profile, customer) not in right and profile not in again]


def update(state, api, profiles, value):
    """Sets or removes the mark on each profile, and saves after each one."""
    failed = collections.Counter()
    for number, (profile, customer) in enumerate(profiles):
        first = profile not in state["marks"]
        if value:
            state["marks"][profile] = ["sent", customer]  # a lost reply can still have marked it
            save(state)
        status, body = api.json("/" + profile, body={"policy_attestations": {api.policy: value}})
        shown = (body.get("policy_attestations") or {}).get(api.policy)
        done = (status == 200 and bool(shown) == bool(value)) or (status == 404 and not value)
        if done and value:
            state["marks"][profile][0] = "marked"
        elif done or status == 404 or (first and api.tries == 1 and status in (400, 401, 403)):
            state["marks"].pop(profile)
        save(state)
        if status in (400, 401, 403, 429):
            sys.exit("Stopped after %d of %d, because %s" % (number, len(profiles), problem(status)))
        if not done:
            failed[status] += 1
    print("Done: %d of %d." % (len(profiles) - sum(failed.values()), len(profiles)) + "".join(
        "\n  %s: %s" % (many(n, "profile"), problem(status)) for status, n in failed.items()))


def mark(state, args):
    if not (state.get("match") or {}).get("recorded"):
        sys.exit("Run match and record first.")
    if not state["list"]["api"]:
        sys.exit("Marking needs a version downloaded with the API. Run get-list without a file, or ask your account team.")
    chosen = to_mark(state)[:int(args[0]) if args else None]
    if not chosen:
        return print("No customer to mark. Eligible customers are already marked or can't be marked yet, for example because they have no user profile. "
                     "For customers who meet other criteria, ask your account team how.")
    words = quote("mark each")
    state["no_page"] = not words
    if not words:
        sys.exit("Marking is off, because the docs section that says what a mark means isn't published or couldn't be read. "
                 "Ask your account team, or try again later.")
    api = Api(state)
    state["newest"] = api.newest()["id"]
    if state["newest"] != state["list"]["version"]:
        sys.exit("There's a newer version of the list. Run get-list, match and record first.")
    ask("%s\nThis marks %s as eligible on list version %s, at %s. The mark is your statement to Anthropic." % (
        words, many(len(chosen)), state["list"]["version"], api.shown), "yes")
    update(state, api, [(r["profile_id"], r["customer_id"]) for r in chosen], {"type": "list", "eligibility_list_id": state["list"]["version"]})
    print("This script doesn't read Anthropic's decisions on customers. Ask your account team whether you have to wait for one.")


def unmark(state, args):
    chosen = to_unmark(state)
    if not chosen:
        return print("No mark to remove.")
    api = Api(state)
    ask("%s\n%s to clear, each no longer eligible, now shared or replaced. First run load --write (for a shared profile, record no "
        "for its customers), and make sure their requests no longer go through the ZDR workspace." % (quote("remove a mark") or "Read your account team's instructions on removing a mark first.", many(len(chosen), "marked profile")), "moved")
    ask("This removes %s at %s." % (many(len(chosen), "mark"), api.shown), "yes")
    update(state, api, chosen, None)


def done(state, args):
    print(quote("set up", "offer") or "The docs page on offering ZDR couldn't be read. Your account team has the steps.")
    ask("This notes, on this machine only, that %s." % SAID[args[0]], "yes")
    state["said"][args[0]] = datetime.date.today().isoformat()


def requirements(state):
    """Done only on what this script saw or the person typed."""
    said = lambda name, todo: "done, you said on " + state["said"][name] if name in state["said"] else "%s, then run done %s" % (todo, name)
    return ["1. Terms: " + said("terms", "not confirmed. You accept them"),
            "2. Eligible customers: " + ("not started" if not state.get("list") else "in progress" if list_step(state)
                                         else "recorded and loaded for this list version"),
            "3. Workspaces: " + said("workspaces", "not confirmed. You create them in the Console"),
            "4. User profiles, by the date Anthropic gives you: " + (
                "%s without a profile (checklist step 7)" % many(bare(state), "eligible customer") if bare(state) and "profiles" not in state["said"]
                else said("profiles", "not confirmed. Your engineer clears the calls with no profile ID")),
            "Your account team's go-ahead: " + said("access", "not confirmed. They tell you"), ""]


def bare(state):
    return sum(1 for r in state["results"].values() if r["eligible"] == "yes" and not r["profile_id"])


def status_text(state):
    """Claude reads this, so it must have no names."""
    held, matched, results = state.get("list"), state.get("match"), list(state["results"].values())
    count = lambda rows, test: sum(1 for r in rows if test(r))
    lines = requirements(state) + ["List: " + ("none yet" if not held else held["version"] if held["api"] else "a file from the account team")]
    if matched:
        rows = matched["rows"]
        lines.append("Matched against it: %s; " % many(len(rows)) + ("decisions recorded" if matched["recorded"] else (
            "decisions not recorded yet, %d left for you to review, %d to raise with the account team" % (
                count(rows, lambda r: r["listed"] and not r["decision"]), count(rows, lambda r: r["ask"])))))
    if results:
        yes = [r for r in results if r["eligible"] == "yes"]
        lines.append("Last recorded: %d eligible by the list, %d by other criteria, %d not eligible; of the eligible, %d have no "
                     "profile and %d are kept eligible while you ask the account team" % (
                         count(yes, lambda r: r["basis"] == "list"), count(yes, lambda r: r["basis"] == "criteria"),
                         len(results) - len(yes), count(yes, lambda r: not r["profile_id"]), count(yes, lambda r: r["kept"])))
        lines.append("Marks: %d sent, %d of them unconfirmed; %d to mark, %d to remove; %d eligible with no mark" % (
            len(state["marks"]), count(state["marks"].values(), lambda m: m[0] != "marked"),
            len(to_mark(state)) if held["api"] else 0, len(to_unmark(state)), count(yes, lambda r: r["profile_id"] not in state["marks"])))
        lines += ["Marking is off, because the docs section on it wasn't found. Run mark to try again."] * bool(state.get("no_page") and held["api"] and to_mark(state))
        lines += ["Marking needs a version from the list API. Ask your account team whether you have to mark."] * bool(yes and not held["api"])
    lines += ["Last load --write: " + state["counts"]["load_write"]] if "load_write" in state["counts"] else []
    asks = [many(n) + " " + what for n, what in (
        (count(results, lambda r: r["basis"] == "criteria"), "eligible by other criteria, to ask how to mark"),
        (count(results, lambda r: r["kept"] and r["eligible"] == "yes"), "kept eligible, to ask about")) if n]
    lines += ["For the account team: %s. The newest record- file in the private folder shows who (run chmod 600 on it to open it)." % "; ".join(asks)] * bool(asks)
    return "\n".join(lines + ["Next: " + next_step(state), "This script can't see routing, workspaces, scheduled runs or Anthropic's decisions.\n"])


def list_step(state):
    """The next step of the check against the list, or None once its results are loaded."""
    after = lambda name, *others: state["done"].get(name, 0) > max(state["done"].get(other, 0) for other in others)
    if not state.get("list"):
        return "checklist steps 1 and 2 if they aren't done, then get-list"
    if state["list"]["api"] and state.get("newest", state["list"]["version"]) != state["list"]["version"]:
        return "get-list, because there's a newer version of the list (checklist step 8)"
    if not state.get("match") and not after("export", "get-list"):
        return "export, then match"
    if not state.get("match") or after("export", "match"):
        return "write names.csv, then match" if state.get("nameless") and not os.path.exists(private("names.csv")) else "match"
    if not state["match"]["recorded"]:
        return "record, which opens review.csv for your review"
    if not after("load --write", "record"):
        return "load --write" if after("load", "record") else "load, then load --write"
    return None


def next_step(state):
    if list_step(state):
        return list_step(state)
    if to_unmark(state):
        return "confirm that the traffic of customers no longer eligible left the ZDR workspace, then unmark"
    if not any(r["eligible"] == "yes" for r in state["results"].values()):
        return "no customer is eligible on this list. Ask your account team, or go to checklist step 8 on a new version"
    for name, step in (("terms", 1), ("workspaces", 5), ("access", 6)):
        if name not in state["said"]:
            return "checklist step %d, then done %s" % (step, name)
    if state["list"]["api"] and to_mark(state) and not state.get("no_page"):
        return "mark"
    if "profiles" not in state["said"]:
        return "checklist step 7, then done profiles" + ". If customers have profiles already, ask Claude to add their IDs to the export" * bool(bare(state))
    return FINISHED


def lock(mode, but=""):
    """Between runs, files with names have no read permission, so that a search of the home folder doesn't print them (POSIX only)."""
    for name in os.listdir(PRIVATE) if os.name == "posix" else []:
        if name != "eligibility.py" and os.path.isfile(private(name)) and not os.path.islink(private(name)):
            os.chmod(private(name), 0o600 if name == but else mode)


def by_a_person():
    return sys.stdin.isatty() and sys.stdout.isatty() and "CLAUDE_CODE_CHILD_SESSION" not in os.environ


def main(args):
    commands = {"get-list": get_list, "export": export, "match": match, "record": record, "load": load, "mark": mark,
                "unmark": unmark, "done": done}
    extra = {"get-list": r".+", "match": "--by-hand", "load": "--write", "mark": r"[1-9]\d*", "done": "|".join(SAID)}.get(args[0] if args else "", "$^")
    if not args or args[0] not in commands or len(args) > 2 or args == ["done"] or not all(re.fullmatch(extra, a) for a in args[1:]):
        sys.exit(__doc__)
    if not by_a_person():
        sys.exit("Not run, because this handles customer names. Run it in your own terminal, with no pipe or redirect, and not in "
                 "Claude Code (or with ! there).")
    if not os.path.isdir(PROJECT):
        sys.exit("Run it from the project's root folder, which has the %s folder." % PROJECT)
    real = os.path.realpath(PRIVATE)
    if real != os.path.join(os.path.realpath(os.path.dirname(PRIVATE)), os.path.basename(PRIVATE)) or (real + os.sep).startswith(
            os.path.realpath(".").rstrip(os.sep) + os.sep):
        sys.exit("%s must be a folder outside the project, not a link." % PRIVATE)
    sys.excepthook = lambda kind, _, tb: print("Stopped by %s at line %d of this script." % (  # an error's text could hold a name
        kind.__name__, [line for frame, line in traceback.walk_tb(tb) if frame.f_globals is globals()][-1]), file=sys.stderr)
    sys.stdout.reconfigure(errors="backslashreplace")
    os.makedirs(PRIVATE, 0o700, exist_ok=True)
    os.chmod(PRIVATE, 0o700)
    for name in {"SIGHUP", "SIGTERM"} & set(dir(signal)):  # a closed terminal must still lock the files
        signal.signal(getattr(signal, name), lambda *_: sys.exit("\nStopped."))
    lock(0o600)
    state = {"results": {}, "marks": {}, "counts": {}, "done": {}, "said": {}}
    try:
        with open(private("state.json"), encoding="utf-8") as f:
            state.update(json.load(f))
    except (OSError, ValueError):
        if any(os.path.exists(private(name)) for name in ("state.json", "list.csv", "results.csv")):
            lock(0)
            sys.exit("%s is missing or damaged. It records whom you marked. Restore it, or move the folder away, run "
                     "/claude-api customer-zdr-eligibility to get the script back, and ask your account team about earlier marks." % private("state.json"))
    try:
        commands[args[0]](state, args[1:])
        state["done"][" ".join(args) if args[0] == "load" else args[0]] = max(state["done"].values(), default=0) + 1
    except (KeyboardInterrupt, EOFError):
        sys.exit("\nStopped.")
    finally:
        try:
            save(state)
        finally:
            lock(0)
        write(os.path.join(PROJECT, "status.txt"), status_text(state).encode())
        print("\n" + status_text(state), end="")


if __name__ == "__main__":
    main(sys.argv[1:])
