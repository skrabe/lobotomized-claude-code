<!--
name: 'Data: handover.py'
description: Text asset handover.py that Claude Code loads by path from its bundle.
ccVersion: 2.1.340
-->
#!/usr/bin/env python3
"""handover.py - tries what Claude built for shared/customer-zdr-eligibility.md, writes the checklist and prints the handover.

Run it from the project root: status prints where the four requirements stand, and run does the handover. Needs Python 3.8+ and a POSIX shell.

zdr-eligibility/api.json, from the sample requests on the docs page. Without them, policy and beta are null (the
person's script asks for them and fills them in), and version comes from the API versioning page:
    {"policy": the policy name, "beta": the anthropic-beta header, "version": the anthropic-version header}

zdr-eligibility/plan.json (each key is required; a command is one POSIX shell line, run from the project root):
    base        the commit before your first change
    commands    {"migrate", "export", "load", "load_write", "watch", "start"}, as the person runs them, container
                prefix included. Put {env} where NAME=value words reach the program. start checks the settings and exits,
                with 0 only if the service would start.
                start is null without routing, and watch without the list API
    trial       NAME=value words that point the commands at your throwaway database, migrated, with made-up customers
    trial_customer  the customer_id of one of them
    checks      {"tests", "lint", "types": command or null}
    settings    setting names: {"mode", "models", "zdr", "standard", "own" (or null), "watch" (or null), "main" (the
                credential in use today), "own_tenants" (the company's own tenant IDs, or null)}, and a valid
                "models_value". All but "watch" and "own_tenants" are null without routing
    rows        one per entry point and model group: {"entry", "routed": true or false, "tested_from_entry":
                true only if a test starts at that route, job or command, "why": in 8 words, for any blocker: not routed,
                no known customer or several, no profile ID, a feature to check against the retention page, or queued work that a failed lookup would lose}
    cases       {each case this script names: "file:test name", null, or "n/a: reason"}
    page_differs  ["what the docs pages say that this checklist or the person's script doesn't do", ...]

export reads one line from standard input. With no line, it prints counts only. With a key (64 hex digits), it prints
customers.csv as lines of "zdr:" and hex: the UTF-8 bytes XORed with SHA-256(key bytes + 4-byte big-endian block number,
from 0), block after block. Key 00..00 turns "customer" into 0ec32ca1f0be3384. Its header line:
    customer_id, profile_id (empty if none), legal_name, domain (the company's primary domain), confirmed (yes only if
    the row is one legal entity and both values come from the agreement or the company's own verification; otherwise no)
load (the dry run, which changes nothing) and load_write read results.csv from standard input:
    customer_id, eligible (yes or no), basis (list, criteria or empty), reference (any text), decided_on (YYYY-MM-DD).
    A row can be for a customer who has since left
load and load_write end with one line of counts, such as "zdr: rows=9 gain=1 lose=0". status.txt shows only those three.

The person's script fills in a match only on exact domain and legal name. Plain match leaves the other matches in
review.csv for the person to decide, so they don't need --by-hand and aren't a difference from the pages. It calls /v1/user_profiles/{id} and its
eligibility_lists paths, and marks through policy_attestations. It doesn't read Anthropic's decisions on customers.
"""
import sys

if not (sys.flags.isolated or getattr(sys.flags, "safe_path", False)):
    del sys.path[0]  # a file beside this script must not replace a standard module
import hashlib, http.client, itertools, json, os, re, secrets, shlex, signal, subprocess, urllib.request

DIR, LIMIT, WATCHER = "zdr-eligibility", 900, "user-profiles-check/profile_check.py"
HEADER = "customer_id,profile_id,legal_name,domain,confirmed"
DOCS = "https://platform.claude.com/docs/en/manage-claude/user-profiles"
SCRIPT = "python3 ~/zdr-eligibility-private/eligibility.py"
CASES = ["routing off and on, for each customer state", "request with no known customer", "caller names another customer", "model the terms don't cover",
         "two customers at once", "one eligible customer on a feature that isn't eligible", "own tenant alone on such a feature", "the company's own tenant and scripts", "record lookup fails",
         "own key can't be read", "own key can't be decrypted", "lookup fails in queued work", "lookup fails with routing off",
         "retry and fallback", "caller sends a workspace header", "profile ID goes out from each workspace", "file or batch read after the switch",
         "export leaves out own tenants, closed accounts and own-key customers", "load of a customer who has left", "second load keeps history", "loaded as eligible, then not eligible, on one date", "dry run changes nothing",
         "watch read fails", "new list version alerts with default settings", "no alert while the newest version is the one in the record",
         "no test loads the user's settings file, subprocesses included", "service runs the start check when it starts", "each script that calls Claude runs the start check"]
STANDING = ["calls on models the terms don't cover, and to other providers", "customers on their own key, and what happens when that key fails",
            "calls with no known customer, and work for several customers in one request",
            "customers new since the last match", "any decision by Anthropic on a customer", "cloud platforms, hosted gateways, and own usage with no workspace of its own",
            "products whose end users can't prompt the model"]
START = ["1. Terms: not confirmed. You accept them", "2. Eligible customers: not started. Claude builds the export and record, you run them",
         "3. Workspaces: not confirmed. You create them in the Console", "4. User profiles, by the date Anthropic gives you: not confirmed. See Tagging below",
         "Your account team's go-ahead: not confirmed. They tell you", ""]
STEPS = """1. Accept the terms, and read who can offer ZDR and what it covers: {docs} Get the covered models, the list
   or access to its API (with a developer-role credential), and the date for user profiles. Take each blocker above to your account team.
2. Have an engineer review the diff. Deploy, with any routing off. Copy the project's deny rules to ~/.claude/settings.json, and
   turn on Claude Code's sandbox where you can. Migrate: {migrate}{tenants}
3. On the machine for these steps, run /claude-api customer-zdr-eligibility once to install the script. From the project root, in your
   own terminal, run {script} get-list (get-list FILE for a file), then export. If the application lacks legal names or domains, write
   ~/zdr-eligibility-private/names.csv (run the script alone for its columns).
   Then run match (match --by-hand with your account team's script).
4. Run record and review review.csv while it waits, then run load and load --write.
   {watch}
5. Create workspaces with no profile attached, set up as the docs describe: one for eligible customers only, and another (not the
   Default Workspace) for other customers. Ask your account team where your own usage goes. Give them the IDs they ask for. Have
   your admin turn on what they name. Set {settings}.
6. Ask your account team when to turn routing on, and whether profile IDs or marks (step 7) come first. If you have to wait for
   Anthropic's decision on each customer, leave routing off, because it doesn't read decisions. Set {mode} to on in a test
   environment first. Send one request for an eligible customer and one for another, and check each reply's
   anthropic-workspace-id header. Ask your account team before you tell customers anything.
7. Set up user profiles by the date Anthropic gives you. {rollout}
   Then repeat 3 and 4, and if you have to mark, run mark 1 to try one customer, then mark for the rest. Marking needs the list API and the docs section on marking.
8. On a new list version, or for new customers, repeat 3 and 4, then any marking. If a customer is no longer eligible, run match and record,
   write no for them in review.csv, run load --write, confirm that their traffic moved, then run unmark.
The script prints the next step after each command. Run done terms after step 1, done workspaces after step 5, done access when
your account team gives the go-ahead, and done profiles when the calls with no profile ID are cleared."""


def plain(text, most=160):
    return re.sub(r"[^\x20-\x7e]", "?", " ".join(str(text).split()))[:most]


def shell(command, env, given="", after=""):
    """Runs one line, through the user profiles check's host block where the project has it."""
    line = "printf %%s %s | (%s\n)%s" % (shlex.quote(given), command.replace("{env}", env), after)
    watched = [sys.executable, WATCHER, "run", "--", line] if os.path.exists(WATCHER) else ["sh", "-c", line]
    kept = {k: v for k, v in os.environ.items() if not re.fullmatch(r"(ANTHROPIC|CLAUDE)_\w*(KEY|TOKEN|HEADERS)", k)}
    child = subprocess.Popen(watched, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, start_new_session=True, env=kept)
    try:
        out = child.communicate(timeout=LIMIT)[0]
    except subprocess.TimeoutExpired:
        os.killpg(child.pid, signal.SIGTERM)
        sys.exit("Stopped after %d seconds: %s" % (LIMIT, plain(command)))
    if b"the script's watch on hosts" in out:
        sys.exit("The user profiles check refused this line, because it changes a proxy or path setting: " + plain(command))
    return child.returncode, out.decode(errors="replace")


def unlock(key, output):
    data = bytes.fromhex("".join(re.findall(r"^zdr:([0-9a-fA-F]+)\s*$", output, re.M)))
    pad = b"".join(hashlib.sha256(bytes.fromhex(key) + n.to_bytes(4, "big")).digest() for n in range(len(data) // 32 + 1))
    return bytes(a ^ b for a, b in zip(data, pad)).decode(errors="replace")


def trials(plan):
    """Runs the person's read-only commands on the throwaway database."""
    commands, trial, key, lines = plan["commands"], plan["trial"], secrets.token_hex(32), []
    results = "customer_id,eligible,basis,reference,decided_on\n%s,yes,list,\"a file, 1\",2000-01-01\n" % plan["trial_customer"]
    read = " | %s %s read %s" % (shlex.quote(sys.executable), shlex.quote(os.path.abspath(__file__)), key)
    for name in ("export", "load"):
        code, out = shell(commands[name] + "\n[ $? = 0 ] || echo zdr:0" * (name == "export"), trial, key + "\n" if name == "export" else results, read * (name == "export"))
        good = code == 0 and re.search(r"^zdr:( [a-z_]{1,20}=\d{1,9})+\s*$", out, re.M)
        lines.append("%s: %s" % (name, "worked" if good else "FAILED (exit %d, or its output has the wrong form; migrate the throwaway database if it's old)" % code))
    return lines + ["migrate, load --write and watch: not tried, because they write data or call the API"]


def refusals(plan):
    """Starts the service's settings check with one thing wrong at a time."""
    names = plan["settings"]
    if not plan["commands"]["start"]:
        return ["Routing isn't built"]
    keys = [k for k in ("zdr", "standard", "own", "main") if names[k]]
    good = dict({k: "placeholder-" + k for k in keys}, mode="on", models=names["models_value"])
    start = lambda values: shell(plan["commands"]["start"], " ".join(
        [plan["trial"]] + ["%s=%s" % (names[k], shlex.quote(v)) for k, v in values.items()]))[0] == 0
    if not start(good):
        return ["The start check refused good settings too, so none of this was checked"]
    wrong = [("%s is empty" % names[k], dict(good, **{k: ""})) for k in keys + ["models"]]
    wrong += [("%s equals %s" % (names[a], names[b]), dict(good, **{a: good[b]}))
              for a, b in itertools.combinations(keys, 2) if a == "zdr" or b != "main"]
    started = [text for text, values in wrong if start(values)]
    return (["Refused %d of %d wrong setups" % (len(wrong) - len(started), len(wrong))] + ["STILL STARTS when " + text for text in started]
            + ["DOESN'T START with none of the new settings"] * (not start({"main": good["main"]})))


def has_text(name, text):
    if not os.path.realpath(name).startswith(os.path.realpath(".") + os.sep) or DIR + "-private" in os.path.realpath(name).lower():
        return False
    try:
        with open(name, encoding="utf-8", errors="replace") as f:
            return text in f.read()
    except OSError:
        return False


def has_test(place):
    name, _, test = str(place).partition(":")
    return bool(re.search("test|spec", name, re.I)) and len(test.strip()) > 7 and has_text(name, test.strip())


def denied():
    try:
        with open(".claude/settings.json", encoding="utf-8") as f:
            rules = set(json.load(f)["permissions"]["deny"])
    except (OSError, ValueError, KeyError, TypeError):
        return False
    shells = ["Bash"] + ["PowerShell"] * (sys.platform in ("win32", "cygwin", "msys"))
    return {"%s(~/%s-private/**)" % (tool, DIR) for tool in ("Read", "Edit")} | {"%s(*%s-private*)" % (tool, DIR) for tool in shells} <= rules


def git(*args):
    return subprocess.run(["git", "-c", "core.fsmonitor=", *args], stdout=subprocess.PIPE, text=True, check=args[0] == "diff").stdout.splitlines()


def rollout():
    try:
        with open("user-profiles-check/plan.json", encoding="utf-8") as f:
            tagging = json.load(f)
        return ("If customers have none yet: %sexclude tenants that aren't customers,"
                "\n   turn on %s, then run the backfill as a dry run: %s\n   and then for real: %s" % (
                    "".join("set %s, " % plain(name) for name in tagging["needs"]), plain(tagging["setting"]),
                    plain(tagging["shipped"]["backfill dry run"] or "not built, so ask Claude", 300),
                    plain(tagging["shipped"]["backfill"] or "not built, so ask Claude", 300)))
    except (OSError, ValueError, KeyError, TypeError):
        return "If requests don't include profile IDs yet, run /claude-api user-profiles, then\n   /claude-api customer-zdr-eligibility, and ask it to add the profile IDs to the export."


def sections(plan):
    rows, cases = plan["rows"], plan["cases"]
    blockers = ["%s: %s" % (r["entry"], r.get("why") or "not routed") for r in rows if r.get("why") or not r["routed"]]
    if os.path.exists("user-profiles-check/plan.json"):
        with open("user-profiles-check/plan.json", encoding="utf-8") as f:
            listed = " ".join(r["entry"] for r in rows).lower()
            others = json.load(f)["rows"]
        blockers += ["%s: in the user profiles plan, with no row by that name here" % r["entry"] for r in others if r["entry"].lower() not in listed]
        stale = [r["entry"] for r in rows if re.search(r"several|no (user )?profile", str(r.get("why")).lower()) and any(
            o["status"] == "tagged" and o["entry"].lower() in r["entry"].lower() for o in others)]
        if stale:
            sys.exit("The user profiles plan lists these as tagged, so update their why: " + plain("; ".join(stale), 300))
    changed = set(git("diff", "--name-only", "--relative", plan["base"]) + git("ls-files", "--others", "--exclude-standard"))
    checks = []
    for name, command in sorted(plan["checks"].items()):
        code, out = shell(command, plan["trial"]) if command else (None, "")
        found = [re.findall(r"\d+ (?:pass|fail|error|problem)(?:ed|s)?\b", line) for line in out.splitlines()]
        last = [", ".join(counts) for counts in found if counts][-1:]
        checks.append("%s: %s" % (name, "not run" if code is None else "exit %d%s from %s" % (
            code, "".join(" (%s)" % plain(line, 70) for line in last), command)))
    return [
        ("The docs pages differ from these steps", plan["page_differs"]),
        ("Blockers in this project, as Claude listed them", blockers),
        ("Blockers in any project: routing doesn't send these to the ZDR workspace, or doesn't cover them", STANDING),
        ("Not tested from the entry point", [r["entry"] for r in rows if not r.get("tested_from_entry")]),
        ("Cases with no test", [c if not str(cases[c]).startswith("n/a") else "%s (Claude says %s)" % (c, cases[c])
                                for c in CASES if not has_test(cases[c])]),
        ("Your commands, tried on the throwaway database", trials(plan)),
        ("The start command, with wrong settings", refusals(plan)),
        ("Checks", checks),
        ("Files changed: compare them with the plan you approved", sorted(changed)),
        ("Claude Code's deny rules", [] if denied() else [
            "NOT in .claude/settings.json yet. Approve or add them before step 3"]),
    ]


def status():
    """The four requirements: from the person's script once it has run, with what the project and the docs show."""
    name = os.path.join(DIR, "status.txt")
    lines = ["Offering ZDR to your customers has four requirements.", ""]
    linked = os.path.realpath(name) != os.path.join(os.path.realpath("."), name)  # a link could point at a file with names
    if os.path.isfile(name) and not linked and os.stat(name).st_nlink == 1 and not git("ls-files", name):
        with open(name, encoding="utf-8", errors="replace") as f:
            lines += [plain(line, 400) for line in f.read(1 << 14).splitlines()]
    else:
        lines += START + ["Next: " + ("step 1 of %s/CHECKLIST.md" % DIR if os.path.exists(DIR + "/CHECKLIST.md") else "Claude builds its part")]
    try:
        with open("user-profiles-check/plan.json", encoding="utf-8") as f:
            rows = [row["status"] for row in json.load(f)["rows"]]
        lines.append("Tagging: the user-profiles plan lists %d tagged entry points and %d with no ID." % (
            rows.count("tagged"), rows.count("untagged") + rows.count("no-path")))
    except (OSError, ValueError, KeyError, TypeError):
        lines.append("Tagging: no user-profiles plan here. If requests don't include profile IDs yet, /claude-api user-profiles adds them.")
    try:
        fetch = lambda url: urllib.request.urlopen(url + ".md", timeout=20).read(1 << 20).decode("utf-8", "replace")
        url = re.search(re.escape(DOCS) + r"/offer[\w-]*", fetch(DOCS), re.A)[0]
        steps = re.findall(r"(?m)^\d\. \*\*(.+?)\.?\*\*", fetch(url))
        lines.append("Steps on %s: %s." % (url, plain("; ".join(steps).replace("\u2019", "'"), 500)))
    except (OSError, http.client.HTTPException, TypeError):
        lines.append("The docs page on offering ZDR couldn't be read. Your account team has the steps.")
    return "\n".join(lines)


def main(args):
    if args == ["status"]:
        return print(status())
    if args[:1] == ["read"]:  # the end of the export trial's pipe
        rows = unlock(args[1], sys.stdin.read()).replace('"', "").splitlines()
        return print("zdr: rows=%d" % (len(rows) - 1) if rows[1:] and rows[0] == HEADER else "wrong form")
    if args != ["run"]:
        sys.exit(__doc__ + "\nCases: " + "; ".join(CASES) + "\nBlockers in any project: " + "; ".join(STANDING))
    try:
        with open(os.path.join(DIR, "plan.json"), encoding="utf-8") as f:
            plan = json.load(f)
        if not re.fullmatch(r"\w[\w./-]*", plan["base"]) or "=" not in plan["trial"] or not all(
                "{env}" in c for c in plan["commands"].values() if c):
            sys.exit("base must be a commit, trial must name the throwaway database, and each command needs {env}.")
        if any("|" in c for c in plan["checks"].values() if c):
            sys.exit("A check can't have a pipe, because the pipe hides its exit code.")
        text = "\n\n".join("## %s\n%s" % (title, "".join("\n- " + plain(line, 400) for line in lines))
                           for title, lines in sections(plan) if lines)
        names, shown = plan["settings"], {k: plain((v or "not built").replace("{env}", ""), 400) for k, v in plan["commands"].items()}
        watch = ("To get an alert on a new list version, set %s, then run and schedule: %s" % (plain(names["watch"]), shown["watch"])
                 if plan["commands"]["watch"] else "Ask your account team how you'll hear about a new list version.")
        tenants = "\n   If some tenants are your company's own, list their IDs in the %s setting." % plain(names["own_tenants"]) * bool(names["own_tenants"])
        steps = STEPS.format(script=SCRIPT, docs=DOCS, rollout=rollout(), tenants=tenants, mode=plain(names["mode"]), migrate=shown["migrate"], watch=watch, settings=plain(
            ", ".join(names[k] for k in ("zdr", "standard", "own", "models") if names[k]), 300))
        if not plan["commands"]["start"]:
            steps = re.sub(r"(?ms)^5\. .*?(?=^7\. )", "5. Routing isn't built. Follow your account team on workspaces and admin settings.\n"
                           "6. Ask your account team what comes before ZDR, such as marks or a decision by Anthropic, and what to tell customers. "
                           "If they clear routing, ask Claude to build it.\n", steps)
    except (OSError, ValueError, KeyError, TypeError, AttributeError, subprocess.CalledProcessError) as e:
        sys.exit("Fix %s/plan.json (%s: %s). Run this script alone for the format." % (DIR, type(e).__name__, plain(e)))
    head = ("Nothing here shows that ZDR is on, or how routing behaves in production. A script ran the commands and checks below. "
            "The entry points, reasons and test names are Claude's, and an engineer must review the diff.")
    path = os.path.join(DIR, "CHECKLIST.md")
    if os.path.lexists(path):
        os.remove(path)
    with open(path, "x", encoding="utf-8") as f:
        f.write("# ZDR checklist\n\n%s\n\n%s\n\n## Steps\n\n%s\n" % (head, text, steps))
    print("%s\n\n%s\n\n%s\n\nThe steps are in %s. Run /claude-api customer-zdr-eligibility when you come back." % (head, text, status(), path))
    failed = re.findall(r"(?m)^- (\w+: FAILED|STILL STARTS.*|DOESN'T START.*|The start check refused good settings|\w+: exit [1-9]\d*)", text)
    if failed:
        print("\nNot ready, because of: " + "; ".join(failed))


if __name__ == "__main__":
    main(sys.argv[1:])
