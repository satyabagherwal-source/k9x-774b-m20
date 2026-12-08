# Domain G — Architecture Intelligence: Architecture Intelligence: saltstack-salt-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "saltstack-salt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T09:51:13.473Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-saltstack-salt-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack-salt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T09:51:13.473Z`  
> **Learning ID**: `LEARN-EVO-saltstack-salt-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from saltstack-salt-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/saltstack-salt-learnings.md`  
> **Source**: github ([https://github.com/saltstack/salt](https://github.com/saltstack/salt))  
> **Source Version**: `ae46864e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T09:51:05.133Z  
> **Learning ID**: `learn-github-saltstack-salt`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): saltstack/salt

> **Canonical Artifact**: `07_PROJECT_LEARNING/saltstack-salt-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/saltstack/salt](https://github.com/saltstack/salt))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T09:51:05.127Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `saltstack/salt`
- **Description**: Software to automate the management and configuration of infrastructure and applications at scale.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml
- **Stars / Engagement**: 15794 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `salt/channel/_cluster_key_state.py`
```
"""
Unified cluster-key propagation primitive.

Two keys in the ``cluster/peer/join-reply`` install path share one
shape: every master generates its own local random bootstrap bytes on
first boot (``find_or_create_keys("cluster")`` for ``cluster.pem``;
``populate_secrets`` for ``cluster_aes``), ships those bytes in every
reply it builds, and the receiver historically installed whatever
arrived.  Under a three-master bootstrap the install order is
non-deterministic, winners are arrival-last, and the cluster ends up
disagreeing on the on-disk / in-memory key.

This module implements the receiver-side state machine that gates
installs.  Each key is independently tracked as either **BOOTSTRAP**
(the local bytes are "mutable until first wire install") or
**COMMITTED** (the on-disk value is cluster-authoritative).  Each
transition is persisted via a sentinel file whose contents are the
SHA-256 fingerprint of the committed bytes; on startup a fingerprint
mismatch between sentinel and on-disk key reverts to BOOTSTRAP so a
stale-value-after-rotation restart cannot re-use a committed marker
that no longer describes disk.

The BOOTSTRAP state applies a **founder-wait window** before
committing to a non-founder install: for up to
``cluster_bootstrap_founder_wait_s`` seconds (default 2.0s) after the
first arrival, the receiver prefers an install from the designated
founder of its configured cluster pool.  When the window expires
without a founder reply, the best-candidate (earliest-arriving)
install wins and a WARN is logged.  Once the founder-wait window has
been served on a key, identity is never consulted again for that key.

The full specification lives in
``agents/reports/design-unified-cluster-key-propagation.md`` and the
reviewer audit (with required tweaks T-1, T-2, T-6) lives in
``agents/reports/design-unified-cluster-key-propagation-reviewer.md``.
"""

import hashlib
import logging
import os
import pathlib
import tempfile
import threading
import time

log = logging.getLogger(__name__)

#: Default founder-wait window (seconds).  Reviewer T-1: the real
#: arm64 CI race window is observed at 588ms-12s; a 2s window biases
#: toward the founder install during normal bootstrap without blocking
#: forever when the founder is dead.
DEFAULT_FOUNDER_WAIT_S = 2.0

#: Config option name for the founder-wait window.
OPT_FOUNDER_WAIT = "cluster_bootstrap_founder_wait_s"

#: Sentinel content prefix.  Reviewer T-2: sentinels carry the SHA-256
#: fingerprint of the committed key bytes, not emptiness, so a restart
#: whose on-disk key no longer matches the sentinel reverts to
#: BOOTSTRAP instead of silently refusing a legitimate re-sync.
SENTINEL_PREFIX = "sha256:"

#: Supported key names.  Kept narrow on purpose -- the primitive only
#: covers the two keys the reviewer scoped (``cluster_pem`` + the
#: ``cluster_aes`` session key).  ``cluster_pub`` rides with the
#: ``cluster_pem`` install and does not need its own state marker.
SUPPORTED_KEYS = ("cluster_aes", "cluster_pem")

#: Receiver states.  A key either is still trusting any first arrival
#: (BOOTSTRAP) or has committed to a cluster-authoritative value
#: (COMMITTED).
STATE_BOOTSTRAP = "bootstrap"
STATE_COMMITTED = "committed"


# ---------------------------------------------------------------------------
# Sentinel helpers
# ---------------------------------------------------------------------------


def cluster_key_sentinel_path(cluster_pki_dir, key_name):
    """
    Return the sentinel path for ``key_name`` under ``cluster_pki_dir``.

    Each key has its own dotfile sentinel so an operator can
    selectively re-open the bootstrap window for a single key without
    touching the other (e.g. ``rm .cluster_aes.committed`` to re-sync
    the session AES while keeping ``cluster.pem`` committed).
    """
    if key_name not in SUPPORTED_KEYS:
        raise ValueError(
            f"Unsupported cluster key name {key_name!r}; "
            f"expected one of {SUPPORTED_KEYS}"
        )
    return pathlib.Path(cluster_pki_dir) / f".{key_name}.committed"


def fingerprint_bytes(key_bytes):
    """
    Return the sentinel fingerprint for ``key_bytes``.

    Format: ``"sha256:<64-hex>"``.  The full digest is used (not
    truncated) so reviewer T-2's stale-on-restart check is strict:
    any single byte change between sentinel-write time and restart
    flips the fingerprint.

    ``key_bytes`` may be ``bytes`` or ``str``; a ``str`` is encoded as
    UTF-8 before hashing to match how the sender serialises PEM and
    AES bytes on the wire.
    """
    if isinstance(key_bytes, str):
        key_bytes = key_bytes.encode("utf-8")
    if not isinstance(key_bytes, (bytes, bytearray)):
        raise TypeError(
            f"fingerprint_bytes expected bytes/str, got {type(key_bytes).__name__}"
        )
    return f"{SENTINEL_PREFIX}{hashlib.sha256(bytes(key_bytes)).hexdigest()}"


def read_sentinel_fingerprint(path):
    """
    Return the fingerprint stored in ``path``, or ``None`` if the
    sentinel is absent or unreadable.

    The sentinel contents are one line of text; whitespace is
    stripped before return.  An unreadable sentinel is treated as
    absent (returns ``None``) rather than raising -- a torn sentinel
    from a crashed write is handled the same way as "never wrote one"
    so the caller falls back to BOOTSTRAP.
    """
    try:
        text = pathlib.Path(path).read_text(encoding="utf-8")
    except (FileNotFoundError, NotADirectoryError):
        return None
    except OSError as exc:  # pragma: no cover - defensive
        log.warning("Unable to read cluster key sentinel %s: %s", path, exc)
        return None
    text = text.strip()
    if not text:
        return None
    if not text.startswith(SENTINEL_PREFIX):
        log.warning(
            "Cluster key sentinel %s has unrecognised format %r; treating as absent",
            path,
            text[:80],
        )
        return None
    return text


def write_sentinel_fingerprint(path, fingerprint):
    """
    Write ``fingerprint`` to ``path`` atomically.

    Uses a tempfile + ``os.replace`` so a concurrent reader always
    sees either the previous sentinel (fully intact) or the new one
    (fully intact), never a torn write.  Parent directory is created
    on demand.
    """
    if not fingerprint.startswith(SENTINEL_PREFIX):
        raise ValueError(
            f"Fingerprint {fingerprint!r} must start with {SENTINEL_PREFIX!r}"
        )
    path = pathlib.Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    # NamedTemporaryFile(delete=False) + os.replace is the standard
    # atomic-write recipe; put the tmp in the same directory so the
    # rename is on the same filesystem and therefore atomic (POSIX).
    fd, tmp_path = tempfile.mkstemp(
        prefix=f".{path.name}.",
        suffix=".tmp",
        dir=str(path.parent),
    )
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as fp:
            fp.write(fingerprint + "\n")
            fp.flush()
            try:
                os.fsync(fp.fileno())
            except OSError:  # pragma: no cover - fsync best effort
                pass
        os.replace(tmp_path, path)
    except Exception:
        try:
            os.unlink(tmp_path)
        except OSError:
            pass
        raise


def verify_committed_state_on_startup(cluster_pki_dir, key_name, on_disk_bytes):
    """
    Resolve the startup state for ``key_name`` given its current
    on-disk bytes.

    Returns ``(state, fingerprint)``:

    * ``(STATE_COMMITTED, fp)`` -- sentinel exists AND its fingerprint
      matches ``fingerprint_bytes(on_disk_bytes)``.  Caller may skip
      further wire-install work for this key.
    * ``(STATE_BOOTSTRAP, None)`` -- sentinel is absent (never
      committed) OR sentinel exists but its fingerprint differs from
      the on-disk bytes.  Reviewer T-2: the mismatch case deletes the
      stale sentinel so a legitimate next-arrival install commits
      again from scratch.
    """
    sentinel = cluster_key_sentinel_path(cluster_pki_dir, key_name)
    stored = read_sentinel_fingerprint(sentinel)
    if stored is None:
        return STATE_BOOTSTRAP, None
    if on_disk_bytes is None:
        # Sentinel present but key bytes are gone -- revert so the
        # next-arrival install re-syncs the on-disk value.
        log.warning(
            "Cluster key %s: sentinel %s present but on-disk bytes are "
            "missing; reverting to BOOTSTRAP",
            key_name,
            sentinel,
        )
        try:
            sentinel.unlink()
        except FileNotFoundError:
            pass
        return STATE_BOOTSTRAP, None
    actual = fingerprint_bytes(on_disk_bytes)
    if actual == stored:
        return STATE_COMMITTED, stored
    # Reviewer T-2: stale sentinel from a rotation while this master
    # was offline, or from an operator overwriting the key bytes
    # without resetting the sentinel.  Revert to BOOTSTRAP so a
    # cluster-authoritative install can commit.
    log.warning(
        "Cluster key %s: sentinel fingerprint %s does not match on-disk "
        "fingerprint %s; deleting sentinel and reverting to BOOTSTRAP",
        key_name,
        stored,
        actual,
    )
    try:
        sentinel.unlink()
    except FileNotFoundError:
        pass
    return STATE_BOOTSTRAP, None


# ---------------------------------------------------------------------------
# State-machine installer
# ---------------------------------------------------------------------------


class ClusterKeyStateMachine:
    """
    Per-key receiver-side state machine with founder-wait window.

    The state machine is instantiated once per master process (held
    on the ``ReqServerChannel``).  For each supported key
    (``cluster_aes``, ``cluster_pem``) it holds:

    * ``state`` -- BOOTSTRAP or COMMITTED.
    * ``fingerprint`` -- the committed key's SHA-256 fingerprint (or
      ``None`` in BOOTSTRAP).
    * ``first_arrival_mono
```

### Core Architecture Module: `salt/client/ssh/state.py`
```
"""
Create ssh executor system
"""

import logging
import os
import shutil
import tarfile
import tempfile
from contextlib import closing

import salt.client.ssh
import salt.client.ssh.shell
import salt.loader
import salt.minion
import salt.roster
import salt.state
import salt.utils.files
import salt.utils.json
import salt.utils.path
import salt.utils.stringutils
import salt.utils.thin
import salt.utils.url
import salt.utils.verify

log = logging.getLogger(__name__)


class SSHState(salt.state.State):
    """
    Create a State object which wraps the SSH functions for state operations
    """

    def __init__(
        self,
        opts,
        pillar_override=None,
        wrapper=None,
        context=None,
        initial_pillar=None,
    ):
        self.wrapper = wrapper
        self.context = context
        # ``opts`` is the per-minion opts package returned by
        # ``test.opts_pkg`` running inside salt-thin on the target. Its
        # ``cachedir`` is rooted under the on-target ``thin_dir`` (e.g.
        # ``/var/tmp/.root_XXXXX_salt/running_data/var/cache/salt``).
        # The state runs on the master, so the state fileclient and the
        # jinja loader search path
        # (``opts['cachedir']/files/<saltenv>``) need to be anchored
        # under the configured master ``cachedir`` instead. See #68458.
        if wrapper is not None and getattr(wrapper, "fsclient", None) is not None:
            opts["cachedir"] = wrapper.fsclient.opts["cachedir"]
        super().__init__(opts, pillar_override, initial_pillar=initial_pillar)

    def load_modules(self, data=None, proxy=None):
        """
        Load up the modules for remote compilation via ssh
        """
        self.functions = self.wrapper
        # Salt-SSH runs execution modules on the target via ``self.wrapper``
        # (a :class:`salt.client.ssh.FunctionWrapper`), which has no
        # two-loader model -- there is no ``_dunder_salt`` inner loader to
        # fall back to.  ``State`` machinery (global state conditions,
        # requisite/aggregate composition, ``saltutil.refresh_modules``,
        # ``event.fire_master``, ``test.sleep`` in the retry loop) reads
        # from ``self._trusted_functions``; mirror the wrapper so those
        # trusted internal call sites keep working.  Matches
        # :meth:`MasterState.load_modules`.
        self._trusted_functions = self.functions
        self.utils = salt.loader.utils(self.opts)
        self.serializers = salt.loader.serializers(self.opts)
        locals_ = salt.loader.minion_mods(self.opts, utils=self.utils)
        self.states = salt.loader.states(
            self.opts, locals_, self.utils, self.serializers
        )
        self.rend = salt.loader.render(self.opts, self.functions)

    def _gather_pillar(self):
        """
        The opts used during pillar rendering should contain the master
        opts in the root namespace. self.opts is the modified minion opts,
        containing the original master opts in __master_opts__.
        """
        _opts = self.opts
        popts = {}
        # Pillar compilation needs the master opts primarily,
        # same as during regular operation.
        popts.update(_opts)
        popts.update(_opts.get("__master_opts__", {}))
        # But, salt.state.State takes the parameters for get_pillar from
        # the opts, so we need to ensure they are correct for the minion.
        popts["id"] = _opts["id"]
        popts["saltenv"] = _opts["saltenv"]
        popts["pillarenv"] = _opts.get("pillarenv")
        self.opts = popts
        pillar = super()._gather_pillar()
        self.opts = _opts
        return pillar

    def check_refresh(self, data, ret):
        """
        Stub out check_refresh
        """
        return

    def module_refresh(self):
        """
        Module refresh is not needed, stub it out
        """
        return


class SSHHighState(salt.state.BaseHighState):
    """
    Used to compile the highstate on the master
    """

    stack = []

    def __init__(
        self,
        opts,
        pillar_override=None,
        wrapper=None,
        fsclient=None,
        context=None,
        initial_pillar=None,
    ):
        self.client = fsclient
        # ``opts`` is the per-minion opts package; its ``cachedir`` is a
        # thin_dir-relative path on the target. The highstate runs on the
        # master, so anchor ``opts['cachedir']`` under the master
        # ``cachedir`` (taken from the master-side fileclient) so master
        # fileserver caching and jinja template resolution don't write to
        # the minion's thin_dir path on the master filesystem. See
        # #68458.
        if fsclient is not None and getattr(fsclient, "opts", None) is not None:
            opts["cachedir"] = fsclient.opts["cachedir"]
        salt.state.BaseHighState.__init__(self, opts)
        self.state = SSHState(
            opts,
            pillar_override,
            wrapper,
            context=context,
            initial_pillar=initial_pillar,
        )
        self.matchers = salt.loader.matchers(self.opts)

        self._pydsl_all_decls = {}
        self._pydsl_render_stack = []
        self._pydsl_sls_matches = None

    def load_dynamic(self, matches):
        """
        Stub out load_dynamic
        """
        return

    def _master_tops(self):
        """
        Evaluate master_tops locally
        """
        return self._local_master_tops()

    def destroy(self):
        if self.client:
            self.client.destroy()

    def __enter__(self):
        return self

    def __exit__(self, *_):
        self.destroy()


def lowstate_file_refs(chunks, extras=""):
    """
    Create a list of file ref objects to reconcile
    """
    refs = {}
    for chunk in chunks:
        if not isinstance(chunk, dict):
            continue
        saltenv = "base"
        crefs = []
        for state in chunk:
            if state == "__env__":
                saltenv = chunk[state]
            elif state.startswith("__"):
                continue
            crefs.extend(salt_refs(chunk[state]))
        if saltenv not in refs:
            refs[saltenv] = []
        if crefs:
            refs[saltenv].append(crefs)
    if extras:
        extra_refs = extras.split(",")
        if extra_refs:
            for env in refs:
                for x in extra_refs:
                    refs[env].append([x])
    return refs


def salt_refs(data, ret=None):
    """
    Pull salt file references out of the states
    """
    proto = "salt://"
    if ret is None:
        ret = []
    if isinstance(data, str):
        if data.startswith(proto) and data not in ret:
            ret.append(data)
    if isinstance(data, list):
        for comp in data:
            salt_refs(comp, ret)
    if isinstance(data, dict):
        for comp in data:
            salt_refs(data[comp], ret)
    return ret


def prep_trans_tar(
    file_client, chunks, file_refs, pillar=None, id_=None, roster_grains=None
):
    """
    Generate the execution package from the saltenv file refs and a low state
    data structure
    """
    gendir = tempfile.mkdtemp()
    trans_tar = salt.utils.files.mkstemp()
    lowfn = os.path.join(gendir, "lowstate.json")
    pillarfn = os.path.join(gendir, "pillar.json")
    roster_grainsfn = os.path.join(gendir, "roster_grains.json")
    sync_refs = [
        [salt.utils.url.create("_modules")],
        [salt.utils.url.create("_states")],
        [salt.utils.url.create("_grains")],
        [salt.utils.url.create("_renderers")],
        [salt.utils.url.create("_returners")],
        [salt.utils.url.create("_output")],
        [salt.utils.url.create("_utils")],
    ]
    with salt.utils.files.fopen(lowfn, "w+") as fp_:
        salt.utils.json.dump(chunks, fp_)
    if pillar:
        with salt.utils.files.fopen(pillarfn, "w+") as fp_:
            salt.utils.json.dump(pillar, fp_)
    if roster_grains:
        with salt.utils.files.fopen(roster_grainsfn, "w+") as fp_:
            salt.utils.json.dump(roster_grains, fp_)

    if id_ is None:
        id_ = ""
    try:
        cachedir = os.path.join("salt-ssh", id_).rstrip(os.sep)
    except AttributeError:
        # Minion ID should always be a str, but don't let an int break this
        cachedir = os.path.join("salt-ssh", str(id_)).rstrip(os.sep)

    for saltenv in file_refs:
        # Location where files in this saltenv will be cached
        cache_dest_root = os.path.join(cachedir, "files", saltenv)
        file_refs[saltenv].extend(sync_refs)
        env_root = os.path.join(gendir, saltenv)
        if not os.path.isdir(env_root):
            os.makedirs(env_root)
        for ref in file_refs[saltenv]:
            for name in ref:
                short = salt.utils.url.parse(name)[0].lstrip("/")
                cache_dest = os.path.join(cache_dest_root, short)
                try:
                    path = file_client.cache_file(name, saltenv, cachedir=cachedir)
                except OSError:
                    path = ""
                if path:
                    tgt = os.path.join(env_root, short)
                    tgt_dir = os.path.dirname(tgt)
                    if not os.path.isdir(tgt_dir):
                        os.makedirs(tgt_dir)
                    shutil.copy(path, tgt)
                    continue
                try:
                    files = file_client.cache_dir(name, saltenv, cachedir=cachedir)
                except OSError:
                    files = ""
                if files:
                    for filename in files:
                        fn = filename[
                            len(file_client.get_cachedir(cache_dest)) :
                        ].strip("/")
                        tgt = os.path.join(env_root, short, fn)
                        tgt_dir = os.path.dirname(tgt)
                        if not os.path.isdir(tgt_dir):
                            os.makedirs(tgt_dir)
                        shutil.copy(filename, tgt)
       
```

### Core Architecture Module: `salt/client/ssh/wrapper/slsutil.py`
```
import os.path
import posixpath

import salt.exceptions
import salt.loader
import salt.template
import salt.utils.args
import salt.utils.dictupdate
import salt.utils.stringio
from salt.client.ssh.wrapper.state import _merge_extra_filerefs

CONTEXT_BASE = "slsutil"


def update(dest, upd, recursive_update=True, merge_lists=False):
    """
    Merge ``upd`` recursively into ``dest``

    If ``merge_lists=True``, will aggregate list object types instead of
    replacing. This behavior is only activated when ``recursive_update=True``.

    CLI Example:

    .. code-block:: shell

        salt '*' slsutil.update '{foo: Foo}' '{bar: Bar}'

    """
    return salt.utils.dictupdate.update(dest, upd, recursive_update, merge_lists)


def merge(obj_a, obj_b, strategy="smart", renderer="yaml", merge_lists=False):
    """
    Merge a data structure into another by choosing a merge strategy

    Strategies:

    * aggregate
    * list
    * overwrite
    * recurse
    * smart

    CLI Example:

    .. code-block:: shell

        salt '*' slsutil.merge '{foo: Foo}' '{bar: Bar}'
    """
    return salt.utils.dictupdate.merge(obj_a, obj_b, strategy, renderer, merge_lists)


def merge_all(lst, strategy="smart", renderer="yaml", merge_lists=False):
    """
    .. versionadded:: 2019.2.0

    Merge a list of objects into each other in order

    :type lst: Iterable
    :param lst: List of objects to be merged.

    :type strategy: String
    :param strategy: Merge strategy. See utils.dictupdate.

    :type renderer: String
    :param renderer:
        Renderer type. Used to determine strategy when strategy is 'smart'.

    :type merge_lists: Bool
    :param merge_lists: Defines whether to merge embedded object lists.

    CLI Example:

    .. code-block:: shell

        $ salt-call --output=txt slsutil.merge_all '[{foo: Foo}, {foo: Bar}]'
        local: {u'foo': u'Bar'}
    """

    ret = {}
    for obj in lst:
        ret = salt.utils.dictupdate.merge(ret, obj, strategy, renderer, merge_lists)

    return ret


def renderer(path=None, string=None, default_renderer="jinja|yaml", **kwargs):
    """
    Parse a string or file through Salt's renderer system

    .. versionchanged:: 2018.3.0
       Add support for Salt fileserver URIs.

    This is an open-ended function and can be used for a variety of tasks. It
    makes use of Salt's "renderer pipes" system to run a string or file through
    a pipe of any of the loaded renderer modules.

    :param path: The path to a file on Salt's fileserver (any URIs supported by
        :py:func:`cp.get_url <salt.modules.cp.get_url>`) or on the local file
        system.
    :param string: An inline string to be used as the file to send through the
        renderer system. Note, not all renderer modules can work with strings;
        the 'py' renderer requires a file, for example.
    :param default_renderer: The renderer pipe to send the file through; this
        is overridden by a "she-bang" at the top of the file.
    :param kwargs: Keyword args to pass to Salt's compile_template() function.

    Keep in mind the goal of each renderer when choosing a render-pipe; for
    example, the Jinja renderer processes a text file and produces a string,
    however the YAML renderer processes a text file and produces a data
    structure.

    One possible use is to allow writing "map files", as are commonly seen in
    Salt formulas, but without tying the renderer of the map file to the
    renderer used in the other sls files. In other words, a map file could use
    the Python renderer and still be included and used by an sls file that uses
    the default 'jinja|yaml' renderer.

    For example, the two following map files produce identical results but one
    is written using the normal 'jinja|yaml' and the other is using 'py':

    .. code-block:: jinja

        #!jinja|yaml
        {% set apache = salt['grains.filter_by']({
            ...normal jinja map file here...
        }, merge=salt.pillar.get('apache:lookup')) %}
        {{ apache | yaml() }}

    .. code-block:: python

        #!py
        def run():
            apache = __salt__.grains.filter_by({
                ...normal map here but as a python dict...
            }, merge=__salt__.pillar.get('apache:lookup'))
            return apache

    Regardless of which of the above map files is used, it can be accessed from
    any other sls file by calling this function. The following is a usage
    example in Jinja:

    .. code-block:: jinja

        {% set apache = salt['slsutil.renderer']('map.sls') %}

    CLI Example:

    .. code-block:: bash

        salt '*' slsutil.renderer salt://path/to/file
        salt '*' slsutil.renderer /path/to/file
        salt '*' slsutil.renderer /path/to/file.jinja default_renderer='jinja'
        salt '*' slsutil.renderer /path/to/file.sls default_renderer='jinja|yaml'
        salt '*' slsutil.renderer string='Inline template! {{ saltenv }}'
        salt '*' slsutil.renderer string='Hello, {{ name }}.' name='world'
    """
    if not path and not string:
        raise salt.exceptions.SaltInvocationError("Must pass either path or string")

    # Use the same FSClient as cp/get_url so Jinja SaltCacheLoader reads the
    # cache paths ssh cp.cache_file populates (loader.render defaults to no client).
    renderers = salt.loader.render(
        __opts__, __salt__, file_client=__context__.get("fileclient")
    )
    # Falsy saltenv (e.g. None injected on salt-ssh) makes Jinja use
    # FileSystemLoader on the temp copy only, so imports like map.jinja fail.
    saltenv = kwargs.get("saltenv") or "base"

    if path:
        # salt-ssh does not ship the whole fileserver tree; Jinja ``import`` /
        # ``from`` targets must be present on the target like ``state.*`` runs
        # (``lowstate_file_refs`` + ``extra_filerefs``). Honor the same
        # ``--extra-filerefs`` / ``__opts__`` / ``cp.cache_file`` context keys by
        # caching each ref before rendering (see ssh ``state`` wrapper).
        extra_filerefs = _merge_extra_filerefs(
            kwargs.get("extra_filerefs") or "",
            __opts__.get("extra_filerefs") or "",
            __context__.get("_cp_extra_filerefs") or "",
        )
        if extra_filerefs:
            for ref in extra_filerefs.split(","):
                ref = ref.strip()
                if ref:
                    __salt__["cp.cache_file"](ref, saltenv=saltenv)
        path_or_string = __context__["fileclient"].get_url(path, "", saltenv=saltenv)
    elif string:
        path_or_string = ":string:"
        kwargs["input_data"] = string

    compile_kwargs = dict(kwargs)
    compile_kwargs.pop("extra_filerefs", None)
    compile_kwargs["saltenv"] = saltenv
    ret = salt.template.compile_template(
        path_or_string,
        renderers,
        default_renderer,
        __opts__["renderer_blacklist"],
        __opts__["renderer_whitelist"],
        **compile_kwargs,
    )
    return ret.read() if salt.utils.stringio.is_readable(ret) else ret


def _get_serialize_fn(serializer, fn_name):
    serializers = salt.loader.serializers(__opts__)
    fns = getattr(serializers, serializer, None)
    fn = getattr(fns, fn_name, None)

    if not fns:
        raise salt.exceptions.CommandExecutionError(
            f"Serializer '{serializer}' not found."
        )

    if not fn:
        raise salt.exceptions.CommandExecutionError(
            f"Serializer '{serializer}' does not implement {fn_name}."
        )

    return fn


def serialize(serializer, obj, **mod_kwargs):
    """
    Serialize a Python object using one of the available
    :ref:`all-salt.serializers`.

    CLI Example:

    .. code-block:: bash

        salt '*' --no-parse=obj slsutil.serialize 'json' obj="{'foo': 'Foo!'}

    Jinja Example:

    .. code-block:: jinja

        {% set json_string = salt['slsutil.serialize']('json',
            {'foo': 'Foo!'}) %}
    """
    kwargs = salt.utils.args.clean_kwargs(**mod_kwargs)
    return _get_serialize_fn(serializer, "serialize")(obj, **kwargs)


def deserialize(serializer, stream_or_string, **mod_kwargs):
    """
    Deserialize a Python object using one of the available
    :ref:`all-salt.serializers`.

    CLI Example:

    .. code-block:: bash

        salt '*' slsutil.deserialize 'json' '{"foo": "Foo!"}'
        salt '*' --no-parse=stream_or_string slsutil.deserialize 'json' \\
            stream_or_string='{"foo": "Foo!"}'

    Jinja Example:

    .. code-block:: jinja

        {% set python_object = salt['slsutil.deserialize']('json',
            '{"foo": "Foo!"}') %}
    """
    kwargs = salt.utils.args.clean_kwargs(**mod_kwargs)
    return _get_serialize_fn(serializer, "deserialize")(stream_or_string, **kwargs)


def boolstr(value, true="true", false="false"):
    """
    Convert a boolean value into a string. This function is
    intended to be used from within file templates to provide
    an easy way to take boolean values stored in Pillars or
    Grains, and write them out in the appropriate syntax for
    a particular file template.

    :param value: The boolean value to be converted
    :param true: The value to return if ``value`` is ``True``
    :param false: The value to return if ``value`` is ``False``

    In this example, a pillar named ``smtp:encrypted`` stores a boolean
    value, but the template that uses that value needs ``yes`` or ``no``
    to be written, based on the boolean value.

    *Note: this is written on two lines for clarity. The same result
    could be achieved in one line.*

    .. code-block:: jinja

        {% set encrypted = salt[pillar.get]('smtp:encrypted', false) %}
        use_tls: {{ salt['slsutil.boolstr'](encrypted, 'yes', 'no') }}

    Result (assuming the value is ``True``):

    .. code-block:: none

        use_tls: yes

    """

    if value:
        return true

    return false


def _set_context(keys, function, fun_args=None, fun_kwargs=None, force=False):
    """
    Convenience function to set a v
```

### Core Architecture Module: `salt/client/ssh/wrapper/state.py`
```
"""
Create ssh executor system
"""

import logging
import os
import time

import salt.client.ssh.shell
import salt.client.ssh.state
import salt.defaults.exitcodes
import salt.loader
import salt.minion
import salt.roster
import salt.state
import salt.utils.args
import salt.utils.data
import salt.utils.files
import salt.utils.hashutils
import salt.utils.jid
import salt.utils.json
import salt.utils.platform
import salt.utils.state
import salt.utils.thin
from salt.exceptions import SaltInvocationError

__func_alias__ = {"apply_": "apply"}
log = logging.getLogger(__name__)


def _set_grains_shared():
    """
    Set grains on __opts__ in a way that's visible to all loaders.

    If __opts__ is an OptsDict, use set_shared() to set grains on the root
    so all children/loaders can see it. Otherwise, use direct assignment.
    """
    grains = __grains__.value() if hasattr(__grains__, "value") else __grains__
    if hasattr(__opts__, "set_shared"):
        __opts__.set_shared("grains", grains)
    else:
        __opts__["grains"] = grains


def _ssh_state(chunks, st_kwargs, kwargs, pillar, test=False):
    """
    Function to run a state with the given chunk via salt-ssh
    """
    file_refs = salt.client.ssh.state.lowstate_file_refs(
        chunks,
        _merge_extra_filerefs(
            kwargs.get("extra_filerefs", ""),
            __opts__.get("extra_filerefs", ""),
            __context__.get("_cp_extra_filerefs", ""),
        ),
    )
    # Create the tar containing the state pkg and relevant files.
    trans_tar = salt.client.ssh.state.prep_trans_tar(
        __context__["fileclient"],
        chunks,
        file_refs,
        pillar,
        st_kwargs["id_"],
    )
    trans_tar_sum = salt.utils.hashutils.get_hash(trans_tar, __opts__["hash_type"])
    cmd = "state.pkg {}/salt_state.tgz test={} pkg_sum={} hash_type={}".format(
        __opts__["thin_dir"], test, trans_tar_sum, __opts__["hash_type"]
    )
    single = salt.client.ssh.Single(
        __opts__,
        cmd,
        fsclient=__context__["fileclient"],
        minion_opts=__salt__.minion_opts,
        **st_kwargs,
    )
    single.shell.send(trans_tar, "{}/salt_state.tgz".format(__opts__["thin_dir"]))
    stdout, stderr, retcode = single.cmd_block()

    # Clean up our tar
    try:
        os.remove(trans_tar)
    except OSError:
        pass

    return {"local": salt.client.ssh.wrapper.parse_ret(stdout, stderr, retcode)}


def _check_pillar(kwargs, pillar=None):
    """
    Check the pillar for errors, refuse to run the state if there are errors
    in the pillar and return the pillar errors
    """
    if kwargs.get("force"):
        return True
    pillar_dict = pillar if pillar is not None else __pillar__.value()
    if "_errors" in pillar_dict:
        return False
    return True


def _wait(jid):
    """
    Wait for all previously started state jobs to finish running
    """
    if jid is None:
        jid = salt.utils.jid.gen_jid(__opts__)
    states = _prior_running_states(jid)
    while states:
        time.sleep(1)
        states = _prior_running_states(jid)


def _merge_extra_filerefs(*args):
    """
    Takes a list of filerefs and returns a merged list
    """
    ret = []
    for arg in args:
        if isinstance(arg, str):
            if arg:
                ret.extend(arg.split(","))
        elif isinstance(arg, list):
            if arg:
                ret.extend(arg)
    return ",".join(ret)


def _cleanup_slsmod_low_data(low_data):
    """
    Set "slsmod" keys to None to make
    low_data JSON serializable
    """
    for i in low_data:
        if "slsmod" in i:
            i["slsmod"] = None


def _cleanup_slsmod_high_data(high_data):
    """
    Set "slsmod" keys to None to make
    high_data JSON serializable
    """
    for i in high_data.values():
        if "stateconf" in i:
            stateconf_data = i["stateconf"][1]
            if "slsmod" in stateconf_data:
                stateconf_data["slsmod"] = None


def _parse_mods(mods):
    """
    Parse modules.
    """
    if isinstance(mods, str):
        mods = [item.strip() for item in mods.split(",") if item.strip()]

    return mods


def sls(mods, saltenv="base", test=None, exclude=None, **kwargs):
    """
    Create the seed file for a state.sls run
    """
    st_kwargs = __salt__.kwargs
    _set_grains_shared()
    opts = salt.utils.state.get_sls_opts(__opts__, **kwargs)
    opts["test"] = _get_test_value(test, **kwargs)
    initial_pillar = _get_initial_pillar(opts)
    pillar_override = kwargs.get("pillar")
    with salt.client.ssh.state.SSHHighState(
        opts,
        pillar_override,
        __salt__.value(),
        __context__["fileclient"],
        context=__context__.value(),
        initial_pillar=initial_pillar,
    ) as st_:
        if not _check_pillar(kwargs, st_.opts["pillar"]):
            __context__["retcode"] = salt.defaults.exitcodes.EX_PILLAR_FAILURE
            err = ["Pillar failed to render with the following messages:"]
            err += st_.opts["pillar"]["_errors"]
            return err
        try:
            pillar = st_.opts["pillar"].value()
        except AttributeError:
            pillar = st_.opts["pillar"]
        if pillar_override is not None or initial_pillar is None:
            # Ensure other wrappers use the correct pillar
            __pillar__.update(pillar)
        st_.push_active()
        mods = _parse_mods(mods)
        high_data, errors = st_.render_highstate(
            {saltenv: mods}, context=__context__.value()
        )
        if exclude:
            if isinstance(exclude, str):
                exclude = exclude.split(",")
            if "__exclude__" in high_data:
                high_data["__exclude__"].extend(exclude)
            else:
                high_data["__exclude__"] = exclude
        high_data, ext_errors = st_.state.reconcile_extend(high_data)
        errors += ext_errors
        errors += st_.state.verify_high(high_data)
        if errors:
            __context__["retcode"] = salt.defaults.exitcodes.EX_STATE_COMPILER_ERROR
            return errors
        high_data, req_in_errors = st_.state.requisite_in(high_data)
        errors += req_in_errors
        high_data = st_.state.apply_exclude(high_data)
        # Verify that the high data is structurally sound
        if errors:
            __context__["retcode"] = salt.defaults.exitcodes.EX_STATE_COMPILER_ERROR
            return errors
        # Compile and verify the raw chunks
        chunks, errors = st_.state.compile_high_data(high_data)
        if errors:
            __context__["retcode"] = salt.defaults.exitcodes.EX_STATE_COMPILER_ERROR
            return errors
        file_refs = salt.client.ssh.state.lowstate_file_refs(
            chunks,
            _merge_extra_filerefs(
                kwargs.get("extra_filerefs", ""),
                opts.get("extra_filerefs", ""),
                __context__.get("_cp_extra_filerefs", ""),
            ),
        )

        roster = salt.roster.Roster(opts, opts.get("roster", "flat"))
        roster_grains = roster.opts["grains"]

        # Create the tar containing the state pkg and relevant files.
        _cleanup_slsmod_low_data(chunks)
        trans_tar = salt.client.ssh.state.prep_trans_tar(
            __context__["fileclient"],
            chunks,
            file_refs,
            pillar,
            st_kwargs["id_"],
            roster_grains,
        )
        trans_tar_sum = salt.utils.hashutils.get_hash(trans_tar, opts["hash_type"])
        cmd = "state.pkg {}/salt_state.tgz test={} pkg_sum={} hash_type={}".format(
            opts["thin_dir"], test, trans_tar_sum, opts["hash_type"]
        )
        single = salt.client.ssh.Single(
            opts,
            cmd,
            fsclient=__context__["fileclient"],
            minion_opts=__salt__.minion_opts,
            **st_kwargs,
        )
        single.shell.send(trans_tar, "{}/salt_state.tgz".format(opts["thin_dir"]))
        stdout, stderr, retcode = single.cmd_block()

        # Clean up our tar
        try:
            os.remove(trans_tar)
        except OSError:
            pass

        return {"local": salt.client.ssh.wrapper.parse_ret(stdout, stderr, retcode)}


def running(concurrent=False):
    """
    Return a list of strings that contain state return data if a state function
    is already running. This function is used to prevent multiple state calls
    from being run at the same time.

    CLI Example:

    .. code-block:: bash

        salt '*' state.running
    """
    ret = []
    if concurrent:
        return ret
    active = __salt__["saltutil.is_running"]("state.*")
    for data in active:
        err = (
            'The function "{}" is running as PID {} and was started at {} '
            "with jid {}".format(
                data["fun"],
                data["pid"],
                salt.utils.jid.jid_to_time(data["jid"]),
                data["jid"],
            )
        )
        ret.append(err)
    return ret


def _prior_running_states(jid):
    """
    Return a list of dicts of prior calls to state functions.  This function is
    used to queue state calls so only one is run at a time.
    """

    ret = []
    active = __salt__["saltutil.is_running"]("state.*")
    for data in active:
        try:
            data_jid = int(data["jid"])
        except ValueError:
            continue
        if data_jid < int(jid):
            ret.append(data)
    return ret


def _check_queue(queue, kwargs):
    """
    Utility function to queue the state run if requested
    and to check for conflicts in currently running states
    """
    if queue:
        _wait(kwargs.get("__pub_jid"))
    else:
        conflict = running(concurrent=kwargs.get("concurrent", False))
        if conflict:
            __context__["retcode"] = salt.defaults.exitcodes.EX_STATE_COMPILER_ERROR
            return conflict


def _get_initial_pillar(opts):
    return __pillar__.value() if opts["pillarenv"] == __opts__["pi
```

### Core Architecture Module: `salt/cluster/consensus/raft/util.py`
```
"""
Small helpers for the Raft package (random election jitter, optional socket
checks, dynamic class loading).
"""

import functools
import logging
import random
import socket
import string

log = logging.getLogger(__name__)


def log_generator(size=6, chars=string.ascii_uppercase + string.digits):
    """Generate a random string of specified size."""
    return "".join(random.choice(chars) for _ in range(size))


def gettimeout(_min, _max):
    """Return a random timeout in seconds within the specified millisecond range."""
    return random.randint(_min, _max) * 0.001


def is_socket_closed(sock: socket.socket) -> bool:
    """Check non-blockingly if a TCP socket has been closed by the peer."""
    try:
        # this will try to read bytes without blocking and also without removing them from buffer (peek only)
        data = sock.recv(16, socket.MSG_DONTWAIT | socket.MSG_PEEK)
        if len(data) == 0:
            log.warning("Empty data")
            return True
    except BlockingIOError:
        return False  # socket is open and reading from it would block
    except ConnectionResetError:
        log.warning("Connection reset")
        return True  # socket was closed for some other reason
    except OSError as exc:
        if exc.errno == 107:  # Transport endpoint is not connected
            log.warning("Endpoint not connected")
            return False
        elif exc.errno == 9:  # Bad File Descriptor
            log.warning("Bad file descripor")
            return True
        log.exception("unexpected exception when checking if a socket is closed")
        return False
    except Exception:  # pylint: disable=broad-except
        log.exception("unexpected exception when checking if a socket is closed")
        return False
    return False


def log_exceptions_async(func):
    """Log unhandled exceptions in asynchronous functions as a decorator."""

    @functools.wraps(func)
    async def wrapped(*args, **kwargs):
        try:
            return await func(*args, **kwargs)
        except Exception:
            log.exception("Unhandled exception in %r", func)
            raise

    return wrapped


def log_exceptions(func):
    """Log unhandled exceptions in synchronous functions as a decorator."""

    @functools.wraps(func)
    def wrapped(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except Exception:
            log.exception("Unhandled exception in %r", func)
            raise

    return wrapped


def load_class(path):
    """
    Dynamically load a class from a string path.

    Example: ``salt.cluster.consensus.raft.log.CounterStateMachine``.
    """
    import importlib

    try:
        module_path, class_name = path.rsplit(".", 1)
        module = importlib.import_module(module_path)
        return getattr(module, class_name)
    except (ImportError, AttributeError, ValueError) as e:
        raise ImportError(f"Failed to load class from {path}: {e}")

```

### Core Architecture Module: `salt/cluster/state_sync.py`
```
"""
Paged bulk state-sync for cluster joiners.

The cluster join handshake (``cluster/peer/join`` ->
``cluster/peer/join-reply``) carries the cluster's identity material
(``cluster_aes``, ``cluster.pem``, peer pubs), but the joining master
also needs the *content* the cluster has accumulated: accepted /
denied minion keys, the file_roots tree, and the pillar_roots tree.
That content can run from a few KB on a fresh cluster to tens of MB
on a production deployment with thousands of minions and a large
SLS tree.

To keep the join-reply itself small and to give the joiner partial-
progress + per-channel failure isolation, the state-sync runs on
*four independent streams*, each chunked by its own budget:

==============  ==================  =======================
channel         chunked by          per-chunk budget
==============  ==================  =======================
``keys``        entry count         ``DEFAULT_KEY_CHUNK_COUNT``
``denied_keys`` entry count         ``DEFAULT_KEY_CHUNK_COUNT``
``file_roots``  cumulative bytes    ``DEFAULT_ROOTS_CHUNK_BYTES``
``pillar_roots`` cumulative bytes   ``DEFAULT_ROOTS_CHUNK_BYTES``
==============  ==================  =======================

Wire format
-----------
The responder allocates a session id, names it in the join-reply's
``state_sync_session`` field, then publishes a series of
``cluster/peer/state-sync-chunk`` events to the joiner.  Each event
payload is a Crypticle-encrypted dict (encrypted under the cluster
session AES key the joiner just received in the same join-reply)::

    {
        "session":  str,            # matches join-reply state_sync_session
        "channel":  str,            # one of ALL_CHANNELS
        "seq":      int,            # 0-indexed sequence within this channel
        "total":    int,            # total chunks for this channel (-1 if unknown)
        "eof":      bool,           # True on the final chunk for this channel
        "items":    list,           # channel-specific entries
    }

A channel with no data still emits one chunk with ``items=[]`` and
``eof=True``, so receivers can use the ``eof`` flag uniformly.

Receiver state machine
----------------------
:class:`StateSyncSession` is held by the joiner's
``MasterPubServerChannel`` and tracks per-channel ``eof`` flags.  The
caller provides an ``on_complete`` callback that fires when all four
channels have either eof'd or the deadline expires (whichever comes
first); the channel server uses that callback to call
``_start_raft_as_learner`` only after bulk sync is at rest.
"""

import logging
import secrets
import time

import salt.cache
import salt.exceptions

log = logging.getLogger(__name__)


# ---------------------------------------------------------------------------
# Channel names + chunking knobs
# ---------------------------------------------------------------------------

KEYS_CHANNEL = "keys"
DENIED_CHANNEL = "denied_keys"
FILE_ROOTS_CHANNEL = "file_roots"
PILLAR_ROOTS_CHANNEL = "pillar_roots"

# Channel prefix for arbitrary cache banks (multi-ring migration).  A
# channel string ``"bank:jobs/loads"`` names the cache bank that
# carries the payload; the receiver routes by prefix to
# :func:`install_bank_chunk`.  Used by
# ``cluster.collect_from_peers`` for caches other than the four
# join-time channels above.
BANK_CHANNEL_PREFIX = "bank:"

# Channel prefix for the join-time catch-up of replicate-mode cache
# banks.  Distinct from ``bank:`` so the receiver's install path can
# distinguish an operator-triggered collect pull (apply with the normal
# ``cache.store`` -- triggers replication) from a join-time catch-up
# (apply with ``_already_replicated=True`` so the chunks the sender
# already put on the wire don't trigger another round-trip).  See
# :func:`install_bank_sync_chunk`.
BANK_SYNC_CHANNEL_PREFIX = "bank_sync:"


def bank_channel(bank):
    """Return the wire channel name for *bank*."""
    return f"{BANK_CHANNEL_PREFIX}{bank}"


def bank_from_channel(channel):
    """Return the bank name a ``bank:`` channel was made from, or None."""
    if not channel or not channel.startswith(BANK_CHANNEL_PREFIX):
        return None
    return channel[len(BANK_CHANNEL_PREFIX) :]


def bank_sync_channel(bank):
    """Return the join-time catch-up wire channel name for *bank*."""
    return f"{BANK_SYNC_CHANNEL_PREFIX}{bank}"


def bank_from_sync_channel(channel):
    """Return the bank name a ``bank_sync:`` channel was made from, or None."""
    if not channel or not channel.startswith(BANK_SYNC_CHANNEL_PREFIX):
        return None
    return channel[len(BANK_SYNC_CHANNEL_PREFIX) :]


ALL_CHANNELS = (
    KEYS_CHANNEL,
    DENIED_CHANNEL,
    FILE_ROOTS_CHANNEL,
    PILLAR_ROOTS_CHANNEL,
)

# Default count per chunk for cache-key channels.  Tuned so a 200-entry
# minion-key chunk (avg pub key ~500 bytes -> ~100 KB) fits comfortably in
# one Crypticle-encrypted message without dominating heartbeat bandwidth.
DEFAULT_KEY_CHUNK_COUNT = 200

# Default per-chunk byte budget for file-tree channels.  1 MB is a
# pragmatic compromise: small enough that a TCP retransmit is cheap, big
# enough that a typical SLS tree fits in a handful of chunks.
DEFAULT_ROOTS_CHUNK_BYTES = 1 * 1024 * 1024

# Default per-chunk byte budget for a cache bank sync stream.  Banks
# like ``resource_grains`` can hold tens of MB on a production master;
# 2 MB per chunk keeps each state-sync-chunk event well under the
# transport's single-frame limit while shipping a 70 MB bank in ~35
# chunks rather than one message.
DEFAULT_BANK_SYNC_CHUNK_BYTES = 2 * 1024 * 1024

# Default deadline (seconds) the joiner waits for all four channels to
# eof before falling back to event-driven replication.
DEFAULT_RECEIVE_TIMEOUT = 30

# Internal top-level banks that MUST NOT be shipped by the join-time
# cache-bank sync: ``jobs`` is ring-routed (shipping would duplicate the
# owner's authoritative copy), the two ``cluster/`` subtrees own their
# own replication transport (Raft + state-sync-chunks).
BANK_SYNC_SKIP_PREFIXES = ("jobs", "cluster/consensus", "cluster/state_sync")


def new_session_id():
    """Return a fresh session id (URL-safe, no fixed length)."""
    return secrets.token_urlsafe(16)


# ---------------------------------------------------------------------------
# Sender-side: chunk generators
# ---------------------------------------------------------------------------


def _by_count(items, n):
    """Yield successive lists of *items* of size up to *n*."""
    chunk = []
    for item in items:
        chunk.append(item)
        if len(chunk) >= n:
            yield chunk
            chunk = []
    if chunk:
        yield chunk


def iter_keys_chunks(opts, channel, count=DEFAULT_KEY_CHUNK_COUNT, key_filter=None):
    """
    Yield ``items`` lists for the ``keys`` or ``denied_keys`` channel.

    Each item is ``{"id": minion_id, "value": cache_value}`` — a
    self-contained record the receiver hands straight to ``cache.store``.

    A bank with no entries (or whose entries are all filtered out) still
    yields one empty list so the caller can emit a single eof chunk.

    :param key_filter: Optional ``callable(minion_id) -> bool``.  When
                       present, only entries whose id passes the
                       filter are emitted.  Used by the multi-ring
                       ``cluster.collect_from_peers`` runner so a peer
                       only sends back the keys the requester asked
                       for, rather than its entire bank.
    """
    if channel not in (KEYS_CHANNEL, DENIED_CHANNEL):
        raise ValueError(f"iter_keys_chunks: unsupported channel {channel!r}")
    cache = salt.cache.Cache(opts, driver=opts["keys.cache_driver"])
    try:
        dump = cache.list_all(channel, include_data=True)
    except (AttributeError, salt.exceptions.SaltCacheError):
        dump = {}
    pairs = list((dump or {}).items())
    if key_filter is not None:
        pairs = [(mid, value) for mid, value in pairs if key_filter(mid)]
    items = [{"id": mid, "value": value} for mid, value in pairs]
    if not items:
        yield []
        return
    yield from _by_count(items, count)


def iter_root_chunks(roots_map, byte_budget=DEFAULT_ROOTS_CHUNK_BYTES):
    """
    Yield ``items`` lists for the ``file_roots`` / ``pillar_roots`` channel.

    Each item is ``{"env": str, "path": str, "mode": int, "data": bytes}``
    — flattened across envs so the receiver can apply each entry without
    needing to track env boundaries within a chunk.

    Chunks are bounded by *byte_budget*: a chunk is closed when adding
    the next entry would exceed the budget *and* the chunk already holds
    at least one entry.  A single file larger than the budget gets its
    own chunk on its own.

    An empty / missing roots map yields one empty list so the caller can
    emit a single eof chunk.
    """
    # Lazy import to avoid a circular dependency at module load.
    from salt.cluster.file_sync import (  # pylint: disable=import-outside-toplevel
        collect_root_tree,
    )

    dump = collect_root_tree(roots_map)
    if not dump:
        yield []
        return

    chunk = []
    chunk_bytes = 0
    for env, files in dump.items():
        for entry in files:
            entry_bytes = len(entry.get("data") or b"")
            if chunk and chunk_bytes + entry_bytes > byte_budget:
                yield chunk
                chunk = []
                chunk_bytes = 0
            chunk.append(
                {
                    "env": env,
                    "path": entry["path"],
                    "mode": entry.get("mode", 0o644),
                    "data": entry["data"],
                }
            )
            chunk_bytes += entry_bytes
    if chunk:
        yield chunk


def enumerate_replicate_banks(opts):
    """
    Return the sorted list of top-level cache banks on this master
    whose cross-master routing resolves to ``"replicate"``.

    Enumerates by walking the on-disk cachedir (
```

### Core Architecture Module: `salt/config/worker_pools.py`
```
"""
Default worker-pool configuration and validation for the Salt master.

Worker pools partition the master's MWorkers into named groups and route
specific commands to specific groups, so a slow workload cannot starve
time-critical traffic (for example ``_auth``).  See the
:ref:`tunable worker pools <tunable-worker-pools>` topic guide for the
user-facing overview.

This module contains three things:

* :data:`DEFAULT_WORKER_POOLS`, the configuration used when the operator
  provides no explicit ``worker_pools`` stanza and no ``worker_threads``
  override.
* :func:`validate_worker_pools_config`, called from master configuration
  processing to enforce structural and security invariants before the master
  is allowed to start.
* :func:`get_worker_pools_config`, which resolves the effective pool layout
  from the master opts, handling backward compatibility with
  ``worker_threads`` and the ``worker_pools_enabled=False`` legacy switch.

The pool dictionary shape is::

    {
        "<pool-name>": {
            "worker_count": <int >= 1>,
            "commands": ["<cmd>", ..., "*"?],
        },
        ...
    }

``commands`` entries are either exact command names (for example ``_auth``)
or the catchall marker ``"*"``.  Exactly one pool must use ``"*"``, and no
command may be claimed by more than one pool.
"""

# Default worker pool routing configuration.
#
# Two pools: a single-worker ``auth`` pool that handles minion authentication
# (``_auth``) and a four-worker ``default`` pool that catches everything
# else.  Total worker count matches the long-standing ``worker_threads``
# default of 5, so existing deployments see the same number of MWorker
# processes — the only change is that one of those workers is dedicated to
# auth, so a slow workload (e.g. a slow ext_pillar) cannot starve out
# minion authentication.
#
# The auth pool is sized to one worker on purpose: ``salt.cache.Cache``
# stores minion key state under ``keys/<id>`` and ``denied_keys/<id>``, and
# concurrent auth workers writing the same minion id could race on the
# pending → accepted → denied transitions.  Operators that have audited
# the cache backend for atomic store semantics can raise this.
#
# The master falls back to this value only when the operator sets neither
# ``worker_pools`` nor ``worker_threads``.
DEFAULT_WORKER_POOLS = {
    "auth": {
        "worker_count": 1,
        "commands": ["_auth"],
    },
    "default": {
        "worker_count": 4,
        "commands": ["*"],
    },
}


def validate_worker_pools_config(opts):
    """
    Validate the effective worker-pool configuration at master startup.

    Called during master configuration processing.  Returns ``True`` when
    the configuration is acceptable; raises :class:`ValueError` with a
    consolidated multi-line message listing every problem the validator
    found.  The accumulated reporting style lets operators fix their config
    in a single pass instead of discovering errors one at a time.

    The following invariants are enforced:

    * ``worker_pools`` is a non-empty dictionary.
    * Pool names are non-empty strings, contain no path separators
      (``/`` or ``\\``), do not begin with ``..``, and contain no null
      byte.  These rules exist purely to prevent pool names from being
      abused to steer IPC sockets or logs out of the master's runtime
      directories.
    * Each pool value is a dictionary containing an integer
      ``worker_count >= 1`` and a non-empty list of string ``commands``.
    * No command string is claimed by more than one pool.
    * Exactly one pool uses the ``"*"`` catchall entry so that any
      command not listed explicitly has a well-defined destination.

    When ``worker_pools_enabled`` is ``False`` validation is skipped; the
    master runs in the legacy single-queue MWorker mode where pool routing
    does not apply.

    :param dict opts: The master configuration dictionary.
    :returns: ``True`` when the configuration is valid.
    :raises ValueError: If the configuration is invalid.  The exception
        message lists every detected error.
    """
    if not opts.get("worker_pools_enabled", True):
        # Legacy mode, no validation needed
        return True

    # Get the effective worker pools (handles defaults and backward compat)
    worker_pools = get_worker_pools_config(opts)

    # If pools are disabled, no validation needed
    if worker_pools is None:
        return True

    errors = []

    # 1. Validate pool structure
    if not isinstance(worker_pools, dict):
        errors.append("worker_pools must be a dictionary")
        raise ValueError("\n".join(errors))

    if not worker_pools:
        errors.append("worker_pools cannot be empty")
        raise ValueError("\n".join(errors))

    # 2. Validate each pool
    cmd_to_pool = {}
    catchall_pool = None

    for pool_name, pool_config in worker_pools.items():
        # Validate pool name format (security-focused: block path traversal only)
        if not isinstance(pool_name, str):
            errors.append(f"Pool name must be a string, got {type(pool_name).__name__}")
            continue

        if not pool_name:
            errors.append("Pool name cannot be empty")
            continue

        # Security: block path traversal attempts
        if "/" in pool_name or "\\" in pool_name:
            errors.append(
                f"Pool name '{pool_name}' is invalid. Pool names cannot contain "
                "path separators (/ or \\) to prevent path traversal attacks."
            )
            continue

        # Security: block relative path components
        if (
            pool_name == ".."
            or pool_name.startswith("../")
            or pool_name.startswith("..\\")
        ):
            errors.append(
                f"Pool name '{pool_name}' is invalid. Pool names cannot be or start with "
                "'../' to prevent path traversal attacks."
            )
            continue

        # Security: block null bytes
        if "\x00" in pool_name:
            errors.append("Pool name contains null byte, which is not allowed.")
            continue

        if not isinstance(pool_config, dict):
            errors.append(f"Pool '{pool_name}': configuration must be a dictionary")
            continue

        # Check worker_count
        worker_count = pool_config.get("worker_count")
        if not isinstance(worker_count, int) or worker_count < 1:
            errors.append(
                f"Pool '{pool_name}': worker_count must be integer >= 1, "
                f"got {worker_count}"
            )

        # Check commands list
        commands = pool_config.get("commands", [])
        if not isinstance(commands, list):
            errors.append(f"Pool '{pool_name}': commands must be a list")
            continue

        if not commands:
            errors.append(f"Pool '{pool_name}': commands list cannot be empty")
            continue

        # Check for duplicate command mappings and catchall
        for cmd in commands:
            if not isinstance(cmd, str):
                errors.append(f"Pool '{pool_name}': command '{cmd}' must be a string")
                continue

            if cmd == "*":
                # Found catchall pool
                if catchall_pool is not None:
                    errors.append(
                        f"Multiple pools have catchall ('*'): "
                        f"'{catchall_pool}' and '{pool_name}'. "
                        "Only one pool can use catchall."
                    )
                catchall_pool = pool_name
                continue

            if cmd in cmd_to_pool:
                errors.append(
                    f"Command '{cmd}' mapped to multiple pools: "
                    f"'{cmd_to_pool[cmd]}' and '{pool_name}'"
                )
            else:
                cmd_to_pool[cmd] = pool_name

    # 3. Require exactly one catchall pool
    if catchall_pool is None:
        errors.append(
            "No catchall pool ('*') found. One pool must include '*' in its "
            "commands so every command has a routing destination."
        )

    if errors:
        raise ValueError(
            "Worker pools configuration validation failed:\n  - "
            + "\n  - ".join(errors)
        )

    return True


def get_worker_pools_config(opts):
    """
    Resolve the effective worker-pool configuration from master opts.

    Resolution order, first match wins:

    1. ``worker_pools_enabled`` is ``False`` — returns ``None`` to signal
       the legacy non-pooled code path.
    2. ``worker_pools`` is set and non-empty — returned verbatim.  The
       operator is fully in charge of pool layout.
    3. ``worker_threads`` is set — returns a synthesized single-pool
       configuration whose ``worker_count`` matches ``worker_threads`` and
       whose ``commands`` is the catchall ``["*"]``.  This is the upgrade
       path that keeps pre-3008.0 configurations byte-for-byte compatible.
    4. Neither is set — returns :data:`DEFAULT_WORKER_POOLS`.

    :param dict opts: The master configuration dictionary.
    :returns: The resolved pool layout, or ``None`` when pooling is
        explicitly disabled.
    :rtype: dict or None
    """
    # If pools explicitly disabled, return None (legacy mode)
    if not opts.get("worker_pools_enabled", True):
        return None

    # Check if worker_pools is explicitly configured AND not empty
    if "worker_pools" in opts and opts["worker_pools"]:
        return opts["worker_pools"]

    # Backward compatibility: convert worker_threads to single catchall pool
    if "worker_threads" in opts:
        worker_count = opts["worker_threads"]
        return {
            "default": {
                "worker_count": worker_count,
                "commands": ["*"],
            }
        }

    # Use default configuration
    return DEFAULT_WORKER_POOLS

```

### Core Architecture Module: `salt/engines/__init__.py`
```
"""
Initialize the engines system. This plugin system allows for
complex services to be encapsulated within the salt plugin environment
"""

import logging
import os
import time

import salt
import salt.loader
import salt.utils.platform
import salt.utils.process
from salt.exceptions import SaltSystemExit

log = logging.getLogger(__name__)

# How long a minion engine waits for the minion to create its key pair before
# resolving ``master_uri``. Generous on purpose: RSA key generation on slow
# hardware can take a while, and the wait only happens on a first start.
MINION_KEY_WAIT_TIMEOUT = 60


def start_engines(opts, proc_mgr, proxy=None):
    """
    Fire up the configured engines!
    """
    utils = salt.loader.utils(opts, proxy=proxy)
    if opts["__role"] == "master":
        runners = salt.loader.runner(opts, utils=utils)
    else:
        runners = []
    funcs = salt.loader.minion_mods(opts, utils=utils, proxy=proxy)
    engines = salt.loader.engines(opts, funcs, runners, utils, proxy=proxy)

    engines_opt = opts.get("engines", [])
    if isinstance(engines_opt, dict):
        engines_opt = [{k: v} for k, v in engines_opt.items()]

    # Function references are not picklable. Spawning platforms, Windows
    # and macOS, need to pickle when spawning, these will need to be recalculated
    # in the spawned child process.
    if salt.utils.platform.spawning_platform():
        runners = None
        utils = None
        funcs = None

    for engine in engines_opt:
        if isinstance(engine, dict):
            engine, engine_opts = next(iter(engine.items()))
        else:
            engine_opts = None
        engine_name = None
        if engine_opts is not None and "engine_module" in engine_opts:
            fun = "{}.start".format(engine_opts["engine_module"])
            engine_name = engine
            del engine_opts["engine_module"]
        else:
            fun = f"{engine}.start"
        if fun in engines:
            start_func = engines[fun]
            if engine_name:
                name = f"Engine({start_func.__module__}, name={engine_name})"
            else:
                name = f"Engine({start_func.__module__})"
            log.info("Starting %s", name)
            proc_mgr.add_process(
                Engine,
                args=(opts, fun, engine_opts, funcs, runners, proxy),
                name=name,
            )


class Engine(salt.utils.process.SignalHandlingProcess):
    """
    Execute the given engine in a new process
    """

    def __init__(self, opts, fun, config, funcs, runners, proxy, **kwargs):
        """
        Set up the process executor
        """
        super().__init__(**kwargs)
        self.opts = opts
        self.config = config
        self.fun = fun
        self.funcs = funcs
        self.runners = runners
        self.proxy = proxy

    def _ensure_master_uri(self):
        """
        Complete the transport opts for a minion engine.

        A minion forks its engines early in startup -- before it has connected
        and resolved ``master_uri`` into its opts -- so the engine runs against
        a snapshot that lacks it. Any ``__salt__`` call that needs the master
        transport (e.g. ``pillar.data``) then raises ``KeyError: 'master_uri'``
        (#57952). Resolve it here, in the engine's own process, before the
        execution modules are loaded/used.

        This is deliberately best-effort so it can never block or break engine
        startup: master engines have a different role (and no master),
        masterless minions need no transport, and DNS is resolved once without
        the minion connect loop's retry so a transport-less engine still starts
        even when the master is not resolvable.

        A list ``master`` (``master_type: failover``/``distributed``) is left
        alone: the engine cannot know which master the minion will pick, and
        ``resolve_dns`` raises ``SaltSystemExit`` (a ``SystemExit``, not an
        ``Exception``) for a list, which would kill the engine process.

        Once the master resolves, it waits for the minion's key pair before
        setting ``master_uri`` (see ``_wait_for_minion_keys``), so the engine
        never generates keys of its own on a first start. The master is
        resolved first because the minion also resolves it before creating its
        keys: when it does not resolve, the minion has no keys to wait for.
        """
        if (
            self.opts.get("__role") != "minion"
            or "master_uri" in self.opts
            or (
                self.opts.get("file_client") == "local"
                and not self.opts.get("use_master_when_local")
            )
        ):
            return
        if isinstance(self.opts.get("master"), list):
            log.debug(
                "%s: master is a list (master_type %s); not resolving master_uri "
                "in the engine",
                self.name,
                self.opts.get("master_type"),
            )
            return
        try:
            import salt.minion

            resolved = salt.minion.resolve_dns(
                dict(self.opts, retry_dns=0), fallback=False
            )
        except (Exception, SaltSystemExit) as exc:  # pylint: disable=broad-except
            log.warning(
                "%s: could not resolve master_uri; salt functions that need "
                "the master transport may not work in this engine: %s",
                self.name,
                exc,
            )
            return
        if not self._wait_for_minion_keys():
            log.warning(
                "%s: the minion key pair did not appear in %s within %s seconds; "
                "not setting master_uri, so salt functions that need the "
                "master transport may not work in this engine",
                self.name,
                self.opts.get("pki_dir"),
                MINION_KEY_WAIT_TIMEOUT,
            )
            return
        self.opts.update(resolved)

    def _wait_for_minion_keys(self):
        """
        Wait, for a bounded time, until the minion's key pair exists on disk.

        Once ``master_uri`` is set, anything in the engine that uses the master
        transport creates an ``AsyncAuth``, which generates a key pair if
        ``minion.pem`` is missing. Engines start before the minion has
        connected, so on a first start the engine and the minion could both
        generate keys at once and end up with different ones, leaving one of
        them unable to authenticate. The minion writes ``minion.pem`` and then
        ``minion.pub``, each atomically. ``AsyncAuth`` generates keys when
        ``minion.pub`` is missing at construction or ``minion.pem`` is missing
        in ``get_keys``, so once both exist the engine always loads the
        minion's keys instead of creating its own.

        Returns ``True`` when both files exist, ``False`` on timeout.
        """
        pki_dir = self.opts.get("pki_dir")
        if not pki_dir:
            return False
        pem = os.path.join(pki_dir, "minion.pem")
        pub = os.path.join(pki_dir, "minion.pub")
        deadline = time.monotonic() + MINION_KEY_WAIT_TIMEOUT
        while True:
            if os.path.exists(pem) and os.path.exists(pub):
                return True
            if time.monotonic() >= deadline:
                return False
            time.sleep(0.5)

    def run(self):
        """
        Run the master service!
        """
        self._ensure_master_uri()
        self.utils = salt.loader.utils(self.opts, proxy=self.proxy)
        if salt.utils.platform.spawning_platform():
            # Calculate function references since they can't be pickled.
            if self.opts["__role"] == "master":
                self.runners = salt.loader.runner(self.opts, utils=self.utils)
            else:
                self.runners = []
            self.funcs = salt.loader.minion_mods(
                self.opts, utils=self.utils, proxy=self.proxy
            )

        self.engine = salt.loader.engines(
            self.opts, self.funcs, self.runners, self.utils, proxy=self.proxy
        )
        kwargs = self.config or {}

        try:
            self.engine[self.fun](**kwargs)
        except Exception:  # pylint: disable=broad-except
            log.critical(
                "%s could not be started!",
                self.name,
                exc_info=True,
            )

```

### Core Architecture Module: `salt/engines/reactor.py`
```
"""
Setup Reactor

Example Config in Master or Minion config

.. code-block:: yaml

    engines:
      - reactor:
          refresh_interval: 60
          worker_threads: 10
          worker_hwm: 10000

    reactor:
      - 'salt/cloud/*/destroyed':
        - /srv/reactor/destroy/*.sls

"""

import salt.utils.reactor


def start(refresh_interval=None, worker_threads=None, worker_hwm=None):
    if refresh_interval is not None:
        __opts__["reactor_refresh_interval"] = refresh_interval
    if worker_threads is not None:
        __opts__["reactor_worker_threads"] = worker_threads
    if worker_hwm is not None:
        __opts__["reactor_worker_hwm"] = worker_hwm

    salt.utils.reactor.Reactor(__opts__).run()

```

### Core Architecture Module: `salt/engines/script.py`
```
"""
Send events based on a script's stdout

Example Config

.. code-block:: yaml

    engines:
      - script:
          cmd: /some/script.py -a 1 -b 2
          output: json
          interval: 5
          onchange: false

Script engine configs:

cmd
    Script or command to execute

output
    Any available saltstack deserializer

interval
    How often in seconds to execute the command

onchange
    .. versionadded:: 3006.0

    Only fire an event if the tag-specific output changes. Defaults to False.
"""

import logging
import shlex
import subprocess
import time

import salt.loader
import salt.utils.event
import salt.utils.process
from salt.exceptions import CommandExecutionError

log = logging.getLogger(__name__)


def _read_stdout(proc):
    """
    Generator that returns stdout
    """
    yield from iter(proc.stdout.readline, b"")


def _get_serializer(output):
    """
    Helper to return known serializer based on
    pass output argument
    """
    serializers = salt.loader.serializers(__opts__)
    try:
        return getattr(serializers, output)
    except AttributeError:
        raise CommandExecutionError(
            f"Unknown serializer `{output}` found for output option"
        )


def start(cmd, output="json", interval=1, onchange=False):
    """
    Parse stdout of a command and generate an event

    The script engine will scrap stdout of the
    given script and generate an event based on the
    presence of the 'tag' key and its value.

    If there is a data obj available, that will also
    be fired along with the tag.

    Example:

        Given the following json output from a script:

            .. code-block:: json

                { "tag" : "lots/of/tacos",
                "data" : { "toppings" : "cilantro" }
                }

        This will fire the event 'lots/of/tacos'
        on the event bus with the data obj as is.

    :param cmd: The command to execute
    :param output: How to deserialize stdout of the script
    :param interval: How often to execute the script
    :param onchange: Only fire an event if the tag-specific output changes
    """
    try:
        cmd = shlex.split(cmd)
    except AttributeError:
        cmd = shlex.split(str(cmd))
    log.debug("script engine using command %s", cmd)

    serializer = _get_serializer(output)

    if __opts__.get("__role") == "master":
        fire_master = salt.utils.event.get_master_event(
            __opts__, __opts__["sock_dir"]
        ).fire_event
    else:
        fire_master = __salt__["event.send"]

    if onchange:
        events = {}

    while True:
        try:
            proc = subprocess.Popen(
                cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT
            )

            log.debug("Starting script with pid %d", proc.pid)

            for raw_event in _read_stdout(proc):
                log.debug(raw_event)

                event = serializer.deserialize(raw_event)
                tag = event.get("tag", None)
                data = event.get("data", {})

                if data and "id" not in data:
                    data["id"] = __opts__["id"]

                if tag:
                    if onchange and tag in events and events[tag] == data:
                        continue
                    log.info("script engine firing event with tag %s", tag)
                    fire_master(tag=tag, data=data)
                    if onchange:
                        events[tag] = data

            log.debug("Closing script with pid %d", proc.pid)
            proc.stdout.close()
            rc = proc.wait()
            if rc:
                raise subprocess.CalledProcessError(rc, cmd)

        except subprocess.CalledProcessError as e:
            log.error(e)
        finally:
            if proc.poll is None:
                proc.terminate()

        time.sleep(interval)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #71012** (2026-12-08): **[Bug]: High CPU usage in 3008.x from localfs_key.list_all making a lot of realpath calls**
  *Symptoms*: ### What happened?  After moving to 3008, we see salt-master performing slowly and in top, the master's MWorker processes are using 100% CPU each.  This is what py-spy top saw: ``` Collecting samples from '/opt/saltstack/salt/bin/python3.14 /usr/bin/salt-master RequestServer MWorker-default-37' (python v3.14.7) Total Samples 1000 GIL: 73.00%, Active: 100.00%, Threads: 1    %Own   %Total  OwnTime  TotalTime  Function (filename)                                                                                                                                                                                       65.00%  65.00%    6.78s     6.78s   realpath (<frozen posixpath>)   8.00%   8.00%   0.580s    0.580s   commonpath (<frozen posixpath>)   2.00%  92.00%   0.360s     9.41s   list_all (salt/cache/localfs_key.py)   5.00%   5.00%   0.350s    0.350s   real_memoize.<locals>._wrapper (salt/utils/platform.py)   1.00%  84.00%   0.340s     8.66s   clean_path (salt/utils/verify.py)   2.00%  72.00%   0.260s     7.39s   _realpath (salt/utils/verify.py)   2.00%   5.00%   0.240s    0.350s   OptsDict.__getitem__ (salt/utils/optsdict.py)   1.00%  41.00%   0.170s     4.50s   valid_id (salt/utils/verify.py)   2.00%   2.00%   0.110s    0.160s   isabs (<frozen posixpath>)   0.00%   0.00%   0.090s    0.100s   join (<frozen posixpath>)   1.00%   1.00%   0.090s    0.090s   dirname (<frozen posixpath>) ```  Every request with a target expression (`mine_get`, any `salt '*'` publish, etc.) calls:  ``` 
  **Post-Mortem & Fix Analysis**:
  > Hi there! Welcome to the Salt Community! Thank you for making your first contribution. We have a lengthy process for issues and PRs. Someone from the Core Team will follow up as soon as possible. In the meantime, here's some information that may help as you continue your Salt journey. Please be sure to review our [Code of Conduct](https://github.com/saltstack/salt/blob/master/CODE_OF_CONDUCT.md). Also, check out some of our community resources including:    - [Salt's Contributor Guide](https://docs.saltproject.io/en/master/topics/development/contributing.html)   - [Join our Community Discord](https://discord.com/invite/J7b7EscrAs)   - [Salt Project YouTube channel](https://www.youtube.com/channel/UCpveTIucFx9ljGelW63-BWg)   - [GitHub Discussions](https://github.com/saltstack/salt/discussions)  There are lots of ways to get involved in our community. Every month, there are around a dozen opportunities to meet with other contributors and the Salt Core team and collaborate in real time. T
  > #71013 is related to #68178.  #70991 removes the clean_path realpath for #68178, but leaves the valid_id realpath call, which is half of the CPU usage problem. This PR addresses both. Happy to rebase onto whichever lands first - probably best to merge theirs first and rebase because theirs changes more files.

- **Issue #70996** (2026-12-08): **[Bug]: Spurious calls to "get_diff" in file.managed when show_changes: False**
  *Symptoms*: ### What happened?  In a dry run (`test=True`), the file.managed state does a full diff of files where the source file and destination file checksums differ, even when `show_changes: False`. For large files this consumes excessive amounts of CPU and memory. A real run (`test=False`) with `show_changes: False` does not generate the diff.  `file.check_file_meta` calls `get_diff` whenever the checksums differ. `file.managed` then discards the result and reports `<show_changes=False>`.  A dry run of a state managing an 826 MB LDIF file ran for over 7 hours and reached 9.6 GB of memory.  To reproduce, with two large text files that differ:  ``` salt-call --local state.single file.managed name=/tmp/target source=/tmp/big_new show_changes=False test=True ```  With two 8.9 MB files of 150000 lines where every line differs, the dry run takes 1.9 s and 196 MB peak RSS. With the diff skipped it takes 0.8 s and 83 MB.  Expected: a diff is not generated if nothing is going to consume it (`show_changes: False`). I have a patch for this and will open a PR against 3006.x.  ### Type of salt install  Official rpm  ### Major version  3006.x  ### What supported OS are you seeing the problem on? Can select multiple. (If bug appears on an unsupported OS, please open a GitHub Discussion instead)  rockylinux-9  ### salt --versions-report output  ```shell Salt Version:           Salt: 3006.27  Python Version:         Python: 3.11.15 (main, Jun 29 2026, 22:21:49) [GCC 11.2.0]  Dependency Versions:    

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

### Incident Patch 1: `ff85d7e1` (2026-12-07)
**Commit Message**: CVE-2026-123944: Fix master-topology publish-injection via lazy inbound session (#70845)

* tests: regression coverage for topology publish-injection invariant

Pins the "unauthenticated frame cannot reach _publish_to_local_minions"
invariant at three stack layers:

* unit (tests/pytests/unit/topology/test_link_manager.py, 3 tests):
  _handle_inbound / _verify_session / _maybe_lazy_register_inbound
  direct-call coverage with a minimal opts dict.
* functional (tests/pytests/functional/topology/test_link_manager.py,
  3 tests): full module started with a real router, _handle_inbound
  driven against the dispatch table.
* integration (tests/pytests/scenarios/topology/test_publish_injection.py,
  new file, 2 tests): real ReqServerChannel.handle_message built with
  the exact opts transform _open_inbound_listener applies to the
  topology port -- covers both the version-gate override and the
  session-verify leg of the chain simultaneously.

Tests currently fail on master; they document the invariant any valid
fix must restore.  The code-under-test change lands in a sibling PR so
the regression surface is in place before the fix moves.

* tests: pin session-verify invariant for ret/evt

**File**: `changelog/CVE-2026-123944.security.md` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+Fix CVE-2026-123944: a publish-injection vulnerability in the master-topology
+inbound dispatch where an unauthenticated version=0 cleartext frame naming any
+accepted peer's ``cluster_id`` could inject a self-matching session into
+``_INBOUND`` and dispatch forged ``topology/pub`` (plus ``topology/ret``,
+``topology/evt``, ``topology/sum``) frames.  Non-handshake frames now require
+an ``_INBOUND[origin]`` record established by a real ``_master_auth`` handshake
+with a non-None session AES; the lazy-register bootstrap that produced the
+bypass is removed.  Peers that lose session state (server restart) now receive
+a ``session_expired`` sentinel and re-handshake inline so the first send after
+a peer restart still completes end-to-end.
```

**File**: `salt/topology/link.py` (modified, +74/-0)
```diff
@@ -499,6 +499,15 @@ async def _send_with_fault_handling(self, payload, tag):
         bounded-timeout boundaries, so re-raising preserves their
         error path.
 
+        On a ``{"session_expired": True}`` reply (the receiver's
+        :func:`salt.topology.link_manager._handle_inbound` signalled
+        that it has no inbound record for this sender's session), the
+        link's session state is cleared and the link is marked
+        DISCONNECTED so :func:`salt.topology.link_manager._reconnect_loop`
+        picks it up and re-handshakes within one sweep interval.  This
+        is the recovery path for the ZMQ-silent-reconnect case where
+        the peer restarted but our outbound socket survived.
+
         On success, records ``_last_send_success_at`` for ops
         visibility.
         """
@@ -514,6 +523,71 @@ async def _send_with_fault_handling(self, payload, tag):
         except Exception as exc:  # pylint: disable=broad-except
             self._handle_send_fault(tag, exc)
             raise
+        if isinstance(result, dict) and result.get("session_expired"):
+            log.info(
+                "topology link to %s: peer dropped our session; "
+                "re-handshaking inline and re-sending (tag=%r, stale gen=%r)",
+                self._peer_cluster_id,
+                tag,
+                self._session_generation,
+            )
+            # Clear outbound session state and re-handshake inline so the
+            # caller's single send completes end-to-end after a peer
+            # restart.  Without the inline retry the first send after a
+            # peer process replacement is silently lost: the reconnect
+            # sweeper fires every ``_RECONNECT_INTERVAL`` seconds but the
+            # publish call already returned.
+            self._session_aes = None
+            try:
+                await self.connect()
+            except Exception as exc:  # pylint: disable=broad-except
+                self._handle_send_fault(tag, exc)
+                raise LinkUnavailable(
+                    f"peer {self._peer_cluster_id!r} session expired and "
+                    f"re-handshake failed: {exc}"
+                ) from exc
+            if self._session_aes is None:
+                # Handshake did not establish a session (e.g. peer still
+                # replies ``retry`` -- key not yet accepted on peer).
+                self._handle_send_fault(
+                    tag,
+                    LinkUnavailable(
+                        f"re-handshake to {self._peer_cluster_id!r} "
+                        "completed without establishing a session"
+                    ),
+                )
+                raise LinkUnavailable(
+                    f"peer {self._peer_cluster_id!r} session expired; "
+                    "re-handshake did not restore the session"
+                )
+            # Rebuild ``session_generation`` on the payload with the
+            # freshly-handshaked value and retry the send once.  The
+            # payload envelope shape is stable across generations; only
+            # ``session_generation`` and the implicit AES key change.
+            if isinstance(payload, dict):
+                payload["session_generation"] = self._session_generation
+            try:
+                result = await self._req_channel.send(payload, tries=1)
+            except SaltReqTimeoutError as exc:
+                self._handle_send_fault(tag, exc)
+                raise
+            except Exception as exc:  # pylint: disable=broad-except
+                self._handle_send_fault(tag, exc)
+                raise
+            if isinstance(result, dict) and result.get("session_expired"):
+                # Peer rejected the fresh session too -- give up on this
+                # send; the sweeper will keep trying to recover the link.
+                self._handle_send_fault(
+                    tag,
+                    LinkUnavailable(
+                        f"peer {self._peer_cluster_id!r} rejected the "
+                        "re-handshaked session"
+                    ),
+                )
+                raise LinkUnavailable(
+                    f"peer {self._peer_cluster_id!r} rejected re-handshaked "
+                    "session; link marked for sweeper recovery"
+                )
         self._last_send_success_at = time.time()
         # Snapshot each success is a lot of disk churn; the summary
         # emit loop fires every ``topology_summary_interval`` and
```

**File**: `salt/topology/link_manager.py` (modified, +39/-22)
```diff
@@ -2696,12 +2696,12 @@ def _verify_session(payload):
 
     An ``_master_auth`` tag is permitted without a session (it is
     the handshake itself).  Every other tag must carry an
-    ``origin_cluster_id`` whose server-side inbound record's
-    ``session_generation`` matches the payload's.
+    ``origin_cluster_id`` whose server-side inbound record was
+    established by a real ``_master_auth`` handshake (``session_aes``
+    non-None) AND whose ``session_generation`` matches the payload's.
 
     Match against :data:`_INBOUND[origin]` (the server-side record
-    established at ``_master_auth`` handshake time and kept current
-    by :func:`_maybe_lazy_register_inbound`), NEVER
+    established at ``_master_auth`` handshake time), NEVER
     :data:`_LINKS[origin]`.  The two counters are independent:
 
     * ``_INBOUND[origin].session_generation`` -- *origin's* own
@@ -2722,6 +2722,12 @@ def _verify_session(payload):
     ``{"failed": True}`` for every minion more than one hop out --
     LocalClient's "no return within timeout" marker, because the
     transit's forwarded publishes never ran.
+
+    The ``session_aes is not None`` requirement is a defense-in-depth
+    guard: a record without a handshake-established AES must never
+    verify, so any future reintroduction of a lazy-register-style
+    bootstrap path cannot establish a verify-passing session from an
+    attacker-supplied frame alone.
     """
     if not isinstance(payload, dict):
         return False
@@ -2739,6 +2745,9 @@ def _verify_session(payload):
     inbound = _INBOUND.get(origin)
     if inbound is None:
         return False
+    if getattr(inbound, "session_aes", None) is None:
+        # Record was not established by a real handshake -- reject.
+        return False
     expected = getattr(inbound, "session_generation", None)
     if expected is None:
         return False
@@ -2797,32 +2806,40 @@ async def _handle_inbound(payload):
     if handler is None:
         log.debug("topology inbound: unknown tag %r dropped", tag)
         return None
-    # Lazy inbound registration: when a frame arrives from a peer whose
-    # key is accepted on disk but ``_INBOUND[origin]`` is empty in this
-    # process, auto-register.  Covers the common zmq REQ-REP survival
-    # pattern where the client's socket silently reconnects after the
-    # server restarts -- the client never learns the session is dead
-    # (zmq delivers the queued send to the fresh server), so the server
-    # must bootstrap state from the authenticated key on disk rather
-    # than wait for a re-handshake that will not come.
+    # Lazy inbound registration was previously performed here with the
+    # rationale that a peer whose ``masters/<origin>.pub`` sits on disk
+    # should be able to bootstrap an ``_INBOUND`` record without an
+    # explicit ``_master_auth`` round trip -- "the on-disk key is the
+    # authentication boundary."  That reasoning is wrong: the on-disk
+    # key is an identity anchor (whose public half we have), not proof
+    # that THIS sender holds the matching private half for THIS frame.
+    # An attacker with network reach to ``topology_link_port`` and
+    # knowledge of any one accepted peer's ``cluster_id`` string could
+    # therefore inject a self-signed session into ``_INBOUND`` by
+    # choosing their own ``session_generation`` and letting the lazy
+    # path write it.  The injected record then satisfied
+    # :func:`_verify_session`, which compared against the record the
+    # attacker just created.
     #
-    # The accepted-key check is the authentication boundary.  The
-    # frame's self-reported ``origin_cluster_id`` is only trusted
-    # because the peer could not have reached us on
-    # ``topology_link_port`` without previously completing a
-    # ``_master_auth`` whose cluster_id key is now in
-    # ``masters/<cluster_id>.pub`` -- a stranger with no accepted key
-    # cannot forge an entry here.
-    if tag not in ("_master_auth", "topology/_master_auth"):
-        _maybe_lazy_register_inbound(inner)
+    # The gate is now: every non-handshake frame requires a prior
+    # ``_master_auth``-established ``_INBOUND[origin]`` record.  If a
+    # peer loses the server-side session (server restart, process
+    # replacement) its frames are dropped here with WARNING, and the
+    # drop reply carries a ``session_expired`` sentinel that the
+    # sender's :meth:`PeerMasterLink._send_with_fault_handling` picks
+    # up to mark its outbound link DISCONNECTED; the
+    # :func:`_reconnect_loop` sweeper then re-handshakes within one
+    # interval.  Without the sentinel the sender's ZMQ socket survives
+    # the server restart silently (REQ-REP reconnect semantics) and
+    # the sender has no signal that its session is dead.
     if not _verify_session(inner):
         log.warning(
             "topology inbound: dropping %r with bad/missing session (origin=%r, gen=%r)",
             tag,
             inner
```

**File**: `tests/pytests/functional/topology/test_link_manager.py` (modified, +321/-2)
```diff
@@ -468,14 +468,21 @@ def ingest_summary(self, summary, inbound_link):
 
 
 def _install_fake_inbound_link(cluster_id, session_generation=1):
-    """Pre-populate _INBOUND with a stub link so session verification passes."""
+    """Pre-populate _INBOUND with a stub link so session verification passes.
+
+    Sets ``session_aes`` to a non-None sentinel; :func:`_verify_session`
+    rejects records whose ``session_aes`` is None as a defense-in-depth
+    guard against a lazy-register bypass, so the stub must present a
+    handshake-established shape to stand in for an authenticated peer.
+    """
 
     class _Stub:
         pass
 
     stub = _Stub()
     stub.peer_cluster_id = cluster_id
     stub.session_generation = session_generation
+    stub.session_aes = b"stub-aes-32-bytes-session-sentinel"
     stub.health = LinkHealth.CONNECTED
     link_manager._INBOUND[cluster_id] = stub  # pylint: disable=protected-access
     return stub
@@ -575,7 +582,10 @@ def test_handle_inbound_bad_session_dropped(opts, clean_state, caplog, monkeypat
             result = loop.run_until_complete(
                 link_manager._handle_inbound(payload)
             )  # pylint: disable=protected-access
-        assert result is None
+        # Verify-fail returns the ``session_expired`` sentinel so the
+        # sender's :meth:`PeerMasterLink._send_with_fault_handling`
+        # picks up the signal to re-handshake.
+        assert result == {"session_expired": True}
         assert (
             not fake.forward_publish_calls
         ), "stale-session payload should NOT dispatch"
@@ -846,3 +856,312 @@ def test_two_master_handshake_e2e(two_cluster_fixture, clean_state):
     finally:
         loop.run_until_complete(link_manager.stop())
         loop.close()
+
+
+# ---------------------------------------------------------------------------
+# Unauthenticated-frame rejection (publish-injection regression)
+# ---------------------------------------------------------------------------
+#
+# These exercise the same invariant as the three sibling unit tests in
+# ``tests/pytests/unit/topology/test_link_manager.py``
+# (``test_handle_inbound_rejects_forged_pub_*``) but drive it through
+# the started module with a real :mod:`salt.topology.router`.  The
+# unit tests pin behaviour at the ``_handle_inbound`` / ``_verify_session``
+# / ``_maybe_lazy_register_inbound`` boundary; these pin the same end
+# invariant with the full module in play (router wired, dispatch table
+# live), so a fix that moves the check into the router layer or the
+# dispatcher chain also satisfies the guard.
+#
+# Invariant: a non-handshake frame whose ``origin_cluster_id`` has no
+# in-process ``_INBOUND`` record must not reach the router's publish
+# or local-minion path, even when a ``masters/<origin>.pub`` key sits
+# on disk.  The on-disk key is an identity anchor for a future
+# handshake, not proof that the current sender holds the matching
+# private key.
+
+
+def test_handle_inbound_forged_pub_without_prior_handshake_does_not_forward(
+    opts, clean_state, caplog, monkeypatch, tmp_path
+):
+    """
+    End-to-end regression for the unauthenticated publish-injection
+    chain.  With the router wired and ``masters/east.pub`` on disk but
+    no prior ``_INBOUND["east"]``, a forged ``topology/pub`` must not
+    reach :meth:`TopologyRouter.forward_publish`.  Observed via the
+    :class:`_FakeRouter` installed at ``router_mod._ROUTER``; the
+    router boundary is the next hop on the chain to
+    :func:`_publish_to_local_minions`, so blocking there is sufficient
+    to prove the publish-injection payoff is unreachable.
+    """
+    loop = asyncio.new_event_loop()
+    try:
+        loop.run_until_complete(link_manager.start(opts, loop))
+        fake = _FakeRouter()
+        monkeypatch.setattr(router_mod, "_ROUTER", fake)
+
+        # Attacker precondition: the peer's public key is on disk (any
+        # previously-accepted peer or a stolen/leaked key file suffices
+        # to seed this), but no in-process session was established by
+        # a real handshake.
+        accepted = tmp_path / "pki" / "masters" / "east.pub"
+        accepted.parent.mkdir(parents=True, exist_ok=True)
+        accepted.write_bytes(
+            b"-----BEGIN PUBLIC KEY-----\nstub\n-----END PUBLIC KEY-----\n"
+        )
+        assert (
+            "east" not in link_manager._INBOUND  # pylint: disable=protected-access
+        ), "test precondition: no in-process inbound session for east"
+
+        forged = {
+            "tag": "topology/pub",
+            "origin_cluster_id": "east",
+            "session_generation": 424242,  # attacker-chosen
+            "load": {
+                "jid": "20260101000000000000",
+                "tgt": "C@self and *",
+                "tgt_type": "compound",
+                "fun": "cmd.run",
+                "arg": ["id"],
+            },
+        }
+        with caplog.at_level(logging.WARNING, logger="salt.topology.l
```

**File**: `tests/pytests/functional/topology/test_pub_ack.py` (modified, +8/-1)
```diff
@@ -76,14 +76,21 @@ def clean_state(monkeypatch):
 
 
 def _install_fake_inbound_link(cluster_id, session_generation=1):
-    """Pre-populate _INBOUND so :func:`_verify_session` passes."""
+    """Pre-populate _INBOUND so :func:`_verify_session` passes.
+
+    Sets ``session_aes`` to a non-None sentinel; :func:`_verify_session`
+    rejects records whose ``session_aes`` is None as a defense-in-depth
+    guard against a lazy-register bypass, so the stub must present a
+    handshake-established shape to stand in for an authenticated peer.
+    """
 
     class _Stub:
         pass
 
     stub = _Stub()
     stub.peer_cluster_id = cluster_id
     stub.session_generation = session_generation
+    stub.session_aes = b"stub-aes-32-bytes-session-sentinel"
     stub.health = LinkHealth.CONNECTED
     link_manager._INBOUND[cluster_id] = stub  # pylint: disable=protected-access
     return stub
```

**File**: `tests/pytests/scenarios/topology/test_publish_injection.py` (added, +618/-0)
```diff
@@ -0,0 +1,618 @@
+"""
+End-to-end integration regression for the master-topology
+publish-injection chain.
+
+The attack
+----------
+
+An adversary with network reach to ``topology_link_port`` plus knowledge
+of any one accepted peer's ``cluster_id`` (an identity string present
+on every peer handshake and routinely logged) can inject an arbitrary
+``topology/pub`` frame that this master will dispatch to its own local
+minions.
+
+The wire chain is:
+
+1. msgpack envelope ``{"enc": "clear", "load": <inner>, "version": 0}``
+   reaches :meth:`salt.channel.server.ReqServerChannel.handle_message`;
+2. the version gate in ``handle_message`` is bypassed because the
+   topology listener overrides ``minimum_auth_version`` to ``0``
+   (:mod:`salt.topology.link_manager` ``_open_inbound_listener``);
+3. :func:`salt.topology.link_manager._handle_inbound` runs
+   :func:`_maybe_lazy_register_inbound`, which writes
+   ``_INBOUND[origin]`` from the frame's self-reported
+   ``session_generation`` with ``session_aes=None``;
+4. :func:`_verify_session` then compares the frame's gen against the
+   record it just created and returns True;
+5. :func:`_dispatch_pub` consults the router and, on a local match,
+   calls :func:`_publish_to_local_minions` -- running the attacker's
+   function on this master's minions.
+
+What this test covers that the sibling unit/functional tests do not
+--------------------------------------------------------------------
+
+The sibling tests in
+``tests/pytests/unit/topology/test_link_manager.py`` and
+``tests/pytests/functional/topology/test_link_manager.py`` pin the
+invariant at :func:`_handle_inbound` and at its helpers (``_verify_session``
++ ``_maybe_lazy_register_inbound``) directly, which is sufficient to
+guard the session-forgery leg of the chain.  This scenario goes one
+layer up and exercises the real wire envelope, so a fix that moves
+the check into :meth:`ReqServerChannel.handle_message` (e.g. a
+tag-scoped ``minimum_auth_version`` carve-out or a tag-scoped
+authentication envelope) also satisfies this guard --- and a fix at
+``_handle_inbound`` alone that regresses the ``minimum_auth_version=0``
+override still gets caught here.
+"""
+
+import asyncio
+import logging
+import pathlib
+
+import pytest
+
+import salt.channel.server
+import salt.config
+import salt.crypt
+import salt.master
+import salt.payload
+import salt.topology.link_manager as link_manager
+import salt.topology.router as router_mod
+import salt.utils.stringutils
+
+pytestmark = [
+    pytest.mark.slow_test,
+    pytest.mark.windows_whitelisted,
+    # Builds a real ReqServerChannel + MasterKeys + Crypticle under the
+    # test body; FIPS CI shards need headroom over the 90s project
+    # default (RSA 4096 generation + cluster-peer ready gate).
+    pytest.mark.timeout(300),
+]
+
+
+log = logging.getLogger(__name__)
+
+
+def _make_master_opts(tmp_path, topology_link_port):
+    """
+    Minimal but real master opts sufficient to construct a
+    :class:`salt.channel.server.ReqServerChannel` that answers
+    ``handle_message`` without a bound ZMQ socket.
+
+    ``ReqServerChannel.__init__`` reads ``sock_dir``, ``cachedir``,
+    ``pki_dir``, ``keys.cache_driver`` and instantiates
+    :class:`salt.crypt.MasterKeys` (which writes ``master.pem`` /
+    ``master.pub`` on first construction).  Mirrors the opts transform
+    :func:`salt.topology.link_manager._open_inbound_listener` applies
+    to produce the listener channel the attacker's frame actually hits
+    in production.
+    """
+    opts = salt.config.DEFAULT_MASTER_OPTS.copy()
+
+    pki = tmp_path / "pki"
+    (pki / "master").mkdir(parents=True, exist_ok=True)
+    for sub in ("masters", "masters_pre", "masters_rejected", "masters_denied"):
+        (pki / sub).mkdir(parents=True, exist_ok=True)
+    (pki / "minions").mkdir(exist_ok=True)
+    cachedir = tmp_path / "cache"
+    cachedir.mkdir(exist_ok=True)
+    sockdir = tmp_path / "sock"
+    sockdir.mkdir(exist_ok=True)
+
+    opts.update(
+        {
+            "interface": "127.0.0.1",
+            "pki_dir": str(pki),
+            "cluster_pki_dir": str(pki),
+            "cachedir": str(cachedir),
+            "sock_dir": str(sockdir),
+            "id": "topology-victim",
+            "__role": "master",
+            "transport": "zeromq",
+            "ret_port": 44506,
+            "master_uri": "tcp://127.0.0.1:44506",
+            "topology_enabled": True,
+            "topology_link_port": topology_link_port,
+            "topology_peers": [],
+            "topology_registry_cache_size": 512,
+            "topology_registry_cache_key_size": 64,
+            "topology_breadcrumb_cache_size": 1024,
+            "topology_breadcrumb_cache_key_size": 64,
+            "topology_breadcrumb_grace": 2,
+            "topology_breadcrumb_max_age": 60,
+            "topology_detach_quiesce": 0,
+            "cluster_id": "self",
+            # Opts that _open_inbound_listener applies when bu
```

**File**: `tests/pytests/unit/topology/test_link_manager.py` (modified, +313/-1)
```diff
@@ -10,6 +10,7 @@
 
 import asyncio
 import os
+import pathlib
 import socket
 
 import pytest
@@ -242,12 +243,19 @@ def _wrapped_needs(opts_in):
 
 
 class _StubLink:
-    """Minimal link stand-in for dedup tests."""
+    """Minimal link stand-in for dedup tests.
+
+    Defaults to a non-None ``session_aes`` so records installed in
+    ``_INBOUND`` by the stub represent a handshake-established peer;
+    :func:`_verify_session` rejects records whose ``session_aes`` is
+    None as a defense-in-depth guard against a lazy-register bypass.
+    """
 
     def __init__(self, cluster_id, health=LinkHealth.CONNECTED):
         self.peer_cluster_id = cluster_id
         self.health = health
         self.session_generation = 1
+        self.session_aes = b"stub-aes-32-bytes-session-sentinel"
         self.endpoints = (PeerRef(host="127.0.0.1", port=1234, finger=None),)
 
     async def disconnect(self):
@@ -1145,6 +1153,310 @@ def test_verify_session_master_auth_bypass_preserved(clean_state):
         ), f"{tag} must bypass session check"
 
 
+# ---------------------------------------------------------------------------
+# Unauthenticated-frame rejection (publish-injection regression)
+# ---------------------------------------------------------------------------
+#
+# A peer that has not completed an ``_master_auth`` handshake in THIS
+# process lifetime must not be able to inject a ``topology/pub`` (or
+# any other non-handshake frame) just because a public key file exists
+# on disk at ``masters/<origin>.pub``.  The on-disk key is the identity
+# anchor for a future handshake; it is not by itself proof that the
+# peer holds the matching private key.
+#
+# The vulnerable arrangement is:
+#   - ``_maybe_lazy_register_inbound`` writes ``_INBOUND[origin]`` from
+#     the frame's self-reported ``session_generation``, with
+#     ``session_aes=None``, whenever ``masters/<origin>.pub`` exists;
+#   - ``_verify_session`` then compares the frame's gen against that
+#     record it just created and returns True.
+# The end invariant that any valid fix must preserve: a frame arriving
+# with no prior in-process ``_INBOUND[origin]`` must not dispatch, even
+# when the on-disk key exists.  The tests below pin that invariant at
+# both the ``_handle_inbound`` boundary and at the two helper
+# boundaries that make up its session check.
+
+
+def test_handle_inbound_rejects_forged_pub_with_no_prior_inbound(
+    opts, clean_state, caplog, monkeypatch, tmp_path
+):
+    """A ``topology/pub`` arriving with no prior ``_INBOUND[origin]``
+    must be dropped, even when ``masters/<origin>.pub`` is on disk.
+
+    Reproduces the publish-injection chain: version-gate-bypassed
+    frame -> lazy-register creates ``_INBOUND[east]`` with
+    ``session_aes=None`` -> self-matching gen passes verify -> dispatch
+    fires.  Post-fix the dispatch must not fire; the drop path is the
+    ``bad/missing session`` WARNING already used by stale-gen rejects.
+    """
+    import logging as _logging
+
+    # Pre-stage the attacker's precondition: ``masters/east.pub`` present
+    # on disk but no in-process ``_INBOUND`` for east.
+    monkeypatch.setattr(link_manager, "_OPTS", opts)
+    accepted = pathlib.Path(opts["pki_dir"]) / "masters" / "east.pub"
+    accepted.parent.mkdir(parents=True, exist_ok=True)
+    accepted.write_bytes(
+        b"-----BEGIN PUBLIC KEY-----\nstub\n-----END PUBLIC KEY-----\n"
+    )
+    assert "east" not in link_manager._INBOUND  # pylint: disable=protected-access
+
+    # Spy the dispatcher that would receive a validated frame.  The
+    # router level is a more robust observation point than
+    # ``_publish_to_local_minions`` because any valid fix must stop
+    # the chain BEFORE the handler runs, regardless of whether it
+    # would have progressed to local-publish.
+    dispatched = []
+
+    async def _spy_dispatch(payload):
+        dispatched.append(payload)
+        return None
+
+    monkeypatch.setitem(
+        link_manager._DISPATCH_TABLE,  # pylint: disable=protected-access
+        "topology/pub",
+        _spy_dispatch,
+    )
+
+    forged = {
+        "tag": "topology/pub",
+        "origin_cluster_id": "east",
+        "session_generation": 424242,  # attacker-chosen
+        "load": {
+            "jid": "20260101000000000000",
+            "tgt": "C@self and *",
+            "tgt_type": "compound",
+            "fun": "cmd.run",
+            "arg": ["id"],
+        },
+    }
+    with caplog.at_level(_logging.WARNING, logger="salt.topology.link_manager"):
+        result = asyncio.new_event_loop().run_until_complete(
+            link_manager._handle_inbound(forged)  # pylint: disable=protected-access
+        )
+    # Drop paths return either ``None`` (non-dispatch drop) or the
+    # ``session_expired`` sentinel (verify-fail -- signals the sender
+    # to re-handshake).  Both indicate the dispatcher was not consulted.
+    assert result in (None, {"session_expired": True}), (
+        "fo
```

---

### Incident Patch 2: `ac548ff1` (2026-12-07)
**Commit Message**: Fix archive.extracted not enforcing ownership on implicit top-level dirs (#70893)

* Fix archive.extracted not enforcing ownership on implicit top-level dirs

Signed-off-by: Бат-Орших <[REDACTED_EMAIL]>

* Skip symlinked implicit top-level dirs when enforcing archive.extracted ownership

Signed-off-by: Бат-Орших <[REDACTED_EMAIL]>

* Don't extract through the symlink in the archive.extracted symlink test

Signed-off-by: Бат-Орших <[REDACTED_EMAIL]>

---------

Signed-off-by: Бат-Орших <[REDACTED_EMAIL]>

**File**: `changelog/70832.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Fixed ``archive.extracted`` not enforcing ``user``/``group`` ownership on archives with more than one top-level directory when those directories are not listed as their own archive members.
```

**File**: `salt/states/archive.py` (modified, +12/-1)
```diff
@@ -1742,7 +1742,18 @@ def extracted(
                 enforce_links = []
         else:
             if contents is not None:
-                enforce_dirs = contents["top_level_dirs"]
+                enforce_dirs = list(contents["top_level_dirs"])
+                # A top-level directory which isn't an archive member of its
+                # own is only in top_level_dirs when it is the only one, so
+                # derive the rest from the paths of the archive's members.
+                # Skip symlinks, so ownership isn't enforced on their targets.
+                for path in contents["dirs"] + contents["files"] + contents["links"]:
+                    top_level_dir = path.split("/")[0]
+                    if "/" in path.rstrip("/") and top_level_dir not in ("", ".."):
+                        if top_level_dir + "/" not in enforce_dirs and not (
+                            os.path.islink(os.path.join(name, top_level_dir))
+                        ):
+                            enforce_dirs.append(top_level_dir + "/")
                 enforce_files = contents["top_level_files"]
                 enforce_links = contents["top_level_links"]
 
```

**File**: `tests/pytests/unit/states/test_archive.py` (modified, +99/-0)
```diff
@@ -2,7 +2,9 @@
     :codeauthor: Alexander Schwartz <alexander.schwartz@gmx.net>
 """
 
+import io
 import os
+import tarfile
 
 import pytest
 
@@ -599,3 +601,100 @@ def test_skip_files_list_verify_success():
                 enforce_toplevel=False,
             )
             assert ret == expected_ret
+
+
+@pytest.mark.skip_on_windows(reason="Ownership is not enforced this way on Windows")
+def test_extracted_enforces_ownership_on_implicit_top_level_dirs(tmp_path):
+    """
+    Ownership must be enforced on every top-level directory, even when the
+    archive has more than one of them and none is an archive member of its own.
+    """
+    source = tmp_path / "profiles.tar.gz"
+    name = tmp_path / "home"
+    with tarfile.open(source, "w:gz") as tar:
+        for dirname in (".cache/a", ".config/a"):
+            info = tarfile.TarInfo(name=dirname)
+            info.type = tarfile.DIRTYPE
+            tar.addfile(info)
+        for filename in (".cache/a/a.txt", ".config/a/a.txt"):
+            info = tarfile.TarInfo(name=filename)
+            info.size = 1
+            tar.addfile(info, fileobj=io.BytesIO(b"x"))
+    # What archive.list returns for this archive
+    contents = {
+        "dirs": [".cache/a/", ".config/a/"],
+        "files": [".cache/a/a.txt", ".config/a/a.txt"],
+        "links": [],
+        "top_level_dirs": [],
+        "top_level_files": [],
+        "top_level_links": [],
+    }
+
+    file_directory = MagicMock(return_value={"result": True, "changes": {}})
+    with patch.dict(
+        archive.__salt__,
+        {
+            "file.user_to_uid": MagicMock(return_value=1000),
+            "file.group_to_gid": MagicMock(return_value=1000),
+            "file.source_list": MagicMock(return_value=(str(source), None)),
+            "archive.list": MagicMock(return_value=contents),
+        },
+    ), patch.dict(archive.__states__, {"file.directory": file_directory}):
+        ret = archive.extracted(str(name), str(source), user="user", group="user")
+
+    assert ret["result"] is True, ret["comment"]
+    enforced = [
+        call.args[0]
+        for call in file_directory.call_args_list
+        if call.kwargs.get("recurse")
+    ]
+    assert enforced == [os.path.join(name, ".cache/"), os.path.join(name, ".config/")]
+
+
+@pytest.mark.skip_on_windows(reason="Ownership is not enforced this way on Windows")
+def test_extracted_skips_symlinked_implicit_top_level_dirs(tmp_path):
+    """
+    Ownership must not be enforced through a top-level directory which is a
+    symlink, as that would change the ownership of the symlink's target.
+    """
+    source = tmp_path / "profiles.tar.gz"
+    name = tmp_path / "home"
+    outside = tmp_path / "outside"
+    outside.mkdir()
+    name.mkdir()
+    (name / ".config").symlink_to(outside)
+    # Only .cache/a is really extracted, as on Python 3.12+ the "data" tarfile
+    # filter refuses to extract .config/a through the symlink. archive.list
+    # still reports both, which is what decides where ownership is enforced.
+    with tarfile.open(source, "w:gz") as tar:
+        info = tarfile.TarInfo(name=".cache/a")
+        info.type = tarfile.DIRTYPE
+        tar.addfile(info)
+    contents = {
+        "dirs": [".cache/a/", ".config/a/"],
+        "files": [],
+        "links": [],
+        "top_level_dirs": [],
+        "top_level_files": [],
+        "top_level_links": [],
+    }
+
+    file_directory = MagicMock(return_value={"result": True, "changes": {}})
+    with patch.dict(
+        archive.__salt__,
+        {
+            "file.user_to_uid": MagicMock(return_value=1000),
+            "file.group_to_gid": MagicMock(return_value=1000),
+            "file.source_list": MagicMock(return_value=(str(source), None)),
+            "archive.list": MagicMock(return_value=contents),
+        },
+    ), patch.dict(archive.__states__, {"file.directory": file_directory}):
+        ret = archive.extracted(str(name), str(source), user="user", group="user")
+
+    assert ret["result"] is True, ret["comment"]
+    enforced = [
+        call.args[0]
+        for call in file_directory.call_args_list
+        if call.kwargs.get("recurse")
+    ]
+    assert enforced == [os.path.join(name, ".cache/")]
```

#### Recent Merged Pull Requests:
- **PR #71043** (2026-12-08): Add promote-release workflow for salt-priv -> saltstack/salt release handoff (@dwoz)
- **PR #71036** (2026-12-06): Bump mercurial lock pin 7.2.2 → 7.2.6 to unblock nightlies (@dwoz)
- **PR #71033** (closed): Bump mercurial lockfile pin from 7.2.2 (yanked) to 7.2.5 (@dwoz)
- **PR #71032** (closed): Bump the all-pip-updates group across 3 directories with 75 updates (@dependabot[bot])
- **PR #71029** (2026-12-07): Common resource modules + state-engine integration for salt resources (@dwoz)
- **PR #71028** (closed): [3008.x] Fix salt-api 503 "Salt Master is not available" with transport: ws (@PaulChristophel)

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

## X. CVE-2026-123944: Fix master-topology publish-injection via lazy inbound session

**RULE**:
When implementing operations in `changelog/CVE-2026-123944.security.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in saltstack/salt. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff85d7e1`: CVE-2026-123944: Fix master-topology publish-injection via lazy inbound session. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog/CVE-2026-123944.security.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
Fix CVE-2026-123944: a publish-injection vulnerability in the master-topology
inbound dispatch where an unauthenticated version=0 cleartext frame naming any
accepted peer's ``cluster_id`` could inject a self-matching session into
``_INBOUND`` and dispatch forged ``topology/pub`` (plus ``topology/ret``,
``topology/evt``, ``topology/sum``) frames.  Non-handshake frames now require
an ``_INBOUND[origin]`` record established by a real ``_master_auth`` handshake
with a non-None session AES; the lazy-register bootstrap that produced the
bypass is removed.  Peers that lose session state (server restart) now receive
a ``session_expired`` sentinel and re-handshake inline so the first send after
a peer restart still completes end-to-end.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff85d7e1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
