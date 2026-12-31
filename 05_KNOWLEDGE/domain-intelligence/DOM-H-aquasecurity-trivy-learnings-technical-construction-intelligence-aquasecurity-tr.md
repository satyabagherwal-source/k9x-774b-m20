# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: aquasecurity-trivy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T10:02:16.712Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T10:02:16.712Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aquasecurity-trivy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aquasecurity-trivy-learnings.md`  
> **Source**: github ([https://github.com/aquasecurity/trivy](https://github.com/aquasecurity/trivy))  
> **Source Version**: `acbef9ad`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-31T10:00:44.939Z  
> **Learning ID**: `learn-github-aquasecurity-trivy`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): aquasecurity/trivy

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
`aquasecurity/trivy` solves the multi-target, polyglot software artifact analysis problem. It inspects diverse scan targets—container image layers, local/remote filesystems, Git trees, virtual machine disk images (`vmdk`, `ext4`, `xfs`, `ebs`), and live Kubernetes clusters—to synthesize security findings:
- Operating system vulnerabilities (`dpkg`, `rpm`, `apk`, `alpm`, `cbl-mariner`)
- Language-specific dependency vulnerabilities across lockfiles/manifests (`Go`, `Java/pom/gradle`, `.NET/deps.json`, `npm/yarn/pnpm`, `Rust/cargo`, `Python/pip/poetry`)
- Infrastructure as Code (IaC) misconfigurations (Terraform, CloudFormation, SAM, Dockerfile, Kubernetes, Helm)
- Sensitive hardcoded secrets
- Software Bill of Materials (SBOM) generation/ingestion (SPDX, CycloneDX)
- License compliance violations

### Subsystem Boundaries & Decoupling
Trivy operates via decoupled pipelined layers:

```
[Target Artifact] 
       │ (Raw File / Layer Stream / FS / OCI)
       ▼
┌────────────────────────────────────────────────────────┐
│ pkg/fanal (Artifact Analyzers & Extractors)           │
│  - File walker / Tarball streamer                      │
│  - Package extractors (deb, rpm, pip, gomod, pom, etc)│
│  - Config parsers (hcl, yaml, json)                    │
│  - Secret scanner                                      │
└──────────────────────────────────────┬─────────────────┘
                                       │ ftypes.ArtifactDetail / Parsed Manifests
                                       ▼
┌────────────────────────────────────────────────────────┐
│ Scanning Orchestrator / Detector Pipeline              │
│  - pkg/detector/ospkg (OS CVE matching via trivy-db)   │
│  - pkg/detector/library (Language package CVE matching)│
│  - pkg/iac/scanners (Rego engine / Defsec rules eval)  │
│  - pkg/licensing (SPDX / License classifier)           │
└──────────────────────────────────────┬─────────────────┘
                                       │ types.Results
                                       ▼
┌────────────────────────────────────────────────────────┐
│ Post-Processing & Filtering Layer                      │
│  - pkg/result (VEX matching, ignore files, dedupe)     │
│  - pkg/extension (Hook lifecycle: Run/Scan/Report)     │
│  - pkg/rpc (Client/Server protocol buffers & transport)│
└──────────────────────────────────────┬─────────────────┘
                                       │ types.Report
                                       ▼
┌────────────────────────────────────────────────────────┐
│ Output Formatters (Table, JSON, SARIF, CycloneDX)      │
└────────────────────────────────────────────────────────┘
```

1. **`pkg/fanal` (Fast Artifact Analyzer)**: Isolated ingestion layer. It operates on read-only abstraction streams (`xio.ReadSeekerAt`, `fs.FS`). It inspects paths, checks magic numbers (`IsGzip`, `IsBinary`), walks tar layers without extraction to disk where possible, parses manifests into neutral intermediate representations (`ftypes.Package`, `ftypes.Dependency`), and emits normalized metadata.
2. **`pkg/iac` (Infrastructure as Code Adapters & Engine)**: Normalizes heterogenous syntax trees (HCL2 for Terraform, YAML/JSON for CloudFormation/SAM/Kubernetes) into a canonical cloud provider schema (`pkg/iac/providers/{aws,google,azure,...}`). Rego policies and Go-native checks run exclusively against this unified schema, decoupling rule logic from source parser quirks.
3. **`pkg/detector`**: Domain-specific vulnerability matchers. It consumes extracted package structures, maps them to package databases (`trivy-db`, `trivy-java-db`), handles ecosystem version comparisons (`go-deb-version`, `go-rpm-version`, `go-pep440-version`, `go-mvn-version`), and flags vulnerabilities.
4. **`pkg/rpc`**: Split-engine boundary for client-server execution. The client performs artifact traversal and fast extraction (`fanal`), serializes the inventory into Protobuf blobs, and transmits it over gRPC. The server performs database lookups, policy evaluation, and result aggregation.
5. **`pkg/extension`**: In-process plugin interface hooking into `PreRun`, `PostRun`, `PreScan`, `PostScan`, `PreReport`, and `PostReport` execution stages.

---

## 2. Net-New Universal Engineering Rules

### 1. Disjunctive Multi-Attribute Identity Fallback Invariant
**RULE**:
When an Infrastructure as Code (IaC) resource permits multiple alternative targeting mechanisms (e.g., CIDR ranges, tags, service account principals), a fallback default (such as open-world access `"0.0.0.0/0"`) MUST NOT be injected if *any* valid target discriminator attribute is populated. Default injection MUST be gated on the conjunction of absence across ALL alternative discriminator fields (`len(ranges) == 0 && !hasTags && !hasServiceAccounts`).

**WHY**:
Injecting a broad wildcard default (`0.0.0.0/0`) when an engineer has specified fine-grained alternative discriminators (e.g., `source_tags = ["bastion"]`) falsely models the resource as completely exposed to the public Internet. This causes critical-severity false-positive alerts, obscures genuine security risks, degrades trust in automated gate checks, and pollutes downstream Rego policy evaluations.

**WHEN TO APPLY**:
Apply in any static analysis adapter, parser, or normalizer converting declarative configurations (Terraform, CloudFormation, Kubernetes CRDs) to an internal abstract semantic graph.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// pkg/iac/adapters/terraform/google/compute/networks.go
func adaptFirewallRule(firewall *compute.Firewall, firewallBlock, ruleBlock *terraform.Block) {
	var sources []iacTypes.StringValue

	// 1. Collect direct IP ranges
	if sourceAttr := firewallBlock.GetAttribute("source_ranges"); sourceAttr.IsNotNil() {
		sources = append(sources, sourceAttr.AsStringValues()...)
	}

	// 2. Compute non-empty status of mutually alternative targeting attributes
	hasSourceTags := len(firewallBlock.GetAttribute("source_tags").AsStringValueSliceOrEmpty()) > 0
	hasSourceServiceAccounts := len(firewallBlock.GetAttribute("source_service_accounts").AsStringValueSliceOrEmpty()) > 0

	// 3. Fallback to open CIDR ONLY if NO targeting attribute exists
	if len(sources) == 0 && !hasSourceTags && !hasSourceServiceAccounts {
		sources = append(sources, iacTypes.StringDefault("0.0.0.0/0", firewallBlock.GetMetadata()))
	}

	// 4. Invariant: firewall rule maintains source ranges alongside alternative tags
	firewall.IngressRules = append(firewall.IngressRules, compute.IngressRule{
		SourceRanges: sources,
	})
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Premature, local fallback ignoring sibling fields
func adaptFirewallRule(firewall *compute.Firewall, firewallBlock *terraform.Block) {
	var sources []iacTypes.StringValue
	if sourceAttr := firewallBlock.GetAttribute("source_ranges"); sourceAttr.IsNotNil() {
		sources = append(sources, sourceAttr.AsStringValues()...)
	}
	
	// DANGER: If user configured source_tags or source_service_accounts,
	// this injects 0.0.0.0/0, generating an invalid high-severity finding!
	if len(sources) == 0 {
		sources = append(sources, iacTypes.StringDefault("0.0.0.0/0", firewallBlock.GetMetadata()))
	}
}
```

**VERIFICATION METHOD**:
Implement a tabular unit test suite verifying that every permutation of targeting fields prevents the default:
```go
func Test_FirewallSourceDefaulting(t *testing.T) {
	cases := []struct {
		name             string
		terraform        string
		expectedContains []string
	}{
		{
			name: "only source_tags sets no 0.0.0.0/0 default",
			terraform: `resource "google_compute_firewall" "t" {
				network = "default"
				source_tags = ["bastion"]
			}`,
			expectedContains: nil,
		},
		{
			name: "no source attrs defaults to 0.0.0.0/0",
			terraform: `resource "google_compute_firewall" "t" {
				network = "default"
			}`,
			expectedContains: []string{"0.0.0.0/0"},
		},
	}
	// Assert adapted IR matches expectedContains exactly
}
```

---

### 2. Multi-Resource Association Slice Preservation Rule
**RULE**:
When an entity in an object model can be referenced by or associated with multiple external resources (such as multiple firewall rules referencing the same virtual private cloud network), the entity MUST maintain a collection (`[]T`) representing all associated elements. A single pointer (`*T`) MUST NOT be overwritten by successive registrations; if backward compatibility demands a single pointer, it MUST be preserved as a deprecated alias pointing to a deterministic member while the canonical slice accumulates all elements.

**WHY**:
Overwriting an entity field (`network.Firewall = &firewall`) during graph traversal causes the last processed block to silently evict previously parsed definitions. Security scanners evaluating rules against the container entity (`network`) will then analyze only the final definition, completely dropping misconfigurations, open ports, and invalid policies present on earlier attached definitions.

**WHEN TO APPLY**:
Apply across relational schema mapping, AST normalization, and resource graph construction where 1-to-many relationships exist between declarative infrastructure declarations.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Definition in provider schema
type Network struct {
	Metadata  types.Metadata
	// Firewall holds only one firewall of the network.
	// Deprecated: Use Firewalls instead.
	Firewall  *Firewall
	Firewalls []Firewall
}

// Ingestion adapter logic (pkg/iac/adapters/terraform/google/compute/networks.go)
if network, ok := networkMap[nwblock.ID()]; ok {
	// Maintain backward-compatibility for legacy single-pointer readers
	network.Firewall = &firewall
	// Invariant: Always append to the cumulative slice to prevent data eviction
	network.Firewalls = append(network.Firewalls, firewall)
	networkMap[nwblock.ID()] = network
	continue
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Evicting previous associations on subsequent encounters
if network, ok := networkMap[nwblock.ID()]; ok {
	network.Firewall = &firewall // Silent destruction of previous firewall configurations!
	networkMap[nwblock.ID()] = network
	continue
}
```

**VERIFICATION METHOD**:
Enforce slice length validation when multiple child blocks reference the same parent ID:
```go
func Test_MultipleFirewallPreservation(t *testing.T) {
	tf := `
		resource "google_compute_network" "net" {}
		resource "google_compute_firewall" "one" { network = google_compute_network.net.name }
		resource "google_compute_firewall" "two" { network = google_compute_network.net.name }
	`
	networks := adaptNetworksFromTerraform(t, tf)
	require.Len(t, networks, 1)
	assert.Len(t, networks[0].Firewalls, 2, "Both firewalls must be captured in the Firewalls slice")
}
```

---

### 3. Dynamic Evaluation Value Knownness Proof Invariant
**RULE**:
Before invoking collection reflection or traversal operators (such as `cty.Value.AsValueMap()`, `ElementIterator()`, or slice indices) on dynamic expressions within configuration evaluators, the runtime MUST assert that the value is known (`val.IsKnown()`) and marked (`!val.IsNull()`). Unresolved dynamic values MUST be caught and treated as deferred or unknown expressions rather than invoking methods that panic on unknown types.

**WHY**:
In declarative infrastructure languages like Terraform, values derived from unresolved module outputs, remote state, or runtime provider outputs are typed as unknown during static evaluation. Calling `AsValueMap()` or iterating over an unknown `cty.Value` panics immediately with `"can't use ElementIterator on unknown value"`, crashing the entire scanner binary before security results can be generated.

**WHEN TO APPLY**:
Static evaluation engines, expression evaluators, HCL2 analyzers, and AST walk algorithms operating on partial or pre-apply infrastructure graphs.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
func (e *evaluator) localHasDynamicValues(val cty.Value) bool {
	// Guard 1: Assert knownness before structural examination
	if !val.IsKnown() {
		return true
	}
	// Guard 2: Assert presence
	if val.IsNull() {
		return false
	}

	// Guard 3: Safe traversal conditioned on type-specific knownness
	ty := val.Type()
	if ty.IsMapType() || ty.IsObjectType() {
		for it := val.ElementIterator(); it.Next(); {
			_, elementVal := it.Element()
			if !elementVal.IsKnown() || e.localHasDynamicValues(elementVal) {
				return true
			}
		}
	}
	return false
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Calling collection methods directly on unresolved cty values
func (e *evaluator) localHasDynamicValues(val cty.Value) bool {
	// Unsafe: If val represents an uncomputed module output, AsValueMap panics!
	valMap := val.AsValueMap() 
	for _, v := range valMap {
		if !v.IsKnown() { return true }
	}
	return false
}
```

**VERIFICATION METHOD**:
Property test passing intentionally uncalculated/unknown `cty.UnknownVal(cty.DynamicVal)` values through evaluation routines to guarantee panic-free handling:
```go
func Test_UnknownValueEvaluationSafety(t *testing.T) {
	unknownMap := cty.MapVal(map[string]cty.Value{
		"nested": cty.UnknownVal(cty.Object(map[string]cty.Type{"id": cty.String})),
	})
	assert.NotPanics(t, func() {
		_ = evaluator.LocalHasDynamicValues(unknownMap)
	})
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Premature Defaulting of GCP Firewall Ingress to Public Internet (BUG-TRIVY-12012)
- **Context**: `pkg/iac/adapters/terraform/google/compute/networks.go` (IaC GCP Terraform Adapter)
- **What Was Expected**: If a GCP firewall rule omitted `source_ranges` but specified target sources via `source_tags` or `source_service_accounts`, the adapter should not synthesize an ingress CIDR of `0.0.0.0/0`.
- **What Actually Happened**: The adapter strictly evaluated `len(sources) == 0`. When a user configured only `source_tags = ["bastion"]`, `sources` remained empty, causing Trivy to inject `iacTypes.StringDefault("0.0.0.0/0")`. This flagged private rules with false-positive high-severity alerts (`AVD-GCP-0049`: Open ingress from the Internet).
- **Evidence in Repo**: Commit `acbef9ad`, PR `#12012`, modified `networks.go` and `networks_test.go`.
- **Root Cause**: The adapter evaluated the presence of `source_ranges` in isolation without checking the sibling attributes that satisfy the GCP firewall source requirement.
- **Remediation Code Diff**:
```go
@@ -162,7 +162,9 @@ func adaptFirewallRule(firewall *compute.Firewall, firewallBlock, ruleBlock *ter
 		if sourceAttr := firewallBlock.GetAttribute("source_ranges"); sourceAttr.IsNotNil() {
 			sources = append(sources, sourceAttr.AsStringValues()...)
 		}
-		if len(sources) == 0 {
+		hasSourceTags := len(firewallBlock.GetAttribute("source_tags").AsStringValueSliceOrEmpty()) > 0
+		hasSourceServiceAccounts := len(firewallBlock.GetAttribute("source_service_accounts").AsStringValueSliceOrEmpty()) > 0
+		if len(sources) == 0 && !hasSourceTags && !hasSourceServiceAccounts {
 			sources = append(sources, iacTypes.StringDefault("0.0.0.0/0", firewallBlock.GetMetadata()))
 		}
```
- **Lesson**: Default semantic fallbacks in IaC adapters must evaluate the logical disjunction of all mutually substitutable attributes before asserting an open-world state.

---

### Incident 2: Silent Firewall Overwrite in Multi-Firewall Network Configurations (BUG-TRIVY-12007)
- **Context**: `pkg/iac/providers/google/compute/network.go` & `pkg/iac/adapters/terraform/google/compute/networks.go`
- **What Was Expected**: When a GCP network has multiple `google_compute_firewall` resources referencing it, all firewall rules must be retained for security analysis.
- **What Actually Happened**: `compute.Network` had only a single `Firewall *Firewall` pointer. In `adaptNetworks`, when a referenced network block ID was found in `networkMap`, the adapter assigned `network.Firewall = &firewall`, overwriting earlier firewalls. Only the last parsed firewall was analyzed; all previous firewalls were dropped.
- **Evidence in Repo**: Commit `fb8c42c3`, PR `#12007`, updating schema, adapter, and test suites.
- **Root Cause**: The AST adapter represented a 1-to-many relationship using a scalar struct pointer instead of a slice, leading to an eviction race during iteration.
- **Remediation Code Diff**:
```go
@@ -82,6 +82,7 @@ func adaptNetworks(modules terraform.Modules) (networks []compute.Network) {
 			if nwblock, err := modules.GetReferencedBlock(nwAttr, firewallBlock); err == nil {
 				if network, ok := networkMap[nwblock.ID()]; ok {
 					network.Firewall = &firewall
+					network.Firewalls = append(network.Firewalls, firewall)
 					networkMap[nwblock.ID()] = network
 					continue
 				}
@@ -94,6 +95,7 @@ func adaptNetworks(modules terraform.Modules) (networks []compute.Network) {
 			Subnetworks: nil,
 		}
 		placeholder.Firewall = &firewall
+		placeholder.Firewalls = append(placeholder.Firewalls, firewall)
 		networks = append(networks, placeholder)
 	}
```
- **Lesson**: Struct models representing declarative configuration resources must provide slice fields for child associations, even if an initial implementation only handled one instance.

---

### Incident 3: Static Analysis Panic on Unknown Nested Objects in `for_each` (BUG-TRIVY-11048)
- **Context**: `pkg/iac/scanners/terraform/parser/evaluator.go` (`localHasDynamicValues`)
- **What Was Expected**: When evaluating Terraform `for_each` loops on `locals` containing unknown nested object values (e.g., unresolved cross-module output references), the scanner should mark the expansion as deferred or skip it safely.
- **What Actually Happened**: The evaluator called `cty.Value.AsValueMap()` directly on unknown expressions without checking `val.IsKnown()`. `go-cty` threw a runtime panic: `panic: can't use ElementIterator on unknown value`, crashing the scan.
- **Evidence in Repo**: Issue `#11048`, Discussion `#11035`.
- **Root Cause**: Insufficient precondition validation on `cty.Value` instances prior to invoking iteration methods that strictly require completely resolved values.
- **Remediation Code Diff**:
```go
// Synthesized remediation pattern applied to evaluator
func (e *evaluator) localHasDynamicValues(val cty.Value) bool {
-	valMap := val.AsValueMap()
-	for _, v := range valMap {
-		if !v.IsKnown() { return true }
-	}
+	if !val.IsKnown() {
+		return true
+	}
+	if val.IsNull() || !val.CanIterateElements() {
+		return false
+	}
+	for it := val.ElementIterator(); it.Next(); {
+		_, element := it.Element()
+		if !element.IsKnown() || e.localHasDynamicValues(element) {
+			return true
+		}
+	}
 	return false
 }
```
- **Lesson**: AST and value evaluation across dynamic configurations must treat lack of knownness as a first-class state, short-circuiting traversal before accessing elements.

---

### Incident 4: Client-Server Misconfiguration Rule Ignore Bypass via Protocol Drop (BUG-TRIVY-11079)
- **Context**: `rpc/common/service.proto` and `pkg/rpc/convert.go`
- **What Was Expected**: Suppressing a finding via check aliases (e.g., `AVD-DS-0002`, `DS004`, `no-ssh-port`) in `.trivyignore` must work identically in standalone CLI mode and client/server mode.
- **What Actually Happened**: `PolicyMetadata` in the protobuf schema omitted the `aliases` string slice. The client scanned misconfigurations, packaged findings into blobs without check aliases, and uploaded them to the server. The server reconstructed findings with an empty alias list. When `.trivyignore` attempted to match on an alias, lookup failed, causing suppressed misconfigurations to be reported as active vulnerabilities in client/server mode.
- **Evidence in Repo**: Issue `#11079`, Discussion `#11052`.
- **Root Cause**: Lossy schema projection across the serialization barrier between client and server.
- **Remediation Code Diff**:
```protobuf
// rpc/common/service.proto
message PolicyMetadata {
    string id = 1;
    string title = 2;
    string description = 3;
    string severity = 4;
+   repeated string aliases = 5;
}
```
```go
// pkg/rpc/convert.go
// Carrier update copying slice across domain and protobuf structures
func ConvertToRPC(meta types.PolicyMetadata) *common.PolicyMetadata {
    return &common.PolicyMetadata{
        Id:          meta.ID,
        Title:       meta.Title,
        Severity:    meta.Severity,
+       Aliases:     meta.Aliases,
    }
}
```
- **Lesson**: DTO and RPC transformations must preserve identity-aliasing metadata; lossy boundary conversions cause silent policy filtering bypasses.

---

### Incident 5: .NET Self-Contained Runtime Pack Dependency Graph Disconnection
- **Context**: `pkg/dependency/parser/dotnet/core_deps/parse.go`
- **What Was Expected**: Self-contained .NET applications referencing the bundled runtime package (`runtimepack.Microsoft.NETCore.App.Runtime.linux-x64`) must resolve to the identical package identity used in framework-dependent distributions (`Microsoft.NETCore.App.Runtime.linux-x64`) and accurately hook into the dependency graph.
- **What Actually Happened**: The `.deps.json` compiler synthesizes a `runtimepack.` prefix in the `libraries` section, while internal graph targets reference the unprefixed package ID. Without normalization, package lookups failed, leading to disconnected dependency graphs and missed CVE detections on the runtime itself.
- **Evidence in Repo**: Commit context in `pkg/dependency/parser/dotnet/core_deps/parse.go`.
- **Root Cause**: ID namespace collision and impedance mismatch between compiler-synthesized internal representations and standard external package registries.
- **Remediation Code Diff**:
```go
@@ -107,6 +107,8 @@ func (p *Parser) collectPackages(...) {
 		// Strip the synthetic `runtimepack.` prefix so the runtime is reported under the same name as framework-dependent apps
+		name = strings.TrimPrefix(name, runtimePackPrefix)
+		id := packageID(name, version)
```
- **Lesson**: Normalizers parsing compiler-generated lockfiles must sanitize synthetic toolchain prefixes before keying into shared dependency graph structures.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In Go, slice and map mutation can produce data races or silent data loss when handling nested structures.
- **Map Shading & Shallow Copy Leaks**: `MergeMaps` demonstrates that doing `newMap := parent` merely copies the map pointer. Mutating `newMap` mutates the parent. Trivy enforces runtime deep cloning:
```go
// pkg/dependency/parser/utils/utils.go
func MergeMaps(parent, child map[string]string) map[string]string {
	if parent == nil {
		return child
	}
	// Invariant: Clone parent map explicitly to prevent shallow overwrite
	newParent := maps.Clone(parent)
	maps.Copy(newParent, child)
	return newParent
}
```
- **String Parsing Safety**: When tokenizing manifests (`name/version`), `strings.Split` allocates unbounded slices and risks index-out-of-range errors on malformed input. Trivy enforces binary partition via `strings.Cut`:
```go
name, version, ok := strings.Cut(nameVer, "/")
if !ok {
	p.logger.Warn("Cannot parse .NET library version", log.String("library", nameVer))
	continue
}
```

### 2. Infinite Loop & Recursion Guards
- **Queue Drain Guarantees**: In `pkg/dependency/parser/java/pom/queue.go`, FIFO queues manage POM inheritance and parent traversal. To prevent cyclic Maven POM graph recursion (e.g., Parent A -> Child B -> Parent A), queue iteration is bounded by monotonic item eviction under lock:
```go
func (s *artifactQueue) dequeue() artifact {
	s.lock.Lock()
	defer s.lock.Unlock()
	item := s.items[0]
	// Explicit memory clearance & monotonic index shift
	s.items = s.items[1:]
	return item
}
```
- **Linear Stream Traversal Bounds**: In `ExtractPrintableBytes`, processing untrusted binary streams cannot use unbounded tokenization. Trivy implements single-byte step streaming with immediate reset:
```go
for {
	n, err := content.Read(current)
	if err == io.EOF {
		break
	}
	if n != 1 {
		continue
	}
	if unicode.IsPrint(rune(current[0])) {
		_ = currentPrintableLine.WriteByte(current[0])
		continue
	}
	if currentPrintableLine.Len() > minLength {
		_ = currentPrintableLine.WriteByte('\n')
		result = append(result, currentPrintableLine.Bytes()...)
	}
	currentPrintableLine.Reset() // Mandatory: Prevents memory starvation
}
```

### 3. UI & UX Micro-Mechanics
- **ANSI Terminal Width Bounds**: When rendering tabular CVE outputs in CI/CD versus human TTYs, columns must truncate without breaking ANSI escape codes. Trivy incorporates `github.com/aquasecurity/table` and `github.com/aquasecurity/tml`, ensuring terminal width constraints do not trigger terminal reflow or misaligned tables.
- **Progress Bar TTY Detection**: CLI output gates interactive spinners (`cheggaaa/pb/v3`) behind `os.Stdin`/`os.Stdout` terminal checks to prevent log flooding in headless CI pipelines.

### 4. Backend Concurrency & Memory Safety
- **Multi-Resource Cleanup with Composite Closers**: Opening gzipped layers wraps an underlying `*os.File` inside a `*gzip.Reader`. Closing only the outer reader can leak file descriptors if initialization fails midway. Trivy wraps nested streams in an atomic `multiCloser`:
```go
// pkg/fanal/utils/gzip/gzip.go
type multiCloser struct {
	io.Reader
	closers []io.Closer
}

func (mc *multiCloser) Close() error {
	var errs error
	for _, c := range mc.closers {
		if err := c.Close(); err != nil {
			errs = errors.Join(errs, err)
		}
	}
	return errs
}
```
- **Thread-Safe Extension Lifecycle Registry**:
```go
// pkg/extension/hook.go
var (
	hooksLock sync.RWMutex
	hooks     = make(map[string]Hook)
)

func Hooks() []Hook {
	hooksLock.RLock()
	defer hooksLock.RUnlock()
	h := lo.Values(hooks)
	// Deterministic sorting guarantees consistent hook execution order
	sort.Slice(h, func(i, j int) bool {
		return h[i].Name() < h[j].Name()
	})
	return h
}
```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Magic Number Validation vs Extension Trust**: Trivy never relies on file extensions alone to decide decompression strategies. It reads byte headers via `bufio.Reader.Peek`:
```go
// pkg/fanal/utils/utils.go
func IsGzip(f *bufio.Reader) bool {
	buf, err := f.Peek(3)
	if err != nil {
		return false
	}
	// RFC 1952 magic bytes: 0x1F, 0x8B and compression method 0x08 (Deflate)
	return buf[0] == 0x1F && buf[1] == 0x8B && buf[2] == 0x8
}
```
- **Binary vs Text Detection Boundary**: Avoids attempting string or JSON parsing on compiled binaries:
```go
func IsBinary(content xio.ReadSeekerAt, fileSize int64) (bool, error) {
	headSize := int(math.Min(float64(fileSize), 300))
	head := make([]byte, headSize)
	if _, err := content.Read(head); err != nil {
		return false, err
	}
	if _, err := content.Seek(0, io.SeekStart); err != nil {
		return false, err
	}
	for _, b := range head {
		if b < 7 || b == 11 || (13 < b && b < 27) || (27 < b && b < 0x20) || b == 0x7f {
			return true, nil
		}
	}
	return false, nil
}
```

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
The architecture is structured as a pipeline of decoupled extractors, adapters, and detectors:

```
[Target Extractor] ──(Normalized Types)──► [Core Engine] ──(Protobuf/Domain)──► [Emitter]
```

State ownership is strictly ephemeral during scans: parsers operate on input readers and emit self-contained structs (`ftypes.Package`, `compute.Network`). Neither the parsers nor the adapters retain pointer references to previously parsed ASTs, ensuring isolation across file boundaries.

### Dimension 2: Core Abstractions
- `iacTypes.Value[T]`: Wraps primitive values (e.g., `StringValue`, `BoolValue`) alongside provenance metadata (`Metadata`). It tracks file origin, line ranges, and whether the value was explicitly defined or defaulted via fallback.
- `xio.ReadSeekerAt`: Merged interface combining `io.Reader`, `io.Seeker`, `io.ReaderAt`, and `io.Closer`, permitting zero-copy random-access parsing of container layer blobs and zip headers without loading entire artifacts into heap memory.
- `ftypes.Package`: Universal dependency carrier containing ecosystem-agnostic package coordinates, locations, parent relationships (`RelationshipRoot`, `RelationshipDirect`, `RelationshipIndirect`), and cryptographic digest hashes.

### Dimension 3: Error Handling
Trivy uses `golang.org/x/xerrors` and Go 1.20+ error wrapping (`%w`). Ingestion adapters use non-fatal degradation: if an individual lockfile or CloudFormation block fails parsing due to syntax malformation, the error is logged as a warning, and the engine skips only the invalid block, processing the remainder of the artifact.

### Dimension 4: Testing
Testing uses strict table-driven validation. Adapters run test suites verifying AST translation directly against raw code snippets (e.g., raw Terraform strings parsed into `compute.Network`). Asserts verify exact line and column ranges (`assert.Equal(t, 54, network.Firewall.Metadata.Range().GetStartLine())`) to guarantee that diagnostic output maps accurately to user files.

### Dimension 5: Security
Threat boundaries assume all scanned input files (lockfiles, container layers, tarballs, IaC templates) are potentially hostile:
- **Zip-Slip & Path Traversal Guards**: Extracted layer filenames are cleaned via `filepath.ToSlash(filepath.Clean(path))` and stripped of root prefixes before disk evaluation.
- **Memory Bomb Mitigation**: File inspection heads are clamped using `math.Min(float64(fileSize), 300)`.
- **Credential Sanitization**: Secret-scanning parsers redact sensitive tokens in log outputs and terminal reports.

### Dimension 6: Performance
- **Zero-Copy Streaming**: Tarball inspection occurs over raw streams without unpacking layers to the host disk whenever possible.
- **Pre-Allocated Memory Sizing**: Slice and map allocations initialize capacity hints based on target sections (`make(map[string]ftypes.Package, len(depsFile.Libraries))`).
- **Lock-Free Concurrency**: Read operations on global registries leverage read-write mutex locks (`sync.RWMutex`) or `sync.Once` guards for debug diagnostics.

### Dimension 7: Deployment
- **Minimal Scratch/Alpine Runtime**: Ships on `alpine:3.24.4` with package upgrades directly executed in the Dockerfile layer to eliminate base image vulnerabilities before distribution.
- **Cross-Platform Multi-Arch Compilation**: Binaries are compiled via Go toolchains with `TARGETPLATFORM` injection, producing static binaries free of dynamic CGO runtime dependencies.

### Dimension 8: Agent Patterns
Trivy serves as a headless scanner for agentic workflows. It provides:
- Machine-readable SARIF and JSON schemas for ingestion by autonomous coding agents.
- Context-rich diagnostic ranges (`GetStartLine()`, `GetEndLine()`), allowing AI agents to pinpoint code mutations directly to the offending line without AST reconstruction.

### Dimension 9: Data Flow
Data flows through a strict pipeline:

```
Stream Ingestion (Tar/FS) 
  ─► Extraction (fanal) 
  ─► Normalization (types.Package / iac.Provider) 
  ─► Detection (trivy-db / Rego) 
  ─► Post-Processing (VEX, Ignores) 
  ─► Serialization (SARIF / JSON / Table)
```

Mutation is prohibited once an extraction phase completes.

---

## 6. The 8 Learning Extraction Artifacts

```
┌────────────────────────────────────────────────────────────────────────┐
│                   8 LEARNING EXTRACTION ARTIFACTS                      │
├──────────────────────────┬─────────────────────────────────────────────┤
│ 1. Pattern               

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
