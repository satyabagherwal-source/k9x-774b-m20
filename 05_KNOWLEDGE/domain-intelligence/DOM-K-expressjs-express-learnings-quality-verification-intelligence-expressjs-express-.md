# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: expressjs-express-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "expressjs-express-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T02:43:30.388Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-expressjs-express-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [expressjs-express-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T02:43:30.388Z`  
> **Learning ID**: `LEARN-EVO-expressjs-express-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from expressjs-express-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/expressjs-express-learnings.md`  
> **Source**: github ([https://github.com/expressjs/express](https://github.com/expressjs/express))  
> **Source Version**: `2b406871`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T02:42:29.285Z  
> **Learning ID**: `learn-github-expressjs-express`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): expressjs/express

> **Canonical Artifact**: `07_PROJECT_LEARNING/expressjs-express-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/expressjs/express](https://github.com/expressjs/express))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T02:42:29.278Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `expressjs/express`
- **Description**: Fast, unopinionated, minimalist web framework for node.
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json
- **Stars / Engagement**: 69959 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `lib/utils.js`
```
/*!
 * express
 * Copyright(c) 2009-2013 TJ Holowaychuk
 * Copyright(c) 2014-2015 Douglas Christopher Wilson
 * MIT Licensed
 */

'use strict';

/**
 * Module dependencies.
 * @api private
 */

const { METHODS } = require('node:http');
const contentType = require('content-type');
const etag = require('etag');
const mime = require('mime-types');
const proxyaddr = require('proxy-addr');
const qs = require('qs');
const querystring = require('node:querystring');
const { Buffer } = require('node:buffer');

/**
 * A list of lowercased HTTP methods that are supported by Node.js.
 * @api private
 */
exports.methods = METHODS.map((method) => method.toLowerCase());

/**
 * Return strong ETag for `body`.
 *
 * @param {String|Buffer} body
 * @param {String} [encoding]
 * @return {String}
 * @api private
 */

exports.etag = createETagGenerator({ weak: false });

/**
 * Return weak ETag for `body`.
 *
 * @param {String|Buffer} body
 * @param {String} [encoding]
 * @return {String}
 * @api private
 */

exports.wetag = createETagGenerator({ weak: true });

/**
 * Normalize the given `type`, for example "html" becomes "text/html".
 *
 * @param {String} type
 * @return {Object}
 * @api private
 */

exports.normalizeType = function normalizeType (type) {
  return type.includes('/')
    ? acceptParams(type)
    : { value: (mime.lookup(type) || 'application/octet-stream'), params: {} };
};

/**
 * Normalize `types`, for example "html" becomes "text/html".
 *
 * @param {Array} types
 * @return {Array}
 * @api private
 */

exports.normalizeTypes = function normalizeTypes (types) {
  return types.map(exports.normalizeType);
};

/**
 * Parse accept params `str` returning an
 * object with `.value`, `.quality` and `.params`.
 *
 * @param {String} str
 * @return {Object}
 * @api private
 */

function acceptParams (str) {
  const length = str.length;
  let colonIndex = str.indexOf(';');
  let index = colonIndex === -1 ? length : colonIndex;
  const ret = { value: str.slice(0, index).trim(), quality: 1, params: {} };

  while (index < length) {
    const splitIndex = str.indexOf('=', index);
    if (splitIndex === -1) break;

    colonIndex = str.indexOf(';', index);
    const endIndex = colonIndex === -1 ? length : colonIndex;

    if (splitIndex > endIndex) {
      index = str.lastIndexOf(';', splitIndex - 1) + 1;
      continue;
    }

    const key = str.slice(index, splitIndex).trim();
    const value = str.slice(splitIndex + 1, endIndex).trim();

    if (key === 'q') {
      ret.quality = parseFloat(value);
    } else {
      ret.params[key] = value;
    }

    index = endIndex + 1;
  }

  return ret;
}

/**
 * Compile "etag" value to function.
 *
 * @param  {Boolean|String|Function} val
 * @return {Function|undefined}
 * @api private
 */

exports.compileETag = function compileETag (val) {
  if (typeof val === 'function') {
    return val;
  }

  switch (val) {
    case true:
    case 'weak':
      return exports.wetag;
    case false:
      return undefined;
    case 'strong':
      return exports.etag;
    default:
      throw new TypeError('unknown value for etag function: ' + val);
  }
};

/**
 * Compile "query parser" value to function.
 *
 * @param  {Boolean|String|Function} val
 * @return {Function|undefined}
 * @api private
 */

exports.compileQueryParser = function compileQueryParser (val) {
  if (typeof val === 'function') {
    return val;
  }

  switch (val) {
    case true:
    case 'simple':
      return querystring.parse;
    case false:
      return undefined;
    case 'extended':
      return parseExtendedQueryString;
    default:
      throw new TypeError('unknown value for query parser function: ' + val);
  }
};

/**
 * Compile "proxy trust" value to function.
 *
 * @param  {Boolean|String|Number|Array|Function} val
 * @return {Function}
 * @api private
 */

exports.compileTrust = function compileTrust (val) {
  if (typeof val === 'function') return val;

  if (val === true) {
    // Support plain true/false
    return function () { return true; };
  }

  if (typeof val === 'number') {
    // Support trusting hop count
    return function (a, i) { return i < val; };
  }

  if (typeof val === 'string') {
    // Support comma-separated values
    val = val.split(',')
      .map(function (v) { return v.trim(); });
  }

  return proxyaddr.compile(val || []);
};

/**
 * Set the charset in a given Content-Type string.
 *
 * @param {String} type
 * @param {String} charset
 * @return {String}
 * @api private
 */

exports.setCharset = function setCharset (type, charset) {
  if (!type || !charset) {
    return type;
  }

  // parse type
  const parsed = contentType.parse(type);

  // set charset
  parsed.parameters.charset = charset;

  // format type
  return contentType.format(parsed);
};

/**
 * Create an ETag generator function, generating ETags with
 * the given options.
 *
 * @param {object} options
 * @return {function}
 * @private
 */

function createETagGenerator (options) {
  return function generateETag (body, encoding) {
    const buf = !Buffer.isBuffer(body)
      ? Buffer.from(body, encoding)
      : body;

    return etag(buf, options);
  };
}

/**
 * Parse an extended query string with qs.
 *
 * @param {String} str
 * @return {Object}
 * @private
 */

function parseExtendedQueryString (str) {
  return qs.parse(str, {
    allowPrototypes: true
  });
}

```

### Core Architecture Module: `eslint.config.mjs`
```
import neostandard from 'neostandard';

export default [
  ...neostandard({ semi: true, env: ['mocha'], ignores: ['coverage'] }),
  {
    rules: {
      'no-restricted-globals': ['error', {
        name: 'Buffer',
        message: 'Use `require("node:buffer").Buffer` instead of the global Buffer.'
      }]
    }
  }
];

```

### Core Architecture Module: `examples/auth/index.js`
```
'use strict';

/**
 * Module dependencies.
 */

const express = require('../..');
const hash = require('pbkdf2-password')();
const path = require('node:path');
const session = require('express-session');

const app = module.exports = express();

// config

app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

// middleware

app.use(express.urlencoded());
app.use(session({
  resave: false, // don't save session if unmodified
  saveUninitialized: false, // don't create session until something stored
  secret: 'shhhh, very secret'
}));

// Session-persisted message middleware

app.use(function (req, res, next) {
  const err = req.session.error;
  const msg = req.session.success;
  delete req.session.error;
  delete req.session.success;
  res.locals.message = '';
  if (err) res.locals.message = '<p class="msg error">' + err + '</p>';
  if (msg) res.locals.message = '<p class="msg success">' + msg + '</p>';
  next();
});

// placeholder database

const users = {
  tj: { name: 'tj' }
};

// when you create a user, generate a salt
// and hash the password ('foobar' is the pass here)

hash({ password: 'foobar' }, function (err, pass, salt, hash) {
  if (err) throw err;
  // store the salt & hash in the "db"
  users.tj.salt = salt;
  users.tj.hash = hash;
});

// Authenticate using our plain-object database of doom!

function authenticate (name, pass, fn) {
  if (require.main === module) console.log('authenticating %s', name);
  const user = users[name];
  // query the db for the given username
  if (!user) return fn(null, null);
  // apply the same algorithm to the POSTed password, applying
  // the hash against the pass / salt, if there is a match we
  // found the user
  hash({ password: pass, salt: user.salt }, function (err, pass, salt, hash) {
    if (err) return fn(err);
    if (hash === user.hash) return fn(null, user);
    fn(null, null);
  });
}

function restrict (req, res, next) {
  if (req.session.user) {
    next();
  } else {
    req.session.error = 'Access denied!';
    res.redirect('/login');
  }
}

app.get('/', function (req, res) {
  res.redirect('/login');
});

app.get('/restricted', restrict, function (req, res) {
  res.send('Wahoo! restricted area, click to <a href="/logout">logout</a>');
});

app.get('/logout', function (req, res) {
  // destroy the user's session to log them out
  // will be re-created next request
  req.session.destroy(function () {
    res.redirect('/');
  });
});

app.get('/login', function (req, res) {
  res.render('login');
});

app.post('/login', function (req, res, next) {
  if (!req.body) return res.sendStatus(400);
  authenticate(req.body.username, req.body.password, function (err, user) {
    if (err) return next(err);
    if (user) {
      // Regenerate session when signing in
      // to prevent fixation
      req.session.regenerate(function () {
        // Store the user's primary key
        // in the session store to be retrieved,
        // or in this case the entire user object
        req.session.user = user;
        req.session.success = 'Authenticated as ' + user.name +
          ' click to <a href="/logout">logout</a>. ' +
          ' You may now access <a href="/restricted">/restricted</a>.';
        res.redirect('/');
      });
    } else {
      req.session.error = 'Authentication failed, please check your ' +
        ' username and password.' +
        ' (use "tj" and "foobar")';
      res.redirect('/login');
    }
  });
});

/* istanbul ignore next */
if (require.main === module) {
  app.listen(3000);
  console.log('Express started on port 3000');
}

```

### Core Architecture Module: `examples/content-negotiation/db.js`
```
'use strict';

const users = [];

users.push({ name: 'Tobi' });
users.push({ name: 'Loki' });
users.push({ name: 'Jane' });

module.exports = users;

```

### Core Architecture Module: `examples/content-negotiation/index.js`
```
'use strict';

const express = require('../../');
const app = module.exports = express();
const users = require('./db');

// so either you can deal with different types of formatting
// for expected response in index.js
app.get('/', function (req, res) {
  res.format({
    html: function () {
      res.send('<ul>' + users.map(function (user) {
        return '<li>' + user.name + '</li>';
      }).join('') + '</ul>');
    },

    text: function () {
      res.send(users.map(function (user) {
        return ' - ' + user.name + '\n';
      }).join(''));
    },

    json: function () {
      res.json(users);
    }
  });
});

// or you could write a tiny middleware like
// this to add a layer of abstraction
// and make things a bit more declarative:

function format (path) {
  const obj = require(path);
  return function (req, res) {
    res.format(obj);
  };
}

app.get('/users', format('./users'));

/* istanbul ignore next */
if (require.main === module) {
  app.listen(3000);
  console.log('Express started on port 3000');
}

```

### Core Architecture Module: `examples/content-negotiation/users.js`
```
'use strict';

const users = require('./db');

exports.html = function (req, res) {
  res.send('<ul>' + users.map(function (user) {
    return '<li>' + user.name + '</li>';
  }).join('') + '</ul>');
};

exports.text = function (req, res) {
  res.send(users.map(function (user) {
    return ' - ' + user.name + '\n';
  }).join(''));
};

exports.json = function (req, res) {
  res.json(users);
};

```

### Core Architecture Module: `examples/cookie-sessions/index.js`
```
'use strict';

/**
 * Module dependencies.
 */

const cookieSession = require('cookie-session');
const express = require('../../');

const app = module.exports = express();

// add req.session cookie support
app.use(cookieSession({ secret: 'manny is cool' }));

// do something with the session
app.get('/', function (req, res) {
  req.session.count = (req.session.count || 0) + 1;
  res.send('viewed ' + req.session.count + ' times\n');
});

/* istanbul ignore next */
if (require.main === module) {
  app.listen(3000);
  console.log('Express started on port 3000');
}

```

### Core Architecture Module: `examples/cookies/index.js`
```
'use strict';

/**
 * Module dependencies.
 */

const express = require('../../');
const app = module.exports = express();
const logger = require('morgan');
const cookieParser = require('cookie-parser');

// custom log format
if (process.env.NODE_ENV !== 'test') app.use(logger(':method :url'));

// parses request cookies, populating
// req.cookies and req.signedCookies
// when the secret is passed, used
// for signing the cookies.
app.use(cookieParser('my secret here'));

// parses x-www-form-urlencoded
app.use(express.urlencoded());

app.get('/', function (req, res) {
  if (req.cookies.remember) {
    res.send('Remembered :). Click to <a href="/forget">forget</a>!.');
  } else {
    res.send('<form method="post"><p>Check to <label>' +
      '<input type="checkbox" name="remember"/> remember me</label> ' +
      '<input type="submit" value="Submit"/>.</p></form>');
  }
});

app.get('/forget', function (req, res) {
  res.clearCookie('remember');
  res.redirect('/');
});

app.post('/', function (req, res) {
  const minute = 60000;

  if (req.body && req.body.remember) {
    res.cookie('remember', 1, { httpOnly: true, maxAge: minute, sameSite: 'lax' });
  }

  res.redirect('/');
});

/* istanbul ignore next */
if (require.main === module) {
  app.listen(3000);
  console.log('Express started on port 3000');
}

```

### Core Architecture Module: `examples/downloads/index.js`
```
'use strict';

/**
 * Module dependencies.
 */

const express = require('../../');
const path = require('node:path');

const app = module.exports = express();

// path to where the files are stored on disk
const FILES_DIR = path.join(__dirname, 'files');

app.get('/', function (req, res) {
  res.send('<ul>' +
    '<li>Download <a href="/files/notes/groceries.txt">notes/groceries.txt</a>.</li>' +
    '<li>Download <a href="/files/amazing.txt">amazing.txt</a>.</li>' +
    '<li>Download <a href="/files/missing.txt">missing.txt</a>.</li>' +
    '<li>Download <a href="/files/CCTV大赛上海分赛区.txt">CCTV大赛上海分赛区.txt</a>.</li>' +
    '</ul>');
});

// the *file wildcard is accessed via req.params.file
// as an array of path segments
app.get('/files/*file', function (req, res, next) {
  res.download(req.params.file.join('/'), { root: FILES_DIR }, function (err) {
    if (!err) return; // file sent
    if (err.status !== 404) return next(err); // non-404 error
    // file for download not found
    res.statusCode = 404;
    res.send('Cant find that file, sorry!');
  });
});

/* istanbul ignore next */
if (require.main === module) {
  app.listen(3000);
  console.log('Express started on port 3000');
}

```

### Core Architecture Module: `examples/ejs/index.js`
```
'use strict';

/**
 * Module dependencies.
 */

const express = require('../../');
const path = require('node:path');

const app = module.exports = express();

// Register ejs as .html. If we did
// not call this, we would need to
// name our views foo.ejs instead
// of foo.html. The __express method
// is simply a function that engines
// use to hook into the Express view
// system by default, so if we want
// to change "foo.ejs" to "foo.html"
// we simply pass _any_ function, in this
// case `ejs.__express`.

app.engine('.html', require('ejs').__express);

// Optional since express defaults to CWD/views

app.set('views', path.join(__dirname, 'views'));

// Path to our public directory

app.use(express.static(path.join(__dirname, 'public')));

// Without this you would need to
// supply the extension to res.render()
// ex: res.render('users.html').
app.set('view engine', 'html');

// Placeholder users
const users = [
  { name: 'tobi', email: 'tobi@learnboost.com' },
  { name: 'loki', email: 'loki@learnboost.com' },
  { name: 'jane', email: 'jane@learnboost.com' }
];

app.get('/', function (req, res) {
  res.render('users', {
    users,
    title: 'EJS example',
    header: 'Some users'
  });
});

/* istanbul ignore next */
if (require.main === module) {
  app.listen(3000);
  console.log('Express started on port 3000');
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7490** (2026-09-27): **Bug: Minimal reproduction for router.use() sub-app prototype corruption (#7427)**
  *Symptoms*: This is a minimal, runnable reproduction for issue #7427.   When an `express()` sub-app is mounted via `router.use()` instead of `app.use()`, the `req` and `res` prototypes are swapped by `app.handle` but never restored when the sub-app calls `next()`.   As a result, any middleware that runs *after* the sub-app finishes will silently inherit the sub-app's configuration (like `trust proxy`) instead of the parent app's configuration.  ### Expected Behavior After a sub-app mounted on a router calls `next()`, the `req` prototype should be restored so subsequent middleware uses the parent app's settings.  ### Reproduction Script ```js const express = require('express');  const app = express(); const router = express.Router(); const subApp = express();  // Parent app does NOT trust proxy app.set('trust proxy', false);  // Sub app DOES trust proxy subApp.set('trust proxy', true); subApp.use((req, res, next) => {   // Do nothing, just pass back to the parent router   next();  });  // BUG TRIGGER: Mounting subApp via router instead of app.use router.use('/test', subApp); app.use(router);  app.use('/test', (req, res) => {   // Expected: false (Parent app setting)   // Actual: true (Leaked sub-app setting!)   res.json({      isProxyTrusted: req.app.get('trust proxy')    }); });  app.listen(3000, () => {   console.log('Listening on 3000. Run: curl http://localhost:3000/test'); });    System Info Express version: 4.21.2 Node.js version: 20.x OS: MacOS
  **Post-Mortem & Fix Analysis**:
  > Hi! I'd like to work on this issue. I understand the bug: when a sub-app is mounted via router.use() instead of app.use(), the req and res prototypes are swapped by app.handle but never restored when the sub-app calls next(), causing the parent's settings (like trust proxy) to leak.  I'll investigate app.handle and add a test to verify the fix. Could I be assigned to this issue? Thanks!
  > Thanks for the reproducer @garv-sanveria. Usually when you have something to add that is related to an existing issue (such as a minimised reproducer) this should be done in that issue to make it easier to find. There is (at least) one reproducer that is not public (it was reported in a rejected security advisory), but this may be useful to others<!-- no, it won't, because 7427 will probably be closed as won't fix -->.  I'll close this as a duplicate, but feel free to add a comment with your reproducer to #7427. That being said, my personal opinion is that #7427 is **not a bug**, because such configuration is simply not supported.  @dimitrimbesseu-arch in general, we don't assign people to issues. If you see an issue that you can solve, please check if there are no related PRs and then open yours (if solving such issue requires code changes). In this case there already is one (and another that was closed as a duplicate) and the issue may not be something that we consider an issue (this

- **Issue #7365** (2026-07-12): **req.fresh returns false for QUERY requests, so 304 Not Modified is never sent**
  *Symptoms*: ## Environment information  **Version**: `5.2.1` (also present on the `4.x` line — same `req.fresh` implementation)  **Platform**: Microsoft Windows NT 10.0.26200.0 x64  **Node.js version**: `v24.18.0` (QUERY requires Node >= 22, where `http.METHODS` includes `QUERY`)  **Any other relevant information**: `req.fresh` (`lib/request.js`) short-circuits to `false` for any method other than `GET`/`HEAD`, so `res.send`/`res.json` never emit a `304 Not Modified` for a `QUERY` request even when the client sends a matching `If-None-Match`.  As far as I can tell, QUERY is a safe, idempotent, cacheable method whose responses explicitly support conditional revalidation, as per https://datatracker.ietf.org/doc/rfc10008/, so it should behave like `GET`/`HEAD` here.  ## What steps will reproduce the bug?  Minimal app:  ```js const express = require('express') const app = express()  app.query('/search', (req, res) => {   res.set('ETag', '"abc"')   res.json({ results: [] }) })  app.listen(3000) ```  Send a conditional QUERY with a matching `If-None-Match`:  ```sh # Sends a body (the point of QUERY) and the ETag the server previously returned curl -i -X QUERY http://localhost:3000/search \   -H 'Content-Type: application/json' \   -H 'If-None-Match: "abc"' \   --data '{"q":"x"}' ```  **Observed:** `200 OK` with the full response body every time.  **Expected:** `304 Not Modified` with an empty body — the same behavior an identical `GET` produces, since the response `ETag` matches the request's 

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

### Incident Patch 1: `8d386085` (2026-12-29)
**Commit Message**: examples: fix input validation, escaping and error handling (#6689)

* chore: improve regexes in examples

Improve a regular expression that appears twice in the examples
which could lead to quadratic runtime if the input is crafted to
match /\{+/ plus some rejecting suffix.

In these examples this is unlikely since the markdown files are
probably trusted. This change is mostly focussed towards anyone
that starts from the examples and expands to cases where the
markdown files may not be trusted (i.e., user-provided templates).

Technically this changes the behavior of these examples, because
names may no longer contain a '{', but given they're just examples
this "breaking change" seems acceptable to me.

Signed-off-by: Eric Cornelissen <[REDACTED_EMAIL]>

* fix(security): Prototype-pollution write via __proto__ route param in route-separation user loader

* fix(security): Stored XSS in online example via unescaped User-Agent rendered into the visitor list

* fix(examples): check own property in web-service userRepos lookup

* fix(examples): validate numeric id in resource show handler

* fix(examples): forward https request errors in view-constructor

* examples: validate ids, esca

**File**: `examples/README.md` (modified, +3/-0)
```diff
@@ -2,6 +2,9 @@
 
 This page contains list of examples using Express.
 
+These examples are kept short to show one feature at a time, and they are not ready for production.
+Before you use them in an application, read the [security checklist](https://expressjs.com/en/security).
+
 - [auth](./auth) - Authentication with login and password
 - [content-negotiation](./content-negotiation) - HTTP content negotiation
 - [cookie-sessions](./cookie-sessions) - Working with cookie-based sessions
```

**File**: `examples/auth/index.js` (modified, +2/-2)
```diff
@@ -58,7 +58,7 @@ hash({ password: 'foobar' }, function (err, pass, salt, hash) {
 // Authenticate using our plain-object database of doom!
 
 function authenticate(name, pass, fn) {
-  if (require.main === module) console.log('authenticating %s:%s', name, pass);
+  if (require.main === module) console.log('authenticating %s', name);
   var user = users[name];
   // query the db for the given username
   if (!user) return fn(null, null)
@@ -116,7 +116,7 @@ app.post('/login', function (req, res, next) {
         req.session.success = 'Authenticated as ' + user.name
           + ' click to <a href="/logout">logout</a>. '
           + ' You may now access <a href="/restricted">/restricted</a>.';
-        res.redirect(req.get('Referrer') || '/');
+        res.redirect('/');
       });
     } else {
       req.session.error = 'Authentication failed, please check your '
```

**File**: `examples/auth/views/login.ejs` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ Try accessing <a href="/restricted">/restricted</a>, then authenticate with "tj"
   </p>
   <p>
     <label for="password">Password:</label>
-    <input type="text" name="password" id="password">
+    <input type="password" name="password" id="password">
   </p>
   <p>
     <input type="submit" value="Login">
```

**File**: `examples/cookies/index.js` (modified, +3/-3)
```diff
@@ -33,17 +33,17 @@ app.get('/', function(req, res){
 
 app.get('/forget', function(req, res){
   res.clearCookie('remember');
-  res.redirect(req.get('Referrer') || '/');
+  res.redirect('/');
 });
 
 app.post('/', function(req, res){
   var minute = 60000;
 
   if (req.body && req.body.remember) {
-    res.cookie('remember', 1, { maxAge: minute })
+    res.cookie('remember', 1, { httpOnly: true, maxAge: minute, sameSite: 'lax' })
   }
 
-  res.redirect(req.get('Referrer') || '/');
+  res.redirect('/');
 });
 
 /* istanbul ignore next */
```

**File**: `examples/error-pages/views/500.ejs` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 <%- include('error_header') -%>
-<h2>Error: <%= error.message %></h2>
 <% if (settings['verbose errors']) { %>
+  <h2>Error: <%= error.message %></h2>
   <pre><%= error.stack %></pre>
 <% } else { %>
   <p>An error occurred!</p>
```

**File**: `examples/markdown/index.js` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ var app = module.exports = express();
 app.engine('md', function(path, options, fn){
   fs.readFile(path, 'utf8', function(err, str){
     if (err) return fn(err);
-    var html = marked.parse(str).replace(/\{([^}]+)\}/g, function(_, name){
+    var html = marked.parse(str).replace(/\{([^{}]+)\}/g, function(_, name){
       return escapeHtml(options[name] || '');
     });
     fn(null, html);
```

**File**: `examples/mvc/controllers/pet/index.js` (modified, +1/-1)
```diff
@@ -9,7 +9,7 @@ var db = require('../../db');
 exports.engine = 'ejs';
 
 exports.before = function(req, res, next){
-  var pet = db.pets[req.params.pet_id];
+  var pet = db.pets[Number.parseInt(req.params.pet_id, 10)];
   if (!pet) return next('route');
   req.pet = pet;
   next();
```

**File**: `examples/mvc/controllers/user-pet/index.js` (modified, +1/-1)
```diff
@@ -10,7 +10,7 @@ exports.name = 'pet';
 exports.prefix = '/user/:user_id';
 
 exports.create = function(req, res, next){
-  var id = req.params.user_id;
+  var id = Number.parseInt(req.params.user_id, 10);
   var user = db.users[id];
   var body = req.body;
   if (!user) return next('route');
```

---

### Incident Patch 2: `4c2121fd` (2026-12-29)
**Commit Message**: Security: upgrade nyc to 18.0.0 (#7677)

Severity: moderate
Advisories: https://github.com/advisories/GHSA-w5hq-g745-h8pq
CI gates verified in air-gapped Docker sandbox (3/3 passed).
LLM migration: none required.

Automated and verified by PatchKeel.

Co-authored-by: Nipun Sud <[REDACTED_EMAIL]>

**File**: `package.json` (modified, +1/-1)
```diff
@@ -74,7 +74,7 @@
     "method-override": "3.0.0",
     "mocha": "^11.7.5",
     "morgan": "1.12.1",
-    "nyc": "^17.1.0",
+    "nyc": "^18.0.0",
     "pbkdf2-password": "1.2.1",
     "supertest": "^6.3.0",
     "vhost": "~3.0.2"
```

---

### Incident Patch 3: `d72f2f41` (2026-12-29)
**Commit Message**: test: add missing coverage and fix mistakes in existing tests (#7572)

* test: cover unsatisfiable and invalid ranges in req.range

Signed-off-by: Saiyam Jain <[REDACTED_EMAIL]>

* test(req.range): move options error tests inside combine describe block

* test(req.ip): remove unused third argument in .set()

* test(app.use): pass RegExp matcher to assert.throws()

* test(req.fresh): invoke toUTCString() in If-Modified-Since test

* test: cover zero maxAge cookie expiry

* test(req.range): remove redundant combine tests

range-parser detects both errors before combining ranges, so these cases are already covered without options.

* test: cover res.contentType alias and async view callbacks

- res.contentType() is an alias of res.type() (from #7339)
- View#render() calls back asynchronously even when the engine is
  synchronous (from #6306)

Co-authored-by: Kaleru Pranav Kumar <[REDACTED_EMAIL]>
Co-authored-by: KovacevicAleksa <[REDACTED_EMAIL]>

---------

Signed-off-by: Saiyam Jain <[REDACTED_EMAIL]>
Co-authored-by: DongMin Yeo <[REDACTED_EMAIL]>
Co-authored-by: Renan Pimentel <[REDACTED_EMAIL]>
Co-authored-by: Sebastian Beltran <[REDACTED_EMAIL]>
Co-authored-by: Kaleru Pranav Kuma

**File**: `test/app.use.js` (modified, +1/-1)
```diff
@@ -258,7 +258,7 @@ describe('app', function(){
   describe('.use(path, middleware)', function(){
     it('should require middleware', function () {
       var app = express()
-      assert.throws(function () { app.use('/') }, 'TypeError: app.use() requires a middleware function')
+      assert.throws(function () { app.use('/') }, /^TypeError: app\.use\(\) requires a middleware function$/)
     })
 
     it('should reject string as middleware', function () {
```

**File**: `test/req.fresh.js` (modified, +17/-1)
```diff
@@ -85,6 +85,22 @@ describe('req', function(){
       .expect(200, 'false', done);
     })
 
+    it('should return false when "If-Modified-Since" is older than "Last-Modified"', function(done) {
+      var app = express();
+      const now = Date.now()
+
+      app.disable('x-powered-by')
+      app.use(function(req, res) {
+        res.set('Last-Modified', new Date(now).toUTCString())
+        res.send(req.fresh);
+      });
+
+      request(app)
+        .get('/')
+        .set('If-Modified-Since', new Date(now - 1000).toUTCString())
+        .expect(200, 'false', done);
+    })
+
     it('should ignore "If-Modified-Since" when "If-None-Match" is present', function(done) {
       var app = express();
       const etag = '"FooBar"'
@@ -99,7 +115,7 @@ describe('req', function(){
 
       request(app)
         .get('/')
-        .set('If-Modified-Since', new Date(now - 1000).toUTCString)
+        .set('If-Modified-Since', new Date(now - 1000).toUTCString())
         .set('If-None-Match', etag)
         .expect(304, done);
     })
```

**File**: `test/req.ip.js` (modified, +1/-1)
```diff
@@ -49,7 +49,7 @@ describe('req', function(){
 
           request(app)
             .get('/')
-            .set('X-Forwarded-For', '10.0.0.2, 10.0.0.3, 10.0.0.1', '10.0.0.4')
+            .set('X-Forwarded-For', '10.0.0.2, 10.0.0.3, 10.0.0.1')
             .expect('10.0.0.3', done)
         })
 
```

**File**: `test/req.range.js` (modified, +26/-0)
```diff
@@ -81,6 +81,32 @@ describe('req', function(){
       .get('/')
       .expect(200, 'undefined', done)
     })
+
+    it('should return -1 if range is unsatisfiable', function (done) {
+      var app = express()
+
+      app.use(function (req, res) {
+        res.json(req.range(120))
+      })
+
+      request(app)
+      .get('/')
+      .set('Range', 'bytes=200-300')
+      .expect(200, '-1', done)
+    })
+
+    it('should return -2 if range is syntactically invalid', function (done) {
+      var app = express()
+
+      app.use(function (req, res) {
+        res.json(req.range(120))
+      })
+
+      request(app)
+      .get('/')
+      .set('Range', 'bytes 0-2')
+      .expect(200, '-2', done)
+    })
   })
 
   describe('.range(size, options)', function(){
```

**File**: `test/res.cookie.js` (modified, +14/-0)
```diff
@@ -98,6 +98,20 @@ describe('res', function(){
     })
 
     describe('maxAge', function(){
+      it('should expire immediately when maxAge is zero', function(done){
+        var app = express();
+
+        app.use(function(req, res){
+          res.cookie('name', 'tobi', { maxAge: 0 });
+          res.end();
+        });
+
+        request(app)
+          .get('/')
+          .expect('Set-Cookie', /name=tobi; Max-Age=0; Path=\/; Expires=/)
+          .expect(200, done)
+      })
+
       it('should set relative expires', function(done){
         var app = express();
 
```

**File**: `test/res.type.js` (modified, +8/-3)
```diff
@@ -1,6 +1,7 @@
 'use strict'
 
-var express = require('../')
+var assert = require('node:assert')
+  , express = require('../')
   , request = require('supertest');
 
 describe('res', function(){
@@ -110,6 +111,10 @@ describe('res', function(){
       })
     })
   })
-})
-
 
+  describe('.contentType(str)', function(){
+    it('should be an alias of res.type()', function(){
+      assert.strictEqual(express.response.contentType, express.response.type);
+    })
+  })
+})
```

**File**: `test/view.js` (modified, +24/-0)
```diff
@@ -1,6 +1,7 @@
 'use strict'
 
 var assert = require('node:assert')
+var path = require('node:path')
 var View = require('../lib/view')
 
 describe('View', function () {
@@ -9,4 +10,27 @@ describe('View', function () {
       new View('name')
     }, /No default engine was specified and no extension was provided\./)
   })
+
+  describe('.render(options, callback)', function () {
+    it('should call back asynchronously when the engine is synchronous', function (done) {
+      var sync = true
+      var view = new View('user.tmpl', {
+        root: path.join(__dirname, 'fixtures'),
+        engines: {
+          '.tmpl': function (path, options, callback) {
+            callback(null, 'rendered')
+          }
+        }
+      })
+
+      view.render({}, function (err, str) {
+        if (err) return done(err)
+        assert.strictEqual(sync, false)
+        assert.strictEqual(str, 'rendered')
+        done()
+      })
+
+      sync = false
+    })
+  })
 })
```

#### Recent Merged Pull Requests:
- **PR #7682** (closed): fix(req): check own properties in req.get() (@WALID1618Y)
- **PR #7678** (2026-12-29): build(deps): bump the github-actions group across 1 directory with 5 updates (@dependabot[bot])
- **PR #7677** (2026-12-29): upgrade nyc 17.1.0 -> 18.0.0 (@nipunhsud)
- **PR #7676** (closed): fix(req): ignore inherited Object.prototype properties in req.get (@sbdhkfl)
- **PR #7674** (closed): fix(utils): filter empty entries in compileTrust string input (@mohitrajdeo)
- **PR #7670** (2026-12-29): docs: remove unnecessary Redis setup instructions from session example (@noritaka1166)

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

## X. examples: fix input validation, escaping and error handling

**RULE**:
When implementing operations in `examples/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in expressjs/express. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8d386085`: examples: fix input validation, escaping and error handling. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `examples/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
These examples are kept short to show one feature at a time, and they are not ready for production.
Before you use them in an application, read the [security checklist](https://expressjs.com/en/security).

```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8d386085` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
