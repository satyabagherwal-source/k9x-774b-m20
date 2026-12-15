# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: axios-axios-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "axios-axios-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T16:05:40.472Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-axios-axios-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios-axios-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T16:05:40.472Z`  
> **Learning ID**: `LEARN-EVO-axios-axios-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from axios-axios-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/axios-axios-learnings.md`  
> **Source**: github ([https://github.com/axios/axios](https://github.com/axios/axios))  
> **Source Version**: `d0b4227c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T16:05:15.934Z  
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
> **Harvest Timestamp**: 2026-12-15T16:05:15.926Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `axios/axios`
- **Description**: Promise based HTTP client for the browser and node.js
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 109410 stars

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
import mergeConfig from './mergeConfig.js';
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
      config = config || {};
      config.url = configOrUrl;
    } else {
      config = configOrUrl || {};
    }

    config = mergeConfig(this.defaults, config);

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
      try {
        promise = dispatchRequest.call(this, newConfig);
      } catch (error) {
        promise = Promise.reject(error);
      }
    }

    i = 0;
    len = responseInterceptorChain.length;

    while (i < len) {
      promise = promise.then(responseInterceptorChain[i++], responseInterceptorChain[i++]);
    }

    return promise;
  }

  getUri(config) {
    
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

  while (prototype && prototype !== Object.prototype && !seen.has(prototype)) {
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

function stringifySafely(value) {
  try {
    return String(value);
  } catch (err) {
    return '';
  }
}

function aggregateErrorMessage(error) {
  const message = error.errors
    .map((entry) => {
      try {
        return entry && entry.message ? stringifySafely(entry.message) : stringifySafely(entry);
      } catch (err) {
        return '';
      }
    })
    .filter(Boolean)
    .join('; ');

  return message || error.name || 'AggregateError';
}

// Shared with `Axios.prototype.request`, which splices the reconstructed
// caller frames in ahead of this marker.
export const CAUSED_BY_SEPARATOR = '\nCaused by: ';
const $causeStack = Symbol('causeStack');

// Match the section we appended, not marker-like text in an error message or
// a replacement stack supplied by the caller. Do not re-read the cause's stack.
export function getCauseStackIndex(error, stack) {
  const causeStack = utils.hasOwnProp(error, $causeStack) && error[$causeStack];

  return causeStack && stack.endsWith(causeStack) ? stack.length - causeStack.length : -1;
}

/**
 * Append the stack of a wrapped error to `target.stack`.
 *
 * `cause` already exposes the original error for tooling that walks the standard
 * cause chain, but many error reporters read `stack` and nothing else. Inlining
 * the wrapped stack there means those reporters surface the underlying failure
 * instead of the axios frames that normalized it (see #6670).
 *
 * Every read is defensive: a custom `Error.prepareStackTrace` hook, a runtime
 * without stack support, or a replaced `stack` property can leave the value
 * missing, non-string, or read-only, and normalizing an error must not throw
 * because of that.
 *
 * @param {Error} target The AxiosError being built.
 * @param {Error} source The error being wrapped.
 *
 * @returns {void}
 */
function appendCauseStack(target, source) {
  try {
    const sourceStack = source && source.stack;

    if (typeof sourceStack !== 'string' || !sourceStack) {
      return;
    }

    const targetStack = target.stack;

    if (typeof targetStack !== 'string' || !targetStack) {
      return;
    }

    // Each call to `from()` creates a fresh target. Re-wrapping includes the
    // previous stack verbatim, adding one cause section per wrap.
    const causeStack = CAUSED_BY_SEPARATOR + sourceStack;
    target.stack = targetStack + causeStack;
    Object.defineProperty(target, $causeStack, { __proto__: null, value: causeStack });
  } catch (e) {
    // Ignore failures from custom stack hooks or un-writable stack properties.
  }
}

class AxiosError extends Error {
  static from(error, code, config, request, response, customProps) {
    // `AggregateError` (thrown by Node on dual-stack/Happy-Eyeballs connection
    // failures) has an empty `message`; its detail lives in `errors[]`. Without
    // this, the wrapped error surfaces with a blank message (see #6721).
    let message = error.message;
    if (!message && utils.isArray(error.errors) && error.errors.len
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
- **Issue #11563** (2026-12-15): **chore(deps-dev): bump the development_dependencies group across 1 directory with 18 updates**
  *Symptoms*: Bumps the development_dependencies group with 18 updates in the / directory:  | Package | From | To | | --- | --- | --- | | [@babel/core](https://github.com/babel/babel/tree/HEAD/packages/babel-core) | `7.29.13` | `7.29.17` | | [@babel/preset-env](https://github.com/babel/babel/tree/HEAD/packages/babel-preset-env) | `7.29.14` | `7.29.17` | | [@commitlint/cli](https://github.com/conventional-changelog/commitlint/tree/HEAD/@commitlint/cli) | `21.2.4` | `21.3.0` | | [@commitlint/config-conventional](https://github.com/conventional-changelog/commitlint/tree/HEAD/@commitlint/config-conventional) | `21.2.4` | `21.3.0` | | [@rollup/plugin-alias](https://github.com/rollup/plugins/tree/HEAD/packages/alias) | `6.0.1` | `6.1.0` | | [@rollup/plugin-babel](https://github.com/rollup/plugins/tree/HEAD/packages/babel) | `7.1.0` | `7.2.0` | | [@rollup/plugin-commonjs](https://github.com/rollup/plugins/tree/HEAD/packages/commonjs) | `29.0.3` | `29.1.0` | | [@rollup/plugin-json](https://github.com/rollup/plugins/tree/HEAD/packages/json) | `6.1.0` | `6.2.0` | | [@rollup/plugin-terser](https://github.com/rollup/plugins/tree/HEAD/packages/terser) | `1.0.2` | `1.1.0` | | [@vitest/browser](https://github.com/vitest-dev/vitest/tree/HEAD/packages/browser) | `5.1.1` | `5.1.2` | | [@vitest/browser-playwright](https://github.com/vitest-dev/vitest/tree/HEAD/packages/browser-playwright) | `5.1.1` | `5.1.2` | | [eslint](https://github.com/eslint/eslint) | `10.15.0` | `10.16.0` | | [globals](https://github.c

- **Issue #11562** (2026-12-15): **chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group**
  *Symptoms*: Bumps the github-actions group with 1 update: [actions/setup-node](https://github.com/actions/setup-node).  Updates `actions/setup-node` from 7.1.0 to 7.2.0 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/actions/setup-node/releases">actions/setup-node's releases</a>.</em></p> <blockquote> <h2>v7.2.0</h2> <h2>What's Changed</h2> <h3>Enhancements:</h3> <ul> <li>fix: avoid GitHub API rate limits for the Node manifest by <a href="https://github.com/BridgeAR"><code>@​BridgeAR</code></a> in <a href="https://redirect.github.com/actions/setup-node/pull/1627">actions/setup-node#1627</a></li> <li>fix: exclude prereleases when resolving latest/current/node aliases by <a href="https://github.com/v-gowridurgad"><code>@​v-gowridurgad</code></a> in <a href="https://redirect.github.com/actions/setup-node/pull/1668">actions/setup-node#1668</a></li> <li>feat: add allow-alpha input for Node.js alpha releases by <a href="https://github.com/v-priyagupta108"><code>@​v-priyagupta108</code></a> in <a href="https://redirect.github.com/actions/setup-node/pull/1674">actions/setup-node#1674</a></li> <li>fix: send GitHub token instead of mirror-token to GitHub endpoints by <a href="https://github.com/EnesKartal"><code>@​EnesKartal</code></a> in <a href="https://redirect.github.com/actions/setup-node/pull/1669">actions/setup-node#1669</a></li> </ul> <h3>Dependency updates:</h3> <ul> <li>Bump handlebars from 4.7.9 to 4.7.10 by <a href="https://github.com/dependab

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

### Incident Patch 1: `61978855` (2026-12-08)
**Commit Message**: fix(http): report timeout while the response body is downloading (#11534)

Co-authored-by: Batianxieshen1 <[REDACTED_EMAIL]>
Co-authored-by: Jason Saayman <[REDACTED_EMAIL]>

**File**: `PRE_RELEASE_CHANGELOG.md` (modified, +1/-0)
```diff
@@ -19,6 +19,7 @@
 - **Node HTTP adapter - proxy environment variables:** The proxy lookup from `proxy-from-env` 2.1.0 now lives in `lib/helpers/proxyFromEnv.js` (MIT notice kept), with the same precedence and `no_proxy` matching. It skips a variable name that is only inherited from `Object.prototype` rather than set on `process.env`; a replaced or wrapped `process.env` is read as before. `proxy-from-env` is no longer a runtime dependency and is no longer inlined into the Node CJS bundle. `SECURITY.md` and `THREATMODEL.md` no longer list it, and the matching docs-site update is recorded in `PRE_RELEASE_DOCS.md`. Ported from the v0.x fix in [#11472](https://github.com/axios/axios/pull/11472). No public API or type changes.
 - **Node HTTP adapter - `allowedSocketPaths`:** When `allowedSocketPaths` is set, the request now connects to the same normalized `socketPath` that was checked against the allowlist, with `.` and `..` segments resolved. An absolute `socketPath` connects to its normalized absolute path. A relative `socketPath` connects to its resolved absolute path, or to the shorter path relative to the working directory when the absolute one exceeds the 103-byte Unix socket path limit. Because `..` is resolved without following symlinks, a path such as `/run/link/../app.sock` where `link` is a symlinked directory now connects to `/run/app.sock`, the path the allowlist was checked against. Windows named pipes and Linux abstract socket names (leading `\0`) are compared and connected to exactly as given. Without `allowedSocketPaths`, `socketPath` is used as given, as before. Ported from the v0.x fix in [#11475](https://github.com/axios/axios/pull/11475). No public API or type changes; the matching README and docs-site wording is recorded in `PRE_RELEASE_DOCS.md`.
 - **Node HTTP adapter - redirect options:** With redirects enabled (the default), the adapter now passes `follow-redirects` explicit values for the options it reads that axios does not otherwise set, and resets `auth` and `query` on each redirect hop before the redirect hooks run (own Basic credentials are still restored on same-origin hops). A custom `transport` gets the same explicit values on the first request. Requests are sent as before, and `maxRedirects: 0` is unchanged. On Deno, where `follow-redirects` parses the redirect `Location` with `url.parse`, credentials in that URL are no longer used for the next hop, matching Node.js. Ported from the v0.x fix in [#11473](https://github.com/axios/axios/pull/11473). No public API or type changes.
+- **Node HTTP adapter - timeout while the response body downloads:** With the built-in follow-redirects transport (the default when redirects are enabled), a `timeout` that fires after the response headers arrive but while the body is still downloading now reports the configured timeout. follow-redirects removes the request-level timeout callback once the response arrives but keeps a socket timeout that destroys the socket, so axios previously surfaced the stall as a generic stream failure: buffered responses rejected with `ERR_BAD_RESPONSE` "stream has been aborted" and the partial response attached, or, when the body was decompressed (gzip is requested by default) or passed through `onDownloadProgress` or `maxRate`, with `ECONNRESET` "aborted"; streamed responses emitted a plain `Error` with code `ECONNRESET`. The adapter now attaches a timeout listener to the response socket: buffered responses reject with `ECONNABORTED` (or `ETIMEDOUT` with `transitional.clarifyTimeoutError`) and `timeoutErrorMessage`, and streamed responses emit the same `AxiosError` on the response stream. A timeout that fires after the whole body has arrived is ignored, so a stream read later or a response throttled by `maxRate` is not cut short. The listener is removed once the response finishes, so a reused keep-alive socket does not collect stale listeners. Because the error is now a timeout error, it no longer carries `error.response`; code that checked `ERR_BAD_RESPONSE` or `ECONNRESET` for a stalled body should check the timeout codes instead. With `transitional.clarifyTimeoutError`, these errors are `ETIMEDOUT` with no response, which retry helpers such as axios-retry retry by default. The timeout is still the socket idle timeout that follow-redirects already applied, so streams that previously survived are not cut short. `maxRedirects: 0` and custom `transport` configurations are unchanged; with `maxRedirects: 0`, a streamed body that stalls after the headers arrive is still not timed out, as before. New CJS smoke tests cover the stalled-body timeout and the keep-alive listener cleanup on Node.js 12 to 18. No public API or type changes. ([#11533](https://github.com/axios/axios/issues/11533), [#11534](https://github.com/axios/axios/pull/11534))
 
 ## Documentation
 
```

**File**: `lib/adapters/http.js` (modified, +39/-0)
```diff
@@ -1224,6 +1224,7 @@ export default isHttpAdapterSupported &&
       }
       let transport;
       let isNativeTransport = false;
+      let isFollowRedirectsTransport = false;
       const isHttpsRequest = isHttps.test(options.protocol);
       // Don't clobber a CONNECT-tunneling agent installed by setProxy() for an
       // HTTPS target.
@@ -1324,6 +1325,7 @@ export default isHttpAdapterSupported &&
           }
           setRedirectDefaults(options);
           transport = isHttpsRequest ? httpsFollow : httpFollow;
+          isFollowRedirectsTransport = true;
         }
       }
 
@@ -1400,6 +1402,43 @@ export default isHttpAdapterSupported &&
 
         const streams = [res];
 
+        // follow-redirects clears the request-level timeout once the response
+        // headers arrive, but leaves a socket timeout that destroys the socket
+        // without reporting the configured timeout (see #11533). Attach a
+        // timeout listener to the response socket so a stalled body rejects
+        // with ECONNABORTED/ETIMEDOUT instead of "stream has been aborted". For
+        // a streamed response the promise has already resolved, so the abort
+        // listener below destroys the response stream with the timeout error.
+        //
+        // This works because follow-redirects' timeout listener calls
+        // socket.destroy(), which defers the socket's 'close', and so the
+        // response's 'aborted' event, to a later tick. The timeout error
+        // therefore settles the request first, whichever listener runs first.
+        // Recheck this when upgrading follow-redirects.
+        //
+        // Once the whole body has arrived, the server is no longer stalling:
+        // a consumer that reads the body slowly (a late-read stream, or
+        // maxRate throttling) must not be timed out, so the listener ignores
+        // a timeout after res.complete is set.
+        //
+        // The listener is removed once the response finishes rather than on
+        // 'close' alone: on Node.js 12 a keep-alive response does not emit
+        // 'close' before the socket is reused, which would leave a stale
+        // listener on the pooled socket for every reuse.
+        if (isFollowRedirectsTransport && rawTimeout && res.socket) {
+          const responseSocket = res.socket;
+          const onResponseTimeout = function onResponseTimeout() {
+            if (res.complete) return;
+            abort(createTimeoutError(timeoutString));
+          };
+
+          responseSocket.once('timeout', onResponseTimeout);
+          const offResponseFinished = stream.finished(res, () => {
+            offResponseFinished();
+            responseSocket.removeListener('timeout', onResponseTimeout);
+          });
+        }
+
         const responseLength = utils.toFiniteNumber(res.headers['content-length']);
 
         if (onDownloadProgress || maxDownloadRate) {
```

**File**: `tests/smoke/cjs/tests/responseTimeout.smoke.test.cjs` (added, +158/-0)
```diff
@@ -0,0 +1,158 @@
+const http = require('http');
+const axios = require('axios');
+const { describe, it, afterEach } = require('mocha');
+const { expect } = require('chai');
+
+const startServer = (handler) => {
+  return new Promise((resolve) => {
+    const server = http.createServer(handler);
+    const sockets = new Set();
+
+    // Keep pooled sockets open long enough to be reused by the client agent.
+    server.keepAliveTimeout = 10000;
+    server.on('connection', (socket) => {
+      sockets.add(socket);
+      socket.on('close', () => sockets.delete(socket));
+    });
+    server.destroySockets = () => sockets.forEach((socket) => socket.destroy());
+
+    server.listen(0, '127.0.0.1', () => {
+      resolve(server);
+    });
+  });
+};
+
+const stopServer = (server) => {
+  if (!server || !server.listening) {
+    return Promise.resolve();
+  }
+
+  server.destroySockets();
+
+  return new Promise((resolve, reject) => {
+    server.close((error) => {
+      if (error) {
+        reject(error);
+        return;
+      }
+      resolve();
+    });
+  });
+};
+
+const stallAfterFirstChunk = (req, res) => {
+  res.writeHead(200, { 'Content-Type': 'text/plain' });
+  res.write('chunk 1');
+
+  const timer = setTimeout(() => {
+    if (!res.destroyed) {
+      res.end('chunk 2');
+    }
+  }, 1000);
+  res.once('close', () => clearTimeout(timer));
+};
+
+describe('response body timeout compat (dist export only)', () => {
+  let server;
+  let agent;
+
+  afterEach(async () => {
+    if (agent) {
+      agent.destroy();
+      agent = undefined;
+    }
+    await stopServer(server);
+    server = undefined;
+  });
+
+  it('rejects with ECONNABORTED when the response body stalls', async () => {
+    server = await startServer(stallAfterFirstChunk);
+    const { port } = server.address();
+
+    const err = await axios
+      .get(`http://127.0.0.1:${port}/stall`, {
+        proxy: false,
+        timeout: 200,
+        timeoutErrorMessage: 'custom timeout',
+      })
+      .catch((e) => e);
+
+    expect(axios.isAxiosError(err)).to.equal(true);
+    expect(err.code).to.equal('ECONNABORTED');
+    expect(err.message).to.equal('custom timeout');
+  });
+
+  it('errors a streamed response with ECONNABORTED when the body stalls', async () => {
+    server = await startServer(stallAfterFirstChunk);
+    const { port } = server.address();
+
+    const response = await axios.get(`http://127.0.0.1:${port}/stall`, {
+      proxy: false,
+      responseType: 'stream',
+      timeout: 200,
+      timeoutErrorMessage: 'custom timeout',
+    });
+
+    const err = await new Promise((resolve) => {
+      response.data.on('error', resolve);
+      response.data.on('end', () => resolve(new Error('stream ended without a timeout')));
+      response.data.resume();
+    });
+
+    expect(axios.isAxiosError(err)).to.equal(true);
+    expect(err.code).to.equal('ECONNABORTED');
+    expect(err.message).to.equal('custom timeout');
+  });
+
+  it('does not leave response timeout listeners on a reused keep-alive socket', async () => {
+    // On Node.js 12, a keep-alive response does not emit 'close' before its
+    // socket is reused, so a listener removed only on 'close' would pile up
+    // on the pooled socket.
+    server = await startServer((req, res) => {
+      res.end('ok');
+    });
+    const { port } = server.address();
+    agent = new http.Agent({ keepAlive: true, maxSockets: 1 });
+
+    const sockets = [];
+    const createConnection = agent.createConnection;
+    agent.createConnection = function () {
+      const socket = createConnection.apply(agent, arguments);
+      sockets.push(socket);
+      return socket;
+    };
+
+    const warnings = [];
+    const onWarning = (warning) => warnings.push(warning);
+    const settle = () => new Promise((resolve) => setTimeout(resolve, 10));
+    const request = () =>
+      axios.get(`http://127.0.0.1:${port}/keep-alive`, {
+        proxy: false,
+        httpAgent: agent,
+        timeout: 1000,
+      });
+
+    process.on('warning', onWarning);
+
+    try {
+      expect((await request()).data).to.equal('ok');
+      await settle();
+
+      expect(sockets).to.have.length(1);
+      const baseline = sockets[0].listenerCount('timeout');
+
+      for (let i = 0; i < 12; i++) {
+        expect((await request()).data).to.equal('ok');
+      }
+      await settle();
+
+      expect(sockets, 'the keep-alive socket should be reused').to.have.length(1);
+      expect(sockets[0].listenerCount('timeout')).to.equal(baseline);
+      expect(
+        warnings.filter((warning) => warning.name === 'MaxListenersExceededWarning')
+      ).to.deep.equal([]);
+    } finally {
+      process.removeListener('warning', onWarning);
+    }
+  });
+});
```

**File**: `tests/unit/adapters/http.test.js` (modified, +246/-0)
```diff
@@ -4592,6 +4592,252 @@ describe('supports http with nodejs', () => {
     }
   });
 
+  it('should report a timeout while the response body is downloading', async () => {
+    const gzipped = zlib.gzipSync('x'.repeat(64 * 1024));
+    const server = await startHTTPServer((req, res) => {
+      if (req.url === '/redirect') {
+        res.writeHead(302, { Location: '/slow-body' });
+        res.end();
+        return;
+      }
+
+      if (req.url === '/slow-gzip') {
+        // Send half of a gzipped body, then stall.
+        res.writeHead(200, { 'Content-Type': 'text/plain', 'Content-Encoding': 'gzip' });
+        res.write(gzipped.subarray(0, gzipped.length >> 1));
+      } else {
+        res.writeHead(200, { 'Content-Type': 'text/plain' });
+        res.write('chunk 1');
+      }
+
+      const timer = setTimeout(() => {
+        if (!res.destroyed) {
+          res.end(req.url === '/slow-gzip' ? gzipped.subarray(gzipped.length >> 1) : 'chunk 2');
+        }
+      }, 500);
+      res.once('close', () => clearTimeout(timer));
+    });
+
+    const baseURL = `http://localhost:${server.address().port}`;
+    const cases = [
+      { path: '/slow-body', config: {} },
+      { path: '/slow-body', config: { maxRedirects: 0 } },
+      { path: '/redirect', config: {} },
+      { path: '/slow-gzip', config: {} },
+      { path: '/slow-body', config: { onDownloadProgress: () => {} } },
+    ];
+
+    try {
+      for (const { path, config } of cases) {
+        await assert.rejects(
+          axios.get(path, {
+            baseURL,
+            timeout: 100,
+            timeoutErrorMessage: 'custom timeout',
+            ...config,
+          }),
+          (error) => {
+            assert.ok(error instanceof AxiosError);
+            assert.strictEqual(error.code, AxiosError.ECONNABORTED);
+            assert.strictEqual(error.message, 'custom timeout');
+            assert.strictEqual(error.response, undefined);
+
+            return true;
+          },
+          `${path} ${JSON.stringify(config)}`
+        );
+      }
+
+      await assert.rejects(
+        axios.get('/slow-body', {
+          baseURL,
+          timeout: 100,
+          transitional: { clarifyTimeoutError: true },
+        }),
+        (error) => {
+          assert.ok(error instanceof AxiosError);
+          assert.strictEqual(error.code, AxiosError.ETIMEDOUT);
+
+          return true;
+        }
+      );
+    } finally {
+      await stopHTTPServer(server);
+    }
+  });
+
+  it('should report a timeout on a stalled streamed response body', async () => {
+    const server = await startHTTPServer((req, res) => {
+      res.writeHead(200, { 'Content-Type': 'text/plain' });
+      res.write('chunk 1');
+
+      const timer = setTimeout(() => {
+        if (!res.destroyed) {
+          res.end('chunk 2');
+        }
+      }, 500);
+      res.once('close', () => clearTimeout(timer));
+    });
+
+    const url = `http://localhost:${server.address().port}/slow-stream`;
+
+    try {
+      const response = await axios.get(url, {
+        responseType: 'stream',
+        timeout: 100,
+        timeoutErrorMessage: 'custom timeout',
+      });
+
+      await assert.rejects(
+        new Promise((resolve, reject) => {
+          response.data.on('error', reject);
+          response.data.on('end', () => resolve('ended'));
+          response.data.resume();
+        }),
+        (error) => {
+          assert.ok(error instanceof AxiosError);
+          assert.strictEqual(error.code, AxiosError.ECONNABORTED);
+          assert.strictEqual(error.message, 'custom timeout');
+
+          return true;
+        }
+      );
+    } finally {
+      await stopHTTPServer(server);
+    }
+  });
+
+  it('should not leave response timeout listeners on a reused keep-alive socket', async () => {
+    // A general guard against leaking the response timeout listener onto a
+    // pooled socket. On the Node.js versions this suite runs on, the response
+    // emits 'close' before the socket is reused, so this does not distinguish
+    // removing the listener on 'close' from removing it when the response
+    // finishes; it fails if the listener is not removed at all.
+    //
+    // A short server keep-alive hint makes newer Node.js agents drop pooled
+    // sockets right away, so give the socket long enough to be reused.
+    const server = await startHTTPServer(
+      (req, res) => {
+        res.end('ok');
+      },
+      { keepAlive: 10000 }
+    );
+
+    const agent = new http.Agent({ keepAlive: true, maxSockets: 1 });
+    const sockets = [];
+    const createConnection = agent.createConnection;
+    agent.createConnection = (...args) => {
+      const socket = createConnection.apply(agent, args);
+      sockets.push(socket);
+      return socket;
+    };
+    const url = `http://localhost:${server.address().port}/keep-alive`;
+    const warnings = [];
+    const onWarning = (warning) => warnings.push(warning);
+    const settle = () => new Promise
```

---

### Incident Patch 2: `d0b4227c` (2026-12-15)
**Commit Message**: fix(core): bound AxiosError.toJSON by labeling agents instead of serializing them (#11362)

Co-authored-by: Jason Saayman <[REDACTED_EMAIL]>

**File**: `PRE_RELEASE_CHANGELOG.md` (modified, +1/-0)
```diff
@@ -9,6 +9,7 @@
 - **Fetch adapter - native FormData Content-Type outside browsers:** Native `FormData` bodies sent through the fetch adapter outside browsers (Node.js, Bun, Deno) are now sent with a generated `multipart/form-data; boundary=...` header that matches the body. Previously the request kept the `application/x-www-form-urlencoded` default, or any other non-multipart `Content-Type` such as `text/plain`, while fetch serialized a multipart body, so servers could not parse it. This matches the Node HTTP adapter and axios in browsers. An explicit `multipart/form-data` type with a `boundary` parameter is still preserved and used to serialize the body; a `boundary=` that only appears inside another parameter's quoted value no longer counts. For a native `FormData` body, an empty `boundary=` (or `boundary=""`) now counts as no boundary in every environment, including browsers, so the request is sent with a generated boundary instead of rejecting with `ERR_BAD_OPTION_VALUE`; a non-empty invalid boundary, such as one longer than 70 characters, still rejects. No public API or type changes. (**[#11351](https://github.com/axios/axios/pull/11351)**, related to **[#6993](https://github.com/axios/axios/issues/6993)**)
 - **Blob and File request bodies:** A POST, PUT or PATCH with a `Blob` or `File` body and no `Content-Type` is now sent with the Blob's own `type` as `Content-Type`, or `application/octet-stream` when the type is empty, instead of the default `application/x-www-form-urlencoded`. Previously the fetch and XHR adapters sent that default as an explicit header, which overrode the Blob's type; for example, an upload to a presigned URL got the wrong content type. The default is chosen in `dispatchRequest` after `transformRequest` runs, so it also applies when a custom `transformRequest` replaces the default and returns the Blob, and it never overwrites a `Content-Type` that the request sets. Other methods, such as a GET or DELETE with a Blob body, are unchanged. Behavior changes: in browsers, a cross-origin POST with a Blob or File body whose resulting type is not CORS-safelisted, such as `application/json` or the `application/octet-stream` fallback, now triggers a preflight `OPTIONS` request, as PUT and PATCH already did, so the server must answer the preflight and list `Content-Type` in `Access-Control-Allow-Headers`. A Blob whose type is still CORS-safelisted, such as `text/plain` or `text/plain;charset=utf-8`, does not add a preflight. On the Node HTTP adapter, a POST, PUT or PATCH with an empty Blob or File body now gets its type or `application/octet-stream` instead of `application/x-www-form-urlencoded`. With the fetch and XHR adapters, a `Content-Type` set on the request still wins, and `'Content-Type': false` leaves the header to the runtime; the Node HTTP adapter still replaces an explicit `Content-Type` string with the type of a non-empty Blob, as before, and keeps `'Content-Type': false`. No public API or type changes. ([#11532](https://github.com/axios/axios/pull/11532))
 - **Node HTTP adapter - timeout while the response body downloads:** With the built-in follow-redirects transport (the default when redirects are enabled), a `timeout` that fires after the response headers arrive but while the body is still downloading now reports the configured timeout. follow-redirects removes the request-level timeout callback once the response arrives but keeps a socket timeout that destroys the socket, so axios previously surfaced the stall as a generic stream failure: buffered responses rejected with `ERR_BAD_RESPONSE` "stream has been aborted" and the partial response attached, or, when the body was decompressed (gzip is requested by default) or passed through `onDownloadProgress` or `maxRate`, with `ECONNRESET` "aborted"; streamed responses emitted a plain `Error` with code `ECONNRESET`. The adapter now attaches a timeout listener to the response socket: buffered responses reject with `ECONNABORTED` (or `ETIMEDOUT` with `transitional.clarifyTimeoutError`) and `timeoutErrorMessage`, and streamed responses emit the same `AxiosError` on the response stream. A timeout that fires after the whole body has arrived is ignored, so a stream read later or a response throttled by `maxRate` is not cut short. The listener is removed once the response finishes, so a reused keep-alive socket does not collect stale listeners. Because the error is now a timeout error, it no longer carries `error.response`; code that checked `ERR_BAD_RESPONSE` or `ECONNRESET` for a stalled body should check the timeout codes instead. With `transitional.clarifyTimeoutError`, these errors are `ETIMEDOUT` with no response, which retry helpers such as axios-retry retry by default. The timeout is still the socket idle timeout that follow-redirects already applied, so streams that previously survived are not cut short. `maxRedirects: 0` and custom `transport` configurations are unchanged; with `maxRedirects: 0`, a streamed body that stalls 
```

**File**: `PRE_RELEASE_DOCS.md` (modified, +10/-0)
```diff
@@ -19,3 +19,13 @@ Do not store raw diffs or line-number-only instructions here; prefer stable sect
 - **Notes:** Constraints, release-only wording, translation follow-up, etc.
 
 ## Unreleased
+
+### Agents in `AxiosError#toJSON()` snapshots
+
+- **Change:** `AxiosError#toJSON()` replaces Node agents in the config snapshot with a `[ClassName]` label instead of serializing them.
+- **Source:** [PR #11362](https://github.com/axios/axios/pull/11362), [issue #11145](https://github.com/axios/axios/issues/11145).
+- **Status:** Pending.
+- **Docs targets:** The `toJSON` and `redact` paragraph in the README "Handling Errors" section; `docs/pages/advanced/error-handling.md` and its Spanish, French, and Chinese translations; the `httpAgent`/`httpsAgent` entries in the request config pages if they mention logging.
+- **Required content:** Say that the config in `error.toJSON()` (and `JSON.stringify(error)`) shows an agent as a label such as `[Agent]` or `[HttpsProxyAgent]`, not its fields. This applies to class instances under `httpAgent` or `httpsAgent` keys at any depth, to other references to the agent set on `config.httpAgent` or `config.httpsAgent`, and to class instances (not plain objects) without a `toJSON()` method that have a Node agent's shape (an `addRequest()` method and own `sockets`, `freeSockets`, and `requests` data properties), such as the agent reached through a response stream sent as `data`. Values under the agent keys that are plain objects, arrays, `Date`, `RegExp`, `URLSearchParams`, or that have a `toJSON()` method keep their usual serialization. Applications that need agent details in logs should record them from the agent directly. Next to the existing `redact` text, note that a redacted key's value is no longer read, so a getter there is not invoked.
+- **Examples:** `new AxiosError('Boom', 'ECODE', { httpAgent: new http.Agent() }).toJSON().config.httpAgent` is `'[Agent]'`.
+- **Notes:** Reason for the change: snapshots that walked an in-use agent grew without bound and could exhaust the heap.
```

**File**: `lib/core/AxiosError.js` (modified, +154/-9)
```diff
@@ -5,28 +5,170 @@ import AxiosHeaders from './AxiosHeaders.js';
 
 export const REDACTED = '[REDACTED ****]';
 
+// A Node agent keeps `sockets`, `freeSockets`, and `requests` maps whose
+// sockets and requests share subgraphs, most of all Node's timer lists when a
+// `timeout` is set. The snapshot walk serializes a shared subgraph once for
+// every path that reaches it, so a logged AxiosError could grow without bound
+// and exhaust the heap (#11145). During serialization, without mutating the
+// live config, a bounded '[Name]' label replaces:
+// - a class instance stored under an httpAgent/httpsAgent key at any depth;
+// - any other reference, under any key or in an array or Set, to the agent
+//   stored as an own data property at config.httpAgent or config.httpsAgent;
+// - an object under any key that has the shape of a Node agent: an
+//   addRequest() method and own sockets, freeSockets, and requests data
+//   properties, such as the agent of a request reached through a stream
+//   passed as `data`. The shape check never invokes a getter.
+// Under the agent keys, plain objects, arrays, Date, RegExp, URLSearchParams,
+// and values with their own or an inherited toJSON keep their usual
+// serialization; other class instances, including Map, Set, and typed arrays,
+// are labeled. A value with a toJSON method is never labeled by its shape.
+// Agents set through a getter or inherited by the config are not collected
+// for the identity check; the value at an agent key is inspected (no getter
+// runs) even when that key is redacted.
+const AGENT_KEYS = ['httpAgent', 'httpsAgent'];
+const MAX_AGENT_LABEL_LENGTH = 100;
+
+// The prototype walks below stop at an object they have already visited, so a
+// Proxy whose getPrototypeOf trap returns a cycle cannot loop forever.
 function hasOwnOrPrototypeToJSON(source) {
   if (utils.hasOwnProp(source, 'toJSON')) {
     return true;
   }
 
+  const seen = new Set([source]);
   let prototype = Object.getPrototypeOf(source);
 
-  while (prototype && prototype !== Object.prototype) {
+  while (prototype && prototype !== Object.prototype && !seen.has(prototype)) {
     if (utils.hasOwnProp(prototype, 'toJSON')) {
       return true;
     }
 
+    seen.add(prototype);
     prototype = Object.getPrototypeOf(prototype);
   }
 
   return false;
 }
 
+function isAgentLike(value) {
+  if (!utils.isObject(value)) {
+    return false;
+  }
+
+  try {
+    return !(
+      utils.isPlainObject(value) ||
+      utils.isArray(value) ||
+      hasOwnOrPrototypeToJSON(value) ||
+      utils.isDate(value) ||
+      utils.isRegExp(value) ||
+      utils.isURLSearchParams(value)
+    );
+  } catch (e) {
+    // an object that cannot be inspected is labeled rather than walked
+    return true;
+  }
+}
+
+// Return the value of a data property found on `source` (or, with
+// `inherited`, on its prototype chain) without invoking an accessor. A missing
+// key or an accessor gives undefined.
+function readDataProperty(source, key, inherited) {
+  const seen = new Set();
+  let target = source;
+
+  while (target && !seen.has(target)) {
+    seen.add(target);
+    const descriptor = Object.getOwnPropertyDescriptor(target, key);
+
+    if (descriptor) {
+      return 'value' in descriptor ? descriptor.value : undefined;
+    }
+
+    if (!inherited) {
+      return undefined;
+    }
+
+    target = Object.getPrototypeOf(target);
+  }
+
+  return undefined;
+}
+
+// The pool maps are own data properties of every Node agent instance, so a
+// polluted Object.prototype cannot make an ordinary object match. The check
+// reads property descriptors only, so no getter runs, including one on a key
+// that `redact` will mask.
+function hasAgentShape(value) {
+  try {
+    return (
+      utils.isObject(readDataProperty(value, 'sockets')) &&
+      utils.isObject(readDataProperty(value, 'freeSockets')) &&
+      utils.isObject(readDataProperty(value, 'requests')) &&
+      utils.isFunction(readDataProperty(value, 'addRequest', true)) &&
+      !utils.isPlainObject(value) &&
+      !hasOwnOrPrototypeToJSON(value)
+    );
+  } catch (e) {
+    // an object that cannot be inspected keeps its usual serialization
+    return false;
+  }
+}
+
+function agentLabel(value) {
+  let name;
+  try {
+    const ctor = value.constructor;
+    name = ctor && ctor.name;
+  } catch (e) {
+    // a throwing constructor or name accessor still gets the generic label
+  }
+  const isUsableName =
+    typeof name === 'string' && name.length > 0 && name.length <= MAX_AGENT_LABEL_LENGTH;
+  return `[${isUsableName ? name : 'Agent'}]`;
+}
+
+// Collect the agents set directly on the config so other references to the
+// same instance are labeled too. Only own data properties are read, so no
+// getter runs here.
+function createAgentReplacer(config) {
+  const knownAgents = new Set();
+
+  if (utils.isObject(config)) {
+    for (const key of AGENT_KEYS) {
+      let descriptor;
+      try {
+        descripto
```

**File**: `lib/utils.js` (modified, +10/-3)
```diff
@@ -1012,9 +1012,16 @@ function isSpecCompliantForm(thing) {
  * Recursively converts an object to a JSON-compatible object, handling circular references and Buffers.
  *
  * @param {Object} obj - The object to convert.
+ * @param {Function} [replacer] - Optional `(value, key) => value` function, called for each
+ *   child value before it is visited; any other truthy value throws when the first child
+ *   is reached. Its return value is serialized in place of the
+ *   original. `key` is the property name for object properties, the index for array
+ *   elements, and `undefined` for Set elements. It is not called for the root value, or
+ *   for the children of a Buffer or of an object with a `toJSON` method, because those
+ *   are returned unchanged without being walked.
  * @returns {Object} The JSON-compatible object.
  */
-const toJSONObject = (obj) => {
+const toJSONObject = (obj, replacer) => {
   const visited = new WeakSet();
 
   const visit = (source) => {
@@ -1037,14 +1044,14 @@ const toJSONObject = (obj) => {
         if (isSet(source)) {
           target = [];
           for (const value of source) {
-            const reducedValue = visit(value);
+            const reducedValue = visit(replacer ? replacer(value, undefined) : value);
             !isUndefined(reducedValue) && target.push(reducedValue);
           }
         } else {
           target = isArray(source) ? [] : {};
 
           forEach(source, (value, key) => {
-            const reducedValue = visit(value);
+            const reducedValue = visit(replacer ? replacer(value, key) : value);
             !isUndefined(reducedValue) && (target[key] = reducedValue);
           });
         }
```

**File**: `tests/unit/core/AxiosError.test.js` (modified, +685/-0)
```diff
@@ -1,7 +1,11 @@
 import { describe, it, expect } from 'vitest';
 import { isNativeError } from 'node:util/types';
+import http from 'http';
+import https from 'https';
 import AxiosError from '../../../lib/core/AxiosError.js';
 import AxiosHeaders from '../../../lib/core/AxiosHeaders.js';
+import axios from '../../../index.js';
+import { startHTTPServer, stopHTTPServer } from '../../setup/server.js';
 
 describe('core::AxiosError', () => {
   it('creates an error with message, config, code, request, response, stack and isAxiosError', () => {
@@ -611,4 +615,685 @@ describe('core::AxiosError', () => {
       expect(error.toJSON().config.redact).toEqual(['password']);
     });
   });
+
+  describe('toJSON agent serialization', () => {
+    it('replaces agent instances with a label instead of walking the socket pool', () => {
+      const httpAgent = new http.Agent({ keepAlive: true });
+      const httpsAgent = new https.Agent({ keepAlive: true });
+
+      // a populated pool is the OOM trigger: every host key shares the same
+      // request/response subgraphs, and the per-path walk re-serializes them
+      // for each path (#11145)
+      const shared = { remote: {}, queue: [] };
+      for (let i = 0; i < 8; i++) {
+        const socket = { req: { shared, socket: null }, res: { shared } };
+        socket.req.socket = socket;
+        httpAgent.sockets[`host${i}:80:`] = [socket];
+        httpAgent.requests[`host${i}:80:`] = [{ shared }];
+      }
+      // a shared node reached through 2^14 paths, like the timer lists that
+      // pooled sockets link together, serializes to hundreds of kilobytes
+      // when the agent is walked
+      let dag = { leaf: true };
+      for (let i = 0; i < 14; i++) {
+        dag = { a: dag, b: dag };
+      }
+      httpAgent.sockets['dag:80:'] = [{ dag }];
+
+      const config = { url: '/api', httpAgent, httpsAgent };
+      const error = new AxiosError('Boom', 'ECODE', config);
+      const json = error.toJSON();
+
+      expect(json.config).toEqual({ url: '/api', httpAgent: '[Agent]', httpsAgent: '[Agent]' });
+      expect(JSON.stringify(json.config).length).toBeLessThan(2000);
+
+      // the live config is not mutated by serialization
+      expect(config.httpAgent).toBe(httpAgent);
+    });
+
+    it('labels third-party agent classes by their constructor name', () => {
+      class AgentkeepAlive {}
+      const config = { httpAgent: new AgentkeepAlive() };
+      const error = new AxiosError('Boom', 'ECODE', config);
+
+      expect(error.toJSON().config.httpAgent).toBe('[AgentkeepAlive]');
+    });
+
+    it('leaves non-instance values under agent keys untouched', () => {
+      const config = {
+        httpAgent: true,
+        httpsAgent: { keepAlive: true },
+        nested: { httpAgent: ['a'], httpsAgent: null },
+      };
+      const error = new AxiosError('Boom', 'ECODE', config);
+      const json = error.toJSON();
+
+      expect(json.config.httpAgent).toBe(true);
+      expect(json.config.httpsAgent).toEqual({ keepAlive: true });
+      expect(json.config.nested.httpAgent).toEqual(['a']);
+      expect(json.config.nested.httpsAgent).toBeNull();
+    });
+
+    it('does not invoke inherited agent accessors', () => {
+      const config = Object.create({
+        get httpAgent() {
+          throw new Error('inherited accessor invoked');
+        },
+      });
+      config.url = '/api';
+      const error = new AxiosError('Boom', 'ECODE', config);
+
+      expect(() => error.toJSON()).not.toThrow();
+      expect(error.toJSON().config).not.toHaveProperty('httpAgent');
+    });
+
+    it('labels agents reachable through a circular config reference', () => {
+      const httpAgent = new http.Agent();
+      const config = { url: '/api', httpAgent };
+      config.self = config;
+      const error = new AxiosError('Boom', 'ECODE', config);
+      const json = error.toJSON();
+
+      // the circular key is dropped by the visited check, and every path into
+      // the config sees the label rather than the live agent
+      expect(json.config.httpAgent).toBe('[Agent]');
+      expect(json.config).not.toHaveProperty('self');
+      expect(JSON.stringify(json.config).length).toBeLessThan(2000);
+      expect(config.httpAgent).toBe(httpAgent);
+    });
+
+    it('labels agents inside a frozen config', () => {
+      const httpAgent = new http.Agent();
+      const config = Object.freeze({ url: '/api', httpAgent });
+      const error = new AxiosError('Boom', 'ECODE', config);
+      const json = error.toJSON();
+
+      // the label is substituted while building the snapshot, so a frozen
+      // config is read but never written
+      expect(json.config.httpAgent).toBe('[Agent]');
+      expect(JSON.stringify(json.config).length).toBeLessThan(2000);
+      expect(config.httpAgent).toBe(httpAgent);
+      expect(Object.isFrozen(config)).toBe(true);
+    });
+
+    it('labels agents exposed through an own accessor', () => {
+      const httpAgent = new 
```

---

### Incident Patch 3: `26fd9fd4` (2026-12-08)
**Commit Message**: fix(fetch): send native FormData as multipart/form-data in Node.js (#11351)

Co-authored-by: Jason Saayman <[REDACTED_EMAIL]>

**File**: `PRE_RELEASE_CHANGELOG.md` (modified, +1/-0)
```diff
@@ -6,6 +6,7 @@
 
 ## Bug Fixes
 
+- **Fetch adapter - native FormData Content-Type outside browsers:** Native `FormData` bodies sent through the fetch adapter outside browsers (Node.js, Bun, Deno) are now sent with a generated `multipart/form-data; boundary=...` header that matches the body. Previously the request kept the `application/x-www-form-urlencoded` default, or any other non-multipart `Content-Type` such as `text/plain`, while fetch serialized a multipart body, so servers could not parse it. This matches the Node HTTP adapter and axios in browsers. An explicit `multipart/form-data` type with a `boundary` parameter is still preserved and used to serialize the body; a `boundary=` that only appears inside another parameter's quoted value no longer counts. For a native `FormData` body, an empty `boundary=` (or `boundary=""`) now counts as no boundary in every environment, including browsers, so the request is sent with a generated boundary instead of rejecting with `ERR_BAD_OPTION_VALUE`; a non-empty invalid boundary, such as one longer than 70 characters, still rejects. No public API or type changes. (**[#11351](https://github.com/axios/axios/pull/11351)**, related to **[#6993](https://github.com/axios/axios/issues/6993)**)
 - **Blob and File request bodies:** A POST, PUT or PATCH with a `Blob` or `File` body and no `Content-Type` is now sent with the Blob's own `type` as `Content-Type`, or `application/octet-stream` when the type is empty, instead of the default `application/x-www-form-urlencoded`. Previously the fetch and XHR adapters sent that default as an explicit header, which overrode the Blob's type; for example, an upload to a presigned URL got the wrong content type. The default is chosen in `dispatchRequest` after `transformRequest` runs, so it also applies when a custom `transformRequest` replaces the default and returns the Blob, and it never overwrites a `Content-Type` that the request sets. Other methods, such as a GET or DELETE with a Blob body, are unchanged. Behavior changes: in browsers, a cross-origin POST with a Blob or File body whose resulting type is not CORS-safelisted, such as `application/json` or the `application/octet-stream` fallback, now triggers a preflight `OPTIONS` request, as PUT and PATCH already did, so the server must answer the preflight and list `Content-Type` in `Access-Control-Allow-Headers`. A Blob whose type is still CORS-safelisted, such as `text/plain` or `text/plain;charset=utf-8`, does not add a preflight. On the Node HTTP adapter, a POST, PUT or PATCH with an empty Blob or File body now gets its type or `application/octet-stream` instead of `application/x-www-form-urlencoded`. With the fetch and XHR adapters, a `Content-Type` set on the request still wins, and `'Content-Type': false` leaves the header to the runtime; the Node HTTP adapter still replaces an explicit `Content-Type` string with the type of a non-empty Blob, as before, and keeps `'Content-Type': false`. No public API or type changes. ([#11532](https://github.com/axios/axios/pull/11532))
 - **Node HTTP adapter - timeout while the response body downloads:** With the built-in follow-redirects transport (the default when redirects are enabled), a `timeout` that fires after the response headers arrive but while the body is still downloading now reports the configured timeout. follow-redirects removes the request-level timeout callback once the response arrives but keeps a socket timeout that destroys the socket, so axios previously surfaced the stall as a generic stream failure: buffered responses rejected with `ERR_BAD_RESPONSE` "stream has been aborted" and the partial response attached, or, when the body was decompressed (gzip is requested by default) or passed through `onDownloadProgress` or `maxRate`, with `ECONNRESET` "aborted"; streamed responses emitted a plain `Error` with code `ECONNRESET`. The adapter now attaches a timeout listener to the response socket: buffered responses reject with `ECONNABORTED` (or `ETIMEDOUT` with `transitional.clarifyTimeoutError`) and `timeoutErrorMessage`, and streamed responses emit the same `AxiosError` on the response stream. A timeout that fires after the whole body has arrived is ignored, so a stream read later or a response throttled by `maxRate` is not cut short. The listener is removed once the response finishes, so a reused keep-alive socket does not collect stale listeners. Because the error is now a timeout error, it no longer carries `error.response`; code that checked `ERR_BAD_RESPONSE` or `ECONNRESET` for a stalled body should check the timeout codes instead. With `transitional.clarifyTimeoutError`, these errors are `ETIMEDOUT` with no response, which retry helpers such as axios-retry retry by default. The timeout is still the socket idle timeout that follow-redirects already applied, so streams that previously survived are not cut short. `maxRedirects: 0` and custom `transport` configurations are unchanged; with `maxRedirects: 0`, a streamed
```

**File**: `lib/adapters/fetch.js` (modified, +31/-19)
```diff
@@ -69,6 +69,30 @@ const test = (fn, ...args) => {
   }
 };
 
+/**
+ * Read the boundary parameter of a multipart/form-data Content-Type.
+ *
+ * @param {*} contentType The Content-Type header value
+ *
+ * @returns {string|undefined} The boundary, or undefined when the value is not
+ * multipart/form-data or has no non-empty boundary parameter
+ */
+const getMultipartBoundary = (contentType) => {
+  if (
+    !utils.isString(contentType) ||
+    !/^multipart\/form-data(?:\s*;|$)/i.test(contentType.trim())
+  ) {
+    return undefined;
+  }
+
+  const parameters = AxiosHeaders.parseParameters(contentType);
+
+  // An empty boundary names no boundary, the same as leaving the parameter out.
+  return utils.hasOwnProp(parameters, 'boundary') && parameters.boundary !== ''
+    ? parameters.boundary
+    : undefined;
+};
+
 // Marks a probe body's cancellation result as handled. Reads `then` once and
 // does not go through the global Promise or `Promise.prototype.catch`, so a
 // rejected cancellation from a custom body cannot surface as an unhandled
@@ -375,14 +399,7 @@ const factory = (env) => {
 
       const formContentType =
         utils.isSpecCompliantForm(data) && AxiosHeaders.from(own('headers')).getContentType();
-      let formBoundary;
-      if (
-        utils.isString(formContentType) &&
-        /^multipart\/form-data(?:\s*;|$)/i.test(formContentType.trim())
-      ) {
-        const parameters = AxiosHeaders.parseParameters(formContentType);
-        if (utils.hasOwnProp(parameters, 'boundary')) formBoundary = parameters.boundary;
-      }
+      const formBoundary = getMultipartBoundary(formContentType);
 
       if (
         utils.isSpecCompliantForm(data) &&
@@ -510,17 +527,12 @@ const factory = (env) => {
       // see https://github.com/cloudflare/workerd/issues/902
       const isCredentialsSupported = isRequestSupported && 'credentials' in Request.prototype;
 
-      // If data is FormData and Content-Type is multipart/form-data without boundary,
-      // delete it so fetch can set it correctly with the boundary
-      if (utils.isFormData(data)) {
-        const contentType = headers.getContentType();
-        if (
-          contentType &&
-          /^multipart\/form-data/i.test(contentType) &&
-          !/boundary=/i.test(contentType)
-        ) {
-          headers.delete('content-type');
-        }
+      // fetch writes a FormData body with its own boundary, so drop a Content-Type that
+      // does not name a non-empty multipart/form-data boundary (such as dispatchRequest's
+      // urlencoded default) and let fetch set it. A spec-compliant FormData with an
+      // explicit boundary was already serialized above.
+      if (utils.isFormData(data) && getMultipartBoundary(headers.getContentType()) === undefined) {
+        headers.delete('content-type');
       }
 
       // Set User-Agent header if not already set (fetch defaults to 'node' in Node.js)
```

**File**: `tests/unit/adapters/fetch.test.js` (modified, +88/-3)
```diff
@@ -1513,6 +1513,93 @@ describe.runIf(typeof fetch === 'function')('supports fetch with nodejs', () =>
       }
     });
 
+    // Echoes the received Content-Type and the `foo` field parsed with that header,
+    // so a header whose boundary does not match the body fails the assertion.
+    const startFormDataEchoServer = () =>
+      startHTTPServer(async (req, res) => {
+        const chunks = [];
+        for await (const chunk of req) chunks.push(chunk);
+        const contentType = req.headers['content-type'] || '';
+        const foo = await new Response(Buffer.concat(chunks), {
+          headers: { 'Content-Type': contentType },
+        })
+          .formData()
+          .then(
+            (form) => form.get('foo'),
+            (err) => err.message
+          );
+        res.end(JSON.stringify({ contentType, foo }));
+      });
+
+    it('should send native FormData as multipart/form-data when no Content-Type is set', async () => {
+      const server = await startFormDataEchoServer();
+
+      try {
+        for (const method of ['post', 'put', 'patch']) {
+          const form = new FormData();
+          form.append('foo', 'bar');
+
+          const { data } = await fetchAxios[method](
+            `http://localhost:${server.address().port}/form`,
+            form
+          );
+
+          assert.match(data.contentType, /^multipart\/form-data; boundary=/i, method);
+          assert.strictEqual(data.foo, 'bar', method);
+        }
+      } finally {
+        await stopHTTPServer(server);
+      }
+    });
+
+    it('should replace a Content-Type without a multipart boundary for native FormData', async () => {
+      const server = await startFormDataEchoServer();
+
+      try {
+        for (const contentType of [
+          'application/x-www-form-urlencoded',
+          'text/plain',
+          'multipart/form-data; name="boundary=quoted"',
+          'multipart/form-data; boundary=',
+          'multipart/form-data; boundary=""',
+          'text/plain; boundary=notmultipart',
+          'multipart/form-data-x; boundary=notmultipart',
+        ]) {
+          const form = new FormData();
+          form.append('foo', 'bar');
+
+          const { data } = await fetchAxios.post(
+            `http://localhost:${server.address().port}/form`,
+            form,
+            { headers: { 'Content-Type': contentType } }
+          );
+
+          assert.match(data.contentType, /^multipart\/form-data; boundary=/i, contentType);
+          assert.strictEqual(data.foo, 'bar', contentType);
+        }
+      } finally {
+        await stopHTTPServer(server);
+      }
+    });
+
+    it('should reject a non-empty invalid multipart boundary for native FormData', async () => {
+      const server = await startFormDataEchoServer();
+
+      try {
+        const form = new FormData();
+        form.append('foo', 'bar');
+
+        await assert.rejects(
+          fetchAxios.post(`http://localhost:${server.address().port}/form`, form, {
+            headers: { 'Content-Type': `multipart/form-data; boundary=${'a'.repeat(71)}` },
+          }),
+          { code: 'ERR_BAD_OPTION_VALUE', message: 'Invalid multipart boundary' }
+        );
+      } finally {
+        await stopHTTPServer(server);
+      }
+    });
+
     describe('Blob and File bodies', () => {
       const sendBlob = async (blob, config, method = 'put') => {
         const server = await startHTTPServer(async (req, res) => {
@@ -2167,9 +2254,7 @@ describe.runIf(typeof fetch === 'function')('supports fetch with nodejs', () =>
       });
 
       const results = await Promise.all(
-        ['/oversized', '/exact', '/empty'].map((path) =>
-          client.get(path).catch((error) => error)
-        )
+        ['/oversized', '/exact', '/empty'].map((path) => client.get(path).catch((error) => error))
       );
 
       assert.ok(results[0] instanceof AxiosError);
```

#### Recent Merged Pull Requests:
- **PR #11563** (2026-12-15): chore(deps-dev): bump the development_dependencies group across 1 directory with 18 updates (@dependabot[bot])
- **PR #11562** (2026-12-15): chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group (@dependabot[bot])
- **PR #11561** (2026-12-15): chore(deps): bump form-data from 4.0.6 to 4.0.7 in the production_dependencies group (@dependabot[bot])
- **PR #11560** (2026-12-15): docs: demonstrate interceptor execution order and explain the FIFO option (@yagya23)
- **PR #11556** (closed): docs: fix broken SvelteKit anchor in README table of contents (@PRIMITIFA)
- **PR #11553** (2026-12-15): docs: remove broken README CI badge (@shashwatraajsingh)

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

## X. http): report timeout while the response body is downloading

**RULE**:
When implementing operations in `PRE_RELEASE_CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in axios/axios. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `61978855`: http): report timeout while the response body is downloading. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `PRE_RELEASE_CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
- **Node HTTP adapter - timeout while the response body downloads:** With the built-in follow-redirects transport (the default when redirects are enabled), a `timeout` that fires after the response headers arrive but while the body is still downloading now reports the configured timeout. follow-redirects removes the request-level timeout callback once the response arrives but keeps a socket timeout that destroys the socket, so axios previously surfaced the stall as a generic stream failure: buffered responses rejected with `ERR_BAD_RESPONSE` "stream has been aborted" and the partial response attached, or, when the body was decompressed (gzip is requested by default) or passed through `onDownloadProgress` or `maxRate`, with `ECONNRESET` "aborted"; streamed responses emitted a plain `Error` with code `ECONNRESET`. The adapter now attaches a timeout listener to the response socket: buffered responses reject with `ECONNABORTED` (or `ETIMEDOUT` with `transitional.clarifyTimeoutError`) and `timeoutErrorMessage`, and streamed responses emit the same `AxiosError` on the response stream. A timeout that fires after the whole body has arrived is ignored, so a stream read later or a response t
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `61978855` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
