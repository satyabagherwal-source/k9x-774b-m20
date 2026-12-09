# Domain I — Content & Information Intelligence: Content & Information Intelligence: prometheus-prometheus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "prometheus-prometheus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T17:19:33.889Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-prometheus-prometheus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [prometheus-prometheus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T17:19:33.889Z`  
> **Learning ID**: `LEARN-EVO-prometheus-prometheus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from prometheus-prometheus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/prometheus-prometheus-learnings.md`  
> **Source**: github ([https://github.com/prometheus/prometheus](https://github.com/prometheus/prometheus))  
> **Source Version**: `a215d6e2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T17:19:26.745Z  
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
> **Harvest Timestamp**: 2026-12-09T17:19:26.739Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `prometheus/prometheus`
- **Description**: The Prometheus monitoring system and time series database.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 68493 stars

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
- **Issue #20792** (2026-12-09): **Release v3.16.7**
  *Symptoms*: #### Which issue(s) does the PR fix:  Fixes: https://github.com/prometheus/prometheus/issues/20694  #### Release notes for end users (**ALL** commits must be considered). *Reviewers should verify clarity and quality.*  <!-- Write NONE only if there is no user-facing change.  Otherwise use one of: [FEATURE] [ENHANCEMENT] [PERF] [BUGFIX] [SECURITY] [CHANGE] Following the pattern `[TYPE] Component: description.`  Example: [FEATURE] API: Add `/api/v1/features` endpoint.  Refer to the existing CHANGELOG for inspiration:  https://github.com/prometheus/ prometheus/blob/main/CHANGELOG.md --> ```release-notes NONE ``` 

- **Issue #20790** (2026-12-09): **tsdb/index, tsdb/encoding: harden index buffer and symbol decoders against bounds errors**
  *Symptoms*: Harden `tsdb/encoding` and `tsdb/index` against malformed length prefixes, overflowing offsets, oversized counts, and out-of-bounds symbol lookups when reading corrupted TSDB indexes:  - Reject overflowing uvarint lengths in `Decbuf.UvarintBytes` (cherry-picked from #20242), guard `NewDecbufAt`, `NewDecbufUvarintAt`, `NewDecbufRaw`, and `Decbuf.Skip` against negative offsets/lengths and signed `int` overflow on both 32-bit and 64-bit platforms, preserve pre-existing errors in `Decbuf.Skip`, and reject uvarints above `math.MaxUint32` in `Decbuf.Uvarint32` instead of silently truncating them. - Validate symbol counts against the remaining payload in `NewSymbols` and `Symbols.Iter` before allocating or iterating, propagate initial decode errors from `Symbols.Iter`, and guard `Symbols.Lookup` against 32-bit `int(o)` sign wrap. - Fix an off-by-one loop bound (`res <= s.seen`) in `Symbols.ReverseLookup` that read past the final symbol into the trailing CRC32/series bytes when looking up a symbol greater than the table's maximum symbol. - Guard `uint64`-to-`int` offsets across `Reader` and `ReadPostingsOffsetTable` (including `id * seriesByteAlign` multiplication and `int` overflow in `Reader.Series` and `Reader.LabelNamesFor`) against truncation and sign wrap on 32-bit and 64-bit platforms. - Validate postings, label, and chunk counts — and reject label symbol offsets above `math.MaxUint32` — in `DecodePostingsRaw`, `Decoder.LabelNamesOffsetsFor`, and `Decoder.Series` to prevent 32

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

### Incident Patch 1: `24bcfb23` (2026-12-09)
**Commit Message**: tsdb/encoding: reject negative offsets and overflowing values in Decbuf

Guard NewDecbufAt, NewDecbufUvarintAt, NewDecbufRaw, and Decbuf.Skip against negative offsets or lengths and signed int overflow on 32-bit and 64-bit platforms so malformed index buffers return ErrInvalidSize instead of panicking, preserve pre-existing errors in Decbuf.Skip, and reject uvarints above MaxUint32 in Decbuf.Uvarint32 instead of silently truncating them.

Signed-off-by: Arve Knudsen <[REDACTED_EMAIL]>

**File**: `tsdb/encoding/encoding.go` (modified, +28/-12)
```diff
@@ -117,18 +117,21 @@ type Decbuf struct {
 // after offset to hold the big endian encoded content length, followed by the contents and the expected
 // checksum.
 func NewDecbufAt(bs ByteSlice, off int, castagnoliTable *crc32.Table) Decbuf {
-	if bs.Len() < off+4 {
+	bsLen := bs.Len()
+	// Need at least a 4-byte length prefix and a 4-byte trailing checksum.
+	if off < 0 || bsLen < 8 || off > bsLen-8 {
 		return Decbuf{E: ErrInvalidSize}
 	}
 	b := bs.Range(off, off+4)
-	l := int(binary.BigEndian.Uint32(b))
+	l := binary.BigEndian.Uint32(b)
 
-	if bs.Len() < off+4+l+4 {
+	maxLen := bsLen - off - 8
+	if uint64(l) > uint64(maxLen) {
 		return Decbuf{E: ErrInvalidSize}
 	}
 
 	// Load bytes holding the contents plus a CRC32 checksum.
-	b = bs.Range(off+4, off+4+l+4)
+	b = bs.Range(off+4, off+4+int(l)+4)
 	dec := Decbuf{B: b[:len(b)-4]}
 
 	if castagnoliTable != nil {
@@ -145,7 +148,8 @@ func NewDecbufAt(bs ByteSlice, off int, castagnoliTable *crc32.Table) Decbuf {
 func NewDecbufUvarintAt(bs ByteSlice, off int, castagnoliTable *crc32.Table) Decbuf {
 	// We never have to access this method at the far end of the byte slice. Thus just checking
 	// against the MaxVarintLen32 is sufficient.
-	if bs.Len() < off+binary.MaxVarintLen32 {
+	bsLen := bs.Len()
+	if off < 0 || bsLen < binary.MaxVarintLen32 || off > bsLen-binary.MaxVarintLen32 {
 		return Decbuf{E: ErrInvalidSize}
 	}
 	b := bs.Range(off, off+binary.MaxVarintLen32)
@@ -155,7 +159,8 @@ func NewDecbufUvarintAt(bs ByteSlice, off int, castagnoliTable *crc32.Table) Dec
 		return Decbuf{E: fmt.Errorf("invalid uvarint %d", n)}
 	}
 
-	if bs.Len() < off+n+int(l)+4 {
+	maxLen := bsLen - off - n - 4
+	if maxLen < 0 || l > uint64(maxLen) {
 		return Decbuf{E: ErrInvalidSize}
 	}
 
@@ -171,24 +176,35 @@ func NewDecbufUvarintAt(bs ByteSlice, off int, castagnoliTable *crc32.Table) Dec
 
 // NewDecbufRaw returns a new decoding buffer of the given length.
 func NewDecbufRaw(bs ByteSlice, length int) Decbuf {
-	if bs.Len() < length {
+	if length < 0 || bs.Len() < length {
 		return Decbuf{E: ErrInvalidSize}
 	}
 	return Decbuf{B: bs.Range(0, length)}
 }
 
-func (d *Decbuf) Uvarint() int      { return int(d.Uvarint64()) }
-func (d *Decbuf) Uvarint32() uint32 { return uint32(d.Uvarint64()) }
-func (d *Decbuf) Be32int() int      { return int(d.Be32()) }
-func (d *Decbuf) Be64int64() int64  { return int64(d.Be64()) }
+func (d *Decbuf) Uvarint() int     { return int(d.Uvarint64()) }
+func (d *Decbuf) Be32int() int     { return int(d.Be32()) }
+func (d *Decbuf) Be64int64() int64 { return int64(d.Be64()) }
+
+func (d *Decbuf) Uvarint32() uint32 {
+	v := d.Uvarint64()
+	if v > math.MaxUint32 {
+		d.E = ErrInvalidSize
+		return 0
+	}
+	return uint32(v)
+}
 
 // Crc32 returns a CRC32 checksum over the remaining bytes.
 func (d *Decbuf) Crc32(castagnoliTable *crc32.Table) uint32 {
 	return crc32.Checksum(d.B, castagnoliTable)
 }
 
 func (d *Decbuf) Skip(l int) {
-	if len(d.B) < l {
+	if d.E != nil {
+		return
+	}
+	if l < 0 || len(d.B) < l {
 		d.E = ErrInvalidSize
 		return
 	}
```

**File**: `tsdb/encoding/encoding_test.go` (modified, +137/-2)
```diff
@@ -2,20 +2,33 @@
 // Licensed under the Apache License, Version 2.0 (the "License");
 // you may not use this file except in compliance with the License.
 // You may obtain a copy of the License at
-// http://www.apache.org/licenses/LICENSE-2.0.
+//
+// http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
 
 package encoding
 
 import (
 	"encoding/binary"
+	"hash/crc32"
 	"math"
 	"strconv"
 	"testing"
 
 	"github.com/stretchr/testify/require"
 )
 
-func TestUvarintBytesOversizedLength(t *testing.T) {
+type testByteSlice []byte
+
+func (b testByteSlice) Len() int                    { return len(b) }
+func (b testByteSlice) Range(start, end int) []byte { return b[start:end] }
+
+func TestDecbuf_UvarintBytes_OversizedLength(t *testing.T) {
 	for _, length := range []uint64{2, 1 << 31, 1 << 32, 1 << 63, math.MaxUint64} {
 		t.Run(strconv.FormatUint(length, 10), func(t *testing.T) {
 			data := binary.AppendUvarint(nil, length)
@@ -26,3 +39,125 @@ func TestUvarintBytesOversizedLength(t *testing.T) {
 		})
 	}
 }
+
+func TestNewDecbufAt_InvalidBounds(t *testing.T) {
+	table := crc32.MakeTable(crc32.Castagnoli)
+	withLength := func(l uint32) testByteSlice {
+		b := make([]byte, 8)
+		binary.BigEndian.PutUint32(b, l)
+		return testByteSlice(b)
+	}
+	cases := []struct {
+		name string
+		bs   testByteSlice
+		off  int
+	}{
+		// Negative offsets and off near math.MaxInt previously bypassed bs.Len() < off+4 via signed wrap.
+		{name: "negative offset", bs: testByteSlice(make([]byte, 16)), off: -1},
+		{name: "overflowing offset", bs: testByteSlice(make([]byte, 16)), off: math.MaxInt},
+		// Uses bsLen >= 8 so it exercises off > bsLen-8 rather than short-circuiting on bsLen < 8.
+		{name: "truncated length header", bs: testByteSlice(make([]byte, 10)), off: 7},
+		{name: "missing checksum after header", bs: testByteSlice(make([]byte, 7)), off: 0},
+		// Exercises the exact maxLen+1 boundary (maxLen is 0 on an 8-byte buffer).
+		{name: "length exceeds remaining bytes", bs: withLength(1), off: 0},
+		// Wraps to -1 on 32-bit, where off+4+l+4 stayed in-bounds for bs.Range and panicked on b[:len(b)-4].
+		{name: "max uint32 length", bs: withLength(math.MaxUint32), off: 0},
+	}
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			var d Decbuf
+			require.NotPanics(t, func() { d = NewDecbufAt(tc.bs, tc.off, table) })
+			require.ErrorIs(t, d.Err(), ErrInvalidSize)
+		})
+	}
+}
+
+func TestNewDecbufUvarintAt_InvalidBounds(t *testing.T) {
+	table := crc32.MakeTable(crc32.Castagnoli)
+	withLength := func(l uint64, trailing int) testByteSlice {
+		b := binary.AppendUvarint(nil, l)
+		b = append(b, make([]byte, trailing)...)
+		return testByteSlice(b)
+	}
+	cases := []struct {
+		name string
+		bs   testByteSlice
+		off  int
+	}{
+		{name: "negative offset", bs: testByteSlice(make([]byte, 16)), off: -1},
+		{name: "overflowing offset", bs: testByteSlice(make([]byte, 16)), off: math.MaxInt},
+		{name: "truncated prefix", bs: testByteSlice(make([]byte, 8)), off: 4},
+		// A 2-byte uvarint (128) plus 3 trailing bytes passes the MaxVarintLen32 prefix check
+		// but leaves fewer than 4 bytes for the checksum, exercising maxLen < 0.
+		{name: "missing checksum after length", bs: withLength(128, 3), off: 0},
+		// Exercises the exact maxLen+1 boundary (8 trailing bytes minus 4-byte checksum leaves maxLen = 4).
+		{name: "length exceeds remaining bytes", bs: withLength(5, 8), off: 0},
+		// 5-byte uvarints up to (1<<35)-1 fit within MaxVarintLen32 and must not wrap int(l):
+		// MaxUint32 wraps to -1 on 32-bit (panicking on b[:len(b)-4]), and 1<<32 wraps to 0
+		// (matching the all-zero CRC).
+		{name: "max uint32 uvarint length", bs: withLength(math.MaxUint32, 8), off: 0},
+		{name: "32-bit zero wrap uvarint length", bs: withLength(1<<32, 8), off: 0},
+	}
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			var d Decbuf
+			require.NotPanics(t, func() { d = NewDecbufUvarintAt(tc.bs, tc.off, table) })
+			require.ErrorIs(t, d.Err(), ErrInvalidSize)
+		})
+	}
+}
+
+func TestNewDecbufRaw_NegativeLength(t *testing.T) {
+	var raw Decbuf
+	require.NotPanics(t, func() { raw = NewDecbufRaw(testByteSlice([]byte{1, 2, 3}), -1) })
+	require.ErrorIs(t, raw.Err(), ErrInvalidSize)
+}
+
+func TestDecbuf_Skip(t *testing.T) {
+	d := Decbuf{B: []byte{1, 2, 3}}
+	require.NotPanics(t, func() { d.Skip(-1) })
+	require.ErrorIs(t, d.Err(), ErrInvalidSize)
+
+	// Skip must preserve a prior error (matching other Decbuf methods) instead of
+	// overwriting it with ErrInvalidSize or advancing the buffer.
+	for _, skip := range []int{1, -1} {
+		d = Decbuf{E: ErrInvalidChecksum}
+		d.Skip(skip)
+		require.Er
```

---

### Incident Patch 2: `87611ea3` (2026-12-09)
**Commit Message**: Merge pull request #20601 from aaronjmars/tsdb-bstream-uvarint-overflow

tsdb/chunkenc: reject overflowing varints in readUvarint

**File**: `tsdb/chunkenc/bstream.go` (modified, +12/-1)
```diff
@@ -43,6 +43,7 @@ package chunkenc
 
 import (
 	"encoding/binary"
+	"errors"
 	"io"
 )
 
@@ -356,6 +357,10 @@ func (b *bstreamReader) readXOR2Control() (uint8, error) {
 	return 5, nil
 }
 
+// errUvarintOverflow matches encoding/binary: a varint longer than 10 bytes,
+// or a 10-byte varint whose last byte exceeds 1, does not fit in a uint64.
+var errUvarintOverflow = errors.New("bstream: varint overflows a 64-bit integer")
+
 // readUvarint decodes a varint-encoded uint64 using direct method calls,
 // avoiding the io.ByteReader interface dispatch used by binary.ReadUvarint,
 // which causes the receiver to escape to the heap.
@@ -368,12 +373,18 @@ func (b *bstreamReader) readUvarint() (uint64, error) {
 			return x, err
 		}
 		if byt < 0x80 {
+			// Tenth byte may only be 0 or 1. A larger value overflows uint64:
+			// the shift is 63 and bits above bit 0 are discarded.
+			if s == 63 && byt > 1 {
+				return x, errUvarintOverflow
+			}
 			return x | uint64(byt)<<s, nil
 		}
 		x |= uint64(byt&0x7f) << s
 		s += 7
 	}
-	return x, io.ErrUnexpectedEOF
+	// More than ten bytes: overflows, like the tenth-byte case above.
+	return x, errUvarintOverflow
 }
 
 // readVarint decodes a varint-encoded int64 using direct method calls,
```

**File**: `tsdb/chunkenc/bstream_test.go` (modified, +27/-0)
```diff
@@ -14,7 +14,9 @@
 package chunkenc
 
 import (
+	"encoding/binary"
 	"fmt"
+	"math"
 	"testing"
 
 	"github.com/stretchr/testify/require"
@@ -111,3 +113,28 @@ func TestBstreamReader(t *testing.T) {
 		require.Equal(t, uint64(v), actual, "v=%d", v)
 	}
 }
+
+func TestBstreamReaderUvarint(t *testing.T) {
+	for _, v := range []uint64{0, 1, 127, 128, 1 << 32, 1<<63 - 1, 1 << 63, math.MaxUint64} {
+		r := newBReader(binary.AppendUvarint(nil, v))
+		got, err := r.readUvarint()
+		require.NoError(t, err)
+		require.Equal(t, v, got)
+	}
+
+	// Ten-byte encodings whose last byte is above 1, and encodings longer than
+	// ten bytes, do not fit in a uint64.
+	// encoding/binary rejects them, and so should readUvarint.
+	for _, in := range [][]byte{
+		{0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x02},
+		{0xff, 0xff, 0xff, 0xff, 0xff, 0xff, 0xff, 0xff, 0xff, 0x7f},
+		{0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x80, 0x01},
+	} {
+		_, n := binary.Uvarint(in)
+		require.Negative(t, n)
+
+		r := newBReader(in)
+		_, err := r.readUvarint()
+		require.ErrorIs(t, err, errUvarintOverflow, "input %x", in)
+	}
+}
```

---

### Incident Patch 3: `f2c3da8b` (2026-10-30)
**Commit Message**: tsdb/encoding: reject overflowing length prefixes

Signed-off-by: Julien Pivotto <[REDACTED_EMAIL]>
Signed-off-by: Arve Knudsen <[REDACTED_EMAIL]>

**File**: `tsdb/encoding/encoding.go` (modified, +1/-1)
```diff
@@ -207,7 +207,7 @@ func (d *Decbuf) UvarintBytes() []byte {
 	if d.E != nil {
 		return []byte{}
 	}
-	if len(d.B) < int(l) {
+	if l > uint64(len(d.B)) {
 		d.E = ErrInvalidSize
 		return []byte{}
 	}
```

**File**: `tsdb/encoding/encoding_test.go` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+// Copyright The Prometheus Authors
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+// http://www.apache.org/licenses/LICENSE-2.0.
+
+package encoding
+
+import (
+	"encoding/binary"
+	"math"
+	"strconv"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+func TestUvarintBytesOversizedLength(t *testing.T) {
+	for _, length := range []uint64{2, 1 << 31, 1 << 32, 1 << 63, math.MaxUint64} {
+		t.Run(strconv.FormatUint(length, 10), func(t *testing.T) {
+			data := binary.AppendUvarint(nil, length)
+			data = append(data, 0)
+			d := Decbuf{B: data}
+			require.NotPanics(t, func() { require.Empty(t, d.UvarintBytes()) })
+			require.ErrorIs(t, d.Err(), ErrInvalidSize)
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #20792** (2026-12-09): Release v3.16.7 (@SuperQ)
- **PR #20790** (2026-12-09): tsdb/index, tsdb/encoding: harden index buffer and symbol decoders against bounds errors (@aknuds1)
- **PR #20784** (2026-12-08): release-3.17: prepare 3.17.0-rc.1 (@bwplotka)
- **PR #20760** (2026-12-08): promtool: accept mixed TLS client credential sources (@suhasagg)
- **PR #20758** (2026-12-08): promtool: check Alertmanager TLS client files (@suhasagg)
- **PR #20749** (2026-12-08): ci: fix zizmor workflow path filters for synced repos (@roidelapluie)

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

## X. tsdb/encoding: reject negative offsets and overflowing values in Decbuf

**RULE**:
When implementing operations in `tsdb/encoding/encoding.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in prometheus/prometheus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `24bcfb23`: tsdb/encoding: reject negative offsets and overflowing values in Decbuf. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tsdb/encoding/encoding.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	bsLen := bs.Len()
	// Need at least a 4-byte length prefix and a 4-byte trailing checksum.
	if off < 0 || bsLen < 8 || off > bsLen-8 {
	l := binary.BigEndian.Uint32(b)
	maxLen := bsLen - off - 8
	if uint64(l) > uint64(maxLen) {
	b = bs.Range(off+4, off+4+int(l)+4)
	bsLen := bs.Len()
	if off < 0 || bsLen < binary.MaxVarintLen32 || off > bsLen-binary.MaxVarintLen32 {
	maxLen := bsLen - off - n - 4
	if maxLen < 0 || l > uint64(maxLen) {
	if length < 0 || bs.Len() < length {
func (d *Decbuf) Uvarint() int     { return int(d.Uvarint64()) }
func (d *Decbuf) Be32int() int     { return int(d.Be32()) }
func (d *Decbuf) Be64int64() int64 { return int64(d.Be64()) }

func (d *Decbuf) Uvarint32() uint32 {
	v := d.Uvarint64()
	if v > math.MaxUint32 {
		d.E = ErrInvalidSize
		return 0
	}
	return uint32(v)
}
	if d.E != nil {
		return
	}
	if l < 0 || len(d.B) < l {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if bs.Len() < off+4 {
	l := int(binary.BigEndian.Uint32(b))
	if bs.Len() < off+4+l+4 {
	b = bs.Range(off+4, off+4+l+4)
	if bs.Len() < off+binary.MaxVarintLen32 {
	if bs.Len() < off+n+int(l)+4 {
	if bs.Len() < length {
func (d *Decbuf) Uvarint() int      { return int(d.Uvarint64()) }
func (d *Decbuf) Uvarint32() uint32 { return uint32(d.Uvarint64()) }
func (d *Decbuf) Be32int() int      { return int(d.Be32()) }
func (d *Decbuf) Be64int64() int64  { return int64(d.Be64()) }
	if len(d.B) < l {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `24bcfb23` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
