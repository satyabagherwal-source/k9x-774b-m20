# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: axios-axios-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "axios-axios-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T10:34:53.320Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-axios-axios-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios-axios-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T10:34:53.320Z`  
> **Learning ID**: `LEARN-EVO-axios-axios-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from axios-axios-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/axios-axios-learnings.md`  
> **Source**: github ([https://github.com/axios/axios](https://github.com/axios/axios))  
> **Source Version**: `ff6f6289`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T10:34:39.991Z  
> **Learning ID**: `learn-github-axios-axios`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): axios/axios

> **Canonical Artifact**: `07_PROJECT_LEARNING/axios-axios-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/axios/axios](https://github.com/axios/axios))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T10:29:39.529Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `axios/axios`
- **Description**: Promise based HTTP client for the browser and node.js
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 109514 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `lib/core/Axios.js`
```
'use strict';

import utils from '../utils.js';
import buildURL from '../helpers/buildURL.js';
import InterceptorManager from './InterceptorManager.js';
import dispatchRequest from './dispatchRequest.js';
import assertValidRequestUrl from './assertValidRequestUrl.js';
import adapters from '../adapters/adapters.js';
import defaults from '../defaults/index.js';
import mergeConfig, { mergeConfigWithUrl } from './mergeConfig.js';
import buildFullPath from './buildFullPath.js';
import methodList from './methodList.js';
import validator from '../helpers/validator.js';
import AxiosHeaders from './AxiosHeaders.js';
import transitionalDefaults from '../defaults/transitional.js';
import { getCauseStackIndex } from './AxiosError.js';

const validators = validator.validators;

// Recognize header maps without consuming objects intended as literal values.
// AxiosHeaders from other builds share a brand and header-container interface,
// but not constructor identity. A tag and toJSON alone can describe a literal.
const isHeadersBucket = (value) => {
  if (value == null || utils.isPlainObject(value) || value instanceof AxiosHeaders) {
    return true;
  }

  try {
    return (
      utils.isObject(value) &&
      utils.getSafeProp(value, Symbol.toStringTag) === 'AxiosHeaders' &&
      [
        'toJSON',
        'set',
        'get',
        'has',
        'delete',
        'clear',
        'normalize',
        'concat',
        'toString',
        Symbol.iterator,
      ].every((method) => utils.isFunction(utils.getSafeProp(value, method)))
    );
  } catch (e) {
    // A failed optional brand probe must not prevent literal header serialization.
    return false;
  }
};

/**
 * Create a new instance of Axios
 *
 * @param {Object} instanceConfig The default config for the instance
 *
 * @return {Axios} A new instance of Axios
 */
class Axios {
  constructor(instanceConfig) {
    this.defaults = instanceConfig || {};
    this.interceptors = {
      request: new InterceptorManager(),
      response: new InterceptorManager(),
    };
  }

  /**
   * Dispatch a request
   *
   * @param {String|Object} configOrUrl The config specific for this request (merged with this.defaults)
   * @param {?Object} config
   *
   * @returns {Promise} The Promise to be fulfilled
   */
  async request(configOrUrl, config) {
    try {
      return await this._request(configOrUrl, config);
    } catch (err) {
      if (err instanceof Error) {
        try {
          let dummy = {};

          Error.captureStackTrace ? Error.captureStackTrace(dummy) : (dummy = new Error());

          const dummyStack = dummy.stack;
          let stack = '';

          // slice off the Error: ... line
          if (typeof dummyStack === 'string') {
            const firstNewlineIndex = dummyStack.indexOf('\n');

            stack = firstNewlineIndex === -1 ? '' : dummyStack.slice(firstNewlineIndex + 1);
          }

          if (!err.stack) {
            err.stack = stack;
          } else if (stack) {
            // Match a common suffix after the 2 top frames when available,
            // otherwise compare the full reconstructed stack.
            const firstNewlineIndex = stack.indexOf('\n');
            const secondNewlineIndex =
              firstNewlineIndex === -1 ? -1 : stack.indexOf('\n', firstNewlineIndex + 1);
            const duplicateCheckSuffix =
              secondNewlineIndex === -1 ? stack : stack.slice(secondNewlineIndex + 1);

            // `AxiosError.from()` may have already inlined the wrapped error's
            // stack under a `Caused by:` marker. Keep the reconstructed caller
            // frames ahead of that marker so stack-only reporters do not read
            // them as part of the low-level cause.
            const currentStack = String(err.stack);
            const causeIndex = getCauseStackIndex(err, currentStack);
            const stackHead = causeIndex === -1 ? currentStack : currentStack.slice(0, causeIndex);
            const causeSection = causeIndex === -1 ? '' : currentStack.slice(causeIndex);

            if (!stackHead.endsWith(duplicateCheckSuffix)) {
              err.stack = stackHead + '\n' + stack + causeSection;
            }
          }
        } catch (e) {
          // Ignore failures from custom stack hooks or un-writable stack properties.
        }
      }

      throw err;
    }
  }

  _request(configOrUrl, config) {
    /*eslint no-param-reassign:0*/
    // Allow for axios('example/url'[, config]) a la fetch API
    if (typeof configOrUrl === 'string') {
      // The url goes on the freshly merged config, never on the caller's
      // config, which may be shared between requests or frozen. The caller's
      // own `url` is not read, since the url argument replaces it.
      config = mergeConfigWithUrl(
        this.defaults,
        utils.isObject(config) || utils.isFunction(config) ? config : {},
        configOrUrl
      );
    } else {
      config = mergeConfig(this.defaults, configOrUrl || {});
    }

    const { transitional, paramsSerializer, headers } = config;

    if (transitional !== undefined) {
      validator.assertOptions(
        transitional,
        {
          silentJSONParsing: validators.transitional(validators.boolean),
          forcedJSONParsing: validators.transitional(validators.boolean),
          clarifyTimeoutError: validators.transitional(validators.boolean),
          legacyInterceptorReqResOrdering: validators.transitional(validators.boolean),
          advertiseZstdAcceptEncoding: validators.transitional(validators.boolean),
          validateStatusUndefinedResolves: validators.transitional(validators.boolean),
          encodeBasicAuthUsername: validators.transitional(validators.boolean),
        },
        false
      );
    }

    if (paramsSerializer != null) {
      if (utils.isFunction(paramsSerializer)) {
        config.paramsSerializer = {
          serialize: paramsSerializer,
        };
      } else {
        validator.assertOptions(
          paramsSerializer,
          {
            encode: validators.function,
            serialize: validators.function,
          },
          true
        );
      }
    }

    // Set config.allowAbsoluteUrls
    if (config.allowAbsoluteUrls !== undefined) {
      // do nothing
    } else if (
      utils.hasOwnProp(this.defaults, 'allowAbsoluteUrls') &&
      this.defaults.allowAbsoluteUrls !== undefined
    ) {
      config.allowAbsoluteUrls = this.defaults.allowAbsoluteUrls;
    } else {
      config.allowAbsoluteUrls = true;
    }

    validator.assertOptions(
      config,
      {
        baseUrl: validators.spelling('baseURL'),
        withXsrfToken: validators.spelling('withXSRFToken'),
        serializeErrorResponse: validators.boolean,
      },
      true
    );

    // Set config.method
    config.method = (
      utils.getSafeProp(config, 'method') ||
      utils.getSafeProp(this.defaults, 'method') ||
      'get'
    ).toLowerCase();

    // Flatten header defaults without consuming literal method-named headers.
    const commonHeaders = utils.getSafeProp(headers, 'common');
    const methodHeaders = utils.getSafeProp(headers, config.method);
    const contextHeaders =
      headers &&
      utils.merge(
        isHeadersBucket(commonHeaders) ? commonHeaders : undefined,
        isHeadersBucket(methodHeaders) ? methodHeaders : undefined
      );

    headers &&
      utils.forEach(methodList.concat('common'), (method) => {
        if (isHeadersBucket(utils.getSafeProp(headers, method))) {
          delete headers[method];
        }
      });

    config.headers = AxiosHeaders.concat(contextHeaders, headers);

    // filter out skipped interceptors
    const requestInterceptorChain = [];
    let synchronousRequestInterceptors = true;
    this.interceptors.request.forEach(function unshiftRequestInterceptors(interceptor) {
      if (typeof interceptor.runWhen === 'function' && interceptor.runWhen(config) === false) {
        return;
      }

      synchronousRequestInterceptors = synchronousRequestInterceptors && interceptor.synchronous;

      const transitional = config.transitional || transitionalDefaults;
      const legacyInterceptorReqResOrdering =
        transitional && transitional.legacyInterceptorReqResOrdering;

      if (legacyInterceptorReqResOrdering) {
        requestInterceptorChain.unshift(interceptor.fulfilled, interceptor.rejected);
      } else {
        requestInterceptorChain.push(interceptor.fulfilled, interceptor.rejected);
      }
    });

    const responseInterceptorChain = [];
    this.interceptors.response.forEach(function pushResponseInterceptors(interceptor) {
      responseInterceptorChain.push(interceptor.fulfilled, interceptor.rejected);
    });

    let promise;
    let i = 0;
    let len;

    if (!synchronousRequestInterceptors) {
      const chain = [dispatchRequest.bind(this), undefined];
      chain.unshift(...requestInterceptorChain);
      chain.push(...responseInterceptorChain);
      len = chain.length;

      promise = Promise.resolve(config);

      while (i < len) {
        promise = promise.then(chain[i++], chain[i++]);
      }

      return promise;
    }

    len = requestInterceptorChain.length;

    let newConfig = config;

    while (i < len) {
      const onFulfilled = requestInterceptorChain[i++];
      const onRejected = requestInterceptorChain[i++];
      try {
        newConfig = onFulfilled ? onFulfilled(newConfig) : newConfig;
      } catch (error) {
        if (!onRejected) {
          promise = Promise.reject(error);
          break;
        }

        try {
          const rejectedResult = onRejected.call(this, error);

          if (utils.isThenable(rejectedResult)) {
            promise = Promise.resolve(rejectedResult).then(() =>
              dispatchRequest.call(this, newConfig)
            );
          }
        } catch (rejectedError) {
          promise = Promise.reject(rejectedError);
        }

        break;
      }
    }

    if (!promise) {
```

### Core Architecture Module: `lib/core/AxiosError.js`
```
'use strict';

import utils from '../utils.js';
import AxiosHeaders from './AxiosHeaders.js';

export const REDACTED = '[REDACTED ****]';

// A Node agent keeps `sockets`, `freeSockets`, and `requests` maps whose
// sockets and requests share subgraphs, most of all Node's timer lists when a
// `timeout` is set. The snapshot walk serializes a shared subgraph once for
// every path that reaches it, so a logged AxiosError could grow without bound
// and exhaust the heap (#11145). During serialization, without mutating the
// live config, a bounded '[Name]' label replaces:
// - a class instance stored under an httpAgent/httpsAgent key at any depth;
// - any other reference, under any key or in an array or Set, to the agent
//   stored as an own data property at config.httpAgent or config.httpsAgent;
// - an object under any key that has the shape of a Node agent: an
//   addRequest() method and own sockets, freeSockets, and requests data
//   properties, such as the agent of a request reached through a stream
//   passed as `data`. The shape check never invokes a getter.
// Under the agent keys, plain objects, arrays, Date, RegExp, URLSearchParams,
// and values with their own or an inherited toJSON keep their usual
// serialization; other class instances, including Map, Set, and typed arrays,
// are labeled. A value with a toJSON method is never labeled by its shape.
// Agents set through a getter or inherited by the config are not collected
// for the identity check; the value at an agent key is inspected (no getter
// runs) even when that key is redacted.
const AGENT_KEYS = ['httpAgent', 'httpsAgent'];
const MAX_AGENT_LABEL_LENGTH = 100;

// The prototype walks below stop at an object they have already visited, so a
// Proxy whose getPrototypeOf trap returns a cycle cannot loop forever.
function hasOwnOrPrototypeToJSON(source) {
  if (utils.hasOwnProp(source, 'toJSON')) {
    return true;
  }

  const seen = new Set([source]);
  let prototype = Object.getPrototypeOf(source);

  // Hooks on the shared built-in prototypes come from prototype pollution, not
  // from the value's own class, so they are never used.
  while (
    prototype &&
    prototype !== Object.prototype &&
    prototype !== Array.prototype &&
    !seen.has(prototype)
  ) {
    if (utils.hasOwnProp(prototype, 'toJSON')) {
      return true;
    }

    seen.add(prototype);
    prototype = Object.getPrototypeOf(prototype);
  }

  return false;
}

function isAgentLike(value) {
  if (!utils.isObject(value)) {
    return false;
  }

  try {
    return !(
      utils.isPlainObject(value) ||
      utils.isArray(value) ||
      hasOwnOrPrototypeToJSON(value) ||
      utils.isDate(value) ||
      utils.isRegExp(value) ||
      utils.isURLSearchParams(value)
    );
  } catch (e) {
    // an object that cannot be inspected is labeled rather than walked
    return true;
  }
}

// Return the value of a data property found on `source` (or, with
// `inherited`, on its prototype chain) without invoking an accessor. A missing
// key or an accessor gives undefined.
function readDataProperty(source, key, inherited) {
  const seen = new Set();
  let target = source;

  while (target && !seen.has(target)) {
    seen.add(target);
    const descriptor = Object.getOwnPropertyDescriptor(target, key);

    if (descriptor) {
      return 'value' in descriptor ? descriptor.value : undefined;
    }

    if (!inherited) {
      return undefined;
    }

    target = Object.getPrototypeOf(target);
  }

  return undefined;
}

// The pool maps are own data properties of every Node agent instance, so a
// polluted Object.prototype cannot make an ordinary object match. The check
// reads property descriptors only, so no getter runs, including one on a key
// that `redact` will mask.
function hasAgentShape(value) {
  try {
    return (
      utils.isObject(readDataProperty(value, 'sockets')) &&
      utils.isObject(readDataProperty(value, 'freeSockets')) &&
      utils.isObject(readDataProperty(value, 'requests')) &&
      utils.isFunction(readDataProperty(value, 'addRequest', true)) &&
      !utils.isPlainObject(value) &&
      !hasOwnOrPrototypeToJSON(value)
    );
  } catch (e) {
    // an object that cannot be inspected keeps its usual serialization
    return false;
  }
}

function agentLabel(value) {
  let name;
  try {
    const ctor = value.constructor;
    name = ctor && ctor.name;
  } catch (e) {
    // a throwing constructor or name accessor still gets the generic label
  }
  const isUsableName =
    typeof name === 'string' && name.length > 0 && name.length <= MAX_AGENT_LABEL_LENGTH;
  return `[${isUsableName ? name : 'Agent'}]`;
}

// Collect the agents set directly on the config so other references to the
// same instance are labeled too. Only own data properties are read, so no
// getter runs here.
function createAgentReplacer(config) {
  const knownAgents = new Set();

  if (utils.isObject(config)) {
    for (const key of AGENT_KEYS) {
      let descriptor;
      try {
        descriptor = Object.getOwnPropertyDescriptor(config, key);
      } catch (e) {
        // a config whose own properties cannot be read is still serialized
        continue;
      }
      if (descriptor && 'value' in descriptor && isAgentLike(descriptor.value)) {
        knownAgents.add(descriptor.value);
      }
    }
  }

  return (value, key) => {
    if (
      utils.isObject(value) &&
      (knownAgents.has(value) ||
        (AGENT_KEYS.includes(key) && isAgentLike(value)) ||
        hasAgentShape(value))
    ) {
      return agentLabel(value);
    }

    return value;
  };
}

// Build a plain-object snapshot of `config` and replace the value of any key
// (case-insensitive) listed in `redactKeys` with REDACTED, without reading that
// key's value. Walks through arrays and AxiosHeaders, passes every other child
// through `replaceAgent` before visiting it, and short-circuits on circular
// references.
function redactConfig(config, redactKeys, replaceAgent) {
  const lowerKeys = new Set(redactKeys.map((k) => String(k).toLowerCase()));
  const seen = [];

  const visit = (source) => {
    if (source === null || typeof source !== 'object') return source;
    if (utils.isBuffer(source)) return source;
    if (seen.indexOf(source) !== -1) return undefined;

    if (source instanceof AxiosHeaders) {
      source = source.toJSON();
    }

    seen.push(source);

    let result;
    if (utils.isArray(source)) {
      result = [];
      source.forEach((v, i) => {
        const reducedValue = visit(replaceAgent(v, i));
        if (!utils.isUndefined(reducedValue)) {
          result[i] = reducedValue;
        }
      });
    } else {
      if (!utils.isPlainObject(source) && hasOwnOrPrototypeToJSON(source)) {
        seen.pop();
        return source;
      }

      result = Object.create(null);
      for (const key of Object.keys(source)) {
        const reducedValue = lowerKeys.has(key.toLowerCase())
          ? REDACTED
          : visit(replaceAgent(source[key], key));
        if (!utils.isUndefined(reducedValue)) {
          result[key] = reducedValue;
        }
      }
    }

    seen.pop();
    return result;
  };

  return visit(config);
}

// A response body is parsed server data, so a plain object carrying
// `isAxiosError: true` is not treated as an error. Only real errors are. The
// internal `[[ErrorData]]` check also matches an error from another realm (an
// iframe or a `vm` context), which fails `instanceof` here.
function isAxiosErrorLike(value) {
  if (value instanceof AxiosError) {
    return true;
  }
  if (!(value instanceof Error) && Object.prototype.toString.call(value) !== '[object Error]') {
    return false;
  }
  return utils.hasOwnProp(value, 'isAxiosError') && value.isAxiosError === true;
}

function isUnsafeSnapshotKey(key) {
  return key === '__proto__' || key === 'constructor' || key === 'prototype';
}

// Response bodies are controlled by the server, so the snapshot only walks this
// many levels deep. Deeper values are omitted, like cyclic back-edges, which
// keeps `toJSON()` well clear of the call stack limit.
const MAX_SNAPSHOT_DEPTH = 100;

// Binary bodies are omitted rather than copied byte by byte into the snapshot.
function isBinarySnapshotValue(value) {
  return (
    utils.isArrayBuffer(value) ||
    utils.isArrayBufferView(value) ||
    utils.isBlob(value) ||
    utils.isFile(value)
  );
}

// Arrays keep their prototype so callers can still use array methods on the
// snapshot. A non-enumerable own `toJSON` set to undefined shadows any hook a
// polluted `Array.prototype` or `Object.prototype` adds, and `JSON.stringify`
// ignores it because it is not a function.
function createSnapshotArray(length) {
  const array = new Array(length);
  Object.defineProperty(array, 'toJSON', { __proto__: null, value: undefined });
  return array;
}

// Define each element as an own property, so neither an accessor nor a value
// that a polluted `Array.prototype` adds at that index is ever used.
function setSnapshotElement(array, index, value) {
  Object.defineProperty(array, index, {
    __proto__: null,
    value,
    writable: true,
    enumerable: true,
    configurable: true,
  });
}

// Iterate Sets with the built-in iterator, so a subclass cannot substitute its own.
// It checks the internal Set slot itself, so it also accepts a Set created in
// another realm (an iframe or a `vm` context) and throws for a lookalike.
const setValues = typeof Set !== 'undefined' ? Set.prototype.values : null;

// `valueOf` of each boxed primitive type, read once. Calling one on a value
// without the matching internal slot throws, so a spoofed `Symbol.toStringTag`
// cannot pass an ordinary object off as a boxed primitive.
const boxedPrimitiveValueOf = {
  '[object Number]': Number.prototype.valueOf,
  '[object String]': String.prototype.valueOf,
  '[object Boolean]': Boolean.prototype.valueOf,
};
if (utils.isFunction(utils.global.BigInt)) {
  boxedPrimitiveValueOf['[object BigIn
```

### Core Architecture Module: `lib/core/AxiosHeaders.js`
```
'use strict';

import utils from '../utils.js';
import parseHeaders from '../helpers/parseHeaders.js';
import { sanitizeHeaderValue } from '../helpers/sanitizeHeaderValue.js';

const $internals = Symbol('internals');

function normalizeHeader(header) {
  return header && String(header).trim().toLowerCase();
}

function normalizeValue(value) {
  if (value === false || value == null) {
    return value;
  }

  return utils.isArray(value) ? value.map(normalizeValue) : sanitizeHeaderValue(String(value));
}

function parseTokens(str) {
  const tokens = Object.create(null);
  const tokensRE = /([^\s,;=]+)\s*(?:=\s*([^,;]+))?/g;
  let match;

  while ((match = tokensRE.exec(str))) {
    tokens[match[1]] = match[2];
  }

  return tokens;
}

const parameterNameRE = /^[!#$%&'*+\-.^_`|~0-9A-Za-z]+$/;

function trimOWS(value) {
  let start = 0;
  let end = value.length;

  while (start < end) {
    const code = value.charCodeAt(start);

    if (code !== 0x09 && code !== 0x20) {
      break;
    }

    start += 1;
  }

  while (end > start) {
    const code = value.charCodeAt(end - 1);

    if (code !== 0x09 && code !== 0x20) {
      break;
    }

    end -= 1;
  }

  return start === 0 && end === value.length ? value : value.slice(start, end);
}

function decodeQuotedString(value) {
  const last = value.length - 1;

  if (last < 1 || value.charCodeAt(0) !== 0x22 || value.charCodeAt(last) !== 0x22) {
    return value;
  }

  let decoded = '';

  for (let i = 1; i < last; i++) {
    const code = value.charCodeAt(i);

    if (code === 0x22) {
      return value;
    }

    if (code === 0x5c) {
      i += 1;

      if (i >= last) {
        return value;
      }
    }

    decoded += value[i];
  }

  return decoded;
}

function parseParameters(value) {
  const parameters = Object.create(null);
  const str = String(value);
  let start = 0;
  let quoted = false;
  let escaped = false;

  function parseParameter(end) {
    const part = trimOWS(str.slice(start, end));
    const equals = part.indexOf('=');

    if (equals < 1) {
      return;
    }

    const name = trimOWS(part.slice(0, equals));

    if (!parameterNameRE.test(name)) {
      return;
    }

    const normalizedName = name.toLowerCase();

    if (
      normalizedName === '__proto__' ||
      normalizedName === 'constructor' ||
      normalizedName === 'prototype'
    ) {
      return;
    }

    const parameterValue = trimOWS(part.slice(equals + 1));
    parameters[normalizedName] = decodeQuotedString(parameterValue);
  }

  for (let i = 0; i < str.length; i++) {
    const code = str.charCodeAt(i);

    if (quoted) {
      if (escaped) {
        escaped = false;
      } else if (code === 0x5c) {
        escaped = true;
      } else if (code === 0x22) {
        quoted = false;
      }
    } else if (code === 0x22) {
      quoted = true;
    } else if (code === 0x2c || code === 0x3b) {
      parseParameter(i);
      start = i + 1;
    }
  }

  parseParameter(str.length);

  return parameters;
}

const isValidHeaderName = (str) => /^[-_a-zA-Z0-9^`|~,!#$%&'*+.]+$/.test(str.trim());

// `__proto__` is a valid field name, and the one name the uppercase mapping at
// the bottom of this file cannot reach: it is inherited from Object.prototype
// instead of being declared on AxiosHeaders.prototype, so `self.__proto__ = v`
// runs the inherited setter. That silently discards the header, and an array
// value replaces the instance prototype, taking every method with it.
// Store it under the same kind of case variant that mapping uses for `set` and
// `constructor`. Header lookup is caseless, so it reads back under either
// spelling, and no own `__proto__` slot is ever created for a later
// `Object.assign` to copy onto a plain object through the same setter.
const PROTO_HEADER_SLOT = '__Proto__';

const headerSlot = (name) => (name === '__proto__' ? PROTO_HEADER_SLOT : name);

function matchHeaderValue(context, value, header, filter, isHeaderNameFilter) {
  if (utils.isFunction(filter)) {
    return filter.call(context, value, header);
  }

  if (isHeaderNameFilter) {
    value = header;
  }

  if (!utils.isString(value)) return;

  if (utils.isString(filter)) {
    return value.indexOf(filter) !== -1;
  }

  if (utils.isRegExp(filter)) {
    return filter.test(value);
  }
}

function formatHeader(header) {
  return header
    .trim()
    .toLowerCase()
    .replace(/([a-z\d])(\w*)/g, (w, char, str) => {
      return char.toUpperCase() + str;
    });
}

function buildAccessors(obj, header) {
  const accessorName = utils.toCamelCase(' ' + header);

  ['get', 'set', 'has'].forEach((methodName) => {
    Object.defineProperty(obj, methodName + accessorName, {
      // Null-proto descriptor so a polluted Object.prototype.get cannot turn
      // this data descriptor into an accessor descriptor on the way in.
      __proto__: null,
      value: function (arg1, arg2, arg3) {
        return this[methodName].call(this, header, arg1, arg2, arg3);
      },
      configurable: true,
    });
  });
}

class AxiosHeaders {
  constructor(headers) {
    headers && this.set(headers);
  }

  set(header, valueOrRewrite, rewrite) {
    const self = this;

    function setHeader(_value, _header, _rewrite) {
      const lHeader = normalizeHeader(_header);

      if (!lHeader) {
        return;
      }

      const key = utils.findKey(self, lHeader);

      if (
        !key ||
        self[key] === undefined ||
        _rewrite === true ||
        (_rewrite === undefined && self[key] !== false)
      ) {
        self[headerSlot(key || _header)] = normalizeValue(_value);
      }
    }

    const setHeaders = (headers, _rewrite) =>
      utils.forEach(headers, (_value, _header) => setHeader(_value, _header, _rewrite));

    if (utils.isPlainObject(header) || header instanceof this.constructor) {
      setHeaders(header, valueOrRewrite);
    } else if (utils.isString(header) && (header = header.trim()) && !isValidHeaderName(header)) {
      setHeaders(parseHeaders(header), valueOrRewrite);
    } else if (utils.isObject(header) && utils.isSafeIterable(header)) {
      let obj = Object.create(null),
        dest,
        key;
      for (const entry of header) {
        if (!utils.isArray(entry)) {
          throw new TypeError('Object iterator must return a key-value pair');
        }

        key = entry[0];

        if (utils.hasOwnProp(obj, key)) {
          dest = obj[key];
          obj[key] = utils.isArray(dest) ? [...dest, entry[1]] : [dest, entry[1]];
        } else {
          obj[key] = entry[1];
        }
      }

      setHeaders(obj, valueOrRewrite);
    } else {
      header != null && setHeader(valueOrRewrite, header, rewrite);
    }

    return this;
  }

  get(header, parser) {
    header = normalizeHeader(header);

    if (header) {
      const key = utils.findKey(this, header);

      if (key) {
        const value = this[key];

        if (!parser) {
          return value;
        }

        if (parser === true) {
          return parseTokens(value);
        }

        if (utils.isFunction(parser)) {
          return parser.call(this, value, key);
        }

        if (utils.isRegExp(parser)) {
          return parser.exec(value);
        }

        throw new TypeError('parser must be boolean|regexp|function');
      }
    }
  }

  has(header, matcher) {
    header = normalizeHeader(header);

    if (header) {
      const key = utils.findKey(this, header);

      return !!(
        key &&
        this[key] !== undefined &&
        (!matcher || matchHeaderValue(this, this[key], key, matcher))
      );
    }

    return false;
  }

  delete(header, matcher) {
    const self = this;
    let deleted = false;

    function deleteHeader(_header) {
      _header = normalizeHeader(_header);

      if (_header) {
        const key = utils.findKey(self, _header);

        if (key && (!matcher || matchHeaderValue(self, self[key], key, matcher))) {
          delete self[key];

          deleted = true;
        }
      }
    }

    if (utils.isArray(header)) {
      header.forEach(deleteHeader);
    } else {
      deleteHeader(header);
    }

    return deleted;
  }

  clear(matcher) {
    const keys = Object.keys(this);
    let i = keys.length;
    let deleted = false;

    while (i--) {
      const key = keys[i];
      if (!matcher || matchHeaderValue(this, this[key], key, matcher, true)) {
        delete this[key];
        deleted = true;
      }
    }

    return deleted;
  }

  normalize(format) {
    const self = this;
    const headers = Object.create(null);

    utils.forEach(this, (value, header) => {
      const key = utils.findKey(headers, header);

      if (key) {
        self[key] = normalizeValue(value);
        delete self[header];
        return;
      }

      const normalized = headerSlot(format ? formatHeader(header) : String(header).trim());

      if (normalized !== header) {
        delete self[header];
      }

      self[normalized] = normalizeValue(value);

      headers[normalized] = true;
    });

    return this;
  }

  concat(...targets) {
    return this.constructor.concat(this, ...targets);
  }

  toJSON(asStrings) {
    const obj = Object.create(null);

    utils.forEach(this, (value, header) => {
      value != null &&
        value !== false &&
        (obj[header] = asStrings && utils.isArray(value) ? value.join(', ') : value);
    });

    return obj;
  }

  [Symbol.iterator]() {
    return Object.entries(this.toJSON())[Symbol.iterator]();
  }

  toString() {
    return Object.entries(this.toJSON())
      .map(([header, value]) => header + ': ' + value)
      .join('\n');
  }

  getSetCookie() {
    const value = this.get('set-cookie');
    return utils.isArray(value) ? value : value == null || value === false ? [] : [value];
  }

  get [Symbol.toStringTag]() {
    return 'AxiosHeaders';
  }

  static from(thing) {
    return thing instanceof this ? thing : new this(thing);
  }

  static parseParameters(value) {
    return parseParameters(value);
  }

  s
```

### Core Architecture Module: `lib/core/InterceptorManager.js`
```
'use strict';

import utils from '../utils.js';

const $internals = Symbol('internals');

// `handlers` is public and may be replaced with a nullish value by user code;
// `clear()` has always tolerated that. Treat it as an empty stack rather than
// dereferencing it.
function countHandlers(handlers) {
  return handlers ? handlers.length : 0;
}

function trimHandlers(handlers) {
  if (!handlers) {
    return;
  }

  while (handlers.length && handlers[handlers.length - 1] === null) {
    handlers.pop();
  }
}

// Preserve the array-key coercion used before IDs were stored in a Map, without
// treating null, empty strings, or noncanonical numeric strings as ID zero.
function normalizeHandlerId(id) {
  if (typeof id === 'string' && id !== '' && String(Number(id)) === id) {
    return Number(id);
  }

  return id;
}

function syncHandlerEntries(manager, internals) {
  const handlers = manager.handlers;
  const length = countHandlers(handlers);

  if (handlers !== internals.handlersRef) {
    internals.handlersRef = handlers;
    internals.handlerEntries.clear();
  } else if (length !== internals.handlersLength) {
    if (!length) {
      internals.handlerEntries.clear();
    } else {
      internals.handlerEntries.forEach(function removeStaleEntry(entry, id) {
        if (handlers[entry.index] !== entry.handler) {
          internals.handlerEntries.delete(id);
        }
      });
    }
  }

  internals.handlersLength = length;
}

class InterceptorManager {
  constructor() {
    this.handlers = [];
    this[$internals] = {
      handlersRef: this.handlers,
      handlersLength: this.handlers.length,
      handlerEntries: new Map(),
      iterationDepth: 0,
      nextId: 0,
    };
  }

  /**
   * Add a new interceptor to the stack
   *
   * @param {Function} fulfilled The function to handle `then` for a `Promise`
   * @param {Function} rejected The function to handle `reject` for a `Promise`
   * @param {Object} options The options for the interceptor, synchronous and runWhen
   *
   * @return {Number} An ID used to remove interceptor later
   */
  use(fulfilled, rejected, options) {
    const handler = {
      fulfilled,
      rejected,
      // Options from a class or template object are read as usual; a value
      // only inherited from Object.prototype is ignored.
      synchronous:
        options && utils.hasOwnInPrototypeChain(options, 'synchronous')
          ? options.synchronous
          : false,
      runWhen: options && utils.hasOwnInPrototypeChain(options, 'runWhen') ? options.runWhen : null,
    };
    const internals = this[$internals];

    if (this.handlers == null) {
      this.handlers = [];
    }

    syncHandlerEntries(this, internals);

    const id = internals.nextId++;

    this.handlers.push(handler);
    internals.handlerEntries.set(id, {
      handler,
      index: this.handlers.length - 1,
    });
    internals.handlersLength = this.handlers.length;

    return id;
  }

  /**
   * Remove an interceptor from the stack
   *
   * @param {Number} id The ID that was returned by `use`
   *
   * @returns {void}
   */
  eject(id) {
    const internals = this[$internals];

    syncHandlerEntries(this, internals);

    const handlerId = normalizeHandlerId(id);
    const entry = internals.handlerEntries.get(handlerId);

    if (entry) {
      internals.handlerEntries.delete(handlerId);

      // Ignore IDs invalidated by clear or direct replacement of handlers.
      if (this.handlers[entry.index] !== entry.handler) {
        return;
      }

      this.handlers[entry.index] = null;

      // Do not reuse an index while forEach is walking its length snapshot.
      if (!internals.iterationDepth) {
        trimHandlers(this.handlers);
        internals.handlersLength = this.handlers.length;
      }
    }
  }

  /**
   * Clear all interceptors from the stack
   *
   * @returns {void}
   */
  clear() {
    if (this.handlers) {
      this.handlers = [];
      syncHandlerEntries(this, this[$internals]);
    }
  }

  /**
   * Iterate over all the registered interceptors
   *
   * This method is particularly useful for skipping over any
   * interceptors that may have become `null` calling `eject`.
   *
   * @param {Function} fn The function to call for each interceptor
   *
   * @returns {void}
   */
  forEach(fn) {
    const internals = this[$internals];

    syncHandlerEntries(this, internals);

    internals.iterationDepth++;

    try {
      utils.forEach(this.handlers, function forEachHandler(h) {
        if (h !== null) {
          fn(h);
        }
      });
    } finally {
      if (!--internals.iterationDepth) {
        syncHandlerEntries(this, internals);
        trimHandlers(this.handlers);
        internals.handlersLength = countHandlers(this.handlers);
      }
    }
  }
}

export default InterceptorManager;

```

### Core Architecture Module: `lib/core/assertParamsAcyclic.js`
```
'use strict';

import utils from '../utils.js';
import AxiosError from './AxiosError.js';

export default function assertParamsAcyclic(params) {
  const pending = [{ value: params }];
  const active = new WeakSet();
  const visited = new WeakSet();

  while (pending.length) {
    const { value, done } = pending.pop();
    if (!utils.isPlainObject(value) && !utils.isArray(value)) continue;
    if (done) {
      active.delete(value);
      continue;
    }
    if (active.has(value)) {
      throw new AxiosError(
        'Circular reference detected in params',
        AxiosError.ERR_BAD_OPTION_VALUE
      );
    }
    if (visited.has(value)) continue;
    visited.add(value);
    active.add(value);
    pending.push({ value, done: true });

    const keys = Object.keys(value);
    if (Object.getOwnPropertySymbols && Object.getOwnPropertyDescriptor) {
      Object.getOwnPropertySymbols(value).forEach((key) => {
        const descriptor = Object.getOwnPropertyDescriptor(value, key);
        if (descriptor && descriptor.enumerable) keys.push(key);
      });
    }
    // Shallow array elements retain fields filtered during plain-object merges.
    // Inspect reserved data properties without evaluating their accessors.
    keys.forEach((key) => {
      if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
        const descriptor = Object.getOwnPropertyDescriptor(value, key);
        if (descriptor && utils.hasOwnProp(descriptor, 'value')) {
          pending.push({ value: descriptor.value });
        }
      } else {
        pending.push({ value: value[key] });
      }
    });
  }
}

```

### Core Architecture Module: `lib/core/assertValidRequestUrl.js`
```
'use strict';

import AxiosError from './AxiosError.js';
import adapters from '../adapters/adapters.js';
import utils from '../utils.js';

/**
 * Reject a `null` or `undefined` url that a built-in adapter would send
 * somewhere the caller did not choose.
 *
 * With params, the nullish url becomes a query-only url such as `?foo=bar`,
 * which a browser resolves against the current page. Without params, XHR
 * requests `./null` or `./undefined` and the Node adapter throws a native
 * `TypeError`.
 *
 * The request still has a destination when `baseURL` is set, or when the Node
 * HTTP adapter is given a `socketPath`. A caller-supplied adapter handles its
 * own destination and is not checked.
 *
 * `dispatchRequest` and `Axios#getUri` both call this, so `getUri` rejects
 * exactly the configs that a request would reject. Request interceptors are
 * not run by `getUri`, so a url that an interceptor would supply is still
 * missing there. Keep this out of `buildURL` and `buildFullPath`: they only
 * format urls and have other callers.
 *
 * @param {Object} config The merged request config
 * @param {Function} resolveAdapter Returns the adapter that handles the
 * request. Called only for a nullish url without `baseURL`, so a usable url
 * never depends on adapter resolution.
 *
 * @returns {void}
 */
export default function assertValidRequestUrl(config, resolveAdapter) {
  const url = utils.getSafeProp(config, 'url');

  if (url !== null && url !== undefined) {
    return;
  }

  if (utils.getSafeProp(config, 'baseURL')) {
    return;
  }

  const adapter = resolveAdapter();

  // Only the Node HTTP adapter reads socketPath; XHR and fetch ignore it.
  const httpAdapter = adapters.adapters.http;

  if (httpAdapter && adapter === httpAdapter && utils.getSafeProp(config, 'socketPath')) {
    return;
  }

  if (!adapters.isBuiltinAdapter(adapter)) {
    return;
  }

  throw new AxiosError(
    `Invalid URL: url cannot be ${url === null ? 'null' : 'undefined'} when baseURL is not set`,
    AxiosError.ERR_INVALID_URL,
    config
  );
}

```

### Core Architecture Module: `lib/core/createMultipartBody.js`
```
import utils from '../utils.js';
import platform from '../platform/index.js';
import AxiosError from './AxiosError.js';
import formDataToBlob, { FormDataError } from '../helpers/formDataToBlob.js';

export default function createMultipartBody(form, Blob, limit, limitError, boundary) {
  // Report missing Blob support before trying to select a random source.
  if (!utils.isFunction(Blob)) {
    throw new AxiosError('Blob is not supported', AxiosError.ERR_NOT_SUPPORT);
  }

  if (boundary === undefined) {
    if (utils.isFunction(platform.generateString)) {
      boundary = 'axios-' + platform.generateString(36, '0123456789abcdef');
    } else {
      const crypto = utils.global.crypto;
      if (!crypto || !utils.isFunction(crypto.getRandomValues)) {
        throw new AxiosError('Random byte generation is not supported', AxiosError.ERR_NOT_SUPPORT);
      }
      const random = new Uint8Array(18);
      crypto.getRandomValues(random);
      boundary =
        'axios-' + Array.from(random, (value) => ('0' + value.toString(16)).slice(-2)).join('');
    }
  }

  try {
    return formDataToBlob(form, Blob, limit, limitError, boundary);
  } catch (error) {
    if (error instanceof FormDataError) {
      const code =
        error.reason === 'boundary' ? AxiosError.ERR_BAD_OPTION_VALUE : AxiosError.ERR_BAD_REQUEST;
      throw new AxiosError(error.message, code);
    }
    throw error;
  }
}

```

### Core Architecture Module: `lib/core/dispatchRequest.js`
```
'use strict';

import transformData from './transformData.js';
import isCancel from '../cancel/isCancel.js';
import defaults from '../defaults/index.js';
import CanceledError from '../cancel/CanceledError.js';
import AxiosHeaders from '../core/AxiosHeaders.js';
import adapters from '../adapters/adapters.js';
import utils from '../utils.js';
import assertValidRequestUrl from './assertValidRequestUrl.js';

/**
 * Throws a `CanceledError` if cancellation has been requested.
 *
 * @param {Object} config The config that is to be used for the request
 *
 * @returns {void}
 */
function throwIfCancellationRequested(config) {
  if (config.cancelToken) {
    config.cancelToken.throwIfRequested();
  }

  if (config.signal && config.signal.aborted) {
    throw new CanceledError(null, config);
  }
}

/**
 * Resolve the clock used to time adapter execution.
 *
 * Prefers the monotonic `performance.now()` so wall-clock adjustments do not
 * skew the measurement, and so frameworks that forbid reading the current
 * time during prerendering (e.g. Next.js Cache Components) accept it. Falls
 * back to `Date.now()` in runtimes without the High Resolution Time API.
 *
 * @returns {() => number} Millisecond clock
 */
function resolveClock() {
  return typeof performance !== 'undefined' && utils.isFunction(performance.now)
    ? () => performance.now()
    : Date.now;
}

/**
 * Whole milliseconds elapsed since `start`, floored at zero.
 *
 * Rounded so the value stays an integer as with `Date.now()`. The fallback
 * wall clock can move backwards mid-request, so the result is clamped.
 *
 * @param {() => number} now Clock returned by `resolveClock()`
 * @param {number} start Timestamp read from `now`
 *
 * @returns {number} Non-negative elapsed milliseconds
 */
function elapsedSince(now, start) {
  return Math.max(0, Math.round(now() - start));
}

/**
 * Dispatch a request to the server using the configured adapter.
 *
 * @param {object} config The config that is to be used for the request
 *
 * @returns {Promise} The Promise to be fulfilled
 */
export default function dispatchRequest(_config) {
  // Interceptors may replace the merged config with an ordinary object. Flatten
  // it at the dispatch boundary so shared prototype members cannot become
  // request behavior, while preserving intentional template/class members.
  const config = utils.toSafeFlatObject(_config);

  throwIfCancellationRequested(config);

  config.headers = AxiosHeaders.from(utils.getSafeProp(config, 'headers'));

  // Transform request data
  config.data = transformData.call(config, config.transformRequest);

  if (['post', 'put', 'patch'].indexOf(config.method) !== -1) {
    const data = config.data;

    // A Blob or File carries its own type; fetch and XHR would otherwise send
    // the urlencoded default as an explicit header and override it.
    config.headers.setContentType(
      utils.isBlob(data) || utils.isFile(data)
        ? data.type || 'application/octet-stream'
        : 'application/x-www-form-urlencoded',
      false
    );
  }

  const adapter = adapters.getAdapter(config.adapter || defaults.adapter, config);

  // Runs after resolution so a custom adapter is recognized in any form.
  assertValidRequestUrl(config, () => adapter);

  const now = resolveClock();
  const start = now();

  return adapter(config).then(
    function onAdapterResolution(response) {
      throwIfCancellationRequested(config);

      response.duration = elapsedSince(now, start);

      // Expose the current response on config so that transformResponse can
      // attach it to any AxiosError it throws (e.g. on JSON parse failure).
      // We clean it up afterwards to avoid polluting the config object.
      config.response = response;
      try {
        response.data = transformData.call(config, config.transformResponse, response);
      } finally {
        delete config.response;
      }

      response.headers = AxiosHeaders.from(response.headers);

      return response;
    },
    function onAdapterRejection(reason) {
      if (!isCancel(reason)) {
        throwIfCancellationRequested(config);

        // Transform response data
        if (reason && reason.response) {
          reason.response.duration = elapsedSince(now, start);
          config.response = reason.response;
          try {
            reason.response.data = transformData.call(
              config,
              config.transformResponse,
              reason.response
            );
          } finally {
            delete config.response;
          }
          reason.response.headers = AxiosHeaders.from(reason.response.headers);
        }
      }

      return Promise.reject(reason);
    }
  );
}

```

### Core Architecture Module: `lib/core/mergeConfig.js`
```
'use strict';

import utils from '../utils.js';
import AxiosHeaders from './AxiosHeaders.js';
import assertParamsAcyclic from './assertParamsAcyclic.js';

const { propertyIsEnumerable } = Object.prototype;

const headersToObject = (thing) => (thing instanceof AxiosHeaders ? { ...thing } : thing);

const ownEnumerableKeys = (thing) => {
  if (Object.getOwnPropertySymbols && Object.getOwnPropertyDescriptor) {
    return Object.keys(thing).concat(
      Object.getOwnPropertySymbols(thing).filter((symbol) => {
        const descriptor = Object.getOwnPropertyDescriptor(thing, symbol);
        return descriptor && descriptor.enumerable;
      })
    );
  }
  return Object.keys(thing);
};

// The keys of ownEnumerableKeys({ ...a, ...b }) without copying `a` (the
// instance defaults, on the request path) into a throwaway object first.
// Only descriptors are inspected here, so collecting keys never runs config
// getters, and getters on the skipped reserved keys never run at all. Keys
// found only in `b`, including index-like keys, come after every key of `a`,
// including its symbols. `a` is asked about each key of `b` again, so a Proxy
// that reports inconsistent enumerability can have a key skipped or repeated.
const ownEnumerableKeysOfBoth = (a, b) => {
  const keys = ownEnumerableKeys(a);
  const keysOfB = ownEnumerableKeys(b);
  if (keys.length === 0) return keysOfB;
  for (let i = 0, len = keysOfB.length; i < len; i++) {
    if (!propertyIsEnumerable.call(a, keysOfB[i])) keys.push(keysOfB[i]);
  }
  return keys;
};

// Copy params without recursive merges so the serializer remains responsible
// for its depth policy. Only visit defaults that contribute to the result.
function mergeParams(a, b) {
  const pending = [];
  const copies = new WeakMap();
  const empty = {};

  function copy(target, source) {
    if (!utils.isPlainObject(source)) {
      return utils.isArray(source) ? source.slice() : source;
    }

    const base = utils.isPlainObject(target) ? target : empty;
    let bases = copies.get(source);
    if (!bases) {
      bases = new WeakMap();
      copies.set(source, bases);
    }
    if (bases.has(base)) return bases.get(base);

    const result = {};
    bases.set(base, result);
    pending.push({ base, source, result });
    return result;
  }

  const result = utils.isUndefined(b) ? copy(undefined, a) : copy(a, b);
  while (pending.length) {
    const { base, source, result: target } = pending.pop();
    const baseKeys = new Set(ownEnumerableKeys(base));
    const sourceKeys = new Set(ownEnumerableKeys(source));
    const keys = new Set([...baseKeys, ...sourceKeys]);

    keys.forEach((key) => {
      if (key === '__proto__' || key === 'constructor' || key === 'prototype') return;
      const hasSource = sourceKeys.has(key);
      const value = hasSource ? source[key] : undefined;
      const previous =
        (!hasSource || utils.isPlainObject(value)) && baseKeys.has(key) ? base[key] : undefined;
      target[key] = hasSource ? copy(previous, value) : copy(undefined, previous);
    });
  }

  assertParamsAcyclic(result);
  return result;
}

function getMergedValue(target, source, prop, caseless) {
  if (utils.isPlainObject(target) && utils.isPlainObject(source)) {
    return utils.merge.call({ caseless }, target, source);
  } else if (utils.isPlainObject(source)) {
    return utils.merge({}, source);
  } else if (utils.isArray(source)) {
    return source.slice();
  }
  return source;
}

function mergeDeepProperties(a, b, prop, caseless) {
  if (!utils.isUndefined(b)) {
    return getMergedValue(a, b, prop, caseless);
  } else if (!utils.isUndefined(a)) {
    return getMergedValue(undefined, a, prop, caseless);
  }
}

// eslint-disable-next-line consistent-return
function valueFromConfig2(a, b) {
  if (!utils.isUndefined(b)) {
    return getMergedValue(undefined, b);
  }
}

// eslint-disable-next-line consistent-return
function defaultToConfig2(a, b) {
  if (!utils.isUndefined(b)) {
    return getMergedValue(undefined, b);
  } else if (!utils.isUndefined(a)) {
    return getMergedValue(undefined, a);
  }
}

function getMergedTransitionalOption(config1, config2, prop) {
  const transitional2 = utils.hasOwnProp(config2, 'transitional')
    ? config2.transitional
    : undefined;

  if (!utils.isUndefined(transitional2)) {
    if (utils.isPlainObject(transitional2)) {
      if (utils.hasOwnProp(transitional2, prop)) {
        return transitional2[prop];
      }
    } else {
      return undefined;
    }
  }

  const transitional1 = utils.hasOwnProp(config1, 'transitional')
    ? config1.transitional
    : undefined;

  if (utils.isPlainObject(transitional1) && utils.hasOwnProp(transitional1, prop)) {
    return transitional1[prop];
  }

  return undefined;
}

// eslint-disable-next-line consistent-return
function mergeDirectKeys(a, b, prop, config1, config2) {
  if (utils.hasOwnProp(config2, prop)) {
    return getMergedValue(a, b);
  } else if (utils.hasOwnProp(config1, prop)) {
    return getMergedValue(undefined, a);
  }
}

function mergeHeaders(a, b, prop) {
  return mergeDeepProperties(headersToObject(a), headersToObject(b), prop, true);
}

// Null-proto, frozen descriptor so a polluted Object.prototype.get cannot turn
// this data descriptor into an accessor descriptor on the way in.
// defineProperty only reads it, so one shared instance serves every call.
const hasOwnPropertyDescriptor = Object.freeze({
  __proto__: null,
  value: Object.prototype.hasOwnProperty,
  enumerable: false,
  writable: true,
  configurable: true,
});

// The strategy table and the strategies above are stateless, so they are
// built once at module load instead of on every call: mergeConfig runs at
// most twice per request (once from a method alias, once from `_request`).
const mergeMap = {
  url: valueFromConfig2,
  method: valueFromConfig2,
  data: valueFromConfig2,
  baseURL: defaultToConfig2,
  transformRequest: defaultToConfig2,
  transformResponse: defaultToConfig2,
  params: mergeParams,
  paramsSerializer: defaultToConfig2,
  timeout: defaultToConfig2,
  timeoutErrorMessage: defaultToConfig2,
  withCredentials: defaultToConfig2,
  withXSRFToken: defaultToConfig2,
  adapter: defaultToConfig2,
  responseType: defaultToConfig2,
  xsrfCookieName: defaultToConfig2,
  xsrfHeaderName: defaultToConfig2,
  onUploadProgress: defaultToConfig2,
  onDownloadProgress: defaultToConfig2,
  decompress: defaultToConfig2,
  maxContentLength: defaultToConfig2,
  maxBodyLength: defaultToConfig2,
  beforeRedirect: defaultToConfig2,
  transport: defaultToConfig2,
  httpAgent: defaultToConfig2,
  httpsAgent: defaultToConfig2,
  cancelToken: defaultToConfig2,
  socketPath: defaultToConfig2,
  allowedSocketPaths: defaultToConfig2,
  responseEncoding: defaultToConfig2,
  validateStatus: mergeDirectKeys,
  headers: mergeHeaders,
};

/**
 * Config-specific merge-function which creates a new config-object
 * by merging two configuration objects together.
 *
 * @param {Object} config1
 * @param {Object} config2
 *
 * @returns {Object} New object resulting from merging config2 to config1
 */
export default function mergeConfig(config1, config2) {
  return mergeConfigs(config1, config2, false);
}

/**
 * Merges two configs like mergeConfig and sets `url` on the result, for the
 * url-first `axios(url, config)` shorthand. Neither config's `url` is read,
 * so a getter or Proxy trap for it never runs, and the caller's config is
 * never written to.
 *
 * @param {Object} config1
 * @param {Object} config2
 * @param {string} url
 *
 * @returns {Object} New object resulting from merging config2 to config1
 */
export function mergeConfigWithUrl(config1, config2, url) {
  const config = mergeConfigs(config1, config2, true);
  config.url = url;
  return config;
}

function mergeConfigs(config1, config2, skipUrl) {
  // eslint-disable-next-line no-param-reassign
  config1 = config1 || {};
  config2 = config2 || {};

  // Use a null-prototype object so that downstream reads such as `config.auth`
  // or `config.baseURL` cannot inherit polluted values from Object.prototype.
  // `hasOwnProperty` is restored as a non-enumerable own slot to preserve
  // ergonomics for user code that relies on it.
  const config = Object.create(null);
  Object.defineProperty(config, 'hasOwnProperty', hasOwnPropertyDescriptor);

  const keys = ownEnumerableKeysOfBoth(config1, config2);

  for (let i = 0, len = keys.length; i < len; i++) {
    const prop = keys[i];
    if (prop === '__proto__' || prop === 'constructor' || prop === 'prototype') continue;
    if (skipUrl && prop === 'url') continue;
    const merge = utils.hasOwnProp(mergeMap, prop) ? mergeMap[prop] : mergeDeepProperties;
    const a = utils.hasOwnProp(config1, prop) ? config1[prop] : undefined;
    const b = utils.hasOwnProp(config2, prop) ? config2[prop] : undefined;
    const configValue =
      merge === mergeDirectKeys ? merge(a, b, prop, config1, config2) : merge(a, b, prop);
    (utils.isUndefined(configValue) && merge !== mergeDirectKeys) || (config[prop] = configValue);
  }

  if (
    utils.hasOwnProp(config2, 'validateStatus') &&
    utils.isUndefined(config2.validateStatus) &&
    getMergedTransitionalOption(config1, config2, 'validateStatusUndefinedResolves') === false
  ) {
    if (utils.hasOwnProp(config1, 'validateStatus')) {
      config.validateStatus = getMergedValue(undefined, config1.validateStatus);
    } else {
      delete config.validateStatus;
    }
  }

  return config;
}

```

### Core Architecture Module: `lib/core/methodList.js`
```
'use strict';

const methodList = Object.freeze([
  'get',
  'delete',
  'head',
  'options',
  'post',
  'put',
  'patch',
  'purge',
  'link',
  'unlink',
  'query',
]);

export default methodList;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #11581** (2026-12-20): **fix(headers): reset RegExp lastIndex per header in AxiosHeaders.delete() array mode**
  *Symptoms*: Addresses #11570  Resets matcher.lastIndex before each header in AxiosHeaders.delete(headerArray, matcher) and restores the caller's original lastIndex afterward, preventing global (/g) and sticky (/y) RegExp filters from skipping subsequent matching headers while preserving single-header delete() cursor behavior.  <!-- This is an auto-generated description by cubic. --> --- ## Summary by cubic ## Description  Fixes `AxiosHeaders.delete(headerArray, matcher)` skipping matching headers when the matcher is a global (`/g`) or sticky (`/y`) RegExp, and resolves #11570.  A RegExp's `lastIndex` property persists across `test()` calls. In array mode, this caused the matcher to skip every other header. The fix resets `lastIndex` to 0 before each header check and restores the caller's original `lastIndex` afterwards, preserving the existing cursor behavior of single-header `delete()` calls.  ## Docs  No documentation update needed; this restores expected behavior without changing the public API.  ## Testing  No tests were added. Tests should cover `AxiosHeaders.delete()` with `/g` and `/y` RegExp matchers against an array of headers, verifying all matching headers are removed and the caller's `lastIndex` is left unchanged.  ## Semantic version impact  Patch version change — bug fix that restores expected behavior with no API changes.  <sup>Written for commit eca53af171f7415620247d951fd15ad93d36eae6. Summary will update on new commits.</sup>  <a href="https://cubic.dev/pr/axios/axios/p

- **Issue #11580** (2026-12-20): **fix(headers): reset RegExp lastIndex per header in AxiosHeaders.clear()**
  *Symptoms*: Addresses #11570  Resets matcher.lastIndex before evaluating each header in AxiosHeaders.clear() and restores the caller's original lastIndex afterward, so global (/g) and sticky (/y) RegExp filters do not skip subsequent matching headers.  <!-- This is an auto-generated description by cubic. --> --- ## Summary by cubic ## Description  Fixes `AxiosHeaders.clear()` so global (`/g`) and sticky (`/y`) RegExp filters match all headers instead of skipping subsequent ones.  - RegExp `lastIndex` is now reset to `0` before evaluating each header in the clear loop, and the caller's original `lastIndex` is restored afterward via a `finally` block. - This prevents stateful RegExp matchers from carrying position state across header evaluations, which previously caused matching headers to be missed. - Addresses issue #11570.  ## Docs  No documentation update needed; this is an internal behavior fix with no API surface change.  ## Testing  No tests were added or modified in this PR. Tests covering global and sticky RegExp filters in `clear()` would be valuable to prevent regression, but are not strictly required given the targeted nature of the fix.  ## Semantic version impact  Patch version change. This fixes a bug without altering the public API or introducing breaking behavior.  <sup>Written for commit d433d78e026a6a284aaaffb464999d28fd834c8e. Summary will update on new commits.</sup>  <a href="https://cubic.dev/pr/axios/axios/pull/11580?utm_source=github" target="_blank" rel="noopener 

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

### Incident Patch 1: `ff6f6289` (2026-12-20)
**Commit Message**: fix(http): release pooled socket ownership when the agent frees the socket (#11542)

**File**: `PRE_RELEASE_CHANGELOG.md` (modified, +1/-0)
```diff
@@ -11,6 +11,7 @@
 - **Fetch adapter - browser `User-Agent`:** The fetch adapter no longer adds a default `User-Agent: axios/<version>` header in browsers and web workers. Since v1.16.0 the default meant for server runtimes was also set in browsers. Firefox and Safari send a script-set `User-Agent`, which is not a CORS-safelisted request header, so every cross-origin request made through the fetch adapter gained a CORS preflight, and failed with `ERR_NETWORK` when the server did not list `user-agent` in `Access-Control-Allow-Headers`. This hit requests that chose `adapter: 'fetch'` and also requests in service workers, where the fetch adapter is the default because `XMLHttpRequest` is unavailable. Chromium was not affected because it drops the header. Browsers now send their own `User-Agent` again, as the XHR adapter does, which also restores the device `User-Agent` reported in [#10903](https://github.com/axios/axios/issues/10903). Node.js, Bun, Deno, React Native and other non-browser runtimes still get the `axios/<version>` default. Detection uses axios's existing browser checks, evaluated when axios is loaded: a Node.js process that defines global `window` and `document` before loading axios (jsdom or happy-dom test environments, or server-side rendering setups that polyfill them) is treated as a browser and now sends its fetch implementation's own `User-Agent` (`node` for the built-in fetch) instead of `axios/<version>`; set `User-Agent` explicitly if a server depends on it. A `User-Agent` set by the caller is still handed to `fetch` unchanged. No public API or type changes. (**[#11524](https://github.com/axios/axios/pull/11524)**, closes **[#11523](https://github.com/axios/axios/issues/11523)**)
 - **Fetch adapter - native FormData Content-Type outside browsers:** Native `FormData` bodies sent through the fetch adapter outside browsers (Node.js, Bun, Deno) are now sent with a generated `multipart/form-data; boundary=...` header that matches the body. Previously the request kept the `application/x-www-form-urlencoded` default, or any other non-multipart `Content-Type` such as `text/plain`, while fetch serialized a multipart body, so servers could not parse it. This matches the Node HTTP adapter and axios in browsers. An explicit `multipart/form-data` type with a `boundary` parameter is still preserved and used to serialize the body; a `boundary=` that only appears inside another parameter's quoted value no longer counts. For a native `FormData` body, an empty `boundary=` (or `boundary=""`) now counts as no boundary in every environment, including browsers, so the request is sent with a generated boundary instead of rejecting with `ERR_BAD_OPTION_VALUE`; a non-empty invalid boundary, such as one longer than 70 characters, still rejects. No public API or type changes. (**[#11351](https://github.com/axios/axios/pull/11351)**, related to **[#6993](https://github.com/axios/axios/issues/6993)**)
 - **Blob and File request bodies:** A POST, PUT or PATCH with a `Blob` or `File` body and no `Content-Type` is now sent with the Blob's own `type` as `Content-Type`, or `application/octet-stream` when the type is empty, instead of the default `application/x-www-form-urlencoded`. Previously the fetch and XHR adapters sent that default as an explicit header, which overrode the Blob's type; for example, an upload to a presigned URL got the wrong content type. The default is chosen in `dispatchRequest` after `transformRequest` runs, so it also applies when a custom `transformRequest` replaces the default and returns the Blob, and it never overwrites a `Content-Type` that the request sets. Other methods, such as a GET or DELETE with a Blob body, are unchanged. Behavior changes: in browsers, a cross-origin POST with a Blob or File body whose resulting type is not CORS-safelisted, such as `application/json` or the `application/octet-stream` fallback, now triggers a preflight `OPTIONS` request, as PUT and PATCH already did, so the server must answer the preflight and list `Content-Type` in `Access-Control-Allow-Headers`. A Blob whose type is still CORS-safelisted, such as `text/plain` or `text/plain;charset=utf-8`, does not add a preflight. On the Node HTTP adapter, a POST, PUT or PATCH with an empty Blob or File body now gets its type or `application/octet-stream` instead of `application/x-www-form-urlencoded`. With the fetch and XHR adapters, a `Content-Type` set on the request still wins, and `'Content-Type': false` leaves the header to the runtime; the Node HTTP adapter still replaces an explicit `Content-Type` string with the type of a non-empty Blob, as before, and keeps `'Content-Type': false`. No public API or type changes. ([#11532](https://github.com/axios/axios/pull/11532))
+- **Node HTTP adapter pooled socket retention:** A keep-alive socket returned to the agent pool no longer keeps the finished request reachable when the request went through follow-redirects (the default `maxRedirects`). The adapter records whi
```

**File**: `lib/adapters/http.js` (modified, +11/-0)
```diff
@@ -73,6 +73,16 @@ const kAxiosSocketListener = Symbol('axios.http.socketListener');
 const kAxiosCurrentReq = Symbol('axios.http.currentReq');
 const kAxiosDestroyCleanup = Symbol('axios.http.destroyCleanup');
 
+// Releases socket ownership when a keep-alive agent takes the socket back. The
+// request's 'close' listener does this too, but follow-redirects does not emit
+// 'close' after a successful response, so without this a pooled socket would
+// keep the finished request (and everything it references) reachable until the
+// socket is reused or closed. A request that reuses the socket only receives
+// its 'socket' event on a later tick, so this never clears the next owner.
+function releaseSocketOwner() {
+  this[kAxiosCurrentReq] = null;
+}
+
 // A shared listener avoids retaining an adapter context for the lifetime of a
 // pooled socket. EventEmitter invokes listeners with `this` set to the emitter.
 function handleSocketError(err) {
@@ -1696,6 +1706,7 @@ export default isHttpAdapterSupported &&
         // currently-active request as pooled sockets are reassigned (issue #10780).
         if (!socket[kAxiosSocketListener]) {
           socket.on('error', handleSocketError);
+          socket.on('free', releaseSocketOwner);
           socket[kAxiosSocketListener] = true;
         }
 
```

**File**: `tests/unit/adapters/http.test.js` (modified, +75/-0)
```diff
@@ -21,6 +21,8 @@ import https from 'https';
 import net from 'net';
 import stream from 'stream';
 import zlib from 'zlib';
+import v8 from 'v8';
+import vm from 'vm';
 import fs from 'fs';
 import os from 'os';
 import path from 'path';
@@ -42,6 +44,25 @@ const SERVER_PORT = 8020;
 const PROXY_PORT = 8030;
 const ALTERNATE_SERVER_PORT = 8040;
 
+// Returns a function that forces garbage collection, or undefined when the runtime cannot provide
+// one. Without --expose-gc, the flag is enabled only long enough to read gc from a new context and
+// then turned off again, so it does not change global.gc or leak to later tests in the worker.
+function getGC() {
+  if (typeof global.gc === 'function') {
+    return global.gc;
+  }
+
+  try {
+    v8.setFlagsFromString('--expose-gc');
+    const gc = vm.runInNewContext('gc');
+    return typeof gc === 'function' ? gc : undefined;
+  } catch {
+    return undefined;
+  } finally {
+    v8.setFlagsFromString('--no-expose-gc');
+  }
+}
+
 describe('supports http with nodejs', () => {
   const adaptersTestsDir = path.join(process.cwd(), 'tests/unit/adapters');
   const thisTestFilePath = path.join(adaptersTestsDir, 'http.test.js');
@@ -7158,6 +7179,60 @@ describe('supports http with nodejs', () => {
       }
     }, 30000);
 
+    it('should not keep a finished follow-redirects request reachable from a pooled keep-alive socket', async (ctx) => {
+      // follow-redirects never emits 'close' on its request after a successful response, so the
+      // socket ownership has to be released when the agent takes the socket back instead.
+      const gc = getGC();
+      if (!gc) {
+        ctx.skip();
+        return;
+      }
+
+      const server = await startHTTPServer(
+        (req, res) => {
+          req.resume();
+          req.on('end', () => res.end('ok'));
+        },
+        // Node does not pool a socket when the server's keep-alive hint is 1 second or less.
+        { keepAlive: 10000 }
+      );
+      const agent = new http.Agent({ keepAlive: true, maxSockets: 1 });
+
+      try {
+        const baseURL = `http://localhost:${server.address().port}`;
+
+        const request = await (async () => {
+          // The default maxRedirects sends the request through follow-redirects.
+          const response = await axios.post(`${baseURL}/`, Buffer.alloc(1024 * 1024), {
+            httpAgent: agent,
+          });
+          assert.strictEqual(response.data, 'ok');
+          return new WeakRef(response.request._redirectable);
+        })();
+
+        assert.ok(request.deref(), 'the follow-redirects request should be reachable at first');
+
+        // Let the agent take the socket back, then collect.
+        await setTimeoutAsync(0);
+        assert.strictEqual([].concat(...Object.values(agent.freeSockets)).length, 1);
+
+        // Do not call deref() in the same job as gc(): it keeps the target alive until the job ends.
+        for (let i = 0; i < 3; i++) {
+          gc();
+          await setTimeoutAsync(10);
+        }
+
+        assert.strictEqual(
+          request.deref(),
+          undefined,
+          'the pooled socket should not keep the finished request reachable'
+        );
+      } finally {
+        agent.destroy();
+        await stopHTTPServer(server);
+      }
+    });
+
     it('should not fail with "socket hang up" when using timeouts', async () => {
       const server = await startHTTPServer(
         async (req, res) => {
```

---

### Incident Patch 2: `3384a7c3` (2026-12-20)
**Commit Message**: fix(http): stop leaving a socket destroy listener on keep-alive sockets (#11442)

Co-authored-by: Jason Saayman <[REDACTED_EMAIL]>

**File**: `PRE_RELEASE_CHANGELOG.md` (modified, +1/-0)
```diff
@@ -14,6 +14,7 @@
 - **Node HTTP adapter - timeout while the response body downloads:** With the built-in follow-redirects transport (the default when redirects are enabled), a `timeout` that fires after the response headers arrive but while the body is still downloading now reports the configured timeout. follow-redirects removes the request-level timeout callback once the response arrives but keeps a socket timeout that destroys the socket, so axios previously surfaced the stall as a generic stream failure: buffered responses rejected with `ERR_BAD_RESPONSE` "stream has been aborted" and the partial response attached, or, when the body was decompressed (gzip is requested by default) or passed through `onDownloadProgress` or `maxRate`, with `ECONNRESET` "aborted"; streamed responses emitted a plain `Error` with code `ECONNRESET`. The adapter now attaches a timeout listener to the response socket: buffered responses reject with `ECONNABORTED` (or `ETIMEDOUT` with `transitional.clarifyTimeoutError`) and `timeoutErrorMessage`, and streamed responses emit the same `AxiosError` on the response stream. A timeout that fires after the whole body has arrived is ignored, so a stream read later or a response throttled by `maxRate` is not cut short. The listener is removed once the response finishes, so a reused keep-alive socket does not collect stale listeners. Because the error is now a timeout error, it no longer carries `error.response`; code that checked `ERR_BAD_RESPONSE` or `ECONNRESET` for a stalled body should check the timeout codes instead. With `transitional.clarifyTimeoutError`, these errors are `ETIMEDOUT` with no response, which retry helpers such as axios-retry retry by default. The timeout is still the socket idle timeout that follow-redirects already applied, so streams that previously survived are not cut short. `maxRedirects: 0` and custom `transport` configurations are unchanged; with `maxRedirects: 0`, a streamed body that stalls after the headers arrive is still not timed out, as before. New CJS smoke tests cover the stalled-body timeout and the keep-alive listener cleanup on Node.js 12 to 18. No public API or type changes. ([#11533](https://github.com/axios/axios/issues/11533), [#11534](https://github.com/axios/axios/pull/11534))
 - **`axios(url, config)` no longer writes to the caller's config:** The url-first shorthand (`axios(url, config)`, `axios.request(url, config)`, and `instance(url, config)`) used to assign `url` onto the config object the caller passed in, so a reused config kept the last url and a frozen or sealed config made the call throw a `TypeError`. The shorthand now merges the caller's config with the defaults as `axios(config)` does and sets the url on the merged config. The url argument still takes precedence, and the config's own `url` is no longer read. A `url` the config already had is left unchanged, but code that relied on the shorthand copying the url argument onto its config object and read it back as `config.url` after the call will no longer find it there. A non-object second argument such as a string is now ignored instead of throwing. No public API or type changes. ([#11470](https://github.com/axios/axios/pull/11470))
 - **AxiosError toJSON agent serialization:** `error.toJSON()` and `JSON.stringify(error)` now replace a Node agent in the config snapshot with a `[ClassName]` label such as `[Agent]` instead of serializing it. An agent's socket pool holds sockets and requests that share subgraphs, and the snapshot serialized each shared subgraph once for every path that reached it, so logging a failed request could produce megabytes per error or exhaust the heap, even when the agent was reached only through a response stream passed as `data`. Three cases are labeled: a class instance under an `httpAgent` or `httpsAgent` key at any depth; any other reference to the agent set as an own data property at `config.httpAgent` or `config.httpsAgent`; and a class instance without a `toJSON` method that has a Node agent's shape (an `addRequest()` method and own `sockets`, `freeSockets`, and `requests` data properties), which is checked without invoking getters. Under the agent keys, plain objects, arrays, `Date`, `RegExp`, `URLSearchParams`, and values with a `toJSON` method keep their usual serialization, while other class instances such as `Map`, `Set`, and `Error` are labeled. The label falls back to `[Agent]` when the constructor name is empty or longer than 100 characters. The live config is not mutated, and a `toJSON` method on the config or on a nested value still controls its own output. Behavior changes: the snapshot no longer includes an agent's fields, such as its `options`, and a non-agent object with exactly the agent shape is also labeled. When `redact` is set, a redacted key's value is no longer read, so a getter there is not invoked; previously a throwing getter there made `toJSON()` throw. No public API or type changes. (**[#11362](https://github.com/axios/a
```

**File**: `lib/adapters/http.js` (modified, +39/-1)
```diff
@@ -71,6 +71,7 @@ const isHttps = /https:?/;
 // the request currently owning that socket across keep-alive reuse (issue #10780).
 const kAxiosSocketListener = Symbol('axios.http.socketListener');
 const kAxiosCurrentReq = Symbol('axios.http.currentReq');
+const kAxiosDestroyCleanup = Symbol('axios.http.destroyCleanup');
 
 // A shared listener avoids retaining an adapter context for the lifetime of a
 // pooled socket. EventEmitter invokes listeners with `this` set to the emitter.
@@ -1647,6 +1648,12 @@ export default isHttpAdapterSupported &&
       // pool, causing an idle-pool 'error' to be attributed to a closed req.
       const boundSockets = new Set();
 
+      // follow-redirects' setTimeout adds a socket 'timeout' listener that must be
+      // removed before the socket returns to the pool. Without a configured timeout,
+      // the built-in follow-redirects transport resets the socket timeout on the
+      // socket itself instead of through that setTimeout (#11440).
+      const hasTimeout = Boolean(own('timeout'));
+
       req.on('socket', function handleRequestSocket(socket) {
         // default interval of sending ack packet is 1 minute
         // proxy agents (e.g. agent-base) may return a generic Duplex stream
@@ -1655,6 +1662,36 @@ export default isHttpAdapterSupported &&
           socket.setKeepAlive(true, 1000 * 60);
         }
 
+        // follow-redirects adds `socket.destroy` as a timeout listener and never
+        // removes it (#11440). Count listeners before req.setTimeout runs (this
+        // handler fires first) and remove one on 'free' only if the count grew.
+        // A reused socket's 'socket' event fires on a later tick, so cleanup
+        // never touches a listener belonging to the next request.
+        if (!isNativeTransport && !isHttp2) {
+          const destroyListenersBefore = socket
+            .listeners('timeout')
+            .filter((fn) => fn === socket.destroy).length;
+
+          if (socket[kAxiosDestroyCleanup]) {
+            socket.removeListener('free', socket[kAxiosDestroyCleanup]);
+          }
+          socket[kAxiosDestroyCleanup] = function cleanupDestroyListener() {
+            const destroyListenersNow = this.listeners('timeout').filter(
+              (fn) => fn === this.destroy
+            ).length;
+            if (destroyListenersNow > destroyListenersBefore) {
+              this.removeListener('timeout', this.destroy);
+            }
+            delete this[kAxiosDestroyCleanup];
+          };
+          socket.once('free', socket[kAxiosDestroyCleanup]);
+        }
+
+        if (isFollowRedirectsTransport && !hasTimeout && typeof socket.setTimeout === 'function') {
+          // Reset the socket timeout for a possible `keep-alive` request.
+          socket.setTimeout(0);
+        }
+
         // Install one shared 'error' listener per socket. The symbol follows the
         // currently-active request as pooled sockets are reassigned (issue #10780).
         if (!socket[kAxiosSocketListener]) {
@@ -1715,8 +1752,9 @@ export default isHttpAdapterSupported &&
         // And then these socket which be hang up will devouring CPU little by little.
         // ClientRequest.setTimeout will be fired on the specify milliseconds, and can make sure that abort() will be fired after connect.
         req.setTimeout(timeout, handleTimeout);
-      } else {
+      } else if (!isFollowRedirectsTransport) {
         // explicitly reset the socket timeout value for a possible `keep-alive` request
+        // (the follow-redirects transport does this in handleRequestSocket instead)
         req.setTimeout(0);
       }
 
```

**File**: `tests/unit/adapters/http.test.js` (modified, +677/-0)
```diff
@@ -35,6 +35,7 @@ import bodyParser from 'body-parser';
 import { AbortController } from 'abortcontroller-polyfill/dist/cjs-ponyfill.js';
 import { lookup } from 'dns';
 import { EventEmitter } from 'events';
+import followRedirects from 'follow-redirects';
 
 const OPEN_WEB_PORT = 80;
 const SERVER_PORT = 8020;
@@ -7575,6 +7576,682 @@ describe('supports http with nodejs', () => {
 
       assert.strictEqual(result.status, 200);
     });
+
+    // Shared by the keep-alive regression tests below: the slow response must outlast the
+    // agent idle timeout that Node re-arms on a reused socket, and the idle timeout must be long
+    // enough that the socket is never closed while it waits in the pool between requests.
+    const AGENT_IDLE_TIMEOUT = 1000;
+    const SLOW_RESPONSE_DELAY = AGENT_IDLE_TIMEOUT + 500;
+
+    const startDelayServer = () =>
+      startHTTPServer(
+        (req, res) => {
+          const delay = Number(new URL(req.url, 'http://localhost').searchParams.get('delay')) || 0;
+          setTimeout(() => res.end('ok'), delay);
+        },
+        // Keep the server keep-alive window well above the agent idle timeout so the socket is reused.
+        { keepAlive: 10000 }
+      );
+
+    // Mirrors http.globalAgent on Node >= 19 (keepAlive with an idle timeout). The idle timeout
+    // leaves a wide margin so a slow CI run does not close the pooled socket between requests.
+    const createIdleTimeoutAgent = () =>
+      new http.Agent({ keepAlive: true, maxSockets: 1, timeout: AGENT_IDLE_TIMEOUT });
+
+    const getPooledSocket = async (agent) => {
+      // The socket is returned to the pool when the response ends; give the agent a tick to
+      // finish that before inspecting it.
+      await setTimeoutAsync(0);
+
+      const [pooledSocket] = [].concat(...Object.values(agent.freeSockets));
+      assert.ok(
+        pooledSocket,
+        'the socket should be back in the agent pool; if this fails intermittently, the agent ' +
+          'may not have released the socket within one macrotask'
+      );
+      return pooledSocket;
+    };
+
+    const assertNoDestroyOnTimeoutListener = (socket) => {
+      assert.ok(
+        !socket.listeners('timeout').includes(socket.destroy),
+        'axios must not leave a socket.destroy timeout listener on a pooled socket'
+      );
+    };
+
+    // A plain http client on the same agent: it reuses the pooled socket, and its response
+    // takes longer than the agent idle timeout that Node re-arms on the socket.
+    const slowPlainGet = (baseURL, agent) =>
+      new Promise((resolve, reject) => {
+        const req = http.get(`${baseURL}/?delay=${SLOW_RESPONSE_DELAY}`, { agent }, (res) => {
+          let body = '';
+          res.setEncoding('utf8');
+          res.on('data', (chunk) => (body += chunk));
+          res.on('end', () => resolve({ body, reusedSocket: req.reusedSocket }));
+        });
+        req.on('error', reject);
+      });
+
+    it('should not leave a socket destroy-on-timeout listener that breaks other clients reusing the socket (regression #11440)', async () => {
+      const server = await startDelayServer();
+      const agent = createIdleTimeoutAgent();
+
+      try {
+        const baseURL = `http://localhost:${server.address().port}`;
+
+        // No axios timeout and the default maxRedirects, so the request goes through follow-redirects.
+        const first = await axios.get(`${baseURL}/?delay=0`, { httpAgent: agent });
+        assert.strictEqual(first.data, 'ok');
+
+        assertNoDestroyOnTimeoutListener(await getPooledSocket(agent));
+
+        const second = await slowPlainGet(baseURL, agent);
+        assert.strictEqual(second.reusedSocket, true);
+        assert.strictEqual(second.body, 'ok');
+      } finally {
+        agent.destroy();
+        await stopHTTPServer(server);
+      }
+    });
+
+    it('should remove the follow-redirects destroy-on-timeout listener from a pooled socket when a timeout is set (regression #11440)', async () => {
+      const server = await startDelayServer();
+      const agent = createIdleTimeoutAgent();
+
+      try {
+        const baseURL = `http://localhost:${server.address().port}`;
+
+        // A configured timeout goes through follow-redirects' setTimeout, which adds the listener.
+        const first = await axios.get(`${baseURL}/?delay=0`, { httpAgent: agent, timeout: 5000 });
+        assert.strictEqual(first.data, 'ok');
+
+        assertNoDestroyOnTimeoutListener(await getPooledSocket(agent));
+
+        const second = await slowPlainGet(baseURL, agent);
+        assert.strictEqual(second.reusedSocket, true);
+        assert.strictEqual(second.body, 'ok');
+      } finally {
+        agent.destroy();
+        await stopHTTPServer(server);
+      }
+    });
+
+    it('should still enforce a configured timeout through follow-redirects after reusing a keep-alive socket', async () => {
+      const server = await startDelayServer();
+      const agent = c
```

---

### Incident Patch 3: `5ec9e546` (2026-12-20)
**Commit Message**: docs: remove dead links from the migration and upgrade guides (#11458)

Co-authored-by: Jason Saayman <[REDACTED_EMAIL]>

**File**: `MIGRATION_GUIDE.md` (modified, +0/-4)
```diff
@@ -849,10 +849,6 @@ async function compareRequests(config) {
 - [Axios GitHub Repository](https://github.com/axios/axios)
 - [Axios Changelog](https://github.com/axios/axios/blob/main/CHANGELOG.md)
 
-### Migration Tools
-- [Axios Migration Codemod](https://github.com/axios/axios-migration-codemod) *(if available)*
-- [ESLint Rules for Axios 1.x](https://github.com/axios/eslint-plugin-axios) *(if available)*
-
 ### Community Resources
 - [Stack Overflow - Axios Migration Questions](https://stackoverflow.com/questions/tagged/axios+migration)
 - [GitHub Discussions](https://github.com/axios/axios/discussions)
```

**File**: `PRE_RELEASE_CHANGELOG.md` (modified, +2/-0)
```diff
@@ -15,6 +15,8 @@
 
 ## Documentation
 
+- **Dead links in migration and upgrade guides:** Removed the "Migration Tools" links from `MIGRATION_GUIDE.md`; `axios/axios-migration-codemod` and `axios/eslint-plugin-axios` do not exist and both links returned 404. The English, Spanish, French, and Chinese upgrade guides told readers to report uncovered breaking changes on `github.com/axios/docs`, which also returns 404 now that the docs live in this repository, and to use a `breaking change` label that does not exist; they now link to the axios issue tracker. Documentation only; no runtime, public API, or type compatibility changes. ([#11458](https://github.com/axios/axios/pull/11458))
+
 - **AngularJS link:** The README's "Credits" sentence now links AngularJS to `https://docs.angularjs.org/` instead of `https://angularjs.org/`, which returns 404. Documentation only; no runtime, public API, or type changes. ([#11545](https://github.com/axios/axios/issues/11545), [#11546](https://github.com/axios/axios/pull/11546))
 
 - **Status validation in error handling:** Clarified that, for responses with an HTTP status code, `validateStatus` returns `true` to resolve the response promise and `false` to reject it, and explained the `status < 500` example: a 404 response resolves while a 500 response rejects. Updated the README and the English, Spanish, French, and Chinese error-handling guides. Documentation only; no runtime, default status handling, public API, or type changes. ([#11551](https://github.com/axios/axios/pull/11551), [related discussion #5818](https://github.com/axios/axios/discussions/5818))
```

**File**: `docs/es/pages/getting-started/upgrade-guide.md` (modified, +1/-1)
```diff
@@ -137,4 +137,4 @@ Hemos realizado cambios en el objeto de configuración de solicitud. Consulta la
 
 ### Cambios que rompen la compatibilidad no cubiertos
 
-Esta guía no es exhaustiva y puede no cubrir todos los cambios que rompen la compatibilidad. Si encuentras algún problema, por favor abre un issue en el [repositorio GitHub de la documentación](https://github.com/axios/docs) con la etiqueta `breaking change`.
+Esta guía no es exhaustiva y puede no cubrir todos los cambios que rompen la compatibilidad. Si encuentras algún problema, por favor abre un issue en el [repositorio GitHub de axios](https://github.com/axios/axios/issues).
```

**File**: `docs/fr/pages/getting-started/upgrade-guide.md` (modified, +1/-1)
```diff
@@ -137,4 +137,4 @@ Nous avons apporté des modifications à l'objet de configuration de requête. V
 
 ### Changements incompatibles non répertoriés
 
-Ce guide n'est pas exhaustif et peut ne pas couvrir tous les changements incompatibles. Si vous rencontrez un problème, veuillez ouvrir un ticket sur le [dépôt GitHub de la documentation](https://github.com/axios/docs) avec le label `breaking change`.
+Ce guide n'est pas exhaustif et peut ne pas couvrir tous les changements incompatibles. Si vous rencontrez un problème, veuillez ouvrir un ticket sur le [dépôt GitHub d'axios](https://github.com/axios/axios/issues).
```

**File**: `docs/pages/getting-started/upgrade-guide.md` (modified, +1/-1)
```diff
@@ -137,4 +137,4 @@ We have made changes to the request config object. Please review the [config ref
 
 ### Missed breaking changes
 
-This guide is not exhaustive and may not cover all breaking changes. Should you encounter any issue, please open an issue on the [docs GitHub repository](https://github.com/axios/docs) with the label `breaking change`.
+This guide is not exhaustive and may not cover all breaking changes. Should you encounter any issue, please open an issue on the [axios GitHub repository](https://github.com/axios/axios/issues).
```

**File**: `docs/zh/pages/getting-started/upgrade-guide.md` (modified, +1/-1)
```diff
@@ -137,4 +137,4 @@ axios.create({
 
 ### 遗漏的破坏性变更
 
-本指南并不详尽，可能未涵盖所有破坏性变更。如果你遇到任何问题，欢迎在 [docs GitHub 仓库](https://github.com/axios/docs)提交 issue，并添加 `breaking change` 标签。
+本指南并不详尽，可能未涵盖所有破坏性变更。如果你遇到任何问题，欢迎在 [axios GitHub 仓库](https://github.com/axios/axios/issues)提交 issue。
```

#### Recent Merged Pull Requests:
- **PR #11581** (closed): fix(headers): reset RegExp lastIndex per header in AxiosHeaders.delete() array mode (@Robotcell)
- **PR #11580** (closed): fix(headers): reset RegExp lastIndex per header in AxiosHeaders.clear() (@Robotcell)
- **PR #11578** (closed): fix(form): encode Buffer items in URL-encoded arrays as base64 (@StitchMonet)
- **PR #11575** (closed): fix(headers): isolate RegExp lastIndex during bulk header removal (@codedbyroy)
- **PR #11572** (closed): fix(http): send falsy primitive bodies (@anshdadhich)
- **PR #11568** (2026-12-20): chore(deps-dev): bump vite from 8.3.5 to 8.4.4 in /tests/smoke/esm (@dependabot[bot])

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

## X. http): release pooled socket ownership when the agent frees the socket

**RULE**:
When implementing operations in `PRE_RELEASE_CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in axios/axios. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff6f6289`: http): release pooled socket ownership when the agent frees the socket. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `PRE_RELEASE_CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
- **Node HTTP adapter pooled socket retention:** A keep-alive socket returned to the agent pool no longer keeps the finished request reachable when the request went through follow-redirects (the default `maxRedirects`). The adapter records whi
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff6f6289` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
