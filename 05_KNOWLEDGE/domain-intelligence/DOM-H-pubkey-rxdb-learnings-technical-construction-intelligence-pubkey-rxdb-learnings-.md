# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: pubkey-rxdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pubkey-rxdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T16:23:47.981Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pubkey-rxdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pubkey-rxdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T16:23:47.981Z`  
> **Learning ID**: `LEARN-EVO-pubkey-rxdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pubkey-rxdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pubkey-rxdb-learnings.md`  
> **Source**: github ([https://github.com/pubkey/rxdb](https://github.com/pubkey/rxdb))  
> **Source Version**: `d5356fd8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T16:23:40.747Z  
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
> **Harvest Timestamp**: 2026-12-11T16:23:40.742Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pubkey/rxdb`
- **Description**: The local-first database that runs on every JS runtime and replicates with your existing backend - no vendor, no lock-in - https://rxdb.info/
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 23455 stars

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
  int target_length = ::WideCharToMultiByte(
      CP_UTF8, WC_ERR_INVALID_CHARS, utf16_string,
      -1, nullptr, 0, nullptr, nullptr);
  std::string utf8_string;
  if (target_length == 0 || target_length > utf8_string.max_size()) {
    return utf8_string;
  }
  utf8_string.resize(target_length);
  int converted_length = ::WideCharToMultiByte(
      CP_UTF8, WC_ERR_INVALID_CHARS, utf16_string,
      -1, utf8_string.data(),
      target_length, nullptr, nullptr);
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
- **Issue #10183** (2026-12-11): **Fix master CI: flaky appwrite batchSize test and out-of-order FoundationDB bulkWrite()**
  *Symptoms*: ## This PR contains: Fixes for the two jobs that failed on master in run 48805563351 (head f159729293):  1. **storage-mongodb**: `replicateAppwrite() must use the push.batchSize and push.modifier options` failed with `[1,1]` instead of `[1,1,1]`. 2. **storage-foundationdb**: `attachments-compression.test.ts` (gzip) `must not reorder bulkWrite() calls so that getChangedDocumentsSince() does not miss a document` got `['b']` instead of `['a','b']`.  ## Describe the problem you have without this PR  ### 1. appwrite test (test-only, flaky test data) The test docs come from `humanWithTimestampData()`, which sets `age: randomNumber(1, 100)`. The test then patches all docs to `age: 99`. In about 3% of runs a doc already has `age: 99`, so the patch does not change its data, `persistToMaster` correctly skips it, and only 2 push calls happen. This is not an RxDB bug. The test now patches to `999` and keeps the exact `deepStrictEqual(listedIdAmounts, [1, 1, 1])`, so it still fails with `[3]` when `push.batchSize` is dropped.  (The first commit relaxed the assertion; the second commit replaces that with the deterministic data and restores the exact assertion. Please squash-merge.)  ### 2. FoundationDB RxStorage (src fix) `bulkWrite()` awaits `att.data.arrayBuffer()` for new attachments **before** it opens its transaction. Since #10133 the attachments-compression wrapper passes writes down in call order, but two concurrent `bulkWrite()` calls then run as two independent FDB transactions: w

- **Issue #10182** (2026-12-11): **Close the renderer message channel in the destroyed-renderer test**
  *Symptoms*: ## This PR contains: - A fix for a test that leaked a RemoteMessageChannel. Test-only, no src change.  ## Describe the problem you have without this PR  Since #10172, `last.test.ts` > `ensure all RemoteMessageChannels have been closed` fails on master and on every open PR, for example on the `storage-localstorage` and `storage-remote` jobs:  ``` 1) last.test.ts (remote)    Error: not all RemoteMessageChannels have been closed (1) ```  The leaked channel has the identifier `electron-ipc-renderer|<key>`. It is the renderer-side channel of the new test `should close the storage instances of a destroyed renderer in the main process`. The test simulates a destroyed renderer, so the renderer-side storage instance is never closed. In a real Electron app that channel lives in the renderer process and goes away with it. The in-process mock keeps it alive. `rendererInstance.close()` cannot be used for cleanup because it would wait forever for an answer from the main side, which no longer listens to that renderer. So the test now calls `closeMessageChannel()` on the renderer instance's channel at the end.  ## Test  `init`, `rx-storage-remote` and `last`: - With `test/unit/rx-storage-remote.test.ts` from master, on the memory storage: 26 passing, 1 failing (`not all RemoteMessageChannels have been closed (1)`). - With this change: 30 passing on memory and 42 passing on remote. - Lint and `check-types` pass.   ## Todos - [x] Tests - [x] Changelog  ## Assisted by - YES, CLAUDE CODE  --- _G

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

### Incident Patch 1: `311179ac` (2026-12-11)
**Commit Message**: FIX remote storage exposed from an RxDatabase rewrote the revision of client writes
 (#10138)

* FIX remote storage exposed from an RxDatabase rewrote the revision of client writes

exposeRxStorageRemote({ database }) handed the client the storage instance
from database.storageInstances, which is the RxDB wrapper of the exposed
database. Its bulkWrite() sets _rev and _meta.lwt again with the token and the
time of the server database, while the client RxDatabase had already set them.
The client then kept a revision in its document cache that the storage did not
have, so the next non-incremental write like doc.patch() threw CONFLICT.

getWrappedStorageInstance() now has bulkWriteUnchanged(), the part of its
bulkWrite() that runs the preStorageWrite hooks, database.lockedRun() and the
pendingWrites tracking without changing the rows. The remote storage gives
the client the wrapped instance with bulkWrite replaced by bulkWriteUnchanged,
so every other method, close() and remove() still go through the wrapper.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Add PR link to changelog

Co-Authored-By: Claude Opu

**File**: `orga/changelog/fix-remote-storage-database-mode-revision.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX the remote RxStorage and the remote WebSocket storage stored a different `_rev` and `_meta.lwt` than the client wrote when the remote side was exposed from an `RxDatabase`. The exposed collection rewrote the revision of each write, so `doc.patch()` and other non-incremental writes on the client threw a `CONFLICT` error after the first write of a document",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10138",
+            "linkText": "#10138"
+        }
+    ],
+    "priority": 5
+}
```

**File**: `src/plugins/storage-remote/remote.ts` (modified, +3/-1)
```diff
@@ -85,7 +85,9 @@ export function exposeRxStorageRemote(settings: RxStorageRemoteExposeSettings):
                     existingSchema: storageInstance.schema
                 }));
             }
-            return Promise.resolve(storageInstance);
+            return Promise.resolve(Object.assign({}, storageInstance, {
+                bulkWrite: ensureNotFalsy(storageInstance.bulkWriteUnchanged)
+            }));
         } else {
             throw new Error('no base given');
         }
```

**File**: `src/rx-storage-helper.ts` (modified, +25/-14)
```diff
@@ -571,6 +571,13 @@ export type WrappedRxStorageInstance<RxDocumentType, Internals, InstanceCreation
      * change events, but it always emits them before bulkWrite() resolves.
      */
     pendingWrites?: Set<Promise<unknown>>;
+    /**
+     * Writes the rows to the original storage instance as they are,
+     * without setting a new _rev and _meta.lwt.
+     * Used when the rows already come from another RxDatabase,
+     * like from the client of the remote storage.
+     */
+    bulkWriteUnchanged?: RxStorageInstance<RxDocumentType, Internals, InstanceCreationOptions>['bulkWrite'];
 };
 
 /**
@@ -605,9 +612,26 @@ export function getWrappedStorageInstance<
         return writePromise;
     }
 
+    function bulkWriteUnchanged(
+        rows: BulkWriteRow<RxDocType>[],
+        context: string
+    ) {
+        if (HOOKS.preStorageWrite.length > 0) {
+            runPluginHooks('preStorageWrite', {
+                storageInstance,
+                rows,
+                context
+            });
+        }
+        return trackPendingWrite(database.lockedRun(
+            () => storageInstance.bulkWrite(rows, context)
+        ));
+    }
+
     const ret: WrappedRxStorageInstance<RxDocType, Internals, InstanceCreationOptions> = {
         originalStorageInstance: storageInstance,
         pendingWrites,
+        bulkWriteUnchanged,
         schema: storageInstance.schema,
         internals: storageInstance.internals,
         collectionName: storageInstance.collectionName,
@@ -696,20 +720,7 @@ export function getWrappedStorageInstance<
                 }
             }
 
-            if (HOOKS.preStorageWrite.length > 0) {
-                runPluginHooks('preStorageWrite', {
-                    storageInstance: this.originalStorageInstance,
-                    rows: toStorageWriteRows,
-                    context
-                });
-            }
-
-            const writeResult = await trackPendingWrite(database.lockedRun(
-                () => storageInstance.bulkWrite(
-                    toStorageWriteRows,
-                    context
-                )
-            ));
+            const writeResult = await bulkWriteUnchanged(toStorageWriteRows, context);
 
             /**
              * The RxStorageInstance MUST NOT allow to insert already _deleted documents,
```

**File**: `test/unit/rx-storage-remote.test.ts` (modified, +85/-0)
```diff
@@ -861,6 +861,91 @@ describe('rx-storage-remote.test.ts', () => {
             await dbLocal.close();
             await colServer.database.close();
         });
+        it('should store the revision of the client so that a document can be patched after the insert', async () => {
+            const port = await nextPort();
+            const colServer = await humansCollection.create(0, undefined, false, false, memoryStorageWithValidation);
+            await startRxStorageRemoteWebsocketServer({
+                port,
+                database: colServer.database
+            });
+            const colClient = await humansCollection.create(
+                0, undefined, false, false,
+                wrappedValidateAjvStorage({
+                    storage: getRxStorageRemoteWebsocket({
+                        url: 'ws://localhost:' + port,
+                        mode: 'storage'
+                    })
+                })
+            );
+
+            const doc = await colClient.insert(schemaObjects.humanData('foobar'));
+            const docOnServer = await colServer.findOne('foobar').exec(true);
+            assert.strictEqual(docOnServer.revision, doc.revision);
+
+            const patched = await doc.patch({ firstName: 'Alice' });
+            assert.strictEqual(patched.firstName, 'Alice');
+            const patchedOnServer = await colServer.findOne('foobar').exec(true);
+            assert.strictEqual(patchedOnServer.firstName, 'Alice');
+            assert.strictEqual(patchedOnServer.revision, patched.revision);
+
+            await colClient.database.close();
+            await colServer.database.close();
+        });
+        it('should not let requestIdlePromise() of the exposed RxDatabase resolve while a write of the client is running', async () => {
+            const colServer = await humansCollection.create(
+                0, undefined, false, false,
+                wrappedValidateAjvStorage({
+                    storage: getRxStorageDexie({
+                        indexedDB: fakeIndexedDB,
+                        IDBKeyRange: fakeIDBKeyRange
+                    })
+                })
+            );
+            const toRemote$ = new Subject<MessageToRemote>();
+            const fromRemote$ = new Subject<MessageFromRemote>();
+            const answeredRequestIds = new Set<string>();
+            const checks: Promise<boolean>[] = [];
+            exposeRxStorageRemote({
+                database: colServer.database,
+                messages$: toRemote$,
+                send(msg) {
+                    answeredRequestIds.add(msg.answerTo);
+                    fromRemote$.next(msg);
+                }
+            });
+            const colClient = await humansCollection.create(
+                0, undefined, false, false,
+                wrappedValidateAjvStorage({ storage: getRxStorageRemote({
+                    identifier: 'in-process-' + randomToken(10),
+                    mode: 'storage',
+                    messageChannelCreator: () => Promise.resolve({
+                        messages$: fromRemote$,
+                        send(msg) {
+                            toRemote$.next(msg);
+                            if (msg.method === 'bulkWrite') {
+                                checks.push(
+                                    colServer.database.requestIdlePromise()
+                                        .then(() => answeredRequestIds.has(msg.requestId))
+                                );
+                            }
+                        },
+                        close() {
+                            return Promise.resolve();
+                        }
+                    })
+                }) })
+            );
+
+            await colClient.bulkInsert(
+                new Array(500).fill(0).map(() => schemaObjects.humanData())
+            );
+            const writeDoneBeforeIdle = await Promise.all(checks);
+            assert.ok(writeDoneBeforeIdle.length > 0);
+            assert.ok(writeDoneBeforeIdle.every(done => done));
+
+            await colClient.database.close();
+            await colServer.database.close();
+        });
     });
     describe('mode setting with RemoteMessageChannel reuse', () => {
         const getStorage = (port: number) => wrappedValidateAjvStorage({
```

---

### Incident Patch 2: `cde952c0` (2026-12-11)
**Commit Message**: FIX database.close() never resolved when called during the migration of the replication meta storage (#10154)

* FIX close() hung when the database was closed while the schema migration migrated the replication state

When a collection that was replicated before is migrated, the migration
also migrates the replication meta storage (a connected storage). When the
database was closed during that step, the canceled migration closed its
storage instances while the push batch of its internal replication was still
running:

- migrateStorage() returns early on cancel, and the connected-storage branch
  of migrateOldCollections() then closed the new meta storage directly.
- runStartedMigration() closed all open storage instances in its finally
  block without waiting for the canceled replications, which cancel() waits
  for before it closes them.

The running batch then called findDocumentsById() or bulkWrite() on a closed
storage instance. On the remote storage such a request is never answered, so
cancel() waited forever for the replication queue and database.close() never
resolved. Now both places leave the storage instances to cancel(), or wait
until the canceled replications have finis

**File**: `orga/changelog/fix-migration-close-hangs-with-replication-meta.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX `close()` never resolved on the remote storage when the database was closed while the schema migration migrated the replication state of the collection, because the canceled migration closed its storage instances before the running batch had finished",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10154",
+            "linkText": "#10154"
+        }
+    ],
+    "priority": 3
+}
```

**File**: `src/plugins/migration-schema/rx-migration-state.ts` (modified, +7/-1)
```diff
@@ -115,6 +115,7 @@ export class RxMigrationState {
      */
     public openStorageInstances = new Set<RxStorageInstance<any, any, any>>();
     public canceled: boolean = false;
+    private replicationsStopped: Promise<unknown> = PROMISE_RESOLVE_TRUE;
     private resolveCanceled: () => void = () => { };
     /**
      * Resolves when the migration is canceled,
@@ -274,6 +275,7 @@ export class RxMigrationState {
         } finally {
             this.stopHeartbeat();
             if (this.canceled) {
+                await this.replicationsStopped;
                 await this.closeOpenStorageInstances();
             }
             /**
@@ -432,6 +434,9 @@ export class RxMigrationState {
                         connectedInstance.newStorage,
                         batchSize
                     );
+                    if (this.canceled) {
+                        return;
+                    }
                     this.openStorageInstances.delete(connectedInstance.newStorage);
                     await connectedInstance.newStorage.close();
                 })
@@ -924,7 +929,7 @@ export class RxMigrationState {
         this.stopHeartbeat();
         const interrupted = this.collection.migrationInProgress;
         this.collection.migrationInProgress = false;
-        await Promise.all(
+        this.replicationsStopped = Promise.all(
             Array.from(this.replicationStates.values())
                 .map(async (state) => {
                     await cancelRxStorageReplication(state).catch(() => { });
@@ -947,6 +952,7 @@ export class RxMigrationState {
                     }
                 })
         );
+        await this.replicationsStopped;
         await this.updateStatusQueue.catch(() => { });
 
         /**
```

**File**: `test/unit/migration-schema.test.ts` (modified, +39/-0)
```diff
@@ -4287,6 +4287,45 @@ describe('migration-schema.test.ts', function () {
                 assert.strictEqual(await isSettled(startPromise), true, 'startMigration() must settle');
                 await state.db.close();
 
+                await ensureMigrationContinuesAfterReopen(dbName, storage);
+            });
+            it('must settle close() when the database is closed while the replication state of the collection is migrated', async () => {
+                const dbName = randomToken(10);
+                const storage = config.storage.getStorage();
+                await createClosingTestState(dbName, storage);
+
+                const dbWithReplication = await createRxDatabase({
+                    name: dbName,
+                    storage
+                });
+                await dbWithReplication.addCollections({
+                    items: { schema: schema0 }
+                });
+                const replicationState = replicateRxCollection<any, any>({
+                    collection: dbWithReplication.items,
+                    replicationIdentifier: 'close-during-migration',
+                    live: false,
+                    waitForLeadership: false,
+                    push: {
+                        handler: () => Promise.resolve([])
+                    }
+                });
+                ensureReplicationHasNoErrors(replicationState);
+                await replicationState.awaitInitialReplication();
+                await replicationState.cancel();
+                await dbWithReplication.close();
+
+                const state = await openWithHeldStrategy(dbName, storage);
+                const startPromise = state.db.items.startMigration();
+                startPromise.catch(() => { });
+                await state.started;
+
+                const closePromise = state.db.close();
+                await Promise.race([closePromise, wait(100)]);
+                state.release();
+                assert.strictEqual(await isSettled(closePromise), true, 'close() must settle');
+                assert.strictEqual(await isSettled(startPromise), true, 'startMigration() must settle');
+
                 await ensureMigrationContinuesAfterReopen(dbName, storage);
             });
         });
```

---

### Incident Patch 3: `d5356fd8` (2026-12-11)
**Commit Message**: Fix master CI: flaky appwrite batchSize test and out-of-order FoundationDB bulkWrite() (#10183)

* Make the appwrite push.batchSize test independent of how the push batches are timed

On the mongodb storage the test failed in CI with listedIdAmounts [1, 1]
instead of [1, 1, 1]. The test now checks that every listDocuments()
request asks for exactly one id, which is what push.batchSize: 1 controls,
instead of the exact number of requests.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Fix master CI: deterministic appwrite batchSize test, ordered FoundationDB bulkWrite()

- replicateAppwrite() test: the random test data has age 1..100, so a doc with
  age 99 was not changed by the patch to 99 and not pushed again, which gave
  [1, 1] instead of [1, 1, 1]. Patch to 999 instead.
- FoundationDB RxStorage: bulkWrite() awaits attachment data before its
  transaction, so concurrent calls could commit out of order. Queue the
  writes like the DenoKV and MongoDB storages do.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Link changelo

**File**: `orga/changelog/foundationdb-bulkwrite-order.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX FoundationDB RxStorage could commit a later `bulkWrite()` before an earlier one that had to read attachment data first, so `getChangedDocumentsSince()` could miss a document",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10183",
+            "linkText": "#10183"
+        }
+    ],
+    "priority": 4
+}
```

**File**: `src/plugins/storage-foundationdb/rx-storage-instance-foundationdb.ts` (modified, +11/-1)
```diff
@@ -66,6 +66,7 @@ export class RxStorageInstanceFoundationDB<RxDocType> implements RxStorageInstan
 
     public closed?: Promise<void>;
     private changes$: Subject<EventBulk<RxStorageChangeEvent<RxDocumentData<RxDocType>>, RxStorageDefaultCheckpoint>> = new Subject();
+    private writeQueue: Promise<any> = PROMISE_RESOLVE_VOID;
 
     constructor(
         public readonly storage: RxStorageFoundationDB,
@@ -79,7 +80,16 @@ export class RxStorageInstanceFoundationDB<RxDocType> implements RxStorageInstan
         this.primaryPath = getPrimaryFieldOfPrimaryKey(this.schema.primaryKey);
     }
 
-    async bulkWrite(
+    bulkWrite(
+        documentWrites: BulkWriteRow<RxDocType>[],
+        context: string
+    ): Promise<RxStorageBulkWriteResponse<RxDocType>> {
+        const ret = this.writeQueue.then(() => this._bulkWrite(documentWrites, context));
+        this.writeQueue = ret.catch(() => { });
+        return ret;
+    }
+
+    private async _bulkWrite(
         documentWrites: BulkWriteRow<RxDocType>[],
         context: string
     ): Promise<RxStorageBulkWriteResponse<RxDocType>> {
```

**File**: `test/unit/replication.test.ts` (modified, +2/-2)
```diff
@@ -4918,11 +4918,11 @@ describe('replication.test.ts', () => {
             assert.strictEqual(serverDocs.size, 3);
 
             const localDocs = await localCollection.find().exec();
-            await Promise.all(localDocs.map(doc => doc.incrementalPatch({ age: 99 })));
+            await Promise.all(localDocs.map(doc => doc.incrementalPatch({ age: 999 })));
             await runPush();
 
             const serverDocsArray = Array.from(serverDocs.values());
-            assert.ok(serverDocsArray.every(doc => doc.age === 99 && doc.modified === true));
+            assert.ok(serverDocsArray.every(doc => doc.age === 999 && doc.modified === true));
             assert.deepStrictEqual(listedIdAmounts, [1, 1, 1]);
 
             await localCollection.database.close();
```

#### Recent Merged Pull Requests:
- **PR #10183** (2026-12-11): Fix master CI: flaky appwrite batchSize test and out-of-order FoundationDB bulkWrite() (@pubkey)
- **PR #10182** (2026-12-11): Close the renderer message channel in the destroyed-renderer test (@pubkey)
- **PR #10181** (2026-12-11): FIX schema migration kept closed collections in memory while the database stayed open (@pubkey)
- **PR #10180** (2026-12-11): FIX wrong text in the SC1 error message (@pubkey)
- **PR #10179** (2026-12-11): FIX replicateAppwrite() ignored the push options batchSize, modifier, initialCheckpoint and waitBeforePersist (@pubkey)
- **PR #10178** (2026-12-11): FIX addState() with validate-ajv-standalone threw VD3 (@pubkey)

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

## X. remote storage exposed from an RxDatabase rewrote the revision of client writes

**RULE**:
When implementing operations in `orga/changelog/fix-remote-storage-database-mode-revision.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pubkey/rxdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `311179ac`: remote storage exposed from an RxDatabase rewrote the revision of client writes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `orga/changelog/fix-remote-storage-database-mode-revision.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
{
    "$schema": "./schema.json",
    "text": "FIX the remote RxStorage and the remote WebSocket storage stored a different `_rev` and `_meta.lwt` than the client wrote when the remote side was exposed from an `RxDatabase`. The exposed collection rewrote the revision of each write, so `doc.patch()` and other non-incremental writes on the client threw a `CONFLICT` error after the first write of a document",
    "links": [
        {
            "url": "https://github.com/pubkey/rxdb/pull/10138",
            "linkText": "#10138"
        }
    ],
    "priority": 5
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `311179ac` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
