<!--
name: 'Data: shell.prelude.js'
description: Text asset shell.prelude.js that Claude Code loads by path from its bundle.
ccVersion: 2.1.334
-->
// Generated from src/tools/EvalTool/env/shell.ts by bun scripts/generate-script-globals.ts: edit that file and run the script.
'use strict';
(rawSh, textKey, shellKind, notePartialOutput, mayLeaveUnquoted, placeCheckIsOff, noteRefusedValue) => {
const PREVIEW_DEFAULT_CHARS = 200;
const PREVIEW_SIZE_BYTES = 2000;
const UNSANDBOXED_RETRY_TAG = '[retried outside the sandbox]';
const SHELL_ERROR_FAILED = 'Command failed with exit code ';
const SHELL_ERROR_HINT = '($ throws on a non-zero exit, as Bun.$ does; use (await $\`cmd\`.nothrow()).exitCode to inspect it instead)';
const { defineProperty } = Object;
const BuiltinError = Error;
const BuiltinSyntaxError = SyntaxError;
const BuiltinString = String;
const BuiltinRegExp = RegExp;
const jsonParse = JSON.parse;
const jsonStringify = JSON.stringify;
const split = String.prototype.split;
const stringSlice = String.prototype.slice;
const stringTrim = String.prototype.trim;
const promiseThen = Promise.prototype.then;
const { replaceAll, replace, codePointAt, toUpperCase, padStart } = String.prototype;
const regExpExec = RegExp.prototype.exec;
const envKeyPattern = /^[A-Za-z_][A-Za-z0-9_]*$/;
const numberToString = Number.prototype.toString;
const { map, join, slice: arraySlice, at: arrayAt } = Array.prototype;
const { isArray } = Array;
const { keys, setPrototypeOf } = Object;
const hasOwn = Object.hasOwn;
const apply = Reflect.apply;
const noop = () => { };
const posixQuote = (s) => "'" + apply(replaceAll, BuiltinString(s), ["'", "'\\\\''"]) + "'";
const psQuoteVariant = /[\\u2018-\\u201F]/;
const psQuote = (s) => {
    const str = BuiltinString(s);
    const found = apply(regExpExec, psQuoteVariant, [str]);
    if (found !== null) {
        const hex = apply(padStart, apply(toUpperCase, apply(numberToString, apply(codePointAt, found[0], [0]), [16]), []), [4, '0']);
        throw new BuiltinError('$ cannot quote this value for PowerShell: it contains U+' +
            hex +
            ", a typographic quote (U+2018-U+201F) that PowerShell's tokenizer can take for a quote delimiter; remove or replace that character");
    }
    return "'" + apply(replaceAll, str, ["'", "''"]) + "'";
};
const powershell = shellKind === 'powershell';
const isListFromText = (v) => isArray(v) && hasOwn(v, 'slice');
const LIST_FROM_TEXT = "a list parsed from an MCP tool's text.\\nIt may be outside data where a string was expected, so check it first. If one value belongs here, do not spread the list: its items could become options or a command. Where the command takes many names, such as files, \${[...x]} passes one argument per item. Put -- before it if the command supports that, so that no item is read as an option. \${JSON.stringify(x)} passes it as JSON, in one argument.";
const quote = powershell ? psQuote : posixQuote;
const jsonCutNote = "\\n(json() parsed a text that is not all of the command's output. A line on this REPL call's stderr says more.)";
const jsonStderrNote = "\\n(\`$\` captures a command's stdout and stderr as one stream, so \`.json()\` parses both. If the command also prints warnings to stderr, send them away first: \`\` $\`cmd " +
    (powershell ? '2>$null' : '2>/dev/null') +
    '\`.json() \`\`.)';
const recordOf = (d) => {
    if (d !== null &&
        typeof d === 'object' &&
        typeof d.stdout === 'string') {
        return d;
    }
    const error = BuiltinString((d && d.error) || 'the command did not run');
    return {
        stdout: '',
        stderr: error,
        exitCode: 1,
        error,
        text: '[error] ' + error,
        truncated: false,
        stdoutWhole: false,
    };
};
const { get: savedGet, set: savedSet } = WeakMap.prototype;
const savedOutputs = new WeakMap();
const partialIds = new WeakMap();
const BuiltinNumber = Number;
const numberIsNaN = Number.isNaN;
const { floor } = Math;
const { indexOf, lastIndexOf, trimStart, trimEnd } = String.prototype;
const savedEntryOf = (record) => {
    const saved = hasOwn(record, 'savedOutput') ? record.savedOutput : undefined;
    if (saved === null || typeof saved !== 'object') {
        return undefined;
    }
    const header = hasOwn(saved, 'header') ? saved.header : undefined;
    const after = hasOwn(saved, 'after') ? saved.after : undefined;
    const inlineChars = hasOwn(saved, 'inlineChars')
        ? saved.inlineChars
        : undefined;
    const stdout = record.stdout;
    return typeof header === 'string' &&
        typeof after === 'string' &&
        typeof stdout === 'string'
        ? {
            header,
            after,
            stdout,
            truncated: record.truncated === true,
            inlineChars: typeof inlineChars === 'number' ? inlineChars : undefined,
        }
        : undefined;
};
const previewLimit = (n) => {
    if (n === undefined) {
        return PREVIEW_DEFAULT_CHARS;
    }
    const limit = BuiltinNumber(n);
    return numberIsNaN(limit) || limit < 0 ? PREVIEW_DEFAULT_CHARS : floor(limit);
};
function preview(x, n) {
    const limit = previewLimit(n);
    const saved = apply(savedGet, savedOutputs, [x]);
    if (saved !== undefined) {
        const windowChars = saved.inlineChars === undefined ? saved.stdout.length : saved.inlineChars;
        const past = limit > windowChars && limit > PREVIEW_SIZE_BYTES;
        const shown = past
            ? saved.stdout
            : apply(stringSlice, saved.stdout, [0, windowChars]);
        let head = apply(trimEnd, shown, []);
        const leading = head.length - apply(trimStart, head, []).length;
        const lastLeadingBreak = apply(lastIndexOf, apply(stringSlice, head, [0, leading]), ['\\n']);
        if (lastLeadingBreak >= 0) {
            head = apply(stringSlice, head, [lastLeadingBreak + 1]);
        }
        let cut = false;
        if (head.length > limit) {
            const window = apply(stringSlice, head, [0, limit]);
            const lastBreak = apply(lastIndexOf, window, ['\\n']);
            head =
                lastBreak > limit * 0.5
                    ? apply(stringSlice, window, [0, lastBreak])
                    : window;
            cut = true;
        }
        return (saved.header +
            '\\n\\n' +
            head +
            (cut || (past && saved.truncated) ? '\\n...' : '') +
            (saved.after ? '\\n' + saved.after : ''));
    }
    const text = x === undefined || x === null
        ? ''
        : isListFromText(x)
            ? jsonStringify(x)
            : BuiltinString(x);
    return text.length <= limit
        ? text
        : apply(stringSlice, text, [0, limit]) +
            '\\u2026[+' +
            (text.length - limit) +
            ' chars]';
}
class ShellOutput {
    constructor(d) {
        this.stdout = d.stdout;
        this.stderr = d.stderr;
        this.exitCode = d.exitCode;
        this.truncated = d.truncated === true;
        this.whole = d.stdoutWhole === true;
        if (d.file !== undefined) {
            this.file = d.file;
        }
        if (d.bytes !== undefined) {
            this.bytes = d.bytes;
        }
        if (d.withheld === true) {
            this.withheld = true;
        }
        if (d.running !== undefined) {
            this.running = d.running;
        }
        if (d.error !== undefined) {
            this.error = d.error;
        }
        if (d.note !== undefined) {
            this.note = d.note;
        }
        if (d.unsandboxedRetry !== undefined) {
            this.unsandboxedRetry = d.unsandboxedRetry;
        }
        this[textKey] = d.text;
    }
    text() {
        return stdoutOf(this, 'text', false);
    }
    lines() {
        return apply(split, stdoutOf(this, 'lines', false), ['\\n']);
    }
    json() {
        return parse(stdoutOf(this, 'json', false), this.truncated !== true);
    }
    toString() {
        return this[textKey];
    }
    toJSON() {
        return this[textKey];
    }
    [Symbol.toPrimitive]() {
        return this[textKey];
    }
}
class ShellError extends BuiltinError {
    constructor(out) {
        const t = out[textKey];
        const tail = t.length > 4000 ? '...' + apply(stringSlice, t, [t.length - 4000]) : t;
        const tag = out.unsandboxedRetry !== undefined ? UNSANDBOXED_RETRY_TAG : '';
        const taggedTail = tag !== '' &&
            apply(stringSlice, tail, [0, UNSANDBOXED_RETRY_TAG.length]) !== tag
            ? tag + '\\n' + tail
            : tail;
        super(out.running !== undefined
            ? taggedTail +
                '\\n(text(), lines() and json() read the output of a command that has exited. This one has not, so there is none yet: .running on the awaited $ names the task and the file)'
            : SHELL_ERROR_FAILED +
                out.exitCode +
                (tag !== '' ? ' ' + tag : '') +
                (tail ? ':\\n' + tail : '') +
                '\\n' +
                SHELL_ERROR_HINT);
        this.name = 'ShellError';
        this.stdout = out.stdout;
        this.stderr = out.stderr;
        this.exitCode = out.exitCode;
        if (out.unsandboxedRetry !== undefined) {
            this.unsandboxedRetry = out.unsandboxedRetry;
        }
        if (out.running !== undefined) {
            this.running = out.running;
        }
        if (out.truncated) {
            this.truncated = true;
        }
    }
}
const stdoutOf = (out, reader, onCommand) => {
    if (out.running !== undefined) {
        throw new ShellError(out);
    }
    note(out, reader, onCommand);
    return out.stdout;
};
const note = (out, reader, onCommand) => {
    const id = apply(savedGet, partialIds, [out]);
    if (id !== undefined) {
        try {
            notePartialOutput(id, reader, onCommand);
        }
        catch { }
    }
};
const parse = (text, whole) => {
    try {
        return jsonParse(text);
    }
    catch (e) {
        if (!(e instanceof BuiltinSyntaxError) ||
            apply(stringTrim, text, []) === '') {
            throw e;
        }
        throw new BuiltinSyntaxError(e.message + (whole ? jsonStderrNote : jsonCutNote));
    }
};
const ABSENT_ADVICE = ".\\nFind out why first: an earlier script may have stopped before assigning the variable, or a field or regex group is missing. If the argument is optional, write \${x ?? []} to omit it or \${x ?? ''} for an empty one. Inside a word such as \${x}/build both leave /build, so check x instead.";
const UNWRITTEN_RAW = 'an object with a raw field, but not a one-key {raw: ...} literal written in a script and unchanged since.\\nIt may be outside data, such as parsed JSON, where a string was expected, or a literal whose raw field was set again, so check the value first. \${x.raw} passes its text as one quoted argument. The {raw: ...} form is only for shell text that the script wrote itself: build that string first, then wrap it once.';
const NOT_ONE_WORD = "an array, in a place that seems to take one word: it is joined to other text, as in NAME=\${x}, \\"\${x}\\" or \${x}/dist, or it follows a redirect such as > or <.\\nThe other items could run as the command or become its arguments. The value may be outside data, such as parsed JSON, where a string was expected, so check it first. With no quotes of your own around them, \${x} between spaces passes one argument per item, \${x.join(' ')} passes one word, and \${x.map(s => s + '/dist')} adds text to each item. For a file's text, use write() in place of a here-document.";
const NO_TARGET = 'an empty array, so the redirect before it has no file or takes the next word.\\nCheck the value first.';
const NOT_SAFE_HERE = 'text that could run as shell syntax here: the quotes $ adds do not protect it in a here-document, arithmetic, a numeric test in [[ ]], backticks or a comment.\\nThe value may be outside data, so check it first. Pass text as an argument, as <<< \${x} on stdin, or with write() for a file. Use $( ) in place of backticks, and keep text out of comments. Do arithmetic and comparisons in JavaScript, or pass a Number. If it is an argument already, run that step as a separate $ command.';
const IN_OWN_QUOTES = "text that could run as shell syntax here: the quotes $ adds do not protect it inside quote marks of your own.\\nThe value may be outside data, so check it first. If another program runs the quoted text as code, keep x out of that text and pass it as an argument: sh -c 'cmd \\"$1\\"' sh \${x}, or jq --arg x \${x}. For ssh, write \${'cmd ' + $.escape(x)}. Otherwise write \${x} bare: \\"$HOME/\\"\${x}, \${'fix: ' + x}. For the shell's own \${ or backtick, write \\\\\${ or \\\\\`.";
const UNKNOWN_SYNTAX = 'text that could run as shell syntax here: it is in or after shell syntax that $ cannot check, at ';
const AFTER_UNKNOWN_SYNTAX = '. From there on, at most ASCII letters, digits and _ . / : @ % + , = - pass. Only a number passes in or before arithmetic or a numeric test, and in an index. In a command with <<, only a number is sure to pass, since a here-document can end early.\\nThe value may be outside data, so check it first. Do arithmetic and comparisons in JavaScript, or pass a Number. For text, use a simpler command, or pass it with .env({ X: x }) and write "$X" as an argument, not inside code for a second shell. Use $( ) in place of backticks.';
const READ_AGAIN = 'text that could run as shell syntax here: this command may read text a second time, in arithmetic, an index, a numeric or -v test, an expansion such as \${!name}, a file name after >&, or a here-document that a program runs, and quotes do not protect it then.\\nThe value may be outside data, so check it first. Do arithmetic and comparisons in JavaScript, or pass a Number. Before a file name, write &> in place of >&. Or run that step as a separate $ command without this value. A (( in quoted code or in a here-document counts as arithmetic too. If a program needs the text, write() it to a file and have the program read that file. Do not read it back into the shell with $(cat) or read.';
const IN_PROGRAM = "text that could run as code here: the here-document goes to a program that runs it.\\nThe value may be outside data, so check it first. Pass it as an argument, as in python3 - \${x} <<'EOF' or bash -s -- \${x} <<'EOF', or in a variable with .env({ X: x }), and keep the quotes on 'EOF'. For make, pass it only with .env({ X: x }) and read it as \\"$$X\\" in a recipe, since make runs code in X=\${x}, $(X) and $X.";
const AFTER_DOLLAR = "text that could run as shell syntax here: right after a $ of your own, the quotes $ adds can become $'...', where the shell reads escapes.\\nThe value may be outside data, so check it first. For a dollar sign, put it in the value and pass \${'$' + x} as an argument, not inside code for a second shell. For a file's text, use write(). For the environment variable that x names, use printenv \${x}. For a field or an argument such as $1, pass a Number.";
const beforeWords = powershell
    ? /(?:^|(?:^|[^\\x60])[ \\t\\n;&|(])(?:-[\\w.-]*=?)?(?:\\x60\\r?\\n)*$/
    : /(?:^|(?:^|[^\\\\])[ \\t\\n;&|(])(?:-[\\w.-]*=?)?(?:\\\\\\n)*$/;
const afterWords = /^(?:\\\\\\n)*(?:[ \\t\\n;&|)]|[<>](?!(?:\\\\\\n)*\\()|$)/;
const afterQuotedWords = powershell
    ? /^(?:\\x60\\r?\\n|['"])*(?:[ \\t\\r\\n;&|)}<>]|$)/
    : /^(?:\\\\\\n|\\\\?['"\\x60]|[.,:!?])*(?:[ \\t\\n;&|)]|[<>](?!(?:\\\\\\n)*\\()|$)/;
const beforeTarget = powershell
    ? /[<>](?:[ \\t]|\\x60\\r?\\n)*(?:-[\\w.-]*=?(?:\\x60\\r?\\n)*)?$/
    : /(?:^|[^\\\\])(?:\\\\\\\\)*(?:<<-|[<>]&?[|!]?)(?:[ \\t]|\\\\\\n)*(?:-[\\w.-]*=?(?:\\\\\\n)*)?$/;
const plainNumber = /^[ \\t]*(?:[+-]?[0-9]+(?:\\.[0-9]+)?[ \\t]*)?$/;
const wordBreak = /[ \\t\\n;&|()<>]/;
const hereWords = /\\\\.|'[^']*'|"(?:\\\\.|[^"\\\\$]|\\$(?!\\()|\\$\\((?:[^()"'\\\\]|\\\\.|'[^']*'|"(?:\\\\.|[^"\\\\])*"|\\((?:[^()"'\\\\]|\\\\.|'[^']*'|"(?:\\\\.|[^"\\\\])*")*\\))*\\))*(?:"|(?=\\$\\())|\\$?\\(\\(.*?\\)\\)|(?:^|[ \\t;&|(])#.*|<<<|<<(-?)[ \\t]*((?:\\\\.|'[^']*'|"[^"]*"|[^ \\t;&|()<>'"\\\\])+)/g;
const endsInHereWord = /(?:^|[^<])<<-?[ \\t]*[^ \\t\\n;&|()<>]*$/;
const openTest = /^(?:[^]*[ \\t\\n;&|()<>\`])?\\[\\[[ \\t\\n(\\\\]/;
const numericTestAfter = /^[^ \\t\\n)]*[ \\t\\n]+-(?:eq|ne|lt|le|gt|ge)[ \\t\\n]/;
const numericTestBefore = /[ \\t\\n]-(?:eq|ne|lt|le|gt|ge)[ \\t\\n]+[^ \\t\\n(]*$/;
const matches = (pattern, s) => apply(regExpExec, pattern, [s]) !== null;
const holds = (s, part) => apply(lastIndexOf, s, [part]) >= 0;
const lastOf = (s) => apply(stringSlice, s, [-1]);
const endsHere = (line, here, loose) => {
    let start = 0;
    while (here.tabs && start < line.length && line[start] === '\\t') {
        start++;
    }
    const text = apply(stringSlice, line, [start]);
    if (text === here.end) {
        return '';
    }
    const after = apply(stringSlice, text, [here.end.length]);
    return loose && apply(indexOf, text, [here.end]) === 0 && holds(after, ')')
        ? after
        : undefined;
};
const wordOf = (word) => {
    let end = '';
    let inSingle = false;
    for (let i = 0; i < word.length; i++) {
        const c = word[i];
        const next = i + 1 < word.length ? word[i + 1] : '';
        if (c === "'") {
            inSingle = !inSingle;
        }
        else if (inSingle) {
            end += c;
        }
        else if (c === '\\\\') {
            end += next;
            i++;
        }
        else if (c !== '"' && !(c === '$' && (next === "'" || next === '"'))) {
            end += c;
        }
    }
    return end;
};
const hereOn = (line) => {
    let here;
    hereWords.lastIndex = 0;
    for (;;) {
        const found = apply(regExpExec, hereWords, [line]);
        if (found === null) {
            return here;
        }
        if (found[2] !== undefined) {
            const end = wordOf(found[2]);
            here = { end, tabs: found[1] !== '', expands: end === found[2] };
        }
    }
};
const placeAtEnd = (text) => {
    let parens = '';
    let inDouble = false;
    let inBackticks = false;
    let inComment = false;
    let openQuote = false;
    for (let i = 0; i < text.length; i++) {
        const c = text[i];
        const before = i === 0 ? '\\n' : text[i - 1];
        if (c === '\\\\') {
            i++;
        }
        else if (c === '\`') {
            inBackticks = !inBackticks;
        }
        else if (c === '"') {
            inDouble = !inDouble;
        }
        else if (c === "'" && !inDouble) {
            i = apply(indexOf, text, ["'", i + 1]);
            if (i < 0) {
                openQuote = true;
                break;
            }
        }
        else if (c === '#' && !inDouble && matches(wordBreak, before)) {
            i = apply(indexOf, text, ['\\n', i]);
            if (i < 0) {
                inComment = true;
                break;
            }
        }
        else if (c === '(' && (!inDouble || before === '$')) {
            const outer = lastOf(parens);
            parens +=
                before === '('
                    ? '1'
                    : before === '$'
                        ? inDouble
                            ? '2'
                            : '0'
                        : outer === '2'
                            ? '0'
                            : outer;
            inDouble = false;
        }
        else if (c === ')' && !inDouble) {
            inDouble = lastOf(parens) === '2';
            parens = apply(stringSlice, parens, [0, -1]);
        }
    }
    return { parens, inDouble, inBackticks, inComment, openQuote };
};
const opensSubshell = (parens, rest) => {
    let depth = 0;
    for (let i = parens.length - 1; i >= 0 && parens[i] === '1'; i--) {
        depth++;
    }
    for (let i = 0; i + 1 < rest.length; i++) {
        const c = rest[i];
        const next = rest[i + 1];
        if (c === "'" ||
            c === '"' ||
            c === '\`' ||
            c === '\\\\' ||
            c === '$' ||
            (c === ')' && next === ')')) {
            return false;
        }
        depth += c === '(' ? 1 : c === ')' ? -1 : 0;
        if (depth === 0) {
            return next !== '\\\\';
        }
    }
    return false;
};
const anyLineEnds = (text, here, loose) => {
    const textLines = apply(split, text, ['\\n']);
    for (let l = 0; l < textLines.length; l++) {
        if (endsHere(textLines[l], here, loose) !== undefined) {
            return true;
        }
    }
    return false;
};
const checkFor = (script, rest) => {
    const lines = apply(split, script, ['\\n']);
    const last = lines.length - 1;
    let text = '';
    let here;
    let inSubstitution = false;
    let looseEnded;
    for (let l = 0; l < last; l++) {
        if (looseEnded !== undefined && anyLineEnds(lines[l], looseEnded, false)) {
            looseEnded = undefined;
        }
        const command = here === undefined ? lines[l] : endsHere(lines[l], here, inSubstitution);
        if (command !== undefined) {
            looseEnded = here !== undefined && command !== '' ? here : looseEnded;
            text += command + '\\n';
            here = hereOn(command);
            inSubstitution =
                here !== undefined && matches(/[02]/, placeAtEnd(text).parens);
        }
    }
    const tail = here !== undefined && inSubstitution
        ? endsHere(lines[last], here, true)
        : undefined;
    const endsOnLine = tail !== undefined && tail !== '';
    const body = endsOnLine ? undefined : here;
    const strictBody = endsOnLine ? here : looseEnded;
    text += body !== undefined ? '' : (tail ?? lines[last]);
    const { parens, inDouble, inBackticks, inComment, openQuote } = placeAtEnd(text);
    if (openQuote && body === undefined && strictBody === undefined) {
        return () => false;
    }
    const testWord = apply(regExpExec, openTest, [text]);
    const test = testWord === null ? -1 : testWord[0].length - 3;
    const inParens = lastOf(parens) === '1';
    const inSubshell = inParens && opensSubshell(parens, rest);
    const onlyNumber = (inParens && !inSubshell) ||
        (test > apply(lastIndexOf, text, [' ]]']) &&
            (matches(numericTestAfter, rest) ||
                matches(numericTestBefore, apply(stringSlice, text, [test]))));
    const inHereWord = body === undefined &&
        !inComment &&
        !inDouble &&
        matches(endsInHereWord, text);
    const lineStart = inSubstitution ? lines[last] : '';
    return value => {
        if (body !== undefined) {
            if (anyLineEnds(quote(value) + ')', body, true)) {
                return true;
            }
            const firstLine = apply(split, quote(value), ['\\n'])[0];
            if (lineStart !== '' &&
                endsHere(lineStart + firstLine, body, true) !== undefined) {
                return true;
            }
        }
        if (strictBody !== undefined &&
            (anyLineEnds(quote(value), strictBody, false) ||
                (strictBody.expands && matches(/[$\`\\\\]/, value)))) {
            return true;
        }
        return (inHereWord ||
            (onlyNumber && !matches(plainNumber, value)) ||
            (inSubshell && holds(value, '))')) ||
            (inBackticks && holds(value, '\`')) ||
            (inComment && holds(value, '\\n')) ||
            (body !== undefined && body.expands && matches(/[$\`\\\\]/, value)));
    };
};
const bareNumber = /^(?:[+-]?[0-9]+(?:\\.[0-9]+)?)?$/;
const plainText = /^[A-Za-z0-9_./:@%+,=-]*$/;
const closedQuotes = /(^|[ \\t\\n([{=,:])'[\\w ./:=,@%+-]*'(?=[ \\t\\n)\\]},;:.])/g;
const riskyStart = /'|\\\\["$\\x60\\0]|\\\\$|<<|\\(\\(|\\[\\[[ \\t\\n(\\\\]/;
const codedCharacter = /\\\\(?:[xuU][0-9A-Fa-f]|[0-7])/;
const plainWords = /^[\\w ./:@%+,=\\u0080-\\uffff-]*$/;
const opensIndex = /^\\[(?![ \\t\\n[])/;
const opensOffset = /^\\{[#!]?[\\w@*]+(?:\\[[^\\]]*\\])?:(?![-=+?])/;
const takesData = /^(?:git|gh|curl|cat|tee|echo|printf|grep)$/;
const liveDollar = /(?:^|[^\\\\]|\\\\\\\\)\\$[\\w{(@*#+=^~]/;
const opensExpandingBody = /(?:^|[^<])<<(?:-|(?!-))[ \\t]*[^ \\t'"\\\\<]/;
const beforeCommand = /[;&|({!<>\\x60]$|(?:^|[ \\t;&|({])(?:time|if|then|else|elif|do|while|until|exec|command|env|sudo|nohup|\\w+=[^ \\t]*)$|^[0-9]*[<>]+[ \\t]*[^ \\t]+$/;
const assigns = /=|\\+\\+|--/;
const numericWord = /[ \\t\\n]-(?:eq|ne|lt|le|gt|ge|v)[ \\t\\n]/;
const hereWord = /<<-?[ \\t]*[^ \\t\\n;&|()<>]/;
const INTERPRETERS = '(?:(?:ba|z|da|k|fi|t?c|a)?sh|ssh|eval|source|python[0-9.]*|node(?:js)?|bun|deno|ruby|perl|php|lua|tclsh|expect|Rscript|osascript|pwsh|psql|mysql|sqlite3|(?:[bg]|gnu|mingw32-)?make)';
const runsInput = new BuiltinRegExp('(?:^|/)' + INTERPRETERS + '(?:\\\\.exe)?$');
const namesInterpreter = new BuiltinRegExp('(?:^|[^\\\\w.-])' + INTERPRETERS + '\\\\b');
const opensTest = /\\[\\[[ \\t\\n(\\\\]/;
const numericTest = /^-(?:eq|ne|lt|le|gt|ge)$/;
const takesNoValue = /(?:^|[^<])<<-?[ \\t]*[^ \\t\\n;&|()<>]*$|\\\\$/;
const PLAIN_SUBSTITUTION = '\\\\$\\\\((?![\\\\w ./+%=:-]*case)[\\\\w ./+%=:-]*\\\\)';
const PLAIN_COMMAND = PLAIN_SUBSTITUTION + '|\\\\x60[\\\\w ./+%=:-]*\\\\x60';
const BRACES = '\\\\$\\\\{#?(?:\\\\w+|[@*?#!-])(?:\\\\[(?:[@*]|-?[0-9]+)\\\\])?' +
    '(?:(?::?[-=+?]|##?|%%?|/[/#%]?|\\\\^\\\\^?|,,?)(?:[\\\\w ./*:@%+,=?~-]|\\\\\\\\[./]|\\\\$[A-Za-z_]\\\\w*(?=[ ./}-])|' +
    PLAIN_SUBSTITUTION +
    ')*|:[0-9]+(?::-?[0-9]+)?)?\\\\}';
const ZSH_MODIFIER = '(?::[A-Za-z&][0-9]*)*:[sSgwfFW&]';
const expansion = new BuiltinRegExp(BRACES +
    '|' +
    PLAIN_COMMAND +
    '|\\\\$(?:[A-Za-z_]\\\\w*|[0-9@*?!-]|#(?![@*?#$!{-]))(?![\\\\w[]|[\\\\w\\\\u0080-\\\\uffff]+[[:]|\\\\\\\\(?:\\\\n|$)|' +
    ZSH_MODIFIER +
    ')|\\\\$\\\\$(?=[\\\\w \\\\t\\\\n;&|)"./-])', 'y');
const mathRun = /[\\w \\t+*/%>=!&|^,.?:;~-]+|<(?!<)/y;
const mathName = /(?:^|\\W)(?!RANDOM\\b|SECONDS\\b)[A-Za-z_]/;
const counts = /^\\$(?:[?#$!]|\\{#[\\w@*]+(?:\\[[@*]\\])?\\})$/;
const escapeString = /\\$'(?:[^'\\\\]|\\\\[A-Za-z0-9\\\\])*'/y;
const hereStart = /<<(?:-|(?!-))[ \\t]*(?:'([\\w.-]+)'|"([\\w.-]+)"|\\\\([\\w.-]+)|([\\w.-]+))(?=[ \\t\\n;&|)]|>(?!\\())/y;
const redirect = /&>>?|<<<|<>|>>|>\\||>&?|<(?![0-9]*-[0-9]*>)&?/y;
const separator = /&&|\\|\\||\\|&|[;&|](?![;&])/y;
const plainBrackets = /\\[[\\w.,:*@+/!^-]*\\]/y;
const plainRun = /[^ ;&|()<>'"\\x60\\\\$#[\\x00-\\x1f\\x7f]+/y;
const doubleQuotedRun = /[^"\\x60\\\\$]+|\\\\(?!\\\\{1,9}[$\\x60])[^\\n]|\\$(?=[ \\t\\n"|)/.,:;%\\]]|\\\\[^\\n])/y;
const keepsStart = /^(?:if|then|else|elif|do|while|until|for|function|time|!|\\{)$/;
const closedExpansions = new BuiltinRegExp(BRACES + '|' + PLAIN_COMMAND + '|\\\\\\\\[^\\\\n]', 'g');
const openExpansion = new BuiltinRegExp('\\\\x60|\\\\$[({[]|\\\\$[#+=^~]*(?:[\\\\w\\\\u0080-\\\\uffff]+|[@*?#$!-])(?:\\\\[|' +
    ZSH_MODIFIER +
    ')|[\\\\\\\\$]$');
const matchAt = (pattern, s, at) => {
    pattern.lastIndex = at;
    return apply(regExpExec, pattern, [s]);
};
const has = (s, part) => apply(indexOf, s, [part]) >= 0;
const newList = () => setPrototypeOf([], null);
const withoutTabs = (line) => {
    let start = 0;
    while (start < line.length && line[start] === '\\t') {
        start++;
    }
    return apply(stringSlice, line, [start]);
};
const newLevel = (opener) => ({
    opener,
    quote: '',
    word: undefined,
    wordIsQuoted: false,
    isBothStreams: false,
    opensHere: false,
    runsInput: false,
    takesData: false,
    inPipe: false,
    atStart: true,
    test: undefined,
});
const innermost = (r) => apply(arrayAt, r.levels, [-1]);
const isMath = ({ opener }) => opener === '((' || opener === '+';
const isNested = (r) => {
    for (let i = 0; i < r.levels.length; i++) {
        const { opener } = r.levels[i];
        if (opener === '$' || opener === '>') {
            return true;
        }
    }
    return false;
};
const namesRunner = (s) => matches(namesInterpreter, apply(replace, s, [/['"\\\\]/g, '']));
const opensHere = (word) => {
    const found = apply(regExpExec, hereWord, [word]);
    return (found !== null &&
        matches(/[\\n\\0]|\\$'|\\\\n/, apply(stringSlice, word, [found.index])));
};
const hasMath = (s) => matches(/\\(\\(|\\$\\[/, s) || (has(s, '[[') && matches(numericWord, s));
const enterGroup = (r) => {
    if (r.due !== undefined && r.due.isCode === undefined) {
        r.namesRunner ??= namesRunner(r.joined);
        r.due.isCode = r.namesRunner || undefined;
    }
};
const endPipeline = (r, level) => {
    if (r.due?.depth === r.levels.length && r.due.isCode === undefined) {
        r.due.isCode = level.inPipe;
        for (let i = 0; i < r.levels.length; i++) {
            r.due.isCode ||= r.levels[i].runsInput;
        }
    }
    level.runsInput = false;
    level.takesData = false;
    level.opensHere = false;
};
const followsMatch = ({ test }) => test !== undefined && apply(arrayAt, test, [-1]) === '=~';
const endWord = (r, level) => {
    const { word, wordIsQuoted, test } = level;
    if (word === undefined) {
        return;
    }
    level.word = undefined;
    level.wordIsQuoted = false;
    r.expandsAgain ||= level.isBothStreams && matches(/[\\0~$\\x60]/, word);
    r.readsAgain ||= wordIsQuoted && hasMath(word);
    level.opensHere ||=
        wordIsQuoted &&
            (opensHere(word) ||
                apply(lastIndexOf, word, ['$((']) > apply(lastIndexOf, word, ['))']));
    level.isBothStreams = false;
    level.inPipe = false;
    const isCommand = level.atStart && !wordIsQuoted;
    level.takesData =
        (level.takesData || (isCommand && matches(takesData, word))) &&
            !matches(/^(?:ssh|run|foreach)$/, word);
    const runs = matches(/^(?:\\.|eval|source|expect)$/, word)
        ? level.atStart
        : !level.takesData && matches(runsInput, word);
    r.sawRunner ||= runs;
    level.runsInput ||=
        runs || (isCommand && r.sawRunner && matches(/^(?:\\}|done|fi|\\0)$/, word));
    if (isCommand && matches(/^(?:\\{|while|until|if|for)$/, word)) {
        enterGroup(r);
    }
    level.atStart &&= !wordIsQuoted && matches(keepsStart, word);
    if (test !== undefined) {
        const isPattern = followsMatch(level);
        const operator = apply(arrayAt, test, [-1]) ?? '';
        r.readsAgain ||= matches(numericTest, operator)
            ? !matches(/^-?[0-9]+ -?[0-9]+$/, apply(arrayAt, test, [-2]) + ' ' + word)
            : operator === '-v' && !matches(/^\\w+$/, word);
        test[test.length] = word;
        level.test = word === ']]' && !wordIsQuoted && !isPattern ? undefined : test;
    }
    else if (matches(/^[{\\0]*\\[\\[$/, word)) {
        level.test = newList();
    }
    r.lost ||= !wordIsQuoted && matches(/^[{\\0]*case$/, word);
};
const readBody = (r, here, text, at) => {
    const newline = apply(indexOf, text, ['\\n', at]);
    const end = newline < 0 ? text.length : newline;
    const part = apply(stringSlice, text, [at, end]);
    const line = r.line + part;
    r.line = newline < 0 ? line : '';
    const start = withoutTabs(line);
    if (newline >= 0 && (here.tabs ? start : line) === here.end) {
        r.body = undefined;
        r.last = '\\n';
        return end + 1;
    }
    const startsWithEnd = here.nested && apply(indexOf, start, [here.end]) === 0;
    r.endedEarly = startsWithEnd && start[here.end.length] !== ')';
    r.readsAgain ||= hasMath(line);
    r.runsText ||=
        here.isCode === true && here.expands && matches(liveDollar, part);
    r.lost =
        startsWithEnd ||
            has(part, '\\r') ||
            (here.expands && has(part, '\\\\\\\\')) ||
            ((here.nested || here.expands) && matches(/\\\\$/, line)) ||
            (here.expands &&
                matches(openExpansion, apply(replace, part, [closedExpansions, '_'])));
    return end + 1;
};
const readOn = (r, text) => {
    const { levels } = r;
    const start = r.place;
    let at = 0;
    while (at < text.length && !r.lost) {
        r.place = start + at;
        if (r.body !== undefined) {
            at = readBody(r, r.body, text, at);
            continue;
        }
        const level = innermost(r);
        const c = text[at];
        const next = at + 1 < text.length ? text[at + 1] : '';
        const add = (s, length) => {
            level.word = (level.word ?? '') + s;
            at += length;
        };
        let found;
        if (r.inComment || level.quote === "'") {
            const end = apply(indexOf, text, [r.inComment ? '\\n' : "'", at]);
            const inside = apply(stringSlice, text, [
                at,
                end < 0 ? text.length : end,
            ]);
            if (r.inComment) {
                at += inside.length;
                r.inComment = end < 0;
            }
            else {
                add(inside, end < 0 ? inside.length : inside.length + 1);
                level.quote = end < 0 ? "'" : '';
            }
        }
        else if (c === '\\\\' && next === '\\n') {
            r.lost =
                r.due !== undefined ||
                    !(matches(/[ \\t'"]/, r.last) || matches(/[ \\t]/, text[at + 2] ?? ''));
            at += 2;
            continue;
        }
        else if (isMath(level) && c !== '$') {
            found = matchAt(mathRun, text, at);
            r.readsAgain ||= found !== null && matches(mathName, found[0]);
            if (c === '(') {
                levels[levels.length] = newLevel('+');
            }
            else if (c === ')' && (level.opener === '+' || next === ')')) {
                levels.length--;
            }
            else {
                r.lost = found === null;
            }
            at += found?.[0].length ?? (c === ')' ? level.opener.length : 1);
        }
        else if (c === '"' || (c === "'" && level.quote === '')) {
            add('', 1);
            level.wordIsQuoted = true;
            level.quote = level.quote === '' ? c : '';
        }
        else if (level.quote === '"' &&
            (found = matchAt(doubleQuotedRun, text, at)) !== null) {
            add(found[0], found[0].length);
        }
        else if (c === '$' && next === '(') {
            const opener = text[at + 2] === '(' ? '((' : '$';
            r.readsAgain ||= isMath(level);
            add('\\0', 1 + opener.length);
            levels[levels.length] = newLevel(opener);
        }
        else if ((found = matchAt(expansion, text, at)) !== null) {
            const isNumber = matches(counts, found[0]);
            add(isNumber ? '0' : '\\0', found[0].length);
            r.readsAgain ||= isMath(level) && !isNumber;
        }
        else if (level.quote === '"' || isMath(level)) {
            r.lost = true;
        }
        else if (c === '$') {
            found = matchAt(escapeString, text, at);
            r.lost = found === null && (isNested(r) || !matches(/[ \\t\\n;&|)]/, next));
            level.wordIsQuoted ||= found !== null;
            add(found?.[0] ?? c, found?.[0].length ?? 1);
        }
        else if (c === '\\\\') {
            r.lost =
                next === '' || (next === '\\\\' && !matches(/[\\w"]/, text[at + 2] ?? ''));
            level.wordIsQuoted = true;
            add(c + next, 2);
        }
        else if (c === ' ' || c === '\\t' || c === '\\n') {
            endWord(r, level);
            at++;
            if (c === '\\n') {
                endPipeline(r, level);
                level.atStart = level.test === undefined;
                r.lost ||= r.due !== undefined && r.due.depth !== levels.length;
                r.body = r.due;
                r.due = undefined;
            }
        }
        else if (c === '#') {
            r.inComment = level.word === undefined;
            r.lost = r.inComment
                ? isNested(r) ||
                    level.test !== undefined ||
                    !matches(/[ \\t\\n;]/, r.last)
                : !matches(/[\\w./'"=:,-]/, r.last);
            if (!r.inComment) {
                add(c, 1);
            }
        }
        else if (c === '[') {
            found = matchAt(plainBrackets, text, at);
            const { word = '' } = level;
            const isIndex = word.length > 200 || matches(/^[{\\0]*[\\w\\u0080-\\uffff]+(?:\\[|$)/, word);
            r.lost = found === null && isIndex;
            r.readsAgain ||=
                isIndex &&
                    found !== null &&
                    matches(/[A-Za-z_]/, found[0]) &&
                    matches(/[=+]/, text[at + found[0].length] ?? '=');
            add(c, found === null ? 1 : found[0].length);
        }
        else if (level.test !== undefined &&
            (level.word !== ']]' || level.wordIsQuoted) &&
            matches(/[()<>;]/, c)) {
            r.lost = true;
        }
        else if (c === '(' && next === ')' && level.atStart) {
            r.lost = level.wordIsQuoted || !matches(/^[\\w-]+$/, level.word ?? '');
            level.word = undefined;
            at += 2;
        }
        else if (c === '(' || (next === '(' && (c === '<' || c === '>'))) {
            r.lost =
                level.word !== undefined ||
                    (c === '(' ? !level.atStart : text[at + 2] === '(');
            enterGroup(r);
            add(c === '(' ? '\\0' : '/', next === '(' ? 2 : 1);
            levels[levels.length] = newLevel(c === '<' ? '$' : c === '>' ? c : next === '(' ? '((' : '(');
        }
        else if (c === ')') {
            endWord(r, level);
            r.lost ||=
                levels.length === 1 ||
                    r.due?.depth === levels.length ||
                    (level.opener === '(' && !matches(/[ \\t\\n;&|)<>]/, next));
            levels.length -= r.lost ? 0 : 1;
            innermost(r).runsInput ||= matches(/[(>]/, level.opener) && r.sawRunner;
            at++;
        }
        else if (c === '<' && next === '<' && text[at + 2] !== '<') {
            endWord(r, level);
            found = matchAt(hereStart, text, at);
            r.lost ||= found === null || r.due !== undefined;
            if (found !== null) {
                r.due = {
                    end: found[1] ?? found[2] ?? found[3] ?? found[4],
                    tabs: text[at + 2] === '-',
                    expands: found[4] !== undefined,
                    nested: isNested(r),
                    isCode: undefined,
                    depth: levels.length,
                };
                level.atStart = false;
                at += found[0].length;
            }
        }
        else if ((found = matchAt(redirect, text, at)) !== null) {
            endWord(r, level);
            level.isBothStreams = found[0] === '>&';
            level.atStart = false;
            at += found[0].length;
        }
        else if ((found = matchAt(separator, text, at)) !== null) {
            r.lost = level.word !== undefined && followsMatch(level);
            endWord(r, level);
            r.lost ||= level.test !== undefined && found[0].length === 1;
            level.inPipe = found[0] === '|' || found[0] === '|&';
            level.takesData = false;
            if (!level.inPipe) {
                endPipeline(r, level);
            }
            level.atStart = level.test === undefined;
            at += found[0].length;
        }
        else if ((found = matchAt(plainRun, text, at)) !== null) {
            add(found[0], found[0].length);
        }
        else {
            r.lost = true;
        }
        r.last = at > 0 ? text[at - 1] : r.last;
    }
    r.place = r.lost ? r.place : start + text.length;
};
const endsBody = (value, here) => {
    const whole = apply(replaceAll, value + "'", ['\\r', '']);
    const lines = apply(split, whole, ['\\n']);
    for (let i = 1; i < lines.length; i++) {
        const line = here.tabs || here.nested ? withoutTabs(lines[i]) : lines[i];
        if (line === here.end ||
            (here.nested &&
                (apply(indexOf, line, [here.end]) === 0 ||
                    matches(/\\\\$/, lines[i - 1])))) {
            return true;
        }
    }
    return false;
};
const unknownText = (r) => apply(replaceAll, apply(stringSlice, r.script, [r.place > 0 ? r.place - 1 : 0]), ['\\\\\\n', '']);
const mayDoMath = (r) => {
    let text = unknownText(r);
    for (let i = 0; i < r.levels.length; i++) {
        const level = r.levels[i];
        if (isMath(level)) {
            return true;
        }
        text += (level.test === undefined ? ' ' : '[[') + (level.word ?? '');
    }
    return (matches(/\\(\\(|\\$\\[/, text) ||
        (has(text, '[[') && matches(numericWord, r.joined)));
};
const mayBeCommand = (before, hereWords) => {
    const lineAt = apply(lastIndexOf, before, ['\\n']);
    const line = apply(stringTrim, apply(stringSlice, before, [lineAt + 1]), []);
    return (has(hereWords, '<<') &&
        (matches(beforeCommand, line) ||
            (lineAt >= 0 && has(hereWords, '<<' + line))));
};
const stillOpen = (s, opening, closing) => {
    let depth = 0;
    for (let i = s.length - 1; i >= 0; i--) {
        if (s[i] === opening && depth === 0) {
            return apply(stringSlice, s, [i]);
        }
        depth += s[i] === closing ? 1 : s[i] === opening ? -1 : 0;
    }
    return '';
};
const shortened = (s) => {
    const cut = apply(stringSlice, s, [0, -400]);
    let marks = '';
    for (let pair = 0; pair < 2; pair++) {
        let rest = cut;
        for (let n = 0; n < 20; n++) {
            const open = stillOpen(rest, '[{'[pair], ']}'[pair]);
            if (open === '') {
                break;
            }
            const counts = matches(pair === 0 ? opensIndex : opensOffset, open);
            marks = (counts ? ['[%', '{a:%'] : ['[ ', '{ '])[pair] + marks;
            rest = apply(stringSlice, rest, [0, -open.length]);
        }
    }
    return marks + apply(stringSlice, s, [-400]);
};
const isInSecondBody = ({ levels }) => {
    for (let i = 0; i < levels.length; i++) {
        const { opensHere: opened, word, wordIsQuoted } = levels[i];
        if (opened || (wordIsQuoted && opensHere(word ?? ''))) {
            return true;
        }
    }
    return false;
};
const refusalAt = (r, value, before, isMathAhead) => {
    const level = innermost(r);
    const { quote: open, word } = level;
    const hasNewline = matches(/\\n/, value);
    const isRead = !r.lost && r.body === undefined;
    if ((!isRead || open === '"') &&
        matches(/\\$(?:\\\\\\n)*$/, isRead ? word : before)) {
        return AFTER_DOLLAR;
    }
    if (!r.lost && isMath(level)) {
        return matches(plainNumber, value) ? undefined : NOT_SAFE_HERE;
    }
    if (!r.lost && r.body?.isCode && !matches(plainText, value)) {
        return IN_PROGRAM;
    }
    if (!r.lost && r.body !== undefined) {
        return endsBody(value, r.body) ||
            (r.body.expands && matches(/[$\\x60\\\\]/, value))
            ? NOT_SAFE_HERE
            : undefined;
    }
    const opensInner = word !== undefined &&
        (opensHere(word) ||
            matches(opensTest, word) ||
            matches(/\\$\\(\\(|\\$\\[/, word));
    if (!r.lost && open === '' && !opensInner) {
        return (hasNewline && (r.inComment || r.due !== undefined)) ||
            (matches(/[$\\x60\\\\\\n]/, value) && isInSecondBody(r))
            ? NOT_SAFE_HERE
            : undefined;
    }
    if (!r.lost &&
        open === '"' &&
        !matches(riskyStart, apply(replace, word, [closedQuotes, '$1']))) {
        return value !== '$' &&
            matches(/["$\\x60\\n\\r\\u2028\\u2029]|\\\\(?![A-Za-z0-9.])/, value)
            ? IN_OWN_QUOTES
            : undefined;
    }
    const mayEndBody = value !== '' &&
        has(r.joined, '<<') &&
        (has(r.joined, value + '\\n') || has(r.joined, value + "'"));
    if (!r.lost) {
        return matches(plainText, value) &&
            !mayEndBody &&
            (matches(bareNumber, value) ||
                !(matches(opensTest, word) || matches(/\\$\\(\\(|\\$\\[/, word))) &&
            !(matches(assigns, value) && matches(/\\(\\(|\\$\\[/, word))
            ? undefined
            : IN_OWN_QUOTES;
    }
    const isInIndex = matches(opensIndex, stillOpen(before, '[', ']')) ||
        matches(opensOffset, stillOpen(before, '{', '}'));
    return matches(isMathAhead || isInIndex ? bareNumber : plainText, value) &&
        !mayEndBody &&
        !has(value, ':F') &&
        !matches(takesNoValue, apply(replaceAll, before, ['\\\\\\n', '']))
        ? undefined
        : UNKNOWN_SYNTAX;
};
const checkPlaces = (parts, settings) => {
    let script = '';
    let shown = '';
    for (let i = 0; i < parts.length; i++) {
        const { kind, text } = parts[i];
        const own = kind === 'value' ? '%' : kind === 'listEnd' ? '' : text;
        script += own;
        shown += kind === 'raw' ? apply(padStart, '', [own.length, '?']) : own;
    }
    const unknownSyntax = () => UNKNOWN_SYNTAX +
        jsonStringify(apply(stringSlice, shown, [r.place < 8 ? 0 : r.place - 8, r.place + 16])) +
        AFTER_UNKNOWN_SYNTAX;
    const r = {
        levels: newList(),
        lost: powershell,
        script,
        joined: apply(replaceAll, script, ['\\\\\\n', '']) + '\\n',
        place: 0,
        readsAgain: false,
        expandsAgain: false,
        runsText: false,
        endedEarly: false,
        sawRunner: false,
        namesRunner: undefined,
        inComment: false,
        due: undefined,
        body: undefined,
        line: '',
        last: '\\n',
    };
    const tested = newList();
    r.levels[0] = newLevel('');
    let isMathAhead;
    let hereWords;
    let unread = '';
    for (let i = 0; i < parts.length; i++) {
        const part = parts[i];
        if (part.kind === 'script' || part.kind === 'raw') {
            unread += part.text;
        }
        else if (part.kind === 'listEnd') {
            if (!matches(/[<>&|;(]$/, unread)) {
                readOn(r, unread);
                unread = r.lost ? unread : '';
            }
            const { quote: open } = innermost(r);
            const isBare = !r.lost && r.body === undefined && open === '';
            if (!matches(isBare ? afterWords : afterQuotedWords, part.text)) {
                return [part, NOT_ONE_WORD];
            }
        }
        else if (!powershell) {
            readOn(r, unread);
            if (r.lost) {
                isMathAhead ??= mayDoMath(r);
                hereWords ??= apply(replace, apply(replace, r.joined, [/['"\\\\$]|<<</g, '']), [/<<-?[ \\t]*/g, '<<']);
                if (!matches(bareNumber, part.text) &&
                    (r.endedEarly || mayBeCommand(unread, hereWords))) {
                    return [part, unknownSyntax()];
                }
            }
            const why = refusalAt(r, part.text, unread, isMathAhead === true);
            if (why !== undefined) {
                return [part, why === UNKNOWN_SYNTAX ? unknownSyntax() : why];
            }
            unread = r.lost ? shortened(unread + '%') : '';
            r.place += r.lost ? 0 : 1;
            const level = innermost(r);
            if (level.test !== undefined) {
                tested[tested.length] = {
                    part,
                    level,
                    words: level.test,
                    at: level.test.length,
                };
            }
            if (r.body !== undefined) {
                r.line += '%';
            }
            else if (!r.inComment) {
                level.word = (level.word ?? '') + '\\0';
                level.wordIsQuoted = true;
                r.last = "'";
            }
        }
    }
    readOn(r, unread + '\\n');
    for (let i = 0; i < tested.length; i++) {
        const { part, level, words, at } = tested[i];
        if (matches(plainNumber, part.text)) {
            continue;
        }
        if (matches(numericTest, words[at - 1] ?? '') ||
            matches(numericTest, words[at + 1] ?? '')) {
            return [part, NOT_SAFE_HERE];
        }
        if (level.test === words && (isMathAhead ??= mayDoMath(r))) {
            return [part, unknownSyntax()];
        }
    }
    const unknown = r.lost ? unknownText(r) + '\\n' : '';
    let readsAgain = r.readsAgain || matches(/\\(\\(|\\[|\\$\\{|:F/, unknown);
    let expandsAgain = r.expandsAgain || matches(/>&(?![ \\t]*[\\w./-]+[ \\t\\n;&|)<>\\x60])/, unknown);
    for (let i = 0; r.lost && i < r.levels.length; i++) {
        const level = r.levels[i];
        readsAgain ||= isMath(level) || level.test !== undefined;
        expandsAgain ||= level.isBothStreams;
    }
    let runsText = r.runsText || matches(/@[PE]\\}|\\$\\{\\(|\\$\\{?[=^]*~/, unknown);
    if (has(unknown, '$')) {
        const lines = apply(split, r.joined, ['\\n']);
        for (let i = 0; i < lines.length; i++) {
            runsText ||=
                matches(opensExpandingBody, lines[i]) && namesRunner(lines[i]);
        }
    }
    let hasIndex = matches(/[^ \\t\\n;&|[]\\[|\\[[^ \\t\\n[]/, r.joined);
    let startsBracket = false;
    for (let i = 0; i < parts.length + settings.length; i++) {
        const { kind, text } = i < parts.length ? parts[i] : settings[i - parts.length];
        hasIndex ||=
            kind === 'value' &&
                (matches(/(?:^|[^ \\t\\n])\\[|\\[(?![\\w .,:/#@-]*\\])/, text) ||
                    matches(codedCharacter, text));
        startsBracket ||= kind === 'value' && matches(/^[({[]/, text);
    }
    for (let i = 0; !powershell && i < parts.length + settings.length; i++) {
        const part = i < parts.length ? parts[i] : settings[i - parts.length];
        const next = i + 1 < parts.length ? parts[i + 1].text : '';
        if (part.kind === 'value' &&
            ((readsAgain &&
                hasIndex &&
                (matches(/\\$(?![ \\t\\n|)0-9]|$)|\\x60|[<>]['"\\\\{(]/, part.text) ||
                    matches(codedCharacter, part.text) ||
                    (matches(/[$<>]$/, part.text) &&
                        (startsBracket || matches(/^[([]/, next))))) ||
                (expandsAgain && !matches(plainWords, part.text)) ||
                (runsText && !matches(plainText, part.text)))) {
            return [part, READ_AGAIN];
        }
    }
    return undefined;
};
const addPart = (soFar, kind, text) => {
    soFar.parts[soFar.parts.length] = {
        kind,
        text,
        index: soFar.index,
        path: soFar.path,
    };
};
const quoted = (v, soFar) => {
    const text = BuiltinString(v);
    addPart(soFar, 'value', text);
    if (soFar.brokeOut === undefined && !powershell) {
        soFar.breaksOut ??= checkFor(soFar.script, soFar.rest);
        soFar.brokeOut = soFar.breaksOut(text)
            ? apply(arrayAt, soFar.parts, [-1])
            : undefined;
    }
    soFar.shape = '%';
    soFar.script += '%';
    return quote(text);
};
const piece = (v, soFar, after) => {
    if (v === undefined || v === null) {
        return { why: v + ABSENT_ADVICE, path: '' };
    }
    if (typeof v === 'number' ||
        typeof v === 'bigint' ||
        typeof v === 'boolean') {
        soFar.shape = '%';
        const word = BuiltinString(v);
        soFar.script += word;
        addPart(soFar, 'raw', word);
        return word;
    }
    if (isArray(v)) {
        if (isListFromText(v)) {
            return { why: LIST_FROM_TEXT, path: '' };
        }
        const items = apply(arraySlice, v, []);
        if (items.length !== 1) {
            const lastQuote = apply(lastIndexOf, soFar.shape, ["'"]);
            const end = apply(stringSlice, soFar.shape, [
                lastQuote < 0 ? 0 : lastQuote,
            ]);
            if (matches(beforeTarget, end)) {
                return { why: items.length > 1 ? NOT_ONE_WORD : NO_TARGET, path: '' };
            }
        }
        if (items.length > 1 &&
            apply(regExpExec, beforeWords, [soFar.shape]) === null) {
            return { why: NOT_ONE_WORD, path: '' };
        }
        const { path } = soFar;
        let words = '';
        for (let i = 0; i < items.length; i++) {
            soFar.shape += i === 0 ? '' : ' ';
            soFar.script += i === 0 ? '' : ' ';
            addPart(soFar, 'script', i === 0 ? '' : ' ');
            soFar.path = path + '[' + i + ']';
            const word = piece(items[i], soFar, i + 1 < items.length ? '' : after);
            if (typeof word !== 'string') {
                return { why: word.why, path: '[' + i + ']' + word.path };
            }
            words += (i === 0 ? '' : ' ') + word;
        }
        soFar.path = path;
        if (items.length > 1) {
            addPart(soFar, 'listEnd', after);
        }
        return words;
    }
    if (v instanceof ShellOutput) {
        return quoted(apply(replace, v.stdout, [/\\n$/, '']), soFar);
    }
    if (typeof v === 'object' && hasOwn(v, 'raw')) {
        const { raw } = v;
        if (typeof raw === 'string') {
            soFar.shape += raw;
            soFar.script += raw;
            soFar.breaksOut = undefined;
            const inside = apply(replaceAll, apply(stringSlice, raw, [1, -1]), ["'\\\\''", "'"]);
            if (raw === posixQuote(inside)) {
                addPart(soFar, 'value', inside);
            }
            else {
                addPart(soFar, 'raw', raw);
            }
            return mayLeaveUnquoted(v) ? raw : { why: UNWRITTEN_RAW, path: '' };
        }
    }
    return quoted(v, soFar);
};
const lift = (s) => apply(replace, BuiltinString(s), [
    /\\\\\\\\|\\\\(\\$\\{|\`)/g,
    (m, g) => (g === undefined ? m : g),
]);
const rawOf = (strings) => {
    const raw = hasOwn(strings, 'raw')
        ? strings.raw
        : undefined;
    if (!isArray(raw) || raw.length !== strings.length) {
        return undefined;
    }
    for (let i = 0; i < raw.length; i++) {
        if (typeof raw[i] !== 'string') {
            return undefined;
        }
    }
    return raw;
};
const SHOWN_EACH_SIDE = 60;
const kindOf = (why) => why === NOT_SAFE_HERE || why === IN_PROGRAM || why === AFTER_DOLLAR
    ? 'place'
    : why === IN_OWN_QUOTES
        ? 'own_quotes'
        : why === NOT_ONE_WORD || why === NO_TARGET
            ? 'list'
            : has(why, UNKNOWN_SYNTAX)
                ? 'unknown_syntax'
                : why === READ_AGAIN
                    ? 'read_again'
                    : 'other';
const render = (strings, values) => {
    const raw = rawOf(strings);
    const text = (i) => raw === undefined ? BuiltinString(strings[i]) : lift(raw[i]);
    const refusal = (i, word) => {
        let before = text(0);
        for (let j = 1; j <= i; j++) {
            before += '\${}' + text(j);
        }
        let after = text(i + 1);
        for (let j = i + 2; j <= values.length; j++) {
            after += '\${}' + text(j);
        }
        const place = jsonStringify((before.length > SHOWN_EACH_SIDE ? '...' : '') +
            apply(stringSlice, before, [-SHOWN_EACH_SIDE]) +
            '\${?}' +
            apply(stringSlice, after, [0, SHOWN_EACH_SIDE]) +
            (after.length > SHOWN_EACH_SIDE ? '...' : ''));
        noteRefusedValue(kindOf(word.why), 'the \${?} in ' + place);
        return new BuiltinError('$ did not run this command: ' +
            (word.path === '' ? '' : 'item ' + word.path + ' of ') +
            '\${} value ' +
            (i + 1) +
            ' of ' +
            values.length +
            ' (the \${?} in ' +
            place +
            ') is ' +
            word.why);
    };
    let cmd = text(0);
    const soFar = {
        shape: cmd,
        script: cmd,
        rest: '',
        breaksOut: undefined,
        brokeOut: undefined,
        parts: newList(),
        index: 0,
        path: '',
    };
    addPart(soFar, 'script', cmd);
    for (let i = 0; i < values.length; i++) {
        const next = text(i + 1);
        soFar.rest = next;
        soFar.breaksOut = undefined;
        soFar.index = i;
        const word = piece(values[i], soFar, i + 1 < values.length ? next + '%' : next);
        if (typeof word !== 'string') {
            throw refusal(i, word);
        }
        cmd += word + next;
        soFar.shape += next;
        soFar.script += next;
        addPart(soFar, 'script', next);
    }
    const refused = values.length === 0 || placeCheckIsOff()
        ? undefined
        : (checkPlaces(soFar.parts, newList()) ??
            (soFar.brokeOut && [soFar.brokeOut, NOT_SAFE_HERE]));
    if (refused !== undefined) {
        throw refusal(refused[0].index, { why: refused[1], path: refused[0].path });
    }
    return { cmd, parts: soFar.parts };
};
const start = (raw, command, timeout, parts) => {
    let nothrow = false;
    let ms;
    let cwd;
    let uncalled = 0;
    let env;
    let wantsWhole = false;
    let asked = false;
    let whole;
    let wholeSign;
    const p = (async () => {
        await undefined;
        if (uncalled > 0) {
            noteRefusedValue('other', 'modifier');
            throw new BuiltinError('$ did not run this command: a modifier such as .cwd() or .env() was read but not called before the start, as when its argument throws or is awaited. Put the value in a variable before the $ call, and call the modifier directly.');
        }
        let cmd = BuiltinString(command);
        const written = cmd;
        asked = wantsWhole;
        if (parts.length === 0) {
            parts[0] = { kind: 'raw', text: cmd, index: 0, path: '' };
        }
        const settings = newList();
        const quoteSetting = (value) => {
            const text = BuiltinString(value);
            settings[settings.length] = { kind: 'value', text, index: 0, path: '' };
            return quote(text);
        };
        if (env !== undefined) {
            const names = keys(env);
            for (let i = 0; i < names.length; i++) {
                if (apply(regExpExec, envKeyPattern, [names[i]]) === null) {
                    if (typeof env === 'string' || isArray(env)) {
                        throw new BuiltinError('$ did not run this command: .env() takes an object of variable names and values, and this call gave it ' +
                            (isArray(env) ? 'an array' : 'a string') +
                            '. Pass an object like { NAME: "value" }.');
                    }
                    const codePoint = apply(codePointAt, names[i], [79]);
                    const end = codePoint !== undefined && codePoint > 0xffff ? 79 : 80;
                    const shown = names[i].length > 80
                        ? apply(stringSlice, names[i], [0, end]) + '...'
                        : names[i];
                    throw new BuiltinError('$ did not run this command: the .env() key ' +
                        jsonStringify(shown) +
                        ' is not a shell variable name (ASCII letters, digits and underscores, not starting with a digit). $ writes each key into the command unquoted, so a key like this could change the command. Rename the key.');
                }
            }
            if (names.length > 0) {
                cmd = powershell
                    ? apply(join, apply(map, names, [
                        (k) => '$env:' + k + ' = ' + quote(env[k]) + ';',
                    ]), [' ']) +
                        ' ' +
                        cmd
                    : 'export ' +
                        apply(join, apply(map, names, [
                            (k) => k + '=' + quoteSetting(env[k]),
                        ]), [' ']) +
                        '; ' +
                        cmd;
            }
        }
        if (cwd !== undefined) {
            cmd =
                (powershell
                    ? 'Set-Location -LiteralPath ' + quote(cwd) + ' -ErrorAction Stop; '
                    : 'cd ' + quoteSetting(cwd) + ' && ') + cmd;
        }
        if (settings.length > 0 &&
            !placeCheckIsOff() &&
            checkPlaces(parts, settings) !== undefined) {
            noteRefusedValue('read_again', 'a value of .env() or .cwd()');
            throw new BuiltinError('$ did not run this command: a value of .env() or .cwd() is ' +
                READ_AGAIN);
        }
        const record = recordOf(await raw(cmd, ms !== undefined ? ms : timeout, cwd, asked, written));
        const out = new ShellOutput(record);
        const saved = savedEntryOf(record);
        if (saved !== undefined) {
            apply(savedSet, savedOutputs, [out, saved]);
        }
        const partialId = hasOwn(record, 'partialId') ? record.partialId : undefined;
        if (typeof partialId === 'number') {
            apply(savedSet, partialIds, [out, partialId]);
        }
        const text = hasOwn(record, 'wholeText') ? record.wholeText : undefined;
        if (typeof text === 'string') {
            whole = { text, capped: record.wholeTextCapped === true };
        }
        wholeSign = whole === undefined ? out.whole : !whole.capped;
        if (out.exitCode !== 0 &&
            !nothrow &&
            out.running === undefined &&
            out.note === undefined) {
            throw new ShellError(out);
        }
        return out;
    })();
    apply(promiseThen, p, [undefined, noop]);
    const chain = (name, f) => defineProperty(p, name, {
        get: () => {
            let owed = f.length;
            uncalled += owed;
            return (...a) => {
                f(...a);
                uncalled -= owed;
                owed = 0;
                return p;
            };
        },
    });
    chain('nothrow', () => {
        nothrow = true;
    });
    chain('throws', (b) => {
        nothrow = !b;
    });
    chain('quiet', () => { });
    chain('timeout', (n) => {
        ms = n;
    });
    chain('cwd', (d) => {
        cwd = BuiltinString(d);
    });
    chain('env', (e) => {
        env = e;
    });
    defineProperty(p, 'whole', { get: () => wholeSign, configurable: true });
    const read = (name, out) => {
        if (whole === undefined && !asked) {
            return out[name]();
        }
        if (whole !== undefined && whole.capped) {
            note(out, name, true);
        }
        const text = whole !== undefined ? whole.text : stdoutOf(out, name, true);
        return name === 'text'
            ? text
            : name === 'lines'
                ? apply(split, text, ['\\n'])
                : parse(text, whole !== undefined ? !whole.capped : out.truncated !== true);
    };
    const reader = (name) => defineProperty(p, name, {
        value: () => {
            wantsWhole = true;
            const result = apply(promiseThen, p, [
                (o) => read(name, o),
            ]);
            apply(promiseThen, result, [undefined, noop]);
            return result;
        },
    });
    reader('text');
    reader('lines');
    reader('json');
    return p;
};
function $(first, ...values) {
    if (isArray(first) && hasOwn(first, 'raw')) {
        const { cmd, parts } = render(first, values);
        return start(rawSh, cmd, undefined, parts);
    }
    return start(rawSh, first, values[0], newList());
}
defineProperty($, 'escape', { value: (s) => quote(s) });
defineProperty($, 'ShellError', { value: ShellError });
return { $, ShellOutput, ShellError, preview }
}
