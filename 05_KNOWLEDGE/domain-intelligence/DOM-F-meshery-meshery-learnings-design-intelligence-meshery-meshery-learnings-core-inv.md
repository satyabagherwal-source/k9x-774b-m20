# Domain F — Design Intelligence: Design Intelligence: meshery-meshery-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T06:54:03.230Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T06:54:03.230Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshery-meshery-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshery-meshery-learnings.md`  
> **Source**: github ([https://github.com/meshery/meshery](https://github.com/meshery/meshery))  
> **Source Version**: `343efd96`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T06:53:52.372Z  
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
> **Harvest Timestamp**: 2026-12-27T06:53:52.365Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshery/meshery`
- **Description**: Meshery, the cloud native manager
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 12704 stars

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
- **Issue #27074** (2026-12-27): **[mesheryctl] Reject whitespace-only component search queries**
  *Symptoms*: Fixes #24911  `mesheryctl component search "   "` passed argument validation and sent a whitespace-only query to the server. This trims the query with `strings.TrimSpace`, rejects it if empty after trimming, and sends the trimmed value otherwise.  Added two test cases: whitespace-only query throws invalid argument error, and a name with surrounding spaces is trimmed before search. `TestSearchComponent` passes locally.  Signed-off commit included.  <!-- This is an auto-generated comment: release notes by coderabbit.ai -->  <!-- coderabbit-ai-generated:v1 -->  ## Summary by CodeRabbit  * **Bug Fixes**   * Component searches now reject blank or whitespace-only queries and ignore surrounding whitespace when processing search terms.  <!-- end of auto-generated comment: release notes by coderabbit.ai -->

- **Issue #27068** (2026-12-27): **test(mesheryctl): update workspace environment error expectations**
  *Symptoms*: ## Problem  `mesheryctl Unit tests` fails on `master` in `TestWorkspaceEnvironment` (package `mesheryctl/internal/cli/root/workspaces`). Fixes #27060.  After #26861 (`c5c4cba2a7`, `0f8c0694ab`), `MakeRequest` parses Meshery Server's error JSON and wraps the result to keep the server's advice. The workspace environment expectations were not updated:  1. `remove_failure_keeps_the_server's_message`: the error now carries the parsed server message `Unable to remove an environment from workspace: environment not found (meshery-server-1457)` instead of the raw JSON body. 2. `a_login_or_server_failure_keeps_its_own_error`: the HTTP 500 error is wrapped by `WithServerAdvice`, so `AssertMeshkitErrorsEqual`'s `reflect.TypeOf(got)` check saw `*utils.serverError` instead of `*meshkiterrors.Error`, and the expected message was still the raw JSON body.  ## Change  - Update `testdata/workspace.environment.remove.error.golden` to the parsed server message. - Expect the parsed message for the HTTP 500 case in `environment_test.go`. - `AssertMeshkitErrorsEqual` now compares the MeshKit error an error carries (via `errors.As`) instead of the outer wrapper type, so commands that keep the server's advice can be asserted the same way as before.  ## Verification  ``` go test --short ./mesheryctl/internal/cli/root/workspaces/ -run 'TestWorkspaceEnvironment$' -count=1 go test --short ./mesheryctl/... -count=1 go vet ./mesheryctl/pkg/utils ./mesheryctl/internal/cli/root/workspaces ```  - `TestWorkspac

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

### Incident Patch 1: `343efd96` (2026-12-27)
**Commit Message**: Merge pull request #26571 from sameerk4525-gif/fix/25966-final

fix(mesheryctl): preserve design export extension and classify OCI image archives

**File**: `docs/content/en/guides/configuration-management/import-export-designs.md` (modified, +12/-2)
```diff
@@ -257,10 +257,14 @@ mesheryctl design export <design-name-or-ID> [--type <type>] [-o <directory>]
 
 - `--type` is one of:
     - `current` (default): the design as Meshery stores it now.
-    - `original`: the file you originally imported, such as the Helm chart or manifest.
+    - `original`: the file you originally imported, such as a Helm chart, a manifest, or an OCI image archive.
     - `oci`: the design as an OCI image.
 - `-o` is the directory to save the file in. The default is the current directory.
 
+For `--type original`, `mesheryctl` saves the original OCI archive bytes as a `.tar` file when Meshery Server responds with `application/tar` or `application/x-tar`. Both `--type original` and `--type oci` use numbered `.tar` filenames such as `my-app_ef1234567890(1).tar` when a name is already taken. Long design names may be shortened in the filename so you can reimport the archive directly.
+
+If an older Meshery Server reports the archive as YAML, `mesheryctl` saves the same bytes with a `.yaml` extension. Rename the file to a short `.tar` filename such as `source.tar` before reimporting it.
+
 Run the command for the format you need:
 
 ```bash
@@ -274,7 +278,13 @@ mesheryctl design export my-app --type oci
 mesheryctl design export my-helm-design --type original
 ```
 
-To generate a Helm chart or a Kubernetes manifest from your current design, use the Meshery UI.
+To reimport a numbered export, put single quotes around the path. Use the same quoting for numbered Helm (`.tar.gz`) and YAML (`.yaml`) exports.
+
+```bash
+mesheryctl design import -f './exports/my-app_ef1234567890(1).tar'
+```
+
+To export a design as a Helm chart or a Kubernetes manifest, use Meshery UI.
 {{< /tabs >}}
 
 ## See also
```

**File**: `mesheryctl/internal/cli/root/design/export.go` (modified, +63/-36)
```diff
@@ -16,20 +16,24 @@ package design
 
 import (
 	"bytes"
+	"errors"
 	"fmt"
 	"io"
+	"mime"
 	"net/http"
 	"net/url"
 	"os"
 	"path/filepath"
 	"strings"
+	"unicode/utf8"
 
 	"github.com/manifoldco/promptui"
 	"github.com/meshery/meshery/mesheryctl/internal/cli/root/config"
 	"github.com/meshery/meshery/mesheryctl/pkg/utils"
 	"github.com/meshery/meshery/server/models"
 	encoding "github.com/meshery/meshkit/encoding"
 	meshkitutils "github.com/meshery/meshkit/utils"
+	"github.com/meshery/schemas/models/core"
 	"github.com/spf13/cobra"
 	"github.com/spf13/pflag"
 	"github.com/spf13/viper"
@@ -182,15 +186,8 @@ func exportDesign(baseUrl, design, designType string) error {
 		return utils.ErrReadFromBody(err)
 	}
 
-	filename := generateFilename(pattern.Name, design, designType, pattern.Type.String)
-	outputFilePath := filepath.Join(outputDir, filename)
-	outputFilePath = getUniqueFilename(outputFilePath)
-
-	if err = os.MkdirAll(filepath.Dir(outputFilePath), 0o755); err != nil {
-		return models.ErrMakeDir(err, outputFilePath)
-	}
-
-	return writeToFile(outputFilePath, buf)
+	ext := exportFileExtension(designType, pattern.Type.String, resp.Header.Get("Content-Type"))
+	return writeExportFile(outputDir, pattern.Name, design, ext, buf.Bytes())
 }
 
 func fetchPatternData(dataURL string) (*models.MesheryPattern, error) {
@@ -225,37 +222,36 @@ func makeRequest(method, url string) (*http.Response, error) {
 	return utils.MakeRequest(req)
 }
 
-// generateFilename names the exported file after what the server sends back:
+// exportFileExtension matches the exported file to what the server sends back:
 // an OCI image tarball for "oci", the uploaded source for "original" (a
-// packaged chart for Helm, YAML for Kubernetes manifests and Docker Compose),
+// packaged chart for Helm, tar for OCI archives, or YAML for text designs),
 // and a Meshery design YAML for "current".
-func generateFilename(patternName, design, designType, sourceType string) string {
-	lastPartOfID := strings.Split(design, "-")[len(strings.Split(design, "-"))-1]
-	// The design name comes from the server and may contain path separators
-	// or "..", so sanitize it to keep the file inside the output directory.
-	filename := fmt.Sprintf("%s_%s", utils.SanitizeFileName(patternName), lastPartOfID)
+func exportFileExtension(designType, sourceType, contentType string) string {
 	switch designType {
 	case "oci":
-		filename += ".tar"
+		return ".tar"
 	case "original":
-		if models.DesignType(sourceType) == models.HelmChart {
-			filename += ".tar.gz"
-		} else {
-			filename += ".yaml"
+		switch models.DesignType(sourceType) {
+		case models.HelmChart, "helmchart", models.DesignType(core.HelmChart):
+			return ".tar.gz"
+		}
+		mediaType, _, _ := mime.ParseMediaType(contentType)
+		if (sourceType == string(core.MesheryDesign) || sourceType == string(models.Design)) &&
+			(mediaType == "application/tar" || mediaType == "application/x-tar") {
+			return ".tar"
 		}
-	default:
-		filename += ".yaml"
 	}
-	return filename
+	return ".yaml"
 }
 
-func writeToFile(outputFilePath string, buf *bytes.Buffer) error {
-	err := meshkitutils.WriteToFile(outputFilePath, buf.String())
-	if err != nil {
-		return err
+func truncateExportName(name string, limit int) string {
+	if len(name) <= limit {
+		return name
+	}
+	for !utf8.RuneStart(name[limit]) {
+		limit--
 	}
-	utils.Log.Info("Design exported to ", outputFilePath)
-	return nil
+	return name[:limit]
 }
 
 func centerAlign(text string, width int) string {
@@ -354,15 +350,46 @@ func selectPatternPrompt(patterns []models.MesheryPattern, baseURL string) (mode
 	}
 }
 
-func getUniqueFilename(filename string) string {
-	base, ext := filepath.Split(strings.TrimSuffix(filename, filepath.Ext(filename)))
+func writeExportFile(dir, patternName, design, ext string, content []byte) error {
+	const maxFilenameBytes = 255
+	const importTempSuffixBytes = 10
+
+	idSuffix := "_" + design[strings.LastIndexByte(design, '-')+1:]
+	nameLimit := maxFilenameBytes - len(idSuffix) - len(ext)
+	if ext == ".tar" || ext == ".tar.gz" {
+		nameLimit -= importTempSuffixBytes
+	}
+	// The design name comes from the server and may contain path separators
+	// or "..", so sanitize it to keep the file inside the output directory.
+	name := truncateExportName(utils.SanitizeFileName(patternName), nameLimit)
+	filename := filepath.Join(dir, name+idSuffix+ext)
+	if err := os.MkdirAll(filepath.Dir(filename), 0o755); err != nil {
+		return models.ErrMakeDir(err, filename)
+	}
+
 	for i := 1; ; i++ {
-		if _, err := os.Stat(filename); os.IsNotExist(err) {
-			break
+		file, err := os.OpenFile(filename, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0o666)
+		if errors.Is(err, os.ErrExist) {
+			number := fmt.Sprintf("(%d)", i)
+			stem := truncateExportName(name, nameLimit-len(number)) + idSuffix
+			if ext == ".tar" {
+				filename = filepath.Join(dir, stem+number+ext)
+			} else {
+				filename = filepath.Join(dir, number+stem+ext)
+			}
+			continue
 		}
-	
```

**File**: `mesheryctl/internal/cli/root/design/export_test.go` (modified, +268/-24)
```diff
@@ -1,19 +1,27 @@
 package design
 
 import (
+	"bytes"
 	"encoding/json"
 	"fmt"
 	"net/http"
 	"net/url"
 	"os"
 	"path/filepath"
+	"strings"
 	"testing"
 
 	"github.com/gofrs/uuid"
 	"github.com/jarcoal/httpmock"
 	"github.com/meshery/meshery/mesheryctl/pkg/utils"
 	"github.com/meshery/meshery/server/models"
 	meshkiterrors "github.com/meshery/meshkit/errors"
+	"github.com/meshery/meshkit/files"
+	"github.com/meshery/meshkit/models/oci"
+	"github.com/meshery/schemas/models/core"
+	"github.com/stretchr/testify/require"
+	"helm.sh/helm/v3/pkg/chart"
+	"helm.sh/helm/v3/pkg/chartutil"
 )
 
 // TestErrDoRequestNilError ensures ErrDoRequest does not panic when err is nil.
@@ -272,21 +280,20 @@ func TestFetchPatternIDByName(t *testing.T) {
 	}
 }
 
-func TestGenerateFilename(t *testing.T) {
-	const id = "a12b3c4d-5e6f-4890-abcd-ef1234567890"
+func TestExportFileExtension(t *testing.T) {
 	tests := []struct {
 		designType, sourceType, want string
 	}{
-		{"current", "", "my-design_ef1234567890.yaml"},
-		{"oci", "", "my-design_ef1234567890.tar"},
-		{"original", string(models.HelmChart), "my-design_ef1234567890.tar.gz"},
-		{"original", string(models.K8sManifest), "my-design_ef1234567890.yaml"},
-		{"original", string(models.DockerCompose), "my-design_ef1234567890.yaml"},
+		{"current", "", ".yaml"},
+		{"oci", "", ".tar"},
+		{"original", string(models.HelmChart), ".tar.gz"},
+		{"original", string(models.K8sManifest), ".yaml"},
+		{"original", string(models.DockerCompose), ".yaml"},
 	}
 	for _, tt := range tests {
 		t.Run(tt.designType+"/"+tt.sourceType, func(t *testing.T) {
-			if got := generateFilename("my-design", id, tt.designType, tt.sourceType); got != tt.want {
-				t.Fatalf("generateFilename(%q, %q) = %q, want %q", tt.designType, tt.sourceType, got, tt.want)
+			if got := exportFileExtension(tt.designType, tt.sourceType, ""); got != tt.want {
+				t.Fatalf("exportFileExtension(%q, %q) = %q, want %q", tt.designType, tt.sourceType, got, tt.want)
 			}
 		})
 	}
@@ -301,45 +308,282 @@ func TestExportDesignFileExtension(t *testing.T) {
 	utils.TokenFlag = utils.GetToken(t)
 
 	const design = "a12b3c4d-5e6f-4890-abcd-ef1234567890"
+
+	archive := exportOCIArchive(t, "0.0.1")
+	longName := strings.Repeat("é", 119)
+	longFirst := strings.Repeat("é", 114) + "_ef1234567890.tar"
+	longRepeated := strings.Repeat("é", 112) + "_ef1234567890(%d).tar"
 	tests := []struct {
-		name, designType, sourceType, downloadPath, wantFile string
+		name, designType, sourceType, downloadPath, wantFile, contentType, repeatFormat, displayName string
 	}{
-		{"oci image is a tar", "oci", string(models.Design), "?oci=true", "my-design_ef1234567890.tar"},
-		{"original kubernetes manifest is yaml", "original", string(models.K8sManifest), "/Kubernetes%20Manifest", "my-design_ef1234567890.yaml"},
-		{"original helm chart is a gzipped tar", "original", string(models.HelmChart), "/Helm%20Chart", "my-design_ef1234567890.tar.gz"},
+		{"current design is yaml", "current", "meshery-design", "", "my-design_ef1234567890.yaml", "", "(%d)my-design_ef1234567890.yaml", ""},
+		{"generated OCI archive is a tar", "oci", string(models.Design), "?oci=true", "my-design_ef1234567890.tar", "application/tar", "my-design_ef1234567890(%d).tar", ""},
+		{"original kubernetes manifest is yaml", "original", string(models.K8sManifest), "/Kubernetes%20Manifest", "my-design_ef1234567890.yaml", "", "(%d)my-design_ef1234567890.yaml", ""},
+		{"original kubernetes manifest with tar media type is yaml", "original", string(models.K8sManifest), "/Kubernetes%20Manifest", "my-design_ef1234567890.yaml", "application/x-tar", "(%d)my-design_ef1234567890.yaml", ""},
+		{"original docker compose with tar media type is yaml", "original", string(models.DockerCompose), "/Docker%20Compose", "my-design_ef1234567890.yaml", "application/x-tar", "(%d)my-design_ef1234567890.yaml", ""},
+		{"original helm chart is a gzipped tar", "original", string(models.HelmChart), "/Helm%20Chart", "my-design_ef1234567890.tar.gz", "application/x-tar", "(%d)my-design_ef1234567890.tar.gz", ""},
+		{"original OCI archive is a tar", "original", "meshery-design", "/meshery-design", "my-design_ef1234567890.tar", "application/tar", "my-design_ef1234567890(%d).tar", ""},
+		{"original Design archive is a tar", "original", string(models.Design), "/Design", "my-design_ef1234567890.tar", "application/x-tar", "my-design_ef1234567890(%d).tar", ""},
+		{"original text design is yaml", "original", "meshery-design", "/meshery-design", "my-design_ef1234567890.yaml", "application/x-yaml", "(%d)my-design_ef1234567890.yaml", ""},
+		{"original legacy text design is yaml", "original", string(models.Design), "/Design", "my-design_ef1234567890.yaml", "application/x-yaml", "(%d)my-design_ef1234567890.yaml", ""},
+		{"long original OCI archive can be reimported", "original", "meshery-design", "/meshery-design", longFirst, "application/tar", longRepeated, longName},
+		{"long generated OCI archive can be reimported", "oci"
```

**File**: `server/handlers/design_roundtrip_test.go` (modified, +147/-0)
```diff
@@ -8,9 +8,11 @@ import (
 	"encoding/json"
 	"fmt"
 	"io"
+	"mime"
 	"net/http"
 	"net/http/httptest"
 	"path/filepath"
+	"strings"
 	"testing"
 
 	"github.com/gofrs/uuid"
@@ -414,3 +416,148 @@ func TestPackagedDesignYAMLCollectionAliases(t *testing.T) {
 		})
 	}
 }
+
+// TestOriginalOCIExportImportRoundtrip covers importing an OCI image tarball,
+// downloading its original source, and reimporting the unchanged archive.
+// The CLI's file extension and byte preservation are tested separately in
+// TestExportDesignFileExtension.
+func TestOriginalOCIExportImportRoundtrip(t *testing.T) {
+	archive := legacyOCIExport(t)
+	t.Run("regular archive members", func(t *testing.T) {
+		checkOriginalOCIExportImportRoundtrip(t, archive)
+	})
+	t.Run("linked archive members", func(t *testing.T) {
+		checkOriginalOCIExportImportRoundtrip(t, linkedOCIArchive(t, archive))
+	})
+	t.Run("GNU sparse archive members", func(t *testing.T) {
+		checkOriginalOCIExportImportRoundtrip(t, sparseOCIArchive(t, archive))
+	})
+}
+
+func checkOriginalOCIExportImportRoundtrip(t *testing.T, archive []byte) {
+	t.Helper()
+	fixture := newPatternPOSTFixture(t)
+	user := &models.User{ID: uuid.Must(uuid.NewV4())}
+	provider := &identityImportProvider{fixture.provider}
+
+	importArchive := func(name, filename string, content []byte) uuid.UUID {
+		t.Helper()
+		var body pattern.MesheryPatternImportRequestBody
+		require.NoError(t, body.FromMesheryPatternImportFilePayload(pattern.MesheryPatternImportFilePayload{
+			Name: &name, FileName: filename, File: content,
+		}))
+		data, err := json.Marshal(body)
+		require.NoError(t, err)
+		req := httptest.NewRequest(http.MethodPost, "/api/pattern/import", bytes.NewReader(data))
+		rec := httptest.NewRecorder()
+		fixture.h.DesignFileImportHandler(rec, req, nil, user, provider)
+		require.Equal(t, http.StatusOK, rec.Code, rec.Body.String())
+		var imported []models.MesheryPattern
+		require.NoError(t, json.Unmarshal(rec.Body.Bytes(), &imported))
+		require.Len(t, imported, 1)
+		require.NotNil(t, imported[0].ID)
+		return *imported[0].ID
+	}
+
+	originalID := importArchive("original-oci", "source.tar", archive)
+	saved := fixture.load(t, originalID)
+	require.Equal(t, archive, saved.SourceContent)
+	require.True(t, saved.Type.Valid)
+	id := originalID.String()
+
+	req := httptest.NewRequest(http.MethodGet, "/api/pattern/download/"+id+"/"+saved.Type.String, nil)
+	req = mux.SetURLVars(req, map[string]string{"id": id, "sourcetype": saved.Type.String})
+	rec := httptest.NewRecorder()
+	fixture.h.GetMesheryPatternSourceHandler(rec, req, nil, user, provider)
+	require.Equal(t, http.StatusOK, rec.Code, rec.Body.String())
+	require.Equal(t, "application/tar", rec.Header().Get("Content-Type"))
+	require.Equal(t, archive, rec.Body.Bytes())
+
+	kind, params, err := mime.ParseMediaType(rec.Header().Get("Content-Disposition"))
+	require.NoError(t, err)
+	require.Equal(t, "attachment", kind)
+	require.Equal(t, id+".tar", params["filename"])
+
+	reimportedID := importArchive("reimported-oci", params["filename"], rec.Body.Bytes())
+	require.NotEqual(t, originalID, reimportedID)
+	original := fixture.load(t, originalID)
+	reimported := fixture.load(t, reimportedID)
+	require.Equal(t, "original-oci", original.Name)
+	require.Equal(t, "reimported-oci", reimported.Name)
+	require.Equal(t, archive, original.SourceContent)
+	require.Equal(t, archive, reimported.SourceContent)
+}
+
+func linkedOCIArchive(t *testing.T, archive []byte) []byte {
+	t.Helper()
+	reader := tar.NewReader(bytes.NewReader(archive))
+	var linked bytes.Buffer
+	writer := tar.NewWriter(&linked)
+	for {
+		header, err := reader.Next()
+		if err == io.EOF {
+			break
+		}
+		require.NoError(t, err)
+		require.Equal(t, byte(tar.TypeReg), header.Typeflag)
+		require.Equal(t, filepath.Base(header.Name), header.Name)
+		name := header.Name
+		require.NoError(t, writer.WriteHeader(&tar.Header{
+			Name: name, Typeflag: tar.TypeLink, Linkname: "links/" + name, Mode: 0o644,
+		}))
+		require.NoError(t, writer.WriteHeader(&tar.Header{
+			Name: "links/" + name, Typeflag: tar.TypeSymlink, Linkname: "../members/" + name, Mode: 0o644,
+		}))
+		header.Name = "members/" + name
+		require.NoError(t, writer.WriteHeader(header))
+		_, err = io.Copy(writer, reader)
+		require.NoError(t, err)
+	}
+	require.NoError(t, writer.Close())
+	return linked.Bytes()
+}
+
+func sparseOCIArchive(t *testing.T, archive []byte) []byte {
+	t.Helper()
+	reader := tar.NewReader(bytes.NewReader(archive))
+	var sparse bytes.Buffer
+	writer := tar.NewWriter(&sparse)
+	for {
+		header, err := reader.Next()
+		if err == io.EOF {
+			break
+		}
+		require.NoError(t, err)
+		payload, err := io.ReadAll(reader)
+		require.NoError(t, err)
+		require.NotEmpty(t, payload)
+		logicalSize := len(payload)
+		if strings.HasSuffix(header.Name, ".tar.gz") {
+			require.Zero(t, payload[logicalSize-1])
+			payload = payload[:logicalSize-1]
+		}
+		header.Format = tar.FormatGNU
+		header.Size = int64(len(p
```

**File**: `server/handlers/meshery_pattern_handler.go` (modified, +92/-6)
```diff
@@ -1,6 +1,7 @@
 package handlers
 
 import (
+	"archive/tar"
 	"bytes"
 	"context"
 	"database/sql"
@@ -11,12 +12,14 @@ import (
 	"mime"
 	"net/http"
 	"os"
+	"path"
 	"path/filepath"
 	"slices"
 	"strconv"
 	"strings"
 
 	"github.com/gofrs/uuid"
+	"github.com/google/go-containerregistry/pkg/v1/tarball"
 	"github.com/gorilla/mux"
 	helpers "github.com/meshery/meshery/server/helpers/utils"
 	"github.com/meshery/meshery/server/meshes"
@@ -2383,6 +2386,88 @@ func (h *Handler) GetMesheryDesignTypesHandler(
 	}
 }
 
+func isDesignImageArchive(data []byte) bool {
+	reader := tar.NewReader(bytes.NewReader(data))
+	members := make(map[string]*tar.Header)
+	for {
+		header, err := reader.Next()
+		if err == io.EOF {
+			break
+		}
+		if err != nil {
+			return false
+		}
+		if _, ok := members[header.Name]; !ok {
+			var firstByte [1]byte
+			n, err := reader.Read(firstByte[:])
+			if err != nil && err != io.EOF {
+				return false
+			}
+			members[header.Name] = nil
+			if n > 0 || header.Typeflag == tar.TypeLink || header.Typeflag == tar.TypeSymlink {
+				members[header.Name] = header
+			}
+		}
+	}
+
+	manifestName := resolveImageArchiveMember(members, "manifest.json")
+	if manifestName == "" {
+		return false
+	}
+	reader = tar.NewReader(bytes.NewReader(data))
+	var manifest tarball.Manifest
+	for {
+		header, err := reader.Next()
+		if err != nil {
+			return false
+		}
+		if header.Name == manifestName {
+			if json.NewDecoder(reader).Decode(&manifest) != nil {
+				return false
+			}
+			break
+		}
+	}
+	if len(manifest) != 1 || len(manifest[0].Layers) == 0 || resolveImageArchiveMember(members, manifest[0].Config) == "" {
+		return false
+	}
+	for _, layer := range manifest[0].Layers {
+		if resolveImageArchiveMember(members, layer) == "" {
+			return false
+		}
+	}
+	return true
+}
+
+func resolveImageArchiveMember(members map[string]*tar.Header, name string) string {
+	seen := make(map[string]struct{})
+	for {
+		header := members[name]
+		if _, repeated := seen[name]; header == nil || repeated {
+			return ""
+		}
+		switch header.Typeflag {
+		case tar.TypeLink, tar.TypeSymlink:
+			seen[name] = struct{}{}
+			if header.Typeflag == tar.TypeLink {
+				// A tar hard link stores its target as an archive-root-relative
+				// path, so resolve it from the root. Joining it with the link's
+				// own directory would double the prefix for a link nested in a
+				// subdirectory (e.g. the OCI blobs/sha256/ layout) and lose it.
+				name = path.Clean(header.Linkname)
+			} else {
+				// A symlink's target is relative to the link's own directory.
+				name = path.Join(filepath.Dir(name), path.Clean(header.Linkname))
+			}
+		default:
+			for link := range seen {
+				members[link] = header
+			}
+			return header.Name
+		}
+	}
+}
+
 // GetMesheryPatternSourceHandler fetches the design using the given id and sourcetype
 func (h *Handler) GetMesheryPatternSourceHandler(
 	rw http.ResponseWriter,
@@ -2430,23 +2515,24 @@ func (h *Handler) GetMesheryPatternSourceHandler(
 		return
 	}
 
-	var mimeType string
+	mimeType := "application/x-yaml"
 	sourcetype := mux.Vars(r)["sourcetype"]
 
 	switch models.DesignType(sourcetype) {
 	case models.HelmChart, "helmchart", "helm-chart":
 		mimeType = "application/x-tar"
-	default: // docker-compose, k8smanifest
-		mimeType = "application/x-yaml"
+	case models.Design, models.DesignType(core.MesheryDesign):
+		if isDesignImageArchive(resp) {
+			mimeType = "application/tar"
+			rw.Header().Set("Content-Disposition", attachmentDisposition(designID+".tar"))
+		}
 	}
 
 	reader := bytes.NewReader(resp)
 	rw.Header().Set("Content-Type", mimeType)
 	_, err = io.Copy(rw, reader)
 	if err != nil {
-		// Headers were committed above (Content-Type: application/x-tar or
-		// application/x-yaml), so a fresh JSON error response cannot be
-		// sent. Log only.
+		// The download may have already committed the response headers.
 		if h.log != nil {
 			h.log.Error(ErrApplicationSourceContent(err, "download"))
 		}
```

**File**: `server/handlers/meshery_pattern_source_test.go` (modified, +109/-0)
```diff
@@ -1,8 +1,10 @@
 package handlers
 
 import (
+	"archive/tar"
 	"bytes"
 	"fmt"
+	"mime"
 	"net/http"
 	"net/http/httptest"
 	"strings"
@@ -11,6 +13,7 @@ import (
 	"github.com/gofrs/uuid"
 	"github.com/gorilla/mux"
 	"github.com/meshery/meshery/server/models"
+	"github.com/stretchr/testify/require"
 )
 
 type mockPatternSourceProvider struct {
@@ -189,3 +192,109 @@ func TestGetMesheryPatternSourceHandler_InternalServerError_Returns500(t *testin
 		t.Fatalf("expected status 500 Internal Server Error, got %d (body: %s)", rec.Code, rec.Body.String())
 	}
 }
+
+// Original Meshery designs can contain either a text document or an OCI archive.
+// The source type alone is not sufficient to determine the response media type.
+func TestGetMesheryPatternSourceHandler_Success_OriginalDesign(t *testing.T) {
+	archive := legacyOCIExport(t)
+	linkedArchive := linkedOCIArchive(t, archive)
+	sparseArchive := sparseOCIArchive(t, archive)
+	var plainArchive bytes.Buffer
+	tw := tar.NewWriter(&plainArchive)
+	for _, file := range []struct{ name, content string }{
+		{"kustomization.yaml", "apiVersion: kustomize.config.k8s.io/v1beta1\nkind: Kustomization\nresources: [manifest.json]\n"},
+		{"manifest.json", `{"apiVersion":"v1","kind":"ConfigMap","metadata":{"name":"example"}}`},
+	} {
+		require.NoError(t, tw.WriteHeader(&tar.Header{Name: file.name, Size: int64(len(file.content)), Mode: 0o644}))
+		_, err := tw.Write([]byte(file.content))
+		require.NoError(t, err)
+	}
+	require.NoError(t, tw.Close())
+
+	tests := []struct {
+		name        string
+		sourceType  string
+		content     []byte
+		contentType string
+		attachment  bool
+	}{
+		{"OCI archive", "meshery-design", archive, "application/tar", true},
+		{"Design archive", string(models.Design), archive, "application/tar", true},
+		{"OCI archive with links", "meshery-design", linkedArchive, "application/tar", true},
+		{"Design archive with links", string(models.Design), linkedArchive, "application/tar", true},
+		{"OCI archive with sparse members", "meshery-design", sparseArchive, "application/tar", true},
+		{"Design archive with sparse members", string(models.Design), sparseArchive, "application/tar", true},
+		{"non-image tar", "meshery-design", plainArchive.Bytes(), "application/x-yaml", false},
+		{"legacy non-image tar", string(models.Design), plainArchive.Bytes(), "application/x-yaml", false},
+		{"text design", "meshery-design", []byte(legacyDesignJSON), "application/x-yaml", false},
+		{"legacy text design", string(models.Design), []byte(legacyDesignJSON), "application/x-yaml", false},
+		{"Kubernetes Manifest archive", string(models.K8sManifest), archive, "application/x-yaml", false},
+		{"Docker Compose archive", string(models.DockerCompose), archive, "application/x-yaml", false},
+		{"other source archive", "other", archive, "application/x-yaml", false},
+		{"Helm Chart text", string(models.HelmChart), []byte(legacyDesignJSON), "application/x-tar", false},
+	}
+
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			h := newTestHandler(t, map[string]models.Provider{}, "")
+			patID := uuid.Must(uuid.NewV4())
+			authUser := &models.User{ID: uuid.Must(uuid.NewV4())}
+			provider := newMockPatternSourceProvider("test-token", tc.content, nil)
+
+			req := httptest.NewRequest(http.MethodGet, fmt.Sprintf("/api/pattern/download/%s/source", patID.String()), nil)
+			req = mux.SetURLVars(req, map[string]string{"id": patID.String(), "sourcetype": tc.sourceType})
+			rec := httptest.NewRecorder()
+
+			h.GetMesheryPatternSourceHandler(rec, req, nil, authUser, provider)
+
+			if rec.Code != http.StatusOK {
+				t.Fatalf("expected status 200 OK, got %d (body: %s)", rec.Code, rec.Body.String())
+			}
+			if got := rec.Header().Get("Content-Type"); got != tc.contentType {
+				t.Errorf("expected Content-Type %q, got %q", tc.contentType, got)
+			}
+			disposition := rec.Header().Get("Content-Disposition")
+			if tc.attachment {
+				kind, params, err := mime.ParseMediaType(disposition)
+				if err != nil || kind != "attachment" || params["filename"] != patID.String()+".tar" {
+					t.Errorf("expected a .tar attachment for %s, got %q", patID, disposition)
+				}
+			} else if disposition != "" {
+				t.Errorf("unexpected Content-Disposition %q", disposition)
+			}
+			if !bytes.Equal(rec.Body.Bytes(), tc.content) {
+				t.Errorf("downloaded bytes differ from the original source")
+			}
+		})
+	}
+}
+
+// TestResolveImageArchiveMember_HardLinkResolvesFromArchiveRoot pins the tar
+// link-resolution contract: a hard link (tar.TypeLink) stores its target as an
+// archive-root-relative path, whereas a symlink (tar.TypeSymlink) stores it
+// relative to the link's own directory (POSIX tar / OCI image-layout). The
+// resolver previously joined every link target with the link's directory, so a
+// hard link nested in a subdirectory (the real OCI blobs/sha256/ layout)
+// resolved to a doubled prefix and was lost. Oracle: the tar format spec, not
+// the code
```

---

### Incident Patch 2: `cc8e44bb` (2026-12-27)
**Commit Message**: Merge pull request #27068 from noxlys/fix/27060-workspace-environment-test

test(mesheryctl): update workspace environment error expectations

**File**: `mesheryctl/internal/cli/root/workspaces/environment_test.go` (modified, +1/-3)
```diff
@@ -46,8 +46,6 @@ func TestWorkspaceEnvironment(t *testing.T) {
 	removeUsage := "Usage: mesheryctl workspace environment remove [workspaceId] [environmentId]\nRun 'mesheryctl workspace environment remove --help' to see detailed help message"
 	pairPath := fmt.Sprintf("/api/workspaces/%s/environments/%s", workspaceTestID, workspaceTestEnvID)
 
-	errorBody := utils.NewGoldenFile(t, "workspace.environment.error.response.golden", filepath.Join(currDir, "fixtures")).Load()
-
 	tests := []utils.MesheryCommandTest{
 		{
 			Name:          "no subcommand is an error",
@@ -140,7 +138,7 @@ func TestWorkspaceEnvironment(t *testing.T) {
 			URL:            pairPath,
 			Fixture:        "workspace.environment.error.response.golden",
 			ExpectError:    true,
-			ExpectedError:  utils.ErrMesheryServerInternalError(errors.New(errorBody)),
+			ExpectedError:  utils.ErrMesheryServerInternalError(errors.New("Unable to remove an environment from workspace: environment not found (meshery-server-1457)")),
 		},
 		{
 			Name:          "remove without IDs",
```

**File**: `mesheryctl/internal/cli/root/workspaces/testdata/workspace.environment.remove.error.golden` (modified, +1/-1)
```diff
@@ -1 +1 @@
-Meshery Server could not remove environment from workspace 3f6b1c2d-8e4a-4b5c-9d7e-1a2b3c4d5e6f (environment d56fb25b-f92c-4cd6-821b-2cfd6bb87259): environment not found | Short Description: Failed to remove environment from workspace | Probable Cause: The workspace or environment does not exist or is not visible to you. Meshery Server refused the request; its message is shown above | Suggested Remediation: Check the IDs with `mesheryctl workspace list --orgId [orgId]` and `mesheryctl environment list --orgId [orgId]`. Act on the server's message and try again
\ No newline at end of file
+Meshery Server could not remove environment from workspace 3f6b1c2d-8e4a-4b5c-9d7e-1a2b3c4d5e6f (environment d56fb25b-f92c-4cd6-821b-2cfd6bb87259): Unable to remove an environment from workspace: environment not found (meshery-server-1457) | Short Description: Failed to remove environment from workspace | Probable Cause: The workspace or environment does not exist or is not visible to you. Meshery Server refused the request; its message is shown above | Suggested Remediation: Check the IDs with `mesheryctl workspace list --orgId [orgId]` and `mesheryctl environment list --orgId [orgId]`. Act on the server's message and try again
\ No newline at end of file
```

**File**: `mesheryctl/pkg/utils/testing.go` (modified, +19/-2)
```diff
@@ -2,6 +2,7 @@ package utils
 
 import (
 	"bytes"
+	stderrors "errors"
 	"fmt"
 	"io"
 	"net"
@@ -502,14 +503,30 @@ func formatToTabs(data string) string {
 	return s
 }
 
-// AssertMeshkitErrorsEqual compares relevant fields of two meshkit errors
+// AssertMeshkitErrorsEqual compares relevant fields of two meshkit errors.
+// An error that carries the server's advice wraps a MeshKit error, so both
+// sides are compared by the MeshKit error they contain.
 func AssertMeshkitErrorsEqual(t *testing.T, got, expected error) {
 	t.Helper()
-	assert.Equal(t, reflect.TypeOf(got), reflect.TypeOf(expected), "error type mismatch")
+	assert.Equal(t, meshkitErrorType(got), meshkitErrorType(expected), "error type mismatch")
 	assert.Equal(t, errors.GetCode(got), errors.GetCode(expected), "error code mismatch")
 	assert.Equal(t, errors.GetLDescription(got), errors.GetLDescription(expected), "long description mismatch")
 }
 
+// meshkitErrorType returns the type of the MeshKit error err contains, or the
+// type of err itself when it carries none.
+func meshkitErrorType(err error) reflect.Type {
+	var errV2 *errors.ErrorV2
+	if stderrors.As(err, &errV2) {
+		return reflect.TypeOf(errV2)
+	}
+	var errV1 *errors.Error
+	if stderrors.As(err, &errV1) {
+		return reflect.TypeOf(errV1)
+	}
+	return reflect.TypeOf(err)
+}
+
 type MesheryListCommandTest struct {
 	Name             string
 	Args             []string
```

---

### Incident Patch 3: `f5778c5f` (2026-12-27)
**Commit Message**: Merge pull request #27059 from noxlys/fix/rename-duplicate-event-descriptions

test(server): rename duplicate eventDescriptions helper in models tests

**File**: `server/models/broker_supervisor_test.go` (modified, +4/-4)
```diff
@@ -480,7 +480,7 @@ func TestBrokerStartupRetryStartsWithoutAnEndpoint(t *testing.T) {
 			t.Fatal("startup retry should keep waiting for an endpoint")
 		}
 	}
-	if got := eventDescriptions(t, published); !slices.Equal(got, []string{"Meshery Broker unreachable"}) {
+	if got := drainEventDescriptions(t, published); !slices.Equal(got, []string{"Meshery Broker unreachable"}) {
 		t.Fatalf("events = %q, want one warning", got)
 	}
 
@@ -515,7 +515,7 @@ func testBrokerStartupRetryAfterFailedStart(t *testing.T, failStartsWith func(*b
 			t.Fatal("startup retry should continue after a failed start")
 		}
 	}
-	if got := eventDescriptions(t, published); !slices.Equal(got, []string{"Unable to connect MeshSync"}) {
+	if got := drainEventDescriptions(t, published); !slices.Equal(got, []string{"Unable to connect MeshSync"}) {
 		t.Fatalf("events = %q, want the failure once", got)
 	}
 	for _, conn := range dialer.opened() {
@@ -536,8 +536,8 @@ func testBrokerStartupRetryAfterFailedStart(t *testing.T, failStartsWith func(*b
 	}
 }
 
-// eventDescriptions drains the events published so far.
-func eventDescriptions(t *testing.T, published <-chan any) []string {
+// drainEventDescriptions drains the events published so far.
+func drainEventDescriptions(t *testing.T, published <-chan any) []string {
 	t.Helper()
 	var got []string
 	for {
```

#### Recent Merged Pull Requests:
- **PR #27074** (closed): [mesheryctl] Reject whitespace-only component search queries (@Subham-531)
- **PR #27068** (2026-12-27): test(mesheryctl): update workspace environment error expectations (@noxlys)
- **PR #27059** (2026-12-27): test(server): rename duplicate eventDescriptions helper in models tests (@noxlys)
- **PR #27056** (closed): fix(server): surface k8s context persistence failures from SaveK8sContext (@noxlys)
- **PR #27055** (2026-12-27): fix(ui): handle unsupported filter file operation types (@the-prince-oss)
- **PR #27046** (2026-12-26): [Docs] Keep compatibility matrix rows in sync with Edge and Stable filters (@syedryaaan)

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

## X. Empirical Invariant Guard in import-export-designs.md

**RULE**:
When implementing operations in `docs/content/en/guides/configuration-management/import-export-designs.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `343efd96`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/content/en/guides/configuration-management/import-export-designs.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
    - `original`: the file you originally imported, such as a Helm chart, a manifest, or an OCI image archive.
For `--type original`, `mesheryctl` saves the original OCI archive bytes as a `.tar` file when Meshery Server responds with `application/tar` or `application/x-tar`. Both `--type original` and `--type oci` use numbered `.tar` filenames such as `my-app_ef1234567890(1).tar` when a name is already taken. Long design names may be shortened in the filename so you can reimport the archive directly.

If an older Meshery Server reports the archive as YAML, `mesheryctl` saves the same bytes with a `.yaml` extension. Rename the file to a short `.tar` filename such as `source.tar` before reimporting it.

To reimport a numbered export, put single quotes around the path. Use the same quoting for numbered Helm (`.tar.gz`) and YAML (`.yaml`) exports.

```bash
mesheryctl design import -f './exports/my-app_ef1234567890(1).tar'
```

To export a design as a Helm chart or a Kubernetes manifest, use Meshery UI.
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    - `original`: the file you originally imported, such as the Helm chart or manifest.
To generate a Helm chart or a Kubernetes manifest from your current design, use the Meshery UI.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `343efd96` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
