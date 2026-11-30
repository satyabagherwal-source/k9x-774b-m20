# Domain G — Architecture Intelligence: Architecture Intelligence: meshery-meshery-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T14:31:30.144Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T14:31:30.144Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshery-meshery-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshery-meshery-learnings.md`  
> **Source**: github ([https://github.com/meshery/meshery](https://github.com/meshery/meshery))  
> **Source Version**: `ad378523`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T14:31:19.998Z  
> **Learning ID**: `learn-github-meshery-meshery`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): meshery/meshery

> **Canonical Artifact**: `07_PROJECT_LEARNING/meshery-meshery-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/meshery/meshery](https://github.com/meshery/meshery))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T14:31:19.992Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshery/meshery`
- **Description**: Meshery, the cloud native manager
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 12378 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.agents/skills/iterate-pr/scripts/fetch_pr_checks.py`
```
#!/usr/bin/env python3
# /// script
# requires-python = ">=3.9"
# ///
"""
Fetch PR CI checks and optional failure snippets.

Usage:
    uv run fetch_pr_checks.py [--pr PR_NUMBER]
    python3 fetch_pr_checks.py [--pr PR_NUMBER]

If --pr is not specified, uses the PR for the current branch.

Output contract: a single JSON object on stdout carrying a top-level ``status``
field, ``"ok"`` or ``"error"``. On error ``summary`` and ``checks`` are ``null``
- never empty - so a caller reading only stdout cannot mistake a failed lookup
for a green PR. Errors also exit non-zero.
"""

from __future__ import annotations

import argparse
import json
import re
import subprocess
import sys
from typing import Any, NoReturn

RUN_ID_PATTERN = re.compile(r"/actions/runs/(\d+)")
FAILURE_PATTERNS = [
    re.compile(pattern, re.IGNORECASE)
    for pattern in (
        r"\berror[:\s]",
        r"\bfailed[:\s]",
        r"\bfailure[:\s]",
        r"\btraceback\b",
        r"\bexception\b",
        r"\bpanic:",
        r"\bfatal:",
        r"\bnpm ERR!",
        r"\bTypeError\b",
        r"\bSyntaxError\b",
        r"\bImportError\b",
        r"\bModuleNotFoundError\b",
        r"===.*FAILURES.*===",
    )
]


def fail(message: str) -> NoReturn:
    """Emit a machine-readable failure and exit non-zero."""
    print(
        json.dumps(
            {
                "status": "error",
                "error": message,
                "pr": None,
                "summary": None,
                "checks": None,
                "action_required": (
                    "STOP: CI status could not be fetched, so this PR's check state "
                    "is unknown. Do not treat this as 'checks passed' and do not "
                    f"merge. Cause: {message}"
                ),
            },
            indent=2,
        )
    )
    sys.exit(1)


def run_gh_json(args: list[str], allowed_exit_codes: tuple[int, ...] = (0,)) -> Any:
    try:
        result = subprocess.run(
            ["gh", *args],
            capture_output=True,
            text=True,
        )
    except OSError as exc:
        raise RuntimeError(f"failed to run gh CLI: {exc}") from exc

    if result.returncode not in allowed_exit_codes:
        stderr = (result.stderr or result.stdout).strip() or "unknown gh error"
        raise RuntimeError(f"gh {' '.join(args)} failed: {stderr}")

    stdout = result.stdout.strip()
    if not stdout:
        return None

    try:
        return json.loads(stdout)
    except json.JSONDecodeError as exc:
        raise RuntimeError(f"gh {' '.join(args)} returned non-JSON output") from exc


def get_pr_info(pr_number: int | None = None) -> dict[str, Any] | None:
    args = ["pr", "view", "--json", "number,url,headRefName,baseRefName"]
    if pr_number is not None:
        args.insert(2, str(pr_number))
    result = run_gh_json(args)
    if not isinstance(result, dict):
        raise RuntimeError("unable to determine PR for current branch")
    return result


def get_checks(pr_number: int | None = None) -> list[dict[str, Any]]:
    args = ["pr", "checks", "--json", "name,bucket,state,link,workflow"]
    if pr_number is not None:
        args.insert(2, str(pr_number))

    result = run_gh_json(args, allowed_exit_codes=(0, 8))
    if not isinstance(result, list):
        return []

    checks: list[dict[str, Any]] = []
    for entry in result:
        if not isinstance(entry, dict):
            continue
        checks.append(
            {
                "name": str(entry.get("name") or "unknown"),
                "status": str(entry.get("bucket") or entry.get("state") or "unknown"),
                "link": str(entry.get("link") or ""),
                "workflow": str(entry.get("workflow") or ""),
            }
        )

    checks.sort(key=lambda check: (check["name"].lower(), check["workflow"].lower(), check["status"], check["link"]))
    return checks


def get_run_id(check_link: str) -> int | None:
    match = RUN_ID_PATTERN.search(check_link)
    if not match:
        return None
    return int(match.group(1))


def extract_failure_snippet(log_text: str, max_lines: int = 50) -> str:
    lines = log_text.splitlines()
    if not lines:
        return ""

    first_failure = None
    for index, line in enumerate(lines):
        if any(pattern.search(line) for pattern in FAILURE_PATTERNS):
            first_failure = index
            break

    if first_failure is None:
        return "\n".join(lines[-max_lines:])

    start = max(0, first_failure - 5)
    end = min(len(lines), start + max_lines)
    return "\n".join(lines[start:end])


def get_run_logs(run_id: int) -> str | None:
    """Failure logs for a run, or ``None`` when they cannot be read.

    A log snippet is an enrichment, so every failure here degrades to no
    snippet. Raising instead would abort an otherwise-complete checks fetch and
    leave stdout empty, which is the one thing this script's contract forbids.
    """
    try:
        result = subprocess.run(
            ["gh", "run", "view", str(run_id), "--log-failed"],
            capture_output=True,
            text=True,
            timeout=60,
        )
    except (subprocess.TimeoutExpired, OSError):
        return None
    if result.returncode != 0:
        return None
    return result.stdout if result.stdout.strip() else None


def summarize(checks: list[dict[str, Any]]) -> dict[str, int]:
    return {
        "total": len(checks),
        "passed": sum(1 for check in checks if check["status"] == "pass"),
        "failed": sum(1 for check in checks if check["status"] == "fail"),
        "pending": sum(1 for check in checks if check["status"] == "pending"),
        "skipped": sum(1 for check in checks if check["status"] in {"skipping", "cancel"}),
    }


def main() -> None:
    parser = argparse.ArgumentParser(description="Fetch PR CI checks with failure snippets")
    parser.add_argument("--pr", type=int, help="PR number (defaults to current branch PR)")
    args = parser.parse_args()

    try:
        pr_info = get_pr_info(args.pr)
        checks = get_checks(pr_info["number"])
    except RuntimeError as error:
        fail(str(error))

    pr_number = pr_info["number"]
    branch = pr_info["headRefName"]

    processed_checks = []
    log_cache: dict[int, str | None] = {}

    for check in checks:
        processed = dict(check)

        if processed["status"] == "fail":
            run_id = get_run_id(processed.get("link", ""))
            if run_id is not None:
                processed["run_id"] = run_id
                if run_id not in log_cache:
                    log_cache[run_id] = get_run_logs(run_id)
                logs = log_cache[run_id]
                if logs:
                    snippet = extract_failure_snippet(logs)
                    if snippet:
                        processed["log_snippet"] = snippet

        processed_checks.append(processed)

    output = {
        "status": "ok",
        "pr": {
            "number": pr_number,
            "url": pr_info.get("url", ""),
            "branch": branch,
            "base": pr_info.get("baseRefName", ""),
        },
        "summary": summarize(processed_checks),
        "checks": processed_checks,
    }

    print(json.dumps(output, indent=2))


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `.agents/skills/iterate-pr/scripts/fetch_pr_feedback.py`
```
#!/usr/bin/env python3
# /// script
# requires-python = ">=3.9"
# ///
"""
Fetch and categorize PR review feedback.

Usage:
    uv run fetch_pr_feedback.py [--pr PR_NUMBER]
    python3 fetch_pr_feedback.py [--pr PR_NUMBER]

If --pr is not specified, uses the PR for the current branch.

Output contract: a single JSON object on stdout carrying a top-level ``status``
field. ``status`` is ``"ok"`` when the fetch completed and ``"error"`` when it
did not. On error the ``summary`` and ``feedback`` keys are ``null`` - never
empty - so that "there is no feedback" and "the feedback was never fetched"
cannot be confused by a caller reading only stdout. Errors also exit non-zero.
"""

from __future__ import annotations

import argparse
import json
import re
import subprocess
import sys
from typing import Any, NoReturn


# Bots whose comments are actionable code review. Matched against the login with
# any trailing "[bot]" stripped, because the REST API reports "coderabbitai[bot]"
# while GraphQL reports "coderabbitai" for the same account.
REVIEW_BOT_PATTERNS = [
    r"(?i)^sentry",
    r"(?i)^warden",
    r"(?i)^cursor",
    r"(?i)^bugbot",
    r"(?i)^seer",
    r"(?i)^copilot",
    r"(?i)^codex",
    r"(?i)^claude",
    r"(?i)^codeql",
    r"(?i)^coderabbit",
    r"(?i)^gemini-code-assist",
    r"(?i)^greptile",
    r"(?i)^sourcery",
    r"(?i)^qodo",
    r"(?i)^codium",
    r"(?i)^ellipsis",
]

# Bots that post informational status reports rather than review findings.
INFO_BOT_PATTERNS = [
    r"(?i)^codecov",
    r"(?i)^dependabot",
    r"(?i)^renovate",
    r"(?i)^github-actions",
    r"(?i)^mergify",
    r"(?i)^semantic-release",
    r"(?i)^sonarcloud",
    r"(?i)^snyk",
    r"(?i)^netlify",
    r"(?i)^vercel",
    r"(?i)bot$",
    r"(?i)\[bot\]$",
]

LOGAF_PATTERNS = [
    (re.compile(r"^\s*(?:h:|h\s*:|high:|\[h\])", re.IGNORECASE), "high"),
    (re.compile(r"^\s*(?:m:|m\s*:|medium:|\[m\])", re.IGNORECASE), "medium"),
    (re.compile(r"^\s*(?:l:|l\s*:|low:|\[l\])", re.IGNORECASE), "low"),
]

HIGH_PATTERNS = [
    re.compile(pattern, re.IGNORECASE)
    for pattern in (
        r"must\s+(fix|change|update|address)",
        r"this\s+(is\s+)?(wrong|incorrect|broken|buggy)",
        r"security\s+(issue|vulnerability|concern)",
        r"will\s+(break|cause|fail)",
        r"\bcritical\b",
        r"\bblocker\b",
    )
]

LOW_PATTERNS = [
    re.compile(pattern, re.IGNORECASE)
    for pattern in (
        r"nit[:\s]",
        r"nitpick",
        r"suggestion[:\s]",
        r"consider\s+",
        r"could\s+(also\s+)?",
        r"might\s+(want\s+to|be\s+better)",
        r"optional[:\s]",
        r"minor[:\s]",
        r"style[:\s]",
        r"prefer\s+",
        r"what\s+do\s+you\s+think",
        r"up\s+to\s+you",
        r"take\s+it\s+or\s+leave",
        r"\bfwiw\b",
    )
]

BOT_SUFFIX = re.compile(r"\[bot\]$", re.IGNORECASE)


def fail(message: str) -> NoReturn:
    """Emit a machine-readable failure and exit non-zero.

    ``summary`` and ``feedback`` are explicitly null so a caller that reads only
    stdout cannot mistake a failed lookup for a clean PR.
    """
    print(
        json.dumps(
            {
                "status": "error",
                "error": message,
                "pr": None,
                "summary": None,
                "feedback": None,
                "action_required": (
                    "STOP: PR feedback could not be fetched, so this PR's review "
                    "state is unknown. Do not treat this as 'no feedback' and do "
                    f"not merge. Cause: {message}"
                ),
            },
            indent=2,
        )
    )
    sys.exit(1)


def run_gh_json(args: list[str]) -> Any:
    try:
        result = subprocess.run(
            ["gh", *args],
            capture_output=True,
            text=True,
        )
    except OSError as exc:
        raise RuntimeError(f"failed to run gh CLI: {exc}") from exc
    if result.returncode != 0:
        stderr = (result.stderr or result.stdout).strip() or "unknown gh error"
        raise RuntimeError(f"gh {' '.join(args)} failed: {stderr}")

    stdout = result.stdout.strip()
    if not stdout:
        return None

    try:
        return json.loads(stdout)
    except json.JSONDecodeError as exc:
        raise RuntimeError(f"gh {' '.join(args)} returned non-JSON output") from exc


def run_gh_json_list(args: list[str]) -> list[dict[str, Any]]:
    """Fetch a paginated REST list and flatten it, or raise.

    Every caller of this needs a list. ``gh`` can exit 0 while writing nothing -
    a truncated response, a proxy, a degraded endpoint - and the shape that
    reaches us is then ``None``, not ``[]``. Returning ``[]`` for it is the
    silent-empty inversion this whole script exists to prevent: a whole feedback
    channel disappears and the run reports a clean PR. So anything that is not a
    list is an error, not an absence.
    """
    result = run_gh_json(args)
    if result is None:
        raise RuntimeError(
            f"gh {' '.join(args)} exited 0 but returned no output; "
            "the response was not delivered, so the feedback it carries is unknown"
        )
    if not isinstance(result, list):
        raise RuntimeError(
            f"gh {' '.join(args)} returned {type(result).__name__}, expected a list of pages"
        )
    return flatten_pages(result)


def get_repo_info() -> tuple[str, str]:
    result = run_gh_json(["repo", "view", "--json", "owner,name"])
    if not isinstance(result, dict):
        raise RuntimeError("could not determine repository from current directory")
    owner = result.get("owner", {}).get("login")
    repo = result.get("name")
    if not owner or not repo:
        raise RuntimeError("could not determine repository owner/name")
    return str(owner), str(repo)


def get_current_user() -> str:
    """Login of the account ``gh`` is authenticated as.

    Required, not optional: without it the fetcher cannot tell the caller's own
    replies apart from reviewer feedback, and reports them back as new work.
    """
    result = run_gh_json(["api", "user"])
    if not isinstance(result, dict):
        raise RuntimeError("could not determine the authenticated gh user")
    login = result.get("login")
    if not login:
        raise RuntimeError("authenticated gh user has no login")
    return str(login)


def get_pr_info(pr_number: int | None = None) -> dict[str, Any]:
    args = ["pr", "view", "--json", "number,url,headRefName,author,reviewDecision"]
    if pr_number is not None:
        args.insert(2, str(pr_number))
    result = run_gh_json(args)
    if not isinstance(result, dict):
        raise RuntimeError("unable to determine PR for current branch")
    return result


def normalize_login(username: str) -> str:
    """Strip the REST-only ``[bot]`` suffix so both APIs classify identically."""
    return BOT_SUFFIX.sub("", username or "").strip()


def is_review_bot(username: str) -> bool:
    login = normalize_login(username)
    return any(re.search(p, login) for p in REVIEW_BOT_PATTERNS)


def is_info_bot(username: str) -> bool:
    return any(re.search(p, username or "") for p in INFO_BOT_PATTERNS)


def flatten_pages(result: list[Any]) -> list[dict[str, Any]]:
    """Flatten the list of pages ``gh api --paginate --slurp`` returns.

    Shape validation belongs to ``run_gh_json_list``; by the time we get here the
    payload is known to be a list of pages.
    """
    entries: list[dict[str, Any]] = []
    for page in result:
        if isinstance(page, list):
            entries.extend(entry for entry in page if isinstance(entry, dict))
        elif isinstance(page, dict):
            entries.append(page)
    return entries


def get_issue_comments(owner: str, repo: str, pr_number: int) -> list[dict[str, Any]]:
    return run_gh_json_list([
        "api",
        f"repos/{owner}/{repo}/issues/{pr_number}/comments",
        "--paginate",
        "--slurp",
    ])


def get_reviews(owner: str, repo: str, pr_number: int) -> list[dict[str, Any]]:
    """Submitted reviews, read from REST because only REST carries ``html_url``.

    ``gh pr view --json reviews`` exposes the review's GraphQL node id, while the
    page anchor is keyed on the numeric database id, so a review body sourced
    that way reaches the caller with no link back to the review it came from.
    """
    return run_gh_json_list([
        "api",
        f"repos/{owner}/{repo}/pulls/{pr_number}/reviews",
        "--paginate",
        "--slurp",
    ])


def get_review_threads(owner: str, repo: str, pr_number: int) -> list[dict[str, Any]]:
    query = """
    query($owner: String!, $repo: String!, $pr: Int!, $after: String) {
      repository(owner: $owner, name: $repo) {
        pullRequest(number: $pr) {
          reviewThreads(first: 100, after: $after) {
            pageInfo {
              hasNextPage
              endCursor
            }
            nodes {
              id
              isResolved
              isOutdated
              path
              line
              firstComment: comments(first: 1) {
                nodes {
                  body
                  createdAt
                  author {
                    login
                  }
                }
              }
              lastComment: comments(last: 1) {
                nodes {
                  createdAt
                  author {
                    login
                  }
                }
              }
            }
          }
        }
      }
    }
    """
    threads: list[dict[str, Any]] = []
    cursor: str | None = None
    while True:
        args = [
            "api",
            "graphql",
            "-f",
            f"query={query}",
            "-F",
            f"owner={owner}",
            "-F",
            f"repo={repo}",
            "-F",
            f"pr={pr_number}",
        ]
        if cursor is not None:
            args.extend(["-F", f"after={cursor}"])

        result = run_g
```

### Core Architecture Module: `.agents/skills/iterate-pr/scripts/reply_to_thread.py`
```
#!/usr/bin/env python3
# /// script
# requires-python = ">=3.9"
# ///
"""
Reply to PR review threads.

Usage:
    python reply_to_thread.py THREAD_ID BODY [THREAD_ID BODY ...]

Accepts one or more (thread_id, body) pairs as positional arguments.
Batches all replies into a single GraphQL mutation for efficiency.

Example:
    python reply_to_thread.py PRRT_abc "Fixed the issue."
    python reply_to_thread.py PRRT_abc "Fixed." PRRT_def "Also fixed."
"""

from __future__ import annotations

import argparse
import json
import re
import subprocess
import sys

PROHIBITED_TERM_PATTERN = re.compile(
    r"\b(?:claude(?:\s+code)?|cloude\s+code|anthropic)\b",
    re.IGNORECASE,
)
SIGNATURE_PATTERN = re.compile(r"^\*[—-]\s+.+\*$")
SIGNOFF_PATTERN = re.compile(r"^\s*(?:signed-off-by|co-authored-by)\s*:", re.IGNORECASE)


def _normalize_body(body: str) -> str:
    """Normalize escaped newlines and strip attribution/sign-off text.

    Bash double quotes keep "\\n" literal, but reply bodies should contain
    actual newlines for readability.
    """
    normalized = body.replace("\\r\\n", "\\n").replace("\\n", "\n")

    sanitized_lines: list[str] = []
    for line in normalized.split("\n"):
        stripped = line.strip()
        if SIGNATURE_PATTERN.match(stripped) or SIGNOFF_PATTERN.match(stripped):
            continue

        had_prohibited_terms = bool(PROHIBITED_TERM_PATTERN.search(line))
        sanitized = PROHIBITED_TERM_PATTERN.sub("", line)
        sanitized = re.sub(r"\s{2,}", " ", sanitized).rstrip()
        if had_prohibited_terms and re.fullmatch(r"[\W_]*(?:and|or|and/or|&)?[\W_]*", sanitized.strip(), re.IGNORECASE):
            continue
        sanitized_lines.append(sanitized)

    sanitized = "\n".join(sanitized_lines).strip()
    sanitized = re.sub(r"\n{3,}", "\n\n", sanitized)

    return sanitized or "Updated."


def reply_to_threads(pairs: list[tuple[str, str]]) -> list[tuple[str, bool]]:
    """Reply to one or more review threads in a single GraphQL call.

    Returns a per-operation list of (thread_id, success) tuples.
    """
    # Build aliased mutation
    mutations = []
    for i, (thread_id, body) in enumerate(pairs):
        escaped_thread_id = json.dumps(thread_id)
        normalized_body = _normalize_body(body)
        if normalized_body != body.replace("\\r\\n", "\\n").replace("\\n", "\n"):
            print(
                f"Sanitized reply body for thread {thread_id} to remove signatures or attribution.",
                file=sys.stderr,
            )
        escaped_body = json.dumps(normalized_body)  # handles newlines, quotes
        mutations.append(
            f"  r{i}: addPullRequestReviewThreadReply(input: {{"
            f"pullRequestReviewThreadId: {escaped_thread_id}, "
            f"body: {escaped_body}"
            f"}}) {{ clientMutationId }}"
        )

    query = "mutation {\n" + "\n".join(mutations) + "\n}"

    try:
        result = subprocess.run(
            ["gh", "api", "graphql", "-f", f"query={query}"],
            capture_output=True,
            text=True,
            timeout=30,
        )
        if result.returncode != 0:
            print(f"GraphQL error: {result.stderr}", file=sys.stderr)
            return [(tid, False) for tid, _ in pairs]

        # Parse response to detect per-alias GraphQL errors
        try:
            response = json.loads(result.stdout)
        except (json.JSONDecodeError, TypeError):
            print(f"Failed to parse GraphQL response: {result.stdout}", file=sys.stderr)
            return [(tid, False) for tid, _ in pairs]

        data = response.get("data") or {}
        errors = response.get("errors") or []

        # Build a set of alias indices that have errors
        error_paths = set()
        for err in errors:
            for segment in err.get("path") or []:
                if isinstance(segment, str) and segment.startswith("r"):
                    error_paths.add(segment)

        operation_results = []
        for i, (tid, _) in enumerate(pairs):
            alias = f"r{i}"
            if alias in error_paths or data.get(alias) is None:
                operation_results.append((tid, False))
            else:
                operation_results.append((tid, True))

        if any(not ok for _, ok in operation_results):
            failed = [tid for tid, ok in operation_results if not ok]
            print(f"GraphQL partial failure for threads: {failed}", file=sys.stderr)

        return operation_results
    except subprocess.TimeoutExpired:
        print("Request timed out", file=sys.stderr)
        return [(tid, False) for tid, _ in pairs]


def main():
    parser = argparse.ArgumentParser(
        description="Reply to PR review threads",
        usage="%(prog)s THREAD_ID BODY [THREAD_ID BODY ...]",
    )
    parser.add_argument(
        "args",
        nargs="+",
        help="Alternating thread_id and body pairs",
    )
    parsed = parser.parse_args()

    if len(parsed.args) % 2 != 0:
        print("Error: arguments must be (thread_id, body) pairs", file=sys.stderr)
        sys.exit(1)

    pairs = []
    for i in range(0, len(parsed.args), 2):
        pairs.append((parsed.args[i], parsed.args[i + 1]))

    results = reply_to_threads(pairs)

    # Output results
    success = all(ok for _, ok in results)
    by_thread = {}
    for tid, ok in results:
        by_thread.setdefault(tid, []).append(ok)

    output = {
        "replied": sum(1 for _, ok in results if ok),
        "failed": sum(1 for _, ok in results if not ok),
        "operations": [
            {"thread_id": tid, "status": "ok" if ok else "failed"}
            for tid, ok in results
        ],
        "threads": {
            tid: "ok" if all(statuses) else "failed"
            for tid, statuses in by_thread.items()
        },
    }
    print(json.dumps(output, indent=2))

    if not success:
        sys.exit(1)


if __name__ == "__main__":
    main()

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #24722** (2026-11-30): **fix(mesheryctl): reject whitespace-only token names**
  *Symptoms*: ## Intent  Address pontusringblom's review on mesheryctl system token: document in the create and delete help text that token names are stored and matched exactly as typed including surrounding spaces, report empty or whitespace-only names accurately in the checkTokenName error, and add a regression test proving a whitespace-only token create leaves the meshconfig unchanged.  ## What Changed  - Reject empty and whitespace-only token names, and update the validation error to describe both cases. - Document that create stores token names exactly as typed and delete matches them exactly, including surrounding spaces. - Add regression coverage for blank-name validation and confirm a whitespace-only create leaves the meshconfig unchanged.  ## Risk Assessment  ✅ Low: The change is limited to token-name validation, help text, and executable regression coverage; the behavior matches the stated intent and introduces no material risk.  ## Testing  The focused regression tests passed. Live CLI runs confirmed the updated help and error text, unchanged config after whitespace-only create, and exact preservation and deletion of a name with surrounding spaces. Captured command output and config-state checks in the evidence artifact; no visual artifact applies to this CLI change.  - Live validation: ✅ go - 3 of 3 scenarios driven live against the product  | Scenario | Result | Live | Evidence | | --- | --- | --- | --- | | Run create and delete help; both explain that token names preserve or 

- **Issue #24720** (2026-11-30): **[Docs] Fix invalid README markup and accessibility**
  *Symptoms*: Fixes #24717.  **Notes for Reviewers**  - Repair unclosed/orphaned paragraphs and invalid heading nesting. - Replace invalid image `vertical-align` attributes with CSS and remove the duplicate width attribute. - Correct the Slack icon alt text and grammar.  **[Signed commits](https://docs.meshery.io/project/contributing#general-contribution-flow)** - [x] Yes, I signed my commits.  ## Validation - `git diff --check` - Targeted README assertions passed for paragraph balance, duplicate image attributes, invalid alignment attributes, and the reported text fixes.  <!-- This is an auto-generated comment: release notes by coderabbit.ai -->  <!-- coderabbit-ai-generated:v1 -->  ## Summary by CodeRabbit  * **Documentation**   * Refreshed the README’s presentation of feature accordions, the MeshMate community section, badges, and supported platforms; listed platforms and support statuses are unchanged.   * Added a description of dry-run deployments.   * Removed the CLI description from a commented-out section.  <!-- end of auto-generated comment: release notes by coderabbit.ai -->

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

### Incident Patch 1: `66792736` (2026-11-30)
**Commit Message**: Merge pull request #24200 from Swatantra-66/fix/registry-generate-nil-panic

[mesheryctl] Prevent nil pointer dereference and silent success in registry generate

**File**: `mesheryctl/internal/cli/root/registry/error.go` (modified, +18/-11)
```diff
@@ -24,58 +24,65 @@ var (
 	ErrPurgeUnsafePathCode       = "mesheryctl-1252"
 )
 
+func errString(err error) string {
+	if err == nil {
+		return ""
+	}
+	return err.Error()
+}
+
 func ErrUpdateRegistry(err error, path string) error {
-	return errors.New(ErrUpdateRegistryCode, errors.Alert, []string{"error updating registry at ", path}, []string{err.Error()}, []string{"Provided spreadsheet ID is incorrect", "Provided credential is incorrect"}, []string{"Ensure correct spreadsheet ID is provided", "Ensure correct credential is used"})
+	return errors.New(ErrUpdateRegistryCode, errors.Alert, []string{"error updating registry at ", path}, []string{errString(err)}, []string{"Provided spreadsheet ID is incorrect", "Provided credential is incorrect"}, []string{"Ensure correct spreadsheet ID is provided", "Ensure correct credential is used"})
 }
 
 func ErrGenerateModel(err error, modelName string) error {
-	return errors.New(ErrGenerateModelCode, errors.Alert, []string{fmt.Sprintf("error generating model: %s", modelName)}, []string{fmt.Sprintf("Error generating model: %s\n %s", modelName, err.Error())}, []string{"Registrant used for the model is not supported", "Verify the model's source URL.", "Failed to create a local directory in the filesystem for this model."}, []string{"Ensure that each kind of registrant used is a supported kind.", "Ensure correct model source URL is provided and properly formatted.", "Ensure sufficient permissions to allow creation of model directory."})
+	return errors.New(ErrGenerateModelCode, errors.Alert, []string{fmt.Sprintf("error generating model: %s", modelName)}, []string{fmt.Sprintf("Error generating model: %s\n %s", modelName, errString(err))}, []string{"Registrant used for the model is not supported", "Verify the model's source URL.", "Failed to create a local directory in the filesystem for this model."}, []string{"Ensure that each kind of registrant used is a supported kind.", "Ensure correct model source URL is provided and properly formatted.", "Ensure sufficient permissions to allow creation of model directory."})
 }
 
 func ErrGenerateComponent(err error, modelName, compName string) error {
-	return errors.New(ErrGenerateComponentCode, errors.Alert, []string{"Error generating component", fmt.Sprintf("component %s of model %s", compName, modelName)}, []string{err.Error()}, []string{}, []string{})
+	return errors.New(ErrGenerateComponentCode, errors.Alert, []string{"Error generating component", fmt.Sprintf("component %s of model %s", compName, modelName)}, []string{errString(err)}, []string{}, []string{})
 }
 
 func ErrUpdateModel(err error, modelName string) error {
-	return errors.New(ErrUpdateModelCode, errors.Alert, []string{"error updating model ", modelName}, []string{err.Error()}, []string{"Model does not exist"}, []string{"Ensure existence of model, check for typo in model name"})
+	return errors.New(ErrUpdateModelCode, errors.Alert, []string{"error updating model ", modelName}, []string{errString(err)}, []string{"Model does not exist"}, []string{"Ensure existence of model, check for typo in model name"})
 }
 
 func ErrUpdateComponent(err error, modelName, compName string) error {
-	return errors.New(ErrUpdateComponentCode, errors.Alert, []string{fmt.Sprintf("error updating component %s of model %s ", compName, modelName)}, []string{err.Error()}, []string{"Component does not exist", "Component definition is corrupted"}, []string{"Ensure existence of component, check for typo in component name", "Regenerate corrupted component"})
+	return errors.New(ErrUpdateComponentCode, errors.Alert, []string{fmt.Sprintf("error updating component %s of model %s ", compName, modelName)}, []string{errString(err)}, []string{"Component does not exist", "Component definition is corrupted"}, []string{"Ensure existence of component, check for typo in component name", "Regenerate corrupted component"})
 }
 
 func ErrParsingSheet(err error, obj string) error {
-	return errors.New(ErrParsingSheetCode, errors.Alert, []string{fmt.Sprintf("error parsing %s sheet", obj)}, []string{fmt.Sprintf("while parsing the %s sheet encountered an error: %s", obj, err)}, []string{"provided sheet id for %s might be incorrect"}, []string{"ensure the sheet id is correct"})
+	return errors.New(ErrParsingSheetCode, errors.Alert, []string{fmt.Sprintf("error parsing %s sheet", obj)}, []string{fmt.Sprintf("while parsing the %s sheet encountered an error: %s", obj, errString(err))}, []string{"provided sheet id for %s might be incorrect"}, []string{"ensure the sheet id is correct"})
 }
 
 func ErrGenerationTimeout(duration time.Duration) error {
 	return errors.New(ErrGenerationTimeoutCode, errors.Alert, []string{fmt.Sprintf("model generation timed out after %v", duration)}, []string{fmt.Sprintf("The model generation process exceeded the maximum allowed time of %v", duration)}, []string{"The model source may be unresponsive", "Network connectivity issues", "Large number of components to generate"}, []string{"Try gen
```

**File**: `mesheryctl/internal/cli/root/registry/error_format_test.go` (modified, +42/-0)
```diff
@@ -2,10 +2,12 @@ package registry
 
 import (
 	"errors"
+	"fmt"
 	"strings"
 	"testing"
 
 	meshkiterrors "github.com/meshery/meshkit/errors"
+	"github.com/stretchr/testify/assert"
 )
 
 // TestErrGenerateComponentFormat is a regression test for issue #22681: the
@@ -36,3 +38,43 @@ func TestErrGenerateComponentFormat(t *testing.T) {
 		t.Errorf("short description %q still contains a literal format verb", sdesc)
 	}
 }
+
+func TestRegistryErrors_NilErrorPanicGuards(t *testing.T) {
+	tests := []struct {
+		name string
+		fn   func() error
+	}{
+		{"ErrUpdateRegistry with nil error", func() error { return ErrUpdateRegistry(nil, "./models") }},
+		{"ErrGenerateModel with nil error", func() error { return ErrGenerateModel(nil, "my-model") }},
+		{"ErrGenerateComponent with nil error", func() error { return ErrGenerateComponent(nil, "my-model", "my-comp") }},
+		{"ErrUpdateModel with nil error", func() error { return ErrUpdateModel(nil, "my-model") }},
+		{"ErrUpdateComponent with nil error", func() error { return ErrUpdateComponent(nil, "my-model", "my-comp") }},
+		{"ErrParsingSheet with nil error", func() error { return ErrParsingSheet(nil, "models") }},
+		{"ErrParsingRelationship with nil error", func() error { return ErrParsingRelationship(nil, "my-model") }},
+		{"ErrPublish with nil error", func() error { return ErrPublish(nil, "website") }},
+		{"ErrModelGenerationFailed with nil error", func() error { return ErrModelGenerationFailed("my-model", nil) }},
+		{"ErrPurgeReadModelsDir with nil error", func() error { return ErrPurgeReadModelsDir(nil, "./models") }},
+		{"ErrPurgeRemove with nil error", func() error { return ErrPurgeRemove(nil, "./models/v1.0.0") }},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			assert.NotPanics(t, func() {
+				err := tt.fn()
+				assert.NotNil(t, err)
+			})
+		})
+	}
+}
+
+func TestErrUpdateRegistry_NilAndCustomErrors(t *testing.T) {
+	// Assert nil error does not panic and returns non-nil error
+	errNil := ErrUpdateRegistry(nil, "./models")
+	assert.NotNil(t, errNil)
+
+	// Assert custom error is captured
+	customErr := fmt.Errorf("request to Google Spreadsheet returned HTTP status 500")
+	errCustom := ErrUpdateRegistry(customErr, "./models")
+	assert.NotNil(t, errCustom)
+	assert.Contains(t, errCustom.Error(), "500")
+}
```

**File**: `mesheryctl/internal/cli/root/registry/generate.go` (modified, +18/-2)
```diff
@@ -203,8 +203,9 @@ mesheryctl registry generate --spreadsheet-id "1DZHnzxYWOlJ69Oguz4LkRVTFM79kC2tu
 			}
 
 			resp, err := srv.Spreadsheets.Get(spreadsheeetID).Fields().Do()
-			if err != nil || resp.HTTPStatusCode != 200 {
-				utils.Log.Error(ErrUpdateRegistry(err, outputLocation))
+			if err != nil || resp == nil || resp.HTTPStatusCode != 200 {
+				err = handleSpreadsheetResponseError(resp, err, outputLocation)
+				utils.Log.Error(err)
 				return err
 			}
 			fmt.Println("✅ Connected to spreadsheet successfully")
@@ -254,6 +255,21 @@ mesheryctl registry generate --spreadsheet-id "1DZHnzxYWOlJ69Oguz4LkRVTFM79kC2tu
 	},
 }
 
+// handleSpreadsheetResponseError processes Google Spreadsheet request failures,
+// ensuring non-nil errors, preserving request diagnostics, and wrapping them with ErrUpdateRegistry.
+func handleSpreadsheetResponseError(resp *sheets.Spreadsheet, err error, location string) error {
+	if err == nil {
+		if resp != nil {
+			err = fmt.Errorf("request to Google Spreadsheet returned HTTP status %d", resp.HTTPStatusCode)
+		} else {
+			err = fmt.Errorf("request to Google Spreadsheet returned empty response")
+		}
+	} else if resp != nil && resp.HTTPStatusCode != 0 {
+		err = fmt.Errorf("%w (HTTP status %d)", err, resp.HTTPStatusCode)
+	}
+	return ErrUpdateRegistry(err, location)
+}
+
 func init() {
 	generateCmd.PersistentFlags().StringVar(&spreadsheeetID, "spreadsheet-id", "", "spreadsheet ID for the integration spreadsheet")
 	generateCmd.PersistentFlags().StringVar(&spreadsheeetCred, "spreadsheet-cred", "", "base64 encoded credential to download the spreadsheet")
```

**File**: `mesheryctl/internal/cli/root/registry/generate_test.go` (modified, +100/-0)
```diff
@@ -1,13 +1,17 @@
 package registry
 
 import (
+	"fmt"
 	"testing"
 	"time"
 
+	meshkiterrors "github.com/meshery/meshkit/errors"
 	meshkitRegistryUtils "github.com/meshery/meshkit/registry"
+	"github.com/meshery/meshery/mesheryctl/pkg/utils"
 	"github.com/spf13/cobra"
 	"github.com/spf13/pflag"
 	"github.com/stretchr/testify/assert"
+	"google.golang.org/api/sheets/v4"
 )
 
 // resetGenerateFlags resets all flags to their default values
@@ -371,3 +375,99 @@ func TestGenerateCmdArgs(t *testing.T) {
 		})
 	}
 }
+
+func TestGenerateCmd_InvalidCredentials(t *testing.T) {
+	prevLog := utils.Log
+	t.Cleanup(func() { utils.Log = prevLog })
+	utils.SetupMeshkitLoggerTesting(t, false)
+
+	origCred := spreadsheeetCred
+	origID := spreadsheeetID
+	origCSVDir := csvDirectory
+	origOutputLocation := outputLocation
+	origRegistryLocation := registryLocation
+	defer func() {
+		spreadsheeetCred = origCred
+		spreadsheeetID = origID
+		csvDirectory = origCSVDir
+		outputLocation = origOutputLocation
+		registryLocation = origRegistryLocation
+	}()
+
+	spreadsheeetCred = "invalid-token"
+	spreadsheeetID = "some-id"
+	csvDirectory = ""
+
+	err := generateCmd.RunE(generateCmd, []string{})
+	assert.Error(t, err, "generateCmd.RunE must return an error when credentials are invalid")
+	assert.Contains(t, err.Error(), "Invalid JWT Token")
+}
+
+func TestHandleSpreadsheetResponseError(t *testing.T) {
+	const testLocation = "./models"
+
+	tests := []struct {
+		name         string
+		resp         *sheets.Spreadsheet
+		err          error
+		expectedCode string
+		containsDiag string
+	}{
+		{
+			name:         "Direct network or request error preserved",
+			resp:         nil,
+			err:          fmt.Errorf("connection refused"),
+			expectedCode: ErrUpdateRegistryCode,
+			containsDiag: "connection refused",
+		},
+		{
+			name: "Non-200 HTTP status code 403 preserved",
+			resp: func() *sheets.Spreadsheet {
+				r := &sheets.Spreadsheet{}
+				r.HTTPStatusCode = 403
+				return r
+			}(),
+			err:          nil,
+			expectedCode: ErrUpdateRegistryCode,
+			containsDiag: "HTTP status 403",
+		},
+		{
+			name: "Non-200 HTTP status code 404 preserved",
+			resp: func() *sheets.Spreadsheet {
+				r := &sheets.Spreadsheet{}
+				r.HTTPStatusCode = 404
+				return r
+			}(),
+			err:          nil,
+			expectedCode: ErrUpdateRegistryCode,
+			containsDiag: "HTTP status 404",
+		},
+		{
+			name:         "Nil response with nil error formats empty response diagnostic",
+			resp:         nil,
+			err:          nil,
+			expectedCode: ErrUpdateRegistryCode,
+			containsDiag: "empty response",
+		},
+		{
+			name: "Non-nil error with non-200 HTTP status code appends status",
+			resp: func() *sheets.Spreadsheet {
+				r := &sheets.Spreadsheet{}
+				r.HTTPStatusCode = 404
+				return r
+			}(),
+			err:          fmt.Errorf("spreadsheet not found on remote"),
+			expectedCode: ErrUpdateRegistryCode,
+			containsDiag: "spreadsheet not found on remote (HTTP status 404)",
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			resErr := handleSpreadsheetResponseError(tt.resp, tt.err, testLocation)
+			assert.Error(t, resErr)
+			assert.Equal(t, tt.expectedCode, meshkiterrors.GetCode(resErr))
+			assert.Contains(t, resErr.Error(), tt.containsDiag)
+		})
+	}
+}
```

---

### Incident Patch 2: `e707db4f` (2026-11-30)
**Commit Message**: Merge branch 'master' into fix/registry-generate-nil-panic

**File**: `docs/catalog/deployment/efb9258a-773e-4fce-8f62-a444299eaf1f.md` (added, +21/-0)
```diff
@@ -0,0 +1,21 @@
+---
+layout: item
+name: Atharva - WordPress Kubernetes Architecture
+publishedVersion: 0.0.4
+userId: 23499e29-f28a-49a8-a95b-a876859f2b5f
+userName: Atharva Dharmare
+userAvatarURL: https://avatars.githubusercontent.com/u/223110007?v=4
+type: deployment
+compatibility:
+    - kubernetes-secret-generator
+patternId: efb9258a-773e-4fce-8f62-a444299eaf1f
+image: /assets/images/logos/service-mesh-pattern.svg
+patternInfo: |
+  WordPress%20and%20MySQL%20Kubernetes%20architecture%20with%20Ingress%2C%20ConfigMap%2C%20Secret%2C%20PersistentVolumeClaim%2C%20and%20NetworkPolicy.
+patternCaveats: |
+  None.
+createdAt: 2026-11-30T08:05:01Z
+permalink: catalog/deployment/atharva-wordpress-kubernetes-architecture-efb9258a-773e-4fce-8f62-a444299eaf1f.html
+URL: 'https://raw.githubusercontent.com/meshery/meshery.io/master/catalog/efb9258a-773e-4fce-8f62-a444299eaf1f/0.0.4/design.yml'
+downloadLink: efb9258a-773e-4fce-8f62-a444299eaf1f/design.yml
+---
\ No newline at end of file
```

**File**: `docs/content/en/concepts/architecture/meshsync.md` (modified, +4/-6)
```diff
@@ -80,11 +80,9 @@ In operator (broker) mode, MeshSync publishes resource events to the NATS subjec
 When it starts, MeshSync serves two HTTP endpoints on port `11000`:
 
 - `GET /healthz` - liveness; always returns `200` while the process is alive.
-- `GET /readyz` - readiness; returns `200` once MeshSync has established its connection to the Broker (broker mode), and `503` before that.
-
-{{% alert color="info" title="Readiness caveat" %}}
-`/readyz` reflects that MeshSync has <strong>connected to the Broker</strong>, not that its informer caches have finished syncing. A <code>200</code> from <code>/readyz</code> therefore means "connected", not necessarily "cluster snapshot fully primed".
-{{% /alert %}}
+- `GET /readyz` - startup readiness; see the
+  [Broker configuration guide]({{< ref "guides/infrastructure-management/configuring-operator-meshsync-broker.md#health-endpoints-and-probes" >}})
+  for its semantics.
 
 # Scalability and Performance
 
@@ -164,7 +162,7 @@ kubectl -n meshery rollout status deploy/meshery-meshsync
 ```bash
 kubectl -n meshery port-forward deploy/meshery-meshsync 11000:11000 &
 curl -sS http://127.0.0.1:11000/healthz   # liveness: "ok"
-curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz   # 200 once connected to Broker
+curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz   # 200 after initial Broker connection
 ```
 
 **Verify which Broker MeshSync is connected to:**
```

**File**: `docs/content/en/guides/configuration-management/importing-models/index.md` (modified, +1/-1)
```diff
@@ -41,4 +41,4 @@ A URL must point at the file itself, not at a web page that shows it.
     - **CSV Import**: step through uploading the model, component, and relationship CSV files. Each step offers a template to download.
 4. Click **Import**. The model appears in the **Models** list.
 
-<a href="./images/ImportModel.gif"><img alt="Import-Model" style="width:500px;height:auto;" src="./images/ImportModel.gif" /></a>
+<a href="./images/ImportModel.gif"><img alt="Import-Model" style="width:100%;max-width:600px;height:auto;" src="./images/ImportModel.gif" /></a>
```

**File**: `docs/content/en/guides/infrastructure-management/configuring-operator-meshsync-broker.md` (modified, +14/-4)
```diff
@@ -241,23 +241,33 @@ The `MeshSync` resource's `status` reports where MeshSync is publishing (`publis
 MeshSync serves two HTTP endpoints on port `11000` from the moment the process starts:
 
 - `GET /healthz` - liveness. Returns `200` while the process is alive, even before (or without) a Broker connection.
-- `GET /readyz` - readiness. Returns `503` until MeshSync has established its Broker connection, then `200`.
+- `GET /readyz` - startup readiness; see below for its semantics.
 
 ```bash
 kubectl -n meshery port-forward deploy/meshery-meshsync 11000:11000 &
 curl -sS http://127.0.0.1:11000/healthz
 curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz
 ```
 
-`/readyz` means "connected to the Broker", not "informer caches fully primed". Right after a restart, MeshSync can be ready while its cluster snapshot is still filling in.
+`/readyz` means "initial Broker connection established", not "currently
+connected to the Broker" or "informer caches fully primed". After the initial
+connection, NATS reconnects are handled independently. Use the connection's
+**Diagnostics** section and MeshSync/Meshery Server logs to check current
+Broker connectivity.
 
 The operator-managed Deployment currently ships an exec-based liveness probe (it periodically runs `./meshery-meshsync -h`) and intentionally no readiness probe, since no Kubernetes Service routes traffic to MeshSync. If you run MeshSync under your own management (outside the Operator), wire HTTP probes to port `11000`: `/healthz` for liveness and, if you want Broker-connection state surfaced in pod conditions, `/readyz` for readiness.
 
 The port is fixed at `11000` and is not configurable.
 
 ### Broker connectivity at startup
 
-Before opening its NATS connection, MeshSync verifies the Broker is reachable by polling the Broker's HTTP monitoring endpoint, `http://<broker-host>:8222/connz`, once per second for up to 5 minutes (each probe times out after 5 seconds). While this retry loop runs, `/readyz` reports `503`. If the Broker never becomes reachable, MeshSync exits with an error; in operator mode, Kubernetes restarts the pod with backoff, so a Broker that comes up late is tolerated.
+Before opening its NATS connection, MeshSync verifies the Broker is reachable
+by polling its HTTP monitoring endpoint,
+`http://<broker-host>:8222/connz`, once per second for up to 5 minutes (each
+probe times out after 5 seconds). While this initial retry loop runs, `/readyz`
+reports `503`. If the Broker never becomes reachable, MeshSync exits with an
+error; in operator mode, Kubernetes restarts the pod with backoff, so a Broker
+that comes up late is tolerated.
 
 After a successful connection, reconnection is handled by the NATS client automatically (2-second reconnect intervals, up to 60 attempts). None of these timings are configurable.
 
@@ -378,7 +388,7 @@ mesheryctl system check --operator
 kubectl -n meshery get broker meshery-broker -o jsonpath='{.status.conditions}{"\n"}'
 kubectl -n meshery get meshsync meshery-meshsync -o jsonpath='{.status.conditions}{"\n"}'
 
-# MeshSync readiness (connected to Broker)
+# MeshSync startup readiness (after initial Broker connection)
 kubectl -n meshery port-forward deploy/meshery-meshsync 11000:11000 &
 curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz
 ```
```

**File**: `docs/content/en/guides/troubleshooting/meshery-operator-meshsync.md` (modified, +54/-2)
```diff
@@ -88,6 +88,56 @@ Some common failure situations that Meshery users might face are described below
       - The Meshery Database is stale. Meshery Server's database is a cache of cluster state, and you can reset it from Meshery UI.
       - MeshSync and Broker are orphaned: Meshery Operator is gone, but MeshSync and Broker are still running.
       - **Broker unreachable / not authenticated (out-of-cluster Meshery):** the Broker is `ClusterIP`-only and unreachable, or Meshery is not presenting the NATS token. See [Out-of-Cluster Deployment](#out-of-cluster-deployment); the connection's [Diagnostics](#diagnostics-in-the-connection-detail-view) will report `broker_unreachable` with remediation.
+
+1. **Situation:** A MeshSync flush/resync operation fails because the Broker is
+   disconnected, or resources do not reappear after a successful flush.
+   1. **Probable causes:**
+      - The MeshSync handler is unavailable or the Broker is disconnected, so
+        Meshery Server cannot publish the resync request. In this case, the
+        cache is not flushed.
+      - A resync request was published and the cache flush succeeded, but
+        resources have not yet repopulated. Allow discovery time to complete
+        before triggering another resync.
+   2. **Diagnostics:**
+      - Open the Kubernetes connection's **Diagnostics** section in Meshery UI
+        and check the Operator, MeshSync, and Broker connectivity status.
+
+      - Inspect MeshSync logs:
+
+        ```bash
+        kubectl -n meshery logs deploy/meshery-meshsync
+        ```
+
+      - Check MeshSync startup readiness with `/readyz` (see the
+        [Broker configuration guide]({{< ref "guides/infrastructure-management/configuring-operator-meshsync-broker.md#health-endpoints-and-probes" >}})).
+        For current connectivity, check the connection's **Diagnostics**
+        section in Meshery and inspect MeshSync and Meshery Server logs:
+
+        ```bash
+        kubectl -n meshery port-forward deploy/meshery-meshsync 11000:11000
+        curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz
+        ```
+
+      - Inspect Meshery Server logs for Broker disconnection or resync
+        publication errors.
+
+   3. **Remediation and verification:**
+      - Restore Broker connectivity. For out-of-cluster deployments, verify
+        Broker reachability and NATS authentication as described in
+        [Out-of-Cluster Deployment](#out-of-cluster-deployment).
+      - Confirm current MeshSync and Broker connectivity in the connection's
+        **Diagnostics** section.
+      - If a previous flush succeeded but resources remain absent after
+        allowing discovery time, trigger a fresh discovery by restarting
+        MeshSync:
+
+        ```bash
+        kubectl -n meshery rollout restart deploy/meshery-meshsync
+        ```
+
+      - Allow discovery time to complete, then verify that cluster resources
+        reappear in Meshery.
+
 1. **Situation:** The `meshery-nats` (Broker) pod is in `CrashLoopBackOff` and never becomes ready.
    1. **Probable cause:** Some Meshery Operator versions inject the NATS token into `nats.conf` **unquoted** (`token: $NATS_TOKEN`). When the generated token happens to look like a number, the NATS config parser rejects it and the pod crash-loops. Confirm with `kubectl logs -n meshery meshery-nats-0 -c nats` (look for a `variable reference for 'NATS_TOKEN' ... could not be parsed` error). The fix belongs in the Operator (quote it: `token: "$NATS_TOKEN"`); redeploying often generates a token that parses.
 1. **Situation:** The `meshery-operator` pod never becomes ready after connecting a cluster. Its `kube-rbac-proxy` container is in `ImagePullBackOff`, and/or its `manager` container crash-loops with `open /tmp/k8s-webhook-server/serving-certs/tls.crt: no such file or directory`.
@@ -291,11 +341,13 @@ kubectl -n meshery set env deploy/meshery-meshsync DEBUG=true
 ```bash
 kubectl -n meshery port-forward deploy/meshery-meshsync 11000:11000 &
 curl -sS http://127.0.0.1:11000/healthz    # liveness
-curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz   # 200 == connected to Broker
+curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:11000/readyz
 ```
 
 {{% alert color="info" title="What readiness does and does not mean" %}}
-<code>/readyz</code> returns <code>200</code> once MeshSync has connected to the Broker, <strong>not</strong> once its informer caches have finished priming. Immediately after a (re)start MeshSync may report ready while its cluster snapshot is still filling in. If Meshery shows a partial cluster right after a restart, give discovery a moment or trigger a fresh discovery with <code>kubectl -n meshery rollout restart deploy/meshery-meshsync</code>.
+For `/readyz` semantics and how to check current Broker connectivity, see the
+[Broker configuration guide]({{< ref "guides/infrastructure-management/configuring-operator-meshsync-broker.md#health
```

**File**: `docs/content/en/project/contributing/contributing-controllers-config.md` (modified, +10/-7)
```diff
@@ -419,11 +419,13 @@ rules govern it:
   (`server/models/broker_supervisor.go`). Once the connection has been down for
   `brokerStaleAfter` it re-reads the endpoint and token, and when either changed
   it rebuilds the handler in place under `meshsyncMutex` with the inputs the
-  original was built from, and stops the old one only once the replacement is
-  attached; a rebuild that attaches nothing keeps the old handler and its
-  supervisor, which retries on the next tick. A merely-down Broker (same
-  endpoint and token), a token not provisioned yet, an endpoint that cannot be
-  resolved (even alongside a new token), and a live connection are left alone.
+  original was built from, and stops the old one only once the replacement
+  reports `IsConnected()` after re-acquiring `meshsyncMutex`; a rebuild that
+  attaches nothing or whose replacement is disconnected at that recheck rolls
+  back to the old handler and its supervisor, which retries on the next tick.
+  A merely-down Broker (same endpoint and token), a token not provisioned yet,
+  an endpoint that cannot be resolved (even alongside a new token), and a live
+  connection are left alone.
   A changed endpoint counts only if it answers a TCP dial (`brokerReachable`):
   `GetPublicEndpoint` returns the first published candidate that answers and
   falls back to the internal one when none does, so a down Broker reached
@@ -605,8 +607,9 @@ Unit coverage that exists today:
   rebuild (merely down, live connection, token not provisioned, no endpoint),
   the outage clock resetting on reconnect, a removed handler ending its
   supervisor, the real ticker driving a rebuild, a failed rebuild keeping the
-  old handler and retrying, and a handler that fails to start closing its
-  broker connection.
+  old handler and retrying, the live `IsConnected()` check deciding whether to
+  accept or roll back a replacement after re-acquiring `meshsyncMutex`, and a
+  handler that fails to start closing its broker connection.
 - `server/models/operator_chart_version_test.go` - `operator.version` selecting
   the operator Helm chart version, the layering it resolves through, and the
   cases where a chart-version reconcile must not touch the cluster.
```

**File**: `docs/content/en/reference/mesheryctl/environment/list.md` (modified, +16/-5)
```diff
@@ -67,15 +67,26 @@ mesheryctl environment list --orgId [orgId] --pagesize [pagesize]
 </div>
 </pre> 
 
+List environments as JSON for use in scripts
+<pre class='codeblock-pre'>
+<div class='codeblock'>
+<div class='clipboardjs'>
+mesheryctl environment list --orgId [orgId] --output-format json
+
+</div>
+</div>
+</pre> 
+
 ## Options
 
 <pre class='codeblock-pre'>
 <div class='codeblock'>
-  -c, --count          (optional) Display count only
-  -h, --help           help for list
-      --orgId string   Organization ID
-      --page int       (optional) Page number of paginated results (default 1)
-      --pagesize int   (optional) Number of results per page (default 10)
+  -c, --count                  (optional) Display count only
+  -h, --help                   help for list
+      --orgId string           Organization ID
+  -o, --output-format string   (optional) format to display in [table|json|yaml] (default "table")
+      --page int               (optional) Page number of paginated results (default 1)
+      --pagesize int           (optional) Number of results per page (default 10)
 
 </div>
 </pre>
```

**File**: `docs/data/catalog/efb9258a-773e-4fce-8f62-a444299eaf1f/0.0.4/artifacthub-pkg.yml` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+version: 0.0.4
+name: atharva---wordpress-kubernetes-architecture
+displayName: Atharva - WordPress Kubernetes Architecture
+createdAt: "2026-11-30T08:05:01Z"
+description: WordPress and MySQL Kubernetes architecture with Ingress, ConfigMap, Secret, PersistentVolumeClaim, and NetworkPolicy.
+logoURL: https://raw.githubusercontent.com/meshery/meshery.io/0b8585231c6e2b3251d38f749259360491c9ee6b/assets/images/brand/meshery-logo.svg
+license: Apache-2.0
+homeURL: https://docs.meshery.io/concepts/logical/designs
+links:
+    - name: download
+      url: ../../catalog/efb9258a-773e-4fce-8f62-a444299eaf1f/0.0.4/design.yml
+    - name: Meshery Catalog
+      url: https://meshery.io/catalog
+readme: "None. \n ##h4 Caveats and Consideration \n"
+install: mesheryctl design import -f
+provider:
+    name: 23499e29-f28a-49a8-a95b-a876859f2b5f
+screenshots:
+    - title: Meshery Project
+      url: https://raw.githubusercontent.com/meshery/meshery.io/master/assets/images/logos/meshery-gradient.png
```

---

### Incident Patch 3: `f345aabf` (2026-11-30)
**Commit Message**: fix(mesheryctl): clarify token name storage and error text

Document that token names are stored and matched exactly as typed, including
surrounding spaces, and report empty/whitespace-only names in the validation
error. Add a regression test proving a whitespace-only create leaves the
meshconfig untouched.

Addresses review feedback on #24722.

Signed-off-by: sapnasingh4852-source <[REDACTED_EMAIL]>

**File**: `mesheryctl/internal/cli/root/system/token.go` (modified, +3/-3)
```diff
@@ -55,7 +55,7 @@ var tokenCmd = &cobra.Command{
 func checkTokenName(n int) cobra.PositionalArgs {
 	return func(cmd *cobra.Command, args []string) error {
 		if len(args) != n || strings.TrimSpace(args[0]) == "" {
-			return fmt.Errorf("token name is required in command, accepts %d arg(s), received %d or empty string", n, len(args))
+			return fmt.Errorf("token name is required in command, accepts %d arg(s), received %d or empty/whitespace-only string", n, len(args))
 		}
 		return nil
 	}
@@ -64,7 +64,7 @@ func checkTokenName(n int) cobra.PositionalArgs {
 var createTokenCmd = &cobra.Command{
 	Use:   "create <token-name>",
 	Short: "Create a token in your meshconfig",
-	Long: `Create the token with provided token name (optionally token path) to your meshconfig tokens. The token name must not be empty or contain only whitespace.
+	Long: `Create the token with provided token name (optionally token path) to your meshconfig tokens. The token name must not be empty or contain only whitespace, and it is stored exactly as typed, so surrounding spaces become part of the name.
 	Find more information at: https://docs.meshery.io/reference/mesheryctl/system/token/create`,
 	Example: `
 mesheryctl system token create my-token -f [token-path]
@@ -102,7 +102,7 @@ mesheryctl system token create my-token -f [token-path] --set
 var deleteTokenCmd = &cobra.Command{
 	Use:   "delete <token-name>",
 	Short: "Delete a token from your meshconfig",
-	Long:  "Delete the token with provided token name from your meshconfig tokens. The token name must not be empty or contain only whitespace. A token that a context still uses cannot be deleted; set another token on that context first.",
+	Long:  "Delete the token with provided token name from your meshconfig tokens. The token name must not be empty or contain only whitespace, and it is matched exactly as stored, including surrounding spaces. A token that a context still uses cannot be deleted; set another token on that context first.",
 	Example: `
 mesheryctl system token delete my-token
 	`,
```

**File**: `mesheryctl/internal/cli/root/system/token_test.go` (modified, +38/-0)
```diff
@@ -45,6 +45,44 @@ func TestCheckTokenNameRejectsBlankName(t *testing.T) {
 	}
 }
 
+func TestTokenCreateWhitespaceNameLeavesConfigUnchanged(t *testing.T) {
+	configPath := filepath.Join(t.TempDir(), "config.yaml")
+	original := `contexts:
+  local:
+    endpoint: http://localhost:9081
+    token: default
+current-context: local
+tokens:
+  - location: auth.json
+    name: default
+`
+	if err := os.WriteFile(configPath, []byte(original), 0o644); err != nil {
+		t.Fatal(err)
+	}
+
+	originalCfgFile := utils.CfgFile
+	originalDefaultConfigPath := utils.DefaultConfigPath
+	t.Cleanup(func() {
+		utils.CfgFile = originalCfgFile
+		utils.DefaultConfigPath = originalDefaultConfigPath
+		viper.Reset()
+		BreakupFunc()
+	})
+
+	utils.SetupCustomContextEnv(t, configPath)
+
+	b := utils.SetupMeshkitLoggerTesting(t, false)
+	SystemCmd.SetOut(b)
+	SystemCmd.SetArgs([]string{"token", "create", "   "})
+	err := SystemCmd.Execute()
+	require.Error(t, err)
+	assert.Contains(t, err.Error(), "token name is required")
+
+	after, readErr := os.ReadFile(configPath)
+	require.NoError(t, readErr)
+	assert.Equal(t, original, string(after), "whitespace-only create must leave the meshconfig unchanged")
+}
+
 func TestTokenCreateCmd(t *testing.T) {
 	// get current directory
 	_, filename, _, ok := runtime.Caller(0)
```

#### Recent Merged Pull Requests:
- **PR #24722** (2026-11-30): fix(mesheryctl): reject whitespace-only token names (@sapnasingh4852-source)
- **PR #24720** (2026-11-30): [Docs] Fix invalid README markup and accessibility (@AtharvaKulkarniIT)
- **PR #24718** (closed): [Server] Prevent embedded MeshSync restart from reattaching handlers during Kubernetes disconnect (@Prakhar1Ojha)
- **PR #24710** (closed): [Server] Add pageSize forwarding tests and handlers for nested Workspace resources (#24690) (@Prakhar1Ojha)
- **PR #24703** (2026-11-30): [UI] Fix inverted fullscreen tooltip, mismatched action labels, and keyboard dismissal in YAMLDialog (#24702) (@Prakhar1Ojha)
- **PR #24686** (2026-11-30): fix(ui): defensively guard event targets and file type detection in performance handlers (@madhavzanwar)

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

## X. Empirical Invariant Guard in error.go

**RULE**:
When implementing operations in `mesheryctl/internal/cli/root/registry/error.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `66792736`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `mesheryctl/internal/cli/root/registry/error.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
func errString(err error) string {
	if err == nil {
		return ""
	}
	return err.Error()
}

	return errors.New(ErrUpdateRegistryCode, errors.Alert, []string{"error updating registry at ", path}, []string{errString(err)}, []string{"Provided spreadsheet ID is incorrect", "Provided credential is incorrect"}, []string{"Ensure correct spreadsheet ID is provided", "Ensure correct credential is used"})
	return errors.New(ErrGenerateModelCode, errors.Alert, []string{fmt.Sprintf("error generating model: %s", modelName)}, []string{fmt.Sprintf("Error generating model: %s\n %s", modelName, errString(err))}, []string{"Registrant used for the model is not supported", "Verify the model's source URL.", "Failed to create a local directory in the filesystem for this model."}, []string{"Ensure that each kind of registrant used is a supported kind.", "Ensure correct model source URL is provided and properly formatted.", "Ensure sufficient permissions to allow creation of model directory."})
	return errors.New(ErrGenerateComponentCode, errors.Alert, []string{"Error generating component", fmt.Sprintf("component %s of model %s", compName, modelName)}, []string{errString(err)}, []string{}, []string{})
	retu
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	return errors.New(ErrUpdateRegistryCode, errors.Alert, []string{"error updating registry at ", path}, []string{err.Error()}, []string{"Provided spreadsheet ID is incorrect", "Provided credential is incorrect"}, []string{"Ensure correct spreadsheet ID is provided", "Ensure correct credential is used"})
	return errors.New(ErrGenerateModelCode, errors.Alert, []string{fmt.Sprintf("error generating model: %s", modelName)}, []string{fmt.Sprintf("Error generating model: %s\n %s", modelName, err.Error())}, []string{"Registrant used for the model is not supported", "Verify the model's source URL.", "Failed to create a local directory in the filesystem for this model."}, []string{"Ensure that each kind of registrant used is a supported kind.", "Ensure correct model source URL is provided and properly formatted.", "Ensure sufficient permissions to allow creation of model directory."})
	return errors.New(ErrGenerateComponentCode, errors.Alert, []string{"Error generating component", fmt.Sprintf("component %s of model %s", compName, modelName)}, []string{err.Error()}, []string{}, []string{})
	return errors.New(ErrUpdateModelCode, errors.Alert, []string{"error updating model ", modelName}, []str
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `66792736` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
