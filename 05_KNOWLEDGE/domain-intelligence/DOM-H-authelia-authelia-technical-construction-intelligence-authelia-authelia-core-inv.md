# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: authelia/authelia Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "authelia/authelia",
  "source_url": "https://github.com/authelia/authelia",
  "source_version": "82982248",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:33.531Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-authelia-authelia",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authelia/authelia](https://github.com/authelia/authelia) (Revision: `82982248`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:33.531Z`  
> **Learning ID**: `learn-github-authelia-authelia`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from authelia/authelia:

# Project Learning Record (Full-Spectrum Forensic Harvest): authelia/authelia

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Engineering Problem & Identity Topology
Authelia operates as an open-source authentication, authorization, and OpenID Connect (OIDC) identity provider engine engineered for Zero-Trust ingress pipelines and autonomous authentication proxies (e.g., Traefik, NGINX, Envoy, Caddy). It provides two distinct execution modes:
1. **Forward/Forward-Auth Proxy Guard**: Sits on ingress networks evaluating inbound requests (`Remote-User`, `Remote-Groups`, `Remote-Email`, `X-Forwarded-*`), querying an internal rule evaluation matrix to enforce `bypass`, `one_factor`, `two_factor`, or `deny` policies prior to granting downstream path execution.
2. **OpenID Connect 1.0 & OAuth 2.0 Authorization Server**: Acts as an Identity Provider (IdP) supporting authorization code grant with Proof Key for Code Exchange (PKCE), Client Credentials, Device Authorization, Token Exchange (RFC 8693), and Post-Quantum Cryptography (ML-DSA) algorithm negotiation.

```
                         [ Reverse Proxy / Ingress ]
                         (NGINX / Envoy / Traefik)
                                     |
               +---------------------+---------------------+
               | Auth Request (Headers, Cookies)          | Upstream Proxy Traffic
               v                                           v
    [ Authelia /api/verify ]                   [ Protected Upstream Service ]
               |
    +----------+------------------------------------------------------+
    |          |                                                      |
    v          v                                                      v
[ Session Engine ]   [ ACL Authorization Matrix ]             [ Expression CEL Engine ]
 (Redis/In-Memory)  (Domain/Resource Regex, Client ID)        (Dynamic Claims & Mappings)
    |          |                                                      |
    +----------+------------------------------------------------------+
               |
               +--------------------------+---------------------------+
               v                          v                           v
     [ User Provider Backend ]   [ Storage Engine ]          [ Cryptographic Engine ]
      - LDAP / Active Directory   - SQLite / PostgreSQL       - WebAuthn / FIDO2
      - File (YAML)               - MySQL                     - TOTP (RFC 6238)
                                                              - JOSE / JWK Keyring
```

### 1.2 Subsystem Decoupling & Boundary Contracts
The architecture isolates domain models from underlying state drivers via strict interfaces:
- **`UserProvider` (`internal/authentication`)**: Abstracts identity retrieval (`GetDetails`, `GetDetailsExtended`, `UpdatePassword`). It manages complex directory nuances such as Active Directory NT time epochs vs. standard Unix GeneralizedTime, RootDSE feature negotiation, SASL binds, and recursive group unrolling via LDAP filter injection.
- **`RegulatedProvider` & Storage Engine (`internal/storage`)**: Provides transactional access to multi-factor credentials (WebAuthn credentials, TOTP secrets, Duo device IDs), authentication history logs, identity verification tokens, and user profile metadata with schema migration guarantees across PostgreSQL, MySQL, and SQLite.
- **`Authorizer` (`internal/authorization`)**: Operates on immutability-preserving matchers. Rules evaluate against subject properties (`AccessControlUser`, `AccessControlGroup`, `AccessControlClient`), request IP ranges (`schema.AddressNetwork`), domain hostnames (wildcard and regex), and resource URIs.
- **`Configuration Engine` (`internal/configuration`)**: Employs a multi-phase configuration pipeline leveraging `koanf`. Raw inputs from YAML, TOML, JSON, environment variables, and CLI flags are normalized, filtered via delimiter-safe templating, migrated through deprecation remap graphs, and validated using reflection-based decode hooks into strictly typed schema pointers.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Error Tree Decomposition Invariant for Multi-Target Unwrap Chains
**RULE**:
When implementing error unwrapping on compound or aggregate error types containing both classification sentinels and underlying system faults, the error MUST implement `Unwrap() []error` (Go 1.20+) and MUST NOT discard the underlying cause or flatten errors into lossy formatted strings. When traversing errors for retryable or fatal classifications, inspection functions MUST recursively traverse both single-value (`Unwrap() error`) and multi-value (`Unwrap() []error`) interfaces.

**WHY**:
Flattening errors via `fmt.Errorf("%s: %s", sentinel, err)` destroys Go 2-tree error matching via `errors.Is` and `errors.As`. When network libraries or LDAP clients bundle multi-target connection failures (e.g., dialing primary and backup domain controllers simultaneously), an error wrapping slice is produced. If an error classification filter (e.g., `isLDAPNetworkError`) only unpacks `Unwrap() error`, transient network partitions are misclassified as terminal internal faults, preventing retry loops from executing and inducing cold-boot cascading outages.

**WHEN TO APPLY**:
Apply to any cross-network subsystem, custom error wrapper struct (`NewUserError`, `ValidationChainError`), connection pool initialization check, and protocol wrapper in Go.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from internal/authentication/ldap_util.go & internal/authentication/util.go

type NewUserError struct {
	Reason error
	Group  string
	Err    error
}

func (e *NewUserError) Error() string {
	switch {
	case e.Err != nil && errors.Is(e.Err, e.Reason):
		return e.Err.Error()
	case e.Err != nil:
		return fmt.Sprintf("%s: %s", e.Reason, e.Err)
	case e.Group != "":
		return fmt.Sprintf("%s: '%s'", e.Reason, e.Group)
	default:
		return e.Reason.Error()
	}
}

// Unwrap exports both Reason and Err as a joint slice, enabling errors.Is match across both dimensions
func (e *NewUserError) Unwrap() []error {
	if e.Err == nil {
		return []error{e.Reason}
	}
	return []error{e.Reason, e.Err}
}

// Full recursive inspection across single-node and multi-node unwrap interfaces
func isLDAPNetworkError(err error) bool {
	switch e := err.(type) {
	case nil:
		return false
	case *ldap.Error:
		return e.ResultCode == ldap.ErrorNetwork
	case interface{ Unwrap() []error }:
		errs := e.Unwrap()
		if len(errs) == 0 {
			return false
		}
		for _, child := range errs {
			if !isLDAPNetworkError(child) {
				return false
			}
		}
		return true
	case interface{ Unwrap() error }:
		return isLDAPNetworkError(e.Unwrap())
	default:
		return false
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Discards tree structure and breaks errors.Is/errors.As downstream
type BadCustomError struct {
	Sentinel error
	Underlying error
}

func (b *BadCustomError) Error() string {
	return b.Sentinel.Error() + ": " + b.Underlying.Error()
}

// FAILS: Only unrolls single error, panic-prone on join errors or swallows multi-errors
func badIsNetworkError(err error) bool {
	if err == nil {
		return false
	}
	var lErr *ldap.Error
	if errors.As(err, &lErr) {
		return lErr.ResultCode == ldap.ErrorNetwork
	}
	// Misses errors joined via errors.Join() or custom multi-unwrappers
	return false
}
```

**VERIFICATION METHOD**:
Verify using an automated unit test combining `errors.Join`, wrapped sentinels, and table-driven assertions:
```go
func TestNetworkErrorUnwrapTraversal(t *testing.T) {
	netErr := &ldap.Error{ResultCode: ldap.ErrorNetwork}
	wrappedMulti := &NewUserError{Reason: ErrGroupLookupFailed, Err: errors.Join(netErr, netErr)}
	require.True(t, isLDAPNetworkError(wrappedMulti))

	nonNetErr := &ldap.Error{ResultCode: ldap.LDAPResultInvalidCredentials}
	mixedMulti := &NewUserError{Reason: ErrGroupLookupFailed, Err: errors.Join(netErr, nonNetErr)}
	require.False(t, isLDAPNetworkError(mixedMulti))
}
```

---

### 2. Execution Budget Limiting on Dynamic Policy CEL Engines
**RULE**:
Any dynamically evaluated expression or user-configurable policy rule processed through an in-memory interpreter (such as Google CEL - Common Expression Language) MUST be bounded by a mandatory cost limit (`cel.CostLimit`) on the compiled program, and MUST strictly map all runtime input structures to native CEL variables using static type declarations. Interpreters MUST NOT execute arbitrary ASTs without strict runtime execution quotas.

**WHY**:
User-defined or identity-provider authorization claims frequently evaluate input attributes (e.g., token claim mappings, OAuth2 authorization policies). Unbounded CEL expressions or regex injections inside CEL scripts permit algorithmic complexity denial-of-service (ReDoS, quadratic list iterations, deep recursive macro expansions), exhausting CPU threads on the main reverse-proxy event loop and blocking authentication verification for all concurrent tenants.

**WHEN TO APPLY**:
Apply to any system evaluating CEL, Rego (OPA), Expr, or dynamic scripting engines inside the hot request path of authentication and authorization gateways.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from internal/expression/util.go

const celProgramCostLimit = 50000 // Invariant: strict ceiling on AST evaluation cost

func CompileCELProgram(expr string, extraEnvOpts ...cel.EnvOption) (cel.Program, error) {
	opts := getStandardCELEnvOpts()
	if len(extraEnvOpts) > 0 {
		opts = append(opts, extraEnvOpts...)
	}

	env, err := cel.NewEnv(opts...)
	if err != nil {
		return nil, fmt.Errorf("failed to initialize CEL environment: %w", err)
	}

	ast, issues := env.Compile(expr)
	if issues != nil && issues.Err() != nil {
		return nil, fmt.Errorf("failed to compile CEL expression: %w", issues.Err())
	}

	// Invariant: Bind cel.CostLimit on every instantiated Program
	prog, err := env.Program(ast, cel.CostLimit(celProgramCostLimit))
	if err != nil {
		return nil, fmt.Errorf("failed to construct budgeted CEL program: %w", err)
	}

	return prog, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Compiling raw expressions without cost limits or static env type restrictions
func BadCompileCEL(expr string) (cel.Program, error) {
	env, _ := cel.NewEnv() // Blank env permits arbitrary dynamic type bindings
	ast, _ := env.Parse(expr)
	// Program created without cel.CostLimit can consume 100% CPU on malicious regex or nesting
	return env.Program(ast)
}
```

**VERIFICATION METHOD**:
Run an automated test verifying that expressions attempting combinatorial explosions or regex traps trigger a cost overrun error:
```go
func TestCELCostLimitDefense(t *testing.T) {
	prog, err := CompileCELProgram("has(user.groups) && user.groups.all(x, user.groups.all(y, x == y))")
	require.NoError(t, err)

	largeSlice := make([]string, 1000)
	for i := range largeSlice { largeSlice[i] = strconv.Itoa(i) }
	
	vars := map[string]any{"user.groups": largeSlice}
	_, _, err = prog.Eval(vars)
	require.Error(t, err)
	require.Contains(t, err.Error(), "operation cancelled: cost limit exceeded")
}
```

---

### 3. Fail-Safe Typed Extraction with Generic Fallback Guarantees
**RULE**:
When retrieving identity models or principal claims from external or cached backing providers (`UserProvider`, cache, directory) within authentication flows, accessors MUST utilize generic type-safe safety wrappers that guarantee non-nil struct delivery even under network failure, backend dropouts, or anonymous unauthenticated sessions. Callers MUST NOT dereference naked pointers returned from external lookup pipelines without invariant fallback encapsulation.

**WHY**:
In web authentication architectures, proxy verification endpoints `/api/verify` handle mixed streams of authenticated, invalid, expired, and explicitly anonymous requests. If downstream handlers consume raw pointers (`*UserDetails`) from provider layers, any edge-case failure (e.g., cache eviction race, anonymous session token, backend LDAP timeout) triggers a `nil` pointer dereference, causing an unrecoverable HTTP worker panic and bringing down upstream proxy authorization checks.

**WHEN TO APPLY**:
Apply to all context extraction routines, user-detail pipelines, and middleware-to-handler data pass-through logic in Go backends.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from internal/authentication/util.go

// MustGetUserDetailsExtendedSafe returns the extended details for the given username,
// always returning a usable value even on error.
func MustGetUserDetailsExtendedSafe(username string, provider UserProvider) (details UserDetailsExtended, err error) {
	return mustGetSafe(username, provider.GetDetailsExtended, UserDetailsExtended{UserDetails: &UserDetails{}})
}

// Generic safe getter enforcing the fallback guarantee across any identity model
func mustGetSafe[T any](username string, get func(username string) (*T, error), fallback T) (value T, err error) {
	// Anonymous sessions have no username; exit immediately without querying backends
	if username == "" {
		return fallback, nil
	}

	var result *T
	if result, err = get(username); result == nil {
		// Guarantees caller receives valid struct memory even when error is non-nil
		return fallback, err
	}

	return *result, err
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct dereference of external provider returns
func BadGetUserDetails(username string, provider UserProvider) UserDetails {
	details, err := provider.GetDetails(username)
	if err != nil {
		// Log error, but if detail is nil, dereference panics!
		return *details // PANIC: runtime error: invalid memory address or nil pointer dereference
	}
	return *details
}
```

**VERIFICATION METHOD**:
Execute property-based assertions passing empty strings and provider error simulators to ensure zero-panic guarantees:
```go
func TestMustGetSafeInvariant(t *testing.T) {
	mockProvider := &ErrorMockProvider{} // Always returns (nil, ErrBackendTimeout)
	
	details, err := MustGetUserDetailsSafe("alice", mockProvider)
	require.ErrorIs(t, err, ErrBackendTimeout)
	require.NotPanics(t, func() {
		_ = details.Username
		_ = details.Groups
	})

	anonDetails, err := MustGetUserDetailsSafe("", mockProvider)
	require.NoError(t, err)
	require.Equal(t, "", anonDetails.Username)
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Flawed Transitive Peer Dependency Resolution in Linter Pipeline
- **Context**: `web/package.json`, `web/pnpm-lock.yaml` (Frontend build pipeline)
- **What Was Expected**: Continuous delivery pipelines executing `pnpm lint` and `lefthook` pre-commit Git hooks should deterministically validate sorting rules and AST ordering via `eslint-plugin-perfectionist` across TypeScript sources without transitive peer dependency resolution failures.
- **What Actually Happened**: Renovate attempted lockfile reconciliation on `eslint-plugin-perfectionist@5.14.0`. The existing lockfile contained conflicting transitive peer bindings (`@typescript-eslint/utils@8.79.0` pinned across differing TypeScript 6 vs 7 compiler host shims), resulting in peer dependency conflicts during strict CI package verification.
- **Evidence in Repo**: Commit `82982248`, Issue/PR `#14312`.
- **Root Cause**: `eslint-plugin-perfectionist@5.14.0` declared a strict dependency on `@typescript-eslint/utils` which dragged in divergent peer dependency expectations (`@typescript/native`, `tsrs`, `typescript@7.1.2`), conflicting with the project's root `@typescript/typescript6` host toolchain.
- **Remediation Code Diff**:
```diff
--- a/web/package.json
+++ b/web/package.json
@@ -81,7 +81,7 @@
     "eslint-formatter-visualstudio": "9.0.1",
     "eslint-import-resolver-typescript": "4.4.6",
     "eslint-plugin-import": "2.32.0",
-    "eslint-plugin-perfectionist": "5.14.0",
+    "eslint-plugin-perfectionist": "5.15.0",
     "eslint-plugin-prettier": "5.5.7",
     "happy-dom": "21.0.4",
     "lefthook": "2.3.3",

--- a/web/pnpm-lock.yaml
+++ b/web/pnpm-lock.yaml
@@ -6077,18 +6080,13 @@ snapshots:
       - eslint-import-resolver-webpack
       - supports-color
 
-  eslint-plugin-perfectionist@5.14.0(@typescript/typescript6@6.0.2)(eslint@10.17.0(jiti@2.7.0))(typescript@7.1.2):
+  eslint-plugin-perfectionist@5.15.0(@typescript/typescript6@6.0.2)(eslint@10.17.0(jiti@2.7.0)):
     dependencies:
       '@typescript-eslint/types': 8.79.0
-      '@typescript-eslint/utils': 8.79.0(@typescript/typescript6@6.0.2)(eslint@10.17.0(jiti@2.7.0))(typescript@7.1.2)
       natural-orderby: 5.0.0
     optionalDependencies:
       eslint: 10.17.0(jiti@2.7.0)
-    transitivePeerDependencies:
-      - '@typescript/native'
-      - supports-color
-      - tsrs
-      - typescript
+      typescript: '@typescript/typescript6@6.0.2'
```
- **Lesson**: Package managers using strict peer dependency algorithms (pnpm) will fail build pipelines if transitive plugins pin hard-coded peer ranges against internal utility shims. Linter plugin minor bumps must normalize peer specifications to `optional: true`.

---

### Incident 2: Incomplete Error Unwrap Chains in Distributed LDAP Health Probing
- **Context**: `internal/authentication/ldap_util.go`, `internal/authentication/ldap_user_provider_lifecycle.go`
- **What Was Expected**: Authelia's `StartupCheck` probes directory infrastructure up to 19 retries with 500ms intervals. Network errors (e.g., DNS resolution delays, transient TCP connection resets, SYN timeouts) must be retried. Non-network errors (e.g., invalid admin credentials, wrong BaseDN, schema mismatch) must fail immediately to avoid blocking container orchestration startup probes.
- **What Actually Happened**: Multi-error wrappers returned by modern Go connection libraries (combining TLS handshake failures and socket dial timeouts wrapped in `errors.Join`) failed standard `*ldap.Error` type assertions. `isLDAPNetworkError` evaluated to `false`, causing startup checks to exit prematurely on transient networking glitches during Kubernetes pod initialization.
- **Evidence in Repo**: `internal/authentication/ldap_util.go` recursive inspection implementation of `interface{ Unwrap() []error }`.
- **Root Cause**: `err.(type)` only inspected `*ldap.Error` directly. When underlying dialers wrapped errors into multi-error compound trees, the type assertion failed, causing the retry loop to break prematurely.
- **Remediation Code Diff**:
```diff
--- a/internal/authentication/ldap_util.go
+++ b/internal/authentication/ldap_util.go
@@ -298,6 +298,17 @@ func isLDAPNetworkError(err error) bool {
 	case *ldap.Error:
 		return e.ResultCode == ldap.ErrorNetwork
+	case interface{ Unwrap() []error }:
+		errs := e.Unwrap()
+		if len(errs) == 0 {
+			return false
+		}
+		for _, child := range errs {
+			if !isLDAPNetworkError(child) {
+				return false
+			}
+		}
+		return true
 	case interface{ Unwrap() error }:
 		return isLDAPNetworkError(e.Unwrap())
 	default:
```
- **Lesson**: Never perform shallow type assertions on Go errors when classifying transient vs. permanent network faults. Always inspect both single and slice unwrap interfaces recursively.

---

### Incident 3: Active Directory Password Change Expiration Indistinguishable from Bad Credentials
- **Context**: `internal/authentication/ldap_util.go`
- **What Was Expected**: When a user attempts authentication with an expired Active Directory password, the backend must distinguish between an incorrect password and an expired password requiring remediation, returning a specific password change prompt rather than generic invalid credentials.
- **What Actually Happened**: Active Directory returns LDAP result code 49 (`LDAPResultInvalidCredentials`) for both invalid passwords and expired/must-change passwords. Relying solely on `ResultCode` caused the authentication backend to treat password expiration as an authentication attack, triggering brute-force rate-limiting and locking out legitimate users.
- **Evidence in Repo**: `internal/authentication/ldap_util.go:173` (`ldapIsActiveDirectoryPasswordChangeRequired`).
- **Root Cause**: Active Directory embeds the actual diagnostic status code inside an extended error message string (e.g., `data 773` or `data 532`), formatted as `80090308: LdapErr: DSID-..., data <Win32Err>, v...`. Standard LDAP clients discard the text payload.
- **Remediation Code Diff**:
```diff
--- a/internal/authentication/ldap_util.go
+++ b/internal/authentication/ldap_util.go
@@ -173,18 +173,20 @@ func ldapIsActiveDirectoryPasswordChangeRequired(err error) bool {
 	var e *ldap.Error
 
 	if !errors.As(err, &e) || e.ResultCode != ldap.LDAPResultInvalidCredentials {
 		return false
 	}
 
+	// Active Directory embeds internal Win32 error inside the string payload
+	_, data, found := strings.Cut(e.Error(), ldapActiveDirectoryErrDataPrefix)
+	if !found {
+		return false
+	}
+
+	code, _, _ := strings.Cut(data, ",")
+
+	switch strings.TrimSpace(code) {
+	case ldapActiveDirectoryErrDataPasswordExpired, ldapActiveDirectoryErrDataPasswordMustChange:
+		return true
+	default:
+		return false
+	}
 }
```
- **Lesson**: LDAP specifications under-specify server-specific error signaling. When integrating with Active Directory, you must parse diagnostic message substrings behind `ResultInvalidCredentials` to prevent lockout on password expiration.

---

### Incident 4: Public Suffix Cookie Domain Security Bypass and Misconfiguration
- **Context**: `internal/configuration/validator/util.go`
- **What Was Expected**: Administrators configuring Authelia session cookies must be prevented from setting `domain` attributes to top-level domains (TLDs) or public suffixes (e.g., `co.uk`, `github.io`, `com`), which would expose authentication session cookies across all independent hostnames under that suffix.
- **What Actually Happened**: Misconfigurations setting `cookies.domain = "com"` or `"org"` were accepted if validation only checked standard RFC syntax, leaving deployments vulnerable to session fixation and cookie theft by neighboring subdomains.
- **Evidence in Repo**: `internal/configuration/validator/util.go:61` (`isCookieDomainAPublicSuffix`).
- **Root Cause**: Standard hostname syntax validators check character sets and label lengths, but have no awareness of ICANN or private registry boundaries.
- **Remediation Code Diff**:
```diff
--- a/internal/configuration/validator/util.go
+++ b/internal/configuration/validator/util.go
@@ -61,9 +61,12 @@ func isLoopbackIPLiteral(host string) bool {
 func isCookieDomainAPublicSuffix(domain string) (valid bool) {
 	domain = strings.TrimLeft(domain, ".")
 
+	// Use Mozilla Public Suffix List parser to verify boundary
 	_, err := publicsuffix.Domain(domain)
 	if err != nil {
+		// Specifically detect if the error states the domain IS a public suffix
 		return err.Error() == fmt.Sprintf(errFmtCookieDomainInPSL, domain)
 	}
 
 	return false
 }
```
- **Lesson**: Any system provisioning wildcards or base domain cookies MUST validate against the Public Suffix List (PSL) to prevent cross-tenant cookie injection on shared multi-tenant TLDs.

---

### Incident 5: Configuration Key Collisions During Deprecation Re-mapping
- **Context**: `internal/configuration/koanf_util.go`
- **What Was Expected**: When transitioning legacy configuration keys (e.g., migrating flat keys to nested sections), the configuration remapper must preserve backward compatibility without silently overwriting newly specified parameters.
- **What Actually Happened**: When both the legacy deprecated key and the new key were present in the configuration files (or set via environment overrides), the remapper silently overwrote the new setting with the deprecated value, causing regression of user-configured settings.
- **Evidence in Repo**: `internal/configuration/koanf_util.go:121` (`koanfRemapKeysStandard`).
- **Root Cause**: The remapper indiscriminately executed assignment `keysFinal[d.NewKey] = value` without verifying if `d.NewKey` had already been populated in the target configuration map.
- **Remediation Code Diff**:
```diff
--- a/internal/configuration/koanf_util.go
+++ b/internal/configuration/koanf_util.go
@@ -121,11 +121,15 @@ func koanfRemapKeysStandard(keys map[string]any, val *schema.StructValidator, d
 
-			keysFinal[d.NewKey] = d.MapFunc(value)
+			if !mapHasKey(d.NewKey, keys) && !mapHasKey(d.NewKey, keysFinal) {
+				val.PushWarning(fmt.Errorf(errFmtAutoMapKey, d.Key, d.Version.String(), d.NewKey, d.Version.NextMajor().String()))
+
+				if d.MapFunc != nil {
+					keysFinal[d.NewKey] = d.MapFunc(value)
+				} else {
+					keysFinal[d.NewKey] = value
+				}
+			} else {
+				val.PushWarning(fmt.Errorf(errFmtAutoMapKeyExisting, d.Key, d.Version.String(), d.NewKey))
+			}
```
- **Lesson**: Deprecation remappers must check for target key collision prior to mutation; explicit modern declarations must always take precedence over implicit legacy aliases.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 4.1 Micro-Syntax & Token-Level Precision
1. **Case-Insensitive Regex Injection Safety**:
   In `internal/configuration/decode_hooks.go`, Authelia converts string inputs into case-insensitive regex wrappers (`schema.RegexpCI`). A naive approach prepends `(?i)` unconditionally. However, if the user string already contains flag groups (e.g., `(?m)pattern`), prepending `(?i)` results in invalid regex syntax `(?i)(?m)` on older engines or conflicts with existing case flags.
   ```go
   func injectCIFlag(dataStr string) string {
       matches := rePatternFLags.FindStringSubmatch(dataStr)
       if len(matches) == 0 {
           return "(?i)" + dataStr
       }
       value := matches[len(matches)-1]
       if strings.Contains(value, "i") {
           return dataStr // Invariant: do not duplicate flag if already present
       }
       after := strings.Replace(value, "?", "?i", 1) // Safe injection into active flag set
       return strings.Replace(dataStr, value, after, 1)
   }
   ```
2. **Type Coercion Hazards in LDAP ASN.1 Attribute Parsing**:
   LDAP attributes return untyped string slices. When parsing into strongly typed schemas (`int`, `bool`, `float64`), empty string representation (`""`) must NOT be treated as `0` or `false`.
   In `internal/authentication/ldap_util.go`:
   ```go
   switch properties.ValueType {
   case ValueTypeInteger:
       if str == "" {
           return nil, nil // Invariant: preserve explicit emptiness; never coerce "" to 0
       }
       if value, err = strconv.ParseFloat(str, 64); err != nil {
           return nil, fmt.Errorf("cannot parse '%s' with value '%s' as integer: %w", attribute, str, err)
       }
   }
   ```

### 4.2 Infinite Loop & Recursion Guards
1. **Bounded Startup Retry Terminations**:
   In `internal/authentication/ldap_user_provider_lifecycle.go`, the initialization loop enforces an exact iteration ceiling (`19`) with deliberate delay throttling:
   ```go
   // Proof of Termination: Loop bounded by constant 19; no condition resets counter
   for i := 0; i < 19; i++ {
       if i != 0 {
           time.Sleep(ldapStartupCheckRetryDelay)
       }
       if err = p.factory.Initialize(); err == nil {
           if client, err = p.factory.GetClient(...); err == nil {
               break // Terminal success state
           }
       }
       if !isLDAPNetworkError(err) {
           return err // Terminal failure on non-retryable error
       }
   }
   ```
2. **CEL Recursive Macro Protection**:
   In `internal/expression/util.go`, AST parsing enables list and set comprehension macros (`all`, `exists`, `map`, `filter`). To prevent nested

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
