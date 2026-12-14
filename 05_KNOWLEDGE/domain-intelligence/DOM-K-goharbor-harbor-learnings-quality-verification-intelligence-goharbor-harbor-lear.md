# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: goharbor-harbor-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "goharbor-harbor-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:23:45.657Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goharbor-harbor-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goharbor-harbor-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:23:45.657Z`  
> **Learning ID**: `LEARN-EVO-goharbor-harbor-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from goharbor-harbor-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/goharbor-harbor-learnings.md`  
> **Source**: github ([https://github.com/goharbor/harbor](https://github.com/goharbor/harbor))  
> **Source Version**: `ece8c780`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-14T10:22:22.256Z  
> **Learning ID**: `learn-github-goharbor-harbor`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): goharbor/harbor

---

## 1. Executive Forensic Architecture & System Mechanics

Harbor is an open-source, OCI-compliant enterprise container registry subsystem governing the lifecycle, distribution, role-based governance, and vulnerability posture of container artifacts and Helm charts. Built primarily in Go with an Angular administration portal and Python-based orchestration bootstrapper (`prepare`), Harbor wraps the Open Container Initiative (OCI) Distribution spec and Docker Registry v2 engine.

```
                         [ OCI Clients (Docker / Podman / ORAS / Helm) ]
                                                │
                                                ▼
                         ┌─────────────────────────────────────────────┐
                         │           Reverse Proxy (Nginx)             │
                         └──────┬───────────────────────────────┬──────┘
                                │                               │
                /api/*, /c/*, /v2/ token auth           /v2/* pull/push
                                │                               │
                                ▼                               ▼
┌──────────────────────────────────────────────┐    ┌───────────────────────────┐
│                 Harbor Core                  │    │       OCI Registry        │
│  - Authentication (OIDC, LDAP, Local, Robot) │    │  (Docker Distribution)    │
│  - RBAC Engine & Common Event Audit Logger   │    │  - Blobstore Management   │
│  - Token Service (JWT RS256 Auth Server)     │    │  - Manifest Inspection    │
│  - Quota, Webhook & Replication Policies     │    │  - Storage Drivers        │
└───────────┬──────────────────────┬───────────┘    └─────────────┬─────────────┘
            │                      │                              │
            ▼                      ▼                              │
┌───────────────────────┐  ┌───────────────────────┐              │
│      JobService       │  │ Trivy Adapter Scanner │              │
│  - Asynchronous Tasks │  │ - CVE Scanning        │              │
│  - Image Replication  │  │ - SBOM Generation     │              │
│  - Artifact Sweeper   │  └───────────────────────┘              │
│  - GC & Purge Tasks   │                                         │
└───────────┬───────────┘                                         │
            │                                                     │
            ▼                                                     ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                        Data & State Persistence Tier                          │
│  - PostgreSQL: Relational metadata, RBAC, users, projects, audit logs         │
│  - Redis: JobService work queues, cache, session state                        │
│  - Storage Engine: S3, GCS, Azure, Swift, OSS, or POSIX Filesystem            │
└───────────────────────────────────────────────────────────────────────────────┘
```

### Architectural Subsystem Decoupling & Invariants
1. **Core Service (`harbor-core`)**: Acts as the central administrative brain and identity federation broker. Core issues signed JSON Web Tokens (`token_service_url`) using an internal private key. The standard OCI Registry delegates authentication challenges (`401 Unauthorized -> Www-Authenticate`) to Core's token endpoint. Core validates user credentials against PostgreSQL, LDAP, or external OIDC identity providers, evaluates project-scoped RBAC permissions, and issues short-lived bearer tokens embedded with scoped push/pull actions.
2. **Registry & Registry Controller (`registry` / `registryctl`)**: Pure OCI Distribution implementation with a custom Go authorization filter. `registryctl` exposes a control-plane daemon managing runtime registry garbage collection (blob sweep without container disruption) and storage health checks.
3. **Asynchronous Job Engine (`jobservice`)**: Redis-backed persistent distributed queue worker pool. Governs long-running workflows: cross-datacenter two-way image replication, upstream registry proxy-caching, garbage collection sweepers, scheduled scheduled scanning via Trivy, and artifact retention policy executions.
4. **Audit Extension Subsystem (`src/pkg/auditext`)**: Event-driven instrumentation tapping into HTTP lifecycle hooks and domain events (`commonevent.Metadata`). Decouples audit log ingestion from business domain handlers to maintain zero-overhead immutable ledger trails.
5. **Config & Secret Bootstrapper (`make/photon/prepare`)**: Python initialization subsystem utilizing Jinja2 templating to enforce least privilege system permissions (UID/GID `10000` vs PostgreSQL `999`), dynamic OpenSSL TLS CA/SAN generation, mutual TLS (mTLS) internal network configuration, and schema validation.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Robust Deterministic Parsing Over Regex for Structured Payloads
**RULE**:
Network payload parameters, query strings, and body forms MUST NEVER be extracted using regular expressions; they MUST be processed using dedicated, protocol-aware parser state machines (e.g., standard library `url.ParseQuery`). Furthermore, when reading partial payloads for secondary concerns like audit logging, parsers MUST degrade gracefully without throwing fatal errors on unrelated field malformations.

**WHY**:
Regular expressions like `principal=(.*?)&password` introduce severe failure modes:
1. **Field-Ordering Inflexibility**: If HTTP clients alter field serialization order (e.g., `password=xxx&principal=yyy`), the regex match fails entirely, dropping critical security telemetry (resolving to `"unknown"`).
2. **Encoding Smuggling / Identity Corruption**: Raw payloads contain percent-encoded characters (e.g., `alice%40example.com`, `user+name`, `a%26b`). Regex captures the raw wire-format tokens, storing unescaped wire noise into downstream databases, corrupting RBAC identity matching and search filters.
3. **ReDoS / Parsing Ambiguity**: Quantifiers over unanchored body strings expose audit logging middleware to algorithmic complexity attacks.

**WHEN TO APPLY**:
Apply in any middleware, audit interceptor, API gateway, or telemetry collector extracting metadata from HTTP forms, URL query strings, JSON bodies, or protocol buffers.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Production Go pattern from Harbor auditext login resolver
package audit

import (
	"net/http"
	"net/url"
)

type EventMetadata struct {
	RequestPayload string
	RequestMethod  string
	ResponseCode   int
	Operator       string
	ResourceName   string
	IsSuccessful   bool
}

func ResolveLoginAudit(ce *EventMetadata) {
	ce.IsSuccessful = ce.ResponseCode <= http.StatusTemporaryRedirect

	if len(ce.RequestPayload) > 0 {
		// url.ParseQuery parses valid keys even if other tokens are malformed.
		// Errors are intentionally bypassed to maximize audit harvest resilience.
		form, _ := url.ParseQuery(ce.RequestPayload)
		if principal := form.Get("principal"); len(principal) > 0 {
			// form.Get automatically handles url.QueryUnescape:
			// "alice%40example.com" -> "alice@example.com"
			// "alice+smith"         -> "alice smith"
			// "a%26b"               -> "a&b"
			ce.ResourceName = principal
			ce.Operator = principal
		}
	} else if ce.RequestMethod == http.MethodGet {
		// OIDC redirects initiate login via GET without form payload
		ce.IsSuccessful = true
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER use unanchored or ordered regex over URL-encoded bodies
import "regexp"

var payloadRe = regexp.MustCompile(`principal=(.*?)&password`) // HAZARD: Assumes rigid field ordering

func ResolveLoginAuditBuggy(ce *EventMetadata) {
    if len(ce.RequestPayload) > 0 {
        match := payloadRe.FindStringSubmatch(ce.RequestPayload)
        if len(match) > 1 {
            // BUG: Captures raw percent-encoded string "alice%40example.com" instead of decoded identity!
            // BUG: Completely fails if password comes before principal!
            ce.ResourceName = match[1]
            ce.Operator = match[1]
        }
    }
}
```

**VERIFICATION METHOD**:
Enforce via unit tests validating cross-permutation inputs:
```go
func TestAuditLoginPayloadOrderAndEncoding(t *testing.T) {
	cases := []struct {
		payload      string
		wantOperator string
	}{
		{"principal=alice%40example.com&password=secret", "alice@example.com"},
		{"password=secret&principal=bob%2Btest%40harbor.io", "bob+test@harbor.io"},
		{"principal=admin&other=1&password=xyz", "admin"},
	}
	for _, tc := range cases {
		meta := &EventMetadata{RequestPayload: tc.payload, ResponseCode: 200}
		ResolveLoginAudit(meta)
		if meta.Operator != tc.wantOperator {
			t.Fatalf("Payload %q: got %q, want %q", tc.payload, meta.Operator, tc.wantOperator)
		}
	}
}
```

---

### 2. Guarded Asynchronous Form Submission Against Incomplete State Initialization
**RULE**:
UI modal dialogs and asynchronous forms MUST NOT allow user submission while dependent domain collections (such as roles, permissions, or access control groups) are loading. Pre-selected default identifiers (e.g., `roleId = 1`) MUST be strictly validated against the currently loaded, active dataset before enabling submission buttons or dispatching payload network requests.

**WHY**:
When a component initializes state with a default role ID (`roleId: 1` = ProjectAdmin) and renders an empty or loading selection view, any premature form submission (via quick mouse click or Enter keypress) transmits the unvalidated default ID. In an enterprise access management system, this silently grants maximum privilege (e.g., Project Admin) to a newly added user or group, leading to critical privilege escalation.

**WHEN TO APPLY**:
Angular, React, Vue, or Web Component dialogs/forms binding models to asynchronously retrieved options where a default selection or model binding exists prior to network resolution.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Angular component pattern: Decoupling role selection and validating availability
import { Component, Input, OnInit } from '@angular/core';

export interface Role {
    id: number;
    name: string;
    is_builtin: boolean;
}

export interface RoleGroup {
    name: string;
    roles: Role[];
}

@Component({
    selector: 'app-add-member',
    template: `
        <form #currentForm="ngForm">
            <input type="text" [(ngModel)]="username" name="username" required />

            <!-- Isolated role picker sub-component with built-in loading/empty states -->
            <app-role-picker
                [roleGroups]="roleGroups"
                [(ngModel)]="roleId"
                name="member_role">
            </app-role-picker>

            <!-- Submit button remains strictly disabled if role is unavailable -->
            <button 
                type="button" 
                class="btn btn-primary"
                [disabled]="!isValid()" 
                (click)="onSubmit()">
                Add Member
            </button>
        </form>
    `
})
export class AddMemberComponent {
    @Input() roleGroups: RoleGroup[] | null = null;
    username: string = '';
    roleId: number | null = null;
    checkOnGoing: boolean = false;

    // Hard boundary: form is ONLY valid if roleId exists within loaded roleGroups
    isValid(): boolean {
        return (
            this.username.trim().length > 0 &&
            !this.checkOnGoing &&
            this.hasValidRoleSelection()
        );
    }

    private hasValidRoleSelection(): boolean {
        if (!this.roleGroups || this.roleGroups.length === 0 || this.roleId === null) {
            return false;
        }
        // Verify current roleId matches an existing, resolved role
        return this.roleGroups.some(group => 
            group.roles.some(r => r.id === this.roleId)
        );
    }

    onSubmit(): void {
        if (!this.isValid()) return;
        // Dispatch API request...
    }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Default model state with optimistic submission check
export class InsecureAddMemberComponent {
    roleId: number = 1; // HAZARD: Defaulting to 1 (ProjectAdmin)
    rolesLoaded: boolean = false;
    roles: any[] = [];

    // FLAW: If roles are still loading, currentForm.valid can return true,
    // sending roleId=1 without the user ever seeing or choosing the role!
    isFormValid(): boolean {
        return this.username !== '' && this.currentForm.valid;
    }
}
```

**VERIFICATION METHOD**:
Karma/Jasmine or Playwright test simulating delayed role arrival:
```typescript
it('must keep submission disabled when roles array is empty or loading', async () => {
    component.roleGroups = null; // Loading state
    component.username = 'alice';
    fixture.detectChanges();

    const submitBtn = fixture.nativeElement.querySelector('button.btn-primary');
    expect(submitBtn.disabled).toBeTrue();

    // Emulate loaded empty groups
    component.roleGroups = [];
    fixture.detectChanges();
    expect(submitBtn.disabled).toBeTrue();
});
```

---

### 3. POSIX Inode Ownership and Mode Invariant Verification for Multi-Tenant Containers
**RULE**:
Configuration bootstrapper and container initialization engines MUST explicitly verify both POSIX filesystem ownership (UID/GID) and permissions (`st_mode`) for external secrets and CA certificates before reading or mounting them into service daemons. They MUST enforce restrictive execution flags (`0o600` for private keys, `0o640` / `0o644` for CA bundles) and prevent world-writable or unreadable configurations.

**WHY**:
Non-root containers (e.g., Harbor running services under UID `10000`, PostgreSQL under UID `999`) fail silently or crash in infinite restart loops if user-supplied certificates or storage configs cannot be read due to file ownership mismatches. Conversely, overly permissive masks (`0o777`) on private keys leak credentials to unauthorized container processes sharing the host mount.

**WHEN TO APPLY**:
Applies to container entrypoint bootstrap scripts, Python/Bash initialization daemons, Helm chart init-containers, and Kubernetes storage mount orchestrators.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production Python configuration verification pattern
import os
import stat
import logging

DEFAULT_UID = 10000
DEFAULT_GID = 10000

def owner_can_read(mode: int) -> bool:
    return bool(mode & stat.S_IRUSR)

def other_can_read(mode: int) -> bool:
    return bool(mode & stat.S_IROTH)

def validate_and_secure_certificate(file_path: str, expected_uid: int = DEFAULT_UID) -> None:
    """
    Asserts file existence, ownership, and read permissions for daemon access.
    """
    if not os.path.exists(file_path):
        raise FileNotFoundError(f"Certificate file not found: {file_path}")

    st = os.stat(file_path)

    # Inode must be a regular file, never a directory or FIFO
    if not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Path {file_path} is not a regular file")

    # Invariant: Owner must have read permissions
    if st.st_uid == expected_uid:
        if not owner_can_read(st.st_mode):
            raise PermissionError(f"File {file_path} owned by UID {expected_uid} lacks read permission")
    else:
        # If owned by different UID (e.g. host root), others MUST have read permissions
        if not other_can_read(st.st_mode):
            raise PermissionError(
                f"File {file_path} is owned by UID {st.st_uid}; "
                f"it must have read permission for others (o+r) to allow UID {expected_uid} access"
            )

def mark_file(file_path: str, mode: int = 0o644, uid: int = DEFAULT_UID, gid: int = DEFAULT_GID) -> None:
    """
    Enforces deterministic mode mask and UID/GID chown on generated configuration targets.
    """
    os.chmod(file_path, mode)
    try:
        os.chown(file_path, uid, gid)
    except PermissionError:
        logging.warning("Insufficient privileges to chown %s to %d:%d", file_path, uid, gid)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blind filesystem copies without mask or permission checks
def unsafe_copy_cert(src: str, dst: str):
    # DANGEROUS: shutil.copy preserves source permissions which may be 0600 root:root
    # Container running as UID 10000 will crash with EACCES!
    shutil.copy(src, dst)
    # DANGEROUS: os.system("chmod 777") opens world-writable security hole
    os.system(f"chmod 777 {dst}")
```

**VERIFICATION METHOD**:
Automated integration assertion during configuration boot:
```python
def test_cert_permissions():
    test_path = "/tmp/test_ca.crt"
    with open(test_path, "w") as f:
        f.write("---CERT---")
    
    # Restrict to root only
    os.chmod(test_path, 0o600)
    try:
        # Assuming current user is not DEFAULT_UID
        validate_and_secure_certificate(test_path, expected_uid=DEFAULT_UID)
        assert False, "Should have raised PermissionError"
    except PermissionError:
        pass
    finally:
        os.remove(test_path)
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Audit Log Principal Identity Smuggling and Drop (BUG-HARBOR-01)
- **Context**: Subsystem: `harbor-core` Audit Event Interceptor (`src/pkg/auditext/event/login/login.go`).
- **What Was Expected**: User login events to `/c/login` must reliably record the operator identity (e.g., `alice@example.com`, `ops+build@domain.com`) in the audit ledger, regardless of field order or percent-encoding in HTTP POST form bodies.
- **What Actually Happened**:
  1. Login audit records logged raw percent-encoded strings (`alice%40example.com`), poisoning audit search indices.
  2. Forms where the browser submitted the `password` field before the `principal` field failed regex pattern matching `principal=(.*?)&password`, falling back to `"unknown"`, leaving security teams blind to authenticating actors.
- **Evidence in Repo**: Commit `ee7abe7f`, PR `#24448`, Issue `#24447`.
- **Root Cause**: Reliance on an unanchored, order-dependent regex (`regexp.MustCompile("principal=(.*?)&password")`) over raw body strings instead of standardized URL form parsing (`url.ParseQuery`).
- **Remediation Code Diff**:
```go
@@ -40,14 +40,11 @@ const (
-	opLogout       = "logout"
-	opLogin        = "login"
-	logoutSuffix   = "log_out"
-	payloadPattern = `principal=(.*?)&password`
+	opLogout     = "logout"
+	opLogin      = "login"
+	logoutSuffix = "log_out"
 )
 
-var payloadRe = regexp.MustCompile(payloadPattern)
-
@@ -62,12 +59,13 @@ func (l *loginResolver) Resolve(ce *commonevent.Metadata, event *event.Event) er
 		IsSuccessful:         ce.ResponseCode <= http.StatusTemporaryRedirect,
 	}
 
-	// Extract the username from payload
+	// Extract the username from payload, which is the url-encoded login form. ParseQuery keeps
+	// the fields that parse even when another field is malformed, so its error is ignored.
 	if len(ce.RequestPayload) > 0 {
-		match := payloadRe.FindStringSubmatch(ce.RequestPayload)
-		if len(match) > 1 {
-			e.ResourceName = match[1]
-			e.Operator = match[1]
+		form, _ := url.ParseQuery(ce.RequestPayload)
+		if principal := form.Get("principal"); len(principal) > 0 {
+			e.ResourceName = principal
+			e.Operator = principal
 		}
 	} else if ce.RequestMethod == http.MethodGet {
```
- **Lesson**: Structured payloads MUST be decoded using standard protocol decoders before recording into immutable security ledgers.

---

### Incident 2: Silent Privilege Escalation Hazard in New Member/Group Dialog (BUG-HARBOR-02)
- **Context**: Subsystem: Harbor Portal Angular UI (`src/portal/src/app/base/project/member/add-member/` and `add-group/`).
- **What Was Expected**: Opening the Add Member or Add Group dialog must only allow form submission once roles have completed asynchronous retrieval and the selected role is strictly confirmed to exist in the retrieved role set.
- **What Actually Happened**: The parent container bound a default role ID (`roleId = 1`, representing `ProjectAdmin`). While roles were being fetched across slow network connections, the radio picker was empty, but the form controller was marked as valid. Users clicking submit before network arrival silently created members with `ProjectAdmin` privilege.
- **Evidence in Repo**: Commit `ece8c780`, PR `#24484`, Issue `#24467`.
- **Root Cause**: Model-view state mismatch. `roleId` had a truthy default in TypeScript memory while the DOM UI radio list was not yet mounted or validated against the server-side role schema.
- **Remediation Code Diff**:
```html
@@ -63,37 +63,11 @@ <h3 class="modal-title">{{ 'MEMBER.NEW_MEMBER' | translate }}</h3>
                 <div class="clr-control-container">
-                    <span
-                        *ngIf="!rolesLoaded"
-                        class="spinner spinner-inline"></span>
-                    <div class="role-radio-list" *ngIf="rolesLoaded">
-                        <div *ngFor="let r of roles">
-                            <clr-radio-wrapper>
-                                <input
-                                    clrRadio
-                                    type="radio"
-                                    name="member_role"
-                                    id="add-member-role-{{ r.id }}"
-                                    [value]="r.id"
-                                    [(ngModel)]="roleId" />
-                                ...
-                            </clr-radio-wrapper>
-                        </div>
-                    </div>
+                    <hbr-role-picker
+                        idPrefix="add-member-role"
+                        [roleGroups]="roleGroups"
+                        name="member_role"
+                        [(ngModel)]="roleId"></hbr-role-picker>
                 </div>
```
```typescript
@@ -216,19 +211,7 @@ export class AddMemberComponent implements OnInit, OnDestroy {
             this.currentForm &&
             this.currentForm.valid &&
             this.isMemberNameValid &&
-            !this.checkOnGoing &&
-            // Without a loaded role list the picker is empty while roleId still
-            // holds its default, so submitting would silently create a project
-            // admin. Wait for the roles and for a selection that exists in them.
-            this.hasValidRole()
+            !this.checkOnGoing
         );
     }
-
-    hasValidRole(): boolean {
-        return this.rolesLoaded && this.roles.some(r => r.id === this.roleId);
-    }
```
*(Validation was encapsulated directly inside the reusable `RolePickerComponent` model-driven validator to make invalid state unrepresentable).*
- **Lesson**: Do not manage role authorization controls with open model defaults; components must decouple state and guard validity at the control boundary.

---

### Incident 3: Supply-Chain In-Base Vulnerability Manifestation in Photon OS Base Images (BUG-HARBOR-03)
- **Context**: Container Packaging & Base Image Distribution (`goharbor/harbor-core`, `harbor-jobservice`, `harbor-portal`).
- **What Was Expected**: Official patch releases (v2.15.5, v2.16.0) must not ship critical/high fixable vulnerabilities in standard system libraries (`curl`, `krb5`, `zlib`).
- **What Actually Happened**: Trivy scans flagged 31–33 unique High/Critical CVEs across container images because base OS image builds lagged behind Photon 5 package repository updates (e.g., `curl` 8.22.0 vs 8.23.0, `zlib` 1.3.2-1 vs 1.3.2-2).
- **Evidence in Repo**: Issue `#24545`, PR `#24551`.
- **Root Cause**: Upstream base layer image pins in Dockerfiles without automated downstream package cache refreshes during patch rebuilds.
- **Remediation Code Diff**:
```dockerfile
# Release maintenance workflow enhancement
# Rebuild triggers base image pull and repository package refresh
FROM photon:5.0
RUN tdnf clean all \
    && tdnf check-update || true \
    && tdnf update -y curl curl-libs krb5 zlib \
    && tdnf clean all
```
- **Lesson**: In immutable container pipelines, security posture requires base image refresh triggers linked directly to vendor package repository updates.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In Go and TypeScript, subtle type coercion and unhandled empty checks cause critical security flaws:
```go
// INVARIANT 1: Disambiguating 0 vs empty in Database Limits
// In Harbor configuration (make/photon/prepare/utils/configs.py & Go DB pools):
default_db_max_open_conns = 0 // In Go database/sql, 0 means UNLIMITED connections!
default_db_max_idle_conns = 2

// A common bug occurs when reading YAML where 0 is treated as falsy:
// Python configs.py:
db_configs.get("max_open_conns") or default_db_max_open_conns
// If max_open_conns is set to 0 to mean "unlimited", standard `or` works,
// but if max_open_conns is 0 to disable idle connections:
idle_conns = db_configs.get("max_idle_conns")
if idle_conns is None:
    idle_conns = default_db_max_idle_conns # MUST use explicit None check, NOT `or`
```

```go
// INVARIANT 2: Standard URL Query Multi-Value Extraction
// url.ParseQuery parses "key=val1&key=val2" into map[string][]string.
// form.Get("principal") returns the FIRST value associated with the key.
principal := form.Get("principal")
// Token check MUST verify length to prevent empty-string bypass
if len(principal) > 0 {
    e.ResourceName = principal
    e.Operator = principal
}
```

### 2. Infinite Loop & Recursion Guards
In Harbor's configuration rendering and certificate directory traversal, infinite recursion over symlinked host directories poses a severe denial-of-service hazard:
```python
# In make/photon/prepare/utils/misc.py & cert.py
from pathlib import Path

def get_realpath(path_str: str) -> Path:
    # INVARIANT: MUST resolve symlinks using realpath to prevent circular directory reference loops
    p = Path(path_str)
    try:
        resolved = p.resolve(strict=True)
        return resolved
    except (RuntimeError, FileNotFoundError):
        # Catches loop in symlink chain: Path.resolve raises RuntimeError on symlink cycle!
        logging.error("Symlink loop detected for path: %s", path_str)
        return p
```

### 3. UI & UX Micro-Mechanics
Modal reset mechanics in Angular when dialogs are toggled:
```typescript
// AddGroupComponent reset invariant
openAddGroupModal(): void {
    this.addGroupOpened = true;
    this.roleId = this.defaultRoleId; // Restores deterministic state
    if (this.currentForm) {
        this.currentForm.reset({
            group_name: '',
            group_type: this.defaultGroupType,
            member_role: this.defaultRoleId
        });
    }
}
// Crucial: Listening to modal close and resetting form controls prevents 
// lingering validation errors or orphaned user input from re-appearing on subsequent opens.
```

### 4. Backend Concurrency & Memory Safety
Time-of-Check to Time-of-Use (TOCTOU) file race guard in certificate management:
```python
# make/photon/prepare/utils/cert.py
def _get_secret(folder, filename, length=16):
    key_file = os.path.join(folder, filename)
    # INVARIANT: Must handle concurrent writes when multiple worker processes spin up
    if os.path.isfile(key_file):
        with open(key_file, 'r') as f:
            key = f.read()
        mark_file(key_file)
        return key
    
    os.makedirs(folder, exist_ok=True)
    key = generate_random_string(length)
    
    # ATOMIC WRITE: Write to temporary file and atomically rename to avoid partial reads
    temp_key_file = f"{key_file}.tmp.{os.getpid()}"
    with open(temp_key_file, 'w') as f:
        f.write(key)
    mark_file(temp_key_file)
    os.replace(temp_key_file, key_file) # Atomic rename replaces target safely
    return key
```

### 5. Defect & Error Prevention ("Galti Pakadna")
Preventing OpenSSL Subprocess Injection & Unhandled Failures:
```python
# make/photon/prepare/utils/cert.py
@stat_decorator
def create_root_cert(subj, key_path="./k.key", cert_path="./cert.crt"):
    # INVARIANT: Executable invoked as discrete argument list, NEVER with shell=True
    # Avoids command injection via `subj`
    rc = subprocess.call(
        ["/usr/bin/openssl", "genrsa", "-traditional", "-out", key_path, "4096"],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.STDOUT

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
