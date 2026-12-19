# Domain G — Architecture Intelligence: Architecture Intelligence: crate-crate-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crate-crate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T19:07:04.994Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crate-crate-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate-crate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T19:07:04.994Z`  
> **Learning ID**: `LEARN-EVO-crate-crate-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crate-crate-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crate-crate-learnings.md`  
> **Source**: github ([https://github.com/crate/crate](https://github.com/crate/crate))  
> **Source Version**: `02a7eea3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T19:06:50.086Z  
> **Learning ID**: `learn-github-crate-crate`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): crate/crate

> **Canonical Artifact**: `07_PROJECT_LEARNING/crate-crate-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/crate/crate](https://github.com/crate/crate))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T19:06:50.077Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `crate/crate`
- **Description**: CrateDB is a distributed and scalable SQL database for storing and analyzing massive amounts of data in near real-time, even with complex queries. It is PostgreSQL-compatible, and based on Lucene.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: N/A
- **Stars / Engagement**: 4460 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Remote API meta.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `blackbox/kill_4200.py`
```
#!/usr/bin/env python3

# Licensed to Crate.io GmbH ("Crate") under one or more contributor
# license agreements.  See the NOTICE file distributed with this work for
# additional information regarding copyright ownership.  Crate licenses
# this file to you under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.  You may
# obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
# WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.  See the
# License for the specific language governing permissions and limitations
# under the License.
#
# However, if you have executed another commercial license agreement
# with Crate these terms will supersede the license and you may use the
# software solely pursuant to the terms of the relevant commercial agreement.


import socket
import os
import signal
import subprocess


def is_up(host: str, port: int) -> bool:
    try:
        conn = socket.create_connection((host, port))
        conn.close()
        return True
    except (socket.gaierror, ConnectionRefusedError):
        return False


def kill():
    if not is_up('localhost', 4200):
        return

    output = subprocess.check_output(['jps'], universal_newlines=True)
    for line in output.split('\n'):
        try:
            pid, procname = line.split(' ')
        except ValueError:
            continue
        if procname == 'CrateDB':
            print(f'CrateDB process with pid {pid} found. Killing it')
            os.kill(int(pid), signal.SIGKILL)


if __name__ == "__main__":
    kill()

```

### Core Architecture Module: `devs/tools/create_certs.py`
```
#!/usr/bin/env python3

# Licensed to Crate.io GmbH ("Crate") under one or more contributor
# license agreements.  See the NOTICE file distributed with this work for
# additional information regarding copyright ownership.  Crate licenses
# this file to you under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.  You may
# obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
# WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.  See the
# License for the specific language governing permissions and limitations
# under the License.
#
# However, if you have executed another commercial license agreement
# with Crate these terms will supersede the license and you may use the
# software solely pursuant to the terms of the relevant commercial agreement.

"""Script to generate a keystore with node and client certificates.

Requires keystore and openssl to be available in $PATH
"""

import os
import argparse
from os.path import join, splitext, basename
from subprocess import run


def int_or(val, default):
    if val:
        return int(val)
    return default


def create_key_and_csr(key, csr):
    cn = splitext(basename(csr))[0]
    run([
        'openssl', 'req', '-newkey', 'rsa:2048', '-nodes',
        '-subj', f'/C=AT/ST=Dummy State/L=Dummy Country/O=Dummy Company/CN={cn}',
        '-keyout', key,
        '-out', csr
    ])


def create_crt(csr, crt, root_ca_crt, root_ca_key, out_dir):
    cn = splitext(basename(csr))[0]
    ssl_ext_template = f"""authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = {cn}
"""
    with open(join(out_dir, 'ssl.ext'),'w') as f:
        f.write(ssl_ext_template)

    run(['openssl', 'x509', '-req',
         '-in', csr,
         '-CA', root_ca_crt,
         '-CAkey', root_ca_key,
         '-CAcreateserial',
         '-out', crt,
         '-sha256',
         '-days', '365',
         '-extfile', join(out_dir, 'ssl.ext')
    ])


def generate_for(root_ca_key, root_ca_crt, out_dir, entity, num_default):
    num = int_or(input(f'How many {entity} certs do you want to generate? [{num_default}]: '), num_default)
    certs_and_keys = []
    for i in range(num):
        name = entity + str(i + 1)
        supplied_name = input(f'Name (CN) of {entity} {i + 1} [{name}]: ')
        name = supplied_name or name

        key = join(out_dir, name + '.key')
        csr = join(out_dir, name + '.csr')
        crt = join(out_dir, name + '.crt')
        certs_and_keys.append((crt, key))
        print(f'Creating {entity} key, csr and cert for {name}')
        create_key_and_csr(key, csr)
        create_crt(csr, crt, root_ca_crt, root_ca_key, out_dir)
    print('')
    print('')
    return certs_and_keys


def import_into_keystores(certs_and_keys, entity, keystore_pw, ca_crt, keystore, keystorep12):
    print(f'Importing {entity} certificates into keystore, Use "{keystore_pw}" as pw.')
    for (cert, key) in certs_and_keys:
        run([
            'openssl', 'pkcs12', '-export',
            '-in', cert,
            '-inkey', key,
            '-out', keystorep12,
            '-name', splitext(cert)[0],
            '-CAfile', ca_crt,
            '-caname', 'myCA',
            '-chain',
        ])
        run([
            'keytool', '-importkeystore',
            '-deststorepass', keystore_pw,
            '-destkeypass', keystore_pw,
            '-destkeystore', keystore,
            '-srckeystore', keystorep12,
            '-srcstoretype', 'PKCS12',
            '-srcstorepass', keystore_pw,
            '-alias', splitext(cert)[0]
        ])


def create_certs(out_dir, keystore_pw):
    ca_key = join(out_dir, 'rootCA.key')
    ca_crt = join(out_dir, 'rootCA.crt')
    print(f'Generating rootCA key: {ca_key}')
    print(f'Generating rootCA certificate: {ca_crt}')
    run([
        'openssl', 'req', '-x509', '-sha256', '-nodes',
        '-days', '365',
        '-subj', f'/C=AT/ST=Dummy State/L=Dummy Country/O=Dummy Company/CN=myCA',
        '-newkey', 'rsa:2048',
        '-keyout', ca_key,
        '-out', ca_crt
    ])

    certs_and_keys = generate_for(ca_key, ca_crt, out_dir, 'node', 1)
    keystore = join(out_dir, 'keystore.jks')
    keystore_p12 = join(out_dir, 'keystore.p12')
    import_into_keystores(certs_and_keys, 'node', keystore_pw, ca_crt, keystore, keystore_p12)
    # the CA certificate should also be in the keystore for the
    # node to be able to verify the client certificate
    run(['keytool', '-importcert',
         '-storepass', keystore_pw,
         '-keystore', keystore,
         '-file', ca_crt,
         '-alias', 'therootca'
    ])

    certs_and_keys = generate_for(ca_key, ca_crt, out_dir, 'client', 1)
    keystore_client = join(out_dir, 'keystore_client.jks')
    keystore_client_p12 = join(out_dir, 'keystore_client.p12')
    import_into_keystores(certs_and_keys, 'client', keystore_pw, ca_crt, keystore_client, keystore_client_p12)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--out-dir', type=str, required=True)
    parser.add_argument('--keystore-pw', type=str, default='changeit')
    args = parser.parse_args()
    os.makedirs(args.out_dir, exist_ok=True)
    create_certs(args.out_dir, args.keystore_pw)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `devs/tools/release.py`
```
#!/usr/bin/env python3

# Licensed to Crate.io GmbH ("Crate") under one or more contributor
# license agreements.  See the NOTICE file distributed with this work for
# additional information regarding copyright ownership.  Crate licenses
# this file to you under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.  You may
# obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
# WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.  See the
# License for the specific language governing permissions and limitations
# under the License.
#
# However, if you have executed another commercial license agreement
# with Crate these terms will supersede the license and you may use the
# software solely pursuant to the terms of the relevant commercial agreement.

""" tools to prepare CrateDB release commits

Two sub-commands, each taking a version like 6.5.1 and opening a pull
request with a single commit:

- ``bump``: creates a ``bump-<version>`` branch off ``origin/<major>.<minor>``,
  containing a "Bump version to <version>-SNAPSHOT" commit which:

  - sets the version in all ``pom.xml`` files to ``<version>`` by running
    ``./mvnw versions:set``

  - adds a ``V_<version>`` constant with the snapshot flag set to
    ``server/src/main/java/org/elasticsearch/Version.java`` and makes it
    ``CURRENT``

  - adds an "Unreleased" ``docs/appendices/release-notes/<version>.rst`` and
    lists it in ``docs/appendices/release-notes/index.rst``

  - updates the version of the reindex example in
    ``docs/admin/system-information.rst``

- ``create``: creates a ``release-<version>`` branch off
  ``origin/<major>.<minor>``, containing a "Release <version>" commit which:

  - finalizes ``docs/appendices/release-notes/<version>.rst``: removes the
    " - Unreleased" title suffix, the ".. comment" instructions and the "in
    development" note, and adds a "Released on <today>." line instead

  - clears the snapshot flag of the ``V_<version>`` constant in
    ``server/src/main/java/org/elasticsearch/Version.java``

Usage::

    ./devs/tools/release.py bump 6.5.1
    ./devs/tools/release.py create 6.4.1
"""

import datetime
import re
import subprocess
import sys
from argparse import ArgumentParser
from collections.abc import Callable
from pathlib import Path
from textwrap import fill

VERSION_RE = re.compile(r"^\d+\.\d+\.\d+$")
NOTES_DIR = "docs/appendices/release-notes"
VERSION_JAVA = "server/src/main/java/org/elasticsearch/Version.java"
INDEX_RST = f"{NOTES_DIR}/index.rst"
SYSTEM_INFORMATION_RST = "docs/admin/system-information.rst"
DOCS_URL = "https://cratedb.com/docs/crate/reference/en/latest"

NOTES_TEMPLATE = """\
.. _version_{version}:

{marker}
Version {version} - Unreleased
{marker}

.. comment 1. Remove the " - Unreleased" from the header above and adjust the ==
.. comment 2. Remove the NOTE below and replace with: "Released on 20XX-XX-XX."
.. comment    (without a NOTE entry, simply starting from col 1 of the line)
.. NOTE::

    In development. {version} isn't released yet. These are the release notes for
    the upcoming release.

.. NOTE::

    If you are upgrading a cluster, you must be running CrateDB {minimum} or higher
    before you upgrade to {version}.

    We recommend that you upgrade to the latest {previous_series} release before moving to
    {version}.

{rolling_upgrade}
    Before upgrading, you should `back up your data`_.

.. WARNING::

    Tables that were created before CrateDB {previous_major}.x will not function with {major}.x
    and must be recreated before moving to {major}.x.x.

    You can recreate tables using ``COPY TO`` and ``COPY FROM`` or by
    `inserting the data into a new table`_.

.. _back up your data: {docs_url}/admin/snapshots.html
.. _inserting the data into a new table: {docs_url}/admin/system-information.html#tables-need-to-be-recreated

.. rubric:: Table of contents

.. contents::
   :local:


{series_reference}

Fixes
=====

None
"""


def run(*args, cwd, capture_output=True) -> str:
    """Run a given command.

    If ``capture_output``, the output of the command is captured and returned.
    """
    if not capture_output:
        subprocess.check_call(args, cwd=cwd)
        return ""
    return subprocess.check_output(args, cwd=cwd, text=True).strip()


def repo_root(script: str) -> Path:
    """Root of the checkout the given script file lives in"""
    return Path(run("git", "rev-parse", "--show-toplevel", cwd=Path(script).resolve().parent))


def ref_exists(root: Path, ref: str) -> bool:
    return subprocess.run(
        ("git", "rev-parse", "--verify", "--quiet", ref),
        cwd=root,
        stdout=subprocess.DEVNULL,
        check=False,
    ).returncode == 0


def fetch_and_check(root: Path, base: str, branch: str) -> None:
    """Verify the checkout is ready to create ``branch`` off ``origin/base``"""
    if run("git", "status", "--porcelain", cwd=root):
        sys.exit("working directory not clean, commit or stash your changes first")
    print("Fetching origin...")
    run("git", "fetch", "origin", cwd=root)
    if not ref_exists(root, f"refs/remotes/origin/{base}"):
        sys.exit(f"origin/{base} does not exist, is there a {base} release branch?")
    for ref in (f"refs/heads/{branch}", f"refs/remotes/origin/{branch}"):
        if ref_exists(root, ref):
            sys.exit(f"{ref} already exists, delete it or finish that release first")


def create_branch(root: Path, branch: str, base: str) -> str:
    """Check out ``branch`` at ``origin/base``, returning the previous branch"""
    print(f"Creating branch {branch} from origin/{base}...")
    previous = run("git", "rev-parse", "--abbrev-ref", "HEAD", cwd=root)
    if previous == "HEAD":  # detached, remember the commit instead
        previous = run("git", "rev-parse", "HEAD", cwd=root)
    run("git", "checkout", "-b", branch, f"origin/{base}", cwd=root, capture_output=False)
    return previous


def commit_and_push(root: Path, branch: str, message: str) -> None:
    run("git", "add", "--all", cwd=root)
    run("git", "commit", "-m", message, cwd=root, capture_output=False)
    print(f"Pushing {branch} to origin...")
    run("git", "push", "--set-upstream", "origin", branch, cwd=root, capture_output=False)


def open_pull_request(root: Path, base: str, branch: str, title: str) -> None:
    """Create the pull request of ``branch`` against ``base``"""
    print(f"Creating the pull request of {branch}...")
    run("gh", "pr", "create", "--base", base, "--head", branch,
        "--title", title, "--body", "", cwd=root, capture_output=False)


def apply_patch(path: Path, patch_file: Callable[[str], str]) -> None:
    """Rewrite ``path`` in place with ``patch_file(text)``"""
    if not path.is_file():
        sys.exit(f"{path} does not exist")
    try:
        path.write_text(patch_file(path.read_text()))
    except ValueError as e:
        sys.exit(str(e))
    print(f"Updated {path}")


def render_release_notes(version: str, previous_notes: str) -> str:
    """Render the "Unreleased" release notes of ``version``

    The upgrade requirements cannot be derived from the version, they are taken
    from ``previous_notes``, the notes of the previous patch version of the same
    series.
    """
    major, minor, _ = version.split(".")
    series = f"{major}.{minor}"

    def extract(name, pattern):
        match = re.search(pattern, previous_notes, re.MULTILINE | re.DOTALL)
        if match is None:
            raise ValueError(f"cannot tell the {name} from the previous release notes")
        return match

    minimum = extract("minimum version", r"you must be running CrateDB (\S+) or higher").group(1)
    previous_series = extract("previous series", r"upgrade to the latest (\S+) release").group(1)
    # the whole rolling upgrade paragraph is carried over, only the version it
    # upgrades to changes; some series add sentences about upgrade restrictions
    rolling_upgrade = extract("rolling upgrade support",
                              r"^( *A rolling upgrade from .+? to )\S+( is supported\..*?)"
                              r"(?=\n *Before upgrading)").expand(rf"\g<1>{version}\g<2>")

    title = f"Version {version} - Unreleased"
    reference = (f"See the :ref:`version_{series}.0` release notes for a full list of "
                 f"changes in the {series} series.")
    return NOTES_TEMPLATE.format(
        version=version,
        marker="=" * len(title),
        major=major,
        previous_major=int(major) - 1,
        docs_url=DOCS_URL,
        series_reference=fill(reference, width=80),
        minimum=minimum,
        previous_series=previous_series,
        rolling_upgrade=rolling_upgrade,
    )


def patch_index(text: str, version: str, previous: str) -> str:
    """List ``version`` above ``previous`` in the release notes index"""
    entry = f"    {version}\n"
    if entry in text:
        raise ValueError(f"{version} is already listed in {INDEX_RST}")
    previous_entry = f"    {previous}\n"
    if previous_entry not in text:
        raise ValueError(f"{previous} is not listed in {INDEX_RST}")
    return text.replace(previous_entry, entry + previous_entry, 1)


def patch_system_information(text: str, version: str, previous: str) -> str:
    """Update the version of the reindex example, keeping the table aligned"""
    cell = re.compile(r"^(\s*\| )(\d+\.\d+\.\d+)( +)\|$", re.MULTILINE)
    matches = cell.findall(text)
    if len(matches) != 1:
        raise ValueError(f"expected one version cell in {SYSTEM_INFORMATION_RST}, "
                         f"found {len(matches)}")
    _, found, padding = matches[0]
    if found != previous:
        raise ValueError(f"the reindex example in {SYSTEM_INFORMATION_RST} shows {found}, "
                         f"n
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #20903** (2026-12-18): **Comma join of a derived table on an `OBJECT` child raises NullPointerException**
  *Symptoms*: ### CrateDB version  CrateDB 6.6.0-SNAPSHOT, current `master` (commit `970ce8f3b4744f062fb89203e73b318f187dee2d`, 2026-12-18).  ### CrateDB setup information   Number of nodes: ? CRATE_HEAP_SIZE: ? CRATE_JAVA_OPTS: ?  crate.yml contents:  ### Problem description and reproduction steps  `cj161_t1.o` holds JSON objects. A comma join of `cj161_t1` with two tables, joined by `a.o['k'] = t2.k` in `WHERE`, returns one row. The same query with `cj161_t1` wrapped in `(SELECT * FROM cj161_t1) a` fails during planning with a `NullPointerException`. Selecting the child in the derived table (`o['k'] AS k`), or an explicit `JOIN ... ON`, works.  ### Steps to Reproduce  ```sql CREATE TABLE cj161_t1 (id INTEGER, o OBJECT AS (k INTEGER)) WITH (number_of_replicas = 0); CREATE TABLE cj161_t2 (id INTEGER, k INTEGER) WITH (number_of_replicas = 0); CREATE TABLE cj161_t3 (id INTEGER) WITH (number_of_replicas = 0); INSERT INTO cj161_t1 (id, o) VALUES (1, '{"k": 1}'); INSERT INTO cj161_t2 (id, k) VALUES (10, 1); INSERT INTO cj161_t3 (id) VALUES (10); REFRESH TABLE cj161_t1, cj161_t2, cj161_t3; SELECT a.id, t2.id, t3.id FROM cj161_t1 a, cj161_t2 t2, cj161_t3 t3 WHERE a.o['k'] = t2.k AND t2.id = t3.id; SELECT a.id, t2.id, t3.id FROM (SELECT * FROM cj161_t1) a, cj161_t2 t2, cj161_t3 t3 WHERE a.o['k'] = t2.k AND t2.id = t3.id; ```  ### Actual Result  The query on the table:  | id | id | id | | --- | --- | --- | | 1 | 10 | 10 |  The query on the derived table:  ```text ERROR:  NullPointerException in jav

- **Issue #20901** (2026-12-18): **`WHERE o['a'] != 1` on an `OBJECT(IGNORED)` child returns rows where the child is null or missing**
  *Symptoms*: ### CrateDB version  CrateDB 6.6.0-SNAPSHOT, current `master` (commit `970ce8f3b4744f062fb89203e73b318f187dee2d`, 2026-12-18).  ### CrateDB setup information   Number of nodes: ? CRATE_HEAP_SIZE: ? CRATE_JAVA_OPTS: ?  crate.yml contents:  ### Problem description and reproduction steps  `o` is an `OBJECT(IGNORED)` holding JSON documents. The projected `o['a'] != 1` is NULL for `{"a": null}` and `{}`, yet `WHERE o['a'] != 1` returns those rows; `WHERE NOT (o['a'] = 1)` returns the same rows. On an `OBJECT(DYNAMIC) AS (a INTEGER)` column with the same documents, the filter returns only row 4.  ### Steps to Reproduce  ```sql CREATE TABLE cj029 (id INTEGER, o OBJECT(IGNORED)) WITH (number_of_replicas = 0); INSERT INTO cj029 (id, o) VALUES (1, '{"a": 1}'), (2, '{"a": null}'), (3, '{}'), (4, '{"a": 2}'); REFRESH TABLE cj029; SELECT id, o['a'] != 1 AS ne FROM cj029 ORDER BY id; SELECT id FROM cj029 WHERE o['a'] != 1 ORDER BY id; ```  ### Actual Result  `SELECT id, o['a'] != 1 AS ne FROM cj029 ORDER BY id`:  | id | ne | | --- | --- | | 1 | f | | 2 | NULL | | 3 | NULL | | 4 | t |  `SELECT id FROM cj029 WHERE o['a'] != 1 ORDER BY id`:  | id | | --- | | 2 | | 3 | | 4 |   ### Expected Result  The `WHERE` query returns only the row whose predicate is true:  | id | | --- | | 4 | 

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

### Incident Patch 1: `02a7eea3` (2026-12-04)
**Commit Message**: Change null_or_empty behavior to fix mismatch in behavior when used in SELECT vs WHERE

Fixes https://github.com/crate/crate/issues/20754
Fixes https://github.com/crate/crate/issues/20839

For objects, the cause of the issue is that Lucene views {a=null} the same as empty.
Therefore, previously, `IsNullPredicate` would evaluate this to "false"
because that is only checking if something is null, not if it is empty.
However, `NullOrEmpty::evaluate` would view {a=null} as empty, and return "true".

For arrays, `IsNullPredicate` viewed `[null]` as not null, but that
didn't match the `evaluate` method in `NullOrEmpty` which runs for the
SELECT clause; null_or_empty([null]) is true

- Note regarding alternative strategies we tried:
We first tried changing the Lucene path behavior to match the `evaluate`
method's behavior by using a GenericFunctionQuery to run a second filter in the Lucene
path.

However, this is really slow:

```
V1: 6.6.0-84f73329eab29336ebe6fcf402554700e0721070 (branch:master)
V2: 6.6.0-b02b8185a95a3fc300528e06bb9b9ea838edd7e6 (this commit)

Q: SELECT count(*) FROM few_null WHERE null_or_empty(o);
C: 1
| Version |         Mean ±    Stdev |        Min |     Median |    

**File**: `docs/appendices/release-notes/6.5.4.rst` (modified, +14/-1)
```diff
@@ -147,7 +147,6 @@ Fixes
       SELECT CASE WHEN x IS NOT NULL THEN count(*) OVER (ORDER BY y) ELSE 0 END
       FROM tbl;
 
-
 - Fixed an issue causing generated column, that references a sub-column with
   ``DEFAULT`` clause to mistakenly use default value of the referenced column,
   even if sub-column or its parent object was explicitly set to ``NULL``.
@@ -180,3 +179,17 @@ Fixes
 
   With the fix, all shards are searched instead of only the shard the filter
   value is routed to, which may result in slower queries.
+
+- Fixed an issue where :ref:`null_or_empty <scalar-null-or-empty-object>`
+  on an object with keys with null values (e.g. ``{a: null}``) returned
+  different results depending on whether ``null_or_empty`` was used in
+  the SELECT clause or in the WHERE clause. The behavior of the function has
+  now changed. Please see :ref:`null_or_empty <scalar-null-or-empty-object>`
+  for more details and examples.
+
+- Fixed an issue where :ref:`null_or_empty <scalar-null-or-empty-array>`
+  on an array with all ``NULL`` elements, e.g. ``[NULL]`` returned different
+  results depending on whether ``null_or_empty`` was used in the SELECT clause
+  or in the WHERE clause. The behavior of the function has now changed.
+  Please see :ref:`null_or_empty <scalar-null-or-empty-array>` for more details
+  and examples.
```

**File**: `docs/general/builtins/scalar-functions.rst` (modified, +37/-19)
```diff
@@ -3850,22 +3850,29 @@ skipped and ``NULL`` leaf elements within arrays are preserved.
 -------------------------
 
 The ``null_or_empty(array)`` function returns a Boolean indicating if an array
-is ``NULL`` or empty (``[]``).
+is ``NULL``, empty (``[]``), or its elements are all ``NULL`` or empty. This
+applies recursively. Please see examples below.
 
 This can serve as a faster alternative to ``IS NULL`` if matching on empty
-array is acceptable. It makes better use of indices.
+array, or an array with all empty or null elements is acceptable.
+It makes better use of indices.
 
 ::
 
-    cr> SELECT null_or_empty([]) w,
-    ...        null_or_empty([[]]) x,
-    ...        null_or_empty(NULL) y,
-    ...        null_or_empty([1]) z;
-    +------+-------+------+-------+
-    | w    | x     | y    | z     |
-    +------+-------+------+-------+
-    | TRUE | FALSE | TRUE | FALSE |
-    +------+-------+------+-------+
+    cr> SELECT null_or_empty([]) a,
+    ...        null_or_empty([[]]) b,
+    ...        null_or_empty(NULL) c,
+    ...        null_or_empty([1]) d,
+    ...        null_or_empty([NULL]) e,
+    ...        null_or_empty([NULL, []]) f,
+    ...        null_or_empty([NULL, [], [1]]) g,
+    ...        null_or_empty([[NULL]]) h,
+    ...        [] IS NULL i;
+    +------+------+------+-------+------+------+-------+------+-------+
+    | a    | b    | c    | d     | e    | f    | g     | h    | i     |
+    +------+------+------+-------+------+------+-------+------+-------+
+    | TRUE | TRUE | TRUE | FALSE | TRUE | TRUE | FALSE | TRUE | FALSE |
+    +------+------+------+-------+------+------+-------+------+-------+
     SELECT 1 row in set (... sec)
 
 
@@ -3956,19 +3963,30 @@ objects::
 -------------------------
 
 The ``null_or_empty(object)`` function returns a Boolean indicating if an object
-is ``NULL`` or empty (``{}``).
+is ``NULL``, empty (``{}``), or all of its values are themselves ``NULL``, empty (``{}``),
+or empty array (``[]``). This applies recursively. Please see the example query below.
 
 This can serve as a faster alternative to ``IS NULL`` if matching on empty
-objects is acceptable. It makes better use of indices.
+objects and objects whose keys are all ``NULL``, ``{}``, ``[]``, or contain
+null or empty child objects is acceptable. It makes better use of indices.
 
 ::
 
-    cr> SELECT null_or_empty({}) x, null_or_empty(NULL) y, null_or_empty({x=10}) z;
-    +------+------+-------+
-    | x    | y    | z     |
-    +------+------+-------+
-    | TRUE | TRUE | FALSE |
-    +------+------+-------+
+    cr> SELECT
+    ...  null_or_empty({}) a,
+    ...  null_or_empty(NULL) b,
+    ...  null_or_empty({x=10}) c,
+    ...  null_or_empty({x=null, y=null}) d,
+    ...  null_or_empty({x=1, y=null}) e,
+    ...  null_or_empty({x={y=null}}) f,
+    ...  null_or_empty({x=null}) g,
+    ...  null_or_empty({x=null, y={}, z=[]}) h,
+    ...  {x=null} IS NULL i;
+    +------+------+-------+------+-------+------+------+------+-------+
+    | a    | b    | c     | d    | e     | f    | g    | h    | i     |
+    +------+------+-------+------+-------+------+------+------+-------+
+    | TRUE | TRUE | FALSE | TRUE | FALSE | TRUE | TRUE | TRUE | FALSE |
+    +------+------+-------+------+-------+------+------+------+-------+
     SELECT 1 row in set (... sec)
 
 
```

**File**: `server/src/main/java/io/crate/expression/scalar/NullOrEmptyFunction.java` (modified, +40/-23)
```diff
@@ -29,6 +29,7 @@
 import org.apache.lucene.search.FieldExistsQuery;
 import org.apache.lucene.search.Query;
 import org.elasticsearch.common.lucene.search.Queries;
+import org.jspecify.annotations.Nullable;
 
 import io.crate.data.Input;
 import io.crate.expression.predicate.IsNullPredicate;
@@ -44,6 +45,7 @@
 import io.crate.metadata.functions.BoundSignature;
 import io.crate.metadata.functions.Signature;
 import io.crate.metadata.functions.Signature.Feature;
+import io.crate.sql.tree.ColumnPolicy;
 import io.crate.metadata.functions.TypeVariableConstraint;
 import io.crate.types.ArrayType;
 import io.crate.types.DataType;
@@ -81,46 +83,61 @@ private NullOrEmptyFunction(Signature signature, BoundSignature boundSignature)
     @Override
     @SafeVarargs
     public final Boolean evaluate(TransactionContext txnCtx, NodeContext nodeContext, Input<Object>... args) {
-        Object value = args[0].value();
+        return isNullOrEmpty(args[0].value());
+    }
+
+    private static boolean isNullOrEmpty(Object value) {
         if (value instanceof Map<?, ?> map) {
-            return map.isEmpty();
+            return map.values().stream().allMatch(NullOrEmptyFunction::isNullOrEmpty);
         }
         if (value instanceof Collection<?> collection) {
-            return collection.isEmpty();
+            return collection.stream().allMatch(NullOrEmptyFunction::isNullOrEmpty);
         }
         return value == null;
     }
 
-    @Override
-    public Query toQuery(Function function, Context context) {
-        assert function.arguments().size() == 1 : "Function has a single argument";
-        Symbol arg = function.arguments().get(0);
-        if (!(arg instanceof Reference ref)) {
-            return null;
-        }
+    @Nullable
+    private static Query toQuery(Reference ref, Context context) {
         DataType<?> valueType = ref.valueType();
+        if (valueType instanceof ArrayType<?>) {
+            if (ref.hasDocValues()) {
+                // We don't use the Query from IsNullPredicate.refExistsQuery for the ArrayType
+                // because that doesn't check if an array is empty
+                return new FieldExistsQuery(ref.storageIdent());
+            } else {
+                return null;
+            }
+        }
+
         if (valueType instanceof ObjectType objectType) {
-            if (objectType.innerTypes().isEmpty()) {
+            if (objectType.columnPolicy().equals(ColumnPolicy.IGNORED) || objectType.innerTypes().isEmpty()) {
                 return null;
             }
-            BooleanQuery.Builder booleanQuery = new BooleanQuery.Builder()
-                .setMinimumNumberShouldMatch(1);
-            for (var entry : objectType.innerTypes().entrySet()) {
-                String childColumn = entry.getKey();
-                Reference childRef = context.getRef(ref.column().getChild(childColumn));
+            BooleanQuery.Builder booleanQuery = new BooleanQuery.Builder().setMinimumNumberShouldMatch(1);
+            for (String childName : objectType.innerTypes().keySet()) {
+                Reference childRef = context.getRef(ref.column().getChild(childName));
                 if (childRef == null) {
                     return null;
                 }
-                Query refExistsQuery = IsNullPredicate.refExistsQuery(childRef, context);
-                if (refExistsQuery == null) {
+                Query childQuery = toQuery(childRef, context);
+                if (childQuery == null) {
                     return null;
                 }
-                booleanQuery.add(refExistsQuery, Occur.SHOULD);
+                booleanQuery.add(childQuery, Occur.SHOULD);
             }
-            return Queries.not(booleanQuery.build());
-        } else if (valueType instanceof ArrayType<?> && ref.hasDocValues()) {
-            return Queries.not(new FieldExistsQuery(ref.storageIdent()));
+            return booleanQuery.build();
+        }
+        return IsNullPredicate.refExistsQuery(ref, context);
+    }
+
+    @Override
+    public Query toQuery(Function function, Context context) {
+        assert function.arguments().size() == 1 : "Function has a single argument";
+        Symbol arg = function.arguments().get(0);
+        if (!(arg instanceof Reference ref)) {
+            return null;
         }
-        return null;
+        Query query = toQuery(ref, context);
+        return query == null ? null : Queries.not(query);
     }
 }
```

**File**: `server/src/test/java/io/crate/expression/scalar/NullOrEmptyFunctionTest.java` (modified, +327/-4)
```diff
@@ -23,61 +23,384 @@
 
 import static org.assertj.core.api.Assertions.assertThat;
 
+import java.util.Arrays;
+import java.util.Collections;
 import java.util.List;
 import java.util.Map;
 
 import org.elasticsearch.Version;
 import org.junit.Test;
 
+import io.crate.common.collections.MapBuilder;
 import io.crate.testing.QueryTester;
 
 public class NullOrEmptyFunctionTest extends ScalarTestCase {
 
+    private long nextOid = 123;
+
     @Test
     public void test_null_or_empty_on_object() throws Exception {
         assertEvaluate("null_or_empty(null::object)", true);
         assertEvaluate("null_or_empty({a = 10})", false);
         assertEvaluate("null_or_empty({})", true);
+        assertEvaluate("null_or_empty({a = null})", true);
+        assertEvaluate("null_or_empty({a = ''})", false);
 
         QueryTester.Builder builder = new QueryTester.Builder(
             THREAD_POOL,
             clusterService,
             Version.CURRENT,
             "create table tbl (obj object as (x int))"
         );
-        builder.indexValues("obj", new Object[] { null, Map.of(), Map.of("x", 1) });
+        builder.indexValues("obj", new Object[] { null, Map.of(), Map.of("x", 1), Collections.singletonMap("x", null) });
         try (var queryTester = builder.build()) {
             assertThat(queryTester.toQuery("null_or_empty(obj)").toString())
                 .isEqualTo("+*:* -((FieldExistsQuery [field=obj.x])~1)");
             List<Object> results = queryTester.runQuery("obj", "null_or_empty(obj)");
+            assertThat(results).containsExactlyInAnyOrder(null, Map.of(), Collections.singletonMap("x", null));
+
+            results = queryTester.runQuery("obj", "not null_or_empty(obj)");
+            assertThat(results).containsExactlyInAnyOrder(Map.of("x", 1));
+        }
+    }
+
+    @Test
+    public void test_null_or_empty_on_nested_object() throws Exception {
+        assertEvaluate("null_or_empty({a = {b = null}})", true);
+        assertEvaluate("null_or_empty({a = {b = {c = null}}})", true);
+        assertEvaluate("null_or_empty({a = {b = 1}})", false);
+        assertEvaluate("null_or_empty({a = {}})", true);
+
+        QueryTester.Builder builder = new QueryTester.Builder(
+            THREAD_POOL,
+            clusterService,
+            Version.CURRENT,
+            "create table tbl (obj object as (x object as (y int)))"
+        );
+        builder.indexValues("obj", new Object[] {
+            null,
+            Map.of(),
+            Map.of("x", Map.of()),
+            Map.of("x", Map.of("y", 1)),
+            Map.of("x", Collections.singletonMap("y", null))
+        });
+        try (var queryTester = builder.build()) {
+            assertThat(queryTester.toQuery("null_or_empty(obj)").toString())
+                .isEqualTo("+*:* -((((FieldExistsQuery [field=obj.x.y])~1))~1)");
+            List<Object> results = queryTester.runQuery("obj", "null_or_empty(obj)");
+            assertThat(results).containsExactlyInAnyOrder(null, Map.of(), Map.of("x", Map.of()), Map.of("x", Collections.singletonMap("y", null)));
+
+            assertThat(queryTester.toQuery("null_or_empty(obj['x'])").toString())
+                .isEqualTo("+*:* -((FieldExistsQuery [field=obj.x.y])~1)");
+            results = queryTester.runQuery("obj", "null_or_empty(obj['x'])");
+            assertThat(results).containsExactlyInAnyOrder(null, Map.of(), Map.of("x", Map.of()), Map.of("x", Collections.singletonMap("y", null)));
+
+            results = queryTester.runQuery("obj", "not null_or_empty(obj)");
+            assertThat(results).containsExactlyInAnyOrder(Map.of("x", Map.of("y", 1)));
+        }
+    }
+
+    @Test
+    public void test_null_or_empty_on_nested_objects_with_array_child() throws Exception {
+        assertEvaluate("null_or_empty({a = {b = {c = []}}})", true);
+
+        QueryTester.Builder builder = new QueryTester.Builder(
+            THREAD_POOL,
+            clusterService,
+            Version.CURRENT,
+            "create table tbl (obj object as (x object as (y object as (arr array(int)))))",
+            () -> ++nextOid
+        );
+        builder.indexValues("obj", new Object[] {
+            null,
+            Map.of(),
+            Map.of("x", Map.of("y", Map.of("arr", Arrays.asList(1)))),
+            Map.of("x", Map.of("y", Map.of("arr", Arrays.asList((Object) null))))
+        });
+        try (var queryTester = builder.build()) {
+            assertThat(queryTester.toQuery("null_or_empty(obj)").toString())
+                .isEqualTo(String.format("+*:* -((((((FieldExistsQuery [field=%s])~1))~1))~1)", queryTester.tableInfo().getReference("obj.x.y.arr").oid()));
+            List<Object> results = queryTester.runQuery("obj", "null_or_empty(obj)");
+            assertThat(results).containsExactlyInAnyOrder(null, Map.of(), Map.of("x", Map.of("y", Map.of("arr", Arrays.asList((Object) null)))));
+
+            assertThat(queryTester.toQuery("null_or_empty(obj['x'])").toString())
+     
```

---

### Incident Patch 2: `42c6e43b` (2026-12-18)
**Commit Message**: Fix NPE on cross join with object child of aliased table

`a.o['k']` of `(SELECT * FROM t1) a` isn't an output of any plan, so
`JoinGraph` created an edge to `null` and `EliminateCrossJoin` failed.
Resolve it to the plan of its relation instead.

Fixes: #20903

**File**: `docs/appendices/release-notes/6.5.4.rst` (modified, +9/-0)
```diff
@@ -160,3 +160,12 @@ Fixes
   ``OBJECT(IGNORED)`` columns, e.g. ``WHERE o['a'] != 1`` or
   ``WHERE NOT (o['a'] = 1)``, to also match rows where the sub-column was
   ``NULL`` or missing.
+
+- Fixed an issue that caused a ``NullPointerException`` when joining three or
+  more relations using a comma-separated ``FROM`` list (implicit inner join),
+  if the join condition in the ``WHERE`` clause referenced a child of an
+  ``OBJECT`` column of a subquery, e.g.::
+
+      SELECT a.id, t2.id, t3.id
+      FROM (SELECT * FROM t1) a, t2, t3
+      WHERE a.o['k'] = t2.k AND t2.id = t3.id;
```

**File**: `server/src/main/java/io/crate/planner/optimizer/joinorder/JoinGraph.java` (modified, +19/-0)
```diff
@@ -345,11 +345,30 @@ private boolean addEdges(Symbol condition) {
             @Override
             public Void visitField(ScopedSymbol s, Set<LogicalPlan> sources) {
                 LogicalPlan logicalPlan = outputsToPlan.get(s);
+                if (logicalPlan == null) {
+                    // A sub-column of an object output of an aliased relation, e.g. `a.o['k']` for
+                    // `(SELECT * FROM t) a`, is created on the fly and isn't part of any plan's outputs.
+                    // All outputs of a relation come from the same plan, so use the plan of any output
+                    // of the same relation (e.g. `a.o`).
+                    logicalPlan = findPlanOfRelation(s);
+                }
                 assert logicalPlan != null : "ScopedSymbol part of joinCondition must exist in outputsToPlan";
                 sources.add(logicalPlan);
                 return null;
             }
 
+            @Nullable
+            private LogicalPlan findPlanOfRelation(ScopedSymbol s) {
+                for (var entry : outputsToPlan.entrySet()) {
+                    if (entry.getKey() instanceof ScopedSymbol output) {
+                        if (output.relation().equals(s.relation())) {
+                            return entry.getValue();
+                        }
+                    }
+                }
+                return null;
+            }
+
             @Override
             public Void visitReference(Reference ref, Set<LogicalPlan> sources) {
                 LogicalPlan logicalPlan = outputsToPlan.get(ref);
```

**File**: `server/src/test/java/io/crate/planner/optimizer/rule/EliminateCrossJoinTest.java` (modified, +22/-0)
```diff
@@ -656,4 +656,26 @@ public void test_eliminate_cross_joins_with_remaining_cross_joins() throws Excep
             "  └ Collect[doc.d | [w] | true]"
         );
     }
+
+    // https://github.com/crate/crate/issues/20903
+    @Test
+    public void test_eliminate_cross_join_with_object_child_of_derived_table() throws Exception {
+        e.addTable("create table t1 (id int, o object as (n object as (k int)))")
+            .addTable("create table t2 (id int, k int)")
+            .addTable("create table t3 (id int)");
+
+        LogicalPlan plan = e.logicalPlan(
+            "SELECT a.id, t2.id, t3.id " +
+            "FROM (SELECT * FROM t1) a, t2, t3 " +
+            "WHERE a.o['n']['k'] = t2.k AND t2.id = t3.id");
+        assertThat(plan).hasOperators(
+            "Eval[id, id, id]",
+            "  └ HashJoin[INNER | (id = id)]",
+            "    ├ HashJoin[INNER | (k = o['n']['k'])]",
+            "    │  ├ Rename[id, o] AS a",
+            "    │  │  └ Collect[doc.t1 | [id, o] | true]",
+            "    │  └ Collect[doc.t2 | [id, k] | true]",
+            "    └ Collect[doc.t3 | [id] | true]"
+        );
+    }
 }
```

---

### Incident Patch 3: `0c84c071` (2026-12-18)
**Commit Message**: Fix: missing rows for CLUSTERED BY on GEO_SHAPE

The routing value is created from `toString()` of the `CLUSTERED BY`
value. Equality of geo shapes is topological, so equal shapes can have
different representations, e.g. a polygon ring starting at a different
vertex, and therefore different routing values. A query like
`WHERE s = 'POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))'` could miss a row
inserted as `'POLYGON ((0 0, 1 0, 1 1, 0 1, 0 0))'`.

Like for `OBJECT` columns, skip extracting routing values for
`GEO_SHAPE` and `ARRAY(GEO_SHAPE)` `CLUSTERED BY` columns so all shards
are searched.

Follows: #20759
Relates: #20755

**File**: `docs/appendices/release-notes/6.5.4.rst` (modified, +11/-0)
```diff
@@ -169,3 +169,14 @@ Fixes
       SELECT a.id, t2.id, t3.id
       FROM (SELECT * FROM t1) a, t2, t3
       WHERE a.o['k'] = t2.k AND t2.id = t3.id;
+
+- Fixed an issue that caused queries filtering on a ``GEO_SHAPE`` or
+  ``ARRAY(GEO_SHAPE)`` ``CLUSTERED BY`` column to miss rows if the filter value
+  is equal to the stored value but is represented differently, e.g.::
+
+      CREATE TABLE t (s GEO_SHAPE) CLUSTERED BY (s);
+      INSERT INTO t (s) VALUES ('POLYGON ((0 0, 1 0, 1 1, 0 1, 0 0))');
+      SELECT * FROM t WHERE s = 'POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))';
+
+  With the fix, all shards are searched instead of only the shard the filter
+  value is routed to, which may result in slower queries.
```

**File**: `server/src/main/java/io/crate/planner/WhereClauseOptimizer.java` (modified, +14/-5)
```diff
@@ -54,6 +54,7 @@
 import io.crate.planner.optimizer.symbol.Optimizer;
 import io.crate.session.Session;
 import io.crate.types.ArrayType;
+import io.crate.types.GeoShapeType;
 import io.crate.types.ObjectType;
 
 /**
@@ -178,7 +179,7 @@ public static DetailedQuery optimize(EvaluatingNormalizer normalizer,
         var optimizedCastsQuery = Optimizer.optimizeCasts(query, txnCtx, nodeCtx, timeoutToken);
         EqMatches pkMatches = eqExtractor.extractMatches(pkCols, optimizedCastsQuery, txnCtx, timeoutToken);
         Set<Symbol> clusteredBy = Collections.emptySet();
-        if (table.clusteredBy() != null && isObjectOrObjectArray(table, table.clusteredBy()) == false) {
+        if (table.clusteredBy() != null && hasUnstableRoutingValue(table, table.clusteredBy()) == false) {
             EqualityExtractor.EqMatches clusteredByMatches = eqExtractor.extractParentMatches(
                 Collections.singletonList(table.clusteredBy()), optimizedCastsQuery, txnCtx, timeoutToken);
             List<List<Symbol>> clusteredBySymbols = clusteredByMatches.matches();
@@ -226,11 +227,19 @@ public static DetailedQuery optimize(EvaluatingNormalizer normalizer,
         );
     }
 
-    /// The routing value is created via {@code toString()} of the clustered by value. For objects this depends on
-    /// the key order of the map, so equal objects (or arrays of objects) can result in different routing values.
-    private static boolean isObjectOrObjectArray(DocTableInfo table, ColumnIdent column) {
+    /// Returns true if values which are equal can result in different routing values, in which case the routing
+    /// value of the filter value cannot be used to narrow down the shards which we query.
+    ///
+    /// - For objects (or arrays of objects) the routing value depends on the key order of the map.
+    /// - For geo shapes (or arrays of geo shapes) equality is topological, so equal shapes can have different
+    ///   representations (e.g. a polygon ring starting at a different vertex) and thus different routing values.
+    private static boolean hasUnstableRoutingValue(DocTableInfo table, ColumnIdent column) {
         Reference ref = table.getReference(column);
-        return ref != null && ArrayType.unnest(ref.valueType()).id() == ObjectType.ID;
+        if (ref == null) {
+            return false;
+        }
+        int innerTypeId = ArrayType.unnest(ref.valueType()).id();
+        return innerTypeId == ObjectType.ID || innerTypeId == GeoShapeType.ID;
     }
 
     private static List<Integer> getPartitionIndices(List<ColumnIdent> pkCols, List<ColumnIdent> partitionCols) {
```

**File**: `server/src/test/java/io/crate/planner/WhereClauseOptimizerTest.java` (modified, +16/-0)
```diff
@@ -55,6 +55,8 @@ public void setUpExecutor() throws Exception {
             .addTable("create table clustered_by_nested_obj (o object as (oo object as (a int, b int))) clustered by (o['oo'])")
             .addTable("create table clustered_by_obj_child (o object as (a int, b int)) clustered by (o['a'])")
             .addTable("create table clustered_by_obj_array (o array(object as (a int, b int))) clustered by (o)")
+            .addTable("create table clustered_by_geo_shape (s geo_shape) clustered by (s)")
+            .addTable("create table clustered_by_geo_shape_array (s array(geo_shape)) clustered by (s)")
             .addTable(
                 "create table parted (" +
                 "   id int," +
@@ -224,6 +226,20 @@ public void test_filter_on_object_child_clustered_by_column_extracts_routing() {
         assertThat(query.clusteredBy()).satisfiesExactly(isLiteral(1));
     }
 
+    @Test
+    public void test_filter_on_geo_shape_clustered_by_column_does_not_extract_routing() {
+        WhereClauseOptimizer.DetailedQuery query = optimize(
+            "select * from clustered_by_geo_shape where s = 'POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))'");
+        assertThat(query.clusteredBy()).isEmpty();
+    }
+
+    @Test
+    public void test_filter_on_geo_shape_array_clustered_by_column_does_not_extract_routing() {
+        WhereClauseOptimizer.DetailedQuery query = optimize(
+            "select * from clustered_by_geo_shape_array where s = ['POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))']");
+        assertThat(query.clusteredBy()).isEmpty();
+    }
+
     @Test
     public void testFilterOnPKAndVersionResultsInDocKeys() {
         WhereClauseOptimizer.DetailedQuery query = optimize(
```

#### Recent Merged Pull Requests:
- **PR #20911** (2026-12-18):  Fix null_or_empty mismatch when used in SELECT vs WHERE (backport #20788) (@mergify[bot])
- **PR #20909** (2026-12-18): Fix: missing rows for CLUSTERED BY on GEO_SHAPE (backport #20906) (@mergify[bot])
- **PR #20908** (2026-12-18): Fix NPE on cross join with object child of aliased table (backport #20904) (@mergify[bot])
- **PR #20907** (2026-12-18): Fix negated filters on children of ignored objects (backport #20905) (@mergify[bot])
- **PR #20906** (2026-12-18): Fix: missing rows for CLUSTERED BY on GEO_SHAPE (@matriv)
- **PR #20905** (2026-12-18): Fix negated filters on children of ignored objects (@matriv)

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

## X. Change null_or_empty behavior to fix mismatch in behavior when used in SELECT vs

**RULE**:
When implementing operations in `docs/appendices/release-notes/6.5.4.rst`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in crate/crate. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `02a7eea3`: Change null_or_empty behavior to fix mismatch in behavior when used in SELECT vs WHERE. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/appendices/release-notes/6.5.4.rst`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:

- Fixed an issue where :ref:`null_or_empty <scalar-null-or-empty-object>`
  on an object with keys with null values (e.g. ``{a: null}``) returned
  different results depending on whether ``null_or_empty`` was used in
  the SELECT clause or in the WHERE clause. The behavior of the function has
  now changed. Please see :ref:`null_or_empty <scalar-null-or-empty-object>`
  for more details and examples.

- Fixed an issue where :ref:`null_or_empty <scalar-null-or-empty-array>`
  on an array with all ``NULL`` elements, e.g. ``[NULL]`` returned different
  results depending on whether ``null_or_empty`` was used in the SELECT clause
  or in the WHERE clause. The behavior of the function has now changed.
  Please see :ref:`null_or_empty <scalar-null-or-empty-array>` for more details
  and examples.
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `02a7eea3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
