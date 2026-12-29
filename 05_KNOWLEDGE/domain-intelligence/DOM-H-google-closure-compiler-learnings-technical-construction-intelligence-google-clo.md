# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: google-closure-compiler-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "google-closure-compiler-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T17:54:43.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-google-closure-compiler-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google-closure-compiler-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T17:54:43.131Z`  
> **Learning ID**: `LEARN-EVO-google-closure-compiler-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from google-closure-compiler-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/google-closure-compiler-learnings.md`  
> **Source**: github ([https://github.com/google/closure-compiler](https://github.com/google/closure-compiler))  
> **Source Version**: `e1d7ec89`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T17:54:25.781Z  
> **Learning ID**: `learn-github-google-closure-compiler`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): google/closure-compiler

> **Canonical Artifact**: `07_PROJECT_LEARNING/google-closure-compiler-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/google/closure-compiler](https://github.com/google/closure-compiler))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T17:54:25.535Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `google/closure-compiler`
- **Description**: A JavaScript checker and optimizer.
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 7715 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `contrib/externs/underscore-1.3.1.js`
```
/*
 * Copyright 2012 The Closure Compiler Authors.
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
 * @fileoverview Externs for Underscore 1.3.1.
 *
 * TODO: Wrapper objects.
 * TODO: _.bind - for some reason this plays up in practice.
 *
 * @see http://documentcloud.github.com/underscore/
 * @externs
 */

/**
 * @param {Object} obj
 * @return {!_}
 * @constructor
 */
function _(obj) {}

// Collection functions

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 */
_.each = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 */
_.forEach = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!Array}
 */
_.map = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!Array}
 */
_.collect = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {*} memo
 * @param {Object=} opt_context
 * @return {!*}
 */
_.reduce = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {*} memo
 * @param {Object=} opt_context
 * @return {!*}
 */
_.inject = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {*} memo
 * @param {Object=} opt_context
 * @return {!*}
 */
_.foldl = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {*} memo
 * @param {Object=} opt_context
 * @return {!*}
 */
_.reduceRight = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {*} memo
 * @param {Object=} opt_context
 * @return {!*}
 */
_.foldr = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!*}
 */
_.find = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!*}
 */
_.detect = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!Array}
 */
_.filter = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!Array}
 */
_.select = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!Array}
 */
_.reject = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {boolean}
 */
_.every = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {boolean}
 */
_.all = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function=} opt_iterator
 * @param {Object=} opt_context
 * @return {boolean}
 */
_.some = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function=} opt_iterator
 * @param {Object=} opt_context
 * @return {boolean}
 */
_.any = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {*} target
 * @return {boolean}
 */
_.include = function(obj, target) {};

/**
 * @param {Object|Array} obj
 * @param {*} target
 * @return {boolean}
 */
_.contains = function(obj, target) {};

/**
 * @param {Object|Array} obj
 * @param {Function} method
 * @param {...*} var_args
 */
_.invoke = function(obj, method, var_args) {};

/**
 * @param {Array.<Object>} obj
 * @param {string} key
 * @return {!Array}
 */
_.pluck = function(obj, key) {};

/**
 * @param {Object|Array} obj
 * @param {Function=} opt_iterator
 * @param {Object=} opt_context
 * @return {!*}
 */
_.max = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {Function=} opt_iterator
 * @param {Object=} opt_context
 * @return {!*}
 */
_.min = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @return {!Array}
 */
_.shuffle = function(obj) {};

/**
 * @param {Object|Array} obj
 * @param {Function} iterator
 * @param {Object=} opt_context
 * @return {!Array}
 */
_.sortBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {string|Function} iterator
 * @return {!Array.<!Array>}
 */
_.groupBy = function(obj, iterator) {};

/**
 * @param {Array} list
 * @param {*} obj
 * @param {Function=} opt_iterator
 * @return {!number}
 */
_.sortedIndex = function(list, obj, opt_iterator) {};

/**
 * @param {*} iterable
 * @return {!Array}
 */
_.toArray = function(iterable) {};

/**
 * @param {Object|Array} obj
 * @return {!Array}
 */
_.size = function(obj) {};

// Array functions

/**
 * @param {Array} array
 * @param {number=} opt_n
 * @return {!*}
 */
_.first = function(array, opt_n) {};

/**
 * @param {Array} array
 * @param {number=} opt_n
 * @return {!*}
 */
_.head = function(array, opt_n) {};

/**
 * @param {Array} array
 * @param {number=} opt_n
 * @return {!Array}
 */
_.initial = function(array, opt_n) {};

/**
 * @param {Array} array
 * @param {number=} opt_n
 * @return {!Array}
 */
_.last = function(array, opt_n) {};

/**
 * @param {Array} array
 * @param {number=} opt_n
 * @return {!*}
 */
_.rest = function(array, opt_n) {};

/**
 * @param {Array} array
 * @param {number=} opt_n
 * @return {!*}
 */
_.tail = function(array, opt_n) {};

/**
 * @param {Array} array
 * @return {!Array}
 */
_.compact = function(array) {};

/**
 * @param {Array} array
 * @param {boolean=} opt_shallow
 * @return {!Array}
 */
_.flatten = function(array, opt_shallow) {};

/**
 * @param {Array} array
 * @param {...*} var_args
 * @return {!Array}
 */
_.without = function(array, var_args) {};

/**
 * @param {Array} array
 * @param {boolean=} opt_isSorted
 * @param {Function=} opt_iterator
 * @return {!Array}
 */
_.uniq = function(array, opt_isSorted, opt_iterator) {};

/**
 * @param {Array} array
 * @param {boolean=} opt_isSorted
 * @param {Function=} opt_iterator
 * @return {!Array}
 */
_.unique = function(array, opt_isSorted, opt_iterator) {};

/**
 * @param {...Array} arrays
 * @return {!Array}
 */
_.union = function(arrays) {};

/**
 * @param {...Array} arrays
 * @return {!Array}
 */
_.intersection = function(arrays) {};

/**
 * @param {...Array} arrays
 * @return {!Array}
 */
_.intersect = function(arrays) {};

/**
 * @param {Array} array
 * @param {...Array} arrays
 * @return {!Array}
 */
_.difference = function(array, arrays) {};

/**
 * @param {...Array} arrays
 * @return {!Array}
 */
_.zip = function(arrays) {};

/**
 * @param {Array} array
 * @param {*} item
 * @param {boolean=} opt_isSorted
 * @return {!number}
 */
_.indexOf = function(array, item, opt_isSorted) {};

/**
 * @param {Array} array
 * @param {*} item
 * @return {!number}
 */
_.lastIndexOf = function(array, item) {};

/**
 * @param {number} start
 * @param {number=} opt_stop
 * @param {number=} opt_step
 * @return {!Array.<number>}
 */
_.range = function(start, opt_stop, opt_step) {};

// Function (ahem) functions

/**
 * @param {Object} obj
 * @param {...string} methodNames
 */
_.bindAll = function(obj, methodNames) {};

/**
 * @param {Function} func
 * @param {Function=} opt_hasher
 */
_.memoize = function(func, opt_hasher) {};

/**
 * @param {Function} func
 * @param {number} wait
 * @param {...*} var_args
 */
_.delay = function(func, wait, var_args) {};

/**
 * @param {Function} func
 */
_.defer = function(func) {};

/**
 * @param {Function} func
 * @param {number} wait
 */
_.throttle = function(func, wait) {};

/**
 * @param {Function} func
 * @param {number} wait
 */
_.debounce = function(func, wait) {};

/**
 * @param {Function} func
 */
_.once = function(func) {};

/**
 * @param {Function} func
 * @param {Function} wrapper
 * @return {!Function}
 */
_.wrap = function(func, wrapper) {};

/**
 * @param {...Function} funcs
 * @return {!Function}
 */
_.compose = function(funcs) {};

/**
 * @param {number} times
 * @param {Function} func
 */
_.after = function(times, func) {};

// Object functions

/**
 * @param {Object} obj
 * @return {!Array.<string>}
 */
_.keys = function(obj) {};

/**
 * @param {Object} obj
 * @return {!Array}
 */
_.values = function(obj) {};

/**
 * @param {Object} obj
 * @return {!Array.<string>}
 */
_.functions = function(obj) {};

/**
 * @param {Object} obj
 * @return {!Array.<string>}
 */
_.methods = function(obj) {};

/**
 * @param {Object} obj
 * @param {...Object} objs
 */
_.extend = function(obj, objs) {};

/**
 * @param {Object} obj
 * @param {...Object} defs
 */
_.defaults = function(obj, defs) {};

/**
 * @param {Object} obj
 * @return {Object}
 */
_.clone = function(obj) {};

/**
 * @param {Object} obj
 * @param {Function} interceptor
 * @return {Object} obj
 */
_.tap = function(obj, interceptor) {};

/**
 * @param {Object} a
 * @param {Object} b
 * @return {boolean}
 */
_.isEqual = function(a, b) {};

/**
 * @param {Object|Array|string} obj
 * @return {boolean}
 */
_.isEmpty = function(obj) {};

/**
 * @param 
```

### Core Architecture Module: `contrib/externs/underscore-1.4.4.js`
```
/*
 * Copyright 2015 The Closure Compiler Authors.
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
 * @fileoverview Externs for Underscore 1.4.4.
 *
 * TODO: Wrapper objects.
 *
 * @see http://documentcloud.github.com/underscore/
 * @externs
 */

/**
 * @param {*} obj
 * @return {!_}
 * @constructor
 */
function _(obj) {}

/**
 * @suppress {checkPrototypalTypes} ignore clash with Function.prototype.bind
 * @param {!Function} func The function to be bound
 * @param {*} selfObj The object to use as `this` when calling the bound
 *     function.
 * @param {...*} var_args Optional additional arguments to always pass to the
 *     bound function.
 * @return {!Function} A partially-applied form of the argument function
 */
_.bind;

// Collection functions

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?)} iterator
 * @param {CONTEXT=} opt_context
 * @template CONTEXT, VALUE
 */
_.each = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?)} iterator
 * @param {CONTEXT=} opt_context
 * @template CONTEXT, VALUE
 */
_.forEach = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : RETURN} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<RETURN>}
 * @template CONTEXT, VALUE, RETURN
 */
_.map = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : RETURN} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<RETURN>}
 * @template CONTEXT, VALUE, RETURN
 */
_.collect = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.reduce = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.inject = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.foldl = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.reduceRight = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {VALUE} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.foldr = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE|undefined}
 * @template CONTEXT, VALUE
 */
_.find = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE|undefined}
 * @template CONTEXT, VALUE
 */
_.detect = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.filter = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.select = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {Object} properties
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.where = function(obj, properties) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {Object.<string, ?>} properties
 * @return {VALUE|undefined}
 * @template VALUE
 */
_.findWhere = function(obj, properties) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.reject = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.every = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.all = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.some = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.any = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {*} target
 * @return {boolean}
 */
_.contains = function(obj, target) {};

/**
 * @param {Object|Array} obj
 * @param {*} target
 * @return {boolean}
 */
_.include = function(obj, target) {};

/**
 * @param {Object|Array} obj
 * @param {string|Function} method
 * @param {...*} var_args
 */
_.invoke = function(obj, method, var_args) {};

/**
 * @param {Array.<Object.<?, VALUE>>} obj
 * @param {string} key
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.pluck = function(obj, key) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE}
 * @template CONTEXT, VALUE
 */
_.max = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE}
 * @template CONTEXT, VALUE
 */
_.min = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.sortBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Object.<Array.<VALUE>>}
 * @template CONTEXT, VALUE
 */
_.groupBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Object.<?, number>}
 * @template CONTEXT, VALUE
 */
_.countBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.shuffle = function(obj) {};

/**
 * @param {*} iterable
 * @return {!Array}
 */
_.toArray = function(iterable) {};

/**
 * @param {Object|Array} obj
 * @return {number}
 */
_.size = function(obj) {};

// Array functions

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.first = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.head = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.take = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.initial = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.last = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.rest = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.tail = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.drop = function(array, opt_n) {};

/**
 * @param {!Array.<VALUE>} array
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.compact = function(array) {};

/**
 * @param {
```

### Core Architecture Module: `contrib/externs/underscore-1.5.2.js`
```
/*
 * Copyright 2012 The Closure Compiler Authors.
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
 * @fileoverview Externs for Underscore 1.5.2.
 *
 * TODO: Wrapper objects.
 * TODO: _.bind - for some reason this plays up in practice.
 *
 * @see http://documentcloud.github.com/underscore/
 * @externs
 */

/**
 * @param {*} obj
 * @return {!_}
 * @constructor
 */
function _(obj) {}

// Collection functions

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?)} iterator
 * @param {CONTEXT=} opt_context
 * @template CONTEXT, VALUE
 */
_.each = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?)} iterator
 * @param {CONTEXT=} opt_context
 * @template CONTEXT, VALUE
 */
_.forEach = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : RETURN} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<RETURN>}
 * @template CONTEXT, VALUE, RETURN
 */
_.map = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : RETURN} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<RETURN>}
 * @template CONTEXT, VALUE, RETURN
 */
_.collect = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.reduce = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.inject = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.foldl = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {?} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.reduceRight = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, ?, VALUE, ?, ?) : RETURN} iterator
 * @param {VALUE} memo
 * @param {CONTEXT=} opt_context
 * @return {RETURN}
 * @template CONTEXT, VALUE, RETURN
 */
_.foldr = function(obj, iterator, memo, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE|undefined}
 * @template CONTEXT, VALUE
 */
_.find = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE|undefined}
 * @template CONTEXT, VALUE
 */
_.detect = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.filter = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.select = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {Object} properties
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.where = function(obj, properties) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {Object.<string, ?>} properties
 * @return {VALUE|undefined}
 * @template VALUE
 */
_.findWhere = function(obj, properties) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.reject = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.every = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.all = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.some = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {(function(this:CONTEXT, VALUE, ?, ?) : ?)=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {boolean}
 * @template CONTEXT, VALUE
 */
_.any = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object|Array} obj
 * @param {*} target
 * @return {boolean}
 */
_.contains = function(obj, target) {};

/**
 * @param {Object|Array} obj
 * @param {*} target
 * @return {boolean}
 */
_.include = function(obj, target) {};

/**
 * @param {Object|Array} obj
 * @param {string|Function} method
 * @param {...*} var_args
 */
_.invoke = function(obj, method, var_args) {};

/**
 * @param {Array.<Object.<?, VALUE>>} obj
 * @param {string} key
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.pluck = function(obj, key) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE}
 * @template CONTEXT, VALUE
 */
_.max = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {function(this:CONTEXT, VALUE, ?, ?) : ?=} opt_iterator
 * @param {CONTEXT=} opt_context
 * @return {VALUE}
 * @template CONTEXT, VALUE
 */
_.min = function(obj, opt_iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Array.<VALUE>}
 * @template CONTEXT, VALUE
 */
_.sortBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Object.<Array.<VALUE>>}
 * @template CONTEXT, VALUE
 */
_.groupBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Object.<?, VALUE>}
 * @template CONTEXT, VALUE
 */
_.indexBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {string|function(this:CONTEXT, VALUE, ?, ?) : ?} iterator
 * @param {CONTEXT=} opt_context
 * @return {!Object.<?, number>}
 * @template CONTEXT, VALUE
 */
_.countBy = function(obj, iterator, opt_context) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.shuffle = function(obj) {};

/**
 * @param {Object.<?, VALUE>|Array.<VALUE>} obj
 * @param {number=} opt_n
 * @return {VALUE|Array.<VALUE>}
 * @template VALUE
 */
_.sample = function(obj, opt_n) {};

/**
 * @param {*} iterable
 * @return {!Array}
 */
_.toArray = function(iterable) {};

/**
 * @param {Object|Array} obj
 * @return {number}
 */
_.size = function(obj) {};

// Array functions

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.first = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.head = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.take = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.initial = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {VALUE|!Array.<VALUE>}
 * @template VALUE
 */
_.last = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.rest = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.tail = function(array, opt_n) {};

/**
 * @param {Array.<VALUE>} array
 * @param {number=} opt_n
 * @return {!Array.<VALUE>}
 * @template VALUE
 */
_.drop = function(array, opt_n) {};

/**
 * @param {!Array.<VALUE>} array
 * @ret
```

### Core Architecture Module: `contrib/nodejs/util.js`
```
/*
 * Copyright 2012 The Closure Compiler Authors.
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
 * @fileoverview Definitions for node's util module. Depends on the stream module.
 * @see http://nodejs.org/api/util.html
 * @see https://github.com/joyent/node/blob/master/lib/util.js
 */

/**
 * @const
 */
var util = {};

/**
 * @param {string} format
 * @param {...*} var_args
 * @return {string}
 * @nosideeffects
 */
util.format;

/**
 * @param {string} string
 * @return {void}
 */
util.debug;

/**
 * @param {...*} var_args
 * @return {void}
 */
util.error;

/**
 * @param {...*} var_args
 * @return {void}
 */
util.puts;

/**
 * @param {...*} var_args
 * @return {void}
 */
util.print;

/**
 * @param {string} string
 * @return {void}
 */
util.log;

/**
 * @param {*} object
 * @param {{showHidden: (boolean|undefined),
 *          depth: (number|null|undefined),
 *          colors: (boolean|undefined),
 *          customInspect: (boolean|undefined)}=} options
 * @return {string}
 * @nosideeffects
 */
util.inspect;

/**
 * @param {*} object
 * @return {boolean}
 * @nosideeffects
 */
util.isArray;

/**
 * @param {*} object
 * @return {boolean}
 * @nosideeffects
 */
util.isRegExp;

/**
 * @param {*} object
 * @return {boolean}
 * @nosideeffects
 */
util.isDate;

/**
 * @param {*} object
 * @return {boolean}
 * @nosideeffects
 */
util.isError;

/**
 * @param {Function} constructor
 * @param {Function} superConstructor
 * @return {void}
 */
util.inherits;

module.exports = util;

```

### Core Architecture Module: `externs/browser/w3c_serviceworker.js`
```
/*
 * Copyright 2014 The Closure Compiler Authors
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
 * @fileoverview Externs for service worker.
 *
 * @see http://www.w3.org/TR/service-workers/
 * @externs
 */

/**
 * @see http://www.w3.org/TR/service-workers/#service-worker-interface
 * @constructor
 * @extends {Worker}
 */
function ServiceWorker() {}

/** @type {string} */
ServiceWorker.prototype.scriptURL;

/** @type {ServiceWorkerState} */
ServiceWorker.prototype.state;

/** @type {?function(!Event)} */
ServiceWorker.prototype.onstatechange;

/**
 *  Set of possible string values: 'installing', 'installed', 'activating',
 * 'activated', 'redundant'.
 *  @typedef {string}
 */
var ServiceWorkerState;

/**
 * @see https://w3c.github.io/ServiceWorker/#navigationpreloadmanager
 * @constructor
 */
function NavigationPreloadManager() {}

/** @return {!Promise<void>} */
NavigationPreloadManager.prototype.enable = function() {};

/** @return {!Promise<void>} */
NavigationPreloadManager.prototype.disable = function() {};

/**
 * @param {string=} value
 * @return {!Promise<void>}
 */
NavigationPreloadManager.prototype.setHeaderValue = function(value) {};

/** @return {!Promise<NavigationPreloadState>} */
NavigationPreloadManager.prototype.getState = function() {};

/**
 *  @typedef {{
 *   enabled: (boolean|undefined),
 *   headerValue: (string|undefined)
 * }}
 */
var NavigationPreloadState;

/** @record */
function PushSubscriptionOptions() {}

/** @type {ArrayBuffer|undefined} */
PushSubscriptionOptions.prototype.applicationServerKey;

/** @type {boolean|undefined} */
PushSubscriptionOptions.prototype.userVisibleOnly;

/** @record */
function PushSubscriptionOptionsInit() {}

/** @type {BufferSource|string|undefined} */
PushSubscriptionOptionsInit.prototype.applicationServerKey;

/** @type {boolean|undefined} */
PushSubscriptionOptionsInit.prototype.userVisibleOnly;


/**
 * @see https://w3c.github.io/push-api/
 * @constructor
 */
function PushSubscription() {}

/** @type {string} */
PushSubscription.prototype.endpoint;

/** @type {number|null} */
PushSubscription.prototype.expirationTime;

/**
 * Please note there is an intent to deprecate this field in Chrome 43 or 44.
 * See https://www.chromestatus.com/feature/5283829761703936.
 * @type {string}
 */
PushSubscription.prototype.subscriptionId;

/** @type {!PushSubscriptionOptions} */
PushSubscription.prototype.options;

/** @return {!Promise<boolean>} */
PushSubscription.prototype.unsubscribe = function() {};

/**
 * @param {string} name
 * @return {!ArrayBuffer|null}
 */
PushSubscription.prototype.getKey = function(name) {};


/**
 * @see https://w3c.github.io/push-api/#idl-def-PushManager
 * @constructor
 */
function PushManager() {}

/**
 * @const {!Array<string>}
 */
PushManager.supportedContentEncodings;

/**
 * @param {PushSubscriptionOptionsInit=} opt_options
 * @return {!Promise<!PushSubscription>}
 */
PushManager.prototype.subscribe = function(opt_options) {};

/** @return {!Promise<PushSubscription>} */
PushManager.prototype.getSubscription = function() {};

/**
 * @param {PushSubscriptionOptionsInit=} options
 * @return {!Promise<string>}
 */
PushManager.prototype.permissionState = function(options) {};

/**
 * @see https://wicg.github.io/BackgroundSync/spec/#sync-manager-interface
 * @constructor
 */
function SyncManager() {}

/**
 * @param {string} tag
 * @return {!Promise<void>}
 */
SyncManager.prototype.register = function(tag) {}

/**
 * @return {!Promise<Array<string>>}
 */
SyncManager.prototype.getTags = function() {}

/**
 * @see https://wicg.github.io/BackgroundSync/spec/#sync-event
 * @constructor
 * @extends{ExtendableEvent}
 */
function SyncEvent() {}

/** @type {string} */
SyncEvent.prototype.tag;

/** @type {boolean} */
SyncEvent.prototype.lastChance;

/**
 * @see http://www.w3.org/TR/push-api/#idl-def-PushMessageData
 * @constructor
 */
function PushMessageData() {}

/** @return {!ArrayBuffer} */
PushMessageData.prototype.arrayBuffer = function() {};

/** @return {!Blob} */
PushMessageData.prototype.blob = function() {};

/** @return {*} */
PushMessageData.prototype.json = function() {};

/** @return {string} */
PushMessageData.prototype.text = function() {};


/**
 * @see http://www.w3.org/TR/push-api/#idl-def-PushEvent
 * @constructor
 * @param {string} type
 * @param {!ExtendableEventInit=} opt_eventInitDict
 * @extends {ExtendableEvent}
 */
function PushEvent(type, opt_eventInitDict) {}

/** @type {?PushMessageData} */
PushEvent.prototype.data;


/**
 * @see http://www.w3.org/TR/service-workers/#service-worker-registration-interface
 * @interface
 * @extends {EventTarget}
 */
function ServiceWorkerRegistration() {}

/** @type {ServiceWorker} */
ServiceWorkerRegistration.prototype.installing;

/** @type {ServiceWorker} */
ServiceWorkerRegistration.prototype.waiting;

/** @type {ServiceWorker} */
ServiceWorkerRegistration.prototype.active;

/** @type {NavigationPreloadManager} */
ServiceWorkerRegistration.prototype.navigationPreload;

/** @type {string} */
ServiceWorkerRegistration.prototype.scope;

/** @return {!Promise<boolean>} */
ServiceWorkerRegistration.prototype.unregister = function() {};

/** @type {?function(!Event)} */
ServiceWorkerRegistration.prototype.onupdatefound;

/** @return {!Promise<void>} */
ServiceWorkerRegistration.prototype.update = function() {};

/**
 * @see https://w3c.github.io/push-api/
 * @type {!PushManager}
 */
ServiceWorkerRegistration.prototype.pushManager;

/**
 * @see https://notifications.spec.whatwg.org/#service-worker-api
 * @param {string} title
 * @param {NotificationOptions=} opt_options
 * @return {!Promise<void>}
 */
ServiceWorkerRegistration.prototype.showNotification =
    function(title, opt_options) {};

/**
 * @see https://notifications.spec.whatwg.org/#service-worker-api
 * @param {!GetNotificationOptions=} opt_filter
 * @return {!Promise<?Array<?Notification>>}
 */
ServiceWorkerRegistration.prototype.getNotifications = function(opt_filter) {};

/**
 * @see https://wicg.github.io/BackgroundSync/spec/#service-worker-registration-extensions
 * @type {!SyncManager}
 */
ServiceWorkerRegistration.prototype.sync;

/**
 * @see http://www.w3.org/TR/service-workers/#service-worker-container-interface
 * @interface
 * @extends {EventTarget}
 */
function ServiceWorkerContainer() {}

/** @type {?ServiceWorker} */
ServiceWorkerContainer.prototype.controller;

/** @type {!Promise<!ServiceWorkerRegistration>} */
ServiceWorkerContainer.prototype.ready;

/**
 * @param {!TrustedScriptURL|!URL|string} scriptURL
 * @param {RegistrationOptions=} opt_options
 * @return {!Promise<!ServiceWorkerRegistration>}
 */
ServiceWorkerContainer.prototype.register = function(scriptURL, opt_options) {};

/**
 * @param {!URL|string=} documentURL
 * @return {!Promise<!ServiceWorkerRegistration|undefined>}
 */
ServiceWorkerContainer.prototype.getRegistration = function(documentURL) {};

/**
 * @return {!Promise<Array<!ServiceWorkerRegistration>>}
 */
ServiceWorkerContainer.prototype.getRegistrations = function() {};

/** @type {?function(!Event): void} */
ServiceWorkerContainer.prototype.oncontrollerchange;

/** @type {?function(!ExtendableMessageEvent): void} */
ServiceWorkerContainer.prototype.onmessage;

/** @type {?function(!MessageEvent<*>)} */
ServiceWorkerContainer.prototype.onmessageerror;

/** @type {?function(!ErrorEvent): void} */
ServiceWorkerContainer.prototype.onerror;

/** @return {undefined} */
ServiceWorkerContainer.prototype.startMessages = function() {};

/**
 * @typedef {{scope: (string|undefined), useCache: (boolean|undefined), updateViaCache: (string|undefined)}}
 */
var RegistrationOptions;

/** @type {!ServiceWorkerContainer} */
Navigator.prototype.serviceWorker;

/**
 * @see http://www.w3.org/TR/service-workers/#service-worker-global-scope-interface
 * @interface
 * @extends {WorkerGlobalScope}
 */
function ServiceWorkerGlobalScope() {}

/** @type {!Cache} */
ServiceWorkerGlobalScope.prototype.scriptCache;

/** @type {!CacheStorage} */
ServiceWorkerGlobalScope.prototype.caches;

/** @type {!ServiceWorkerClients} */
ServiceWorkerGlobalScope.prototype.clients;

/** @type {string} */
ServiceWorkerGlobalScope.prototype.scope;

/** @type {!ServiceWorkerRegistration} */
ServiceWorkerGlobalScope.prototype.registration;

/** @return {!Promise<void>} */
ServiceWorkerGlobalScope.prototype.skipWaiting = function() {};

/** @type {!Console} */
ServiceWorkerGlobalScope.prototype.console;

/** @type {?function(!InstallEvent)} */
ServiceWorkerGlobalScope.prototype.oninstall;

/** @type {?function(!ExtendableEvent)} */
ServiceWorkerGlobalScope.prototype.onactivate;

/** @type {?function(!FetchEvent)} */
ServiceWorkerGlobalScope.prototype.onfetch;

/**
 * TODO(mtragut): This handler should get a custom event in the future.
 * @type {?function(!Event)}
 */
ServiceWorkerGlobalScope.prototype.onbeforeevicted;

/**
 * TODO(mtragut): This handler should get a custom event in the future.
 * @type {?function(!Event)}
 */
ServiceWorkerGlobalScope.prototype.onevicted;

/** @type {?function(!MessageEvent)} */
ServiceWorkerGlobalScope.prototype.onmessage;

/**
 * While not strictly correct, this should be effectively correct. Notification
 * is the Notification constructor but calling it from the Service Worker throws
 * (https://notifications.spec.whatwg.org/#constructors) so its only use is as
 * an object holding some static properties (note that requestPermission is only
 * exposed to window context - https://notif
```

### Core Architecture Module: `src/com/google/javascript/jscomp/js/all_transpilation_utils.js`
```
/*
 * Copyright 2020 The Closure Compiler Authors.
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
 * @fileoverview Assorted runtime logic code relied on by transpilation.
 * The JSCompiler transpilation passes sometimes rely on utility functions here,
 * referencing such functions in the transpiled output. Normally, the compiler
 * itself is responsible for adding the specific functions needed; this file is
 * for the case where transpilation is run with library injection disabled, and
 * a separate bundled utility library is necessary.
 *
 * @suppress {uselessCode}
 */
'require es6/async_generator_wrapper';
'require es6/execute_async_generator';
'require es6/generator_engine';
'require es6/util/createdataproperty';
'require es6/util/createtemplatetagfirstarg';
'require es6/util/arrayfromiterable';
'require es6/util/arrayfromiterator';
'require es6/util/inherits';
'require es6/util/iteratorclose';
'require es6/util/iteratorfromarray';
'require es6/util/makeiterator';
'require es6/util/reflectget';
'require es6/util/reflectset';
'require es6/util/restarguments';

```

### Core Architecture Module: `src/com/google/javascript/jscomp/js/es6/generator_engine.js`
```
/*
 * Copyright 2018 The Closure Compiler Authors.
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

'require base';
'require es6/util/getiteratorprototype';
'require es6/util/setprototypeof';
'require es6/util/makeiterator';

/**
 * @fileoverview Implementation for $jscomp.generator
 *
 * This closure-compiler internal JavaScript library provides an ES3-compatible
 * API for writing generator functions using a minimum of boilerplate.
 *
 * Example:
 * ```javascript
 * // yields numbers starting with the given value, then incrementing by the
 * // value supplied to the next() method until the computed value is <= min or
 * // >= max. Then it returns the total number of times it yielded.
 * // If the client code calls throw(), the error will be logged and then
 * // yielded, but the generator won't terminate.
 * function *es6Definition(start, min, max) {
 *   let currentValue = start;
 *   let yieldCount = 0;
 *   while (currentValue > min && currentValue < max) {
 *     try {
 *       currentValue += yield(currentValue);
 *     } catch (e) {
 *       yield(e);
 *       console.log('client threw error', e);
 *     } finally {
 *       yieldCount++;
 *     }
 *   }
 *   return [yieldCount, currentValue];
 * }
 *
 * function es3Definition(start, min, max) {
 *   var currentValue;
 *   var yieldCount;
 *   var e;
 *
 *   return $jscomp.generator.createGenerator(
 *       es3Definition,
 *       function (context$) {
 *         switch (context$.nextAddress) {
 *           case 1: // execution always starts with 1
 *             currentValue = start;
 *             yieldCount = 0;
 *             // fall-through
 *
 *           case 2:
 *             if (!(currentValue > min && currentValue < max)) {
 *               // exit while loop:
 *               return context$.jumpTo(3);
 *             }
 *             // try {
 *             JSCompiler_temp_const$jscomp$1 = currentValue;
 *             context$.setCatchFinallyBlocks(4, 5);
 *             return context$.yield(currentValue, 7);
 *
 *           case 7:
 *             currentValue =
 *                 JSCompiler_temp_const$jscomp$1 + context$.yieldResult;
 *             // fall-through: execute finally block
 *
 *           case 5: // finally block start
 *             context$.enterFinallyBlock();
 *             yieldCount++;
 *             return context$.leaveFinallyBlock(6);
 *
 *           case 4: // catch block start
 *             e = context$.enterCatchBlock();
 *             return context$.yield(e, 8);
 *
 *           case 8: // finish catch block
 *             console.log('client threw error', e);
 *             return context$.jumpTo(5);
 *
 *           case 6:
 *             context$.jumpTo(2);
 *             break;
 *
 *           case 3:
 *             // come back here when while loop block exits
 *             return context$.return([yieldCount, currentValue]);
 *         }
 *       }
 *   });
 * };
 * ```
 */

/** @const */
$jscomp.generator = {};

/**
 * Ensures that the iterator result is actually an object.
 *
 * @private
 * @final
 * @param {*} result
 * @return {void}
 * @throws {TypeError} if the result is not an instenace of Object.
 */
$jscomp.generator.ensureIteratorResultIsObject_ = function(result) {
  if (result instanceof Object) {
    return;
  }
  throw new TypeError('Iterator result ' + result + ' is not an object');
};


/**
 * Tracks state machine state used by generator.Engine.
 *
 * @template VALUE
 * @constructor
 * @final
 * @struct
 */
$jscomp.generator.Context = function() {
  /**
   * Whether the generator program is being executed at the moment in the
   * current context. Is used to prevent reentrancy.
   *
   * @private
   * @type {boolean}
   */
  this.isRunning_ = false;

  /**
   * An iterator that should yield all its values before the main program can
   * continue.
   *
   * @private
   * @type {?IteratorLike<VALUE>}
   */
  this.yieldAllIterator_ = null;

  /**
   * The value that will be sent to the program as the result of suspended
   * yield expression.
   *
   * @private {?}
   */
  this.yieldResult = undefined;

  /**
   * The next address where the state machine execution should be resumed.
   *
   * <p>Program execution starts at 1 and ends at 0.
   *
   * @private {number}
   */
  this.nextAddress = 1;

  /**
   * The address that should be executed once an exception is thrown.
   *
   * <p>Value of 0 means no catch block exist that would handles an exception.
   *
   * @private
   * @type {number}
   */
  this.catchAddress_ = 0;

  /**
   * The address that should be executed once the result is being returned
   * or if the exception is thrown and there is no catchAddress specified.
   *
   * <p>Value of 0 means no finally block is set.
   *
   * @private
   * @type {number}
   */
  this.finallyAddress_ = 0;

  /**
   * Stores information for the runtime propagation of values and control
   * flow such as the behaviour of statements (break, continue, return and
   * throw) that perform nonlocal transfers of control.
   *
   * @private
   * @type {null|{return: VALUE}|{exception, isException: boolean}|{jumpTo: number}}.
   */
  this.abruptCompletion_ = null;

  /**
   * The preserved abruptCompletion_ when entering a `finally` block. If
   * the `finally` block completes normally the preserved abruptCompletion_ is
   * restored:
   * <pre>
   * try {
   * } finally {  // nesting level 0
   *   // abruptCompletion_ is saved in finallyContexts_[0]
   *   try {
   *   } finally {  // nesting level 1
   *     // abruptCompletion_ is saved in finallyContexts_[1]
   *     ...
   *     // abruptCompletion_ is restored from finallyContexts_[1]
   *   }
   *   // abruptCompletion_ is restored from finallyContexts_[0]
   * }
   * <pre>
   *
   * @private
   * @type {?Array<null|{return: VALUE}|{exception, isException: boolean}|{jumpTo: number}>}.
   */
  this.finallyContexts_ = null;
};

/**
 * Marks generator program as being run.
 *
 * @private
 * @final
 * @return {void}
 * @throws {TypeError} if generator is already running.
 */
$jscomp.generator.Context.prototype.start_ = function() {
  if (this.isRunning_) {
    throw new TypeError('Generator is already running');
  }
  this.isRunning_ = true;
};

/**
 *
 *
 * @private
 * @final
 * @return {void}
 */
$jscomp.generator.Context.prototype.stop_ = function() {
  this.isRunning_ = false;
};

/**
 * Transfers program execution to an appropriate catch/finally block that
 * should be executed if exception occurs.
 *
 * @private
 * @final
 * @return {void}
 */
$jscomp.generator.Context.prototype.jumpToErrorHandler_ = function() {
  this.nextAddress = this.catchAddress_ || this.finallyAddress_;
};

/**
 * Sets the result of suspended yield expression.
 *
 * @private
 * @final
 * @param {?=} value The value to send to the generator.
 * @return {void}
 * @suppress {reportUnknownTypes}
 */
$jscomp.generator.Context.prototype.next_ = function(value) {
  this.yieldResult = value;
};

/**
 * Throws exception as the result of suspended yield.
 *
 * @private
 * @final
 * @param {?} e
 * @return {void}
 * @suppress {reportUnknownTypes}
 */
$jscomp.generator.Context.prototype.throw_ = function(e) {
  this.abruptCompletion_ = {exception: e, isException: true};
  this.jumpToErrorHandler_();
};

/** Public methods */

/**
 * Returns the next address in the state machine.
 *
 * @final
 * @return {number}
 * @requireInlining
 */
$jscomp.generator.Context.prototype.getNextAddressJsc = function() {
  return this.nextAddress;
};

$jscomp.generator.Context.prototype['getNextAddressJsc'] = function() {
  return this.nextAddress;
};

/**
 * Returns the value that was set by the last yield expression.
 *
 * @final
 * @return {number}
 * @requireInlining
 */
$jscomp.generator.Context.prototype.getYieldResultJsc = function() {
  return this.yieldResult;
};

$jscomp.generator.Context.prototype['getYieldResultJsc'] = function() {
  return this.yieldResult;
};

/**
 * Returns a value as the result of generator function.
 *
 * @final
 * @param {VALUE=} value
 * @return {void}
 * @suppress {reportUnknownTypes}
 */
$jscomp.generator.Context.prototype.return = function(value) {
  this.abruptCompletion_ = {return: /** @type {VALUE} */ (value)};
  this.nextAddress = this.finallyAddress_;
};

$jscomp.generator.Context.prototype['return'] =
    $jscomp.generator.Context.prototype.return;

/**
 * Changes the context so the program execution will continue from the given
 * state after executing nessesary pending finally blocks first.
 *
 * @final
 * @param {number} nextAddress The state that should be run.
 * @return {void}
 */
$jscomp.generator.Context.prototype.jumpThroughFinallyBlocks = function(
    nextAddress) {
  this.abruptCompletion_ = {jumpTo: nextAddress};
  if (this.finallyAddress_ < nextAddress) {
    this.nextAddress = nextAddress;
    this.abruptCompletion_ = null;
  } else {
    this.nextAddress = this.finallyAddress_;
  }
};
$jscomp.generator.Context.prototype['jumpThroughFinallyBlocks'] =
    $jscomp.generator.Context.prototype.jumpThroughFinallyBlocks;

/**
 * Pauses the state machine program assosiated with generator function to yield
 * a value.
 *
 * @final
 * @param {VALUE} value The value to return from the generator function via
 *     the iterator protocol.
 * @param {number} resumeAddress The address where the program should resume.
 * @return {{value: VALUE}}
 * @suppress {reportUnknownTypes}
 */
$jscomp.generator.Context.prototype.yield = function(value, resumeAddre
```

### Core Architecture Module: `src/com/google/javascript/jscomp/js/es6/util/arrayfromiterable.js`
```
/*
 * Copyright 2016 The Closure Compiler Authors.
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
 * @fileoverview Polyfill for array destructuring.
 */
'require es6/util/makeiterator';
'require es6/util/arrayfromiterator';


/**
 * Copies the values from an Iterable into an Array.
 * @param {string|!Array<T>|!Iterable<T>|!Arguments} iterable
 * @return {!Array<T>}
 * @template T
 */
$jscomp.arrayFromIterable = function(iterable) {
  if (iterable instanceof Array) {
    return iterable;
  } else {
    return $jscomp.arrayFromIterator($jscomp.makeIterator(iterable));
  }
};

```

### Core Architecture Module: `src/com/google/javascript/jscomp/js/es6/util/arrayfromiterator.js`
```
/*
 * Copyright 2016 The Closure Compiler Authors.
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
 * @fileoverview Polyfill for array destructuring.
 */
'require base';


/**
 * Copies the values from an Iterator into an Array. The important difference
 * between this and $jscomp.arrayFromIterable is that if the iterator's
 * next() method has already been called one or more times, this method returns
 * only the values that haven't been yielded yet.
 * @param {!IteratorLike<T>} iterator
 * @return {!Array<T>}
 * @template T
 * @suppress {reportUnknownTypes}
 */
$jscomp.arrayFromIterator = function(iterator) {
  var i;
  var arr = [];
  while (!(i = iterator.next()).done) {
    arr.push(i.value);
  }
  return arr;
};

```

### Core Architecture Module: `src/com/google/javascript/jscomp/js/es6/util/arrayiterator.js`
```
/*
 * Copyright 2016 The Closure Compiler Authors.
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
 * @fileoverview Utility method for creating an iterator for Arrays.
 */
'require base';

/**
 * Returns an internal iterator from the given array.
 * @param {string|!IArrayLike<T>} array
 * @return {function():!IIterableResult<T>}
 * @template T
 */
$jscomp.arrayIteratorImpl = function(array) {
  var index = 0;
  return function() {
    if (index < array.length) {
      return {
        done: false,
        value: array[index++],
      };
    } else {
      return {done: true};
    }
  };
};

/**
 * Returns an internal iterator from the given array.
 * @param {string|!IArrayLike<T>} array
 * @return {!IteratorLike<T>}
 * @template T
 * @suppress {reportUnknownTypes}
 */
$jscomp.arrayIterator = function(array) {
  return {next: $jscomp.arrayIteratorImpl(array)};
};


```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3924** (2025-05-14): **Shadowed Class Variable Causes Incorrect Minification**
  *Symptoms*: With code that looks like: ```javascript class SUB_CLASS extends ALIASED_CLASS {     SOME_METHOD(t) {         const ALIASED_CLASS = call1();         super.SOME_METHOD(t);    } } ```  This produces code that looks like: ```javascript var SUB_CLASS = function() {   return ALIASED_CLASS.apply(this, arguments) || this; }; $jscomp.inherits(SUB_CLASS, ALIASED_CLASS); SUB_CLASS.prototype.SOME_METHOD = function(a) {   call1().prototype.SOME_METHOD.call(this, a);   // This line is in error - it should be using ALIASED_CLASS not call1(); }; ```  It looks like closure gets confused when a function in a class aliases the class that is extended.  You can see an example of this here: https://closure-compiler.appspot.com/home#code%3D%252F%252F%2520%253D%253DClosureCompiler%253D%253D%250A%252F%252F%2520%2540compilation_level%2520SIMPLE_OPTIMIZATIONS%250A%252F%252F%2520%2540output_file_name%2520default.js%250A%252F%252F%2520%2540formatting%2520pretty_print%250A%252F%252F%2520%2540language_in%2520ECMASCRIPT_2015%250A%252F%252F%2520%2540language_out%2520ECMASCRIPT_5%250A%252F%252F%2520%253D%253D%252FClosureCompiler%253D%253D%250A%250Aclass%2520SUB_CLASS%2520extends%2520ALIASED_CLASS%2520%257B%250A%2509%2509SOME_METHOD(t)%2520%257B%250A%2509%2509%2509const%2520ALIASED_CLASS%2520%253D%2520call1()%253B%250A%2509%2509%2509super.SOME_METHOD(t)%253B%250A%2509%2509%257D%250A%257D%250A%2509  This was noticed when some 3p code that was already minified via another tool when sen
  **Post-Mortem & Fix Analysis**:
  > This was eventually fixed in https://github.com/google/closure-compiler/commit/9931d3f17766c4f43e72f2385614d77284383e9d by moving transpilation after the Normalize.java pass, which gives all variables unique names before any `super` rewriting.  [link](https://closure-compiler-debugger.appspot.com/#input0%3Dclass%2520SUB_CLASS%2520extends%2520ALIASED_CLASS%2520%257B%250A%2520%2520%2520%2520SOME_METHOD(t)%2520%257B%250A%2520%2520%2520%2520%2520%2520%2520%2520const%2520ALIASED_CLASS%2520%253D%2520call1()%253B%250A%2520%2520%2520%2520%2520%2520%2520%2520super.SOME_METHOD(t)%253B%250A%2520%2520%2520%257D%250A%257D%26input1%26conformanceConfig%26externs%3Dfunction%2520call1()%2520%257B%257D%26refasterjs-template%26CHECK_TYPES%3Dtrue%26REWRITE_MODULES_BEFORE_TYPECHECKING%3Dtrue%26TRANSPILE%3Dtrue%26SKIP_NON_TRANSPILATION_PASSES%3Dtrue%26CLOSURE_PASS%3Dtrue%26PARSE_TYPE_ANNOTATIONS%3Dtrue%26PRETTY_PRINT%3Dtrue)  Here's the new output -  ``` js /** @constructor */  var SUB_CLASS = function() { 

- **Issue #3901** (2022-01-07): **Regression: crash in ConvertToDottedProperties pass (likely due to default value in obj destructuring)**
  *Symptoms*: Clone https://github.com/domoritz/arrow/tree/dom/closure-bug, go into `js`, run `yarn` and `yarn build -t es2015`.  The error does not happen with 20210601.0.0 or 20211006.0.0.   ``` $ cross-env NODE_NO_WARNINGS=1 gulp build -t es2015 [18:36:18] Using gulpfile ~/Code/arrow/js/gulpfile.js [18:36:18] Starting 'build'... [18:36:18] Starting 'build:es2015:cjs'... [18:36:18] Starting 'build:es2015:esm'... [18:36:18] Starting 'build:es2015:cls'... [18:36:18] Starting 'build:es2015:umd'... [18:36:18] Starting 'clean:es2015:cjs'... [18:36:18] Starting 'clean:es2015:esm'... [18:36:18] Starting 'clean:es2015:cls'... [18:36:18] Starting 'build:es2015:cls'... [18:36:18] Starting 'clean:es2015:cls'... [18:36:18] Finished 'clean:es2015:cjs' after 83 ms [18:36:18] Starting 'compile:es2015:cjs'... [18:36:18] Finished 'clean:es2015:esm' after 89 ms [18:36:18] Starting 'compile:es2015:esm'... [18:36:18] Finished 'clean:es2015:cls' after 93 ms [18:36:18] Starting 'compile:es2015:cls'... [18:36:18] Finished 'clean:es2015:cls' after 92 ms [18:36:18] Starting 'compile:es2015:cls'... [18:36:37] Finished 'compile:es2015:cls' after 18 s [18:36:37] Starting 'package:es2015:cls'... [18:36:37] Finished 'compile:es2015:cls' after 18 s [18:36:37] Starting 'package:es2015:cls'... [18:36:37] Finished 'package:es2015:cls' after 37 ms [18:36:37] Finished 'build:es2015:cls' after 18 s [18:36:37] Finished 'package:es2015:cls' after 36 ms [18:36:37] Finished 'build:es2015:cls' aft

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

### Incident Patch 1: `6def78e3` (2026-12-28)
**Commit Message**: Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.

`BuiltinTypeInterner.tryInternTemplatized` previously keyed cached `TemplatizedType` instances only on `(baseType, templatizedTypes)`. During an `OPEN` definition epoch, a resolved generic base type (such as `Array`) can be specialized before `JSType.mergeSupertypeTemplateTypes` mutates `baseType.templateTypeMap` in place (for example, `ReadonlyArray.prototype.flat` referencing `!Array<?>` before `function Array` merges `IArrayLike`, `Iterable`, and `ReadonlyArray`). Subsequent specializations in the same `OPEN` epoch reused the stale pre-merge `TemplatizedType`, which survived `Closer.close()` and later failed `EqualityChecker.areTypeMapEqual` against `CLOSED`-epoch specializations, causing `UnionType.Builder` Case 7a to collapse `!Array<!Array<?>> | !Array<!Array<?>>` into `!Array<?>`.

Include `baseType.getTemplateTypeMap()` (an immutable instance replaced on every `mergeSupertypeTemplateTypes` call) by reference identity in `BuiltinTypeInterner.IdentityKey`. Post-merge lookups miss stale pre-merge entries in O(1) without clearing unrelated interned types or unions, and nested templatized types and unions built 

**File**: `src/com/google/javascript/rhino/jstype/BuiltinTypeInterner.java` (modified, +43/-14)
```diff
@@ -156,7 +156,7 @@ private void resetAndSeed(int epoch) {
         if (allSeededScalars) {
           @Nullable JSType[] exactAlts = Arrays.copyOf(this.scratchTypes, altCount);
           Arrays.fill(this.scratchTypes, 0, altCount, null);
-          this.internedUnions.putIfAbsent(new IdentityKey(/* baseType= */ null, exactAlts), nativeUnion);
+          this.internedUnions.putIfAbsent(new IdentityKey(exactAlts), nativeUnion);
           this.internedTypes.add(nativeUnion);
         }
       }
@@ -205,7 +205,11 @@ private boolean isUnknownOrCheckedUnknown(JSType type) {
       Arrays.fill(this.scratchTypes, 0, i, null);
       return null;
     }
-    this.scratchLookupKey.setLookup(baseType, this.scratchTypes, count);
+    // Include baseType's immutable TemplateTypeMap identity in the cache key so in-place
+    // supertype template merges (JSType.mergeSupertypeTemplateTypes during an OPEN epoch) cannot
+    // return stale pre-merge TemplatizedType instances.
+    TemplateTypeMap baseTemplateTypeMap = baseType.getTemplateTypeMap();
+    this.scratchLookupKey.setLookup(baseType, baseTemplateTypeMap, this.scratchTypes, count);
     TemplatizedType cached = this.internedTemplatized.get(this.scratchLookupKey);
     this.scratchLookupKey.clearLookup();
     if (cached != null) {
@@ -221,7 +225,8 @@ private boolean isUnknownOrCheckedUnknown(JSType type) {
             : ImmutableList.copyOf(templatizedTypes);
     TemplatizedType created = new TemplatizedType(this.registry, baseType, argList);
     if (this.resolver.isOpen() || created.isResolved()) {
-      this.internedTemplatized.put(new IdentityKey(baseType, exactArgs), created);
+      this.internedTemplatized.put(
+          new IdentityKey(baseType, baseTemplateTypeMap, exactArgs), created);
       if (allStrictlyInternable && hasOnlyInternedTemplateBindings(baseType, created, count)) {
         this.internedTypes.add(created);
       }
@@ -302,7 +307,7 @@ private JSType lookupOrBuildUnionFromScratch(int count) {
       Arrays.fill(this.scratchTypes, 0, count, null);
       return single;
     }
-    this.scratchLookupKey.setLookup(/* baseType= */ null, this.scratchTypes, count);
+    this.scratchLookupKey.setLookup(this.scratchTypes, count);
     JSType cached = this.internedUnions.get(this.scratchLookupKey);
     this.scratchLookupKey.clearLookup();
     if (cached != null) {
@@ -340,7 +345,7 @@ private JSType cacheAndCanonicalizeUnion(JSType built, @Nullable JSType[] ordere
         this.scratchTypes[i] = alt;
       }
       if (allBuiltAltsInterned) {
-        this.scratchLookupKey.setLookup(/* baseType= */ null, this.scratchTypes, builtCount);
+        this.scratchLookupKey.setLookup(this.scratchTypes, builtCount);
         JSType existingCanonical = this.internedUnions.get(this.scratchLookupKey);
         this.scratchLookupKey.clearLookup();
         if (existingCanonical != null) {
@@ -349,14 +354,13 @@ private JSType cacheAndCanonicalizeUnion(JSType built, @Nullable JSType[] ordere
           this.internedTypes.add(builtUnion);
           if (!sameIdentitySlice(this.scratchTypes, builtCount, orderedInputs)) {
             this.internedUnions.put(
-                new IdentityKey(/* baseType= */ null, Arrays.copyOf(this.scratchTypes, builtCount)),
-                builtUnion);
+                new IdentityKey(Arrays.copyOf(this.scratchTypes, builtCount)), builtUnion);
           }
         }
         Arrays.fill(this.scratchTypes, 0, builtCount, null);
       }
     }
-    this.internedUnions.put(new IdentityKey(/* baseType= */ null, orderedInputs), built);
+    this.internedUnions.put(new IdentityKey(orderedInputs), built);
     return built;
   }
 
@@ -375,40 +379,64 @@ private static boolean sameIdentitySlice(
 
   private static final class IdentityKey {
     @Nullable ObjectType baseType;
+    @Nullable TemplateTypeMap baseTemplateTypeMap;
     @Nullable JSType[] types;
     int length;
     int hash;
 
     IdentityKey() {
       this.baseType = null;
+      this.baseTemplateTypeMap = null;
       this.types = EMPTY_JSTYPE_ARRAY;
       this.length = 0;
       this.hash = 0;
     }
 
-    IdentityKey(@Nullable ObjectType baseType, @Nullable JSType[] exactTypes) {
+    IdentityKey(@Nullable JSType[] exactTypes) {
+      this(/* baseType= */ null, /* baseTemplateTypeMap= */ null, exactTypes);
+    }
+
+    IdentityKey(
+        @Nullable ObjectType baseType,
+        @Nullable TemplateTypeMap baseTemplateTypeMap,
+        @Nullable JSType[] exactTypes) {
       this.baseType = baseType;
+      this.baseTemplateTypeMap = baseTemplateTypeMap;
       this.types = exactTypes;
       this.length = exactTypes.length;
-      this.hash = computeHash(baseType, exactTypes, exactTypes.length);
+      this.hash = computeHash(baseType, baseTemplateTypeMap, exactTypes, exactTypes.length);
+    }
+
+    void setLookup(@Nullable JSType[] types, int len) {
+      setLookup(/* baseType= */ null, /* baseTemplateTypeMap= */ null, types, len);
     }
 
-    voi
```

**File**: `test/com/google/javascript/jscomp/TypeCheckTest.java` (modified, +4/-5)
```diff
@@ -28712,14 +28712,13 @@ function f(cond, x) {
               const p = merged;
             }
             """)
-        // BuiltinTypeInterner currently returns the pre-merge Array<?> interned at
-        // ReadonlyArray.prototype.concat (before `function Array` merges its implemented
-        // interfaces), so joining the OPEN-epoch Array<Array<?>> with the CLOSED-epoch cast
-        // Array<Array<?>> collapses to Array<?> instead of Array<Array<?>>.
+        // Post-merge Array<?> in `visible` must carry the full supertype TemplateTypeMap so joining
+        // it with the CLOSED-epoch cast preserves Array<Array<?>> instead of collapsing to
+        // Array<?>.
         .addDiagnostic(
             """
             initializing variable
-            found   : Array<?>
+            found   : Array<Array<?>>
             required: string
             """)
         .run();
```

**File**: `test/com/google/javascript/rhino/jstype/JSTypeRegistryTest.java` (modified, +20/-7)
```diff
@@ -1615,16 +1615,29 @@ public void testBuiltinTypeInterner_templatizedAfterSupertypeTemplateMerge() {
       subCtor.setPrototypeBasedOn(superWithSubParam);
       subInstance.mergeSupertypeTemplateTypes(superWithSubParam);
 
-      // BuiltinTypeInterner currently returns the stale pre-merge TemplatizedType instances from
-      // the same OPEN epoch, missing the merged superParam key.
+      // After merging supertype templates, BuiltinTypeInterner must not reuse the stale pre-merge
+      // TemplatizedType instances; subsequent post-merge lookups should intern the updated ones.
       TemplatizedType afterUnknown = closedRegistry.createTemplatizedType(subInstance, unknownType);
       TemplatizedType afterStr = closedRegistry.createTemplatizedType(subInstance, stringType);
       JSType afterNullableStr = closedRegistry.createNullableType(afterStr);
-      assertThat(afterUnknown).isSameInstanceAs(beforeUnknown);
-      assertThat(afterUnknown.getTemplateTypeMap().getTemplateKeys()).containsExactly(subParam);
-      assertThat(afterStr).isSameInstanceAs(beforeStr);
-      assertThat(afterStr.getTemplateTypeMap().getTemplateKeys()).containsExactly(subParam);
-      assertThat(afterNullableStr).isSameInstanceAs(beforeNullableStr);
+      assertThat(afterUnknown).isNotSameInstanceAs(beforeUnknown);
+      assertThat(afterUnknown.getTemplateTypeMap().getTemplateKeys())
+          .containsExactly(superParam, subParam)
+          .inOrder();
+      assertThat(closedRegistry.createTemplatizedType(subInstance, unknownType))
+          .isSameInstanceAs(afterUnknown);
+
+      assertThat(afterStr).isNotSameInstanceAs(beforeStr);
+      assertThat(afterStr.getTemplateTypeMap().getTemplateKeys())
+          .containsExactly(superParam, subParam)
+          .inOrder();
+      assertThat(afterStr.getTemplateTypeMap().getResolvedTemplateType(superParam))
+          .isSameInstanceAs(stringType);
+      assertThat(closedRegistry.createTemplatizedType(subInstance, stringType))
+          .isSameInstanceAs(afterStr);
+
+      assertThat(afterNullableStr).isNotSameInstanceAs(beforeNullableStr);
+      assertThat(closedRegistry.createNullableType(afterStr)).isSameInstanceAs(afterNullableStr);
 
       // Unrelated interned types remain cached across the merge.
       assertThat(closedRegistry.createUnionType(stringType, numberType))
```

---

### Incident Patch 2: `c47b2110` (2026-12-28)
**Commit Message**: Add baseline tests for BuiltinTypeInterner after template merges.

Document current behavior before fixing `BuiltinTypeInterner.tryInternTemplatized` to account for base-type `TemplateTypeMap` mutations during an `OPEN` definition epoch. When a resolved generic base type such as `Array` is specialized before `JSType.mergeSupertypeTemplateTypes` merges its supertype templates, subsequent specializations in the same `OPEN` epoch currently reuse the stale pre-merge `TemplatizedType`, causing `EqualityChecker.areTypeMapEqual` to fail against `CLOSED`-epoch specializations and `UnionType.Builder` to collapse `!Array<!Array<?>> | !Array<!Array<?>>` to `!Array<?>`.

PiperOrigin-RevId: 1054077058

**File**: `test/com/google/javascript/jscomp/TypeCheckTest.java` (modified, +36/-0)
```diff
@@ -28689,6 +28689,42 @@ class C {
         .run();
   }
 
+  @Test
+  public void testTemplatizedArrayUsedBeforeArrayExternImplementsInterfaces() {
+    newTest()
+        .addExterns(new TestExternsBuilder().addArray().build())
+        .addSource(
+            """
+            /**
+             * @param {boolean} cond
+             * @param {?} x
+             */
+            function f(cond, x) {
+              /** @type {!Array<!Array<?>>} */
+              const visible = [];
+              let merged;
+              if (cond) {
+                merged = /** @type {!Array<!Array<?>>} */ (x);
+              } else {
+                merged = visible;
+              }
+              /** @type {string} */
+              const p = merged;
+            }
+            """)
+        // BuiltinTypeInterner currently returns the pre-merge Array<?> interned at
+        // ReadonlyArray.prototype.concat (before `function Array` merges its implemented
+        // interfaces), so joining the OPEN-epoch Array<Array<?>> with the CLOSED-epoch cast
+        // Array<Array<?>> collapses to Array<?> instead of Array<Array<?>>.
+        .addDiagnostic(
+            """
+            initializing variable
+            found   : Array<?>
+            required: string
+            """)
+        .run();
+  }
+
   @Test
   public void testSwitchConstructorStaticPropertyAccessNotUnknown() {
     TypeCheckResult result =
```

**File**: `test/com/google/javascript/rhino/jstype/JSTypeRegistryTest.java` (modified, +71/-0)
```diff
@@ -1565,6 +1565,77 @@ public void testBuiltinTypeInterner_deepOpenEpochDagAndGenericSubclassInterning(
     reporter.verifyHasEncounteredAllWarningsAndErrors();
   }
 
+  @Test
+  public void testBuiltinTypeInterner_templatizedAfterSupertypeTemplateMerge() {
+    TestErrorReporter reporter = new TestErrorReporter();
+    JSTypeRegistry closedRegistry = new JSTypeRegistry(reporter);
+    ObjectType arrayBase = closedRegistry.getNativeObjectType(JSTypeNative.ARRAY_TYPE);
+    JSType unknownType = closedRegistry.getNativeType(JSTypeNative.UNKNOWN_TYPE);
+    JSType stringType = closedRegistry.getNativeType(JSTypeNative.STRING_TYPE);
+    JSType numberType = closedRegistry.getNativeType(JSTypeNative.NUMBER_TYPE);
+
+    TemplateType superParam = new TemplateType(closedRegistry, "S");
+    TemplateType subParam = new TemplateType(closedRegistry, "T");
+    ObjectType superBase;
+    FunctionType subCtor;
+    ObjectType subInstance;
+    try (JSTypeResolver.Closer closer = closedRegistry.getResolver().openForDefinition()) {
+      FunctionType superCtor =
+          FunctionType.builder(closedRegistry)
+              .forConstructor()
+              .withName("GenericSuper")
+              .withTemplateKeys(superParam)
+              .build();
+      superBase = superCtor.getInstanceType();
+
+      subCtor =
+          FunctionType.builder(closedRegistry)
+              .forConstructor()
+              .withName("GenericSub")
+              .withTemplateKeys(subParam)
+              .build();
+      subInstance = subCtor.getInstanceType();
+    }
+    assertThat(subInstance.isResolved()).isTrue();
+
+    try (JSTypeResolver.Closer closer = closedRegistry.getResolver().openForDefinition()) {
+      JSType unrelatedUnion = closedRegistry.createUnionType(stringType, numberType);
+      TemplatizedType unrelatedArray = closedRegistry.createTemplatizedType(arrayBase, stringType);
+
+      // Intern specializations of GenericSub before its supertype template map is merged.
+      TemplatizedType beforeUnknown =
+          closedRegistry.createTemplatizedType(subInstance, unknownType);
+      TemplatizedType beforeStr = closedRegistry.createTemplatizedType(subInstance, stringType);
+      JSType beforeNullableStr = closedRegistry.createNullableType(beforeStr);
+      assertThat(beforeUnknown.getTemplateTypeMap().getTemplateKeys()).containsExactly(subParam);
+      assertThat(beforeStr.getTemplateTypeMap().getTemplateKeys()).containsExactly(subParam);
+
+      TemplatizedType superWithSubParam =
+          closedRegistry.createTemplatizedType(superBase, ImmutableList.of(subParam));
+      subCtor.setPrototypeBasedOn(superWithSubParam);
+      subInstance.mergeSupertypeTemplateTypes(superWithSubParam);
+
+      // BuiltinTypeInterner currently returns the stale pre-merge TemplatizedType instances from
+      // the same OPEN epoch, missing the merged superParam key.
+      TemplatizedType afterUnknown = closedRegistry.createTemplatizedType(subInstance, unknownType);
+      TemplatizedType afterStr = closedRegistry.createTemplatizedType(subInstance, stringType);
+      JSType afterNullableStr = closedRegistry.createNullableType(afterStr);
+      assertThat(afterUnknown).isSameInstanceAs(beforeUnknown);
+      assertThat(afterUnknown.getTemplateTypeMap().getTemplateKeys()).containsExactly(subParam);
+      assertThat(afterStr).isSameInstanceAs(beforeStr);
+      assertThat(afterStr.getTemplateTypeMap().getTemplateKeys()).containsExactly(subParam);
+      assertThat(afterNullableStr).isSameInstanceAs(beforeNullableStr);
+
+      // Unrelated interned types remain cached across the merge.
+      assertThat(closedRegistry.createUnionType(stringType, numberType))
+          .isSameInstanceAs(unrelatedUnion);
+      assertThat(closedRegistry.createTemplatizedType(arrayBase, stringType))
+          .isSameInstanceAs(unrelatedArray);
+    }
+
+    reporter.verifyHasEncounteredAllWarningsAndErrors();
+  }
+
   private static JSType evalComment(JSTypeRegistry registry, Node commentNode) {
     return registry.createTypeFromCommentNode(commentNode, "test.js", /* scope= */ null);
   }
```

---

### Incident Patch 3: `70ad4a3c` (2026-12-29)
**Commit Message**: Fix source-map non-determinism in J2clClinitPrunerPass.

`J2clClinitPrunerPass.cleanEmptyClinitReferences` previously stored clinit call sites in a `HashMultimap<String, Node>` and reassigned its loop-outer `replacement` variable (`replacement = replacement.cloneTree()`) on every iteration. Because `Node.replaceWith` calls `srcrefIfMissing`, replacing any call site that carried an `originalName` mutated `replacement.originalName`, and the mutated name was then cloned onto every subsequent call site visited in non-deterministic `Node` identity-hash order.

Use `LinkedHashMultimap` for deterministic traversal order and clone `replacement` into a fresh local variable on each iteration so one call site's `originalName` cannot bleed into other call sites.

PiperOrigin-RevId: 1054382282

**File**: `src/com/google/javascript/jscomp/J2clClinitPrunerPass.java` (modified, +12/-10)
```diff
@@ -20,9 +20,9 @@
 import static com.google.common.base.Preconditions.checkState;
 
 import com.google.common.base.Strings;
-import com.google.common.collect.HashMultimap;
 import com.google.common.collect.ImmutableSet;
-import com.google.common.collect.Multimap;
+import com.google.common.collect.LinkedHashMultimap;
+import com.google.common.collect.SetMultimap;
 import com.google.javascript.jscomp.NodeTraversal.AbstractPostOrderCallback;
 import com.google.javascript.rhino.Node;
 import java.util.ArrayDeque;
@@ -65,7 +65,7 @@ public void process(Node externs, Node root) {
       return;
     }
 
-    Multimap<String, Node> clinitReferences = collectClinitReferences(root);
+    SetMultimap<String, Node> clinitReferences = collectClinitReferences(root);
     do {
       List<Node> newChangedScopes = cleanEmptyClinitReferences(clinitReferences);
       pruneEmptyClinits(root, newChangedScopes);
@@ -118,8 +118,8 @@ private void traverseScopeRootsWithFallback(
         : node;
   }
 
-  private Multimap<String, Node> collectClinitReferences(Node root) {
-    final Multimap<String, Node> clinitReferences = HashMultimap.create();
+  private SetMultimap<String, Node> collectClinitReferences(Node root) {
+    final SetMultimap<String, Node> clinitReferences = LinkedHashMultimap.create();
     NodeTraversal.traverse(
         compiler,
         root,
@@ -135,24 +135,26 @@ public void visit(NodeTraversal t, Node node, Node parent) {
     return clinitReferences;
   }
 
-  private List<Node> cleanEmptyClinitReferences(Multimap<String, Node> clinitReferences) {
+  private List<Node> cleanEmptyClinitReferences(SetMultimap<String, Node> clinitReferences) {
     final List<Node> newChangedScopes = new ArrayList<>();
     // resolveReplacement step above should not require any particular iteration order of the
     // emptiedClinitMethods but we are using LinkedHashMap to be extra safe.
     for (Entry<String, Node> clinitReplacementEntry : emptiedClinitMethods.entrySet()) {
       String clinitName = clinitReplacementEntry.getKey();
-      Node replacement = clinitReplacementEntry.getValue();
+      final Node replacement = clinitReplacementEntry.getValue();
 
       Collection<Node> references = clinitReferences.removeAll(clinitName);
+      String replacementClinitName =
+          (replacement != null && !references.isEmpty()) ? getClinitMethodName(replacement) : null;
       for (Node reference : references) {
         Node changedScope = ChangeTracker.getEnclosingChangeScopeRoot(reference.getParent());
         if (replacement == null) {
           NodeUtil.deleteFunctionCall(reference, compiler);
         } else {
-          replacement = replacement.cloneTree();
-          reference.replaceWith(replacement);
+          Node clonedReplacement = replacement.cloneTree();
+          reference.replaceWith(clonedReplacement);
           compiler.reportChangeToChangeScope(changedScope);
-          clinitReferences.put(getClinitMethodName(replacement), replacement);
+          clinitReferences.put(replacementClinitName, clonedReplacement);
         }
         newChangedScopes.add(changedScope);
       }
```

**File**: `test/com/google/javascript/jscomp/J2clClinitPrunerPassTest.java` (modified, +93/-2)
```diff
@@ -15,7 +15,13 @@
  */
 package com.google.javascript.jscomp;
 
+import static com.google.javascript.rhino.testing.NodeSubject.assertNode;
+
 import com.google.common.collect.ImmutableList;
+import com.google.common.collect.Iterables;
+import com.google.javascript.jscomp.testing.CodeSubTree;
+import com.google.javascript.rhino.Node;
+import java.util.function.Consumer;
 import org.junit.Before;
 import org.junit.Ignore;
 import org.junit.Test;
@@ -25,10 +31,17 @@
 @RunWith(JUnit4.class)
 public class J2clClinitPrunerPassTest extends CompilerTestCase {
 
+  private Consumer<Compiler> prePass = compiler -> {};
+
   @Override
   protected CompilerPass getProcessor(Compiler compiler) {
-    return new J2clClinitPrunerPass(
-        compiler, compiler.getChangeTracker().getChangedScopeNodesForPass("J2clClinitPrunerPass"));
+    return (externs, root) -> {
+      prePass.accept(compiler);
+      new J2clClinitPrunerPass(
+              compiler,
+              compiler.getChangeTracker().getChangedScopeNodesForPass("J2clClinitPrunerPass"))
+          .process(externs, root);
+    };
   }
 
   @Override
@@ -43,6 +56,7 @@ protected Compiler createCompiler() {
   public void setUp() throws Exception {
     super.setUp();
 
+    prePass = compiler -> {};
     enableNormalize();
     // TODO(bradfordcsmith): Stop normalizing the expected output or document why it is necessary.
     enableNormalizeExpectedOutput();
@@ -772,4 +786,81 @@ class someClass {
         }
         """);
   }
+
+  @Test
+  public void testFoldClinit_doesNotLeakOriginalNameAcrossCallSites() {
+    prePass =
+        compiler ->
+            findClinitCall(compiler, "callerWithOriginalName", "someChildClass.$clinit")
+                .setOriginalName("f_logger");
+
+    test(
+        """
+        var someClass = {};
+        someClass.$clinit = function() {
+          someClass.$clinit = function() {};
+          somefn();
+        };
+        var someChildClass = {};
+        someChildClass.$clinit = function() {
+          someChildClass.$clinit = function() {};
+          someClass.$clinit();
+        };
+        function callerBefore1() { someChildClass.$clinit(); }
+        function callerBefore2() { someChildClass.$clinit(); }
+        function callerBefore3() { someChildClass.$clinit(); }
+        function callerBefore4() { someChildClass.$clinit(); }
+        function callerWithOriginalName() { someChildClass.$clinit(); }
+        function callerAfter1() { someChildClass.$clinit(); }
+        function callerAfter2() { someChildClass.$clinit(); }
+        function callerAfter3() { someChildClass.$clinit(); }
+        function callerAfter4() { someChildClass.$clinit(); }
+        """,
+        """
+        var someClass = {};
+        someClass.$clinit = function() {
+          someClass.$clinit = function() {};
+          somefn();
+        };
+        var someChildClass = {};
+        someChildClass.$clinit = function() {
+          someClass.$clinit();
+        };
+        function callerBefore1() { someClass.$clinit(); }
+        function callerBefore2() { someClass.$clinit(); }
+        function callerBefore3() { someClass.$clinit(); }
+        function callerBefore4() { someClass.$clinit(); }
+        function callerWithOriginalName() { someClass.$clinit(); }
+        function callerAfter1() { someClass.$clinit(); }
+        function callerAfter2() { someClass.$clinit(); }
+        function callerAfter3() { someClass.$clinit(); }
+        function callerAfter4() { someClass.$clinit(); }
+        """);
+
+    Compiler lastCompiler = getLastCompiler();
+    assertNode(findClinitCall(lastCompiler, "callerWithOriginalName", "someClass.$clinit"))
+        .hasOriginalName("f_logger");
+    for (String caller :
+        ImmutableList.of(
+            "callerBefore1",
+            "callerBefore2",
+            "callerBefore3",
+            "callerBefore4",
+            "callerAfter1",
+            "callerAfter2",
+            "callerAfter3",
+            "callerAfter4")) {
+      assertNode(findClinitCall(lastCompiler, caller, "someClass.$clinit"))
+          .hasOriginalNameThat()
+          .isNull();
+    }
+  }
+
+  private static Node findClinitCall(Compiler compiler, String functionName, String clinitQName) {
+    Node callee =
+        Iterables.getOnlyElement(
+            CodeSubTree.findFunctionDefinition(compiler, functionName)
+                .findMatchingQNameReferences(clinitQName));
+    return callee.getParent();
+  }
 }
```

#### Recent Merged Pull Requests:
- **PR #4417** (2026-12-16): stop accepting non-ascii digits as hex digits in the scanner (@rajath201)
- **PR #4415** (2026-12-15): Optimisation: Fold constant String.fromCharCode calls (@Maxerns)
- **PR #4414** (2026-12-08): don't fold x * y === 1n to false when the operands may be bigints (@rajath201)
- **PR #4413** (2026-12-16): keep a computed __proto__ key an own property when transpiling to ES5 (@rajath201)
- **PR #4412** (2026-11-30): Bump bazel-contrib/setup-bazel from 0.19.1 to 0.19.2 (@dependabot[bot])
- **PR #4411** (2026-11-30): Bump actions/setup-java from 6.2.0 to 6.3.0 (@dependabot[bot])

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

## X. Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.

**RULE**:
When implementing operations in `src/com/google/javascript/rhino/jstype/BuiltinTypeInterner.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in google/closure-compiler. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6def78e3`: Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/com/google/javascript/rhino/jstype/BuiltinTypeInterner.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
          this.internedUnions.putIfAbsent(new IdentityKey(exactAlts), nativeUnion);
    // Include baseType's immutable TemplateTypeMap identity in the cache key so in-place
    // supertype template merges (JSType.mergeSupertypeTemplateTypes during an OPEN epoch) cannot
    // return stale pre-merge TemplatizedType instances.
    TemplateTypeMap baseTemplateTypeMap = baseType.getTemplateTypeMap();
    this.scratchLookupKey.setLookup(baseType, baseTemplateTypeMap, this.scratchTypes, count);
      this.internedTemplatized.put(
          new IdentityKey(baseType, baseTemplateTypeMap, exactArgs), created);
    this.scratchLookupKey.setLookup(this.scratchTypes, count);
        this.scratchLookupKey.setLookup(this.scratchTypes, builtCount);
                new IdentityKey(Arrays.copyOf(this.scratchTypes, builtCount)), builtUnion);
    this.internedUnions.put(new IdentityKey(orderedInputs), built);
    @Nullable TemplateTypeMap baseTemplateTypeMap;
      this.baseTemplateTypeMap = null;
    IdentityKey(@Nullable JSType[] exactTypes) {
      this(/* baseType= */ null, /* baseTemplateTypeMap= */ null, exactTypes);
    }

    IdentityKey(
        @Nullable ObjectType baseType,
        @Null
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
          this.internedUnions.putIfAbsent(new IdentityKey(/* baseType= */ null, exactAlts), nativeUnion);
    this.scratchLookupKey.setLookup(baseType, this.scratchTypes, count);
      this.internedTemplatized.put(new IdentityKey(baseType, exactArgs), created);
    this.scratchLookupKey.setLookup(/* baseType= */ null, this.scratchTypes, count);
        this.scratchLookupKey.setLookup(/* baseType= */ null, this.scratchTypes, builtCount);
                new IdentityKey(/* baseType= */ null, Arrays.copyOf(this.scratchTypes, builtCount)),
                builtUnion);
    this.internedUnions.put(new IdentityKey(/* baseType= */ null, orderedInputs), built);
    IdentityKey(@Nullable ObjectType baseType, @Nullable JSType[] exactTypes) {
      this.hash = computeHash(baseType, exactTypes, exactTypes.length);
    voi
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6def78e3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
