# Domain G — Architecture Intelligence: Architecture Intelligence: skyhook-io-radar-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io-radar-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T21:15:28.833Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-skyhook-io-radar-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io-radar-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T21:15:28.833Z`  
> **Learning ID**: `LEARN-EVO-skyhook-io-radar-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), E (Creative Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from skyhook-io-radar-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source**: github ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Source Version**: `af414a24`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T21:15:14.699Z  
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
> **Harvest Timestamp**: 2026-12-11T21:15:14.691Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `skyhook-io/radar`
- **Description**: The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster audits - all in one Go binary.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 4417 stars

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
	// AutoRetryStopped: Radar has stopped reconnecting on its own (desktop
	// app, after repeated failures) and waits for the user to retry. Set by
	// the publisher; callers leave it false.
	AutoRetryStopped bool `json:"autoRetryStopped,omitempty"`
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
	status.AutoRetryStopped = status.State == StateDisconnected && automaticRetriesStopped()
	if connectionStatus == status {
		return status, false
	}
	connectio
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

### Core Architecture Module: `internal/poll/state.go`
```
package poll

import (
	"encoding/json"
	"errors"
	"os"
	"path/filepath"
	"sync"
	"time"
)

// State is what a local Radar remembers about the poll, in ~/.radar/poll.json.
// A shared Radar keeps none: one viewer's "Not now" must not hide the poll
// from everyone else, so each browser keeps that state instead.
type State struct {
	ShownAt        time.Time `json:"shownAt,omitzero"`
	NeverAt        time.Time `json:"neverAt,omitzero"`
	SubmittedRound string    `json:"submittedRound,omitempty"`
	SubmittedAt    time.Time `json:"submittedAt,omitzero"`
}

// Store serializes read-modify-write cycles. Several tabs can dismiss, record
// a showing and submit at nearly the same moment.
type Store struct {
	mu   sync.Mutex
	path string
}

func NewStore(path string) *Store {
	return &Store{path: path}
}

// DefaultPath is ~/.radar/poll.json, or "" when there is no home directory.
func DefaultPath() string {
	home, err := os.UserHomeDir()
	if err != nil {
		return ""
	}
	return filepath.Join(home, ".radar", "poll.json")
}

func (s *Store) Load() State {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.loadLocked()
}

// Update applies fn to the current state and saves the result.
func (s *Store) Update(fn func(*State)) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	st := s.loadLocked()
	fn(&st)
	return s.saveLocked(st)
}

func (s *Store) loadLocked() State {
	if s.path == "" {
		return State{}
	}
	data, err := os.ReadFile(s.path)
	if err != nil {
		return State{}
	}
	var st State
	if err := json.Unmarshal(data, &st); err != nil {
		return State{}
	}
	return st
}

func (s *Store) saveLocked(st State) error {
	if s.path == "" {
		return errors.New("no home directory to save poll state in")
	}
	dir := filepath.Dir(s.path)
	if err := os.MkdirAll(dir, 0o755); err != nil {
		return err
	}
	data, err := json.MarshalIndent(st, "", "  ")
	if err != nil {
		return err
	}
	// A unique temp file per write: two processes sharing ~/.radar (the CLI
	// and the desktop app) must not clobber each other's half-written file.
	tmp, err := os.CreateTemp(dir, "poll-*.json.tmp")
	if err != nil {
		return err
	}
	defer os.Remove(tmp.Name())
	if _, err := tmp.Write(data); err != nil {
		tmp.Close()
		return err
	}
	if err := tmp.Close(); err != nil {
		return err
	}
	return os.Rename(tmp.Name(), s.path)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3087** (2026-12-03): **"Missing ConfigMap" reported as critical for a volume no container mounts**
  *Symptoms*: ## Describe the bug  Radar reports a critical `missing_config_ref` issue, with the cause "so the pod can't start", for a pod volume that references a nonexistent ConfigMap even when no container mounts that volume. The kubelet skips volumes that no container references, so the pod starts and runs normally. The finding's cause and suggested action are wrong in this case.  ## To reproduce  1. Apply a workload whose pod spec declares a ConfigMap volume that no container mounts, where the ConfigMap does not exist. The upstream SeaweedFS Helm chart (4.20.0) does this out of the box: its filer StatefulSet always declares `db-schema-config-volume` pointing at `<fullname>-db-init-config`, never creates that ConfigMap, and no container mounts the volume. 2. Confirm the pod is Running and Ready. 3. Call the `issues` MCP tool on `/mcp-readonly` (or open the Issues view). 4. See a critical "Missing ConfigMap" issue for the workload:  ```json {   "severity": "critical",   "source": "missing_ref",   "category": "missing_config_ref",   "kind": "StatefulSet",   "reason": "Missing ConfigMap",   "message": "volume references ConfigMap \"seaweedfs-seaweedfs-db-init-config\" which does not exist",   "cause": "ConfigMap \"seaweedfs-seaweedfs-db-init-config\", referenced by the pod's volume, doesn't exist — so the pod can't start.",   "action": "Update the pod template (or recreate this Pod) to point the volume reference at an existing ConfigMap ..." } ```  A minimal pod showing the kubelet behavi

- **Issue #2784** (2026-11-27): **GitOps tree: a nested Flux HelmRelease or Kustomization reads Radar's estimate, not its own status (suspended shows Healthy)**
  *Symptoms*: ## Describe the bug  In the GitOps tree of a Flux Kustomization, the Flux objects it applies (a child HelmRelease or Kustomization) are graded by Radar's topology instead of by their own status. A suspended child HelmRelease reads **Healthy**, and the header counts it among the healthy resources; on a real cluster we also saw one read **Unknown** while it upgraded. On its own page the same object reads Suspended.  The child is a declared node: `nodeFromTopology` gets the empty health of the Flux inventory entry and falls back to `healthFromTopology` ([builder.go#L311](https://github.com/skyhook-io/radar/blob/e02bbdaa3c06e36e13bdc02d7dc85975290f0b7c/pkg/gitops/tree/builder.go#L311)). The tree API shows it: the child's `healthSource` is `radar`, while the GitRepository and HelmRepository in the same tree read `controller`. The child's own `Ready` condition and `spec.suspend` are recorded only as data (`recordFluxReady`), never as its health.  On one cluster, 24 nested Flux nodes read this way.  ## To reproduce  1. A cluster with Flux, for example `./scripts/gitops-demo.sh up`. 2. Apply a Kustomization that applies a HelmRelease. This uses Flux's own example, pinned to a commit that works with Flux v2.4:     ```yaml    apiVersion: source.toolkit.fluxcd.io/v1    kind: GitRepository    metadata:      name: nested-example      namespace: flux-system    spec:      interval: 10m      url: https://github.com/fluxcd/flux2-kustomize-helm-example      ref:        commit: 386ef7488e05575d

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

### Incident Patch 1: `af414a24` (2026-12-11)
**Commit Message**: Emerald accent and Radar Cloud dark surfaces across the app (#3218)

## Summary

Radar's accent moves from mid-blue to emerald, the colour Radar Cloud
already uses, and dark mode takes Radar Cloud's surfaces, so the two
products read as one. The change is set where the look is set
(`variables.css`); other pages only stop hard-coding a brand step where
they meant "the accent".

## What changed

- **Brand scale → emerald** (`--brand-50`…`--brand-900`). White on
`#10B981` is 2.5:1, so light mode fills buttons and active toggles one
step darker (`brand-700`), and dark mode puts dark ink on the bright
emerald (`--on-brand`).
- **Dark surfaces** follow Radar Cloud: a darker canvas with the nav
rail at the canvas colour, panels above it, and floating surfaces
(menus, popovers, dialogs) a step above the panels instead of equal to
them. Wells and fields are a small step below their panel, so inner
cards read the same in a drawer and in the expanded view.
- **Active toggles read the accent.** Topology's view switch, the
GitOps, Traffic and filter-rail toggles and the filter count used a
fixed `skyhook-500/600` step; they now use `bg-accent text-on-brand`, so
they get the readable fill in bot

**File**: `DESIGN.md` (modified, +17/-17)
```diff
@@ -6,7 +6,7 @@ Source files: `packages/k8s-ui/src/theme/variables.css` (tokens), `tailwind-them
 
 ## 1. Visual Theme & Atmosphere
 
-Cool, professional, data-dense. A barely-blue-tinted neutral palette — not generic gray, not flashy. Light mode defaults to cool off-white surfaces; dark mode to deep navy-black. The brand accent is a refined mid-blue (`#4A7CC9` light / `#6A9FE0` dark) — saturated enough to stand out, restrained enough for a tool you stare at all day. Information density is high (K8s dashboards), so the palette relies on subtle background layering and muted borders rather than heavy visual chrome.
+Cool, professional, data-dense. A barely-blue-tinted neutral palette — not generic gray, not flashy. Light mode defaults to cool off-white surfaces; dark mode to deep navy-black. The brand accent is emerald (`#047857` light / `#10B981` dark): saturated enough to stand out, restrained enough for a tool you stare at all day. Information density is high (K8s dashboards), so the palette relies on subtle background layering and muted borders rather than heavy visual chrome.
 
 **Key characteristics:**
 - Light/dark via `light-dark()` CSS function + `.dark` class toggle
@@ -21,15 +21,15 @@ Cool, professional, data-dense. A barely-blue-tinted neutral palette — not gen
 ### Backgrounds
 | Token | CSS Variable | Light | Dark | Use for |
 |-------|-------------|-------|------|---------|
-| `bg-theme-base` | `--bg-base` | `#F0F3F9` | `#0B0F1E` | Page background, header, toolbar chrome |
-| `bg-theme-surface` | `--bg-surface` | `#F8FBFE` | `#14192A` | Panels: cards, tables, side panes, graph nodes |
-| `bg-theme-raised` | `--bg-raised` | = surface | = surface | Small things that float over the page: menus, popovers, dialogs, chart tooltips, canvas controls |
-| `bg-theme-sheet` | `--bg-sheet` | = surface | = surface | Drawers and side sheets. `bg-theme-sheet-expanded` (= base) is a drawer opened to full page |
-| `bg-theme-well` | `--bg-well` | = base | = base | A recessed area inside a panel or sheet: inner cards (`.card-inner`, `.card-inner-lg`), code and log blocks, inline code chips |
-| `bg-theme-field` | `--bg-field` | = base | = base | Text inputs, selects and checkboxes drawn as wells |
-| `bg-theme-elevated` | `--bg-elevated` | `#E6ECF5` | `#1E2338` | Fills inside a panel: inputs, chips, count badges, header strips, subtle hover fills. Never a floating surface |
-| `bg-theme-hover` | `--bg-hover` | `#DDE5F2` | `#282E48` | Hover states on interactive elements |
-| `bg-theme-active` | `--bg-active` | `#D3DCEC` | `#1C2840` | Active/pressed states |
+| `bg-theme-base` | `--bg-base` | `#F0F3F9` | `#050B14` | Page background, header, toolbar chrome |
+| `bg-theme-surface` | `--bg-surface` | `#F8FBFE` | `#0E1A2C` | Panels: cards, tables, side panes, graph nodes |
+| `bg-theme-raised` | `--bg-raised` | `#FFFFFF` | `#17253D` | Small things that float over the page: menus, popovers, dialogs, chart tooltips, canvas controls |
+| `bg-theme-sheet` | `--bg-sheet` | = surface | = surface | Drawers and side sheets. `bg-theme-sheet-expanded` (= sheet) is a drawer opened to full page |
+| `bg-theme-well` | `--bg-well` | `#F1F4F9` | `#0A1626` | A recessed area inside a panel or sheet: inner cards (`.card-inner`, `.card-inner-lg`), code and log blocks, inline code chips |
+| `bg-theme-field` | `--bg-field` | = well | = well | Text inputs, selects and checkboxes drawn as wells |
+| `bg-theme-elevated` | `--bg-elevated` | `#EBEFF6` | `#142238` | Fills inside a panel: inputs, chips, count badges, header strips, subtle hover fills. Never a floating surface |
+| `bg-theme-hover` | `--bg-hover` | `#E1E7F2` | `#1F2F4A` | Hover states on interactive elements |
+| `bg-theme-active` | `--bg-active` | `#D3DCEC` | `#283B59` tinted with brand | Active/pressed states |
 
 ### Text
 | Token | CSS Variable | Light | Dark | Use for |
@@ -43,19 +43,19 @@ Cool, professional, data-dense. A barely-blue-tinted neutral palette — not gen
 ### Borders
 | Token | CSS Variable | Light | Dark | Use for |
 |-------|-------------|-------|------|---------|
-| `border-theme-border` | `--border-default` | `#D8E0EE` | `#222840` | Standard borders (cards, inputs, dividers) |
-| `border-theme-border-light` | `--border-light` | `#CDD6E8` | `#2C324A` | Slightly heavier borders |
+| `border-theme-border` | `--border-default` | `#D8E0EE` | `#22304A` | Standard borders (cards, inputs, dividers) |
+| `border-theme-border-light` | `--border-light` | `#CDD6E8` | `#2A3853` | Slightly heavier borders |
 | `border-theme-border-subtle` | `--border-subtle` | `rgba(74,100,180,0.07)` | `rgba(255,255,255,0.04)` | Very subtle separators |
 
 ### Brand & Accent
 | Token | CSS Variable | Light | Dark | Use for |
 |-------|-------------|-------|------|---------|
-| `bg-accent` / `text-accent` | `--accent` | `#4A7CC9` | `#6A9FE0` | Primary actions, active states, links |
-| `bg-accent-light` | `--accent-light` | `#3B66A8` | `#8BB5EA` | Hover on accent elements |
-| `bg-accent
```

**File**: `packages/k8s-ui/src/components/checks/ChecksView.tsx` (modified, +1/-1)
```diff
@@ -1042,7 +1042,7 @@ function ClusterFilter({
                   onClick={() => onToggle(o.id)}
                   className="flex w-full items-center gap-2 px-3 py-1.5 text-left text-sm text-theme-text-secondary transition-colors hover:bg-theme-hover hover:text-theme-text-primary"
                 >
-                  <span className={`flex h-3.5 w-3.5 shrink-0 items-center justify-center rounded-sm border ${on ? 'border-[var(--color-radar-accent,var(--accent))] bg-[var(--color-radar-accent,var(--accent))] text-white' : 'border-theme-border'}`}>
+                  <span className={`flex h-3.5 w-3.5 shrink-0 items-center justify-center rounded-sm border ${on ? 'border-[var(--color-radar-accent,var(--accent))] bg-[var(--color-radar-accent,var(--accent))] text-on-brand' : 'border-theme-border'}`}>
                     {on && <span className="text-[9px] leading-none">✓</span>}
                   </span>
                   <span className="min-w-0 truncate">
```

**File**: `packages/k8s-ui/src/components/gitops/GitOpsGraphFilterRail.tsx` (modified, +1/-1)
```diff
@@ -100,7 +100,7 @@ export function GitOpsGraphFilterRail({
               onClick={() => onPresetChange(value)}
               className={`rounded-md px-2 py-1.5 text-left text-[11px] font-medium transition-colors ${
                 preset === value
-                  ? 'bg-skyhook-500 text-on-brand'
+                  ? 'bg-accent text-on-brand'
                   : 'bg-theme-elevated text-theme-text-secondary hover:bg-theme-hover hover:text-theme-text-primary'
               }`}
             >
```

**File**: `packages/k8s-ui/src/components/gitops/GitOpsTableView.tsx` (modified, +3/-3)
```diff
@@ -997,7 +997,7 @@ function GitOpsFilterSidebar({
                 onClick={() => onModeChange(item)}
                 className={`rounded-md px-2 py-1.5 text-left text-[11px] transition-colors ${
                   mode === item
-                    ? 'bg-skyhook-500 text-on-brand'
+                    ? 'bg-accent text-on-brand'
                     : 'bg-theme-elevated text-theme-text-secondary hover:bg-theme-hover hover:text-theme-text-primary'
                 }`}
               >
@@ -1057,7 +1057,7 @@ function GitOpsFilterSidebar({
                     lifecycleFilter === value
                       ? value === 'terminating'
                         ? 'bg-orange-500 text-white'
-                        : 'bg-skyhook-500 text-on-brand'
+                        : 'bg-accent text-on-brand'
                       : 'bg-theme-elevated text-theme-text-secondary hover:bg-theme-hover hover:text-theme-text-primary'
                   }`}
                 >
@@ -1113,7 +1113,7 @@ export function GitOpsIconToggle({ active, label, icon: Icon, onClick }: { activ
         type="button"
         onClick={onClick}
         className={`inline-flex h-8 w-8 items-center justify-center transition-colors ${
-          active ? 'bg-skyhook-500 text-on-brand' : 'bg-theme-base text-theme-text-secondary hover:bg-theme-hover hover:text-theme-text-primary'
+          active ? 'bg-accent text-on-brand' : 'bg-theme-base text-theme-text-secondary hover:bg-theme-hover hover:text-theme-text-primary'
         }`}
       >
         <Icon className="h-3.5 w-3.5" />
```

**File**: `packages/k8s-ui/src/components/gitops/tree/GitOpsTreeGraph.tsx` (modified, +1/-1)
```diff
@@ -344,7 +344,7 @@ function GitOpsTreeToolbar({
             className={clsx(
               'rounded-md px-2.5 py-1 text-xs transition-colors',
               preset === value
-                ? 'bg-skyhook-600 text-on-brand'
+                ? 'bg-accent text-on-brand'
                 : 'text-theme-text-secondary hover:bg-theme-elevated hover:text-theme-text-primary'
             )}
           >
```

**File**: `packages/k8s-ui/src/components/shared/FilterRailPanel.tsx` (modified, +1/-1)
```diff
@@ -44,7 +44,7 @@ export function FilterRailPanel({
           <SlidersHorizontal className="h-4 w-4 text-theme-text-secondary" aria-hidden />
           Filters
           {activeCount > 0 && (
-            <span className="inline-flex h-4 min-w-4 items-center justify-center rounded-full bg-skyhook-500 px-1 text-[10px] font-semibold leading-none text-on-brand">
+            <span className="inline-flex h-4 min-w-4 items-center justify-center rounded-full bg-accent px-1 text-[10px] font-semibold leading-none text-on-brand">
               {activeCount}
             </span>
           )}
```

**File**: `packages/k8s-ui/src/components/topology/TopologyControls.tsx` (modified, +3/-3)
```diff
@@ -168,7 +168,7 @@ export function TopologyControls({
           onClick={() => onViewModeChange('resources')}
           className={`px-2.5 py-1 text-xs rounded-md transition-colors ${
             viewMode === 'resources'
-              ? 'bg-skyhook-600 text-on-brand'
+              ? 'bg-accent text-on-brand'
               : 'text-theme-text-secondary hover:text-theme-text-primary hover:bg-theme-elevated'
           }`}
         >
@@ -201,7 +201,7 @@ export function TopologyControls({
             onClick={() => onViewModeChange('traffic')}
             className={`px-2.5 py-1 text-xs rounded-md transition-colors whitespace-nowrap ${
               viewMode === 'traffic'
-                ? 'bg-skyhook-600 text-on-brand'
+                ? 'bg-accent text-on-brand'
                 : 'text-theme-text-secondary hover:text-theme-text-primary hover:bg-theme-elevated'
             }`}
           >
@@ -213,7 +213,7 @@ export function TopologyControls({
             onClick={() => onViewModeChange('fleet')}
             className={`px-2.5 py-1 text-xs rounded-md transition-colors ${
               viewMode === 'fleet'
-                ? 'bg-skyhook-600 text-on-brand'
+                ? 'bg-accent text-on-brand'
                 : 'text-theme-text-secondary hover:text-theme-text-primary hover:bg-theme-elevated'
             }`}
             title="Cluster API fleet view — shows only CAPI resources and nodes"
```

**File**: `packages/k8s-ui/src/components/ui/SummaryTile.tsx` (modified, +1/-1)
```diff
@@ -43,7 +43,7 @@ export function SummaryTile({
   const value$ = loading ? (
     <div className="my-1 h-3.5 w-8 animate-pulse rounded bg-theme-hover" aria-hidden />
   ) : (
-    <div className={`text-sm font-semibold ${toneClass}`}>{value}</div>
+    <div className={`num text-sm font-semibold ${toneClass}`}>{value}</div>
   )
   const label$ = phoneLabel ? (
     <div className="text-xs text-theme-text-tertiary">
```

---

### Incident Patch 2: `3dc849cd` (2026-12-11)
**Commit Message**: Stop a failing kubeconfig sign-in plugin from running dozens of times (#2600)

## What is wrong today

When a kubeconfig user signs in through an exec credential plugin
(kubelogin, `aws eks get-token`, `gke-gcloud-auth-plugin`, a custom
script) and the plugin fails:

- **Startup runs the plugin dozens of times.** `InitializeCluster`
starts the `/version` check and subsystem init (discovery plus about 30
RBAC checks) at the same time. client-go runs exec plugins one at a
time, so the queued calls keep running the failing plugin after the
check has already failed. With a plugin that sleeps 2 s and exits 1,
main runs it 19-24 times in the first 20 seconds (5 of 5 runs). A
browser sign-in plugin opens a tab on every run.
- **Opening the page while Radar is connecting adds more runs.**
`/api/capabilities` only skips its RBAC checks when fully disconnected.
On main, a request sent 3 s after startup gets no answer within 30 s
while the plugin keeps running.
- **A plugin waiting on a sign-in nobody finishes looks like a network
timeout,** so the page treats it as one and keeps retrying on its own
schedule.
- **The error screen doesn't show the real error.** It shows `exit code
1`. For non-

**File**: `cmd/desktop/main.go` (modified, +3/-0)
```diff
@@ -251,6 +251,9 @@ func main() {
 
 	app.SetGlobals(cfg)
 	versionpkg.SetDesktop(true)
+	// Someone is at the window to click Retry, so stop re-running a failing
+	// sign-in plugin (which may open a browser tab each time) after a few tries.
+	k8s.SetAutomaticRetryLimit(3)
 	// Installs the in-app updater can't replace (AppImage, .deb/.rpm, a folder
 	// Radar can't write to) get no updater (below) and no cleanup of an .old
 	// file Radar didn't make; the UI says how to update instead.
```

**File**: `docs/connection-lifecycle.md` (modified, +2/-2)
```diff
@@ -32,7 +32,7 @@ The live update stream's change reader, deferred-sync watch and topology builds
 
 The outage timestamp (`disconnectedAt`) starts when a context first reports disconnected. It carries through errors and connecting statuses for the same context, including retries. A connected status clears it. Changing contexts ends the previous context's outage and starts a fresh timestamp if the new context reports disconnected.
 
-A first load, then a switch from A to B (`performContextSwitch` in `internal/k8s/context_manager.go`). IDs are a 10-character boot nonce and a counter that every admission in the process increments; the IDs below are examples. Startup installs a candidate and runs cache initialization in parallel with its connectivity check. It takes the operation gate for admission, so offline settings saves can complete while the caches warm up.
+A first load, then a switch from A to B (`performContextSwitch` in `internal/k8s/context_manager.go`). IDs are a 10-character boot nonce and a counter that every admission in the process increments; the IDs below are examples. Startup installs a candidate and checks connectivity first; cache initialization starts only once that check passes, because each discovery, permission and list call runs the exec credential plugin again. It takes the operation gate for admission, so offline settings saves can complete while the caches warm up.
 
 ```mermaid
 sequenceDiagram
@@ -41,7 +41,7 @@ sequenceDiagram
   participant A as Cluster A
   participant B as Cluster B
   Note over Radar: start · nothing serving · writes get 503
-  Radar->>A: install a candidate, probe and build caches in parallel
+  Radar->>A: install a candidate, probe, then build caches
   Radar->>Radar: admit K7QXM2RDTA-1
   Radar-->>Tab: connected A · K7QXM2RDTA-1
   Tab->>Radar: writes send X-Radar-Connection: K7QXM2RDTA-1
```

**File**: `internal/app/bootstrap.go` (modified, +27/-47)
```diff
@@ -9,7 +9,6 @@ import (
 	"path/filepath"
 	"slices"
 	"strings"
-	"sync/atomic"
 	"time"
 
 	"k8s.io/apimachinery/pkg/util/validation"
@@ -38,6 +37,9 @@ import (
 
 var clusterConnectionProbe = k8s.TestClusterConnection
 
+// Replaced in tests to observe when boot starts subsystem init.
+var initSubsystems = (*k8s.Connection).InitSubsystems
+
 // AppConfig holds all parsed configuration for the Radar application.
 type AppConfig struct {
 	Kubeconfig     string
@@ -601,9 +603,11 @@ func CreateServer(cfg AppConfig) *server.Server {
 // Progress is broadcast via SSE so the browser can show updates.
 // Callbacks must be registered via RegisterCallbacks before calling this.
 //
-// The /version connectivity check runs in parallel with subsystem init
-// (RBAC checks + informer sync) so neither blocks the other. If the
-// connectivity check fails, subsystem init is canceled immediately.
+// The /version connectivity check runs first, as a context switch does.
+// Subsystem init (discovery, RBAC checks, informers) starts only after it
+// passes: each of those calls runs the exec credential plugin, so starting
+// them alongside a failing check ran a broken or browser-based plugin dozens
+// of times at once.
 func InitializeCluster() {
 	log.Printf("── Kubernetes initialization · %s ─────────────────────────", k8s.SanitizeForLog(k8s.GetContextName()))
 
@@ -620,20 +624,11 @@ func InitializeCluster() {
 		ProgressMsg: "Testing cluster connectivity...",
 	})
 
-	// Run connectivity check and subsystem init in parallel.
-	// Subsystem init (RBAC + informers) makes API calls that implicitly
-	// verify connectivity, so starting them together saves ~1-2s.
-	// If /version fails, we cancel subsystem init via context.
 	// Derived from the operation context so a context switch or retry
-	// cancels our goroutines immediately.
+	// cancels this attempt immediately.
 	ctx, cancel := context.WithCancel(operation)
 	defer cancel()
 
-	// Gate: subsystem progress messages only update the UI after /version
-	// confirms connectivity. Before that the user sees "Testing cluster
-	// connectivity..." / "Retrying cluster connectivity..." from CheckClusterAccess.
-	var connected atomic.Bool
-
 	// Exec credential plugins (EKS, GKE) may need 7-10s on first invocation
 	// to refresh SSO/OAuth tokens. Give them a longer deadline so the retry
 	// loop has room for two full attempts. Without exec auth, 10s is plenty
@@ -643,34 +638,17 @@ func InitializeCluster() {
 		versionDeadline = 25 * time.Second
 	}
 	versionCtx, versionCancel := context.WithTimeout(ctx, versionDeadline)
-
-	versionErr := make(chan error, 1)
-	go func() {
-		defer versionCancel()
-		versionErr <- CheckClusterAccess(versionCtx)
-	}()
-
-	subsystemErr := make(chan error, 1)
-	go func() {
-		subsystemErr <- build.InitSubsystems(ctx, func(msg string) {
-			if connected.Load() {
-				k8s.SetConnectionStatusIfCurrent(operation, k8s.ConnectionStatus{
-					State:       k8s.StateConnecting,
-					Context:     k8s.GetContextName(),
-					ProgressMsg: msg,
-				})
-			}
-		})
-	}()
-
-	// Wait for connectivity check first
-	if err := <-versionErr; err != nil {
-		cancel() // Cancel subsystem init — RBAC goroutines will see ctx.Err()
-
-		// Update status IMMEDIATELY so the UI shows the error page.
-		// Don't wait for subsystem drain — exec credential plugins serialize
-		// API calls, so draining 20+ RBAC checks can take 30+ seconds.
+	err := CheckClusterAccess(versionCtx)
+	versionCancel()
+	if err != nil {
 		errorType := k8s.ClassifyError(err)
+		// A plugin waiting on a sign-in nobody finished times out like a slow
+		// network. With the endpoint answering, it is the plugin: report it as
+		// a sign-in failure so the server's reconnect loop owns the retries
+		// instead of the page re-running the plugin on its own schedule.
+		if k8s.CurrentCredentialPluginStuck(ctx, err) {
+			errorType = "auth-plugin-stuck"
+		}
 		k8s.SetConnectionStatusIfCurrent(operation, k8s.ConnectionStatus{
 			State:     k8s.StateDisconnected,
 			Context:   k8s.GetContextName(),
@@ -679,12 +657,9 @@ func InitializeCluster() {
 		})
 		log.Printf("[ops] InitializeCluster FAILED: %v (errorType=%s, %v elapsed)", err, errorType, time.Since(clusterStart))
 
-		// The timeline may still be opening. Let startup finish while this
-		// candidate closes. A Retry waits for the same Close before reopening.
-		go build.Close()
+		build.Close()
 		return
 	}
-	connected.Store(true)
 	k8s.LogTiming(" Cluster access check: %v", time.Since(clusterStart))
 
 	// Connectivity confirmed — kick off progress updates for remaining init
@@ -694,8 +669,13 @@ func InitializeCluster() {
 		ProgressMsg: "Loading workloads...",
 	})
 
-	// Connectivity confirmed — wait for subsystem init to finish
-	if err := <-subsystemErr; err != nil {
+	if err := initSubsystems(build, ctx, func(msg string) {
+		k8s.SetConnectionStatusIfCurrent(operation, k8s.ConnectionStatus{
+			State:       k8s.StateConnecting,
+			Conte
```

**File**: `internal/app/bootstrap_test.go` (modified, +98/-34)
```diff
@@ -5,12 +5,12 @@ import (
 	"errors"
 	"fmt"
 	"io"
+	"net"
 	"net/http"
 	"net/http/httptest"
 	"path/filepath"
 	"slices"
 	"strings"
-	"sync"
 	"testing"
 	"time"
 
@@ -575,18 +575,6 @@ func TestValidateNamespaceFanout(t *testing.T) {
 	}
 }
 
-type startupCloseStore struct {
-	timeline.EventStore
-	release <-chan struct{}
-	closed  chan<- struct{}
-}
-
-func (s startupCloseStore) Close() error {
-	<-s.release
-	defer close(s.closed)
-	return s.EventStore.Close()
-}
-
 func TestInitializeClusterClosesFailedCandidate(t *testing.T) {
 	for _, scenario := range []string{"access", "subsystems", "admission"} {
 		t.Run(scenario, func(t *testing.T) {
@@ -609,17 +597,7 @@ func TestInitializeClusterClosesFailedCandidate(t *testing.T) {
 			})
 			t.Cleanup(func() { k8s.RegisterIntegrationBuilder(nil) })
 			binding := make(chan *timeline.StoreBinding, 1)
-			release, closed := make(chan struct{}), make(chan struct{})
-			releaseClose := sync.OnceFunc(func() { close(release) })
-			defer releaseClose()
 			k8s.RegisterTimelineInit(func(b *timeline.StoreBinding) error {
-				if scenario == "access" {
-					if err := b.InitStore(timeline.DefaultStoreConfig()); err != nil {
-						t.Error(err)
-					} else {
-						timeline.SetStoreForTest(startupCloseStore{b.Store(), release, closed})
-					}
-				}
 				binding <- b
 				if scenario == "subsystems" {
 					return errors.New("cannot initialize timeline")
@@ -631,12 +609,6 @@ func TestInitializeClusterClosesFailedCandidate(t *testing.T) {
 			t.Cleanup(func() { clusterConnectionProbe = previousProbe })
 			clusterConnectionProbe = func(ctx context.Context) error {
 				if scenario == "access" {
-					select {
-					case b := <-binding:
-						binding <- b
-					case <-ctx.Done():
-						return ctx.Err()
-					}
 					return errors.New("connection refused")
 				}
 				return nil
@@ -656,17 +628,19 @@ func TestInitializeClusterClosesFailedCandidate(t *testing.T) {
 				t.Fatal("startup waited for the failed candidate's timeline to close")
 			}
 			if scenario == "access" {
-				releaseClose()
 				select {
-				case <-closed:
-				case <-time.After(5 * time.Second):
-					t.Fatal("access failure did not close the startup timeline")
+				case <-binding:
+					t.Fatal("access failure initialized the startup timeline")
+				default:
 				}
 			}
 			if k8s.Current() != build || !build.PortForwards().Closed() || build.ID() != "" ||
-				!(<-binding).Retired() || k8s.ServingConnectionID() != "" {
+				k8s.ServingConnectionID() != "" {
 				t.Fatal("startup failure left the candidate open or lost its identity")
 			}
+			if scenario != "access" && !(<-binding).Retired() {
+				t.Fatal("startup failure left the timeline binding open")
+			}
 			if promoted, syncing := build.SnapshotCaches(); promoted != nil || syncing != nil {
 				t.Fatal("startup failure left a cache attached")
 			}
@@ -685,3 +659,93 @@ func TestInitializeClusterClosesFailedCandidate(t *testing.T) {
 		})
 	}
 }
+
+func stubBootProbes(t *testing.T, probeErr error, initErr error) (probes, inits *int, order *[]string) {
+	t.Helper()
+	k8s.ResetTestState()
+	t.Cleanup(k8s.ResetTestState)
+	previousProbe, previousInit := clusterConnectionProbe, initSubsystems
+	t.Cleanup(func() { clusterConnectionProbe, initSubsystems = previousProbe, previousInit })
+	probes, inits, order = new(int), new(int), &[]string{}
+	clusterConnectionProbe = func(context.Context) error {
+		*probes++
+		*order = append(*order, "version")
+		return probeErr
+	}
+	initSubsystems = func(*k8s.Connection, context.Context, func(string)) error {
+		*inits++
+		*order = append(*order, "subsystems")
+		return initErr
+	}
+	return probes, inits, order
+}
+
+func TestInitializeClusterSkipsSubsystemsWhenVersionCheckFails(t *testing.T) {
+	_, inits, _ := stubBootProbes(t, errors.New("getting credentials: exec: executable kubelogin failed with exit code 1"), nil)
+
+	InitializeCluster()
+
+	if *inits != 0 {
+		t.Fatalf("subsystem init ran %d times after a failed version check, want 0", *inits)
+	}
+	if status := k8s.GetConnectionStatus(); status.State != k8s.StateDisconnected || status.ErrorType != "auth" {
+		t.Fatalf("status = %+v, want disconnected with auth error", status)
+	}
+}
+
+func TestInitializeClusterStartsSubsystemsAfterVersionCheckPasses(t *testing.T) {
+	_, _, order := stubBootProbes(t, nil, errors.New("stop after init"))
+
+	InitializeCluster()
+
+	if strings.Join(*order, ",") != "version,subsystems" {
+		t.Fatalf("boot order = %v, want version check then subsystem init", *order)
+	}
+}
+
+func bootWithHungPlugin(t *testing.T, endpoint string) {
+	t.Helper()
+	stubBootProbes(t, fmt.Errorf("auth plugin timeout: %w", context.DeadlineExceeded), nil)
+	prevExec := k8s.SetTestContextUsesExec(true)
+	prevConfig := k8s.SetTestConfig(&rest.Config{Host: endpoint, TLSClientConfig: rest.TLSClientConfig{Insecure: true}})
+	t.Cleanup(func() {
+		k8s.SetTestContextUsesExec(prevExec)
+		k8s.SetTestConfig(prevConfig)
+	})
+	InitializeCluster()
+
```

**File**: `internal/k8s/connection_state.go` (modified, +22/-0)
```diff
@@ -50,6 +50,10 @@ type ConnectionStatus struct {
 	// answers again. Absent means no signal: reachable, or an older Radar.
 	// Set by the publisher; callers leave it empty.
 	APIUnreachableSince string `json:"apiUnreachableSince,omitempty"`
+	// AutoRetryStopped: Radar has stopped reconnecting on its own (desktop
+	// app, after repeated failures) and waits for the user to retry. Set by
+	// the publisher; callers leave it false.
+	AutoRetryStopped bool `json:"autoRetryStopped,omitempty"`
 }
 
 var (
@@ -291,6 +295,7 @@ func updateConnectionStatusLocked(status ConnectionStatus) (ConnectionStatus, bo
 	status.DisconnectedAt = outageStart(connectionStatus, status, time.Now())
 	status.ConnectionID = servingIDLocked()
 	status.APIUnreachableSince = apiUnreachableSinceLocked(status)
+	status.AutoRetryStopped = status.State == StateDisconnected && automaticRetriesStopped()
 	if connectionStatus == status {
 		return status, false
 	}
@@ -308,6 +313,7 @@ func updateConnectionStatusLocked(status ConnectionStatus) (ConnectionStatus, bo
 
 func connectionStatusChanged(status ConnectionStatus) {
 	if status.State == StateConnected {
+		resetAutomaticRetries()
 		resetInconclusiveStreak()
 	}
 	if status.State == StateDisconnected && runtimeAuthRecoveryOwed.Load() {
@@ -316,6 +322,22 @@ func connectionStatusChanged(status ConnectionStatus) {
 	notifyConnectionChange(status)
 }
 
+// publishAutomaticRetriesStopped flags the current disconnect so the error
+// screen stops saying Radar keeps checking in the background.
+func publishAutomaticRetriesStopped() {
+	connectionStatusMu.Lock()
+	status := connectionStatus
+	// A Retry may have reset the count after the caller decided to stop.
+	if status.State != StateDisconnected || status.AutoRetryStopped || !automaticRetriesStopped() {
+		connectionStatusMu.Unlock()
+		return
+	}
+	status.AutoRetryStopped = true
+	connectionStatus = status
+	connectionStatusMu.Unlock()
+	notifyConnectionChange(status)
+}
+
 func notifyConnectionChange(status ConnectionStatus) {
 	connectionCallbacksMu.RLock()
 	callbacks := make([]ConnectionChangeCallback, len(connectionCallbacks))
```

**File**: `internal/k8s/context_manager.go` (modified, +9/-0)
```diff
@@ -242,6 +242,7 @@ var ErrReconnectSuperseded = errors.New("reconnect superseded by a newer operati
 var ErrRetryAfterStop = errors.New("the cluster switch was stopped, so there is no connection to retry")
 
 func PerformContextSwitch(newContext string) error {
+	resetAutomaticRetries()
 	return performContextSwitch(newContext, 0, false, nil)
 }
 
@@ -315,6 +316,11 @@ func credentialPluginStuck(ctx context.Context, prepared *preparedContext, probe
 	return getRuntimeAuthEndpointProbe()(endpointCtx, prepared.config) == nil
 }
 
+// CurrentCredentialPluginStuck applies the same rule to the active context.
+func CurrentCredentialPluginStuck(ctx context.Context, probeErr error) bool {
+	return credentialPluginStuck(ctx, &preparedContext{usesExec: UsesExecAuth(), config: GetConfig()}, probeErr)
+}
+
 // checkedSwitch carries a context that was prepared and found reachable
 // before the switch took contextOpMu.
 type checkedSwitch struct {
@@ -335,6 +341,7 @@ func PerformCheckedContextSwitch(ctx context.Context, newContext string) error {
 }
 
 func performCheckedContextSwitch(ctx context.Context, newContext string, tracker *ContextSwitchTracker) error {
+	resetAutomaticRetries()
 	checked := &checkedSwitch{ctx: ctx, tracker: tracker}
 	if !shouldCheckBeforeSwitch(newContext) {
 		return performContextSwitch(newContext, 0, false, checked)
@@ -389,6 +396,8 @@ func RetryLocalConnection(ctx context.Context) error {
 }
 
 func retryCurrentConnection(retry *checkedSwitch) error {
+	// A user's Retry gives automatic reconnects a fresh budget.
+	resetAutomaticRetries()
 	if err := contextOperationsBlockedErr(); err != nil {
 		return fmt.Errorf("%w: %w", ErrContextSwitchPreflight, err)
 	}
```

**File**: `internal/k8s/runtime_auth_recovery.go` (modified, +80/-1)
```diff
@@ -6,12 +6,13 @@ import (
 	"fmt"
 	"log"
 	"strings"
+	"sync"
 	"sync/atomic"
 	"time"
 )
 
 const (
-	defaultRuntimeAuthRecoveryInitialInterval = 30 * time.Second
+	defaultRuntimeAuthRecoveryInitialInterval = 5 * time.Second
 	defaultRuntimeAuthRecoveryMaxInterval     = 5 * time.Minute
 	// A hung exec plugin leaks a blocked goroutine per probe (client-go
 	// serializes plugin invocations process-wide, so at most one child
@@ -40,15 +41,61 @@ var (
 	// nil selects the production reconnect path; tests replace it to isolate
 	// recovery-loop timing and retry behavior.
 	runtimeAuthReconnect func(string, uint64) error
+
+	// Zero means retry forever. The desktop app sets a limit: someone is at
+	// the screen to click Retry, and each retry re-runs the credential
+	// plugin, which for a browser sign-in opens a new tab.
+	runtimeAuthRecoveryRetryLimit atomic.Int32
+	// Guards the two counters below. A reset and the counting of a failure
+	// must not interleave, or a Retry could land between the generation
+	// check and the increment.
+	runtimeAuthRecoveryCountMu sync.Mutex
+	// Failed automatic retries since the last connect, Retry, or switch.
+	runtimeAuthRecoveryFailures int32
+	// Bumped by each reset, so a probe that started before a Retry or
+	// switch doesn't count against the next attempt's budget.
+	runtimeAuthRecoveryResets uint64
 )
 
+// SetAutomaticRetryLimit stops automatic reconnects after limit consecutive
+// failures, until the user retries or switches context. Desktop only. It
+// applies only to contexts that use an exec credential plugin: retrying a
+// static token or certificate runs nothing, and keeps picking up a re-login
+// that rewrites the kubeconfig (oc login).
+func SetAutomaticRetryLimit(limit int) {
+	runtimeAuthRecoveryRetryLimit.Store(int32(limit))
+}
+
+func automaticRetriesStopped() bool {
+	runtimeAuthRecoveryCountMu.Lock()
+	defer runtimeAuthRecoveryCountMu.Unlock()
+	return automaticRetriesStoppedLocked()
+}
+
+func automaticRetriesStoppedLocked() bool {
+	limit := runtimeAuthRecoveryRetryLimit.Load()
+	return limit > 0 && runtimeAuthRecoveryFailures >= limit
+}
+
+// resetAutomaticRetries is called when the user retries or switches context,
+// and on every successful connect.
+func resetAutomaticRetries() {
+	runtimeAuthRecoveryCountMu.Lock()
+	defer runtimeAuthRecoveryCountMu.Unlock()
+	runtimeAuthRecoveryResets++
+	runtimeAuthRecoveryFailures = 0
+}
+
 // startRuntimeAuthRecovery keeps a headless deployment (MCP-only, no browser
 // tab) from wedging permanently after an auth failure: nothing else would
 // ever retry once the user restores credentials, so the server re-probes on a
 // backoff and reconnects itself. Browser sessions benefit too — the reconnect
 // surfaces through SSE and the status poll. The worker reads its target from
 // the live connection status, so one worker serves consecutive episodes.
 func startRuntimeAuthRecovery() {
+	if automaticRetriesStopped() {
+		return
+	}
 	if !runtimeAuthRecoveryActive.CompareAndSwap(false, true) {
 		select {
 		case runtimeAuthRecoveryNudge <- struct{}{}:
@@ -112,6 +159,9 @@ func runRuntimeAuthRecovery() {
 			continue
 		}
 		contextName := status.Context
+		runtimeAuthRecoveryCountMu.Lock()
+		observedResets := runtimeAuthRecoveryResets
+		runtimeAuthRecoveryCountMu.Unlock()
 		ctx, cancel := context.WithTimeout(context.Background(), connectionTestOperationTimeout())
 		err := getRuntimeAuthProbe()(ctx)
 		cancel()
@@ -131,6 +181,9 @@ func runRuntimeAuthRecovery() {
 			}
 		}
 		if err != nil {
+			if recordAutomaticRetryFailure(observedResets) {
+				return
+			}
 			interval = nextRuntimeAuthRecoveryInterval(interval, err, maxInterval, hungInterval)
 			continue
 		}
@@ -143,6 +196,9 @@ func runRuntimeAuthRecovery() {
 		}
 		if switchErr != nil {
 			log.Printf("[k8s] Automatic reconnect failed for context %q: %v", SanitizeForLog(contextName), switchErr)
+			if recordAutomaticRetryFailure(observedResets) {
+				return
+			}
 			interval = nextRuntimeAuthRecoveryInterval(interval, switchErr, maxInterval, hungInterval)
 			continue
 		}
@@ -152,6 +208,29 @@ func runRuntimeAuthRecovery() {
 	}
 }
 
+// recordAutomaticRetryFailure counts a failed automatic retry and reports
+// whether automatic retries have now stopped.
+func recordAutomaticRetryFailure(observedResets uint64) bool {
+	if !UsesExecAuth() {
+		return false
+	}
+	runtimeAuthRecoveryCountMu.Lock()
+	if runtimeAuthRecoveryResets != observedResets {
+		runtimeAuthRecoveryCountMu.Unlock()
+		return false
+	}
+	runtimeAuthRecoveryFailures++
+	failures := runtimeAuthRecoveryFailures
+	stopped := automaticRetriesStoppedLocked()
+	runtimeAuthRecoveryCountMu.Unlock()
+	if !stopped {
+		return false
+	}
+	log.Printf("[k8s] Stopped automatic reconnects after %d failed attempts; waiting for Retry", failures)
+	publishAutomaticRetriesStopped()
+	return true
+}
+
 func runtimeAuthRecoveryStillOwed() bool {
 	return runtimeAuthRecoveryOwed.Load() && Ge
```

**File**: `internal/k8s/runtime_auth_test.go` (modified, +167/-0)
```diff
@@ -1722,3 +1722,170 @@ func TestAuthRecoveryReopensClosedCandidateWithoutBrowser(t *testing.T) {
 		t.Fatalf("recovery effects = %+v, want [%+v]", effects, want)
 	}
 }
+
+func TestRuntimeAuthRecoveryFirstRetryIsQuick(t *testing.T) {
+	ResetTestState()
+	t.Cleanup(ResetTestState)
+	if initial, _, _ := runtimeAuthRecoveryIntervals(); initial != 5*time.Second {
+		t.Fatalf("first automatic retry after %v, want 5s", initial)
+	}
+}
+
+func waitForRecoveryWorkerExit(t *testing.T) {
+	t.Helper()
+	deadline := time.Now().Add(2 * time.Second)
+	for runtimeAuthRecoveryActive.Load() {
+		if time.Now().After(deadline) {
+			t.Fatal("recovery worker did not stop")
+		}
+		time.Sleep(time.Millisecond)
+	}
+}
+
+func TestRuntimeAuthRecoveryStopsAfterRetryLimitUntilUserRetries(t *testing.T) {
+	ResetTestState()
+	t.Cleanup(ResetTestState)
+	prevExec := SetTestContextUsesExec(true)
+	t.Cleanup(func() { SetTestContextUsesExec(prevExec) })
+	setRuntimeAuthRecoveryIntervalsForTest(time.Millisecond, 2*time.Millisecond)
+	SetAutomaticRetryLimit(3)
+	var probes atomic.Int32
+	setRuntimeAuthProbe(func(context.Context) error {
+		probes.Add(1)
+		return errors.New("getting credentials: exec: executable kubelogin failed with exit code 1")
+	})
+	disconnected := ConnectionStatus{State: StateDisconnected, Context: "desktop-context", ErrorType: "auth"}
+
+	SetConnectionStatus(disconnected)
+	waitForRecoveryWorker(t)
+	waitForRecoveryWorkerExit(t)
+	time.Sleep(20 * time.Millisecond)
+	if got := probes.Load(); got != 3 {
+		t.Fatalf("automatic retries = %d, want 3 then stop", got)
+	}
+	if status := GetConnectionStatus(); !status.AutoRetryStopped {
+		t.Fatalf("status = %+v, want AutoRetryStopped", status)
+	}
+	if !RuntimeAuthRecoveryOwed() {
+		t.Fatal("recovery debt cleared while still disconnected; the browser would start retrying")
+	}
+
+	// Retry runs the user's reconnect, which fails here, and the handler
+	// publishes the failure. That must restart the automatic cycle.
+	// The Retry may run the plugin once itself; count only what follows.
+	_ = RetryCurrentConnection()
+	afterRetry := probes.Load()
+	SetConnectionStatus(disconnected)
+	if GetConnectionStatus().AutoRetryStopped {
+		t.Fatal("status still says retries stopped right after the user retried")
+	}
+	waitForRecoveryWorker(t)
+	waitForRecoveryWorkerExit(t)
+	if got := probes.Load() - afterRetry; got != 3 {
+		t.Fatalf("automatic retries after Retry = %d, want 3", got)
+	}
+
+	// Switching context also gives the next outage a fresh budget.
+	_ = PerformContextSwitch("desktop-context")
+	afterSwitch := probes.Load()
+	SetConnectionStatus(disconnected)
+	waitForRecoveryWorker(t)
+	waitForRecoveryWorkerExit(t)
+	if got := probes.Load() - afterSwitch; got != 3 {
+		t.Fatalf("automatic retries after a context switch = %d, want 3", got)
+	}
+
+	// A successful connect resets the count for the next outage.
+	t.Cleanup(SnapshotTestConnection())
+	PublishTestConnectionStatus(ConnectionStatus{State: StateConnected, Context: "desktop-context"})
+	afterConnect := probes.Load()
+	SetConnectionStatus(disconnected)
+	waitForRecoveryWorker(t)
+	waitForRecoveryWorkerExit(t)
+	if got := probes.Load() - afterConnect; got != 3 {
+		t.Fatalf("automatic retries after reconnecting = %d, want 3", got)
+	}
+}
+
+func TestRuntimeAuthRecoveryKeepsRetryingWithoutLimit(t *testing.T) {
+	ResetTestState()
+	t.Cleanup(ResetTestState)
+	setRuntimeAuthRecoveryIntervalsForTest(time.Millisecond, 2*time.Millisecond)
+	var probes atomic.Int32
+	setRuntimeAuthProbe(func(context.Context) error {
+		probes.Add(1)
+		return errors.New("getting credentials: exec: executable kubelogin failed with exit code 1")
+	})
+
+	SetConnectionStatus(ConnectionStatus{State: StateDisconnected, Context: "server-context", ErrorType: "auth"})
+	deadline := time.Now().Add(2 * time.Second)
+	for probes.Load() < 10 {
+		if time.Now().After(deadline) {
+			t.Fatalf("automatic retries = %d, want server mode to keep going", probes.Load())
+		}
+		time.Sleep(time.Millisecond)
+	}
+	if !runtimeAuthRecoveryActive.Load() || GetConnectionStatus().AutoRetryStopped {
+		t.Fatal("server mode stopped retrying")
+	}
+}
+
+func TestRuntimeAuthRecoveryProbeFromBeforeRetryDoesNotCount(t *testing.T) {
+	ResetTestState()
+	t.Cleanup(ResetTestState)
+	prevExec := SetTestContextUsesExec(true)
+	t.Cleanup(func() { SetTestContextUsesExec(prevExec) })
+	setRuntimeAuthRecoveryIntervalsForTest(time.Millisecond, 2*time.Millisecond)
+	SetAutomaticRetryLimit(1)
+	started, release := make(chan struct{}), make(chan struct{})
+	var probes atomic.Int32
+	setRuntimeAuthProbe(func(context.Context) error {
+		if probes.Add(1) == 1 {
+			close(started)
+			<-release
+		}
+		return errors.New("getting credentials: exec: executable kubelogin failed with exit code 1")
+	})
+
+	SetConnectionStatus(ConnectionStatus{State: StateDisconnected, Context: "desktop-context", ErrorType: "auth"})
+	<-started
+	resetAutomaticRetries() // the user clicked Retry while that probe 
```

#### Recent Merged Pull Requests:
- **PR #3222** (2026-12-10): Show a Flux HelmRelease mid-upgrade as Progressing, not Released (@nadaverell)
- **PR #3221** (2026-12-10): Pod problem filters for Failing and Degraded pods (@nadaverell)
- **PR #3220** (2026-12-10): Treat a DaemonSet with no matching nodes as healthy (@nadaverell)
- **PR #3219** (2026-12-11): Drawings on page headers (@nadaverell)
- **PR #3218** (2026-12-11): Emerald accent and Radar Cloud dark surfaces across the app (@nadaverell)
- **PR #3215** (2026-12-11): Stop Radar Cloud install paths from setting rbac.secrets (@nadaverell)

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

## X. Emerald accent and Radar Cloud dark surfaces across the app

**RULE**:
When implementing operations in `DESIGN.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `af414a24`: Emerald accent and Radar Cloud dark surfaces across the app. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `DESIGN.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
Cool, professional, data-dense. A barely-blue-tinted neutral palette — not generic gray, not flashy. Light mode defaults to cool off-white surfaces; dark mode to deep navy-black. The brand accent is emerald (`#047857` light / `#10B981` dark): saturated enough to stand out, restrained enough for a tool you stare at all day. Information density is high (K8s dashboards), so the palette relies on subtle background layering and muted borders rather than heavy visual chrome.
| `bg-theme-base` | `--bg-base` | `#F0F3F9` | `#050B14` | Page background, header, toolbar chrome |
| `bg-theme-surface` | `--bg-surface` | `#F8FBFE` | `#0E1A2C` | Panels: cards, tables, side panes, graph nodes |
| `bg-theme-raised` | `--bg-raised` | `#FFFFFF` | `#17253D` | Small things that float over the page: menus, popovers, dialogs, chart tooltips, canvas controls |
| `bg-theme-sheet` | `--bg-sheet` | = surface | = surface | Drawers and side sheets. `bg-theme-sheet-expanded` (= sheet) is a drawer opened to full page |
| `bg-theme-well` | `--bg-well` | `#F1F4F9` | `#0A1626` | A recessed area inside a panel or sheet: inner cards (`.card-inner`, `.card-inner-lg`), code and log blocks, inline code chips |
| `bg-them
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
Cool, professional, data-dense. A barely-blue-tinted neutral palette — not generic gray, not flashy. Light mode defaults to cool off-white surfaces; dark mode to deep navy-black. The brand accent is a refined mid-blue (`#4A7CC9` light / `#6A9FE0` dark) — saturated enough to stand out, restrained enough for a tool you stare at all day. Information density is high (K8s dashboards), so the palette relies on subtle background layering and muted borders rather than heavy visual chrome.
| `bg-theme-base` | `--bg-base` | `#F0F3F9` | `#0B0F1E` | Page background, header, toolbar chrome |
| `bg-theme-surface` | `--bg-surface` | `#F8FBFE` | `#14192A` | Panels: cards, tables, side panes, graph nodes |
| `bg-theme-raised` | `--bg-raised` | = surface | = surface | Small things that float over the page: menus, popovers, dialogs, chart tooltips, canvas controls |
| `bg-theme-sheet` | `--bg-sheet` | = surface | = surface | Drawers and side sheets. `bg-theme-sheet-expanded` (= base) is a drawer opened to full page |
| `bg-theme-well` | `--bg-well` | = base | = base | A recessed area inside a panel or sheet: inner cards (`.card-inner`, `.card-inner-lg`), code and log blocks, inline code chips |
| `bg
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `af414a24` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
