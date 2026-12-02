# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: skyhook-io-radar-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io-radar-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T13:02:00.421Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-skyhook-io-radar-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io-radar-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T13:02:00.421Z`  
> **Learning ID**: `LEARN-EVO-skyhook-io-radar-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from skyhook-io-radar-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source**: github ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Source Version**: `c16220c5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T13:01:22.640Z  
> **Learning ID**: `learn-github-skyhook-io-radar`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): skyhook-io/radar

> **Canonical Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T13:01:22.633Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `skyhook-io/radar`
- **Description**: The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster audits - all in one Go binary.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 4324 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.design-sync/previews/EmptyState.tsx`
```
import { EmptyState } from '@skyhook-io/k8s-ui'
import { CircleCheck, Funnel, Plug } from 'lucide-react'
import type { CSSProperties } from 'react'

const panel: CSSProperties = { width: 420, maxWidth: '100%' }
const stack: CSSProperties = { display: 'flex', flexDirection: 'column', gap: 10, width: 460, maxWidth: '100%' }

export function HealthyCard() {
  return (
    <div style={panel}>
      <EmptyState
        tone="healthy"
        icon={CircleCheck}
        headline="All checks passing"
        body="No audit findings across 42 workloads in prod-cluster-us-east1."
      />
    </div>
  )
}

export function FilteredCard() {
  return (
    <div style={panel}>
      <EmptyState
        tone="filtered"
        icon={Funnel}
        headline="No resources match the current filters"
        body="Try widening the namespace scope or clearing the “Warning” severity filter."
      />
    </div>
  )
}

export function NeutralWithAction() {
  return (
    <div style={panel}>
      <EmptyState
        tone="neutral"
        icon={Plug}
        headline="No clusters connected yet"
        body="Connect a kubeconfig context to start exploring your cluster topology."
        action={
          <button type="button" className="btn-brand" style={{ padding: '6px 14px', fontSize: 13, fontWeight: 500 }}>
            Connect cluster
          </button>
        }
      />
    </div>
  )
}

export function InlineVariants() {
  return (
    <div style={stack}>
      <EmptyState variant="inline" tone="healthy" icon={CircleCheck} headline="0 failing pods" body="all Running" />
      <EmptyState variant="inline" tone="filtered" icon={Funnel} headline="No events in the last 15m" />
    </div>
  )
}

```

### Core Architecture Module: `internal/diagnosecli/render.go`
```
package diagnosecli

import (
	"encoding/json"
	"fmt"
	"os"
	"regexp"
	"sort"
	"strings"
	"sync"
	"time"

	"github.com/skyhook-io/radar/internal/ai"
	"github.com/skyhook-io/radar/internal/cliui"
)

const (
	cReset = cliui.Reset
	cDim   = cliui.Dim
	cBold  = cliui.Bold
	cGreen = cliui.Green
	cRed   = cliui.Red
	cAmber = cliui.Amber
	cCyan  = cliui.Cyan

	// clearLine returns the cursor to column 0 and erases the spinner line.
	clearLine = "\r\x1b[K"
)

// renderer writes the live transcript + conclusion to the terminal. In --json mode
// everything human goes to stderr so stdout stays a clean JSON document.
// A single mutex serializes event writes with the spinner goroutine: the model
// goes quiet for long stretches (its own thinking + slow tools), and without a
// live indicator a silent terminal reads as a hang.
type renderer struct {
	w     *os.File
	color bool

	mu          sync.Mutex
	inThinking  bool
	spinnerOn   bool      // spinner line currently drawn (must be erased before real output)
	lastEvent   time.Time // last real output, for the quiet-gap threshold
	activeTool  string    // tool currently running (the spinner speaks its activity verb)
	sawAnything bool      // false until the agent's first output ("starting investigation…")
	watchURL    string
	stopSpin    chan struct{}
	spinStopped bool
}

func newRenderer(jsonMode bool) *renderer {
	w := os.Stdout
	if jsonMode {
		w = os.Stderr
	}
	return &renderer{
		w:         w,
		color:     cliui.ColorEnabled(w),
		lastEvent: time.Now(),
		stopSpin:  make(chan struct{}),
	}
}

var spinnerFrames = []string{"⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"}

// startSpinner shows a live activity line ("⠙ reading logs… 12s") after a
// second of silence — only on a real terminal (it repaints its own line), and
// never mid-thinking-line.
func (r *renderer) startSpinner() {
	if !r.color {
		return
	}
	go func() {
		t := time.NewTicker(120 * time.Millisecond)
		defer t.Stop()
		frame := 0
		for {
			select {
			case <-r.stopSpin:
				return
			case <-t.C:
			}
			r.mu.Lock()
			quiet := time.Since(r.lastEvent)
			if quiet > time.Second && !r.inThinking {
				fmt.Fprintf(r.w, "%s%s%s %s %ds%s",
					clearLine, cAmber+spinnerFrames[frame%len(spinnerFrames)]+cReset,
					cDim, r.activityVerbLocked(), int(quiet.Seconds()), cReset)
				r.spinnerOn = true
				frame++
			}
			r.mu.Unlock()
		}
	}()
}

func (r *renderer) stopSpinner() {
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.spinStopped {
		return
	}
	r.spinStopped = true
	close(r.stopSpin)
	r.clearSpinnerLocked()
}

// clearSpinnerLocked erases the spinner line before real output. Caller holds r.mu.
func (r *renderer) clearSpinnerLocked() {
	if r.spinnerOn {
		fmt.Fprint(r.w, clearLine)
		r.spinnerOn = false
	}
	r.lastEvent = time.Now()
	r.sawAnything = true
}

// activityVerbLocked mirrors the web panel's live status vocabulary: the wait
// names what the agent is actually doing, not a generic "thinking". Caller
// holds r.mu.
func (r *renderer) activityVerbLocked() string {
	if t := strings.ToLower(r.activeTool); t != "" {
		switch {
		case strings.Contains(t, "log"):
			return "reading logs…"
		case strings.Contains(t, "event"):
			return "checking recent events…"
		case strings.Contains(t, "prometheus") || strings.Contains(t, "metric") || strings.Contains(t, "top"):
			return "checking metrics…"
		case strings.Contains(t, "topology") || strings.Contains(t, "neighborhood") || strings.Contains(t, "graph"):
			return "tracing dependencies…"
		case strings.Contains(t, "list") || strings.Contains(t, "search"):
			return "scanning related resources…"
		case strings.Contains(t, "diagnose"):
			return "collecting evidence…"
		case strings.Contains(t, "resource") || strings.Contains(t, "describe"):
			return "inspecting the resource…"
		}
		return prettyTool(r.activeTool) + "…"
	}
	if !r.sawAnything {
		return "starting investigation…"
	}
	return "thinking…"
}

// toolStarted records the running tool so the spinner narrates it.
func (r *renderer) toolStarted(tool string) {
	r.mu.Lock()
	if tool != "" {
		r.activeTool = tool
	}
	r.mu.Unlock()
}

func (r *renderer) header(run runSummary, base string) {
	r.watchURL = fmt.Sprintf("%s/?ai-run=%s", base, run.ID)
	target := run.Kind
	if run.Group != "" {
		target += "." + run.Group
	}
	target += " "
	if run.Namespace != "" {
		target += run.Namespace + "/"
	}
	target += run.Name
	fmt.Fprintf(r.w, "%s %s\n", r.c(cBold, "◉ Investigating"), r.c(cBold, r.c(cCyan, target)))
	fmt.Fprintf(r.w, "%s\n", r.c(cDim, fmt.Sprintf("%s · via %s · watch: %s", run.ID, ai.AgentLabel(run.Agent), r.watchURL)))
	// Radar's read at start — the concrete issue rows the server captured, shown
	// before the agent produces anything (its boot is the longest silent gap).
	if h := run.Health; h != nil {
		for _, line := range h.Issues {
			sev := r.c(cRed, "●")
			if line.Severity != "critical" {
				sev = r.c(cAmber, "●")
			}
			fmt.Fprintf(r.w, "%s %s — %s\n", sev, r.c(cBold, line.Reason), line.Message)
		}
		if extra := h.IssueCount - len(h.Issues); extra > 0 {
			fmt.Fprintf(r.w, "%s\n", r.c(cDim, fmt.Sprintf("  +%d more active issues", extra)))
		}
		for _, f := range h.AuditFindings {
			fmt.Fprintf(r.w, "%s\n", r.c(cDim, fmt.Sprintf("  audit: %s — %s", f.Reason, f.Message)))
		}
	}
	if run.ManagedBy != "" {
		fmt.Fprintf(r.w, "%s\n", r.c(cDim, "  managed by "+run.ManagedBy))
	}
	fmt.Fprintln(r.w)
}

func (r *renderer) c(code, s string) string {
	if !r.color {
		return s
	}
	return code + s + cReset
}

// thinking streams the agent's interleaved reasoning, dimmed.
func (r *renderer) thinking(token string) {
	if token == "" {
		return
	}
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	if r.color {
		fmt.Fprint(r.w, cDim+token+cReset)
	} else {
		fmt.Fprint(r.w, token)
	}
	r.inThinking = !strings.HasSuffix(token, "\n")
}

// breakThinkingLocked ends a partial reasoning line. Caller holds r.mu.
func (r *renderer) breakThinkingLocked() {
	if r.inThinking {
		fmt.Fprintln(r.w)
		r.inThinking = false
	}
}

// step prints one completed tool call: "  ✓ get resource kind=node name=… 44ms".
func (r *renderer) step(s stepInfo) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	r.breakThinkingLocked()
	if s.Tool == r.activeTool {
		r.activeTool = ""
	}
	line := "  " + r.c(cGreen, "✓") + " " + prettyTool(s.Tool)
	if args := prettyArgs(s.Summary); args != "" {
		line += " " + r.c(cDim, args)
	}
	if s.Ms != nil {
		line += r.c(cDim, fmt.Sprintf("  %dms", *s.Ms))
	}
	fmt.Fprintln(r.w, line)
}

func prettyTool(tool string) string {
	return strings.ReplaceAll(tool, "_", " ")
}

// prettyArgs renders a tool's JSON input as terse k=v pairs — raw braces and
// quotes read as noise at a glance. Identity keys lead (kind, namespace, name),
// the rest follow sorted; anything non-JSON falls back to a compacted string.
func prettyArgs(raw string) string {
	raw = strings.TrimSpace(raw)
	if raw == "" {
		return ""
	}
	var m map[string]any
	if err := json.Unmarshal([]byte(raw), &m); err != nil || len(m) == 0 {
		return compact(raw, 80)
	}
	lead := []string{"kind", "namespace", "name"}
	parts := make([]string, 0, len(m))
	seen := map[string]bool{}
	for _, k := range lead {
		if v, ok := m[k]; ok {
			parts = append(parts, fmt.Sprintf("%s=%v", k, v))
			seen[k] = true
		}
	}
	rest := make([]string, 0, len(m))
	for k := range m {
		if !seen[k] {
			rest = append(rest, k)
		}
	}
	sort.Strings(rest)
	for _, k := range rest {
		parts = append(parts, fmt.Sprintf("%s=%v", k, m[k]))
	}
	return compact(strings.Join(parts, " "), 90)
}

func compact(s string, max int) string {
	s = strings.Join(strings.Fields(s), " ")
	if len(s) > max {
		return s[:max-1] + "…"
	}
	return s
}

func (r *renderer) errorLine(msg string) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	r.breakThinkingLocked()
	fmt.Fprintf(r.w, "\n%s %s\n", r.c(cRed, "✗"), msg)
}

func (r *renderer) conclusion(d diagnosis) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	r.breakThinkingLocked()
	fmt.Fprintln(r.w)
	switch {
	case d.Healthy && d.RootCause == "":
		fmt.Fprintf(r.w, "%s\n", r.c(cGreen, r.c(cBold, "✔ No problems found")))
		if d.Report != "" {
			fmt.Fprintln(r.w, r.md(d.Report))
		}
	case d.Inconclusive && d.RootCause == "":
		fmt.Fprintf(r.w, "%s\n", r.c(cAmber, r.c(cBold, "? Couldn't determine")))
		if d.Report != "" {
			fmt.Fprintln(r.w, r.md(d.Report))
		}
	case d.RootCause != "":
		conf := ""
		if d.Confidence != nil {
			label := confidenceLabel(*d.Confidence)
			col := cGreen
			switch label {
			case "medium":
				col = cAmber
			case "low":
				col = cRed
			}
			conf = r.c(cDim, " · confidence ") + r.c(col, label)
		}
		fmt.Fprintf(r.w, "%s%s\n", r.c(cAmber, r.c(cBold, "▲ Root cause")), conf)
		fmt.Fprintln(r.w, r.md(d.RootCause))
		if len(d.Remediation) > 0 {
			fmt.Fprintf(r.w, "\n%s\n", r.c(cBold, "Remediation"))
			for i, step := range d.Remediation {
				marker := fmt.Sprintf("  %s", r.c(cDim, fmt.Sprintf("%d.", i+1)))
				if d.RecommendedIndex != nil && *d.RecommendedIndex == i+1 {
					marker = "  " + r.c(cGreen, fmt.Sprintf("★%d.", i+1))
				}
				fmt.Fprintf(r.w, "%s %s\n", marker, r.md(step))
			}
			if d.RecommendedIndex != nil && d.RecommendedReason != "" {
				fmt.Fprintf(r.w, "  %s\n", r.c(cDim, "★ recommended — "+d.RecommendedReason))
			}
		}
	default:
		// No structured conclusion — show whatever the agent said.
		if d.Report != "" {
			fmt.Fprintln(r.w, r.md(d.Report))
		} else {
			fmt.Fprintln(r.w, "The investigation finished without a clear conclusion.")
		}
	}
	footer := "AI-generated — review before applying. Continue in the Radar UI or your own agent."
	if r.watchURL != "" {
		footer = "AI-generated — review before applying. Continue in Radar: " + r.watchURL + " — or in your own agent."
	}
	fmt.Fprintf(r.w, "\n%s\n", r.c(cDim, footer))
}

func confidenceLabel(c float64) string {
	switch {
	case c >= 0.8:
		return "high"
	case c >= 0.5:
		return "medium"
	}
	return "low"
}

var (
	mdBo
```

### Core Architecture Module: `internal/helm/hook_evidence.go`
```
package helm

import (
	"context"
	"fmt"
	"io"
	"sort"
	"strings"
	"time"

	"github.com/skyhook-io/radar/internal/podlogs"
	aicontext "github.com/skyhook-io/radar/pkg/ai/context"
	"github.com/skyhook-io/radar/pkg/k8score"
	batchv1 "k8s.io/api/batch/v1"
	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/labels"
	"k8s.io/client-go/kubernetes"
)

const (
	maxHookEvidencePods       = 2
	maxHookEvidenceEvents     = 6
	maxHookEvidenceContainers = 3
	maxHookEvidenceLogs       = 4
	hookLogTailLines          = 80
	hookLogReadLimitBytes     = 128 * 1024
	hookLogTimeout            = 4 * time.Second
)

type hookObjectRef struct {
	kind string
	name string
}

// EnrichHookDiagnosticsWithClusterEvidence attaches live Job/Pod/Event/log clues
// for failed or running Helm hooks. It uses the caller's Kubernetes client so
// auth-enabled deployments keep Kubernetes RBAC as the source of truth.
func EnrichHookDiagnosticsWithClusterEvidence(ctx context.Context, detail *HelmReleaseDetail, client kubernetes.Interface) {
	if detail == nil || len(detail.HookDiagnostics) == 0 {
		return
	}
	if client == nil {
		for i := range detail.HookDiagnostics {
			diag := &detail.HookDiagnostics[i]
			diag.EvidenceUnavailable = true
			diag.EvidenceUnavailableReason = "Radar could not read live hook evidence because no Kubernetes client was available for this request."
		}
		return
	}

	hooks := make(map[string]HelmHook, len(detail.Hooks)*2)
	for _, hook := range detail.Hooks {
		hooks[hookDiagnosticKey(hook.Namespace, hook.Kind, hook.Name)] = hook
		hooks[hookDiagnosticKey("", hook.Kind, hook.Name)] = hook
	}

	for i := range detail.HookDiagnostics {
		diag := &detail.HookDiagnostics[i]
		namespace := diag.Namespace
		if namespace == "" {
			namespace = detail.Namespace
		}
		hook, ok := hooks[hookDiagnosticKey(namespace, diag.Kind, diag.Name)]
		if !ok {
			hook = hooks[hookDiagnosticKey("", diag.Kind, diag.Name)]
		}
		if hook.Name == "" {
			hook = HelmHook{
				Name:      diag.Name,
				Namespace: namespace,
				Kind:      diag.Kind,
				Events:    diag.Events,
				Status:    diag.Phase,
			}
		}
		if hook.Namespace == "" {
			hook.Namespace = namespace
		}

		evidence := collectHookEvidence(ctx, client, hook)
		if evidence.hasData() {
			diag.Evidence = &evidence
		}
		if evidence.hasLiveEvidence() {
			diag.EvidenceUnavailable = false
			diag.EvidenceUnavailableReason = ""
			continue
		}
		if hasPrimaryHookEvidenceError(evidence.Errors) {
			diag.EvidenceUnavailable = true
			diag.EvidenceUnavailableReason = "Radar could not read live hook evidence with the current Kubernetes identity."
			continue
		}
		if diag.EvidenceUnavailable {
			continue
		}
		diag.EvidenceUnavailable = true
		diag.EvidenceUnavailableReason = "No live Job/Pod evidence found for this hook; it may have been deleted by a hook policy, TTL controller, or garbage collection."
	}
}

func hookDiagnosticKey(namespace, kind, name string) string {
	return namespace + "/" + strings.ToLower(kind) + "/" + name
}

func collectHookEvidence(ctx context.Context, client kubernetes.Interface, hook HelmHook) HookEvidence {
	namespace := hook.Namespace
	evidence := HookEvidence{}
	refs := []hookObjectRef{{kind: hook.Kind, name: hook.Name}}
	var pods []*corev1.Pod

	switch strings.ToLower(hook.Kind) {
	case "job":
		job, err := client.BatchV1().Jobs(namespace).Get(ctx, hook.Name, metav1.GetOptions{})
		if err == nil {
			evidence.Jobs = append(evidence.Jobs, hookJobEvidence(job))
			refs = append(refs, hookObjectRef{kind: "Job", name: job.Name})
		} else if !apierrors.IsNotFound(err) {
			evidence.Errors = append(evidence.Errors, "job: "+compactHookEvidenceError(err))
		}
		jobPods, errs := listHookPodsForJob(ctx, client, namespace, hook.Name)
		pods = append(pods, jobPods...)
		evidence.Errors = append(evidence.Errors, errs...)
	case "pod":
		pod, err := client.CoreV1().Pods(namespace).Get(ctx, hook.Name, metav1.GetOptions{})
		if err == nil {
			pods = append(pods, pod)
		} else if !apierrors.IsNotFound(err) {
			evidence.Errors = append(evidence.Errors, "pod: "+compactHookEvidenceError(err))
		}
	}

	pods = dedupeAndSortPods(pods)
	for _, pod := range pods {
		evidence.Pods = append(evidence.Pods, hookPodEvidence(pod))
		refs = append(refs, hookObjectRef{kind: "Pod", name: pod.Name})
	}

	events, eventErr := listHookEvents(ctx, client, namespace, refs)
	evidence.Events = events
	if eventErr != "" {
		evidence.Errors = append(evidence.Errors, eventErr)
	}

	logs := collectHookLogs(ctx, client, namespace, pods)
	evidence.Logs = append(evidence.Logs, logs...)
	evidence.Errors = compactHookEvidenceErrors(evidence.Errors)
	evidence.Summary = summarizeHookEvidence(evidence)
	return evidence
}

func hookJobEvidence(job *batchv1.Job) HookJobEvidence {
	out := HookJobEvidence{
		Name:      job.Name,
		Namespace: job.Namespace,
		Active:    job.Status.Active,
		Succeeded: job.Status.Succeeded,
		Failed:    job.Status.Failed,
		Status:    "unknown",
	}
	if job.Status.Active > 0 {
		out.Status = "active"
	}
	if job.Status.Succeeded > 0 {
		out.Status = "succeeded"
	}
	if job.Status.Failed > 0 {
		out.Status = "failed"
	}
	for _, cond := range job.Status.Conditions {
		if cond.Type == batchv1.JobComplete && cond.Status == corev1.ConditionTrue {
			out.Status = "succeeded"
		}
		if cond.Type == batchv1.JobFailed && cond.Status == corev1.ConditionTrue {
			out.Status = "failed"
		}
		parts := []string{string(cond.Type) + "=" + string(cond.Status)}
		if cond.Reason != "" {
			parts = append(parts, cond.Reason)
		}
		if cond.Message != "" {
			parts = append(parts, truncateHookText(aicontext.RedactSecrets(cond.Message), 220))
		}
		out.Conditions = append(out.Conditions, strings.Join(parts, ": "))
	}
	return out
}

func hookPodEvidence(pod *corev1.Pod) HookPodEvidence {
	out := HookPodEvidence{
		Name:      pod.Name,
		Namespace: pod.Namespace,
		Phase:     string(pod.Status.Phase),
		Reason:    pod.Status.Reason,
		Message:   truncateHookText(aicontext.RedactSecrets(pod.Status.Message), 220),
	}
	var ready, total int
	consider := func(status corev1.ContainerStatus) {
		total++
		if status.Ready {
			ready++
		}
		out.RestartCount += status.RestartCount
		if out.Reason == "" {
			if status.State.Waiting != nil {
				out.Reason = status.State.Waiting.Reason
				out.Message = truncateHookText(aicontext.RedactSecrets(status.State.Waiting.Message), 220)
			} else if status.State.Terminated != nil && status.State.Terminated.ExitCode != 0 {
				out.Reason = status.State.Terminated.Reason
				out.Message = truncateHookText(aicontext.RedactSecrets(status.State.Terminated.Message), 220)
			}
		}
	}
	for _, status := range pod.Status.InitContainerStatuses {
		consider(status)
	}
	for _, status := range pod.Status.ContainerStatuses {
		consider(status)
	}
	if total > 0 {
		out.Ready = fmt.Sprintf("%d/%d", ready, total)
	}
	return out
}

func listHookPodsForJob(ctx context.Context, client kubernetes.Interface, namespace, jobName string) ([]*corev1.Pod, []string) {
	var pods []*corev1.Pod
	var errs []string
	selectors := []string{
		labels.Set{"job-name": jobName}.String(),
		labels.Set{"batch.kubernetes.io/job-name": jobName}.String(),
	}
	for _, selector := range selectors {
		list, err := client.CoreV1().Pods(namespace).List(ctx, metav1.ListOptions{LabelSelector: selector})
		if err != nil {
			if !apierrors.IsNotFound(err) {
				errs = append(errs, "pods: "+compactHookEvidenceError(err))
			}
			continue
		}
		for i := range list.Items {
			pod := list.Items[i]
			pods = append(pods, &pod)
		}
	}
	return dedupeAndSortPods(pods), compactHookEvidenceErrors(errs)
}

func dedupeAndSortPods(pods []*corev1.Pod) []*corev1.Pod {
	seen := map[string]bool{}
	out := make([]*corev1.Pod, 0, len(pods))
	for _, pod := range pods {
		if pod == nil {
			continue
		}
		key := pod.Namespace + "/" + pod.Name
		if seen[key] {
			continue
		}
		seen[key] = true
		out = append(out, pod)
	}
	sort.Slice(out, func(i, j int) bool {
		return out[i].Namespace+"/"+out[i].Name < out[j].Namespace+"/"+out[j].Name
	})
	if len(out) > maxHookEvidencePods {
		out = out[:maxHookEvidencePods]
	}
	return out
}

func listHookEvents(ctx context.Context, client kubernetes.Interface, namespace string, refs []hookObjectRef) ([]HookEventEvidence, string) {
	if len(refs) == 0 {
		return nil, ""
	}
	want := map[string]bool{}
	for _, ref := range refs {
		if ref.kind != "" && ref.name != "" {
			want[strings.ToLower(ref.kind)+"/"+ref.name] = true
		}
	}
	list, err := client.CoreV1().Events(namespace).List(ctx, metav1.ListOptions{})
	if err != nil {
		if apierrors.IsNotFound(err) {
			return nil, ""
		}
		return nil, "events: " + compactHookEvidenceError(err)
	}
	events := make([]corev1.Event, 0)
	for _, event := range list.Items {
		key := strings.ToLower(event.InvolvedObject.Kind) + "/" + event.InvolvedObject.Name
		if want[key] {
			events = append(events, event)
		}
	}
	sort.SliceStable(events, func(i, j int) bool {
		leftWarning := events[i].Type == corev1.EventTypeWarning
		rightWarning := events[j].Type == corev1.EventTypeWarning
		if leftWarning != rightWarning {
			return leftWarning
		}
		return hookEventTime(events[i]).After(hookEventTime(events[j]))
	})
	if len(events) > maxHookEvidenceEvents {
		events = events[:maxHookEvidenceEvents]
	}
	out := make([]HookEventEvidence, 0, len(events))
	for _, event := range events {
		out = append(out, HookEventEvidence{
			InvolvedKind: event.InvolvedObject.Kind,
			InvolvedName: event.InvolvedObject.Name,
			Type:         event.Type,
			Reason:       event.Reason,
			Message:      truncateHookText(aicontext.RedactSecrets(event.Message), 260),
			Count:        event.Count,
			LastSeen:     formatHookTime(hookEventTime(event)),
		})
	}
	return out, ""
}

func hookEventTime(event corev1.Event) time.Time {
	if !event.EventTime.Time.IsZero() {
		return event.EventTime.Time
	}
	if !event.LastTimestamp.Time.IsZero()
```

### Core Architecture Module: `internal/imageutil/image.go`
```
package imageutil

import (
	"strings"
)

// Untagged references do not imply a version; an explicit tag remains useful
// even when a digest pins the image.
func ImageTag(image string) string {
	if image == "" {
		return ""
	}
	if at := strings.Index(image, "@"); at >= 0 {
		image = image[:at]
	}
	slash := strings.LastIndex(image, "/")
	colon := strings.LastIndex(image, ":")
	if colon > slash {
		return image[colon+1:]
	}
	return ""
}

// Repository is the image reference without its tag or digest: two workloads
// running the same repository at different tags run the same software.
func Repository(image string) string {
	if image == "" {
		return ""
	}
	if at := strings.Index(image, "@"); at >= 0 {
		image = image[:at]
	}
	slash := strings.LastIndex(image, "/")
	colon := strings.LastIndex(image, ":")
	if colon > slash {
		return image[:colon]
	}
	return image
}

```

### Core Architecture Module: `internal/issues/admission_webhook_candidates.go`
```
package issues

import (
	"fmt"
	"regexp"
	"slices"
	"sort"
	"strings"
	"time"

	"github.com/skyhook-io/radar/internal/k8s"
	"github.com/skyhook-io/radar/pkg/issuesapi"
	"github.com/skyhook-io/radar/pkg/timeutil"
	admissionv1 "k8s.io/api/admissionregistration/v1"
	corev1 "k8s.io/api/core/v1"
	networkingv1 "k8s.io/api/networking/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/labels"
	"k8s.io/apimachinery/pkg/runtime"
)

// An admission rejection that names a webhook says which call failed but not
// why; one that only says the create timed out names nothing. This pass adds
// what the configuration and the backend's observed state show: failurePolicy,
// timeoutSeconds, the backend Service's ready pods and, for a call that timed
// out, NetworkPolicies that may keep the API server from reaching it.

const (
	factAdmissionWebhookCandidates = "admission_webhook_candidates"
	maxAdmissionWebhookCandidates  = 5
	// recentWebhookConfiguration is how new a configuration must be for its
	// age to be stated and to rank it ahead of long-standing ones.
	recentWebhookConfiguration = 24 * time.Hour
)

// admissionWebhookCallTimedOut matches a webhook call that waited out its
// deadline rather than failing at once (refused, no endpoints, x509): the
// shape a NetworkPolicy dropping the API server's packets produces.
var admissionWebhookCallTimedOut = regexp.MustCompile(`(?i)context deadline exceeded|i/o timeout|Client\.Timeout|TLS handshake timeout`)

// admissionPodCreators are the kinds whose FailedCreate is a Pod create.
// A CronJob row is a Job's failure folded into its CronJob, unless the
// CronJob controller failed creating the Job itself ("Error creating job:").
var admissionPodCreators = map[string]string{
	"ReplicaSet":  "apps",
	"Deployment":  "apps",
	"StatefulSet": "apps",
	"DaemonSet":   "apps",
	"Job":         "batch",
	"CronJob":     "batch",
}

func isPodCreateAdmissionFailure(i Issue) bool {
	if i.Category != issuesapi.CategoryAdmissionWebhookBlocking || (i.Reason != "WebhookUnavailable" && i.Reason != "CreateTimeout") ||
		i.Namespace == "" || admissionPodCreators[i.Kind] != i.Group {
		return false
	}
	if i.Kind == "CronJob" && strings.Contains(strings.ToLower(i.Message), "error creating job:") {
		return false
	}
	// RelatedIssues composes (and so enriches) before grouping, and a grouped
	// row can keep its representative's context.
	return i.DiagnosticContext == nil || !slices.ContainsFunc(i.DiagnosticContext.Facts, func(f issuesapi.DiagnosticFact) bool {
		return f.Type == factAdmissionWebhookCandidates
	})
}

type admissionWebhookCandidateProvider interface {
	admissionWebhookCandidatesFact(Issue, podTemplateAccess) *issuesapi.DiagnosticFact
}

func enrichAdmissionWebhookCandidates(shaped []Issue, p Provider, access podTemplateAccess) []Issue {
	provider, ok := p.(admissionWebhookCandidateProvider)
	if !ok {
		return shaped
	}
	var out []Issue
	for idx := range shaped {
		i := shaped[idx]
		if !isPodCreateAdmissionFailure(i) {
			continue
		}
		fact := provider.admissionWebhookCandidatesFact(i, access)
		if fact == nil {
			continue
		}
		if out == nil {
			out = append([]Issue(nil), shaped...)
		}
		ctx := issuesapi.DiagnosticContext{Role: issuesapi.DiagnosticRoleCandidate}
		if i.DiagnosticContext != nil {
			ctx = *i.DiagnosticContext
			ctx.Role = issuesapi.DiagnosticRoleCandidate
			ctx.Facts = slices.Clone(ctx.Facts)
		}
		ctx.Facts = append(ctx.Facts, *fact)
		out[idx].DiagnosticContext = &ctx
	}
	if out == nil {
		return shaped
	}
	return out
}

// admissionWebhook is one webhook's Pod CREATE scope and call settings.
type admissionWebhook struct {
	configuration   Ref
	created         time.Time
	name            string
	mutating        bool
	podCreate       bool
	namespace       labels.Selector
	objectSelector  bool
	matchConditions bool
	failurePolicy   string
	timeoutSeconds  int32
	service         *admissionv1.ServiceReference
}

type admissionWebhookSet struct {
	webhooks []admissionWebhook
	// unchecked names the configuration kinds that could not be inspected,
	// with the reason.
	unchecked []string
}

func (p *CacheProvider) admissionWebhooks(access podTemplateAccess) admissionWebhookSet {
	var set admissionWebhookSet
	for _, kind := range []string{"MutatingWebhookConfiguration", "ValidatingWebhookConfiguration"} {
		const group = "admissionregistration.k8s.io"
		if access.cluster != nil && !access.cluster(kind, group) {
			set.unchecked = append(set.unchecked, kind+"s were not checked: the caller cannot list them.")
			continue
		}
		if p.dynamic == nil || p.discovery == nil {
			set.unchecked = append(set.unchecked, kind+"s were not checked: Radar has not cached them.")
			continue
		}
		gvr, ok := p.discovery.GetGVRWithGroup(kind, group)
		if !ok || !p.dynamic.IsClusterWideSynced(gvr) {
			set.unchecked = append(set.unchecked, kind+"s were not checked: Radar has not cached them.")
			continue
		}
		items, err := p.dynamic.ListWatched(gvr)
		if err != nil {
			set.unchecked = append(set.unchecked, kind+"s were not checked: Radar has not cached them.")
			continue
		}
		unreadable := false
		for _, item := range items {
			ref := Ref{Group: group, Kind: kind, Name: item.GetName()}
			if !access.canRead(ref) {
				unreadable = true
				continue
			}
			webhooks := compileAdmissionWebhooks(ref, item.Object)
			for idx := range webhooks {
				webhooks[idx].created = item.GetCreationTimestamp().Time
			}
			set.webhooks = append(set.webhooks, webhooks...)
		}
		if unreadable {
			set.unchecked = append(set.unchecked, "Some "+kind+"s are not readable by the caller and were not checked.")
		}
	}
	return set
}

func compileAdmissionWebhooks(ref Ref, obj map[string]any) []admissionWebhook {
	type webhookSpec struct {
		name              string
		rules             []admissionv1.RuleWithOperations
		namespaceSelector *metav1.LabelSelector
		objectSelector    *metav1.LabelSelector
		matchConditions   int
		failurePolicy     *admissionv1.FailurePolicyType
		timeoutSeconds    *int32
		service           *admissionv1.ServiceReference
	}
	var specs []webhookSpec
	if ref.Kind == "MutatingWebhookConfiguration" {
		var config admissionv1.MutatingWebhookConfiguration
		if runtime.DefaultUnstructuredConverter.FromUnstructured(obj, &config) != nil {
			return nil
		}
		for _, w := range config.Webhooks {
			specs = append(specs, webhookSpec{w.Name, w.Rules, w.NamespaceSelector, w.ObjectSelector, len(w.MatchConditions), w.FailurePolicy, w.TimeoutSeconds, w.ClientConfig.Service})
		}
	} else {
		var config admissionv1.ValidatingWebhookConfiguration
		if runtime.DefaultUnstructuredConverter.FromUnstructured(obj, &config) != nil {
			return nil
		}
		for _, w := range config.Webhooks {
			specs = append(specs, webhookSpec{w.Name, w.Rules, w.NamespaceSelector, w.ObjectSelector, len(w.MatchConditions), w.FailurePolicy, w.TimeoutSeconds, w.ClientConfig.Service})
		}
	}
	out := make([]admissionWebhook, 0, len(specs))
	for _, spec := range specs {
		ns := labels.Everything()
		if spec.namespaceSelector != nil {
			selector, err := metav1.LabelSelectorAsSelector(spec.namespaceSelector)
			if err != nil {
				continue
			}
			ns = selector
		}
		// The API server defaults: failurePolicy Fail, timeoutSeconds 10.
		failurePolicy := string(admissionv1.Fail)
		if spec.failurePolicy != nil {
			failurePolicy = string(*spec.failurePolicy)
		}
		timeout := int32(10)
		if spec.timeoutSeconds != nil {
			timeout = *spec.timeoutSeconds
		}
		create, _ := podRuleOperations(spec.rules)
		out = append(out, admissionWebhook{
			configuration: ref, name: spec.name, mutating: ref.Kind == "MutatingWebhookConfiguration",
			podCreate: create, namespace: ns,
			objectSelector:  spec.objectSelector != nil && (len(spec.objectSelector.MatchLabels) > 0 || len(spec.objectSelector.MatchExpressions) > 0),
			matchConditions: spec.matchConditions > 0,
			failurePolicy:   failurePolicy, timeoutSeconds: timeout, service: spec.service,
		})
	}
	return out
}

func (p *CacheProvider) admissionWebhookCandidatesFact(issue Issue, access podTemplateAccess) *issuesapi.DiagnosticFact {
	if p == nil || p.cache == nil {
		return nil
	}
	if issue.Reason == "WebhookUnavailable" {
		return p.namedWebhookFact(issue, access)
	}
	return p.createTimeoutFact(issue, access)
}

// namedWebhookFact describes the webhook a failed call names. The message
// proves the call was made, so its scope is not re-checked.
func (p *CacheProvider) namedWebhookFact(issue Issue, access podTemplateAccess) *issuesapi.DiagnosticFact {
	blocker, ok := k8s.ParseAdmissionBlocker(issue.Message)
	if !ok || blocker.WebhookName == "" {
		return nil
	}
	timedOut := admissionWebhookCallTimedOut.MatchString(issue.Message)
	var lines []string
	var refs []Ref
	for _, w := range p.admissionWebhooks(access).webhooks {
		if w.name != blocker.WebhookName {
			continue
		}
		line, lineRefs, _ := p.describeAdmissionWebhook(w, timedOut, false, access)
		lines = append(lines, line)
		refs = append(refs, lineRefs...)
	}
	if len(lines) == 0 {
		return nil
	}
	return &issuesapi.DiagnosticFact{
		Type:       factAdmissionWebhookCandidates,
		Message:    namedWebhookMessage(blocker.WebhookName, lines),
		Confidence: issuesapi.ConfidenceHigh,
		Refs:       limitRefs(dedupeRefs(refs), maxDiagnosticRefs),
	}
}

// namedWebhookMessage presents the named webhook. Webhook names are unique
// only within a configuration, so when several declare the name the error
// does not say which one was called.
func namedWebhookMessage(name string, lines []string) string {
	if len(lines) == 1 {
		return "Failing call: " + lines[0] + "."
	}
	return fmt.Sprintf("The error names webhook %s, which %d configurations declare; it does not say which one was called: %s.", name, len(lines), strings.Join(lines, ". "))
}

// createTimeoutFact lists the webhooks that match Pod creation in the
// issue's namespace. The timeout names no webhook, so they are candidates.
func (p *CacheProvider) createTimeoutF
```

### Core Architecture Module: `internal/k8s/connection_state.go`
```
package k8s

import (
	"context"
	"crypto/rand"
	"crypto/x509"
	"errors"
	"io"
	"net"
	"strconv"
	"strings"
	"sync"
	"time"

	apierrors "k8s.io/apimachinery/pkg/api/errors"
)

// ConnectionState represents the current connection status to the cluster
type ConnectionState string

const (
	switchStoppedErrorType                 = "switch-stopped"
	StateConnected         ConnectionState = "connected"
	StateDisconnected      ConnectionState = "disconnected"
	StateConnecting        ConnectionState = "connecting"
)

// ConnectionStatus holds detailed information about the cluster connection
type ConnectionStatus struct {
	State       ConnectionState `json:"state"`
	Context     string          `json:"context"`
	ClusterName string          `json:"clusterName,omitempty"`
	Error       string          `json:"error,omitempty"`
	ErrorType   string          `json:"errorType,omitempty"` // config, auth, auth-rejected, auth-plugin-stuck, rbac, network, timeout, tls, unknown
	ProgressMsg string          `json:"progressMessage,omitempty"`
	// DisconnectedAt is when this context stopped working (RFC 3339, UTC).
	// It survives retries and their changing errors, and clears on connect,
	// so the UI can say how long the cluster has been down. Set by
	// SetConnectionStatus; callers leave it empty.
	DisconnectedAt string `json:"disconnectedAt,omitempty"`

	// ConnectionID names the admitted connection Radar is serving: one
	// admission of one cluster, unique for this process and across restarts.
	// Empty while nothing is serving. Set by the publisher; callers leave it empty.
	ConnectionID string `json:"connectionId,omitempty"`

	// APIUnreachableSince is set while the serving connection's API server has
	// stopped answering (RFC 3339, UTC). The connection stays connected and
	// keeps serving its last known state; the field clears when the server
	// answers again. Absent means no signal: reachable, or an older Radar.
	// Set by the publisher; callers leave it empty.
	APIUnreachableSince string `json:"apiUnreachableSince,omitempty"`
}

var (
	bootNonce = rand.Text()[:10]

	// Guarded by connectionStatusMu.
	serving              *Connection
	connectionAdmissions uint64
	admissionsClosed     bool
)

// ServingConnectionID returns the admitted connection Radar is serving, or ""
// while nothing is serving (a switch, rescope or rebuild is between its point
// of no return and its admission).
func ServingConnectionID() string {
	connectionStatusMu.RLock()
	defer connectionStatusMu.RUnlock()
	return servingIDLocked()
}

func servingIDLocked() string {
	if serving == nil {
		return ""
	}
	return serving.id
}

func retireServingLocked() io.Closer {
	if serving == nil {
		return nil
	}
	conn := serving
	serving = nil
	if conn.done != nil {
		close(conn.done)
		conn.done = nil
	}
	if slot := conn.integrations.Swap(nil); slot != nil {
		return slot.set
	}
	return nil
}

// RetireServingConnection is the point of no return: called before any
// destructive teardown, it clears the serving ID so no request can be admitted
// against a half-retired connection. A connected status becomes connecting.
func RetireServingConnection() {
	connectionStatusMu.Lock()
	if serving == nil {
		connectionStatusMu.Unlock()
		return
	}
	set := retireServingLocked()
	status := connectionStatus
	if status.State == StateConnected {
		status.State = StateConnecting
	}
	status.ConnectionID = ""
	status.APIUnreachableSince = ""
	connectionStatus = status
	connectionStatusMu.Unlock()
	if set != nil {
		// A panicking member must not stop the teardown that follows retirement.
		safeReset("integrations", func() { _ = set.Close() })
	}
	notifyConnectionChange(status)
}

// CloseConnectionAdmissions retires the serving connection for good: after it,
// no publication can admit a new one. Shutdown calls it before tearing down.
func CloseConnectionAdmissions() {
	connectionStatusMu.Lock()
	admissionsClosed = true
	connectionStatusMu.Unlock()
	RetireServingConnection()
}

// outageStart carries DisconnectedAt from one status to the next: it starts
// when a context first reports disconnected and holds through retries until
// the context connects or another context takes over.
func outageStart(prev, next ConnectionStatus, now time.Time) string {
	if next.State == StateConnected {
		return ""
	}
	if prev.DisconnectedAt != "" && prev.Context == next.Context {
		return prev.DisconnectedAt
	}
	if next.State == StateDisconnected {
		return now.UTC().Format(time.RFC3339)
	}
	return ""
}

// ConnectionChangeCallback is called when the connection status changes
type ConnectionChangeCallback func(status ConnectionStatus)

var (
	connectionStatus      ConnectionStatus
	connectionStatusMu    sync.RWMutex
	connectionCallbacks   []ConnectionChangeCallback
	connectionCallbacksMu sync.RWMutex
	clusterLivenessProbe  = defaultClusterLivenessProbe
)

// GetConnectionStatus returns the current connection status
func GetConnectionStatus() ConnectionStatus {
	connectionStatusMu.RLock()
	defer connectionStatusMu.RUnlock()
	return connectionStatus
}

// RegisterIntegrationBuilder is called at process setup before any admission
// can run. The builder prepares the integration set without remote probes.
func RegisterIntegrationBuilder(build func(context.Context, *Connection) (io.Closer, func())) {
	buildIntegrations = build
}

type AdmissionReason uint8

const (
	AdmissionStartup AdmissionReason = iota
	AdmissionSwitch
	AdmissionRescope
)

type AdmissionEvent struct {
	Reason   AdmissionReason
	Context  string
	SwitchID string
}

var admissionEffect func(AdmissionEvent)

// RegisterAdmissionEffect is called during process setup. The effect runs under
// the operation gate, so it must not start another synchronous context operation.
func RegisterAdmissionEffect(effect func(AdmissionEvent)) {
	admissionEffect = effect
}

// ReplaceIntegrations publishes a prepared replacement for the serving build.
// Settings writers hold the context operation gate. Retirement also takes
// connectionStatusMu, since shutdown does not wait for that gate.
func ReplaceIntegrations(conn *Connection, before, after io.Closer) bool {
	connectionStatusMu.Lock()
	defer connectionStatusMu.Unlock()
	if admissionsClosed || conn == nil || serving != conn || conn.Integrations() != before {
		return false
	}
	conn.integrations.Store(&integrationSlot{set: after})
	return true
}

var buildIntegrations func(context.Context, *Connection) (io.Closer, func())

// AdmitStartup uses the same gate as a settings commit. The startup build can
// warm its caches while a user is editing offline settings.
func AdmitStartup(operation context.Context, conn *Connection, status ConnectionStatus) bool {
	contextOpMu.Lock()
	defer contextOpMu.Unlock()
	return Admit(operation, conn, status, AdmissionStartup, "")
}

// Admit publishes the exact build initialized for this operation. The caller
// holds the context operation gate through the effect and status notification.
// A rejected candidate is closed.
func Admit(operation context.Context, conn *Connection, status ConnectionStatus, reason AdmissionReason, switchID string) bool {
	return admit(operation, conn, status, reason, switchID, buildIntegrations)
}

func admit(operation context.Context, conn *Connection, status ConnectionStatus, reason AdmissionReason, switchID string, build func(context.Context, *Connection) (io.Closer, func())) bool {
	if conn == nil || operation.Err() != nil {
		conn.Close()
		return false
	}
	var set io.Closer
	var start func()
	if build != nil {
		set, start = build(operation, conn)
	}

	clientMu.RLock()
	connectionStatusMu.Lock()
	if admissionsClosed || serving != nil || Current() != conn || operation.Err() != nil {
		connectionStatusMu.Unlock()
		clientMu.RUnlock()
		if set != nil {
			safeReset("integrations", func() { _ = set.Close() })
		}
		conn.Close()
		return false
	}
	conn.integrations.Store(&integrationSlot{set: set})
	connectionAdmissions++
	conn.id = bootNonce + "-" + strconv.FormatUint(connectionAdmissions, 10)
	conn.done = make(chan struct{})
	conn.apiUnreachableSince = time.Time{}
	serving = conn
	id, done := conn.id, conn.done
	status, changed := updateConnectionStatusLocked(status)
	connectionStatusMu.Unlock()
	clientMu.RUnlock()
	if admissionEffect != nil {
		admissionEffect(AdmissionEvent{Reason: reason, Context: status.Context, SwitchID: switchID})
	}
	if changed {
		connectionStatusChanged(status)
	}
	if start != nil {
		start()
	}
	if settings := reachabilitySettings.Load(); settings != nil {
		go watchReachability(conn, id, done, *settings)
	}
	return true
}

// SetConnectionStatus updates health and progress for the installed build.
func SetConnectionStatus(status ConnectionStatus) {
	SetConnectionStatusIfCurrent(context.Background(), status)
}

// SetConnectionStatusIfCurrent keeps a late bootstrap or liveness probe from
// overwriting a status published after its operation was cancelled.
func SetConnectionStatusIfCurrent(operation context.Context, status ConnectionStatus) bool {
	connectionStatusMu.Lock()
	if operation.Err() != nil || status.State == StateConnected && serving == nil {
		connectionStatusMu.Unlock()
		return false
	}
	status, changed := updateConnectionStatusLocked(status)
	connectionStatusMu.Unlock()
	if changed {
		connectionStatusChanged(status)
	}
	return true
}

func updateConnectionStatusLocked(status ConnectionStatus) (ConnectionStatus, bool) {
	status.DisconnectedAt = outageStart(connectionStatus, status, time.Now())
	status.ConnectionID = servingIDLocked()
	status.APIUnreachableSince = apiUnreachableSinceLocked(status)
	if connectionStatus == status {
		return status, false
	}
	connectionStatus = status

	// Owed survives a failed recovery probe with a different classification.
	switch {
	case status.State == StateConnected || status.ErrorType == switchStoppedErrorType:
		runtimeAuthRecoveryOwed.Store(false)
	case status.State == StateDisconnected && isAuthClassification(status.ErrorType):
		runtimeAuthRecoveryOwed.Stor
```

### Core Architecture Module: `internal/k8s/coredns_rules.go`
```
package k8s

import (
	"sort"
	"strings"
	"unicode"
	"unicode/utf8"

	corev1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/labels"
)

const (
	// MaxCoreDNSRuleExcerpts caps how many rules one response carries.
	MaxCoreDNSRuleExcerpts = 5
	// maxCoreDNSRuleChars caps one rule's text, in bytes.
	maxCoreDNSRuleChars = 400
	coreDNSCorefileKey  = "Corefile"
)

// CoreDNSRuleExcerpt is a rewrite or template rule copied from a stored CoreDNS
// Corefile. It is text from a ConfigMap, not a statement about what CoreDNS
// does: Radar does not know whether the rule runs or whether CoreDNS loaded
// this version of the file.
type CoreDNSRuleExcerpt struct {
	Namespace string
	Name      string
	Key       string
	// Line is the 1-based line of the rule's first line within the key.
	Line int
	Text string
	// Truncated is set when Text was cut at the length cap or the rule's block
	// never closed.
	Truncated bool
}

// CoreDNSRuleExcerpts returns the rewrite and template rules stored in
// kube-system CoreDNS ConfigMaps, ordered by ConfigMap name and then file
// order, capped at MaxCoreDNSRuleExcerpts. omitted is how many more exist.
//
// Callers show these only where DNS is already the subject (observed DNS
// symptoms, a recent CoreDNS change) and gate them on the caller's access to
// kube-system ConfigMaps.
func CoreDNSRuleExcerpts(cache *ResourceCache) (excerpts []CoreDNSRuleExcerpt, omitted int) {
	if cache == nil || cache.ConfigMaps() == nil {
		return nil, 0
	}
	cms, err := cache.ConfigMaps().ConfigMaps("kube-system").List(labels.Everything())
	if err != nil {
		logConfigListError("ConfigMap", "kube-system", err)
		return nil, 0
	}
	var coreDNS []*corev1.ConfigMap
	for _, cm := range cms {
		if cm != nil && strings.Contains(strings.ToLower(cm.Name), "coredns") {
			coreDNS = append(coreDNS, cm)
		}
	}
	sort.Slice(coreDNS, func(i, j int) bool { return coreDNS[i].Name < coreDNS[j].Name })
	for _, cm := range coreDNS {
		for _, rule := range corefileRules(cm.Data[coreDNSCorefileKey]) {
			if len(excerpts) == MaxCoreDNSRuleExcerpts {
				omitted++
				continue
			}
			excerpts = append(excerpts, CoreDNSRuleExcerpt{
				Namespace: cm.Namespace,
				Name:      cm.Name,
				Key:       coreDNSCorefileKey,
				Line:      rule.line,
				Text:      rule.text,
				Truncated: rule.truncated,
			})
		}
	}
	return excerpts, omitted
}

type corefileRule struct {
	line      int
	text      string
	truncated bool
}

// corefileRules copies every rewrite and template directive that sits directly
// inside a server block (or snippet), with its block when it has one. Blocks are
// counted the way CoreDNS's parser counts them: every "{" token opens one and
// every "}" token closes one. It reads structure only and never interprets a
// rule.
func corefileRules(corefile string) []corefileRule {
	rawLines := strings.Split(corefile, "\n")
	excerpt := func(first, last int) (string, bool) {
		lines := make([]string, 0, last-first+1)
		for _, l := range rawLines[first-1 : last] {
			lines = append(lines, strings.TrimSpace(l))
		}
		text := strings.Join(lines, "\n")
		if len(text) <= maxCoreDNSRuleChars {
			return text, false
		}
		cut := maxCoreDNSRuleChars
		for cut > 0 && !utf8.RuneStart(text[cut]) {
			cut--
		}
		return text[:cut], true
	}

	var (
		rules []corefileRule
		depth int
		// openLine is the first line of the rule being collected, 0 when none.
		openLine int
	)
	finish := func(lastLine int, truncated bool) {
		text, cut := excerpt(openLine, lastLine)
		rules = append(rules, corefileRule{line: openLine, text: text, truncated: truncated || cut})
		openLine = 0
	}
	tokens := corefileTokens(corefile)
	for i := 0; i < len(tokens); i++ {
		t := tokens[i]
		newLine := i == 0 || tokens[i-1].endLine < t.line
		if depth == 0 && newLine {
			if next := corefileBraceless(tokens, i); next > i {
				// The rest of the file is this server's directives.
				depth, i = 1, next-1
				continue
			}
		}
		// A directive ends at the first line break outside its own block.
		if openLine != 0 && newLine && depth == 1 {
			finish(tokens[i-1].endLine, false)
		}
		// A directive starts on a new line, or straight after the brace that
		// opened the server block.
		atStart := newLine || (i > 0 && tokens[i-1].text == "{")
		if openLine == 0 && atStart && depth == 1 && (t.text == "rewrite" || t.text == "template") {
			openLine = t.line
			continue
		}
		switch t.text {
		case "{":
			depth++
		case "}":
			if depth > 0 {
				depth--
			}
			if openLine != 0 && depth == 0 {
				// The server block closed on the rule's own line.
				finish(t.endLine, false)
			}
		}
	}
	if openLine != 0 {
		// Still inside the rule's block at the end of the file: it never closed.
		finish(tokens[len(tokens)-1].endLine, depth > 1)
	}
	return rules
}

// corefileBraceless handles the one form CoreDNS accepts without braces: a
// server block may list its addresses and then its directives with no "{" at
// all, in which case its directives run to the end of the file. Given the index
// of a top-level line, it returns the index of that server's first directive
// token, or from when the line opens a block the usual way or is an import.
func corefileBraceless(tokens []corefileToken, from int) int {
	if tokens[from].text == "import" || tokens[from].text == "}" {
		return from
	}
	// Addresses run to the end of their line, or on to the next while one ends
	// with a comma.
	i := from
	for i < len(tokens) && tokens[i].text != "{" {
		more := strings.HasSuffix(tokens[i].text, ",")
		i++
		if !more && i < len(tokens) && tokens[i-1].endLine < tokens[i].line {
			break
		}
	}
	if i >= len(tokens) || tokens[i].text == "{" {
		return from
	}
	return i
}

type corefileToken struct {
	text string
	// line is the 1-based line the token starts on; endLine is where it ends,
	// which differs only for quoted text that spans lines.
	line, endLine int
}

// corefileTokens splits a Corefile the way CoreDNS's own lexer does
// (github.com/coredns/caddy, caddyfile/lexer.go):
//   - whitespace separates tokens;
//   - a double quote at the start of a token opens quoted text, which may span
//     lines and ends the token at the closing quote; \" is a literal quote;
//   - "#" outside quotes starts a comment. At the start of a token it runs to
//     the end of the line; inside a token it runs to the next whitespace.
func corefileTokens(corefile string) []corefileToken {
	var (
		tokens                   []corefileToken
		val                      []rune
		line                     = 1
		start                    int
		comment, quoted, escaped bool
		started                  bool
	)
	emit := func() {
		tokens = append(tokens, corefileToken{text: string(val), line: start, endLine: line})
		val, started = val[:0], false
	}
	for _, ch := range corefile {
		if quoted {
			if !escaped {
				if ch == '\\' {
					escaped = true
					continue
				}
				if ch == '"' {
					quoted = false
					emit()
					continue
				}
			}
			if escaped && ch != '"' {
				val = append(val, '\\')
			}
			val = append(val, ch)
			escaped = false
			if ch == '\n' {
				line++
			}
			continue
		}
		if unicode.IsSpace(ch) {
			if ch == '\r' {
				continue
			}
			if started {
				// The lexer forgets a comment when it returns a token, so one
				// that began inside a token ends at the next whitespace.
				emit()
				comment = false
			}
			if ch == '\n' {
				line++
				comment = false
			}
			continue
		}
		if ch == '#' {
			comment = true
		}
		if comment {
			continue
		}
		if !started {
			started, start = true, line
			if ch == '"' {
				quoted = true
				continue
			}
		}
		val = append(val, ch)
	}
	if started {
		emit()
	}
	return tokens
}

```

### Core Architecture Module: `internal/k8s/restart_loop.go`
```
package k8s

import (
	"fmt"
	"strings"
	"time"

	corev1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/types"

	"github.com/skyhook-io/radar/pkg/health"
	"github.com/skyhook-io/radar/pkg/issuesapi"
)

// Restart-loop issue continuity. A container stuck restarting cycles through
// states that each look like a different problem on a single poll: Waiting
// (CrashLoopBackOff), Running but not ready (readiness), Unhealthy events
// (liveness), Terminated with exit 0, and Running+Ready between crashes. Read
// tick by tick, the pod row changed category (and therefore issue id) on every
// cycle and dropped out entirely on the healthy-looking ticks, so downstream
// alerting saw thousands of open/resolve generations for one ongoing problem.
//
// This classifier is issue-layer only. It decides that one crashloop row stays
// present, with stable severity, for the whole loop; it does not change the
// pod's health level (pkg/health), which still reports what the pod is doing
// right now.
const (
	// restartLoopWindow is how long after its last termination a restarting
	// container is still treated as looping. It is the hysteresis: the issue
	// clears this long after the last crash. Long enough to bridge kubelet
	// backoff (max 5m) and loops whose Running phase lasts many minutes before
	// the next liveness kill.
	restartLoopWindow = 30 * time.Minute
	// restartLoopStaleGap separates one continuous loop from an old termination
	// followed by a fresh start, e.g. a node that was down for a while. Twice
	// the kubelet's maximum backoff, matching pkg/health's stale-crash guard.
	restartLoopStaleGap = 10 * time.Minute
	// restartLoopMinRestarts is the restart count from which a recent
	// termination reads as a loop rather than a one-off crash. RestartCount is
	// cumulative over the container's life, so this approximates a rate: a
	// container that restarted three times last month and once a minute ago
	// also qualifies, for at most restartLoopWindow.
	restartLoopMinRestarts = 3
	// restartLoopFastRun is the run length below which a loop is "fast": the
	// container spends most of its time down or in backoff. It is the
	// kubelet's own line: a container that runs longer than 10 minutes has its
	// crash backoff reset.
	restartLoopFastRun = 10 * time.Minute
	// restartLoopImpactShare is the share of a workload's pods that must be
	// looping for a fast loop to be critical.
	restartLoopImpactShare = 0.5
	// restartLoopProbeMessageMax caps the probe output copied into evidence;
	// exec probes can print arbitrary amounts.
	restartLoopProbeMessageMax = 300
)

// restartLoop is the evidence behind an active restart loop, taken from one
// container so every field describes the same termination.
type restartLoop struct {
	container string
	sidecar   bool
	init      bool
	// status is the looping container's status, for diagnoses that need it.
	status corev1.ContainerStatus
	// memoryLimit reports whether the container declares a memory limit.
	memoryLimit bool
	// podMemoryLimit reports a pod-level memory limit (spec.resources), which
	// caps the combined use of every container in the pod, including this one.
	podMemoryLimit bool
	restartCount   int32
	lastExitCode   int32
	lastReason     string
	lastFinishedAt time.Time
	// lastRun is how long the terminated run lasted; zero when the container
	// never started (StartError) or the runtime did not record a start.
	lastRun time.Duration
	// lastStartedAt is when the last terminated run started; zero when it
	// never started.
	lastStartedAt time.Time
	// lastMessage is the runtime's message for the last termination; for a
	// start failure it is the actual error (e.g. exec: no such file).
	lastMessage string
	liveness    *probeFailure
	readiness   *probeFailure
	startup     *probeFailure
}

// activeRestartLoop reports the container keeping this pod in a restart loop.
//
// Eligible containers are those the kubelet keeps restarting: regular
// containers whose effective restartPolicy is Always, native sidecars (init
// containers with restartPolicy=Always), and ordinary init containers that
// keep failing while the pod is still Pending (Init:CrashLoopBackOff). Job
// workers (OnFailure/Never) retry by design and are excluded.
//
// The exit code is deliberately ignored for regular containers and sidecars.
// The kubelet backs off restarts after any exit, and a liveness kill with a
// graceful shutdown ends Completed/0, so requiring a non-zero exit misses the
// loops that flap the most. An ordinary init container that exits 0 has done
// its job, so only its failures count. OOMKilled terminations count too; the
// row then classifies as oom_killed through its last termination reason.
//
// When several containers qualify, the one that terminated most recently is
// the one actively failing; a container that looped earlier and has since
// recovered can still qualify for the rest of the window and must not be the
// one named. Ties keep status order (regular containers before sidecars).
func activeRestartLoop(pod *corev1.Pod, probes map[string]probeFailure, now time.Time) (restartLoop, bool) {
	// A pod being deleted stops its containers on purpose: a rollout or
	// drain SIGTERM ends Completed/0 and is not a crash.
	if pod == nil || pod.DeletionTimestamp != nil || (pod.Status.Phase != corev1.PodRunning && pod.Status.Phase != corev1.PodPending) {
		return restartLoop{}, false
	}
	var best restartLoop
	found := false
	consider := func(loop restartLoop, ok bool) {
		if ok && (!found || loop.lastFinishedAt.After(best.lastFinishedAt)) {
			best, found = loop, true
		}
	}
	for i := range pod.Status.ContainerStatuses {
		cs := &pod.Status.ContainerStatuses[i]
		if containerRestartsAlways(pod, cs.Name) {
			consider(containerRestartLoop(cs, now))
		}
	}
	for i := range pod.Status.InitContainerStatuses {
		cs := &pod.Status.InitContainerStatuses[i]
		loop, ok := containerRestartLoop(cs, now)
		if isNativeSidecarName(pod, cs.Name) {
			loop.sidecar = true
		} else {
			// An ordinary init container blocks the pod until it succeeds;
			// it loops only while the pod is still initializing and its
			// latest attempt failed.
			loop.init = true
			ok = ok && pod.Status.Phase == corev1.PodPending && loop.lastExitCode != 0
		}
		consider(loop, ok)
	}
	if !found {
		return restartLoop{}, false
	}
	best.podMemoryLimit = podHasMemoryLimit(pod)
	best.memoryLimit = containerHasMemoryLimit(pod, best.container)
	if best.podMemoryLimit && !containerDeclaresMemoryLimit(pod, best.container) {
		// The kubelet applies the pod limit to a container that sets none and
		// reports it in the container's status, so status can't tell an
		// inherited limit from the container's own here; the spec can.
		best.memoryLimit = false
	}
	return withProbeEvidence(best, pod, probes), true
}

func containerHasMemoryLimit(pod *corev1.Pod, name string) bool {
	// The enacted limit (status) wins: an in-place resize can set one the
	// spec no longer shows.
	for _, list := range [][]corev1.ContainerStatus{pod.Status.ContainerStatuses, pod.Status.InitContainerStatuses} {
		for i := range list {
			if list[i].Name == name && list[i].Resources != nil {
				if _, ok := list[i].Resources.Limits[corev1.ResourceMemory]; ok {
					return true
				}
			}
		}
	}
	for _, list := range [][]corev1.Container{pod.Spec.Containers, pod.Spec.InitContainers} {
		for i := range list {
			if list[i].Name == name {
				_, ok := list[i].Resources.Limits[corev1.ResourceMemory]
				return ok
			}
		}
	}
	return false
}

func containerDeclaresMemoryLimit(pod *corev1.Pod, name string) bool {
	for _, list := range [][]corev1.Container{pod.Spec.Containers, pod.Spec.InitContainers} {
		for i := range list {
			if list[i].Name == name {
				_, positive := explicitMemoryLimit(list[i].Resources.Limits)
				return positive
			}
		}
	}
	return false
}

// podHasMemoryLimit reports a declared pod-level memory limit. Only a pod whose
// spec.resources sets one has it: the kubelet can fill status.resources from
// the containers' values on a pod without one. When declared, the enacted value
// in status wins over the spec, as for containers. A zero limit sets no cap.
func podHasMemoryLimit(pod *corev1.Pod) bool {
	if pod.Spec.Resources == nil {
		return false
	}
	if _, declared := pod.Spec.Resources.Limits[corev1.ResourceMemory]; !declared {
		return false
	}
	if pod.Status.Resources != nil {
		if _, ok := pod.Status.Resources.Limits[corev1.ResourceMemory]; ok {
			_, positive := explicitMemoryLimit(pod.Status.Resources.Limits)
			return positive
		}
	}
	_, positive := explicitMemoryLimit(pod.Spec.Resources.Limits)
	return positive
}

// otherContainerActiveOOM reports an active OOM on any container other than
// the named one. A sibling's OOM owns the pod's row over a different
// container's loop; the loop container's own OOM does not veto its loop.
func otherContainerActiveOOM(pod *corev1.Pod, name string, now time.Time) bool {
	for _, cs := range health.ActiveOOMKilledContainers(pod, now) {
		if cs.Name != name {
			return true
		}
	}
	// Init containers and native sidecars, as health.PodHasActiveOOMKilled
	// judges them: a current OOM, or a last one not yet recovered from.
	for _, cs := range pod.Status.InitContainerStatuses {
		if cs.Name == name {
			continue
		}
		if cs.State.Terminated != nil && cs.State.Terminated.Reason == "OOMKilled" {
			return true
		}
		if t := cs.LastTerminationState.Terminated; t != nil && t.Reason == "OOMKilled" {
			if cs.State.Terminated != nil && cs.State.Terminated.ExitCode == 0 {
				continue
			}
			if r := cs.State.Running; r != nil && !r.StartedAt.IsZero() && now.Sub(r.StartedAt.Time) > 5*time.Minute {
				continue
			}
			return true
		}
	}
	return false
}

// oomStatuses is the container an OOM loop's limit diagnosis should examine:
// the looping regular container, or nil (the pod's active OOMs) otherwise.
func (l restartLoop) oomStatuses() []corev1.ContainerStatus {
	if l.lastReason != "OOMKilled"
```

### Core Architecture Module: `internal/kueuequeues/membership.go`
```
// Package kueuequeues decides which Kueue Workloads belong to a queue, from
// what the Workloads and LocalQueues say now. It reads no cache and checks no
// access: callers hand it the objects the caller could read, and say where
// the LocalQueues were read.
//
// A Workload belongs to a ClusterQueue in two independent ways. Submission:
// its spec.queueName names a LocalQueue in its namespace whose current
// spec.clusterQueue is the ClusterQueue. Reservation: its
// status.admission.clusterQueue names the ClusterQueue. Submission is a join
// through the LocalQueue as it is now, by name; it says nothing about which
// LocalQueue the Workload was submitted through, nor where it pointed then.
// A Workload belongs to a LocalQueue by submission only: its spec.queueName
// names it, in its namespace.
//
// The cases the two ways disagree on are answered as they are reported:
//   - A LocalQueue re-created to point at another ClusterQueue while a
//     Workload still reports its reservation in the old one: the Workload
//     belongs to the old ClusterQueue by reservation and to the new one by
//     submission, and its row in either names both.
//   - A finished Workload still reporting its admission belongs by
//     reservation: the record names the ClusterQueue, though Kueue released
//     the quota and leaves it out of its own counts.
//   - A Workload being deleted keeps its membership until it is gone: Kueue
//     holds its quota until its finalizer runs.
//   - A Workload belonging both ways is one member with both kinds.
package kueuequeues

import (
	"cmp"
	"slices"
	"strings"

	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
)

type Kind string

const (
	Submission  Kind = "submission"
	Reservation Kind = "reservation"
)

type Member struct {
	Workload  *unstructured.Unstructured
	Kinds     []Kind
	QueueName string
	// SubmittedTo is the ClusterQueue the Workload's LocalQueue points at now,
	// when Radar read that LocalQueue, and LocalQueueUID that LocalQueue's
	// UID: a LocalQueue re-created under the same name is another one.
	SubmittedTo   string
	LocalQueueUID string
	// LocalQueueUnread: the Workload names a LocalQueue in a namespace whose
	// LocalQueues Radar didn't read, so whether it was submitted here is
	// unknown.
	LocalQueueUnread bool
	ReservedIn       string
	// Finished members sort after the others (see Key).
	Finished bool
}

func (m Member) Has(kind Kind) bool { return slices.Contains(m.Kinds, kind) }

type LocalQueues interface {
	// Get returns LocalQueue namespace/name, nil when it doesn't exist, and
	// whether Radar read the LocalQueues in namespace at all.
	Get(namespace, name string) (localQueue *unstructured.Unstructured, read bool)
}

func QueueName(w *unstructured.Unstructured) string {
	name, _, _ := unstructured.NestedString(w.Object, "spec", "queueName")
	return name
}

func ReservedIn(w *unstructured.Unstructured) string {
	name, _, _ := unstructured.NestedString(w.Object, "status", "admission", "clusterQueue")
	return name
}

func LocalQueueTarget(lq *unstructured.Unstructured) string {
	name, _, _ := unstructured.NestedString(lq.Object, "spec", "clusterQueue")
	return name
}

// ClusterQueueMembers returns the workloads that belong to clusterQueue,
// each once, in no particular order: set Finished, then Sort. workloads may hold any Workloads, members or not,
// and the same Workload more than once.
func ClusterQueueMembers(clusterQueue string, workloads []*unstructured.Unstructured, localQueues LocalQueues) []Member {
	members := make([]Member, 0, len(workloads))
	seen := make(map[string]bool, len(workloads))
	for _, w := range workloads {
		if w == nil || seen[identity(w)] {
			continue
		}
		seen[identity(w)] = true
		m := Member{Workload: w, QueueName: QueueName(w), ReservedIn: ReservedIn(w)}
		if m.QueueName != "" {
			lq, read := localQueues.Get(w.GetNamespace(), m.QueueName)
			m.LocalQueueUnread = !read
			if lq != nil {
				m.SubmittedTo, m.LocalQueueUID = LocalQueueTarget(lq), string(lq.GetUID())
			}
		}
		if clusterQueue != "" && m.SubmittedTo == clusterQueue {
			m.Kinds = append(m.Kinds, Submission)
		}
		if clusterQueue != "" && m.ReservedIn == clusterQueue {
			m.Kinds = append(m.Kinds, Reservation)
		}
		if len(m.Kinds) > 0 {
			members = append(members, m)
		}
	}
	return members
}

// LocalQueueMembers returns the workloads submitted to localQueue, each
// once, in no particular order: set Finished, then Sort.
func LocalQueueMembers(localQueue *unstructured.Unstructured, workloads []*unstructured.Unstructured) []Member {
	namespace, name := localQueue.GetNamespace(), localQueue.GetName()
	members := make([]Member, 0, len(workloads))
	seen := make(map[string]bool, len(workloads))
	for _, w := range workloads {
		if w == nil || seen[identity(w)] || w.GetNamespace() != namespace || QueueName(w) != name || name == "" {
			continue
		}
		seen[identity(w)] = true
		members = append(members, Member{Workload: w, Kinds: []Kind{Submission}, QueueName: name, SubmittedTo: LocalQueueTarget(localQueue), LocalQueueUID: string(localQueue.GetUID()), ReservedIn: ReservedIn(w)})
	}
	return members
}

// identity tells Workloads apart: by UID, or by name for an object without
// one.
func identity(w *unstructured.Unstructured) string {
	if uid := string(w.GetUID()); uid != "" {
		return uid
	}
	return w.GetNamespace() + "/" + w.GetName()
}

// Key orders members: unfinished before finished, then namespace, name and
// UID. Alphabetical on purpose within each, so that no order of the list is
// mistaken for the order Kueue admits Workloads in; by default Kueue keeps
// finished Workloads until their owner goes, so they would otherwise bury
// the rest.
func Key(m Member) string {
	rank := "0"
	if m.Finished {
		rank = "1"
	}
	return strings.Join([]string{rank, m.Workload.GetNamespace(), m.Workload.GetName(), string(m.Workload.GetUID())}, "\x00")
}

// Sort orders members by Key, after their Finished flags are set. Each key
// is built once.
func Sort(members []Member) {
	type keyed struct {
		key    string
		member Member
	}
	sorted := make([]keyed, len(members))
	for i, m := range members {
		sorted[i] = keyed{Key(m), m}
	}
	slices.SortFunc(sorted, func(a, b keyed) int { return cmp.Compare(a.key, b.key) })
	for i, k := range sorted {
		members[i] = k.member
	}
}

// Counts are the numbers of members, each way. A member that belongs both
// ways counts once in Members and once in each of the others, so Submission
// and Reservation don't add up to Members. States counts members by the
// state stateOf gives them; a member without one isn't counted there.
type Counts struct {
	Members     int            `json:"members"`
	Submission  int            `json:"submission"`
	Reservation int            `json:"reservation"`
	States      map[string]int `json:"states"`
}

func Count(members []Member, stateOf func(Member) string) Counts {
	c := Counts{Members: len(members), States: map[string]int{}}
	for _, m := range members {
		if m.Has(Submission) {
			c.Submission++
		}
		if m.Has(Reservation) {
			c.Reservation++
		}
		if stateOf == nil {
			continue
		}
		if state := stateOf(m); state != "" {
			c.States[state]++
		}
	}
	return c
}

// Filter keeps the members that belong in kind's way ("" for any) and whose
// state stateOf gives is state ("" for any).
func Filter(members []Member, kind Kind, state string, stateOf func(Member) string) []Member {
	if kind == "" && state == "" {
		return members
	}
	out := make([]Member, 0, len(members))
	for _, m := range members {
		if (kind == "" || m.Has(kind)) && (state == "" || stateOf(m) == state) {
			out = append(out, m)
		}
	}
	return out
}

// Page returns up to limit of members (sorted by Key) whose key sorts after
// after ("" for the first page), and whether more follow. Paging by key
// rather than position keeps a member from appearing twice while its key
// stays the same; a member that joins before the key of a page already read
// is missed until the list is read again from the start. A member's key
// changes once, when it finishes: one returned among the unfinished members
// that finishes before the traversal reaches the finished ones is returned
// again there, so readers merge pages by UID, keeping the later row.
func Page(members []Member, after string, limit int) (page []Member, more bool) {
	start := 0
	if after != "" {
		start, _ = slices.BinarySearchFunc(members, after, func(m Member, key string) int {
			if Key(m) <= key {
				return -1
			}
			return 1
		})
	}
	end := min(start+limit, len(members))
	return members[start:end], end < len(members)
}

```

### Core Architecture Module: `internal/resourceactions/engine.go`
```
package resourceactions

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"slices"
	"strings"
	"sync"
	"time"

	apierrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime/schema"
	"k8s.io/client-go/dynamic"
	"k8s.io/client-go/kubernetes"

	"github.com/skyhook-io/radar/pkg/k8score"
	pkgactions "github.com/skyhook-io/radar/pkg/resourceactions"
	"github.com/skyhook-io/radar/pkg/resourceid"
)

// GVRResolver resolves a Kubernetes GroupVersionResource from discovery.
type GVRResolver func(group, kind, resource string) (schema.GroupVersionResource, bool)

// Permission describes one Kubernetes RBAC requirement evaluated by /access.
type Permission struct {
	Group       string
	Resource    string
	Subresource string
	Verb        string
}

// FactsCollector computes best-effort preview facts (such as autoscaler or
// gitops) using the live UID-verified object already read by Prepare, avoiding
// an extra cluster GET. Facts never enter the digest.
type FactsCollector func(ctx context.Context, def ActionDefinition, target pkgactions.ResolvedTarget, targetObj any) map[string]pkgactions.Fact

// ActionCall carries request-bound clients, target, caller identity, clock, and
// optional preview fact collector into a single engine invocation.
type ActionCall struct {
	Client       dynamic.Interface
	TypedClient  kubernetes.Interface
	ResolveGVR   GVRResolver
	Target       pkgactions.TargetRef
	Caller       pkgactions.CallerIdentity
	Now          time.Time
	CollectFacts FactsCollector
	// ExpectedUID is set during execute so Prepare can report target_replaced
	// before applicability checks when the target was recreated.
	ExpectedUID string
}

// PreparedAction is the output of shared Prepare, consumed by both Preview and Execute.
type PreparedAction struct {
	Target        pkgactions.ResolvedTarget
	Summary       string
	Changes       []pkgactions.Change
	Warnings      []pkgactions.Warning
	Detail        any
	Preconditions []Precondition
	DigestInput   DigestInput
	Noop          bool
	// TargetObject holds the live UID-verified object read by Prepare
	// (*unstructured.Unstructured or typed runtime object like *corev1.Pod).
	// It stays strictly internal (off the wire and outside pkg/resourceactions)
	// so preview fact collectors can reuse it without another cluster GET.
	TargetObject any
	// State holds private write inputs built by Prepare and dispatched directly
	// by Execute without re-crossing the wire.
	State any
}

// ExecuteResult is returned by an action's Dispatch or Replay handler.
// Replayed marks a matching duplicate receipt recovered during Dispatch (such
// as AlreadyExists on CronJob trigger) so Execute omits executedAs rather than
// attributing the current caller.
type ExecuteResult struct {
	Outcome  pkgactions.ExecuteOutcome
	Effects  []pkgactions.Effect
	Replayed bool
}

// EvidenceLookup is returned by an action's read-only Replay/evidence check.
// Matched reports verified attempt evidence; EvidenceDestroyed reports that the
// sole evidence carrier (for example, a native restart target workload) is gone
// or replaced with a different UID so /observe returns terminal unknown instead
// of polling forever. Execute ignores EvidenceDestroyed and falls through to
// Prepare so missing or replaced targets still report target_not_found or
// target_replaced.
type EvidenceLookup struct {
	Result            *ExecuteResult
	Matched           bool
	EvidenceDestroyed bool
}

// ActionDefinition binds one D4 reviewable action by its canonical ActionID.
// Key and Family are populated from the canonical Registry on Engine.Register.
type ActionDefinition struct {
	ID               ActionID
	Key              ActionKey
	ActionVersion    int
	Family           Family
	Scope            pkgactions.TargetScope
	NeedsTypedClient bool
	ParametersSchema func() map[string]any
	Permissions      []Permission
	ResolveGVR       func(resolver GVRResolver) (schema.GroupVersionResource, string, error)
	DecodeParams     func(raw json.RawMessage) (any, error)
	ValidateGuard    func(pre Precondition) error
	Prepare          func(ctx context.Context, call ActionCall, params any) (*PreparedAction, error)
	Replay           func(ctx context.Context, call ActionCall, digest string, pres []Precondition, executionID string) (EvidenceLookup, error)
	Dispatch         func(ctx context.Context, call ActionCall, prepared *PreparedAction, digest string, pres []Precondition, executionID string) (*ExecuteResult, error)
	useSharedCatalog bool
}

// CatalogEntry builds the static, caller-independent D4 catalog entry for d.
func (d ActionDefinition) CatalogEntry() pkgactions.CatalogEntry {
	if d.useSharedCatalog {
		if entry, ok := pkgactions.LookupCatalogEntry(d.ID); ok {
			return entry
		}
	}
	schema := map[string]any{
		"type":                 "object",
		"properties":           map[string]any{},
		"additionalProperties": false,
	}
	if d.ParametersSchema != nil {
		schema = d.ParametersSchema()
	}
	return pkgactions.CatalogEntry{
		ID:               d.ID,
		ActionVersion:    d.ActionVersion,
		Family:           d.Family,
		Verb:             d.Key.Verb,
		Scope:            d.Scope,
		ParametersSchema: schema,
		Observe:          d.Replay != nil,
	}
}

// ResolveTargetGVR resolves the action's GVR and apiVersion string.
func (d ActionDefinition) ResolveTargetGVR(resolver GVRResolver) (schema.GroupVersionResource, string, error) {
	if d.ResolveGVR != nil {
		return d.ResolveGVR(resolver)
	}
	if b, ok := resourceid.BuiltinForKind(d.Key.Kind); ok && b.Group == d.Key.Group && b.Version != "" {
		gvr := schema.GroupVersionResource{Group: b.Group, Version: b.Version, Resource: b.Resource}
		return gvr, gvr.GroupVersion().String(), nil
	}
	if resolver != nil {
		if gvr, ok := resolver(d.Key.Group, d.Key.Kind, ""); ok && gvr.Version != "" {
			return gvr, gvr.GroupVersion().String(), nil
		}
	}
	return schema.GroupVersionResource{}, "", ErrAPIVersionUnavailable("API version for " + string(d.ID) + " is not available in this cluster")
}

// Engine executes D4 catalog, preview, execute, and observe requests over the
// registered reviewable actions, sourcing canonical ID/Key/Family metadata from
// Registry.
type Engine struct {
	registry *Registry
	byID     map[ActionID]ActionDefinition
}

// NewEngine creates an empty D4 action engine backed by the default canonical Registry.
func NewEngine() *Engine {
	return &Engine{
		registry: Default(),
		byID:     make(map[ActionID]ActionDefinition),
	}
}

func (e *Engine) newAction(id ActionID) (ActionDefinition, error) {
	entry, ok := e.registry.LookupByID(id)
	if !ok {
		return ActionDefinition{}, fmt.Errorf("resourceactions: action %q is not registered in canonical Registry", id)
	}
	cat, ok := pkgactions.LookupCatalogEntry(id)
	if !ok {
		return ActionDefinition{}, fmt.Errorf("resourceactions: action %q is not in shared public catalog", id)
	}
	if entry.Family != cat.Family || entry.Key.Verb != cat.Verb {
		return ActionDefinition{}, fmt.Errorf("resourceactions: action %q metadata drifted between Registry (%s/%s) and public catalog (%s/%s)", id, entry.Family, entry.Key.Verb, cat.Family, cat.Verb)
	}
	return ActionDefinition{
		ID:               entry.ID,
		Key:              entry.Key,
		ActionVersion:    cat.ActionVersion,
		Family:           entry.Family,
		Scope:            cat.Scope,
		useSharedCatalog: true,
	}, nil
}

// Register adds one reviewable action definition keyed by its canonical ID in
// the Registry, populating Key and Family from that single source of truth.
func (e *Engine) Register(def ActionDefinition) error {
	if def.ID == "" && def.Key.Valid() {
		def.ID = def.Key.ID()
	}
	entry, ok := e.registry.LookupByID(def.ID)
	if !ok {
		return fmt.Errorf("resourceactions: action %q is not registered in canonical Registry", def.ID)
	}
	def.ID = entry.ID
	def.Key = entry.Key
	def.Family = entry.Family
	if def.ActionVersion <= 0 {
		def.ActionVersion = 1
	}
	if def.Scope == "" {
		def.Scope = pkgactions.ScopeNamespaced
	}
	if def.useSharedCatalog {
		cat, ok := pkgactions.LookupCatalogEntry(def.ID)
		if !ok {
			return fmt.Errorf("resourceactions: action %q is not in shared public catalog", def.ID)
		}
		if (def.Replay != nil) != cat.Observe {
			return fmt.Errorf("resourceactions: action %q observe mismatch: Replay!=nil is %v, catalog Observe is %v", def.ID, def.Replay != nil, cat.Observe)
		}
	}
	if _, dup := e.byID[def.ID]; dup {
		return fmt.Errorf("resourceactions: duplicate engine action %q", def.ID)
	}
	if def.Prepare == nil || def.Dispatch == nil {
		return fmt.Errorf("resourceactions: action %q requires Prepare and Dispatch", def.ID)
	}
	e.byID[def.ID] = def
	return nil
}

// Lookup returns the reviewable ActionDefinition for id.
func (e *Engine) Lookup(id ActionID) (ActionDefinition, bool) {
	def, ok := e.byID[id]
	return def, ok
}

// ActionIDs returns sorted ActionIDs registered in this engine.
func (e *Engine) ActionIDs() []ActionID {
	ids := make([]ActionID, 0, len(e.byID))
	for id := range e.byID {
		ids = append(ids, id)
	}
	slices.Sort(ids)
	return ids
}

// Catalog returns the static, caller-independent D4 catalog sorted by ActionID.
func (e *Engine) Catalog() pkgactions.CatalogResponse {
	ids := e.ActionIDs()
	entries := make([]pkgactions.CatalogEntry, 0, len(ids))
	for _, id := range ids {
		entries = append(entries, e.byID[id].CatalogEntry())
	}
	return pkgactions.CatalogResponse{
		ContractVersion: pkgactions.ContractVersion,
		Actions:         entries,
	}
}

var (
	defaultEngineOnce sync.Once
	defaultEngine     *Engine
)

// DefaultEngine returns the process-wide D4 engine populated with all enabled
// reviewable actions.
func DefaultEngine() *Engine {
	defaultEngineOnce.Do(func() {
		defaultEngine = NewDefaultEngine()
	})
	return defaultEngine
}

// NewDefaultEngine constructs a fresh D4 engine populated with all enabled
// reviewabl
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2784** (2026-11-27): **GitOps tree: a nested Flux HelmRelease or Kustomization reads Radar's estimate, not its own status (suspended shows Healthy)**
  *Symptoms*: ## Describe the bug  In the GitOps tree of a Flux Kustomization, the Flux objects it applies (a child HelmRelease or Kustomization) are graded by Radar's topology instead of by their own status. A suspended child HelmRelease reads **Healthy**, and the header counts it among the healthy resources; on a real cluster we also saw one read **Unknown** while it upgraded. On its own page the same object reads Suspended.  The child is a declared node: `nodeFromTopology` gets the empty health of the Flux inventory entry and falls back to `healthFromTopology` ([builder.go#L311](https://github.com/skyhook-io/radar/blob/e02bbdaa3c06e36e13bdc02d7dc85975290f0b7c/pkg/gitops/tree/builder.go#L311)). The tree API shows it: the child's `healthSource` is `radar`, while the GitRepository and HelmRepository in the same tree read `controller`. The child's own `Ready` condition and `spec.suspend` are recorded only as data (`recordFluxReady`), never as its health.  On one cluster, 24 nested Flux nodes read this way.  ## To reproduce  1. A cluster with Flux, for example `./scripts/gitops-demo.sh up`. 2. Apply a Kustomization that applies a HelmRelease. This uses Flux's own example, pinned to a commit that works with Flux v2.4:     ```yaml    apiVersion: source.toolkit.fluxcd.io/v1    kind: GitRepository    metadata:      name: nested-example      namespace: flux-system    spec:      interval: 10m      url: https://github.com/fluxcd/flux2-kustomize-helm-example      ref:        commit: 386ef7488e05575d

- **Issue #2689** (2026-11-20): **Release Desktop workflow fails due to Go toolchain version mismatch**
  *Symptoms*: ## Describe the bug  The Release Desktop GitHub Actions workflow is failing during dependency installation because the project is using Go 1.26.11 while a required dependency (`github.com/goreleaser/nfpm/v2@v2.49.0`) requires Go >= 1.27.4.  The failing job is `Release Desktop` for run `117535128137` / job `132767922940` (`https://github.com/skyhook-io/radar/actions/runs/43406103414/job/132767922940`).  ## To reproduce  1. Trigger the `Release Desktop` GitHub Actions workflow. 2. The job reaches the Go dependency installation step for `nfpm`. 3. The workflow exits with code 1 before producing the desktop artifacts.  ## Expected behavior  The Release Desktop workflow should complete successfully with the required Go toolchain version and produce the expected desktop release artifacts (`.tar.gz`, `.deb`, `.rpm`, `.AppImage`).  ## Screenshots  Not applicable.  ## Diagnostics (optional)  <details><summary>Diagnostics snapshot</summary>  <!-- Paste here -->  </details>  - Radar version: not specified - Kubernetes: not applicable to this CI release job  ## Logs  ```text go: downloading github.com/goreleaser/nfpm v1.10.3 go: downloading github.com/goreleaser/nfpm/v2 v2.49.0 go: github.com/goreleaser/nfpm/v2/cmd/nfpm@latest: github.com/goreleaser/nfpm/v2@v2.49.0 requires go >= 1.27.4 (running go 1.26.11; GOTOOLCHAIN=local) ##[error]Process completed with exit code 1. ```  ## Additional context  This appears to be a CI/toolchain mismatch rather than a code regression in the app itself.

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

### Incident Patch 1: `df8d8867` (2026-12-02)
**Commit Message**: Stop the workload Timeline tab crashing when you pick a second event (#3047)

## Why

On a workload's Timeline tab, select one event in the list, then select
another. The tab crashes with "Maximum update depth exceeded" (minified
React error #185) and the error boundary replaces it. Any two ordinary
rows do it, for example a Deployment's Available and Ready changes.

`TimelineSwimlanes` kept the selection in two places: the host's
`selectedEventId` and its own `drawer` state. Two effects copied it
between them, one in each direction. When the host changed the selection
from A to B, both effects ran in the same commit. The copy back still
saw drawer A and sent A to the host, so the effects kept swapping A and
B. The workload tab hits this because its event list changes the
selection while the swimlane above it already has an event open. The
main /timeline page only changes selection from inside the swimlane.

Patching the two effects would mean more guards on code that is already
hard to follow, so this removes the second copy instead.

## What changes

All in `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.tsx`:

- When a host passes `onSelectedEventChange`, it owns the 

**File**: `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.scroll.test.tsx` (modified, +7/-4)
```diff
@@ -1,5 +1,5 @@
 // @vitest-environment jsdom
-import { act } from 'react'
+import { act, useState } from 'react'
 import { createRoot, type Root } from 'react-dom/client'
 import { afterEach, beforeEach, expect, it, vi } from 'vitest'
 import type { TimelineEvent } from '../../types'
@@ -38,10 +38,13 @@ it('scrolls the marker of an event opened from a link into view', () => {
   expect(scrolled[0].hasAttribute('data-selected-event')).toBe(true)
 })
 
+function SelectionHost() {
+  const [selected, setSelected] = useState<string | null>(null)
+  return <TimelineSwimlanes events={events} grouping="flat" selectedEventId={selected} onSelectedEventChange={setSelected} />
+}
+
 it('does not scroll when the user opens an event by clicking its marker', () => {
-  act(() => root.render(
-    <TimelineSwimlanes events={events} grouping="flat" selectedEventId={null} onSelectedEventChange={() => {}} />,
-  ))
+  act(() => root.render(<SelectionHost />))
   const marker = host.querySelector<HTMLButtonElement>('button[aria-label^="● Modified"]')
   expect(marker).not.toBeNull()
   act(() => marker!.click())
```

**File**: `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.selection.test.tsx` (added, +332/-0)
```diff
@@ -0,0 +1,332 @@
+// @vitest-environment jsdom
+import { act, useEffect, useState } from 'react'
+import { createRoot, type Root } from 'react-dom/client'
+import { afterEach, beforeEach, describe, expect, it, vi, type MockInstance } from 'vitest'
+import type { TimelineEvent } from '../../types'
+import { TimelineSwimlanes, type TimeWindow } from './TimelineSwimlanes'
+import type { PinnedLaneRef } from '../../utils/resource-hierarchy'
+
+const now = Date.now()
+const events: TimelineEvent[] = ['a', 'b', 'c'].map((name, i) => ({
+  id: `ev-${name}`, timestamp: new Date(now - (i + 1) * 10 * 60_000).toISOString(), source: 'informer',
+  kind: 'Deployment', namespace: 'shop', name, eventType: 'update',
+}))
+
+let host: HTMLDivElement
+let root: Root
+let consoleError: MockInstance<typeof console.error>
+let reports: (string | null)[]
+
+// The workload Timeline tab's shape: the host owns the selection, a second
+// surface (the event list) changes it, and the compact swimlane mirrors it.
+function Host({ compact, initial = null, focusOnMount }: { compact: boolean; initial?: string | null; focusOnMount?: string }) {
+  const [selected, setSelected] = useState<string | null>(initial)
+  // Like the workload tab opening a reported event: the host's own mount effect
+  // runs after the swimlane's, so the swimlane first restores `initial`.
+  useEffect(() => { if (focusOnMount) setSelected(focusOnMount) }, [focusOnMount])
+  return (
+    <>
+      {events.map((e) => (
+        <button key={e.id} data-list-row={e.id} onClick={() => setSelected(selected === e.id ? null : e.id)} />
+      ))}
+      <output data-selected={selected ?? ''} />
+      <TimelineSwimlanes
+        events={events}
+        grouping="flat"
+        compact={compact}
+        selectedEventId={selected}
+        onSelectedEventChange={(id) => {
+          reports.push(id)
+          // Inside act() a report/restore ping-pong never trips React's update
+          // depth limit, so without this cap a regression hangs instead of failing.
+          if (reports.length > 20) throw new Error(`selection loop: ${reports.slice(-4).join(' -> ')}`)
+          setSelected(id)
+        }}
+      />
+    </>
+  )
+}
+
+const clickListRow = (id: string) => act(() => host.querySelector<HTMLButtonElement>(`[data-list-row="${id}"]`)!.click())
+const hostSelection = () => host.querySelector('output')!.getAttribute('data-selected') || null
+const highlightedMarkers = () => host.querySelectorAll('[data-selected-event]').length
+
+beforeEach(() => {
+  ;(globalThis as { IS_REACT_ACT_ENVIRONMENT?: boolean }).IS_REACT_ACT_ENVIRONMENT = true
+  reports = []
+  consoleError = vi.spyOn(console, 'error')
+  globalThis.ResizeObserver ??= class { observe() {} unobserve() {} disconnect() {} } as unknown as typeof ResizeObserver
+  Element.prototype.scrollIntoView = vi.fn()
+  host = document.createElement('div')
+  document.body.appendChild(host)
+  root = createRoot(host)
+})
+
+afterEach(() => {
+  act(() => root.unmount())
+  host.remove()
+  consoleError.mockRestore()
+})
+
+it.each([true, false])('follows each new selection from another surface without bouncing back (compact=%s)', (compact) => {
+  act(() => root.render(<Host compact={compact} />))
+
+  for (const id of ['ev-a', 'ev-b', 'ev-c', 'ev-a']) {
+    clickListRow(id)
+    expect(hostSelection()).toBe(id)
+    expect(highlightedMarkers()).toBe(1)
+  }
+  expect(reports).toEqual([])
+  expect(consoleError).not.toHaveBeenCalled()
+})
+
+it('closes when the other surface clears the selection, and reopens', () => {
+  act(() => root.render(<Host compact />))
+
+  clickListRow('ev-b')
+  clickListRow('ev-b')
+  expect(hostSelection()).toBeNull()
+  expect(highlightedMarkers()).toBe(0)
+
+  clickListRow('ev-b')
+  expect(hostSelection()).toBe('ev-b')
+  expect(highlightedMarkers()).toBe(1)
+  expect(consoleError).not.toHaveBeenCalled()
+})
+
+it('still reports a marker click and its close to the host', () => {
+  act(() => root.render(<Host compact={false} />))
+  const marker = () => host.querySelector<HTMLButtonElement>('button[aria-label^="● Modified"]')!
+
+  act(() => marker().click())
+  const opened = hostSelection()
+  expect(opened).not.toBeNull()
+  expect(reports).toEqual([opened])
+
+  act(() => marker().click())
+  expect(hostSelection()).toBeNull()
+  expect(reports).toEqual([opened, null])
+  expect(consoleError).not.toHaveBeenCalled()
+})
+
+// Events are 10, 20 and 30 minutes old; a marker's accessible name ends with its age.
+const markerFor = (id: string) => {
+  const age = `${(events.findIndex((e) => e.id === id) + 1) * 10}m ago`
+  return [...host.querySelectorAll<HTMLButtonElement>('button[aria-label^="● Modified"]')].find((b) => b.getAttribute('aria-label')!.includes(age))!
+}
+const highlightedIs = (id: string) => markerFor(id).closest('[data-selected-event]') != null || markerFor(id).hasAttribute('data-selected-event')
+
+it('follows the list back to an event it showed before a marker 
```

**File**: `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.test.tsx` (modified, +0/-82)
```diff
@@ -12,7 +12,6 @@ import {
   clusterBreakdown,
   clusterDrawerState,
   resolveEventCluster,
-  restoreIsPending,
   eventSeverityRank,
   windowInsideGap,
   computeAutoExpandedLanes,
@@ -712,87 +711,6 @@ describe('resolveEventCluster (restore a persisted event id to its drawer state)
   })
 })
 
-describe('restoreIsPending (URL ↔ drawer reconciliation guard)', () => {
-  // [selectedEventId, drawerSelectedId, settledId, expectedPending, why]
-  // dismissedId defaults to null (3-arg call) — the pre-dismissal behavior.
-  const cases: [string | null, string | null, string | null, boolean, string][] = [
-    [null, null, null, false, 'no id to restore'],
-    ['X', null, null, true, 'fresh id, drawer closed, never settled — restore must win over strip'],
-    ['X', null, 'X', false, 'already resolved/ruled-out — report is free to sync the URL'],
-    ['X', 'X', 'X', false, 'drawer already shows it'],
-    ['Y', 'X', null, false, 'open drawer (showing X) is authoritative even for a different id'],
-    ['Y', null, 'X', true, 'a NEW fresh id (Y) is pending even though a prior id (X) settled'],
-  ]
-  it.each(cases)('selected=%s drawer=%s settled=%s → pending=%s (%s)', (sel, drawer, settled, want) => {
-    expect(restoreIsPending(sel, drawer, settled)).toBe(want)
-  })
-
-  // [selectedEventId, drawerSelectedId, settledId, dismissedId, expectedPending, why]
-  const dismissedCases: [string | null, string | null, string | null, string | null, boolean, string][] = [
-    ['X', null, null, 'X', false, 'user just dismissed X — the not-yet-stripped ?event=X must NOT read as a pending restore (no reopen; report free to strip)'],
-    ['X', null, null, 'Y', true, 'a different id (Y) was dismissed — X is still a genuine pending restore'],
-    ['X', 'X', null, 'X', false, 'open drawer already shows X (dismissed is moot while open)'],
-    ['X', null, 'X', 'X', false, 'settled AND dismissed — still not pending'],
-  ]
-  it.each(dismissedCases)(
-    'selected=%s drawer=%s settled=%s dismissed=%s → pending=%s (%s)',
-    (sel, drawer, settled, dismissed, want) => {
-      expect(restoreIsPending(sel, drawer, settled, dismissed)).toBe(want)
-    },
-  )
-})
-
-// The restore effect and the report effect share ONE decision: attempt a restore
-// (open) exactly when restoreIsPending is true; report/strip the URL exactly when
-// it's false. The dismissed-id ref set on a user close (and cleared when the
-// selection settles to null) is what lets a user close win over the ?event= echo
-// without losing deep-link / history-nav restore. This models the two ref rules
-// the component applies (set-on-close, clear-on-null) around that shared predicate.
-describe('drawer close vs echo state machine (dismissed-id)', () => {
-  // Faithful mirror of the component's two dismissed-id ref rules:
-  //   - user close records the open id
-  //   - selection settling to null clears it
-  const onClose = (openId: string): string => openId
-  const onSelectionSettledNull = (): string | null => null
-
-  it('open → close → echo(same id) stays closed across the not-yet-stripped ?event=', () => {
-    // Drawer open on D, URL ?event=D. User closes: dismissed := D, drawer closes,
-    // but selectedEventId is still D (the strip hasn't landed).
-    let dismissed: string | null = onClose('D')
-    // Restore effect must NOT reopen; report effect IS free to strip → both driven
-    // by restoreIsPending === false.
-    expect(restoreIsPending('D', null, null, dismissed)).toBe(false)
-    // A live poll re-renders mid-strip with selectedEventId still echoing D — still
-    // suppressed (the echo can't ride the poll into a reopen).
-    expect(restoreIsPending('D', null, null, dismissed)).toBe(false)
-    // Strip lands: selection settles to null → dismissed clears.
-    dismissed = onSelectionSettledNull()
-    expect(dismissed).toBeNull()
-  })
-
-  it('close then genuinely re-select the SAME id → restore attempts (opens)', () => {
-    let dismissed: string | null = onClose('D')
-    expect(restoreIsPending('D', null, null, dismissed)).toBe(false) // close wins
-    dismissed = onSelectionSettledNull() // strip settled → cleared
-    // User selects D again: fresh id, drawer closed, nothing dismissed → restore.
-    expect(restoreIsPending('D', null, null, dismissed)).toBe(true)
-  })
-
-  it('back/forward to the SAME id after close → restore attempts (history is not an echo)', () => {
-    let dismissed: string | null = onClose('D')
-    expect(restoreIsPending('D', null, null, dismissed)).toBe(false)
-    dismissed = onSelectionSettledNull() // the URL passed through clean, clearing dismissed
-    // History nav re-drives ?event=D → the cleared dismissal lets it restore.
-    expect(restoreIsPending('D', null, null, dismissed)).toBe(true)
-  })
-
-  it('ruled-out-id retry (A2) is unaffected: a settled miss stays non-pending regardless of dismissal', () => {
-    // settledId === want (ruled out) keeps it non-pending; dismissal is or
```

**File**: `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.tsx` (modified, +141/-192)
```diff
@@ -510,30 +510,6 @@ export function resolveEventCluster(
   return null
 }
 
-/** URL ↔ drawer reconciliation guard. A `selectedEventId` (mount deep-link OR a
- *  post-mount back/forward nav) must win over the "sync the drawer's id back to
- *  the URL" effect until its restore attempt settles — otherwise a transient
- *  closed-drawer null strips the param before the (possibly still-loading) rows
- *  can resolve it. Pending stays true only while the drawer is CLOSED and the id
- *  hasn't been resolved-or-ruled-out yet (`settledId`); an OPEN drawer is
- *  authoritative, so the report effect is free to sync the URL to it. A
- *  `dismissedId` (the id the user just closed) is NOT pending: the close is
- *  authoritative, so the report effect must be free to strip the param even
- *  before the URL has caught up — otherwise the still-present ?event=<id> echoes
- *  back as a fresh restore and reopens the drawer. Pure + exported for tests. */
-export function restoreIsPending(
-  selectedEventId: string | null,
-  drawerSelectedId: string | null,
-  settledId: string | null,
-  dismissedId: string | null = null,
-): boolean {
-  if (selectedEventId == null) return false
-  if (drawerSelectedId != null) return false
-  if (selectedEventId === settledId) return false
-  if (selectedEventId === dismissedId) return false
-  return true
-}
-
 export interface TimelineSwimlanesProps {
   events: TimelineEvent[]
   isLoading?: boolean
@@ -610,14 +586,13 @@ export interface TimelineSwimlanesProps {
   onTogglePin?: (ref: PinnedLaneRef) => void
   // App-group name click → host navigates to the Applications page (?app=<key>).
   onAppClick?: (appKey: string) => void
-  // Observable drawer selection, for URL routing. When the host wires these,
-  // every drawer open/select/close (cluster row switches included) reports the
-  // SELECTED event id upward (close → null); and a non-null `selectedEventId` on
-  // a closed drawer is restored once lanes are built — resolved against the
-  // current render (same window/filters → same clustering → deterministic) via
-  // resolveEventCluster. An id absent after data settles reports null once (the
-  // host strips the stale param). Absent → the drawer stays fully internal and
-  // behavior is byte-identical.
+  // Host-owned selection, for URL routing. When the host passes
+  // onSelectedEventChange it owns the selection: `selectedEventId` is what the
+  // swimlane shows (resolved against the current render via resolveEventCluster),
+  // and every open, member switch and close calls onSelectedEventChange instead of
+  // changing anything here. An id that is on no rendered row once loading has
+  // settled is reported as null (the host strips the stale param). Without the
+  // callback the selection stays internal.
   selectedEventId?: string | null
   onSelectedEventChange?: (id: string | null) => void
   // True while the retained view is in LIVE mode (window latched to now, polling
@@ -779,20 +754,28 @@ export function TimelineSwimlanes({ events, isLoading, onResourceClick, viewMode
   const containerRef = useRef<HTMLDivElement>(null)
   const [zoom, setZoom] = useState(1)
   const [panOffset, setPanOffset] = useState(0)
-  // The detail drawer. A single marker opens a one-event drawer (today's exact
-  // panel); a cluster pill opens the SAME drawer carrying all N members so none
-  // is unreachable. `selectedId` is the member whose detail is shown.
-  const [drawer, setDrawer] = useState<{ events: TimelineEvent[]; selectedId: string } | null>(null)
-  // The id the user just closed, so the restore effect doesn't reopen it from a
-  // not-yet-stripped ?event= echo. Set on any user close (X / Escape / re-click),
-  // cleared when the selection settles to null or a new drawer opens.
-  const dismissedIdRef = useRef<string | null>(null)
-  // The member currently detailed — drives the marker/pill highlight so the pill
-  // whose cluster is open reads as selected.
-  const selectedEvent = useMemo(
-    () => (drawer ? drawer.events.find((e) => e.id === drawer.selectedId) ?? null : null),
-    [drawer],
-  )
+  // The selected event. A host that passes onSelectedEventChange owns it through
+  // selectedEventId; otherwise it lives here. Every user action goes through
+  // selectEvent and the drawer is derived from the selection, so there is one
+  // copy of it and nothing to keep in sync.
+  const hostOwnsSelection = onSelectedEventChange != null
+  const [internalSelectedId, setInternalSelectedId] = useState<string | null>(null)
+  const selectedId = hostOwnsSelection ? (selectedEventId ?? null) : internalSelectedId
+  // The id the user last picked in this swimlane. Its marker is already in view,
+  // so only a selection made elsewhere (a link, the host's list) scrolls to it.
+  const pickedHereRef = useRef<string | null>(null)
+  const selectEvent = useCallback((id: string | null) => {
+    pickedHereRef.current = id
+    if (onSelectedEventChange) onSelec
```

---

### Incident Patch 2: `1a439049` (2026-12-01)
**Commit Message**: Fix flaky TestDynamicGetRetryHitStandsDuringPromotion (#3054)

TestDynamicGetRetryHitStandsDuringPromotion failed once on CI with
`fixture already synced` and passed on rerun.

**Cause.** The fixture keeps the namespace's dynamic store loading by
holding its initial list until the test sets `allowNamespace`. It
matched that list as `Limit == 0`, but client-go's reflector pages its
initial list (`ResourceVersion="0"`, `Limit: 500` from the pager's
default page size), so the list was never held. The store synced in the
background, and the test only passed when its own `IsNamespaceSynced`
check ran first. Under load it lost that race: either `fixture already
synced`, or a first read that already saw the synced store (`reads=1`).

**Fix.** Hold every namespaced list except Radar's access probe (`Limit:
1`), the same condition the sibling fixtures in this file use.
Test-only; no production change.

**Testing.**
- Before: 12 failures in 200 runs (4 parallel `GOGC=1 go test -race
-cpu=2 -count=50` workers under 16 CPU spinners), both failure messages
seen.
- After: 0 in 200 under the same load; 40 shuffled `-race` runs of this
test with its two siblings pass.

**File**: `internal/mcp/resource_reads_consistency_test.go` (modified, +3/-1)
```diff
@@ -141,7 +141,9 @@ func TestDynamicGetRetryHitStandsDuringPromotion(t *testing.T) {
 			if !promote.Load() {
 				return true, nil, collectorRefusal(gvr.GroupResource(), "list", "")
 			}
-		} else if a.(ktesting.ListActionImpl).GetListOptions().Limit == 0 && !allowNamespace.Load() {
+		} else if a.(ktesting.ListActionImpl).GetListOptions().Limit != 1 && !allowNamespace.Load() {
+			// Hold every list but Radar's access probe (Limit 1): the
+			// reflector pages its initial list with Limit 500, not 0.
 			return true, nil, fmt.Errorf("initial list held")
 		}
 		return false, nil, nil
```

---

### Incident Patch 3: `c847bbf8` (2026-12-01)
**Commit Message**: Expose seven Flux reconcile operations as resource actions (#3043)

## Summary

Allow callers to preview and request reconciliation through the Resource
Actions API for Flux GitRepository, OCIRepository, HelmRepository,
HelmChart, Bucket, Kustomization, and HelmRelease.

## Behavior

- The approval binds the object and its configuration. Another
reconciliation request alone leaves that approval valid. Execution
writes a new `reconcile.fluxcd.io/requestedAt` annotation through the
same writer used by existing Radar operations.
- The receipt confirms Kubernetes stored that marker. Controller pickup
and convergence remain separate. A suspended object prompts the caller
to resume it. OCI-type HelmRepository objects and notification Alerts do
not have an API reconcile operation in this slice.
- The legacy single-object reconciliation route and existing
`manage_gitops` MCP tool keep their current behavior.

## Verification

- Focused Go and contract QA through `make test-changed`.
- Mounted tests cover named RBAC, CRD discovery, stale approvals, and
exact marker confirmation.
- Test EKS exercised all seven objects. The Flux source controller
reported the stored GitRepository marker in `l

**File**: `docs/resource-actions.md` (modified, +5/-3)
```diff
@@ -85,7 +85,8 @@ The preview digest has format `v1:sha256:<64-lowercase-hex>` over the determinis
   - `argoproj.io/Workflow/stop`: canonical SHA-256 of the live `spec` (`specHash`), alongside the `/spec/shutdown` change delta and target UID. Excludes `status.phase`, `status.startedAt`, `metadata.generation`, `metadata.resourceVersion`, and node progress so `Pending` -> `Running` transitions and controller status churn on the same unchanged Workflow keep the approval valid.
   - Restarts: canonical SHA-256 of the live pod template (failing closed with `422` if missing or empty), normalized `spec.replicas` (Deployment, StatefulSet, Rollout), full native `spec.strategy` or `spec.updateStrategy`, `spec.paused` (Deployment, Rollout), raw prior restart marker or cutoff (plus `alreadyCovered` for Rollouts), and for `spec.workloadRef` Rollouts the referenced workload identity/UID, raw `spec.workloadRef`, and referenced pod template hash.
   - `argoproj.io/Rollout/abort` and `argoproj.io/Rollout/retry`: `/status/abort` before/after transition, `operation`, `metadata.generation`, `status.currentPodHash`, and `status.stableRS` (`metadata.generation` conservatively binds spec changes without duplicating `spec.replicas`, `spec.strategy`, or `spec.paused`; volatile controller status fields such as `conditions`, `phase`, `currentStepIndex`, `pauseConditions`, `observedGeneration`, replica counts, and `resourceVersion` are excluded).
-- Excluded: `resourceVersion`, `facts`, `warnings`, display strings (`summary`, `message`), caller identity, and execute-time one-off values (generated restart timestamps, derived Job names, `executionId`).
+  - Flux `reconcile`: canonical SHA-256 of the non-empty live `spec` (failing closed with `422` if missing or empty); excludes prior `reconcile.fluxcd.io/requestedAt` annotations and status-only changes so concurrent reconcile requests (for example, from a Flux `Receiver` or another actor) do not invalidate an approved target and spec.
+- Excluded: `resourceVersion`, `facts`, `warnings`, display strings (`summary`, `message`), caller identity, and execute-time one-off values (generated restart or Flux reconcile timestamps, derived Job names, `executionId`).
 - Normalization rules:
   - Object keys are sorted lexicographically by UTF-8 byte order; arrays preserve element order.
   - Exact 64-bit signed (`int64`) and unsigned (`uint64`) integers encode in base-10 without fractional or exponent parts. Whole-valued finite `float64` numbers in `[-2^53, 2^53]` (`-9007199254740992` to `9007199254740992`) also encode in base-10 without fractional or exponent parts, and `-0.0` encodes as `0`. Other finite floats (fractional numbers and whole floats outside `[-2^53, 2^53]`) use shortest round-trip Go `%g` formatting. `NaN` and `Inf` are rejected.
@@ -94,7 +95,7 @@ The preview digest has format `v1:sha256:<64-lowercase-hex>` over the determinis
   - Omitted booleans (`spec.paused`, `spec.suspend`, `spec.unschedulable`) normalize to `false` for intent; omitted `spec.replicas` normalizes to `1` for intent. All scalar actions (scale, Deployment pause/resume, CronJob suspend/resume, Flux suspend/resume, and Node cordon/uncordon) use fresh `metadata.uid` + `metadata.resourceVersion` merge patches.
 - The opaque v1 digest binds the internally normalized changes and resolved inputs. A no-op preview retains its observed state in the digest, so drift in that state can still invalidate the approval.
 - Redaction by omission: raw pod templates, secret/env values, arbitrary annotation values, and per-value hashes/lengths are omitted from public `changes`, `detail`, errors, and logs. Rollback previews surface only bounded structural sections, container image transitions, and changed annotation keys.
-- Native restart timestamp display: on `apps/Deployment/restart`, `apps/StatefulSet/restart`, and `apps/DaemonSet/restart`, an existing `kubectl.kubernetes.io/restartedAt` annotation appears in `changes[].deltas[].before` only when it parses as a valid RFC3339 timestamp (including fractional nanoseconds). Invalid or arbitrary strings are suppressed (`before: null`) from preview output, while the raw annotation value remains bound in the canonical digest.
+- Native restart timestamp display: on `apps/Deployment/restart`, `apps/StatefulSet/restart`, and `apps/DaemonSet/restart`, an existing `kubectl.kubernetes.io/restartedAt` annotation appears in `changes[].deltas[].before` only when it parses as a valid RFC3339 timestamp (including fractional nanoseconds). Invalid or arbitrary strings are suppressed (`before: null`) from preview output, while the raw annotation value remains bound in the canonical digest. On Flux `reconcile`, `changes[].deltas[].before` is always `null` (the live prior `reconcile.fluxcd.io/requestedAt` value is read only to generate a distinct execute-time value and is neither shown in preview nor bound in the digest).
 - Golden digest vectors and consumer wire fixtures live in `pkg/resourceaction
```

**File**: `internal/resourceactions/engine_catalog_test.go` (modified, +34/-17)
```diff
@@ -112,13 +112,19 @@ func TestDefaultEngineCatalogMatchesSharedFixtureAndRegistry(t *testing.T) {
 	}
 }
 
-func TestPublicCatalogFluxSuspendResumeBidirectionalParity(t *testing.T) {
-	// Derive the authoritative Flux suspend/resume action set from pkg/gitops's
-	// single provider kind table via the internal provider helpers.
+func TestPublicCatalogFluxBidirectionalParity(t *testing.T) {
+	// Derive the authoritative public Flux action set from pkg/gitops's
+	// single provider kind table: suspend + resume for all kinds (16) plus
+	// reconcile for kinds where SupportsFluxReconcile is true (7) = 23.
 	wantFluxIDs := append(FluxActionIDs("suspend"), FluxActionIDs("resume")...)
+	for _, fk := range gitops.FluxKinds() {
+		if gitops.SupportsFluxReconcile(fk.Kind) {
+			wantFluxIDs = append(wantFluxIDs, ActionKey{Group: fk.GVR.Group, Kind: fk.Kind, Verb: "reconcile"}.ID())
+		}
+	}
 	slices.Sort(wantFluxIDs)
-	if wantCount := len(gitops.FluxKinds()) * 2; len(wantFluxIDs) != wantCount || wantCount != 16 {
-		t.Fatalf("provider Flux suspend/resume IDs = %d (want %d from %d kinds)", len(wantFluxIDs), wantCount, len(gitops.FluxKinds()))
+	if len(wantFluxIDs) != 23 {
+		t.Fatalf("provider public Flux IDs = %d (want 23)", len(wantFluxIDs))
 	}
 
 	// Collect every Flux entry in the dependency-light public catalog, checking
@@ -143,37 +149,48 @@ func TestPublicCatalogFluxSuspendResumeBidirectionalParity(t *testing.T) {
 	}
 	slices.Sort(gotFluxIDs)
 
-	// Exact bidirectional parity: public Flux entries == provider-derived suspend/resume IDs.
+	// Exact bidirectional parity: public Flux entries == provider-derived suspend/resume + reconcile IDs.
 	if !slices.Equal(gotFluxIDs, wantFluxIDs) {
-		t.Fatalf("public Flux catalog IDs drifted from provider-derived suspend/resume IDs:\npublic:   %v\nprovider: %v", gotFluxIDs, wantFluxIDs)
+		t.Fatalf("public Flux catalog IDs drifted from provider-derived IDs:\npublic:   %v\nprovider: %v", gotFluxIDs, wantFluxIDs)
 	}
 
-	// Internal registry Flux suspend/resume entries must match identically, while
-	// reconcile and sync-with-source stay out of the public catalog and DefaultEngine.
+	// Internal registry Flux entries must match identically for public actions, while
+	// Alert/reconcile and sync-with-source stay out of the public catalog and DefaultEngine.
 	reg := Default()
 	eng := DefaultEngine()
-	var regSuspendResume []ActionID
+	var regPublicFlux []ActionID
 	for _, id := range reg.FamilyActionIDs(FamilyFluxCD) {
 		entry, ok := reg.LookupByID(id)
 		if !ok {
 			t.Fatalf("missing registry entry %q", id)
 		}
 		switch entry.Key.Verb {
 		case "suspend", "resume":
-			regSuspendResume = append(regSuspendResume, id)
-		case "reconcile", "sync-with-source":
+			regPublicFlux = append(regPublicFlux, id)
+		case "reconcile":
+			if gitops.SupportsFluxReconcile(entry.Key.Kind) {
+				regPublicFlux = append(regPublicFlux, id)
+				continue
+			}
+			if _, ok := pkgactions.LookupCatalogEntry(id); ok {
+				t.Errorf("unsupported Flux reconcile action %q must not be in public catalog", id)
+			}
+			if _, ok := eng.Lookup(id); ok {
+				t.Errorf("unsupported Flux reconcile action %q must not be in DefaultEngine", id)
+			}
+		case "sync-with-source":
 			if _, ok := pkgactions.LookupCatalogEntry(id); ok {
-				t.Errorf("non-suspend Flux action %q must not be in public catalog", id)
+				t.Errorf("Flux sync-with-source action %q must not be in public catalog", id)
 			}
 			if _, ok := eng.Lookup(id); ok {
-				t.Errorf("non-suspend Flux action %q must not be in DefaultEngine", id)
+				t.Errorf("Flux sync-with-source action %q must not be in DefaultEngine", id)
 			}
 		default:
 			t.Errorf("unexpected Flux verb %q for %q", entry.Key.Verb, id)
 		}
 	}
-	slices.Sort(regSuspendResume)
-	if !slices.Equal(regSuspendResume, gotFluxIDs) {
-		t.Fatalf("registry Flux suspend/resume IDs = %v, want %v", regSuspendResume, gotFluxIDs)
+	slices.Sort(regPublicFlux)
+	if !slices.Equal(regPublicFlux, gotFluxIDs) {
+		t.Fatalf("registry public Flux IDs = %v, want %v", regPublicFlux, gotFluxIDs)
 	}
 }
```

**File**: `internal/resourceactions/flux_reconcile.go` (added, +190/-0)
```diff
@@ -0,0 +1,190 @@
+package resourceactions
+
+import (
+	"context"
+	"encoding/json"
+	"fmt"
+	"net/http"
+	"time"
+
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
+	"k8s.io/apimachinery/pkg/runtime/schema"
+	"k8s.io/apimachinery/pkg/types"
+
+	"github.com/skyhook-io/radar/pkg/gitops"
+	"github.com/skyhook-io/radar/pkg/k8score"
+	pkgactions "github.com/skyhook-io/radar/pkg/resourceactions"
+)
+
+func init() {
+	registerEngineActions(registerFluxReconcileActions)
+}
+
+var fluxReconcileAnnotationPath = []string{"metadata", "annotations", gitops.FluxReconcileRequestedAtAnnotation}
+
+type preparedFluxReconcileState struct {
+	gvr              schema.GroupVersionResource
+	apiVersion       string
+	targetUID        string
+	priorRequestedAt string
+}
+
+func registerFluxReconcileActions(e *Engine) error {
+	for _, fk := range gitops.FluxKinds() {
+		if !gitops.SupportsFluxReconcile(fk.Kind) {
+			continue
+		}
+		def, err := buildFluxReconcileAction(e, fk)
+		if err != nil {
+			return err
+		}
+		if err := e.Register(def); err != nil {
+			return err
+		}
+	}
+	return nil
+}
+
+func buildFluxReconcileAction(e *Engine, fk gitops.FluxKindEntry) (ActionDefinition, error) {
+	id := ActionKey{Group: fk.GVR.Group, Kind: fk.Kind, Verb: "reconcile"}.ID()
+	def, err := e.newAction(id)
+	if err != nil {
+		return ActionDefinition{}, err
+	}
+	ptr := k8score.JSONPointer(fluxReconcileAnnotationPath...)
+	def.Permissions = targetGetPatchPermissions(def.Key.Group, fk.GVR.Resource)
+	def.ValidateGuard = requireStrategyGuard(def.ID, PreconditionResourceVersion)
+	def.ResolveGVR = resolveServedGVR(def.Key.Group, def.Key.Kind, fk.GVR.Resource)
+
+	def.Prepare = func(ctx context.Context, call ActionCall, _ any) (*PreparedAction, error) {
+		gvr, apiVersion, live, uid, err := fetchDynamicTarget(ctx, def, call)
+		if err != nil {
+			return nil, err
+		}
+		targetDesc := formatTargetDesc(def.Key.Kind, call.Target.Namespace, call.Target.Name)
+		if !live.GetDeletionTimestamp().IsZero() {
+			return nil, ErrActionNotApplicable(targetDesc+" is terminating", nil)
+		}
+		if def.Key.Group == "source.toolkit.fluxcd.io" && def.Key.Kind == "HelmRepository" {
+			if err := rejectOCIHelmRepository(live, targetDesc, "reconcile requests are ignored by Flux; reconcile the consuming HelmChart or HelmRelease instead"); err != nil {
+				return nil, err
+			}
+		}
+		suspended, _, readErr := readBoolField(live.Object, "spec", "suspend")
+		if readErr != nil {
+			return nil, ErrActionNotApplicable(targetDesc+" has an unreadable /spec/suspend field", readErr)
+		}
+		if suspended {
+			return nil, ErrActionNotApplicable(targetDesc+" is suspended; resume it before requesting reconciliation", nil)
+		}
+		spec, err := readOptionalMapField(live.Object, "spec")
+		if err != nil || len(spec) == 0 {
+			return nil, ErrActionNotApplicable(targetDesc+" does not define a valid spec", err)
+		}
+		specHash, err := canonicalSHA256(spec)
+		if err != nil {
+			return nil, ErrTemporarilyUnavailable(http.StatusServiceUnavailable, "failed to hash target spec", err)
+		}
+
+		var priorRequestedAt string
+		rawAnn, found, err := unstructured.NestedFieldNoCopy(live.Object, fluxReconcileAnnotationPath...)
+		if err != nil {
+			return nil, ErrActionNotApplicable(targetDesc+" has an unreadable "+ptr+" annotation", err)
+		}
+		if found && rawAnn != nil {
+			prev, ok := rawAnn.(string)
+			if !ok {
+				return nil, ErrActionNotApplicable(targetDesc+" has an unreadable "+ptr+" annotation", fmt.Errorf("expected string, got %T", rawAnn))
+			}
+			priorRequestedAt = prev
+		}
+
+		target := pkgactions.ResolvedTarget{
+			Namespace:  call.Target.Namespace,
+			Name:       call.Target.Name,
+			UID:        uid,
+			APIVersion: apiVersion,
+		}
+		objRef := targetObjectRef(apiVersion, def.Key.Kind, call.Target.Namespace, call.Target.Name, uid)
+		digestChanges := []pkgactions.Change{{
+			Object:     objRef,
+			ChangeType: pkgactions.ChangeTypeUpdate,
+			Deltas:     []pkgactions.Delta{{Path: ptr, Before: nil, After: nil}},
+		}}
+		inputs := map[string]any{
+			"operation": "reconcile",
+			"specHash":  specHash,
+		}
+
+		return &PreparedAction{
+			Target:  target,
+			Summary: fmt.Sprintf("Request reconciliation for %s", targetDesc),
+			Changes: []pkgactions.Change{{
+				Object:     objRef,
+				ChangeType: pkgactions.ChangeTypeUpdate,
+				Deltas:     []pkgactions.Delta{{Path: ptr, Before: nil, After: "<generated-at-execute>"}},
+			}},
+			Preconditions: []Precondition{{
+				Object:          objRef,
+				Strategy:        PreconditionResourceVersion,
+				UID:             uid,
+				ResourceVersion: live.GetResourceVersion(),
+			}},
+			DigestInput:  buildDigestInput(def, target, map[string]any{}, digestChanges, inputs),
+			TargetObject: live,
+			State: preparedFluxReconcileState{
+				gvr:              gvr,
+				apiVersion:       apiVersion,
+				targetUID:        uid,
+				priorRequestedAt: priorRequested
```

**File**: `internal/resourceactions/flux_reconcile_test.go` (added, +143/-0)
```diff
@@ -0,0 +1,143 @@
+package resourceactions
+
+import (
+	"context"
+	"encoding/json"
+	"io"
+	"net/http"
+	"strings"
+	"sync"
+	"testing"
+	"time"
+
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime/schema"
+
+	"github.com/skyhook-io/radar/pkg/gitops"
+	pkgactions "github.com/skyhook-io/radar/pkg/resourceactions"
+)
+
+func TestFluxReconcileSameClockBumpAndConflictRetryDeterminism(t *testing.T) {
+	eng := DefaultEngine()
+	def, ok := eng.Lookup(pkgactions.ActionFluxKustomizationReconcile)
+	if !ok {
+		t.Fatal("missing Flux Kustomization reconcile action")
+	}
+
+	const (
+		fixedNowStr = "2026-12-01T10:00:00Z"
+		bumpedStr   = "2026-12-01T10:00:00.000000001Z"
+	)
+	fixedNow, err := time.Parse(time.RFC3339Nano, fixedNowStr)
+	if err != nil {
+		t.Fatal(err)
+	}
+
+	var (
+		mu          sync.Mutex
+		rv          = "10"
+		liveMarker  = "2026-12-01T09:59:00Z"
+		statusPhase = "Progressing"
+		patchBodies []string
+	)
+	dynClient, _ := newRealSingleAttemptClients(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		mu.Lock()
+		defer mu.Unlock()
+		if r.URL.Path != "/apis/kustomize.toolkit.fluxcd.io/v1/namespaces/flux-system/kustomizations/apps" {
+			writeJSONResponse(w, http.StatusNotFound, nil, statusBody(404, metav1.StatusReasonNotFound, "not found", nil))
+			return
+		}
+		switch r.Method {
+		case http.MethodGet:
+			writeJSONResponse(w, http.StatusOK, nil, map[string]any{
+				"apiVersion": "kustomize.toolkit.fluxcd.io/v1",
+				"kind":       "Kustomization",
+				"metadata": map[string]any{
+					"namespace":       "flux-system",
+					"name":            "apps",
+					"uid":             "uid-ks-1",
+					"resourceVersion": rv,
+					"annotations": map[string]any{
+						gitops.FluxReconcileRequestedAtAnnotation: liveMarker,
+					},
+				},
+				"spec":   map[string]any{"interval": "5m", "path": "./apps", "prune": true},
+				"status": map[string]any{"lastAttemptedRevision": statusPhase},
+			})
+		case http.MethodPatch:
+			raw, _ := io.ReadAll(r.Body)
+			patchBodies = append(patchBodies, string(raw))
+			if len(patchBodies) == 1 {
+				// Simulate a concurrent Receiver or actor stamping fixedNowStr
+				// and bumping RV, causing a guarded 409 Conflict.
+				rv = "11"
+				liveMarker = fixedNowStr
+				statusPhase = "Reconciling"
+				writeJSONResponse(w, http.StatusConflict, nil, statusBody(409, metav1.StatusReasonConflict, "object has been modified", nil))
+				return
+			}
+			var body map[string]any
+			_ = json.Unmarshal(raw, &body)
+			ann := body["metadata"].(map[string]any)["annotations"].(map[string]any)
+			writeJSONResponse(w, http.StatusOK, nil, map[string]any{
+				"apiVersion": "kustomize.toolkit.fluxcd.io/v1",
+				"kind":       "Kustomization",
+				"metadata": map[string]any{
+					"namespace":       "flux-system",
+					"name":            "apps",
+					"uid":             "uid-ks-1",
+					"resourceVersion": "12",
+					"annotations":     ann,
+				},
+				"spec": map[string]any{"interval": "5m", "path": "./apps", "prune": true},
+			})
+		default:
+			w.WriteHeader(http.StatusMethodNotAllowed)
+		}
+	}))
+
+	resolve := func(group, kind, resource string) (schema.GroupVersionResource, bool) {
+		if group == "kustomize.toolkit.fluxcd.io" && kind == "Kustomization" && resource == "kustomizations" {
+			return schema.GroupVersionResource{Group: group, Version: "v1", Resource: resource}, true
+		}
+		return schema.GroupVersionResource{}, false
+	}
+
+	call := ActionCall{
+		Client:     dynClient,
+		ResolveGVR: resolve,
+		Caller:     pkgactions.CallerIdentity{User: "alice"},
+		Now:        fixedNow,
+	}
+	prev, prevErr := eng.Preview(context.Background(), def, call, pkgactions.PreviewRequest{
+		Target: pkgactions.TargetRef{Namespace: "flux-system", Name: "apps"},
+	})
+	if prevErr != nil {
+		t.Fatalf("Preview failed: %+v", prevErr)
+	}
+	if prev.Changes[0].Deltas[0].Before != nil {
+		t.Fatalf("preview before = %v, want nil (prior marker is not a material before value)", prev.Changes[0].Deltas[0].Before)
+	}
+
+	resp, status, _, execErr := eng.Execute(context.Background(), def, call, pkgactions.ExecuteRequest{
+		Target:      pkgactions.TargetRef{Namespace: "flux-system", Name: "apps"},
+		ExecutionID: "exec-flux-retry",
+		FromPreview: &prev.FromPreview,
+	})
+	if execErr != nil || status != http.StatusOK || resp.Outcome != pkgactions.OutcomeApplied {
+		t.Fatalf("Execute = (%+v, %d, %+v), want 200 applied", resp, status, execErr)
+	}
+	if len(patchBodies) != 2 {
+		t.Fatalf("patch count = %d, want 2 (initial + single bounded 409 retry)", len(patchBodies))
+	}
+	for i, want := range []struct{ rv, ts string }{
+		{rv: "10", ts: fixedNowStr},
+		{rv: "11", ts: bumpedStr},
+	} {
+		if !strings.Contains(patchBodies[i], `"resourceVersion":"`+want.rv+`"`) ||
+			!strings.Contains(patchBodies[i], `"uid":"uid-ks-1"`) ||
+			!strings.Contains(patchBodies[i], `"`+gitops.FluxReconcileRequestedAtAnnotation+`":"`+want.ts+`"`) {
+			t.Fatalf("patc
```

**File**: `internal/resourceactions/scalar.go` (modified, +5/-3)
```diff
@@ -52,7 +52,9 @@ func registerScalarActions(e *Engine) error {
 	for _, fk := range gitops.FluxKinds() {
 		var check func(live *unstructured.Unstructured, targetDesc string) error
 		if fk.GVR.Group == "source.toolkit.fluxcd.io" && fk.Kind == "HelmRepository" {
-			check = rejectOCIHelmRepository
+			check = func(live *unstructured.Unstructured, targetDesc string) error {
+				return rejectOCIHelmRepository(live, targetDesc, "spec.suspend is ignored by Flux")
+			}
 		}
 		for _, tc := range []struct {
 			verb       string
@@ -99,7 +101,7 @@ func resolveRolloutGVR(resolver GVRResolver) (schema.GroupVersionResource, strin
 	return resolveServedGVR(rollouts.GVR.Group, "Rollout", rollouts.GVR.Resource)(resolver)
 }
 
-func rejectOCIHelmRepository(live *unstructured.Unstructured, targetDesc string) error {
+func rejectOCIHelmRepository(live *unstructured.Unstructured, targetDesc, effect string) error {
 	val, found, err := unstructured.NestedFieldNoCopy(live.Object, "spec", "type")
 	if err != nil {
 		return ErrActionNotApplicable(targetDesc+" has an unreadable /spec/type field", err)
@@ -112,7 +114,7 @@ func rejectOCIHelmRepository(live *unstructured.Unstructured, targetDesc string)
 		return ErrActionNotApplicable(targetDesc+" has an unreadable /spec/type field", fmt.Errorf("expected string, got %T", val))
 	}
 	if strings.EqualFold(strings.TrimSpace(repoType), "oci") {
-		return ErrActionNotApplicable(targetDesc+" uses spec.type=oci, where spec.suspend is ignored by Flux", nil)
+		return ErrActionNotApplicable(targetDesc+" uses spec.type=oci, where "+effect, nil)
 	}
 	return nil
 }
```

**File**: `internal/server/resource_actions_evict_test.go` (modified, +45/-38)
```diff
@@ -70,44 +70,51 @@ func TestMountedD4CatalogContainsExactApprovedActions(t *testing.T) {
 		observe bool
 		scope   pkgactions.TargetScope
 	}{
-		"apps/Deployment/scale":                             {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/StatefulSet/scale":                            {observe: false, scope: pkgactions.ScopeNamespaced},
-		"argoproj.io/Rollout/scale":                         {observe: false, scope: pkgactions.ScopeNamespaced},
-		"argoproj.io/Workflow/stop":                         {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/Deployment/pause":                             {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/Deployment/resume":                            {observe: false, scope: pkgactions.ScopeNamespaced},
-		"batch/CronJob/suspend":                             {observe: false, scope: pkgactions.ScopeNamespaced},
-		"batch/CronJob/resume":                              {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/Deployment/restart":                           {observe: true, scope: pkgactions.ScopeNamespaced},
-		"apps/StatefulSet/restart":                          {observe: true, scope: pkgactions.ScopeNamespaced},
-		"apps/DaemonSet/restart":                            {observe: true, scope: pkgactions.ScopeNamespaced},
-		"argoproj.io/Rollout/abort":                         {observe: false, scope: pkgactions.ScopeNamespaced},
-		"argoproj.io/Rollout/restart":                       {observe: false, scope: pkgactions.ScopeNamespaced},
-		"argoproj.io/Rollout/retry":                         {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/Deployment/rollback":                          {observe: false, scope: pkgactions.ScopeNamespaced},
-		"batch/CronJob/trigger":                             {observe: true, scope: pkgactions.ScopeNamespaced},
-		"core/Pod/evict":                                    {observe: false, scope: pkgactions.ScopeNamespaced},
-		"helm.toolkit.fluxcd.io/HelmRelease/resume":         {observe: false, scope: pkgactions.ScopeNamespaced},
-		"helm.toolkit.fluxcd.io/HelmRelease/suspend":        {observe: false, scope: pkgactions.ScopeNamespaced},
-		"kustomize.toolkit.fluxcd.io/Kustomization/resume":  {observe: false, scope: pkgactions.ScopeNamespaced},
-		"kustomize.toolkit.fluxcd.io/Kustomization/suspend": {observe: false, scope: pkgactions.ScopeNamespaced},
-		"notification.toolkit.fluxcd.io/Alert/resume":       {observe: false, scope: pkgactions.ScopeNamespaced},
-		"notification.toolkit.fluxcd.io/Alert/suspend":      {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/Bucket/resume":            {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/Bucket/suspend":           {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/GitRepository/resume":     {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/GitRepository/suspend":    {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/HelmChart/resume":         {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/HelmChart/suspend":        {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/HelmRepository/resume":    {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/HelmRepository/suspend":   {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/OCIRepository/resume":     {observe: false, scope: pkgactions.ScopeNamespaced},
-		"source.toolkit.fluxcd.io/OCIRepository/suspend":    {observe: false, scope: pkgactions.ScopeNamespaced},
-		"core/Node/cordon":                                  {observe: false, scope: pkgactions.ScopeCluster},
-		"core/Node/uncordon":                                {observe: false, scope: pkgactions.ScopeCluster},
-		"apps/Deployment/set-images":                        {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/StatefulSet/set-images":                       {observe: false, scope: pkgactions.ScopeNamespaced},
-		"apps/DaemonSet/set-images":                         {observe: false, scope: pkgactions.ScopeNamespaced},
+		"apps/Deployment/scale":                               {observe: false, scope: pkgactions.ScopeNamespaced},
+		"apps/StatefulSet/scale":                              {observe: false, scope: pkgactions.ScopeNamespaced},
+		"argoproj.io/Rollout/scale":                           {observe: false, scope: pkgactions.ScopeNamespaced},
+		"argoproj.io/Workflow/stop":                           {observe: false, scope: pkgactions.ScopeNamespaced},
+		"apps/Deployment/pause":                               {observe: false, scope: pkgactions.ScopeNamespaced},
+		"apps/Deployment/resume":                              {observe: false, scope: pkgactions.ScopeNamespaced},
+		"batch/CronJob/suspend":                              
```

**File**: `internal/server/resource_actions_flux_test.go` (modified, +557/-191)
```diff
@@ -4,9 +4,11 @@ import (
 	"encoding/json"
 	"io"
 	"net/http"
+	"net/http/httptest"
 	"strings"
 	"sync"
 	"testing"
+	"time"
 
 	authv1 "k8s.io/api/authorization/v1"
 
@@ -17,6 +19,127 @@ import (
 	pkgactions "github.com/skyhook-io/radar/pkg/resourceactions"
 )
 
+type mountedFluxStub struct {
+	mu        sync.Mutex
+	objects   map[string]map[string]any
+	sarChecks []authv1.ResourceAttributes
+	onPatch   func(path string, patch map[string]any) (int, map[string]any)
+	server    *Server
+	calls     *[]recordedK8sCall
+}
+
+func newMountedFluxStub(t *testing.T, resources []k8s.APIResource, objects map[string]map[string]any) *mountedFluxStub {
+	t.Helper()
+	st := &mountedFluxStub{objects: objects}
+	st.server, st.calls = setupInProcessK8sStubWithResources(t, resources, func(w http.ResponseWriter, r *http.Request) {
+		st.mu.Lock()
+		defer st.mu.Unlock()
+		if r.Method == http.MethodPost && r.URL.Path == "/apis/authorization.k8s.io/v1/selfsubjectaccessreviews" {
+			var review authv1.SelfSubjectAccessReview
+			if err := json.NewDecoder(r.Body).Decode(&review); err != nil || review.Spec.ResourceAttributes == nil {
+				w.WriteHeader(http.StatusBadRequest)
+				return
+			}
+			st.sarChecks = append(st.sarChecks, *review.Spec.ResourceAttributes)
+			review.APIVersion = authv1.SchemeGroupVersion.String()
+			review.Kind = "SelfSubjectAccessReview"
+			review.Status.Allowed = true
+			_ = json.NewEncoder(w).Encode(review)
+			return
+		}
+		obj, ok := st.objects[r.URL.Path]
+		if !ok {
+			w.WriteHeader(http.StatusNotFound)
+			_ = json.NewEncoder(w).Encode(map[string]any{"kind": "Status", "apiVersion": "v1", "status": "Failure", "reason": "NotFound", "code": 404})
+			return
+		}
+		switch r.Method {
+		case http.MethodGet:
+			_ = json.NewEncoder(w).Encode(obj)
+		case http.MethodPatch:
+			var patch map[string]any
+			_ = json.NewDecoder(r.Body).Decode(&patch)
+			if st.onPatch != nil {
+				if status, resp := st.onPatch(r.URL.Path, patch); status != 0 {
+					w.WriteHeader(status)
+					_ = json.NewEncoder(w).Encode(resp)
+					return
+				}
+			}
+			meta := obj["metadata"].(map[string]any)
+			if sp, ok := patch["spec"].(map[string]any); ok {
+				spec := obj["spec"].(map[string]any)
+				for k, v := range sp {
+					spec[k] = v
+				}
+				meta["generation"] = meta["generation"].(int64) + 1
+			}
+			if pMeta, ok := patch["metadata"].(map[string]any); ok {
+				if pAnn, ok := pMeta["annotations"].(map[string]any); ok {
+					ann, _ := meta["annotations"].(map[string]any)
+					if ann == nil {
+						ann = map[string]any{}
+						meta["annotations"] = ann
+					}
+					for k, v := range pAnn {
+						ann[k] = v
+					}
+				}
+			}
+			meta["resourceVersion"] = meta["resourceVersion"].(string) + "1"
+			_ = json.NewEncoder(w).Encode(obj)
+		default:
+			w.WriteHeader(http.StatusMethodNotAllowed)
+		}
+	})
+	return st
+}
+
+func (st *mountedFluxStub) resetSAR() {
+	st.mu.Lock()
+	st.sarChecks = nil
+	st.mu.Unlock()
+}
+
+func (st *mountedFluxStub) takeSAR() []authv1.ResourceAttributes {
+	st.mu.Lock()
+	defer st.mu.Unlock()
+	return append([]authv1.ResourceAttributes(nil), st.sarChecks...)
+}
+
+func (st *mountedFluxStub) countCallsContaining(substr string) int {
+	n := 0
+	for _, c := range *st.calls {
+		if strings.Contains(c.Path, substr) {
+			n++
+		}
+	}
+	return n
+}
+
+func assertD4ErrorResponse(t *testing.T, rec *httptest.ResponseRecorder, wantStatus int, wantCode pkgactions.ErrorCode, wantRetry pkgactions.RetryPolicy, wantDispatch pkgactions.DispatchState) pkgactions.ErrorResponse {
+	t.Helper()
+	if rec.Code != wantStatus {
+		t.Fatalf("status = %d, want %d: %s", rec.Code, wantStatus, rec.Body.String())
+	}
+	e := decodeD4Error(t, rec)
+	if e.Code != wantCode || e.Retry != wantRetry || e.Dispatch != wantDispatch {
+		t.Fatalf("error = %+v, want (%s, %s, %s)", e, wantCode, wantRetry, wantDispatch)
+	}
+	return e
+}
+
+func assertFluxNamedSAR(t *testing.T, got []authv1.ResourceAttributes, fk gitops.FluxKindEntry, ns, name string) {
+	t.Helper()
+	if len(got) != 2 ||
+		got[0].Group != fk.GVR.Group || got[0].Version != fk.GVR.Version || got[0].Resource != fk.GVR.Resource ||
+		got[0].Namespace != ns || got[0].Name != name || got[0].Verb != "get" ||
+		got[1].Group != fk.GVR.Group || got[1].Version != fk.GVR.Version || got[1].Resource != fk.GVR.Resource ||
+		got[1].Namespace != ns || got[1].Name != name || got[1].Verb != "patch" {
+		t.Fatalf("unexpected SAR checks = %+v", got)
+	}
+}
+
 func fluxTestAPIResources(versions map[string]string) []k8s.APIResource {
 	verbs := []string{"get", "list", "watch", "patch"}
 	out := make([]k8s.APIResource, 0, len(gitops.FluxKinds()))
@@ -72,52 +195,8 @@ func TestMountedD4FluxAll8KindsSuspendResumeAccessObserveAndFacts(t *testing.T)
 		objects[path] = resourceActionFluxObject(apiVersion, fk.Kind, "flux-system", name, "uid-"+name, "10", spec)
 	}
 
-	var (
-		mu        sync.Mutex
-		sarChecks []authv1.ResourceAttributes
-	)
-	s, calls := setupInProcessK8sStubW
```

**File**: `internal/testdata/integration-write-actions.yaml` (modified, +7/-0)
```diff
@@ -50,14 +50,19 @@ entries:
       - "POST /api/flux/{kind}/{namespace}/{name}/sync-with-source"
       - "POST /api/flux/{kind}/{namespace}/{name}/suspend"
       - "POST /api/flux/{kind}/{namespace}/{name}/resume"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/Bucket/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/Bucket/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/Bucket/suspend"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/GitRepository/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/GitRepository/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/GitRepository/suspend"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/HelmChart/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/HelmChart/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/HelmChart/suspend"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/HelmRepository/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/HelmRepository/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/HelmRepository/suspend"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/OCIRepository/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/OCIRepository/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=source.toolkit.fluxcd.io/OCIRepository/suspend"
       - "MCP manage_gitops tool=fluxcd action=reconcile"
@@ -75,6 +80,7 @@ entries:
       - "POST /api/flux/{kind}/{namespace}/{name}/sync-with-source"
       - "POST /api/flux/{kind}/{namespace}/{name}/suspend"
       - "POST /api/flux/{kind}/{namespace}/{name}/resume"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=kustomize.toolkit.fluxcd.io/Kustomization/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=kustomize.toolkit.fluxcd.io/Kustomization/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=kustomize.toolkit.fluxcd.io/Kustomization/suspend"
       - "MCP manage_gitops tool=fluxcd action=reconcile"
@@ -92,6 +98,7 @@ entries:
       - "POST /api/flux/{kind}/{namespace}/{name}/sync-with-source"
       - "POST /api/flux/{kind}/{namespace}/{name}/suspend"
       - "POST /api/flux/{kind}/{namespace}/{name}/resume"
+      - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=helm.toolkit.fluxcd.io/HelmRelease/reconcile"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=helm.toolkit.fluxcd.io/HelmRelease/resume"
       - "POST /api/resource-actions/{group}/{kind}/{verb}/execute action=helm.toolkit.fluxcd.io/HelmRelease/suspend"
       - "MCP manage_gitops tool=fluxcd action=reconcile"
```

#### Recent Merged Pull Requests:
- **PR #3078** (2026-12-02): Vulnerabilities: name the risky image past the cap, and check Radar Cloud's feeds only on reads (@hisco)
- **PR #3077** (2026-12-02): deps(npm): bump react-virtuoso to 4.18.24 and update timeline jsdom test harness (@nadaverell)
- **PR #3076** (2026-12-02): deps(go): bump pgx/v5 to v5.13.0 and handle ErrConnClosed in outage detection (@nadaverell)
- **PR #3074** (2026-12-02): deps: batch weekly Dependabot updates (2026-12-02) (@nadaverell)
- **PR #3068** (2026-12-02): Vulnerabilities: one line of filters, two-line rows, colour only for what decides priority (@roylibman)
- **PR #3067** (closed): deps(go): bump github.com/aws/aws-sdk-go-v2 from 1.48.0 to 1.48.2 (@dependabot[bot])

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

## X. Stop the workload Timeline tab crashing when you pick a second event

**RULE**:
When implementing operations in `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.scroll.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `df8d8867`: Stop the workload Timeline tab crashing when you pick a second event. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/k8s-ui/src/components/timeline/TimelineSwimlanes.scroll.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
import { act, useState } from 'react'
function SelectionHost() {
  const [selected, setSelected] = useState<string | null>(null)
  return <TimelineSwimlanes events={events} grouping="flat" selectedEventId={selected} onSelectedEventChange={setSelected} />
}

  act(() => root.render(<SelectionHost />))
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
import { act } from 'react'
  act(() => root.render(
    <TimelineSwimlanes events={events} grouping="flat" selectedEventId={null} onSelectedEventChange={() => {}} />,
  ))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `df8d8867` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
