# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: meshery-meshery-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:14:09.350Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:14:09.350Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshery-meshery-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshery-meshery-learnings.md`  
> **Source**: github ([https://github.com/meshery/meshery](https://github.com/meshery/meshery))  
> **Source Version**: `84205dbb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T09:11:54.435Z  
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
> **Harvest Timestamp**: 2026-12-05T09:11:54.243Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshery/meshery`
- **Description**: Meshery, the cloud native manager
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 12425 stars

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
- **Issue #25061** (2026-12-05): **fix(mesheryctl): preserve fractional QPS in perf result output**
  *Symptoms*: ## What Changed - `mesheryctl perf result` no longer truncates QPS to an integer. A new `formatQPS` helper in `perf/result.go` rounds to three decimals and trims trailing zeros, so 0.9965 shows as 0.997 and 300 stays 300. The `--view` output and the list table both use it. - `resultStruct.QPS` changed from `int` to `float64`, so the recorded rate is carried through unchanged. - Added `result_qps_test.go` and updated the `result.list.output.golden` fixture to match the new QPS formatting.  🤖 Generated with [Claude Code](https://claude.com/claude-code)  ## Risk Assessment  ✅ Low: Small, well-bounded change that stops truncating fractional QPS to an integer in both view and list output. The new test runs the real command against a mocked server, and the updated golden file matches the new formatting.  ## Testing  I ran the perf result command (view and list modes) against a mocked Meshery server. Fractional QPS (0.9966 shows as 0.997), whole numbers, zero and trailing-zero trimming all render correctly. The list-output golden files match. The only failure in the wider package run is the `TestResultCmd/Unmarshal_error` subtest, which compares a Go json error string (`PerformanceResultsAPIResponse.pageSize` against `.pageSize`). The change doesn't touch that path, but I did not run the base commit to confirm the failure was already there.  - Live validation: ✅ go - 2 of 2 scenarios driven live against the product  | Scenario | Result | Live | Evidence | | --- | --- | --- | --- | 

- **Issue #25059** (2026-12-05): **[mesheryctl] Preserve fractional QPS in perf result output**
  *Symptoms*: ## Summary \`mesheryctl perf result\` truncates the recorded QPS to an integer, so a run that achieved 0.997 QPS is shown as \`0\`.  ## Where \`mesheryctl/internal/cli/root/perf/result.go\` - line ~262: \`qps := fmt.Sprintf(\"%d\", int(result.RunnerResults.QPS))\` (table view) - line ~330: \`QPS: int(result.RunnerResults.QPS)\` and \`resultStruct.QPS int\` (line ~43), used by the single-result view (\`printf(\"QPS: %v\\n\", a.QPS)\`, line ~193)  The server model already carries the value as a float (\`RunnerResults.QPS float64\`, \`json:\"ActualQPS\"\` in \`server/models/meshery_performance_api_response.go\`), so the precision is lost only in the CLI.  ## Steps to reproduce 1. Run Meshery with a deployed service reachable from the server. 2. Record a slow run so the achieved rate is below 1 request/second, for example:    \`mesheryctl perf apply <profile> --url <slow-endpoint> --qps 1 --concurrent-requests 1 --duration 30s\`    (an endpoint that takes about 1s per request works; fortio will report an ActualQPS just under 1, e.g. 0.997). 3. Show the result:    \`mesheryctl perf result <profile>\` (table) and \`mesheryctl perf result <profile> --view\` / \`-o json\`/\`yaml\` for the detailed view.  ## Expected The QPS column and the \`QPS:\` line show the recorded value, e.g. \`0.997\` (or rounded to a sensible number of decimals).  ## Actual \`QPS\` shows \`0\`, which reads as \"no traffic was sent\".  ## Fix idea - Change \`resultStruct.QPS\` from \`int\` to \`float64\` and a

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

### Incident Patch 1: `b29ec5c8` (2026-12-04)
**Commit Message**: no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. It was not a flake. It was an accessibility bug in the dashboard's edit-mode buttons. **Invariant:** a `LayoutActionButton`'s accessible name must stay its visible label, even while its tooltip is open. Before the fix, Sistent's `CustomTooltip` passed MUI a non-string title, so an open tooltip set `aria-labelledby` on the child. That renamed the "Cancel" button to "Stop editing and discard any unsaved changes". The E2E click on `{ name: 'Cancel' }` then never matched and timed out after 180 s. The same invariant applies to both `CustomTooltip` uses in `LayoutActionButton`: the icon-only branch and the labelled branch. Both are fixed. **Changes** (the patch from the driver instructions, applied exactly): - `ui/components/dashboard/components.tsx`: added `describeChild` to both `CustomTooltip` usages, with a short comment explaining why. The tooltip now describes the button instead of naming it. - New `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`: renders the real Sistent tooltip inside `SistentThemeProvider` and hovers "Cancel". It waits for the tooltip, then checks that the button is still n

**File**: `ui/components/dashboard/LayoutActionButton.a11y.test.tsx` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+// Renders LayoutActionButton with the real Sistent CustomTooltip (components.test.tsx
+// stubs it), because the behaviour under test lives in MUI's Tooltip: whether an
+// open tooltip labels or describes the element it wraps.
+import React from 'react';
+import { render, screen } from '@testing-library/react';
+import userEvent from '@testing-library/user-event';
+import { configureStore } from '@reduxjs/toolkit';
+import { Provider } from 'react-redux';
+import { SistentThemeProvider } from '@sistent/sistent';
+import { describe, expect, it, vi } from 'vitest';
+import { LayoutActionButton } from './components';
+
+vi.mock('css/icons.styles', () => ({ iconMedium: {} }));
+
+const FakeIcon = () => <svg data-testid="fake-icon" />;
+
+const renderButton = () =>
+  render(
+    <Provider
+      store={configureStore({ reducer: { ui: (state = { isDrawerCollapsed: false }) => state } })}
+    >
+      <SistentThemeProvider>
+        <LayoutActionButton
+          Icon={FakeIcon}
+          label="Cancel"
+          action={vi.fn()}
+          description="Stop editing and discard any unsaved changes"
+          isShown
+        />
+      </SistentThemeProvider>
+    </Provider>,
+  );
+
+describe('LayoutActionButton tooltip accessibility', () => {
+  it('keeps the button named by its label while the tooltip is open', async () => {
+    const user = userEvent.setup();
+    renderButton();
+
+    await user.hover(screen.getByText('Cancel'));
+    expect(await screen.findByRole('tooltip')).toHaveTextContent(
+      'Stop editing and discard any unsaved changes',
+    );
+
+    // Hovering used to rename the button to the tooltip text (aria-labelledby),
+    // which stalled the dashboard E2E test's click on { name: 'Cancel' }.
+    expect(screen.getByRole('button', { name: 'Cancel' })).toBeInTheDocument();
+    expect(
+      screen.queryByRole('button', { name: 'Stop editing and discard any unsaved changes' }),
+    ).not.toBeInTheDocument();
+  });
+});
```

**File**: `ui/components/dashboard/components.tsx` (modified, +6/-2)
```diff
@@ -192,9 +192,13 @@ export const LayoutActionButton = ({
     return null;
   }
 
+  // `describeChild` makes the tooltip the button's accessible description, not
+  // its name. Without it, CustomTooltip (which passes MUI a non-string title)
+  // sets aria-labelledby on the child while the tooltip is open, so hovering
+  // "Cancel" renames the button to its description text.
   if (!alwaysShowLabel && ((isSmallTablet && !isDrawerCollapsed) || isMobile)) {
     return (
-      <CustomTooltip title={description} variant="standard">
+      <CustomTooltip title={description} variant="standard" describeChild>
         <ActionButton
           variant="text"
           onClick={action}
@@ -207,7 +211,7 @@ export const LayoutActionButton = ({
 
   return (
     <ActionButton variant="text" onClick={action} endIcon={<Icon {...iconsProps} />}>
-      <CustomTooltip title={description} variant="standard">
+      <CustomTooltip title={description} variant="standard" describeChild>
         <div>{label}</div>
       </CustomTooltip>
     </ActionButton>
```

**File**: `ui/tests/e2e/dashboard.spec.ts` (modified, +9/-1)
```diff
@@ -113,7 +113,15 @@ test.describe('Dashboard', () => {
     await expect(page.getByRole('button', { name: 'Reset', exact: true })).toBeVisible();
     await expect(widgetsHeading).toBeVisible();
 
-    await page.getByRole('button', { name: 'Cancel', exact: true }).click();
+    // Cancel renders where Edit was, under the pointer. Open its tooltip first so
+    // the click runs against the hovered state every time: an open tooltip used
+    // to rename the button to its description, stalling this click.
+    const cancelButton = page.getByRole('button', { name: 'Cancel', exact: true });
+    await cancelButton.hover();
+    await expect(
+      page.getByRole('tooltip').filter({ hasText: 'Stop editing and discard any unsaved changes' }),
+    ).toBeVisible();
+    await cancelButton.click();
     await expect(page.getByRole('button', { name: 'Edit', exact: true })).toBeVisible();
     await expect(widgetsHeading).toBeHidden();
     expect(preferenceWrites).toEqual([]);
```

---

### Incident Patch 2: `d13da531` (2026-12-04)
**Commit Message**: no-mistakes(ci): Fixed the maintainer finding: `GetK8sMeshModelComponents` could return zero components with a nil error. That let `RegisterK8sMeshModelComponents` report a successful registration of nothing. The rule that must hold: the function must never return an empty result with a nil error. It applies in two places in `server/models/meshmodel/core/register.go`: the OpenAPI v3 `contents` guard and the discovery `apiResources` guard. **Fix:** Both guards now check only whether the result is empty (`len(...) == 0`) and no longer also require an error. - If the error is already set, it is kept as it is. - If the error is nil, the code now creates one: "the Kubernetes OpenAPI v3 index lists no API group documents" or "the Kubernetes API discovery returned no resources". This is needed because `errors.Join(nil, nil)` is nil. - The discovery guard still returns `ErrGetK8sComponents(errors.Join(fetchErr, discoveryErr))`, so the OpenAPI fetch diagnostic is still kept when both steps fail. - The partial-result paths are unchanged. **New tests in `register_test.go`:** - `TestGetK8sMeshModelComponents_EmptyOpenAPIIndex`: the OpenAPI index lists no API groups and there is no error. - `Te

**File**: `server/models/meshmodel/core/register.go` (modified, +8/-2)
```diff
@@ -249,11 +249,17 @@ func GetK8sMeshModelComponents(kubeconfig []byte) ([]component.ComponentDefiniti
 		return nil, patterncore.ErrGetK8sComponents(err)
 	}
 	contents, fetchErr := mergeAllAPIResults(content, cli)
-	if fetchErr != nil && len(contents) == 0 {
+	if len(contents) == 0 {
+		if fetchErr == nil {
+			fetchErr = errors.New("the Kubernetes OpenAPI v3 index lists no API group documents")
+		}
 		return nil, patterncore.ErrGetK8sComponents(fetchErr)
 	}
 	apiResources, discoveryErr := getAPIRes(cli)
-	if discoveryErr != nil && len(apiResources) == 0 {
+	if len(apiResources) == 0 {
+		if discoveryErr == nil {
+			discoveryErr = errors.New("the Kubernetes API discovery returned no resources")
+		}
 		return nil, patterncore.ErrGetK8sComponents(errors.Join(fetchErr, discoveryErr))
 	}
 
```

**File**: `server/models/meshmodel/core/register_test.go` (modified, +66/-0)
```diff
@@ -708,3 +708,69 @@ func TestGetK8sMeshModelComponents_AllDiscoveryFails(t *testing.T) {
 		t.Errorf("expected no components without any discovered resources, got %d", len(components))
 	}
 }
+
+// emptyCoreResources is a core/v1 discovery document that lists no resources.
+const emptyCoreResources = `{"kind":"APIResourceList","groupVersion":"v1","resources":[]}`
+
+func TestGetK8sMeshModelComponents_EmptyOpenAPIIndex(t *testing.T) {
+	srv := fakeKubeAPIServer(t, nil, nil)
+
+	components, err := GetK8sMeshModelComponents(kubeconfigFor(srv.URL))
+
+	if err == nil {
+		t.Fatal("expected an error when the OpenAPI index lists no API groups, got nil")
+	}
+	if !strings.Contains(err.Error(), "no API group documents") {
+		t.Errorf("expected error to explain the empty OpenAPI index, got: %v", err)
+	}
+	if len(components) != 0 {
+		t.Errorf("expected no components, got %d", len(components))
+	}
+}
+
+func TestGetK8sMeshModelComponents_EmptyDiscovery(t *testing.T) {
+	srv := fakeKubeAPIServer(t, map[string]http.HandlerFunc{
+		"api/v1": respond(http.StatusOK, podOpenAPIDoc),
+	}, map[string]http.HandlerFunc{
+		"/api/v1": respond(http.StatusOK, emptyCoreResources),
+	})
+
+	components, err := GetK8sMeshModelComponents(kubeconfigFor(srv.URL))
+
+	if err == nil {
+		t.Fatal("expected an error when discovery returns no resources, got nil")
+	}
+	if !strings.Contains(err.Error(), "discovery returned no resources") {
+		t.Errorf("expected error to explain the empty discovery result, got: %v", err)
+	}
+	if len(components) != 0 {
+		t.Errorf("expected no components, got %d", len(components))
+	}
+}
+
+// When discovery yields nothing usable after an OpenAPI group also failed,
+// both failures must be reported rather than the fetch error being dropped.
+func TestGetK8sMeshModelComponents_FetchAndDiscoveryFail(t *testing.T) {
+	srv := fakeKubeAPIServer(t, map[string]http.HandlerFunc{
+		"api/v1":       respond(http.StatusOK, podOpenAPIDoc),
+		"apis/apps/v1": respond(http.StatusServiceUnavailable, "unavailable"),
+	}, map[string]http.HandlerFunc{
+		"/api/v1":                      respond(http.StatusOK, emptyCoreResources),
+		"/apis":                        respond(http.StatusOK, metricsGroupList),
+		"/apis/metrics.k8s.io/v1beta1": respond(http.StatusServiceUnavailable, "unavailable"),
+	})
+
+	components, err := GetK8sMeshModelComponents(kubeconfigFor(srv.URL))
+
+	if err == nil {
+		t.Fatal("expected an error when no resources were discovered, got nil")
+	}
+	for _, text := range []string{"/openapi/v3/apis/apps/v1", "metrics.k8s.io/v1beta1"} {
+		if !strings.Contains(err.Error(), text) {
+			t.Errorf("expected error to contain %q, got: %v", text, err)
+		}
+	}
+	if len(components) != 0 {
+		t.Errorf("expected no components, got %d", len(components))
+	}
+}
```

---

### Incident Patch 3: `d5d4eb4b` (2026-12-05)
**Commit Message**: Merge pull request #25058 from Jenil1905/fix/performance-result-errors-25054

[UI] Show accurate Fortio failure percentages in performance results

**File**: `docs/content/en/guides/performance-management/interpreting-performance-test-results/index.md` (modified, +8/-0)
```diff
@@ -10,6 +10,14 @@ When a performance test finishes, Meshery analyzes the results and stores them u
 
 Open **Performance → Profiles**, open a profile, and select a result. The chart shows the latency distribution as a histogram, with the percentiles (such as p50, p90, and p99) and the achieved queries per second.
 
+For Fortio runs, the **Errors** field in the result metadata and chart title
+shows the percentage of all requests that failed. Meshery uses Fortio's measured
+failure count when it is valid. If that count is missing or invalid, Meshery
+counts HTTP 2xx and 418 responses and gRPC `SERVING` responses as successes.
+All other requests count as failures in that calculation. If the request total
+is invalid, or the fallback success counts are invalid or exceed that total,
+both displays show `N/A`.
+
 <img src="images/performance-dashboard.png" alt="Performance results in Meshery" />
 
 <img src="images/chart.png" alt="Latency histogram of a performance test" />
```

**File**: `ui/lib/__tests__/chartjs-formatter.test.ts` (modified, +61/-0)
```diff
@@ -121,6 +121,67 @@ describe('formatDate', () => {
   });
 });
 
+describe('Fortio error reporting', () => {
+  const checkErrors = (result, metadata: string, title = metadata) => {
+    expect(getMetadata(null, result).errors.display.value).toBe(metadata);
+    expect(makeTitle(null, result)).toContain(`Errors: ${title}`);
+  };
+
+  it.each([201, 204, 299, 418])('counts HTTP %i as successful in older results', (status) => {
+    checkErrors(makeResult({ RetCodes: { [status]: 100 } }), 'No Errors', 'No Error');
+  });
+
+  it('counts mixed HTTP outcomes when only status codes are available', () => {
+    checkErrors(makeResult({ RetCodes: { 200: 20, 204: 60, 500: 20 } }), '20% errors');
+  });
+
+  it.each([
+    [0, 'No Errors', 'No Error'],
+    [100, '100% errors!', '100% errors!'],
+  ] as const)('uses the measured failure count of %i', (count, metadata, title) => {
+    const result = makeResult({ ErrorsDurationHistogram: { Count: count }, RetCodes: null });
+    checkErrors(result, metadata, title);
+  });
+
+  it('prefers two measured failures in ten requests even when all returned HTTP 200', () => {
+    const result = makeResult({
+      DurationHistogram: {
+        ...makeResult().DurationHistogram,
+        Count: 10,
+        Data: [{ Start: 0.001, End: 0.02, Count: 10, Percent: 100 }],
+      },
+      ErrorsDurationHistogram: { Count: 2 },
+      RetCodes: { 200: 10 },
+    });
+    checkErrors(result, '20% errors');
+  });
+
+  it('falls back to status codes for an invalid measured count', () => {
+    const result = makeResult({ ErrorsDurationHistogram: { Count: 101 }, RetCodes: { 204: 75 } });
+    checkErrors(result, '25% errors');
+  });
+
+  it.each([-1, 100.5])('reports N/A for an invalid request total of %s', (total) => {
+    const result = makeResult({
+      DurationHistogram: { ...makeResult().DurationHistogram, Count: total },
+      ErrorsDurationHistogram: { Count: 0 },
+    });
+    checkErrors(result, 'N/A');
+  });
+
+  it('reports N/A when successful status counts add up to more than the request total', () => {
+    checkErrors(makeResult({ RetCodes: { 200: 60, 204: 41 } }), 'N/A');
+  });
+
+  it.each([-1, 0.5])('reports N/A for an invalid successful status count of %s', (count) => {
+    checkErrors(makeResult({ RetCodes: { 204: count } }), 'N/A');
+  });
+
+  it('keeps gRPC health checks compatible with older results', () => {
+    checkErrors(makeResult({ RetCodes: { SERVING: 75, NOT_SERVING: 25 } }), '25% errors');
+  });
+});
+
 describe('getMetadata', () => {
   it('uses Labels when rawdata is not supplied', () => {
     const md = getMetadata(null, makeResult());
```

**File**: `ui/lib/chartjs-formatter.ts` (modified, +26/-29)
```diff
@@ -60,6 +60,30 @@ function getLabels(res) {
   return res.Labels?.split(' -_- ') || [];
 }
 
+function formatErrorRate(res, noErrors: string): string {
+  const total = res.DurationHistogram.Count;
+  if (!Number.isSafeInteger(total) || total < 0) return 'N/A';
+
+  let failures = res.ErrorsDurationHistogram?.Count;
+  if (!Number.isSafeInteger(failures) || failures < 0 || failures > total) {
+    // Older Fortio results only have RetCodes. Fortio accepts 2xx and 418 for
+    // HTTP requests and SERVING for gRPC health checks.
+    let successes = 0;
+    for (const [code, count] of Object.entries<number>(res.RetCodes ?? {})) {
+      if (code === 'SERVING' || code === '418' || /^2[0-9]{2}$/.test(code)) {
+        if (!Number.isSafeInteger(count) || count < 0) return 'N/A';
+        successes += count;
+      }
+    }
+    if (successes > total) return 'N/A';
+    failures = total - successes;
+  }
+
+  if (failures === 0) return noErrors;
+  if (failures === total) return '100% errors!';
+  return `${myRound((100 * failures) / total, 2)}% errors`;
+}
+
 /**
  * getMetadata takes in the test data and returns an object
  * with partially computed data and a "display" field
@@ -128,18 +152,7 @@ export function getMetadata(rawdata, res) {
     errors: {
       display: {
         key: 'Errors',
-        value: (() => {
-          const status = res.RetCodes?.[200] || res.RetCodes?.SERVING || 0;
-          const total = res.DurationHistogram.Count;
-
-          if (status !== total) {
-            if (status) return myRound((100.0 * (total - status)) / total, 2) + '% errors';
-
-            return '100% errors!';
-          }
-
-          return 'No Errors';
-        })(),
+        value: formatErrorRate(res, 'No Errors'),
       },
     },
     percentiles: {
@@ -261,22 +274,6 @@ export function makeTitle(rawdata, res) {
     }
     percStr = percStr.slice(0, -2);
   }
-  var statusOk =
-    typeof res.RetCodes !== 'undefined' && res.RetCodes !== null ? res.RetCodes[200] : 0;
-  if (!statusOk) {
-    // grpc results
-    statusOk =
-      typeof res.RetCodes !== 'undefined' && res.RetCodes !== null ? res.RetCodes.SERVING : 0;
-  }
-  var total = res.DurationHistogram.Count;
-  var errStr = 'No Error';
-  if (statusOk !== total) {
-    if (statusOk) {
-      errStr = myRound((100.0 * (total - statusOk)) / total, 2) + '% errors';
-    } else {
-      errStr = '100% errors!';
-    }
-  }
   title.push(`Target QPS: ${res.RequestedQPS} ( Actual QPS: ${myRound(res.ActualQPS, 1)} )`);
   title.push(`No of Connections: ${res.NumThreads}`);
   title.push(
@@ -285,7 +282,7 @@ export function makeTitle(rawdata, res) {
       1,
     )} )`,
   );
-  title.push(`Errors: ${errStr}`);
+  title.push(`Errors: ${formatErrorRate(res, 'No Error')}`);
   title.push(percStr_2);
   if (res.kubernetes) {
     title.push(`Kubernetes server version: ${res.kubernetes.server_version}`);
```

#### Recent Merged Pull Requests:
- **PR #25061** (2026-12-05): fix(mesheryctl): preserve fractional QPS in perf result output (@x1-xh)
- **PR #25058** (2026-12-05): [UI] Show accurate Fortio failure percentages in performance results (@Jenil1905)
- **PR #25049** (2026-12-05): fix(mesheryctl): preserve full filter ID in verbose remote list (@madhavzanwar)
- **PR #25047** (2026-12-05): fix(cli): trim whitespace from orgId in environment list (@SachinyadavAug20)
- **PR #25045** (2026-12-05): [Server] Bound telemetry request bodies and guard nil logger/SystemID (@patelshivani2283-lab)
- **PR #25039** (2026-12-05): fix(server): eliminate GraphQL data-plane N+1 queries with request-scoped dataloader (@nishant-devv)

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

## X. no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. I

**RULE**:
When implementing operations in `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b29ec5c8`: no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. It was not a flake. It was an accessibility bug in the dashboard's edit-mode buttons. **Invariant:** a `LayoutActionButton`'s accessible name must stay its visible label, even while its tooltip is open. Before the fix, Sistent's `CustomTooltip` passed MUI a non-string title, so an open tooltip set `aria-labelledby` on the child. That renamed the "Cancel" button to "Stop editing and discard any unsaved changes". The E2E click on `{ name: 'Cancel' }` then never matched and timed out after 180 s. The same invariant applies to both `CustomTooltip` uses in `LayoutActionButton`: the icon-only branch and the labelled branch. Both are fixed. **Changes** (the patch from the driver instructions, applied exactly): - `ui/components/dashboard/components.tsx`: added `describeChild` to both `CustomTooltip` usages, with a short comment explaining why. The tooltip now describes the button instead of naming it. - New `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`: renders the real Sistent tooltip inside `SistentThemeProvider` and hovers "Cancel". It waits for the tooltip, then checks that the button is still n. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// Renders LayoutActionButton with the real Sistent CustomTooltip (components.test.tsx
// stubs it), because the behaviour under test lives in MUI's Tooltip: whether an
// open tooltip labels or describes the element it wraps.
import React from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { configureStore } from '@reduxjs/toolkit';
import { Provider } from 'react-redux';
import { SistentThemeProvider } from '@sistent/sistent';
import { describe, expect, it, vi } from 'vitest';
import { LayoutActionButton } from './components';

vi.mock('css/icons.styles', () => ({ iconMedium: {} }));

const FakeIcon = () => <svg data-testid="fake-icon" />;

const renderButton = () =>
  render(
    <Provider
      store={configureStore({ reducer: { ui: (state = { isDrawerCollapsed: false }) => state } })}
    >
      <SistentThemeProvider>
        <LayoutActionButton
          Icon={FakeIcon}
          label="Cancel"
          action={vi.fn()}
          description="Stop editing and discard any unsaved changes"
          isShown
        />
      </SistentThemeProvider>
    </Provider>,
  );

describe('LayoutActionButton
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b29ec5c8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
