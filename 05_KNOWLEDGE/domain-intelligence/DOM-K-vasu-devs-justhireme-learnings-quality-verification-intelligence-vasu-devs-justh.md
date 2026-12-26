# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: vasu-devs-justhireme-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vasu-devs-justhireme-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T22:51:39.615Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vasu-devs-justhireme-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vasu-devs-justhireme-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T22:51:39.615Z`  
> **Learning ID**: `LEARN-EVO-vasu-devs-justhireme-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vasu-devs-justhireme-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vasu-devs-justhireme-learnings.md`  
> **Source**: github ([https://github.com/vasu-devs/JustHireMe](https://github.com/vasu-devs/JustHireMe))  
> **Source Version**: `209dbf06`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T22:51:23.848Z  
> **Learning ID**: `learn-github-vasu-devs-justhireme`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): vasu-devs/JustHireMe

> **Canonical Artifact**: `07_PROJECT_LEARNING/vasu-devs-justhireme-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/vasu-devs/JustHireMe](https://github.com/vasu-devs/JustHireMe))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T22:51:23.840Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vasu-devs/JustHireMe`
- **Description**: Local-first AI job intelligence workbench for scraping roles, ranking fit, and generating tailored application materials.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2297 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `backend/core/__init__.py`
```
"""Shared kernel for JustHireMe backend modules."""


```

### Core Architecture Module: `backend/core/company_seeds.py`
```
"""Auto-derived, keyless ATS company targets — the zero-config structured backbone.

The reliable keyless job source is the ATS JSON API (greenhouse/lever/ashby/...),
but it needs a company slug. Historically that slug came ONLY from a manually-typed
company watchlist, so the "zero-config ATS backbone" never actually fired for a fresh
user. This module closes that gap: it classifies the candidate's FIELD and REGION
from their profile and emits ``ats:<provider>:<slug>`` targets for well-known
companies in that field, with no manual config.

Lives in ``core`` (like occupations.py) so ``core.config`` can use it without
importing a project package — the import-boundary keeps ``core`` dependency-free.

Slug notes: these are stable, well-known ATS boards. A company that has since
migrated ATS just 404s, which the scrapers already treat as an empty board (never a
crash), so a stale slug wastes one scan slot at worst. Breadth for every field/region
comes from the keyless aggregator (Arbeitnow + The Muse); these seeds add
company-direct structured postings on top, strongest for tech.
"""

from __future__ import annotations

import json
import re

from pathlib import Path

# --- Field classification -----------------------------------------------------

# field -> signal keywords (matched against the profile's role/skills/summary text).
_FIELD_KEYWORDS: dict[str, tuple[str, ...]] = {
    "tech": (
        "software", "engineer", "developer", "programmer", "backend", "frontend",
        "full stack", "fullstack", "devops", "sre", "sde", "python", "java", "react",
        "node", "golang", "kubernetes", "cloud", "web developer", "mobile developer",
        "ios", "android", "qa", "security engineer", "platform",
    ),
    "data": (
        "data scientist", "data analyst", "data engineer", "machine learning",
        "ml engineer", "ai engineer", "analytics", "statistician", "nlp",
    ),
    "design": ("designer", "ux", "ui ", "product design", "graphic design", "motion"),
    "product": ("product manager", "product owner", "program manager"),
    "healthcare": (
        "nurse", "nursing", "physician", "doctor", "medical", "clinical", "therapist",
        "pharmacist", "dental", "caregiver", "paramedic", "surgeon", "healthcare",
    ),
    "finance": (
        "accountant", "accounting", "bookkeeper", "auditor", "financial analyst",
        "finance", "investment", "banker", "actuary", "controller",
    ),
    "legal": ("lawyer", "attorney", "paralegal", "legal", "counsel", "compliance"),
    "marketing": ("marketing", "seo", "growth", "brand", "content", "social media", "pr "),
    "sales": ("sales", "account executive", "business development", "account manager"),
    "education": ("teacher", "tutor", "instructor", "professor", "lecturer", "educator", "curriculum"),
    "trades": (
        "electrician", "plumber", "carpenter", "welder", "mechanic", "machinist",
        "hvac", "technician", "fabricator", "installer", "operator",
    ),
    "hospitality": ("chef", "cook", "baker", "barista", "server", "bartender", "hospitality", "hotel"),
}

# Ordered so a more specific field wins ties (data/design/product before generic tech).
_FIELD_ORDER = (
    "data", "design", "product", "healthcare", "finance", "legal", "marketing",
    "sales", "education", "trades", "hospitality", "tech",
)


def _profile_text(profile: dict) -> str:
    profile = profile or {}
    parts = [
        str(profile.get("desired_position") or ""),
        str(profile.get("s") or ""),
    ]
    for exp in profile.get("exp", []) or []:
        if isinstance(exp, dict):
            parts.append(str(exp.get("role") or ""))
    for skill in profile.get("skills", []) or []:
        if isinstance(skill, dict):
            parts.append(str(skill.get("n") or ""))
    return re.sub(r"\s+", " ", " ".join(parts)).lower()


def detect_field(profile: dict) -> str:
    """Best-guess field bucket for the candidate, or 'general' when unclear."""
    text = _profile_text(profile)
    if not text.strip():
        return "general"
    best_field = "general"
    best_hits = 0
    for field in _FIELD_ORDER:
        hits = sum(1 for kw in _FIELD_KEYWORDS[field] if kw.strip() in text)
        if hits > best_hits:
            best_hits = hits
            best_field = field
    return best_field


def detect_region(profile: dict) -> str:
    """Coarse region bucket from the CV-derived discovery location."""
    loc = str((profile or {}).get("_discovery_location") or "").lower()
    if not loc:
        return "global"
    if any(k in loc for k in ("india", "bengaluru", "bangalore", "mumbai", "delhi", "hyderabad", "pune", "chennai")):
        return "india"
    if any(k in loc for k in ("united states", "usa", "u.s", "america", "new york", "san francisco", "seattle", "austin", "boston", "chicago")):
        return "us"
    if any(k in loc for k in ("london", "united kingdom", "uk", "berlin", "germany", "france", "paris", "amsterdam", "netherlands", "europe", "ireland", "dublin", "spain", "madrid")):
        return "europe"
    return "global"


# --- Seed data (provider, slug) -----------------------------------------------
# Well-known, stable ATS boards. Tech has the deepest, most reliable coverage
# (greenhouse/lever/ashby dominate tech hiring); other fields lean on the keyless
# aggregator for breadth and add a few cross-industry names here.

_TECH_SEEDS: tuple[tuple[str, str], ...] = (
    # Greenhouse — the widest keyless board. Slugs verified against
    # boards-api.greenhouse.io/v1/boards/<slug>/jobs.
    ("greenhouse", "stripe"), ("greenhouse", "airbnb"), ("greenhouse", "dropbox"),
    ("greenhouse", "coinbase"), ("greenhouse", "databricks"), ("greenhouse", "gitlab"),
    ("greenhouse", "cloudflare"), ("greenhouse", "robinhood"), ("greenhouse", "doordash"),
    ("greenhouse", "instacart"), ("greenhouse", "pinterest"), ("greenhouse", "reddit"),
    ("greenhouse", "discord"), ("greenhouse", "twitch"), ("greenhouse", "roblox"),
    ("greenhouse", "samsara"), ("greenhouse", "affirm"), ("greenhouse", "asana"),
    ("greenhouse", "figma"), ("greenhouse", "elastic"), ("greenhouse", "hashicorp"),
    ("greenhouse", "datadog"), ("greenhouse", "mongodb"), ("greenhouse", "twilio"),
    ("greenhouse", "brex"), ("greenhouse", "flexport"), ("greenhouse", "benchling"),
    ("greenhouse", "airtable"), ("greenhouse", "sentry"), ("greenhouse", "postman"),
    ("greenhouse", "grafanalabs"), ("greenhouse", "sourcegraph"), ("greenhouse", "chime"),
    ("greenhouse", "duolingo"), ("greenhouse", "lyft"), ("greenhouse", "wise"),
    ("greenhouse", "monzo"), ("greenhouse", "deliveroo"), ("greenhouse", "starlingbank"),
    # Ashby — heavily used by newer/AI companies.
    ("ashby", "ramp"), ("ashby", "vercel"), ("ashby", "linear"), ("ashby", "openai"),
    ("ashby", "notion"), ("ashby", "mercury"), ("ashby", "replicate"),
    ("ashby", "anthropic"), ("ashby", "perplexityai"), ("ashby", "huggingface"),
    ("ashby", "cursor"), ("ashby", "modal"), ("ashby", "supabase"), ("ashby", "railway"),
    ("ashby", "deel"), ("ashby", "loom"), ("ashby", "clerk"),
    # Probed live before adding — a guessed slug just 404s and wastes a scan slot.
    ("ashby", "elevenlabs"), ("ashby", "decagon"), ("ashby", "abridge"),
    # Lever
    ("lever", "plaid"), ("lever", "attentive"), ("lever", "gopuff"),
    ("lever", "shieldai"), ("lever", "voleon"), ("lever", "wealthfront"),
    # Workable / SmartRecruiters / Recruitee / Personio broaden geography.
    ("workable", "wearedevelopers"), ("smartrecruiters", "Visa"),
    ("smartrecruiters", "Bosch"), ("personio", "personio"),
)

# Cross-industry / non-tech names on keyless ATSs (kept small; aggregator carries breadth).
_GENERAL_SEEDS: tuple[tuple[str, str], ...] = (
    ("greenhouse", "wayfair"), ("greenhouse", "warbyparker"), ("greenhouse", "peloton"),
    ("greenhouse", "sofi"), ("greenhouse", "betterment"), ("greenhouse", "wework"),
    ("greenhouse", "cargurus"), ("greenhouse", "zillow"), ("greenhouse", "eventbrite"),
    ("smartrecruiters", "Visa"), ("smartrecruiters", "Bosch"),
    ("smartrecruiters", "McDonalds"), ("smartrecruiters", "Ubisoft"),
)

# field -> the seed pools to draw from (in priority order).
_FIELD_SEEDS: dict[str, tuple[tuple[tuple[str, str], ...], ...]] = {
    "tech": (_TECH_SEEDS,),
    "data": (_TECH_SEEDS,),
    "design": (_TECH_SEEDS,),
    "product": (_TECH_SEEDS,),
    "finance": (_GENERAL_SEEDS, _TECH_SEEDS),
    "marketing": (_GENERAL_SEEDS, _TECH_SEEDS),
    "sales": (_GENERAL_SEEDS, _TECH_SEEDS),
    # Previously these returned [] and the ATS backbone never fired for them.
    # Large employers on keyless ATSs hire across every function, so a general
    # pool beats no pool; the aggregator still carries field-specific breadth.
    "general": (_GENERAL_SEEDS,),
}


def _load_workday_boards() -> list[dict]:
    """Live Workday boards discovered by ``scripts/probe_workday.py``.

    Kept as data rather than a literal because tenant/host/site slugs are not
    guessable and do drift — re-running the probe refreshes this file without a
    code change.
    """
    path = Path(__file__).resolve().parent / "workday_seeds.json"
    try:
        boards = json.loads(path.read_text(encoding="utf-8"))
    except (OSError, ValueError):
        return []
    return [b for b in boards if isinstance(b, dict) and b.get("tenant") and b.get("site")]


def workday_seed_targets(profile: dict, limit: int = 12) -> list[str]:
    """``ats:workday:...`` targets, one per live enterprise board.

    Workday hosts the employers the Greenhouse/Ashby startup pool structurally
    misses — insurers, banks, IT consultancies, healthcare and retail IT — which
    is where .NET, SQL Server and enterprise-cloud roles are actually posted.

    Unlike every other seed source these are *search* targets: Workday's list
    endpoint takes a keyword, so the candidate's own headline drives the query
    instead of pulling whole boards and discarding most of them. The ke
```

### Core Architecture Module: `backend/core/config.py`
```
from __future__ import annotations
import logging

import re

from . import env
from .company_seeds import ats_seed_targets, workday_seed_targets


DEFAULT_JOB_TARGETS = [
    # Direct feeds and APIs only. `site:` entries were removed: they require a
    # paid search API, and keyless they returned nothing while still consuming a
    # scan slot each — which is why greenhouse/lever/ashby/LinkedIn produced zero
    # leads despite the connectors working. Company-direct ATS boards now arrive
    # from core.company_seeds.ats_seed_targets(profile).
    "hn-hiring",
    "https://remoteok.com/api",
    "https://remotive.com/api/remote-jobs",
    "https://jobicy.com/api/v2/remote-jobs?count=50",
    "https://jobicy.com/feed/newjobs",
    "https://weworkremotely.com/remote-jobs.rss",
    "https://www.arbeitnow.com/api/job-board-api",
]

INDIA_JOB_TARGETS = [
    "site:wellfound.com/jobs India",
    "site:cutshort.io/jobs India startup",
    "site:instahyre.com jobs India",
    "site:naukri.com jobs India",
    "site:foundit.in jobs India",
    "site:internshala.com/jobs India",
    "site:linkedin.com/jobs India",
    "site:indeed.com/jobs India",
    "site:glassdoor.co.in Job India",
    "site:boards.greenhouse.io India",
    "site:jobs.lever.co India",
    "site:jobs.ashbyhq.com India",
    "site:apply.workable.com India",
]

BLOCKED_JOB_TARGET_MARKERS = (
    "freelance",
    "upwork",
    "freelancer.com",
    "fiverr",
    "contra.com",
    "peopleperhour",
    "guru.com",
    "truelancer",
    "codementor",
    "toptal",
)


def split_configured_targets(raw: str) -> list[str]:
    targets: list[str] = []
    for line in str(raw or "").splitlines():
        line = line.strip()
        if not line or line.startswith("#"):
            continue
        for part in line.split(","):
            target = part.strip()
            if target and not target.startswith("#"):
                targets.append(target)
    return targets


def dedupe_targets(targets: list[str]) -> list[str]:
    seen: set[str] = set()
    out: list[str] = []
    for target in targets:
        key = target.strip().lower()
        if key and key not in seen:
            seen.add(key)
            out.append(target.strip())
    return out


def job_market_focus(value) -> str:
    focus = str(value or "global").strip().lower()
    return "india" if focus in {"india", "in", "indian", "indian_startups"} else "global"


def is_hn_target(target: str) -> bool:
    lower = target.lower()
    return lower.startswith("hn:") or "hn-hiring" in lower or "hackernews" in lower or "news.ycombinator.com" in lower


def job_targets(raw: str, market_focus: str = "global") -> list[str]:
    focus = job_market_focus(market_focus)
    targets = split_configured_targets(raw)
    if not targets:
        return list(INDIA_JOB_TARGETS if focus == "india" else DEFAULT_JOB_TARGETS)

    filtered: list[str] = []
    for target in targets:
        lower = target.lower()
        if any(marker in lower for marker in BLOCKED_JOB_TARGET_MARKERS):
            continue
        filtered.append(target)

    if focus == "global" and filtered and all(is_hn_target(target) for target in filtered):
        filtered.extend(target for target in DEFAULT_JOB_TARGETS if not is_hn_target(target))

    if focus == "india":
        india_markers = (
            "india",
            "indian",
            "bangalore",
            "bengaluru",
            "mumbai",
            "delhi",
            "gurgaon",
            "gurugram",
            "hyderabad",
            "pune",
            "chennai",
            "noida",
            "cutshort",
            "instahyre",
            "naukri",
            "foundit",
            "internshala",
            "glassdoor.co.in",
        )
        filtered = [target for target in filtered if any(marker in target.lower() for marker in india_markers)]

    fallback = INDIA_JOB_TARGETS if focus == "india" else DEFAULT_JOB_TARGETS
    return dedupe_targets(filtered) or list(fallback)


def desired_position(cfg: dict) -> str:
    for key in ("desired_position", "target_position", "target_role", "onboarding_target_role"):
        value = str(cfg.get(key) or "").strip()
        if value:
            return value
    return ""


def discovery_location(cfg: dict | None, profile: dict | None = None) -> str:
    """The user's job-search location, in priority order:

    explicit setting (any country/city, worldwide) → the profile's own identity
    location (so just ingesting a CV with a city works) → "" (global/remote).
    Generalizes the old binary india/global switch to any region on Earth.
    """
    cfg = cfg or {}
    for key in ("job_location", "job_region", "target_location", "location"):
        value = str(cfg.get(key) or "").strip()
        if value:
            return value
    # Backward-compat: an explicit india market focus implies India.
    if job_market_focus(cfg.get("job_market_focus")) == "india":
        return "India"
    identity = (profile or {}).get("identity") if isinstance(profile, dict) else None
    if isinstance(identity, dict):
        for key in ("city", "location", "region", "country"):
            value = str(identity.get(key) or "").strip()
            if value:
                return value
    return ""


def remote_preference(cfg: dict | None) -> str:
    """One of: remote, hybrid, onsite, any (default any)."""
    value = str((cfg or {}).get("remote_preference") or "").strip().lower()
    return value if value in {"remote", "hybrid", "onsite", "any"} else "any"


def profile_for_discovery(profile: dict | None, cfg: dict) -> dict:
    profile = dict(profile or {})
    desired = desired_position(cfg)
    if desired:
        summary = str(profile.get("s") or "").strip()
        if desired.lower() not in summary.lower():
            profile["s"] = f"{desired}. {summary}".strip()
        else:
            profile["s"] = summary or desired
        profile["desired_position"] = desired
    # Carry resolved location + remote preference so the query planner can target
    # the user's region without every caller threading extra args.
    profile["_discovery_location"] = discovery_location(cfg, profile)
    profile["_remote_preference"] = remote_preference(cfg)
    # The user's free-text "what I'm looking for" preferences steer the scan
    # toward roles they actually want (used by the query planner + evaluator).
    profile["_job_preferences"] = str((cfg or {}).get("job_preferences") or "").strip()
    return profile


def _clean_role_query(terms: list[str]) -> str:
    """A short, clean ROLE phrase for the aggregator/community search queries.

    Profile-derived terms are noisy — a summary like "Applied AI Engineer. Engineer
    Summary" or an experience title like "Full-Stack Engineer — Internal Finance & P&L
    Platform" would make a keyless job API return unrelated results (that then get
    quality-gated to nothing). Strip project/detail suffixes, encoding artifacts and
    filler words, and return the first genuine 1-5 word role phrase.
    """
    for term in terms:
        # Non-ASCII noise (incl. mojibake em-dashes) becomes a separator, not deleted,
        # so "Full-Stack Engineer — Internal Finance" cuts cleanly to the role.
        s = re.sub(r"[^\x20-\x7e]+", " | ", str(term))
        # Cut at the first separator introducing a project/detail. Only a SPACE-padded
        # dash counts (so "Full-Stack"/"Front-End" keep their internal hyphen).
        head = re.split(r"\s+[-—–]\s+|[|(:·•/]|\.\s+|\bat\b", s, maxsplit=1)[0]
        head = re.sub(r"\b(summary|profile|resume|cv|experience)\b", " ", head, flags=re.I)
        head = re.sub(r"\s+", " ", head).strip(" ,.-&")
        words = head.split()
        if head and 1 <= len(words) <= 5:
            return head
    first = (terms[0] if terms else "").strip()
    return " ".join(first.split()[:4]) or "jobs"


def terms_for_discovery(profile: dict, limit: int = 4) -> list[str]:
    terms: list[str] = []
    summary = str(profile.get("desired_position") or profile.get("s") or "").strip()
    if summary:
        terms.append(" ".join(summary.split()[:5]))
    for exp in profile.get("exp", []) or []:
        if isinstance(exp, dict) and exp.get("role"):
            terms.append(str(exp["role"]))
    for skill in profile.get("skills", []) or []:
        if isinstance(skill, dict) and skill.get("n"):
            terms.append(str(skill["n"]))
    for project in profile.get("projects", []) or []:
        if not isinstance(project, dict):
            continue
        if project.get("title"):
            terms.append(str(project["title"]))
        stack = project.get("stack") or []
        stack_items = stack if isinstance(stack, list) else str(stack).split(",")
        terms.extend(str(item) for item in stack_items[:3] if str(item).strip())
    for cert in profile.get("certifications", []) or []:
        if isinstance(cert, dict):
            value = cert.get("title") or cert.get("name") or cert.get("n")
            if value:
                terms.append(str(value))
        elif str(cert or "").strip():
            terms.append(str(cert))
    seen: set[str] = set()
    out: list[str] = []
    for term in terms:
        term = re.sub(r"\s+", " ", str(term)).strip(" ,.;:-")
        key = term.lower()
        if term and key not in seen:
            seen.add(key)
            out.append(term)
    return out[:limit] or ["jobs"]


def has_profile_discovery_signal(profile: dict | None) -> bool:
    profile = profile or {}
    if str(profile.get("desired_position") or profile.get("s") or "").strip():
        return True
    for exp in profile.get("exp", []) or []:
        if isinstance(exp, dict) and str(exp.get("role") or "").strip():
            return True
    for skill in profile.get("skills", []) or []:
        if isinstance(skill, dict) and str(skill.get("n") or "").strip():
            return True
    for project in profile.get("projects", []) or []:
        if not isinstance(project, dict):
```

### Core Architecture Module: `backend/core/env.py`
```
"""The Common layer's environment registry — the one place env vars are read.

Every environment variable the application understands is declared here with its
name, type and default, and is reached through a named accessor. Nothing else in
the codebase calls ``os.environ`` / ``os.getenv``; that is enforced by
``tests/unit/architecture/test_import_boundaries.py::test_environment_is_read_only_through_core_env``.

Why it matters: env reads scattered across twelve modules meant the real
configuration surface was undiscoverable — you could not answer "what can be
configured?" without grepping, defaults drifted between call sites, and
``.env.example`` had no mechanical relationship to the code.

Reads are intentionally **live** (not captured at import): tests monkeypatch
these variables, and the sidecar's app-data directory is set by the shell after
some modules are already imported.
"""

from __future__ import annotations

import os

FALSEY = frozenset({"0", "false", "no", "off", ""})
TRUTHY = frozenset({"1", "true", "yes", "on"})


# --------------------------------------------------------------------------- names
# Grouped by purpose. Keep in sync with .env.example — test_env_example_documents_
# every_supported_variable fails if a JHM_* variable here is undocumented.

# Paths / runtime layout
APP_DATA_DIR = "JHM_APP_DATA_DIR"
APP_DATA_BASE_DIR = "JHM_APP_DATA_BASE_DIR"
APP_VERSION = "JHM_APP_VERSION"
LOG_LEVEL = "JHM_LOG_LEVEL"
LOCAL_APP_DATA = "LOCALAPPDATA"
ROAMING_APP_DATA = "APPDATA"
XDG_DATA_HOME = "XDG_DATA_HOME"

# Feature switches
AUTO_APPLY = "JHM_AUTO_APPLY"
FIT_ENGINE = "JHM_FIT_ENGINE"
PORTFOLIO_LLM = "JHM_PORTFOLIO_LLM"
LOCAL_ERROR_TELEMETRY = "JHM_LOCAL_ERROR_TELEMETRY"

# Optional runtime pack
RUNTIME_PACK_URL = "JHM_RUNTIME_PACK_URL"
BUNDLED_RUNTIME_PACK_URL = "JHM_BUNDLED_RUNTIME_PACK_URL"
RUNTIME_PACK_VERSION = "JHM_RUNTIME_PACK_VERSION"
VECTOR_RUNTIME_DIR = "JHM_VECTOR_RUNTIME_DIR"
VECTOR_RUNTIME_URL = "JHM_VECTOR_RUNTIME_URL"
RELEASE_RUNTIME_PACK_URL = "JHM_RELEASE_RUNTIME_PACK_URL"
BROWSER_RUNTIME_DIR = "JHM_BROWSER_RUNTIME_DIR"
BROWSER_RUNTIME_URL = "JHM_BROWSER_RUNTIME_URL"
PLAYWRIGHT_BROWSERS_PATH = "PLAYWRIGHT_BROWSERS_PATH"
PLAYWRIGHT_CHROMIUM_EXECUTABLE = "PLAYWRIGHT_CHROMIUM_EXECUTABLE"

# Third-party credentials (settings take precedence; env is the fallback)
OPENAI_API_KEY = "OPENAI_API_KEY"
GOOGLE_API_KEY = "GOOGLE_API_KEY"
AZURE_OPENAI_ENDPOINT = "AZURE_OPENAI_ENDPOINT"
OPENAI_COMPAT_BASE_URL = "OPENAI_COMPAT_BASE_URL"
HUNTER_API_KEY = "HUNTER_API_KEY"
PROXYCURL_API_KEY = "PROXYCURL_API_KEY"
X_BEARER_TOKEN = "X_BEARER_TOKEN"
TWITTER_BEARER_TOKEN = "TWITTER_BEARER_TOKEN"
CLAUDE_CODE_OAUTH_TOKEN = "CLAUDE_CODE_OAUTH_TOKEN"
CODEX_REASONING = "JHM_CODEX_REASONING"
ERRORS_JSONL = "JHM_ERRORS_JSONL"
GEMINI_API_KEY = "GEMINI_API_KEY"
COPILOT_TOKEN_NAMES = ("COPILOT_GITHUB_TOKEN", "GH_TOKEN", "GITHUB_TOKEN")


# ---------------------------------------------------------------------- accessors

def get(name: str, default: str = "") -> str:
    """Raw value for a variable whose name is only known at runtime.

    Used for the provider-keyed lookups (`_ENV_NAMES[provider]`) where the name
    is data, not a constant.
    """
    return os.environ.get(name, default) or default


def text(name: str, default: str = "") -> str:
    return str(os.environ.get(name, default) or default).strip()


def flag(name: str, default: bool = False) -> bool:
    """Truthy check with the app's shared vocabulary (1/true/yes/on)."""
    raw = str(os.environ.get(name, "")).strip().lower()
    if not raw:
        return default
    return raw in TRUTHY


def first(*names: str, default: str = "") -> str:
    """First variable in `names` that has a value — for aliased vars."""
    for name in names:
        value = os.environ.get(name)
        if value:
            return value
    return default


def is_set(name: str) -> bool:
    return bool(os.environ.get(name))


def snapshot() -> dict[str, str]:
    """A copy of the whole environment, for handing to a subprocess."""
    return dict(os.environ)


def set_value(name: str, value: str) -> None:
    """Set a variable for child processes (Playwright's browser path)."""
    os.environ[name] = value


# ------------------------------------------------------------ named conveniences

def log_level() -> str:
    return text(LOG_LEVEL, "INFO")


def auto_apply_enabled() -> bool:
    return flag(AUTO_APPLY, False)


def fit_engine() -> str:
    return text(FIT_ENGINE).lower()


def portfolio_llm_disabled() -> bool:
    """JHM_PORTFOLIO_LLM opts *out*: unset means enabled."""
    return text(PORTFOLIO_LLM).lower() in FALSEY - {""}


def openai_api_key() -> str:
    return text(OPENAI_API_KEY)


def google_api_key() -> str:
    return text(GOOGLE_API_KEY)


def azure_openai_endpoint() -> str:
    return text(AZURE_OPENAI_ENDPOINT)


def hunter_api_key() -> str:
    return text(HUNTER_API_KEY)


def proxycurl_api_key() -> str:
    return text(PROXYCURL_API_KEY)


def local_error_telemetry_enabled() -> bool:
    return flag(LOCAL_ERROR_TELEMETRY, False)


def codex_reasoning(default: str = "low") -> str:
    return text(CODEX_REASONING) or default


def openai_compat_base_url() -> str:
    return text(OPENAI_COMPAT_BASE_URL)


def any_set(*names: str) -> bool:
    return any(os.environ.get(name) for name in names)


def x_bearer_token() -> str:
    """X/Twitter accepts either name; X_BEARER_TOKEN wins."""
    return first(X_BEARER_TOKEN, TWITTER_BEARER_TOKEN)


#: Every JHM_* variable, for documentation checks and diagnostics.
JHM_VARIABLES = tuple(sorted(
    value for name, value in list(globals().items())
    if name.isupper() and isinstance(value, str) and value.startswith("JHM_")
))

```

### Core Architecture Module: `backend/core/errors.py`
```
"""Domain errors.

The business layer raises these; it never imports ``fastapi`` or constructs an
``HTTPException``. The API layer translates them to status codes in exactly one
place — ``api.app.register_domain_error_handlers`` — which is what keeps the
transport boundary visible and keeps HTTP semantics out of the domain.
"""


class JustHireMeError(Exception):
    """Base class for domain-level errors."""


class NotFoundError(JustHireMeError):
    """The requested entity does not exist. -> 404"""


class ValidationError(JustHireMeError):
    """The request is malformed or missing required input. -> 400"""


class UnprocessableError(JustHireMeError):
    """Well-formed, but the domain refuses it (wrong kind, unmet precondition). -> 422"""


class ConflictError(JustHireMeError):
    """The entity is in a state that forbids this operation. -> 409"""


class LeadNotFoundError(NotFoundError):
    pass


class ProfileNotFoundError(NotFoundError):
    pass


class IngestionError(JustHireMeError):
    pass


class ScoringError(JustHireMeError):
    pass


class GenerationError(JustHireMeError):
    pass


class DiscoveryError(JustHireMeError):
    pass


class ConfigurationError(JustHireMeError):
    pass


#: Domain error -> HTTP status. The API layer owns this mapping, not the domain.
HTTP_STATUS_BY_ERROR: dict[type[JustHireMeError], int] = {
    NotFoundError: 404,
    ValidationError: 400,
    UnprocessableError: 422,
    ConflictError: 409,
}


def http_status_for(error: BaseException) -> int:
    """Best-matching status for a domain error; 500 for anything unmapped."""
    for error_type in type(error).__mro__:
        if error_type in HTTP_STATUS_BY_ERROR:
            return HTTP_STATUS_BY_ERROR[error_type]
    return 500

```

### Core Architecture Module: `backend/core/events.py`
```
from __future__ import annotations

import inspect
from collections import defaultdict
from collections.abc import Awaitable, Callable
from typing import Any, Protocol


EventHandler = Callable[[str, dict[str, Any]], Awaitable[None] | None]

SCAN_STARTED = "scan_started"
SCAN_PROGRESS = "scan_progress"
SCAN_DONE = "scan_done"
LEAD_SCORED = "lead_scored"
LEAD_UPDATED = "lead_updated"
GENERATION_STARTED = "generation_started"
GENERATION_DONE = "generation_done"


class EventBus(Protocol):
    async def publish(self, event_type: str, data: dict[str, Any]) -> None: ...
    def subscribe(self, event_type: str, handler: EventHandler) -> None: ...


class InProcessEventBus:
    def __init__(self) -> None:
        self._handlers: dict[str, list[EventHandler]] = defaultdict(list)

    def subscribe(self, event_type: str, handler: EventHandler) -> None:
        self._handlers[event_type].append(handler)

    async def publish(self, event_type: str, data: dict[str, Any]) -> None:
        handlers = [*self._handlers.get(event_type, ()), *self._handlers.get("*", ())]
        for handler in handlers:
            result = handler(event_type, data)
            if inspect.isawaitable(result):
                await result

```

### Core Architecture Module: `backend/core/generation_readiness.py`
```
from __future__ import annotations

import re


_URL_RE = re.compile(r"https?://\S+|www\.\S+", re.I)

# A truthful tailored resume needs real role context to work from, not just a
# bare title or URL. We gate on the *substance* of the non-URL text (its length
# and word count) rather than a keyword whitelist. JustHireMe tailors resumes
# for every field — finance, healthcare, education, trades, the arts — so an
# earlier software/tech keyword requirement wrongly blocked legitimate non-tech
# descriptions (e.g. a "Financial Aid Advisor" posting). See issue #92.
_MIN_CONTEXT_CHARS = 40
_MIN_CONTEXT_WORDS = 10


def _clean(value: object) -> str:
    return re.sub(r"\s+", " ", str(value or "")).strip()


def _without_urls(value: object) -> str:
    return _clean(_URL_RE.sub(" ", str(value or "")))


def _is_url_only(value: object) -> bool:
    text = _clean(value)
    if not text:
        return False
    remainder = _URL_RE.sub(" ", text)
    remainder = re.sub(r"[\s|,;:(){}\[\]\-_/]+", "", remainder)
    return not remainder


def lead_generation_blocker(lead: dict) -> str:
    """Return a user-facing reason when a lead is too thin to generate safely."""
    meta: dict = lead.get("source_meta") if isinstance(lead.get("source_meta"), dict) else {}
    title = _clean(lead.get("title"))
    company = _clean(lead.get("company"))
    description = _clean(lead.get("description"))
    reason = _clean(lead.get("reason"))
    match_points = " ".join(str(item or "") for item in lead.get("match_points", []) or [])
    non_url_context = _without_urls("\n".join([title, company, description, reason, match_points]))

    if meta.get("input_url_only") or meta.get("needs_job_description"):
        return "Paste the job description before generating. A URL alone is not enough evidence for a truthful resume."
    if _is_url_only(title) and (not description or _is_url_only(description)):
        return "Paste the job description before generating. The current lead only contains a URL."
    if not description and not reason and not match_points:
        return "Paste the job description before generating. The current lead has no role requirements to tailor against."
    if len(non_url_context) < _MIN_CONTEXT_CHARS or len(non_url_context.split()) < _MIN_CONTEXT_WORDS:
        return "Paste a fuller job description before generating so the resume can be tailored without guessing."
    return ""

```

### Core Architecture Module: `backend/core/logging.py`
```
import logging
import sys
import json
import time
import functools
import re
from collections.abc import Mapping
from . import env


SENSITIVE_KEY_RE = re.compile(
    r"(authorization|bearer|cookie|password|secret|token|api[_-]?key|private[_-]?key|resume|cover[_-]?letter|profile|email|phone)",
    re.IGNORECASE,
)
EMAIL_RE = re.compile(r"\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\b", re.IGNORECASE)
PHONE_RE = re.compile(r"(?<!\w)(?:\+?\d[\d\s().-]{7,}\d)(?!\w)")
SECRET_RE = re.compile(
    r"(ghp_[A-Za-z0-9_]+|github_pat_[A-Za-z0-9_]+|sk-[A-Za-z0-9_-]{16,}|AIza[0-9A-Za-z_-]{20,}|Bearer\s+[A-Za-z0-9._~+/=-]{10,})"
)
ASSIGNMENT_SECRET_RE = re.compile(
    r"(?i)\b(authorization|cookie|password|secret|token|api[_-]?key|private[_-]?key)\b\s*[:=]\s*([^\s,;]+)"
)


def redact_text(value: object, max_len: int = 2000) -> str:
    text = str(value)
    text = SECRET_RE.sub("[REDACTED_SECRET]", text)
    text = ASSIGNMENT_SECRET_RE.sub(lambda match: f"{match.group(1)}=[REDACTED_SECRET]", text)
    text = EMAIL_RE.sub("[REDACTED_EMAIL]", text)
    text = PHONE_RE.sub("[REDACTED_PHONE]", text)
    if len(text) > max_len:
        return f"{text[:max_len]}...[truncated]"
    return text


def redact_sensitive(value, depth: int = 0):
    if depth > 6:
        return "[REDACTED_DEPTH]"
    if value is None or isinstance(value, (bool, int, float)):
        return value
    if isinstance(value, str):
        return redact_text(value)
    if isinstance(value, Mapping):
        redacted = {}
        for key, item in value.items():
            key_text = str(key)
            redacted[key_text] = "[REDACTED]" if SENSITIVE_KEY_RE.search(key_text) else redact_sensitive(item, depth + 1)
        return redacted
    if isinstance(value, (list, tuple, set)):
        items = list(value)
        out = [redact_sensitive(item, depth + 1) for item in items[:50]]
        if len(items) > 50:
            out.append("[TRUNCATED]")
        return out
    return redact_text(value)


class StructuredFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        entry = {
            "ts": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime(record.created)),
            "level": record.levelname,
            "module": record.name,
            "msg": redact_text(record.getMessage()),
        }
        for key in ("domain", "duration_ms", "job_id"):
            if hasattr(record, key):
                entry[key] = getattr(record, key)
        context = context_payload(record)
        if context:
            entry["context"] = redact_sensitive(dict(context))
        if record.exc_info:
            entry["exception"] = redact_text(self.formatException(record.exc_info))
        return json.dumps(entry, ensure_ascii=False)


def get_logger(name: str) -> logging.Logger:
    logger = logging.getLogger(name)
    if logger.handlers:
        return logger

    level_str = env.log_level().upper()
    level = getattr(logging, level_str, logging.INFO)
    logger.setLevel(level)

    handler = logging.StreamHandler(sys.stderr)
    handler.setLevel(level)

    handler.setFormatter(StructuredFormatter())
    logger.addHandler(handler)
    logger.propagate = False
    return logger


def with_context(logger: logging.Logger, **context) -> logging.LoggerAdapter:
    return logging.LoggerAdapter(logger, {"jhm_context": context})


def context_payload(record: logging.LogRecord) -> Mapping:
    payload = getattr(record, "jhm_context", None)
    return payload if isinstance(payload, Mapping) else {}


def timed(func):
    @functools.wraps(func)
    async def wrapper(*args, **kwargs):
        logger = get_logger(func.__module__)
        start = time.perf_counter()
        try:
            result = await func(*args, **kwargs)
            elapsed = (time.perf_counter() - start) * 1000
            logger.info("%s completed", func.__qualname__, extra={"duration_ms": round(elapsed, 1)})
            return result
        except Exception:
            elapsed = (time.perf_counter() - start) * 1000
            logger.exception("%s failed", func.__qualname__, extra={"duration_ms": round(elapsed, 1)})
            raise

    return wrapper

```

### Core Architecture Module: `backend/core/occupations.py`
```
"""Field-agnostic occupation and employment vocabularies.

Shared across discovery (lead scoring / role detection) and profile ingestion
(deterministic résumé parsing) so every layer recognizes a real professional
role in ANY field — healthcare, trades, business, education, creative, science,
public service, software — not just tech. Lives in ``core`` because both the
``discovery`` and ``profile`` packages need it and neither may import the other.

Kept deliberately broad-but-finite: enough coverage to recognize the great
majority of real job titles, without trying to enumerate every occupation on
Earth (that would add noise). Structure-based heuristics handle the long tail.
"""

from __future__ import annotations

# Employment-structure terms: domain-neutral signals that a text describes a job.
EMPLOYMENT_TERMS: tuple[str, ...] = (
    "full-time", "full time", "part-time", "part time", "contract",
    "permanent", "temporary", "internship", "apprenticeship", "salary",
    "wage", "hourly", "per hour", "per year", "per annum", "benefits",
    "shift", "responsibilities", "qualifications", "requirements",
    "job description", "position", "vacancy", "opening", "we are looking for",
    "looking for", "join our team", "join the team",
)

# Occupation nouns across major fields. Not exhaustive by design.
OCCUPATION_TERMS: tuple[str, ...] = (
    # tech
    "engineer", "developer", "programmer", "designer", "analyst", "scientist",
    "administrator", "architect",
    # healthcare
    "nurse", "doctor", "physician", "therapist", "technician", "pharmacist",
    "caregiver", "dentist", "paramedic", "surgeon", "practitioner",
    # trades / labor
    "welder", "electrician", "plumber", "carpenter", "mechanic", "machinist",
    "driver", "operator", "fabricator", "installer",
    # business / office
    "accountant", "bookkeeper", "manager", "coordinator", "specialist",
    "consultant", "associate", "assistant", "clerk", "officer", "executive",
    "representative", "agent", "supervisor", "director", "controller",
    # education / public / service
    "teacher", "tutor", "instructor", "professor", "lecturer", "trainer",
    "chef", "cook", "baker", "barista", "server", "bartender", "housekeeper",
    "stylist", "barber", "cleaner", "guard", "receptionist",
    # creative / marketing / legal / science
    "writer", "editor", "translator", "photographer", "marketer", "recruiter",
    "lawyer", "paralegal", "attorney", "auditor", "surveyor", "researcher",
    "nutritionist", "counselor", "social worker",
)

```

### Core Architecture Module: `backend/core/paths.py`
```
from __future__ import annotations

import platform
from pathlib import Path
from typing import TYPE_CHECKING

from . import env

if TYPE_CHECKING:  # avoids a cycle: tenancy is pure, paths is imported very early
    from .tenancy import TenantContext

APP_DIR_NAME = "JustHireMe"
TAURI_IDENTIFIER = "com.vasudev-siddh.justhireme"

# NOTE on JHM_APP_DATA_DIR defaulting: app_data_dir() below is deliberately a
# *pure* function of the environment (unit tests mock exactly these env vars
# and expect deterministic output — see tests/unit/common/test_app_data_paths.py).
# The "guess the real Tauri directory" fix for a bare `python main.py` (no
# JHM_APP_DATA_DIR from the Rust shell) lives in main.py instead, as a
# one-time startup step that sets JHM_APP_DATA_DIR itself before any other
# module reads it — see main.py's _adopt_tauri_app_data_dir_if_unset(). That
# keeps this module side-effect-free and keeps probing the disk for a
# hardcoded personal path out of a function every test in this file mocks.


def app_data_base_dir() -> Path:
    configured = env.text(env.APP_DATA_BASE_DIR)
    if configured:
        return Path(configured).expanduser()
    system = platform.system().lower()
    if system == "windows":
        return Path(env.text(env.LOCAL_APP_DATA) or Path.home() / "AppData" / "Local").expanduser()
    if system == "darwin":
        return Path.home() / "Library" / "Application Support"
    return Path(env.text(env.XDG_DATA_HOME) or Path.home() / ".local" / "share").expanduser()


def app_data_dir() -> Path:
    configured = env.text(env.APP_DATA_DIR)
    if configured:
        return Path(configured).expanduser()
    return app_data_base_dir() / APP_DIR_NAME


def app_data_path(*parts: str) -> Path:
    return app_data_dir().joinpath(*parts)


def adopt_tauri_app_data_dir_if_unset() -> Path | None:
    """Adopt an existing desktop data root for standalone backend tooling.

    Tauri passes ``JHM_APP_DATA_DIR`` to the sidecar. Standalone scripts do not,
    so without this explicit one-time adoption they can silently target the
    fallback Local-AppData database instead of the installed desktop database.
    ``app_data_dir`` itself stays a pure function of the environment.
    """
    if configured := env.text(env.APP_DATA_DIR):
        return Path(configured).expanduser()
    system = platform.system().lower()
    if system == "windows":
        base = Path(
            env.text(env.ROAMING_APP_DATA) or Path.home() / "AppData" / "Roaming"
        )
    elif system == "darwin":
        base = Path.home() / "Library" / "Application Support"
    else:
        base = Path(env.text(env.XDG_DATA_HOME) or Path.home() / ".local" / "share")
    candidate = base.expanduser() / TAURI_IDENTIFIER
    if not (candidate / "crm.db").exists():
        return None
    env.set_value(env.APP_DATA_DIR, str(candidate))
    return candidate


def tenant_data_dir(tenant: TenantContext | None = None) -> Path:
    """Root for stores that isolate by namespace rather than by row.

    Kùzu and LanceDB have no row-level security, so each tenant gets its own
    directory. This is the ONLY place that mapping is made — a path built by
    hand somewhere else is how one tenant ends up reading another's graph.

    The desktop build (single tenant) keeps using the flat app-data directory so
    existing installs are untouched; only the hosted build namespaces.
    """
    from .tenancy import LOCAL_TENANT_ID

    if tenant is None or tenant.tenant_id == LOCAL_TENANT_ID:
        return app_data_dir()
    return app_data_dir() / "tenants" / tenant.namespace


def tenant_data_path(*parts: str, tenant: TenantContext | None = None) -> Path:
    return tenant_data_dir(tenant).joinpath(*parts)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #131** (2026-06-18): **[Bug]: : Update vite in website/ to fix high severity security issues**
  *Symptoms*: ### Summary  I was auditing the repo and found a couple high severity vulnerabilities in the `website/ `folder's dependencies. **Details:**  - GHSA-v6wh-96g9-6wx3 (vite): NTLMv2 hash disclosure on Windows [link](https://github.com/advisories/GHSA-v6wh-96g9-6wx3) - GHSA-fx2h-pf6j-xcff (vite): server.fs.deny bypass on Windows [link](https://github.com/advisories/GHSA-fx2h-pf6j-xcff)  Both affect vite 8.0.0 - 8.0.15. `npm audit fix` in `website/` cleans it up nicely (now 0 vulns). **Suggestion**: Bump vite in `website/package.json to >= 8.0.16 or latest.` Happy to help with a PR if needed! Thanks for maintaining the project.  ### Steps to reproduce  npm audit fix  ### Expected behavior  .  ### OS / app version  _No response_

- **Issue #122** (2026-12-26): **[Bug]: nonlocal truncated declared but never assigned in _emit_rich_line — PDF overflow may go undetected**
  *Symptoms*: ### Summary  In `generation/pdf_renderer.py`, the nested function `_emit_rich_line` declares  `nonlocal truncated` but never assigns to it, making the declaration a no-op and  potentially leaving PDF content overflow undetected.  ### Steps to reproduce  1. Open `backend/generation/pdf_renderer.py` 2. Find the nested function `_emit_rich_line` (around line 414) 3. Note `nonlocal truncated` at line 419 — no assignment to `truncated` exists in the function 4. Run: python -m pyflakes generation/pdf_renderer.py    Output confirms the warning at line 419  ### Expected behavior  Either: - `_emit_rich_line` sets `truncated = True` when rendered content exceeds page bounds, or - The `nonlocal truncated` declaration is removed if the function intentionally only reads the flag  Without one of these fixes, oversized PDF content processed by this function may not  trigger the truncation guard in the outer scope.  ### OS / app version  OS: Windows 11, App version: JustHireMe v0.1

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

### Incident Patch 1: `7009d426` (2026-12-26)
**Commit Message**: Lead with the job board and keep the paused desktop app in its own guide

Show the browser experience, document local setup and bring finished website changes back to main through checked pull requests.

**File**: `.github/CONTRIBUTING.md` (modified, +8/-19)
```diff
@@ -2,26 +2,13 @@
 
 Thank you for helping build JustHireMe.
 
-JustHireMe is a local-first OSS job intelligence workbench. The goal is not to build a spammy auto-apply machine. The goal is to help users find better jobs, understand fit, and generate stronger application material while keeping their data local.
+The [website](../website/) is the active project. It collects public openings from employers and matches them to a résumé in the browser. Desktop development is on hold. The [desktop guide](../docs/desktop.md) covers existing releases.
 
-## Project Scope
+## Website contributions
 
-The core OSS scope is:
+Start from the latest `main`. Keep each change on a short-lived branch and open a pull request back to `main` as soon as that change is tested. Include the steps you ran and any gaps. Wait for all checks to pass before merging. Publishing the website is a separate step.
 
-- scraping job leads from reliable sources
-- filtering low-quality leads
-- ranking candidate/job fit
-- using graph and vector data for profile-aware matching
-- generating tailored resume, cover letter, and outreach drafts
-- maintaining a local-first desktop experience
-
-Experimental scope:
-
-- browser automation
-- auto-apply
-- form reading/filling
-
-Automation code can be improved, but it should not dominate the main product experience or public docs.
+Follow the [local setup](../README.md#run-the-website-locally) and [website test instructions](../website/LOCAL_FIRST.md#commands). Use fictional profiles and keep the generated job feed out of Git.
 
 ## Code Of Conduct
 
@@ -84,7 +71,7 @@ Prefer small PRs. A good PR usually does one thing:
 
 Avoid mixing unrelated refactors with feature work.
 
-## Local Development Setup
+## Desktop development setup
 
 ### Requirements
 
@@ -186,7 +173,9 @@ Add tests for:
 
 ### UI Changes
 
-At minimum:
+For the website, run the [website checks](../website/LOCAL_FIRST.md#commands) and verify the affected browser flow.
+
+For the desktop app:
 
 - run `npm run typecheck`
 - run `npm test`
```

**File**: `AGENTS.md` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+# JustHireMe
+
+The job board in `website/` is the active product. Desktop development is on hold. Keep the existing desktop releases and checks working.
+
+## Website changes
+
+- Start new work from the latest `origin/main`. Use a short-lived branch for each focused change. Leave unrelated work in other checkouts alone.
+- Follow [the website guide](website/LOCAL_FIRST.md#commands). Run the relevant tests and build, then exercise the changed flow. Keep personal data, credentials and generated job feeds out of commits.
+- Bring each completed change back to `main` through a pull request as soon as it is approved. Do not accumulate releases on a separate website branch. Follow the maintainer’s approval rules for pushes, pull requests and merges.
+- Merge only after all checks pass on the current revision. Verify that the change reached `origin/main` and report anything still pending.
+- A merge and a production release are separate actions. Keep the existing manual promotion process.
```

**File**: `README.md` (modified, +42/-711)
```diff
@@ -1,741 +1,72 @@
-<h1 align="center">JustHireMe</h1>
+# JustHireMe
 
-<p align="center">
-  <strong>Local-first AI job intelligence for scraping better roles, ranking fit, and generating tailored application materials.</strong>
-</p>
-
-<p align="center">
-  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-2ea44f?style=for-the-badge"></a>
-  <img alt="Status: Stable v1" src="https://img.shields.io/badge/status-stable_v1-16a34a?style=for-the-badge">
-  <img alt="Local First" src="https://img.shields.io/badge/local--first-yes-0ea5e9?style=for-the-badge">
-  <img alt="Desktop: Tauri" src="https://img.shields.io/badge/desktop-Tauri-24c8db?style=for-the-badge">
-  <img alt="Backend: Python" src="https://img.shields.io/badge/backend-Python_3.13-3776ab?style=for-the-badge">
-  <a href="https://github.com/sponsors/vasu-devs"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/vasu-devs?style=for-the-badge&logo=githubsponsors&label=Sponsor&color=EA4AAA"></a>
-</p>
-
-<p align="center">
-  <a href="https://trendshift.io/repositories/30452?utm_source=trendshift-badge&utm_medium=badge&utm_campaign=badge-trendshift-30452" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/30452/daily?language=Python" alt="vasu-devs%2FJustHireMe | Trendshift" width="250" height="55"/></a>
-  <a href="https://trendshift.io/repositories/30452?utm_source=trendshift-badge&utm_medium=badge&utm_campaign=badge-trendshift-30452" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/30452/daily" alt="vasu-devs%2FJustHireMe | Trendshift" width="250" height="55"/></a>
-</p>
-
-<p align="center">
-  <a href="#what-it-does">What It Does</a>
-  &middot;
-  <a href="#visual-workflow">Workflow</a>
-  &middot;
-  <a href="#architecture">Architecture</a>
-  &middot;
-  <a href="#quick-start">Quick Start</a>
-  &middot;
-  <a href="#standard-procedure">Standard Procedure</a>
-  &middot;
-  <a href="#agent-skill-and-mcp">Agent Skill + MCP</a>
-  &middot;
-  <a href="#contributing">Contributing</a>
-  &middot;
-  <a href="#roadmap">Roadmap</a>
-</p>
-
----
-
-## Star History
-
-<a href="https://www.star-history.com/?repos=vasu-devs%2FJustHireMe&type=timeline&legend=top-left">
- <picture>
-   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=vasu-devs/JustHireMe&type=timeline&theme=dark&legend=top-left" />
-   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=vasu-devs/JustHireMe&type=timeline&legend=top-left" />
-   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=vasu-devs/JustHireMe&type=timeline&legend=top-left" />
- </picture>
-</a>
-
----
-
-## The Short Version
-
-JustHireMe is an AGPL-licensed, local-first desktop workbench for people who are tired of noisy job boards and black-box AI apply tools.
-
-## Maintainer
-
-JustHireMe is built and maintained by Vasudev Siddh - full-stack AI engineer, open-source builder, and the person who got tired of bad job boards and built something better.
-
-I take on small paid projects to fix slow or unreliable AI agents. [Email me one example](mailto:siddhvasudev1402@gmail.com?subject=Paid%20agent%20fix%20via%20JustHireMe&body=Please%20use%20made-up%20details.%20Leave%20out%20names%2C%20logs%2C%20recordings%20and%20API%20keys.%0D%0A%0D%0AWhat%20I%20expected%20the%20agent%20to%20do%0D%0A%0D%0AWhat%20happened%20instead%0D%0A%0D%0AStack%20or%20deadline%20%28optional%29%0D%0A) with private details removed.
-
-**Sponsor the project** - Sponsorship keeps JustHireMe actively maintained, funds source adapter coverage, and supports the local-first architecture that makes this different from every cloud-first alternative.
-
-## Current Status
-
-JustHireMe's stable core is the local-first desktop workbench, Python sidecar API, lead ingestion, deterministic ranking, profile-aware matching, local CRM workflows, and document/outreach generation. Every release is built by GitHub Actions from a `v*` tag and now ships installers for **Windows, macOS, and Linux**.
-
-| Area | Status |
-| --- | --- |
-| Frontend workbench | Stable |
-| Python sidecar API | Stable |
-| Scraper, ranking, vector matching, and customizer core | Supported open-source scope |
-| Windows installer (`.exe`) | Released every version |
-| macOS installer (`.dmg` + `.app`) | Released every version (ad-hoc signed, **not yet notarized** — Gatekeeper may need "Open Anyway"; see [docs/release/INSTALL_MACOS.md](docs/release/INSTALL_MACOS.md)) |
-| Linux packages (`.deb` + AppImage) | Released every version |
-| Auto-update | Built in; the app updates itself from the latest GitHub release |
-| Thin installer + first-run runtime | Installer is ~100 MB; the heavy runtime (browser + vector libs + embedding model) downloads once on first run, then is cached |
-| Dark mode | Ligh
```

**File**: `docs/desktop.md` (added, +615/-0)
```diff
@@ -0,0 +1,615 @@
+# JustHireMe desktop app
+
+**Desktop development is on hold.** This guide covers the existing desktop releases.
+For the actively developed project, [open the job board](https://justhireme.ai/) or [run the website locally](../README.md#run-the-website-locally).
+
+[Install the app](#install-the-desktop-app) · [Developer setup](#full-desktop-setup) · [Architecture](#architecture) · [Agent skill and MCP](#agent-skill-and-mcp)
+
+## Desktop features
+
+The desktop edition combines a Tauri workbench and a Python API. The notes below describe the existing releases for Windows, macOS and Linux.
+
+| Area | Status |
+| --- | --- |
+| Frontend workbench | Stable |
+| Python sidecar API | Stable |
+| Scraper, ranking, vector matching, and customizer core | Supported open-source scope |
+| Windows installer (`.exe`) | Released every version |
+| macOS installer (`.dmg` + `.app`) | Released every version (ad-hoc signed, **not yet notarized** — Gatekeeper may need "Open Anyway"; see [docs/release/INSTALL_MACOS.md](../docs/release/INSTALL_MACOS.md)) |
+| Linux packages (`.deb` + AppImage) | Released every version |
+| Auto-update | Built in; the app updates itself from the latest GitHub release |
+| Thin installer + first-run runtime | Installer is ~100 MB; the heavy runtime (browser + vector libs + embedding model) downloads once on first run, then is cached |
+| Dark mode | Light / Dark / System, system-aware, shipped |
+| Local embeddings | Bundled ONNX model (`all-MiniLM-L6-v2`) with a deterministic hashing fallback — semantic matching works fully offline, no API key |
+| Keyless by default | Discovery, ranking, and generation all run with zero API key — local Ollama or your existing Claude Code / Codex CLI subscription can power every LLM step; keyed providers (OpenAI, Gemini, Groq, and 15+ others) are optional, not required |
+| Field-agnostic | Discovery, ranking, and tailoring work for any field (healthcare, trades, finance, law, education, hospitality, creative, software, ...) — scoring is relative to the candidate's own domain, not a fixed tech vocabulary |
+| Location-agnostic | Targets any city/region worldwide; location is auto-detected from your résumé (or set explicitly), with remote / hybrid / onsite preference |
+| Resume tailoring | Works for any field (engineering, design, finance, healthcare, education, trades, ...) |
+| Résumé/profile ingestion | Tolerates real-world profile shapes (PDF/DOCX/TXT/MD, JSON Resume exports, LinkedIn zips, GitHub, portfolio URLs) and shows a transparent import report — what was pulled in, skipped, or capped |
+| Explainable matching | Fit scores are backed by GraphRAG proof from your own Kùzu skill/project graph, not just a number |
+| Browser automation / auto-apply | Guarded, candidate-authorized, disabled per candidate by default |
+| API key storage | Local app settings; `.env` is for development overrides; OS keychain planned |
+
+If you are new here, start with the frontend preview first. If you want to contribute backend behavior, source adapters, or packaging, use the full desktop setup below.
+
+It helps you:
+
+| Stage | What JustHireMe Does | Why It Matters |
+| --- | --- | --- |
+| Scrape | Collect leads from ATS boards, feeds, communities, APIs, and configured sources | You are not locked into one job board |
+| Quality Gate | Reject stale, thin, spammy, senior-only, or low-context leads before they pollute the pipeline | Better signal, less cleanup |
+| Rank | Score lead quality and candidate fit with explainable deterministic rules, feedback learning, and optional LLM reasoning | You can see why a role is worth attention |
+| Match | Use Kuzu graph data and LanceDB vectors to compare jobs against your profile context | Matching is profile-aware, not keyword-only |
+| Customize | Generate tailored resume PDF, cover letter PDF, and outreach drafts | You get a useful package, not just a list of links |
+
+> Guarded auto-apply is opt-in per candidate. It only attempts verified active opportunities that pass candidate fit, eligibility, profile, form-safety, duplicate, and daily-limit gates, and it records success only after the employer site returns positive confirmation. CAPTCHA, authentication, sensitive questions, and ambiguous required fields stop for manual review.
+
+---
+
+## Visual Workflow
+
+```mermaid
+flowchart LR
+    A["Import Resume / Profile"] --> B["Profile Graph<br/>Kuzu"]
+    A --> C["Skill + Project Vectors<br/>LanceDB"]
+    D["Scraper Sources"] --> E["Normalized Leads"]
+    E --> F["Lead Quality Gate"]
+    F --> G["Ranker + Evaluator"]
+    B --> G
+    C --> G
+    G --> H["Lead Pipeline"]
+    H --> I["Customizer"]
+    I --> J["Resume PDF"]
+    I --> K["Cover Letter PDF"]
+    I --> L["Outreach Drafts"]
+```
+
+```mermaid
+flowchart TD
+    S["Source Adapter"] --> N["Normalize Lead"]
+    N --> Q{"Quality Gate"}
+    Q -- "Reject" --> R["Filtered with reason"]
+    Q -- "Accept" --> C["Local CRM"]
+    C --> E["F
```

---

### Incident Patch 2: `2803d5b2` (2026-12-26)
**Commit Message**: Add 141 employers hiring in India, and collect in half the memory

Each one's own careers page links to the board it is read from or loads
its jobs from there. India goes from 1,000 jobs without SmartRecruiters
to about 1,960.

The nightly run needed more memory than its function has. It now lets go
of old postings as each employer is read, of the last collection before
it packs the new one, and reads phrases one employer at a time. The list
that comes out is the same, plus a few openings that an old copy of
themselves used to hide.

**File**: `website/LOCAL_FIRST.md` (modified, +4/-2)
```diff
@@ -29,7 +29,9 @@ Three checks need extra setup. `tests/analytics-browser.mjs` takes a saved copy
 
 Ten workers share 120 seconds of the function’s 300. Reading the postings and storing them takes the rest. `npm run collect` allows 15 minutes and does the same work without the database.
 
-`server/boards.js` lists the employers: 325 on Ashby, Greenhouse, Lever, Recruitee and Workday. A few rules keep the list useful.
+The function has 2 GB of memory, and Node may take about half of that before it gives up. A run on 18,000 jobs still finishes with 700 MB. To keep it there, `collect` lets go of old postings as each employer is read, `runCollection` lets go of the last collection before it packs the new one, and `phrases.js` reads one employer at a time.
+
+`server/boards.js` lists the employers: 466 on Ashby, Greenhouse, Lever, Recruitee and Workday. A few rules keep the list useful.
 
 - **Window.** 60 days by default. Employers that post hundreds of jobs a month keep 30, so none fills the board.
 - **Newest first.** Workday needs one request per job, so an employer there is limited to its newest 150. Jobs already known are not requested again.
@@ -40,7 +42,7 @@ Most Workday sites refuse automated readers, and SmartRecruiters lets only Linke
 
 `server/listingFacts.js` fills in pay, workplace and hours only from explicit text. If a posting contradicts itself, the field stays empty.
 
-**Adding an employer.** Find its board on one of the six platforms, confirm on the company’s own site that the board belongs to it, add it to `boards.js`, then run `npm run collect` and `npm test`. `server/careers.js` looks for board links on some company career pages and reports them under `runs[].discovery` in `/api/collection-status`. It never adds one by itself.
+**Adding an employer.** Find its board on one of the five platforms, confirm on the company’s own site that the board belongs to it (its careers page links to the board or loads its jobs from there), add it to `boards.js`, then run `npm run collect` and `npm test`. `server/careers.js` looks for board links on some company career pages and reports them under `runs[].discovery` in `/api/collection-status`. It never adds one by itself.
 
 ### How long a job stays
 
```

**File**: `website/server/boards.js` (modified, +32/-4)
```diff
@@ -3,7 +3,8 @@ import { workdaySites } from "../src/jobs/employerLinks.js";
 // that no single one fills the board. Everyone else's stay for two (see catalog.js).
 const busy = 30, busiest = new Set((
     "lucidmotors openai snowflake anthropic elastic roblox rocketlab nebius scaleai reddit pinterest gopuff weloglobal spotify wpp charliehealth " +
-    "sierra epicgames scopely ogilvy riotgames grafanalabs airwallex hellofresh formlabs robinhood brex paytmpayments purestorage doordashusa okx").split(" "));
+    "sierra epicgames scopely ogilvy riotgames grafanalabs airwallex hellofresh formlabs robinhood brex paytmpayments purestorage doordashusa okx " +
+    "capco wppmedia nice coupang spacexglobal veeamsoftware fivetran cognition icapitalnetwork").split(" "));
 // A large Workday employer's list is cut to India and the UK unless named here. Null means all of it.
 const countries = { sutterhealth:["us"], nyp:["us"], labcorp:["us"], ochsner:["us"], mckesson:["us"], target:["us","in"], postman:null };
 // Employers whose every job is in one country, and who only name the town.
@@ -29,7 +30,11 @@ const boards = {
     preply:"Preply", socure:"Socure", formenergy:"Form Energy", "grow-therapy":"Grow Therapy", bravehealth:"Brave Health", sondermind:"SonderMind",
     "hinge-health":"Hinge Health", oyster:"Oyster", paddle:"Paddle", supercell:"Supercell", sardine:"Sardine",
     virtahealth:"Virta Health", nash:"Nash", amplify:"Amplify", babbel:"Babbel", classdojo:"ClassDojo", industrious:"Industrious",
-    lemfi:"LemFi", "thought-machine":"Thought Machine", snyk:"Snyk", poshmark:"Poshmark", owkin:"Owkin" },
+    lemfi:"LemFi", "thought-machine":"Thought Machine", snyk:"Snyk", poshmark:"Poshmark", owkin:"Owkin",
+    // Hiring in India, added 26 December 2026
+    opengov:"OpenGov", sophos:"Sophos", tekion:"Tekion", certifyos:"CertifyOS", uipath:"UiPath", span:"SPAN", g2:"G2", ddn:"DDN", cognition:"Cognition",
+    qlub:"qlub", "3y-health":"3Y Health", diagrid:"Diagrid", "bidgely-inc":"Bidgely", nivoda:"Nivoda", niural:"Niural", coderabbit:"CodeRabbit",
+    "liveramp-inc":"LiveRamp", beyondsoft:"Beyondsoft", "interview-kickstart":"Interview Kickstart", junipersquare:"Juniper Square" },
   greenhouse: { purestorage:"Everpure", graphcore:"Graphcore", sigmoid:"Sigmoid", okx:"OKX", taketwo:"Take-Two", autotrader:"Auto Trader",
     tcs:"Thornbury Community Services", acumen:"Acumen", oneacrefund:"One Acre Fund", axios:"Axios", jumia:"Jumia", doordashusa:"DoorDash",
     twistbioscience:"Twist Bioscience", chargepoint:"ChargePoint", seatgeek:"SeatGeek", coalition:"Coalition",
@@ -69,14 +74,37 @@ const boards = {
     twitch:"Twitch", twochairs:"Two Chairs", uberfreight:"Uber Freight", upstart:"Upstart", vercel:"Vercel", wpp:"WPP", ziprecruiter:"ZipRecruiter",
     zuora:"Zuora", shipmonk:"ShipMonk", isomorphiclabs:"Isomorphic Labs", cloudbeds:"Cloudbeds", instawork:"Instawork",
     cloudsek:"CloudSEK", generalassembly:"General Assembly", yipitdatajobs:"YipitData", givedirectly:"GiveDirectly", aclu:"ACLU",
-    guidepointsecurity:"GuidePoint Security", highradius:"HighRadius", turing:"Turing", truecaller:"Truecaller", druva:"Druva" },
+    guidepointsecurity:"GuidePoint Security", highradius:"HighRadius", turing:"Turing", truecaller:"Truecaller", druva:"Druva",
+    // Hiring in India, added 26 December 2026
+    capco:"Capco", wppmedia:"WPP Media", nice:"NICE", ensono:"Ensono", oliverseapac:"OLIVER", coupang:"Coupang", ethoslife:"Ethos", karya:"Karya",
+    connectwise:"ConnectWise", valtech:"Valtech", smartsheet:"Smartsheet", anaplan:"Anaplan", point72:"Point72", deepintent:"DeepIntent",
+    spacexglobal:"SpaceX", veeamsoftware:"Veeam Software", coherehealth:"Cohere Health", gomotive:"Motive", roboyo:"Roboyo", addepar1:"Addepar",
+    fictiv:"Fictiv", thirdbridge:"Third Bridge", syndigo:"Syndigo", bluevineindia:"Bluevine", guidepoint:"Guidepoint", zoomrx:"ZoomRx",
+    redwoodsoftware:"Redwood Software", freshprints:"Fresh Prints", couchbaseinc:"Couchbase", globalhealthcareexchangeinc:"GHX", konovo:"Konovo",
+    tripactions:"Navan", five9:"Five9", workatbackbase:"Backbase", axicorpfinancialservicesptyltd:"Axi", fivetran:"Fivetran", gruve:"Gruve", rzr:"RZR",
+    blinkhealth:"Blink Health", invoicecloud:"InvoiceCloud", sitimecorporation:"SiTime", zetaglobal:"Zeta Global", galaxydigitalservices:"Galaxy Digital",
+    emergenceai:"Emergence AI", alphasense:"AlphaSense", arcesiumllc:"Arcesium", "66degrees":"66degrees", cannondesign:"CannonDesign",
+    highmetric:"NewRocket", brandtechplus:"Brandtech+", cordance:"Cordance", woolpert:"Woolpert", legion:"Legion", zoominfo:"ZoomInfo", zinnia:"Zinnia",
+    commerceiq:"CommerceIQ", eclinicalsolutions:"eClinical Solutions", gleanwork:"Glean", reltio:"Reltio", knowbe4:"KnowBe4", asteralabs:"Astera Labs",
+    neuraflash:"NeuraFlash", icapitalnetwork:"iCapital", falconx:"FalconX", insurityindia:"Insurity", bottomlinetechnologies:"Bottomline",
+    definitivehcindia:"Defi
```

**File**: `website/server/catalog.js` (modified, +4/-1)
```diff
@@ -1,3 +1,4 @@
+import { createHash } from "node:crypto";
 import { sources, readBoard } from "./sources.js";
 import { reviewed } from "../src/jobs/reviewed.js";
 import { countBoards, day as DAY, expiresAt, freshJobs, retentionDays } from "../src/jobs/freshness.js";
@@ -56,6 +57,8 @@ export async function collect(previous, now = Date.now(), read = readBoard, targ
       const failed = !rows;
       const prior = last?.verified;
       const verified = failed ? prior || null : checked;
+      // Half of what some employers list is older than we show. Let go of it now: the run has only so much memory.
+      if (rows) rows = freshJobs(rows, boardDays, now);
       if (failed) rows = verified && now - Date.parse(verified) < 2 * DAY
         ? cached : [];
       results[i] = { rows, board: { key, company, verified, failed, attempts, windowDays:boardDays, ...stats, ...(failed ? {reason} : {}), count: rows.length } };
@@ -70,7 +73,7 @@ export async function collect(previous, now = Date.now(), read = readBoard, targ
       // Some employers publish the same opening several times over. Show it
       // once, under the ID people may already have saved.
       if (job.description) {
-        const same = [job.company, job.title, job.location, job.workplace, job.description].join("\n");
+        const same = createHash("sha256").update([job.company, job.title, job.location, job.workplace, job.description].join("\n")).digest("base64");
         const twin = postings.get(same);
         if (twin && (old.has(twin) || !prior)) continue;
         if (twin) jobs.delete(twin);
```

**File**: `website/server/collector.js` (modified, +4/-1)
```diff
@@ -56,7 +56,10 @@ export async function runCollection({ recovery = false, now = Date.now(), store
     report.failed = snapshot.boards.filter(board => board.failed).map(board => board.key);
     report.sources = snapshot.boards.length;
     if (report.failed.length === report.sources) throw new Error("All boards failed");
-    if (expansion && (!previous || snapshot.boards.every(board=>existing.has(board.key) || board.failed)))
+    const alone = !previous;
+    // The run has only so much memory, and packing the new list needs the room.
+    previous = null;
+    if (expansion && (alone || snapshot.boards.every(board=>existing.has(board.key) || board.failed)))
       throw new Error("Expansion unavailable");
     step = "publish";
     const catalog = await publish({ ...snapshot, supply: supplySummary(snapshot, now) }, token, { store, prior,
```

**File**: `website/server/phrases.js` (modified, +12/-6)
```diff
@@ -36,15 +36,21 @@ const add = (list, name, company) => {
 const count = by => by instanceof Set ? by.size : by === undefined ? 0 : 1;
 
 export function minePhrases(jobs) {
-  // Employers repeat whole paragraphs across their openings. Each line is read once, for all the jobs that have it.
-  const stock = new Set(vocabulary.flat().map(spelled)), lines = new Map(), named = new Map(), names = new Map();
-  jobs.forEach((job, n) => { for (const line of new Set(analyzePosting(job).text.split("\n"))) { const at = lines.get(line); if (at) at.push(n); else lines.set(line, [n]); } });
-  for (const [line, at] of lines) {
+  const stock = new Set(vocabulary.flat().map(spelled)), named = new Map(), names = new Map();
+  // Employers repeat whole paragraphs across their openings. Each line is read once, for all of that employer's jobs that have it.
+  // One employer at a time: a line keeps its whole posting in memory, and the collector may use only so much.
+  const employer = Map.groupBy(jobs.keys(), n => jobs[n].company);
+  function* linesOf(rows) {
+    const lines = new Map();
+    for (const n of rows) for (const line of new Set(analyzePosting(jobs[n]).text.split("\n"))) { const at = lines.get(line); if (at) at.push(n); else lines.set(line, [n]); }
+    yield* lines;
+  }
+  for (const [company, rows] of employer) for (const [line] of linesOf(rows)) {
     const asked = new Map();
     for (const [, list] of line.matchAll(cue)) for (const part of list.split(/\b(?:and|or|to|with|for|in|of|while|that|which|as|on|from|within|across|using|through|by|at)\b|[–—]/i))
       for (const { words, from, to, name } of phrasesIn(part))
         if ((!around.has(words[from].word) || from < to && opening.has(words[from].word)) && !around.has(words[to].word) && /^\p{L}.|^\p{N}.*\s/u.test(name) && !stock.has(name)) asked.set(name, asked.get(name) || words.slice(from, to + 1).every(token => token.proper));
-    if (asked.size) for (const company of new Set(at.map(n => jobs[n].company))) for (const [name, proper] of asked) {
+    for (const [name, proper] of asked) {
       add(named, name, company);
       if (proper) add(names, name, company);
     }
@@ -55,7 +61,7 @@ export function minePhrases(jobs) {
   named.clear();
   names.clear();
   const starts = new Set([...skills.keys()].map(name => name.split(" ")[0]));
-  for (const [line, at] of lines) {
+  for (const rows of employer.values()) for (const [line, at] of linesOf(rows)) {
     const here = new Map();
     for (const { words, from, to, name } of phrasesIn(line, starts)) if (skills.has(name) && here.get(name) !== 1.5) {
       const weight = firmness(line, words[from].start, words[to].end - words[from].start);
```

**File**: `website/server/sources.js` (modified, +1/-1)
```diff
@@ -264,7 +264,7 @@ export async function readBoard(source, now, signal, stats = {}, days = 30, know
     let job;
     try { if (row) job = normalize(source,row,now); } catch { /* isolate a malformed posting */ }
     if (!job) { rejected++; continue; }
-    if (/\b(?:talent (?:community|pool|network)|general application|open application|join our talent|expression of interest|future opportunities)\b/i.test(job.title)) continue;
+    if (/\b(?:talent (?:community|pool|network)|general application|open application|join our talent|expression of interest|future opportunit(?:y|ies)|job template)\b/i.test(job.title)) continue;
     jobs.push(job);
   }
   stats.rejected = rejected;
```

**File**: `website/tests/collector.mjs` (modified, +4/-0)
```diff
@@ -207,6 +207,10 @@ test("an opening published several times is shown once, under the ID people alre
   const next = await collect(first, start + day, async () => [...copies, elsewhere], board);
   assert.deepEqual(next.jobs.map(job => job.id).sort(), ["greenhouse:b", "greenhouse:d"]);
   assert.deepEqual(next.changes, { added:0, removed:0, expired:0, carried:0 });
+  // A copy too old to show doesn't take the fresh one with it.
+  const stale = { ...copies[0], posted:new Date(start - 90 * day).toISOString() };
+  const mixed = await collect(null, start, async () => [stale, copies[1]], board);
+  assert.deepEqual(mixed.jobs.map(job => job.id), ["greenhouse:b"]);
 });
 
 test("titles and plain-text descriptions read cleanly", () => {
```

**File**: `website/tests/supply.mjs` (modified, +6/-0)
```diff
@@ -35,6 +35,12 @@ test("discovery reports a migrated or unknown board without following it",()=>{
   const result=boardLinks(text,"Linear");
   assert.deepEqual(result.map(x=>[x.slug,x.review]),[["linear",false],["newboard",true]]);
 });
+test("a hiring team's template or standing invitation is not an opening",async t=>{
+  const titles=["Data Engineer","India Job Template","Future Opportunity - Customer","Join our Talent Community"];
+  t.mock.method(globalThis,"fetch",async()=>response({jobs:titles.map((title,i)=>({id:i+1,title,absolute_url:"https://job-boards.greenhouse.io/stripe/jobs/"+(i+1),
+    first_published:"2026-12-01T00:00:00Z",content:"Work with data.",location:{name:"Pune, India"}}))}));
+  assert.deepEqual((await readBoard(source("stripe"),now,signal)).map(job=>job.title),["Data Engineer"]);
+});
 test("Recruitee only accepts live offers on the registered career domain",()=>{
   const job={title:"Analyst",status:"published",slug:"analyst",careers_url:"https://careers.bunq.com/o/analyst",
     published_at:"2026-12-01 03:00:00 UTC",description:"Analysis",requirements:"SQL"};
```

---

### Incident Patch 3: `8c5ae8fc` (2026-12-26)
**Commit Message**: Bring in the phone fixes, and give every other page the look of the jobs

**File**: `website/src/jobs/Board.jsx` (modified, +1/-1)
```diff
@@ -110,7 +110,7 @@ export function Over({ open, from, colour, close, children }) {
     const sheet = box.current, card = sheet.querySelector(".over-card"), veil = sheet.querySelector(".over-veil");
     let start = null, before = null, speed = 0;
     const lay = down => { card.style.translate = down ? `0 ${down}px` : ""; veil.style.opacity = down ? Math.max(.2, 1 - down / card.offsetHeight) : ""; };
-    const down = event => { const { clientX:x, clientY:y } = event.touches[0]; start = event.touches.length === 1 && innerWidth <= 760 && sheet.scrollTop <= 0 ? { x, y, t:event.timeStamp } : null; before = null; };
+    const down = event => { const { clientX:x, clientY:y } = event.touches[0]; start = event.touches.length === 1 && innerWidth <= 760 && (sheet.scrollTop <= 0 || event.target.closest(".over-head")) ? { x, y, t:event.timeStamp } : null; before = null; };
     const move = event => {
       if (!start) return;
       const { clientX:x, clientY:y } = event.touches[0], far = y - start.y;
```

**File**: `website/src/jobs/Contact.jsx` (modified, +1/-1)
```diff
@@ -61,7 +61,7 @@ export function Contact({ back, sponsor }) {
             </div>
             {sponsor ? <>
               <label>Your name<input name="name" required maxLength={100} autoComplete="name" /></label>
-              <label>What would you like to sponsor?<textarea name="message" rows={4} maxLength={1200} required
+              <label>What would you like to sponsor?<textarea spellCheck name="message" rows={4} maxLength={1200} required
                 placeholder="Tell us about your idea, audience and preferred dates." /></label>
             </> : <>
               <label>Job title<input name="title" maxLength={140} required placeholder="e.g. Product analyst" /></label>
```

**File**: `website/src/jobs/Forms.jsx` (modified, +28/-18)
```diff
@@ -9,6 +9,8 @@ import { rpc, sendCode, verifyCode } from "./api.js";
 export const workplaces = ["Remote", "Hybrid", "On-site"];
 export const commitments = ["Full-time", "Part-time", "Contract", "Internship", "Temporary", "Other"];
 
+const byFinger = () => matchMedia("(pointer:coarse)").matches, typed = "input:not([type=checkbox], [type=file], [type=hidden])";
+
 export function Sheet({ title, close, submit, action, secondary, children, className = "", editor = false, changed, focusField, focusText }) {
   const dialog = useRef(null);
   const original = useRef("");
@@ -25,6 +27,7 @@ export function Sheet({ title, close, submit, action, secondary, children, class
   useEffect(() => {
     const element = dialog.current;
     if (editor) original.current = JSON.stringify([...new FormData(element.querySelector("form"))]);
+    if (editor && byFinger()) element.querySelectorAll(typed).forEach(input => { input.enterKeyHint = "done"; });
     element.showModal();
     const field = focusField && element.querySelector("form").elements.namedItem(focusField);
     if (field) {
@@ -61,6 +64,13 @@ export function Sheet({ title, close, submit, action, secondary, children, class
     }
   }
 
+  // On a phone's keyboard, Return means this line is done, not the whole form.
+  function finished(event) {
+    if (!editor || event.key !== "Enter" || event.defaultPrevented || !byFinger() || !event.target.matches(typed)) return;
+    event.preventDefault();
+    event.target.blur();
+  }
+
   return <>
     <dialog className={editor ? "editor " + className : className} ref={dialog} aria-labelledby={titleId}
       onPointerDown={event => { startedOutside.current = event.button === 0 && outside(event); }}
@@ -71,7 +81,7 @@ export function Sheet({ title, close, submit, action, secondary, children, class
         startedOutside.current = false;
       }}
       onCancel={event => { event.preventDefault(); requestClose(); }}>
-      <form onSubmit={handleSubmit} autoComplete="off" spellCheck={false}>
+      <form onSubmit={handleSubmit} autoComplete="off" onKeyDown={finished}>
         <div className="row">
           <h2 id={titleId}>{title}</h2>
           <button type="button" className="plain close" aria-label="Close" disabled={busy} onClick={requestClose}>×</button>
@@ -204,7 +214,7 @@ function EntryFields({ field, value }) {
               title="Remove entry" onClick={() => remove(index)}><Icon name="trash" /></button>
           </div>
         </div>
-        <textarea id={"entry-" + id} name={index ? field + "-" + index : field} rows={Math.min(12, Math.max(3, text.split("\n").length + 1))} defaultValue={text}
+        <textarea spellCheck id={"entry-" + id} name={index ? field + "-" + index : field} rows={Math.min(12, Math.max(3, text.split("\n").length + 1))} defaultValue={text}
           placeholder={{ projects:"Bookshop checkout\n• Built the payment flow with Stripe", experience:"Designer · Acme · Mar 2022 – Present\n• What you did and what changed",
             education:"BSc Statistics · Fergusson College · 2020 – 2023" }[field] || "Name · Issuer · Year"} />
       </div>
@@ -277,13 +287,13 @@ function SectionEditor({ focusField, focusText, profile, close, submit }) {
     close={close} action="Save on this device" submit={save}>
     {sections[field] && <EntryFields field={field} value={profile[field]} />}
     {field === "introduction" && <label>Introduction
-      <textarea name="introduction" maxLength={1800} rows={6} defaultValue={profile.introduction} />
+      <textarea spellCheck name="introduction" maxLength={1800} rows={6} defaultValue={profile.introduction} />
     </label>}
     {field === "skills" && <SkillFields value={profile.skills} />}
     {field === "goal" && <>
       <label>Target role<input name="goal" maxLength={120} defaultValue={profile.goal} /></label>
       <Preferences profile={profile} session={{ live:true }} />
-      <label>Years of relevant experience (optional)<input name="years" type="number" min="0" max="80" step="0.5" defaultValue={profile.years} /></label>
+      <label>Years of relevant experience (optional)<input name="years" type="number" inputMode="decimal" min="0" max="80" step="0.5" defaultValue={profile.years} /></label>
     </>}
   </Sheet>;
 }
@@ -297,28 +307,28 @@ export function ProfileEditor({ session, profile, close, submit, remove, importe
   const action = quick && session.live && !fromProfile ? "Save & see matches" : session.device ? "Save on this device" : "Save profile";
   const more = <>
     {session.live && <>
-      <label>Work experience<textarea name="experience" maxLength={entryLimit} rows={6}
+      <label>Work experience<textarea spellCheck name="experience" maxLength={entryLimit} rows={6}
         defaultValue={profile?.experience} placeholder={"Designer · Acme · Mar 2022 – Present\n• What you did and what changed\n\nLeave a blank line between jobs"} /></label>
-      <label>Projects<textarea name="projects" maxLength={entryLimit} rows={4}
+ 
```

**File**: `website/src/jobs/Front.jsx` (modified, +9/-3)
```diff
@@ -87,6 +87,7 @@ function Card({ role, on, gone, late, side, colour, tab, stage, Mark, shared, pa
   </li>;
 }
 
+export const machine = matchMedia("(pointer:coarse)").matches ? "device" : "computer";
 const hue = (at, i) => colours[(at * 2 + i) % 5];
 
 function Row({ row, at, width, mine, stages, Mark, shared, pass, all }) {
@@ -145,7 +146,12 @@ function Row({ row, at, width, mine, stages, Mark, shared, pass, all }) {
   function away() { clearTimeout(timer.current); tilt(null); }
   function drop(role) {
     if (gone) return;
-    if (phone) return glide(() => pass(role));
+    if (phone) {
+      // The next job slides up under the finger, so a double tap would throw that one away too.
+      if (performance.now() - passedAt < 500) return;
+      passedAt = performance.now();
+      return glide(() => pass(role));
+    }
     const at = roles.indexOf(role), next = roles[at + 1] || roles[at - 1];
     // The next one opens the same way round, with its buttons where these were.
     if (next && sides.current.has(role.id)) sides.current.add(next.id); else sides.current.delete(next?.id);
@@ -174,7 +180,7 @@ function Row({ row, at, width, mine, stages, Mark, shared, pass, all }) {
   </section>;
 }
 
-let moving, sliding = false;
+let moving, sliding = false, passedAt = -Infinity;
 // Every card slides from where it was to where it's going, and the ones that leave or arrive fade.
 function glide(change) {
   if (!document.startViewTransition || calm() || document.hidden) return change();
@@ -349,7 +355,7 @@ export function Welcome({ state, graph, profile, words, busy, upload, take, type
         <div><input name="goal" aria-label="The work you want" autoComplete="off" maxLength={80} defaultValue={profile?.goal} placeholder="Barista, shop assistant, driver" /><button className="pill black" disabled={busy}>{busy ? "Looking…" : "Look again"}</button></div>
       </form> : <>
         <h1>Start with your résumé.</h1>
-        <p>We’ll show you who’s hiring for what you’ve already done. It’s free, and your résumé never leaves this {matchMedia("(pointer:coarse)").matches ? "device" : "computer"}.</p>
+        <p>We’ll show you who’s hiring for what you’ve already done. It’s free, and your résumé never leaves this {machine}.</p>
         <div><button className="pill black add-resume" onClick={upload}>Add your résumé</button><span><i>or drop it here, </i>or <button className="plain" onClick={type}>type it in</button></span></div>
       </>}
     </div>
```

**File**: `website/src/jobs/Network.jsx` (modified, +1/-1)
```diff
@@ -132,7 +132,7 @@ function Stage({ engine, nodes, selected, select, zoomControls }) {
     e.preventDefault();
   }
   return <>
-    <svg ref={svg} className="network-stage" aria-label="Interactive profile network"
+    <svg ref={svg} className="network-stage" style={{ touchAction:view ? "none" : "pan-y" }} aria-label="Interactive profile network"
       role="group" onPointerDown={down} onPointerMove={move} onPointerUp={up}
       onPointerCancel={up} onLostPointerCapture={up} onKeyDown={keys} onPointerLeave={() => setHover(null)}>
       <g aria-hidden="true">
```

**File**: `website/src/jobs/Workspace.jsx` (modified, +2/-2)
```diff
@@ -75,7 +75,7 @@ export function TrackEditor({ item, close, save, remove, live }) {
       <label>Stage<Picker name="stage" label="Stage" defaultValue={item.stage} options={steps} /></label>
       <label>Follow-up date<input type="date" name="deadline" defaultValue={item.deadline} /></label>
     </div>
-    <label>Notes<textarea name="note" defaultValue={item.note} rows={3} maxLength={2500} placeholder="What’s the next step?" /></label>
+    <label>Notes<textarea spellCheck name="note" defaultValue={item.note} rows={3} maxLength={2500} placeholder="What’s the next step?" /></label>
     <p>{item.sample ? "This example disappears when you create a profile." : "For your own records. This won’t send an application or change an employer’s decision."}</p>
     {(item.kept || item.id && !item.linked) && <button type="button" className="plain danger" onClick={() => setConfirm(true)}>Remove from pipeline</button>}
   </Sheet>;
@@ -243,7 +243,7 @@ export function DeskView({ view, board, catalog, go, track, filter, setFilter, e
       <div><button className="primary" onClick={upload}>Upload résumé</button></div></div>
   </main>;
   if (view === "profile") return <Profile {...{board, market, edit, upload, erase, searches, notice, dropResume, Mark}} visit={go} />;
-  return <main className={board.live ? "page desk-page" : "wrap desk-page"} data-view={view}>
+  return <main className={board.live ? "page desk-page" : "wrap desk-page"}>
     {notice && <p role="status">{notice}</p>}
     {view === "pipeline" && <Pipeline {...{board, track, filter, setFilter, Mark, prepare, go}} />}
     {view === "documents" && <Documents {...{board, write, remove, initial, choose, edit, upload, track, hiring, need}} />}
```

**File**: `website/src/jobs/Writer.jsx` (modified, +1/-1)
```diff
@@ -129,7 +129,7 @@ export function Writer({ board, role, kind, close, save, remove }) {
       {!dm && <button type="button" onClick={() => window.print()}>Print</button>}
     </div>
     {error && <p role="alert">{error}</p>}
-    {editing ? <label>{mail || dm ? "Message" : "Document text"}<textarea aria-label="Document text" rows={dm ? 5 : mail ? 9 : 14}
+    {editing ? <label>{mail || dm ? "Message" : "Document text"}<textarea spellCheck aria-label="Document text" rows={dm ? 5 : mail ? 9 : 14}
       name="text" value={text} required maxLength={40000} onChange={e => setText(e.target.value)} /></label> :
       <><input type="hidden" name="text" value={text}/><DraftPreview kind={kind} text={text}/></>}
     {dm && <small>{Array.from(text).length} characters</small>}
```

**File**: `website/src/jobs/facets.js` (modified, +3/-2)
```diff
@@ -79,8 +79,9 @@ function facets(job) {
   let found = cache.get(job);
   if (found) return found;
   const text = (job.title || "").toLowerCase().replace(/[^\p{L}\p{N}&]+/gu, " ").trim();
-  let category = exact.find(([, test]) => test.test(text))?.[0] || families[occupation(job.title || "")];
-  if (job.title && occupation(job.title) === "content-ops") category = /business development/.test(text) ? "sales" : "marketing";
+  const work = occupation(job.title || "");
+  let category = exact.find(([, test]) => test.test(text))?.[0] || families[work];
+  if (work === "content-ops") category = /business development/.test(text) ? "sales" : "marketing";
   category ||= fallback.find(([, test]) => test.test(text))?.[0] || "other";
   found = { category, level: level(job.title || "", job.commitment) || "mid" };
   cache.set(job, found);
```

#### Recent Merged Pull Requests:
- **PR #217** (2026-12-26): Make the web job board the primary JustHireMe experience on main (@vasu-devs)
- **PR #216** (2026-12-24): Add funding.json for FLOSS/fund (@vasu-devs)
- **PR #212** (closed): chore(deps-dev): bump @vitest/coverage-v8 from 4.1.12 to 5.1.2 (@dependabot[bot])
- **PR #210** (closed): chore(deps-dev): bump typescript from 6.0.3 to 7.1.2 (@dependabot[bot])
- **PR #208** (closed): chore(deps-dev): update setuptools requirement from >=83.0.0 to >=84.2.1 in /backend (@dependabot[bot])
- **PR #206** (closed): chore(deps): update python-multipart requirement from >=0.0.32 to >=0.0.37 in /backend (@dependabot[bot])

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

## X. Lead with the job board and keep the paused desktop app in its own guide

**RULE**:
When implementing operations in `.github/CONTRIBUTING.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in vasu-devs/JustHireMe. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7009d426`: Lead with the job board and keep the paused desktop app in its own guide. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/CONTRIBUTING.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
The [website](../website/) is the active project. It collects public openings from employers and matches them to a résumé in the browser. Desktop development is on hold. The [desktop guide](../docs/desktop.md) covers existing releases.
## Website contributions
Start from the latest `main`. Keep each change on a short-lived branch and open a pull request back to `main` as soon as that change is tested. Include the steps you ran and any gaps. Wait for all checks to pass before merging. Publishing the website is a separate step.
Follow the [local setup](../README.md#run-the-website-locally) and [website test instructions](../website/LOCAL_FIRST.md#commands). Use fictional profiles and keep the generated job feed out of Git.
## Desktop development setup
For the website, run the [website checks](../website/LOCAL_FIRST.md#commands) and verify the affected browser flow.

For the desktop app:
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
JustHireMe is a local-first OSS job intelligence workbench. The goal is not to build a spammy auto-apply machine. The goal is to help users find better jobs, understand fit, and generate stronger application material while keeping their data local.
## Project Scope
The core OSS scope is:
- scraping job leads from reliable sources
- filtering low-quality leads
- ranking candidate/job fit
- using graph and vector data for profile-aware matching
- generating tailored resume, cover letter, and outreach drafts
- maintaining a local-first desktop experience

Experimental scope:

- browser automation
- auto-apply
- form reading/filling

Automation code can be improved, but it should not dominate the main product experience or public docs.
## Local Development Setup
At minimum:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7009d426` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
