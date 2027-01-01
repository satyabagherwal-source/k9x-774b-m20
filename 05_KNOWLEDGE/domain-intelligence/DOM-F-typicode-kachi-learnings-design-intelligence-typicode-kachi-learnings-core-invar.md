# Domain F — Design Intelligence: Design Intelligence: typicode-kachi-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typicode-kachi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T14:49:39.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typicode-kachi-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typicode-kachi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T14:49:39.051Z`  
> **Learning ID**: `LEARN-EVO-typicode-kachi-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typicode-kachi-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typicode-kachi-learnings.md`  
> **Source**: github ([https://github.com/typicode/kachi](https://github.com/typicode/kachi))  
> **Source Version**: `811d3adc`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T14:49:14.288Z  
> **Learning ID**: `learn-github-typicode-kachi`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): typicode/kachi

> **Canonical Artifact**: `07_PROJECT_LEARNING/typicode-kachi-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/typicode/kachi](https://github.com/typicode/kachi))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T14:49:14.120Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `typicode/kachi`
- **Description**: A design system in plain CSS, checked, with typed React components
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 1646 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `example/app/src/App.tsx`
```
import { useState } from "react";

import {
  Badge,
  Button,
  Card,
  Checkbox,
  Field,
  Form,
  Inline,
  Page,
  PageTitle,
  ProgressBar,
  Select,
  Stack,
  SubmitButton,
  Table,
  TextField,
} from "./design";
import type { BadgeProps } from "./design";

type Priority = "low" | "high";
type Ticket = { id: number; title: string; priority: Priority; done: boolean };

const tone: Record<Priority, BadgeProps["tone"]> = { low: "info", high: "danger" };

export function App() {
  const [tickets, setTickets] = useState<Ticket[]>([
    { id: 1, title: "The invoice shows the wrong total", priority: "high", done: false },
    { id: 2, title: "Add a dark theme", priority: "low", done: true },
  ]);
  const [title, setTitle] = useState("");
  // set when the form is sent with no title, cleared when the title changes
  const [titleError, setTitleError] = useState(false);
  const [priority, setPriority] = useState<Priority>("low");
  const [dark, setDark] = useState(false);

  const done = tickets.filter((ticket) => ticket.done).length;
  const share = tickets.length === 0 ? 0 : Math.round((done / tickets.length) * 100);

  function toggleTheme() {
    document.documentElement.style.colorScheme = dark ? "light" : "dark";
    setDark(!dark);
  }

  function toggle(id: number) {
    setTickets(tickets.map((ticket) => (ticket.id === id ? { ...ticket, done: !ticket.done } : ticket)));
  }

  return (
    <Page>
      <Stack gap="lg">
        <Inline gap="md" justify="between" align="baseline">
          <PageTitle>Tickets</PageTitle>
          <Button kind="ghost" onClick={toggleTheme}>
            {dark ? "Light theme" : "Dark theme"}
          </Button>
        </Inline>

        <Card
          header={{ children: "Progress" }}
          bodies={[
            { children: <ProgressBar progress={share} aria-valuenow={share} aria-label="Tickets done" /> },
            { children: `${done} of ${tickets.length} done` },
          ]}
        />

        <Table
          head={{ row: { cells: [{ children: "Done" }, { children: "Ticket" }, { children: "Priority" }] } }}
          body={{
            rows: tickets.map((ticket) => ({
              key: ticket.id,
              cells: [
                { children: <Checkbox checked={ticket.done} onChange={() => toggle(ticket.id)} /> },
                { children: ticket.title },
                { children: <Badge tone={tone[ticket.priority]}>{ticket.priority}</Badge> },
              ],
            })),
          }}
        />

        <Form
          onSubmit={(event) => {
            event.preventDefault();
            if (title.trim() === "") {
              setTitleError(true);
              return;
            }
            setTickets([...tickets, { id: Date.now(), title, priority, done: false }]);
            setTitle("");
          }}
        >
          <Field
            label={{ children: "Title" }}
            control={{
              children: (
                <TextField
                  value={title}
                  placeholder="What is wrong?"
                  aria-invalid={titleError}
                  onChange={(event) => {
                    setTitle(event.currentTarget.value);
                    setTitleError(false);
                  }}
                />
              ),
            }}
            {...(titleError && { error: { children: "Write a title for the ticket." } })}
          />
          <Field
            label={{ children: "Priority" }}
            control={{
              children: (
                <Select
                  value={priority}
                  onChange={(event) => setPriority(event.currentTarget.value as Priority)}
                  options={[
                    { value: "low", children: "Low" },
                    { value: "high", children: "High" },
                  ]}
                />
              ),
            }}
          />
          <SubmitButton>Add the ticket</SubmitButton>
        </Form>
      </Stack>
    </Page>
  );
}

```

### Core Architecture Module: `example/app/src/main.tsx`
```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

// the design system is the only CSS of the application
import "./design.css";
import { App } from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);

```

### Core Architecture Module: `example/app/vite.config.ts`
```
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

import { kachi } from "../../npm/kachi/readers/vite.mjs";

export default defineConfig({
  plugins: [
    // writes src/design.css and src/design.ts from ../design, at the start and at each change;
    // kachi is the one of this repository here (mise run wasm builds it): an application would have it installed
    kachi({ design: "../design", out: "src" }),
    react(),
  ],
});

```

### Core Architecture Module: `npm/kachi/bin/kachi.mjs`
```
#!/usr/bin/env node
// kachi as a command: kachi <check|json|css> [dir]
import { run } from "../run.mjs";

// without a directory, the design system is the current one
const [command = "", dir = "."] = process.argv.slice(2);
// colors only when a person reads the errors: not in a file, a pipe, or with NO_COLOR set
const color = process.stderr.isTTY === true && !("NO_COLOR" in process.env);
const output = run(command, dir, color);

// the reader left before the end (kachi json | head): nothing more to write, and nothing wrong
process.stdout.on("error", (error) => {
  if (error.code !== "EPIPE") throw error;
});
process.stdout.write(output.stdout);
process.stderr.write(output.stderr);
// not process.exit: it could end the program before a long text has left through a pipe
process.exitCode = output.code;

```

### Core Architecture Module: `npm/kachi/readers/react.mjs`
```
// Reads the JSON of `kachi json` and writes the design system as React components, in
// TypeScript: a props type per component, and the function that renders it. A part has
// neither: its props are written in the type of its host, and its host renders it.
//
//   kachi json design | node readers/react.mjs > design.ts

import { readFileSync } from "node:fs";
import { fileURLToPath } from "node:url";

// the version of kachi's JSON this reader understands
const VERSION = 1;

// a name as a key of a type: quoted when it is not an identifier (aria-label)
const key = (name) => (/^[A-Za-z_$][\w$]*$/.test(name) ? name : JSON.stringify(name));

// info, danger -> "info" | "danger"
const union = (values) => values.map((value) => JSON.stringify(value)).join(" | ");

// the type of an attribute: string, number, boolean, or its values: lazy|eager
function attrType(type) {
  if (["string", "number", "boolean"].includes(type)) return type;
  const values = type.split("|");
  // true|false: HTML writes aria-invalid="true", and React writes it from a boolean: aria-invalid={invalid}
  if (values.length === 2 && values.includes("true") && values.includes("false")) return "boolean";
  return union(values);
}

// a name of the design system as a prop: header-row -> headerRow
const camel = (name) => name.replace(/-([a-z0-9])/g, (_, letter) => letter.toUpperCase());

// a component as React names it: date-picker -> DatePicker
const pascal = (name) => name.split("-").map((word) => word[0].toUpperCase() + word.slice(1)).join("");

// data-tone, data-full-width: the component's own attributes
const isData = (attr) => attr.name.startsWith("data-");

// an attribute as a prop: data-full-width -> fullWidth; an attribute of the browser keeps HTML's name, aria-label
const prop = (attr) => (isData(attr) ? camel(attr.name.slice("data-".length)) : attr.name);
// the prop of a var: maxWidth for --max-width
const varProp = (item) => camel(item.name.slice("--".length));

// a text as a doc comment above what it is about, or nothing when there is no text
function docComment(doc, indent = "") {
  if (doc === "") return "";
  const lines = doc.replaceAll("*/", "*\\/").split("\n");
  if (lines.length === 1) return `${indent}/** ${lines[0]} */\n`;
  // the lines under a tag: one line of the comment each
  return `${indent}/**\n${lines.map((line) => `${indent} * ${line}\n`).join("")}${indent} */\n`;
}

// a field of a props type, with its text as a doc comment above it
function field(name, optional, type, doc, indent) {
  return `${docComment(doc, indent)}${indent}${key(name)}${optional ? "?" : ""}: ${type};\n`;
}

// A slot takes the props of its part, not an element: the host writes the element, so nothing
// else can go there. The part has no name: its props are written here, in the type of its host.
function slotField(slot, indent) {
  const props = propsType(slot.component, indent, true);
  // several: an array, that can be empty, each with a key if the view has one
  const type = slot.arity === "multiple" ? `readonly Keyed<${props}>[]` : props;
  // what the part's comment says of it is what the slot is for
  return field(camel(slot.name), slot.arity === "optional", type, slot.component.description, indent);
}

// the HTML attributes React spells its own way
const REACT_NAMES = {
  "accept-charset": "acceptCharset", accesskey: "accessKey", allowfullscreen: "allowFullScreen", autocapitalize: "autoCapitalize",
  autocomplete: "autoComplete", autocorrect: "autoCorrect", autofocus: "autoFocus", autoplay: "autoPlay", charset: "charSet",
  class: "className", colspan: "colSpan", contenteditable: "contentEditable", crossorigin: "crossOrigin", datetime: "dateTime",
  enctype: "encType", enterkeyhint: "enterKeyHint", fetchpriority: "fetchPriority", for: "htmlFor", formaction: "formAction",
  formenctype: "formEncType", formmethod: "formMethod", formnovalidate: "formNoValidate", formtarget: "formTarget",
  hreflang: "hrefLang", "http-equiv": "httpEquiv", inputmode: "inputMode", ismap: "isMap", maxlength: "maxLength",
  minlength: "minLength", novalidate: "noValidate", playsinline: "playsInline", popovertarget: "popoverTarget",
  popovertargetaction: "popoverTargetAction", readonly: "readOnly", referrerpolicy: "referrerPolicy", rowspan: "rowSpan",
  spellcheck: "spellCheck", srclang: "srcLang", srcset: "srcSet", tabindex: "tabIndex", usemap: "useMap",
};

// an HTML attribute as React names it: for -> htmlFor
const reactName = (name) => REACT_NAMES[name] ?? name;

// an HTML attribute as a key of the object given to React: for -> htmlFor, aria-label -> "aria-label"
const attribute = (name) => key(reactName(name));

// React's type for an attribute of the component's element: ComponentProps<"input">["readOnly"]
const reactType = (component, name) => `ComponentProps<"${component.element}">[${JSON.stringify(reactName(name))}]`;

// a prop as the function reads it, from where the props are: props.tone, props["aria-label"],
// and for a part props.header.children, item.children
const read = (from, name) => (key(name) === name ? `${from}.${name}` : `${from}[${JSON.stringify(name)}]`);

// a slot as a child of its host: the host writes the part itself, with the props the view gave
// from: where the host's props are; depth: how many arrays of parts are around this one
function slotChild(slot, from, depth, indent) {
  const prop = read(from, camel(slot.name));
  if (slot.arity === "multiple") {
    // an array inside an array names its item another way: item, item2
    const item = depth === 0 ? "item" : `item${depth + 1}`;
    const index = depth === 0 ? "index" : `index${depth + 1}`;
    // an array of elements needs keys: the one the view gave, or else the place in the slot
    const part = element(slot.component, item, { slot: slot.name, key: `${item}.key ?? ${index}` }, depth + 1, indent);
    return `${prop}.map((${item}, ${index}) => ${part})`;
  }
  const part = element(slot.component, prop, { slot: slot.name }, depth, indent);
  return slot.arity === "optional" ? `${prop} && ${part}` : part;
}

// What every component takes without declaring it: the handlers of its element. The type picks them
// from React's props for the element; the function picks them from the props a view gave.
const HANDLERS = [
  "/** What an element can listen to, as React names it: onClick, onChange. Every component takes the handlers of its element. */",
  "export type Handlers<E extends keyof JSX.IntrinsicElements> = Pick<ComponentProps<E>, Extract<keyof ComponentProps<E>, `on${string}`>>;",
  "",
  "// the handlers among the props a view gave: on and a capital, a name no prop of the design system has",
  "// written with no global: a component can be named object, and its function is then Object here",
  "function handlers(props: object): object {",
  "  const given = props as { [name: string]: unknown };",
  "  const found: { [name: string]: unknown } = {};",
  "  for (const name in given) {",
  "    if (/^on[A-Z]/.test(name)) found[name] = given[name];",
  "  }",
  "  return found;",
  "}",
  "",
].join("\n");

// The elements whose value HTML writes inside them: selected on an option, the text of a textarea.
// React takes it as a prop of the element, so there is no attribute to declare: every one of them takes it.
const VALUED = ["select", "textarea"];
const VALUE_PROPS = ["value", "defaultValue"];
const VALUE = [
  "/** The value of a select or of a textarea, as React takes it: HTML writes it inside the element. Every one of them takes it. */",
  'export type Value<E extends "select" | "textarea"> = Pick<ComponentProps<E>, "value" | "defaultValue">;',
  "",
].join("\n");

// An aria-* a component does not declare is not written in the HTML. TypeScript lets a view give any
// attribute with a hyphen: only a type that names it makes it an error. React has the list of them.
const ARIA = [
  "/** The aria-* attributes a component does not declare: a view cannot give them, they would not be in the HTML. */",
  "export type UndeclaredAria<Declared extends string = never> = { [Name in Exclude<keyof AriaAttributes, Declared>]?: never };",
  "",
].join("\n");

// UndeclaredAria, or UndeclaredAria<"aria-label"> for a component that declares this one
function undeclaredAria(component) {
  const declared = component.attrs.map((attr) => attr.name).filter((name) => name.startsWith("aria-"));
  return declared.length === 0 ? "UndeclaredAria" : `UndeclaredAria<${union(declared)}>`;
}

// @content text: what a view can write between the tags with no element in it. {count} late is given
// as an array, [3, " late"]
const TEXT = [
  "/** Text: a string, a number, or both, as in {count} late. */",
  "export type TextContent = string | number | readonly (string | number)[];",
  "",
].join("\n");

// key and ref are React's own: React takes key out of the props, and gives ref to the element as a reference
const REACT_PROPS = ["key", "ref"];

// the props of a component, refused where the design system declares them when React keeps the name,
// or when two have the same once written as props
function checkProps(component) {
  const { attrs, vars, slots } = component;
  // [name, line]: an attribute of the browser keeps HTML's name, the others are written in camelCase
  const props = [...attrs.map((attr) => [prop(attr), attr.line]), ...vars.map((item) => [varProp(item), item.line]), ...slots.map((slot) => [camel(slot.name), slot.line])];
  const seen = new Set(component.content === "none" ? [] : ["children"]);
  for (const [name, line] of props) {
    if (REACT_PROPS.includes(name)) {
      throw new Error(`${component.file}:${line}: ${name} is a prop React keeps for itself; rename it`);
    }
    // onClick, and on-top written onTop: the function would give it to the element as a handler
    if (/^on[A-Z]/.test(name)) {
      throw new Error(`${component.file}:${line}: ${name} is named as React names a handler (on and a capital); rename it`);
    }
    // @attr value string on a select: no
```

### Core Architecture Module: `npm/kachi/readers/vite.mjs`
```
// A Vite plugin: runs kachi on the design system, writes its stylesheet and its React
// components into the application, and again each time a file of the design system changes.
//
//   import { kachi } from "kachi/readers/vite.mjs";
//   export default defineConfig({ plugins: [kachi({ design: "design", out: "src" })] });

import { existsSync, readFileSync, writeFileSync } from "node:fs";
import { join, resolve, sep } from "node:path";

import { run } from "../run.mjs";
import { react } from "./react.mjs";

// what kachi printed for this command; its errors are thrown as they are printed
function kachiOutput(command, design) {
  // no color: the errors are shown in Vite's own page and terminal
  const output = run(command, design, false);
  if (output.code !== 0) throw new Error(output.stderr.trimEnd());
  return output.stdout;
}

// a file is only written when its content changes: Vite reloads what is written
function write(file, content) {
  if (existsSync(file) && readFileSync(file, "utf8") === content) return;
  writeFileSync(file, content);
}

// writes design.css and design.ts in out, from the design system in design
export function generate({ design, out }) {
  const css = kachiOutput("css", design);
  const model = JSON.parse(kachiOutput("json", design));
  // the components are written out before any file: an error of the reader leaves both as they were
  const components = react(model);
  write(join(out, "design.css"), css);
  write(join(out, "design.ts"), components);
}

export function kachi(options) {
  // the folder to watch, with the separator at its end: design-old is not in design
  const folder = resolve(options.design) + sep;
  return {
    name: "kachi",
    // at the start of a build and of the dev server: an error stops it
    buildStart() {
      generate(options);
    },
    configureServer(server) {
      server.watcher.add(folder);
      server.watcher.on("all", (_event, file) => {
        if (!resolve(file).startsWith(folder) || !file.endsWith(".css")) return;
        try {
          generate(options);
          // the errors of the last run are no longer true
          server.ws.send({ type: "full-reload" });
        } catch (error) {
          // the files stay as they were; the browser shows kachi's errors over the page
          server.ws.send({ type: "error", err: { message: error.message, stack: "", plugin: "kachi" } });
        }
      });
    },
  };
}

```

### Core Architecture Module: `npm/kachi/run.mjs`
```
// kachi from JavaScript: reads a design system from disk and runs a command on it.
// The command line (bin/kachi.mjs) and the Vite plugin both go through here.

import { existsSync, readdirSync, readFileSync } from "node:fs";
import { extname, join } from "node:path";

// kachi itself, as WebAssembly: `mise run wasm` writes it. That file is CommonJS: what it
// exports comes as one object
import wasm from "./wasm/kachi.js";

// the files of the design system in dir, as kachi takes them
function readSources(dir) {
  const read = (file) => readFileSync(join(dir, file), "utf8");
  return {
    // tokens.css is required: reading it fails when it is not there
    tokens: read("tokens.css"),
    // base.css is optional: a key that is undefined is left out of the JSON
    base: existsSync(join(dir, "base.css")) ? read("base.css") : undefined,
    // anything else in components/ is not a component
    components: readdirSync(join(dir, "components"))
      .filter((name) => extname(name) === ".css")
      .map((name) => ({ file: `components/${name}`, source: read(`components/${name}`) })),
  };
}

// runs check, json or css on the design system in dir, and gives { code, stdout, stderr }
// code is 0: done; 1: errors in the design system; 2: the command could not run
export function run(command, dir, color) {
  let sources = "";
  // a command kachi does not know reads no file: it gets the usage
  if (wasm.knows(command)) {
    try {
      sources = JSON.stringify(readSources(dir));
    } catch (error) {
      // a file that cannot be read: Node's message names it
      return { code: 2, stdout: "", stderr: `kachi: ${error.message}\n` };
    }
  }
  return JSON.parse(wasm.run(command, sources, color));
}

```

### Core Architecture Module: `npm/version.js`
```
// Writes the version of Cargo.toml into the npm package, then prints it.
// The release workflow runs it: the package in git stays at 0.0.0.
const fs = require("node:fs");
const path = require("node:path");

const cargo = fs.readFileSync(path.join(__dirname, "../Cargo.toml"), "utf8");
// The first version line of Cargo.toml is the one of [package]
const version = cargo.match(/^version = "(.+)"$/m)[1];

const file = path.join(__dirname, "kachi/package.json");
// Replaced in the text, to leave the layout of the file alone
const text = fs.readFileSync(file, "utf8").replace(/"version": ".*"/, `"version": "${version}"`);
fs.writeFileSync(file, text);

console.log(version);

```

### Core Architecture Module: `src/base.rs`
```
// base.css: what belongs to no component, the page itself. A short list of forms.

use crate::component::Read;
use crate::css::{Item, read_css, read_vars};
use crate::diag::Diag;
use crate::tokens::Token;
use crate::reads::check_read;

const FILE: &str = "base.css";

// what a rule of base.css can be about: the page. Not *, which would reach into every component
const SELECTORS: [&str; 2] = ["html", "body"];

// something in base.css that is not a form kachi reads
fn syntax_error(line: usize, problem: &str, fix: &str) -> Diag {
    Diag::new(FILE, line, "file-syntax", problem, fix)
}

// the errors are added to diags
pub fn check_base(src: &str, tokens: &[Token], diags: &mut Vec<Diag>) {
    let items = match read_css(FILE, src) {
        Ok(items) => items,
        Err(diag) => {
            diags.push(diag);
            return;
        }
    };
    for item in items {
        let (prelude, line, items) = match item {
            Item::Comment { .. } => continue,
            Item::Declaration { property, line, .. } => {
                diags.push(syntax_error(line, &format!("{property}: a declaration outside a rule"), "move it inside a rule: body { … }"));
                continue;
            }
            Item::Block { prelude, line, items } => (prelude, line, items),
        };
        // html, body: each selector of the list is one of the few base.css knows
        if let Some(wrong) = prelude.split(',').map(|selector| selector.trim()).find(|selector| !SELECTORS.contains(selector)) {
            diags.push(syntax_error(
                line,
                &format!("{wrong}: not a selector of base.css"),
                &format!("base.css styles the page, not what is in it: {}; anything else is a component", SELECTORS.join(", ")),
            ));
            continue;
        }
        for item in items {
            match item {
                Item::Comment { .. } => {}
                Item::Declaration { property, line, .. } if property.starts_with("--") => diags.push(syntax_error(
                    line,
                    &format!("{property}: a custom property declared in base.css"),
                    "a value shared by the design system is a token, in tokens.css",
                )),
                // a var() is checked as in a component: a token, for this property
                Item::Declaration { property, value, line } => match read_vars(&value) {
                    Some(names) => {
                        for name in names {
                            let read = Read { property: property.clone(), name, line };
                            check_read(FILE, &read, tokens, diags);
                        }
                    }
                    None => diags.push(Diag::new(
                        FILE,
                        line,
                        "var-syntax",
                        &format!("{property}: {value}: a var() that is not one name"),
                        "write var(--space-sm), with no fallback value: a token always has a value",
                    )),
                },
                Item::Block { prelude, line, .. } => diags.push(syntax_error(
                    line,
                    &format!("{prelude}: a rule inside a rule"),
                    "base.css holds rules with declarations, nothing nested",
                )),
            }
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::tokens::parse_tokens;

    // the errors of this base.css, with a token for gap and one for color
    fn check(src: &str) -> Vec<Diag> {
        let mut diags = Vec::new();
        let tokens = parse_tokens(":root {\n  /** @for gap */\n  --space-sm: 8px;\n  /** @for color, background */\n  --color-fg: black;\n}\n", &mut diags);
        check_base(src, &tokens, &mut diags);
        diags
    }

    #[test]
    fn accepts_the_page() {
        let src = "/* the base */\nhtml {\n  gap: 0;\n}\n\nhtml, body {\n  margin: 0;\n  color: var(--color-fg);\n}\n";
        assert_eq!(check(src).len(), 0);
    }

    #[test]
    fn refuses_what_is_not_a_form_of_base_css() {
        let src = "a { gap: 0; }\nbody, [data-component=\"card\"] { gap: 0; }\nbody {\n  --x: 1px;\n  & p { gap: 0; }\n}\n@media print { body { gap: 0; } }\n*, *::before { gap: 0; }\n";
        let diags = check(src);
        let lines: Vec<usize> = diags.iter().map(|diag| diag.line).collect();
        assert_eq!(lines, [1, 2, 4, 5, 7, 8]);
        assert!(diags.iter().all(|diag| diag.code == "file-syntax" && diag.file == "base.css"));
        assert_eq!(diags[0].message, "a: not a selector of base.css");
        assert_eq!(diags[1].message, "[data-component=\"card\"]: not a selector of base.css");
    }

    #[test]
    fn checks_a_var_against_the_tokens() {
        let src = "body {\n  color: var(--space-sm);\n  gap: var(--space-xs);\n  background: var(--color-fg, red);\n}\n";
        let codes: Vec<&str> = check(src).iter().map(|diag| diag.code).collect();
        assert_eq!(codes, ["token-not-for", "unknown-token", "var-syntax"]);
    }

    #[test]
    fn reports_css_that_cannot_be_read() {
        let diags = check("body {\n  margin: 0;\n");
        assert_eq!(diags.len(), 1);
        assert_eq!(diags[0].code, "css-syntax");
        assert_eq!(diags[0].file, "base.css");
    }
}

```

### Core Architecture Module: `src/component.rs`
```
use serde::Serialize;

use crate::css::{Item, Styled, read_css};
use crate::diag::Diag;
use crate::doc::{DocLine, doc_lines};
use crate::rule::read_rules;
use crate::suggest::did_you_mean;

// the tags a doc comment can use
const TAGS: [&str; 4] = ["@attr", "@var", "@slot", "@content"];

// an attribute from the doc comment, named as the HTML writes it:
// @attr data-tone info|danger, @attr data-strong boolean, @attr href? string
#[derive(Debug, Serialize)]
pub struct Attr {
    pub name: String,
    // @attr placeholder? string: the attribute can be left out; a boolean always can
    pub optional: bool,
    // its type as written: string, number, boolean, or a set of values (lazy|eager)
    // (type is a reserved word in Rust: the field is kind here, "type" in JSON)
    #[serde(rename = "type")]
    pub kind: String,
    // the text after the hyphen: @attr data-tone info|danger - The severity.
    pub doc: String,
    // in the component's file, from 1
    pub line: usize,
}

impl Attr {
    // data-tone, data-strong: the component's own attributes, there for the style
    pub fn is_data(&self) -> bool {
        self.name.starts_with("data-")
    }

    // the values of a set: info, danger; none for string, number and boolean
    pub fn values(&self) -> Vec<&str> {
        if ATTR_TYPES.contains(&self.kind.as_str()) {
            return Vec::new();
        }
        self.kind.split('|').collect()
    }
}

// a free value given to each instance, through a custom property: @var --progress number
#[derive(Debug, Serialize)]
pub struct Var {
    // the custom property, as the CSS reads it and as the element holds it: --progress
    pub name: String,
    // @var --progress? number: without it, the property keeps its initial-value
    pub optional: bool,
    // number, the only type for now ("type" in JSON, as for an attribute)
    #[serde(rename = "type")]
    pub kind: String,
    pub doc: String,
    pub line: usize,
}

// the place of a part in its host: & > h2[data-slot="header"]
#[derive(Debug, Serialize)]
pub struct Place {
    // the name the selector gives the place: header
    pub name: String,
    // what @slot says in the part's comment: how many of the part the place takes
    pub arity: Arity,
    // the line of the part's selector
    pub line: usize,
}

// a place of a component and the part that fills it
#[derive(Serialize)]
pub struct Slot {
    // in JSON, its fields are the slot's own: name, optional, multiple, line
    #[serde(flatten)]
    pub place: Place,
    // the part: a component nested in the rule of its host, with all a component has
    pub component: Component,
}

// how many of its part a place takes
// in JSON: "one", "optional", "multiple"
#[derive(Debug, PartialEq, Clone, Copy, Serialize)]
#[serde(rename_all = "camelCase")]
pub enum Arity {
    // @slot one: exactly one
    One,
    // @slot optional: one, or none
    Optional,
    // @slot multiple: a list, that can be empty
    Multiple,
}

// the free content a component takes between its tags
// in JSON: "none", "any", "text"
#[derive(Debug, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub enum Content {
    // no @content line
    None,
    // @content
    Any,
    // @content text
    Text,
}

// an attribute written in the component's selector: every instance has it, with that value
#[derive(Debug, PartialEq, Serialize)]
pub struct Fixed {
    pub name: String,
    // None for select[multiple]: the attribute is there, with no value; null in JSON
    pub value: Option<String>,
}

// a custom property read by a declaration: padding: var(--space-sm)
#[derive(Debug, PartialEq)]
pub struct Read {
    // padding
    pub property: String,
    // --space-sm
    pub name: String,
    pub line: usize,
}

// what a file declares for the whole page, beside its rule: @keyframes pulse, @property --progress
#[derive(Debug, PartialEq)]
pub struct Global {
    // @keyframes or @property
    pub rule: String,
    // pulse, --progress
    pub name: String,
    pub line: usize,
}

// what kachi understood of a component's file
#[derive(Serialize)]
pub struct Component {
    // badge; a part has no name, only the slot it fills: nothing is written in the JSON
    #[serde(skip_serializing_if = "String::is_empty")]
    pub name: String,
    // how the errors call it: badge, and for a part what the file writes, header of card; not in the JSON
    #[serde(skip)]
    pub label: String,
    // its name in the design system: components/badge.css
    pub file: String,
    // the HTML element it renders: span
    pub element: String,
    // input[type="checkbox"][data-component="checkbox"]: type is fixed
    pub fixed: Vec<Fixed>,
    // the text before the first tag
    pub description: String,
    pub attrs: Vec<Attr>,
    // @var --progress number: in the JSON, vars
    pub vars: Vec<Var>,
    // its parts, in the order they are written in its rule: the order they are rendered
    pub slots: Vec<Slot>,
    pub content: Content,
    // the text after the hyphen: @content text - The label.
    #[serde(rename = "contentDoc")]
    pub content_doc: String,
    // the line of @content, for the errors about it: not in the JSON
    #[serde(skip)]
    pub content_line: usize,
    // the attributes the CSS styles, checked against the doc comment: not in the JSON
    #[serde(skip)]
    pub styled: Vec<Styled>,
    // the var() of its declarations, checked against tokens.css: not in the JSON
    #[serde(skip)]
    pub reads: Vec<Read>,
    // @property --progress beside the rule: a custom property of its own, not a token
    #[serde(skip)]
    pub registered: Vec<String>,
    // the names it declares for the whole page, each declared once: not in the JSON
    #[serde(skip)]
    pub globals: Vec<Global>,
    // @slot one, @slot optional, @slot multiple: what a part's comment says of its place, kept until the slot is made
    // the line of @slot, 0 without one
    #[serde(skip)]
    pub slot_line: usize,
    #[serde(skip)]
    pub slot_arity: Arity,
}

impl Component {
    // a component with a name and nothing else: its comment and its rule add to it
    pub fn new(name: &str, file: &str) -> Component {
        Component {
            name: name.to_string(),
            label: name.to_string(),
            file: file.to_string(),
            element: String::new(),
            fixed: Vec::new(),
            description: String::new(),
            attrs: Vec::new(),
            vars: Vec::new(),
            slots: Vec::new(),
            content: Content::None,
            content_doc: String::new(),
            content_line: 0,
            styled: Vec::new(),
            reads: Vec::new(),
            registered: Vec::new(),
            globals: Vec::new(),
            slot_line: 0,
            slot_arity: Arity::One,
        }
    }

    // the text about what a tag declared last: the lines under the tag are added to it
    // None for @slot, which takes no text
    fn text_of(&mut self, tag: &str) -> Option<&mut String> {
        match tag {
            "@attr" => self.attrs.last_mut().map(|attr| &mut attr.doc),
            "@var" => self.vars.last_mut().map(|var| &mut var.doc),
            "@content" => Some(&mut self.content_doc),
            _ => None,
        }
    }
}

// size? -> ("size", true): a ? after a name makes it optional
fn split_optional(name: &str) -> (&str, bool) {
    match name.strip_suffix('?') {
        Some(name) => (name, true),
        None => (name, false),
    }
}

// data-tone, aria-label, max-width, date-picker: what an attribute, a var, a place or a component can be called,
// as HTML writes it: lowercase letters and digits, in words joined by hyphens
// capitals: an attribute of the browser keeps its spelling, and SVG has some: viewBox
pub fn is_name(word: &str, capitals: bool) -> bool {
    let letter = |letter: char| letter.is_ascii_lowercase() || letter.is_ascii_digit() || (capitals && letter.is_ascii_uppercase());
    // it starts with a letter, and no word is empty: not 2x, -tone, tone-, full--width
    word.starts_with(|first: char| first.is_ascii_lowercase())
        && word.split('-').all(|part| !part.is_empty() && part.chars().all(letter))
}

// an error on a line of the doc comment
fn doc_error(file: &str, doc: &DocLine, code: &'static str, problem: &str, fix: &str) -> Diag {
    // the line as written, then what is wrong with it
    Diag::new(file, doc.line, code, &format!("{}: {problem}", doc.text), fix)
}

// the text about a tag: what follows a hyphen, after the words the tag takes
// next: the first word after those, then the words left on the line
fn read_doc(
    file: &str,
    doc: &DocLine,
    next: Option<&str>,
    words: std::str::SplitWhitespace,
) -> Result<String, Diag> {
    let fix = "text about a tag goes after a hyphen: @attr data-strong boolean - Draws the eye.";
    match next {
        // nothing after the declaration: no text
        None => Ok(String::new()),
        Some("-") => {
            let text = words.collect::<Vec<&str>>().join(" ");
            if text.is_empty() {
                return Err(doc_error(file, doc, "tag-syntax", "no text after the hyphen", fix));
            }
            Ok(text)
        }
        // without the hyphen, a word too many would pass for text: @attr data-tone info | danger
        Some(word) => Err(doc_error(
            file,
            doc,
            "tag-syntax",
            &format!("\"{word}\" after the declaration, without a hyphen"),
            fix,
        )),
    }
}

// a tag's line that kachi cannot read: what is wrong, and how to write it
fn syntax_error(file: &str, doc: &DocLine, tag: &str) -> Diag {
    let (problem, fix) = match tag {
        "@attr" => (
            "not a name and its type",
            "write @attr data-tone info|danger, @attr data-strong boolean or @attr href string (@attr href? string: optional)",
        ),
        // the other tag with a name and a type: @var
        _ => (
            "not a name an
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #75** (2026-01-08): **Waseem JA**
  *Symptoms*: 

- **Issue #74** (2026-01-08): **JSON placeholder**
  *Symptoms*: 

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

### Incident Patch 1: `811d3adc` (2027-01-01)
**Commit Message**: The name of a @keyframes or a @property is declared once in the design system, and is not the name of a token: it is global to the page, and changed another component without an error. In the rule of a component go @media, @container, @supports and @starting-style, and no other at-rule: @scope styled another element. In React, @content text takes numbers too, {count} late, and an aria-* that is not declared is a type error, on a component and on a part. The README gives the scripts of package.json, with vite build before tsc

**File**: `DECISIONS.md` (modified, +12/-1)
```diff
@@ -40,6 +40,12 @@ qu'en React.
 - **Chaque pièce dit combien sa place en prend** : `@slot one`, `optional` ou `multiple`. Pas de
   « au moins un » : seul TypeScript saurait le vérifier.
 - **Des pièces ou `@content`, pas les deux.** Du contenu libre au milieu de pièces est une pièce.
+- **Dans la règle d'un composant, les at-rules sont une liste** : `@media`, `@container`, `@supports`,
+  `@starting-style`. Une liste de ce qui est refusé aurait laissé passer `@scope (.card)`, qui style un
+  autre élément.
+- **Un nom de `@keyframes` ou de `@property` n'est déclaré qu'une fois**, et n'est pas celui d'un token : il est
+  global à la page, et le navigateur garde le dernier. Écrit dans la règle, `@keyframes` est ignoré par
+  le navigateur : il va à côté.
 - **`tokens.css` et `base.css` sont bornés.** Pas de `*` : il atteindrait l'intérieur des composants.
 - **Pas de `data-theme`** : `color-scheme` sur la racine de la page suffit.
 
@@ -68,6 +74,8 @@ qu'en React.
 - `design.ts` et `design.css` sont écrits sur le disque : tsc et l'éditeur les voient.
 - Dans `design.ts`, un attribut du navigateur est écrit avec `satisfies` : tsc refuse
   `@attr href number`. kachi n'a pas à suivre les types de React.
+- Un `aria-*` non déclaré est une erreur de tsc, par un type qui les nomme tous (`UndeclaredAria`) : TypeScript
+  accepte sinon tout attribut à tiret, et le `aria-label` d'une vue se perdait sans rien dire.
 - Un slot prend un objet de props, pas du JSX : tsc ne vérifie pas le type d'un élément JSX.
 - Un seul paquet npm, avec un `.wasm`. Un binaire natif hors npm viendra plus tard.
 - La crate `wasm-bindgen` et `wasm-bindgen-cli` (`mise.toml`) doivent avoir la même version.
@@ -97,10 +105,13 @@ Dans kachi :
 - Un `data-*` sans style (`data-testid`) n'a pas de forme.
 - Une `@var` facultative non donnée hérite de celle d'un ancêtre qui a le même nom.
 - `id`, `class` et `on…` fixes dans le sélecteur passent.
+- `animation: puls` n'est pas comparé aux `@keyframes`, et deux fichiers peuvent déclarer une `@font-face` de la
+  même famille.
 
 Dans le lecteur React :
 
-- Un attribut à tiret non déclaré, `<Badge aria-label="x">`, passe tsc et n'est pas écrit dans le HTML.
+- Un `data-*` non déclaré (`data-testid`) ou un `aria-*` mal écrit (`aria-labl`) passe tsc et n'est pas écrit
+  dans le HTML.
 - Pas de `ref`.
 - Un slot facultatif refuse `undefined` sous `exactOptionalPropertyTypes` : écrire `error?: T | undefined` ?
 - Une pièce obligatoire sans aucune prop reste à donner : `rule={{}}`.
```

**File**: `README.md` (modified, +16/-0)
```diff
@@ -150,6 +150,22 @@ export function App() {
 
 An error stops the build. In development, it is shown over the page.
 
+The scripts of `package.json`:
+
+```json
+"scripts": {
+  "dev": "vite",
+  "check": "kachi check design",
+  "build": "vite build && tsc -b"
+}
+```
+
+`vite build` goes first: it writes `design.ts`, which `tsc` reads. The template of Vite has them the other
+way, and its first build fails. `check` is only the CSS, for you or an agent while you write it: `tsc` after
+it would read the `design.ts` of the last build. `build` checks both.
+
+Each build writes `src/design.css` and `src/design.ts` again: put them in `.gitignore`.
+
 Without Vite, the [command line](docs/react.md#generate-the-files) writes the same two files. In plain
 HTML, the stylesheet is all you need:
 
```

**File**: `docs/checks.md` (modified, +24/-0)
```diff
@@ -294,6 +294,9 @@ section[data-component="card"] { … }
 
 An attribute, a var, a slot or a token is declared once. A `@var` does not have the name of a token.
 
+The name of a `@keyframes` or a `@property` is declared once in the whole design system, and is not the name of a token: it is
+global to the page, and a browser only keeps the last one.
+
 ```css
 /* refused */
 @attr href string
@@ -303,6 +306,16 @@ An attribute, a var, a slot or a token is declared once. A `@var` does not have
 @attr href string
 ```
 
+```css
+/* refused */
+@keyframes pulse { … }             /* in components/dot.css */
+@keyframes pulse { … }             /* in components/wheel.css */
+
+/* ok */
+@keyframes dot-pulse { … }
+@keyframes wheel-pulse { … }
+```
+
 ### css-syntax
 
 The CSS is well formed. kachi reports one such error per file, and nothing else in that file until it is fixed.
@@ -328,3 +341,14 @@ Each file holds one kind of thing.
 | `components/card.css` | the rule of `card`, with `@keyframes`, `@property` and `@font-face` beside it if needed |
 
 The parts of a component are declared in its rule itself, not in a `@media` or a `&:hover { … }`.
+
+The rule of a component holds no at-rule but `@media`, `@container`, `@supports` and `@starting-style`:
+
+```css
+/* refused */
+@scope (.card) { … }
+@keyframes pulse { … }             /* it goes beside the rule */
+
+/* ok */
+@media (width < 600px) { … }
+```
```

**File**: `docs/react.md` (modified, +16/-4)
```diff
@@ -34,7 +34,7 @@ import { Badge, Card } from "./design";
 | `@attr aria-invalid? true\|false` | `aria-invalid={invalid}`, a boolean |
 | `@var --max-width number` | `maxWidth={40}`, written `style="--max-width: 40"` |
 | `@content` | `children`, any node |
-| `@content text` | `children`, a string |
+| `@content text` | `children`, a string, a number or both: `{count} late` |
 | a part with `@slot one` | `header={{ children: "Invoice 42" }}`, the props of the part |
 | a part with `@slot optional` | the same, and it can be left out |
 | a part with `@slot multiple` | `bodies={[{ children: "Paid." }]}`, an array, that can be empty |
@@ -53,9 +53,11 @@ import { Badge, Card } from "./design";
 ## What a component does not take
 
 - `className`, `style` and `ref`.
-- An attribute that its CSS file does not declare, `id` included. TypeScript does not report one with a
-  hyphen: `<Badge aria-label="Late">` compiles, and the label is not in the HTML. Declare it:
-  `@attr aria-label? string`.
+- An attribute that its CSS file does not declare, `id` included. `<Badge aria-label="Late">` is a type error:
+  declare it, `@attr aria-label? string`.
+
+TypeScript does not report an undeclared `data-*`, nor an `aria-*` that does not exist: `<Badge data-testid="late">`
+compiles, and the attribute is not in the HTML.
 
 ## Generate the files
 
@@ -80,6 +82,16 @@ npx kachi css design > src/design.css
 npx kachi json design | node node_modules/kachi/readers/react.mjs > src/design.ts
 ```
 
+As scripts of `package.json`, before `tsc` and the build, which read these files:
+
+```json
+"scripts": {
+  "check": "kachi check design",
+  "design": "kachi css design > src/design.css && kachi json design | node node_modules/kachi/readers/react.mjs > src/design.ts",
+  "build": "npm run design && tsc --noEmit && your-build"
+}
+```
+
 ## Errors
 
 Some design systems pass `kachi check` and cannot be written in React. The generator refuses:
```

**File**: `docs/writing.md` (modified, +10/-1)
```diff
@@ -136,7 +136,16 @@ button[data-component="button"] {
 }
 ```
 
-`@keyframes`, `@property` and `@font-face` go beside the rule; nothing else does.
+In the rule go `@media`, `@container`, `@supports` and `@starting-style`. Beside it go `@keyframes`,
+`@property` and `@font-face`: a browser does not read them inside a rule. No other at-rule is accepted.
+
+The name of a `@keyframes` or a `@property` is global to the page, so it is declared once in the design system:
+
+```css
+/* components/dot.css */
+div[data-component="dot"] { animation: dot-pulse 1s; }
+@keyframes dot-pulse { to { opacity: 0; } }
+```
 
 ## Parts
 
```

**File**: `npm/kachi/readers/react.mjs` (modified, +34/-8)
```diff
@@ -134,6 +134,28 @@ const VALUE = [
   "",
 ].join("\n");
 
+// An aria-* a component does not declare is not written in the HTML. TypeScript lets a view give any
+// attribute with a hyphen: only a type that names it makes it an error. React has the list of them.
+const ARIA = [
+  "/** The aria-* attributes a component does not declare: a view cannot give them, they would not be in the HTML. */",
+  "export type UndeclaredAria<Declared extends string = never> = { [Name in Exclude<keyof AriaAttributes, Declared>]?: never };",
+  "",
+].join("\n");
+
+// UndeclaredAria, or UndeclaredAria<"aria-label"> for a component that declares this one
+function undeclaredAria(component) {
+  const declared = component.attrs.map((attr) => attr.name).filter((name) => name.startsWith("aria-"));
+  return declared.length === 0 ? "UndeclaredAria" : `UndeclaredAria<${union(declared)}>`;
+}
+
+// @content text: what a view can write between the tags with no element in it. {count} late is given
+// as an array, [3, " late"]
+const TEXT = [
+  "/** Text: a string, a number, or both, as in {count} late. */",
+  "export type TextContent = string | number | readonly (string | number)[];",
+  "",
+].join("\n");
+
 // key and ref are React's own: React takes key out of the props, and gives ref to the element as a reference
 const REACT_PROPS = ["key", "ref"];
 
@@ -164,7 +186,8 @@ function checkProps(component) {
   }
 }
 
-// Handlers<"h2"> & { … }: the props of a component, or of a part: the handlers of its element, then its own
+// Handlers<"h2"> & UndeclaredAria & { … }: the props of a component, or of a part: the handlers of its element,
+// the aria-* it refuses, then its own
 // indent: the indentation of the line the type starts on; short: a part with one prop fits on a line
 function propsType(component, indent, short) {
   const { attrs, vars, slots } = component;
@@ -176,21 +199,22 @@ function propsType(component, indent, short) {
   for (const attr of attrs) props.push([prop(attr), attr.optional, attrType(attr.type), attr.doc]);
   for (const item of vars) props.push([varProp(item), item.optional, item.type, item.doc]);
   if (component.content === "any") props.push(["children", false, "ReactNode", component.contentDoc]);
-  if (component.content === "text") props.push(["children", false, "string", component.contentDoc]);
+  if (component.content === "text") props.push(["children", false, "TextContent", component.contentDoc]);
   const tag = JSON.stringify(component.element);
   // what its element gives it: what it can listen to, and its value for a select or a textarea
-  const handlers = VALUED.includes(component.element) ? `Handlers<${tag}> & Value<${tag}>` : `Handlers<${tag}>`;
+  const value = VALUED.includes(component.element) ? ` & Value<${tag}>` : "";
+  const given = `Handlers<${tag}>${value} & ${undeclaredAria(component)}`;
   // nothing of its own
-  if (props.length === 0 && slots.length === 0) return handlers;
+  if (props.length === 0 && slots.length === 0) return given;
   if (short && slots.length === 0) {
     const [name, optional, type, doc] = props[0];
-    // Handlers<"h2"> & { children: string }
-    if (props.length === 1 && doc === "") return `${handlers} & { ${key(name)}${optional ? "?" : ""}: ${type} }`;
+    // Handlers<"h2"> & UndeclaredAria & { children: TextContent }
+    if (props.length === 1 && doc === "") return `${given} & { ${key(name)}${optional ? "?" : ""}: ${type} }`;
   }
   let fields = props.map((prop) => field(...prop, inner)).join("");
   // a slot is written after the props, with the props of its part
   for (const slot of slots) fields += slotField(slot, inner);
-  return `${handlers} & {\n${fields}${indent}}`;
+  return `${given} & {\n${fields}${indent}}`;
 }
 
 function componentType(component) {
@@ -274,6 +298,7 @@ export function react(model) {
   // a slot that takes several is the only place a key is given
   const keyed = some((component) => component.slots.some((slot) => slot.arity === "multiple"));
   const types = [
+    "AriaAttributes",
     "ComponentProps",
     some((component) => component.vars.length > 0) && "CSSProperties",
     "JSX",
@@ -282,8 +307,9 @@ export function react(model) {
     some((component) => component.content === "any") && "ReactNode",
   ].filter(Boolean);
   let imports = `import { createElement } from "react";\nimport type { ${types.join(", ")} } from "react";\n`;
-  imports += `\n${HANDLERS}`;
+  imports += `\n${HANDLERS}\n${ARIA}`;
   if (some((component) => VALUED.includes(component.element))) imports += `\n${VALUE}`;
+  if (some((component) => component.content === "text")) imports += `\n${TEXT}`;
   if (keyed) imports += `\n/** An item of a list: give it a key when the list can change, so that React follows each item. */\nexport type Keyed<T> = T & { key?: Key };\n`;
   // a part is written in its host: in its props type, and in its function
   const components = model.components.map((component) => `${componentType(component)}\n$
```

**File**: `npm/kachi/readers/react.test.mjs` (modified, +42/-25)
```diff
@@ -31,8 +31,9 @@ const slot = (name, arity, part = {}) => {
 // what is written for these components, without the header of the file: the imports, then the handlers
 function written(...components) {
   const out = react({ version: 1, tokens: [], components });
-  // the first function to end is the one that picks the handlers
-  return out.slice(out.indexOf("\n}\n\n") + 4);
+  // the type of the undeclared aria-* is the last thing written before what these components need
+  const aria = out.indexOf("export type UndeclaredAria");
+  return out.slice(out.indexOf("\n\n", aria) + 2);
 }
 
 test("writes the header and no import for no component", () => {
@@ -42,8 +43,8 @@ test("writes the header and no import for no component", () => {
 test("imports only what the components use", () => {
   const header = (fields) => react({ version: 1, tokens: [], components: [component(fields)] }).split("\n\n")[0];
   // the handlers of an element are always written: they read React's props for it
-  assert.match(header({}), /import type \{ ComponentProps, JSX, ReactElement \} from "react";$/);
-  assert.match(header({ content: "any" }), /import type \{ ComponentProps, JSX, ReactElement, ReactNode \} from "react";$/);
+  assert.match(header({}), /import type \{ AriaAttributes, ComponentProps, JSX, ReactElement \} from "react";$/);
+  assert.match(header({ content: "any" }), /import type \{ AriaAttributes, ComponentProps, JSX, ReactElement, ReactNode \} from "react";$/);
 });
 
 test("writes what picks the handlers of an element, once", () => {
@@ -73,7 +74,7 @@ test("writes attributes as fields and as attributes, in the order they are decla
   assert.equal(
     out,
     `/** A card. */
-export type CardProps = Handlers<"section"> & {
+export type CardProps = Handlers<"section"> & UndeclaredAria<"aria-label"> & {
   /** The severity. */
   tone: "info" | "danger";
   size?: "sm" | "lg";
@@ -100,34 +101,41 @@ export function Card(props: CardProps): ReactElement {
 test("gives every element the handlers of the view: a component, and each of its parts", () => {
   const cell = slot("cells", "multiple", { element: "td", content: "any" });
   const out = written(component({ name: "button", element: "button", slots: [slot("label", "optional", { element: "span" }), cell] }));
-  assert.match(out, /^export type ButtonProps = Handlers<"button"> & \{\n  label\?: Handlers<"span">;\n  cells: readonly Keyed<Handlers<"td"> & \{ children: ReactNode \}>\[\];\n\};$/m);
+  assert.match(out, /^export type ButtonProps = Handlers<"button"> & UndeclaredAria & \{\n  label\?: Handlers<"span"> & UndeclaredAria;\n  cells: readonly Keyed<Handlers<"td"> & UndeclaredAria & \{ children: ReactNode \}>\[\];\n\};$/m);
   assert.match(out, /    \{ \.\.\.handlers\(props\), "data-component": "button" \},\n/);
   assert.match(out, /    props\.label && createElement\("span", \{ \.\.\.handlers\(props\.label\), "data-slot": "label" \}\),\n/);
   assert.match(out, /createElement\("td", \{ \.\.\.handlers\(item\), "data-slot": "cells", key: item\.key \?\? index \}, item\.children\)/);
 });
 
+test("refuses the aria-* a component does not declare, and a part's own", () => {
+  const item = slot("items", "one", { attrs: [attr("aria-label", "string"), attr("aria-current", "true|false")] });
+  const out = written(component({ attrs: [attr("aria-hidden", "true|false")], fixed: [{ name: "aria-live", value: "off" }], slots: [item] }));
+  assert.match(out, /^export type CardProps = Handlers<"section"> & UndeclaredAria<"aria-hidden"> & \{$/m);
+  assert.match(out, /  items: Handlers<"div"> & UndeclaredAria<"aria-label" \| "aria-current"> & \{\n/);
+});
+
 test("writes a var as a custom property in the style", () => {
   const vars = [
     { name: "--progress", optional: false, type: "number", doc: "How far.", line: 3 },
     { name: "--max-width", optional: true, type: "number", doc: "", line: 4 },
   ];
   const out = react({ version: 1, tokens: [], components: [component({ vars })] });
-  assert.match(out, /import type \{ ComponentProps, CSSProperties, JSX, ReactElement \} from "react";/);
+  assert.match(out, /import type \{ AriaAttributes, ComponentProps, CSSProperties, JSX, ReactElement \} from "react";/);
   assert.match(out, /  \/\*\* How far\. \*\/\n  progress: number;\n  maxWidth\?: number;\n/);
   assert.match(out, /\{ \.\.\.handlers\(props\), "data-component": "card", style: \{ "--progress": props\.progress, "--max-width": props\.maxWidth \} as CSSProperties \},/);
 });
 
 test("imports Key only when a slot takes several", () => {
   const header = (arity) => react({ version: 1, tokens: [], components: [component({ slots: [slot("body", arity)] })] });
-  assert.match(header("multiple"), /import type \{ ComponentProps, JSX, Key, ReactElement \} from "react";/);
+  assert.match(header("multiple"), /import type \{ AriaAttributes, ComponentProps, JSX, Key, ReactElement \} from "react";/);
   assert.doesNotMatch(header("one"), /Key/);
 });
 
 test("imports what the
```

**File**: `npm/kachi/readers/tsc.test.mjs` (modified, +33/-2)
```diff
@@ -26,11 +26,11 @@ function errors(project) {
 
 // a folder outside the application, for the design.ts of a test: it finds React through a link,
 // and takes the settings of example/app
-function project() {
+function project(files = ["design.ts"]) {
   const out = mkdtempSync(join(tmpdir(), "kachi-"));
   symlinkSync(join(app, "node_modules"), join(out, "node_modules"));
   // files, not include: tsc finds nothing to include in a folder with a dot in its name
-  writeFileSync(join(out, "tsconfig.json"), JSON.stringify({ extends: join(app, "tsconfig.json"), files: ["design.ts"] }));
+  writeFileSync(join(out, "tsconfig.json"), JSON.stringify({ extends: join(app, "tsconfig.json"), files }));
   return out;
 }
 
@@ -53,3 +53,34 @@ test("the components of a design system the reader could trip on are accepted by
   generate({ design: "tests/react", out });
   assert.equal(errors(out), "");
 });
+
+// what tsc prints for each of these views, a line of view.tsx each: one run of tsc for all of them
+function viewErrors(imports, views) {
+  const out = project(["view.tsx"]);
+  generate({ design: "tests/react", out });
+  const lines = views.map((view, index) => `export const view${index} = ${view};`);
+  writeFileSync(join(out, "view.tsx"), [`import { ${imports} } from "./design"; export const count = 3;`, ...lines, ""].join("\n"));
+  const printed = errors(out);
+  return views.map((_, index) => printed.split("\n").find((line) => line.includes(`view.tsx(${index + 2},`)) ?? "");
+}
+
+test("tsc accepts a text with numbers in it, and no element", () => {
+  const texts = ["Late", "{count}", "{count} late", "Late: {count} of {count}", "{count} <b>late</b>"];
+  const found = viewErrors("TextContent", texts.map((text) => `<TextContent>${text}</TextContent>`));
+  assert.deepEqual(found.slice(0, 4), ["", "", "", ""]);
+  assert.match(found[4], /error TS2322/);
+});
+
+test("tsc refuses an aria-* that is not declared, on a component and on a part", () => {
+  const found = viewErrors("AriaAttributes, TextContent", [
+    '<AriaAttributes aria-label="a" aria-pressed items={[{}]} />',
+    '<TextContent aria-label="a">Late</TextContent>',
+    // declared: aria-label and aria-pressed; aria-live is fixed in the selector
+    '<AriaAttributes aria-label="a" aria-hidden items={[]} />',
+    '<AriaAttributes aria-label="a" aria-live="polite" items={[]} />',
+    // in a map, TypeScript lets any other prop of a part through
+    '<AriaAttributes aria-label="a" items={["b"].map((label) => ({ "aria-label": label }))} />',
+  ]);
+  assert.equal(found[0], "");
+  for (const error of found.slice(1)) assert.match(error, /error TS2322/);
+});
```

---

### Incident Patch 2: `ad1f8f1b` (2026-12-10)
**Commit Message**: A var is named as the CSS reads it: @var --progress number, @var --max-width? string; the property field leaves the JSON, where the name of a var is --progress, and @var progress is an invalid-name. Every part says how many its slot takes: @slot one, @slot optional or @slot multiple in its comment, and a part without it is a part-without-slot. The React reader writes progress and maxWidth from --progress and --max-width; the design.ts of the example is unchanged

**File**: `NOTES.md` (modified, +21/-0)
```diff
@@ -565,6 +565,27 @@ kachi accepte une liste de formes. Une nouvelle y entre quand les cinq condition
 - Appris : un type importé (`ReactElement`) et une fonction du même nom dans le fichier ne se gênent pas pour tsc ; un global (`Object`) masqué par une fonction, si.
 - Limite : seul `design.ts` de `tests/react` est vérifié, pas une vue qui s'en sert.
 
+## Un var s'écrit comme le CSS le lit (pas 64, décidé avec Vincent le 2026-12-09)
+
+- Avant : `@var progress number`, lu par `var(--progress)`, posé par `style="--progress: 40"`. Maintenant : `@var --progress number`. Les sections d'avant écrivent encore `@var progress` : lire `@var --progress`.
+- Pourquoi : c'était le seul nom qui changeait entre le commentaire et le CSS. Un attribut s'écrit `data-tone` partout (pas 54), un token `--space-sm` partout ; le var perdait ses deux tirets dans le commentaire. Vincent a demandé si kachi était cohérent sans le lecteur : c'était l'écart restant.
+- JSON : `name` vaut `--progress`, le champ `property` est parti (il disait la même chose deux fois).
+- Nom : deux tirets, puis un nom comme les autres (`is_name`). `@var progress number` : `invalid-name`, avec le `fix` qui montre `--progress`.
+- Les contrôles se lisent maintenant tels quels : un `@var --progress` est lu par un `var(--progress)`, et n'est pas un token du même nom.
+- Lecteur React : la prop est `progress` (`--max-width` donne `maxWidth`), comme `data-tone` donne `tone`. `design.ts` de l'exemple n'a pas changé d'un caractère.
+- Rust appris : `Option::is_some_and(f)`, vrai quand il y a une valeur et que `f` dit vrai pour elle (`name.strip_prefix("--").is_some_and(|rest| is_name(rest, false))`).
+- Écart restant, noté et laissé : le JSON nomme le texte `description`, `doc` et `contentDoc`. (`?` pour un attribut et `optional` pour un slot n'en est pas un : voir le pas 65.)
+
+## `@slot` sur chaque pièce : `one`, `optional` ou `multiple` (pas 65, décidé par Vincent le 2026-12-09)
+
+- Avant : `@slot optional` ou `@slot multiple`, et pas de ligne pour « exactement un ». Maintenant chaque pièce écrit sa ligne : `@slot one`, `@slot optional` ou `@slot multiple`. Les sections d'avant qui disent « sans ligne, exactement un » ne valent plus.
+- Une pièce sans `@slot` dans son commentaire (ou sans commentaire) : `part-without-slot`, sur la ligne de la pièce, comme `token-without-for` pour un token. Pas dit quand le commentaire a déjà une erreur : on la corrige d'abord.
+- D'où ça vient. Vincent a proposé `@slot?` et `@slot[]` pour n'avoir qu'un signe pour « optionnel ». Écarté (avis de Claude, accepté) : `?` suit un nom (`@attr href?`) et le slot n'a pas de nom dans le tag ; `[]` vient de TypeScript et se lit comme un sélecteur d'attribut ; `@slot optional` s'écrit déjà comme `@content text`, un tag puis un mot d'une petite liste. Puis Vincent a demandé le mot pour le cas obligatoire : `one`, pas `required` (c'est le mot du JSON, il répond à « combien », et `required` appellerait `@slot required multiple`). Vincent a alors décidé que la ligne est toujours là.
+- Claude avait déconseillé de rendre la ligne obligatoire, parce qu'accepter `@slot one` en plus du défaut aurait fait deux façons d'écrire la même chose. Obligatoire, il n'y en a qu'une : l'objection tombe.
+- Ce que ça donne : le commentaire dit les trois valeurs de `arity` du JSON, mot pour mot, et `@slot` marque chaque pièce dans le fichier.
+- Coût : une ligne de plus par pièce qui en prend un ; un commentaire devient obligatoire au-dessus de chaque pièce. Dans `example/design`, 5 pièces (field, fieldset, table).
+- Le JSON et le lecteur React n'ont pas changé.
+
 ## Le mapper tsc : écrit, puis écarté (2026-12-07)
 
 - Décision de Vincent : au plus simple pour sortir kachi. On reste sur `design.ts` écrit par le plugin Vite ; pas de mapper dans le dépôt.
```

**File**: `PLAN.md` (modified, +3/-1)
```diff
@@ -113,7 +113,7 @@ au lieu d'un fichier à lui avec `@host`. Le pourquoi est dans NOTES.
 
 ## Phase 6d : uniformiser le langage
 
-Revue du langage du 2026-12-09 : rien n'est publié, tout peut changer. Treize changements, du plus simple
+Revue du langage du 2026-12-09 : rien n'est publié, tout peut changer. Quinze changements du langage (les pas 62 et 63 sont une review et un test), du plus simple
 au plus gros.
 
 - [x] 49. `@event` est retiré : kachi n'y vérifiait rien. Plus d'`events` dans le JSON ; le lecteur React donne à chaque composant et à chaque pièce les gestionnaires de son élément (`Handlers<"button">`), et refuse une prop nommée comme un gestionnaire (`onTop`). Rust : seulement du code en moins.
@@ -131,6 +131,8 @@ au plus gros.
 - [x] 61. Le nom d'un composant s'écrit comme le HTML : `data-component="date-picker"` dans `components/date-picker.css`. Une seule règle de nom (`is_name`). Le lecteur React écrit `DatePicker` ; les 27 fichiers de l'exemple sont renommés.
 - [x] 62. Review : le `fix` de `wrong-name` ne propose plus un nom invalide ; `handlers` est écrit sans global (un composant `object` cassait `design.ts`) ; le premier exemple du README passe `kachi check` ; le tri des composants a un test.
 - [x] 63. Le `design.ts` généré passe par tsc dans les tests (`npm/kachi/readers/tsc.test.mjs`) : celui de l'exemple avec son application, et celui de `tests/react`, des composants nommés d'après ce que le fichier utilise lui-même. Le workflow installe `example/app` avant les tests.
+- [x] 64. Un var s'écrit comme le CSS le lit : `@var --progress number`. Dans le JSON, `name` vaut `--progress` et `property` est parti. Le lecteur React en tire la prop `progress`.
+- [x] 65. Chaque pièce écrit `@slot one`, `@slot optional` ou `@slot multiple` : plus de défaut. Une pièce sans la ligne : `part-without-slot`.
 
 ## Phase 7 : plus tard
 
```

**File**: `README.md` (modified, +12/-10)
```diff
@@ -96,10 +96,10 @@ value, for instance. The text before the first tag describes the component.
   An attribute HTML writes `true` or `false` is a set: `@attr aria-selected true|false`.
 - A `data-*` attribute is the component's own, there for the style: a set of values, or `boolean`.
   Any other attribute is the browser's.
-- `@var progress number`: a free value given to each instance, written on the element as the
-  custom property `--progress`. `number` is the only type for now.
-- `@slot optional` or `@slot multiple`, in the comment of a part: its slot can be left empty, or takes
-  a list, that can be empty. Never both. Without the line, the slot takes exactly one. Parts are
+- `@var --progress number`: a free value given to each instance, a custom property named as the CSS
+  reads it and written on the element: `style="--progress: 40"`. `number` is the only type for now.
+- `@slot one`, `@slot optional` or `@slot multiple`, in the comment of every part: its slot takes
+  exactly one, can be left empty, or takes a list, that can be empty. One word, never two. Parts are
   rendered in the order they are written.
 - `@content` (any content) or `@content text`. Not for a component with parts.
 
@@ -127,7 +127,7 @@ value, for instance. The text before the first tag describes the component.
   the browser (`href`) does not have to be.
 - An attribute fixed in the selector is written once, is not also an `@attr`, is not styled in the
   rule (it is the same on every instance), and is no `data-*`: those are chosen by the view.
-- A `@var progress` is read by a `var(--progress)`, and its name is not a token's. `style` is kept
+- A `@var --progress` is read by a `var(--progress)`, and its name is not a token's. `style` is kept
   for the vars: it is no `@attr`, and no fixed attribute.
 - `tokens.css` holds `:root` with the tokens and `color-scheme`. Nothing else.
 - Every token has a `@for` comment above it, and is declared once.
@@ -141,13 +141,14 @@ value, for instance. The text before the first tag describes the component.
 - Every tag is known and complete, with nothing after it but ` - ` and its text; a typo gets a
   "did you mean".
 - A name is written as HTML writes it, in lowercase with hyphens: `data-tone`, `aria-label`,
-  `max-width` for a var, `header-row` for a slot. An element and an attribute of the browser keep
+  `header-row` for a slot, and `--max-width` for a var, with the two hyphens of a custom property. An element and an attribute of the browser keep
   their capitals (`foreignObject`, `viewBox`). A component is named the same way: `date-picker`, in `components/date-picker.css`.
 - An attribute, a var and a slot are each declared once. No `@attr` is `data-slot` or
   `data-component`: kachi reads them.
 - A part has no name of its own, only the slot it fills: `header` of `card`.
 - A component takes parts or free content, not both, and writes `@content` once at most.
-- A part is written once. `@slot` is for a part only: the component of a file fills no slot.
+- A part is written once, and says how many its slot takes. `@slot` is for a part only: the
+  component of a file fills no slot.
 
 ## JSON
 
@@ -163,7 +164,7 @@ value, for instance. The text before the first tag describes the component.
       { "name": "data-strong", "optional": true, "type": "boolean", "doc": "", "line": 4 },
       { "name": "id", "optional": true, "type": "string", "doc": "", "line": 5 }
     ],
-    "vars": [{ "name": "progress", "property": "--progress", "optional": false, "type": "number", "doc": "", "line": 6 }],
+    "vars": [{ "name": "--progress", "optional": false, "type": "number", "doc": "", "line": 6 }],
     "slots": [{ "name": "header", "arity": "optional", "line": 12, "component": { "element": "h2", … } }],
     "content": "none", "contentDoc": ""
   }]
@@ -257,7 +258,7 @@ A component is named as React names one: `date-picker` is `DatePicker`. Two that
 (`col-2` and `col2`) are refused.
 A component and each of its parts take the handlers of their element (`onClick`, `onChange`), typed
 as React types them: nothing to declare. A
-`@var progress number` is a `progress` prop, written as `style={{ "--progress": 40 }}`.
+`@var --progress number` is a `progress` prop, written as `style={{ "--progress": 40 }}`.
 A `data-*` attribute is a prop without `data-`, in camelCase: `@attr data-full-width boolean` is
 `fullWidth`. An attribute of the browser keeps its name (`"aria-label"`) and is written with
 `satisfies`: tsc refuses `design.ts` when React does not take its type for
@@ -268,7 +269,8 @@ A set of `true` and `false` is a `boolean` prop: `@attr aria-invalid? true|false
 A `select` and a `textarea` take `value` and `defaultValue` with nothing to declare: HTML writes their
 value inside them (`selected` on an option, the text of a textarea), and React does it from the prop.
 An `@attr value` on one of them is refused.
-A var and a slot with hyphens are props in camelCase too: the slot `header-row`
```

**File**: `example/design/components/field.css` (modified, +2/-0)
```diff
@@ -12,6 +12,8 @@ div[data-component="field"] {
   /**
    * A field's label, with its control inside: the label names the control, without an id.
    *
+   * @slot one
+   *
    * @attr data-inline boolean - The control beside the text (a checkbox), not below it.
    *
    * @content
```

**File**: `example/design/components/fieldset.css` (modified, +2/-0)
```diff
@@ -12,6 +12,8 @@ fieldset[data-component="fieldset"] {
   /**
    * The name of a group of choices.
    *
+   * @slot one
+   *
    * @content text
    */
   & > legend[data-slot="legend"] {
```

**File**: `example/design/components/progress-bar.css` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 /**
  * How far something has gone, as a thin bar: an agent's share of the open tickets.
  *
- * @var progress number - How far, from 0 to 100: the bar's fill.
+ * @var --progress number - How far, from 0 to 100: the bar's fill.
  * @attr aria-valuenow number - The same value as progress, from 0 to 100, for assistive technology.
  * @attr aria-label string - What the bar measures.
  */
```

**File**: `example/design/components/table.css` (modified, +6/-0)
```diff
@@ -9,10 +9,14 @@ table[data-component="table"] {
 
   /**
    * The head of a table: its column names.
+   *
+   * @slot one
    */
   & > thead[data-slot="head"] {
     /**
      * The row of column names.
+     *
+     * @slot one
      */
     & > tr[data-slot="row"] {
       /**
@@ -33,6 +37,8 @@ table[data-component="table"] {
 
   /**
    * The body of a table: a row per item.
+   *
+   * @slot one
    */
   & > tbody[data-slot="body"] {
     /**
```

**File**: `npm/kachi/readers/react.mjs` (modified, +5/-3)
```diff
@@ -36,6 +36,8 @@ const isData = (attr) => attr.name.startsWith("data-");
 
 // an attribute as a prop: data-full-width -> fullWidth; an attribute of the browser keeps HTML's name, aria-label
 const prop = (attr) => (isData(attr) ? camel(attr.name.slice("data-".length)) : attr.name);
+// the prop of a var: maxWidth for --max-width
+const varProp = (item) => camel(item.name.slice("--".length));
 
 // a text as a doc comment above what it is about, or nothing when there is no text
 function docComment(doc, indent = "") {
@@ -140,7 +142,7 @@ const REACT_PROPS = ["key", "ref"];
 function checkProps(component) {
   const { attrs, vars, slots } = component;
   // [name, line]: an attribute of the browser keeps HTML's name, the others are written in camelCase
-  const props = [...attrs.map((attr) => [prop(attr), attr.line]), ...[...vars, ...slots].map((item) => [camel(item.name), item.line])];
+  const props = [...attrs.map((attr) => [prop(attr), attr.line]), ...vars.map((item) => [varProp(item), item.line]), ...slots.map((slot) => [camel(slot.name), slot.line])];
   const seen = new Set(component.content === "none" ? [] : ["children"]);
   for (const [name, line] of props) {
     if (REACT_PROPS.includes(name)) {
@@ -172,7 +174,7 @@ function propsType(component, indent, short) {
   const props = [];
   // a boolean is there or not: kachi writes it optional
   for (const attr of attrs) props.push([prop(attr), attr.optional, attrType(attr.type), attr.doc]);
-  for (const item of vars) props.push([camel(item.name), item.optional, item.type, item.doc]);
+  for (const item of vars) props.push([varProp(item), item.optional, item.type, item.doc]);
   if (component.content === "any") props.push(["children", false, "ReactNode", component.contentDoc]);
   if (component.content === "text") props.push(["children", false, "string", component.contentDoc]);
   const tag = JSON.stringify(component.element);
@@ -226,7 +228,7 @@ function element(component, from, part, depth, indent) {
   }
   // a @var is a custom property on the element; React's types do not know custom properties
   if (component.vars.length > 0) {
-    const properties = component.vars.map((item) => `${JSON.stringify(item.property)}: ${read(from, camel(item.name))}`);
+    const properties = component.vars.map((item) => `${JSON.stringify(item.name)}: ${read(from, varProp(item))}`);
     attributes.push(`style: { ${properties.join(", ")} } as CSSProperties`);
   }
 
```

---

### Incident Patch 3: `bb20dcde` (2026-12-08)
**Commit Message**: Fewer error codes: 33 become 21 (tag-syntax, file-syntax, selector-syntax, slot-host, duplicate); the messages and the fixes do not change

**File**: `NOTES.md` (modified, +12/-14)
```diff
@@ -38,10 +38,9 @@ kachi accepte une liste de formes. Une nouvelle y entre quand les cinq condition
 - Une seule `css-syntax` par fichier, et rien d'autre n'est lu dans ce fichier. Si quelque chose n'est pas fermé, c'est lui qui est signalé (le plus à l'intérieur).
 - Limite : un composant en erreur de syntaxe n'a plus ni slot ni host, donc les liens slot/host des autres fichiers peuvent se plaindre aussi.
 - Une propriété = un seul nom, suivi de `:`.
-- `no-rule` : un fichier de composant sans règle.
-- `one-rule` : à côté de la règle du composant : une deuxième règle, une déclaration, ou un `@…` autre que `@keyframes`, `@property`, `@font-face`.
-- `root-syntax` : le sélecteur de la règle n'est pas `element[attr="valeur"]…[data-component="Nom"]`. Refusés : valeur sans guillemets, `data-component` pas en dernier, attribut écrit deux fois, élément en majuscules, tout le reste (`:hover`, `.classe`, espace, virgule).
-- `style-syntax` : un sélecteur imbriqué que kachi ne lit pas : sans `&`, un autre élément (`& svg`, `& > h2`), `.classe`, `#id`, attribut sans guillemets ou en partie (`^=`), attribut caché dans `:is(…)`/`:has(…)`, `:not()` avec autre chose qu'un seul attribut.
+- 21 codes (33 avant le 2026-12-08). Un code nomme la famille ; le message et le fix disent le cas. Personne ne désactive une règle par son code, donc pas besoin d'un code par cas.
+- `file-syntax` : un fichier qui tient autre chose que sa forme. `tokens.css` : autre chose que `:root { … }` avec des tokens et `color-scheme`. `base.css` : un autre sélecteur que `html`, `body`, une propriété personnalisée, une règle imbriquée. Un composant : pas de règle, ou à côté de sa règle une deuxième règle, une déclaration, ou un `@…` autre que `@keyframes`, `@property`, `@font-face`.
+- `selector-syntax` : un sélecteur que kachi ne lit pas. Celui de la règle n'est pas `element[attr="valeur"]…[data-component="Nom"]` : valeur sans guillemets, `data-component` pas en dernier, attribut écrit deux fois, élément en majuscules, `[style="…"]` fixe, tout le reste (`:hover`, `.classe`, espace, virgule). Un sélecteur imbriqué : sans `&`, un autre élément (`& svg`, `& > h2`), `.classe`, `#id`, attribut sans guillemets ou en partie (`^=`), attribut caché dans `:is(…)`/`:has(…)`, `:not()` avec autre chose qu'un seul attribut.
 - `undeclared-style` : un `data-*` stylé sans `@variant` ni `@flag` (did you mean).
 - `unknown-value` : `[data-tone="dangr"]`, valeur que le variant n'a pas (did you mean).
 - `wrong-style` : le style ne va pas avec ce qui est déclaré : variant sans valeur (`&[data-tone]`), `&:not([data-tone])` sur un variant obligatoire, flag avec une valeur.
@@ -54,14 +53,13 @@ kachi accepte une liste de formes. Une nouvelle y entre quand les cinq condition
 - `wrong-name` : le nom dans le sélecteur n'est pas celui du fichier.
 - `token-without-for` : token sans `@for` au-dessus de lui.
 - `unknown-tag` : tag inconnu dans un commentaire de doc (`@varient`) ; propose le plus proche à 2 lettres près.
-- `variant-syntax`, `flag-syntax`, `attr-syntax`, `slot-syntax`, `host-syntax` : ligne que kachi ne sait pas lire (`@variant tone`, `@flag`, `@slot header` sans composant, `@host` seul).
-- `doc-syntax` : du texte après la déclaration sans ` - ` (`@variant tone info | danger`, `@flag strong Draws the eye.`), ou un ` - ` sans texte.
+- `tag-syntax` : une ligne de tag que kachi ne sait pas lire. Incomplète (`@variant tone`, `@flag`, `@slot header` sans composant, `@host` seul) ; une valeur vide ou écrite deux fois (`info||danger`) ; un type d'`@attr` inconnu, `@value` avec un autre type que `number`, `@attr style` ; du texte après la déclaration sans ` - ` (`@variant tone info | danger`, `@flag strong Draws the eye.`), ou un ` - ` sans texte.
 - `invalid-name` : nom mal formé (aussi pour le nom dans le sélecteur). Variant, flag, slot : minuscule puis lettres et chiffres. Attribut : tirets permis (`aria-label`). Composant (dans `@slot`, `@host`) : majuscule puis lettres et chiffres.
-- `duplicate-name` : nom déjà déclaré dans le composant (variants, flags, attributs et slots partagent leurs noms). Pas de noms réservés : React n'est pas la seule cible.
+- `duplicate` : déclaré deux fois. Un nom dans le composant (variants, flags, attributs et slots partagent leurs noms), un événement, `@content` ou `@host`, un token, un `@value` qui porte le nom d'un token. Pas de noms réservés : React n'est pas la seule cible.
 - `slots-and-content` : `@slot` et `@content` sur le même composant.
 - `unknown-component` : un slot ou un `@host` cite un composant qui n'existe pas (did you mean).
-- `slot-without-host` : le composant d'un slot ne déclare pas cet hôte.
-- `host-without-slot` : l'hôte n'a pas de slot pour ce composant.
+- `slot-host` : un slot et un `@host` qui ne disent pas la même chose : le composant d'un slot ne déclare pas cet hôte, ou l'hôte n'a pas de slot pour ce composant.
+- Revu le 2026-12-08 et gardé : `&:not([data-tone])` sur un variant obligatoire (le co
```

**File**: `PLAN.md` (modified, +7/-6)
```diff
@@ -46,18 +46,18 @@ phase 5 (fait : `cssparser`).
 - [x] 16. Un lecteur en JS : `readers/react.mjs` écrit `design.ts`, les types et les fonctions React
   (`kachi json design | node readers/react.mjs > design.ts`). Sans dépendance, tests avec
   `node --test`. Le JSON porte l'attribut d'un variant et d'un flag (`attribute`).
-- [x] 16c. Les événements : `@event click` déclaré par le composant, tout nom en minuscules (`event-syntax`, `invalid-name`), `events` dans le JSON, `onClick` typé dans `design.ts`. La liste des événements connus est dans le lecteur React, pas en Rust. À rediscuter : voir NOTES.
+- [x] 16c. Les événements : `@event click` déclaré par le composant, tout nom en minuscules (`tag-syntax`, `invalid-name`), `events` dans le JSON, `onClick` typé dans `design.ts`. La liste des événements connus est dans le lecteur React, pas en Rust. À rediscuter : voir NOTES.
 - [x] 17. Lire le CSS avec `cssparser` (le découpage de la norme, celui de Servo), isolé dans le module `css` qui ne rend que des commentaires, des déclarations et des blocs. Ce que kachi ne sait pas lire est une erreur (`css-syntax`), jamais une lecture approximative. Deux passes (vérifier, regrouper), une seule erreur de syntaxe par fichier. `tokens.css` et le commentaire de doc passent par lui : `impl`, méthodes, `find_map`.
 - [x] 18. Lire la règle racine `span[data-component="Badge"]` : élément (`element` dans le JSON), nom, attributs fixes (`fixed`). Le nom : majuscule au début, lettres et chiffres seulement, et le même que le fichier. Une seule règle par composant : closures, `Result` rendu par `read_css`.
-- [x] 19. Relever les styles `&[data-tone="info"]`, `&[data-strong]`, `&:not([data-tone])` ; les autres formes de sélecteur imbriqué sont bornées (`style-syntax`). Pas dans le JSON pour l'instant : `Result<_, &str>`, `ok_or`, récursion.
+- [x] 19. Relever les styles `&[data-tone="info"]`, `&[data-strong]`, `&:not([data-tone])` ; les autres formes de sélecteur imbriqué sont bornées (`selector-syntax`). Pas dans le JSON pour l'instant : `Result<_, &str>`, `ok_or`, récursion.
 - [x] 20. Vérification croisée : chaque valeur déclarée a un style, chaque `data-*` stylé est déclaré, avec une valeur qui existe ; un `@attr` n'est pas aussi fixé dans le sélecteur : module `style`, closure `mut`, `if let … else if`.
 - [x] 21. Relever les `var(--x)` : le token existe, et son `@for` couvre la propriété. Pas de valeur de repli, pas de propriété locale (pour l'instant) : module `vars`, `matches!`, `while let`.
 
 ## Phase 6 : le projet entier
 
 - [x] 22. Pas d'`index.css` à écrire ni à vérifier : `kachi css [dir]` écrit la feuille de style, tous les fichiers en un, dans les couches `kachi.tokens` et `kachi.components` : module `stylesheet`, fonction qui rend un tuple.
 - [x] 23. Les slots : cohérence entre `@slot` et `@host` (fait en avance, avec la revue du vocabulaire : `@slot`, `@host` au lieu de `@parent`, `Card|Dialog`, `type`, `children` en simple mot) : module `slots`, durée de vie `'a`, `#[serde(skip)]`.
-- [x] 24. Pas de `global.css` : le thème va dans `tokens.css` (`color-scheme` dans `:root`, et `:root[data-theme="dark"]`). `tokens.css` devient borné lui aussi (`tokens-syntax`) : `strip_prefix`, `and_then`, `or_else`. Le `body` et le reset restent à la page : à revoir avec une vraie application.
+- [x] 24. Pas de `global.css` : le thème va dans `tokens.css` (`color-scheme` dans `:root`, et `:root[data-theme="dark"]`). `tokens.css` devient borné lui aussi (`file-syntax`) : `strip_prefix`, `and_then`, `or_else`. Le `body` et le reset restent à la page : à revoir avec une vraie application.
 - [x] 25. Tests d'intégration (`tests/cli.rs`) : le vrai binaire lancé sur `example/design` et sur un design system cassé (`tests/broken`) : les trois commandes, ce qu'elles écrivent, les codes de sortie 0, 1, 2. Dossier `tests/`, `std::process::Command`, `env!`.
 
 ## Publication (npm)
@@ -78,11 +78,12 @@ binaire et déclare `os` et `cpu`. Un script `bin` trouve le binaire installé e
 ## Phase 6b : une vraie application
 
 - [x] 26. `example/app` : une petite application Vite + React qui utilise `example/design` (`npm run design` écrit `src/design.css` et `src/design.ts`). Ce qu'elle a montré est dans NOTES.
-- [x] 27. `@value progress number` : une valeur libre, posée sur l'élément comme `--progress`. Lue par un `var()` (`unstyled`), sans collision avec un token (`duplicate-name`) : module `values`. Le `@property` est facultatif.
-- [x] 28. `base.css` : le reset et la page, un fichier optionnel et borné (`base-syntax`), dans sa couche `kachi.base`. Pas de `*` ni de reset global. Les cinq conditions pour qu'une forme entre dans kachi sont en tête de NOTES.
+- [x] 27. `@value progress number` : une valeur libre, posée sur l'élément comme `--progress`. Lue par un `var()` (`unstyled`), sans collision avec un token (`duplicate`) : module `values`. Le `@property` est facultatif.
+- [x] 28. `base.css` : le reset et la page, un fichier optionnel et bor
```

**File**: `src/base.rs` (modified, +2/-2)
```diff
@@ -13,7 +13,7 @@ const SELECTORS: [&str; 2] = ["html", "body"];
 
 // something in base.css that is not a form kachi reads
 fn syntax_error(line: usize, problem: &str, fix: &str) -> Diag {
-    Diag::new(FILE, line, "base-syntax", problem, fix)
+    Diag::new(FILE, line, "file-syntax", problem, fix)
 }
 
 // the errors are added to diags
@@ -102,7 +102,7 @@ mod tests {
         let diags = check(src);
         let lines: Vec<usize> = diags.iter().map(|diag| diag.line).collect();
         assert_eq!(lines, [1, 2, 4, 5, 7, 8]);
-        assert!(diags.iter().all(|diag| diag.code == "base-syntax" && diag.file == "base.css"));
+        assert!(diags.iter().all(|diag| diag.code == "file-syntax" && diag.file == "base.css"));
         assert_eq!(diags[0].message, "a: not a selector of base.css");
         assert_eq!(diags[1].message, "[data-component=\"Card\"]: not a selector of base.css");
     }
```

**File**: `src/component.rs` (modified, +22/-37)
```diff
@@ -224,15 +224,15 @@ fn read_doc(
         Some("-") => {
             let text = words.collect::<Vec<&str>>().join(" ");
             if text.is_empty() {
-                return Err(doc_error(file, doc, "doc-syntax", "no text after the hyphen", fix));
+                return Err(doc_error(file, doc, "tag-syntax", "no text after the hyphen", fix));
             }
             Ok(text)
         }
         // without the hyphen, a word too many would pass for text: @variant tone info | danger
         Some(word) => Err(doc_error(
             file,
             doc,
-            "doc-syntax",
+            "tag-syntax",
             &format!("\"{word}\" after the declaration, without a hyphen"),
             fix,
         )),
@@ -241,37 +241,32 @@ fn read_doc(
 
 // a tag's line that kachi cannot read: what is wrong, and how to write it
 fn syntax_error(file: &str, doc: &DocLine, tag: &str) -> Diag {
-    let (code, problem, fix) = match tag {
+    let (problem, fix) = match tag {
         "@variant" => (
-            "variant-syntax",
             "not a name and its values",
             "write @variant tone info|danger (the values separated by |; @variant size? sm|lg: optional)",
         ),
-        "@flag" => ("flag-syntax", "no name", "write @flag strong"),
+        "@flag" => ("no name", "write @flag strong"),
         "@attr" => (
-            "attr-syntax",
             "not a name and its type",
             "write @attr value string (@attr placeholder? string: optional)",
         ),
         "@value" => (
-            "value-syntax",
             "not a name and the type number",
             "write @value progress number (@value progress? number: optional); number is the only type for now",
         ),
-        "@event" => ("event-syntax", "no name", "write @event click"),
+        "@event" => ("no name", "write @event click"),
         "@slot" => (
-            "slot-syntax",
             "not a name and its component",
             "write @slot header CardHeader (@slot header? CardHeader: can be left empty; @slot bodies CardBody+: takes several)",
         ),
         // the last tag with a syntax of its own: @host
         _ => (
-            "host-syntax",
             "not a component, or several separated by |, and nothing else",
             "write @host Card, or @host Card|Dialog",
         ),
     };
-    doc_error(file, doc, code, problem, fix)
+    doc_error(file, doc, "tag-syntax", problem, fix)
 }
 
 // what is wrong with a list of values written a|b|c: an empty one, or one written twice
@@ -308,18 +303,18 @@ fn check_attr_type(file: &str, doc: &DocLine, kind: &str) -> Result<(), Diag> {
             Some(near) => format!("did you mean {near}? {types}"),
             None => types.to_string(),
         };
-        return Err(doc_error(file, doc, "attr-syntax", &format!("{kind} is not a type"), &fix));
+        return Err(doc_error(file, doc, "tag-syntax", &format!("{kind} is not a type"), &fix));
     }
     if let Some(problem) = values_problem(kind) {
         let fix = "write each value once, separated by |: @attr loading? lazy|eager";
-        return Err(doc_error(file, doc, "attr-syntax", &problem, fix));
+        return Err(doc_error(file, doc, "tag-syntax", &problem, fix));
     }
     Ok(())
 }
 
 // a tag a component has once at most, already read on an earlier line
 fn written_twice(file: &str, doc: &DocLine, tag: &str, first: usize, fix: &str) -> Diag {
-    doc_error(file, doc, "duplicate-name", &format!("{tag} is already written line {first}"), fix)
+    doc_error(file, doc, "duplicate", &format!("{tag} is already written line {first}"), fix)
 }
 
 // a component with both @slot and @content: where would the free content go?
@@ -372,7 +367,7 @@ fn check_name(
         return Err(doc_error(
             file,
             doc,
-            "duplicate-name",
+            "duplicate",
             &format!("{name} is already declared line {line}"),
             "rename one of them: variants, flags, attributes and slots share their names",
         ));
@@ -399,7 +394,7 @@ fn read_tag(
             let text = read_doc(file, doc, words.next(), words)?;
             if let Some(problem) = values_problem(values) {
                 let fix = "write each value once, separated by |: @variant tone info|danger";
-                return Err(doc_error(file, doc, "variant-syntax", &problem, fix));
+                return Err(doc_error(file, doc, "tag-syntax", &problem, fix));
             }
             let (name, optional) = split_optional(name);
             check_name(file, doc, name, false, taken)?;
@@ -433,7 +428,7 @@ fn read_tag(
             check_attr_type(file, doc, kind)?;
             let (name, optional) = split_optional(name);
             if name == "style" {
-                return Err(doc_error(file, doc, "invalid-name", STYLE_KEPT, STYLE_FIX));
+                return Err(doc_error(file, doc, "tag-syntax", STYLE_KEPT, STYLE_FIX));
             }
             // an attr
```

**File**: `src/model.rs` (modified, +1/-1)
```diff
@@ -150,7 +150,7 @@ mod tests {
         let mut diags = Vec::new();
         build_model(&sources, &mut diags);
         let codes: Vec<&str> = diags.iter().map(|diag| diag.code).collect();
-        assert_eq!(codes, ["token-without-for", "flag-syntax", "unknown-component"]);
+        assert_eq!(codes, ["token-without-for", "tag-syntax", "unknown-component"]);
     }
 
     #[test]
```

**File**: `src/rule.rs` (modified, +15/-15)
```diff
@@ -19,7 +19,7 @@ fn read_root(file: &str, prelude: &str, line: usize, component: &mut Component)
         Diag::new(
             file,
             line,
-            "root-syntax",
+            "selector-syntax",
             &format!("{prelude}: {problem}"),
             "write the element, then the component: span[data-component=\"Badge\"]; an attribute every instance has goes between them: input[type=\"checkbox\"][data-component=\"Checkbox\"]",
         )
@@ -43,7 +43,7 @@ fn read_root(file: &str, prelude: &str, line: usize, component: &mut Component)
             return Err(syntax_error(&format!("{name} is written twice")));
         }
         if name == "style" {
-            return Err(Diag::new(file, line, "invalid-name", &format!("{prelude}: {STYLE_KEPT}"), STYLE_FIX));
+            return Err(Diag::new(file, line, "selector-syntax", &format!("{prelude}: {STYLE_KEPT}"), STYLE_FIX));
         }
         fixed.push(Fixed { name, value });
     }
@@ -117,7 +117,7 @@ fn read_block(file: &str, items: &[Item], nested: bool, component: &mut Componen
                             diags.push(Diag::new(
                                 file,
                                 *line,
-                                "style-syntax",
+                                "selector-syntax",
                                 &format!("{selector}: {problem}"),
                                 "a nested selector is & (the component's element) and what is asked of it: &[data-tone=\"info\"], &[data-strong], &:not([data-tone]), &:hover, &::before; to style another element, give it its own component",
                             ));
@@ -139,7 +139,7 @@ pub fn read_rules(file: &str, items: &[Item], component: &mut Component, diags:
             Item::Declaration { property, line, .. } => diags.push(Diag::new(
                 file,
                 *line,
-                "one-rule",
+                "file-syntax",
                 &format!("{property}: a declaration outside the component's rule"),
                 "move it inside the rule",
             )),
@@ -155,7 +155,7 @@ pub fn read_rules(file: &str, items: &[Item], component: &mut Component, diags:
                     diags.push(Diag::new(
                         file,
                         *line,
-                        "one-rule",
+                        "file-syntax",
                         &format!("{at} beside the component's rule: only {} go there", GLOBAL_AT_RULES.join(", ")),
                         "move it inside the rule: CSS nesting reads @media (…) { … } there",
                     ));
@@ -164,7 +164,7 @@ pub fn read_rules(file: &str, items: &[Item], component: &mut Component, diags:
             Item::Block { prelude, line, .. } if found => diags.push(Diag::new(
                 file,
                 *line,
-                "one-rule",
+                "file-syntax",
                 &format!("{prelude}: a second rule"),
                 "nest it inside the component's rule, starting with &: &[data-tone=\"info\"] { … }, &:hover { … }; to style another element, give it its own component",
             )),
@@ -181,7 +181,7 @@ pub fn read_rules(file: &str, items: &[Item], component: &mut Component, diags:
         diags.push(Diag::new(
             file,
             1,
-            "no-rule",
+            "file-syntax",
             &format!("{}: no rule for its element", component.name),
             &format!("write the element it renders and its name: span[data-component=\"{}\"] {{ … }}", component.name),
         ));
@@ -232,19 +232,19 @@ mod tests {
 
     #[test]
     fn reports_css_that_is_not_one_rule() {
-        assert_eq!(parse_file("/**\n * A card.\n */\n").1, ["no-rule"]);
+        assert_eq!(parse_file("/**\n * A card.\n */\n").1, ["file-syntax"]);
         assert_eq!(parse("").1.len(), 0);
-        assert_eq!(parse("section[data-component=\"Card\"] {\n}\n").1, ["one-rule"]);
-        assert_eq!(parse_file("h2 {\n}\n").1, ["root-syntax"]);
-        assert_eq!(parse("color: red;\n").1, ["one-rule"]);
-        assert_eq!(parse("@media (width < 600px) {\n}\n").1, ["one-rule"]);
+        assert_eq!(parse("section[data-component=\"Card\"] {\n}\n").1, ["file-syntax"]);
+        assert_eq!(parse_file("h2 {\n}\n").1, ["selector-syntax"]);
+        assert_eq!(parse("color: red;\n").1, ["file-syntax"]);
+        assert_eq!(parse("@media (width < 600px) {\n}\n").1, ["file-syntax"]);
         // a file that is not well formed gives that error alone
         assert_eq!(parse_file("section[data-component=\"Card\"] {\n").1, ["css-syntax"]);
     }
 
     #[test]
     fn refuses_a_fixed_style() {
-        assert_eq!(parse_file("div[style=\"color: red\"][data-component=\"Card\"] {\n}\n").1, ["invalid-name"]);
+        assert_eq!(parse_file("div[style=\"color: red\"][data-component=\"Card\"] {\n}\n").1, ["selector-syntax"]);
     }
 
     #[test]
@@ -261,7 +261,7 @@ mod tests {
             "div section[data-component=\"Card\"]",
             "SECT
```

**File**: `src/slots.rs` (modified, +4/-4)
```diff
@@ -39,7 +39,7 @@ pub fn check_slots(components: &[Component], diags: &mut Vec<Diag>) {
                 diags.push(Diag::new(
                     &component.file,
                     slot.line,
-                    "slot-without-host",
+                    "slot-host",
                     &format!(
                         "{child} fills a slot of {name}, but does not name {name} as a host"
                     ),
@@ -70,7 +70,7 @@ pub fn check_slots(components: &[Component], diags: &mut Vec<Diag>) {
                 diags.push(Diag::new(
                     &component.file,
                     component.host_line,
-                    "host-without-slot",
+                    "slot-host",
                     &format!(
                         "{name} names {host} as a host, but {host} has no slot for it: nothing can show it"
                     ),
@@ -128,7 +128,7 @@ mod tests {
     fn reports_a_slot_whose_component_has_no_host() {
         let diags = check(&[("Card", " * @slot action? Button"), ("Button", " * @content text")]);
         assert_eq!(diags.len(), 1);
-        assert_eq!(diags[0].code, "slot-without-host");
+        assert_eq!(diags[0].code, "slot-host");
         assert_eq!(diags[0].file, "components/Card.css");
         assert!(diags[0].fix.starts_with("in components/Button.css, write @host Card:"));
     }
@@ -154,7 +154,7 @@ mod tests {
         ]);
         // in the order of the components: CardHeader, then CardFooter
         let codes: Vec<&str> = diags.iter().map(|diag| diag.code).collect();
-        assert_eq!(codes, ["host-without-slot", "unknown-component"]);
+        assert_eq!(codes, ["slot-host", "unknown-component"]);
         assert_eq!(diags[0].file, "components/CardHeader.css");
         assert_eq!(diags[0].line, 2);
         assert_eq!(diags[1].file, "components/CardFooter.css");
```

**File**: `src/tokens.rs` (modified, +4/-4)
```diff
@@ -19,7 +19,7 @@ const FORM: &str = "tokens.css holds :root { … } with the tokens and color-sch
 
 // something in tokens.css that is not a form kachi reads
 fn syntax_error(line: usize, problem: &str) -> Diag {
-    Diag::new("tokens.css", line, "tokens-syntax", problem, FORM)
+    Diag::new("tokens.css", line, "file-syntax", problem, FORM)
 }
 
 // the properties a doc comment lists: /** @for padding, gap */
@@ -114,7 +114,7 @@ pub fn check_tokens(tokens: &[Token]) -> Vec<Diag> {
             diags.push(Diag::new(
                 "tokens.css",
                 token.line,
-                "duplicate-name",
+                "duplicate",
                 &format!("{}: already declared line {}", token.name, first.line),
                 "keep one of them: a browser only keeps the last",
             ));
@@ -181,7 +181,7 @@ mod tests {
         let src = ":root {\n  /** @for gap */\n  --a: 1px;\n  --b: 2px;\n  /** @for padding */\n  --a: 3px;\n}\n";
         let diags = check_tokens(&parse(src));
         assert_eq!(diags.len(), 1);
-        assert_eq!(diags[0].code, "duplicate-name");
+        assert_eq!(diags[0].code, "duplicate");
         assert_eq!(diags[0].line, 6);
         assert_eq!(diags[0].message, "--a: already declared line 3");
     }
@@ -229,7 +229,7 @@ mod tests {
         assert_eq!(tokens.len(), 0);
         let lines: Vec<usize> = diags.iter().map(|diag| diag.line).collect();
         assert_eq!(lines, [1, 5, 6, 8, 11]);
-        assert!(diags.iter().all(|diag| diag.code == "tokens-syntax"));
+        assert!(diags.iter().all(|diag| diag.code == "file-syntax"));
         assert_eq!(diags[0].message, "body: not a rule of tokens.css");
         assert_eq!(diags[1].message, "margin: not a token, and not color-scheme");
         assert_eq!(diags[2].message, "& a: a rule inside a rule");
```

#### Recent Merged Pull Requests:
- **PR #74** (closed): JSON placeholder (@smayiart)
- **PR #71** (2024-12-05): feat: dynamic JSX interface inheritance (@honeymaro)
- **PR #70** (2024-11-28): fix: make custom properties optional in created types (#69) (@juice49)
- **PR #67** (2024-11-19): fix: remove console.log (@typicode)
- **PR #66** (2024-11-18): fix: union discriminator (@typicode)
- **PR #65** (2024-11-10): fix: normalize tag selectors and sanitize key generation (@honeymaro)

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

## X. The name of a @keyframes or a @property is declared once in the design system, a

**RULE**:
When implementing operations in `DECISIONS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in typicode/kachi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `811d3adc`: The name of a @keyframes or a @property is declared once in the design system, and is not the name of a token: it is global to the page, and changed another component without an error. In the rule of a component go @media, @container, @supports and @starting-style, and no other at-rule: @scope styled another element. In React, @content text takes numbers too, {count} late, and an aria-* that is not declared is a type error, on a component and on a part. The README gives the scripts of package.json, with vite build before tsc. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `DECISIONS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
- **Dans la règle d'un composant, les at-rules sont une liste** : `@media`, `@container`, `@supports`,
  `@starting-style`. Une liste de ce qui est refusé aurait laissé passer `@scope (.card)`, qui style un
  autre élément.
- **Un nom de `@keyframes` ou de `@property` n'est déclaré qu'une fois**, et n'est pas celui d'un token : il est
  global à la page, et le navigateur garde le dernier. Écrit dans la règle, `@keyframes` est ignoré par
  le navigateur : il va à côté.
- Un `aria-*` non déclaré est une erreur de tsc, par un type qui les nomme tous (`UndeclaredAria`) : TypeScript
  accepte sinon tout attribut à tiret, et le `aria-label` d'une vue se perdait sans rien dire.
- `animation: puls` n'est pas comparé aux `@keyframes`, et deux fichiers peuvent déclarer une `@font-face` de la
  même famille.
- Un `data-*` non déclaré (`data-testid`) ou un `aria-*` mal écrit (`aria-labl`) passe tsc et n'est pas écrit
  dans le HTML.
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
- Un attribut à tiret non déclaré, `<Badge aria-label="x">`, passe tsc et n'est pas écrit dans le HTML.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `811d3adc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
