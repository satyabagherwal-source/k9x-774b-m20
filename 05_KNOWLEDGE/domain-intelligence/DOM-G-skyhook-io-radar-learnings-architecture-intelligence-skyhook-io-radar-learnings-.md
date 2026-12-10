# Domain G — Architecture Intelligence: Architecture Intelligence: skyhook-io-radar-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io-radar-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T02:12:55.825Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-skyhook-io-radar-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io-radar-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T02:12:55.825Z`  
> **Learning ID**: `LEARN-EVO-skyhook-io-radar-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from skyhook-io-radar-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source**: github ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Source Version**: `15280ad3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T02:12:44.612Z  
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
> **Harvest Timestamp**: 2026-12-10T02:12:44.606Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `skyhook-io/radar`
- **Description**: The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster audits - all in one Go binary.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 4394 stars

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

### Incident Patch 1: `15280ad3` (2026-12-10)
**Commit Message**: fix(gpu): align GPU sharing, DCGM telemetry, Karpenter, Kueue, and extended-resource contracts (#3164)

## Summary

Implements pre-release contract alignment and upstream provider/exporter
correctness fixes across the GPU and Capacity surfaces (`#3130`,
`#3131`, `#3132`, `#3134`), plus a row-folding and accessibility
improvement on the Capacity Cluster Scheduling Card.

### 1. Canonical Node GPU Sharing & Physical-Count Classifier + DCGM
Telemetry Alignment (`#3132`)
- Added `pkg/accelerators/sharing.go` with canonical node-level GPU
sharing classification (`ClassifyNodeGPUSharing`, `IsSingleModeMIG`) and
shared `NodePhysicalGPUCount` (`pkg/accelerators/classify.go`) used by
both `pkg/accelerators` and `internal/prometheus/gpu.go`.
- Fixed `nvidia.com/mps.capable=true` false MPS classification (requires
explicit `sharing-strategy=mps`), guarded single-mode MIG with a valid
`-MIG-<profile>` suffix (rejecting `-MIG-INVALID` and unpartitioned
T4/L4/A10G nodes), handled GFD v0.20.2 `replicas=0` +
`sharing-strategy=none` on all-MIG nodes, and added GKE managed GPU
sharing & MIG label support
(`cloud.google.com/gke-gpu-sharing-strategy`,
`gke-max-shared-clients-per-gpu`, `gke-gpu-partiti

**File**: `CLAUDE.md` (modified, +1/-1)
```diff
@@ -45,7 +45,7 @@ Not everything is in this file. The following files contain critical details tha
 | Changing the **Helm chart** or **in-cluster deployment** (chart values, chart RBAC, ingress) | [deploy/helm/radar/README.md](deploy/helm/radar/README.md) — the canonical chart source (the `skyhook-io/helm-charts` copy is overwritten on release, never edit it there); [docs/in-cluster.md](docs/in-cluster.md) for deployment paths |
 | Working on the **Helm releases view** (release list, revisions, rollback, operation insight) | [docs/helm.md](docs/helm.md) |
 | Working on the **Metrics tab** (workload HTTP rate/errors/latency, CPU/memory/throttling) | [docs/workload-metrics.md](docs/workload-metrics.md) — metric sources, attribution, per-run-mode overrides; test with `make workload-metrics-demo` |
-| Working on **GPU telemetry** (`/api/prometheus/gpu/*`, dual-schema DCGM adapter, sharing honesty) | [docs/gpu-telemetry.md](docs/gpu-telemetry.md) — availability/scope states (`access_denied` vs `scope_unprovable`), dual-schema v4.10/legacy preference, HTTP RBAC gates, sharing modes (`exclusive`/`mig`/`time_sliced`/`mps`/`hami`/`unknown`), and Phase-1 boundaries; engine `internal/prometheus/gpu.go`, handlers `internal/prometheus/gpu_handlers.go` |
+| Working on **GPU telemetry** (`/api/prometheus/gpu/*`, dual-schema DCGM adapter, sharing honesty) | [docs/gpu-telemetry.md](docs/gpu-telemetry.md) — availability/scope states (`access_denied` vs `scope_unprovable`), dual-schema openmetrics/legacy preference, HTTP RBAC gates, sharing modes (`exclusive`/`mig`/`time_sliced`/`mps`/`hami`/`unknown`), and Phase-1 boundaries; shared classifier `pkg/accelerators/sharing.go`, engine `internal/prometheus/gpu.go`, handlers `internal/prometheus/gpu_handlers.go` |
 | Working on **workload source / running commit** | [docs/workload-source.md](docs/workload-source.md) — code vs deployment separation, provenance-first detection and inheritance flags, unknown reasons, per-mode registry credentials and limits; pure rules in `pkg/imagesource` + `pkg/gitops/deployed_source.go`, reader in `internal/images/source_reader.go`, handler in `internal/server/workload_source.go` |
 | Working on **application grouping** ("these workloads are one app", cross-cluster app identity) | [docs/app-grouping.md](docs/app-grouping.md) — the model, then the code files it names |
 | Touching **usage stats / telemetry** | [docs/usage-stats.md](docs/usage-stats.md) — it is a public promise of what is and isn't collected; a change that breaks it breaks the promise |
```

**File**: `docs/capacity.md` (modified, +3/-3)
```diff
@@ -30,8 +30,8 @@ The recurring posture check.
 
 - **KPI tiles** — NodePools (readiness), Nodes (+N outside Karpenter pools), NodeClaims with a lifecycle rollup ("8 ready · 1 launched · 1 failed · +1 orphaned"), Pending pods with a jump into Demand, and (when Kueue is detected) **Awaiting admission** with a jump into the Kueue admission card.
 - **Cluster scheduling capacity bar** — scheduled requests vs node allocatable across **all observed nodes** (`summary.clusterScheduling`); the Karpenter-scoped variant (`summary.scheduling`, Karpenter-pooled nodes only) renders only when no cluster-wide ledger could be built. Per resource (CPU, memory, plus any extended resource with allocatable or pending demand): scheduled requests fill the allocatable track proportionally; **in-flight claim capacity extends beyond the allocatable edge** (to scale — it is capacity that will exist once claims register, never capacity the scheduler can use today) and stays Karpenter-only, labeled with its manager; **pending demand is a count chip after a `//` discontinuity** — demand can exceed the whole fleet, and no bounded bar can draw 10× overflow proportionally without lying. A resource the fleet doesn't have renders as "0 requested of 0 allocatable · N pending" — the GPU-pool-missing story in one line.
-- **Kueue admission** (only on clusters where Kueue `Workload` CRDs are discovered — or when Kueue group discovery was partial, in which case an explicit unavailable error is returned; omitted with zero noise on non-Kueue clusters) — Suspended Kueue Workloads (Jobs, JobSets, etc.) create no Pods until admitted and Pod-based Kueue Workloads carry a scheduling gate, so neither appears in Overview's Pending pods count (Pod-based gated Workloads appear on Demand under "Held by scheduling gate"). Opening Capacity on a Kueue cluster starts `Workload` and `LocalQueue` watches scoped to Radar's configured namespace visibility (cluster-wide by default, or namespace-scoped under `--namespace-scope`). The card reuses Radar's shared Kueue admission classifier (`pkg/schedulinginsight.ClassifyKueueWorkload`) to partition Workloads into mutually exclusive populations: **actively awaiting admission** (grouped by Kueue reason and freshness — separating stale verdicts from earlier generations so newly edited queues are never misattributed — with `Declared demand` from `spec.podSets` for unreserved Workloads, `Reserved quota` from `status.admission.podSetAssignments` adjusted for partial admission and `status.reclaimablePods` for quota-reserved Workloads awaiting checks or topology, and up to 3 affected ClusterQueues — falling back to LocalQueues only when a ClusterQueue could not be resolved, without linking confirmed-missing LocalQueues), **Not waiting (doesn't add demand)** separating `AdmissionCheck Rejected` evidence from deactivated / on-hold Workloads, and a separate **Admitted, Pods pending** footer for admitted Workloads whose unscheduled ungated Pods are already counted in Pending pods (matched via lazy, budgeted, multi-hop UID-verified ownership with zero double-counting). Each population carries an explicit server-computed `certainty` alongside `pkg/resourceapi.Coverage` so partial or narrowed Workload, LocalQueue, Pod, or owner-chain visibility surfaces explicit `≥` lower bounds and notices, partial zeros read as "none observed", and denied/unobserved reads never render as zero.
-- **Operational signals** — prioritized findings (limit pressure, repeated pool launch failures in the trailing 30-minute activity window, registration health, blocked disruption, pending-demand states), each linking to its diagnosis (`Pool launches failing` links directly to Activity filtered to the affected pool).
+- **Kueue admission** (only on clusters where Kueue `Workload` CRDs are discovered — or when Kueue group discovery was partial, in which case an explicit unavailable error is returned; omitted with zero noise on non-Kueue clusters) — Suspended Kueue Workloads (Jobs, JobSets, etc.) create no Pods until admitted and Pod-based Kueue Workloads carry a scheduling gate, so neither appears in Overview's Pending pods count (Pod-based gated Workloads appear on Demand under "Held by scheduling gate"). Opening Capacity on a Kueue cluster starts `Workload` and `LocalQueue` watches scoped to Radar's configured namespace visibility (cluster-wide by default, or namespace-scoped under `--namespace-scope`). The card reuses Radar's shared Kueue admission classifier (`pkg/schedulinginsight.ClassifyKueueWorkload`) to partition Workloads into mutually exclusive populations: **actively awaiting admission** (grouped by Kueue reason and freshness — separating stale verdicts from earlier generations so newly edited queues are never misattributed — with `Declared demand` from `spec.podSets` for unreserved Workloads, `Reserved quota` from `status.admission.podSetAssignments` adjusted for partial admission and `status.reclaimablePods` for quota-reserved Workloads awaiting 
```

**File**: `docs/gpu-telemetry.md` (modified, +24/-23)
```diff
@@ -3,19 +3,20 @@
 Radar reads GPU compute utilization and framebuffer memory from your existing Prometheus-compatible backend (Prometheus, VictoriaMetrics, Thanos Query, or Grafana Mimir) scraping NVIDIA DCGM Exporter. It exposes curated, scope-checked, dual-schema endpoints without exposing raw PromQL to the browser.
 
 - **Engine & normalization:** `internal/prometheus/gpu.go`
+- **Shared node sharing classifier:** `pkg/accelerators/sharing.go`
 - **HTTP handlers & RBAC gates:** `internal/prometheus/gpu_handlers.go`
 - **Capability flag:** `GET /api/capabilities` advertises `features.gpuTelemetry: true`
 - **Demo cluster:** `make gpu-metrics-demo` (fake GPU nodes and a static DCGM exposition, both schemas; see `scripts/gpu-metrics-demo/README.md`)
 
 ## Routes
 
-All routes accept an optional `?range=10m|30m|1h|3h|6h|12h|24h|48h|7d|14d` query parameter (omitted/blank performs an instant read; unrecognized non-blank values normalize to `1h`).
+All routes accept an optional `?range=10m|30m|1h|3h|6h|12h|24h|48h|7d|14d` query parameter (omitted/blank performs an instant read; unrecognized non-blank values normalize to `1h`). On range requests that reach telemetry collection, the response includes `range`, `start`, `end`, and `stepSeconds`; these fields are omitted on pre-collection handler failures (such as `access_denied`, `prometheus_unavailable`, or workload Pod-scope resolution failures).
 
 | Route | Required RBAC | Notes |
 |-------|---------------|-------|
-| `GET /api/prometheus/gpu/cluster` | `list pods` (all namespaces) + `list nodes` | Redacts Pod identity on devices in namespaces where the caller lacks `get pods` or the cache is pinned away. |
+| `GET /api/prometheus/gpu/cluster` | `list pods` (all namespaces) + `list nodes` | Redacts Pod identity (`pod`, `attributionMismatch`, `distinctPodUids`, `coResidentPods`) on devices in namespaces where the caller lacks `get pods` or the cache is pinned away. Range `samples` contain only numeric device metrics. |
 | `GET /api/prometheus/gpu/nodes/{name}` | `get nodes` | Same per-namespace Pod redaction as cluster scope. |
-| `GET /api/prometheus/gpu/workloads/{kind}/{namespace}/{name}` | `get <kind>` in `{namespace}` (+ `list pods` in `{namespace}` for controller kinds) | Accepts `Pod`, `Deployment`, `StatefulSet`, `DaemonSet`, `ReplicaSet`, `Job`, `CronJob` (case-insensitive; canonical casing echoed in `target.kind`). Controller kinds resolve current owned Pods (capped at 500). |
+| `GET /api/prometheus/gpu/workloads/{kind}/{namespace}/{name}` | `get <kind>` in `{namespace}` (+ `list pods` in `{namespace}` for controller kinds) | Accepts `Pod`, `Deployment`, `StatefulSet`, `DaemonSet`, `ReplicaSet`, `Job`, `CronJob` (case-insensitive; canonical casing echoed in `target.kind`). Controller kinds resolve current owned Pods (capped at 500): `pods` reports the selected Pod count (including explicit `0`, populated before backend/scope checks), and `podsTotal` is emitted for any positive workload scope total (not only when capped). |
 
 AI clients read the Node and workload routes through MCP `get_resource` with `include=gpu`: the same handler serves it, so the body under `gpu` (an instant read, no `range`), its states and its gate are the route's own. `get_resource`'s own read gate applies first. MCP adds two things: a target that cannot be using a GPU is answered `no_gpu_requested` without querying (decided from the Pods the read would query, or the Node's GPU signals; the REST routes never return this state), and the device list is bounded with a summary over all devices. See [mcp.md](mcp.md).
 
@@ -25,51 +26,51 @@ Callers must inspect `status` before interpreting `devices` or device counts. Mi
 
 | `status` | HTTP | `schema` | Key fields | Meaning |
 |----------|------|----------|------------|---------|
-| `available` | `200` | `v4.10` \| `legacy` \| `mixed` | `devices[]`, `physicalDeviceCount`, `logicalDeviceCount` | At least one usable curated compute or framebuffer reading matched the target. |
+| `available` | `200` | `openmetrics` \| `legacy` \| `mixed` | `devices[]`, `observedPhysicalDeviceCount`, optional `reason` | At least one usable curated compute or framebuffer reading matched the target. `observedPhysicalDeviceCount` is omitted on all non-available states so unavailable responses never serialize as `0`. `reason` is populated when ambiguous `vgpu`-labeled compute or framebuffer-used series were withheld without an unattributed whole-device substitute while other readings survived. |
 | `prometheus_unavailable` | `200` | `none` | `reason` | No Prometheus backend is configured or reachable. |
 | `query_failed` | `200` / `502` / `503` | `none` | `reason` | Upstream query failed, timed out, returned partial/warning data, or cluster cache could not resolve workload Pods. Upstream URLs and raw error bodies are sanitized from `reason` and recorded via `internal/errorlog`. |
 | `access_denied` | `403` | `none` | `reason`, `error` | Caller lacks Kubernet
```

**File**: `docs/mcp.md` (modified, +1/-1)
```diff
@@ -854,7 +854,7 @@ Warning events in workload `diagnose` exclude events whose `involvedObject.uid`
 
 `podNames` lists the Pods controlled by the observed workload, with API group, kind, name and UID matched throughout controller ownership. Names are sorted and capped at 50; `podNamesTruncated` marks the cap, and `pods` counts the full set. Scope a follow-up `query_prometheus` to the listed names and namespace (`pod=~'^(a|b)$'`); a prefix such as `pod=~'api-.*'` can include sibling workloads.
 
-When a pending Pod's selector or node affinity matches a Ready Karpenter NodePool, `diagnose` aligns `startupBlockers` and `relatedIssues` to the pool's provisioning status and adds `capacityProvisioning` (`targetPools`, per-pool `pools` failure counts and reasons from the trailing 30-minute activity window, up to 8 bounded `recentEvents` with `recentEventsTruncated` when more exist, and `historyUnavailable`/`historyTruncated` coverage flags when timeline history is unavailable or bounded). When a pending Pod explicitly pins an existing Karpenter NodePool that is `NotReady` or requires permanent taint tolerations the Pod lacks, `diagnose` surfaces that causal diagnosis in `startupBlockers` and `relatedIssues` without attaching launch-failure history in `capacityProvisioning`. Pinned-pool diagnoses require permission to list Karpenter `NodePools` (plus `Nodes` when live node inventory is checked to rule out cordoned or tainted target nodes); launch-history evidence additionally requires listing `NodeClaims` and cluster `Events` as applicable. Callers lacking the required reads see degraded blockers without leaking unread pool or launch-failure data.
+When a pending Pod's selector or node affinity matches a Ready Karpenter NodePool, `diagnose` aligns `startupBlockers` and `relatedIssues` to the pool's provisioning status and adds `capacityProvisioning` (`targetPools`, per-pool `pools` failure counts and reasons containing only target pools with observed failures in the trailing 30-minute activity window — omitted when zero failures are observed or history is unavailable — with `reasons[]` carrying `{reason, count}` failure-observation counts per pool, up to 8 bounded `recentEvents` with `recentEventsTruncated` when more exist, string enum `historyUnavailable` set to `"timeline_unavailable"` or `"timeline_query_failed"` when timeline history cannot be read, and boolean `historyTruncated` when timeline history is bounded). When a pending Pod explicitly pins an existing Karpenter NodePool that is `NotReady` or requires permanent taint tolerations the Pod lacks, `diagnose` surfaces that causal diagnosis in `startupBlockers` and `relatedIssues` without attaching launch-failure history in `capacityProvisioning`. Pinned-pool diagnoses require permission to list Karpenter `NodePools` (plus `Nodes` when live node inventory is checked to rule out cordoned or tainted target nodes); launch-history evidence additionally requires listing `NodeClaims` and cluster `Events` as applicable. Callers lacking the required reads see degraded blockers without leaking unread pool or launch-failure data.
 
 When the scheduler names an untolerated taint, the blocker's `cause` compares it with the Pod's tolerations, for example "Blocking taint nvidia.com/gpu=present:NoSchedule. This Pod has no toleration for it." Older schedulers name the taint's key and value; newer ones say only "untolerated taint(s)", so the taints come from the cached nodes the Pod targets through its nodeSelector and required node affinity, leaving out node lifecycle taints. The effect comes from those nodes (`NoSchedule` or `NoExecute`; `PreferNoSchedule` never blocks) and is left out when they disagree or none is cached; a taint the scheduler names that only nodes the Pod doesn't target carry is not named. At most three taints are named. Issues carries the same text as its `cause`. When a Karpenter NodePool diagnosis applies instead (the provisioning status above, or a single NodePool the Pod pins that is NotReady or declares a taint the Pod doesn't tolerate), its cause replaces this one. A caller who can't list NodePools then gets the taints the scheduler named for the provisioning status, and no cause for a pinned NodePool. A caller who can't list Nodes gets only the taints the scheduler named, without their effect.
 
```

**File**: `docs/nodes.md` (modified, +6/-4)
```diff
@@ -97,10 +97,12 @@ under-requested. Reads are backed by the Pod informer's `spec.nodeName` index
 (`k8score.PodNodeNameIndex` / `ResourceCache.ReadablePodsByNode`), avoiding
 full-cluster Pod scans (O(pods-on-node) per queried store) across cluster-wide,
 single-namespace, multi-namespace partitioned, and paged Pod informers while
-enforcing the same per-namespace readiness and RBAC boundaries. The response always binds `nodeUid`, includes
-`requestingPods` (per-resource count of non-terminal bound Pods requesting a
-positive quantity), and carries explicit `podCoverage` (`pkg/resourceapi`) plus
-`certainty` (`exact`, `lower_bound`, `unknown`):
+enforcing the same per-namespace readiness and RBAC boundaries. The response
+always binds `nodeUid`, includes `requestingPods` (per-resource count of
+non-terminal bound Pods requesting a positive quantity; omitted via `omitempty`
+when 0 observed Pods request resources on an observed Node as well as when
+`certainty` is `unknown`), and carries explicit `podCoverage` (`pkg/resourceapi`)
+plus `certainty` (`exact`, `lower_bound`, `unknown`):
 
 - `exact` holds only when Pods were read across `all_namespaces` with no
   narrowing or gaps.
```

**File**: `internal/capacity/activity.go` (modified, +77/-56)
```diff
@@ -391,12 +391,12 @@ func classifyNodeClaimConditionChange(event timeline.TimelineEvent) (activityCla
 		if conditionType == "Ready" && status == "True" {
 			return directActivity(capacityapi.ActivityProvision, capacityapi.ActivityCompleted, "nodeclaim_ready"), true
 		}
-		if !karpenter.IsFailedLifecycleConditionForVersion(event.APIVersion, metav1.Condition{Status: metav1.ConditionStatus(status), Reason: reason}) {
+		if !karpenter.IsFailedLifecycleConditionForVersion(event.APIVersion, metav1.Condition{Type: conditionType, Status: metav1.ConditionStatus(status), Reason: reason}) {
 			continue
 		}
 		switch conditionType {
 		case "Launched":
-			c := directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "launch_failed")
+			c := directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, launchFailureReasonCode(reason, "", "launch_failed"))
 			c.rawReason = reason
 			return c, true
 		case "Registered":
@@ -461,64 +461,85 @@ func splitConditionSignal(signal string) (string, string) {
 // DisruptionBlocked and Unconsolidatable read as disruption *happening* — the
 // opposite of what they mean — and launch failures like
 // InsufficientCapacityError disappear into generic termination.
-var karpenterEventClassifications = map[string]activityClassification{
-	"InsufficientCapacityError":         directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "insufficient_capacity"),
-	"InsufficientInstanceCapacity":      directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "insufficient_capacity"),
-	"UnfulfillableCapacity":             directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "unfulfillable_capacity"),
-	"VcpuLimitExceeded":                 directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "vcpu_limit_exceeded"),
-	"FleetQuotaExceeded":                directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "quota_exceeded"),
-	"SpotQuotaExceeded":                 directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "quota_exceeded"),
-	"RequestLimitExceeded":              directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "quota_exceeded"),
-	"InsufficientFreeAddressesInSubnet": directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "insufficient_subnet_ips"),
-	"LaunchFailed":                      directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "launch_failed"),
-	"CreateError":                       directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "launch_failed"),
-	"NodeClassNotReady":                 directActivity(capacityapi.ActivityLaunchFailure, capacityapi.ActivityFailed, "nodeclass_not_ready"),
-	// Emitted by the NodePool, never by a NodeClaim: Karpenter could not even
-	// create one. Blocked, not failed — and never folded into a claim's
-	// provisioning lifecycle, which has not started.
-	"NoCompatibleInstanceTypes": directActivity(capacityapi.ActivityProvision, capacityapi.ActivityBlocked, "no_compatible_instance_types"),
-	"UnregisteredTaintMissing":  directActivity(capacityapi.ActivityRegistrationFailure, capacityapi.ActivityFailed, "registration_failed"),
-
-	"DisruptionBlocked":     directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityBlocked, "disruption_blocked"),
-	"Unconsolidatable":      directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityBlocked, "unconsolidatable"),
-	"ConsolidationRejected": directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityBlocked, "consolidation_rejected"),
-	"NodeRepairBlocked":     directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityBlocked, "node_repair_blocked"),
-
-	"Disrupted":                  directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityObserved, "disrupted"),
-	"DisruptionLaunching":        directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityOpen, "disruption_launching"),
-	"DisruptionWaitingReadiness": directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityOpen, "disruption_waiting_readiness"),
-	"DisruptionTerminating":      directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityOpen, "disruption_terminating"),
-	"ConsolidationCandidate":     directActivity(capacityapi.ActivityDisruption, capacityapi.ActivityObserved, "consolidation_candidate"),
-
-	"SpotInterrupted":             directActivity(capacityapi.ActivityInterruption, capacityapi.ActivityObserved, "spot_interrupted"),
-	"SpotRebalanceRecommendation": directActivity(capacityapi.ActivityInterruption, capacityapi.ActivityObserved, "rebalance_recommendation"),
-	"InstanceStopping":            directActivity(capacityapi.ActivityInterruption, capacityapi.ActivityObserved, "instance_stopping"),
-	"InstanceTerminating":         directActivity(capacityapi.ActivityInterruption, 
```

**File**: `internal/capacity/launch_failures.go` (modified, +59/-47)
```diff
@@ -7,6 +7,7 @@ import (
 	"time"
 
 	"github.com/skyhook-io/radar/pkg/capacityapi"
+	"github.com/skyhook-io/radar/pkg/karpenter"
 )
 
 const (
@@ -23,11 +24,6 @@ const (
 	maxLaunchFailureMessageLen = 220
 )
 
-type PoolFailureReasonCount struct {
-	Reason string `json:"reason"`
-	Count  int    `json:"count"`
-}
-
 type PoolIdentity struct {
 	UID       string
 	CreatedAt time.Time
@@ -49,7 +45,7 @@ type PoolLaunchFailureSummary struct {
 	LaunchFailures    int
 	BlockedProvisions int
 	HasEventEvidence  bool
-	Reasons           []PoolFailureReasonCount
+	Reasons           []capacityapi.ActionReasonCount
 	LatestAt          time.Time
 	LatestReason      string
 	LatestMessage     string
@@ -83,33 +79,6 @@ func (s PoolLaunchFailureSummary) FormatReasons(maxReasons int) string {
 	return strings.Join(parts, " · ")
 }
 
-// knownFailureTokens lists concrete provider/Karpenter failure codes ahead of
-// generic wrapper reasons (InsufficientCapacityError) so a specific cloud error
-// inside the message always wins over the wrapper.
-var knownFailureTokens = []struct {
-	needle    string
-	canonical string
-}{
-	{"vcpulimitexceeded", "VcpuLimitExceeded"},
-	{"insufficientinstancecapacity", "InsufficientInstanceCapacity"},
-	{"unfulfillablecapacity", "UnfulfillableCapacity"},
-	{"fleetquotaexceeded", "FleetQuotaExceeded"},
-	{"spotquotaexceeded", "SpotQuotaExceeded"},
-	{"requestlimitexceeded", "RequestLimitExceeded"},
-	{"insufficientfreeaddressesinsubnet", "InsufficientFreeAddressesInSubnet"},
-	{"nodeclassnotready", "NodeClassNotReady"},
-	{"launchtemplatenotfound", "LaunchTemplateNotFound"},
-	{"securitygroupsubnetvpcmismatch", "SecurityGroupSubnetVPCMismatch"},
-	{"instanceprofilenameinvalid", "InstanceProfileNameInvalid"},
-	{"aminotfound", "AMINotFound"},
-	{"invalidamiid", "InvalidAMIID"},
-	{"freetierineligible", "FreeTierIneligible"},
-	{"accountpendingverification", "AccountPendingVerification"},
-	{"unauthorizedoperation", "UnauthorizedOperation"},
-	{"nocompatibleinstancetypes", "NoCompatibleInstanceTypes"},
-	{"insufficientcapacityerror", "InsufficientCapacityError"},
-}
-
 // SummarizePoolLaunchFailuresForPools groups recent failed launch and blocked
 // provisioning episodes by NodePool name within the trailing window. When
 // currentPools is non-nil it scopes history to the current incarnation of each
@@ -164,7 +133,18 @@ func SummarizePoolLaunchFailuresForPools(
 
 	for _, record := range records {
 		ep := record.Episode
-		if ep.Pool == nil || ep.Pool.Ref.Name == "" {
+		var poolName, poolUID string
+		if ep.Pool != nil && ep.Pool.Ref.Name != "" {
+			poolName = ep.Pool.Ref.Name
+			poolUID = ep.Pool.UID
+		} else if ep.Claim != nil && ep.Claim.Ref.Name != "" && len(currentPools) > 0 {
+			// When a failed NodeClaim was deleted before Radar started, only its
+			// Kubernetes Event remains (ep.Pool == nil). Infer the live NodePool
+			// from the "<pool>-<5-char-alnum>" GenerateName pattern and keep
+			// poolUID empty so name-only recreation/CreatedAt guards still apply.
+			poolName = inferPoolFromClaimName(ep.Claim.Ref.Name, currentPools)
+		}
+		if poolName == "" {
 			continue
 		}
 		isLaunchFailure, isBlocked := classifyFailureEpisode(ep)
@@ -175,14 +155,13 @@ func SummarizePoolLaunchFailuresForPools(
 		if !cutoff.IsZero() && (at.IsZero() || at.Before(cutoff)) {
 			continue
 		}
-		poolName := ep.Pool.Ref.Name
 		if len(currentPools) > 0 {
 			cur, exists := currentPools[poolName]
 			if !exists {
 				continue
 			}
-			if ep.Pool.UID != "" {
-				if cur.UID != "" && ep.Pool.UID != cur.UID {
+			if poolUID != "" {
+				if cur.UID != "" && poolUID != cur.UID {
 					continue
 				}
 			} else {
@@ -261,11 +240,11 @@ func SummarizePoolLaunchFailuresForPools(
 		acc.summary.LatestAt = chosen.at
 		acc.summary.LatestReason = chosen.reason
 		acc.summary.LatestMessage = chosen.message
-		reasons := make([]PoolFailureReasonCount, 0, len(acc.reasons))
+		reasons := make([]capacityapi.ActionReasonCount, 0, len(acc.reasons))
 		for _, b := range acc.reasons {
-			reasons = append(reasons, PoolFailureReasonCount{Reason: b.canonical, Count: b.count})
+			reasons = append(reasons, capacityapi.ActionReasonCount{Reason: b.canonical, Count: b.count})
 		}
-		sortPoolFailureReasons(reasons)
+		SortActionReasons(reasons)
 		acc.summary.Reasons = reasons
 		sort.SliceStable(acc.summary.RecentEvents, func(i, j int) bool {
 			if !acc.summary.RecentEvents[i].At.Equal(acc.summary.RecentEvents[j].At) {
@@ -278,7 +257,10 @@ func SummarizePoolLaunchFailuresForPools(
 	return out
 }
 
-func sortPoolFailureReasons(reasons []PoolFailureReasonCount) {
+// SortActionReasons orders launch-failure reason counts deterministically:
+// concrete cloud/launch failure reasons ahead of NoCompatibleInstanceTypes
+// blocks, then count descending, then reason name ascending.
+func SortActionReasons(reasons []capacityapi.ActionReasonCount) {
 	sort.Slice(reasons, func(i, j int) bool {
 		iBlocked := strings.EqualFold(re
```

**File**: `internal/capacity/launch_failures_test.go` (modified, +244/-0)
```diff
@@ -1,6 +1,7 @@
 package capacity
 
 import (
+	"fmt"
 	"strings"
 	"testing"
 	"time"
@@ -566,6 +567,249 @@ func TestSummarizePoolLaunchFailuresForPools_IdentityAndCoherentLatest(t *testin
 			t.Fatalf("Ready-rollup condition failure must not be counted as a launch failure: %+v", got["ready-only-pool"])
 		}
 	})
+
+	t.Run("extracts concrete AWS, Azure, and GCP cloud provider error tokens ahead of InsufficientCapacityError", func(t *testing.T) {
+		cases := []struct {
+			message string
+			want    string
+		}{
+			{"CreateFleet: MaxSpotInstanceCountExceeded: Max spot instance count exceeded", "MaxSpotInstanceCountExceeded"},
+			{"NodeClaim gpu-batch-ready-csmcf event: creating instance, insufficient capacity, with fleet error(s), MaxSpotInstanceCountExceeded: Max spot instance count exceeded; UnfulfillableCapacity: Unable to fulfill capacity due to your request configuration. Please adjust your request and try again. (aws-error-code=UnfulfillableCapacity)", "MaxSpotInstanceCountExceeded"},
+			{"UnfulfillableCapacity: Unable to fulfill capacity due to your request configuration", "UnfulfillableCapacity"},
+			{"Not enough free addresses in subnet subnet-123", "InsufficientFreeAddressesInSubnet"},
+			{"Subnet subnet-123 does not have sufficient free IPv4 addresses or prefixes", "InsufficientFreeAddressesInSubnet"},
+			{"There aren't sufficient free Ipv4 addresses or prefixes", "InsufficientFreeAddressesInSubnet"},
+			{"regional on-demand vCPU quota limit for subscription has been reached", "RegionalQuotaReached"},
+			{"OverconstrainedZonalAllocationFailure: unable to allocate VM", "OverconstrainedZonalAllocationFailure"},
+			{"ZonalAllocationFailed: Allocation failed. We do not have sufficient capacity for the requested VM size in this zone", "ZonalAllocationFailure"},
+			{"AllocationFailed: Allocation failed. We do not have sufficient capacity for the requested VM size", "AllocationFailure"},
+			{"googleapi: Error 503: ZONE_RESOURCE_POOL_EXHAUSTED_WITH_DETAILS", "ZONE_RESOURCE_POOL_EXHAUSTED"},
+			{"googleapi: Error 403: QUOTA_EXCEEDED for NVIDIA_H100_GPUS", "QuotaExceeded"},
+			{"Azure ARM QuotaExceeded: core quota exceeded", "QuotaExceeded"},
+		}
+		for i, tc := range cases {
+			poolName := fmt.Sprintf("cloud-pool-%d", i)
+			events := []timeline.TimelineEvent{{
+				ID: fmt.Sprintf("ev-%d", i), Timestamp: now.Add(-2 * time.Minute),
+				Source: timeline.SourceK8sEvent, Kind: "NodeClaim", APIVersion: karpenter.APIVersionV1,
+				Name: fmt.Sprintf("nc-%d", i), UID: fmt.Sprintf("uid-%d", i), EventType: timeline.EventTypeWarning,
+				Reason: "InsufficientCapacityError", Message: tc.message,
+				Labels: map[string]string{karpenter.NodePoolLabelKey: poolName},
+			}}
+			got := SummarizePoolLaunchFailuresForPools(BuildActivityRecords(events), now, DefaultLaunchFailureWindow, nil)
+			summary, ok := got[poolName]
+			if !ok || summary.LatestReason != tc.want {
+				t.Errorf("message %q => reason %q (ok=%v), want %q", tc.message, summary.LatestReason, ok, tc.want)
+			}
+		}
+		if got := matchKnownFailureToken("", "subnet has sufficient free IPv4 addresses or prefixes"); got != "" {
+			t.Fatalf("positive IPv4 availability prose must not match failure token, got %q", got)
+		}
+	})
+
+	t.Run("end_to_end_condition_diffs_and_direct_events_for_azure_aws_gcp_launch_failures", func(t *testing.T) {
+		events := []timeline.TimelineEvent{
+			{
+				ID: "aks-cond", Seq: 1, Timestamp: now.Add(-5 * time.Minute),
+				Source: timeline.SourceInformer, Kind: "NodeClaim", APIVersion: karpenter.APIVersionV1,
+				Name: "aks-claim-1", UID: "aks-1", EventType: timeline.EventTypeUpdate,
+				Labels: map[string]string{karpenter.NodePoolLabelKey: "aks-gpu"},
+				Diff:   &k8score.DiffInfo{Fields: []k8score.FieldChange{{Path: "status.conditions[Launched]", NewValue: "Unknown\x00SubscriptionQuotaReached"}}},
+			},
+			{
+				ID: "aks-ev", Seq: 2, Timestamp: now.Add(-4 * time.Minute),
+				Source: timeline.SourceK8sEvent, Kind: "NodeClaim", APIVersion: karpenter.APIVersionV1,
+				Name: "aks-claim-2", UID: "aks-2", EventType: timeline.EventTypeWarning,
+				Reason: "SKUNotAvailable", Message: "SKU unavailable in zone",
+				Labels: map[string]string{karpenter.NodePoolLabelKey: "aks-gpu"},
+			},
+			{
+				ID: "aws-cond", Seq: 3, Timestamp: now.Add(-3 * time.Minute),
+				Source: timeline.SourceInformer, Kind: "NodeClaim", APIVersion: karpenter.APIVersionV1,
+				Name: "aws-claim-1", UID: "aws-1", EventType: timeline.EventTypeUpdate,
+				Labels: map[string]string{karpenter.NodePoolLabelKey: "aws-gpu"},
+				Diff:   &k8score.DiffInfo{Fields: []k8score.FieldChange{{Path: "status.conditions[Launched]", NewValue: "Unknown\x00UserDataSizeLimitExceeded"}}},
+			},
+			{
+				ID: "gcp-cond", Seq: 4, Timestamp: now.Add(-2 * time.Minute),
+				Source: timeline.SourceInformer, Kind: "NodeClaim", APIVersion: karpenter.APIVersionV1,
+				Name: "gcp-claim-1", UID: "gcp-1", EventType: timeline.EventTypeUpdate,
+				Labels: map[str
```

---

### Incident Patch 2: `a01d4aa2` (2026-12-09)
**Commit Message**: Decide when a Pod's exclusive GPU has been compute-quiet for a day (#3153)

## What

This adds the rule behind a future GPU efficiency advisory: given one
Pod and one of its GPUs, it decides whether that GPU has sat
compute-quiet for the last 24 hours, or gives the single reason it stays
silent.

**When it fires.** The Pod holds a whole GPU on its own (no sharing).
Over the full 24 hours, GPU activity stays low: 95% of the time it is
under 5%. Short bursts, like running one notebook cell, still fit under
that. The readings must cover the whole day without a gap longer than 10
minutes, the newest one must be at most 5 minutes old, and every reading
must be tied to this exact Pod by its UID.

**Every way it stays silent.** Each one comes back as a named reason:
- Telemetry can't be trusted for this Pod: Prometheus is unavailable,
the query failed, access is denied, the scope can't be proven, there is
no exporter, there are no series for the Pod, or the telemetry state is
one the rule doesn't recognise.
- The Pod is an inference server. Servers legitimately wait for
requests, so a quiet GPU there is expected. The caller decides which
Pods count as servers.
- The data is stale, the win

**File**: `pkg/gpuadvisory/advisory.go` (added, +372/-0)
```diff
@@ -0,0 +1,372 @@
+// Package gpuadvisory decides whether one Pod's GPU has been compute-quiet over
+// a sustained window. It judges compute activity only: GPU memory in use is
+// passed through when collected but never decides the outcome. It is a pure
+// function over readings the caller has already collected; it never queries
+// Prometheus or the cluster.
+//
+// The advisory fires only on evidence strong enough to show a user: one live
+// Pod, verified by pod_uid, alone on a whole physical GPU, measured
+// continuously and freshly for the full window. Anything less returns a single
+// suppression reason instead, so a missing or ambiguous reading is never shown
+// as a quiet GPU.
+package gpuadvisory
+
+import (
+	"cmp"
+	"slices"
+	"time"
+
+	"github.com/skyhook-io/radar/pkg/accelerators"
+)
+
+const (
+	// Window is how long the Pod must stay compute-quiet before the advisory
+	// fires. One day spans a full daily cycle (nightly jobs, working hours)
+	// while still catching an idle notebook or dev Pod before it has held the
+	// GPU for a week.
+	Window = 24 * time.Hour
+
+	// ExpectedSampleInterval is the step callers should query the window at.
+	// It sits well inside Prometheus's default 5m lookback, so a missing step
+	// means the exporter really reported nothing for minutes. Step timestamps
+	// are not scrape times: a failed scrape ends the series at once through
+	// Prometheus's staleness markers, but where none is written (Prometheus
+	// itself down, federated or remote-written data) lookback can repeat the
+	// last scrape for up to 5m, so a real outage of up to MaxSampleGap plus
+	// lookback, or a reading up to MaxSampleAge plus lookback old, can pass.
+	ExpectedSampleInterval = time.Minute
+
+	// MaxSampleGap is the largest tolerated gap between consecutive measured
+	// samples, and between the window start and the first sample. It absorbs
+	// an exporter restart or a few failed scrapes, not an outage.
+	MaxSampleGap = 10 * time.Minute
+
+	// MaxSampleAge is how old the latest measured sample may be at evaluation
+	// time. It matches the telemetry engine's own freshness bound.
+	MaxSampleAge = 5 * time.Minute
+
+	// ActivityThresholdPercent is the graphics-engine activity (DCGM
+	// GR_ENGINE_ACTIVE, or GPU_UTIL where profiling metrics are absent) that
+	// the window's p95 must stay strictly below. Any real training or
+	// inference loop holds this far above 5%; an idle CUDA context reads 0%.
+	// Using p95 tolerates short bursts, such as running one notebook cell.
+	ActivityThresholdPercent = 5.0
+)
+
+// TelemetryStatus is the telemetry engine's read state for the target, using
+// the engine's names.
+type TelemetryStatus string
+
+const (
+	TelemetryAvailable             TelemetryStatus = "available"
+	TelemetryPrometheusUnavailable TelemetryStatus = "prometheus_unavailable"
+	TelemetryQueryFailed           TelemetryStatus = "query_failed"
+	TelemetryAccessDenied          TelemetryStatus = "access_denied"
+	TelemetryScopeUnprovable       TelemetryStatus = "scope_unprovable"
+	TelemetryExporterAbsent        TelemetryStatus = "exporter_absent"
+	TelemetryNoSeriesForTarget     TelemetryStatus = "no_series_for_target"
+)
+
+// Provenance is how a sample was attributed to a Pod, using the telemetry
+// engine's names.
+type Provenance string
+
+const (
+	ProvenanceUIDVerified Provenance = "uid_verified"
+	ProvenanceNameMatched Provenance = "name_matched"
+	ProvenanceDeviceOnly  Provenance = "device_only"
+)
+
+// Sample is one timestamped reading on the device attributed to the Pod.
+type Sample struct {
+	Timestamp time.Time
+	// GraphicsActivityPercent is graphics-engine activity (0–100). Nil, NaN
+	// or out-of-range means not measured, which is never treated as 0%.
+	GraphicsActivityPercent *float64
+	// PodUID is the sample's pod_uid label; empty when the exporter does not
+	// emit it.
+	PodUID      string
+	Provenance  Provenance
+	SharingMode accelerators.SharingMode
+	MIG         bool
+	// DeviceUUID is the physical GPU's UUID. Empty means the device is not
+	// identified, which suppresses the advisory.
+	DeviceUUID string
+	Node       string
+	// VRAMUsedBytes is framebuffer used, when collected.
+	VRAMUsedBytes *int64
+}
+
+// Input is everything the decision needs for one Pod on one GPU. Evaluate
+// each GPU of a multi-GPU Pod separately.
+type Input struct {
+	Now        time.Time
+	Telemetry  TelemetryStatus
+	LivePodUID string
+	// Serving marks inference servers, which legitimately hold a model in
+	// VRAM while waiting for requests. Detecting them is the caller's job.
+	Serving bool
+	Samples []Sample
+}
+
+// Reason is why the advisory did not fire.
+type Reason string
+
+const (
+	ReasonPrometheusUnavailable Reason = Reason(TelemetryPrometheusUnavailable)
+	ReasonQueryFailed           Reason = Reason(TelemetryQueryFailed)
+	ReasonAccessDenied          Reason = Reason(TelemetryAccessDenied)
+	ReasonScopeUnprovable       Reason = Reason(TelemetryScopeUnp
```

**File**: `pkg/gpuadvisory/advisory_test.go` (added, +260/-0)
```diff
@@ -0,0 +1,260 @@
+package gpuadvisory
+
+import (
+	"math"
+	"testing"
+	"time"
+
+	"github.com/skyhook-io/radar/pkg/accelerators"
+)
+
+const liveUID = "uid-live"
+
+var now = time.Date(2026, 12, 8, 12, 0, 0, 0, time.UTC)
+
+func ptr[T any](v T) *T { return &v }
+
+// window returns one sample per ExpectedSampleInterval from the window start
+// to now, all verified, exclusive, on one device, at the given activity.
+func window(activity float64) []Sample {
+	var out []Sample
+	for ts := now.Add(-Window); !ts.After(now); ts = ts.Add(ExpectedSampleInterval) {
+		out = append(out, Sample{
+			Timestamp:               ts,
+			GraphicsActivityPercent: ptr(activity),
+			PodUID:                  liveUID,
+			Provenance:              ProvenanceUIDVerified,
+			SharingMode:             accelerators.SharingExclusive,
+			DeviceUUID:              "GPU-aaaa",
+			Node:                    "gpu-node-1",
+			VRAMUsedBytes:           ptr(int64(40 << 30)),
+		})
+	}
+	return out
+}
+
+// edit applies f to every sample at or after now-ago.
+func edit(samples []Sample, ago time.Duration, f func(*Sample)) []Sample {
+	cut := now.Add(-ago)
+	for i := range samples {
+		if !samples[i].Timestamp.Before(cut) {
+			f(&samples[i])
+		}
+	}
+	return samples
+}
+
+// editBefore applies f to every sample before now-ago.
+func editBefore(samples []Sample, ago time.Duration, f func(*Sample)) []Sample {
+	cut := now.Add(-ago)
+	for i := range samples {
+		if samples[i].Timestamp.Before(cut) {
+			f(&samples[i])
+		}
+	}
+	return samples
+}
+
+func drop(samples []Sample, keep func(Sample) bool) []Sample {
+	var out []Sample
+	for _, s := range samples {
+		if keep(s) {
+			out = append(out, s)
+		}
+	}
+	return out
+}
+
+func sharing(m accelerators.SharingMode) func(*Sample) {
+	return func(s *Sample) { s.SharingMode = m }
+}
+
+func TestEvaluate(t *testing.T) {
+	tests := []struct {
+		name      string
+		telemetry TelemetryStatus
+		serving   bool
+		samples   []Sample
+		want      Reason
+	}{
+		{name: "fresh measured 0% fires", samples: window(0)},
+		{name: "quiet below threshold fires", samples: window(ActivityThresholdPercent - 0.1)},
+		{name: "short bursts under 5% of samples still fire", samples: edit(window(0), time.Hour, func(s *Sample) { s.GraphicsActivityPercent = ptr(90.0) })},
+		{name: "older samples outside the window are ignored", samples: append(window(0), Sample{
+			Timestamp: now.Add(-Window - time.Hour), GraphicsActivityPercent: ptr(99.0), PodUID: "uid-old",
+			Provenance: ProvenanceUIDVerified, SharingMode: accelerators.SharingTimeSliced,
+		})},
+
+		{name: "prometheus unavailable", telemetry: TelemetryPrometheusUnavailable, samples: window(0), want: ReasonPrometheusUnavailable},
+		{name: "query failed", telemetry: TelemetryQueryFailed, samples: window(0), want: ReasonQueryFailed},
+		{name: "access denied", telemetry: TelemetryAccessDenied, samples: window(0), want: ReasonAccessDenied},
+		{name: "scope unprovable", telemetry: TelemetryScopeUnprovable, samples: window(0), want: ReasonScopeUnprovable},
+		{name: "exporter absent", telemetry: TelemetryExporterAbsent, samples: window(0), want: ReasonExporterAbsent},
+		{name: "no series for target", telemetry: TelemetryNoSeriesForTarget, samples: window(0), want: ReasonNoSeriesForTarget},
+		{name: "unrecognized telemetry state", telemetry: "something_new", samples: window(0), want: ReasonTelemetryUnknown},
+
+		{name: "serving workload", serving: true, samples: window(0), want: ReasonServing},
+
+		{name: "MIG mode", samples: edit(window(0), Window, sharing(accelerators.SharingMIG)), want: ReasonMIG},
+		{name: "MIG slice labels on an otherwise exclusive reading", samples: edit(window(0), Window, func(s *Sample) { s.MIG = true }), want: ReasonMIG},
+		{name: "time-sliced", samples: edit(window(0), Window, sharing(accelerators.SharingTimeSliced)), want: ReasonTimeSliced},
+		{name: "MPS", samples: edit(window(0), Window, sharing(accelerators.SharingMPS)), want: ReasonMPS},
+		{name: "HAMi", samples: edit(window(0), Window, sharing(accelerators.SharingHAMi)), want: ReasonHAMi},
+		{name: "DRA", samples: edit(window(0), Window, sharing(accelerators.SharingDRA)), want: ReasonDRA},
+		{name: "unknown sharing", samples: edit(window(0), Window, sharing(accelerators.SharingUnknown)), want: ReasonSharingUnknown},
+		{name: "missing sharing mode", samples: edit(window(0), Window, sharing("")), want: ReasonSharingUnknown},
+
+		{name: "no pod_uid on samples", samples: edit(window(0), Window, func(s *Sample) { s.PodUID = ""; s.Provenance = ProvenanceNameMatched }), want: ReasonNoPodUID},
+		{name: "name-matched attribution", samples: edit(window(0), Window, func(s *Sample) { s.Provenance = ProvenanceNameMatched }), want: ReasonNameMatched},
+		{name: "device-only attribution", samples: edit(window(0), Window, func(s *Sample) { s.Provenance = ProvenanceDeviceOnly }), want: ReasonDeviceOnly},
+		{name: "pod_uid missing earlier in the window", samples: editBefore(window(0), 
```

---

### Incident Patch 3: `d205d5c3` (2026-12-09)
**Commit Message**: Show GPU debug commands in the node debug terminal (#3143)

## What changed

The node debug terminal now shows a collapsed panel of copyable GPU
debug commands on NVIDIA GPU nodes. A node counts as one when it
advertises NVIDIA GPUs (whole, shared, MIG or vGPU), or when it carries
NVIDIA GPU labels: GPU present, a GPU product, a positive GPU count, or
a GKE accelerator naming an NVIDIA GPU. The labels matter because a node
whose driver or device plugin broke stops advertising GPUs, and nodes
using NVIDIA's DRA driver never advertise them, yet both are exactly
where these commands help.

The panel lists:

- `nvidia-smi` and `nvidia-smi pmon -c 5` (five samples, so it doesn't
stream until Ctrl-C) for each of three driver locations:
  - driver installed on the node (`chroot /host`)
  - NVIDIA GPU Operator driver root (`/run/nvidia/driver`)
  - GKE-installed driver (`/home/kubernetes/bin/nvidia/bin/nvidia-smi`)
- `dmesg | grep -i xid` for NVIDIA Xid errors

When exec is disabled, the panel says debug is unavailable instead. CPU
nodes and non-NVIDIA accelerators (AMD, Intel, TPU and others) get no
panel. The open list is capped at half the dock so the terminal stays
usable.

Driver path

**File**: `packages/k8s-ui/src/utils/extended-resources.ts` (modified, +14/-0)
```diff
@@ -256,3 +256,17 @@ export function getExtendedCapacityRows(capacity: any, allocatable: any): Extend
 export function hasAcceleratorCapacity(capacity: any, allocatable: any): boolean {
   return getExtendedCapacityRows(capacity, allocatable).some((row) => row.isAccelerator)
 }
+
+// NVIDIA node labels (GPU Feature Discovery / GPU Operator, GKE) that outlive
+// the advertised GPU count when the driver or device plugin breaks, and that
+// DRA-driver nodes carry without any extended resource. The product and count
+// labels are the ones pkg/accelerators/classify.go reads; keep them aligned.
+export function hasNvidiaGpuNodeLabels(labels: Record<string, string> | undefined): boolean {
+  if (!labels) return false
+  return (
+    labels['nvidia.com/gpu.present']?.toLowerCase() === 'true' ||
+    !!labels['nvidia.com/gpu.product']?.trim() ||
+    Number(labels['nvidia.com/gpu.count']?.trim().match(/^\+?\d+$/)?.[0]) > 0 ||
+    !!labels['cloud.google.com/gke-accelerator']?.toLowerCase().startsWith('nvidia-')
+  )
+}
```

**File**: `web/src/components/dock/NodeGpuDebugHints.test.tsx` (added, +62/-0)
```diff
@@ -0,0 +1,62 @@
+// @vitest-environment jsdom
+import { describe, expect, it } from 'vitest'
+import { renderToStaticMarkup } from 'react-dom/server'
+import { NodeGpuDebugHints, gpuDebugHintState } from './NodeGpuDebugHints'
+
+const node = (resources: Record<string, string>, labels?: Record<string, string>) => ({ metadata: { labels }, status: { capacity: { cpu: '8', memory: '32Gi', ...resources }, allocatable: { cpu: '8', ...resources } } })
+
+describe('gpuDebugHintState', () => {
+  it('shows commands on an NVIDIA GPU node', () => {
+    expect(gpuDebugHintState(node({ 'nvidia.com/gpu': '1' }), true)).toBe('commands')
+    expect(gpuDebugHintState(node({ 'nvidia.com/mig-1g.5gb': '7' }), true)).toBe('commands')
+    expect(gpuDebugHintState(node({ 'nvidia.com/gpu.shared': '4' }), true)).toBe('commands')
+    expect(gpuDebugHintState(node({ 'nvidia.com/gpumem': '81920' }), true)).toBe('commands')
+  })
+
+  it('shows commands on NVIDIA-labelled nodes that advertise no GPUs', () => {
+    expect(gpuDebugHintState(node({ 'nvidia.com/gpu': '0' }, { 'nvidia.com/gpu.product': 'NVIDIA-A100-SXM4-80GB' }), true)).toBe('commands')
+    expect(gpuDebugHintState(node({}, { 'nvidia.com/gpu.present': 'true' }), true)).toBe('commands')
+    expect(gpuDebugHintState(node({}, { 'cloud.google.com/gke-accelerator': 'nvidia-tesla-t4' }), true)).toBe('commands')
+    expect(gpuDebugHintState(node({}, { 'nvidia.com/gpu.count': '8' }), true)).toBe('commands')
+  })
+
+  it('ignores NVIDIA GPU count labels that are not positive integers', () => {
+    for (const count of ['0', '0.5', '500m', '1k', '-1', '']) {
+      expect(gpuDebugHintState(node({}, { 'nvidia.com/gpu.count': count }), true)).toBe('hidden')
+    }
+  })
+
+  it('says debug is unavailable on a GPU node when exec is disabled', () => {
+    expect(gpuDebugHintState(node({ 'nvidia.com/gpu': '1' }), false)).toBe('unavailable')
+  })
+
+  it('stays hidden on CPU, zero-GPU and non-NVIDIA nodes', () => {
+    expect(gpuDebugHintState(node({}), true)).toBe('hidden')
+    expect(gpuDebugHintState(node({ 'nvidia.com/gpu': '0' }), true)).toBe('hidden')
+    expect(gpuDebugHintState(node({ 'amd.com/gpu': '1' }), true)).toBe('hidden')
+    expect(gpuDebugHintState(undefined, false)).toBe('hidden')
+    expect(gpuDebugHintState(node({}, { 'amd.com/gpu.product-name': 'AMD_Instinct_MI300X' }), true)).toBe('hidden')
+    expect(gpuDebugHintState(node({}, { 'cloud.google.com/gke-tpu-accelerator': 'tpu-v5-lite-podslice' }), true)).toBe('hidden')
+    expect(gpuDebugHintState(node({}, { 'nvidia.com/gpu.present': 'false' }), true)).toBe('hidden')
+  })
+})
+
+describe('NodeGpuDebugHints', () => {
+  it('renders the copyable commands', () => {
+    const html = new DOMParser().parseFromString(renderToStaticMarkup(<NodeGpuDebugHints state="commands" defaultOpen />), 'text/html').body.textContent
+    expect(html).toContain('chroot /host nvidia-smi')
+    expect(html).toContain('chroot /host/run/nvidia/driver nvidia-smi pmon -c 5')
+    expect(html).toContain('chroot /host /home/kubernetes/bin/nvidia/bin/nvidia-smi')
+    expect(html).toContain('dmesg | grep -i xid')
+  })
+
+  it('renders no commands when exec is disabled', () => {
+    const html = renderToStaticMarkup(<NodeGpuDebugHints state="unavailable" />)
+    expect(html).toContain('unavailable')
+    expect(html).not.toContain('nvidia-smi')
+  })
+
+  it('renders nothing on CPU nodes', () => {
+    expect(renderToStaticMarkup(<NodeGpuDebugHints state="hidden" />)).toBe('')
+  })
+})
```

**File**: `web/src/components/dock/NodeGpuDebugHints.tsx` (added, +80/-0)
```diff
@@ -0,0 +1,80 @@
+import { useState } from 'react'
+import { Collapse, CollapseChevron, useDisclosure } from '@skyhook-io/k8s-ui/components/ui/Collapse'
+import { hasNvidiaGpuNodeLabels, isGpuResourceKey } from '@skyhook-io/k8s-ui/utils/extended-resources'
+import { parseQuantityToNumber } from '@skyhook-io/k8s-ui/utils/format'
+import { CopyableCommand } from '../ConnectionErrorView'
+
+// The debug Pod mounts the node's root at /host. Where nvidia-smi lives depends
+// on how the driver was installed, so each location gets its own commands.
+export const NVIDIA_DRIVER_LOCATIONS = [
+  { label: 'Driver installed on the node', prefix: 'chroot /host nvidia-smi' },
+  { label: 'NVIDIA GPU Operator driver', prefix: 'chroot /host/run/nvidia/driver nvidia-smi' },
+  { label: 'GKE-installed driver', prefix: 'chroot /host /home/kubernetes/bin/nvidia/bin/nvidia-smi' },
+]
+
+export const XID_COMMAND = 'dmesg | grep -i xid'
+
+export type GpuDebugHintState = 'hidden' | 'unavailable' | 'commands'
+
+// The commands are NVIDIA tools, so only NVIDIA GPU keys (whole, shared, MIG,
+// vGPU) or NVIDIA node labels qualify; AMD, Intel and non-GPU accelerators get
+// no hints.
+export function gpuDebugHintState(node: any, canExec: boolean): GpuDebugHintState {
+  const resources = [
+    ...Object.entries(node?.status?.capacity ?? {}),
+    ...Object.entries(node?.status?.allocatable ?? {}),
+  ]
+  const hasNvidiaGpu = resources.some(([key, value]) =>
+    key.startsWith('nvidia.com/') && isGpuResourceKey(key) && parseQuantityToNumber(String(value)) > 0) ||
+    hasNvidiaGpuNodeLabels(node?.metadata?.labels)
+  if (!hasNvidiaGpu) return 'hidden'
+  return canExec ? 'commands' : 'unavailable'
+}
+
+export function NodeGpuDebugHints({ state, defaultOpen = false }: { state: GpuDebugHintState; defaultOpen?: boolean }) {
+  const [open, setOpen] = useState(defaultOpen)
+  const disclosure = useDisclosure(open)
+  if (state === 'hidden') return null
+
+  if (state === 'unavailable') {
+    return (
+      <div className="shrink-0 px-3 py-1.5 border-b border-theme-border bg-theme-surface text-xs text-theme-text-secondary">
+        GPU debug commands are unavailable: the debug shell needs exec access, which is disabled here.
+      </div>
+    )
+  }
+
+  return (
+    <div className="shrink-0 max-h-[50%] overflow-y-auto border-b border-theme-border bg-theme-surface">
+      <button
+        type="button"
+        onClick={() => setOpen((value) => !value)}
+        {...disclosure.buttonProps}
+        className="w-full flex items-center gap-1.5 px-3 py-1.5 text-xs font-medium text-theme-text-secondary hover:text-theme-text-primary"
+      >
+        <CollapseChevron open={open} className="w-3.5 h-3.5" />
+        NVIDIA GPU debug commands
+      </button>
+      <Collapse open={open} id={disclosure.panelId}>
+        <div className="px-3 pb-2 text-xs text-theme-text-secondary">
+          <p className="text-theme-text-tertiary">
+            Use the location that matches how the driver was installed.
+          </p>
+          {NVIDIA_DRIVER_LOCATIONS.map(({ label, prefix }) => (
+            <div key={label} className="mt-2">
+              <div>{label}</div>
+              <div className="grid grid-cols-1 lg:grid-cols-2 gap-x-2">
+                <CopyableCommand command={prefix} />
+                <CopyableCommand command={`${prefix} pmon -c 5`} />
+              </div>
+            </div>
+          ))}
+          <div className="mt-2">
+            <div>GPU errors (Xid) in the kernel log</div>
+            <CopyableCommand command={XID_COMMAND} />
+          </div>
+        </div>
+      </Collapse>
+    </div>
+  )
+}
```

**File**: `web/src/components/dock/NodeTerminalTab.test.tsx` (modified, +69/-2)
```diff
@@ -1,6 +1,11 @@
+// @vitest-environment jsdom
+import { act } from 'react'
+import { createRoot } from 'react-dom/client'
 import { renderToString } from 'react-dom/server'
 import { afterEach, expect, it, vi } from 'vitest'
+import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
 import type { NodeTerminalTabProps } from '@skyhook-io/k8s-ui'
+import { observeConnectionStatus, resetConnectionBindingForTest } from '../../api/connectionBinding'
 import { NodeTerminalTab } from './NodeTerminalTab'
 
 const captured = vi.hoisted(() => ({ props: null as NodeTerminalTabProps | null }))
@@ -14,14 +19,76 @@ vi.mock('../../api/config', async (importOriginal) => ({
   getAuthHeaders: () => ({ Authorization: 'Bearer test' }),
   getCredentialsMode: () => 'include',
 }))
-afterEach(() => vi.unstubAllGlobals())
+afterEach(() => {
+  vi.unstubAllGlobals()
+  resetConnectionBindingForTest()
+  document.body.replaceChildren()
+})
+
+;(globalThis as { IS_REACT_ACT_ENVIRONMENT?: boolean }).IS_REACT_ACT_ENVIRONMENT = true
+const gpuNode = { resource: { metadata: { name: 'gpu-a' }, status: { capacity: { 'nvidia.com/gpu': '1' } } } }
+
+async function renderTab() {
+  const host = document.createElement('div')
+  document.body.append(host)
+  const root = createRoot(host)
+  await act(async () => root.render(<QueryClientProvider client={new QueryClient()}><NodeTerminalTab nodeName="gpu-a" /></QueryClientProvider>))
+  await act(() => new Promise(resolve => setTimeout(resolve, 10)))
+  return { host, unmount: () => act(() => root.unmount()) }
+}
+
+it('hides the GPU commands while the debug shell cannot be created, and shows them again after a successful retry', async () => {
+  const fetch = vi.fn(async (_url: string, init?: RequestInit) => {
+    if (init?.method === 'POST') return fetch.mock.calls.filter(([, i]) => i?.method === 'POST').length === 1
+      ? new Response(JSON.stringify({ error: 'forbidden' }), { status: 403 })
+      : new Response(JSON.stringify({ namespace: 'default', podName: 'debug', uid: 'u', containerName: 'debug' }))
+    return new Response(JSON.stringify(gpuNode))
+  })
+  vi.stubGlobal('fetch', fetch)
+  const { host, unmount } = await renderTab()
+  expect(host.textContent).toContain('NVIDIA GPU debug commands')
+  await act(async () => { await expect(captured.props!.createNodeDebugPod('gpu-a')).rejects.toThrow('forbidden') })
+  expect(host.textContent).not.toContain('NVIDIA GPU debug commands')
+  await act(async () => { await captured.props!.createNodeDebugPod('gpu-a') })
+  expect(host.textContent).toContain('NVIDIA GPU debug commands')
+  unmount()
+})
+
+it('ignores a debug pod creation that a newer attempt replaced', async () => {
+  let failFirst!: (r: Response) => void
+  const fetch = vi.fn(async (_url: string, init?: RequestInit) => {
+    if (init?.method !== 'POST') return new Response(JSON.stringify(gpuNode))
+    if (fetch.mock.calls.filter(([, i]) => i?.method === 'POST').length === 1) return new Promise<Response>(resolve => { failFirst = resolve })
+    return new Response(JSON.stringify({ namespace: 'default', podName: 'debug', uid: 'u', containerName: 'debug' }))
+  })
+  vi.stubGlobal('fetch', fetch)
+  const { host, unmount } = await renderTab()
+  const abandoned = captured.props!.createNodeDebugPod('gpu-a')
+  await act(async () => { await captured.props!.createNodeDebugPod('gpu-a') })
+  await act(async () => {
+    failFirst(new Response(JSON.stringify({ error: 'forbidden' }), { status: 403 }))
+    await expect(abandoned).rejects.toThrow('forbidden')
+  })
+  expect(host.textContent).toContain('NVIDIA GPU debug commands')
+  unmount()
+})
+
+it('hides the GPU commands once the cluster the tab opened on is no longer current', async () => {
+  vi.stubGlobal('fetch', vi.fn(async () => new Response(JSON.stringify(gpuNode))))
+  observeConnectionStatus({ connectionId: 'opened' })
+  const { host, unmount } = await renderTab()
+  expect(host.textContent).toContain('NVIDIA GPU debug commands')
+  await act(async () => observeConnectionStatus({ connectionId: 'switched' }))
+  expect(host.textContent).not.toContain('NVIDIA GPU debug commands')
+  unmount()
+})
 
 it('passes the created UID to exact-pod cleanup query parameters with keepalive', async () => {
   const pod = { namespace: 'default', podName: 'debug-a', uid: 'uid/a+b', containerName: 'debug' }
   const fetch = vi.fn().mockResolvedValueOnce(new Response(JSON.stringify(pod)))
     .mockResolvedValueOnce(new Response('{}'))
   vi.stubGlobal('fetch', fetch)
-  renderToString(<NodeTerminalTab nodeName="node/a" />)
+  renderToString(<QueryClientProvider client={new QueryClient()}><NodeTerminalTab nodeName="node/a" /></QueryClientProvider>)
   const props = captured.props!
   const result = await props.createNodeDebugPod('node/a')
   expect(result).toEqual(pod)
```

**File**: `web/src/components/dock/NodeTerminalTab.tsx` (modified, +43/-18)
```diff
@@ -1,8 +1,11 @@
+import { useRef, useState } from 'react'
 import { NodeTerminalTab as SharedNodeTerminalTab, type NodeTerminalTabProps as SharedNodeTerminalTabProps } from '@skyhook-io/k8s-ui'
 import { apiUrl, getWsUrl } from '../../api/config'
-import { apiFetch } from '../../api/client'
-import { connectionHeaders, useOpenedConnection, withConnectionParam } from '../../api/connectionBinding'
+import { apiFetch, useResource } from '../../api/client'
+import { connectionHeaders, useCurrentConnectionId, useOpenedConnection, withConnectionParam } from '../../api/connectionBinding'
 import { readErrorBody } from '../../api/httpErrors'
+import { useCanExec } from '../../contexts/CapabilitiesContext'
+import { NodeGpuDebugHints, gpuDebugHintState } from './NodeGpuDebugHints'
 
 interface NodeTerminalTabProps {
   nodeName: string
@@ -11,17 +14,34 @@ interface NodeTerminalTabProps {
 
 export function NodeTerminalTab({ nodeName, isActive }: NodeTerminalTabProps) {
   const connection = useOpenedConnection()
+  // After a cluster switch the tab still talks to the cluster it opened on, so
+  // the current cluster's node (possibly a same-named one) must not drive the hints.
+  const currentConnection = useCurrentConnectionId()
+  const retired = connection !== undefined && currentConnection !== connection
+  const canExec = useCanExec()
+  const [shellFailed, setShellFailed] = useState(false)
+  const createAttempt = useRef(0)
+  const { data: node } = useResource<any>('nodes', '', nodeName, undefined, { enabled: !retired })
   const createNodeDebugPod = async (name: string) => {
-    const response = await apiFetch(apiUrl(`/nodes/${encodeURIComponent(name)}/debug`), {
-      method: 'POST',
-      headers: { 'Content-Type': 'application/json', ...connectionHeaders(connection) },
-      body: JSON.stringify({}),
-    })
-    if (!response.ok) {
-      const err = await readErrorBody(response)
-      throw new Error(err.error || `HTTP ${response.status}`)
+    // Only the latest attempt speaks for the shell; an abandoned one can settle later.
+    const attempt = ++createAttempt.current
+    try {
+      const response = await apiFetch(apiUrl(`/nodes/${encodeURIComponent(name)}/debug`), {
+        method: 'POST',
+        headers: { 'Content-Type': 'application/json', ...connectionHeaders(connection) },
+        body: JSON.stringify({}),
+      })
+      if (!response.ok) {
+        const err = await readErrorBody(response)
+        throw new Error(err.error || `HTTP ${response.status}`)
+      }
+      const pod = await response.json()
+      if (attempt === createAttempt.current) setShellFailed(false)
+      return pod
+    } catch (err) {
+      if (attempt === createAttempt.current) setShellFailed(true)
+      throw err
     }
-    return response.json()
   }
 
   const cleanupNodeDebugPod: SharedNodeTerminalTabProps['cleanupNodeDebugPod'] = async (name, pod) => {
@@ -42,12 +62,17 @@ export function NodeTerminalTab({ nodeName, isActive }: NodeTerminalTabProps) {
   })
 
   return (
-    <SharedNodeTerminalTab
-      nodeName={nodeName}
-      isActive={isActive}
-      createNodeDebugPod={createNodeDebugPod}
-      cleanupNodeDebugPod={cleanupNodeDebugPod}
-      createSession={createSession}
-    />
+    <div className="h-full flex flex-col">
+      <NodeGpuDebugHints state={retired || shellFailed ? 'hidden' : gpuDebugHintState(node, canExec)} />
+      <div className="flex-1 min-h-0">
+        <SharedNodeTerminalTab
+          nodeName={nodeName}
+          isActive={isActive}
+          createNodeDebugPod={createNodeDebugPod}
+          cleanupNodeDebugPod={cleanupNodeDebugPod}
+          createSession={createSession}
+        />
+      </div>
+    </div>
   )
 }
```

#### Recent Merged Pull Requests:
- **PR #3173** (2026-12-09): Make full-screen resource views fit the available width (@nadaverell)
- **PR #3169** (2026-12-09): deps: batch weekly Dependabot updates (2026-12-09) (@nadaverell)
- **PR #3168** (2026-12-10): feat(gpus,kueue): AMD DRA & adminAccess parity, Kueue v0.21/TAS demand parity, and /gpus Overview upgrades (@nadaverell)
- **PR #3167** (2026-12-09): feat(node): polish capacity cards with request markers, cluster-wide pods, storage requests, and usage tooltip (@nadaverell)
- **PR #3166** (2026-12-09): Add remote cluster mode: run Radar in one cluster and read another (@hisco)
- **PR #3165** (2026-12-09): Add rbacOnly chart setting to install only Radar's RBAC in a cluster (@hisco)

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

## X. gpu): align GPU sharing, DCGM telemetry, Karpenter, Kueue, and extended-resource

**RULE**:
When implementing operations in `CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `15280ad3`: gpu): align GPU sharing, DCGM telemetry, Karpenter, Kueue, and extended-resource contracts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
| Working on **GPU telemetry** (`/api/prometheus/gpu/*`, dual-schema DCGM adapter, sharing honesty) | [docs/gpu-telemetry.md](docs/gpu-telemetry.md) — availability/scope states (`access_denied` vs `scope_unprovable`), dual-schema openmetrics/legacy preference, HTTP RBAC gates, sharing modes (`exclusive`/`mig`/`time_sliced`/`mps`/`hami`/`unknown`), and Phase-1 boundaries; shared classifier `pkg/accelerators/sharing.go`, engine `internal/prometheus/gpu.go`, handlers `internal/prometheus/gpu_handlers.go` |
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
| Working on **GPU telemetry** (`/api/prometheus/gpu/*`, dual-schema DCGM adapter, sharing honesty) | [docs/gpu-telemetry.md](docs/gpu-telemetry.md) — availability/scope states (`access_denied` vs `scope_unprovable`), dual-schema v4.10/legacy preference, HTTP RBAC gates, sharing modes (`exclusive`/`mig`/`time_sliced`/`mps`/`hami`/`unknown`), and Phase-1 boundaries; engine `internal/prometheus/gpu.go`, handlers `internal/prometheus/gpu_handlers.go` |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `15280ad3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
