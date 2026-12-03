# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: beclab-olares-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "beclab-olares-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T06:34:16.055Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beclab-olares-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beclab-olares-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T06:34:16.055Z`  
> **Learning ID**: `LEARN-EVO-beclab-olares-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from beclab-olares-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/beclab-olares-learnings.md`  
> **Source**: github ([https://github.com/beclab/Olares](https://github.com/beclab/Olares))  
> **Source Version**: `f1f6673e`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T06:33:40.947Z  
> **Learning ID**: `learn-github-beclab-olares`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): beclab/Olares

> **Canonical Artifact**: `07_PROJECT_LEARNING/beclab-olares-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/beclab/Olares](https://github.com/beclab/Olares))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T06:33:40.681Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `beclab/Olares`
- **Description**: Open-Source Personal Cloud OS for Always-On Agents
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 5402 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/packages/app/src-pwa/custom-service-worker.ts`
```
/*
 * This file (which will be your service worker)
 * is picked up by the build system ONLY if
 * quasar.config.js > pwa > workboxPluginMode is set to "InjectManifest"
 */

declare const self: ServiceWorkerGlobalScope &
	typeof globalThis & { skipWaiting: () => void };

import { precacheAndRoute } from 'workbox-precaching';
// import { clientsClaim } from 'workbox-core';
import { registerRoute } from 'workbox-routing';
import { NetworkOnly } from 'workbox-strategies';

precacheAndRoute(
	self.__WB_MANIFEST.filter((entry) => {
		if (typeof entry == 'string') {
			return true;
		}
		return !entry.url.endsWith('.html');
	})
);

self.addEventListener('install', () => {
	// console.log('Service Worker installing.');
});

self.addEventListener('activate', () => {
	// console.log('Service Worker activating.');
});

self.addEventListener('fetch', (event) => {
	// console.log('Fetching:', event);
});

registerRoute(
	({ request }) => {
		return request.mode === 'navigate';
	},
	new NetworkOnly({
		plugins: []
	})
);

```

### Core Architecture Module: `apps/packages/app/src-pwa/register-service-worker.ts`
```
import { register } from 'register-service-worker';

// The ready(), registered(), cached(), updatefound() and updated()
// events passes a ServiceWorkerRegistration instance in their arguments.
// ServiceWorkerRegistration: https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration

const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);
const isDesktop = !/(iPhone|iPod|iPad)/i.test(navigator.userAgent);
const key = Date.now();

if (isDesktop && isSafari) {
	// safari does not support pwa on the desktop
} else {
	register(`${process.env.SERVICE_WORKER_FILE}?key=${key}`, {
		// The registrationOptions object will be passed as the second argument
		// to ServiceWorkerContainer.register()
		// https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/register#Parameter

		// registrationOptions: { scope: './' },

		ready(/* registration */) {
			// console.log('Service worker is active.')
		},

		registered(/* registration */) {
			// console.log('Service worker has been registered.')
		},

		cached(/* registration */) {
			// console.log('Content has been cached for offline use.')
		},

		updatefound(/* registration */) {
			// console.log('New content is downloading.')
		},

		updated(/* registration */) {
			// console.log('New content is available; please refresh.')
		},

		offline() {
			// console.log('No internet connection found. App is running in offline mode.')
		},

		error(/* err */) {
			// console.error('Error during service worker registration:', err)
		}
	});
}

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/awss3/utils.ts`
```
import { useDataStore } from 'src/stores/data';
import { DriveType } from 'src/utils/interface/files';
import { appendPath } from '../path';
import { CommonFetch } from '../../fetch';
import { CommonUrlApiType, commonUrlPrefix } from '../common/utils';

export function formatResourcesUrl(url: string) {
	const newUrl = awss3RemovePrefix(url);
	return awss3CommonUrl('resources', newUrl);
}

export async function createDir(url) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function remove(url: string) {
	return CommonFetch.delete(formatResourcesUrl(url));
}

export async function put(url: string, content = '') {
	return CommonFetch.put(formatResourcesUrl(url), content);
}

export function download(_format, files) {
	const name = files.path.split('/')[3];
	const path = '/' + files.path.split('/').slice(4).join('/');
	return generateDownloadUrl(files.driveType, path, name);
}
export function generateDownloadUrl(
	driveType: DriveType,
	path: string,
	name: string
) {
	const store = useDataStore();
	const baseURL = store.baseURL();
	return `${baseURL}/drive/download_sync_stream?drive=${driveType}&cloud_file_path=${path}&name=${name}`;
}

export function awss3RemovePrefix(url: string) {
	url = awss3RemoveHomePrefix(url);
	return url;
}

export function awss3RemoveHomePrefix(url: string) {
	if (!url.startsWith('/Drive/awss3')) {
		return url;
	}
	return url.slice(12);
}

export const awss3CommonUrl = (type: CommonUrlApiType, path: string) => {
	return (
		commonUrlPrefix(type) + 'awss3' + (path.startsWith('/') ? path : '/' + path)
	);
};

export const formatPathtoUrl = (path: string) => {
	path = awss3RemovePrefix(path);
	return appendPath('/awss3', path);
};

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/cache/utils.ts`
```
import { getAppDataPath } from 'src/utils/file';
import { CommonFetch } from '../../fetch';
import { appendPath } from '../path';
import { CommonUrlApiType, commonUrlPrefix } from '../common/utils';
import { encodeUrl } from 'src/utils/encode';

export function formatResourcesUrl(url: string) {
	const { path, node } = getAppDataPath(url);
	return cacheCommonUrl('resources', path, node);
}

export async function createDir(url) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function remove(url) {
	return CommonFetch.delete(formatResourcesUrl(url));
}

export async function put(url, content = '') {
	return await CommonFetch.put(formatResourcesUrl(url), content, {
		headers: {
			'Content-Type': 'text/plain'
		}
	});
}

export function cacheRemovePrefix(url: string) {
	url = cacheRemoveCachePrefix(url);
	return url;
}

export function cacheRemoveCachePrefix(url: string) {
	if (!url.startsWith('/Cache') && !url.startsWith('/cache')) {
		return url;
	}
	return url.slice(6);
}

export const cacheCommonUrl = (
	type: CommonUrlApiType,
	path: string,
	node?: string
) => {
	return appendPath(commonUrlPrefix(type), 'cache', node ? node : '', path);
};

export const formatPathtoUrl = (path: string) => {
	path = cacheRemovePrefix(path);
	return appendPath('/cache', path);
};

export const displayPath = (file: {
	isDir: boolean;
	fileExtend?: string;
	path: string;
	fileType?: string;
}) => {
	return appendPath(
		'/Cache',
		file.fileExtend || '',
		encodeUrl(file.path),
		file.isDir ? '/' : ''
	);
};

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/common/utils.ts`
```
import { uid } from 'quasar';
import { BtNotify, NotifyDefinedType } from '@bytetrade/ui';
import { CommonFetch } from '../../fetch';
import { CopyStoragesType } from 'src/stores/operation';
import { OPERATE_ACTION } from 'src/utils/contact';
import { decodeURIComponentSafe, getNotifyMsg } from '../utils';
import { notifyHide, notifyWaitingShow } from 'src/utils/notifyRedefinedUtil';
import { i18n } from 'src/boot/i18n';
import { TransferFront } from 'src/utils/interface/transfer';
import {
	FileItem,
	FileNode,
	useFilesStore,
	ShareUserList
} from 'src/stores/files';
import { DriveType } from 'src/utils/interface/files';
import { appendPath } from '../path';
import { encodeUrl } from 'src/utils/encode';
import { useDataStore } from 'src/stores/data';
import { useUserStore } from 'src/stores/user';
import { FilesNodeDatabase } from 'src/utils/files/nodeDB';

let filesNodeDB: FilesNodeDatabase | undefined;

// Scope of the last fresh fetch (the machine/account it belonged to). Lets
// loadNodesFromCache distinguish "store not yet populated for this machine"
// from "API legitimately returned empty nodes" and avoid clobbering a fresh
// empty response with stale cache data. Resets implicitly on machine switch
// because the scope value changes.
let freshNodesScope: string | undefined;

// Dedupes concurrent node fetches per machine so the stale-while-revalidate
// refresh in loadNodesFromCache doesn't double-fetch alongside layout fetches.
let inflightFetch: { scope: string; promise: Promise<FileNode[]> } | undefined;

function getFilesNodeDB(): FilesNodeDatabase {
	if (!filesNodeDB) {
		filesNodeDB = new FilesNodeDatabase();
	}
	return filesNodeDB;
}

// Identifies which Olares machine the cache belongs to. The same account
// (current_id) can switch between boxes (local/remote/different machine) while
// current_id stays constant, so the scope must also include the active files
// endpoint (getModuleSever('files') reflects the box's url/ip/local_url and
// changes on box switch). This ensures the cache invalidates and node lists
// revalidate when the active machine changes, not just on account switch.
// Falls back to the host when the user store isn't ready (e.g. web access to a
// single box).
function currentNodeCacheScope(): string {
	try {
		const userStore = useUserStore();
		if (userStore.current_user) {
			const account = userStore.current_id ?? '';
			const endpoint = userStore.getModuleSever('files') ?? '';
			const composed = `${account}|${endpoint}`;
			if (account || endpoint) {
				return composed;
			}
		}
	} catch (error) {
		// pinia not initialized yet; fall through to host-based scope.
	}
	return (typeof window !== 'undefined' && window.location.host) || 'default';
}

async function persistNodesToCache(
	nodes: FileNode[],
	scope: string
): Promise<void> {
	try {
		const db = getFilesNodeDB();
		await db.transaction('rw', db.nodes, async () => {
			// Only one machine's nodes live in the table at a time; clearing first
			// drops any previous machine's cache so it can't leak across switches.
			await db.nodes.clear();
			if (nodes && nodes.length > 0) {
				await db.nodes.bulkPut(
					nodes.map((n) => ({ name: n.name, master: !!n.master, scope }))
				);
			}
		});
	} catch (error) {
		console.warn('persistNodesToCache failed', error);
	}
}

export async function loadNodesFromCache(): Promise<FileNode[]> {
	const scope = currentNodeCacheScope();
	try {
		const cached = await getFilesNodeDB().nodes.toArray();
		// Drop cache that belongs to a different machine/account.
		const scopedCache = cached.filter((n) => n.scope === scope);

		if (freshNodesScope === scope) {
			return scopedCache;
		}

		const filesStore = useFilesStore();
		// If the store holds another machine's nodes (or is empty), replace them
		// with this machine's cached nodes so a stale topology is dropped
		// immediately instead of lingering until a refetch completes. When the
		// store already matches the active scope, leave it untouched so we don't
		// clobber a freshly fetched list with cache.
		if (filesStore.nodesScope !== scope) {
			filesStore.nodes = scopedCache.map((n) => ({
				name: n.name,
				master: !!n.master
			}));
			filesStore.nodesScope = scope;
		}

		// Stale-while-revalidate: seed instantly from cache for first paint, then
		// refresh from the server so node-topology / machine changes propagate
		// even on screens that only call loadNodesFromCache.
		void fetchNodeList();
		return scopedCache;
	} catch (error) {
		console.warn('loadNodesFromCache failed', error);
		void fetchNodeList();
		return [];
	}
}

// Single record key for the files root sorting preference.
const FILES_ROOT_SORT_KEY = 'root';

export async function persistSortToCache(
	by: number,
	asc: boolean
): Promise<void> {
	try {
		await getFilesNodeDB().sorts.put({ id: FILES_ROOT_SORT_KEY, by, asc });
	} catch (error) {
		console.warn('persistSortToCache failed', error);
	}
}

export async function loadSortFromCache(): Promise<
	{ by: number; asc: boolean } | undefined
> {
	try {
		const record = await getFilesNodeDB().sorts.get(FILES_ROOT_SORT_KEY);
		if (record) {
			return { by: record.by, asc: record.asc };
		}
		return undefined;
	} catch (error) {
		console.warn('loadSortFromCache failed', error);
		return undefined;
	}
}

export type CommonUrlApiType =
	| 'resources'
	| 'paste'
	| 'raw'
	| 'md5'
	| 'permission'
	| 'preview'
	| 'repos'
	| 'nodes'
	| 'stream'
	| 'tree'
	| 'share'
	| 'users'
	| 'archive';

export type FileType = 'drive' | 'external' | 'sync' | 'cache';

type TaskActionType = {
	taskId: string;
	type: TransferFront;
};

export const commonUrlPrefix = (apiType: CommonUrlApiType) => {
	return `/api/${apiType}/`;
};

export const commonUrlTypeExtend = (
	apiType: CommonUrlApiType,
	fileType: string,
	fileExtend: string
) => {
	return appendPath('/api', apiType, fileType, fileExtend, '/');
};

export const pasteMutiNodesDriveType: DriveType[] = [
	DriveType.External,
	DriveType.Cache
];

export async function pasteAction(
	item: CopyStoragesType,
	action: 'copy' | 'move'
): Promise<any> {
	const opts: any = {};

	const filesStore = useFilesStore();

	const node =
		item.dst_node ||
		item.src_node ||
		(filesStore.nodes.length > 0 ? filesStore.nodes[0].name : '');

	const destination = decodeURIComponentSafe(item.to);
	const source = decodeURIComponentSafe(item.from);

	const res = await CommonFetch.patch(
		commonUrlPrefix('paste') + node + '/',
		{
			action,
			destination,
			source: source
		},
		opts
	);

	if (res.data.code != undefined) {
		if (res.data.code === -1) {
			BtNotify.show({
				type: NotifyDefinedType.FAILED,
				message: i18n.global.t('files.backslash_upload')
			});
		}
		return undefined;
	}

	return {
		taskId: res.data.task_id,
		type: action == 'copy' ? TransferFront.copy : TransferFront.move,
		node,
		src_drive_type: item.src_drive_type,
		dst_drive_type: item.dst_drive_type
	};
}

export function moveCopy(items: CopyStoragesType[], copy = false) {
	const promises: any[] = [];

	for (const item of items) {
		promises.push(pasteAction(item, copy ? 'copy' : 'move'));
	}

	return Promise.all(promises);
}

export function move(items: CopyStoragesType[]) {
	return moveCopy(items, false);
}

export function copy(items) {
	return moveCopy(items, true);
}

export const action = async (
	// overwrite: boolean | undefined,
	// rename: boolean | undefined,
	items: CopyStoragesType[],
	path: string,
	isMove: boolean | undefined,
	callback: (action: OPERATE_ACTION, data: any) => Promise<void>
): Promise<TaskActionType[]> => {
	const dest = path;
	const notifyId = uid();
	const notifyMsg = getNotifyMsg(items);
	let tasks: TaskActionType[] = [];
	notifyWaitingShow(notifyMsg, notifyId);

	if (isMove) {
		await move(items)
			.then((res) => {
				tasks = res.filter((e) => e != undefined);
				callback(OPERATE_ACTION.MOVE, dest);
				notifyHide(notifyId);
			})
			.catch(() => {
				notifyHide(notifyId);
			});
	} else {
		await copy(items)
			.then((res) => {
				tasks = res.filter((e) => e != undefined);
				callback(OPERATE_ACTION.PASTE, dest);
				notifyHide(notifyId);
			})
			.catch(() => {
				notifyHide(notifyId);
			});
	}

	return tasks;
};

export async function rename(from: string, to: string) {
	const url = `${from}?action=rename&destination=${to}&override=${false}&rename=${false}`;
	const res = await CommonFetch.patch(url);
	return res;
}

export async function rename2(path: string, destination: string) {
	const res = await CommonFetch.patch(`${path}?destination=${destination}`);
	return res;
}

export async function renameFileItem(item: FileItem, newName: string) {
	const url = appendPath(
		commonUrlPrefix('resources'),
		item.fileType || '',
		item.fileExtend,
		encodeUrl(item.oPath || ''),
		item.isDir ? '/' : ''
	);

	const params = {
		destination: encodeURIComponent(newName),
		driveId: item.driveType == DriveType.GoogleDrive ? item.id : undefined
	};

	return CommonFetch.patch(url, undefined, {
		params
	});
}

export async function batchDelete(path: string, dirents: string[]) {
	return await CommonFetch.delete(
		appendPath(commonUrlPrefix('resources'), path, '/'),
		{
			data: {
				dirents
			}
		}
	);
}

export async function postCreateFile(path: string, isDir: boolean, body: any) {
	return await CommonFetch.post(
		appendPath(commonUrlPrefix('resources'), path, isDir ? '/' : ''),
		body
	);
}

export async function batchDeleteFileItems(items: FileItem[]) {
	if (items.length == 0) {
		return;
	}

	const groups: FileItem[][] = [];
	for (let i = 0; i < items.length; i++) {
		const item = items[i];
		const index = groups.findIndex(
			(e) => e.length > 0 && e[0].oParentPath == item.oParentPath
		);
		if (index >= 0) {
			groups[index].push(item);
		} else {
			groups.push([item]);
		}
	}

	for (let index = 0; index < groups.length; index++) {
		const items = groups[index];
		const path = appendPath(
			'/',
			items[0].fileType || '',
			items[0].fileExtend,
			encodeUrl(items[0]
```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/commonDrive/utils.ts`
```
import { CommonFetch } from '../../fetch';
import { encodeUrl } from 'src/utils/encode';
import { CommonUrlApiType, commonUrlPrefix } from '../common/utils';
import { appendPath } from '../path';

export function formatResourcesUrl(url: string) {
	const newUrl = commonRemovePrefix(url);
	return commonCommonUrl('resources', newUrl);
}

export async function createDir(url) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function remove(url) {
	await CommonFetch.delete(formatResourcesUrl(url));
}

export async function put(url, content = '') {
	return await CommonFetch.put(formatResourcesUrl(url), content, {
		headers: {
			'Content-Type': 'text/plain'
		}
	});
}

export function commonRemovePrefix(url: string) {
	if (!url.startsWith('/Common') && !url.startsWith('/drive/Common')) {
		return url;
	}
	if (url.startsWith('/Common')) return url.slice(7);
	return url.slice(13);
}

export const commonCommonUrl = (type: CommonUrlApiType, path: string) => {
	return (
		commonUrlPrefix(type) +
		'drive/Common' +
		(path.startsWith('/') ? path : '/' + path)
	);
};

export const formatPathtoUrl = (path: string) => {
	path = commonRemovePrefix(path);
	return appendPath('/drive/Common', path);
};

export const displayPath = (file: {
	isDir: boolean;
	fileExtend?: string;
	path: string;
	fileType?: string;
}) => {
	return appendPath(
		'/',
		file.fileExtend || '',
		encodeUrl(file.path),
		file.isDir ? '/' : ''
	);
};

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/data/utils.ts`
```
import { CommonFetch } from '../../fetch';
import { useDataStore } from 'src/stores/data';
import { encodeUrl } from 'src/utils/encode';
import { CommonUrlApiType, commonUrlPrefix } from '../common/utils';
import { appendPath } from '../path';

export function formatResourcesUrl(url: string) {
	const newUrl = dataRemovePrefix(url);
	return dataCommonUrl('resources', newUrl);
}

export async function createDir(url) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function remove(url) {
	await CommonFetch.delete(formatResourcesUrl(url));
}

export async function put(url, content = '') {
	return await CommonFetch.put(formatResourcesUrl(url), content, {
		headers: {
			'Content-Type': 'text/plain'
		}
	});
}

export function dataRemovePrefix(url: string) {
	if (!url.startsWith('/Data') && !url.startsWith('/drive/Data')) {
		return url;
	}
	if (url.startsWith('/Data')) return url.slice(5);
	return url.slice(11);
}

export const dataCommonUrl = (type: CommonUrlApiType, path: string) => {
	return (
		commonUrlPrefix(type) +
		'drive/Data' +
		(path.startsWith('/') ? path : '/' + path)
	);
};

export const formatPathtoUrl = (path: string) => {
	path = dataRemovePrefix(path);
	return appendPath('/drive/Data', path);
};

export const displayPath = (file: {
	isDir: boolean;
	fileExtend?: string;
	path: string;
	fileType?: string;
}) => {
	return appendPath(
		'/',
		file.fileExtend || '',
		encodeUrl(file.path),
		file.isDir ? '/' : ''
	);
};

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/drive/utils.ts`
```
import { CommonFetch } from '../../fetch';
import { encodeUrl } from 'src/utils/encode';
import {
	CommonUrlApiType,
	commonUrlPrefix
	// rename2
} from '../common/utils';
import { appendPath } from '../path';

export function formatResourcesUrl(url: string) {
	const newUrl = driveRemovePrefix(url);
	return driveCommonUrl('resources', newUrl);
}

export async function createDir(url: string) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function remove(url: string) {
	await CommonFetch.delete(formatResourcesUrl(url));
}

export async function saveFile(url: string, content = '') {
	return await CommonFetch.put(formatResourcesUrl(url), content, {
		headers: {
			'Content-Type': 'text/plain'
		}
	});
}

export async function getContentUrlByPath(filePath) {
	if (!filePath) {
		return;
	}
	return '';
}

export function driveRemovePrefix(url: string) {
	if (url.startsWith('/Files')) {
		url = url.slice(6);
	}
	url = driveRemoveHomePrefix(url);
	return url;
}

export function driveRemoveHomePrefix(url: string) {
	if (!url || (!url.startsWith('/Home') && !url.startsWith('/drive/Home'))) {
		return url;
	}
	if (url.startsWith('/Home')) return url.slice(5);
	return url.slice(11);
}

export const driveCommonUrl = (type: CommonUrlApiType, path: string) => {
	return (
		commonUrlPrefix(type) +
		'drive/Home' +
		(path.startsWith('/') ? path : '/' + path)
	);
};

export const formatPathtoUrl = (path: string) => {
	path = driveRemovePrefix(path);
	return appendPath('/drive/Home', path);
};

export const displayPath = (file: {
	isDir: boolean;
	fileExtend?: string;
	path: string;
	fileType?: string;
}) => {
	return appendPath(
		'/Files',
		file.fileExtend || '',
		encodeUrl(file.path),
		file.isDir ? '/' : ''
	);
};

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/dropbox/utils.ts`
```
import { useDataStore } from 'src/stores/data';
import { DriveType } from 'src/utils/interface/files';
import { appendPath } from '../path';
import { CommonFetch } from '../../fetch';
import { CommonUrlApiType, commonUrlPrefix } from '../common/utils';

export function formatResourcesUrl(url: string) {
	const newUrl = dropboxRemovePrefix(url);
	return dropboxCommonUrl('resources', newUrl);
}

export async function createDir(url) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function remove(url: string) {
	return CommonFetch.delete(formatResourcesUrl(url));
}

export function download(_format, files) {
	const name = files.path.split('/')[3];
	const path = '/' + files.path.split('/').slice(4).join('/');
	return generateDownloadUrl(files.driveType, path, name);
}
export function generateDownloadUrl(
	driveType: DriveType,
	path: string,
	name: string
) {
	const store = useDataStore();
	const baseURL = store.baseURL();
	return `${baseURL}/drive/download_sync_stream?drive=${driveType}&cloud_file_path=${path}&name=${name}`;
}

export function dropboxRemovePrefix(url: string) {
	url = dropboxRemoveHomePrefix(url);
	return url;
}

export function dropboxRemoveHomePrefix(url: string) {
	if (!url.startsWith('/Drive/dropbox')) {
		return url;
	}
	return url.slice(14);
}

export const dropboxCommonUrl = (type: CommonUrlApiType, path: string) => {
	return (
		commonUrlPrefix(type) +
		'dropbox' +
		(path.startsWith('/') ? path : '/' + path)
	);
};

export const formatPathtoUrl = (path: string) => {
	path = dropboxRemovePrefix(path);
	return appendPath('/dropbox', path);
};

```

### Core Architecture Module: `apps/packages/app/src/api/files/v2/external/utils.ts`
```
import { CommonFetch } from '../../fetch';
import { removePrefix } from '../utils';
import { CommonUrlApiType, commonUrlPrefix } from '../common/utils';
import { useDataStore } from 'src/stores/data';
import { appendPath } from '../path';
import { encodeUrl } from 'src/utils/encode';

export function formatResourcesUrl(url: string) {
	const newUrl = externalRemovePrefix(url);
	return externalCommonUrl('resources', newUrl);
}

export async function remove(url) {
	await CommonFetch.delete(formatResourcesUrl(url));
}

export async function createDir(url) {
	await CommonFetch.post(formatResourcesUrl(url));
}

export async function put(url, content = '') {
	return await CommonFetch.put(formatResourcesUrl(url), content, {
		headers: {
			'Content-Type': 'text/plain'
		}
	});
}

export function getDownloadUrl(format, ...files) {
	const store = useDataStore();
	const baseURL = store.baseURL();

	if (files.length <= 0) {
		return '';
	} else if (files.length == 1) {
		return appendPath(
			baseURL,
			externalCommonUrl('raw', externalRemovePrefix(files[0]))
		);
	}

	let url = baseURL + externalCommonUrl('raw', '/');

	let arg = '';
	for (const file of files) {
		arg += encodeUrl(externalRemovePrefix(file)) + ',';
	}
	arg = arg.substring(0, arg.length - 1);
	arg = encodeURIComponent(arg);
	url += `/?files=${arg}&`;

	if (format) {
		url += `algo=${format}&`;
	}
	if (store.jwt) {
		url += `auth=${store.jwt}&`;
	}
	return url;
}

export function externalRemovePrefix(url: string) {
	url = removePrefix(url);
	url = externalRemoveHomePrefix(url);
	return url;
}

export function externalRemoveHomePrefix(url: string) {
	if (!url.startsWith('/External')) {
		return url;
	}
	return url.slice(9);
}

export const externalCommonUrl = (type: CommonUrlApiType, path: string) => {
	return (
		commonUrlPrefix(type) +
		'external' +
		(path.startsWith('/') ? path : '/' + path)
	);
};

export const formatPathtoUrl = (path: string) => {
	path = externalRemovePrefix(path);
	return appendPath('/external', path);
};

export const displayPath = (file: {
	isDir: boolean;
	fileExtend?: string;
	path: string;
	fileType?: string;
}) => {
	return appendPath(
		'/Files/External',
		file.fileExtend || '',
		encodeUrl(file.path),
		file.isDir ? '/' : ''
	);
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2446** (2026-04-02): **[Bug] Files: Sorting order gets lost**
  *Symptoms*: ## Please Provide the basic information of the app Files  ## Describe the bug Sorting order in Files app can be modified. But if you change the directory and go back, the sorting order is lost. The system seem to believe it's still there, because if you hut the arrow to change the order nothing happens at first. Only if you click twice the desired order is back.  **To Reproduce**  - OS Version: 1.12.2 and 1.12.4  - Browser Safari  - Steps to reproduce the behavior: please see this clip  <!-- Uploading "Sorting in Files.mov"... —>  **Expected behavior** I expect that the order of the folder and files stay the same.  **Screenshots** video attached.  **Additional context** Tried a restart of the server, didn't help. This is a minor issue, not critical. 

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

### Incident Patch 1: `f1f6673e` (2026-12-02)
**Commit Message**: cherry-pick: refactor(app-service): extract admission webhooks into a standalone service (#4559)

**File**: `.github/workflows/module_appservice_publish_docker.yaml` (modified, +0/-1)
```diff
@@ -51,7 +51,6 @@ jobs:
             github_token=${{ secrets.GO_PRIVATE_TOKEN }}
           provenance: false
           sbom: false
-
   publish_manifest:
     needs:
     - publish_dockerhub_amd64
```

**File**: `cli/pkg/systemcomponents/registry.go` (modified, +6/-2)
```diff
@@ -136,6 +136,7 @@ func osPlatform() []Component {
 func osFramework() []Component {
 	return []Component{
 		{Namespace: NamespaceOsFramework, Kind: StatefulSet, Name: AppServiceName},
+		{Namespace: NamespaceOsFramework, Kind: Deployment, Name: "app-admission"},
 		{Namespace: NamespaceOsFramework, Kind: Deployment, Name: "authelia-backend"},
 		{Namespace: NamespaceOsFramework, Kind: Deployment, Name: "backup"},
 		{Namespace: NamespaceOsFramework, Kind: Deployment, Name: "market-deployment"},
@@ -239,9 +240,12 @@ const (
 	LauncherName = "bfl"
 )
 
-// AppService returns the app-service component on its own.
+// AppService returns the API/controller workload and its independent admission service.
 func AppService() []Component {
-	return []Component{{Namespace: NamespaceOsFramework, Kind: StatefulSet, Name: AppServiceName}}
+	return []Component{
+		{Namespace: NamespaceOsFramework, Kind: StatefulSet, Name: AppServiceName},
+		{Namespace: NamespaceOsFramework, Kind: Deployment, Name: "app-admission"},
+	}
 }
 
 // Mesh returns the Linkerd control plane components on their own.
```

**File**: `framework/app-service/.olares/config/cluster/deploy/appadmission_deploy.yaml` (added, +160/-0)
```diff
@@ -0,0 +1,160 @@
+---
+apiVersion: v1
+kind: ConfigMap
+metadata:
+  name: app-admission-san-cnf
+  namespace: os-framework
+data:
+  san.cnf: |
+    [req]
+    distinguished_name = req_distinguished_name
+    req_extensions = v3_req
+    prompt = no
+
+    [req_distinguished_name]
+    countryName = CN
+    stateOrProvinceName = Beijing
+    localityName = Beijing
+    0.organizationName = bytetrade
+    commonName = app-admission.os-framework.svc
+
+    [v3_req]
+    basicConstraints = CA:FALSE
+    keyUsage = nonRepudiation, digitalSignature, keyEncipherment
+    subjectAltName = @bytetrade
+
+    [bytetrade]
+    DNS.1 = app-admission.os-framework.svc
+
+
+---
+apiVersion: apps/v1
+kind: Deployment
+metadata:
+  name: app-admission
+  namespace: os-framework
+spec:
+  replicas: 1
+  minReadySeconds: 5
+  strategy:
+    type: RollingUpdate
+    rollingUpdate:
+      maxUnavailable: 0
+      maxSurge: 1
+  selector:
+    matchLabels:
+      tier: app-admission
+  template:
+    metadata:
+      labels:
+        tier: app-admission
+    spec:
+      securityContext:
+        fsGroup: 65532
+      serviceAccountName: os-internal
+      priorityClassName: system-cluster-critical
+      terminationGracePeriodSeconds: 45
+      affinity:
+        nodeAffinity:
+          requiredDuringSchedulingIgnoredDuringExecution:
+            nodeSelectorTerms:
+            - matchExpressions:
+              - key: node-role.kubernetes.io/control-plane
+                operator: Exists
+      initContainers:
+      - name: generate-certs
+        image: beclab/openssl:v3
+        imagePullPolicy: IfNotPresent
+        command: [ "/bin/sh", "-c" ]
+        args:
+          - |
+            openssl genrsa -out /etc/certs/ca.key 2048
+            openssl req -new -x509 -days 36500 -key /etc/certs/ca.key -out /etc/certs/ca.crt \
+              -subj "/CN=bytetrade CA/O=bytetrade/C=CN"
+            openssl req -new -newkey rsa:2048 -nodes \
+              -keyout /etc/certs/server.key -out /etc/certs/server.csr \
+              -config /etc/san/san.cnf
+            openssl x509 -req -days 36500 -in /etc/certs/server.csr \
+              -CA /etc/certs/ca.crt -CAkey /etc/certs/ca.key \
+              -CAcreateserial -out /etc/certs/server.crt \
+              -extensions v3_req -extfile /etc/san/san.cnf
+        securityContext:
+          runAsUser: 65532
+          runAsGroup: 65532
+        volumeMounts:
+          - name: config-san
+            mountPath: /etc/san
+          - name: certs
+            mountPath: /etc/certs
+      containers:
+      - name: app-admission
+        image: beclab/app-admission:1.12.9-e4dee2512
+        ports:
+        - name: webhook
+          containerPort: 8433
+        - name: health
+          containerPort: 6081
+        resources:
+          requests:
+            cpu: 50m
+            memory: 128Mi
+          limits:
+            cpu: "1"
+            memory: 512Mi
+        startupProbe:
+          httpGet:
+            path: /readyz
+            port: health
+          periodSeconds: 2
+          failureThreshold: 120
+        readinessProbe:
+          httpGet:
+            path: /readyz
+            port: health
+          periodSeconds: 2
+          failureThreshold: 1
+        livenessProbe:
+          httpGet:
+            path: /healthz
+            port: health
+          periodSeconds: 10
+          failureThreshold: 3
+        envFrom:
+        - configMapRef:
+            name: login-olares-cli-allow-list
+        env:
+        - name: SHARED_LIB_PATH
+          value: "{{ .Values.sharedlib }}"
+        - name: BLUEZ_DBUS_PROXY_IMAGE
+          value: "beclab/bluez-dbus-proxy:0.1.0"
+        - name: MESH_IN_AGENT_IMAGE
+          value: "beclab/mesh-in-agent:1.30.0-r5"
+        - name: MESH_OUT_AGENT_IMAGE
+          value: "beclab/mesh-out-agent:1.30.0-r4"
+        volumeMounts:
+        - name: certs
+          mountPath: /etc/certs
+          readOnly: true
+      volumes:
+      - name: config-san
+        configMap:
+          name: app-admission-san-cnf
+          items:
+            - key: san.cnf
+              path: san.cnf
+      - name: certs
+        emptyDir: {}
+---
+apiVersion: v1
+kind: Service
+metadata:
+  name: app-admission
+  namespace: os-framework
+spec:
+  selector:
+    tier: app-admission
+  ports:
+  - name: webhook
+    port: 8433
+    targetPort: webhook
+    protocol: TCP
```

**File**: `framework/app-service/.olares/config/cluster/deploy/appservice_deploy.yaml` (modified, +1/-11)
```diff
@@ -180,13 +180,11 @@ spec:
       priorityClassName: "system-cluster-critical"
       containers:
       - name: app-service
-        image: beclab/app-service:0.7.3
+        image: beclab/app-service:1.12.9-e4dee2512
         imagePullPolicy: IfNotPresent
         ports:
         - containerPort: 6755
           name: api
-        - containerPort: 8433
-          name: webhook
         - containerPort: 8444
           name: jwks
         securityContext:
@@ -219,10 +217,6 @@ spec:
           value: "beclab/bluez-dbus-proxy:0.1.0"
         - name: JOB_IMAGE
           value: "beclab/upgrade-job:0.1.7"
-        - name: MESH_IN_AGENT_IMAGE
-          value: "beclab/mesh-in-agent:1.30.0-r5"
-        - name: MESH_OUT_AGENT_IMAGE
-          value: "beclab/mesh-out-agent:1.30.0-r4"
         - name: SHARED_LIB_PATH
           value: {{ .Values.sharedlib }}
         - name: CLUSTER_CPU_THRESHOLD
@@ -331,10 +325,6 @@ spec:
     port: 6755
     targetPort: 6755
     protocol: TCP
-  - name: webhook
-    port: 8433
-    protocol: TCP
-    targetPort: 8433
   - name: jwks
     port: 8444
     protocol: TCP
```

**File**: `framework/app-service/Dockerfile.admission` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+# Build the manager binary
+FROM golang:1.26.0 as builder
+
+WORKDIR /workspace
+# Copy the Go Modules manifests
+COPY go.mod github.com/beclab/Olares/framework/app-service/go.mod
+COPY go.sum github.com/beclab/Olares/framework/app-service/go.sum
+
+ENV GOPRIVATE=github.com/beclab/oac \
+    GONOSUMDB=github.com/beclab/oac \
+    GONOPROXY=github.com/beclab/oac
+
+# Prefer GIT_CONFIG_* over `git config --global` so the PAT never lands in
+# /root/.gitconfig (and thus never in builder image layers / cache).
+RUN --mount=type=secret,id=github_token \
+    TOKEN="$(cat /run/secrets/github_token)" && \
+    cd github.com/beclab/Olares/framework/app-service && \
+    GIT_CONFIG_COUNT=1 \
+    GIT_CONFIG_KEY_0="url.https://x-access-token:${TOKEN}@github.com/.insteadof" \
+    GIT_CONFIG_VALUE_0="https://github.com/" \
+    go mod download
+
+# Copy the go source
+COPY cmd/ github.com/beclab/Olares/framework/app-service/cmd/
+COPY pkg/ github.com/beclab/Olares/framework/app-service/pkg/
+
+# Build
+RUN cd github.com/beclab/Olares/framework/app-service && \
+    CGO_ENABLED=0 go build -ldflags="-s -w" -a -o app-admission ./cmd/app-admission
+
+# Use distroless as minimal base image to package the manager binary
+# Refer to https://github.com/GoogleContainerTools/distroless for more details
+FROM beclab/distroless-static:debug
+WORKDIR /
+COPY --from=builder /workspace/github.com/beclab/Olares/framework/app-service/app-admission .
+
+ENTRYPOINT ["/app-admission"]
+USER 65532:65532
```

**File**: `framework/app-service/Makefile` (modified, +8/-3)
```diff
@@ -61,7 +61,7 @@ test: manifests generate fmt vet envtest ## Run tests.
 # Packages with reliable, cluster-independent tests. Other packages
 # (pkg/kubesphere, pkg/task) require a live cluster and pkg/utils carries a
 # pre-existing environment-dependent test, so they are excluded from CI.
-TEST_UNIT_PKGS ?= ./controllers/... ./pkg/apiserver/... ./pkg/appcfg/... ./pkg/appinstaller/... ./pkg/compute/... ./pkg/tapr/... ./pkg/utils/app/...
+TEST_UNIT_PKGS ?= ./controllers/... ./pkg/apiserver/... ./pkg/admission/... ./pkg/systemenv/... ./pkg/webhook/... ./pkg/attachments/... ./pkg/appcfg/... ./pkg/appinstaller/... ./pkg/compute/... ./pkg/tapr/... ./pkg/utils/app/...
 
 .PHONY: test-unit
 test-unit: envtest handler-contract-check ## Run the curated unit + integration suite with the race detector (skips manifests/generate/fmt/vet regeneration).
@@ -101,8 +101,9 @@ lint: handler-contract-check ## Full lint pass. Delegates to golangci-lint when
 ##@ Build app-service
 
 .PHONY: build
-build: generate fmt vet ## Build app-service binary.
-	go build -o bin/app-service ./cmd/app-service/main.go
+build: generate fmt vet ## Build app-service and app-admission binaries.
+	go build -o bin/app-service ./cmd/app-service
+	go build -o bin/app-admission ./cmd/app-admission
 
 .PHONY: run
 run: manifests generate fmt vet ## Run a controller from your host.
@@ -179,3 +180,7 @@ $(CONTROLLER_GEN): $(LOCALBIN)
 envtest: $(ENVTEST) ## Download envtest-setup locally if necessary.
 $(ENVTEST): $(LOCALBIN)
 	test -s $(LOCALBIN)/setup-envtest || GOBIN=$(LOCALBIN) go install sigs.k8s.io/controller-runtime/tools/setup-envtest@$(ENVTEST_VERSION)
+
+.PHONY: build-admission
+build-admission: ## Build the standalone admission binary.
+	go build -o bin/app-admission ./cmd/app-admission
```

**File**: `framework/app-service/cmd/app-admission/main.go` (added, +107/-0)
```diff
@@ -0,0 +1,107 @@
+package main
+
+import (
+	"context"
+	"errors"
+	"flag"
+	"fmt"
+	"os"
+	"os/signal"
+	"syscall"
+	"time"
+
+	"github.com/beclab/Olares/framework/app-service/pkg/admission"
+	"github.com/beclab/Olares/framework/app-service/pkg/utils"
+	"github.com/beclab/Olares/framework/app-service/pkg/webhook"
+	appv1alpha1 "github.com/beclab/api/api/app.bytetrade.io/v1alpha1"
+	sysv1alpha1 "github.com/beclab/api/api/sys.bytetrade.io/v1alpha1"
+	iamv1alpha2 "github.com/beclab/api/iam/v1alpha2"
+	"k8s.io/apimachinery/pkg/runtime"
+	clientgoscheme "k8s.io/client-go/kubernetes/scheme"
+	_ "k8s.io/client-go/plugin/pkg/client/auth"
+	"k8s.io/klog/v2"
+	ctrl "sigs.k8s.io/controller-runtime"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+	"sigs.k8s.io/controller-runtime/pkg/log/zap"
+)
+
+const (
+	admissionListenAddress = ":8433"
+	healthProbeBindAddress = ":6081"
+)
+
+func main() {
+	klog.InitFlags(nil)
+	flag.Parse()
+	ctrl.SetLogger(zap.New())
+	ctx, cancel := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
+	defer cancel()
+	if err := run(ctx); err != nil {
+		klog.ErrorS(err, "app-admission failed")
+		os.Exit(1)
+	}
+}
+
+func run(ctx context.Context) error {
+	config, err := ctrl.GetConfig()
+	if err != nil {
+		return err
+	}
+
+	ctx, stopProcess := context.WithCancel(ctx)
+	defer stopProcess()
+	scheme := runtime.NewScheme()
+	for _, add := range []func(*runtime.Scheme) error{clientgoscheme.AddToScheme, appv1alpha1.AddToScheme, sysv1alpha1.AddToScheme, iamv1alpha2.AddToScheme} {
+		if err := add(scheme); err != nil {
+			return err
+		}
+	}
+	c, err := client.New(config, client.Options{Scheme: scheme})
+	if err != nil {
+		return err
+	}
+	initCtx, stopInit := context.WithTimeout(ctx, 60*time.Second)
+	defer stopInit()
+	// Run the dedicated environment manager for the process lifetime; wait for successful initial reconciles.
+	envErr := make(chan error, 1)
+	envReady := make(chan struct{})
+	go func() { envErr <- admission.SyncEnvironment(ctx, config, envReady) }()
+	select {
+	case <-envReady:
+	case err := <-envErr:
+		if err == nil {
+			err = fmt.Errorf("SystemEnv manager stopped during startup")
+		}
+		return err
+	case <-initCtx.Done():
+		return initCtx.Err()
+	}
+	h, err := admission.NewHandler(config, c)
+	if err != nil {
+		return err
+	}
+	s := &admission.Server{Address: admissionListenAddress, ProbeAddress: healthProbeBindAddress, CertFile: utils.EnvOrDefault("WEBHOOK_TLS_CERT", "/etc/certs/server.crt"), KeyFile: utils.EnvOrDefault("WEBHOOK_TLS_KEY", "/etc/certs/server.key"), Handler: admission.Routes(h), DrainDelay: 5 * time.Second}
+	wh, err := webhook.New(config)
+	if err != nil {
+		return err
+	}
+	s.OnStarted = func(ctx context.Context) error {
+		return admission.RegisterOnStart(ctx, wh.Register)
+	}
+	serverErr := make(chan error, 1)
+	go func() { serverErr <- s.Run(ctx) }()
+	select {
+	case err := <-serverErr:
+		stopProcess()
+		envStopErr := <-envErr
+		return errors.Join(err, envStopErr)
+	case err := <-envErr:
+		unexpected := ctx.Err() == nil
+		stopProcess()
+		serverStopErr := <-serverErr
+		if unexpected && err == nil {
+			err = fmt.Errorf("SystemEnv manager stopped unexpectedly")
+		}
+		return errors.Join(err, serverStopErr)
+	}
+}
```

**File**: `framework/app-service/cmd/app-service/main.go` (modified, +16/-35)
```diff
@@ -12,6 +12,7 @@ import (
 	iamv1alpha2 "github.com/beclab/api/iam/v1alpha2"
 
 	"github.com/beclab/Olares/framework/app-service/controllers"
+	"github.com/beclab/Olares/framework/app-service/pkg/admission/bootstrap"
 	"github.com/beclab/Olares/framework/app-service/pkg/apiserver"
 	"github.com/beclab/Olares/framework/app-service/pkg/appcfg"
 	"github.com/beclab/Olares/framework/app-service/pkg/appinstaller"
@@ -37,7 +38,6 @@ import (
 	"github.com/beclab/Olares/framework/app-service/pkg/images"
 	"github.com/beclab/Olares/framework/app-service/pkg/mesh"
 	"github.com/beclab/Olares/framework/app-service/pkg/middlewareinstaller"
-	"github.com/beclab/Olares/framework/app-service/pkg/webhook"
 	appv1alpha1 "github.com/beclab/api/api/app.bytetrade.io/v1alpha1"
 	sysv1alpha1 "github.com/beclab/api/api/sys.bytetrade.io/v1alpha1"
 	"github.com/beclab/api/pkg/generated/clientset/versioned"
@@ -211,7 +211,6 @@ func main() {
 		os.Exit(1)
 	}
 
-
 	// ---------------------------------------------------------------
 	// applifecycle Runner wiring — LIVE MODE (cutover complete).
 	//
@@ -504,40 +503,22 @@ func main() {
 		os.Exit(1)
 	}
 
-	// start api server and wait for webhook listener before controllers reconcile
-	webhookReady := make(chan struct{})
-	func(ctx context.Context, errCh chan error, ksHost string, kubeConfig *rest.Config) {
-		go func() {
-			if err := runAPIServer(ctx, webhookReady, ksHost, kubeConfig, mgr.GetClient()); err != nil {
-				errCh <- err
-			}
-		}()
-	}(ictx, errCh, fmt.Sprintf("%s:%s", ksHost, ksPort), config)
-
-	select {
-	case <-webhookReady:
-		setupLog.Info("Webhook server is listening, starting controllers")
-	case <-ictx.Done():
-		os.Exit(1)
-	}
+	// The API may start independently; controllers must wait for admission endpoints.
+	go func() {
+		if err := runAPIServer(ictx, fmt.Sprintf("%s:%s", ksHost, ksPort), config, mgr.GetClient()); err != nil {
+			errCh <- err
+		}
+	}()
 
-	// Wait until Service Endpoints/EndpointSlice point at this pod before
-	// reconciling stop/scale paths that must pass admission webhooks.
-	epTimeout, epInterval := webhook.ParseServiceEndpointWaitConfig()
-	if err := webhook.WaitForServiceEndpointReady(
-		ictx,
-		kubeClient,
-		"os-framework",
-		"app-service",
-		webhook.ResolvePodIP(),
-		8433,
-		epTimeout,
-		epInterval,
-	); err != nil {
-		setupLog.Error(err, "Waiting for webhook service endpoint interrupted")
+	waitCtx, stopWaiting := context.WithTimeout(ictx, 3*time.Minute)
+	setupLog.Info("Waiting for admission service endpoints", "service", "os-framework/app-admission")
+	waitErr := bootstrap.WaitForServiceEndpoints(waitCtx, kubeClient, "os-framework", "app-admission", 8433)
+	stopWaiting()
+	if waitErr != nil {
+		cancelFunc()
+		setupLog.Error(waitErr, "Admission service did not become ready")
 		os.Exit(1)
 	}
-
 	setupLog.Info("Starting manager")
 	if err := mgr.Start(ictx); err != nil {
 		cancelFunc()
@@ -548,7 +529,7 @@ func main() {
 	cancelFunc()
 }
 
-func runAPIServer(ctx context.Context, webhookReady chan struct{}, ksHost string, kubeConfig *rest.Config, client client.Client) error {
+func runAPIServer(ctx context.Context, ksHost string, kubeConfig *rest.Config, client client.Client) error {
 	server, err := apiserver.New(ctx)
 	if err != nil {
 		return err
@@ -562,6 +543,6 @@ func runAPIServer(ctx context.Context, webhookReady chan struct{}, ksHost string
 		return err
 	}
 
-	err = server.Run(webhookReady)
+	err = server.Run()
 	return err
 }
```

#### Recent Merged Pull Requests:
- **PR #4566** (closed): docs: initialize Google Ads with production-only tracking (@yongheng2016)
- **PR #4564** (2026-12-02): fix(node-exporter): discover disks from sysfs and fall back when SMART is unavailable (@hysyeah)
- **PR #4562** (2026-12-02): feat: add app-admission workflow (@hysyeah)
- **PR #4561** (2026-12-02): feat: add app-admission workflow (@hysyeah)
- **PR #4560** (2026-12-02): app-service, cli: sync GPU binding code from #4551 to main (@dkeven)
- **PR #4559** (2026-12-02): refactor(app-service): extract admission webhooks into a standalone service (@hysyeah)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
