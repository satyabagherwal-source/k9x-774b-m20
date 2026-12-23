# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: pubkey-rxdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pubkey-rxdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T15:41:48.778Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pubkey-rxdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pubkey-rxdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T15:41:48.778Z`  
> **Learning ID**: `LEARN-EVO-pubkey-rxdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pubkey-rxdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pubkey-rxdb-learnings.md`  
> **Source**: github ([https://github.com/pubkey/rxdb](https://github.com/pubkey/rxdb))  
> **Source Version**: `dbfeb1d2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T15:40:59.968Z  
> **Learning ID**: `learn-github-pubkey-rxdb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): pubkey/rxdb

> **Canonical Artifact**: `07_PROJECT_LEARNING/pubkey-rxdb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/pubkey/rxdb](https://github.com/pubkey/rxdb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T15:40:59.964Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pubkey/rxdb`
- **Description**: The local-first database that runs on every JS runtime and replicates with your existing backend - no vendor, no lock-in - https://rxdb.info/
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 23468 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/hooks/no-console-dir-storage-sqlite.mjs`
```
#!/usr/bin/env node
/**
 * Claude Code PreToolUse hook.
 *
 * Blocks any Write/Edit/MultiEdit that would introduce `console.dir(...)`
 * into the `src/plugins/storage-sqlite` code.
 *
 * `console.dir` is `undefined` in production React Native / Hermes runtimes,
 * so calling it inside the storage-sqlite code throws
 * `TypeError: undefined is not a function` and masks the real error.
 * See https://github.com/pubkey/rxdb/issues/8635
 */

const CONSOLE_DIR_REGEX = /console\s*\.\s*dir\b/;
const STORAGE_SQLITE_PATH = 'src/plugins/storage-sqlite';

async function readStdin() {
    const chunks = [];
    for await (const chunk of process.stdin) {
        chunks.push(chunk);
    }
    return Buffer.concat(chunks).toString('utf8');
}

function collectTexts(toolInput) {
    const texts = [];
    if (typeof toolInput.content === 'string') {
        texts.push(toolInput.content);
    }
    if (typeof toolInput.new_string === 'string') {
        texts.push(toolInput.new_string);
    }
    if (Array.isArray(toolInput.edits)) {
        for (const edit of toolInput.edits) {
            if (edit && typeof edit.new_string === 'string') {
                texts.push(edit.new_string);
            }
        }
    }
    return texts;
}

async function main() {
    let payload;
    try {
        payload = JSON.parse(await readStdin());
    } catch {
        // Could not parse the hook payload, do not block.
        process.exit(0);
    }

    const toolInput = payload.tool_input || {};
    const filePath = toolInput.file_path || '';

    if (!filePath.includes(STORAGE_SQLITE_PATH)) {
        process.exit(0);
    }

    const offends = collectTexts(toolInput).some(text => CONSOLE_DIR_REGEX.test(text));
    if (!offends) {
        process.exit(0);
    }

    const output = {
        hookSpecificOutput: {
            hookEventName: 'PreToolUse',
            permissionDecision: 'deny',
            permissionDecisionReason:
                'Do not use console.dir inside src/plugins/storage-sqlite. ' +
                'console.dir is undefined in production React Native / Hermes runtimes and throws ' +
                'TypeError: undefined is not a function, masking the real error (see issue #8635). ' +
                'Use console.log(JSON.stringify(...)) or errorToPlainJson(...) instead.'
        }
    };
    process.stdout.write(JSON.stringify(output));
    process.exit(0);
}

main();

```

### Core Architecture Module: `examples/electron/renderer.js`
```
const { getDatabase } = require('./shared');
const renderTest = require('./test/render.test.js');
const electron = require('electron');
const { getRxStorageMemory } = require('rxdb/plugins/storage-memory');
const { wrappedValidateAjvStorage } = require('rxdb/plugins/validate-ajv');
const { getRxStorageIpcRenderer } = require('rxdb/plugins/electron');


const heroesList = document.querySelector('#heroes-list');

async function run() {
    /**
     * to check if rxdb works correctly, we run some integration-tests here
     * if you want to use this electron-example as boilerplate, remove this line
     */
    await renderTest();

    const dbSuffix = await window.getDBSuffix();


    const storage = getRxStorageIpcRenderer({
        key: 'main-storage',        
        ipcRenderer: electron.ipcRenderer
    });

    console.log('GET DATABASE');
    const db = await getDatabase(
        'heroesdb' + dbSuffix, // we add a random timestamp in dev-mode to reset the database on each start
        wrappedValidateAjvStorage({ storage: storage })
    );
    console.log('GET DATABASE DONE');

    /**
     * map the result of the find-query to the heroes-list in the dom
     */
    db.heroes.find()
        .sort({
            name: 'asc'
        })
        .$.subscribe(function (heroes) {
            if (!heroes) {
                heroesList.innerHTML = 'Loading..';
                return;
            }
            console.log('observable fired');
            console.dir(heroes);

            heroesList.innerHTML = heroes
                .map(hero => {
                    return '<li>' +
                        '<div class="color-box" style="background:' + hero.color + '"></div>' +
                        '<div class="name" name="' + hero.name + '">' + hero.name + '</div>' +
                        '</li>';
                })
                .reduce((pre, cur) => pre += cur, '');
        });

    window.addHero = async function () {
        const name = document.querySelector('input[name="name"]').value;
        const color = document.querySelector('input[name="color"]').value;
        const obj = {
            name: name,
            color: color
        };
        console.log('inserting hero:');
        console.dir(obj);
        await db.heroes.insert(obj);
        console.log('inserting hero DONE');
    };
}
run();

```

### Core Architecture Module: `examples/flutter/windows/runner/utils.cpp`
```
#include "utils.h"

#include <flutter_windows.h>
#include <io.h>
#include <stdio.h>
#include <windows.h>

#include <iostream>

void CreateAndAttachConsole() {
  if (::AllocConsole()) {
    FILE *unused;
    if (freopen_s(&unused, "CONOUT$", "w", stdout)) {
      _dup2(_fileno(stdout), 1);
    }
    if (freopen_s(&unused, "CONOUT$", "w", stderr)) {
      _dup2(_fileno(stdout), 2);
    }
    std::ios::sync_with_stdio();
    FlutterDesktopResyncOutputStreams();
  }
}

std::vector<std::string> GetCommandLineArguments() {
  // Convert the UTF-16 command line arguments to UTF-8 for the Engine to use.
  int argc;
  wchar_t** argv = ::CommandLineToArgvW(::GetCommandLineW(), &argc);
  if (argv == nullptr) {
    return std::vector<std::string>();
  }

  std::vector<std::string> command_line_arguments;

  // Skip the first argument as it's the binary name.
  for (int i = 1; i < argc; i++) {
    command_line_arguments.push_back(Utf8FromUtf16(argv[i]));
  }

  ::LocalFree(argv);

  return command_line_arguments;
}

std::string Utf8FromUtf16(const wchar_t* utf16_string) {
  if (utf16_string == nullptr) {
    return std::string();
  }
  // First, find the length of the string with a safe upper bound (CWE-126).
  // UNICODE_STRING_MAX_CHARS (32767) is the maximum length of a UNICODE_STRING.
  int input_length = static_cast<int>(wcsnlen(utf16_string, UNICODE_STRING_MAX_CHARS));
  // Now use that bounded length to determine the required buffer size.
  // When an explicit length is passed, WideCharToMultiByte does not include
  // the null terminator in its returned size.
  int target_length = ::WideCharToMultiByte(
      CP_UTF8, WC_ERR_INVALID_CHARS, utf16_string,
      input_length, nullptr, 0, nullptr, nullptr);
  std::string utf8_string;
  if (target_length == 0 || static_cast<size_t>(target_length) > utf8_string.max_size()) {
    return utf8_string;
  }
  utf8_string.resize(target_length);
  int converted_length = ::WideCharToMultiByte(
      CP_UTF8, WC_ERR_INVALID_CHARS, utf16_string,
      input_length, utf8_string.data(), target_length, nullptr, nullptr);
  if (converted_length == 0) {
    return std::string();
  }
  return utf8_string;
}

```

### Core Architecture Module: `examples/flutter/windows/runner/utils.h`
```
#ifndef RUNNER_UTILS_H_
#define RUNNER_UTILS_H_

#include <string>
#include <vector>

// Creates a console for the process, and redirects stdout and stderr to
// it for both the runner and the Flutter library.
void CreateAndAttachConsole();

// Takes a null-terminated wchar_t* encoded in UTF-16 and returns a std::string
// encoded in UTF-8. Returns an empty std::string on failure.
std::string Utf8FromUtf16(const wchar_t* utf16_string);

// Gets the command line arguments passed in as a std::vector<std::string>,
// encoded in UTF-8. Returns an empty std::vector<std::string> on failure.
std::vector<std::string> GetCommandLineArguments();

#endif  // RUNNER_UTILS_H_

```

### Core Architecture Module: `examples/vue/src/registerServiceWorker.ts`
```
/* eslint-disable no-console */

import { register } from 'register-service-worker';

if (process.env.NODE_ENV === 'production') {
  register(`${process.env.BASE_URL}service-worker.js`, {
    ready () {
      console.log(
        'App is being served from cache by a service worker.\n' +
        'For more details, visit https://goo.gl/AFskqB'
      );
    },
    registered () {
      console.log('Service worker has been registered.');
    },
    cached () {
      console.log('Content has been cached for offline use.');
    },
    updatefound () {
      console.log('New content is downloading.');
    },
    updated () {
      console.log('New content is available; please refresh.');
    },
    offline () {
      console.log('No internet connection found. App is running in offline mode.');
    },
    error (error) {
      console.error('Error during service worker registration:', error);
    }
  });
}

```

### Core Architecture Module: `src/hooks.ts`
```

/**
 * hook-functions that can be extended by the plugin
 */
export const HOOKS = {
    /**
     * Runs before a plugin is added.
     * Use this to block the usage of non-compatible plugins.
     */
    preAddRxPlugin: [],
    /**
     * functions that run before the database is created
     */
    preCreateRxDatabase: [],
    /**
     * runs after the database is created and prepared
     * but before the instance is returned to the user
     * @async
     */
    createRxDatabase: [],
    /**
     * Runs at the start of RxDatabase.addCollections(),
     * before the collection meta documents are written
     * and before the storage instances are created.
     * @async
     */
    preAddRxCollections: [],
    preCreateRxCollection: [],
    createRxCollection: [],
    createRxState: [],
    /**
    * runs at the end of the close-process of a collection
    * @async
    */
    postCloseRxCollection: [],
    /**
     * Runs after a collection is removed.
     * @async
     */
    postRemoveRxCollection: [],
    /**
      * functions that get the json-schema as input
      * to do additionally checks/manipulation
      */
    preCreateRxSchema: [],
    /**
     * functions that run after the RxSchema is created
     * gets RxSchema as attribute
     */
    createRxSchema: [],
    prePrepareRxQuery: [],
    preCreateRxQuery: [],
    /**
     * Runs before a query is sent to the
     * prepareQuery function of the storage engine.
     */
    prePrepareQuery: [],
    createRxDocument: [],
    /**
     * runs after a RxDocument is created,
     * cannot be async
     */
    postCreateRxDocument: [],
    /**
     * Runs before a RxStorageInstance is created
     * gets the params of createStorageInstance()
     * as attribute so you can manipulate them.
     * Notice that you have to clone stuff before mutating the inputs.
     */
    preCreateRxStorageInstance: [],
    preStorageWrite: [],
    /**
     * runs on the document-data before the document is migrated
     * {
     *   doc: Object, // original doc-data
     *   migrated: // migrated doc-data after run through migration-strategies
     * }
     */
    preMigrateDocument: [],
    /**
     * runs after the migration of a document has been done
     */
    postMigrateDocument: [],
    /**
     * runs at the beginning of the close-process of a database
     */
    preCloseRxDatabase: [],
    /**
     * runs after a database has been removed
     * @async
     */
    postRemoveRxDatabase: [],


    postCleanup: [],

    /**
     * runs before the replication writes the rows to master
     * but before the rows have been modified
     * @async
     */
    preReplicationMasterWrite: [],

    /**
     * runs after the replication has been sent to the server
     * but before the new documents have been handled
     * @async
     */
    preReplicationMasterWriteDocumentsHandle: [],
};

export function runPluginHooks(hookKey: keyof typeof HOOKS, obj: any) {
    if (HOOKS[hookKey].length > 0) {
        HOOKS[hookKey].forEach(fun => (fun as any)(obj));
    }
}


/**
 * We do intentionally not run the hooks in parallel
 * because that makes stuff unpredictable and we use runAsyncPluginHooks()
 * only in places that are not that relevant for performance.
 */
export async function runAsyncPluginHooks(hookKey: keyof typeof HOOKS, obj: any): Promise<any> {
    for (const fn of HOOKS[hookKey]) {
        await (fn as any)(obj);
    }
}

/**
 * used in tests to remove hooks
 */
export function _clearHook(type: keyof typeof HOOKS, fun: Function) {
    HOOKS[type] = HOOKS[type].filter(h => h !== fun);
}

```

### Core Architecture Module: `src/plugins/attachments/attachments-utils.ts`
```
import { newRxError } from '../../rx-error.ts';
import type {
    RxAttachmentWriteData,
    RxStorageInstance,
    WithDeletedAndAttachments
} from '../../types/index.d.ts';
import { ensureNotFalsy } from '../utils/index.ts';

export function ensureSchemaSupportsAttachments(doc: any) {
    const schemaJson = doc.collection.schema.jsonSchema;
    if (!schemaJson.attachments) {
        throw newRxError('AT1', {
            link: 'https://pubkey.github.io/rxdb/rx-attachment.html'
        });
    }
}

export function assignMethodsToAttachment(attachment: any) {
    Object
        .entries(attachment.doc.collection.attachments)
        .forEach(([funName, fun]) => {
            Object.defineProperty(attachment, funName, {
                get: () => (fun as any).bind(attachment)
            });
        });
}

/**
 * Fill up the missing attachment.data of the newDocument
 * so that the new document can be sent to somewhere else
 * which could then receive all required attachments data
 * that it did not have before.
 */
export async function fillWriteDataForAttachmentsChange<RxDocType>(
    primaryPath: string,
    storageInstance: RxStorageInstance<RxDocType, any, any, any>,
    newDocument: WithDeletedAndAttachments<RxDocType>,
    originalDocument?: WithDeletedAndAttachments<RxDocType>
): Promise<WithDeletedAndAttachments<RxDocType>> {

    /**
     * The originalDocument can miss the _attachments field
     * when the replication handler returns documents without it.
     * It is then handled like a document without attachments.
     */
    if (!newDocument._attachments) {
        throw newRxError('AT4', {
            document: newDocument
        });
    }

    if (newDocument._deleted) {
        return newDocument;
    }

    const docId: string = (newDocument as any)[primaryPath];
    const originalAttachmentsIds = new Set(
        originalDocument && originalDocument._attachments && !originalDocument._deleted
            ? Object.keys(originalDocument._attachments)
            : []
    );
    await Promise.all(
        Object
            .entries(newDocument._attachments)
            .map(async ([key, value]) => {
                if (
                    (
                        !originalAttachmentsIds.has(key) ||
                        (
                            originalDocument &&
                            ensureNotFalsy(originalDocument._attachments)[key].digest !== value.digest
                        )
                    ) &&
                    !(value as RxAttachmentWriteData).data
                ) {
                    const attachmentBlob = await storageInstance.getAttachmentData(
                        docId,
                        key,
                        value.digest
                    );
                    (value as RxAttachmentWriteData).data = attachmentBlob;
                }
            })
    );

    return newDocument;
}

```

### Core Architecture Module: `src/plugins/backup/file-util.ts`
```
import * as fs from 'node:fs';
import * as path from 'node:path';
import { createHash } from 'node:crypto';
import type {
    BackupMetaFileContent,
    BackupOptions,
    RxDatabase
} from '../../types/index.d.ts';
import { blobToString, now } from '../../plugins/utils/index.ts';

/**
 * ensure that the given folder exists
 */
export function ensureFolderExists(folderPath: string): void {
    if (!fs.existsSync(folderPath)) {
        fs.mkdirSync(folderPath, { recursive: true });
    }
}

/**
 * deletes and recreates the folder
 */
export function clearFolder(folderPath: string): void {
    deleteFolder(folderPath);
    ensureFolderExists(folderPath);
}

export function deleteFolder(folderPath: string): void {
    // only remove if exists to not raise warning
    if (fs.existsSync(folderPath)) {
        fs.rmSync(folderPath, { recursive: true });
    }
}

export function prepareFolders(
    database: RxDatabase,
    options: BackupOptions
) {
    ensureFolderExists(options.directory);

    const metaLoc = metaFileLocation(options);

    if (!fs.existsSync(metaLoc)) {
        const currentTime = now();
        const metaData: BackupMetaFileContent = {
            createdAt: currentTime,
            updatedAt: currentTime,
            collectionStates: {}
        };
        fs.writeFileSync(metaLoc, JSON.stringify(metaData), 'utf-8');
    }

    Object.keys(database.collections).forEach(collectionName => {
        ensureFolderExists(
            path.join(
                options.directory,
                collectionName
            )
        );
    });
}

export async function writeToFile(
    location: string,
    data: string | Blob
): Promise<void> {
    if (typeof data !== 'string') {
        data = await blobToString(data);
    }
    return new Promise(function (res, rej) {
        fs.writeFile(
            location,
            data as string,
            'utf-8',
            (err: Error | null) => {
                if (err) {
                    rej(err);
                } else {
                    res();
                }
            }
        );
    });
}

export function writeJsonToFile(
    location: string,
    data: any
): Promise<void> {
    return writeToFile(
        location,
        JSON.stringify(data)
    );
}

const META_FILE_NAME = 'backup_meta.json';

export function metaFileLocation(options: BackupOptions): string {
    return path.join(
        options.directory,
        META_FILE_NAME
    );
}

export function getMeta(options: BackupOptions): Promise<BackupMetaFileContent> {
    const loc = metaFileLocation(options);
    return new Promise((res, rej) => {
        fs.readFile(loc, 'utf-8', (err: Error | null, data: string) => {
            if (err) {
                rej(err);
            } else {
                const metaContent = JSON.parse(data);
                res(metaContent);
            }
        });
    });
}

export function setMeta(
    options: BackupOptions,
    meta: BackupMetaFileContent
): Promise<void> {
    const loc = metaFileLocation(options);
    return writeJsonToFile(loc, meta);
}

function escapeFileNameChar(char: string): string {
    return '%' + char.charCodeAt(0).toString(16).toUpperCase().padStart(2, '0');
}

/**
 * Document ids and attachment ids can contain chars
 * that are not allowed in file names, like : * \ / on windows.
 * These are percent-encoded so that each id maps to exactly
 * one file name inside of the backup directory.
 * The % itself is also encoded so that the mapping is unique.
 */
export function toFileName(id: string): string {
    let ret = id.replace(/[<>:"/\\|?*%\x00-\x1F]/g, escapeFileNameChar);
    /**
     * Windows does not allow names that end with a dot or whitespace
     * and this also prevents the names '.' and '..'.
     */
    const lastChar = ret.slice(-1);
    if (lastChar === '.' || lastChar === ' ') {
        ret = ret.slice(0, -1) + escapeFileNameChar(lastChar);
    }
    if (
        /^(con|prn|aux|nul|com\d|lpt\d)(\.|$)/i.test(ret) ||
        ret === META_FILE_NAME
    ) {
        ret = escapeFileNameChar(ret[0]) + ret.slice(1);
    }
    if (Buffer.byteLength(ret) > MAX_FILE_NAME_BYTES) {
        ret = shortenFileName(ret);
    }
    return ret;
}

const MAX_FILE_NAME_BYTES = 255;

/**
 * Most file systems do not allow file names with more than 255 bytes.
 * Longer names are cut and get the hash of the full name appended.
 * The separator '%h' never occurs in a percent-encoded name
 * so a shortened name cannot be equal to a name that fits.
 */
function shortenFileName(fileName: string): string {
    const suffix = '%h' + createHash('sha256').update(fileName).digest('hex');
    let prefix = '';
    let prefixBytes = 0;
    for (const char of fileName) {
        prefixBytes = prefixBytes + Buffer.byteLength(char);
        if (prefixBytes + suffix.length > MAX_FILE_NAME_BYTES) {
            break;
        }
        prefix = prefix + char;
    }
    return prefix + suffix;
}

export function documentFolder(
    options: BackupOptions,
    docId: string
): string {
    return path.join(
        options.directory,
        toFileName(docId)
    );
}

```

### Core Architecture Module: `src/plugins/cleanup/cleanup-state.ts`
```
import type { RxCleanupPolicy, RxState } from '../../types/index.d.ts';
import { PROMISE_RESOLVE_TRUE } from '../../plugins/utils/index.ts';
import { REPLICATION_STATE_BY_COLLECTION } from '../replication/index.ts';
import { DEFAULT_CLEANUP_POLICY, awaitReplicationInSyncOrCanceled } from './cleanup-helper.ts';
import { initialCleanupWait } from './cleanup.ts';
import { Subscription, firstValueFrom } from 'rxjs';

let RXSTATE_CLEANUP_QUEUE: Promise<any> = PROMISE_RESOLVE_TRUE;

export async function startCleanupForRxState(state: RxState<unknown, unknown>) {
    const rxCollection = state.collection;
    const rxDatabase = rxCollection.database;
    const cleanupPolicy = Object.assign(
        {},
        DEFAULT_CLEANUP_POLICY,
        rxDatabase.cleanupPolicy ? rxDatabase.cleanupPolicy : {}
    );

    await initialCleanupWait(rxCollection, cleanupPolicy);
    if (rxCollection.closed) {
        return;
    }

    // initially cleanup the state
    await cleanupRxState(state, cleanupPolicy);

    /**
     * Afterwards we listen to writes
     * and only re-run the cleanup if there was a write
     * to the state.
     */
    await runCleanupAfterWrite(state, cleanupPolicy);
}
/**
 * Runs the cleanup for a single RxState
 */
export async function cleanupRxState(
    state: RxState<unknown, unknown>,
    cleanupPolicy: RxCleanupPolicy
) {
    const rxCollection = state.collection;
    const rxDatabase = rxCollection.database;

    // run cleanup() until it returns true
    let isDone = false;
    while (!isDone && !rxCollection.closed) {
        if (cleanupPolicy.awaitReplicationsInSync) {
            const replicationStates = REPLICATION_STATE_BY_COLLECTION.get(rxCollection);
            if (replicationStates) {
                await Promise.all(
                    replicationStates.map(replicationState => {
                        if (!replicationState.isStopped()) {
                            return awaitReplicationInSyncOrCanceled(replicationState);
                        }
                    })
                );
            }
        }
        if (rxCollection.closed) {
            return;
        }
        RXSTATE_CLEANUP_QUEUE = RXSTATE_CLEANUP_QUEUE
            .then(async () => {
                if (rxCollection.closed) {
                    return true;
                }
                await rxDatabase.requestIdlePromise();
                if (rxCollection.closed) {
                    return true;
                }
                /**
                 * The collection can be closed while the cleanup is running.
                 * Then the cleanup run ends without an error.
                 * A step of the cleanup that runs on the closed collection
                 * might never settle, and this queue is shared by all
                 * databases, so it must not wait for that step.
                 */
                const closedSub = new Subscription();
                const closedPromise = new Promise<boolean>(res => {
                    closedSub.add(rxCollection.closed$.subscribe(() => res(true)));
                });
                try {
                    return await Promise.race([
                        state._cleanup(),
                        closedPromise
                    ]);
                } catch (err) {
                    if (rxCollection.closed) {
                        return true;
                    }
                    throw err;
                } finally {
                    closedSub.unsubscribe();
                }
            });
        isDone = await RXSTATE_CLEANUP_QUEUE;
    }
}

export async function runCleanupAfterWrite(
    state: RxState<unknown, unknown>,
    cleanupPolicy: RxCleanupPolicy
) {
    const rxCollection = state.collection;
    while (!rxCollection.closed) {
        /**
         * We only start the timer if there was actually a write
         * to the collection. Otherwise the cleanup would
         * just run on intervals even if nothing has changed.
         */
        await firstValueFrom(rxCollection.eventBulks$).catch(() => { });
        await rxCollection.promiseWait(cleanupPolicy.runEach);
        if (rxCollection.closed) {
            return;
        }
        await cleanupRxState(state, cleanupPolicy);
    }
}

```

### Core Architecture Module: `src/plugins/electron/rx-storage-ipc-renderer.ts`
```
import { Subject } from 'rxjs';
import {
    getRxStorageRemote,
    RxStorageRemote,
    RxStorageRemoteSettings,
    MessageFromRemote
} from '../storage-remote/index.ts';
import {
    IPC_RENDERER_KEY_PREFIX,
    arrayBuffersToBlobsFromIpc,
    blobsToArrayBuffersForIpc
} from './electron-helper.ts';
import { PROMISE_RESOLVE_VOID, isPromise } from '../utils/index.ts';

export type RxStorageIpcRendererSettings = {
    /**
     * Set the same key on both sides
     * to ensure that messages do not get mixed
     * up when you use more than one storage.
     */
    key: string;
    ipcRenderer: any;
    mode?: RxStorageRemoteSettings['mode'];
};

export type RxStorageIpcRenderer = RxStorageRemote;
/**
 * An RxStorage for the renderer process of Electron that forwards all calls to a storage in the main process.
 * Documentation: https://rxdb.info/electron.html
 * Free and paid storages for each runtime: https://rxdb.info/storage-per-runtime.html
 */
export function getRxStorageIpcRenderer(
    settings: RxStorageIpcRendererSettings
): RxStorageIpcRenderer {
    const channelId = [
        IPC_RENDERER_KEY_PREFIX,
        settings.key
    ].join('|');

    const storage = getRxStorageRemote({
        identifier: 'electron-ipc-renderer|' + settings.key,
        mode: settings.mode,
        messageChannelCreator() {
            const messages$ = new Subject<MessageFromRemote>();
            const listener = (_event: any, message: any) => {
                messages$.next(arrayBuffersToBlobsFromIpc(message));
            };
            settings.ipcRenderer.on(channelId, listener);
            settings.ipcRenderer.postMessage(
                channelId,
                false
            );
            return Promise.resolve({
                messages$,
                send(msg) {
                    const postMessage = (message: any) => settings.ipcRenderer.postMessage(
                        channelId,
                        message
                    );
                    const serialized = blobsToArrayBuffersForIpc(msg);
                    if (isPromise(serialized)) {
                        (serialized as Promise<any>).then(postMessage);
                    } else {
                        postMessage(serialized);
                    }
                },
                close() {
                    settings.ipcRenderer.removeListener(channelId, listener);
                    return PROMISE_RESOLVE_VOID;
                }
            });
        },
    });
    return storage;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #10355** (2026-12-23): **Release: wait for the npm registry before notifying rxdb-server**
  *Symptoms*: ## This PR contains: - SOMETHING ELSE: a fix for the release workflow  ## Describe the problem you have without this PR  After the release of RxDB 17.8.0, the release of `rxdb-server` failed twice with:  ``` ! [rejected]        17.7.2 -> 17.7.2 (already exists) ```  What happened, with the times of that release (UTC):  - 14:01 the `build-all` job of the Release workflow finished, `npm publish` included. - 14:04 the `finish` job sent the `rxdb-release` notification to `rxdb-server`. - 14:04 the "Update RxDB Version" workflow of `rxdb-server` asked the registry for the latest version and got `Latest: 17.7.2`, so it kept the peer dependency. - 14:08 the registry served 17.8.0. - 14:12 and 14:17 the `rxdb-server` release took its version from the peer dependency and tried to tag 17.7.2 again.  The notification is sent after the publish, but the registry needs some minutes until it serves a new version.  ## What this PR changes  `release-finish.yml` gets one step before the notification. It asks `npm view rxdb@<version>` every 10 seconds until the registry returns the released version, for up to 15 minutes. If the registry does not serve it by then, the step prints a warning and the workflow goes on, so the Discord notification and the later steps still run.  The step sits after the GitHub release and the Flutter trigger, so those are not delayed.  The notification on each push to `master` (`notify-rxdb-server.yml`) is not changed.  ## Checks  - The workflow file parses and the st

- **Issue #10354** (2026-12-23): **Update dependency ws to v8.23.3**
  *Symptoms*: > [!IMPORTANT] Mend-hosted Renovate will be moving to a proxy for Maven Central in early 2027. > >Learn more [about why we're making the change, and the dates we're currently targeting in the announcement thread](https://redirect.github.com/renovatebot/renovate/discussions/48599). <hr>  This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---| | [ws](https://redirect.github.com/websockets/ws) | [`8.23.2` → `8.23.3`](https://renovatebot.com/diffs/npm/ws/8.23.2/8.23.3) | ![age](https://developer.mend.io/api/mc/badges/age/npm/ws/8.23.3?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/ws/8.23.2/8.23.3?slim=true) |  ---  > [!WARNING] > Some dependencies could not be looked up. Check the warning logs for more information.  ---  ### Release Notes  <details> <summary>websockets/ws (ws)</summary>  ### [`v8.23.3`](https://redirect.github.com/websockets/ws/releases/tag/8.23.3)  [Compare Source](https://redirect.github.com/websockets/ws/compare/8.23.2...8.23.3)  ### Bug fixes  - The `Allow` header in now sent with the 405 response ([#&#8203;2370](https://redirect.github.com/websockets/ws/issues/2370)). - Invalid extension negotiation responses are no longer accepted ([`56d7ea9`](https://redirect.github.com/websockets/ws/commit/56d7ea9b)). - The opening handshake is now aborted if an intermediate response is received 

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

### Incident Patch 1: `cf21be1d` (2026-12-22)
**Commit Message**: FIX Google Drive and OneDrive replication with the real APIs (google-drive-mock 1.3.1, microsoft-onedrive-mock 1.1.0) (#10325)

* FIX Google Drive replication If-Match etag, search errors and batch parser

- Read the file etag from the v2 metadata before downloading the content instead of using the ETag of the alt=media download, which is a content etag and returns 412 on If-Match (and is missing on a browser 304)
- Use the etag of the v2 upload response after a write
- Throw on failing search requests in findFolder, createEmptyFile, readFolder and isTransactionTimedOut
- Skip leading empty lines when detecting the multipart boundary
- Add the missing file extension to the signaling import so the ESM build resolves in webpack
- Update google-drive-mock to 1.3.1 and run the Google Drive tests in the browser

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WoskKBdRqYXaUNYptTsTA8

* FIX Microsoft OneDrive replication with the real Graph API

Update microsoft-onedrive-mock to 1.1.0, which behaves like the real API, and fix what it exposed:

- Pull without $filter on lastModifiedDateTime (400 on the real API): list newest first and sto

**File**: `config/karma.replication-google-drive.conf.cjs` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+const baseConfig = require('./karma.conf.cjs');
+
+/**
+ * Runs test/replication-google-drive.test.ts in browsers.
+ * Some behavior only exists in browsers, for example the HTTP cache
+ * that revalidates repeated downloads with If-None-Match.
+ * The google-drive-mock server cannot run inside the browser,
+ * so it is started here on a fixed port.
+ */
+module.exports = async function (config) {
+    await baseConfig(config);
+
+    const {
+        GOOGLE_DRIVE_MOCK_BROWSER_PORT,
+        startGoogleDriveMockServer
+    } = await import('../test_tmp/helper/google-drive-mock-server.js');
+    startGoogleDriveMockServer(GOOGLE_DRIVE_MOCK_BROWSER_PORT);
+
+    const testFile = '../test_tmp/replication-google-drive.test.js';
+    config.set({
+        files: [testFile],
+        preprocessors: {
+            [testFile]: ['webpack', 'sourcemap'],
+            [config.webpack.output.path + '/**/*.js']: ['sourcemap']
+        },
+        /**
+         * Chromium refuses to start its sandbox when it runs as root,
+         * for example inside of a container.
+         */
+        customLaunchers: {
+            ChromeHeadlessNoSandbox: {
+                base: 'ChromeHeadless',
+                flags: ['--no-sandbox']
+            }
+        }
+    });
+};
```

**File**: `config/karma.replication-microsoft-onedrive.conf.cjs` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+const baseConfig = require('./karma.conf.cjs');
+
+/**
+ * Runs test/replication-microsoft-onedrive.test.ts in browsers.
+ * Some behavior only exists in browsers, for example that
+ * Microsoft Graph does not expose the Date header to them.
+ * The microsoft-onedrive-mock server cannot run inside the browser,
+ * so it is started here on a fixed port.
+ */
+module.exports = async function (config) {
+    await baseConfig(config);
+
+    const {
+        MICROSOFT_ONEDRIVE_MOCK_BROWSER_PORT,
+        startMicrosoftOneDriveMockServer
+    } = await import('../test_tmp/helper/microsoft-onedrive-mock-server.js');
+    startMicrosoftOneDriveMockServer(MICROSOFT_ONEDRIVE_MOCK_BROWSER_PORT);
+
+    const testFile = '../test_tmp/replication-microsoft-onedrive.test.js';
+    config.set({
+        files: [testFile],
+        preprocessors: {
+            [testFile]: ['webpack', 'sourcemap'],
+            [config.webpack.output.path + '/**/*.js']: ['sourcemap']
+        },
+        /**
+         * Chromium refuses to start its sandbox when it runs as root,
+         * for example inside of a container.
+         */
+        customLaunchers: {
+            ChromeHeadlessNoSandbox: {
+                base: 'ChromeHeadless',
+                flags: ['--no-sandbox']
+            }
+        }
+    });
+};
```

**File**: `docs-src/docs/replication-microsoft-onedrive.md` (modified, +3/-3)
```diff
@@ -137,11 +137,11 @@ Standard RxDB [replication options](./replicate-rx-collection.md#options) for ba
 
 ### File Mapping
 - Each RxDB document corresponds to **one JSON file** in the `docs` subfolder.
-- The filename is `[primaryKey].json`.
-- This simple mapping makes it easy to inspect or backup data manually.
+- The filename is the primary key with `.json` at the end. OneDrive compares names without case and does not allow some characters, so the primary key is encoded: lower case letters, digits and `-_.` stay as they are, an upper case letter `X` becomes `!x`, and any other character becomes `~` with the four hex digits of its UTF-16 code unit. For example `User-A` is stored as `!user-!a.json`.
+- Keep the primary keys short. Every encoded character makes the file name longer, and OneDrive limits the length of names and paths.
 
 ### Checkpointing
-- The replication relies on the `lastModifiedDateTime` of files in Microsoft OneDrive.
+- The replication relies on the `lastModifiedDateTime` of files in Microsoft OneDrive. It only has seconds, so the checkpoint also stores the `eTag` of the files that were already pulled at that time.
 
 ### Conflict Resolution
 - Conflicts are handled using the standard RxDB [conflict handling](./transactions-conflicts-revisions.md#replication-conflicts) strategies.
```

**File**: `orga/changelog/fix-google-drive-etag.json` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX Google Drive replication used the ETag of a file download for If-Match, which the real API answers with 412 and which is missing on a cached 304 response in browsers. Failing search requests now throw instead of being treated as empty results, and the batch response parser skips leading empty lines. Processing a WAL without rows no longer sends an empty search query, which the real API rejects with 400",
+    "links": [],
+    "priority": 6
+}
```

**File**: `orga/changelog/fix-microsoft-onedrive-real-api.json` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX Microsoft OneDrive replication did not work with the real Microsoft Graph API: pulling with a checkpoint failed with 400 because $filter on lastModifiedDateTime is not supported, documents whose primary key contains characters like * : ? or only differs in case could not be stored, the transaction lock could not time out in browsers because the Date header is not readable there, updates in the same second as the checkpoint were not pulled, and failed lookups inside of the $batch request were ignored. BREAKING (beta plugin): document files with upper case letters or special characters in the primary key are now stored under an encoded file name",
+    "links": [],
+    "priority": 6
+}
```

**File**: `package.json` (modified, +4/-2)
```diff
@@ -438,7 +438,9 @@
     "test:replication-mongodb": "node ./config/mongodb-connection-tester.js && npm run transpile && cross-env DEFAULT_STORAGE=dexie mocha --config ./config/.mocharc.cjs ./test_tmp/replication-mongodb.test.js",
     "test:replication-supabase": "npm run transpile && cross-env DEFAULT_STORAGE=dexie mocha --config ./config/.mocharc.cjs ./test_tmp/replication-supabase.test.js",
     "test:replication-google-drive": "npm run transpile && cross-env DEFAULT_STORAGE=dexie tsx ./node_modules/mocha/bin/mocha --config ./config/.mocharc.cjs ./test/replication-google-drive.test.ts",
+    "test:replication-google-drive:browser": "npm run transpile && cross-env CI=true DEFAULT_STORAGE=dexie karma start ./config/karma.replication-google-drive.conf.cjs --single-run",
     "test:replication-microsoft-onedrive": "npm run transpile && cross-env DEFAULT_STORAGE=dexie tsx ./node_modules/mocha/bin/mocha --config ./config/.mocharc.cjs ./test/replication-microsoft-onedrive.test.ts",
+    "test:replication-microsoft-onedrive:browser": "npm run transpile && cross-env CI=true DEFAULT_STORAGE=dexie karma start ./config/karma.replication-microsoft-onedrive.conf.cjs --single-run",
     "test:full": "npm run transpile && mocha ./test_tmp/unit/full.node.js",
     "test:typings": "npm run build:plugins && tsc --ignoreConfig --allowImportingTsExtensions --noEmit --skipLibCheck --lib \"ES2022,DOM\" ./test/typings.test.ts",
     "test:deps": "npm run build && dependency-check ./package.json ./dist/cjs/index.js ./dist/cjs/plugins/validate-is-my-json-valid/index.js ./dist/cjs/plugins/attachments-compression/index.js ./dist/cjs/plugins/validate-ajv/index.js ./dist/cjs/plugins/update/index.js ./dist/cjs/plugins/key-compression/index.js ./dist/cjs/plugins/dev-mode/index.js ./dist/cjs/plugins/encryption-crypto-js/index.js ./dist/cjs/plugins/replication-graphql/index.js ./dist/cjs/plugins/replication-webrtc/index.js ./dist/cjs/plugins/replication-websocket/index.js ./dist/cjs/plugins/replication-firestore/index.js ./dist/cjs/plugins/replication-nats/index.js ./dist/cjs/plugins/validate-z-schema/index.js ./dist/cjs/plugins/storage-dexie/index.js ./dist/cjs/plugins/storage-memory/index.js ./dist/cjs/plugins/storage-mongodb/index.js ./dist/cjs/plugins/storage-denokv/index.js ./dist/cjs/plugins/reactivity-angular/index.js ./dist/cjs/plugins/reactivity-vue/index.js ./dist/cjs/plugins/react/index.js ./dist/cjs/plugins/reactivity-preact-signals/index.js --missing --unused --no-dev --ignore-module url --ignore-module ws --ignore-module graphql --ignore-module as-typed --ignore-module \"@types/*\"",
@@ -626,7 +628,7 @@
     "get-port": "7.2.0",
     "global-jsdom": "30.0.0",
     "globals": "17.15.0",
-    "google-drive-mock": "1.2.3",
+    "google-drive-mock": "1.3.3",
     "graphql-http": "1.23.1",
     "graphql-subscriptions": "3.1.0",
     "gzip-size-cli": "5.1.0",
@@ -643,7 +645,7 @@
     "karma-spec-reporter": "0.0.37",
     "karma-webpack": "5.0.1",
     "madge": "8.0.0",
-    "microsoft-onedrive-mock": "1.0.8",
+    "microsoft-onedrive-mock": "1.1.1",
     "mini-css-extract-plugin": "2.10.2",
     "mocha": "12.0.3",
     "mongodb": "7.10.0",
```

**File**: `src/plugins/dev-mode/error-messages.ts` (modified, +6/-0)
```diff
@@ -1497,6 +1497,12 @@ export const ERROR_MESSAGES = {
         fix: 'Try to reproduce the error in a unit test and make a PR with a test case.',
         docs: 'https://rxdb.info/replication-microsoft-onedrive.html?console=errors&code=ODR19'
     },
+    ODR20: {
+        message: 'Reading the document files failed',
+        cause: 'A request inside of the $batch request that looks up the document files returned an error other than 404.',
+        fix: 'Check the status and body in the error parameters. A 401 or 403 means the authToken is invalid or has no access to the folder.',
+        docs: 'https://rxdb.info/replication-microsoft-onedrive.html?console=errors&code=ODR20'
+    },
 
 
     FETCH: {
```

**File**: `src/plugins/replication-google-drive/document-handling.ts` (modified, +7/-0)
```diff
@@ -22,6 +22,13 @@ export async function getDocumentFiles(
     init: DriveStructure,
     docIds: string[]
 ): Promise<DriveFileListResponse> {
+    /**
+     * Without ids the query would contain an empty '()',
+     * which the Drive API rejects with 400 Invalid Value.
+     */
+    if (docIds.length === 0) {
+        return { files: [] };
+    }
     const fileNames = docIds.map(id => id + '.json');
     let q = fileNames
         .map(name => `name = '${escapeDriveQueryValue(name)}'`)
```

---

### Incident Patch 2: `f387c31e` (2026-12-22)
**Commit Message**: FIX randomly failing GraphQL replication pause()/start() test (#10336)

* FIX randomly failing GraphQL pause()/start() test

The test documents were created in the same millisecond, so they had an
equal updatedAt and were sorted by their random id. When the second
document was sorted before the first one and its stream event arrived
before a queued RESYNC, the event was dropped and the RESYNC did not
return the document.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6gCZAEsixAgxhM3ks2

* Add the pull request link to the changelog entry

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6gCZAEsixAgxhM3ks2

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `orga/changelog/fix-flaky-graphql-pause-start-test.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX randomly failing GraphQL replication test for `pause()` and `start()` because the test documents could have an equal `updatedAt`",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10336",
+            "linkText": "#10336"
+        }
+    ],
+    "priority": 1
+}
```

**File**: `test/unit/replication-graphql.test.ts` (modified, +10/-1)
```diff
@@ -166,9 +166,18 @@ describe('replication-graphql.test.ts', () => {
         }
         let SpawnServer: any;
         const ERROR_URL = 'http://localhost:15898/foobar';
+        /**
+         * Each document must have a higher updatedAt than the one before.
+         * With an equal updatedAt, the server sorts by the random id, so a document
+         * that is written later could be sorted before the current pull checkpoint
+         * and a RESYNC would never return it.
+         */
         function getTestData(amount: number): WithDeleted<HumanWithTimestampDocumentType>[] {
+            const lastUpdatedAt = Date.now();
             return new Array(amount).fill(0)
-                .map(() => schemaObjects.humanWithTimestampData())
+                .map((_, index) => schemaObjects.humanWithTimestampData({
+                    updatedAt: lastUpdatedAt - (amount - 1 - index)
+                }))
                 .map((doc: any) => {
                     doc['deleted'] = false;
                     return doc;
```

---

### Incident Patch 3: `0b2dd6f9` (2026-12-23)
**Commit Message**: FIX Supabase replication lost a local deletion when an older realtime event arrived late (#10352)

* FIX Supabase replication lost a local write when an older realtime event arrived late

The row of a realtime event was written directly to the local collection.
When the event of an older write arrived after a newer write had been pushed,
it reset the local document and the next local write ended up in a conflict.
Now only the id is taken from the event and the current row is fetched
while no push is running.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6gMvUuzpCZnwmtDXkX

* Do not delay realtime events of other documents while the client writes

Only rows that were pushed during the fetch are left out,
because their push causes another event.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6gMvUuzpCZnwmtDXkX

* Describe why pushed rows are left out

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6gMvUuzpCZnwmtDXkX

* Link the pull request in the changelog entry

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]

**File**: `orga/changelog/fix-supabase-late-realtime-event.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX Supabase replication lost a local deletion or update when the realtime event of an older write arrived late. The event reset the local document to the older state, so the next local write ended up in a conflict and was dropped.",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10352",
+            "linkText": "#10352"
+        }
+    ],
+    "priority": 6
+}
```

**File**: `src/plugins/replication-supabase/index.ts` (modified, +52/-10)
```diff
@@ -13,15 +13,17 @@ import {
     RxReplicationWriteToMasterRow,
     WithDeleted
 } from '../../types/index';
-import { Subject } from 'rxjs';
+import { Subject, filter, firstValueFrom } from 'rxjs';
 import {
     DEFAULT_DELETED_FIELD,
     DEFAULT_MODIFIED_FIELD,
     POSTGRES_INSERT_CONFLICT_CODE,
     addDocEqualityToQuery,
     quotePostgrestFilterValue
 } from './helper.ts';
-import { ensureNotFalsy, flatClone, lastOfArray } from '../utils/index.ts';
+import { PROMISE_RESOLVE_VOID, ensureNotFalsy, flatClone, lastOfArray } from '../utils/index.ts';
+
+const EVENT_FETCH_BATCH_SIZE = 50;
 
 
 
@@ -68,6 +70,7 @@ export function replicateSupabase<RxDocType>(
 
     const pullStream$: Subject<RxReplicationPullStreamItem<RxDocType, SupabaseCheckpoint>> = new Subject();
     let replicationPrimitivesPull: ReplicationPullOptions<RxDocType, SupabaseCheckpoint> | undefined;
+    let pushedDuringFetch: Set<string> | undefined;
 
 
     function docToRow(doc: WithDeleted<RxDocType>): Record<string, any> {
@@ -274,6 +277,7 @@ export function replicateSupabase<RxDocType>(
                 })
             );
 
+            rows.forEach(row => pushedDuringFetch?.add((row.newDocumentState as any)[primaryPath]));
             return conflicts;
         }
     } : undefined;
@@ -289,6 +293,44 @@ export function replicateSupabase<RxDocType>(
         options.autoStart
     );
 
+    /**
+     * The row of a realtime event can be older than the last push of this client,
+     * so only the id is taken from the event and the current row is fetched.
+     * Rows that were pushed in the meantime are left out,
+     * because the push returns their conflict or causes another event.
+     */
+    const openEvents = new Map<string, SupabaseCheckpoint>();
+    let eventQueue = PROMISE_RESOLVE_VOID;
+    async function processOpenEvents(): Promise<void> {
+        const events = Array.from(openEvents.values()).slice(0, EVENT_FETCH_BATCH_SIZE);
+        const checkpoint = lastOfArray(events);
+        if (!checkpoint) {
+            return;
+        }
+        events.forEach(event => openEvents.delete(event.id));
+
+        const upstreamActive$ = ensureNotFalsy(replicationState.internalReplicationState).events.active.up;
+        const quotedIds = events.map(event => quotePostgrestFilterValue(event.id));
+        const pushedIds = pushedDuringFetch = new Set<string>();
+        const { data, error } = await options.client
+            .from(options.tableName)
+            .select('*')
+            .filter(primaryPath, 'in', '(' + quotedIds.join(',') + ')');
+        if (error) {
+            throw error;
+        }
+        while (upstreamActive$.getValue()) {
+            await firstValueFrom(upstreamActive$.pipe(filter(active => !active)));
+        }
+
+        pullStream$.next({
+            checkpoint,
+            documents: data
+                .filter((row: any) => !pushedIds.has(row[primaryPath]))
+                .map((row: any) => rowToDoc(row))
+        });
+    }
+
     /**
      * Subscribe to changes for the pull.stream$
      */
@@ -323,15 +365,15 @@ export function replicateSupabase<RxDocType>(
                             return;
                         }
 
-                        const row = payload.new;
-                        const doc = rowToDoc(row);
-                        pullStream$.next({
-                            checkpoint: {
-                                id: (doc as any)[primaryPath],
-                                modified: (row as any)[modifiedField]
-                            },
-                            documents: [doc as any],
+                        const id = payload.new[primaryPath];
+                        openEvents.delete(id);
+                        openEvents.set(id, {
+                            id,
+                            modified: payload.new[modifiedField]
                         });
+                        eventQueue = eventQueue
+                            .then(() => processOpenEvents())
+                            .catch(() => pullStream$.next('RESYNC'));
                     }
                 )
                 .subscribe((status: string) => {
```

**File**: `test/replication-supabase.test.ts` (modified, +109/-1)
```diff
@@ -8,7 +8,8 @@ import {
     WithDeleted
 } from '../plugins/core/index.mjs';
 import {
-    lastOfArray
+    lastOfArray,
+    promiseWait
 } from '../plugins/utils/index.mjs';
 
 import {
@@ -357,6 +358,77 @@ describe('replication-supabase.test.ts', function () {
 
             await collection.database.remove();
         });
+        it('should not lose a deletion when the realtime event of an older write arrives late', async () => {
+            await cleanUpServer();
+            const docId = 'late-event';
+            let observerSubscribed = false;
+            const insertEventReceived = new Promise<void>(res => {
+                supabase
+                    .channel('late-event-observer')
+                    .on(
+                        'postgres_changes',
+                        { event: 'INSERT', schema: 'public', table: tableName, filter: primaryPath + '=eq.' + docId },
+                        () => res()
+                    )
+                    .subscribe((status: string) => observerSubscribed = status === 'SUBSCRIBED');
+            });
+            await waitUntil(() => observerSubscribed);
+
+            /**
+             * On a slow connection, the response of the insert
+             * arrives after its realtime event.
+             */
+            let insertSent = false;
+            const slowClient = createClient(SUPABASE_URL, SUPABASE_TOKEN, {
+                global: {
+                    fetch: async (input, init) => {
+                        const response = await fetch(input, init);
+                        if (init?.method === 'POST') {
+                            insertSent = true;
+                            await insertEventReceived;
+                            await promiseWait(200);
+                        }
+                        return response;
+                    }
+                }
+            });
+
+            const collection = await humansCollection.createPrimary(0, undefined, false);
+            const replicationState = replicateSupabase<TestDocType>({
+                tableName,
+                client: slowClient,
+                replicationIdentifier: randomToken(10),
+                collection: collection as any,
+                pull: { batchSize },
+                push: { batchSize }
+            });
+            ensureReplicationHasNoErrors(replicationState);
+            await replicationState.awaitInitialReplication();
+            const firstNames: string[] = [];
+            collection.findOne(docId).$.subscribe(d => d && firstNames.push(d.firstName));
+
+            const doc = await collection.insert(schemaObjects.humanData(docId, 1, 'first'));
+            await waitUntil(() => insertSent);
+            await doc.incrementalPatch({ firstName: 'updated' });
+            await replicationState.awaitInSync();
+            await promiseWait(20);
+            await doc.getLatest().remove();
+            await replicationState.awaitInSync();
+
+            const serverState = await getServerState();
+            assert.strictEqual(serverState.length, 1);
+            assert.strictEqual(serverState[0]._deleted, true, 'must have deleted the doc on the server');
+            assert.strictEqual(await collection.findOne(docId).exec(), null);
+            assert.deepStrictEqual(
+                firstNames.slice(firstNames.indexOf('updated')).filter(name => name !== 'updated'),
+                [],
+                'must not go back to the older state'
+            );
+
+            await collection.database.remove();
+            await slowClient.removeAllChannels();
+            await supabase.removeAllChannels();
+        });
     });
     describe('conflict handling', () => {
         it('INSERT: should keep the master state as default conflict handler', async () => {
@@ -433,6 +505,42 @@ describe('replication-supabase.test.ts', function () {
 
             await collection.database.close();
         });
+        it('should pull remote changes while the client keeps writing to another document', async () => {
+            await cleanUpServer();
+            const slowClient = createClient(SUPABASE_URL, SUPABASE_TOKEN, {
+                global: {
+                    fetch: async (input, init) => {
+                        const response = await fetch(input, init);
+                        await promiseWait(100);
+                        return response;
+                    }
+                }
+            });
+            const collection = await humansCollection.createPrimary(0, undefined, false);
+            const replicationState = replicateSupabase<TestDocType>({
+                tableName,
+                client: slowClient,
+                replicationIdentifier: randomToken(10),
+                collection: collection as any,
+                pull: { batchSize },
+                push: { batchSize }
+            });
+            ensureReplicationHasNoErrors(replicationState);
+            const doc = await collection.inser
```

#### Recent Merged Pull Requests:
- **PR #10355** (2026-12-23): Release: wait for the npm registry before notifying rxdb-server (@pubkey)
- **PR #10354** (2026-12-23): Update dependency ws to v8.23.3 (@renovate[bot])
- **PR #10353** (2026-12-23): Update dependency vite to v8.4.4 (@renovate[bot])
- **PR #10352** (2026-12-23): FIX Supabase replication lost a local deletion when an older realtime event arrived late (@pubkey)
- **PR #10351** (2026-12-23): Flip gradient of the recommended badge on the pricing tiers (@pubkey)
- **PR #10350** (2026-12-23): Docs: add article about monitoring RxDB with Sentry (@pubkey)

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

## X. Google Drive and OneDrive replication with the real APIs (google-drive-mock 1.3.

**RULE**:
When implementing operations in `config/karma.replication-google-drive.conf.cjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pubkey/rxdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cf21be1d`: Google Drive and OneDrive replication with the real APIs (google-drive-mock 1.3.1, microsoft-onedrive-mock 1.1.0). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `config/karma.replication-google-drive.conf.cjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
const baseConfig = require('./karma.conf.cjs');

/**
 * Runs test/replication-google-drive.test.ts in browsers.
 * Some behavior only exists in browsers, for example the HTTP cache
 * that revalidates repeated downloads with If-None-Match.
 * The google-drive-mock server cannot run inside the browser,
 * so it is started here on a fixed port.
 */
module.exports = async function (config) {
    await baseConfig(config);

    const {
        GOOGLE_DRIVE_MOCK_BROWSER_PORT,
        startGoogleDriveMockServer
    } = await import('../test_tmp/helper/google-drive-mock-server.js');
    startGoogleDriveMockServer(GOOGLE_DRIVE_MOCK_BROWSER_PORT);

    const testFile = '../test_tmp/replication-google-drive.test.js';
    config.set({
        files: [testFile],
        preprocessors: {
            [testFile]: ['webpack', 'sourcemap'],
            [config.webpack.output.path + '/**/*.js']: ['sourcemap']
        },
        /**
         * Chromium refuses to start its sandbox when it runs as root,
         * for example inside of a container.
         */
        customLaunchers: {
            ChromeHeadlessNoSandbox: {
                base: 'ChromeHeadless',
                flags: ['--no-sandbox'
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cf21be1d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
