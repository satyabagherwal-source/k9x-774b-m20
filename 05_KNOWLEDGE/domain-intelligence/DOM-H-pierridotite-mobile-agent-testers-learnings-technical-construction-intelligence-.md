# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: pierridotite-mobile-agent-testers-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite-mobile-agent-testers-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T10:01:11.601Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pierridotite-mobile-agent-testers-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite-mobile-agent-testers-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T10:01:11.601Z`  
> **Learning ID**: `LEARN-EVO-pierridotite-mobile-agent-testers-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pierridotite-mobile-agent-testers-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pierridotite-mobile-agent-testers-learnings.md`  
> **Source**: github ([https://github.com/pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers))  
> **Source Version**: `5ade1d31`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T10:01:03.220Z  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): pierridotite/mobile-agent-testers

> **Canonical Artifact**: `07_PROJECT_LEARNING/pierridotite-mobile-agent-testers-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T09:52:33.849Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pierridotite/mobile-agent-testers`
- **Description**: AI testers that use your mobile app like real users. 20 Claude Code agents on 20 iOS and Android phones, in parallel, on GitHub Actions. They report broken flows, translation, layout and accessibility bugs.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 5255 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `scripts/device_state.py`
```
"""What the phone showed and did around one replay, in words that hold no text of the app.

replay_set.py asks after every replay how long the app took to show its first screen. When a
replay does not give what its trace recorded, it also asks what kind of window was in front,
whether the app was still running, whether the system saw a window that does not respond or a
crash of the app, and how busy the phone and the runner were. When it stopped at a step or a
check that looks for an element, it also asks whether the keyboard was open, whether the name of
that element is on the screen, and what is now where the element was when the agent tapped it.
A protocol that counts unstable replays must give their cause: these are causes, with no text of
the app. The system log, the list of windows and the screen tree are read here and never copied.
"""
import json
import os
import re
from pathlib import Path

import ecr_trace
import fixtures

FOCUS = re.compile(r"mCurrentFocus=Window\{\S+ \S+ ([^}\n]*)\}")
DISPLAYED = re.compile(r"Displayed ([\w.]+)/\S*?(?: for user \d+)?: \+(?:(\d+)s)?(\d+)ms")
NOT_RESPONDING = re.compile(r"ANR in ([\w.:]+)")
CRASHED = re.compile(r"Process: ([\w.:]+), PID: \d+")
STOPPED = re.compile(r"Force stopping ([\w.]+) appid=\d+ user=-?\d+: ([^\n]*)")   # `pm clear` says "clear data"
LAUNCHED = re.compile(r"START u\d+ \{[^}\n]*cmp=([\w.]+)/")
APP_ID = re.compile(r"[A-Za-z0-9._]{1,200}")
TREE = "/data/local/tmp/ecr-state.xml"   # out of the shared storage: the next replay would see it in a file picker
DRIVERS = ("dev.mobile.maestro", "dev.mobile.maestro.test")   # what Maestro leaves on the phone
NEAR = 24   # pixels: an element whose sides moved less than this has the same place and size


def fresh_start(run, env, app_id):
    """Stops the app and clears its data, before a replay whose trace asks for a fresh state. True when the phone said Success.

    Maestro clears and stops the app itself at the first step of such a trace, yet a replay can find the app
    still on the screen where the replay before it ended, with no start in the log. Replays that follow each
    other on one phone must start as separate runs of a CI would: the harness makes sure of it.
    """
    if not app_id or not APP_ID.fullmatch(app_id):
        return False
    run(["adb", "shell", "am", "force-stop", app_id], None, env, 30)
    code, out = run(["adb", "shell", "pm", "clear", app_id], None, env, 60)
    if code != 0 or "Success" not in (out or ""):
        return False
    put_back(run, env, app_id)
    return True


def put_back(run, env, app_id):
    """The Android state of the app's fixture (scripts/fixtures.py): clearing the data took the permissions with it."""
    fixture = fixture_of(app_id)
    if fixture:
        fixtures.run_all(fixtures.android_commands(fixture, app_id, "state"), lambda command: run(command, None, env, 60))


def fixture_of(app_id):
    """The fixture of this app, or None. An invalid file stopped the run before any replay (run_agent.sh)."""
    try:
        return fixtures.find(app_id)
    except fixtures.Invalid:
        return None


def keep_state(trace_path, app_id, out):
    """The trace to replay. With a fixture for this app, a copy whose first step no longer clears the data: the harness
    just did, then put the fixture back, and a second clearing by the replay would take it away. Else the trace itself."""
    if not fixture_of(app_id):
        return trace_path
    trace = json.loads(Path(trace_path).read_text(encoding="utf-8"))
    trace["steps"][0]["action"].pop("clearState", None)
    copy = Path(out) / f".fixture-{Path(trace_path).name}"
    ecr_trace._write_text_atomic(copy, json.dumps(trace, ensure_ascii=False) + "\n")
    return copy


def phone_time(run, env):
    """Seconds since 1970 on the phone: the log is read from there after the replay. None when the phone does not answer."""
    code, out = run(["adb", "shell", "date", "+%s"], None, env, 20)
    found = re.search(r"\b\d{9,11}\b", out or "") if code == 0 else None
    return found.group(0) if found else None


def app_starts(log, app_id):
    """Seconds the app took to show its first screen, once for each start the system logged."""
    return [round(int(m.group(2) or 0) + int(m.group(3)) / 1000, 1) for m in DISPLAYED.finditer(log or "") if m.group(1) == app_id]


def in_front(windows, app_id):
    """The kind of window in front, never its title."""
    found = FOCUS.search(windows or "")
    title = found.group(1).strip() if found else ""
    if title in ("", "null"):
        return "no window"
    if "Not Responding" in title:
        return "a window that does not respond, of the app" if app_id in title else "a window that does not respond, of the system"
    if app_id in title:
        return "the app"
    if "launcher" in title.lower():
        return "the home screen"
    if "InputMethod" in title:
        return "the keyboard"
    return "another window of the system"


def load(run, env):
    """(phone, runner): the load average over one minute, or None where it could not be read."""
    code, out = run(["adb", "shell", "cat", "/proc/loadavg"], None, env, 20)
    phone = re.match(r"\s*(\d+(?:\.\d+)?)\s", out or "") if code == 0 else None
    try:
        runner = round(os.getloadavg()[0], 1)
    except (OSError, AttributeError):
        runner = None
    return (round(float(phone.group(1)), 1) if phone else None), runner


def process_age(run, env, pid):
    """Seconds since the process `pid` started on the phone, or None."""
    if not re.fullmatch(r"\d{1,7}", pid or ""):
        return None
    code, out = run(["adb", "shell", "cat", "/proc/uptime", f"/proc/{pid}/stat"], None, env, 20)
    lines = (out or "").splitlines() if code == 0 else []
    try:
        uptime = float(lines[0].split()[0])
        started = int(lines[1].rsplit(")", 1)[1].split()[19]) / 100   # field 22, in ticks of 1/100 s
    except (IndexError, ValueError):
        return None
    return max(0, round(uptime - started))


def keyboard_shown(run, env):
    """True when the phone shows its keyboard, False when it does not, None when it does not say."""
    code, out = run(["adb", "shell", "dumpsys", "input_method"], None, env, 20)
    found = re.search(r"mInputShown=(true|false)", out or "") if code == 0 else None
    return found.group(1) == "true" if found else None


def screen_tree(run, env):
    """The elements on the screen now (ecr_trace.read_tree), or None. They hold texts of the app: never printed."""
    for attempt in (1, 2):
        run(["adb", "shell", f"rm -f {TREE}; uiautomator dump {TREE}"], None, env, 30)
        code, xml = run(["adb", "exec-out", "cat", TREE], None, env, 20)
        if code == 0 and (xml or "").lstrip().startswith("<?xml"):
            root = ecr_trace.parse_xml_bytes(xml.encode("utf-8"))
            if root is not None:
                return ecr_trace.read_tree(root)
        if attempt == 1:   # Maestro's driver can still hold what reads the screen: stop it, then once more
            for package in DRIVERS:
                run(["adb", "shell", "am", "force-stop", package], None, env, 20)
    return None


def looked_for(step, divergence):
    """(what the step or the check of a stop looked for, where it was when explored) or (None, None).
    The first is a selector of the trace format ({"text": ...}, {"id": ...}, {"point": ...})."""
    if not isinstance(step, dict):
        return None, None
    if (divergence or {}).get("oracleId"):
        check = next((c.get("check") for c in step.get("checkpoints") or [] if isinstance(c, dict) and c.get("id") == divergence["oracleId"]), None)
        target = check.get("target") if isinstance(check, dict) else None
        return (target, None) if isinstance(target, dict) else (None, None)
    action = step.get("action") if isinstance(step.get("action"), dict) else {}
    target = action.get("target")
    return (target, step.get("evidence")) if isinstance(target, dict) else (None, None)


def squeezed(text):
    return re.sub(r"\s+", "", text).casefold()


def _is_int(value):
    return isinstance(value, int) and not isinstance(value, bool)


def where_is(nodes, target, evidence, values):
    """Where an element the replay did not find stands on the screen now, in words of this script only.
    name (a name, a typed text or an id): "on the screen", "on the screen, written differently" (case or
    spaces), "on the screen fewer times than the trace counts", "its name is part of a longer name on the
    screen", "not on the screen". place, from where the element was when the agent tapped it: "an element of
    the same size with the same name", "... with another name", "... with no name", "a smaller or larger
    element", "nothing"."""
    facts, name = {}, ""
    idx = target.get("index")
    if "text" in target:
        name = target["text"]
        name = str((values or {}).get(str(name.get("param")), "")) if isinstance(name, dict) else str(name)
        names = [n for node in nodes for n in node["names"]]
        if name in names and _is_int(idx) and idx >= 0 and len(ecr_trace.found_by(nodes, "text", name)) <= idx:
            facts["name"] = "on the screen fewer times than the trace counts"
        elif name:
            facts["name"] = ("on the screen" if name in names
                             else "on the screen, written differently" if squeezed(name) in {squeezed(n) for n in names}
                             else "its name is part of a longer name on the screen" if any(name in n for n in names) else "not on the screen")
    elif "id" in target:
        ident = str(target["id"])
        matches = ecr_trace.found_by(nodes, "id", ident)
        if matches and _is_int(idx) and idx >= 0 and len(matches) <= idx:
            facts["name"] = "on the screen fewer times than the trace counts"
        else:
            facts["name"] = "on the screen" if matches else "not on the screen"
    box = (evidence or {}).get("bounds")
    if isinstance(box, list)
```

### Core Architecture Module: `scripts/score_demo.py`
```
"""Which of the demo app's 11 deliberate bugs (demo-app/BUGS.md) the testers reported.

Usage: python3 scripts/score_demo.py runs/<run id>              each tester, then all of them together
       python3 scripts/score_demo.py results/<persona> --one    one tester, on the runner

Run it after a change of the brief, the prompt, the tools or the model: the app never changes, so
the score says if the testers got better or worse. scripts/{android,ios}/run_agent.sh print the
line of each tester of the demo app in the public log: bug numbers and counts, never a title.

A report counts for a bug when its title has the words of that bug (WORDS). No model reads it: a
report written in unusual words is missed, so read the reports before you say that a bug was not
found. One report can count for several bugs.
"""
import json
import re
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent))
import summarize  # noqa: E402

APP_ID = "com.example.tinytodo"
# For each bug, patterns that must all be in the title
WORDS = {
    1: (r"e-?mail|address", r"reject|refus|not accept|n't accept|invalid|valid|fail|block|\+|\bplus\b|sub-?domain|capital|upper-?case"),
    2: (r"something went wrong|(generic|vague|unhelpful|unclear|useless|same|uninformative|non-?specific)\b.*\b(error|message)|error.*(no (reason|detail|explanation)|not (say|explain|tell)|n't (say|explain|tell)|without|vague|generic|unhelpful)",),
    3: (r"password", r"rule|requirement|minimum|length|\b8\b|eight|short|hint|character"),
    4: (r"keyboard", r"hid|cover|behind|obscur|overlap|block|under|reach"),
    5: (r"search|filter", r"case|capital|upper-?case|lower-?case"),
    6: (r"\b(empty|blank|nameless|whitespace)\b", r"\btasks?\b|\bitems?\b|\btodos?\b", r"\badd|creat|accept|allow|sav|submit|insert|possible"),
    7: (r"header|title|greeting|heading|\bhi\b", r"cut|clip|truncat|crop|overflow|fixed|overlap|half|partly|partially"),
    8: (r"\b1 tasks\b|plural|singular|\bone task\b|grammar",),
    9: (r"empty.state|no[- ]results?|no (message|feedback|explanation).*(search|list|empty)|(search|list|screen).*\b(blank|nothing|empty)\b|\b(blank|empty)\b.*\b(list|screen|search|results?)\b",),
    10: (r"task|text|title|item|list|dark", r"dark|contrast|black", r"contrast|unreadable|illegible|invisible|readable|legible|see|dark (text|grey|gray)|black on"),
    11: (r"delet|remov|['\"“‘]?\bx\b['\"”’]?", r"confirm|undo|small|tiny|target|touch|\d+ ?(dp|pt|px)|accident|warning|size"),
}
WORDS = {bug: [re.compile(p, re.I) for p in patterns] for bug, patterns in WORDS.items()}


def bugs_in(title):
    return {bug for bug, patterns in WORDS.items() if all(p.search(title) for p in patterns)}


def said(name, titles):
    found = set().union(*map(bugs_in, titles)) if titles else set()
    others = sum(not bugs_in(t) for t in titles)
    return (f"{name}: {len(found)} of {len(WORDS)} ({', '.join(map(str, sorted(found))) or 'none'}), "
            f"{len(titles)} reports, {others} about something else")


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if len(args) not in (1, 2) or args[1:] not in ([], ["--one"]):
        sys.exit(__doc__)
    folder = Path(args[0])
    if args[1:]:
        try:
            data = json.loads((folder / "findings.json").read_text(encoding="utf-8"))
        except (OSError, ValueError):
            data = None
        issues = data.get("issues") if isinstance(data, dict) else None
        titles = [summarize.text(i.get("title")) for i in issues if isinstance(i, dict)] if isinstance(issues, list) else []
        print("demo score: " + said(re.sub(r"[^\w.-]", "", folder.name), titles))
        return
    findings, _ = summarize.load(folder)
    for persona in sorted({f["persona"] for f in findings}):
        print(said(persona, [f["title"] for f in findings if f["persona"] == persona]))
    print(said("together", [f["title"] for f in findings]))


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `dashboard/app.js`
```
// The map of an app's screens, with the paths of the testers on it. No framework, no build step.
// Every value read from a run is put in the page as text, never as HTML.
"use strict";

const $ = (sel, root = document) => root.querySelector(sel);
function h(tag, attrs = {}, ...kids) {
  const el = document.createElement(tag);
  for (const [k, v] of Object.entries(attrs)) {
    if (v === undefined || v === null || v === false) continue;
    if (k === "class") el.className = v;
    else if (k === "style") el.style.cssText = v;
    else if (k.startsWith("on")) el.addEventListener(k.slice(2), v);
    else el.setAttribute(k, v === true ? "" : v);
  }
  for (const kid of kids.flat()) if (kid !== null && kid !== undefined && kid !== false) el.append(kid instanceof Node ? kid : String(kid));
  return el;
}
const svgEl = (tag, attrs = {}) => {
  const el = document.createElementNS("http://www.w3.org/2000/svg", tag);
  for (const [k, v] of Object.entries(attrs)) el.setAttribute(k, v);
  return el;
};
const clone = (v) => JSON.parse(JSON.stringify(v));

const isParam = (v) => v !== null && typeof v === "object" && !Array.isArray(v) && Object.keys(v).length === 1 && typeof v.param === "string";

function describeSelector(sel) {
  if (!sel) return "?";
  const idx = Number.isInteger(sel.index) ? ` #${sel.index + 1}` : "";
  if ("text" in sel) return (isParam(sel.text) ? `‹${sel.text.param}›` : `“${sel.text || "…"}”`) + idx;
  if ("id" in sel) return `#${String(sel.id).split("/").pop()}${idx}`;
  if ("point" in sel) return `point ${sel.point}`;
  return "?";
}

function describe(a) {
  switch (a.kind) {
    case "launchApp": return a.clearState ? "Launch app (clean)" : "Launch app";
    case "tapOn": return `Tap ${describeSelector(a.target)}`;
    case "longPressOn": return `Long press ${describeSelector(a.target)}`;
    case "inputText": return `Type ${isParam(a.text) ? `‹${a.text.param}›` : `“${a.text}”`}`;
    case "eraseText": return a.characters ? `Erase ${a.characters} chars` : "Erase text";
    case "pressKey": return a.key === "Back" ? "Back" : `Key ${a.key}`;
    case "swipe": return `Swipe ${String(a.direction).toLowerCase()}`;
    case "scrollUntilVisible": return `Scroll to ${describeSelector(a.target)}`;
    case "hideKeyboard": return "Hide keyboard";
    default: return a.kind;
  }
}

// ---------- Maestro flow, compiled in the page ----------
// Mirrors compileToMaestro of ECR's packages/adapter-maestro, to preview the flow and its
// source map. The authoritative compile is `ecr compile` (button "Compile with ECR").


// ---------- state: the run, the comments (trace.notes.json) and the checks (trace.json) of each tester ----------

const S = { data: null, notes: {}, traces: {}, saved: {}, savedTraces: {}, undo: [], redo: [], picking: null, mapSel: null, mapShot: null, mapHeat: "taps", mapPan: null, mapPath: null, mapDevice: null, mapDragged: false };
const persona = (key) => S.data.personas.find((p) => p.key === key);
const traceOf = (key) => S.traces[key] || persona(key).trace;
/** The trace of a tester, ready to take checks. Only checks are ever added: actions stay as explored. */
function editTrace(key) {
  if (!S.traces[key]) S.traces[key] = clone(persona(key).trace);
  if (!(key in S.savedTraces)) S.savedTraces[key] = JSON.stringify(persona(key).trace);
  return S.traces[key];
}
function notesOf(key) {
  if (!S.notes[key]) {
    const n = persona(key).notes;
    const notes = n && typeof n === "object" ? clone(n) : {};
    notes.screens = notes.screens && typeof notes.screens === "object" ? notes.screens : {};
    S.notes[key] = notes;
    if (!(key in S.saved)) S.saved[key] = JSON.stringify(notes);
  }
  return S.notes[key];
}
const dirtyNotes = () => Object.keys(S.notes).filter((k) => JSON.stringify(S.notes[k]) !== S.saved[k]);
const dirtyTraces = () => Object.keys(S.traces).filter((k) => JSON.stringify(S.traces[k]) !== S.savedTraces[k]);
const dirtyKeys = () => [...new Set([...dirtyNotes(), ...dirtyTraces()])];
const snapshot = () => JSON.stringify({ notes: S.notes, traces: S.traces });

function edit(fn) {
  S.undo.push(snapshot()); S.redo = [];
  if (S.undo.length > 200) S.undo.shift();
  fn();
  render();
}
function undoRedo(from, to) {
  if (!S[from].length) return;
  S[to].push(snapshot());
  const back = JSON.parse(S[from].pop());
  S.notes = back.notes; S.traces = back.traces;
  render();
}

// ---------- checks: what must be on a screen, or must not ----------
// A check becomes an oracle of the step that led to the screen (ecr.trace/0 checkpoints).
// "Known bug" records it as observed failed: the compiled flow is red until the bug is fixed.

/** The step after which a screenshot is shown: the one before the step taken from it, or the last step. */
function stepBefore(key, nn) {
  const t = traceOf(key);
  if (t.evidence && t.evidence.lastScreen === nn) return t.steps.length - 1;
  const i = t.steps.findIndex((st) => st.evidence && st.evidence.screen === nn);
  return i > 0 ? i - 1 : i;
}
/** A check names an element by its name, else by its id, never by a position or an index:
 * "visible" holds when any element with that name is on the screen, "not visible" when none is.
 * So it needs no count of elements that share a name, which a replay may count differently. */
function elementSelector(el) {
  if (el.label && !el.label.includes("${") && el.label.length <= 80 && !el.label.includes("\n") && el.label === el.label.trim()) return { text: el.label };
  if (el.id) return { id: el.id };
  return null;
}
const sharedName = (el, elements, target) => elements.filter((e) => ("text" in target ? e.label === target.text : e.id === target.id)).length > 1;
/** The human time the evaluation protocol of ECR measures: seconds from "Add a check" to the check, and how many. */
function countEffort(key, started) {
  const notes = notesOf(key);
  const e = notes.effort && typeof notes.effort === "object" ? notes.effort : { checkSeconds: 0, checksAdded: 0 };
  e.checkSeconds = Math.round((e.checkSeconds || 0) + Math.min(900, Math.max(0, (Date.now() - started) / 1000)));
  e.checksAdded = (e.checksAdded || 0) + 1;
  notes.effort = e;
}
function addCheck(key, nn, target, kind, bug, started) {
  edit(() => {
    countEffort(key, started);
    const t = editTrace(key);
    const step = t.steps[stepBefore(key, nn)];
    step.checkpoints = step.checkpoints || [];
    const used = new Set(t.steps.flatMap((st) => (st.checkpoints || []).map((o) => o.id)));
    let k = 1; while (used.has(`${step.id}-check${k}`)) k++;
    step.checkpoints.push({ id: `${step.id}-check${k}`, check: { kind, target }, ...(bug ? { observed: "failed" } : {}) });
  });
}
/** Checks of every tester on the screenshots of a screen. */
function checksOn(n) {
  const out = [], seen = new Set();
  for (const v of n.visits) {
    const i = stepBefore(v.key, v.nn);
    if (i < 0 || seen.has(`${v.key}#${i}`)) continue;
    seen.add(`${v.key}#${i}`);
    (traceOf(v.key).steps[i].checkpoints || []).forEach((o, j) => out.push({ o, j, i, key: v.key }));
  }
  return out;
}
const describeCheck = (o) => `${o.check.kind === "visible" ? "Must be visible" : "Must not be visible"}: ${describeSelector(o.check.target)}`;

// ---------- screens and taps ----------

const screenInfo = (nn, key) => (nn ? persona(key).screens[nn] : null);
const screenUrl = (key, nn) => {
  const s = screenInfo(nn, key);
  if (!s) return null;
  return s.url || `api/screen?persona=${encodeURIComponent(key)}&name=${encodeURIComponent(s.file)}&t=${encodeURIComponent(TOKEN)}`;
};
const groupTitle = (g) => (g && S.data.groups[g] && S.data.groups[g].title) || "";
/** The name of a screen: the name of its card (shared by most testers), else the screenshot's own title. */
const screenTitle = (info, nn) => (info && (groupTitle(info.group) || info.title)) || `Screen ${nn}`;

/** Taps and swipes on every screenshot of a group, in [0, 1] of the screen. */
function heatPoints(group, keys) {
  const pts = [];
  for (const key of keys) {
    const trace = traceOf(key);
    for (const step of trace.steps) {
      const ev = step.evidence;
      if (!ev || !ev.screen || !Array.isArray(ev.size)) continue;
      const s = screenInfo(ev.screen, key);
      if (!s || s.group !== group) continue;
      const [w, hgt] = ev.size;
      if (Array.isArray(ev.point)) pts.push({ x: ev.point[0] / w, y: ev.point[1] / hgt, key, weight: 1 });
      if (Array.isArray(ev.from) && Array.isArray(ev.to)) {
        for (let t = 0; t <= 1; t += 0.2) pts.push({ x: (ev.from[0] + (ev.to[0] - ev.from[0]) * t) / w, y: (ev.from[1] + (ev.to[1] - ev.from[1]) * t) / hgt, key, weight: 0.35 });
      }
    }
  }
  return pts;
}

// ---------- rendering ----------

// ---------- rendering ----------

// ---------- one screen in other forms: the merges made by hand or by Claude, kept in trace.notes.json ----------
// notes.sameAs = {NN: {key, nn, by}}: this screenshot shows the same screen as screenshot nn of tester key,
// in another language, text size, device or platform. The map shows one card; traces never change.

/** Applies every merge to the groups the server made, which stay in groups0 so a merge can be undone. */
function applyMerges() {
  if (!S.data.groups0) {
    S.data.groups0 = S.data.groups;
    for (const p of S.data.personas) for (const s of Object.values(p.screens)) s.group0 = s.group;
  }
  const order = Object.keys(S.data.groups0);
  const parent = {};
  const find = (g) => { while (parent[g]) g = parent[g]; return g; };
  for (const p of S.data.personas) {
    for (const [nn, to] of Object.entries(notesOf(p.key).sameAs || {})) {
      const a = p.screens[nn], o = to && persona(to.key), b = o && o.screens[to.nn];
      if (!a || !b) continue;
      const [ra, rb] = [find(a.group0), find(b.group0)].sort((x, y) => order.indexOf(x) - order.indexOf(y));
      if (ra !== rb) parent[rb] = ra;   // the group seen first keeps its name
    }
  }
  const groups = {};
  for (const g of order) {
    const r = find(g), from
```

### Core Architecture Module: `demo-app/App.js`
```
// Tiny Todo: a demo app for agent testers. It contains DELIBERATE bugs
// (listed in BUGS.md) so you can check how many the agents find.
// Do not fix them here: they are the benchmark.
import { useState } from 'react';
import { StatusBar } from 'expo-status-bar';
import { FlatList, Pressable, StyleSheet, Text, TextInput, View, useColorScheme } from 'react-native';

const SEED = ['Buy apples', 'Call the plumber', 'Pay the rent', 'Book the dentist'];

function SignUp({ onDone, dark }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const submit = () => {
    // BUG 1: rejects "+", capitals and sub-domains (name+tag@mail.example.com)
    if (!/^[a-z0-9.]+@[a-z0-9]+\.[a-z]+$/.test(email)) {
      setError('Something went wrong'); // BUG 2: says nothing useful
      return;
    }
    // BUG 3: the 8-character rule is only revealed after a failure, with the same vague message
    if (password.length < 8) {
      setError('Something went wrong');
      return;
    }
    onDone(name.trim() || 'friend');
  };

  return (
    // BUG 4: no KeyboardAvoidingView: on small iPhones the keyboard hides "Continue"
    <View style={[styles.screen, dark && styles.screenDark]}>
      <Text style={styles.title}>Create your account</Text>
      <TextInput style={styles.input} placeholder="Name" value={name} onChangeText={setName} />
      <TextInput style={styles.input} placeholder="Email" value={email} onChangeText={setEmail}
        autoCapitalize="none" keyboardType="email-address" />
      <TextInput style={styles.input} placeholder="Password" value={password} onChangeText={setPassword} secureTextEntry />
      {error ? <Text style={styles.error}>{error}</Text> : null}
      <Pressable style={styles.continue} onPress={submit} accessibilityRole="button">
        <Text style={styles.continueText}>Continue</Text>
      </Pressable>
    </View>
  );
}

function Home({ name, dark }) {
  const [tasks, setTasks] = useState(SEED.map((title, i) => ({ id: String(i), title })));
  const [draft, setDraft] = useState('');
  const [query, setQuery] = useState('');

  // BUG 5: case-sensitive search ("Apples" finds nothing)
  const shown = tasks.filter((t) => t.title.includes(query));
  const add = () => {
    // BUG 6: empty tasks are accepted
    setTasks([...tasks, { id: String(Date.now()), title: draft }]);
    setDraft('');
  };

  return (
    <View style={[styles.screen, dark && styles.screenDark]}>
      {/* BUG 7: fixed-height header, cut with large text sizes */}
      <View style={styles.header}>
        <Text style={styles.title}>Hi {name}, here are your tasks for today and tomorrow</Text>
      </View>
      {/* BUG 8: "1 tasks" */}
      <Text style={styles.count}>{shown.length} tasks</Text>
      <TextInput style={styles.input} placeholder="Search" value={query} onChangeText={setQuery} />
      <View style={styles.row}>
        <TextInput style={[styles.input, { flex: 1 }]} placeholder="New task" value={draft} onChangeText={setDraft} />
        <Pressable style={styles.add} onPress={add} accessibilityRole="button">
          <Text style={styles.continueText}>Add</Text>
        </Pressable>
      </View>
      {/* BUG 9: no empty state when the list or the search is empty */}
      <FlatList
        data={shown}
        keyExtractor={(t) => t.id}
        renderItem={({ item }) => (
          <View style={styles.task}>
            {/* BUG 10: hard-coded dark text, unreadable in dark mode */}
            <Text style={styles.taskText}>{item.title}</Text>
            {/* BUG 11: 12-pt delete target, no confirmation, no undo */}
            <Text style={styles.delete} onPress={() => setTasks(tasks.filter((t) => t.id !== item.id))}>x</Text>
          </View>
        )}
      />
    </View>
  );
}

export default function App() {
  const dark = useColorScheme() === 'dark';
  const [name, setName] = useState(null);
  return (
    <>
      <StatusBar style={dark ? 'light' : 'dark'} />
      {name ? <Home name={name} dark={dark} /> : <SignUp onDone={setName} dark={dark} />}
    </>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: '#fafaf7', paddingTop: 64, paddingHorizontal: 20 },
  screenDark: { backgroundColor: '#111' },
  title: { fontSize: 24, fontWeight: '600', color: '#888', marginBottom: 16 },
  header: { height: 64, overflow: 'hidden' },
  input: { borderWidth: 1, borderColor: '#ccc', borderRadius: 10, padding: 12, marginBottom: 12, fontSize: 16, color: '#888' },
  error: { color: '#c0392b', marginBottom: 12 },
  continue: { position: 'absolute', left: 20, right: 20, bottom: 40, backgroundColor: '#2f6f4f', borderRadius: 12, padding: 16, alignItems: 'center' },
  continueText: { color: '#fff', fontSize: 17, fontWeight: '600' },
  count: { color: '#888', marginBottom: 8 },
  row: { flexDirection: 'row', gap: 8 },
  add: { backgroundColor: '#2f6f4f', borderRadius: 10, paddingHorizontal: 16, justifyContent: 'center', marginBottom: 12 },
  task: { flexDirection: 'row', alignItems: 'center', paddingVertical: 14, borderBottomWidth: 1, borderBottomColor: '#ddd' },
  taskText: { flex: 1, fontSize: 17, color: '#222' },
  delete: { fontSize: 12, color: '#999', paddingHorizontal: 2 },
});

```

### Core Architecture Module: `demo-app/index.js`
```
import { registerRootComponent } from 'expo';
import App from './App';

registerRootComponent(App);

```

### Core Architecture Module: `scripts/a11y.py`
```
"""Accessibility check of one screen, printed under the element list by screen.py.

Flags two things a screen reader user or a shaky thumb runs into:
- controls with no name (nothing for TalkBack or VoiceOver to read out),
- touch targets under the platform minimum: 48 dp on Android, 44 pt on iOS.
Elements cut by the edge of a scrolling list or of the screen are skipped,
and so are big containers, keyboards and system switches. Returns one line,
or None when the screen passes."""
import re

MAX_LISTED = 4


def _is_number(v):
    return isinstance(v, (int, float)) and not isinstance(v, bool)


def _line(noname, small, unit, minimum):
    parts = []
    if noname:
        at = " ".join(f"({x},{y})" for x, y in noname[:MAX_LISTED])
        more = f" and {len(noname) - MAX_LISTED} more" if len(noname) > MAX_LISTED else ""
        parts.append(f"{len(noname)} control{'s' if len(noname) > 1 else ''} with no name at {at}{more}")
    if small:
        quoted = ['"%s" ' % n if n else "" for n, _, _, _, _ in small[:MAX_LISTED]]
        at = ", ".join(f"{q}{w}x{h} {unit} at ({x},{y})" for q, (_, w, h, x, y) in zip(quoted, small[:MAX_LISTED]))
        more = f" and {len(small) - MAX_LISTED} more" if len(small) > MAX_LISTED else ""
        parts.append(f"{len(small)} touch target{'s' if len(small) > 1 else ''} under {minimum} {unit}: {at}{more}")
    if not parts:
        return None
    return "accessibility check (confirm on the screenshot): " + "; ".join(parts)


def _cut(box, frames, small_is_height):
    """True if box touches or crosses the edge of one of frames (scroll areas, screen) along its small side."""
    x1, y1, x2, y2 = box
    for fx1, fy1, fx2, fy2 in frames:
        if small_is_height and (y1 <= fy1 or y2 >= fy2):
            return True
        if not small_is_height and (x1 <= fx1 or x2 >= fx2):
            return True
    return False


# ---------- Android: uiautomator dump ----------

def _bounds(n):
    b = re.findall(r"-?\d+", n.get("bounds", ""))
    return tuple(map(int, b)) if len(b) == 4 else None


def _name(n):
    for m in n.iter("node"):
        t = (m.get("text") or "").strip() or (m.get("content-desc") or "").strip()
        if t:
            return t
    return ""


def android(root, density, w, h):
    """root: <hierarchy> element of `uiautomator dump`; density: dpi from `wm density`; w, h: screen in pixels."""
    noname, small, seen = [], [], set()
    screen = (0, 0, w, h)
    valid_density = _is_number(density) and density > 0

    def visit(n, scrolls):
        b = _bounds(n)
        if b and n.get("scrollable") == "true":
            scrolls = scrolls + [b]
        active = n.get("clickable") == "true" or n.get("long-clickable") == "true" or n.get("checkable") == "true"
        if b and active and n.get("enabled") != "false":
            x1, y1, x2, y2 = b
            if x2 > x1 and y2 > y1 and (b, "a") not in seen:
                seen.add((b, "a"))
                cx, cy = (x1 + x2) // 2, (y1 + y2) // 2
                name = _name(n)
                big = (x2 - x1) * (y2 - y1) > 0.4 * w * h
                if not name and not big:
                    noname.append((cx, cy))
                if valid_density:
                    wdp, hdp = round((x2 - x1) * 160 / density), round((y2 - y1) * 160 / density)
                    if min(wdp, hdp) < 48 and not _cut(b, scrolls + [screen], hdp <= wdp):
                        small.append((name[:30], wdp, hdp, cx, cy))
        for c in n:
            if c.tag == "node":
                visit(c, scrolls)

    for top in root:
        if top.tag == "node":
            visit(top, [])
    return _line(noname, small, "dp", 48)


# ---------- iOS: `axe describe-ui` ----------

ACTIVE = ("Button", "Link", "Tab", "Switch", "Slider", "Cell", "MenuItem", "Stepper", "SegmentedControl")
SCROLLING = ("ScrollView", "Table", "CollectionView", "List", "WebView")


def _ios_kind(n):
    return (n.get("type") or n.get("role_description") or "").strip()


def _ios_name(n):
    label = (n.get("AXLabel") or n.get("title") or "").strip()
    if label:
        return label
    for c in n.get("children") or []:
        if isinstance(c, dict):
            label = _ios_name(c)
            if label:
                return label
    return ""


def ios(tree, wpt, hpt):
    """tree: JSON of `axe describe-ui`; wpt, hpt: screen size in points."""
    noname, small, seen = [], [], set()
    screen = (0, 0, wpt, hpt)

    def visit(n, scrolls):
        if isinstance(n, list):
            for c in n:
                visit(c, scrolls)
            return
        if not isinstance(n, dict):
            return
        kind = _ios_kind(n)
        if "Keyboard" in kind or kind == "Key":
            return
        f = n.get("frame")
        box = None
        if isinstance(f, dict):
            x, y, fw, fh = f.get("x"), f.get("y"), f.get("width"), f.get("height")
            if _is_number(x) and _is_number(y) and _is_number(fw) and _is_number(fh) and fw > 0 and fh > 0:
                box = (x, y, x + fw, y + fh)
        if box and kind in SCROLLING:
            scrolls = scrolls + [box]
        if box and kind in ACTIVE and n.get("enabled", True) is not False:
            x1, y1, x2, y2 = box
            cx, cy = round((x1 + x2) / 2), round((y1 + y2) / 2)
            on_screen = 0 <= cx <= wpt and 0 <= cy <= hpt
            if on_screen and (cx, cy, kind) not in seen:
                seen.add((cx, cy, kind))
                name = _ios_name(n)
                big = (x2 - x1) * (y2 - y1) > 0.4 * wpt * hpt
                if not name and not big:
                    noname.append((cx, cy))
                wd, hd = round(x2 - x1), round(y2 - y1)
                if kind not in ("Switch", "Cell", "Slider") and min(wd, hd) < 44 \
                        and not _cut(box, scrolls + [screen], hd <= wd):
                    small.append((name[:30], wd, hd, cx, cy))
        visit(n.get("children") or [], scrolls)

    visit(tree, [])
    return _line(noname, small, "pt", 44)


# ---------- Web: the element list of scripts/web/browser.py ----------

def web(elements, w, h):
    """elements: dicts with kind, name, x, y, w, h, inline (CSS px); w, h: viewport in CSS px.
    Targets under 24 px follow WCAG 2.5.8; links inside a line of text are left out, as it allows."""
    noname, small = [], []
    screen = (0, 0, w, h)
    for e in elements:
        if e["kind"] not in ("button", "field"):
            continue
        box = (e["x"], e["y"], e["x"] + e["w"], e["y"] + e["h"])
        cx, cy = round(e["x"] + e["w"] / 2), round(e["y"] + e["h"] / 2)
        if not e["name"] and e["w"] * e["h"] <= 0.4 * w * h:
            noname.append((cx, cy))
        wd, hd = round(e["w"]), round(e["h"])
        if min(wd, hd) < 24 and not e.get("inline") and not _cut(box, [screen], hd <= wd):
            small.append((e["name"][:30], wd, hd, cx, cy))
    return _line(noname, small, "px", 24)

```

### Core Architecture Module: `scripts/agent_status.py`
```
"""Says how an agent's `claude -p` run ended, without printing anything it wrote.

The workflow's logs are public, so this reads results/agent-output.json and
results/agent-errors.txt (both encrypted later with the rest of the results)
and only prints a status: finished, out of actions, usage limit, refused token
or key, no API credit, rate limit, overloaded API, spending limit, or no output.

On GitHub Actions (GITHUB_ACTIONS=true) it adds an annotation for each problem,
shown on the run page, and one row to the job summary. Elsewhere, like in
scripts/collect.sh, it prints one plain line.
Usage: python3 scripts/agent_status.py <agent-output.json> <agent-errors.txt> <persona>"""
import json, os, re, sys

# (status, regex on the agent's final message and its stderr), first match wins
PATTERNS = [
    ("usage_limit", r"hit your (?:[\w-]+ )?limit|usage limit|limit reached|weekly limit"),
    ("auth", r"invalid api key|authentication_error|oauth token|please run /login|api error: 401|"
             r"invalid bearer token|not logged in|incorrect api key|invalid_api_key|401 unauthorized|"
             r"provider\.auth|http 401|api key not valid|api_key_invalid"),
    ("credit", r"credit balance is too low|insufficient[_ ](?:credit|balance|quota)|billing|http 402"),
    ("rate_limit", r"rate_limit_error|rate_limit_exceeded|api error: 429|too many requests|http 429|resource_exhausted"),
    ("overloaded", r"overloaded_error|api error: 529|overloaded|http 529"),
]
PROBLEMS = {
    "usage_limit": ("warning", "stopped on a Claude usage limit",
                    "Your plan's usage limit was reached. Wait for the reset, then run fewer personas at once "
                    "(android_personas, ios_personas)."),
    "auth": ("error", "could not sign in to the model API",
             "The token or key was refused. Set it again with: gh secret set {secret}"),
    "credit": ("error", "found no API credit",
               "The API account has no credit left. Add some, or use a Claude subscription token: "
               "gh secret set CLAUDE_CODE_OAUTH_TOKEN (token from claude setup-token)."),
    "rate_limit": ("warning", "hit the API rate limit",
                   "Requests were refused for too long (429). Run fewer personas at once."),
    "overloaded": ("warning", "stopped because the model API was overloaded",
                   "The API answered 529 for too long. Run it again later."),
    "max_budget": ("warning", "stopped at its spending limit",
                   "The agent reached MAX_BUDGET_USD before its report. Raise that repository variable, or narrow the brief."),
    "no_output": ("error", "produced no output",
                  "The agent wrote no result: see results/agent-errors.txt in the decrypted results."),
    "error": ("warning", "stopped on an error",
              "See results/agent-output.json in the decrypted results."),
}


def read(path):
    try:
        with open(path, encoding="utf-8", errors="replace") as f:
            return f.read()
    except OSError:
        return ""


def classify(output_path, errors_path):
    """(status, details) where details has the number of turns and the cost when known."""
    raw, errors = read(output_path).strip(), read(errors_path)
    try:
        data = json.loads(raw) if raw else None
    except ValueError:
        data = None
    if isinstance(data, list):   # some versions print every message: the result comes last
        data = next((m for m in reversed(data) if isinstance(m, dict) and m.get("type") == "result"), None)
    details = {}
    if isinstance(data, dict):
        for key in ("num_turns", "total_cost_usd"):
            if isinstance(data.get(key), (int, float)) and not isinstance(data.get(key), bool):
                details[key] = data[key]
        if data.get("subtype") == "success" and not data.get("is_error"):
            return "finished", details
        if data.get("subtype") == "error_max_turns":
            return "max_turns", details
        if data.get("subtype") == "error_max_budget_usd":
            return "max_budget", details
    result = data.get("result") if isinstance(data, dict) else raw
    text = ("" if result is None else str(result)) + "\n" + errors
    for status, pattern in PATTERNS:
        if re.search(pattern, str(text), re.I):
            return status, details
    if not isinstance(data, dict):
        return "no_output", details
    return "error", details


def describe(status, details):
    parts = []
    if "num_turns" in details:
        parts.append(f"{details['num_turns']} turns")
    if "total_cost_usd" in details:
        parts.append(f"${details['total_cost_usd']:.2f}")
    label = {"finished": "finished", "max_turns": "used all its turns"}.get(status) or PROBLEMS[status][1]
    return label + (f" ({', '.join(parts)})" if parts else "")


def secret_name():
    if os.environ.get("AGENT_CLI") == "codex":
        return "LLM_API_KEY" if os.environ.get("LLM_BASE_URL") else "OPENAI_API_KEY"
    if os.environ.get("AGENT_CLI") == "gemini":
        return "GEMINI_API_KEY"
    if os.environ.get("LLM_BASE_URL") or os.environ.get("AGENT_CLI") == "opencode":
        return "LLM_API_KEY"
    if os.environ.get("ANTHROPIC_API_KEY"):
        return "ANTHROPIC_API_KEY"
    return "CLAUDE_CODE_OAUTH_TOKEN (token from claude setup-token)"


def main(argv):
    if len(argv) != 4:
        sys.exit(__doc__)
    persona = re.sub(r"[^\w.-]", "", argv[3]) or "agent"
    status, details = classify(argv[1], argv[2])
    line = f"{persona}: {describe(status, details)}"
    if os.environ.get("GITHUB_ACTIONS") != "true":
        print(("WARNING: " if status in PROBLEMS else "") + line)
        return status
    if status in PROBLEMS:
        level, title, hint = PROBLEMS[status]
        if status == "credit" and os.environ.get("AGENT_CLI") in ("codex", "gemini", "opencode"):   # no Claude token
            hint = "The API account of the {secret} secret has no credit left: add some."
        print(f"::{level} title={persona} {title}::{hint.format(secret=secret_name())}")
    else:
        print(line)
    summary = os.environ.get("GITHUB_STEP_SUMMARY")
    if summary:
        with open(summary, "a", encoding="utf-8") as f:
            f.write(f"Agent {line}\n")
    return status


if __name__ == "__main__":
    main(sys.argv)

```

### Core Architecture Module: `scripts/android/crawl.py`
```
"""The map maker with no model: a robot that opens every control of the app once.

Usage: python3 scripts/android/crawl.py <results dir> --app-id <package> --persona <id>
                                       [--taps 150] [--minutes 15] [--depth 8]

It uses the tools an agent uses, so its taps are written as ECR traces the same way:
screen.py to look, adb (through scripts/android/shim/adb) to tap, type.py to type.
On each screen it fills the empty fields once with test values, then taps each control
not tried yet, depth first. A screen is new when it shares under 60% of its controls with
every screen seen (the dashboard's measure). To come back it presses Back; when Back does
not lead where it should, it starts the app again from a clean state and taps the way back.

Each start of the app is one folder, map-01, map-02... with its screens and its trace.json:
every trace starts with launchApp (clean state), so each one replays with no model.
At the top: findings.json ({"mode": "map", "robot": true, "screens_found": [...],
"blocked": [...]}) and report.md. "blocked" lists the screens with fields from which no
tap led anywhere and which answered only with an error, or not at all: a form the robot
could not pass (scripts/android/run_agent.sh can hand those to an agent, map=robot+agent).

It never taps a control whose name says it deletes, pays, buys or signs out, and it does
not scroll: a control below the fold is not opened (the agent can go further).
"""
import argparse
import json
import os
import re
import subprocess
import sys
import time
import xml.etree.ElementTree as ET
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent.parent
sys.path.insert(0, str(ROOT / "scripts"))
from dashboard import similarity, screen_elements, title_of  # noqa: E402
from ecr_trace import parse_xml_bytes  # noqa: E402

SAME = 0.6
DANGER = re.compile(
    r"\b(delete|remove|supprimer|effacer|retirer|pay|payer|buy|acheter|purchase|checkout|order|commander|"
    r"log ?out|sign ?out|d[ée]connexion|se d[ée]connecter|reset|erase|unsubscribe|close account|report|signaler|"
    r"block|bloquer|uninstall|wipe)\b", re.I)
DANGER_EXACT = {"x", "×", "✕", "✖", "🗑"}
SKIP_FIELD = re.compile(r"search|recherch|find|filter|filtr", re.I)
SYSTEM = {"com.android.systemui"}
ERROR = re.compile(r"error|invalid|wrong|required|failed|incorrect|erreur|invalide|obligatoire|[ée]chec|incorrect", re.I)


def value_for(field):
    """A test value chosen from what a field says it wants. Search fields are left empty."""
    said = re.sub(r"([a-z])([A-Z])", r"\1 \2", f"{field['label']} {field['id']}")
    if field["password"] or re.search(r"(?<![a-z])pass|mot de passe|(?<![a-z])pin\b|pincode", said, re.I):
        return "Map-test-123"
    if re.search(r"mail", said, re.I):
        return "map@example.com"
    if SKIP_FIELD.search(said):
        return None
    if re.search(r"phone|(?<![a-z])t[ée]l|mobile", said, re.I):
        return "0612345678"
    if re.search(r"zip|postal|postcode|barcode|(?<![a-z])code|(?<![a-z])age\b|number|num[ée]ro|amount|montant|qty|quantit|year|ann[ée]e", said, re.I):
        return "42"
    if re.search(r"name|nom|pr[ée]nom", said, re.I):
        return "Map Tester"
    return "Test"


def read_view(xml_text):
    """What the robot sees on a screen tree: its packages, its fields and the controls it can tap."""
    raw = xml_text[xml_text.find("<"):].encode("utf-8") if "<" in xml_text else b""
    root = parse_xml_bytes(raw) if raw else None
    if root is None:
        root = ET.Element("hierarchy")
    packages, fields, controls = set(), [], []

    def label_of(node):
        own = (node.get("text") or "").strip() or (node.get("content-desc") or "").strip()
        if own:
            return own.replace("\n", " ")   # a Flutter tab, "Send\nTab 2 of 3", read on one line as Maestro does
        for child in node.iter("node"):
            inner = (child.get("text") or "").strip() or (child.get("content-desc") or "").strip()
            if inner:
                return inner.replace("\n", " ")
        return ""

    for node in root.iter("node"):
        package = node.get("package") or ""
        if package in SYSTEM:
            continue
        if package:
            packages.add(package)
        bounds = [int(v) for v in re.findall(r"-?\d+", node.get("bounds", ""))]
        if len(bounds) != 4 or bounds[2] <= bounds[0] or bounds[3] <= bounds[1]:
            continue
        item = {"label": label_of(node)[:120], "id": (node.get("resource-id") or "").strip(),
                "centre": ((bounds[0] + bounds[2]) // 2, (bounds[1] + bounds[3]) // 2),
                "password": node.get("password") == "true"}
        if node.get("class", "").endswith("EditText"):
            fields.append(item)
        elif node.get("clickable") == "true":
            controls.append(item)
    # the same name more than once (a list of "x"): which one, counted top to bottom
    seen = {}
    for c in sorted(controls, key=lambda c: (c["centre"][1], c["centre"][0])):
        name = c["label"] or c["id"]
        c["which"] = seen.get(name, 0)
        seen[name] = c["which"] + 1
    return packages, fields, controls


def signature(fields, controls):
    """What identifies a screen for the robot: ids and names of its controls, and how many fields it has.
    A field's text is left out: it changes when the robot types."""
    found = {f"field:{i}" for i in range(len(fields))}
    for f in fields:
        if f["id"]:
            found.add("id:" + f["id"])
    for c in controls:
        if c["id"]:
            found.add("id:" + c["id"])
        if c["label"] and len(c["label"]) <= 40 and c["label"].strip("0123456789 :.,%"):
            found.add("label:" + c["label"])
    return found


def control_key(c):
    return (c["label"], c["id"], c["which"]) if (c["label"] or c["id"]) else ("", "", c["centre"])


def dangerous(c):
    name = c["label"].strip()
    ident = re.sub(r"([a-z])([A-Z])", r"\1 \2", c["id"].replace("_", " "))
    return name.lower() in DANGER_EXACT or bool(DANGER.search(name)) or bool(DANGER.search(ident))


class Phone:
    """The real emulator, through the same tools as an agent. Taps go through the adb shim,
    which notes them in $ECR_ACTION_LOG (set for each start of the app)."""

    def __init__(self, app_id):
        self.app_id = app_id

    def adb(self, *args, quiet=False):
        env = dict(os.environ, **({"ECR_SHIM_QUIET": "1"} if quiet else {}))
        done = subprocess.run(["adb", *args], cwd=ROOT, env=env, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                              text=True, errors="replace", check=False, timeout=120)
        return done.stdout or ""

    def look(self, folder, number):
        done = subprocess.run([sys.executable, "scripts/android/screen.py", str(folder), number], cwd=ROOT,
                              stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, errors="replace", check=False, timeout=180)
        return done.stdout or ""

    def tap(self, x, y):
        self.adb("shell", "input", "tap", str(x), str(y))
        time.sleep(1.5)

    def back(self):
        self.adb("shell", "input", "keyevent", "KEYCODE_BACK")
        time.sleep(1.5)

    def type(self, text):
        subprocess.run([sys.executable, "scripts/android/type.py", text], cwd=ROOT, stdout=subprocess.DEVNULL,
                       stderr=subprocess.DEVNULL, check=False, timeout=120)

    def hide_keyboard(self):
        if "mInputShown=true" in self.adb("shell", "dumpsys", "input_method", quiet=True):
            self.back()

    def restart(self):
        """A clean start, as launchApp with clearState does in the replay (and it allows every permission)."""
        self.adb("shell", "am", "force-stop", self.app_id, quiet=True)
        self.adb("shell", "pm", "clear", self.app_id, quiet=True)
        dump = self.adb("shell", "dumpsys", "package", self.app_id, quiet=True)
        wanted = re.search(r"requested permissions:(.*?)(?:install permissions:|runtime permissions:|\n\s*\n)", dump, re.S)
        for permission in re.findall(r"(android\.permission\.[A-Z_]+)", wanted.group(1) if wanted else ""):
            self.adb("shell", "pm", "grant", self.app_id, permission, quiet=True)
        self.adb("shell", "monkey", "-p", self.app_id, "-c", "android.intent.category.LAUNCHER", "1", quiet=True)
        for _ in range(15):   # a first start can take a while (a splash screen, a JavaScript bundle to load)
            time.sleep(3)
            self.adb("shell", "uiautomator", "dump", "/data/local/tmp/crawl.xml", quiet=True)
            packages, fields, controls = read_view(self.adb("exec-out", "cat", "/data/local/tmp/crawl.xml", quiet=True))
            if self.app_id in packages and (fields or controls):
                break


class Crawler:
    def __init__(self, phone, results, app_id, taps=150, minutes=15.0, depth=8, clock=time.monotonic):
        self.phone, self.results, self.app_id = phone, Path(results), app_id
        self.budget, self.depth, self.clock = taps, depth, clock
        self.began = clock()
        self.deadline = self.began + minutes * 60
        self.screens, self.issues, self.left_app = [], [], []
        self.taps, self.starts, self.number = 0, 0, 0
        self.folder, self.filled, self.view, self.here = None, set(), None, None

    # ---------- seeing ----------
    def look(self):
        self.number += 1
        number = f"{self.number:02d}"
        printed = self.phone.look(self.folder, number)
        xml_path = self.folder / f"{number}.xml"
        try:
            xml_text = xml_path.read_text(encoding="utf-8")
        except OSError:
            xml_text = ""
        packages, fields, controls = read_view(xml_text)
        if "ERRORS SINCE LAST SCREENSHOT" in printed:
            self.issues.append({"title": "An error or a crash was logged", "severity": "major",
                                "screens": [f"{self.folder.name}/{number}"], "folder": self.folder.name}
```

### Core Architecture Module: `scripts/android/map_check.py`
```
"""Checks on a real phone that the robot of scripts/android/crawl.py maps Tiny Todo (demo-app).

Usage: python3 scripts/android/map_check.py <results dir> --ecr <checkout of explore-compile-replay>

The robot must find the two screens of the app (the sign-up form, which it has to fill
to pass, and the list of tasks), must not delete a task, and each start of the app it
wrote as a trace must replay with no model. Exits 1 otherwise.
Everything is printed: the demo app holds no data and the values typed are made up.
Run by .github/workflows/map-check.yml, with no model and no secret.
"""
import argparse
import json
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent.parent
APP_ID = "com.example.tinytodo"
TASK_TEXT = "Call the plumber"


def _safe_xml_path(results_root, where):
    if not isinstance(where, str) or not where:
        return None
    rel_name = where if where.endswith(".xml") else f"{where}.xml"
    rel = Path(rel_name)
    if rel.is_absolute() or rel.drive or ".." in rel.parts:
        return None
    cur = results_root
    for part in rel.parts:
        cur = cur / part
        if cur.is_symlink():
            return None
    try:
        resolved = cur.resolve()
    except OSError:
        return None
    if not resolved.is_relative_to(results_root) or not resolved.is_file():
        return None
    return resolved


def tasks_preserved(results, summary):
    """Return True if every Tasks-screen XML under results still shows TASK_TEXT."""
    results_root = Path(results).resolve()
    task_xmls = []
    seen = set()
    for entry in summary.get("screens_found") or []:
        if not isinstance(entry, dict):
            continue
        name = entry.get("name")
        if not isinstance(name, str) or "tasks" not in name.lower():
            continue
        for where in entry.get("screens") or []:
            path = _safe_xml_path(results_root, where)
            if path is not None and path not in seen:
                seen.add(path)
                task_xmls.append(path)
    if not task_xmls:
        for path in sorted(results_root.glob("map-*/[0-9]*.xml")):
            if path.is_symlink() or path.parent.is_symlink():
                continue
            try:
                resolved = path.resolve()
            except OSError:
                continue
            if not resolved.is_relative_to(results_root) or not resolved.is_file():
                continue
            if "Your tasks" in resolved.read_text(encoding="utf-8", errors="replace"):
                task_xmls.append(resolved)
    if not task_xmls:
        return True
    return all(TASK_TEXT in p.read_text(encoding="utf-8", errors="replace") for p in task_xmls)


def main(argv=None):
    parser = argparse.ArgumentParser(description=__doc__.split("\n")[0])
    parser.add_argument("results")
    parser.add_argument("--ecr", required=True)
    args = parser.parse_args(argv)
    results = Path(args.results)
    subprocess.run([sys.executable, "scripts/android/crawl.py", str(results), "--app-id", APP_ID, "--persona", "anna",
                    "--taps", "60", "--minutes", "10"], cwd=ROOT, check=False)
    problems = []
    try:
        summary = json.loads((results / "findings.json").read_text(encoding="utf-8"))
    except (OSError, ValueError):
        sys.exit("check: the robot wrote no findings.json")
    print((results / "report.md").read_text(encoding="utf-8"))
    names = [s["name"] for s in summary["screens_found"]]
    if not any("account" in n.lower() for n in names):
        problems.append("the sign-up form is not on the map")
    if not any("tasks" in n.lower() for n in names):
        problems.append("the list of tasks is not on the map: the robot did not pass the sign-up form")
    if len(names) != 2:
        problems.append(f"Tiny Todo has two screens, the robot found {len(names)}")
    if summary["blocked"]:
        problems.append("the robot says it could not pass a form")
    if any("tasks" in n.lower() for n in names) and not tasks_preserved(results, summary):
        problems.append('a task was deleted ("x" must never be tapped)')
    traces = sorted(results.glob("map-*/trace.json"))
    if not traces:
        problems.append("no trace was written")
    for trace in traces:
        steps = json.loads(trace.read_text(encoding="utf-8"))["steps"]
        print(f"{trace.parent.name}: {len(steps)} steps")
        for step in steps:
            print(f"  {step['id']}: {json.dumps(step['action'], ensure_ascii=False)}")
        done = subprocess.run([sys.executable, "scripts/ecr_replay.py", str(trace.parent), "--ecr", str(Path(args.ecr).resolve())],
                              cwd=ROOT, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, check=False)
        print(done.stdout.strip())
        try:
            status = json.loads((trace.parent / "replay.json").read_text(encoding="utf-8")).get("status")
        except (OSError, ValueError):
            status = "no result"
        if status != "pass":
            problems.append(f"the path of {trace.parent.name} did not replay ({status})")
            try:
                print((trace.parent / "replay.txt").read_text(encoding="utf-8")[-4000:])
            except OSError:
                pass
    for problem in problems:
        print(f"check: {problem}")
    print("check: FAILED" if problems else f"check: ok, {len(names)} screens mapped with {summary['taps']} taps, "
          f"{len(traces)} paths replayed with no model")
    return 1 if problems else 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `scripts/android/replay_check.py`
```
"""A tester with no model, to check on a real phone that a path written as a trace replays.

Usage: python3 scripts/android/replay_check.py <results dir> --ecr <checkout of explore-compile-replay>

Follows a fixed path on Tiny Todo (demo-app) with the tools an agent uses: screen.py to
look, adb to tap (through scripts/android/shim/adb, which notes each tap), type.py to type.
Then scripts/ecr_trace.py writes the trace and scripts/ecr_replay.py replays it. Exits 1
when the trace is not the one expected or when the replay does not pass.

Everything is printed: the demo app holds no data and the account is made up.
Run by .github/workflows/replay-check.yml, with no model and no secret.
"""
import argparse
import json
import re
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent.parent
APP_ID = "com.example.tinytodo"
# (what to do, the name on the screen or the text to type, which one when several share the name)
# Like an agent, the tester looks once and then taps several times from what it saw:
# it looks again only when the name it wants was not on the last look, or on "look".
STEPS = [
    ("tap", "Name", 0), ("type", "Anna", 0),
    ("tap", "Email", 0), ("type", "anna@example.com", 0),
    ("tap", "Password", 0), ("type", "only-for-this-test", 0),
    ("hide", "", 0),                     # the keyboard, with Back, as an agent does
    ("tap", "Continue", 0),              # a button and its label share this name
    ("tap", "New task", 0), ("type", "Buy milk", 0),
    ("tap", "New task", 0),              # same place, but the field now shows the typed text
    ("tap", "Add", 0),
    ("hide", "", 0),
    ("tap", "x", 1),                     # four tasks, four "x": the second one deletes "Call the plumber"
    ("look", "", 0),                     # the list moved
    ("tap", "Buy apples", 0),            # the three tasks that must be left: a replay that deleted another one stops here
    ("tap", "Pay the rent", 0),
    ("tap", "Book the dentist", 0),
    ("tap", "Buy milk", 0),              # a text that was typed: stored under its name, not as text
    ("tap", "Search", 0), ("type", "Apples", 0),   # the search is case-sensitive: the list is now empty
    ("type", "", 0),                     # the field is emptied, as an agent does with type.py ""
    ("hide", "", 0),
    ("tap", "Buy apples", 0),            # back on the screen only if the replay emptied the field too
    ("tap", "Search", 0), ("type", "milk", 0),
    ("keys", "KEYCODE_MOVE_END", 0), ("keys", "67 67 67 67", 0),   # emptied by hand: to the end, then four deletes
    ("hide", "", 0),
    ("tap", "Pay the rent", 0),
    ("tap", "New task", 0), ("type", "Water the plants on the balcony", 0),
    ("tap", "New task", 0),              # at its centre, so in the middle of the long text: type.py still erases all of it
    ("type", "Feed the cat", 0),
    ("tap", "Add", 0),
    ("hide", "", 0),
    ("tap", "Feed the cat", 0),          # the task has this name only if the replay erased the whole long text too
]
SEEN = re.compile(r'^- (\w+) "(.*)" centre=\((\d+),(\d+)\)$')


def run(*args):
    done = subprocess.run(args, cwd=ROOT, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, errors="replace", check=False)
    return done.returncode, done.stdout or ""


def look(results, number):
    """What screen.py shows an agent: [(name, x, y)] in the order it prints them."""
    _, printed = run(sys.executable, "scripts/android/screen.py", str(results), f"{number:02d}")
    return [(found.group(2), int(found.group(3)), int(found.group(4))) for found in map(SEEN.match, printed.splitlines()) if found]


def follow(results):
    screens, seen = 0, []
    for kind, value, which in STEPS:
        if kind == "type":
            run(sys.executable, "scripts/android/type.py", value)
            continue
        if kind == "keys":
            run("adb", "shell", "input", "keyevent", *value.split())
            continue
        if kind in ("hide", "look"):
            if kind == "hide" and "mInputShown=true" in run("adb", "shell", "dumpsys", "input_method")[1]:
                run("adb", "shell", "input", "keyevent", "KEYCODE_BACK")
            seen = []
            continue
        named = [(x, y) for name, x, y in seen if name == value]
        for attempt in (1, 2):
            if len(named) > which:
                break
            if attempt == 2:   # the keyboard may be over it: an agent presses Back, so does this
                run("adb", "shell", "input", "keyevent", "KEYCODE_BACK")
            screens += 1
            seen = look(results, screens)
            named = [(x, y) for name, x, y in seen if name == value]
        if len(named) <= which:
            sys.exit(f'check: "{value}" is not on screen {screens:02d}')
        run("adb", "shell", "input", "tap", str(named[which][0]), str(named[which][1]))
    left = [name for name, _, _ in look(results, screens + 1)]
    if "Call the plumber" in left or "Buy milk" not in left or "Feed the cat" not in left:
        sys.exit("check: the path did not do what was planned (a task added, another one deleted)")


def replayed_otherwise(results, trace, ecr, folder, change):
    """Replays the same path with one thing written as it once was, and returns the line of the replay.
    For the record only: it never fails the check."""
    other = results / folder
    other.mkdir(exist_ok=True)
    changed = json.loads(json.dumps(trace))
    change(changed)
    (other / "trace.json").write_text(json.dumps(changed, indent=2) + "\n", encoding="utf-8")
    (other / "trace.params.json").write_text((results / "trace.params.json").read_text(encoding="utf-8"), encoding="utf-8")
    return run(sys.executable, "scripts/ecr_replay.py", str(other), "--ecr", ecr)[1].strip()


def counted_the_old_way(results, trace, ecr):
    """The trace once counted every element with the name, in the order of the file.
    Replays the same path with that count for "Continue" and says where it stops."""
    sys.path.insert(0, str(ROOT / "scripts"))
    import ecr_trace
    step = next((s for s in trace["steps"] if s["action"].get("target") == {"text": "Continue"}), None)
    trees = [ecr_trace.read_screen(path) for path in sorted(results.glob("*.xml"))]
    tree = next((nodes for nodes in trees if any("Continue" in node["names"] for node in nodes)), None)
    if step is None or tree is None:
        return
    every = [node for node in tree if "Continue" in node["names"]]
    print(f'check: "Continue" names {len(every)} elements of the tree, {len(ecr_trace.found_by(tree, "text", "Continue"))} for the replay')
    if len(every) < 2:
        return

    def change(changed):
        next(s for s in changed["steps"] if s["id"] == step["id"])["action"]["target"]["index"] = len(every) - 1
    print(f"check: counted the old way, {replayed_otherwise(results, trace, ecr, 'old-count', change)}")


def tapped_at_the_centre(results, trace, ecr):
    """The trace once let every tap of the replay land on the centre of its element.
    Replays the same path that way: the long text is then erased from its middle."""
    def change(changed):
        for step in changed["steps"]:
            step["action"].pop("at", None)
    print(f"check: every tap at the centre, {replayed_otherwise(results, trace, ecr, 'at-the-centre', change)}")


def taps(trace, **target):
    return [step for step in trace["steps"] if step["action"].get("target") == target]


def main(argv=None):
    parser = argparse.ArgumentParser(description=__doc__.split("\n")[0])
    parser.add_argument("results")
    parser.add_argument("--ecr", required=True)
    args = parser.parse_args(argv)
    results = Path(args.results)
    results.mkdir(parents=True, exist_ok=True)

    follow(results)
    code, printed = run(sys.executable, "scripts/ecr_trace.py", str(results), "--persona", "anna", "--app-id", APP_ID)
    print(printed.strip())
    if code != 0 or not (results / "trace.json").exists():
        sys.exit("check: no trace was written")
    trace = json.loads((results / "trace.json").read_text(encoding="utf-8"))
    for step in trace["steps"]:
        print(f"  {step['id']}: {json.dumps(step['action'], ensure_ascii=False)}")

    problems = []
    for kind, wanted in (("inputText", "type"), ("tapOn", "tap")):
        planned = sum(1 for step, value, _ in STEPS if step == wanted and value)
        if sum(1 for step in trace["steps"] if step["action"]["kind"] == kind) != planned:
            problems.append(f"the trace does not have {planned} {kind} steps")
    if not [step for step in trace["steps"] if step["action"] == {"kind": "eraseText", "characters": 4}]:
        problems.append("the four deletes after a move to the end are not stored as four characters erased")
    if not taps(trace, text="Continue"):
        problems.append('the tap on "Continue" is not stored by its name alone')
    if not taps(trace, text="x", index=1):
        problems.append('the tap on the second "x" is not stored as the second one')
    by_typed_text = [step for step in trace["steps"] if isinstance(step["action"].get("target", {}).get("text"), dict)]
    if len(by_typed_text) != 4:
        problems.append("the four taps on a typed text are not stored under its name")
    before_an_erase = [before for before, step in zip(trace["steps"], trace["steps"][1:])
                       if step["action"]["kind"] == "eraseText" and before["action"]["kind"] == "tapOn"]
    planned = sum(1 for (before, _, _), (kind, _, _) in zip(STEPS, STEPS[1:]) if before == "tap" and kind == "type")
    if len(before_an_erase) != planned or not all(step["action"].get("at") for step in before_an_erase):
        problems.append(f"the {planned} taps that open a field before it is emptied do not say where its text ends")
    if sum(1 for step in trace["steps"] if "at" in step["action"]) != len(before_an_erase):
        problems.append("a tap that opens no field says where in its element it lands")

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #59** (2026-12-09): **[Bug] XML entity expansion (Low)**
  *Symptoms*: ### Summary `screen_elements()` / `screen_layout()` parse `NN.xml` with `xml.etree.ElementTree`, which expands internal DTD entities. A crafted screen XML in a run can cause entity-expansion ("billion laughs") resource exhaustion when the dashboard loads the run.  ### Reproduction ```bash python3 -c 'import xml.etree.ElementTree as ET; \ x="<!DOCTYPE h [<!ENTITY x \"EXPANDED_PII_TEXT\">]><hierarchy><node text=\"&x;\"/></hierarchy>"; \ print(ET.fromstring(x)[0].get("text"))' # -> EXPANDED_PII_TEXT ``` Confirmed through the real dashboard: a fixture `01.xml` with `&x;` was served by `/api/run` with `label='EXPANDED_PII_TEXT'`. Scaling the entity nesting turns this into a DoS.  ### CVSS v3.1 `3.8` — `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:N/I:N/A:L` (local crafted file) ### CWE CWE-776 (Improper Restriction of Recursive Entity References) ### Remediation Parse with `defusedxml.ElementTree` (or reject any `<!DOCTYPE`/`<!ENTITY`), and cap file size. 

- **Issue #58** (2026-12-09): **SVG screen → same-origin stored XSS (Medium)**
  *Symptoms*: ### Summary `SCREEN = ^(\d{1,4})\.(png|svg)$` and `MEDIA = {"png":"image/png","svg":"image/svg+xml"}`. An `.svg` screen is served with `Content-Type: image/svg+xml` from the dashboard origin. When opened directly (link/navigation), the embedded `<script>` executes in the dashboard origin and can call `/api/*`. The map UI loads screens via `<img>`, where SVG scripts do **not** run, so this needs a direct navigation — hence Medium, not High.  ### Reproduction Fixture `01.svg`: ```xml <svg xmlns="http://www.w3.org/2000/svg" width="10" height="10">   <script>alert(document.domain)</script><text>svg</text> </svg> ``` ```bash curl -s -D - -o /dev/null "http://127.0.0.1:8801/api/screen?persona=p&name=01.svg" # HTTP/1.0 200 OK # Content-Type: image/svg+xml; charset=utf-8 ``` Open the URL in a browser → script runs same-origin with the dashboard.  ### Impact Same-origin script can read all results and write traces (chains with F1/F2), if the victim opens the crafted screen URL. A malicious/compromised app or a shared run can plant the SVG.  ### CVSS v3.1 `5.6` — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` ### CWE CWE-79 (Improper Neutralization of Input During Web Page Generation — Stored XSS) ### Remediation 1. Do not serve `svg` from the results origin; if needed, rasterize to PNG server-side. 2. Serve untrusted media with `Content-Disposition: attachment` and    `Content-Security-Policy: sandbox; default-src 'none'`. 3. Add `Content-Security-Policy` to the dashboard page (`defau

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `2feb4752` (2026-12-23)
**Commit Message**: Merge pull request #147 from brixtonpham/fix/opencode-agent-traversal-and-summary

fix(opencode): block '..' path traversal in permissions and harden summary parsing

**File**: `scripts/opencode_agent.py` (modified, +26/-6)
```diff
@@ -37,6 +37,7 @@
 import argparse
 import fnmatch
 import json
+import math
 import os
 import re
 import shutil
@@ -47,13 +48,17 @@
 import time
 from pathlib import Path
 
-from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants
+_SCRIPTS_DIR = str(Path(__file__).resolve().parent)
+if _SCRIPTS_DIR not in sys.path:
+    sys.path.insert(0, _SCRIPTS_DIR)
+from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants   # noqa: E402
 
 ROOT = Path(__file__).resolve().parent.parent
 AGENT = "tester"
 NOT_FOR_OPENCODE = ("ANTHROPIC_API_KEY", "ANTHROPIC_AUTH_TOKEN", "CLAUDE_CODE_OAUTH_TOKEN", "LLM_API_KEY",
                     "GITHUB_TOKEN", "OPENAI_API_KEY", "CODEX_API_KEY", "ARTIFACT_PASSPHRASE")
 REFUSED = (">", "<", "$", "`")   # redirections, variables, command substitution: see the docstring
+TRAVERSAL = ("..", "../*", "*/..", "*/../*")   # parent-directory traversal under allowed read/edit globs
 SKIP = ("ls", "mkdir")   # their paths are not checked: see the docstring
 ADB = ("shell", "exec-out", "logcat", "devices")   # they touch no file of this machine: see the docstring
 # SYSTEM_PROMPT.md names Claude Code's tools: what they are called here
@@ -81,6 +86,8 @@ def permissions(commands, reads, writes):
             rules += [{"action": action, "resource": p, "effect": "allow"},
                       {"action": action, "resource": p + "/*", "effect": "allow"}]
     rules += [{"action": "shell", "resource": f"*{c}*", "effect": "deny"} for c in REFUSED]
+    for action in ("read", "edit"):
+        rules += [{"action": action, "resource": pattern, "effect": "deny"} for pattern in TRAVERSAL]
     return rules
 
 
@@ -117,12 +124,25 @@ def summary(events, model, stopped, code, errors, seconds):
                             ("cache_creation_input_tokens", cache.get("write"))):
                 if isinstance(n, int) and not isinstance(n, bool):
                     usage[mine] += n
-            if isinstance(part.get("cost"), (int, float)) and not isinstance(part.get("cost"), bool):
-                cost += part["cost"]
+            step_cost = part.get("cost")
+            if isinstance(step_cost, (int, float)) and not isinstance(step_cost, bool) and math.isfinite(step_cost):
+                cost += step_cost
         elif kind == "error":
-            err = e.get("error") if isinstance(e.get("error"), dict) else {}
-            status = f", HTTP {err['status']}" if isinstance(err.get("status"), int) else ""
-            failure = f"OpenCode error {err.get('type') or 'unknown'}{status}: {err.get('message') or ''}"
+            raw_err = e.get("error")
+            err = raw_err if isinstance(raw_err, dict) else {}
+            raw_status = err.get("status")
+            status = (
+                f", HTTP {raw_status}"
+                if isinstance(raw_status, int) and not isinstance(raw_status, bool)
+                else ""
+            )
+            msg = err.get("message")
+            if not msg:
+                msg = (
+                    raw_err if isinstance(raw_err, str)
+                    else (e.get("message") if isinstance(e.get("message"), str) else "")
+                )
+            failure = f"OpenCode error {err.get('type') or 'unknown'}{status}: {msg}"
     if not failure and not turns and not last:
         failure = errors[-2000:] or "OpenCode ended with no command and no answer"
     finished = any(e.get("type") == "step_finish" for e in events)
```

**File**: `tests/test_opencode_agent.py` (modified, +58/-2)
```diff
@@ -129,8 +129,11 @@ def test_same_commands_and_files_as_claude(self):
         # the refusals come after every allow rule, so none can lift them
         last_allow = max(i for i, r in enumerate(rules) if r["effect"] == "allow")
         refusals = rules[last_allow + 1:]
-        self.assertTrue(all(r["effect"] == "deny" and r["action"] == "shell" for r in refusals))
-        self.assertEqual([r["resource"] for r in refusals], ["*>*", "*<*", "*$*", "*`*"])
+        self.assertTrue(all(r["effect"] == "deny" for r in refusals))
+        self.assertEqual([r["resource"] for r in refusals if r["action"] == "shell"], ["*>*", "*<*", "*$*", "*`*"])
+        for action in ("read", "edit"):
+            self.assertEqual([r["resource"] for r in refusals if r["action"] == action],
+                             ["..", "../*", "*/..", "*/../*"], action)
 
     def test_what_the_rules_let_through(self):
         rules = self.rules()
@@ -193,11 +196,22 @@ def test_what_the_rules_let_through(self):
             ("read", "AGENT_BRIEF.md", "allow"),
             ("read", "briefs/reproduce.md", "allow"),
             ("read", "results/anna/01.png", "allow"),
+            ("read", "results/anna/01..02.png", "allow"),
             ("read", ".git/config", "deny"),
             ("read", "scripts/llm_env.sh", "deny"),
+            ("read", "results/../.git/config", "deny"),
+            ("read", "briefs/../.git/config", "deny"),
+            ("read", "results/anna/../../.git/config", "deny"),
+            ("read", "results/..", "deny"),
+            ("read", "../.git/config", "deny"),
+            ("read", "..", "deny"),
             ("edit", "results/anna/report.md", "allow"),
+            ("edit", "results/anna/step..1.md", "allow"),
             ("edit", "scripts/android/screen.py", "deny"),
             ("edit", "AGENT_BRIEF.md", "deny"),
+            ("edit", "results/../scripts/android/screen.py", "deny"),
+            ("edit", "results/anna/../../AGENT_BRIEF.md", "deny"),
+            ("edit", "results/..", "deny"),
             ("webfetch", "https://example.com", "deny"),
             ("subagent", "general", "deny"),
             ("skill", "anything", "deny"),
@@ -354,6 +368,48 @@ def test_an_error_after_a_step_still_fails(self):
         out, _ = self.run_agent(scenario, LLM_API_KEY="k")
         self.assertEqual(json.loads(out.stdout)["subtype"], "error")
 
+    def test_summary_handles_non_dict_errors_bool_status_and_non_finite_cost(self):
+        for event, expected_status, needle in (
+            ({"type": "error", "error": "API error: 401 unauthorized"}, "auth", "401 unauthorized"),
+            ({"type": "error", "message": "HTTP 429 too many requests"}, "rate_limit", "HTTP 429"),
+        ):
+            res = opencode_agent.summary([event], "openrouter/m", False, 1, "", 0.5)
+            self.assertEqual(res["subtype"], "error")
+            self.assertIn(needle, res["result"])
+            output = self.tmp / "agent-output.json"
+            output.write_text(json.dumps(res), encoding="utf-8")
+            self.assertEqual(agent_status.classify(output, self.tmp / "none.txt")[0], expected_status)
+
+        bool_status = opencode_agent.summary(
+            [{"type": "error", "error": {"type": "provider.api", "message": "boom", "status": True}}],
+            "openrouter/m", False, 1, "", 0.5,
+        )
+        self.assertNotIn("HTTP True", bool_status["result"])
+        self.assertIn("boom", bool_status["result"])
+
+        mixed_cost = opencode_agent.summary(
+            [
+                {"type": "tool_use"},
+                {"type": "step_finish", "part": {"cost": 0.25}},
+                {"type": "step_finish", "part": {"cost": float("nan")}},
+                {"type": "step_finish", "part": {"cost": float("inf")}},
+                {"type": "text", "part": {"text": "done"}},
+            ],
+            "openrouter/m", False, 0, "", 1.0,
+        )
+        self.assertEqual(mixed_cost["total_cost_usd"], 0.25)
+
+        only_bad_cost = opencode_agent.summary(
+            [{"type": "tool_use"}, {"type": "step_finish", "part": {"cost": float("inf")}}],
+            "openrouter/m", False, 0, "", 1.0,
+        )
+        self.assertNotIn("total_cost_usd", only_bad_cost)
+
+    def test_importable_from_repo_root(self):
+        out = subprocess.run([sys.executable, "-c", "import scripts.opencode_agent"], cwd=ROOT,
+                             capture_output=True, text=True, timeout=30)
+        self.assertEqual(out.returncode, 0, out.stderr)
+
     def test_opencode_that_prints_nothing(self):
         out, _ = self.run_agent("\n---\nError: Not logged in\n---\n1", LLM_API_KEY="k")
         result = json.loads(out.stdout)
```

---

### Incident Patch 2: `d53a8f01` (2026-12-23)
**Commit Message**: fix(opencode): block '..' path traversal in permissions and harden summary parsing

**File**: `scripts/opencode_agent.py` (modified, +26/-6)
```diff
@@ -37,6 +37,7 @@
 import argparse
 import fnmatch
 import json
+import math
 import os
 import re
 import shutil
@@ -47,13 +48,17 @@
 import time
 from pathlib import Path
 
-from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants
+_SCRIPTS_DIR = str(Path(__file__).resolve().parent)
+if _SCRIPTS_DIR not in sys.path:
+    sys.path.insert(0, _SCRIPTS_DIR)
+from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants   # noqa: E402
 
 ROOT = Path(__file__).resolve().parent.parent
 AGENT = "tester"
 NOT_FOR_OPENCODE = ("ANTHROPIC_API_KEY", "ANTHROPIC_AUTH_TOKEN", "CLAUDE_CODE_OAUTH_TOKEN", "LLM_API_KEY",
                     "GITHUB_TOKEN", "OPENAI_API_KEY", "CODEX_API_KEY", "ARTIFACT_PASSPHRASE")
 REFUSED = (">", "<", "$", "`")   # redirections, variables, command substitution: see the docstring
+TRAVERSAL = ("..", "../*", "*/..", "*/../*")   # parent-directory traversal under allowed read/edit globs
 SKIP = ("ls", "mkdir")   # their paths are not checked: see the docstring
 ADB = ("shell", "exec-out", "logcat", "devices")   # they touch no file of this machine: see the docstring
 # SYSTEM_PROMPT.md names Claude Code's tools: what they are called here
@@ -81,6 +86,8 @@ def permissions(commands, reads, writes):
             rules += [{"action": action, "resource": p, "effect": "allow"},
                       {"action": action, "resource": p + "/*", "effect": "allow"}]
     rules += [{"action": "shell", "resource": f"*{c}*", "effect": "deny"} for c in REFUSED]
+    for action in ("read", "edit"):
+        rules += [{"action": action, "resource": pattern, "effect": "deny"} for pattern in TRAVERSAL]
     return rules
 
 
@@ -117,12 +124,25 @@ def summary(events, model, stopped, code, errors, seconds):
                             ("cache_creation_input_tokens", cache.get("write"))):
                 if isinstance(n, int) and not isinstance(n, bool):
                     usage[mine] += n
-            if isinstance(part.get("cost"), (int, float)) and not isinstance(part.get("cost"), bool):
-                cost += part["cost"]
+            step_cost = part.get("cost")
+            if isinstance(step_cost, (int, float)) and not isinstance(step_cost, bool) and math.isfinite(step_cost):
+                cost += step_cost
         elif kind == "error":
-            err = e.get("error") if isinstance(e.get("error"), dict) else {}
-            status = f", HTTP {err['status']}" if isinstance(err.get("status"), int) else ""
-            failure = f"OpenCode error {err.get('type') or 'unknown'}{status}: {err.get('message') or ''}"
+            raw_err = e.get("error")
+            err = raw_err if isinstance(raw_err, dict) else {}
+            raw_status = err.get("status")
+            status = (
+                f", HTTP {raw_status}"
+                if isinstance(raw_status, int) and not isinstance(raw_status, bool)
+                else ""
+            )
+            msg = err.get("message")
+            if not msg:
+                msg = (
+                    raw_err if isinstance(raw_err, str)
+                    else (e.get("message") if isinstance(e.get("message"), str) else "")
+                )
+            failure = f"OpenCode error {err.get('type') or 'unknown'}{status}: {msg}"
     if not failure and not turns and not last:
         failure = errors[-2000:] or "OpenCode ended with no command and no answer"
     finished = any(e.get("type") == "step_finish" for e in events)
```

**File**: `tests/test_opencode_agent.py` (modified, +58/-2)
```diff
@@ -129,8 +129,11 @@ def test_same_commands_and_files_as_claude(self):
         # the refusals come after every allow rule, so none can lift them
         last_allow = max(i for i, r in enumerate(rules) if r["effect"] == "allow")
         refusals = rules[last_allow + 1:]
-        self.assertTrue(all(r["effect"] == "deny" and r["action"] == "shell" for r in refusals))
-        self.assertEqual([r["resource"] for r in refusals], ["*>*", "*<*", "*$*", "*`*"])
+        self.assertTrue(all(r["effect"] == "deny" for r in refusals))
+        self.assertEqual([r["resource"] for r in refusals if r["action"] == "shell"], ["*>*", "*<*", "*$*", "*`*"])
+        for action in ("read", "edit"):
+            self.assertEqual([r["resource"] for r in refusals if r["action"] == action],
+                             ["..", "../*", "*/..", "*/../*"], action)
 
     def test_what_the_rules_let_through(self):
         rules = self.rules()
@@ -193,11 +196,22 @@ def test_what_the_rules_let_through(self):
             ("read", "AGENT_BRIEF.md", "allow"),
             ("read", "briefs/reproduce.md", "allow"),
             ("read", "results/anna/01.png", "allow"),
+            ("read", "results/anna/01..02.png", "allow"),
             ("read", ".git/config", "deny"),
             ("read", "scripts/llm_env.sh", "deny"),
+            ("read", "results/../.git/config", "deny"),
+            ("read", "briefs/../.git/config", "deny"),
+            ("read", "results/anna/../../.git/config", "deny"),
+            ("read", "results/..", "deny"),
+            ("read", "../.git/config", "deny"),
+            ("read", "..", "deny"),
             ("edit", "results/anna/report.md", "allow"),
+            ("edit", "results/anna/step..1.md", "allow"),
             ("edit", "scripts/android/screen.py", "deny"),
             ("edit", "AGENT_BRIEF.md", "deny"),
+            ("edit", "results/../scripts/android/screen.py", "deny"),
+            ("edit", "results/anna/../../AGENT_BRIEF.md", "deny"),
+            ("edit", "results/..", "deny"),
             ("webfetch", "https://example.com", "deny"),
             ("subagent", "general", "deny"),
             ("skill", "anything", "deny"),
@@ -354,6 +368,48 @@ def test_an_error_after_a_step_still_fails(self):
         out, _ = self.run_agent(scenario, LLM_API_KEY="k")
         self.assertEqual(json.loads(out.stdout)["subtype"], "error")
 
+    def test_summary_handles_non_dict_errors_bool_status_and_non_finite_cost(self):
+        for event, expected_status, needle in (
+            ({"type": "error", "error": "API error: 401 unauthorized"}, "auth", "401 unauthorized"),
+            ({"type": "error", "message": "HTTP 429 too many requests"}, "rate_limit", "HTTP 429"),
+        ):
+            res = opencode_agent.summary([event], "openrouter/m", False, 1, "", 0.5)
+            self.assertEqual(res["subtype"], "error")
+            self.assertIn(needle, res["result"])
+            output = self.tmp / "agent-output.json"
+            output.write_text(json.dumps(res), encoding="utf-8")
+            self.assertEqual(agent_status.classify(output, self.tmp / "none.txt")[0], expected_status)
+
+        bool_status = opencode_agent.summary(
+            [{"type": "error", "error": {"type": "provider.api", "message": "boom", "status": True}}],
+            "openrouter/m", False, 1, "", 0.5,
+        )
+        self.assertNotIn("HTTP True", bool_status["result"])
+        self.assertIn("boom", bool_status["result"])
+
+        mixed_cost = opencode_agent.summary(
+            [
+                {"type": "tool_use"},
+                {"type": "step_finish", "part": {"cost": 0.25}},
+                {"type": "step_finish", "part": {"cost": float("nan")}},
+                {"type": "step_finish", "part": {"cost": float("inf")}},
+                {"type": "text", "part": {"text": "done"}},
+            ],
+            "openrouter/m", False, 0, "", 1.0,
+        )
+        self.assertEqual(mixed_cost["total_cost_usd"], 0.25)
+
+        only_bad_cost = opencode_agent.summary(
+            [{"type": "tool_use"}, {"type": "step_finish", "part": {"cost": float("inf")}}],
+            "openrouter/m", False, 0, "", 1.0,
+        )
+        self.assertNotIn("total_cost_usd", only_bad_cost)
+
+    def test_importable_from_repo_root(self):
+        out = subprocess.run([sys.executable, "-c", "import scripts.opencode_agent"], cwd=ROOT,
+                             capture_output=True, text=True, timeout=30)
+        self.assertEqual(out.returncode, 0, out.stderr)
+
     def test_opencode_that_prints_nothing(self):
         out, _ = self.run_agent("\n---\nError: Not logged in\n---\n1", LLM_API_KEY="k")
         result = json.loads(out.stdout)
```

---

### Incident Patch 3: `5ade1d31` (2026-12-23)
**Commit Message**: Merge pull request #149 from brixtonpham/fix/ecr-trace-adb-text-parsing

fix(ecr-trace): parse display flags and POSIX shell quoting in adb input text

**File**: `scripts/ecr_trace.py` (modified, +22/-6)
```diff
@@ -27,6 +27,7 @@
 import json
 import os
 import re
+import shlex
 import stat
 import sys
 import tempfile
@@ -234,11 +235,14 @@ def ends_of(direction, x1, y1, x2, y2, width, height):
 
 COMMANDS = {"tap", "swipe", "text", "keyevent", "draganddrop", "press", "roll", "motionevent", "keycombination"}
 SOURCES = {"touchscreen", "keyboard", "mouse", "touchpad", "stylus", "dpad", "gamepad", "trackball", "joystick", "touchnavigation"}
+INPUT_TEXT = re.compile(r"^\s*input\s+(?:(?:%s|-d\s+\S+)\s+)*text\s+(.*)$" % "|".join(sorted(SOURCES)), re.S)
 
 
 def input_args(fields):
     """['shell', 'input', 'tap', '1', '2'] or ['shell', 'input tap 1 2'] -> ['tap', '1', '2'].
     A source before the command (`input touchscreen tap`) and a display (`-d 0`) are dropped."""
+    if fields[:1] != ["shell"]:
+        return []
     words = " ".join(fields[1:]).split()
     if words[:1] != ["input"]:
         return []
@@ -268,12 +272,20 @@ def launch_of(fields, app_id):
 
 def text_typed_with_adb(fields):
     """The text of `adb shell input text ...`, as the phone got it: %s is a space, quotes and backslashes are the shell's."""
+    if fields[:1] != ["shell"]:
+        return ""
     raw = " ".join(fields[1:])
-    found = re.search(r"\binput\s+(?:(?:%s)\s+)?text\s+(.*)$" % "|".join(sorted(SOURCES)), raw, re.S)
+    found = INPUT_TEXT.match(raw)
     text = found.group(1).strip() if found else ""
-    if len(text) >= 2 and text[0] == text[-1] and text[0] in "'\"":
-        text = text[1:-1]
-    return re.sub(r"\\(.)", r"\1", text).replace("%s", " ")
+    if not text:
+        return ""
+    try:
+        unquoted = " ".join(shlex.split(text, comments=False, posix=True))
+    except ValueError:
+        if len(text) >= 2 and text[0] == text[-1] and text[0] in "'\"":
+            text = text[1:-1]
+        unquoted = re.sub(r"\\(.)", r"\1", text)
+    return unquoted.replace("%s", " ")
 
 
 def left_out(lines):
@@ -420,8 +432,12 @@ def named(text):
                         add({"kind": "hideKeyboard"})
                     else:
                         add({"kind": "pressKey", "key": KEYS[key]})
-            elif args[:1] == ["text"] and text_typed_with_adb(fields[2:]):
-                add({"kind": "inputText", "text": {"param": named(text_typed_with_adb(fields[2:]))}})   # adb adds to the field
+            elif args[:1] == ["text"]:
+                typed = text_typed_with_adb(fields[2:])
+                if typed:
+                    add({"kind": "inputText", "text": {"param": named(typed)}})   # adb adds to the field
+                else:
+                    skipped.append(line.strip())
             elif args:
                 skipped.append(line.strip())
 
```

**File**: `tests/test_ecr_trace.py` (modified, +50/-0)
```diff
@@ -2,6 +2,7 @@
 screen trees written by hand, no phone."""
 import json
 import os
+import shlex
 import stat
 import subprocess
 import sys
@@ -344,6 +345,55 @@ def test_long_press_text_typed_with_adb_and_several_keys(self):
         self.assertEqual(tracer.left_out(skipped), "keyevent KEYCODE_TAB, draganddrop")
         self.assertEqual(tracer.left_out(["0\tadb\tshell\tinput\tsecret words here"]), "other")   # never a text
 
+    def test_adb_input_text_handles_display_flag_and_shell_quoting(self):
+        quoted_name = shlex.quote("O'Brien")
+        actions, values, skipped = self.actions(
+            "0\tadb\tshell\tinput\t-d\t0\ttext\tBuy%smilk",
+            f"0\tadb\tshell\tinput\ttouchscreen\t-d\t0\ttext\t{quoted_name}",
+            "0\tadb\tshell\tinput\t-d\t0\tkeyboard\ttext\t'it'\\''s%sok'",
+            "0\tadb\tshell\tinput\ttext\t'C:\\tmp\\a'",
+            '0\tadb\tshell\tinput\ttext\t"say \\"hi\\""',
+            "0\tadb\tshell\tinput\ttext\tdon't",
+            "0\tadb\tshell\tinput\t-d\ttext\tfoo",
+        )
+        self.assertEqual(actions, [
+            {"kind": "inputText", "text": {"param": "TEXT_1"}},
+            {"kind": "inputText", "text": {"param": "TEXT_2"}},
+            {"kind": "inputText", "text": {"param": "TEXT_3"}},
+            {"kind": "inputText", "text": {"param": "TEXT_4"}},
+            {"kind": "inputText", "text": {"param": "TEXT_5"}},
+            {"kind": "inputText", "text": {"param": "TEXT_6"}},
+        ])
+        self.assertEqual(values, {
+            "TEXT_1": "Buy milk",
+            "TEXT_2": "O'Brien",
+            "TEXT_3": "it's ok",
+            "TEXT_4": r"C:\tmp\a",
+            "TEXT_5": 'say "hi"',
+            "TEXT_6": "don't",
+        })
+        self.assertEqual(len(skipped), 1)
+        self.assertEqual(tracer.text_typed_with_adb(["shell", "input", "-d", "text", "foo"]), "")
+        self.assertEqual(tracer.input_args(["logcat", "input", "tap", "1", "2"]), [])
+        self.assertEqual(tracer.text_typed_with_adb(["logcat", "input", "text", "secret"]), "")
+
+    def test_adb_quoted_typed_text_is_parameterized_when_tapped_on_screen(self):
+        (self.dir / "02.xml").write_text(
+            LOGIN.replace('text="Sign in" resource-id="app:id/submit"', 'text="O\'Brien" resource-id="app:id/submit"'),
+            encoding="utf-8",
+        )
+        quoted = shlex.quote("O'Brien")
+        trace, values, skipped = tracer.build([
+            self.screen,
+            f"0\tadb\tshell\tinput\ttext\t{quoted}",
+            f"0\tscreen\t{self.dir / '02.xml'}\t1080\t2400",
+            "0\tadb\tshell\tinput\ttap\t500\t660",
+        ], PERSONA, "com.example.todo", NOW)
+        self.assertEqual(skipped, [])
+        self.assertEqual(values, {"TEXT_1": "O'Brien"})
+        self.assertEqual(trace["steps"][-1]["action"]["target"], {"text": {"param": "TEXT_1"}})
+        self.assertNotIn("O'Brien", json.dumps(trace))
+
     def test_emptying_a_field_is_a_step_of_the_path(self):
         actions, values, skipped = self.actions(
             "0\ttype\tApples", "0\ttype\t",                                  # type.py "" empties the field
```

#### Recent Merged Pull Requests:
- **PR #149** (2026-12-23): fix(ecr-trace): parse display flags and POSIX shell quoting in adb input text (@brixtonpham)
- **PR #148** (2026-12-23): fix(codex): harden summary parsing and provider URL validation (@brixtonpham)
- **PR #147** (2026-12-23): fix(opencode): block '..' path traversal in permissions and harden summary parsing (@brixtonpham)
- **PR #146** (2026-12-23): fix(flutter): validate FVM version ref and use fixed-string match (@RobinALG87)
- **PR #145** (2026-12-23): fix(bug-report): reject dot-segment owner/repo paths in gh api lookup (@RobinALG87)
- **PR #144** (2026-12-23): fix(ios): propagate non-zero exit code from type.py CLI (@RobinALG87)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. Empirical Invariant Guard in opencode_agent.py

**RULE**:
When implementing operations in `scripts/opencode_agent.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pierridotite/mobile-agent-testers. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2feb4752`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/opencode_agent.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
import math
_SCRIPTS_DIR = str(Path(__file__).resolve().parent)
if _SCRIPTS_DIR not in sys.path:
    sys.path.insert(0, _SCRIPTS_DIR)
from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants   # noqa: E402
TRAVERSAL = ("..", "../*", "*/..", "*/../*")   # parent-directory traversal under allowed read/edit globs
    for action in ("read", "edit"):
        rules += [{"action": action, "resource": pattern, "effect": "deny"} for pattern in TRAVERSAL]
            step_cost = part.get("cost")
            if isinstance(step_cost, (int, float)) and not isinstance(step_cost, bool) and math.isfinite(step_cost):
                cost += step_cost
            raw_err = e.get("error")
            err = raw_err if isinstance(raw_err, dict) else {}
            raw_status = err.get("status")
            status = (
                f", HTTP {raw_status}"
                if isinstance(raw_status, int) and not isinstance(raw_status, bool)
                else ""
            )
            msg = err.get("message")
            if not msg:
                msg = (
                    raw_err if isinstance(raw_err, str)
                    else (e.get("message") if isinstance(e.get("message"), str) e
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants
            if isinstance(part.get("cost"), (int, float)) and not isinstance(part.get("cost"), bool):
                cost += part["cost"]
            err = e.get("error") if isinstance(e.get("error"), dict) else {}
            status = f", HTTP {err['status']}" if isinstance(err.get("status"), int) else ""
            failure = f"OpenCode error {err.get('type') or 'unknown'}{status}: {err.get('message') or ''}"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2feb4752` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
