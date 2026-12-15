# Domain I — Content & Information Intelligence: Content & Information Intelligence: prometheus-prometheus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "prometheus-prometheus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T07:26:51.972Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-prometheus-prometheus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [prometheus-prometheus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T07:26:51.972Z`  
> **Learning ID**: `LEARN-EVO-prometheus-prometheus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from prometheus-prometheus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/prometheus-prometheus-learnings.md`  
> **Source**: github ([https://github.com/prometheus/prometheus](https://github.com/prometheus/prometheus))  
> **Source Version**: `c7aa3888`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T07:26:45.895Z  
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
> **Harvest Timestamp**: 2026-12-15T07:26:45.688Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `prometheus/prometheus`
- **Description**: The Prometheus monitoring system and time series database.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 68377 stars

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
- **Issue #20863** (2026-12-14): **chore: Remove zizmor**
  *Symptoms*: I did a review of the codebase and issues and I don't think this tool is appropriate to be used by the Prometheus org at this time. * There is basically one maintainer that self-reviews most of what they put in. * The justifications for some of the policies are not well reasoned. * It produces a lot of false-positives.  <!--     - Please give your PR a title in the form "area: short description".  For example "tsdb: reduce disk usage by 95%"      - Please sign CNCF's Developer Certificate of Origin and sign-off your commits by adding the -s / --signoff flag to `git commit`. See https://github.com/apps/dco for more information.      - If the PR adds or changes a behaviour or fixes a bug of an exported API it would need a unit/e2e test.      - Where possible use only exported APIs for tests to simplify the review and make it as close as possible to an actual library usage.      - Performance improvements would need a benchmark test to prove it.      - All exposed objects should have a comment.      - All comments should start with a capital letter and end with a full stop.  -->  #### Which issue(s) does the PR fix: <!-- If it applies. Automatically closes linked issue when PR is merged. Usage: `Fixes #<issue number>`, or `Fixes (paste link of issue)`. More at https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword -->  #### Release notes for end users (**ALL** commits mus

- **Issue #20850** (2026-12-13): **promtool: return error instead of panicking on invalid --run regex**
  *Symptoms*: `RulesUnitTestResult` previously called `regexp.MustCompile` on the `--run` pattern(s) passed to `promtool test rules`. Passing an invalid regular expression (e.g. `--run='[invalid'`) caused `promtool` to panic with a stack trace instead of printing an error and exiting with `failureExitCode` (`1`).  This PR replaces `regexp.MustCompile` with `regexp.Compile`, prints the parse error to `stderr`, returns `failureExitCode`, and adds a regression test case to `TestRulesUnitTestRun`.  #### Which issue(s) does the PR fix: <!-- N/A (trivial CLI bugfix) -->  #### Release notes for end users (**ALL** commits must be considered). *Reviewers should verify clarity and quality.*  ```release-notes [BUGFIX] promtool: Return an error instead of panicking when `--run` is given an invalid regular expression in `promtool test rules`. ``` 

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

### Incident Patch 1: `2cca9365` (2026-12-14)
**Commit Message**: tsdb/index: harden V4 bounds/symbols, eliminate postings builder readback, and expand fuzzing (#20793)

* tsdb/index: enforce V4 symbol-group and series bounds and tighten spec

Reuse Writer.Version instead of a duplicate unexported field, isolate V4 Symbols.Lookup/ReverseLookup/Iter to sampled group boundaries with exact-consumption and ordering checks, enforce [Series, Postings) frame bounds in Reader.Series and Reader.LabelNamesFor, apply full-index TOC bounds in ReadPostingsOffsetTable, clarify page/directory contiguity and postings offset invariants in tsdb/docs/format/index.md, and cover 0-group directories and corruption cases.

* tsdb/index: eliminate V4 postings builder readback and reduce allocations

Reuse a page encoding buffer and preallocate entries in postingsTableBuilder, borrow page fence strings from the temporary postings-offset mmap to eliminate per-group Flush() and ReadAt syscalls, avoid copying the directory buffer on finish, scan V4 postings tables without per-entry byte-slice allocations, and store postingsPage descriptors contiguously with mmap-borrowed prefix/fence strings.

* tsdb/index: expand V4 multi-page fuzz targets and prefix-miss tests

Keep TestI

**File**: `tsdb/docs/format/index.md` (modified, +13/-6)
```diff
@@ -333,7 +333,11 @@ header CRC32C      <4b>
 
 The header CRC covers its preceding 24 bytes. The directory length includes
 its own trailing CRC. Between the header and directory are the value pages,
-in label-name and then label-value order. There is no whole-table uint32 length.
+in label-name and then label-value order, with no padding before the first page,
+between pages, or before the directory: page 0 starts immediately at
+`PostingsTable + 28`, and the directory starts immediately after the final page
+(or at `PostingsTable + 28` when there are zero groups). There is no whole-table
+uint32 length.
 
 Each page contains:
 
@@ -351,11 +355,14 @@ page CRC32C             <4b>
 
 The page CRC covers all preceding page bytes. The first value start is zero;
 starts are nondecreasing and the last equals the value byte length. Empty
-values are valid. Values must be strictly increasing. Each postings offset is
-the minimum plus the corresponding delta, without overflow, and must fall in
-the postings section. Page size must fit a uint32. Writers target 64 KiB with
-at most 32 entries; readers accept up to 128 entries per page. An oversized
-single value gets a dedicated page.
+values are valid. Values must be strictly increasing. The minimum postings
+offset must equal the page descriptor's first postings offset, so the first
+delta is zero. Each postings offset is the minimum plus the corresponding delta,
+without overflow, and must fall in the postings section. Postings frames do not
+overlap: for consecutive entries, `offset[i] + 8 + payloadLen[i] <= offset[i+1]`.
+Page size must fit a uint32. Writers target 64 KiB with at most 32 entries;
+readers accept up to 128 entries per page. An oversized single value gets a
+dedicated page.
 
 The directory is:
 
```

**File**: `tsdb/index/index.go` (modified, +183/-65)
```diff
@@ -138,8 +138,7 @@ type PostingsDecoder func(encoding.Decbuf) (int, Postings, error)
 // Writer implements the IndexWriter interface for the standard
 // serialization format.
 type Writer struct {
-	ctx     context.Context
-	version int
+	ctx context.Context
 
 	// For the main index file.
 	f *FileWriter
@@ -179,6 +178,8 @@ type Writer struct {
 
 	crc32 hash.Hash
 
+	// Version is the index format version written by this Writer.
+	// It must not be modified after the Writer is created.
 	Version int
 
 	postingsEncoder   PostingsEncoder
@@ -282,7 +283,7 @@ func NewWriterWithOptions(ctx context.Context, fn string, opts WriterOptions) (*
 
 	iw := &Writer{
 		ctx:     ctx,
-		version: version,
+		Version: version,
 		f:       f,
 		fP:      fP,
 		fPO:     fPO,
@@ -551,7 +552,7 @@ func (w *Writer) ensureStage(s indexWriterStage) error {
 func (w *Writer) writeMeta() error {
 	w.buf1.Reset()
 	w.buf1.PutBE32(MagicIndex)
-	w.buf1.PutByte(byte(w.version))
+	w.buf1.PutByte(byte(w.Version))
 
 	return w.write(w.buf1.Get())
 }
@@ -675,7 +676,7 @@ func (w *Writer) startSymbols() error {
 	// We are at w.toc.Symbols.
 	// Leave space for the length, and another 4 bytes for the number of symbols
 	// which will both be calculated later.
-	if w.version == FormatV4 {
+	if w.Version == FormatV4 {
 		w.symbolDirectory.PutBE32(symbolFactor)
 		return w.write(make([]byte, 12))
 	}
@@ -692,7 +693,7 @@ func (w *Writer) AddSymbol(sym string) error {
 	if uint64(w.numSymbols) >= math.MaxUint32 {
 		return errors.New("too many symbols")
 	}
-	if w.version == FormatV4 && w.numSymbols%symbolFactor == 0 {
+	if w.Version == FormatV4 && w.numSymbols%symbolFactor == 0 {
 		offset := w.f.pos - w.toc.Symbols
 		w.symbolDirectory.PutUvarint64(offset - w.lastSymbolOffset)
 		w.lastSymbolOffset = offset
@@ -707,18 +708,18 @@ func (w *Writer) AddSymbol(sym string) error {
 
 func (w *Writer) finishSymbols() error {
 	lengthSize := uint64(4)
-	if w.version == FormatV4 {
+	if w.Version == FormatV4 {
 		lengthSize = 8
 	}
 	symbolTableSize := w.f.pos - w.toc.Symbols - lengthSize
 	// Legacy symbol tables have a four-byte length and cannot exceed 2^32-1 bytes.
-	if w.version != FormatV4 && symbolTableSize > math.MaxUint32 {
+	if w.Version != FormatV4 && symbolTableSize > math.MaxUint32 {
 		return fmt.Errorf("%w: %d", ErrSymbolTableTooLarge, symbolTableSize)
 	}
 
 	// Write out the length and symbol count.
 	w.buf1.Reset()
-	if w.version == FormatV4 {
+	if w.Version == FormatV4 {
 		w.buf1.PutBE64(symbolTableSize)
 	} else {
 		w.buf1.PutBE32int(int(symbolTableSize))
@@ -734,7 +735,7 @@ func (w *Writer) finishSymbols() error {
 	if err := w.write([]byte("hash")); err != nil {
 		return err
 	}
-	if w.version == FormatV4 {
+	if w.Version == FormatV4 {
 		w.buf1.Reset()
 		w.buf1.PutBE32int(w.symbolDirectory.Len())
 		w.buf2.Reset()
@@ -761,7 +762,7 @@ func (w *Writer) finishSymbols() error {
 	}
 
 	// Load in the symbol table efficiently for the rest of the index writing.
-	w.symbols, err = NewSymbols(realByteSlice(w.symbolFile.Bytes()), w.version, int(w.toc.Symbols))
+	w.symbols, err = NewSymbols(realByteSlice(w.symbolFile.Bytes()), w.Version, int(w.toc.Symbols))
 	if err != nil {
 		return fmt.Errorf("read symbols: %w", err)
 	}
@@ -770,7 +771,7 @@ func (w *Writer) finishSymbols() error {
 
 // writePostingsOffsetTable writes the postings offset table.
 func (w *Writer) writePostingsOffsetTable() error {
-	if w.version == FormatV4 {
+	if w.Version == FormatV4 {
 		return w.writePagedPostingsOffsetTable()
 	}
 	// Ensure everything is in the temporary file.
@@ -1501,27 +1502,51 @@ func (s Symbols) bytes() []byte {
 	return s.bs.Range(0, s.bs.Len())
 }
 
-func (s Symbols) Lookup(o uint32) (string, error) {
-	d := encoding.Decbuf{
-		B: s.bytes(),
+func (s Symbols) groupRange(group int) (int, int) {
+	end := s.dataEnd
+	if group+1 < len(s.offsets) {
+		end = s.offsets[group+1]
 	}
+	return s.offsets[group], end
+}
 
+func (s Symbols) Lookup(o uint32) (string, error) {
 	if s.version == FormatV1 {
-		d.Skip(int(o))
-	} else {
-		if uint64(o) >= uint64(s.seen) {
-			return "", fmt.Errorf("unknown symbol offset %d", o)
+		d := encoding.Decbuf{
+			B: s.bytes(),
 		}
-		d.Skip(s.offsets[int(o/symbolFactor)])
-		// Walk until we find the one we want.
-		for i := o - (o / symbolFactor * symbolFactor); i > 0; i-- {
-			d.UvarintBytes()
+		d.Skip(int(o))
+		sym := d.UvarintStr()
+		if d.Err() != nil {
+			return "", d.Err()
 		}
+		return sym, nil
+	}
+	if uint64(o) >= uint64(s.seen) {
+		return "", fmt.Errorf("unknown symbol offset %d", o)
+	}
+	group := int(o / symbolFactor)
+	var d encoding.Decbuf
+	if s.version == FormatV4 {
+		// Isolate each V4 group to its sampled byte span so a malformed unsampled
+		// group cannot bleed into the next group.
+		start, end := s.groupRange(group)
+		d = encoding.Decbuf{B: s.bs.Range(start, end)}
+	} else {
+		d = encoding.Decbuf{B: s.bytes()}
+		d.Skip(s.offsets[group])
+	}
+	// Walk until we find the one we
```

**File**: `tsdb/index/postings_table.go` (modified, +78/-39)
```diff
@@ -37,10 +37,15 @@ type (
 		offset uint64
 	}
 	pageDescriptor struct {
-		offset, size, lastOffset uint64
-		postingsStart            uint64
-		count, lastLen           uint32
-	}
+		offset        uint64
+		postingsStart uint64
+		last          string
+		size          uint32
+		count         uint32
+	}
+	// postingsTableBuilder encodes grouped V4 postings pages and their directory.
+	// Callers must keep value strings passed to add immutable until finishGroup
+	// completes (satisfied by the open temporary postings-offset mmap).
 	postingsTableBuilder struct {
 		file                   *FileWriter
 		start                  uint64
@@ -55,19 +60,29 @@ type (
 		pages                  []pageDescriptor
 		groups                 uint32
 		directory              encoding.Encbuf
+		pageBuf                []byte
 	}
 )
 
 func newPostingsTableBuilder(f *FileWriter, limit int) (*postingsTableBuilder, error) {
 	if limit <= 0 || limit > maxPostingsPageEntries {
 		return nil, fmt.Errorf("postings page limit %d outside [1, %d]", limit, maxPostingsPageEntries)
 	}
-	b := &postingsTableBuilder{file: f, start: f.pos, pos: f.pos, limit: limit, target: postingsPageTargetBytes}
+	b := &postingsTableBuilder{
+		file:    f,
+		start:   f.pos,
+		pos:     f.pos,
+		limit:   limit,
+		target:  postingsPageTargetBytes,
+		entries: make([]pagedEntry, 0, limit),
+	}
+	// Reserve 4 bytes at the front of the directory for the group count patched in finish.
+	b.directory.PutBE32(0)
 	return b, b.write(make([]byte, pagedTableHeaderSize))
 }
 
-func (b *postingsTableBuilder) write(p []byte) error {
-	err := b.file.Write(p)
+func (b *postingsTableBuilder) write(bufs ...[]byte) error {
+	err := b.file.Write(bufs...)
 	b.pos = b.file.pos
 	return err
 }
@@ -130,11 +145,19 @@ func (b *postingsTableBuilder) flush() error {
 	if size > math.MaxUint32 || size > uint64(math.MaxInt) {
 		return encoding.ErrInvalidSize
 	}
-	payload := make([]byte, int(size))
+	var payload []byte
+	if size <= 2*uint64(b.target) {
+		b.pageBuf = slices.Grow(b.pageBuf[:0], int(size))[:int(size)]
+		payload = b.pageBuf
+	} else {
+		payload = make([]byte, int(size))
+	}
 	binary.BigEndian.PutUint32(payload, uint32(n))
 	binary.BigEndian.PutUint32(payload[4:], uint32(b.valueBytes))
 	binary.BigEndian.PutUint64(payload[8:], base)
 	payload[16] = byte(width)
+	// Reserved bytes must be explicitly zeroed when reusing b.pageBuf.
+	payload[17], payload[18], payload[19] = 0, 0, 0
 	at := 0
 	for i, e := range b.entries {
 		binary.BigEndian.PutUint32(payload[20+4*i:], uint32(at))
@@ -147,8 +170,13 @@ func (b *postingsTableBuilder) flush() error {
 	}
 	binary.BigEndian.PutUint32(payload[20+4*n:], uint32(at))
 	binary.BigEndian.PutUint32(payload[len(payload)-4:], crc32.Checksum(payload[:len(payload)-4], castagnoliTable))
-	last := b.entries[n-1].value
-	d := pageDescriptor{offset: b.pos, size: uint64(len(payload)), lastOffset: b.pos + uint64(header+at-len(last)), postingsStart: base, count: uint32(n), lastLen: uint32(len(last))}
+	d := pageDescriptor{
+		offset:        b.pos,
+		postingsStart: base,
+		last:          b.entries[n-1].value,
+		size:          uint32(len(payload)),
+		count:         uint32(n),
+	}
 	if err := b.write(payload); err != nil {
 		return err
 	}
@@ -167,29 +195,22 @@ func (b *postingsTableBuilder) finishGroup() error {
 	if len(b.pages) == 1 {
 		prefix = ""
 	}
-	if err := b.file.Flush(); err != nil {
-		return err
-	}
 	b.directory.PutUvarintStr(b.name)
 	b.directory.PutUvarintStr(prefix)
 	b.directory.PutBE32(uint32(len(b.pages)))
-	var suffix []byte
 	for _, p := range b.pages {
 		b.directory.PutBE64(p.offset)
-		b.directory.PutBE32(uint32(p.size))
+		b.directory.PutBE32(p.size)
 		b.directory.PutBE32(p.count)
 		b.directory.PutBE64(p.postingsStart)
 		if len(b.pages) > 1 {
-			suffix = slices.Grow(suffix[:0], int(p.lastLen)-len(prefix))[:int(p.lastLen)-len(prefix)]
-			if _, err := b.file.f.ReadAt(suffix, int64(p.lastOffset)+int64(len(prefix))); err != nil {
-				return err
-			}
-			b.directory.PutUvarintBytes(suffix)
+			b.directory.PutUvarintStr(p.last[len(prefix):])
 		} else {
 			b.directory.PutUvarintStr("")
 		}
 	}
 	b.groups++
+	clear(b.pages)
 	b.pages = b.pages[:0]
 	b.previous = ""
 	return nil
@@ -201,17 +222,17 @@ func (b *postingsTableBuilder) finish() error {
 			return err
 		}
 	}
-	var count [4]byte
-	binary.BigEndian.PutUint32(count[:], b.groups)
-	root := append(count[:], b.directory.B...)
-	root = binary.BigEndian.AppendUint32(root, crc32.Checksum(root, castagnoliTable))
+	binary.BigEndian.PutUint32(b.directory.B[:4], b.groups)
+	var crc [4]byte
+	binary.BigEndian.PutUint32(crc[:], crc32.Checksum(b.directory.B, castagnoliTable))
 	off := b.pos
-	if err := b.write(root); err != nil {
+	dirLen := uint64(len(b.directory.B)) + 4
+	if err := b.write(b.directory.B, crc[:]); err != nil {
 		return err
 	}
 	header := append([]byte{}, pagedTableMagic...)
 	header = binary.BigEndian.AppendUint64(header, off)
-	header = binary
```

**File**: `tsdb/index/postings_table_bench_test.go` (modified, +32/-1)
```diff
@@ -265,7 +265,8 @@ func BenchmarkV4PostingsPageSize(b *testing.B) {
 						pageQueries = make([]string, 0, len(pages))
 						firstMissingQueries = make([]string, 0, len(pages))
 						at := 0
-						for pi, page := range pages {
+						for pi := range pages {
+							page := &pages[pi]
 							require.Equal(b, limit, page.count)
 							for _, v := range []string{sortedValues[at], sortedValues[at+page.count-1]} {
 								var got labels.ScratchBuilder
@@ -431,3 +432,33 @@ func BenchmarkV4PostingsPageSize(b *testing.B) {
 		})
 	}
 }
+
+func BenchmarkReadPostingsOffsetTable(b *testing.B) {
+	for _, workload := range []string{"sequential", "urls"} {
+		b.Run("workload="+workload, func(b *testing.B) {
+			_, series := indexBenchmarkSeries(workload)
+			for _, version := range []int{FormatV2, FormatV4} {
+				b.Run("version="+strconv.Itoa(version), func(b *testing.B) {
+					data, err := os.ReadFile(writeFormatFixture(b, version, series))
+					require.NoError(b, err)
+					bs := realByteSlice(data)
+					toc, err := NewTOCFromByteSlice(bs)
+					require.NoError(b, err)
+					b.ReportAllocs()
+					for b.Loop() {
+						count := 0
+						if err := ReadPostingsOffsetTable(bs, toc.PostingsTable, func(_, _ []byte, _ uint64, _ int) error {
+							count++
+							return nil
+						}); err != nil {
+							b.Fatal(err)
+						}
+						if count == 0 {
+							b.Fatal("expected postings entries")
+						}
+					}
+				})
+			}
+		})
+	}
+}
```

**File**: `tsdb/index/postings_table_test.go` (modified, +297/-26)
```diff
@@ -66,7 +66,8 @@ func TestIndexV4(t *testing.T) {
 	for i := range 513 {
 		series = append(series, labels.FromStrings("__name__", "m", "instance", fmt.Sprintf("prefix-%06d", i), "zone", strconv.Itoa(i%7)))
 	}
-	series = append(series, labels.FromStrings("__name__", "m", "instance", "", "zero\x00", "\x00"), labels.FromStrings("__name__", "m", "instance", strings.Repeat("x", 100000), "unicode", "東京"))
+	// Keep "" and >64 KiB values on a separate label so "instance" retains a non-empty common prefix across pages.
+	series = append(series, labels.FromStrings("__name__", "m", "edge", "", "zero\x00", "\x00"), labels.FromStrings("__name__", "m", "edge", strings.Repeat("x", 100000), "unicode", "東京"))
 	for _, version := range []int{FormatV2, FormatV4} {
 		t.Run(strconv.Itoa(version), func(t *testing.T) {
 			path := writeFormatFixture(t, version, series)
@@ -76,7 +77,10 @@ func TestIndexV4(t *testing.T) {
 			require.Equal(t, version, r.Version())
 			names, err := r.LabelNames(ctx)
 			require.NoError(t, err)
-			require.Equal(t, []string{"__name__", "instance", "unicode", "zero\x00", "zone"}, names)
+			require.Equal(t, []string{"__name__", "edge", "instance", "unicode", "zero\x00", "zone"}, names)
+			if version == FormatV4 {
+				require.NotEmpty(t, r.paged.groups["instance"].prefix)
+			}
 			symbolSet := map[string]struct{}{}
 			for _, ls := range series {
 				ls.Range(func(l labels.Label) { symbolSet[l.Name] = struct{}{}; symbolSet[l.Value] = struct{}{} })
@@ -161,7 +165,7 @@ func TestIndexV4(t *testing.T) {
 					require.NoError(t, p.Err())
 					require.Positive(t, found)
 				}
-				for _, q := range []string{"!missing", "prefix-000128x", "zzzz"} {
+				for _, q := range []string{"!missing", "prefix-000128x", "prefix-000999", "zzzz"} {
 					p, err := r.Postings(ctx, name, q)
 					require.NoError(t, err)
 					require.False(t, p.Next())
@@ -230,18 +234,85 @@ func TestIndexV4(t *testing.T) {
 }
 
 func TestIndexV4Empty(t *testing.T) {
+	ctx := t.Context()
 	for _, version := range []int{FormatV2, FormatV4} {
 		path := writeFormatFixture(t, version, nil)
 		r, err := NewFileReader(path, DecodePostingsRaw)
 		require.NoError(t, err)
-		names, err := r.LabelNames(context.Background())
+		names, err := r.LabelNames(ctx)
 		require.NoError(t, err)
 		require.Empty(t, names)
 		it := r.Symbols()
 		require.False(t, it.Next())
 		require.NoError(t, it.Err())
 		require.NoError(t, r.Close())
 	}
+
+	// The V4 format allows an empty index to omit ("", "") and store zero directory groups.
+	t.Run("v4-zero-groups", func(t *testing.T) {
+		var buf encoding.Encbuf
+		buf.PutBE32(MagicIndex)
+		buf.PutByte(FormatV4)
+
+		symbolsOff := uint64(buf.Len())
+		buf.PutBE64(4) // Payload length: count only.
+		buf.PutBE32(0) // Symbol count.
+		buf.PutBE32(crc32.Checksum(buf.Get()[symbolsOff+8:], castagnoliTable))
+		symDirStart := buf.Len()
+		buf.PutBE32(4) // Sample directory payload length: interval only.
+		buf.PutBE32(symbolFactor)
+		buf.PutBE32(crc32.Checksum(buf.Get()[symDirStart+4:], castagnoliTable))
+
+		seriesOff := uint64(buf.Len())
+		postingsOff := seriesOff
+		postingsTableOff := postingsOff
+
+		dirOff := postingsTableOff + pagedTableHeaderSize
+		headerStart := buf.Len()
+		buf.PutString(pagedTableMagic)
+		buf.PutBE64(dirOff)
+		buf.PutBE64(8) // 4-byte zero group count + 4-byte CRC.
+		buf.PutBE32(crc32.Checksum(buf.Get()[headerStart:], castagnoliTable))
+
+		dirStart := buf.Len()
+		buf.PutBE32(0) // Zero label groups.
+		buf.PutBE32(crc32.Checksum(buf.Get()[dirStart:], castagnoliTable))
+
+		tocStart := buf.Len()
+		buf.PutBE64(symbolsOff)
+		buf.PutBE64(seriesOff)
+		buf.PutBE64(postingsOff)
+		buf.PutBE64(postingsTableOff)
+		buf.PutBE64(postingsOff)
+		buf.PutBE64(postingsTableOff)
+		buf.PutBE32(crc32.Checksum(buf.Get()[tocStart:], castagnoliTable))
+
+		raw := realByteSlice(buf.Get())
+		r, err := NewReader(raw, DecodePostingsRaw)
+		require.NoError(t, err)
+		t.Cleanup(func() { require.NoError(t, r.Close()) })
+
+		names, err := r.LabelNames(ctx)
+		require.NoError(t, err)
+		require.Empty(t, names)
+		vals, err := r.LabelValues(ctx, "a", nil)
+		require.NoError(t, err)
+		require.Empty(t, vals)
+		p, err := r.Postings(ctx, "", "")
+		require.NoError(t, err)
+		require.False(t, p.Next())
+		require.NoError(t, p.Err())
+		ranges, err := r.PostingsRanges()
+		require.NoError(t, err)
+		require.Empty(t, ranges)
+
+		entries := 0
+		require.NoError(t, ReadPostingsOffsetTable(raw, postingsTableOff, func(_, _ []byte, _ uint64, _ int) error {
+			entries++
+			return nil
+		}))
+		require.Zero(t, entries)
+	})
 }
 
 func TestIndexV4Corruption(t *testing.T) {
@@ -383,16 +454,25 @@ func TestIndexV4CustomPostingsDecoder(t *testing.T) {
 }
 
 func FuzzIndexV4Page(f *testing.F) {
-	path := writeFormatFixture(f, FormatV4, []labels.Labels{labels.FromStrings("x", "a"), labels.FromStrings("x", "b")})
+	// Use a 3-page prefixed fixture and fuzz the middle page so both lower and upper
+	// routing fences an
```

**File**: `tsdb/index/symbol_directory_test.go` (modified, +205/-3)
```diff
@@ -66,8 +66,18 @@ func TestIndexV4SymbolDirectory(t *testing.T) {
 				require.NoError(t, it.Err())
 				_, err = symbols.Lookup(uint32(count))
 				require.EqualError(t, err, fmt.Sprintf("unknown symbol offset %d", count))
-				_, err = symbols.ReverseLookup("missing")
-				require.Error(t, err)
+				_, err = symbols.Lookup(1 << 31)
+				require.EqualError(t, err, fmt.Sprintf("unknown symbol offset %d", uint32(1<<31)))
+				// Missing keys before the first symbol, between symbols, and after the last
+				// symbol must report unknown symbol rather than ErrInvalidSize.
+				for _, missing := range []string{"", "00000000a", "missing"} {
+					_, err = symbols.ReverseLookup(missing)
+					if count == 0 {
+						require.EqualError(t, err, fmt.Sprintf("unknown symbol %q - no symbols", missing))
+					} else {
+						require.EqualError(t, err, fmt.Sprintf("unknown symbol %q", missing))
+					}
+				}
 				r, err := NewReader(realByteSlice(data), DecodePostingsRaw)
 				require.NoError(t, err)
 				require.NoError(t, r.Close())
@@ -118,6 +128,196 @@ func TestIndexV4SymbolDirectoryCorruption(t *testing.T) {
 	require.Error(t, err)
 }
 
+func TestIndexV4SymbolDirectory_UnsampledGroupCorruption(t *testing.T) {
+	writeCustom := func(t *testing.T, syms []string) ([]byte, *TOC) {
+		t.Helper()
+		path := filepath.Join(t.TempDir(), "index")
+		w, err := NewWriterWithOptions(t.Context(), path, WriterOptions{FormatVersion: FormatV4})
+		require.NoError(t, err)
+		for _, sym := range syms {
+			require.NoError(t, w.AddSymbol(sym))
+		}
+		require.NoError(t, w.Close())
+		data, err := os.ReadFile(path)
+		require.NoError(t, err)
+		toc, err := NewTOCFromByteSlice(realByteSlice(data))
+		require.NoError(t, err)
+		return data, toc
+	}
+	recomputePayloadCRC := func(b []byte, toc *TOC) {
+		payloadLen := binary.BigEndian.Uint64(b[toc.Symbols:])
+		crcPos := int(toc.Symbols) + 8 + int(payloadLen)
+		binary.BigEndian.PutUint32(b[crcPos:], crc32.Checksum(b[toc.Symbols+8:crcPos], castagnoliTable))
+	}
+
+	// Build 64 fixed-width symbols (7 bytes each: 1-byte length + 6 chars) so group 0
+	// occupies [toc.Symbols+12, toc.Symbols+12+32*7) with symbol 0 < "b!" < symbol 32.
+	baseSyms := make([]string, 64)
+	for i := range 32 {
+		baseSyms[i] = fmt.Sprintf("a%05d", i)
+	}
+	for i := 32; i < 64; i++ {
+		baseSyms[i] = fmt.Sprintf("z%05d", i)
+	}
+	data, toc := writeCustom(t, baseSyms)
+	g0Sym1 := int(toc.Symbols) + 12 + 7
+	g1Start := int(toc.Symbols) + 12 + 32*7
+
+	t.Run("short-group-no-bleed", func(t *testing.T) {
+		// Replace group 0's remaining 31 symbols (217 bytes) with one 215-byte string
+		// (2-byte uvarint length + 215 bytes = 217 bytes) under a valid payload CRC.
+		bad := slices.Clone(data)
+		n := binary.PutUvarint(bad[g0Sym1:], 215)
+		require.Equal(t, 2, n)
+		copy(bad[g0Sym1+2:g1Start], "a00001"+strings.Repeat("x", 209))
+		recomputePayloadCRC(bad, toc)
+
+		s, err := NewSymbols(realByteSlice(bad), FormatV4, int(toc.Symbols))
+		require.NoError(t, err)
+		_, err = s.Lookup(5)
+		require.ErrorIs(t, err, encoding.ErrInvalidSize)
+		_, err = s.ReverseLookup("a00020")
+		require.ErrorIs(t, err, encoding.ErrInvalidSize)
+		it := s.Iter()
+		for it.Next() {
+		}
+		require.EqualError(t, it.Err(), "invalid symbol count")
+	})
+
+	t.Run("extra-entries-in-group", func(t *testing.T) {
+		// Pack 54 sorted short symbols into the 217 bytes of group 0's symbols 1..31
+		// (53 4-byte entries + 1 5-byte entry = 217 bytes), all strictly between a00000 and z00032.
+		bad := slices.Clone(data)
+		p := g0Sym1
+		for k := range 53 {
+			bad[p] = 3
+			bad[p+1] = 'b'
+			bad[p+2] = '!'
+			bad[p+3] = byte('!' + k)
+			p += 4
+		}
+		copy(bad[p:g1Start], []byte{4, 'b', '!', '~', 'a'})
+		recomputePayloadCRC(bad, toc)
+
+		s, err := NewSymbols(realByteSlice(bad), FormatV4, int(toc.Symbols))
+		require.NoError(t, err)
+		_, err = s.Lookup(31)
+		require.EqualError(t, err, "invalid symbol count")
+		_, err = s.ReverseLookup("m")
+		require.EqualError(t, err, "invalid symbol count")
+		// A hit on the last expected symbol must also reject trailing entries.
+		_, err = s.ReverseLookup("b!?")
+		require.EqualError(t, err, "invalid symbol count")
+		it := s.Iter()
+		for it.Next() {
+		}
+		require.EqualError(t, it.Err(), "invalid symbol count")
+	})
+
+	t.Run("uneven-group-boundaries", func(t *testing.T) {
+		for _, tc := range []struct {
+			name   string
+			groups []int
+			want32 string
+		}{
+			{name: "long-first-group", groups: []int{33, 31, 32}, want32: "a00033"},
+			{name: "short-first-group", groups: []int{31, 33, 32}, want32: "a00031"},
+			{name: "short-first-group-by-4", groups: []int{28, 36, 32}, want32: "a00028"},
+		} {
+			t.Run(tc.name, func(t *testing.T) {
+				// Split 96 fixed-width symbols across the three sampled spans. The
+				// sampled first symbols stay sorted and the final group still ends at
+				// the payload boundary, so open succeeds with only intermediate group
+				// counts wrong.
+				const width = 7
+	
```

**File**: `tsdb/index/testdata/fuzz/FuzzIndexV4Directory/8d2986928980e6dc` (removed, +0/-2)
```diff
@@ -1,2 +0,0 @@
-go test fuzz v1
-[]byte("\x00\x00\x00\x02\x97\x97\x97\x97\x97\x97\xfbҡ\x01")
```

#### Recent Merged Pull Requests:
- **PR #20863** (2026-12-14): chore: Remove zizmor (@SuperQ)
- **PR #20850** (closed): promtool: return error instead of panicking on invalid --run regex (@nishant-devv)
- **PR #20819** (2026-12-14): storage/remote: support gzip and zstd compression for RW2 receiver (rc.7) (@bwplotka)
- **PR #20817** (2026-12-11): chore(deps): update module golang.org/x/net to v0.64.0 [security] (@renovate[bot])
- **PR #20810** (2026-12-11): release-3.17: prepare 3.17.0 (@bwplotka)
- **PR #20804** (2026-12-10): promql/parser: round duration literals to whole milliseconds (@roidelapluie)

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

## X. tsdb/index: harden V4 bounds/symbols, eliminate postings builder readback, and e

**RULE**:
When implementing operations in `tsdb/docs/format/index.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in prometheus/prometheus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2cca9365`: tsdb/index: harden V4 bounds/symbols, eliminate postings builder readback, and expand fuzzing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tsdb/docs/format/index.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
in label-name and then label-value order, with no padding before the first page,
between pages, or before the directory: page 0 starts immediately at
`PostingsTable + 28`, and the directory starts immediately after the final page
(or at `PostingsTable + 28` when there are zero groups). There is no whole-table
uint32 length.
values are valid. Values must be strictly increasing. The minimum postings
offset must equal the page descriptor's first postings offset, so the first
delta is zero. Each postings offset is the minimum plus the corresponding delta,
without overflow, and must fall in the postings section. Postings frames do not
overlap: for consecutive entries, `offset[i] + 8 + payloadLen[i] <= offset[i+1]`.
Page size must fit a uint32. Writers target 64 KiB with at most 32 entries;
readers accept up to 128 entries per page. An oversized single value gets a
dedicated page.
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
in label-name and then label-value order. There is no whole-table uint32 length.
values are valid. Values must be strictly increasing. Each postings offset is
the minimum plus the corresponding delta, without overflow, and must fall in
the postings section. Page size must fit a uint32. Writers target 64 KiB with
at most 32 entries; readers accept up to 128 entries per page. An oversized
single value gets a dedicated page.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2cca9365` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
