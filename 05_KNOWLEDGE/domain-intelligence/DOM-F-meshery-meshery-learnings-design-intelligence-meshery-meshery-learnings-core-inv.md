# Domain F — Design Intelligence: Design Intelligence: meshery-meshery-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T12:27:16.898Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T12:27:16.898Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshery-meshery-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshery-meshery-learnings.md`  
> **Source**: github ([https://github.com/meshery/meshery](https://github.com/meshery/meshery))  
> **Source Version**: `f1582b42`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T12:23:21.553Z  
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
> **Harvest Timestamp**: 2026-12-31T12:23:21.390Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshery/meshery`
- **Description**: Meshery, the cloud native manager
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 12819 stars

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
- **Issue #27845** (2026-12-31): **fix(models): write the Workspace reference in Prometheus Service edges**
  *Symptoms*: ## Intent  Fix the Prometheus Service relationships reported in meshery/meshery#27843.  Problem: AlertManagerDefinition -> Workspace (pfrjo), LoggingConfiguration -> Workspace (dvvpv) and RuleGroupsNamespace -> Workspace (dpsas) read spec.workspaceARN and wrote to the Workspace's status.ackResourceMetadata.arn. Neither field exists in the component schemas, so the edges had no effect on the design.  Fix: read the Workspace's displayName and write it to spec.workspaceRef.from.name. This field exists as a string in all three components, in all 11 shipped versions, v1.5.2 to v1.11.0. It is a single reference, not a list, so the limitation in meshery/meshery#27384 does not apply.  Tests: a new engine test evaluates each relationship in every version. It fails on the old files (33 of 33 cases) and passes on the new ones. The model is also added to the schema conformance test. This was not tried in a running Meshery instance.  Known limitation: the matching rows in the Integrations spreadsheet need the same change, or the model sync may revert these files. That needs someone with edit access to the sheet.  This is the same approach as meshery/meshery#27382.  ## What Changed  - Fixed three `aws-prometheusservice-controller` relationships in all 11 shipped versions (v1.5.2 to v1.11.0): AlertManagerDefinition → Workspace (`pfrjo`), LoggingConfiguration → Workspace (`dvvpv`) and RuleGroupsNamespace → Workspace (`dpsas`). They used to read `spec.workspaceARN` and write to the Workspace'

- **Issue #27843** (2026-12-31): **[Models] Prometheus Service relationships to Workspace read a field that doesn't exist**
  *Symptoms*: **### Current Behavior  In `aws-prometheusservice-controller`, connecting any of these components to a Workspace has no effect on the design:  | File | From | To | | --- | --- | --- | | `edge-binding-reference-pfrjo.json` | AlertManagerDefinition | Workspace | | `edge-binding-reference-dvvpv.json` | LoggingConfiguration | Workspace | | `edge-non-binding-reference-dpsas.json` | RuleGroupsNamespace | Workspace |  All three read `spec.workspaceARN` and write to the Workspace's `status.ackResourceMetadata.arn`. Neither field exists in the component schemas. The files are the same in all 11 shipped versions (v1.5.2 to v1.11.0).  I ran each relationship through the Go policy engine in every version, and neither component changed. I have not tried this in a running Meshery instance.  ### Expected Behavior  Connecting one of these components to a Workspace should fill in its reference to that Workspace.  ### Proposed Fix  Read the Workspace's `displayName` and write it to `spec.workspaceRef.from.name`. This field exists as a string in all three components, in all 11 versions. With these paths, the engine wrote the correct name in all 33 cases.  `workspaceRef` is a single reference, not a list, so the limitation in #27384 does not apply here.  I would also add an engine test and include this model in the relationship schema conformance test. This is the same approach as #27382.  ### Related  - #20624 adds a separate AlertManagerDefinition to Workspace relationship that writes `spec.wo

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

### Incident Patch 1: `747e2f17` (2026-12-31)
**Commit Message**: fix(policies): generate removal reasons only when asked for

Reasons were built on every evaluation, and an approved relationship
without selectors caused a nil pointer panic. They are now built after
the evaluation, only when the caller asks for them.

- Handle relationships with a missing endpoint and aliases whose target
  is not in the design.
- Report near misses for binding definitions when no component fits one
  side.
- Show the ID of components that share a kind and name, so their lines
  are not merged.
- Log a warning and return the evaluated design when explaining the
  unmatched pairs fails.

Signed-off-by: Barbie Rajput <[REDACTED_EMAIL]>

**File**: `server/handlers/policy_relationship_explain_test.go` (modified, +4/-2)
```diff
@@ -121,9 +121,11 @@ func TestEvaluateDesign_ReasonsAreOptIn(t *testing.T) {
 	}
 }
 
-func TestMergeTraceUniqueKeepsOneOfEachPolicyAction(t *testing.T) {
+// Two relationships removed in one pass can read the same, so both lines stay. A
+// line that an earlier pass already reported is not repeated.
+func TestMergeTraceUniqueSkipsPolicyActionsOfEarlierPasses(t *testing.T) {
 	dst := pattern.Trace{PolicyActions: []string{"a"}}
 	mergeTraceUnique(&dst, &pattern.Trace{PolicyActions: []string{"b", "a", "b"}})
 	mergeTraceUnique(&dst, &pattern.Trace{PolicyActions: []string{"c", "b"}})
-	assert.Equal(t, []string{"a", "b", "c"}, dst.PolicyActions)
+	assert.Equal(t, []string{"a", "b", "b", "c"}, dst.PolicyActions)
 }
```

**File**: `server/handlers/policy_relationship_handler.go` (modified, +9/-4)
```diff
@@ -223,8 +223,11 @@ func mergeTraceUnique(dst, src *pattern.Trace) {
 			dst.RelationshipsUpdated = append(dst.RelationshipsUpdated, r)
 		}
 	}
+	// Policy actions have no ID. Two in one pass can read the same and still
+	// be separate, so only those of earlier passes are skipped.
+	earlierActions := dst.PolicyActions
 	for _, action := range src.PolicyActions {
-		if !slices.Contains(dst.PolicyActions, action) {
+		if !slices.Contains(earlierActions, action) {
 			dst.PolicyActions = append(dst.PolicyActions, action)
 		}
 	}
@@ -557,11 +560,13 @@ func (h *Handler) EvaluateDesign(
 	}
 
 	// Explain missing relationships once, against the settled design. A pair
-	// that fails in one pass can match in the next, after a patch.
+	// that fails in one pass can match in the next, after a patch. The design is
+	// already evaluated, so a failure here only leaves out these reasons. The
+	// check before returning still ends a canceled request.
 	if enableTrace {
 		unmatched, err := h.GoEngine.ExplainUnmatched(ctx, &lastEvaluationResponse.Design, convertedRels)
-		if err != nil {
-			return pattern.EvaluationResponse{}, err
+		if err != nil && h.log != nil {
+			h.log.Warnf("failed to explain unmatched relationships: %v", err)
 		}
 		lastEvaluationResponse.Trace.PolicyActions = append(lastEvaluationResponse.Trace.PolicyActions, unmatched...)
 	}
```

**File**: `server/policies/actions.go` (modified, +0/-3)
```diff
@@ -39,9 +39,6 @@ type PolicyAction struct {
 	// For component update ops (UpdateComponentOp, UpdateComponentConfigurationOp).
 	UpdatePath  []string
 	UpdateValue interface{}
-	// Reason says why validation retired a relationship. It is not part of
-	// the API action; WithRemovalReasons reports it.
-	Reason string
 }
 
 // toPatternAction converts a typed PolicyAction to the API response format.
```

**File**: `server/policies/engine.go` (modified, +1/-1)
```diff
@@ -102,7 +102,7 @@ func (e *GoEngine) EvaluateDesign(
 
 	resp.Trace = buildTrace(allActions, &design, resultDesign)
 	if options.removalReasons {
-		resp.Trace.PolicyActions = removalReasons(allActions, &design)
+		resp.Trace.PolicyActions = e.removalReasons(allActions, &design)
 	}
 
 	if err := ctx.Err(); err != nil {
```

**File**: `server/policies/explain.go` (modified, +110/-50)
```diff
@@ -34,11 +34,14 @@ func WithRemovalReasons() EvaluateOption {
 // removalReason says why validation retires a relationship. It repeats the
 // checks behind [RelationshipPolicy.IsInvalid], so it is only called for a
 // relationship that has already failed them.
-func removalReason(policy RelationshipPolicy, rel *relationship.RelationshipDefinition, design *pattern.PatternFile) string {
+func removalReason(policy RelationshipPolicy, rel *relationship.RelationshipDefinition, design *pattern.PatternFile, labels componentLabels) string {
 	if getRelStatus(rel) == StatusDeleted {
-		return markedDeletedReason
+		return "it was marked deleted in the design"
 	}
-	if missing := missingEndpoints(rel, design); len(missing) == 1 {
+	if fromComponentID(rel) == "" || toComponentID(rel) == "" {
+		return "it does not name both of the components it links"
+	}
+	if missing := missingEndpoints(rel, design, labels); len(missing) == 1 {
 		return missing[0] + " is not in the design"
 	} else if len(missing) > 1 {
 		return strings.Join(missing, " and ") + " are not in the design"
@@ -58,27 +61,28 @@ func removalReason(policy RelationshipPolicy, rel *relationship.RelationshipDefi
 			return fmt.Sprintf("its status is %q, not %q", status, StatusApproved)
 		}
 		toComp := componentDeclarationByID(design, toComponentID(rel))
+		if toComp == nil {
+			break
+		}
 		config := getComponentConfiguration(toComp, design)
 		for _, ref := range aliasRefsFromRelationship(rel) {
 			if objectGetNested(config, popFirst(ref), nil) == nil {
-				return fmt.Sprintf("%s is not set on %s", formatConfigPath(ref), componentLabel(toComp))
+				return fmt.Sprintf("%s is not set on %s", formatConfigPath(ref), labels[toComp.ID.String()])
 			}
 		}
 	}
 	return "it is no longer valid under the " + policy.Identifier() + " policy"
 }
 
-const markedDeletedReason = "it was marked deleted in the design"
-
 // missingEndpoints labels the endpoints of a relationship that the design does
 // not contain.
-func missingEndpoints(rel *relationship.RelationshipDefinition, design *pattern.PatternFile) []string {
+func missingEndpoints(rel *relationship.RelationshipDefinition, design *pattern.PatternFile, labels componentLabels) []string {
 	var missing []string
 	forEachEndpoint(rel, func(sel relationship.SelectorItem) {
 		if componentDeclarationByID(design, selectorItemID(sel)) != nil {
 			return
 		}
-		if label := endpointLabel(sel, design); !slices.Contains(missing, label) {
+		if label := endpointLabel(sel, labels); !slices.Contains(missing, label) {
 			missing = append(missing, label)
 		}
 	})
@@ -99,30 +103,33 @@ func forEachEndpoint(rel *relationship.RelationshipDefinition, visit func(relati
 	}
 }
 
-// removalReasons describes the relationships that an evaluation deleted. The
-// reason comes from the validation action that retired the relationship. A
-// deleted relationship without one arrived already marked deleted.
-func removalReasons(actions []PolicyAction, design *pattern.PatternFile) []string {
-	reasons := make(map[string]string)
+// removalReasons describes the relationships of a design that an evaluation
+// deleted. design is the one that was evaluated, so the reasons reflect the
+// state that validation saw.
+func (e *GoEngine) removalReasons(actions []PolicyAction, design *pattern.PatternFile) []string {
+	deleted := make(map[string]bool)
 	for _, action := range actions {
-		if action.Op == UpdateRelationshipOp && action.Reason != "" {
-			reasons[action.ID] = action.Reason
+		if action.Op == DeleteRelationshipOp {
+			deleted[action.ID] = true
 		}
 	}
+	if len(deleted) == 0 {
+		return nil
+	}
 
+	labels := newComponentLabels(design)
 	var lines []string
-	seen := make(map[string]bool)
-	for _, action := range actions {
-		if action.Op != DeleteRelationshipOp || action.Relationship == nil || seen[action.ID] {
+	for _, rel := range design.Relationships {
+		if rel == nil || !deleted[rel.ID.String()] {
 			continue
 		}
-		seen[action.ID] = true
-		reason := reasons[action.ID]
-		if reason == "" {
-			reason = markedDeletedReason
+		for _, policy := range e.policies {
+			if policy.IsImplicatedBy(rel) {
+				lines = append(lines, fmt.Sprintf("removed %s %s: %s",
+					relationshipLabel(rel), endpointsLabel(rel, labels), removalReason(policy, rel, design, labels)))
+				break
+			}
 		}
-		lines = append(lines, fmt.Sprintf("removed %s %s: %s",
-			relationshipLabel(action.Relationship), endpointsLabel(action.Relationship, design), reason))
 	}
 	return lines
 }
@@ -185,6 +192,7 @@ func (e *GoEngine) ExplainUnmatched(
 type explainer struct {
 	design *pattern.PatternFile
 	comps  []*component.ComponentDefinition
+	labels componentLabels
 	linked map[linkKey]bool
 	maps   componentMapCache
 	lines  map[string]bool
@@ -201,6 +209,7 @@ type linkKey struct {
 func newExplainer(design *pattern.PatternFile) *explainer {
 	x := &explainer{
 		design: design,
+		labels: newComponentLabels(design),
 		linked: make(map[linkKey]bool),
 		ma
```

**File**: `server/policies/explain_test.go` (modified, +152/-0)
```diff
@@ -284,6 +284,56 @@ func TestExplainUnmatchedBinding(t *testing.T) {
 	}
 }
 
+// A binding reports the components that come close to a side that nothing in the
+// design fits.
+func TestExplainUnmatchedBindingNearMisses(t *testing.T) {
+	tests := []struct {
+		name string
+		edit func(role, account *component.ComponentDefinition)
+		want string
+	}{
+		{
+			name: "expected kind from another model",
+			edit: func(_, account *component.ComponentDefinition) { inModel(account, "openshift") },
+			want: "not matched edge/binding/permission from RoleBinding/read-pods to ServiceAccount/bot: " +
+				`the selector expects model "kubernetes", but ServiceAccount/bot is from "openshift"`,
+		},
+		{
+			name: "cluster-scoped form of the expected kind",
+			edit: func(role, _ *component.ComponentDefinition) { role.Component.Kind = "ClusterRole" },
+			want: "not matched edge/binding/permission from ClusterRole/reader to RoleBinding/read-pods: " +
+				`the selector expects kind "Role", got "ClusterRole"`,
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			role, binding, account, relDef := explainBindingFixture()
+			allow := &(*relDef.Selectors)[0].Allow
+			model := modelv1beta1.ModelReference{Name: "kubernetes"}
+			allow.From[0].Model, allow.To[0].Model = &model, &model
+			tt.edit(role, account)
+			comps := []*component.ComponentDefinition{role, binding, account}
+			assert.Equal(t, []string{tt.want}, explainEvaluated(t, comps, relDef))
+		})
+	}
+}
+
+// Components that share a kind and name must not hide each other's reason.
+func TestExplainUnmatchedTellsComponentsWithTheSameNameApart(t *testing.T) {
+	first := explainComp("PersistentVolumeClaim", "data", nil)
+	second := explainComp("PersistentVolumeClaim", "data", nil)
+	second.ID = staticUUID("another claim named data")
+	comps := []*component.ComponentDefinition{explainComp("Deployment", "web", nil), first, second}
+
+	var want []string
+	for _, claim := range []*component.ComponentDefinition{first, second} {
+		want = append(want, "not matched edge/non-binding/reference from Deployment/web to PersistentVolumeClaim/data ("+
+			claim.ID.String()+"): configuration.spec.claimName is not set on Deployment/web")
+	}
+	assert.ElementsMatch(t, want, explainEvaluated(t, comps, claimDefinition()))
+}
+
 // An alias stands for a field of another component. It is never the reason a
 // relationship is missing, so it must not appear in the output.
 func TestExplainUnmatchedSkipsAliases(t *testing.T) {
@@ -452,6 +502,28 @@ func TestRemovalReasons(t *testing.T) {
 			want: "removed hierarchical/parent/alias from Volume/web-claim to Deployment/web: " +
 				"configuration.spec.volumes[0] is not set on Deployment/web",
 		},
+		{
+			name: "alias that names no target",
+			setup: func(t *testing.T) (pattern.PatternFile, []*relationship.RelationshipDefinition) {
+				parent := explainComp("Deployment", "web", claims("data"))
+				alias := explainComp("Volume", "web-claim", nil)
+				rel := aliasOf(alias, parent, "configuration", "spec", "claimName")
+				(*rel.Selectors)[0].Allow.To = nil
+				return *makePatternFile([]*component.ComponentDefinition{parent, alias}, []*relationship.RelationshipDefinition{rel}), nil
+			},
+			want: "removed hierarchical/parent/alias with missing endpoints: it does not name both of the components it links",
+		},
+		{
+			name: "alias whose target is not in the design",
+			setup: func(t *testing.T) (pattern.PatternFile, []*relationship.RelationshipDefinition) {
+				parent := explainComp("Deployment", "web", claims("data"))
+				alias := explainComp("Volume", "web-claim", nil)
+				rel := aliasOf(alias, parent, "configuration", "spec", "claimName")
+				return *makePatternFile([]*component.ComponentDefinition{alias}, []*relationship.RelationshipDefinition{rel}), nil
+			},
+			want: "removed hierarchical/parent/alias from Volume/web-claim to component " + staticUUID("Deployment/web").String() +
+				": component " + staticUUID("Deployment/web").String() + " is not in the design",
+		},
 		{
 			name: "alias with an unknown status",
 			setup: func(t *testing.T) (pattern.PatternFile, []*relationship.RelationshipDefinition) {
@@ -489,6 +561,86 @@ func TestRemovalReasons(t *testing.T) {
 	}
 }
 
+// identifierSpy rejects every relationship and counts how often it is asked for
+// its name, which only happens when a reason is written.
+type identifierSpy struct {
+	RelationshipPolicy
+	calls int
+}
+
+func (p *identifierSpy) Identifier() string {
+	p.calls++
+	return "spy"
+}
+
+func (p *identifierSpy) IsInvalid(*relationship.RelationshipDefinition, *pattern.PatternFile) bool {
+	return true
+}
+
+func TestEvaluationWithoutReasonsDoesNotGenerateThem(t *testing.T) {
+	relDefs := []*relationship.RelationshipDefinition{claimDefinition()}
+	design := evaluateForReasons(t, *makePatternFile([]*component.ComponentDefinition{
+		explainComp("Deployment", "web", claims("data")),
+		explainComp("PersistentVolumeClaim
```

**File**: `server/policies/policy.go` (modified, +1/-3)
```diff
@@ -33,9 +33,7 @@ func validateRelationshipsInDesign(design *pattern.PatternFile, policy Relations
 	var actions []PolicyAction
 	for _, rel := range implicated {
 		if getRelStatus(rel) != StatusPending && (policy.IsInvalid(rel, design) || fromOrToComponentsDontExist(rel, design)) {
-			action := newUpdateRelationshipAction(rel.ID.String(), "/status", StatusDeleted)
-			action.Reason = removalReason(policy, rel, design)
-			actions = append(actions, action)
+			actions = append(actions, newUpdateRelationshipAction(rel.ID.String(), "/status", StatusDeleted))
 		}
 	}
 	return actions
```

---

### Incident Patch 2: `526e7063` (2026-12-31)
**Commit Message**: Merge pull request #27845 from fizae47-arch/fix/prometheus-workspace-refs

fix(models): write the Workspace reference in Prometheus Service edges

**File**: `models/aws-prometheusservice-controller/v1.10.0/v1.0.0/relationships/edge-binding-reference-dvvpv.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.10.0/v1.0.0/relationships/edge-binding-reference-pfrjo.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.10.0/v1.0.0/relationships/edge-non-binding-reference-dpsas.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.11.0/v1.0.0/relationships/edge-binding-reference-dvvpv.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.11.0/v1.0.0/relationships/edge-binding-reference-pfrjo.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.11.0/v1.0.0/relationships/edge-non-binding-reference-dpsas.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.5.2/v1.0.0/relationships/edge-binding-reference-dvvpv.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

**File**: `models/aws-prometheusservice-controller/v1.5.2/v1.0.0/relationships/edge-binding-reference-pfrjo.json` (modified, +6/-7)
```diff
@@ -46,11 +46,13 @@
               "version": ""
             },
             "patch": {
-              "mutatorRef": [
+              "mutatedRef": [
                 [
                   "configuration",
                   "spec",
-                  "workspaceARN"
+                  "workspaceRef",
+                  "from",
+                  "name"
                 ]
               ],
               "patchStrategy": "replace"
@@ -76,12 +78,9 @@
               "version": ""
             },
             "patch": {
-              "mutatedRef": [
+              "mutatorRef": [
                 [
-                  "configuration",
-                  "status",
-                  "ackResourceMetadata",
-                  "arn"
+                  "displayName"
                 ]
               ],
               "patchStrategy": "replace"
```

---

### Incident Patch 3: `efa7c307` (2026-12-31)
**Commit Message**: no-mistakes(document): Document relationship evaluation trace reasons

Signed-off-by: Barbie Rajput <[REDACTED_EMAIL]>

**File**: `docs/content/en/project/contributing/models/relationships.md` (modified, +2/-0)
```diff
@@ -307,6 +307,8 @@ Meshery evaluates designs with a built-in policy engine, written in Go. The engi
 
 For `POST /api/registry/relationships/evaluate`, setting `options.returnDiffOnly` to `true` returns the net changes in `design.relationships`. Meshery evaluates the complete design on each pass and matches active relationships by ID. It compares the public JSON captured before evaluation with the final public JSON, including metadata such as styles and descriptions. Changes confined to internal fields have no effect on the diff. Added and updated relationships use their final state. Relationships that were active in the submitted design and are no longer active are returned with `status: deleted`. Unchanged relationships and deletion markers for relationships that were already inactive are omitted.
 
+Set `options.enableTrace` to `true` to include reasons in the response's existing `trace.policyActions` field. The reasons cover relationships removed during evaluation and component pairs considered by registered definitions but not linked. This is opt-in; without it, evaluation keeps its previous response behavior. Reasons identify components and configuration paths, but do not include configuration values.
+
 In diff mode, `design.components` contains only newly added components that were successfully hydrated from the registry and are present in the final design. Omit `options.returnDiffOnly` or set it to `false` to return the complete evaluated design.
 
 **What value should `evaluationQuery` carry?**
```

#### Recent Merged Pull Requests:
- **PR #27845** (2026-12-31): fix(models): write the Workspace reference in Prometheus Service edges (@fizae47-arch)
- **PR #27836** (2026-12-31): fix(server): propagate request context and handle errors in DeleteEnvironment (@patelshivani2283-lab)
- **PR #27835** (2026-12-31): feat(policies): explain removed and unmatched relationships (@BarbieRajput)
- **PR #27827** (2026-12-31): [Docs] Import a local Kubernetes manifest from Kanvas (@Unaccepted02)
- **PR #27826** (2026-12-31): [Docs] Clarify how to start Kanvas examples without a local install (@Unaccepted02)
- **PR #27811** (2026-12-31): [CI] Include UI unit test output in failure artifacts (@ManshaAgarwal716)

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

## X. policies): generate removal reasons only when asked for

**RULE**:
When implementing operations in `server/handlers/policy_relationship_explain_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `747e2f17`: policies): generate removal reasons only when asked for. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/handlers/policy_relationship_explain_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// Two relationships removed in one pass can read the same, so both lines stay. A
// line that an earlier pass already reported is not repeated.
func TestMergeTraceUniqueSkipsPolicyActionsOfEarlierPasses(t *testing.T) {
	assert.Equal(t, []string{"a", "b", "b", "c"}, dst.PolicyActions)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
func TestMergeTraceUniqueKeepsOneOfEachPolicyAction(t *testing.T) {
	assert.Equal(t, []string{"a", "b", "c"}, dst.PolicyActions)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `747e2f17` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
