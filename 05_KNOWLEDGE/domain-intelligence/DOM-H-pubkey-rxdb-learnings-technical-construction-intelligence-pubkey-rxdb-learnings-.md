# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: pubkey-rxdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pubkey-rxdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T11:07:12.750Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pubkey-rxdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pubkey-rxdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T11:07:12.750Z`  
> **Learning ID**: `LEARN-EVO-pubkey-rxdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pubkey-rxdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pubkey-rxdb-learnings.md`  
> **Source**: github ([https://github.com/pubkey/rxdb](https://github.com/pubkey/rxdb))  
> **Source Version**: `c3d9190e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T11:02:05.955Z  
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
> **Harvest Timestamp**: 2026-12-13T11:02:05.840Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pubkey/rxdb`
- **Description**: The local-first database that runs on every JS runtime and replicates with your existing backend - no vendor, no lock-in - https://rxdb.info/
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 23460 stars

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
- **Issue #10208** (2026-12-13): **Update vue monorepo to v3.5.47**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---| | [@vue/compiler-sfc](https://redirect.github.com/vuejs/core/tree/main/packages/compiler-sfc#readme) ([source](https://redirect.github.com/vuejs/core/tree/HEAD/packages/compiler-sfc)) | [`3.5.46` → `3.5.47`](https://renovatebot.com/diffs/npm/@vue%2fcompiler-sfc/3.5.46/3.5.47) | ![age](https://developer.mend.io/api/mc/badges/age/npm/@vue%2fcompiler-sfc/3.5.47?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/@vue%2fcompiler-sfc/3.5.46/3.5.47?slim=true) | | [vue](https://vuejs.org/) ([source](https://redirect.github.com/vuejs/core)) | [`3.5.46` → `3.5.47`](https://renovatebot.com/diffs/npm/vue/3.5.46/3.5.47) | ![age](https://developer.mend.io/api/mc/badges/age/npm/vue/3.5.47?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/vue/3.5.46/3.5.47?slim=true) |  ---  ### Release Notes  <details> <summary>vuejs/core (@&#8203;vue/compiler-sfc)</summary>  ### [`v3.5.47`](https://redirect.github.com/vuejs/core/blob/HEAD/CHANGELOG.md#3547-2026-12-03)  [Compare Source](https://redirect.github.com/vuejs/core/compare/v3.5.46...v3.5.47)  ##### Bug Fixes  - **compiler-core:** keep svg, math and foreignObject as blocks in stable v-for ([#&#8203;15894](https://redirect.github.com/vuejs/core/issues/15894)) ([1fdc438](https://redirect.githu

- **Issue #10207** (2026-12-13): **Update dependency react-native-gesture-handler to v3.5.1**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---| | [react-native-gesture-handler](https://docs.swmansion.com/react-native-gesture-handler/) ([source](https://redirect.github.com/software-mansion/react-native-gesture-handler)) | [`3.5.0` → `3.5.1`](https://renovatebot.com/diffs/npm/react-native-gesture-handler/3.5.0/3.5.1) | ![age](https://developer.mend.io/api/mc/badges/age/npm/react-native-gesture-handler/3.5.1?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/react-native-gesture-handler/3.5.0/3.5.1?slim=true) |  ---  ### Release Notes  <details> <summary>software-mansion/react-native-gesture-handler (react-native-gesture-handler)</summary>  ### [`v3.5.1`](https://redirect.github.com/software-mansion/react-native-gesture-handler/releases/tag/v3.5.1)  [Compare Source](https://redirect.github.com/software-mansion/react-native-gesture-handler/compare/v3.5.0...v3.5.1)  #### 👍 Improvements  - Declare `sideEffects` in package.json by [@&#8203;retyui](https://redirect.github.com/retyui) in [#&#8203;4675](https://redirect.github.com/software-mansion/react-native-gesture-handler/pull/4675) - Warn when a `Native` gesture wraps RNGH component by [@&#8203;m-bert](https://redirect.github.com/m-bert) in [#&#8203;4696](https://redirect.github.com/software-mansion/react-native-gesture-handler/pull/4696)  #### 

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

### Incident Patch 1: `851e37b0` (2026-12-12)
**Commit Message**: FIX unhandled rejections when Google Drive or OneDrive signaling messages cannot be sent (#10191)

* FIX unhandled rejections in Google Drive and OneDrive signaling

SignalingState sent the "exist" message in its constructor and the
WebRTC signal messages in the peer "signal" handler without handling
a failed request. When the drive API is not reachable, for example
while the network is down, each of these sends caused an unhandled
promise rejection, which crashes Node.js and Electron by default.

The failed sends are now ignored, the same as the read loop,
cleanupOldSignalingMessages() and the resync message of notifyPeers()
already do. Signaling is best effort: the next read or resync message
creates the peer connection again.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Link changelog entry to #10191

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `orga/changelog/fix-google-drive-onedrive-signaling-unhandled-rejection.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX Google Drive and OneDrive replication caused unhandled promise rejections that crash Node.js and Electron when a WebRTC signaling message could not be sent, for example while the network is down",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10191",
+            "linkText": "#10191"
+        }
+    ],
+    "priority": 5
+}
```

**File**: `src/plugins/replication-google-drive/signaling.ts` (modified, +3/-3)
```diff
@@ -99,7 +99,7 @@ export class SignalingState {
         ).catch(() => { });
 
         // Send "i exist" message
-        this.sendMessage({ i: 'exist' });
+        this.sendMessage({ i: 'exist' }).catch(() => { });
         this.processNewMessages();
 
         if (typeof window !== 'undefined') {
@@ -199,8 +199,8 @@ export class SignalingState {
                         wrtc: this.signalingOptions.wrtc,
                         config: this.signalingOptions.config
                     })
-                    peer.on("signal", async (signalData: any) => {
-                        await this.sendMessage(Object.assign({ to: senderId }, signalData));
+                    peer.on("signal", (signalData: any) => {
+                        this.sendMessage(Object.assign({ to: senderId }, signalData)).catch(() => { });
                     });
                     peer.on('connect', () => {
                         this._resync$.next();
```

**File**: `src/plugins/replication-microsoft-onedrive/signaling.ts` (modified, +3/-3)
```diff
@@ -97,7 +97,7 @@ export class SignalingState {
         ).catch(() => { });
 
         // Send "i exist" message
-        this.sendMessage({ i: 'exist' });
+        this.sendMessage({ i: 'exist' }).catch(() => { });
         this.processNewMessages();
 
         if (typeof window !== 'undefined') {
@@ -239,8 +239,8 @@ export class SignalingState {
                         wrtc: this.signalingOptions.wrtc,
                         config: this.signalingOptions.config
                     });
-                    peer.on("signal", async (signalData: any) => {
-                        await this.sendMessage(Object.assign({ to: senderId }, signalData));
+                    peer.on("signal", (signalData: any) => {
+                        this.sendMessage(Object.assign({ to: senderId }, signalData)).catch(() => { });
                     });
                     peer.on('connect', () => {
                         this._resync$.next();
```

**File**: `test/replication-google-drive.test.ts` (modified, +43/-0)
```diff
@@ -1221,6 +1221,49 @@ describe('replication-google-drive.test.ts', function () {
             );
             await state.close();
         });
+        it('should not cause unhandled rejections when sending signaling messages fails', async () => {
+            const unhandled: any[] = [];
+            const onUnhandled = (err: any) => unhandled.push(err);
+            process.on('unhandledRejection', onUnhandled);
+
+            const offlinePort = await getPort();
+            const offlineServer = startServer(offlinePort);
+            if (!offlineServer.listening) {
+                await new Promise(res => offlineServer.once('listening', res));
+            }
+            const offlineOptions = Object.assign({}, options, {
+                apiEndpoint: 'http://localhost:' + offlinePort
+            });
+            const initData = await initDriveStructure(offlineOptions);
+
+            /**
+             * A sender id that is bigger than every session id,
+             * so the new state is the initiator and sends a signal to it.
+             */
+            const otherSenderId = 'z'.repeat(13);
+            await insertMultipartFile(
+                offlineOptions,
+                initData.signalingFolderId,
+                otherSenderId + '_1794000000000_' + randomToken(12) + '.json',
+                { i: 'exist' }
+            );
+
+            const state = new SignalingState(offlineOptions, initData, { wrtc, config: { iceServers: [] } });
+            const sub = state.resync$.subscribe(() => {
+                offlineServer.close();
+                offlineServer.closeAllConnections();
+            });
+            await waitUntil(() => state.peerBySenderId.has(otherSenderId));
+
+            const stateWhileOffline = new SignalingState(offlineOptions, initData, { wrtc });
+            await wait(1000);
+
+            sub.unsubscribe();
+            state.close();
+            stateWhileOffline.close();
+            process.off('unhandledRejection', onUnhandled);
+            assert.deepStrictEqual(unhandled.map(err => String(err)), []);
+        });
         it('should not read new messages on visibilitychange after close()', async () => {
             const g: any = globalThis;
             const hadWindow = Object.prototype.hasOwnProperty.call(g, 'window');
```

**File**: `test/replication-microsoft-onedrive.test.ts` (modified, +50/-0)
```diff
@@ -1097,6 +1097,56 @@ describe('replication-microsoft-onedrive.test.ts', function () {
             );
             await state.close();
         });
+        it('should not cause unhandled rejections when sending signaling messages fails', async () => {
+            const unhandled: any[] = [];
+            const onUnhandled = (err: any) => unhandled.push(err);
+            process.on('unhandledRejection', onUnhandled);
+
+            const offlinePort = await getPort();
+            const offlineServer = startServer(offlinePort);
+            if (!offlineServer.listening) {
+                await new Promise(res => offlineServer.once('listening', res));
+            }
+            const offlineOptions = Object.assign({}, options, {
+                apiEndpoint: 'http://localhost:' + offlinePort + '/v1.0'
+            });
+            const initData = await initDriveStructure(offlineOptions);
+
+            /**
+             * A sender id that is bigger than every session id,
+             * so the new state is the initiator and sends a signal to it.
+             */
+            const otherSenderId = 'z'.repeat(13);
+            const fileName = otherSenderId + '_1794000000000_' + randomToken(12) + '.json';
+            const response = await fetch(
+                getDriveBaseUrl(offlineOptions) + '/items/' + initData.signalingFolderId + ':/' + encodeURIComponent(fileName) + ':/content',
+                {
+                    method: 'PUT',
+                    headers: {
+                        Authorization: 'Bearer ' + offlineOptions.authToken,
+                        'Content-Type': 'application/json'
+                    },
+                    body: JSON.stringify({ i: 'exist' })
+                }
+            );
+            assert.ok(response.ok);
+
+            const state = new SignalingState(offlineOptions, initData, { wrtc, config: { iceServers: [] } });
+            const sub = state.resync$.subscribe(() => {
+                offlineServer.close();
+                offlineServer.closeAllConnections();
+            });
+            await waitUntil(() => state.peerBySenderId.has(otherSenderId));
+
+            const stateWhileOffline = new SignalingState(offlineOptions, initData, { wrtc });
+            await wait(1000);
+
+            sub.unsubscribe();
+            state.close();
+            stateWhileOffline.close();
+            process.off('unhandledRejection', onUnhandled);
+            assert.deepStrictEqual(unhandled.map(err => String(err)), []);
+        });
         it('should not read new messages on visibilitychange after close()', async () => {
             const g: any = globalThis;
             const hadWindow = Object.prototype.hasOwnProperty.call(g, 'window');
```

---

### Incident Patch 2: `93270d2e` (2026-12-12)
**Commit Message**: FIX FoundationDB bulkWrite() returned the same 409 error twice when a transaction was retried (#10188)

* FIX FoundationDB bulkWrite() returned duplicate errors on a retried transaction

doTransaction() of the foundationdb bindings runs the callback again when
the commit conflicts with another transaction. bulkWrite() added the write
errors to the result inside the callback, so every retry added the errors
of the attempt again. The errors are now taken from the last attempt after
the transaction has committed. cleanup() had the same pattern with
noMoreUndeleted and now returns the value of the committed attempt.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* FoundationDB query(): create the bounds and the collector outside of the retried transaction

doTransaction() runs the callback again on a retryable read error.
The query shifted the outer range bounds inside the callback and
pushed into a collector that was created outside of it, so a retry
moved the bounds twice and kept the documents of the failed attempt.
Also name the right trial SQLite limit in the new test.

Co-Authored-By: Claude Opus 5.5 <[

**File**: `orga/changelog/fix-foundationdb-retried-transaction-duplicate-errors.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX FoundationDB RxStorage `bulkWrite()` returned the same `409` conflict error twice, and `cleanup()` and `query()` could return a wrong result, when FoundationDB retried a transaction that conflicted with a parallel write",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10188",
+            "linkText": "#10188"
+        }
+    ],
+    "priority": 5
+}
```

**File**: `src/plugins/storage-foundationdb/foundationdb-query.ts` (modified, +21/-27)
```diff
@@ -60,30 +60,30 @@ export async function queryFoundationDB<RxDocType>(
         indexForName,
         upperBound
     );
-    /**
-     * When the index does not provide the sort order,
-     * only the first skip+limit documents in sort order are kept
-     * while iterating over the range.
-     */
-    const collector = mustManuallyResort
-        ? createTopKDocumentsCollector<RxDocumentData<RxDocType>>(
-            getSortComparator(instance.schema, preparedQuery.query),
-            skip,
-            query.limit
-        )
-        : undefined;
-    let result: RxDocumentData<RxDocType>[] = await dbs.root.doTransaction(async (tx: any) => {
+    if (!queryPlan.inclusiveStart) {
+        lowerBoundString = changeIndexableStringByOneQuantum(lowerBoundString, 1);
+    }
+    if (queryPlan.inclusiveEnd) {
+        upperBoundString = changeIndexableStringByOneQuantum(upperBoundString, +1);
+    }
+    const sortComparator = mustManuallyResort ? getSortComparator(instance.schema, preparedQuery.query) : undefined;
+    const result: RxDocumentData<RxDocType>[] = await dbs.root.doTransaction(async (tx: any) => {
         const innerResult: RxDocumentData<RxDocType>[] = [];
+        /**
+         * When the index does not provide the sort order,
+         * only the first skip+limit documents in sort order are kept
+         * while iterating over the range.
+         */
+        const collector = sortComparator
+            ? createTopKDocumentsCollector<RxDocumentData<RxDocType>>(
+                sortComparator,
+                skip,
+                query.limit
+            )
+            : undefined;
         const indexTx = tx.at(indexDB.subspace);
         const mainTx = tx.at(dbs.main.subspace);
 
-        if (!queryPlan.inclusiveStart) {
-            lowerBoundString = changeIndexableStringByOneQuantum(lowerBoundString, 1);
-        }
-        if (queryPlan.inclusiveEnd) {
-            upperBoundString = changeIndexableStringByOneQuantum(upperBoundString, +1);
-        }
-
         const range = indexTx.getRangeBatch(
             lowerBoundString,
             upperBoundString,
@@ -145,14 +145,8 @@ export async function queryFoundationDB<RxDocType>(
                 }
             });
         }
-        return innerResult;
+        return collector ? collector.getResult() : innerResult.slice(skip, skipPlusLimit);
     });
-    if (collector) {
-        result = collector.getResult();
-    } else {
-        // apply skip and limit boundaries.
-        result = result.slice(skip, skipPlusLimit);
-    }
 
     return {
         documents: result
```

**File**: `src/plugins/storage-foundationdb/rx-storage-instance-foundationdb.ts` (modified, +4/-5)
```diff
@@ -148,7 +148,6 @@ export class RxStorageInstanceFoundationDB<RxDocType> implements RxStorageInstan
                     writeBatch,
                     context
                 );
-                ret.error = ret.error.concat(categorized.errors);
 
                 // INSERTS
                 categorized.bulkInsertDocs.forEach(writeRow => {
@@ -203,6 +202,7 @@ export class RxStorageInstanceFoundationDB<RxDocType> implements RxStorageInstan
                 });
             });
             categorized = ensureNotFalsy(categorized);
+            ret.error = ret.error.concat(categorized.errors);
             /**
              * The events must be emitted AFTER the transaction
              * has finished.
@@ -313,8 +313,8 @@ export class RxStorageInstanceFoundationDB<RxDocType> implements RxStorageInstan
                 maxDeletionTime
             ]
         );
-        let noMoreUndeleted: boolean = true;
-        await dbs.root.doTransaction(async (tx: any) => {
+        return dbs.root.doTransaction(async (tx: any) => {
+            let noMoreUndeleted = true;
             const batchSize = ensureNotFalsy(this.settings.batchSize);
             const indexTx = tx.at(indexMeta.db.subspace);
             const mainTx = tx.at(dbs.main.subspace);
@@ -343,9 +343,8 @@ export class RxStorageInstanceFoundationDB<RxDocType> implements RxStorageInstan
                     });
                 });
             docIds.forEach((id: string) => mainTx.delete(id));
+            return noMoreUndeleted;
         });
-
-        return noMoreUndeleted;
     }
     async close() {
         if (this.closed) {
```

**File**: `test/unit/rx-storage-implementations.test.ts` (modified, +55/-0)
```diff
@@ -1250,6 +1250,61 @@ describe('rx-storage-implementations.test.ts (implementation: ' + config.storage
                 await instanceA.close();
                 await instanceB.close();
             });
+            it('parallel bulkWrite() calls from two instances must return each conflict error only once', async () => {
+                const databaseName = randomToken(12);
+                const collectionName = randomToken(12);
+                const storage = config.storage.getStorage();
+                const createInstance = () => storage.createStorageInstance<TestDocType>({
+                    databaseInstanceToken: randomToken(10),
+                    databaseName,
+                    collectionName,
+                    schema: getPseudoSchemaForVersion<TestDocType>(0, 'key'),
+                    options: {},
+                    multiInstance: true,
+                    devMode: true
+                });
+                const instanceA = await createInstance();
+                const instanceB = await createInstance();
+
+                /**
+                 * The trial SQLite storage throws SQL2
+                 * when it contains more than 500 documents.
+                 */
+                const rounds = 10;
+                const docsPerRound = config.storage.name === 'sqlite-trial' ? 20 : 200;
+
+                const existingDoc = getWriteData({ key: 'existing' });
+                const insertResult = await instanceA.bulkWrite([{ document: existingDoc }], testContext);
+                assert.deepStrictEqual(insertResult.error, []);
+
+                for (let round = 0; round < rounds; round++) {
+                    const ids = new Array(docsPerRound).fill(0).map((_v, i) => 'r' + round + '-' + i);
+                    const results = await Promise.all(
+                        [instanceA, instanceB].map(instance => instance.bulkWrite(
+                            [
+                                { document: getWriteData({ key: existingDoc.key }) },
+                                ...ids.map(key => ({ document: getWriteData({ key }) }))
+                            ],
+                            testContext
+                        ))
+                    );
+                    results.forEach(result => {
+                        const errorIds = result.error.map(err => {
+                            assert.strictEqual(err.status, 409);
+                            return err.documentId;
+                        });
+                        assert.strictEqual(new Set(errorIds).size, errorIds.length, 'round ' + round + ' has duplicate errors');
+                        assert.ok(errorIds.includes(existingDoc.key));
+                    });
+                    assert.strictEqual(
+                        results[0].error.length + results[1].error.length,
+                        docsPerRound + 2
+                    );
+                }
+
+                await instanceA.close();
+                await instanceB.close();
+            });
             it('must store a document that is inserted as already deleted', async () => {
                 const storageInstance = await config.storage.getStorage().createStorageInstance<TestDocType>({
                     databaseInstanceToken: randomToken(10),
```

---

### Incident Patch 3: `b17c82fe` (2026-12-11)
**Commit Message**: Fix two master CI flakes: onCancel test timing and outdated RxMigrationState status replay (#10186)

* Fix flaky onCancel tests: start the settle window after the stop finished

With the random-delay memory storage, remove() can take longer than the
200ms window in which the awaitInSync() promises were allowed to settle,
so the default call was still pending when the test read it.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* FIX RxMigrationState.$ replayed an outdated status to new subscribers

shareReplay() was placed after the async concatMap() that releases the
write block, so a subscriber that joined while the DONE status was still
in the concatMap() got the previous RUNNING status replayed. This made
getStatus() return RUNNING after migratePromise() had resolved.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

* Link changelog to #10186

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_015P6w6j2nsdAq8A5aDqfDZJ

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `orga/changelog/fix-migration-state-replays-outdated-status.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+    "$schema": "./schema.json",
+    "text": "FIX `RxMigrationState.getStatus()` and new subscribers of `RxMigrationState.$` could get an outdated `RUNNING` status after `migratePromise()` had already resolved with `DONE`",
+    "links": [
+        {
+            "url": "https://github.com/pubkey/rxdb/pull/10186",
+            "linkText": "#10186"
+        }
+    ],
+    "priority": 4
+}
```

**File**: `src/plugins/migration-schema/rx-migration-state.ts` (modified, +7/-2)
```diff
@@ -175,6 +175,12 @@ export class RxMigrationState {
              * without changing its data, which must not emit here.
              */
             distinctUntilChanged((a, b) => deepEqual(a, b)),
+            /**
+             * The replay must be placed before the async concatMap(),
+             * otherwise a new subscriber would get the previous status replayed
+             * while the newer status still waits inside of the concatMap().
+             */
+            shareReplay(RXJS_SHARE_REPLAY_DEFAULTS),
             /**
              * When another instance has finished the migration,
              * the write block must be released before the DONE status
@@ -184,8 +190,7 @@ export class RxMigrationState {
             concatMap(async (status) => {
                 await this.releaseWriteBlockWhenDoneElsewhere(status);
                 return status;
-            }),
-            shareReplay(RXJS_SHARE_REPLAY_DEFAULTS)
+            })
         );
     }
 
```

**File**: `test/unit/replication.test.ts` (modified, +38/-19)
```diff
@@ -1416,24 +1416,35 @@ describe('replication.test.ts', () => {
         });
         describe('.awaitInSync() and .awaitInitialReplication() with onCancel', () => {
             type Settled = 'resolved' | 'pending' | string;
-            async function getSettled(promise: Promise<any>): Promise<Settled> {
+            function trackSettled(promise: Promise<any>): () => Settled {
                 let settled: Settled = 'pending';
                 promise.then(
                     () => settled = 'resolved',
                     (err: any) => settled = 'rejected:' + err.code
                 );
-                await wait(isFastMode() ? 200 : 500);
-                return settled;
+                return () => settled;
             }
+            /**
+             * Calls awaitFn() once per onCancel value, then runs beforeWait()
+             * and only afterwards waits for the promises to settle,
+             * so that a slow beforeWait() (like remove() on a slow storage)
+             * does not use up the time in which the promises can settle.
+             */
             async function getSettledByOnCancel(
-                awaitFn: (onCancel?: ReplicationAwaitOnCancel) => Promise<any>
+                awaitFn: (onCancel?: ReplicationAwaitOnCancel) => Promise<any>,
+                beforeWait?: () => Promise<any>
             ) {
-                const [defaultResult, resolveResult, rejectResult, pendingResult] = await Promise.all([
-                    getSettled(awaitFn()),
-                    getSettled(awaitFn('resolve')),
-                    getSettled(awaitFn('reject')),
-                    getSettled(awaitFn('pending'))
-                ]);
+                const getters = [
+                    trackSettled(awaitFn()),
+                    trackSettled(awaitFn('resolve')),
+                    trackSettled(awaitFn('reject')),
+                    trackSettled(awaitFn('pending'))
+                ];
+                if (beforeWait) {
+                    await beforeWait();
+                }
+                await wait(isFastMode() ? 200 : 500);
+                const [defaultResult, resolveResult, rejectResult, pendingResult] = getters.map(getSettled => getSettled());
                 return {
                     default: defaultResult,
                     resolve: resolveResult,
@@ -1513,10 +1524,13 @@ describe('replication.test.ts', () => {
                     await localCollection.insert(schemaObjects.humanWithTimestampData());
                     await firstValueFrom(replicationState.error$);
 
-                    const awaitedBeforeStop = getSettledByOnCancel(onCancel => replicationState.awaitInSync(onCancel));
-                    await replicationState[stopMethod]();
-
-                    assert.deepStrictEqual(await awaitedBeforeStop, CANCELED_AFTER_INITIAL);
+                    assert.deepStrictEqual(
+                        await getSettledByOnCancel(
+                            onCancel => replicationState.awaitInSync(onCancel),
+                            () => replicationState[stopMethod]()
+                        ),
+                        CANCELED_AFTER_INITIAL
+                    );
                     assert.deepStrictEqual(
                         await getSettledByOnCancel(onCancel => replicationState.awaitInSync(onCancel)),
                         CANCELED_AFTER_INITIAL
@@ -1535,11 +1549,16 @@ describe('replication.test.ts', () => {
                         pull: { handler: getPullHandler(remoteCollection) },
                         push: { handler: () => new Promise<any>(() => { }) }
                     });
-                    const awaitedBeforeStop = getSettledByOnCancel(onCancel => replicationState.awaitInitialReplication(onCancel));
-                    await wait(50);
-                    await replicationState[stopMethod]();
-
-                    assert.deepStrictEqual(await awaitedBeforeStop, CANCELED_BEFORE_INITIAL);
+                    assert.deepStrictEqual(
+                        await getSettledByOnCancel(
+                            onCancel => replicationState.awaitInitialReplication(onCancel),
+                            async () => {
+                                await wait(50);
+                                await replicationState[stopMethod]();
+                            }
+                        ),
+                        CANCELED_BEFORE_INITIAL
+                    );
                     assert.deepStrictEqual(
                         await getSettledByOnCancel(onCancel => replicationState.awaitInitialReplication(onCancel)),
                         CANCELED_BEFORE_INITIAL
```

#### Recent Merged Pull Requests:
- **PR #10208** (2026-12-13): Update vue monorepo to v3.5.47 (@renovate[bot])
- **PR #10207** (2026-12-13): Update dependency react-native-gesture-handler to v3.5.1 (@renovate[bot])
- **PR #10206** (2026-12-13): Update dependency playwright-core to v1.65.2 (@renovate[bot])
- **PR #10194** (2026-12-12): Update dependency fake-indexeddb to v6.2.9 (@renovate[bot])
- **PR #10193** (2026-12-12): Update dependency @ionic/angular to v9.0.15 (@renovate[bot])
- **PR #10192** (2026-12-12): FIX Google Drive and OneDrive replication stops pulling when many files share one modified time (@pubkey)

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

## X. unhandled rejections when Google Drive or OneDrive signaling messages cannot be 

**RULE**:
When implementing operations in `orga/changelog/fix-google-drive-onedrive-signaling-unhandled-rejection.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pubkey/rxdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `851e37b0`: unhandled rejections when Google Drive or OneDrive signaling messages cannot be sent. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `orga/changelog/fix-google-drive-onedrive-signaling-unhandled-rejection.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
{
    "$schema": "./schema.json",
    "text": "FIX Google Drive and OneDrive replication caused unhandled promise rejections that crash Node.js and Electron when a WebRTC signaling message could not be sent, for example while the network is down",
    "links": [
        {
            "url": "https://github.com/pubkey/rxdb/pull/10191",
            "linkText": "#10191"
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
Automated regression test asserting that input states reproducing defect `851e37b0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
