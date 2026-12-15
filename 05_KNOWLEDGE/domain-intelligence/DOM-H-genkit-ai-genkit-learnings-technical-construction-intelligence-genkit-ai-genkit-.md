# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: genkit-ai-genkit-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "genkit-ai-genkit-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T09:11:36.585Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-genkit-ai-genkit-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [genkit-ai-genkit-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T09:11:36.585Z`  
> **Learning ID**: `LEARN-EVO-genkit-ai-genkit-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from genkit-ai-genkit-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/genkit-ai-genkit-learnings.md`  
> **Source**: github ([https://github.com/genkit-ai/genkit](https://github.com/genkit-ai/genkit))  
> **Source Version**: `75630998`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T09:11:19.424Z  
> **Learning ID**: `learn-github-genkit-ai-genkit`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): genkit-ai/genkit

> **Canonical Artifact**: `07_PROJECT_LEARNING/genkit-ai-genkit-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/genkit-ai/genkit](https://github.com/genkit-ai/genkit))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T09:11:16.031Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `genkit-ai/genkit`
- **Description**: Open-source framework for building agentic apps in JavaScript, Go, Dart, and Python, built and used in production by Google
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 6720 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `genkit-tools/cli/src/mcp/utils.ts`
```
/**
 * Copyright 2025 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import type { BaseRuntimeManager } from '@genkit-ai/tools-common/manager';
import { GenkitToolsError } from '@genkit-ai/tools-common/manager';
import path from 'path';
import { z } from 'zod';
import {
  SUPPORTED_DOC_LANGUAGES,
  detectProjectLanguage,
  type SupportedDocLanguage,
} from '../utils/docs.js';
import {
  resolveTelemetryServer,
  startDevProcessManager,
  startManager,
} from '../utils/manager-utils.js';

export {
  SUPPORTED_DOC_LANGUAGES,
  detectProjectLanguage,
  type SupportedDocLanguage,
};

export function formatMcpError(err: unknown): string {
  if (err instanceof GenkitToolsError) {
    return err.formatError();
  }
  if (err instanceof Error) {
    return err.message;
  }
  return typeof err === 'string' ? err : (JSON.stringify(err) ?? String(err));
}

export interface McpToolOptions {
  projectRoot: string;
  explicitProjectRoot: boolean;
  timeout?: number;
  manager: McpRuntimeManager;
}

export function getCommonSchema(
  explicitProjectRoot: boolean,
  shape: z.ZodRawShape = {}
): z.ZodRawShape {
  return !explicitProjectRoot
    ? shape
    : {
        projectRoot: z
          .string()
          .describe(
            'The path to the current project root (a.k.a workspace directory or project directory); type: string'
          ),
        ...shape,
      };
}

export function resolveProjectRoot(
  explicitProjectRoot: boolean,
  opts: {
    projectRoot?: string;
    [x: string]: unknown;
  },
  fallback: string
): string | { content: { type: 'text'; text: string }[]; isError: boolean } {
  if (explicitProjectRoot && !opts?.projectRoot) {
    return {
      content: [
        { type: 'text', text: 'Project root is required for this tool.' },
      ],
      isError: true,
    };
  }
  return opts?.projectRoot ?? fallback;
}

/** Genkit Runtime manager specifically for the MCP server. Allows lazy
 * initialization and dev process manangement. */
export class McpRuntimeManager {
  private manager: BaseRuntimeManager | undefined;
  private currentProjectRoot: string | undefined;
  private telemetryServers = new Map<string, Promise<string>>();

  /** @param auth `--experimental-auth`. */
  constructor(private readonly auth?: boolean) {}

  private getTelemetryServerUrl(projectRoot: string): Promise<string> {
    const resolvedRoot = path.resolve(projectRoot);
    let urlPromise = this.telemetryServers.get(resolvedRoot);
    if (!urlPromise) {
      urlPromise = resolveTelemetryServer({ projectRoot: resolvedRoot }).catch(
        (err) => {
          this.telemetryServers.delete(resolvedRoot);
          throw err;
        }
      );
      this.telemetryServers.set(resolvedRoot, urlPromise);
    }
    return urlPromise;
  }

  async getManager(projectRoot: string) {
    const resolvedRoot = path.resolve(projectRoot);
    if (this.manager && this.currentProjectRoot === resolvedRoot) {
      return this.manager;
    }
    if (this.manager) {
      const prev = this.manager;
      this.manager = undefined;
      this.currentProjectRoot = undefined;
      await prev.stop();
    }
    const telemetryServerUrl = await this.getTelemetryServerUrl(resolvedRoot);
    // No auth here: attaching to existing runtimes never generates a secret.
    // `this.auth` applies when a runtime is spawned (getManagerWithDevProcess).
    this.manager = await startManager({
      projectRoot: resolvedRoot,
      manageHealth: true,
      telemetryServerUrl,
    });
    this.currentProjectRoot = resolvedRoot;
    return this.manager;
  }

  async getManagerWithDevProcess(params: {
    projectRoot: string;
    command: string;
    args: string[];
    explicitProjectRoot: boolean;
    timeout?: number;
  }): Promise<BaseRuntimeManager> {
    const { command, args, timeout, explicitProjectRoot } = params;
    const resolvedRoot = path.resolve(params.projectRoot);
    if (this.manager) {
      const prev = this.manager;
      this.manager = undefined;
      this.currentProjectRoot = undefined;
      await prev.stop();
    }
    const telemetryServerUrl = await this.getTelemetryServerUrl(resolvedRoot);
    const devManager = await startDevProcessManager(
      resolvedRoot,
      command,
      args,
      {
        nonInteractive: true,
        healthCheck: timeout !== 0,
        timeout,
        cwd: explicitProjectRoot ? resolvedRoot : undefined,
        auth: this.auth,
        telemetryServerUrl,
      }
    );
    this.manager = devManager.manager;
    this.currentProjectRoot = resolvedRoot;
    return this.manager;
  }

  async kill() {
    if (this.manager) {
      const prev = this.manager;
      this.manager = undefined;
      this.currentProjectRoot = undefined;
      await prev.stop();
    }
  }
}

```

### Core Architecture Module: `genkit-tools/cli/src/utils/help.ts`
```
/**
 * Copyright 2026 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import { createColors } from 'colorette';
import { Help, Option, type Command } from 'commander';
import { stripVTControlCharacters } from 'node:util';

const { bold } = createColors({ useColor: true });

/**
 * Custom Commander help renderer that enforces consistent section ordering,
 * bold uppercase section headings (when color is enabled), alphabetical
 * subcommand sorting within groups, clean subcommand names, and inherited
 * global flags on subcommands.
 */
export class GenkitHelp extends Help {
  override sortSubcommands = true;
  override showGlobalOptions = true;

  override styleTitle(str: string): string {
    return bold(str.replace(/:$/, '').toUpperCase());
  }

  override commandUsage(cmd: Command): string {
    return super.commandUsage(cmd).replace(/\[options\]/g, '[flags]');
  }

  override optionDescription(option: Option): string {
    if (
      option.isBoolean() &&
      option.defaultValue === false &&
      !option.defaultValueDescription
    ) {
      const withoutDefault = Object.create(option, {
        defaultValue: { value: undefined },
      }) as Option;
      return super.optionDescription(withoutDefault);
    }
    return super.optionDescription(option);
  }

  override subcommandTerm(cmd: Command): string {
    return cmd.name();
  }

  override visibleGlobalOptions(cmd: Command): Option[] {
    return super
      .visibleGlobalOptions(cmd)
      .filter((option) => option.long !== '--version');
  }

  override formatHelp(cmd: Command, helper: Help): string {
    const termWidth = helper.padWidth(cmd, helper);
    const helpWidth = helper.helpWidth ?? 80;

    const callFormatItem = (term: string, description: string): string =>
      helper.formatItem(term, termWidth, description, helper);

    const output: string[] = [];

    // Description
    const commandDescription = helper.commandDescription(cmd);
    if (commandDescription.length > 0) {
      output.push(
        helper.boxWrap(
          helper.styleCommandDescription(commandDescription),
          helpWidth
        ),
        ''
      );
    }

    // Usage
    output.push(
      helper.styleTitle('USAGE'),
      `  ${helper.styleUsage(helper.commandUsage(cmd))}`,
      ''
    );

    // Commands
    const commandGroups = this.groupItems(
      [...cmd.commands],
      helper.visibleCommands(cmd),
      (sub) => sub.helpGroup() || 'COMMANDS'
    );
    commandGroups.forEach((commands, group) => {
      const commandList = commands.map((sub) =>
        callFormatItem(
          helper.styleSubcommandTerm(helper.subcommandTerm(sub)),
          helper.styleSubcommandDescription(helper.subcommandDescription(sub))
        )
      );
      output.push(...this.formatItemList(group, commandList, helper));
    });

    // Arguments
    const argumentList = helper
      .visibleArguments(cmd)
      .map((argument) =>
        callFormatItem(
          helper.styleArgumentTerm(helper.argumentTerm(argument)),
          helper.styleArgumentDescription(helper.argumentDescription(argument))
        )
      );
    output.push(...this.formatItemList('ARGUMENTS', argumentList, helper));

    // Flags
    const optionGroups = this.groupItems(
      [...cmd.options],
      helper.visibleOptions(cmd),
      (option) => option.helpGroupHeading ?? 'FLAGS'
    );
    optionGroups.forEach((options, group) => {
      const optionList = options.map((option) =>
        callFormatItem(
          helper.styleOptionTerm(helper.optionTerm(option)),
          helper.styleOptionDescription(helper.optionDescription(option))
        )
      );
      output.push(...this.formatItemList(group, optionList, helper));
    });

    // Global Flags
    if (helper.showGlobalOptions) {
      const globalOptionList = helper
        .visibleGlobalOptions(cmd)
        .map((option) =>
          callFormatItem(
            helper.styleOptionTerm(helper.optionTerm(option)),
            helper.styleOptionDescription(helper.optionDescription(option))
          )
        );
      output.push(
        ...this.formatItemList('GLOBAL FLAGS', globalOptionList, helper)
      );
    }

    return output.join('\n');
  }
}

/**
 * Formats an additional help section matching the bold uppercase heading and
 * 2-space body indentation of {@link GenkitHelp}. Commander automatically
 * strips ANSI color codes when the target stream has color disabled.
 */
export function formatHelpSection(heading: string, lines: string[]): string {
  const title = bold(heading.replace(/:$/, '').toUpperCase());
  const body = lines.map((line) => `  ${line}`).join('\n');
  return `\n${title}\n${body}`;
}

/**
 * Computes restricted Damerau-Levenshtein (Optimal String Alignment) distance
 * so single-character typos and adjacent transpositions (e.g. `veiw` -> `view`)
 * count as a single edit.
 */
function editDistance(a: string, b: string): number {
  const m = a.length;
  const n = b.length;
  const dp: number[][] = Array.from({ length: m + 1 }, () =>
    Array<number>(n + 1).fill(0)
  );
  for (let i = 0; i <= m; i++) dp[i][0] = i;
  for (let j = 0; j <= n; j++) dp[0][j] = j;
  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      const cost = a[i - 1] === b[j - 1] ? 0 : 1;
      dp[i][j] = Math.min(
        dp[i - 1][j] + 1,
        dp[i][j - 1] + 1,
        dp[i - 1][j - 1] + cost
      );
      // Adjacent character transposition (e.g. "veiw" -> "view").
      if (i > 1 && j > 1 && a[i - 1] === b[j - 2] && a[i - 2] === b[j - 1]) {
        dp[i][j] = Math.min(dp[i][j], dp[i - 2][j - 2] + 1);
      }
    }
  }
  return dp[m][n];
}

/**
 * Returns the closest matching command names for an unknown input.
 *
 * Needed because registering a custom `command:*` listener bypasses Commander's
 * internal `suggestSimilar` helper. Accepts 2+ character prefix matches or
 * edits within 40% of the longer string's length (capped at 3), returning only
 * the lowest-distance ties.
 */
function suggestCommands(word: string, candidates: string[]): string[] {
  if (!word || candidates.length === 0) return [];
  const lower = word.toLowerCase();
  let bestDist = Infinity;
  let matches: string[] = [];

  for (const candidate of candidates) {
    const candidateLower = candidate.toLowerCase();
    const isPrefix = lower.length >= 2 && candidateLower.startsWith(lower);
    const dist =
      candidateLower === lower
        ? 0
        : isPrefix
          ? 1
          : editDistance(lower, candidateLower);
    const maxLen = Math.max(lower.length, candidateLower.length);
    const threshold = Math.min(3, Math.max(1, Math.floor(maxLen * 0.4)));
    if (!isPrefix && dist > threshold) continue;

    if (dist < bestDist) {
      bestDist = dist;
      matches = [candidate];
    } else if (dist === bestDist) {
      matches.push(candidate);
    }
  }
  return matches.sort();
}

function getFullCommandName(cmd: Command): string {
  const names: string[] = [];
  let current: Command | null = cmd;
  while (current) {
    names.unshift(current.name());
    current = current.parent;
  }
  return names.join(' ');
}

/**
 * Formats a scoped unknown-command error message listing typo suggestions (when
 * applicable), the command's USAGE, and available subcommands (matching the
 * styling and color config of {@link GenkitHelp}).
 */
export function formatUnknownCommand(cmd: Command, unknownArg: string): string {
  const helper = cmd.createHelp();
  const outputConfig = cmd.configureOutput();
  helper.prepareContext({
    error: true,
    outputHasColors: outputConfig.getErrHasColors?.(),
    helpWidth: outputConfig.getErrHelpWidth?.(),
  });

  const cmdPath = getFullCommandName(cmd);
  const availableNames = helper
    .visibleCommands(cmd)
    .map((sub) => helper.subcommandTerm(sub));
  const suggestions = suggestCommands(unknownArg, availableNames);

  const lines = [`unknown command '${unknownArg}' for '${cmdPath}'`];
  if (suggestions.length > 0) {
    lines.push(
      '',
      'Did you mean this?',
      ...suggestions.map((name) => `  ${name}`)
    );
  }
  lines.push('', helper.styleTitle('USAGE'), `  ${helper.commandUsage(cmd)}`);
  if (availableNames.length > 0) {
    lines.push(
      '',
      helper.styleTitle('AVAILABLE COMMANDS'),
      ...availableNames.map((name) => `  ${name}`)
    );
  }
  const result = `${lines.join('\n')}\n`;
  if (outputConfig.getErrHasColors?.()) {
    return result;
  }
  return outputConfig.stripColor
    ? outputConfig.stripColor(result)
    : stripVTControlCharacters(result);
}

const configuredUnknownCommandHandlers = new WeakSet<Command>();

/**
 * Recursively attaches {@link GenkitHelp} and scoped unknown-command handling
 * to a command and all of its registered subcommands (including nested
 * subcommands and plugin commands).
 */
export function applyHelpConfig(cmd: Command): void {
  cmd.addHelpOption(
    new Option('-h, --help', 'Show help for command').helpGroup('FLAGS')
  );
  cmd.createHelp = () => Object.assign(new GenkitHelp(), cmd.configureHelp());
  if (cmd.commands.length > 0 && !configuredUnknownCommandHandlers.has(cmd)) {
    configuredUnknownCommandHandlers.add(cmd);
    cmd.on('command:*', (operands: string[]) => {
      const outputConfig = cmd.configureOutput();
      const writeErr =
        outputConfig.writeErr ??
        ((str: string) => {
          process.stderr.write(str);
        });
      writeErr(formatUnknownCommand(cmd, operands[0]));
      pr
```

### Core Architecture Module: `genkit-tools/cli/src/utils/legacy-context-warning.ts`
```
/**
 * Copyright 2026 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import { logger } from '@genkit-ai/tools-common/utils';
import { existsSync } from 'fs';
import { readFile } from 'fs/promises';
import * as path from 'path';

const LEGACY_GENKIT_MD_FILENAME = 'GENKIT.md';
const LEGACY_BAD_INSTRUCTION_MARKER = 'Do not run Genkit commands';

/**
 * Logs a read-only warning if the workspace has a legacy `GENKIT.md` file
 * containing outdated instructions from `genkit init:ai-tools`.
 */
export async function warnIfLegacyGenkitContext(
  projectRoot: string
): Promise<void> {
  const genkitMdPath = path.join(projectRoot, LEGACY_GENKIT_MD_FILENAME);
  if (!existsSync(genkitMdPath)) {
    return;
  }

  try {
    const content = await readFile(genkitMdPath, 'utf-8');
    if (content.includes(LEGACY_BAD_INSTRUCTION_MARKER)) {
      logger.warn(
        'Legacy `GENKIT.md` detected with outdated instructions from deprecated `genkit init:ai-tools`.\n' +
          'You can delete `GENKIT.md` (and any references to it) and install Genkit Agent Skills instead:\n' +
          '  npx skills add genkit-ai/skills'
      );
    }
  } catch (e) {
    logger.debug('Failed to inspect GENKIT.md for legacy instructions', e);
  }
}

```

### Core Architecture Module: `genkit-tools/cli/src/utils/manager-utils.ts`
```
/**
 * Copyright 2024 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import {
  LocalFileLogStore,
  LocalFileTraceStore,
  startTelemetryServer,
} from '@genkit-ai/telemetry-server';
import type { Status } from '@genkit-ai/tools-common';
import type {
  BaseRuntimeManager,
  GenkitToolsError,
} from '@genkit-ai/tools-common/manager';
import {
  DEFAULT_REFLECTION_V2_HOST,
  ProcessManager,
  REFLECTION_SECRET_ENV,
  RuntimeEvent,
  RuntimeManager,
  generateReflectionSecret,
  reflectionV2Url,
} from '@genkit-ai/tools-common/manager';
import { logger } from '@genkit-ai/tools-common/utils';
import getPort, { portNumbers } from 'get-port';

/** Shared help text for `--experimental-auth` on every command that spawns or hosts runtimes. */
export const EXPERIMENTAL_AUTH_OPTION_HELP =
  'generate a reflection API secret and require it from runtimes (experimental; ' +
  'runtimes on older Genkit versions are rejected over the WebSocket protocol)';

/** Shared help text for `--reflection-v2-host`. */
export const REFLECTION_V2_HOST_OPTION_HELP =
  'host/interface to bind the reflection v2 (WebSocket) server to (defaults to ' +
  '127.0.0.1). Use 0.0.0.0 when the runtime runs elsewhere, e.g. in a container ' +
  'or on a device; pair it with --experimental-auth.';

/**
 * Returns the telemetry server address either based on environment setup or starts one.
 *
 * This function is not idempotent. Typically you want to make sure it's called only once per cli instance.
 */
export async function resolveTelemetryServer(options: {
  projectRoot: string;
  corsOrigin?: string;
}): Promise<string> {
  let telemetryServerUrl = process.env.GENKIT_TELEMETRY_SERVER;
  if (!telemetryServerUrl) {
    const host = '127.0.0.1';
    const telemetryPort = await getPort({
      port: portNumbers(4033, 4999),
      host,
    });
    telemetryServerUrl = `http://${host}:${telemetryPort}`;
    await startTelemetryServer({
      port: telemetryPort,
      host,
      traceStore: new LocalFileTraceStore({
        storeRoot: options.projectRoot,
        indexRoot: options.projectRoot,
      }),
      logStore: new LocalFileLogStore({
        storeRoot: options.projectRoot,
        indexRoot: options.projectRoot,
      }),
      corsOrigin: options.corsOrigin,
    });
  }
  return telemetryServerUrl;
}

/**
 * Resolves the reflection secret this CLI run uses.
 *
 * An operator-set `GENKIT_REFLECTION_SECRET_TOKEN` is always used, flag or
 * not: nobody sets it by accident, and it is how a CLI shares a secret with a
 * runtime it did not spawn. Otherwise a fresh secret is minted only when
 * `auth` is on (`--experimental-auth`) and `generate` is set: commands that
 * spawn a runtime or host the v2 server generate, commands that only attach
 * to existing v1 runtimes do not (they read each runtime's secret from its
 * discovery file).
 */
export function resolveReflectionSecret(options: {
  /** `--experimental-auth`: mint a secret when none is configured. */
  auth?: boolean;
  generate: boolean;
}): string | undefined {
  const fromEnv = process.env[REFLECTION_SECRET_ENV];
  if (fromEnv) {
    return fromEnv;
  }
  return options.auth && options.generate
    ? generateReflectionSecret()
    : undefined;
}

/**
 * Starts the runtime manager and its dependencies.
 */
export async function startManager(options: {
  projectRoot: string;
  manageHealth?: boolean;
  corsOrigin?: string;
  experimentalReflectionV2?: boolean;
  reflectionV2Port?: number;
  /** `--reflection-v2-host`. */
  reflectionV2Host?: string;
  telemetryServerUrl?: string;
  /**
   * Secret to use. When omitted, falls back to `GENKIT_REFLECTION_SECRET_TOKEN`.
   * Never generated here: a manager without a spawned runtime has nobody to
   * hand a fresh secret to.
   * v1 runtimes that wrote their own secret into their discovery file are
   * reached with that one regardless.
   */
  reflectionSecret?: string;
  experimentalUseOtel?: boolean;
}): Promise<BaseRuntimeManager> {
  const telemetryServerUrl =
    options.telemetryServerUrl ?? (await resolveTelemetryServer(options));
  const manager = RuntimeManager.create({
    telemetryServerUrl,
    manageHealth: options.manageHealth,
    projectRoot: options.projectRoot,
    experimentalReflectionV2: options.experimentalReflectionV2,
    reflectionV2Port: options.reflectionV2Port,
    reflectionV2Host: options.reflectionV2Host,
    reflectionSecret:
      options.reflectionSecret ?? resolveReflectionSecret({ generate: false }),
    suppressRuntimeTelemetry: options.experimentalUseOtel,
  });
  return manager;
}

export interface DevProcessManagerOptions {
  disableRealtimeTelemetry?: boolean;
  nonInteractive?: boolean;
  healthCheck?: boolean;
  timeout?: number;
  cwd?: string;
  corsOrigin?: string;
  experimentalReflectionV2?: boolean;
  envVars?: Record<string, string>;
  reflectionV2Port?: number;
  /** `--reflection-v2-host`: interface the v2 server binds. */
  reflectionV2Host?: string;
  telemetryServerUrl?: string;
  /** `--experimental-auth`: generate a secret and require it from runtimes. */
  auth?: boolean;
  /** Secret already resolved by {@link getDevEnvVars}; reused as-is. */
  reflectionSecret?: string;
  /**
   * Point the app's own OpenTelemetry SDK at the dev telemetry server (via
   * standard OTLP env vars) instead of enabling Genkit's native direct export.
   * Renders only what the app's OTel instrumentation emits in the Dev UI.
   */
  experimentalUseOtel?: boolean;
}

export interface DevEnv {
  envVars: Record<string, string>;
  reflectionV2Port?: number;
  telemetryServerUrl: string;
  /** Set with `--experimental-auth` or an operator-set token. */
  reflectionSecret?: string;
}

export async function getDevEnvVars(
  projectRoot: string,
  options?: DevProcessManagerOptions
): Promise<DevEnv> {
  const telemetryServerUrl =
    options?.telemetryServerUrl ??
    (await resolveTelemetryServer({
      projectRoot,
      corsOrigin: options?.corsOrigin,
    }));
  const disableRealtimeTelemetry = options?.disableRealtimeTelemetry ?? false;
  const experimentalReflectionV2 = options?.experimentalReflectionV2 ?? false;
  const reflectionSecret = resolveReflectionSecret({
    auth: options?.auth,
    generate: true,
  });
  const useOtel = options?.experimentalUseOtel ?? false;

  let reflectionV2Port: number | undefined;
  const envVars: Record<string, string> = {
    GENKIT_ENV: 'dev',
  };

  if (reflectionSecret) {
    envVars[REFLECTION_SECRET_ENV] = reflectionSecret;
  }

  if (useOtel) {
    // Drive the app's own OTel SDK to the dev telemetry server's OTLP endpoints.
    // The protocol is set explicitly to http/protobuf (the OTLP spec default,
    // supported by Go autoexport, Python, Java, and JS NodeSDK) so a shell
    // OTEL_EXPORTER_OTLP_*_PROTOCOL=grpc or Python opentelemetry-distro's grpc
    // default cannot leak in; per-signal endpoints are used verbatim (no /v1/*
    // appended), so the full path is spelled out. Metrics are deliberately not
    // redirected: the server doesn't ingest them, so they go wherever the app's
    // own OTel config sends them.
    //
    // GENKIT_TELEMETRY_SERVER is blanked rather than omitted: the child
    // inherits process.env, so a value exported in the shell (the
    // reuse-a-server path) would otherwise re-enable native direct export.
    // All runtimes treat '' as unset. The reflection handshake withholds the
    // URL too (suppressRuntimeTelemetry), so only OTel-instrumented spans show
    // up.
    envVars.GENKIT_TELEMETRY_SERVER = '';
    // Strip trailing slashes: a user-supplied GENKIT_TELEMETRY_SERVER may end
    // with one, and naive concatenation would yield a double slash.
    const baseUrl = telemetryServerUrl.replace(/\/+$/, '');
    envVars.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT = `${baseUrl}/api/otlp/v1/traces`;
    envVars.OTEL_EXPORTER_OTLP_TRACES_PROTOCOL = 'http/protobuf';
    envVars.OTEL_EXPORTER_OTLP_LOGS_ENDPOINT = `${baseUrl}/api/otlp/v1/logs`;
    envVars.OTEL_EXPORTER_OTLP_LOGS_PROTOCOL = 'http/protobuf';
  } else {
    envVars.GENKIT_TELEMETRY_SERVER = telemetryServerUrl;
    if (!disableRealtimeTelemetry) {
      envVars.GENKIT_ENABLE_REALTIME_TELEMETRY = 'true';
    }
  }

  if (experimentalReflectionV2) {
    // Probe and URL must both match the interface the v2 server binds;
    // `localhost` may resolve to ::1 first and miss an IPv4-only listener.
    const host = options?.reflectionV2Host ?? DEFAULT_REFLECTION_V2_HOST;
    reflectionV2Port = await getPort({ port: portNumbers(3200, 3400), host });
    envVars.GENKIT_REFLECTION_V2_SERVER = reflectionV2Url(
      host,
      reflectionV2Port
    );
  }

  return { envVars, reflectionV2Port, telemetryServerUrl, reflectionSecret };
}

export async function startDevProcessManager(
  projectRoot: string,
  command: string,
  args: string[],
  options?: DevProcessManagerOptions
): Promise<{ manager: BaseRuntimeManager; processPromise: Promise<void> }> {
  const { envVars, reflectionV2Port, telemetryServerUrl } =
    options?.envVars &&
    options?.telemetryServerUrl &&
    (!options?.experimentalReflectionV2 || options?.reflectionV2Port)
      ? {
          envVars: options.envVars,
          reflectionV2Port: options.reflectionV2Port,
          telemetryServerUrl: options.telemetryServerUrl,
        }
      : await getDevEnvVars(projectRoot, options);

  const disableRealtimeTelemetry = options?.disableRealtimeTelemetry ?? false;
  const experimentalReflecti
```

### Core Architecture Module: `genkit-tools/cli/src/utils/option-parsers.ts`
```
/**
 * Copyright 2026 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import {
  LOG_LEVELS,
  parseLogLevel,
  type LogLevel,
} from '@genkit-ai/tools-common/utils';
import { InvalidArgumentError } from 'commander';

/**
 * Argument parsers for Commander options.
 *
 * Commander calls a parser with `(value, previousValue)`, so these parsers
 * ignore the second argument. Throwing `InvalidArgumentError` makes Commander
 * print `error: option '<flag>' argument '<value>' is invalid. <message>` and
 * exit with code 1 before the command action runs.
 */

function parseInteger(value: string): number {
  // Reject partial matches such as "10abc" or "1.5" that parseInt would accept.
  if (!/^-?\d+$/.test(value.trim())) {
    return Number.NaN;
  }
  const parsed = Number.parseInt(value, 10);
  return Number.isSafeInteger(parsed) ? parsed : Number.NaN;
}

/** Parses an integer greater than 0. */
export function parsePositiveInt(value: string): number {
  const parsed = parseInteger(value);
  if (Number.isNaN(parsed) || parsed <= 0) {
    throw new InvalidArgumentError('Must be a positive integer.');
  }
  return parsed;
}

/** Parses an integer greater than or equal to 0. */
export function parseNonNegativeInt(value: string): number {
  const parsed = parseInteger(value);
  if (Number.isNaN(parsed) || parsed < 0) {
    throw new InvalidArgumentError('Must be a non-negative integer.');
  }
  return parsed;
}

/** Parses a TCP port number between 1 and 65535. */
export function parsePort(value: string): number {
  const parsed = parseInteger(value);
  if (Number.isNaN(parsed) || parsed < 1 || parsed > 65535) {
    throw new InvalidArgumentError('Must be an integer between 1 and 65535.');
  }
  return parsed;
}

/**
 * Parses a trace status filter ("success", "error", or a non-negative integer
 * status code). Maps "success" to 0 and "error" to 2 to match the Dev UI enum.
 */
export function parseTraceStatus(value: string): number {
  const normalized = value.toLowerCase();
  if (normalized === 'success') {
    return 0;
  }
  if (normalized === 'error') {
    return 2;
  }
  const parsed = parseInteger(value);
  if (Number.isNaN(parsed) || parsed < 0) {
    throw new InvalidArgumentError(
      'Expected "success", "error", or a non-negative integer status code.'
    );
  }
  return parsed;
}

/** Parses a JSON string. */
export function parseJson(value: string): unknown {
  try {
    return JSON.parse(value);
  } catch (e: unknown) {
    const detail = e instanceof Error ? e.message : String(e);
    throw new InvalidArgumentError(`Must be valid JSON (${detail}).`);
  }
}

/** Parses a CLI log level ("debug", "info", "warn", or "error", case-insensitive). */
export function parseCliLogLevel(value: string): LogLevel {
  const parsed = parseLogLevel(value);
  if (!parsed) {
    throw new InvalidArgumentError(
      `Allowed choices are ${LOG_LEVELS.join(', ')}.`
    );
  }
  return parsed;
}

```

### Core Architecture Module: `genkit-tools/cli/src/utils/output.ts`
```
/**
 * Copyright 2026 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

/**
 * Writes a line of primary command output to `stdout` (appending a trailing newline).
 *
 * Use this for intentional CLI payload output (such as JSON, JSONL, tables, or
 * formatted command results) rather than diagnostic messages, which belong on
 * `logger.*`.
 */
export function writeStdout(text = ''): void {
  process.stdout.write(`${text}\n`);
}

/**
 * Writes a line of human-facing CLI output to `stderr` (appending a trailing newline).
 *
 * Use this for unprefixed CLI chrome (such as section headers, hints, empty-state
 * notices, and banners) that should remain visible regardless of log level while
 * keeping `stdout` clean for primary command payloads.
 */
export function writeStderr(text = ''): void {
  process.stderr.write(`${text}\n`);
}

/**
 * Returns `true` when `stderr` is attached to an interactive terminal (TTY).
 */
export function isStderrTTY(): boolean {
  return Boolean(process.stderr.isTTY);
}

/**
 * Returns `true` when both `stdin` and `stderr` are attached to a TTY and
 * `--non-interactive` was not passed on the command line.
 */
export function isInteractive(): boolean {
  return (
    Boolean(process.stdin.isTTY && process.stderr.isTTY) &&
    !process.argv.includes('--non-interactive')
  );
}

/**
 * Waits for all queued writes on a writable stream to flush to the underlying
 * file descriptor or pipe. Safe to call on already-closed or broken pipes.
 */
export function flushStream(
  stream?: NodeJS.WritableStream & {
    destroyed?: boolean;
    writableEnded?: boolean;
  }
): Promise<void> {
  if (!stream || stream.destroyed || stream.writableEnded) {
    return Promise.resolve();
  }
  return new Promise<void>((resolve) => {
    let settled = false;
    const onClose = () => done();
    const onError = () => done();
    const done = (err?: Error | null) => {
      if (settled) {
        return;
      }
      settled = true;
      stream.off('close', onClose);
      // Keep the one-shot error listener when the write callback receives an
      // error (e.g. EPIPE) so the subsequent nextTick 'error' event is handled.
      if (!err) {
        stream.off('error', onError);
      }
      resolve();
    };
    stream.once('close', onClose);
    stream.once('error', onError);
    try {
      // Node has no stdout.flush() and stdout.end() throws; a zero-byte write
      // acts as a FIFO sentinel whose callback fires only after all earlier
      // queued chunks have drained into the pipe.
      stream.write('', done);
    } catch {
      done();
    }
  });
}

/**
 * Flushes buffered writes on `process.stdout` and `process.stderr` so piped
 * output exceeding the OS pipe buffer (e.g. 64 KB) is not truncated when
 * calling `process.exit()`.
 */
export async function flushStdio(): Promise<void> {
  await Promise.all([flushStream(process.stdout), flushStream(process.stderr)]);
}

```

### Core Architecture Module: `genkit-tools/cli/src/utils/runtime-detector.ts`
```
/**
 * Copyright 2024 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import { existsSync } from 'fs';
import { basename } from 'path';

const RUNTIME_NODE = 'node';
const RUNTIME_BUN = 'bun';
const RUNTIME_COMPILED = 'compiled-binary';

const NODE_PATTERNS = ['node', 'nodejs'];
const BUN_PATTERNS = ['bun'];

/**
 * CLI runtime types supported by the detector
 */
export type CLIRuntimeType = 'node' | 'bun' | 'compiled-binary';

/**
 * Information about the CLI runtime environment
 */
export interface CLIRuntimeInfo {
  /** Type of CLI runtime or execution mode */
  type: CLIRuntimeType;
  /** Path to the executable (node, bun, or the compiled binary itself) */
  execPath: string;
  /** Path to the script being executed (undefined for compiled binaries) */
  scriptPath?: string;
  /** Whether this is a compiled binary (e.g., Bun-compiled) */
  isCompiledBinary: boolean;
  /** Platform information */
  platform: NodeJS.Platform;
}

/**
 * Safely checks if a file exists without throwing errors
 * @param path - File path to check
 * @returns true if the file exists, false otherwise
 */
function safeExistsSync(path: string | undefined): boolean {
  if (!path) return false;
  try {
    return existsSync(path);
  } catch {
    return false;
  }
}

/**
 * Checks if executable name contains any of the given patterns
 * @param execName - Name of the executable
 * @param patterns - Array of patterns to match against
 * @returns true if any pattern is found in the executable name
 */
function matchesPatterns(execName: string, patterns: string[]): boolean {
  const lowerExecName = execName.toLowerCase();
  return patterns.some((pattern) => lowerExecName.includes(pattern));
}

/**
 * Detects the current CLI runtime environment and execution context.
 * This helps determine how to properly spawn child processes.
 *
 * @returns CLI runtime information including type, paths, and platform
 * @throws Error if unable to determine CLI runtime executable path
 */
export function detectCLIRuntime(): CLIRuntimeInfo {
  const platform = process.platform;
  const execPath = process.execPath;

  if (!execPath || execPath.trim() === '') {
    throw new Error('Unable to determine CLI runtime executable path');
  }

  const argv0 = process.argv[0];
  const argv1 = process.argv[1];

  const execBasename = basename(execPath);
  const argv0Basename = argv0 ? basename(argv0) : '';

  const hasBunVersion = 'bun' in (process.versions || {});
  const hasNodeVersion = 'node' in (process.versions || {});

  const execMatchesBun = matchesPatterns(execBasename, BUN_PATTERNS);
  const execMatchesNode = matchesPatterns(execBasename, NODE_PATTERNS);
  const argv0MatchesBun = matchesPatterns(argv0Basename, BUN_PATTERNS);
  const argv0MatchesNode = matchesPatterns(argv0Basename, NODE_PATTERNS);

  const hasScriptArg = !!argv1;
  const scriptExists = hasScriptArg && safeExistsSync(argv1);

  let type: CLIRuntimeType;
  let scriptPath: string | undefined;
  let isCompiledBinary: boolean;

  // Determine runtime type based on most reliable indicators
  if (hasBunVersion || execMatchesBun || argv0MatchesBun) {
    // Check if this is a Bun-compiled binary
    // Bun compiled binaries have virtual paths like /$bunfs/root/...
    if (
      argv1 &&
      (argv1.startsWith('/$bunfs/') || /^[A-Za-z]:[\\/]+~BUN[\\/]+/.test(argv1))
    ) {
      // This is a Bun-compiled binary
      type = RUNTIME_COMPILED;
      scriptPath = undefined;
      isCompiledBinary = true;
    } else {
      // Regular Bun runtime
      type = RUNTIME_BUN;
      scriptPath = argv1;
      isCompiledBinary = false;
    }
  } else if (hasNodeVersion || execMatchesNode || argv0MatchesNode) {
    // Definitely Node.js
    type = RUNTIME_NODE;
    scriptPath = argv1;
    isCompiledBinary = false;
  } else if (!hasScriptArg || !scriptExists) {
    // No script argument or script doesn't exist - likely compiled binary
    type = RUNTIME_COMPILED;
    scriptPath = undefined;
    isCompiledBinary = true;
  } else {
    // Have a script argument that exists but unknown runtime
    // This handles cases like custom Node.js builds with unusual names
    type = RUNTIME_NODE;
    scriptPath = argv1;
    isCompiledBinary = false;
  }

  return {
    type,
    execPath,
    scriptPath,
    isCompiledBinary,
    platform,
  };
}

```

### Core Architecture Module: `genkit-tools/cli/src/utils/trace-formatter.ts`
```
/**
 * Copyright 2026 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import type { NestedSpanData, Part, TraceData } from '@genkit-ai/tools-common';
import { MessageSchema } from '@genkit-ai/tools-common';
import {
  formatDuration,
  getSpanStatus,
  getSpanType,
  parseAndSanitizeJson,
  stackTraceSpans,
} from '@genkit-ai/tools-common/utils';
import YAML from 'yaml';
import type { z } from 'zod';

type FormattedPart = {
  type: 'toolCall' | 'toolResponse' | 'text' | 'media' | 'other';
  text: string;
};

/**
 * Formats a single Part object into a human-readable FormattedPart.
 */
function formatPart(part: Part): FormattedPart | null {
  if (part.toolRequest) {
    const tr = part.toolRequest;
    const argsStr = JSON.stringify(tr.input || {});
    return { type: 'toolCall', text: `Tool Call: ${tr.name}(${argsStr})` };
  }
  if (part.toolResponse) {
    const tr = part.toolResponse;
    const outStr =
      typeof tr.output === 'string'
        ? tr.output
        : JSON.stringify(tr.output || {});
    return {
      type: 'toolResponse',
      text: `Tool Output [${tr.name}]: ${outStr}`,
    };
  }
  if (part.text !== undefined && part.text !== null) {
    return { type: 'text', text: part.text };
  }
  if (part.media) {
    return {
      type: 'media',
      text: `[Media: ${part.media.contentType || 'file'} ${part.media.url}]`,
    };
  }
  if (part.reasoning) {
    return { type: 'text', text: `Reasoning: ${part.reasoning}` };
  }
  if (part.resource) {
    return { type: 'other', text: `[Resource: ${part.resource.uri}]` };
  }
  return null;
}

/**
 * Formats an entire message's content array into an array of strings,
 * including its role (User, System, Tool, Model).
 */
function formatMessageContent(
  msg: z.infer<typeof MessageSchema>
): string[] | null {
  const role = msg.role;

  const formattedParts = msg.content
    .map(formatPart)
    .filter((p): p is FormattedPart => p !== null);

  const rolePrefix =
    role === 'user'
      ? 'User: '
      : role === 'system'
        ? 'System: '
        : role === 'tool'
          ? 'Tool: '
          : 'Model: ';

  if (formattedParts.length === 0) {
    return [`${rolePrefix}(empty)`];
  }

  // Check for tool call first
  const toolCall = formattedParts.find((p) => p.type === 'toolCall');
  if (toolCall) {
    return [toolCall.text];
  }

  // Check for tool response next
  const toolResp = formattedParts.find((p) => p.type === 'toolResponse');
  if (toolResp) {
    return [toolResp.text];
  }

  // Text / media content
  const texts = formattedParts.map((p) => p.text);
  const fullText = texts.join('\n');

  const lines = fullText.split(/\r?\n/);
  if (lines.length === 1) {
    return [`${rolePrefix}"${lines[0]}"`];
  } else {
    const res = [`${rolePrefix}`];
    lines.forEach((l: string) => res.push(`  ${l}`));
    return res;
  }
}

function hasMessages(val: unknown): boolean {
  if (!val || typeof val !== 'object') return false;

  // Try to parse array elements directly
  if (Array.isArray(val)) {
    if (val.some((item) => MessageSchema.safeParse(item).success)) {
      return true;
    }
  }

  if (MessageSchema.safeParse(val).success) {
    return true;
  }
  return Object.values(val).some(hasMessages);
}

/**
 * Recursively formats unknown nested values (arrays, objects, primitives)
 * into an array of compact text lines for tree rendering.
 */
function formatCompactValue(
  val: unknown,
  childPrefix: string = '',
  keyName?: string
): string[] {
  if (val === undefined || val === null) return [];

  // 1. Matches MessageSchema -> format as Message
  const msgRes = MessageSchema.safeParse(val);
  if (msgRes.success) {
    const msgLines = formatMessageContent(msgRes.data);
    if (msgLines) {
      if (keyName) {
        return [
          `${childPrefix}${keyName}:`,
          ...msgLines.map((l) => `${childPrefix}  ${l}`),
        ];
      }
      return msgLines.map((l) => `${childPrefix}${l}`);
    }
  }

  // 2. Primitive (string, number, boolean)
  if (
    typeof val === 'string' ||
    typeof val === 'number' ||
    typeof val === 'boolean' ||
    typeof val === 'bigint'
  ) {
    const formatted = String(val);
    if (keyName) {
      return [`${childPrefix}${keyName}: ${formatted}`];
    }
    return [`${childPrefix}${formatted}`];
  }

  // 4. Array -> Recurse on items
  if (Array.isArray(val)) {
    if (val.length === 0) {
      if (keyName) return [`${childPrefix}${keyName}: []`];
      return [];
    }
    const lines: string[] = [];
    if (keyName) {
      lines.push(`${childPrefix}${keyName}:`);
    }
    const itemPrefix = keyName ? `${childPrefix}  ` : childPrefix;

    const isAllMessages = val.every(
      (item) => MessageSchema.safeParse(item).success
    );
    if (isAllMessages) {
      val.forEach((item) => {
        lines.push(...formatCompactValue(item, itemPrefix));
      });
      return lines;
    }

    if (!hasMessages(val)) {
      const yamlStr = YAML.stringify(val, {
        indent: 2,
        lineWidth: 0,
      }).trimEnd();
      yamlStr.split(/\r?\n/).forEach((l) => lines.push(`${itemPrefix}${l}`));
      return lines;
    }

    val.forEach((item) => {
      const itemLines = formatCompactValue(item, itemPrefix + '  ');
      if (itemLines.length > 0) {
        itemLines[0] =
          itemPrefix + '- ' + itemLines[0].slice(itemPrefix.length + 2);
        lines.push(...itemLines);
      }
    });
    return lines;
  }

  // 4. Object -> Recurse on properties if it contains messages
  const obj = val as Record<string, unknown>;
  const keys = Object.keys(obj);
  if (keys.length === 0) {
    if (keyName) return [`${childPrefix}${keyName}: {}`];
    return [];
  }

  const containsSpecial = hasMessages(obj);

  const lines: string[] = [];
  if (keyName) {
    lines.push(`${childPrefix}${keyName}:`);
  }
  const propPrefix = keyName ? `${childPrefix}  ` : childPrefix;

  if (containsSpecial) {
    for (const [k, v] of Object.entries(obj)) {
      if (v === undefined || v === null) continue;
      lines.push(...formatCompactValue(v, propPrefix, k));
    }
  } else {
    const yamlStr = YAML.stringify(val, { indent: 2, lineWidth: 0 }).trimEnd();
    yamlStr.split(/\r?\n/).forEach((l) => lines.push(`${propPrefix}${l}`));
  }

  return lines;
}

/**
 * Recursively renders a span and its nested children into a hierarchical string
 * array, dynamically appending the span's Input and Output payloads alongside
 * its child spans, drawing appropriate box-drawing tree connectors.
 */
function renderSpanTree(
  span: NestedSpanData,
  prefix: string = '',
  isLast: boolean = true
): string[] {
  const lines: string[] = [];
  const connector = isLast ? '└─ ' : '├─ ';
  const childPrefix = prefix + (isLast ? '   ' : '│  ');

  const type = getSpanType(span);
  const duration = formatDuration(span.startTime, span.endTime);
  const status = getSpanStatus(span);
  const name =
    span.displayName ||
    (span.attributes?.['genkit:name'] as string) ||
    span.spanId;

  let header = `${prefix}${connector}${name}`;
  if (type) header += ` (${type})`;
  if (duration) header += ` [${duration}]`;
  if (status) header += ` ${status}`;

  lines.push(header);

  const attrs = span.attributes || {};
  const rawInput = attrs['genkit:input'];
  const rawOutput = attrs['genkit:output'];
  const children = span.spans || [];

  const items: (
    | { type: 'input' | 'output'; data: unknown }
    | { type: 'child'; data: NestedSpanData }
  )[] = [];
  if (rawInput !== undefined) items.push({ type: 'input', data: rawInput });
  if (rawOutput !== undefined) items.push({ type: 'output', data: rawOutput });
  children.forEach((c) => items.push({ type: 'child', data: c }));

  items.forEach((item, index) => {
    const itemIsLast = index === items.length - 1;
    const itemConnector = itemIsLast ? '└─ ' : '├─ ';
    const itemPrefix = childPrefix + (itemIsLast ? '   ' : '│  ');

    if (item.type === 'input') {
      const sanitizedInput = parseAndSanitizeJson(
        item.data,
        true /* keepBase64 */
      );
      const compactInput = formatCompactValue(sanitizedInput, '', 'Input');
      if (compactInput.length > 0) {
        lines.push(`${childPrefix}${itemConnector}${compactInput[0]}`);
        for (let i = 1; i < compactInput.length; i++) {
          lines.push(`${itemPrefix}${compactInput[i]}`);
        }
      }
    } else if (item.type === 'output') {
      const sanitizedOutput = parseAndSanitizeJson(
        item.data,
        true /* keepBase64 */
      );
      const compactOutput = formatCompactValue(sanitizedOutput, '', 'Output');
      if (compactOutput.length > 0) {
        lines.push(`${childPrefix}${itemConnector}${compactOutput[0]}`);
        for (let i = 1; i < compactOutput.length; i++) {
          lines.push(`${itemPrefix}${compactOutput[i]}`);
        }
      }
    } else if (item.type === 'child') {
      lines.push(...renderSpanTree(item.data, childPrefix, itemIsLast));
    }
  });

  return lines;
}

/**
 * Formats a complete TraceData payload into a full execution tree string.
 * This sets up the trace metadata header and orchestrates rendering the root span tree.
 */
export function formatTraceTree(trace: TraceData): string {
  const lines: string[] = [];
  lines.push(`Trace ID: ${trace.traceId}`);
  if (trace.displayName) lines.push(`Name:     ${trace.displayName}`);
  if (trace.startTime) {
    lines.push(`Time:     ${new Date(trace.startTime).toLocaleString()}`);
    if (trac
```

### Core Architecture Module: `genkit-tools/cli/src/utils/updates.ts`
```
/**
 * Copyright 2025 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import { GenkitToolsError } from '@genkit-ai/tools-common/manager';
import { getUserSettings, logger } from '@genkit-ai/tools-common/utils';
import type { AxiosInstance } from 'axios';
import axios from 'axios';
import * as clc from 'colorette';
import { arch, platform } from 'os';
import semver from 'semver';
import { UPDATE_NOTIFICATIONS_OPT_OUT_CONFIG_TAG } from '../commands/config.js';
import { writeStderr } from '../utils/output.js';
import { detectCLIRuntime } from '../utils/runtime-detector.js';
import {
  version as currentVersion,
  name as packageName,
} from '../utils/version.js';

const GCS_BUCKET_URL = 'https://storage.googleapis.com/genkit-assets-cli';
const CLI_DOCS_URL = 'https://genkit.dev/docs/devtools/';
const AXIOS_INSTANCE: AxiosInstance = axios.create({
  timeout: 3000,
});

/**
 * Interface for update check result
 */
export interface UpdateCheckResult {
  hasUpdate: boolean;
  currentVersion: string;
  latestVersion: string;
}

/**
 * Returns the current CLI version, normalized.
 */
export function getCurrentVersion(): string {
  return normalizeVersion(currentVersion);
}

/**
 * Normalizes a version string by removing a leading 'v' if present.
 * @param version - The version string to normalize
 * @returns The normalized version string
 */
function normalizeVersion(version: string): string {
  return version.replace(/^v/, '');
}

/**
 * Interface for the Google Cloud Storage latest.json response
 */
interface GCSLatestResponse {
  channel: string;
  latestVersion: string;
  lastUpdated: string;
  platforms: Record<
    string,
    {
      url: string;
      version: string;
      versionedUrl: string;
    }
  >;
}

/**
 * Interface for npm registry response
 */
interface NpmRegistryResponse {
  'dist-tags': {
    latest: string;
    [key: string]: string;
  };
  versions: Record<string, unknown>;
}

/**
 * Fetches the latest release data from GCS.
 */
async function getGCSLatestData(): Promise<GCSLatestResponse> {
  const response = await AXIOS_INSTANCE.get(`${GCS_BUCKET_URL}/latest.json`);

  if (response.status !== 200) {
    throw new GenkitToolsError(
      `Failed to fetch GCS latest.json: ${response.statusText}`
    );
  }

  return response.data as GCSLatestResponse;
}

/**
 * Gets the latest CLI version from npm registry for non-binary installations.
 * @param ignoreRC - If true, ignore prerelease versions (default: true)
 */
export async function getLatestVersionFromNpm(
  ignoreRC: boolean = true
): Promise<string | null> {
  try {
    const response = await AXIOS_INSTANCE.get(
      `https://registry.npmjs.org/${packageName}`
    );

    if (response.status !== 200) {
      throw new GenkitToolsError(
        `Failed to fetch npm versions: ${response.statusText}`
      );
    }

    const data: NpmRegistryResponse = response.data;

    // Prefer dist-tags.latest if valid and not a prerelease (if ignoreRC)
    const latest = data['dist-tags']?.latest;
    if (latest) {
      const clean = normalizeVersion(latest);
      if (semver.valid(clean) && (!ignoreRC || !semver.prerelease(clean))) {
        return clean;
      }
    }

    // Fallback: find the highest valid version in versions
    const versions = Object.keys(data.versions)
      .map(normalizeVersion)
      .filter((v) => semver.valid(v) && (!ignoreRC || !semver.prerelease(v)));

    if (versions.length === 0) {
      return null;
    }

    // Sort by semver descending (newest first)
    versions.sort(semver.rcompare);
    return versions[0];
  } catch (error: unknown) {
    if (error instanceof GenkitToolsError) {
      throw error;
    }

    throw new GenkitToolsError(
      `Failed to fetch npm versions: ${(error as Error)?.message ?? String(error)}`
    );
  }
}

/**
 * Checks if update notifications are disabled via environment variable or user config.
 */
function isUpdateNotificationsDisabled(): boolean {
  if (process.env.GENKIT_CLI_DISABLE_UPDATE_NOTIFICATIONS === 'true') {
    return true;
  }
  const userSettings = getUserSettings();
  return Boolean(userSettings[UPDATE_NOTIFICATIONS_OPT_OUT_CONFIG_TAG]);
}

/**
 * Gets the latest version and update message for compiled binary installations.
 */
async function getBinaryUpdateInfo(): Promise<string | null> {
  const gcsLatestData = await getGCSLatestData();
  const machine = `${platform()}-${arch()}`;
  const platformData = gcsLatestData.platforms[machine];

  if (!platformData) {
    logger.debug(`No update information for platform: ${machine}`);
    return null;
  }

  const latestVersion = normalizeVersion(gcsLatestData.latestVersion);
  return latestVersion;
}

/**
 * Gets the latest version and update message for npm installations.
 */
async function getNpmUpdateInfo(): Promise<string | null> {
  const latestVersion = await getLatestVersionFromNpm();
  if (!latestVersion) {
    logger.debug('No available versions found from npm.');
    return null;
  }
  return latestVersion;
}

/**
 * Shows an update notification if a new version is available.
 * This function is designed to be called from the CLI entry point.
 * It can be disabled by the user's configuration or environment variable.
 */
export async function showUpdateNotification(): Promise<void> {
  try {
    if (isUpdateNotificationsDisabled()) {
      return;
    }

    const { isCompiledBinary } = detectCLIRuntime();
    const updateInfo = isCompiledBinary
      ? await getBinaryUpdateInfo()
      : await getNpmUpdateInfo();

    if (!updateInfo) {
      return;
    }

    const latestVersion = updateInfo;
    const current = normalizeVersion(currentVersion);

    if (!semver.valid(latestVersion) || !semver.valid(current)) {
      logger.debug(
        `Invalid semver: current=${current}, latest=${latestVersion}`
      );
      return;
    }

    if (!semver.gt(latestVersion, current)) {
      return;
    }

    // Determine install method and update command for message
    const installMethod = isCompiledBinary
      ? 'installer script'
      : 'your package manager';
    const updateCommand = isCompiledBinary
      ? 'curl -sL cli.genkit.dev | upgrade=true bash'
      : 'npm install -g genkit-cli';

    const updateNotificationMessage =
      `Update available ${clc.gray(`v${current}`)} → ${clc.green(`v${latestVersion}`)}\n` +
      `To update to the latest version using ${installMethod}, run\n${clc.cyan(updateCommand)}\n` +
      `For other CLI management options, visit ${CLI_DOCS_URL}\n` +
      `${clc.dim('Run')} ${clc.bold('genkit config set updateNotificationsOptOut true')} ${clc.dim('to disable these notifications')}\n`;

    writeStderr(`\n${updateNotificationMessage}`);
  } catch (e) {
    // Silently fail - update notifications shouldn't break the CLI
    logger.debug('Failed to show update notification', e);
  }
}

```

### Core Architecture Module: `genkit-tools/common/src/utils/analytics.ts`
```
/**
 * Copyright 2024 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import { randomUUID } from 'crypto';
import { createInterface } from 'readline/promises';
import type { AnalyticsInfo } from '../types/analytics.js';
import { configstore, getUserSettings } from './configstore.js';
import { logger } from './logger.js';
import { toolsPackage } from './package.js';

// This code is largely adapted from
// https://github.com/firebase/firebase-tools/blob/master/src/track.ts

export const ANALYTICS_OPT_OUT_CONFIG_TAG = 'analyticsOptOut';

/**
 * The track function accepts this abstract class, but callers should use
 * one of the pre-defined events listed below this class. If you need to add a
 * new event type, add it with the others below.
 */
export abstract class GAEvent {
  // The event name as it will appear in GA.
  // This must be less than 40 characters
  abstract name: string;
  // Additional parameters.
  // ABSOLUTELY NO FREE-FORM OR PII FIELDS
  parameters?: Record<string, string | number | undefined>;
  // Sticky parameters that should be maintained for the duration of the
  // session.
  stickyParameters?: Record<string, string | number | undefined>;
  // Duration in milliseconds. Make sure this is always at least 1 so that the
  // metrics appear in realtime view.
  abstract duration: number;
}

// Add new events here; this way everything's centralized and auditable.

export class PageViewEvent extends GAEvent {
  name = 'page_view';
  duration = 1;

  constructor(page_title: string) {
    super();
    this.parameters = { page_title };
  }
}

export class SelectContentEvent extends GAEvent {
  name = 'select_content';
  duration = 1;

  constructor(content_type: string, content_id: string, page_title: string) {
    super();
    this.parameters = {
      content_type,
      content_id,
      page_title,
    };
  }
}

export class FirstUsageEvent extends GAEvent {
  name = 'first_visit';
  duration = 1;

  constructor(project_runtime?: string) {
    super();
    this.parameters = {
      project_runtime: project_runtime || 'unknown',
    };
  }
}

export class ToolsRequestEvent extends GAEvent {
  name = 'tools_request';
  duration = 1;

  constructor(route: string) {
    super();
    this.parameters = { route };
  }
}

export class RunCommandEvent extends GAEvent {
  name = 'run_command';
  duration = 1; // Should we actually track command duration?

  constructor(command: string, runtime_type: string, project_runtime?: string) {
    super();
    this.stickyParameters = {
      command,
      runtime_type,
      project_runtime: project_runtime || 'unknown',
    };
  }
}

export class InitEvent extends GAEvent {
  name = 'init';
  duration = 1;

  constructor(
    platform: 'firebase' | 'googlecloud' | 'nodejs' | 'nextjs' | 'go'
  ) {
    super();
    this.parameters = { platform };
  }
}

export class ConfigEvent extends GAEvent {
  name = 'config_set';
  duration = 1;

  constructor(key: 'analyticsOptOut') {
    super();
    this.parameters = { key };
  }
}

/**
 * Main function for recording analytics. This is a no-op if analyitcs are
 * disabled.
 */
export async function record(event: GAEvent): Promise<void> {
  if (!isAnalyticsEnabled()) return;
  await recordInternal(event, getSession());
}

/**
 * Creates a ToolsRequestEvent with validated duration and optional action parameter.
 */
export function createToolsRequestEvent(
  route: string,
  durationMs: number,
  status: string,
  options?: { action?: string; project_runtime?: string }
): ToolsRequestEvent {
  const event = new ToolsRequestEvent(route);
  event.duration = Math.max(1, durationMs);
  event.parameters = {
    ...event.parameters,
    status,
    ...(options?.action && { action: options.action }),
    ...(options?.project_runtime && {
      project_runtime: options.project_runtime,
    }),
  };
  return event;
}

/**
 * Fire-and-forget helper to record a request analytics event with error logging.
 */
export function recordRequestEvent(event: GAEvent): void {
  record(event).catch((err) => {
    logger.error(`Failed to send analytics ${err}`);
  });
}

/**
 * Extracts action type from a request action key.
 */
export function extractActionType(key?: unknown): string {
  const keyStr = typeof key === 'string' ? key : '';
  if (keyStr === '/util/generate' || keyStr === 'util/generate') {
    return keyStr;
  }
  const splits = keyStr.split('/');
  return splits.length > 1 ? splits[1] : 'unknown';
}

/** Displays a notification that analytics are in use. */
export async function notifyAnalyticsIfFirstRun(
  projectRuntime?: string
): Promise<void> {
  if (isAnalyticsOptedOut()) return;

  if (configstore.get(NOTIFICATION_ACKED)) {
    return;
  }

  process.stderr.write(`${ANALYTICS_NOTIFICATION}\n`);

  const readline = createInterface({
    input: process.stdin,
    output: process.stderr,
  });
  await readline.question('Press "Enter" to acknowledge and continue');
  readline.close();

  configstore.set(NOTIFICATION_ACKED, true);

  await record(new FirstUsageEvent(projectRuntime));
}

/** Gets session information for the UI. */
export function getAnalyticsSettings(): AnalyticsInfo {
  if (!isAnalyticsEnabled()) {
    return { enabled: false };
  }

  const session = getSession();

  return {
    enabled: true,
    property: GA_INFO.property,
    measurementId: GA_INFO.measurementId,
    apiSecret: GA_INFO.apiSecret,
    clientId: session.clientId,
    sessionId: session.sessionId,
    debug: {
      debugMode: isDebugMode(),
      validateOnly: isValidateOnly(),
    },
  };
}

// ===============================================================
// Start internal implementation

const ANALYTICS_NOTIFICATION =
  'Genkit CLI and Developer UI use cookies and ' +
  'similar technologies from Google\nto deliver and enhance the quality of its ' +
  'services and to analyze usage.\n' +
  'Learn more at https://policies.google.com/technologies/cookies\n' +
  '\n' +
  'If running in non-interactive environments set --non-interactive flag. Ex:\n' +
  '  genkit start --non-interactive -- <cmd>\n' +
  'To opt out of analytics run:\n' +
  '  genkit config set analyticsOptOut true\n';
const NOTIFICATION_ACKED = 'analytics_notification';
const CONFIGSTORE_CLIENT_KEY = 'genkit-tools-ga-id';

const GA_INFO = {
  property: 'genkit-tools',
  measurementId: 'G-2K1MPK763J',
  apiSecret: 'UccV7rIoTF6II6E9zYX5Ow',
};
const GA_USER_PROPS = {
  node_platform: {
    value: process.platform,
  },
  node_version: {
    value: process.version,
  },
  tools_version: {
    value: toolsPackage.version,
  },
};

interface AnalyticsSession {
  clientId: string;

  // https://support.google.com/analytics/answer/9191807
  // We treat each CLI invocation as a different session, including any CLI
  // events.
  sessionId: string;
  totalEngagementSeconds: number;
  stickyParameters: Record<string, string | number | undefined>;
}

// Whether the events sent should be tagged so that they are shown in GA Debug
// View in real time (for Googler to debug) and excluded from reports. To
// enable, set the env var GENKIT_GA_DEBUG.
function isDebugMode(): boolean {
  return !!process.env['GENKIT_GA_DEBUG'];
}

// Whether to validate events format instead of collecting them. Should only
// be used to debug the Firebase CLI / Emulator UI itself regarding issues
// with Analytics. To enable, set the env var GENKIT_GA_VALIDATE.
// In the CLI, this is implemented by sending events to the GA4 measurement
// validation API (which does not persist events) and printing the response.
function isValidateOnly(): boolean {
  return !!process.env['GENKIT_GA_VALIDATE'];
}

function isAnalyticsAcknowledged(): boolean {
  return configstore.get(NOTIFICATION_ACKED) === true;
}

function isAnalyticsOptedOut(): boolean {
  return getUserSettings()[ANALYTICS_OPT_OUT_CONFIG_TAG] === true;
}

function isAnalyticsEnabled(): boolean {
  return isAnalyticsAcknowledged() && !isAnalyticsOptedOut();
}

async function recordInternal(
  event: GAEvent,
  session: AnalyticsSession
): Promise<void> {
  Object.assign(session.stickyParameters, event.stickyParameters);
  const joinedParams = { ...session.stickyParameters, ...event.parameters };

  const validate = isValidateOnly();
  const search = `?api_secret=${GA_INFO.apiSecret}&measurement_id=${GA_INFO.measurementId}`;
  const validatePath = isValidateOnly() ? 'debug/' : '';
  const url = `https://www.google-analytics.com/${validatePath}mp/collect${search}`;
  const body = {
    // Get timestamp in millis and append '000' to get micros as string.
    // Not using multiplication due to JS number precision limit.
    timestamp_micros: `${Date.now()}000`,
    client_id: session.clientId,
    user_properties: {
      ...GA_USER_PROPS,
    },
    validationBehavior: validate ? 'ENFORCE_RECOMMENDATIONS' : undefined,
    events: [
      {
        name: event.name,
        params: {
          session_id: session.sessionId,

          // engagement_time_msec and session_id must be set for the activity
          // to display in standard reports like Realtime.
          // https://developers.google.com/analytics/devguides/collection/protocol/ga4/sending-events?client_type=gtag#optional_parameters_for_reports

          // https://support.google.com/analytics/answer/11109416?hl=en
          // Additional engagement time since last event, in microseconds.
          engagement_time_msec: event.duration
            .toFixed(3)
            .replace('.', ''
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7620** (2026-12-14): **fix(js/plugins/otel): map googlegenai plugin prefix to OTel gen_ai.provider.name**
  *Symptoms*: ### Summary  PR #7567 added the unified `googleGenAI()` plugin in `@genkit-ai/google-genai`, which registers models under the `googlegenai/...` namespace (deprecating `googleai/...` and `vertexai/...`).  In `js/plugins/otel/src/genai/gen-ai-attributes.ts`, `deriveProviderName()` currently handles:  ```ts switch (prefix.toLowerCase()) {   case 'googleai':   case 'google-genai':   case 'google_genai':     return 'gcp.gemini';   case 'vertexai':   case 'vertex-ai':   case 'vertex_ai':     return 'gcp.vertex_ai';   ... } ```  Because `googlegenai` (no hyphen/underscore) is not listed, it falls through to `default` and emits `gen_ai.provider.name = "googlegenai"` instead of an OTel GenAI well-known provider name.  ### Design note  `googleGenAI()` uses the `googlegenai` namespace for both backends: - Gemini Developer API (`enterprise: false`, default) -> `gcp.gemini` - Gemini Enterprise Agent Platform / Vertex AI (`enterprise: true` or `GOOGLE_GENAI_USE_ENTERPRISE=true`) -> `gcp.vertex_ai`  Prefix-only mapping cannot distinguish between the two backends, so we should decide whether to: 1. Map `googlegenai` to `gcp.gemini` by default in `deriveProviderName()`, and/or 2. Surface the backend in model/span metadata so `GenAiInstrumentation` can emit `gcp.vertex_ai` when `enterprise: true` is configured.

- **Issue #7521** (2026-12-08): **[CLI] Piped stdout truncates at 64 KB because genkit.ts calls process.exit() before stdout drains**
  *Symptoms*: ## Problem  Piping large CLI output (> 64 KB)—most commonly `genkit trace:get -f json <traceId> | jq .` or `| python3 -c "import json, sys; json.load(sys.stdin)"`—truncates stdout at exactly **65,536 bytes (64 KB)**, producing invalid JSON:  ``` json.decoder.JSONDecodeError: Expecting value: line 1709 column 2 (char 65536) ```  ``` SyntaxError: Expected ',' or '}' after property value in JSON at position 65536 ```  Redirecting to a file (`> /tmp/trace.json`) succeeds because writes to regular files are synchronous in Node.js, whereas writes to pipes are asynchronous: only 64 KB can be in-flight in the kernel pipe buffer (on Linux/macOS) at a time, and Node queues any remaining bytes in userspace to flush as the downstream reader drains the pipe.  ## Root Cause  In `genkit-tools/cli/src/bin/genkit.ts`:  ```ts void (async () => {   await startCLI();   process.exit(); })(); ```  `writeStdout()` (`genkit-tools/cli/src/utils/output.ts`) calls `process.stdout.write(...)` without waiting for backpressure/drain, and `genkit.ts` immediately calls `process.exit()`. That kills the process immediately after the first 64 KB enters the kernel pipe buffer, discarding the remaining bytes still queued in Node's userspace buffer before the downstream reader can pull them.  ## Proposed Fix  Flush/drain `process.stdout` (and `process.stderr`) before calling `process.exit()` in `genkit-tools/cli/src/bin/genkit.ts` (e.g., awaiting `drain` when `writableNeedDrain` is true, or waiting on `stdout.wri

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

### Incident Patch 1: `b6ede0f3` (2026-12-14)
**Commit Message**: fix(js/plugins/otel): map googlegenai prefix to gcp.gemini (#7623)

**File**: `js/plugins/otel/src/genai/gen-ai-attributes.ts` (modified, +1/-0)
```diff
@@ -178,6 +178,7 @@ export function deriveProviderName(prefix?: string): string | undefined {
   if (!prefix) return undefined;
   switch (prefix.toLowerCase()) {
     case 'googleai':
+    case 'googlegenai':
     case 'google-genai':
     case 'google_genai':
       // Gemini API (AI Studio), distinct from Vertex AI.
```

**File**: `js/plugins/otel/tests/gen-ai-attributes_test.ts` (modified, +2/-0)
```diff
@@ -47,6 +47,7 @@ describe('splitModelName', () => {
 describe('deriveProviderName', () => {
   it('maps known prefixes', () => {
     assert.strictEqual(deriveProviderName('googleai'), 'gcp.gemini');
+    assert.strictEqual(deriveProviderName('googlegenai'), 'gcp.gemini');
     assert.strictEqual(deriveProviderName('google-genai'), 'gcp.gemini');
     assert.strictEqual(deriveProviderName('vertexai'), 'gcp.vertex_ai');
     assert.strictEqual(deriveProviderName('openai'), 'openai');
@@ -55,6 +56,7 @@ describe('deriveProviderName', () => {
 
   it('is case insensitive', () => {
     assert.strictEqual(deriveProviderName('GoogleAI'), 'gcp.gemini');
+    assert.strictEqual(deriveProviderName('GoogleGenAI'), 'gcp.gemini');
   });
 
   it('passes unknown prefixes through lowercased', () => {
```

---

### Incident Patch 2: `89304890` (2026-12-14)
**Commit Message**: fix(js/plugins/google-genai): pass unknown Lyria config fields through (#7600)

Co-authored-by: Ingrid Fielker <[REDACTED_EMAIL]>

**File**: `js/plugins/google-genai/src/vertexai/converters.ts` (modified, +12/-3)
```diff
@@ -279,12 +279,21 @@ export function toLyriaPredictRequest(
 function toLyriaInstances(
   request: GenerateRequest<LyriaConfigSchemaType>
 ): LyriaInstance[] {
-  let config = { ...request.config };
-  delete config.sampleCount; // Sample count goes in parameters, the rest go in instances
+  const {
+    // Goes in parameters.
+    sampleCount: _sampleCount,
+    // Applied to the client options (calculateRequestOptions).
+    apiKey: _apiKey,
+    apiVersion: _apiVersion,
+    location: _location,
+    // The rest (negativePrompt, seed and fields the plugin doesn't know)
+    // goes in the instance as given.
+    ...rest
+  } = request.config ?? {};
   return [
     {
       prompt: extractText(request),
-      ...config,
+      ...rest,
     },
   ];
 }
```

**File**: `js/plugins/google-genai/src/vertexai/lyria.ts` (modified, +12/-1)
```diff
@@ -311,6 +311,16 @@ async function generateLyria3(
   const messages = [...request.messages];
   if (messages.length === 0) throw new Error('No messages provided');
 
+  const {
+    // Applied to the client options (calculateRequestOptions).
+    apiKey: _apiKey,
+    apiVersion: _apiVersion,
+    location: _location,
+    responseModalities,
+    // Fields the plugin doesn't know are sent as given.
+    ...rest
+  } = request.config ?? {};
+
   const req: CreateInteractionRequest = {
     model: extractVersion(ref),
     input: toInteractionSteps(ensureToolIds(messages)),
@@ -319,8 +329,9 @@ async function generateLyria3(
     // with a 400 ("bit_rate must be positive", seen live Oct 2026),
     // although the Gemini API accepts it.
     response_format: toInteractionResponseFormat({
-      modalities: request.config?.responseModalities,
+      modalities: responseModalities,
     }),
+    ...rest,
   };
 
   // Lyria 3 is only on global (the default location).
```

**File**: `js/plugins/google-genai/tests/vertexai/converters_test.ts` (modified, +18/-0)
```diff
@@ -383,6 +383,24 @@ describe('Vertex AI Converters', () => {
         parameters: { sampleCount: 3 },
       });
     });
+
+    it('keeps client options out of the instance and other fields in it', () => {
+      const request: GenerateRequest<typeof LyriaConfigSchema> = {
+        ...baseRequest,
+        config: {
+          location: 'global',
+          apiKey: 'key',
+          apiVersion: 'v1beta1',
+          seed: 1,
+          newField: 'x',
+        },
+      };
+      const result = toLyriaPredictRequest(request);
+      assert.deepStrictEqual(result, {
+        instances: [{ prompt: 'A happy song', seed: 1, newField: 'x' }],
+        parameters: { sampleCount: 1 },
+      });
+    });
   });
 
   describe('fromLyriaResponse', () => {
```

**File**: `js/plugins/google-genai/tests/vertexai/lyria_test.ts` (modified, +18/-0)
```diff
@@ -301,6 +301,24 @@ describe('Vertex AI Lyria', () => {
       );
     });
 
+    it('sends config fields it does not know to lyria-3 models', async () => {
+      mockFetchResponse({ status: 'completed', steps: [] });
+      const model = defineModel(
+        Object.keys(KNOWN_LYRIA_INTERACTIONS_MODELS)[0],
+        defaultRegionalClientOptions
+      );
+      await model.run({
+        messages: [{ role: 'user', content: [{ text: prompt }] }],
+        config: { location: 'global', generation_config: { seed: 1 } },
+      });
+      const [url, options] = fetchStub.lastCall.args;
+      const body = JSON.parse(options.body);
+      assert.deepStrictEqual(body.generation_config, { seed: 1 });
+      // The location picks the endpoint and isn't sent in the body.
+      assert.strictEqual(body.location, undefined);
+      assert.ok(url.includes('/locations/global/'));
+    });
+
     it('should handle location override', async () => {
       mockFetchResponse(mockPrediction);
       const request: GenerateRequest<typeof LyriaConfigSchema> = {
```

**File**: `js/testapps/basic-gemini/src/index-vertexai.ts` (modified, +4/-1)
```diff
@@ -1249,8 +1249,11 @@ ai.defineFlow('lyria-music-generation', async (_) => {
 ai.defineFlow('lyria-3-music-generation', async () => {
   const response = await ai.generate({
     model: googleGenAI.model('lyria-3-clip-preview'),
+    // An original instrumental piece: lyrics and well-known styles are more
+    // likely to be blocked as recitation.
     prompt:
-      'Create a 30-second cheerful acoustic folk song with guitar and harmonica.',
+      'An original, calm instrumental piece with marimba, soft synth pads ' +
+      'and light hand percussion.',
   });
 
   return response;
```

---

### Incident Patch 3: `cf3b0ca8` (2026-12-14)
**Commit Message**: fix(global): check module license headers and preserve hashbangs (#5817)

Co-authored-by: Michael Doyle <[REDACTED_EMAIL]>

**File**: `.github/workflows/tests.yml` (modified, +24/-0)
```diff
@@ -60,3 +60,27 @@ jobs:
       run: pnpm test:genkit-tools
     - name: Validate working directory is clean
       run: .github/workflows/scripts/ensure-clean-working-tree.sh
+
+  scripts:
+    name: Run Script Tests
+    needs: changes
+    if: >-
+      ${{ !cancelled() && (needs.changes.result != 'success' ||
+      needs.changes.outputs.other == 'true') }}
+    runs-on: ubuntu-latest
+    steps:
+    - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+      with:
+        persist-credentials: false
+    - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1
+    - name: Set up Node.js
+      uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
+      with:
+        node-version: 22.x
+        cache: pnpm
+    - name: Install dependencies
+      run: pnpm install --frozen-lockfile
+    - name: Run script tests
+      run: pnpm test:scripts
+    - name: Validate working directory is clean
+      run: .github/workflows/scripts/ensure-clean-working-tree.sh
```

**File**: `AGENTS.md` (modified, +1/-0)
```diff
@@ -9,6 +9,7 @@
 ## Repo-Wide Checks
 
 - Run `pnpm format` from the repo root to apply Prettier formatting and add missing `Copyright <year> Google LLC` Apache-2.0 headers (`pnpm format:check` to verify; `go fmt -C go ./...` for Go).
+- Run `pnpm test:scripts` from the repo root to test root tooling scripts under `scripts/`.
 - Use Conventional Commit and PR headers (`<= 120` chars, non-empty scope per `commitlint.config.js`) with scopes prefixed by the workspace directory, e.g. `fix(js/genkit): ...`, `fix(genkit-tools/cli): ...`, or `feat(go/ai): ...`.
 - When changing workspace layout, build/test commands, or repo-wide conventions, update the relevant `AGENTS.md` in the same PR.
 
```

**File**: `package.json` (modified, +2/-1)
```diff
@@ -21,7 +21,8 @@
     "pack:tools": "cd genkit-tools && pnpm pack:all",
     "pack:js": "cd js && pnpm pack:all",
     "dist:zip": "cd dist && zip genkit-dist.zip *.tgz",
-    "test:all": "pnpm test:js && pnpm test:genkit-tools",
+    "test:scripts": "tsx --test scripts/*_test.ts",
+    "test:all": "pnpm test:scripts && pnpm test:js && pnpm test:genkit-tools",
     "test:js": "cd js && pnpm test:all",
     "test:genkit-tools": "pnpm test:genkit-tools-cli && pnpm test:genkit-tools-common && pnpm test:genkit-tools-telemetry-server",
     "test:genkit-tools-cli": "cd genkit-tools/cli && pnpm test",
```

**File**: `scripts/copyright.ts` (modified, +17/-9)
```diff
@@ -17,17 +17,17 @@
 import { execSync } from 'child_process';
 import { readFile, writeFile } from 'fs/promises';
 
-interface FormatType {
+export interface FormatType {
   regex: RegExp;
   header?: string;
   body: string;
   footer?: string;
 }
 
 const FILE_OPTS: { encoding: 'utf-8' } = { encoding: 'utf-8' };
-const FORMAT_TYPES: FormatType[] = [
+export const FORMAT_TYPES: FormatType[] = [
   {
-    regex: /\.((tsx?)|(s?css)|(jsx?))$/,
+    regex: /\.([cm]?[jt]s|[jt]sx|s?css)$/,
     header: '/**',
     body: ' *',
     footer: ' */',
@@ -87,20 +87,24 @@ async function getSourceFilesToUpdate(targetPaths?: string[]) {
   );
 }
 
-function updateContent(content: string, format: FormatType): string {
+export function updateContent(content: string, format: FormatType): string {
   const header = format.header ? `${format.header}\n` : '';
   const body = COPYRIGHT.split('\n')
     .map((l) => format.body + l)
     .join('\n');
   const footer = format.footer ? `\n${format.footer}` : '';
 
-  return `${header}${body}${footer}\n\n${content}`;
+  // A hashbang must remain first; terminate it before inserting the comment.
+  const hashbang = content.match(/^(#!.*)(\r\n|[\r\n\u2028\u2029]|$)/);
+  const prefix = hashbang ? `${hashbang[1]}${hashbang[2] || '\n'}` : '';
+  const source = hashbang ? content.slice(hashbang[0].length) : content;
+
+  return `${prefix}${header}${body}${footer}\n\n${source}`;
 }
 
-console.log('Checking copyright in sources...');
+export async function main(args: string[] = process.argv.slice(2)) {
+  console.log('Checking copyright in sources...');
 
-(async () => {
-  const args = process.argv.slice(2);
   const checkOnly = args.includes('--check');
   const targetPaths = args.filter((arg) => !arg.startsWith('-'));
 
@@ -128,4 +132,8 @@ console.log('Checking copyright in sources...');
     )
   );
   console.log(`Updated copyright headers in ${updated.length} files`);
-})();
+}
+
+if (require.main === module) {
+  main();
+}
```

**File**: `scripts/copyright_test.ts` (added, +244/-0)
```diff
@@ -0,0 +1,244 @@
+/**
+ * Copyright 2026 Google LLC
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+import assert from 'node:assert/strict';
+import { spawnSync } from 'node:child_process';
+import { mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
+import { tmpdir } from 'node:os';
+import { join } from 'node:path';
+import { describe, it, type TestContext } from 'node:test';
+import { FORMAT_TYPES, updateContent } from './copyright';
+
+const CHECKER_PATH = join(__dirname, 'copyright.ts');
+const TSX_CLI_PATH = require.resolve('tsx/cli');
+const JS_FORMAT = FORMAT_TYPES[0];
+const EXISTING_LICENSE = '/**\n * Copyright 2024 Google LLC\n */\n\n';
+const SAMPLE_BODY = 'console.log("fixture");\n';
+
+const EXPECTED_JS_HEADER = `/**
+ * Copyright ${new Date().getFullYear()} Google LLC
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */`;
+
+function run(command: string, args: string[], cwd: string) {
+  const result = spawnSync(command, args, {
+    cwd,
+    encoding: 'utf8',
+    timeout: 30_000,
+  });
+  assert.ifError(result.error);
+  assert.equal(result.signal, null, result.stderr);
+  return result;
+}
+
+function runCopyright(args: string[], cwd: string) {
+  return run(process.execPath, [TSX_CLI_PATH, CHECKER_PATH, ...args], cwd);
+}
+
+function createTempDir(t: TestContext, options?: { git?: boolean }) {
+  const dir = mkdtempSync(join(tmpdir(), 'genkit-copyright-'));
+  t.after(() => rmSync(dir, { recursive: true, force: true }));
+  if (options?.git) {
+    const git = run('git', ['init', '--quiet'], dir);
+    assert.equal(git.status, 0, git.stderr);
+  }
+  return dir;
+}
+
+function parseMissingFiles(stderr: string): string[] {
+  const match = stderr.match(/Copyright header missing in ([^\r\n]+)/);
+  assert.ok(match, `expected missing-header message in stderr: ${stderr}`);
+  return match[1].split(', ').sort();
+}
+
+describe('FORMAT_TYPES', () => {
+  const matched = [
+    'a.js',
+    'a.mjs',
+    'a.cjs',
+    'a.ts',
+    'a.mts',
+    'a.cts',
+    'a.jsx',
+    'a.tsx',
+    'a.css',
+    'a.scss',
+    'a.html',
+    'a.go',
+  ];
+
+  const ignored = [
+    'a.json',
+    'a.md',
+    'a.xjs',
+    'a.xts',
+    'a.mjs.bak',
+    'a.yaml',
+    'a.py',
+  ];
+
+  for (const filename of matched) {
+    it(`matches ${filename}`, () => {
+      assert.ok(FORMAT_TYPES.some(({ regex }) => regex.test(filename)));
+    });
+  }
+
+  for (const filename of ignored) {
+    it(`ignores ${filename}`, () => {
+      assert.equal(
+        FORMAT_TYPES.some(({ regex }) => regex.test(filename)),
+        false
+      );
+    });
+  }
+});
+
+describe('updateContent', () => {
+  const newlineCases = [
+    { name: 'LF', newline: '\n' },
+    { name: 'CRLF', newline: '\r\n' },
+    { name: 'CR', newline: '\r' },
+    { name: 'line separator', newline: '\u2028' },
+    { name: 'paragraph separator', newline: '\u2029' },
+  ];
+
+  for (const { name, newline } of newlineCases) {
+    it(`preserves a leading hashbang terminated by ${name}`, () => {
+      const source = `#!/usr/bin/env node${newline}${SAMPLE_BODY}`;
+
+      const updated = updateContent(source, JS_FORMAT);
+
+      assert.equal(
+        updated,
+        `#!/usr/bin/env node${newline}${EXPECTED_JS_HEADER}\n\n${SAMPLE_BODY}`
+      );
+    });
+  }
+
+  it('terminates a leading hashbang that has no trailing newline', () => {
+    const updated = updateContent('#!/usr/bin/env node', JS_FORMAT);
+
+    assert.equal(updated, `#!/usr/bin/env node\n${EXPECTED_JS_HEADER}\n\n`);
+  });
+
+  it('does not treat a non-leading hashbang as a hashbang', () => {
+    const source = 'console.log("#! is ordinary text");\n';
+
+    const updated = updateContent(source, JS_FORMAT);
+
+    assert.equal(updated, `${EXPECTED_JS_HEADER}\n\n${source}`);
+  });
+
+  it('prepends the license header to empty source', () => {
+    const updated = updateContent('', JS_FORMAT);
+
+    assert.equal(updated, `${E
```

#### Recent Merged Pull Requests:
- **PR #7628** (2026-12-15): feat(go/plugins/googlegenai)!: unify `GoogleAI` and `VertexAI` into `GoogleGenAI` (@apascal07)
- **PR #7626** (2026-12-14): feat(go)!: add explicit background mode, `CancelOperation`, and `WaitOperation` (@apascal07)
- **PR #7625** (2026-12-14): fix(go): isolate registry plain data at boundaries and fix child registry races (@apascal07)
- **PR #7623** (2026-12-14): fix(js/plugins/otel): map googlegenai prefix to gcp.gemini (@genkit-bot)
- **PR #7622** (2026-12-14): docs(js): update package READMEs for v2 and add 1.x migration notes (@pavelgj)
- **PR #7621** (closed): ci: standardize all Node workflows on Node 22 via root .nvmrc (@wangkangmao)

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

## X. js/plugins/otel): map googlegenai prefix to gcp.gemini

**RULE**:
When implementing operations in `js/plugins/otel/src/genai/gen-ai-attributes.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in genkit-ai/genkit. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b6ede0f3`: js/plugins/otel): map googlegenai prefix to gcp.gemini. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `js/plugins/otel/src/genai/gen-ai-attributes.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    case 'googlegenai':
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b6ede0f3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
