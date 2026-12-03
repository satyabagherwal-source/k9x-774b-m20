# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: pubkey-rxdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pubkey-rxdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T20:26:12.594Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pubkey-rxdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pubkey-rxdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T20:26:12.594Z`  
> **Learning ID**: `LEARN-EVO-pubkey-rxdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pubkey-rxdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pubkey-rxdb-learnings.md`  
> **Source**: github ([https://github.com/pubkey/rxdb](https://github.com/pubkey/rxdb))  
> **Source Version**: `22976b87`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T20:26:00.282Z  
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
> **Harvest Timestamp**: 2026-12-03T20:26:00.277Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pubkey/rxdb`
- **Description**: The local-first database that runs on every JS runtime and replicates with your existing backend - no vendor, no lock-in - https://rxdb.info/
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 23452 stars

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
const { getRxStorageIpcRenderer } = require('../../plugins/electron');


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

    if (
        !newDocument._attachments ||
        (
            originalDocument &&
            !originalDocument._attachments
        )
    ) {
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

export function metaFileLocation(options: BackupOptions): string {
    return path.join(
        options.directory,
        'backup_meta.json'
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
    if (/^(con|prn|aux|nul|com\d|lpt\d)(\.|$)/i.test(ret)) {
        ret = escapeFileNameChar(ret[0]) + ret.slice(1);
    }
    return ret;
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
- **Issue #9951** (2026-12-03): **Run the unit tests inside of a real electron app with the IPC storage**
  *Symptoms*: ## This PR contains: - IMPROVED TESTS - A BUGFIX  ## Describe the problem you have without this PR  The Electron IPC storage was only covered by the small example app test, the unit test suite never ran against it.  Runs the normal unit test suite (`test/unit.test.ts`) inside of a real Electron app with the Electron IPC storage, and adds a CI job for it.  - `npm run test:electron` transpiles, bundles the tests with the karma webpack config, and starts Electron (`test/electron/run.mjs`). - The main process (`test/electron/main.mjs`) exposes a memory storage with `exposeIpcMainRxStorage()`, starts the test servers, and opens a `BrowserWindow`. - The renderer runs mocha with the new `electron-ipc` test storage (`getRxStorageIpcRenderer()` in `test/unit/config.ts`). It has no node integration, the preload script only passes the `ipcRenderer`. - The mocha output is forwarded to the terminal and the Electron process exits with a non-zero code when a test fails. - New CI job `storage-electron-ipc` in `main.yml` that runs it under xvfb.  ## Bug found by the new test run  Attachments did not work with the Electron IPC storage. The Electron IPC cannot transfer `Blob` objects, so the attachment data arrived as an empty object (`TypeError: blob.text is not a function`). The plugin now sends the data as `ArrayBuffer` and converts it back to a `Blob` on the other side, similar to what the websocket remote storage does with base64. Messages without a `Blob` are still sent synchronously.  ##

- **Issue #9950** (2026-12-03): **FIX backup plugin wrote the meta file in parallel for multiple collections
**
  *Symptoms*: ## This PR contains: - A bug fix with a test case  ## Describe the problem you have without this PR  `RxBackupState._persistOnce()` processes all collections in a `Promise.all()`. Each collection called `setMeta()` at the end of its own loop. So `backup_meta.json` was written by parallel `fs.writeFile()` calls on the same file, which [Node.js documents as unsafe](https://nodejs.org/api/fs.html#fspromiseswritefilefile-data-options).  When two of these writes overlap and have different lengths, the file can end up with mixed content that is not valid JSON. With 12 collections, the file was corrupted in round 102 of a stress loop; it ended with extra `}}`. After that, `getMeta()` throws in `JSON.parse()` on every later run, so the backup stays broken until the file is fixed by hand.  The parallel writes had a second effect. One collection could store the checkpoint of another collection whose batch was not yet written to disk.  The fix writes the meta file once, after all collections are processed.  The test delays the writes to the meta file. This makes parallel writes overlap every time, so the test does not depend on timing. It then asserts that only one meta write runs at a time and that the stored file contains both collections. It fails without the fix (`2 !== 1`) and passes with it.  ## Todos - [x] Tests - [x] Changelog  ## Assisted by Yes, Claude Code  --- _Generated by [Claude Code](https://claude.ai/code)_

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

### Incident Patch 1: `5f87a9ad` (2026-12-03)
**Commit Message**: FIX MongoDB replication never ended the session it started for each push (#9936)

* FIX MongoDB replication started a new session on every push and never ended it

The push handler called mongoClient.startSession() for each push and never
called endSession(), so every push left a ClientSession in the driver and a
logical session on the server, and a transaction of a failed push was never
aborted. The session is now ended in a finally block.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Add the PR link to the changelog entry

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `orga/changelog/mongodb-replication-end-push-session.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX MongoDB replication never ended the `ClientSession` of a push, so each push left an open session on the client and on the server",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/9936",
+            "linkText": "#9936"
+        }
+    ],
+    "priority": 4
+}
```

**File**: `src/plugins/replication-mongodb/index.ts` (modified, +116/-112)
```diff
@@ -109,133 +109,137 @@ export function replicateMongoDB<RxDocType>(options: SyncOptionsMongoDB<RxDocTyp
             ) {
                 const conflicts: WithDeleted<RxDocType>[] = [];
                 const session: ClientSession = mongoClient.startSession();
-                session.startTransaction(options.mongodb.pushTransactionOptions);
-                const ids = rows.map(row => (row.newDocumentState as any)[primaryPath]);
-                const currentDocsArray = await mongoCollection.find(
-                    { [primaryPath]: { $in: ids } },
-                    { session }
-                ).toArray();
-                const currentDocsMap = new Map<any, any>();
-                currentDocsArray.forEach((doc: any) => {
-                    currentDocsMap.set(doc[primaryPath], doc);
-                });
-                let promises: Promise<any>[] = [];
-                rows.forEach(row => {
-                    const toMongoDoc = rxdbDocToMongo(row.newDocumentState as any);
-                    const docId = (row.newDocumentState as any)[primaryPath];
-                    const current = currentDocsMap.get(docId);
-                    const remoteDocState: WithDeleted<RxDocType> | undefined = current ? mongodbDocToRxDB(primaryPath, current) : undefined;
+                try {
+                    session.startTransaction(options.mongodb.pushTransactionOptions);
+                    const ids = rows.map(row => (row.newDocumentState as any)[primaryPath]);
+                    const currentDocsArray = await mongoCollection.find(
+                        { [primaryPath]: { $in: ids } },
+                        { session }
+                    ).toArray();
+                    const currentDocsMap = new Map<any, any>();
+                    currentDocsArray.forEach((doc: any) => {
+                        currentDocsMap.set(doc[primaryPath], doc);
+                    });
+                    let promises: Promise<any>[] = [];
+                    rows.forEach(row => {
+                        const toMongoDoc = rxdbDocToMongo(row.newDocumentState as any);
+                        const docId = (row.newDocumentState as any)[primaryPath];
+                        const current = currentDocsMap.get(docId);
+                        const remoteDocState: WithDeleted<RxDocType> | undefined = current ? mongodbDocToRxDB(primaryPath, current) : undefined;
 
-                    /**
-                     * We do not want to require a deleted-flag or any RxDB specific stuff on the RxDB side.
-                     * So for deletes we have to hack around this.
-                     */
-                    let assumedMaster = row.assumedMasterState;
-                    if (row.newDocumentState._deleted) {
-                        if (remoteDocState) {
-                            if (!assumedMaster) {
-                                // remote exists but not assumed -> conflict
-                                conflicts.push(remoteDocState);
-                            } else if (assumedMaster._deleted) {
-                                // remote exists but assumed as deleted -> conflict
-                                conflicts.push(remoteDocState);
-                            } else {
-                                // remote exists and assumed to exist -> check for normal conflict or do the deletion-write
-                                if (options.collection.conflictHandler.isEqual(remoteDocState, assumedMaster, 'mongodb-pull-equal-check-deleted') === false) {
-                                    // conflict
-                                    conflicts.push(remoteDocState);
-                                } else {
-                                    promises.push(
-                                        mongoCollection.deleteOne(
-                                            {
-                                                [primaryPath]: docId
-                                            },
-                                            {
-                                                session
-                                            }
-                                        )
-                                    );
-                                }
-
-                            }
-                        } else {
-                            if (!assumedMaster) {
-                                // no remote and no assumed master -> insertion of deleted -> do nothing
-                            } else if (assumedMaster._deleted) {
-                                // no remote and assumed master also deleted -> insertion of deleted -> do nothing
-                            }
-                        }
-                    } else {
                         /**
-                         * Non-deleted are handled normally like in every other
-                         * of the replication plugins.
+                         * We do not want to require a deleted-flag or any RxDB specific stu
```

**File**: `test/replication-mongodb.test.ts` (modified, +37/-0)
```diff
@@ -26,6 +26,7 @@ import { RxDBDevModePlugin } from '../plugins/dev-mode/index.mjs';
 
 import {
     Collection as MongoCollection,
+    CommandStartedEvent,
     MongoClient,
     WithId
 } from 'mongodb';
@@ -495,6 +496,42 @@ describe('replication-mongodb.test.ts', function () {
             await stopProxy(proxy);
         });
     });
+    describe('sessions', () => {
+        it('should not leave a session open for each push', async () => {
+            await cleanUpServer();
+            const collection = await humansCollection.create(0);
+            const replicationState = replicateMongoDB<TestDocType>({
+                mongodb: {
+                    collectionName: mongoCollectionName,
+                    connection: mongoConnectionString + '&monitorCommands=true',
+                    databaseName: mongoDatabaseName
+                },
+                replicationIdentifier: randomToken(10),
+                collection,
+                push: {
+                    batchSize
+                }
+            });
+            ensureReplicationHasNoErrors(replicationState);
+            const commitSessionIds = new Set<string>();
+            replicationState.mongoClient.on('commandStarted', (event: CommandStartedEvent) => {
+                if (event.commandName === 'commitTransaction') {
+                    commitSessionIds.add(event.command.lsid.id.toString('hex'));
+                }
+            });
+
+            const pushAmount = 6;
+            for (let i = 0; i < pushAmount; i++) {
+                await collection.insert(schemaObjects.humanData());
+                await replicationState.awaitInSync();
+            }
+            assert.strictEqual((await getServerState()).length, pushAmount);
+            assert.strictEqual(commitSessionIds.size, 1, 'must reuse the session of the previous push');
+
+            await replicationState.cancel();
+            await collection.database.remove();
+        });
+    });
     describe('conflict handling', () => {
         it('conflict on delete', async () => {
             await cleanUpServer();
```

---

### Incident Patch 2: `0c91a94a` (2026-12-03)
**Commit Message**: FIX MongoDB replication pull hung forever after the connection to the server was lost (#9938)

* FIX MongoDB replication pull hung forever after the connection to the server was lost

getDocsSinceChangestreamCheckpoint() wrapped an async function in
new Promise() and relied on changeStream.on('error'). In iterator mode
(tryNext()) the driver throws instead of emitting 'error', so the rejection was
unhandled and the pull promise never settled: no RC_PULL error, no retry. It is
now a plain async function that closes the change stream in a finally block.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Add the PR link to the changelog entry

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Fix the type of the proxy port in the connection loss test

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `orga/changelog/mongodb-replication-pull-hang-on-connection-loss.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX MongoDB replication stopped pulling forever when the connection to the server was lost during a pull, instead of emitting the error and retrying",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/9938",
+            "linkText": "#9938"
+        }
+    ],
+    "priority": 5
+}
```

**File**: `src/plugins/replication-mongodb/mongodb-checkpoint.ts` (modified, +9/-13)
```diff
@@ -34,7 +34,7 @@ export async function getDocsSinceChangestreamCheckpoint<MongoDocType>(
     resumeToken: MongoDBChangeStreamResumeToken,
     limit: number
 ): Promise<{ docs: WithDeleted<MongoDocType>[], nextToken: MongoDBChangeStreamResumeToken }> {
-    const resultByDocId = new Map<string, Promise<WithDeleted<MongoDocType>>>();
+    const resultByDocId = new Map<string, () => Promise<WithDeleted<MongoDocType>>>();
     const changeStream = mongoCollection.watch(
         [],
         {
@@ -52,11 +52,7 @@ export async function getDocsSinceChangestreamCheckpoint<MongoDocType>(
      */
     let nextToken = resumeToken;
 
-    return new Promise(async (res, rej) => {
-        changeStream.on('error', (err: any) => {
-            rej(err);
-        });
-
+    try {
         while (resultByDocId.size < limit) {
             const change = await changeStream.tryNext();
             if (change) {
@@ -70,13 +66,13 @@ export async function getDocsSinceChangestreamCheckpoint<MongoDocType>(
                     );
                     const beforeDoc = mongodbDocToRxDB(primaryPath, beforeDocMongo as any);
                     beforeDoc._deleted = true;
-                    resultByDocId.set(docId, Promise.resolve(beforeDoc as any));
+                    resultByDocId.set(docId, () => Promise.resolve(beforeDoc as any));
                 } else if (
                     change.operationType === 'insert' ||
                     change.operationType === 'update' ||
                     change.operationType === 'replace'
                 ) {
-                    resultByDocId.set(docId, mongoCollection.findOne({ _id: docId }).then((doc: any) => {
+                    resultByDocId.set(docId, () => mongoCollection.findOne({ _id: docId }).then((doc: any) => {
                         if (doc) {
                             return mongodbDocToRxDB(primaryPath, doc);
                         } else {
@@ -94,12 +90,12 @@ export async function getDocsSinceChangestreamCheckpoint<MongoDocType>(
                 break;
             }
         }
+    } finally {
+        await changeStream.close();
+    }
 
-        changeStream.close();
-
-        const docs = await Promise.all(Array.from(resultByDocId.values()));
-        res({ docs, nextToken: nextToken as any });
-    });
+    const docs = await Promise.all(Array.from(resultByDocId.values()).map(getDoc => getDoc()));
+    return { docs, nextToken: nextToken as any };
 }
 
 export async function getDocsSinceDocumentCheckpoint<MongoDocType>(
```

**File**: `test/replication-mongodb.test.ts` (modified, +66/-1)
```diff
@@ -40,7 +40,7 @@ import {
     iterateCheckpoint
 } from '../plugins/replication-mongodb/index.mjs';
 import config from './unit/config.ts';
-import { randomString, waitUntil } from 'async-test-util';
+import { randomString, wait, waitUntil } from 'async-test-util';
 import { MONGO_OPTIONS_DRIVER_INFO } from '../plugins/storage-mongodb/index.mjs';
 import { MongoDBCheckpointIterationState } from '../src/plugins/replication-mongodb/index.ts';
 import { replicateRxCollection } from '../plugins/replication/index.mjs';
@@ -412,6 +412,71 @@ describe('replication-mongodb.test.ts', function () {
             await collection.database.remove();
         });
     });
+    describe('connection loss', () => {
+        it('should continue pulling after the connection to the server was lost and is back again', async () => {
+            await cleanUpServer();
+            const net = await import('node:net');
+            let proxyPort = 0;
+            let sockets: any[] = [];
+            function startProxy(): Promise<any> {
+                const server = net.createServer((client: any) => {
+                    const upstream = net.connect(27017, '127.0.0.1');
+                    sockets.push(client, upstream);
+                    client.on('error', () => { });
+                    upstream.on('error', () => { });
+                    client.pipe(upstream);
+                    upstream.pipe(client);
+                });
+                return new Promise(res => server.listen(proxyPort, '127.0.0.1', () => {
+                    proxyPort = (server.address() as { port: number; }).port;
+                    res(server);
+                }));
+            }
+            async function stopProxy(server: any) {
+                const closed = new Promise(res => server.close(res));
+                sockets.forEach(socket => socket.destroy());
+                sockets = [];
+                await closed;
+            }
+
+            let proxy = await startProxy();
+            const collection = await humansCollection.create(0);
+            const replicationState = replicateMongoDB({
+                mongodb: {
+                    collectionName: mongoCollectionName,
+                    connection: 'mongodb://127.0.0.1:' + proxyPort + '/?directConnection=true&serverSelectionTimeoutMS=500',
+                    databaseName: mongoDatabaseName
+                },
+                replicationIdentifier: randomToken(10),
+                collection,
+                retryTime: 100,
+                pull: {
+                    batchSize
+                }
+            });
+            await insertDocument({ passportId: 'before-loss', firstName: 'a', lastName: 'a' });
+            await replicationState.awaitInSync();
+
+            // connection loss
+            await stopProxy(proxy);
+            await insertDocument({ passportId: 'while-offline', firstName: 'a', lastName: 'a' });
+            replicationState.reSync();
+            await wait(1500);
+
+            // connection is back
+            proxy = await startProxy();
+            await insertDocument({ passportId: 'after-loss', firstName: 'a', lastName: 'a' });
+            await waitUntil(async () => {
+                replicationState.reSync();
+                const docs = await collection.find().exec();
+                return docs.length === 3;
+            }, 10000, 200);
+
+            await replicationState.cancel();
+            await collection.database.close();
+            await stopProxy(proxy);
+        });
+    });
     describe('conflict handling', () => {
         it('conflict on delete', async () => {
             await cleanUpServer();
```

---

### Incident Patch 3: `242856f3` (2026-12-02)
**Commit Message**: FIX remote WebSocket storage crashed when its client options contained headers (#9931)

* FIX remote WebSocket storage crashed when its client options contained headers

getRxStorageRemoteWebsocket() passed its whole options object to
createWebSocketClient(). With headers set (allowed by the ClientOptions type),
the client's onopen built a replication auth message and read
options.collection.name, which does not exist for the remote storage. Only the
url is passed now.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Add the PR link to the changelog entry

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `orga/changelog/fix-remote-websocket-storage-headers-crash.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX the remote WebSocket storage crashed with an uncaught `TypeError` when the client options of `getRxStorageRemoteWebsocket()` contained `headers`, because the auth message of the WebSocket replication was sent and it read the name of a collection that does not exist there.",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/9931",
+            "linkText": "#9931"
+        }
+    ],
+    "priority": 4
+}
```

**File**: `src/plugins/storage-remote-websocket/index.ts` (modified, +1/-1)
```diff
@@ -205,7 +205,7 @@ export function getRxStorageRemoteWebsocket(
         mode: options.mode,
         async messageChannelCreator() {
             const messages$ = new Subject<MessageFromRemote>();
-            const websocketClient = await createWebSocketClient(options as any);
+            const websocketClient = await createWebSocketClient({ url: options.url } as any);
             websocketClient.message$.subscribe((msg: any) => {
                 void deserializeBlobsFromWs(msg)
                     .then(deserialized => {
```

**File**: `test/unit/rx-storage-remote.test.ts` (modified, +30/-0)
```diff
@@ -391,6 +391,36 @@ describe('rx-storage-remote.test.ts', () => {
             await server.serverState.close();
         });
     });
+    describe('websocket client options', () => {
+        it('should not crash when the websocket client options contain headers', async () => {
+            const port = await nextPort();
+            const server = startRxStorageRemoteWebsocketServer({
+                port,
+                storage: config.storage.getStorage()
+            });
+            const database = await createRxDatabase({
+                name: randomToken(10),
+                storage: wrappedValidateAjvStorage({
+                    storage: getRxStorageRemoteWebsocket({
+                        url: 'ws://localhost:' + port,
+                        headers: {
+                            authorization: 'Bearer foobar'
+                        }
+                    })
+                })
+            });
+            await database.addCollections({
+                humans: {
+                    schema: schemas.human
+                }
+            });
+            await database.humans.insert(schemaObjects.humanData());
+            const docs = await database.humans.find().exec();
+            assert.strictEqual(docs.length, 1);
+            await database.close();
+            await server.serverState.close();
+        });
+    });
     describe('electron storages with different keys', () => {
         type IpcListener = (event: any, message: any) => void;
         function getInProcessIpc() {
```

#### Recent Merged Pull Requests:
- **PR #9951** (2026-12-03): Run the unit tests inside of a real electron app with the IPC storage (@pubkey)
- **PR #9950** (2026-12-03): FIX backup plugin wrote the meta file in parallel for multiple collections
 (@pubkey)
- **PR #9949** (2026-12-03): FIX RxDatabase.importJSON() threw synchronously instead of rejecting
 (@pubkey)
- **PR #9948** (2026-12-03): FIX the JD2 error of importJSON() had a Promise as own schema hash
 (@pubkey)
- **PR #9947** (2026-12-03): FIX RxState.set() kept the changes of a throwing modifier in a batched write
 (@pubkey)
- **PR #9945** (2026-12-03): FIX attachments-compression compressed the attachment data twice when a removed document was inserted again
 (@pubkey)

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

## X. MongoDB replication never ended the session it started for each push

**RULE**:
When implementing operations in `orga/changelog/mongodb-replication-end-push-session.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pubkey/rxdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5f87a9ad`: MongoDB replication never ended the session it started for each push. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `orga/changelog/mongodb-replication-end-push-session.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
{
    "$schema": "./schema.json",
    "text": "FIX MongoDB replication never ended the `ClientSession` of a push, so each push left an open session on the client and on the server",
    "links": [
        {
            "url": "https://github.com/pubkey/rxdb/pull/9936",
            "linkText": "#9936"
        }
    ],
    "priority": 4
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5f87a9ad` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
