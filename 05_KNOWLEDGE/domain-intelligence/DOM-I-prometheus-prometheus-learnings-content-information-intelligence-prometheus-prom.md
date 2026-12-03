# Domain I — Content & Information Intelligence: Content & Information Intelligence: prometheus-prometheus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "prometheus-prometheus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T19:07:57.956Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-prometheus-prometheus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [prometheus-prometheus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T19:07:57.956Z`  
> **Learning ID**: `LEARN-EVO-prometheus-prometheus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from prometheus-prometheus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/prometheus-prometheus-learnings.md`  
> **Source**: github ([https://github.com/prometheus/prometheus](https://github.com/prometheus/prometheus))  
> **Source Version**: `c003f226`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T19:07:43.102Z  
> **Learning ID**: `learn-github-prometheus-prometheus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): prometheus/prometheus

> **Canonical Artifact**: `07_PROJECT_LEARNING/prometheus-prometheus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/prometheus/prometheus](https://github.com/prometheus/prometheus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T19:07:43.097Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `prometheus/prometheus`
- **Description**: The Prometheus monitoring system and time series database.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 68146 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.agents/skills/contributor-trust/scripts/score_contributors.py`
```
#!/usr/bin/env python3
# Copyright The Prometheus Authors
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
"""
Computes contributor trust scores for any GitHub repository using repository
governance roles (Maintainer, Member, Contributor, New Contributor) and a
rolling monthly contribution average (1.0x merged PRs + 1.5x reviewed PRs).
"""
import argparse
import base64
from concurrent.futures import ThreadPoolExecutor
import datetime
import json
import math
import os
import re
import subprocess
import sys
import time


ROLE_MAINTAINER = "Maintainer"
ROLE_MEMBER = "Member"
ROLE_CONTRIBUTOR = "Contributor"
ROLE_NEW_CONTRIBUTOR = "New Contributor"

ROLE_BASE_SCORES = {
    ROLE_MAINTAINER: 50.0,
    ROLE_MEMBER: 35.0,
    ROLE_CONTRIBUTOR: 15.0,
    ROLE_NEW_CONTRIBUTOR: 0.0,
}

ROLE_RANK = {
    ROLE_NEW_CONTRIBUTOR: 0,
    ROLE_CONTRIBUTOR: 1,
    ROLE_MEMBER: 2,
    ROLE_MAINTAINER: 3,
}

ASSOC_RANK = {
    "NONE": 0,
    "FIRST_TIMER": 1,
    "FIRST_TIME_CONTRIBUTOR": 1,
    "CONTRIBUTOR": 2,
    "COLLABORATOR": 3,
    "MEMBER": 4,
    "OWNER": 5,
}

PROMETHEUS_ORGS = {"prometheus", "prometheus-community", "promcon"}
RESERVED_GH_PATHS = {
    "orgs",
    "organizations",
    "teams",
    "issues",
    "pulls",
    "pull",
    "discussions",
    "actions",
    "settings",
    "security",
    "sponsors",
    "about",
    "pricing",
    "features",
}

MERGED_PR_WEIGHT = 1.0
REVIEWED_PR_WEIGHT = 1.5
CONTRIB_LOG_SCALE = 12.0
MAX_CONTRIB_BONUS = 40.0
DEFAULT_WINDOW_DAYS = 90
DEFAULT_AGING_PER_DAY = 1.5
NEW_CONTRIBUTOR_WELCOME_SCORE = 30.0


# NOTE(bwplotka): We query repository.pullRequests ordered by UPDATED_AT DESC
# instead of the GraphQL search connection. GitHub search caps results at 1,000
# items and enforces strict secondary rate limits, whereas repository.pullRequests
# streams cleanly and can stop as soon as updatedAt falls behind the window cutoff.
ACTIVITY_GRAPHQL_QUERY = """
query($owner: String!, $name: String!, $states: [PullRequestState!]!, $after: String) {
  repository(owner: $owner, name: $name) {
    pullRequests(states: $states, first: 100, after: $after, orderBy: {field: UPDATED_AT, direction: DESC}) {
      pageInfo {
        hasNextPage
        endCursor
      }
      nodes {
        number
        state
        updatedAt
        mergedAt
        mergedBy { __typename login }
        author { __typename login }
        authorAssociation
        reviews(last: 30, states: [APPROVED, CHANGES_REQUESTED, COMMENTED]) {
          nodes {
            submittedAt
            authorAssociation
            author { __typename login }
          }
        }
      }
    }
  }
}
"""


def run_cmd(cmd):
    res = subprocess.run(cmd, capture_output=True, text=True)
    if res.returncode != 0:
        return None
    return res.stdout


def fetch_file_from_repo(owner, repo, path):
    out = run_cmd(["gh", "api", f"repos/{owner}/{repo}/contents/{path}"])
    if not out:
        return None
    try:
        data = json.loads(out)
        if "content" in data:
            return base64.b64decode(data["content"]).decode("utf-8", errors="replace")
    except Exception:
        pass
    return None


def is_bot(actor):
    if not actor:
        return True
    if isinstance(actor, dict):
        if actor.get("__typename") == "Bot":
            return True
        login = actor.get("login")
    else:
        login = str(actor)
    if not login:
        return True
    low = login.lower()
    return (
        "[bot]" in low
        or "dependabot" in low
        or "renovate" in low
        or "copilot" in low
        or low in ("prombot", "cla-bot", "netlify", "codecov")
    )


def _extract_handles_from_line(line):
    """Extracts GitHub handles from a line, preferring github.com/<handle> links over @tokens."""
    gh_links = [
        h
        for h in re.findall(r"github\.com/([a-zA-Z0-9-]+)(?:[/?#)\]\s]|$)", line)
        if h.lower() not in RESERVED_GH_PATHS
    ]
    if gh_links:
        seen = []
        for h in gh_links:
            if h not in seen:
                seen.append(h)
        return seen

    # Strip inline code spans containing whitespace (such as CNCF Slack `@Full Name`)
    # before matching @handles so display names are not mistaken for GitHub logins.
    cleaned = re.sub(r"`[^`]*\s[^`]*`", " ", line)
    handles = re.findall(r"(?:^|[\s/(\[|`])@([a-zA-Z0-9-]+)", cleaned)
    seen = []
    for h in handles:
        if h not in seen:
            seen.append(h)
    return seen


def parse_maintainers_md(content):
    """Extracts general maintainers, path-specific rules, and all active maintainer handles."""
    general = []
    specific = []
    all_maintainers = []
    if not content:
        return general, specific, all_maintainers

    # Default to "general" so simple bullet or Markdown-table MAINTAINERS.md files
    # (such as client_golang, common, and thanos-io/thanos) work without specific headers.
    mode = "general"
    prefix_stack = []

    for line in content.splitlines():
        stripped = line.strip()
        low = stripped.lower()
        if not stripped:
            continue
        if low.startswith("general maintainers") or "core maintainers" in low:
            mode = "general"
            prefix_stack = []
            continue
        if low.startswith("maintainers for specific") or "named maintainers" in low:
            mode = "specific"
            prefix_stack = []
            continue
        if (
            low.startswith("v3 release")
            or low.startswith("release coordinators")
            or low.startswith("for the sake of")
            or (
                low.startswith("#")
                and any(
                    stop in low
                    for stop in ("triage", "alumni", "emeritus", "retired", "former")
                )
            )
            or low.startswith("emeritus")
        ):
            mode = None
            prefix_stack = []
            continue
        if mode is None:
            continue

        # Skip Markdown table separator rows (e.g. |---|---|).
        if stripped.startswith("|") and re.match(r"^\|[\s:|-]+\|?$", stripped):
            continue

        handles = _extract_handles_from_line(line)
        indent = len(line) - len(line.lstrip(" "))
        m_code = re.match(r"^\s*[-*]\s*`([^`]+)`", line)

        if m_code:
            token = m_code.group(1).strip("/")
            while prefix_stack and prefix_stack[-1][0] >= indent:
                prefix_stack.pop()
            prefix_stack.append((indent, token))
            full_path = "/".join(t for _, t in prefix_stack)
            if handles:
                specific.append((full_path, handles))
                for h in handles:
                    if h not in all_maintainers:
                        all_maintainers.append(h)
        elif handles and stripped.startswith(("*", "-", "|")):
            for h in handles:
                if mode == "general" and h not in general:
                    general.append(h)
                if h not in all_maintainers:
                    all_maintainers.append(h)

    return general, specific, all_maintainers


def parse_codeowners(content):
    """Parses CODEOWNERS into default owners, path rules, and all individual handles."""
    rules = []
    default_individuals = []
    all_individuals = []
    if not content:
        return default_individuals, rules, all_individuals

    for line in content.splitlines():
        line = line.strip()
        if not line or line.startswith("#"):
            continue
        parts = line.split()
        if len(parts) < 2:
            continue
        pattern = parts[0]
        raw_owners = [o.lstrip("@") for o in parts[1:] if o.startswith("@")]
        indiv = [o for o in raw_owners if "/" not in o]
        teams = [o for o in raw_owners if "/" in o]
        for i in indiv:
            if i not in all_individuals:
                all_individuals.append(i)
        if pattern == "*":
            for i in indiv:
                if i not in default_individuals:
                    default_individuals.append(i)
        else:
            rules.append((pattern.lstrip("/"), indiv, teams))
    return default_individuals, rules, all_individuals


def parse_owners_yaml(owners_content, aliases_content=""):
    """Parses Kubernetes/Prow-style OWNERS and OWNERS_ALIASES files for approvers."""
    if not owners_content:
        return []

    aliases = {}
    if aliases_content:
        current_alias = None
        in_aliases = False
        for raw in aliases_content.splitlines():
            line = raw.split("#", 1)[0].rstrip()
            stripped = line.strip()
            if not stripped:
                continue
            indent = len(line) - len(line.lstrip(" "))
            if indent == 0:
                in_aliases = stripped.startswith("aliases:")
                current_alias = None
                continue
            if not in_aliases:
                continue
            if stripped.endswith(":") and not stripped.startswith("-"):
                current_alias = stripped[:-1].strip()
                aliases.setdefault(current_alias, [])
            elif stripped.startswith("-") and current_alias:
                val = stripped[1:].strip().lstrip("@")
                if val:
                    aliases[current_alias].append(val)

    approvers = []
    in_approvers = False
    for raw in owners_content.splitlines():
        line = raw.split("#", 1)[0].rstrip()
        stripped = line.strip()
        if 
```

### Core Architecture Module: `discovery/util.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package discovery

import (
	"fmt"

	"github.com/prometheus/client_golang/prometheus"
)

// MetricRegisterer is used by implementations of discovery.Discoverer that need
// to manage the lifetime of their metrics.
type MetricRegisterer interface {
	RegisterMetrics() error
	UnregisterMetrics()
}

// metricRegistererImpl is an implementation of MetricRegisterer.
type metricRegistererImpl struct {
	reg     prometheus.Registerer
	metrics []prometheus.Collector
}

var _ MetricRegisterer = &metricRegistererImpl{}

// NewMetricRegisterer creates an instance of a MetricRegisterer.
// Typically called inside the implementation of the NewDiscoverer() method.
func NewMetricRegisterer(reg prometheus.Registerer, metrics []prometheus.Collector) MetricRegisterer {
	return &metricRegistererImpl{
		reg:     reg,
		metrics: metrics,
	}
}

// RegisterMetrics registers the metrics with a Prometheus registerer.
// If any metric fails to register, it will unregister all metrics that
// were registered so far, and return an error.
// Typically called at the start of the SD's Run() method.
func (rh *metricRegistererImpl) RegisterMetrics() error {
	for _, collector := range rh.metrics {
		err := rh.reg.Register(collector)
		if err != nil {
			// Unregister all metrics that were registered so far.
			// This is so that if RegisterMetrics() gets called again,
			// there will not be an error due to a duplicate registration.
			rh.UnregisterMetrics()

			return fmt.Errorf("failed to register metric: %w", err)
		}
	}
	return nil
}

// UnregisterMetrics unregisters the metrics from the same Prometheus
// registerer which was used to register them.
// Typically called at the end of the SD's Run() method by a defer statement.
func (rh *metricRegistererImpl) UnregisterMetrics() {
	for _, collector := range rh.metrics {
		rh.reg.Unregister(collector)
	}
}

```

### Core Architecture Module: `notifier/sendloop.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package notifier

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log/slog"
	"net/http"
	"sync"
	"time"

	"github.com/prometheus/prometheus/config"
)

type sendLoop struct {
	alertmanagerURL string

	cfg    *config.AlertmanagerConfig
	client *http.Client
	opts   *Options

	metrics *alertMetrics

	mtx      sync.RWMutex
	queue    []*Alert
	hasWork  chan struct{}
	stopped  chan struct{}
	stopOnce sync.Once

	logger *slog.Logger
}

func newSendLoop(
	alertmanagerURL string,
	client *http.Client,
	cfg *config.AlertmanagerConfig,
	opts *Options,
	logger *slog.Logger,
	metrics *alertMetrics,
) *sendLoop {
	// This will initialize the Counters for the AM to 0 and set the static queue capacity gauge.
	metrics.dropped.WithLabelValues(alertmanagerURL)
	metrics.errors.WithLabelValues(alertmanagerURL)
	metrics.sent.WithLabelValues(alertmanagerURL)
	metrics.queueLength.WithLabelValues(alertmanagerURL)

	return &sendLoop{
		alertmanagerURL: alertmanagerURL,
		client:          client,
		cfg:             cfg,
		opts:            opts,
		logger:          logger,
		metrics:         metrics,
		queue:           make([]*Alert, 0, opts.QueueCapacity),
		hasWork:         make(chan struct{}, 1),
		stopped:         make(chan struct{}),
	}
}

func (s *sendLoop) add(alerts ...*Alert) {
	select {
	case <-s.stopped:
		return
	default:
	}

	s.mtx.Lock()
	defer s.mtx.Unlock()

	var dropped int
	// Queue capacity should be significantly larger than a single alert
	// batch could be.
	if d := len(alerts) - s.opts.QueueCapacity; d > 0 {
		s.logger.Warn("Alert batch larger than queue capacity, dropping alerts", "count", d)
		dropped += d
		alerts = alerts[d:]
	}

	// If the queue is full, remove the oldest alerts in favor
	// of newer ones.
	if d := (len(s.queue) + len(alerts)) - s.opts.QueueCapacity; d > 0 {
		s.logger.Warn("Alert notification queue full, dropping alerts", "count", d)
		dropped += d
		s.queue = s.queue[d:]
	}

	s.queue = append(s.queue, alerts...)

	// Notify sending goroutine that there are alerts to be processed.
	// If we cannot send on the channel, it means the signal already exists
	// and has not been consumed yet.
	s.notifyWork()

	s.metrics.queueLength.WithLabelValues(s.alertmanagerURL).Set(float64(len(s.queue)))
	if dropped > 0 {
		s.metrics.dropped.WithLabelValues(s.alertmanagerURL).Add(float64(dropped))
	}
}

func (s *sendLoop) notifyWork() {
	select {
	case <-s.stopped:
		return
	case s.hasWork <- struct{}{}:
	default:
	}
}

func (s *sendLoop) stop() {
	s.stopOnce.Do(func() {
		s.logger.Debug("Stopping send loop")
		close(s.stopped)

		if s.opts.DrainOnShutdown {
			s.drainQueue()
		} else {
			ql := s.queueLen()
			s.logger.Warn("Alert notification queue not drained on shutdown, dropping alerts", "count", ql)
			s.metrics.dropped.WithLabelValues(s.alertmanagerURL).Add(float64(ql))
		}

		s.metrics.latencySummary.DeleteLabelValues(s.alertmanagerURL)
		s.metrics.latencyHistogram.DeleteLabelValues(s.alertmanagerURL)
		s.metrics.sent.DeleteLabelValues(s.alertmanagerURL)
		s.metrics.dropped.DeleteLabelValues(s.alertmanagerURL)
		s.metrics.errors.DeleteLabelValues(s.alertmanagerURL)
		s.metrics.queueLength.DeleteLabelValues(s.alertmanagerURL)
	})
}

func (s *sendLoop) drainQueue() {
	for s.queueLen() > 0 {
		s.sendOneBatch()
	}
}

func (s *sendLoop) queueLen() int {
	s.mtx.RLock()
	defer s.mtx.RUnlock()

	return len(s.queue)
}

func (s *sendLoop) nextBatch() []*Alert {
	s.mtx.Lock()
	defer s.mtx.Unlock()

	var alerts []*Alert
	if maxBatchSize := s.opts.MaxBatchSize; len(s.queue) > maxBatchSize {
		alerts = append(make([]*Alert, 0, maxBatchSize), s.queue[:maxBatchSize]...)
		s.queue = s.queue[maxBatchSize:]
	} else {
		alerts = append(make([]*Alert, 0, len(s.queue)), s.queue...)
		s.queue = s.queue[:0]
	}
	s.metrics.queueLength.WithLabelValues(s.alertmanagerURL).Set(float64(len(s.queue)))

	return alerts
}

func (s *sendLoop) sendOneBatch() {
	alerts := s.nextBatch()

	if !s.sendAll(alerts) {
		s.metrics.dropped.WithLabelValues(s.alertmanagerURL).Add(float64(len(alerts)))
	}
}

// loop continuously consumes the notifications queue and sends alerts to
// the Alertmanager.
func (s *sendLoop) loop() {
	s.logger.Debug("Starting send loop")
	for {
		// If we've been asked to stop, that takes priority over sending any further notifications.
		select {
		case <-s.stopped:
			return
		default:
			select {
			case <-s.stopped:
				return
			case <-s.hasWork:
				s.sendOneBatch()

				// If the queue still has items left, kick off the next iteration.
				if s.queueLen() > 0 {
					s.notifyWork()
				}
			}
		}
	}
}

func (s *sendLoop) sendAll(alerts []*Alert) bool {
	if len(alerts) == 0 {
		return true
	}

	begin := time.Now()

	var payload []byte
	var err error
	switch s.cfg.APIVersion {
	case config.AlertmanagerAPIVersionV2:
		openAPIAlerts := alertsToOpenAPIAlerts(alerts)
		payload, err = json.Marshal(openAPIAlerts)
		if err != nil {
			s.logger.Error("Encoding alerts for Alertmanager API v2 failed", "err", err)
			return false
		}

	default:
		s.logger.Error(
			fmt.Sprintf("Invalid Alertmanager API version '%v', expected one of '%v'", s.cfg.APIVersion, config.SupportedAlertmanagerAPIVersions),
			"err", err,
		)
		return false
	}

	ctx, cancel := context.WithTimeout(context.Background(), time.Duration(s.cfg.Timeout))
	defer cancel()

	if err := s.sendOne(ctx, s.client, s.alertmanagerURL, payload); err != nil {
		s.logger.Error("Error sending alerts", "count", len(alerts), "err", err)
		s.metrics.errors.WithLabelValues(s.alertmanagerURL).Add(float64(len(alerts)))
		return false
	}
	durationSeconds := time.Since(begin).Seconds()
	s.metrics.latencySummary.WithLabelValues(s.alertmanagerURL).Observe(durationSeconds)
	s.metrics.latencyHistogram.WithLabelValues(s.alertmanagerURL).Observe(durationSeconds)
	s.metrics.sent.WithLabelValues(s.alertmanagerURL).Add(float64(len(alerts)))

	return true
}

func (s *sendLoop) sendOne(ctx context.Context, c *http.Client, url string, b []byte) error {
	req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(b))
	if err != nil {
		return err
	}
	req.Header.Set("User-Agent", userAgent)
	req.Header.Set("Content-Type", contentTypeJSON)
	resp, err := s.opts.Do(ctx, c, req)
	if err != nil {
		return err
	}
	defer func() {
		io.Copy(io.Discard, resp.Body)
		resp.Body.Close()
	}()

	// Any HTTP status 2xx is OK.
	if resp.StatusCode/100 != 2 {
		return fmt.Errorf("bad response status %s", resp.Status)
	}

	return nil
}

```

### Core Architecture Module: `notifier/util.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package notifier

import (
	"github.com/go-openapi/strfmt"
	"github.com/prometheus/alertmanager/api/v2/models"

	"github.com/prometheus/prometheus/model/labels"
)

func alertsToOpenAPIAlerts(alerts []*Alert) models.PostableAlerts {
	openAPIAlerts := models.PostableAlerts{}
	for _, a := range alerts {
		start := strfmt.DateTime(a.StartsAt)
		end := strfmt.DateTime(a.EndsAt)
		openAPIAlerts = append(openAPIAlerts, &models.PostableAlert{
			Annotations: labelsToOpenAPILabelSet(a.Annotations),
			EndsAt:      end,
			StartsAt:    start,
			Alert: models.Alert{
				GeneratorURL: strfmt.URI(a.GeneratorURL),
				Labels:       labelsToOpenAPILabelSet(a.Labels),
			},
		})
	}

	return openAPIAlerts
}

func labelsToOpenAPILabelSet(modelLabelSet labels.Labels) models.LabelSet {
	apiLabelSet := models.LabelSet{}
	modelLabelSet.Range(func(label labels.Label) {
		apiLabelSet[label.Name] = label.Value
	})

	return apiLabelSet
}

```

### Core Architecture Module: `promql/engine.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package promql

import (
	"bytes"
	"container/heap"
	"context"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"maps"
	"math"
	"reflect"
	"runtime"
	"slices"
	"sort"
	"strconv"
	"strings"
	"sync"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/common/model"
	"github.com/prometheus/common/promslog"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/trace"

	"github.com/prometheus/prometheus/model/histogram"
	"github.com/prometheus/prometheus/model/labels"
	"github.com/prometheus/prometheus/model/timestamp"
	"github.com/prometheus/prometheus/model/value"
	"github.com/prometheus/prometheus/promql/parser"
	"github.com/prometheus/prometheus/promql/parser/posrange"
	"github.com/prometheus/prometheus/schema"
	"github.com/prometheus/prometheus/storage"
	"github.com/prometheus/prometheus/tsdb/chunkenc"
	"github.com/prometheus/prometheus/util/annotations"
	"github.com/prometheus/prometheus/util/features"
	"github.com/prometheus/prometheus/util/kahansum"
	"github.com/prometheus/prometheus/util/logging"
	"github.com/prometheus/prometheus/util/stats"
	"github.com/prometheus/prometheus/util/zeropool"
)

const (
	namespace            = "prometheus"
	subsystem            = "engine"
	queryTag             = "query"
	env                  = "query execution"
	defaultLookbackDelta = 5 * time.Minute

	// The largest SampleValue that can be converted to an int64 without overflow.
	maxInt64 = 9223372036854774784
	// The smallest SampleValue that can be converted to an int64 without underflow.
	minInt64 = -9223372036854775808

	// Max initial size for the pooled points slices.
	// The getHPointSlice and getFPointSlice functions are called with an estimated size which often can be
	// over-estimated.
	maxPointsSliceSize = 5000

	// The default buffer size for points used by the matrix selector.
	matrixSelectorSliceSize = 16
)

type engineMetrics struct {
	currentQueries            prometheus.Gauge
	maxConcurrentQueries      prometheus.Gauge
	queryLogEnabled           prometheus.Gauge
	queryLogFailures          prometheus.Counter
	queryQueueTime            prometheus.Observer
	queryQueueTimeHistogram   prometheus.Observer
	queryPrepareTime          prometheus.Observer
	queryPrepareTimeHistogram prometheus.Observer
	queryInnerEval            prometheus.Observer
	queryInnerEvalHistogram   prometheus.Observer
	queryResultSort           prometheus.Observer
	queryResultSortHistogram  prometheus.Observer
	querySamples              prometheus.Counter
	querySamplesRead          prometheus.Counter
	queryRejectedTotal        *prometheus.CounterVec
	querySeriesTouched        prometheus.Histogram
	querySamplesReadHistogram prometheus.Histogram
}

type (
	// ErrQueryTimeout is returned if a query timed out during processing.
	ErrQueryTimeout string
	// ErrQueryCanceled is returned if a query was canceled during processing.
	ErrQueryCanceled string
	// ErrTooManySamples is returned if a query would load more than the maximum allowed samples into memory.
	ErrTooManySamples string
	// ErrTooManySeries is returned if a query would load more than the maximum allowed series into memory.
	ErrTooManySeries string
	// ErrTooManySamplesRead is returned if a query would read more than the maximum allowed samples.
	ErrTooManySamplesRead string
	// ErrStorage is returned if an error was encountered in the storage layer
	// during query handling.
	ErrStorage struct{ Err error }
)

func (e ErrQueryTimeout) Error() string {
	return fmt.Sprintf("query timed out in %s", string(e))
}

func (e ErrQueryCanceled) Error() string {
	return fmt.Sprintf("query was canceled in %s", string(e))
}

func (e ErrTooManySamples) Error() string {
	return fmt.Sprintf("query processing would load too many samples into memory in %s", string(e))
}

// Error implements the error interface.
func (e ErrTooManySeries) Error() string {
	return fmt.Sprintf("query would load too many series into memory in %s", string(e))
}

// Error implements the error interface.
func (e ErrTooManySamplesRead) Error() string {
	return fmt.Sprintf("query would read too many samples in %s", string(e))
}

func (e ErrStorage) Error() string {
	return e.Err.Error()
}

// ErrLimitAboveCeiling is returned when a per-query limit override asks for a
// value above the operator-set ceiling for that limit. A per-query override may
// only tighten a ceiling, so such a request is rejected rather than silently
// clamped down, making it clear to the caller that the limit it asked for was
// not applied. Callers exposing the engine over an API should map it to a
// client error, e.g. HTTP 400.
type ErrLimitAboveCeiling struct {
	// Limit is the name of the limit as the client spells it, e.g. "max_series".
	Limit string
	// Requested is the value the client asked for, already formatted for display.
	Requested string
	// Ceiling is the operator-set ceiling that the request exceeded, already
	// formatted for display.
	Ceiling string
}

// Error implements the error interface.
func (e ErrLimitAboveCeiling) Error() string {
	return fmt.Sprintf("requested %s of %s exceeds the server limit of %s", e.Limit, e.Requested, e.Ceiling)
}

// QueryEngine defines the interface for the *promql.Engine, so it can be replaced, wrapped or mocked.
type QueryEngine interface {
	NewInstantQuery(ctx context.Context, q storage.Queryable, opts QueryOpts, qs string, ts time.Time) (Query, error)
	NewRangeQuery(ctx context.Context, q storage.Queryable, opts QueryOpts, qs string, start, end time.Time, interval time.Duration) (Query, error)
}

var _ QueryLogger = (*logging.JSONFileLogger)(nil)

// QueryLogger is an interface that can be used to log all the queries logged
// by the engine.
// logging.JSONFileLogger implements this interface, downstream users may use
// different implementations.
type QueryLogger interface {
	slog.Handler
	io.Closer
}

// A Query is derived from a raw query string and can be run against an engine
// it is associated with.
type Query interface {
	// Exec processes the query. Can only be called once.
	Exec(ctx context.Context) *Result
	// Close recovers memory used by the query result.
	Close()
	// Statement returns the parsed statement of the query.
	Statement() parser.Statement
	// Stats returns statistics about the lifetime of the query.
	Stats() *stats.Statistics
	// Cancel signals that a running query execution should be aborted.
	Cancel()
	// String returns the original query string.
	String() string
}

type PrometheusQueryOpts struct {
	// Enables recording per-step statistics if the engine has it enabled as well. Disabled by default.
	enablePerStepStats bool
	// Lookback delta duration for this query.
	lookbackDelta time.Duration
	// Enables start timestamp usage in functions such as rate().
	useStartTimestamps *bool
	// Per-query override for the maximum number of series the query may touch.
	// Zero means no per-query override. It can only lower the operator-set
	// ceiling, never raise it. It is only honored when the query-cost feature
	// is enabled.
	maxSeries uint64
	// Per-query override for the maximum number of samples the query may read.
	// Zero means no per-query override. It can only lower the operator-set
	// ceiling, never raise it. It is only honored when the query-cost feature
	// is enabled.
	maxSamplesRead uint64
	// Per-query override for the maximum wall-clock duration of the query.
	// Zero means no per-query override. It can only lower the operator-set
	// ceiling, never raise it. It is only honored when the query-cost feature
	// is enabled.
	maxQueryDuration time.Duration
}

var _ QueryOpts = &PrometheusQueryOpts{}

func NewPrometheusQueryOpts(enablePerStepStats bool, lookbackDelta time.Duration, useStartTimestamps *bool) QueryOpts {
	var useStartTimestampsCopy *bool
	if useStartTimestamps != nil {
		val := *useStartTimestamps
		useStartTimestampsCopy = &val
	}
	return &PrometheusQueryOpts{
		enablePerStepStats: enablePerStepStats,
		lookbackDelta:      lookbackDelta,
		useStartTimestamps: useStartTimestampsCopy,
	}
}

// NewPrometheusQueryOptsWithLimits returns a QueryOpts that also carries
// per-query cost-limit overrides. The limit overrides may only lower the
// operator-set ceiling and are only honored when the query-cost feature is
// enabled.
func NewPrometheusQueryOptsWithLimits(enablePerStepStats bool, lookbackDelta time.Duration, maxSeries, maxSamplesRead uint64, maxQueryDuration time.Duration, useStartTimestamps *bool) QueryOpts {
	opts := NewPrometheusQueryOpts(enablePerStepStats, lookbackDelta, useStartTimestamps).(*PrometheusQueryOpts)
	opts.maxSeries = maxSeries
	opts.maxSamplesRead = maxSamplesRead
	opts.maxQueryDuration = maxQueryDuration
	return opts
}

func (p *PrometheusQueryOpts) EnablePerStepStats() bool {
	return p.enablePerStepStats
}

func (p *PrometheusQueryOpts) LookbackDelta() time.Duration {
	return p.lookbackDelta
}

func (p *PrometheusQueryOpts) UseStartTimestamps() *bool {
	return p.useStartTimestamps
}

// PrometheusQueryOpts carries the per-query cost overrides, so it satisfies
// QueryCostOpts as well as QueryOpts.
var _ QueryCostOpts = &PrometheusQueryOpts{}

// MaxSeries returns the per-query series limit override.
func (p *PrometheusQueryOpts) MaxSeries() uint64 {
	return p.maxSeries
}

// MaxSamplesRead returns the per-query sample read limit override.
func (p *PrometheusQueryOp
```

### Core Architecture Module: `storage/remote/queue_manager.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package remote

import (
	"context"
	"encoding/binary"
	"errors"
	"fmt"
	"log/slog"
	"math"
	"slices"
	"strconv"
	"strings"
	"sync"
	"time"
	"unique"

	"github.com/gogo/protobuf/proto"
	remoteapi "github.com/prometheus/client_golang/exp/api/remote"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/common/model"
	"github.com/prometheus/common/promslog"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
	"go.opentelemetry.io/otel/trace"
	"go.uber.org/atomic"

	"github.com/prometheus/prometheus/config"
	"github.com/prometheus/prometheus/model/histogram"
	"github.com/prometheus/prometheus/model/labels"
	"github.com/prometheus/prometheus/model/metadata"
	"github.com/prometheus/prometheus/model/relabel"
	"github.com/prometheus/prometheus/model/timestamp"
	"github.com/prometheus/prometheus/model/value"
	"github.com/prometheus/prometheus/prompb"
	writev2 "github.com/prometheus/prometheus/prompb/io/prometheus/write/v2"
	"github.com/prometheus/prometheus/schema"
	"github.com/prometheus/prometheus/scrape"
	"github.com/prometheus/prometheus/tsdb/chunks"
	"github.com/prometheus/prometheus/tsdb/record"
	"github.com/prometheus/prometheus/tsdb/wlog"
	"github.com/prometheus/prometheus/util/compression"
)

const (
	// We track samples in/out and how long pushes take using an Exponentially
	// Weighted Moving Average.
	ewmaWeight          = 0.2
	shardUpdateDuration = 10 * time.Second

	// Allow 30% too many shards before scaling down.
	shardToleranceFraction = 0.3

	reasonTooOld                     = "too_old"
	reasonDroppedSeries              = "dropped_series"
	reasonUnintentionalDroppedSeries = "unintentionally_dropped_series"
	reasonNHCBNotSupported           = "nhcb_in_rw1_not_supported"
	reasonNHCBConversionError        = "nhcb_to_classic_conversion_error"
	reasonClassicHistogramNotAllowed = "classic_histogram_not_allowed"
	reasonDetachedExemplarNotAllowed = "detached_exemplar_not_allowed"
	reasonMissingMetadataType        = "missing_metadata_type"
	reasonMissingStartTimestamp      = "missing_start_timestamp"
)

type queueManagerMetrics struct {
	reg prometheus.Registerer

	samplesTotal           prometheus.Counter
	exemplarsTotal         prometheus.Counter
	histogramsTotal        prometheus.Counter
	metadataTotal          prometheus.Counter
	failedSamplesTotal     prometheus.Counter
	failedExemplarsTotal   prometheus.Counter
	failedHistogramsTotal  prometheus.Counter
	failedMetadataTotal    prometheus.Counter
	retriedSamplesTotal    prometheus.Counter
	retriedExemplarsTotal  prometheus.Counter
	retriedHistogramsTotal prometheus.Counter
	retriedMetadataTotal   prometheus.Counter
	droppedSamplesTotal    *prometheus.CounterVec
	droppedExemplarsTotal  *prometheus.CounterVec
	droppedHistogramsTotal *prometheus.CounterVec
	enqueueRetriesTotal    prometheus.Counter
	sentBatchDuration      prometheus.Histogram
	highestTimestamp       *maxTimestamp
	highestSentTimestamp   *maxTimestamp
	pendingSamples         prometheus.Gauge
	pendingExemplars       prometheus.Gauge
	pendingHistograms      prometheus.Gauge
	shardCapacity          prometheus.Gauge
	numShards              prometheus.Gauge
	maxNumShards           prometheus.Gauge
	minNumShards           prometheus.Gauge
	desiredNumShards       prometheus.Gauge
	sentBytesTotal         prometheus.Counter
	metadataBytesTotal     prometheus.Counter
	maxSamplesPerSend      prometheus.Gauge

	samplesMetadataTotal    *prometheus.CounterVec
	histogramsMetadataTotal *prometheus.CounterVec
}

func newQueueManagerMetrics(r prometheus.Registerer, rn, e string) *queueManagerMetrics {
	m := &queueManagerMetrics{
		reg: r,
	}
	constLabels := prometheus.Labels{
		remoteName: rn,
		endpoint:   e,
	}

	m.samplesTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "samples_total",
		Help:        "Total number of samples sent to remote storage.",
		ConstLabels: constLabels,
	})
	m.samplesMetadataTotal = prometheus.NewCounterVec(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "samples_metadata_total",
		Help:        "Total number of samples sent to remote storage using Remote Write 2.0 with the specified metadata field set.",
		ConstLabels: constLabels,
	}, []string{"field"})
	m.exemplarsTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "exemplars_total",
		Help:        "Total number of exemplars sent to remote storage.",
		ConstLabels: constLabels,
	})
	m.histogramsTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "histograms_total",
		Help:        "Total number of histograms sent to remote storage.",
		ConstLabels: constLabels,
	})
	m.histogramsMetadataTotal = prometheus.NewCounterVec(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "histograms_metadata_total",
		Help:        "Total number of histograms sent to remote storage using Remote Write 2.0 with the specified metadata field set.",
		ConstLabels: constLabels,
	}, []string{"field"})
	for _, field := range []string{metadataFieldType, metadataFieldUnit, metadataFieldHelp} {
		m.samplesMetadataTotal.WithLabelValues(field)
		m.histogramsMetadataTotal.WithLabelValues(field)
	}
	m.metadataTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "metadata_total",
		Help:        "Total number of metadata entries sent to remote storage. Deprecated: This metric only applies to Remote Write 1.0.",
		ConstLabels: constLabels,
	})
	m.failedSamplesTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "samples_failed_total",
		Help:        "Total number of samples which failed on send to remote storage, non-recoverable errors.",
		ConstLabels: constLabels,
	})
	m.failedExemplarsTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "exemplars_failed_total",
		Help:        "Total number of exemplars which failed on send to remote storage, non-recoverable errors.",
		ConstLabels: constLabels,
	})
	m.failedHistogramsTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "histograms_failed_total",
		Help:        "Total number of histograms which failed on send to remote storage, non-recoverable errors.",
		ConstLabels: constLabels,
	})
	m.failedMetadataTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "metadata_failed_total",
		Help:        "Total number of metadata entries which failed on send to remote storage, non-recoverable errors. Deprecated: This metric only applies to Remote Write 1.0.",
		ConstLabels: constLabels,
	})
	m.retriedSamplesTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "samples_retried_total",
		Help:        "Total number of samples which failed on send to remote storage but were retried because the send error was recoverable.",
		ConstLabels: constLabels,
	})
	m.retriedExemplarsTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "exemplars_retried_total",
		Help:        "Total number of exemplars which failed on send to remote storage but were retried because the send error was recoverable.",
		ConstLabels: constLabels,
	})
	m.retriedHistogramsTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "histograms_retried_total",
		Help:        "Total number of histograms which failed on send to remote storage but were retried because the send error was recoverable.",
		ConstLabels: constLabels,
	})
	m.retriedMetadataTotal = prometheus.NewCounter(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "metadata_retried_total",
		Help:        "Total number of metadata entries which failed on send to remote storage but were retried because the send error was recoverable. Deprecated: This metric only applies to Remote Write 1.0.",
		ConstLabels: constLabels,
	})
	m.droppedSamplesTotal = prometheus.NewCounterVec(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "samples_dropped_total",
		Help:        "Total number of samples which were dropped after being read from the WAL before being sent via remote write, either via relabelling, due to being too old or unintentionally because of an unknown reference ID.",
		ConstLabels: constLabels,
	}, []string{"reason"})
	m.droppedExemplarsTotal = prometheus.NewCounterVec(prometheus.CounterOpts{
		Namespace:   namespace,
		Subsystem:   subsystem,
		Name:        "exemplars_dropped_total",
		Help:        "Total number of exemplars which were dropped after being read from the WAL before being sent via remote write, either via relabelling, due to being too old or unintentionally because of an unknown reference ID.",
		ConstLabels: constLabels,
	}, []string{"reason"})
	m.droppedHistogramsTotal = prometheus.NewCounterVec(prometheus.CounterOpts{
		Namespace:
```

### Core Architecture Module: `tsdb/chunks/chunk_write_queue.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package chunks

import (
	"errors"
	"sync"
	"time"

	"github.com/prometheus/client_golang/prometheus"

	"github.com/prometheus/prometheus/tsdb/chunkenc"
)

const (
	// Minimum recorded peak since the last shrinking of chunkWriteQueue.chunkRefMap to shrink it again.
	chunkRefMapShrinkThreshold = 1000

	// Minimum interval between shrinking of chunkWriteQueue.chunkRefMap.
	chunkRefMapMinShrinkInterval = 10 * time.Minute

	// Maximum size of segment used by job queue (number of elements). With chunkWriteJob being 64 bytes,
	// this will use ~512 KiB for empty queue.
	maxChunkQueueSegmentSize = 8192
)

type chunkWriteJob struct {
	seriesRef HeadSeriesRef
	mint      int64
	maxt      int64
	chk       chunkenc.Chunk
	ref       ChunkDiskMapperRef
	cutFile   bool
	isOOO     bool
	callback  func(error)
}

// chunkWriteQueue is a queue for writing chunks to disk in a non-blocking fashion.
// Chunks that shall be written get added to the queue, which is consumed asynchronously.
// Adding jobs to the queue is non-blocking as long as the queue isn't full.
type chunkWriteQueue struct {
	jobs *writeJobQueue

	chunkRefMapMtx        sync.RWMutex
	chunkRefMap           map[ChunkDiskMapperRef]chunkenc.Chunk
	chunkRefMapPeakSize   int       // Largest size that chunkRefMap has grown to since the last time we shrank it.
	chunkRefMapLastShrink time.Time // When the chunkRefMap has been shrunk the last time.

	// isRunningMtx serves two purposes:
	// 1. It protects isRunning field.
	// 2. It serializes adding of jobs to the chunkRefMap in addJob() method. If jobs channel is full then addJob() will block
	// while holding this mutex, which guarantees that chunkRefMap won't ever grow beyond the queue size + 1.
	isRunningMtx sync.Mutex
	isRunning    bool // Used to prevent that new jobs get added to the queue when the chan is already closed.

	workerWg sync.WaitGroup

	writeChunk writeChunkF

	// Keeping separate counters instead of only a single CounterVec to improve the performance of the critical
	// addJob() method which otherwise would need to perform a WithLabelValues call on the CounterVec.
	adds      prometheus.Counter
	gets      prometheus.Counter
	completed prometheus.Counter
	shrink    prometheus.Counter
}

// writeChunkF is a function which writes chunks, it is dynamic to allow mocking in tests.
type writeChunkF func(HeadSeriesRef, int64, int64, chunkenc.Chunk, ChunkDiskMapperRef, bool, bool) error

func newChunkWriteQueue(reg prometheus.Registerer, size int, writeChunk writeChunkF) *chunkWriteQueue {
	counters := prometheus.NewCounterVec(
		prometheus.CounterOpts{
			Name: "prometheus_tsdb_chunk_write_queue_operations_total",
			Help: "Number of operations on the chunk_write_queue.",
		},
		[]string{"operation"},
	)

	segmentSize := min(size, maxChunkQueueSegmentSize)

	q := &chunkWriteQueue{
		jobs:                  newWriteJobQueue(size, segmentSize),
		chunkRefMap:           make(map[ChunkDiskMapperRef]chunkenc.Chunk),
		chunkRefMapLastShrink: time.Now(),
		writeChunk:            writeChunk,

		adds:      counters.WithLabelValues("add"),
		gets:      counters.WithLabelValues("get"),
		completed: counters.WithLabelValues("complete"),
		shrink:    counters.WithLabelValues("shrink"),
	}

	if reg != nil {
		reg.MustRegister(counters)
	}

	q.start()
	return q
}

func (c *chunkWriteQueue) start() {
	c.workerWg.Go(func() {
		for {
			job, ok := c.jobs.pop()
			if !ok {
				return
			}

			c.processJob(job)
		}
	})

	c.isRunningMtx.Lock()
	c.isRunning = true
	c.isRunningMtx.Unlock()
}

func (c *chunkWriteQueue) processJob(job chunkWriteJob) {
	err := c.writeChunk(job.seriesRef, job.mint, job.maxt, job.chk, job.ref, job.isOOO, job.cutFile)
	if job.callback != nil {
		job.callback(err)
	}

	c.chunkRefMapMtx.Lock()
	defer c.chunkRefMapMtx.Unlock()

	delete(c.chunkRefMap, job.ref)

	c.completed.Inc()

	c.shrinkChunkRefMap()
}

// shrinkChunkRefMap checks whether the conditions to shrink the chunkRefMap are met,
// if so chunkRefMap is reinitialized. The chunkRefMapMtx must be held when calling this method.
//
// We do this because Go runtime doesn't release internal memory used by map after map has been emptied.
// To achieve that we create new map instead and throw the old one away.
func (c *chunkWriteQueue) shrinkChunkRefMap() {
	if len(c.chunkRefMap) > 0 {
		// Can't shrink it while there is data in it.
		return
	}

	if c.chunkRefMapPeakSize < chunkRefMapShrinkThreshold {
		// Not shrinking it because it has not grown to the minimum threshold yet.
		return
	}

	now := time.Now()

	if now.Sub(c.chunkRefMapLastShrink) < chunkRefMapMinShrinkInterval {
		// Not shrinking it because the minimum duration between shrink-events has not passed yet.
		return
	}

	// Re-initialize the chunk ref map to half of the peak size that it has grown to since the last re-init event.
	// We are trying to hit the sweet spot in the trade-off between initializing it to a very small size
	// potentially resulting in many allocations to re-grow it, and initializing it to a large size potentially
	// resulting in unused allocated memory.
	c.chunkRefMap = make(map[ChunkDiskMapperRef]chunkenc.Chunk, c.chunkRefMapPeakSize/2)

	c.chunkRefMapPeakSize = 0
	c.chunkRefMapLastShrink = now
	c.shrink.Inc()
}

func (c *chunkWriteQueue) addJob(job chunkWriteJob) (err error) {
	defer func() {
		if err == nil {
			c.adds.Inc()
		}
	}()

	c.isRunningMtx.Lock()
	defer c.isRunningMtx.Unlock()

	if !c.isRunning {
		return errors.New("queue is not running")
	}

	c.chunkRefMapMtx.Lock()
	c.chunkRefMap[job.ref] = job.chk

	// Keep track of the peak usage of c.chunkRefMap.
	if len(c.chunkRefMap) > c.chunkRefMapPeakSize {
		c.chunkRefMapPeakSize = len(c.chunkRefMap)
	}
	c.chunkRefMapMtx.Unlock()

	if ok := c.jobs.push(job); !ok {
		c.chunkRefMapMtx.Lock()
		delete(c.chunkRefMap, job.ref)
		c.chunkRefMapMtx.Unlock()

		return errors.New("queue is closed")
	}

	return nil
}

func (c *chunkWriteQueue) get(ref ChunkDiskMapperRef) chunkenc.Chunk {
	c.chunkRefMapMtx.RLock()
	defer c.chunkRefMapMtx.RUnlock()

	chk, ok := c.chunkRefMap[ref]
	if ok {
		c.gets.Inc()
	}

	return chk
}

func (c *chunkWriteQueue) stop() {
	c.isRunningMtx.Lock()
	defer c.isRunningMtx.Unlock()

	if !c.isRunning {
		return
	}

	c.isRunning = false

	c.jobs.close()

	c.workerWg.Wait()
}

func (c *chunkWriteQueue) queueIsEmpty() bool {
	return c.queueSize() == 0
}

func (c *chunkWriteQueue) queueIsFull() bool {
	// When the queue is full and blocked on the writer the chunkRefMap has one more job than the cap of the jobCh
	// because one job is currently being processed and blocked in the writer.
	return c.queueSize() == c.jobs.maxSize+1
}

func (c *chunkWriteQueue) queueSize() int {
	c.chunkRefMapMtx.Lock()
	defer c.chunkRefMapMtx.Unlock()

	// Looking at chunkRefMap instead of jobCh because the job is popped from the chan before it has
	// been fully processed, it remains in the chunkRefMap until the processing is complete.
	return len(c.chunkRefMap)
}

```

### Core Architecture Module: `tsdb/chunks/queue.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package chunks

import "sync"

// writeJobQueue is similar to buffered channel of chunkWriteJob, but manages its own buffers
// to avoid using a lot of memory when it's empty. It does that by storing elements into segments
// of equal size (segmentSize). When segment is not used anymore, reference to it are removed,
// so it can be treated as a garbage.
type writeJobQueue struct {
	maxSize     int
	segmentSize int

	mtx            sync.Mutex            // protects all following variables
	pushed, popped *sync.Cond            // signalled when something is pushed into the queue or popped from it
	first, last    *writeJobQueueSegment // pointer to first and last segment, if any
	size           int                   // total size of the queue
	closed         bool                  // after closing the queue, nothing can be pushed to it
}

type writeJobQueueSegment struct {
	segment             []chunkWriteJob
	nextRead, nextWrite int                   // index of next read and next write in this segment.
	nextSegment         *writeJobQueueSegment // next segment, if any
}

func newWriteJobQueue(maxSize, segmentSize int) *writeJobQueue {
	if maxSize <= 0 || segmentSize <= 0 {
		panic("invalid queue")
	}

	q := &writeJobQueue{
		maxSize:     maxSize,
		segmentSize: segmentSize,
	}

	q.pushed = sync.NewCond(&q.mtx)
	q.popped = sync.NewCond(&q.mtx)
	return q
}

func (q *writeJobQueue) close() {
	q.mtx.Lock()
	defer q.mtx.Unlock()

	q.closed = true

	// Unblock all blocked goroutines.
	q.pushed.Broadcast()
	q.popped.Broadcast()
}

// push blocks until there is space available in the queue, and then adds job to the queue.
// If queue is closed or gets closed while waiting for space, push returns false.
func (q *writeJobQueue) push(job chunkWriteJob) bool {
	q.mtx.Lock()
	defer q.mtx.Unlock()

	// Wait until queue has more space or is closed.
	for !q.closed && q.size >= q.maxSize {
		q.popped.Wait()
	}

	if q.closed {
		return false
	}

	// Check if this segment has more space for writing, and create new one if not.
	if q.last == nil || q.last.nextWrite >= q.segmentSize {
		prevLast := q.last
		q.last = &writeJobQueueSegment{
			segment: make([]chunkWriteJob, q.segmentSize),
		}

		if prevLast != nil {
			prevLast.nextSegment = q.last
		}
		if q.first == nil {
			q.first = q.last
		}
	}

	q.last.segment[q.last.nextWrite] = job
	q.last.nextWrite++
	q.size++
	q.pushed.Signal()
	return true
}

// pop returns first job from the queue, and true.
// If queue is empty, pop blocks until there is a job (returns true), or until queue is closed (returns false).
// If queue was already closed, pop first returns all remaining elements from the queue (with true value), and only then returns false.
func (q *writeJobQueue) pop() (chunkWriteJob, bool) {
	q.mtx.Lock()
	defer q.mtx.Unlock()

	// wait until something is pushed to the queue, or queue is closed.
	for q.size == 0 {
		if q.closed {
			return chunkWriteJob{}, false
		}

		q.pushed.Wait()
	}

	res := q.first.segment[q.first.nextRead]
	q.first.segment[q.first.nextRead] = chunkWriteJob{} // clear just-read element
	q.first.nextRead++
	q.size--

	// If we have read all possible elements from first segment, we can drop it.
	if q.first.nextRead >= q.segmentSize {
		q.first = q.first.nextSegment
		if q.first == nil {
			q.last = nil
		}
	}

	q.popped.Signal()
	return res, true
}

// length returns number of all jobs in the queue.
func (q *writeJobQueue) length() int {
	q.mtx.Lock()
	defer q.mtx.Unlock()

	return q.size
}

```

### Core Architecture Module: `tsdb/fileutil/dir.go`
```
// Copyright The Prometheus Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package fileutil

import (
	"os"
	"path/filepath"
)

func DirSize(dir string) (int64, error) {
	var size int64
	err := filepath.Walk(dir, func(_ string, info os.FileInfo, err error) error {
		if err != nil {
			// Ignore missing files that may have been deleted during the walk.
			if os.IsNotExist(err) {
				return nil
			}
			return err
		}
		if !info.IsDir() {
			size += info.Size()
		}
		return nil
	})
	return size, err
}

```

### Core Architecture Module: `tsdb/fileutil/dir_unix.go`
```
// Copyright The Prometheus Authors
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

//go:build !windows

package fileutil

import "os"

// OpenDir opens a directory for syncing.
func OpenDir(path string) (*os.File, error) { return os.Open(path) }

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #20696** (2026-12-03): **ci: run the repo sync directly on the runner**
  *Symptoms*: The repo sync job ran inside the golang-builder image pinned by digest. The image tags are rebuilt regularly and quay prunes the old manifests, so the pinned digest stops resolving after a few weeks and the job fails before the script starts; #20548 replaced one dead digest on 2026-11-24 and its replacement died by 2026-12-02. Meanwhile no downstream repo receives the common files.  sync_repo_files.sh only needs bash, git, curl, jq and sed, all present on ubuntu-latest, so drop the container and the digest with it.  <!--     - Please give your PR a title in the form "area: short description".  For example "tsdb: reduce disk usage by 95%"      - Please sign CNCF's Developer Certificate of Origin and sign-off your commits by adding the -s / --signoff flag to `git commit`. See https://github.com/apps/dco for more information.      - If the PR adds or changes a behaviour or fixes a bug of an exported API it would need a unit/e2e test.      - Where possible use only exported APIs for tests to simplify the review and make it as close as possible to an actual library usage.      - Performance improvements would need a benchmark test to prove it.      - All exposed objects should have a comment.      - All comments should start with a capital letter and end with a full stop.  -->  #### Which issue(s) does the PR fix: <!-- If it applies. Automatically closes linked issue when PR is merged. Usage: `Fixes #<issue number>`, or `Fixes (paste link of issue)`. More at https://docs.github.co

- **Issue #20683** (2026-12-03): **config: reject a zero remote write batch_send_deadline that makes shards spin**
  *Symptoms*: This PR makes `QueueConfig.Validate()` reject a zero `batch_send_deadline` in the remote write `queue_config`.  With a zero deadline, Prometheus loads the configuration (and `promtool check config` passes), and then the timer in `runShard` fires immediately and is reset to zero every time, so the remote write shards spin one CPU core even when there is nothing to send. The check goes next to the other `queue_config` checks from prometheus/prometheus#18209, with the same `must be positive` message. The new `TestBadConfigs` case fails without the change.  #### Which issue(s) does the PR fix:  Fixes prometheus/prometheus#20682  #### Release notes for end users (**ALL** commits must be considered). *Reviewers should verify clarity and quality.*  ```release-notes [BUGFIX] Config: Reject a zero `batch_send_deadline` in remote write `queue_config` that causes 100% CPU usage per shard. ``` 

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

### Incident Patch 1: `a84ec3ba` (2026-12-03)
**Commit Message**: Merge pull request #20599 from yxshee/fix/tsdb-tombstones-truncated-panic

tsdb/tombstones: prevent panic on truncated tombstone files

**File**: `tsdb/tombstones/tombstones.go` (modified, +1/-1)
```diff
@@ -195,7 +195,7 @@ func ReadTombstones(dir string) (Reader, int64, error) {
 		return nil, 0, err
 	}
 
-	if len(b) < tombstonesHeaderSize {
+	if len(b) < tombstonesHeaderSize+tombstonesCRCSize {
 		return nil, 0, fmt.Errorf("tombstones header: %w", encoding.ErrInvalidSize)
 	}
 
```

**File**: `tsdb/tombstones/tombstones_test.go` (modified, +58/-0)
```diff
@@ -14,8 +14,12 @@
 package tombstones
 
 import (
+	"encoding/binary"
 	"math"
 	"math/rand"
+	"os"
+	"path/filepath"
+	"strconv"
 	"sync"
 	"testing"
 	"time"
@@ -25,6 +29,7 @@ import (
 	"go.uber.org/goleak"
 
 	"github.com/prometheus/prometheus/storage"
+	"github.com/prometheus/prometheus/tsdb/encoding"
 )
 
 func TestMain(m *testing.M) {
@@ -287,3 +292,56 @@ func TestMemTombstonesConcurrency(t *testing.T) {
 	}()
 	wg.Wait()
 }
+
+func TestReadTombstonesTruncated(t *testing.T) {
+	const minSize = tombstonesHeaderSize + tombstonesCRCSize
+
+	t.Run("shorter than header plus crc", func(t *testing.T) {
+		var buf [minSize - 1]byte
+		binary.BigEndian.PutUint32(buf[:4], MagicTombstone)
+		for size := range minSize {
+			t.Run("size_"+strconv.Itoa(size), func(t *testing.T) {
+				dir := t.TempDir()
+				require.NoError(t, os.WriteFile(filepath.Join(dir, TombstonesFilename), buf[:size], 0o600))
+				tr, n, err := ReadTombstones(dir)
+				require.ErrorIs(t, err, encoding.ErrInvalidSize)
+				require.Nil(t, tr)
+				require.Zero(t, n)
+			})
+		}
+	})
+
+	t.Run("minimal valid empty file", func(t *testing.T) {
+		dir := t.TempDir()
+		written, err := WriteFile(promslog.NewNopLogger(), dir, NewMemTombstones())
+		require.NoError(t, err)
+		require.Equal(t, int64(minSize), written)
+		tr, n, err := ReadTombstones(dir)
+		require.NoError(t, err)
+		require.Equal(t, written, n)
+		require.Zero(t, tr.Total())
+	})
+
+	t.Run("all prefixes of non-empty file", func(t *testing.T) {
+		srcDir := t.TempDir()
+		stones := NewMemTombstones()
+		stones.AddInterval(storage.SeriesRef(1), Interval{Mint: 100, Maxt: 200})
+		stones.AddInterval(storage.SeriesRef(42), Interval{Mint: 300, Maxt: 400})
+		_, err := WriteFile(promslog.NewNopLogger(), srcDir, stones)
+		require.NoError(t, err)
+		raw, err := os.ReadFile(filepath.Join(srcDir, TombstonesFilename))
+		require.NoError(t, err)
+
+		for size := range len(raw) {
+			dir := t.TempDir()
+			require.NoError(t, os.WriteFile(filepath.Join(dir, TombstonesFilename), raw[:size], 0o600))
+			tr, n, err := ReadTombstones(dir)
+			require.Error(t, err, "prefix length %d", size)
+			if size < minSize {
+				require.ErrorIs(t, err, encoding.ErrInvalidSize)
+			}
+			require.Nil(t, tr)
+			require.Zero(t, n)
+		}
+	})
+}
```

---

### Incident Patch 2: `fcbe216e` (2026-12-03)
**Commit Message**: otlptranslator: build labels in one pass in createAttributes (#20666)

* otlptranslator: benchmark FromMetrics with promoted resource attributes

Resource attribute promotion adds labels to every series, and createAttributes merges them per data point. The FromMetrics benchmark did not cover it.

* otlptranslator: build labels in one pass in createAttributes

createAttributes ran once per data point and built the labels twice: it sorted and built the attributes with a ScratchBuilder, copied them into a labels.Builder, and built them again with Builder.Labels(). Each Builder.Get and Set scans all labels, so merging attributes, promoted resource labels and the other labels was quadratic in the number of labels.

Now every label change is recorded as an operation (join, set if absent, overwrite). One stable sort groups the operations by label name and keeps their order, and the labels are built once. Labels, errors and collision warnings stay the same. A new test checks how each label source takes precedence over the others. It passes with the previous implementation too.

BenchmarkPrometheusConverter_FromMetrics geomean: -20% sec/op, -10% B/op, -6% allocs/op. With 20 labels per metri

**File**: `storage/remote/otlptranslator/prometheusremotewrite/helper.go` (modified, +128/-62)
```diff
@@ -86,113 +86,179 @@ func (c *PrometheusConverter) createAttributes(
 		return labels.EmptyLabels(), errors.New("createAttributes called without initializing resource context")
 	}
 
-	// Ensure attributes are sorted by key for consistent merging of keys which
+	// Collect the attributes sorted by key, for consistent merging of keys which
 	// collide when sanitized.
-	c.scratchBuilder.Reset()
-
 	// XXX: Should we always drop service namespace/service name/service instance ID from the labels
 	// (as they get mapped to other Prometheus labels)?
+	c.sortedAttrs = c.sortedAttrs[:0]
 	attributes.Range(func(key string, value pcommon.Value) bool {
 		if !slices.Contains(ignoreAttrs, key) {
-			c.scratchBuilder.Add(key, value.AsString())
+			c.sortedAttrs = append(c.sortedAttrs, labels.Label{Name: key, Value: value.AsString()})
 		}
 		return true
 	})
-	c.scratchBuilder.Sort()
-	sortedLabels := c.scratchBuilder.Labels()
-
-	if settings.AllowUTF8 {
-		// UTF8 is allowed, so conflicts aren't possible.
-		c.builder.Reset(sortedLabels)
-	} else {
-		// Now that we have sorted and filtered the labels, build the actual list
-		// of labels, and handle conflicts by appending values.
-		c.builder.Reset(labels.EmptyLabels())
-		var sortErr error
-		sortedLabels.Range(func(l labels.Label) {
-			if sortErr != nil {
-				return
-			}
-			finalKey, err := c.buildLabelName(l.Name)
-			if err != nil {
-				sortErr = err
-				return
-			}
-			if existingValue := c.builder.Get(finalKey); existingValue != "" {
-				c.recordLabelCollision(sortedLabels, finalKey)
-				c.builder.Set(finalKey, existingValue+";"+l.Value)
-			} else {
-				c.builder.Set(finalKey, l.Value)
+	slices.SortFunc(c.sortedAttrs, func(a, b labels.Label) int { return strings.Compare(a.Name, b.Name) })
+
+	// Record every label change as an operation, in the order in which it applies.
+	// They are applied below with one sort, instead of one lookup per label.
+	c.labelOps = c.labelOps[:0]
+	err := c.addLabelOps(settings, logOnOverwrite, meta, extras)
+	// Apply the operations before the error check on purpose. If a label name fails to build,
+	// the labels are dropped, but applying the operations added before the failing name
+	// still records their collision warnings. FromMetrics returns these warnings with the error.
+	c.applyLabelOps()
+	if err != nil {
+		return labels.EmptyLabels(), err
+	}
+	return c.scratchBuilder.Labels(), nil
+}
+
+// labelOpKind says how a labelOp changes the value of its label.
+type labelOpKind uint8
+
+const (
+	// labelOpJoin appends the value to the current value with ";". It is used for
+	// attributes, which can collide after name sanitization.
+	labelOpJoin labelOpKind = iota
+	// labelOpSetIfAbsent sets the value only if the label has no value yet.
+	labelOpSetIfAbsent
+	// labelOpOverwrite sets the value. An empty value removes the label.
+	labelOpOverwrite
+	// labelOpOverwriteLogged is labelOpOverwrite, but it logs when it replaces a value.
+	labelOpOverwriteLogged
+)
+
+// labelOp is one change to one label, made by createAttributes.
+type labelOp struct {
+	name, value string
+	kind        labelOpKind
+}
+
+func (c *PrometheusConverter) addLabelOp(name, value string, kind labelOpKind) {
+	c.labelOps = append(c.labelOps, labelOp{name: name, value: value, kind: kind})
+}
+
+// addLabelOps adds the label operations of createAttributes to c.labelOps, in the order in
+// which they apply. It stops at the first label name that cannot be built, and returns its
+// error. The operations added before the error are still valid.
+func (c *PrometheusConverter) addLabelOps(settings Settings, logOnOverwrite bool, meta metadata.Metadata, extras []string) error {
+	for _, l := range c.sortedAttrs {
+		// With UTF-8, names are not sanitized, so they can't collide.
+		name := l.Name
+		if !settings.AllowUTF8 {
+			var err error
+			if name, err = c.buildLabelName(l.Name); err != nil {
+				return err
 			}
-		})
-		if sortErr != nil {
-			return labels.EmptyLabels(), sortErr
 		}
+		c.addLabelOp(name, l.Value, labelOpJoin)
 	}
 
 	if settings.PromoteResourceAttributes != nil {
 		// Merge cached promoted resource labels.
 		c.resourceLabels.promotedLabels.Range(func(l labels.Label) {
-			if c.builder.Get(l.Name) == "" {
-				c.builder.Set(l.Name, l.Value)
-			}
+			c.addLabelOp(l.Name, l.Value, labelOpSetIfAbsent)
 		})
 	}
 	// Merge cached job/instance labels.
 	if c.resourceLabels.jobLabel != "" {
-		c.builder.Set(model.JobLabel, c.resourceLabels.jobLabel)
+		c.addLabelOp(model.JobLabel, c.resourceLabels.jobLabel, labelOpOverwrite)
 	}
 	if c.resourceLabels.instanceLabel != "" {
-		c.builder.Set(model.InstanceLabel, c.resourceLabels.instanceLabel)
+		c.addLabelOp(model.InstanceLabel, c.resourceLabels.instanceLabel, labelOpOverwrite)
 	}
 	// Merge cached external labels.
 	for key, value := range c.resourceLabels.externalLabels {
-		if c.builder.Get(key) == "" {
-			c.builder.Set(key, value)
-		}
+		c.addLabelOp(key, value, labelOpSe
```

**File**: `storage/remote/otlptranslator/prometheusremotewrite/helper_test.go` (modified, +339/-0)
```diff
@@ -18,6 +18,8 @@ package prometheusremotewrite
 
 import (
 	"context"
+	"io"
+	"log"
 	"math"
 	"slices"
 	"strings"
@@ -621,6 +623,343 @@ func TestPrometheusConverter_createAttributes(t *testing.T) {
 	})
 }
 
+// TestPrometheusConverter_createAttributes_Precedence checks how createAttributes merges
+// each label source with the others, including empty values, which are the same as missing
+// labels, and label names that fail to build.
+func TestPrometheusConverter_createAttributes_Precedence(t *testing.T) {
+	// Some cases log overwritten labels.
+	prevLogOutput := log.Writer()
+	log.SetOutput(io.Discard)
+	t.Cleanup(func() { log.SetOutput(prevLogOutput) })
+
+	// pairs makes a map in the given key order, which is not sorted on purpose.
+	pairs := func(kv ...string) pcommon.Map {
+		m := pcommon.NewMap()
+		for i := 0; i < len(kv); i += 2 {
+			m.PutStr(kv[i], kv[i+1])
+		}
+		return m
+	}
+	collision := func(keys, label string) string {
+		return `OTLP data point attributes ` + keys + ` collide as label "` + label + `" after name sanitization, values are concatenated with ';'`
+	}
+	promote := func(attrs ...string) *PromoteResourceAttributes {
+		return NewPromoteResourceAttributes(config.OTLPConfig{PromoteResourceAttributes: attrs})
+	}
+	fullScope := scope{name: "s", version: "v", schemaURL: "u", attributes: pairs("k", "sv")}
+
+	testCases := []struct {
+		name           string
+		resourceAttrs  []string
+		scope          scope
+		settings       Settings
+		attrs          []string
+		ignoreAttrs    []string
+		logOnOverwrite bool
+		meta           metadata.Metadata
+		// extras defaults to __name__="m".
+		extras           []string
+		expectedLabels   labels.Labels
+		expectedErr      string
+		expectedWarnings []string
+	}{
+		// Data point attributes.
+		{
+			name:           "no attributes",
+			expectedLabels: labels.FromStrings("__name__", "m"),
+		},
+		{
+			name:           "attributes are sanitized and sorted",
+			attrs:          []string{"z.z", "1", "a-a", "2"},
+			expectedLabels: labels.FromStrings("__name__", "m", "a_a", "2", "z_z", "1"),
+		},
+		{
+			name:           "attributes are not sanitized with UTF-8",
+			settings:       Settings{AllowUTF8: true},
+			attrs:          []string{"a_b", "2", "a.b", "1"},
+			expectedLabels: labels.FromStrings("__name__", "m", "a.b", "1", "a_b", "2"),
+		},
+		{
+			name:           "attribute with empty value is dropped",
+			attrs:          []string{"a", "", "b", "1"},
+			expectedLabels: labels.FromStrings("__name__", "m", "b", "1"),
+		},
+		{
+			name:           "ignored attribute is dropped",
+			attrs:          []string{"a", "1", "b", "2"},
+			ignoreAttrs:    []string{"a"},
+			expectedLabels: labels.FromStrings("__name__", "m", "b", "2"),
+		},
+		{
+			name:             "colliding attributes are joined in sorted key order",
+			attrs:            []string{"a_b", "3", "a-b", "1", "a.b", "2"},
+			expectedLabels:   labels.FromStrings("__name__", "m", "a_b", "1;2;3"),
+			expectedWarnings: []string{collision(`"a-b", "a.b", "a_b"`, "a_b")},
+		},
+		{
+			name:           "colliding attribute after an empty value is not a collision",
+			attrs:          []string{"a.b", "", "a_b", "2"},
+			expectedLabels: labels.FromStrings("__name__", "m", "a_b", "2"),
+		},
+		{
+			name:             "colliding attribute with an empty value is joined",
+			attrs:            []string{"a.b", "1", "a_b", ""},
+			expectedLabels:   labels.FromStrings("__name__", "m", "a_b", "1;"),
+			expectedWarnings: []string{collision(`"a.b", "a_b"`, "a_b")},
+		},
+		{
+			name:        "empty attribute name fails",
+			attrs:       []string{"", "1"},
+			expectedErr: "label name is empty",
+		},
+		{
+			name:        "attribute name that sanitizes to underscores fails",
+			attrs:       []string{"~", "1"},
+			expectedErr: `normalization for label name "~" resulted in invalid name "_"`,
+		},
+		{
+			name:             "collision before a failing attribute name is reported",
+			attrs:            []string{"~", "1", "a_b", "2", "a.b", "3"},
+			expectedErr:      `normalization for label name "~" resulted in invalid name "_"`,
+			expectedWarnings: []string{collision(`"a.b", "a_b"`, "a_b")},
+		},
+		{
+			name:           "attribute name that fails to sanitize is kept with UTF-8",
+			settings:       Settings{AllowUTF8: true},
+			attrs:          []string{"~", "1"},
+			expectedLabels: labels.FromStrings("__name__", "m", "~", "1"),
+		},
+
+		// Promoted resource attributes.
+		{
+			name:           "promoted resource attribute is added",
+			resourceAttrs:  []string{"r.a", "1", "r.b", "2"},
+			settings:       Settings{PromoteResourceAttributes: promote("r.a")},
+			expectedLabels: labels.FromStrings("__name__", "m", "r_a", "1"),
+		},
+		{
+			name:           "attribute wins over promoted resource attribute",
+			resourceAttrs:  []string{"r.a", "1"},
+			settings:       Settings{PromoteResourceAttributes: promote("r.a")},
+			attrs:          []string{"r.a", "2"},
+			expected
```

**File**: `storage/remote/otlptranslator/prometheusremotewrite/metrics_to_prw.go` (modified, +10/-2)
```diff
@@ -84,8 +84,15 @@ type cachedScopeLabels struct {
 type PrometheusConverter struct {
 	everyN         everyNTimes
 	scratchBuilder labels.ScratchBuilder
-	builder        *labels.Builder
-	appender       storage.AppenderV2
+	// exemplarBuilder is separate from scratchBuilder so that, with dedupelabels, series
+	// labels don't share a symbol table with exemplar values such as trace IDs.
+	exemplarBuilder labels.ScratchBuilder
+	builder         *labels.Builder
+	appender        storage.AppenderV2
+	// sortedAttrs, labelOps and labelOrder are scratch space for createAttributes.
+	sortedAttrs []labels.Label
+	labelOps    []labelOp
+	labelOrder  []uint32
 	// seenTargetInfo tracks target_info samples within a batch to prevent duplicates.
 	seenTargetInfo map[targetInfoKey]struct{}
 
@@ -172,6 +179,7 @@ func (c *PrometheusConverter) Reset(appender storage.AppenderV2) {
 	// Builders retain their input strings in backing arrays after Reset, so use
 	// fresh builders for every request.
 	c.scratchBuilder = labels.NewScratchBuilder(0)
+	c.exemplarBuilder = labels.NewScratchBuilder(0)
 	c.builder = labels.NewBuilder(labels.EmptyLabels())
 	if c.sanitizedLabels == nil {
 		c.sanitizedLabels = make(map[string]string, maxSanitizedLabels)
```

**File**: `storage/remote/otlptranslator/prometheusremotewrite/metrics_to_prw_test.go` (modified, +49/-41)
```diff
@@ -97,6 +97,7 @@ func TestPrometheusConverter_Reset(t *testing.T) {
 		converter := NewPrometheusConverter(&noOpAppender{})
 		converter.everyN = everyNTimes{n: 128, i: 1, err: context.Canceled}
 		converter.scratchBuilder.Add("request_label", "request_value")
+		converter.exemplarBuilder.Add("request_label", "request_value")
 		converter.builder.Set("request_label", "request_value")
 		converter.seenTargetInfo = map[targetInfoKey]struct{}{{}: {}}
 		converter.resourceLabels = &cachedResourceLabels{jobLabel: "request_job"}
@@ -1645,47 +1646,54 @@ func createOTelEmptyMetricForTranslator(name string) pmetric.Metric {
 func BenchmarkPrometheusConverter_FromMetrics(b *testing.B) {
 	for _, resourceAttributeCount := range []int{0, 5, 50} {
 		b.Run(fmt.Sprintf("resource attribute count: %v", resourceAttributeCount), func(b *testing.B) {
-			for _, metricCount := range []struct {
-				histogramCount    int
-				nonHistogramCount int
-			}{
-				{histogramCount: 0, nonHistogramCount: 1000},
-				{histogramCount: 1000, nonHistogramCount: 0},
-				{histogramCount: 1000, nonHistogramCount: 1000},
-			} {
-				b.Run(fmt.Sprintf("histogram count: %v/non-histogram count: %v", metricCount.histogramCount, metricCount.nonHistogramCount), func(b *testing.B) {
-					for _, labelsPerMetric := range []int{2, 20} {
-						b.Run(fmt.Sprintf("labels per metric: %v", labelsPerMetric), func(b *testing.B) {
-							for _, exemplarsPerSeries := range []int{0, 5, 10} {
-								b.Run(fmt.Sprintf("exemplars per series: %v", exemplarsPerSeries), func(b *testing.B) {
-									settings := Settings{}
-									payload, _ := createExportRequest(
-										resourceAttributeCount,
-										metricCount.histogramCount,
-										metricCount.nonHistogramCount,
-										labelsPerMetric,
-										exemplarsPerSeries,
-										settings,
-										pmetric.AggregationTemporalityCumulative,
-									)
-
-									b.ResetTimer()
-									for b.Loop() {
-										app := &noOpAppender{}
-										converter := NewPrometheusConverter(app)
-										annots, err := converter.FromMetrics(context.Background(), payload.Metrics(), settings)
-										require.NoError(b, err)
-										require.Empty(b, annots)
-
-										// TODO(bwplotka): This should be tested somewhere else, otherwise we benchmark
-										// mock too.
-										if metricCount.histogramCount+metricCount.nonHistogramCount > 0 {
-											require.Positive(b, app.samples+app.histograms)
-											require.Positive(b, app.metadata)
-										} else {
-											require.Zero(b, app.samples+app.histograms)
-											require.Zero(b, app.metadata)
-										}
+			for _, promoteResourceAttributes := range []bool{false, true} {
+				b.Run(fmt.Sprintf("promote resource attributes: %v", promoteResourceAttributes), func(b *testing.B) {
+					for _, metricCount := range []struct {
+						histogramCount    int
+						nonHistogramCount int
+					}{
+						{histogramCount: 0, nonHistogramCount: 1000},
+						{histogramCount: 1000, nonHistogramCount: 0},
+						{histogramCount: 1000, nonHistogramCount: 1000},
+					} {
+						b.Run(fmt.Sprintf("histogram count: %v/non-histogram count: %v", metricCount.histogramCount, metricCount.nonHistogramCount), func(b *testing.B) {
+							for _, labelsPerMetric := range []int{2, 20} {
+								b.Run(fmt.Sprintf("labels per metric: %v", labelsPerMetric), func(b *testing.B) {
+									for _, exemplarsPerSeries := range []int{0, 5, 10} {
+										b.Run(fmt.Sprintf("exemplars per series: %v", exemplarsPerSeries), func(b *testing.B) {
+											settings := Settings{}
+											if promoteResourceAttributes {
+												settings.PromoteResourceAttributes = NewPromoteResourceAttributes(config.OTLPConfig{PromoteAllResourceAttributes: true})
+											}
+											payload, _ := createExportRequest(
+												resourceAttributeCount,
+												metricCount.histogramCount,
+												metricCount.nonHistogramCount,
+												labelsPerMetric,
+												exemplarsPerSeries,
+												settings,
+												pmetric.AggregationTemporalityCumulative,
+											)
+
+											b.ResetTimer()
+											for b.Loop() {
+												app := &noOpAppender{}
+												converter := NewPrometheusConverter(app)
+												annots, err := converter.FromMetrics(context.Background(), payload.Metrics(), settings)
+												require.NoError(b, err)
+												require.Empty(b, annots)
+
+												// TODO(bwplotka): This should be tested somewhere else, otherwise we benchmark
+												// mock too.
+												if metricCount.histogramCount+metricCount.nonHistogramCount > 0 {
+													require.Positive(b, app.samples+app.histograms)
+													require.Positive(b, app.metadata)
+												} else {
+													require.Zero(b, app.samples+app.histograms)
+													require.Zero(b, app.metadata)
+												}
+											}
+										})
 									}
 								})
 							}
```

---

### Incident Patch 3: `9a984390` (2026-12-03)
**Commit Message**: Merge pull request #20662 from roidelapluie/roidelapluie/query-cost-stats-queryable

promql: let storage supply query cost sampling measurements

**File**: `promql/estimate.go` (modified, +42/-3)
```diff
@@ -53,6 +53,8 @@ type CostEstimate struct {
 // CostSamplingQueryable sources measure density and point size incrementally,
 // examining at most 50 series and, for density, 50 chunks per selector. Unsupported
 // sources or windows use scrapeInterval and float-sized points with a warning.
+// When q implements CostStatsQueryable, its measurements are used instead and
+// range selectors are not capped by the samples in the window.
 //
 // Estimates follow the engine's nested evaluation grids and incremental window reads.
 // Neither figure is a guaranteed bound. Sampling may not represent all matching data;
@@ -220,7 +222,8 @@ func EstimateCost(ctx context.Context, q storage.Queryable, p parser.Parser, exp
 	}
 
 	var sampler storage.SampleAndChunkQueryable
-	if provider, ok := q.(storage.CostSamplingQueryable); ok {
+	statsSampler, hasStatsSampler := q.(storage.CostStatsQueryable)
+	if provider, ok := q.(storage.CostSamplingQueryable); ok && !hasStatsSampler {
 		if source, supported := provider.CostSamplingQueryable(); supported {
 			sampler = source
 		}
@@ -251,7 +254,27 @@ func EstimateCost(ctx context.Context, q storage.Queryable, p parser.Parser, exp
 		effInterval := scrapeInterval
 		avgPointCost := fallbackAvgPointCost
 		var density selectorDensity
-		if sampler != nil && series > 0 {
+		switch {
+		case hasStatsSampler && series > 0:
+			stats, ssa, err := statsSampler.SampleQueryCost(ctx, sel.mint, sel.maxt, sel.skipHistogramBuckets, sel.matchers...)
+			annos = annos.Merge(ssa)
+			if err != nil && !samplingUnsupported(err) {
+				return CostEstimate{}, annos, err
+			}
+			if err == nil {
+				if err := validateCostSamplingStats(stats); err != nil {
+					return CostEstimate{}, annos, err
+				}
+			}
+			if err != nil || stats.AveragePointCost == 0 {
+				annos.Add(errCostSamplingFallback)
+				break
+			}
+			avgPointCost = stats.AveragePointCost
+			if stats.IntervalMilliseconds > 0 {
+				effInterval = max(time.Millisecond, time.Duration(stats.IntervalMilliseconds*float64(time.Millisecond)))
+			}
+		case sampler != nil && series > 0:
 			var sia annotations.Annotations
 			density, sia, err = sampleSelectorDensity(ctx, sampler, sel.mint, sel.maxt, sel.matchers)
 			annos = annos.Merge(sia)
@@ -275,7 +298,7 @@ func EstimateCost(ctx context.Context, q storage.Queryable, p parser.Parser, exp
 			} else if density.intervalMs > 0 {
 				effInterval = time.Duration(density.intervalMs * float64(time.Millisecond))
 			}
-		} else if series > 0 {
+		case series > 0:
 			annos.Add(errCostSamplingFallback)
 		}
 
@@ -300,6 +323,22 @@ func EstimateCost(ctx context.Context, q storage.Queryable, p parser.Parser, exp
 
 var errCostSamplingFallback = errors.New("query cost estimate uses the configured scrape interval and float-sized points because bounded storage sampling is unavailable")
 
+// maxCostSamplingIntervalMs keeps measured intervals representable as a time.Duration.
+const maxCostSamplingIntervalMs = float64(math.MaxInt64 / int64(time.Millisecond))
+
+// validateCostSamplingStats rejects measurements no storage can produce, so a
+// broken implementation fails the estimate instead of corrupting it.
+func validateCostSamplingStats(s storage.CostSamplingStats) error {
+	// Zero means nothing was measured. A measured point costs at least one sample.
+	if math.IsNaN(s.AveragePointCost) || math.IsInf(s.AveragePointCost, 0) || s.AveragePointCost < 0 || (s.AveragePointCost > 0 && s.AveragePointCost < 1) {
+		return fmt.Errorf("invalid query cost sampling average point cost %v", s.AveragePointCost)
+	}
+	if math.IsNaN(s.IntervalMilliseconds) || s.IntervalMilliseconds < 0 || s.IntervalMilliseconds >= maxCostSamplingIntervalMs {
+		return fmt.Errorf("invalid query cost sampling interval %vms", s.IntervalMilliseconds)
+	}
+	return nil
+}
+
 func costEstimationError(ctx context.Context, err error) error {
 	if contextErr := ctx.Err(); contextErr != nil && !errors.Is(err, contextErr) {
 		return errors.Join(contextErr, err)
```

**File**: `promql/estimate_stats_test.go` (added, +209/-0)
```diff
@@ -0,0 +1,209 @@
+// Copyright The Prometheus Authors
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+// http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package promql_test
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"math"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/prometheus/prometheus/model/labels"
+	"github.com/prometheus/prometheus/promql"
+	"github.com/prometheus/prometheus/promql/promqltest"
+	"github.com/prometheus/prometheus/storage"
+	"github.com/prometheus/prometheus/util/annotations"
+)
+
+// statsQueryable returns fixed CostStatsQueryable measurements and records the
+// sampling requests. It also implements CostSamplingQueryable to check that the
+// measurements take precedence over local sampling.
+type statsQueryable struct {
+	storage.SampleAndChunkQueryable
+	stats    storage.CostSamplingStats
+	warnings annotations.Annotations
+	err      error
+
+	calls            []statsCall
+	localSamplerUsed bool
+}
+
+type statsCall struct {
+	mint, maxt           int64
+	skipHistogramBuckets bool
+	matchers             []*labels.Matcher
+}
+
+func (q *statsQueryable) SampleQueryCost(_ context.Context, mint, maxt int64, skipHistogramBuckets bool, matchers ...*labels.Matcher) (storage.CostSamplingStats, annotations.Annotations, error) {
+	q.calls = append(q.calls, statsCall{mint: mint, maxt: maxt, skipHistogramBuckets: skipHistogramBuckets, matchers: matchers})
+	return q.stats, q.warnings, q.err
+}
+
+func (q *statsQueryable) CostSamplingQueryable() (storage.SampleAndChunkQueryable, bool) {
+	q.localSamplerUsed = true
+	return q.SampleAndChunkQueryable.(storage.CostSamplingQueryable).CostSamplingQueryable()
+}
+
+const costSamplingFallbackWarning = "bounded storage sampling is unavailable"
+
+func hasCostSamplingFallbackWarning(annos annotations.Annotations) bool {
+	for _, err := range annos.AsErrors() {
+		if strings.Contains(err.Error(), costSamplingFallbackWarning) {
+			return true
+		}
+	}
+	return false
+}
+
+func TestEstimateCostUsesCostStatsQueryable(t *testing.T) {
+	store := promqltest.LoadedStorage(t, `
+load 10s
+  metric{a="1"} 0+1x100
+  metric{a="2"} 0+1x100
+`)
+	t.Cleanup(func() { store.Close() })
+	ts := time.Unix(600, 0)
+	const expr = `rate(metric[5m])`
+
+	// Without any sampling, the estimator uses the supplied scrape interval and
+	// float-sized points. Measurements of a 30s interval and a point cost of 2
+	// must produce the same samples per series as a 30s scrape interval, doubled.
+	baseline, _, err := promql.EstimateCost(t.Context(), queryableOnly{store}, estimateTestParser, expr, ts, ts, 0, 5*time.Minute, time.Minute, 30*time.Second)
+	require.NoError(t, err)
+	require.Equal(t, int64(2), baseline.SeriesTouched)
+
+	var warnings annotations.Annotations
+	warnings.Add(errors.New("backend warning"))
+	q := &statsQueryable{
+		SampleAndChunkQueryable: store,
+		stats:                   storage.CostSamplingStats{IntervalMilliseconds: 30000, AveragePointCost: 2},
+		warnings:                warnings,
+	}
+	est, annos, err := promql.EstimateCost(t.Context(), q, estimateTestParser, expr, ts, ts, 0, 5*time.Minute, time.Minute, 10*time.Second)
+	require.NoError(t, err)
+	require.Equal(t, promql.CostEstimate{SeriesTouched: 2, SamplesRead: 2 * baseline.SamplesRead}, est)
+	require.False(t, hasCostSamplingFallbackWarning(annos))
+	require.Contains(t, annos, "backend warning")
+	require.False(t, q.localSamplerUsed, "CostStatsQueryable must take precedence over CostSamplingQueryable")
+
+	require.Len(t, q.calls, 1)
+	require.Equal(t, int64(300001), q.calls[0].mint, "range selectors are left-open")
+	require.Equal(t, int64(600000), q.calls[0].maxt)
+	require.False(t, q.calls[0].skipHistogramBuckets)
+	require.Len(t, q.calls[0].matchers, 1)
+	require.Equal(t, `__name__="metric"`, q.calls[0].matchers[0].String())
+}
+
+func TestEstimateCostCostStatsQueryableSkipsHistogramBuckets(t *testing.T) {
+	store := promqltest.LoadedStorage(t, `
+load 10s
+  nh {{schema:0 sum:5 count:4 buckets:[1 2 1]}}x10
+`)
+	t.Cleanup(func() { store.Close() })
+	ts := time.Unix(100, 0)
+	q := &statsQueryable{SampleAndChunkQueryable: store, stats: storage.CostSamplingStats{AveragePointCost: 1}}
+	_, _, err := promql.EstimateCost(t.Context(), q, estimateTestParser, `histogram_count(rate(nh[1m]))`, ts, ts, 0, 5*time.Minute, time.Minute, 10*time.Second)
+	require.NoError(t, err)
+	require.Len(t, q.calls, 1)
+	require.True(t, q.calls[0].skipHistogramBuckets)
+}
+
+func TestEstimateCostCostStatsQueryableFallbac
```

**File**: `storage/interface.go` (modified, +22/-0)
```diff
@@ -176,6 +176,28 @@ type CostSamplingQueryable interface {
 	CostSamplingQueryable() (SampleAndChunkQueryable, bool)
 }
 
+// CostSamplingStats holds measurements from bounded storage sampling.
+// They do not imply that any complete series was sampled.
+type CostSamplingStats struct {
+	// IntervalMilliseconds is the measured average interval between samples.
+	// Zero keeps the configured scrape interval.
+	IntervalMilliseconds float64
+	// AveragePointCost is the measured average cost of a point, in the sample
+	// units of promql.CostEstimate.SamplesRead. Zero means nothing was measured,
+	// so both the configured scrape interval and float-sized points are used.
+	AveragePointCost float64
+}
+
+// CostStatsQueryable optionally returns sampling measurements computed by the
+// storage itself, e.g. by remote backends that cannot cheaply expose chunks.
+// It takes precedence over CostSamplingQueryable. It is only detected on the
+// queryable passed to the estimator: wrappers such as the fanout storage do not
+// forward it. Implementations must bound their own work. Unsupported selectors
+// return ErrCostSamplingUnsupported; other errors fail the estimate.
+type CostStatsQueryable interface {
+	SampleQueryCost(ctx context.Context, mint, maxt int64, skipHistogramBuckets bool, matchers ...*labels.Matcher) (CostSamplingStats, annotations.Annotations, error)
+}
+
 // ChunkQuerier provides querying access over time series data of a fixed time range.
 type ChunkQuerier interface {
 	LabelQuerier
```

#### Recent Merged Pull Requests:
- **PR #20696** (2026-12-03): ci: run the repo sync directly on the runner (@ultrotter)
- **PR #20683** (2026-12-03): config: reject a zero remote write batch_send_deadline that makes shards spin (@superbrothers)
- **PR #20681** (2026-12-03): chore(deps): update ossf/scorecard-action action to v2.6.0 (@renovate[bot])
- **PR #20680** (2026-12-03): chore(deps): update actions/setup-go action to v7.1.0 (@renovate[bot])
- **PR #20679** (closed): chore(deps): update quay.io/prometheus/golang-builder docker digest to c80c2e4 (@renovate[bot])
- **PR #20677** (2026-12-03): Release 3.13.6 (@roidelapluie)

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

## X. Empirical Invariant Guard in tombstones.go

**RULE**:
When implementing operations in `tsdb/tombstones/tombstones.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in prometheus/prometheus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a84ec3ba`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tsdb/tombstones/tombstones.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	if len(b) < tombstonesHeaderSize+tombstonesCRCSize {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if len(b) < tombstonesHeaderSize {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a84ec3ba` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
