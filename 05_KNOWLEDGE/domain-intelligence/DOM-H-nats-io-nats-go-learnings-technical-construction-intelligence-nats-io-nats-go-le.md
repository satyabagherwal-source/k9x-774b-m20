# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nats-io-nats.go-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nats-io-nats.go-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T15:48:16.532Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nats-io-nats.go-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io-nats.go-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T15:48:16.532Z`  
> **Learning ID**: `LEARN-EVO-nats-io-nats.go-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nats-io-nats.go-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nats-io-nats.go-learnings.md`  
> **Source**: github ([https://github.com/nats-io/nats.go](https://github.com/nats-io/nats.go))  
> **Source Version**: `f2242ec2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T15:48:08.445Z  
> **Learning ID**: `learn-github-nats-io-nats-go`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): nats-io/nats.go

> **Canonical Artifact**: `07_PROJECT_LEARNING/nats-io-nats.go-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/nats-io/nats.go](https://github.com/nats-io/nats.go))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T15:48:08.438Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nats-io/nats.go`
- **Description**: Golang client for NATS, the cloud native messaging system.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 6823 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `micro/conn_hooks.go`
```
// Copyright 2026 The NATS Authors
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

package micro

import (
	"slices"
	"sync"

	"github.com/nats-io/nats.go"
)

// connHooks holds the services added on a connection and the connection's
// handlers that were set before the first of them was added.
type connHooks struct {
	services   []*service
	prevClosed nats.ConnHandler
	prevErr    nats.ErrHandler
}

var hooks = struct {
	sync.Mutex
	conns map[*nats.Conn]*connHooks
}{conns: make(map[*nats.Conn]*connHooks)}

// registerService adds s to its connection's hooks. The first service on a
// connection installs the connection's closed and error handlers.
func registerService(s *service) {
	hooks.Lock()
	defer hooks.Unlock()
	h, ok := hooks.conns[s.nc]
	if !ok {
		h = &connHooks{
			prevClosed: s.nc.ClosedHandler(),
			prevErr:    s.nc.ErrorHandler(),
		}
		hooks.conns[s.nc] = h
		s.nc.SetClosedHandler(func(c *nats.Conn) {
			h.connClosed(c)
		})
		s.nc.SetErrorHandler(func(c *nats.Conn, sub *nats.Subscription, err error) {
			h.asyncErr(c, sub, err)
		})
	}
	h.services = append(h.services, s)
}

// unregisterService removes s from its connection's hooks. The last service
// on a connection restores the connection's previous handlers.
func unregisterService(s *service) {
	hooks.Lock()
	defer hooks.Unlock()
	h, ok := hooks.conns[s.nc]
	if !ok {
		return
	}
	h.services = slices.DeleteFunc(h.services, func(other *service) bool {
		return other == s
	})
	if len(h.services) > 0 {
		return
	}
	delete(hooks.conns, s.nc)
	if !s.nc.IsClosed() {
		s.nc.SetClosedHandler(h.prevClosed)
		s.nc.SetErrorHandler(h.prevErr)
	}
}

func (h *connHooks) connClosed(c *nats.Conn) {
	hooks.Lock()
	services := h.services
	h.services = nil
	if hooks.conns[c] == h {
		delete(hooks.conns, c)
	}
	hooks.Unlock()
	for _, s := range services {
		s.Stop()
	}
	if h.prevClosed != nil {
		h.prevClosed(c)
	}
}

func (h *connHooks) asyncErr(c *nats.Conn, sub *nats.Subscription, err error) {
	hooks.Lock()
	services := slices.Clone(h.services)
	hooks.Unlock()
	for _, s := range services {
		s.handleAsyncErr(sub, err)
	}
	if h.prevErr != nil {
		h.prevErr(c, sub, err)
	}
}

```

### Core Architecture Module: `util/tls.go`
```
// Copyright 2017-2022 The NATS Authors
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

package util

import "crypto/tls"

// CloneTLSConfig returns a copy of c.
func CloneTLSConfig(c *tls.Config) *tls.Config {
	if c == nil {
		return &tls.Config{}
	}

	return c.Clone()
}

```

### Core Architecture Module: `bench/bench.go`
```
// Copyright 2016-2023 The NATS Authors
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

package bench

import (
	"bytes"
	"encoding/csv"
	"fmt"
	"log"
	"math"
	"strconv"
	"time"

	"github.com/nats-io/nats.go"
	"github.com/nats-io/nuid"
)

// A Sample for a particular client
type Sample struct {
	JobMsgCnt int
	MsgCnt    uint64
	MsgBytes  uint64
	IOBytes   uint64
	Start     time.Time
	End       time.Time
}

// SampleGroup for a number of samples, the group is a Sample itself aggregating the values the Samples
type SampleGroup struct {
	Sample
	Samples []*Sample
}

// Benchmark to hold the various Samples organized by publishers and subscribers
type Benchmark struct {
	Sample
	Name       string
	RunID      string
	Pubs       *SampleGroup
	Subs       *SampleGroup
	subChannel chan *Sample
	pubChannel chan *Sample
}

// NewBenchmark initializes a Benchmark. After creating a bench call AddSubSample/AddPubSample.
// When done collecting samples, call EndBenchmark
func NewBenchmark(name string, subCnt, pubCnt int) *Benchmark {
	bm := Benchmark{Name: name, RunID: nuid.Next()}
	bm.Subs = NewSampleGroup()
	bm.Pubs = NewSampleGroup()
	bm.subChannel = make(chan *Sample, subCnt)
	bm.pubChannel = make(chan *Sample, pubCnt)
	return &bm
}

// Close organizes collected Samples and calculates aggregates. After Close(), no more samples can be added.
func (bm *Benchmark) Close() {
	close(bm.subChannel)
	close(bm.pubChannel)

	for s := range bm.subChannel {
		bm.Subs.AddSample(s)
	}
	for s := range bm.pubChannel {
		bm.Pubs.AddSample(s)
	}

	if bm.Subs.HasSamples() {
		bm.Start = bm.Subs.Start
		bm.End = bm.Subs.End
	} else {
		bm.Start = bm.Pubs.Start
		bm.End = bm.Pubs.End
	}

	if bm.Subs.HasSamples() && bm.Pubs.HasSamples() {
		if bm.Start.After(bm.Subs.Start) {
			bm.Start = bm.Subs.Start
		}
		if bm.Start.After(bm.Pubs.Start) {
			bm.Start = bm.Pubs.Start
		}

		if bm.End.Before(bm.Subs.End) {
			bm.End = bm.Subs.End
		}
		if bm.End.Before(bm.Pubs.End) {
			bm.End = bm.Pubs.End
		}
	}

	bm.MsgBytes = bm.Pubs.MsgBytes + bm.Subs.MsgBytes
	bm.IOBytes = bm.Pubs.IOBytes + bm.Subs.IOBytes
	bm.MsgCnt = bm.Pubs.MsgCnt + bm.Subs.MsgCnt
	bm.JobMsgCnt = bm.Pubs.JobMsgCnt + bm.Subs.JobMsgCnt
}

// AddSubSample to the benchmark
func (bm *Benchmark) AddSubSample(s *Sample) {
	bm.subChannel <- s
}

// AddPubSample to the benchmark
func (bm *Benchmark) AddPubSample(s *Sample) {
	bm.pubChannel <- s
}

// CSV generates a csv report of all the samples collected
func (bm *Benchmark) CSV() string {
	var buffer bytes.Buffer
	writer := csv.NewWriter(&buffer)
	headers := []string{"#RunID", "ClientID", "MsgCount", "MsgBytes", "MsgsPerSec", "BytesPerSec", "DurationSecs"}
	if err := writer.Write(headers); err != nil {
		log.Fatalf("Error while serializing headers %q: %v", headers, err)
	}
	groups := []*SampleGroup{bm.Subs, bm.Pubs}
	pre := "S"
	for i, g := range groups {
		if i == 1 {
			pre = "P"
		}
		for j, c := range g.Samples {
			r := []string{bm.RunID, fmt.Sprintf("%s%d", pre, j), fmt.Sprintf("%d", c.MsgCnt), fmt.Sprintf("%d", c.MsgBytes), fmt.Sprintf("%d", c.Rate()), fmt.Sprintf("%f", c.Throughput()), fmt.Sprintf("%f", c.Duration().Seconds())}
			if err := writer.Write(r); err != nil {
				log.Fatalf("Error while serializing %v: %v", c, err)
			}
		}
	}

	writer.Flush()
	return buffer.String()
}

// NewSample creates a new Sample initialized to the provided values. The nats.Conn information captured
func NewSample(jobCount int, msgSize int, start, end time.Time, nc *nats.Conn) *Sample {
	s := Sample{JobMsgCnt: jobCount, Start: start, End: end}
	s.MsgBytes = uint64(msgSize * jobCount)
	s.MsgCnt = nc.OutMsgs + nc.InMsgs
	s.IOBytes = nc.OutBytes + nc.InBytes
	return &s
}

// Throughput of bytes per second
func (s *Sample) Throughput() float64 {
	return float64(s.MsgBytes) / s.Duration().Seconds()
}

// Rate of messages in the job per second
func (s *Sample) Rate() int64 {
	return int64(float64(s.JobMsgCnt) / s.Duration().Seconds())
}

func (s *Sample) String() string {
	rate := commaFormat(s.Rate())
	throughput := HumanBytes(s.Throughput(), false)
	return fmt.Sprintf("%s msgs/sec ~ %s/sec", rate, throughput)
}

// Duration that the sample was active
func (s *Sample) Duration() time.Duration {
	return s.End.Sub(s.Start)
}

// Seconds that the sample or samples were active
func (s *Sample) Seconds() float64 {
	return s.Duration().Seconds()
}

// NewSampleGroup initializer
func NewSampleGroup() *SampleGroup {
	s := new(SampleGroup)
	s.Samples = make([]*Sample, 0)
	return s
}

// Statistics information of the sample group (min, average, max and standard deviation)
func (sg *SampleGroup) Statistics() string {
	return fmt.Sprintf("min %s | avg %s | max %s | stddev %s msgs", commaFormat(sg.MinRate()), commaFormat(sg.AvgRate()), commaFormat(sg.MaxRate()), commaFormat(int64(sg.StdDev())))
}

// MinRate returns the smallest message rate in the SampleGroup
func (sg *SampleGroup) MinRate() int64 {
	m := int64(0)
	for i, s := range sg.Samples {
		if i == 0 {
			m = s.Rate()
		}
		m = min(m, s.Rate())
	}
	return m
}

// MaxRate returns the largest message rate in the SampleGroup
func (sg *SampleGroup) MaxRate() int64 {
	m := int64(0)
	for i, s := range sg.Samples {
		if i == 0 {
			m = s.Rate()
		}
		m = max(m, s.Rate())
	}
	return m
}

// AvgRate returns the average of all the message rates in the SampleGroup
func (sg *SampleGroup) AvgRate() int64 {
	if !sg.HasSamples() {
		return 0
	}
	sum := uint64(0)
	for _, s := range sg.Samples {
		sum += uint64(s.Rate())
	}
	return int64(sum / uint64(len(sg.Samples)))
}

// StdDev returns the standard deviation the message rates in the SampleGroup
func (sg *SampleGroup) StdDev() float64 {
	if !sg.HasSamples() {
		return 0
	}
	avg := float64(sg.AvgRate())
	sum := float64(0)
	for _, c := range sg.Samples {
		sum += math.Pow(float64(c.Rate())-avg, 2)
	}
	variance := sum / float64(len(sg.Samples))
	return math.Sqrt(variance)
}

// AddSample adds a Sample to the SampleGroup. After adding a Sample it shouldn't be modified.
func (sg *SampleGroup) AddSample(e *Sample) {
	sg.Samples = append(sg.Samples, e)

	if len(sg.Samples) == 1 {
		sg.Start = e.Start
		sg.End = e.End
	}
	sg.IOBytes += e.IOBytes
	sg.JobMsgCnt += e.JobMsgCnt
	sg.MsgCnt += e.MsgCnt
	sg.MsgBytes += e.MsgBytes

	if e.Start.Before(sg.Start) {
		sg.Start = e.Start
	}

	if e.End.After(sg.End) {
		sg.End = e.End
	}
}

// HasSamples returns true if the group has samples
func (sg *SampleGroup) HasSamples() bool {
	return len(sg.Samples) > 0
}

// Report returns a human readable report of the samples taken in the Benchmark
func (bm *Benchmark) Report() string {
	var buffer bytes.Buffer

	indent := ""
	if !bm.Pubs.HasSamples() && !bm.Subs.HasSamples() {
		return "No publisher or subscribers. Nothing to report."
	}

	if bm.Pubs.HasSamples() && bm.Subs.HasSamples() {
		buffer.WriteString(fmt.Sprintf("%s Pub/Sub stats: %s\n", bm.Name, bm))
		indent += " "
	}
	if bm.Pubs.HasSamples() {
		buffer.WriteString(fmt.Sprintf("%sPub stats: %s\n", indent, bm.Pubs))
		if len(bm.Pubs.Samples) > 1 {
			for i, stat := range bm.Pubs.Samples {
				buffer.WriteString(fmt.Sprintf("%s [%d] %v (%d msgs)\n", indent, i+1, stat, stat.JobMsgCnt))
			}
			buffer.WriteString(fmt.Sprintf("%s %s\n", indent, bm.Pubs.Statistics()))
		}
	}

	if bm.Subs.HasSamples() {
		buffer.WriteString(fmt.Sprintf("%sSub stats: %s\n", indent, bm.Subs))
		if len(bm.Subs.Samples) > 1 {
			for i, stat := range bm.Subs.Samples {
				buffer.WriteString(fmt.Sprintf("%s [%d] %v (%d msgs)\n", indent, i+1, stat, stat.JobMsgCnt))
			}
			buffer.WriteString(fmt.Sprintf("%s %s\n", indent, bm.Subs.Statistics()))
		}
	}
	return buffer.String()
}

func commaFormat(n int64) string {
	in := strconv.FormatInt(n, 10)
	out := make([]byte, len(in)+(len(in)-2+int(in[0]/'0'))/3)
	if in[0] == '-' {
		in, out[0] = in[1:], '-'
	}
	for i, j, k := len(in)-1, len(out)-1, 0; ; i, j = i-1, j-1 {
		out[j] = in[i]
		if i == 0 {
			return string(out)
		}
		if k++; k == 3 {
			j, k = j-1, 0
			out[j] = ','
		}
	}
}

// HumanBytes formats bytes as a human readable string
func HumanBytes(bytes float64, si bool) string {
	var base = 1024
	pre := []string{"K", "M", "G", "T", "P", "E"}
	var post = "B"
	if si {
		base = 1000
		pre = []string{"k", "M", "G", "T", "P", "E"}
		post = "iB"
	}
	if bytes < float64(base) {
		return fmt.Sprintf("%.2f B", bytes)
	}
	exp := int(math.Log(bytes) / math.Log(float64(base)))
	index := exp - 1
	units := pre[index] + post
	return fmt.Sprintf("%.2f %s", bytes/math.Pow(float64(base), float64(exp)), units)
}

// MsgsPerClient divides the number of messages by the number of clients and tries to distribute them as evenly as possible
func MsgsPerClient(numMsgs, numClients int) []int {
	var counts []int
	if numClients == 0 || numMsgs == 0 {
		return counts
	}
	counts = make([]int, numClients)
	mc := numMsgs / numClients
	for i := 0; i < numClients; i++ {
		counts[i] = mc
	}
	extra := numMsgs % numClients
	for i := 0; i < extra; i++ {
		counts[i]++
	}
	return counts
}

```

### Core Architecture Module: `context.go`
```
// Copyright 2016-2023 The NATS Authors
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

package nats

import (
	"context"
	"reflect"
)

// RequestMsgWithContext takes a context, a subject and payload
// in bytes and request expecting a single response.
func (nc *Conn) RequestMsgWithContext(ctx context.Context, msg *Msg) (*Msg, error) {
	if msg == nil {
		return nil, ErrInvalidMsg
	}
	hdr, err := msg.headerBytes()
	if err != nil {
		return nil, err
	}
	return nc.requestWithContext(ctx, msg.Subject, hdr, msg.Data)
}

// RequestWithContext takes a context, a subject and payload
// in bytes and request expecting a single response.
func (nc *Conn) RequestWithContext(ctx context.Context, subj string, data []byte) (*Msg, error) {
	return nc.requestWithContext(ctx, subj, nil, data)
}

func (nc *Conn) requestWithContext(ctx context.Context, subj string, hdr, data []byte) (*Msg, error) {
	if ctx == nil {
		return nil, ErrInvalidContext
	}
	if nc == nil {
		return nil, ErrInvalidConnection
	}
	// Check whether the context is done already before making
	// the request.
	if ctx.Err() != nil {
		return nil, ctx.Err()
	}

	var m *Msg
	var err error

	// If user wants the old style.
	if nc.useOldRequestStyle() {
		m, err = nc.oldRequestWithContext(ctx, subj, hdr, data)
	} else {
		mch, token, err := nc.createNewRequestAndSend(subj, hdr, data)
		if err != nil {
			return nil, err
		}

		var ok bool

		select {
		case m, ok = <-mch:
			if !ok {
				if nc.IsClosed() {
					return nil, ErrConnectionClosed
				}
				return nil, ErrDisconnected
			}
		case <-ctx.Done():
			nc.mu.Lock()
			delete(nc.respMap, token)
			nc.mu.Unlock()
			return nil, ctx.Err()
		}
	}
	// Check for no responder status.
	if err == nil && len(m.Data) == 0 && m.Header.Get(statusHdr) == noResponders {
		m, err = nil, ErrNoResponders
	}
	return m, err
}

// oldRequestWithContext utilizes inbox and subscription per request.
func (nc *Conn) oldRequestWithContext(ctx context.Context, subj string, hdr, data []byte) (*Msg, error) {
	inbox := nc.NewInbox()
	ch := make(chan *Msg, RequestChanLen)

	s, err := nc.subscribe(inbox, _EMPTY_, nil, ch, nil, true, nil)
	if err != nil {
		return nil, err
	}
	s.AutoUnsubscribe(1)
	defer s.Unsubscribe()

	err = nc.publish(subj, inbox, false, hdr, data)
	if err != nil {
		return nil, err
	}

	return s.NextMsgWithContext(ctx)
}

func (s *Subscription) nextMsgWithContext(ctx context.Context, pullSubInternal, waitIfNoMsg bool) (*Msg, error) {
	if ctx == nil {
		return nil, ErrInvalidContext
	}
	if s == nil {
		return nil, ErrBadSubscription
	}
	if ctx.Err() != nil {
		return nil, ctx.Err()
	}

	s.mu.Lock()
	err := s.validateNextMsgState(pullSubInternal)
	if err != nil {
		s.mu.Unlock()
		return nil, err
	}

	// snapshot
	mch := s.mch
	s.mu.Unlock()

	var ok bool
	var msg *Msg

	// If something is available right away, let's optimize that case.
	select {
	case msg, ok = <-mch:
		if !ok {
			return nil, s.getNextMsgErr()
		}
		if err := s.processNextMsgDelivered(msg); err != nil {
			return nil, err
		}
		return msg, nil
	default:
		// If internal and we don't want to wait, signal that there is no
		// message in the internal queue.
		if pullSubInternal && !waitIfNoMsg {
			return nil, errNoMessages
		}
	}

	select {
	case msg, ok = <-mch:
		if !ok {
			return nil, s.getNextMsgErr()
		}
		if err := s.processNextMsgDelivered(msg); err != nil {
			return nil, err
		}
	case <-ctx.Done():
		return nil, ctx.Err()
	}

	return msg, nil
}

// NextMsgWithContext takes a context and returns the next message
// available to a synchronous subscriber, blocking until it is delivered
// or context gets canceled.
func (s *Subscription) NextMsgWithContext(ctx context.Context) (*Msg, error) {
	return s.nextMsgWithContext(ctx, false, true)
}

// FlushWithContext will allow a context to control the duration
// of a Flush() call. This context should be non-nil and should
// have a deadline set. We will return an error if none is present.
func (nc *Conn) FlushWithContext(ctx context.Context) error {
	if nc == nil {
		return ErrInvalidConnection
	}
	if ctx == nil {
		return ErrInvalidContext
	}
	_, ok := ctx.Deadline()
	if !ok {
		return ErrNoDeadlineContext
	}

	nc.mu.Lock()
	if nc.isClosed() {
		nc.mu.Unlock()
		return ErrConnectionClosed
	}
	// Create a buffered channel to prevent chan send to block
	// in processPong()
	ch := make(chan struct{}, 1)
	nc.sendPing(ch)
	nc.mu.Unlock()

	var err error

	select {
	case _, ok := <-ch:
		if !ok {
			err = ErrConnectionClosed
		} else {
			close(ch)
		}
	case <-ctx.Done():
		err = ctx.Err()
	}

	if err != nil {
		nc.removeFlushEntry(ch)
	}

	return err
}

// RequestWithContext will create an Inbox and perform a Request
// using the provided cancellation context with the Inbox reply
// for the data v. A response will be decoded into the vPtr last parameter.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) RequestWithContext(ctx context.Context, subject string, v any, vPtr any) error {
	if ctx == nil {
		return ErrInvalidContext
	}

	b, err := c.Enc.Encode(subject, v)
	if err != nil {
		return err
	}
	m, err := c.Conn.RequestWithContext(ctx, subject, b)
	if err != nil {
		return err
	}
	if reflect.TypeOf(vPtr) == emptyMsgType {
		mPtr := vPtr.(*Msg)
		*mPtr = *m
	} else {
		err := c.Enc.Decode(m.Subject, m.Data, vPtr)
		if err != nil {
			return err
		}
	}

	return nil
}

```

### Core Architecture Module: `enc.go`
```
// Copyright 2012-2023 The NATS Authors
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

package nats

import (
	"errors"
	"fmt"
	"reflect"
	"sync"
	"time"

	// Default Encoders
	"github.com/nats-io/nats.go/encoders/builtin"
)

//lint:file-ignore SA1019 Ignore deprecation warnings for EncodedConn

// Encoder interface is for all register encoders
//
// Deprecated: Encoded connections are no longer supported.
type Encoder interface {
	Encode(subject string, v any) ([]byte, error)
	Decode(subject string, data []byte, vPtr any) error
}

var encMap map[string]Encoder
var encLock sync.Mutex

// Indexed names into the Registered Encoders.
const (
	JSON_ENCODER    = "json"
	GOB_ENCODER     = "gob"
	DEFAULT_ENCODER = "default"
)

func init() {
	encMap = make(map[string]Encoder)
	// Register json, gob and default encoder
	RegisterEncoder(JSON_ENCODER, &builtin.JsonEncoder{})
	RegisterEncoder(GOB_ENCODER, &builtin.GobEncoder{})
	RegisterEncoder(DEFAULT_ENCODER, &builtin.DefaultEncoder{})
}

// EncodedConn are the preferred way to interface with NATS. They wrap a bare connection to
// a nats server and have an extendable encoder system that will encode and decode messages
// from raw Go types.
//
// Deprecated: Encoded connections are no longer supported.
type EncodedConn struct {
	Conn *Conn
	Enc  Encoder
}

// NewEncodedConn will wrap an existing Connection and utilize the appropriate registered
// encoder.
//
// Deprecated: Encoded connections are no longer supported.
func NewEncodedConn(c *Conn, encType string) (*EncodedConn, error) {
	if c == nil {
		return nil, errors.New("nats: Nil Connection")
	}
	if c.IsClosed() {
		return nil, ErrConnectionClosed
	}
	ec := &EncodedConn{Conn: c, Enc: EncoderForType(encType)}
	if ec.Enc == nil {
		return nil, fmt.Errorf("no encoder registered for '%s'", encType)
	}
	return ec, nil
}

// RegisterEncoder will register the encType with the given Encoder. Useful for customization.
//
// Deprecated: Encoded connections are no longer supported.
func RegisterEncoder(encType string, enc Encoder) {
	encLock.Lock()
	defer encLock.Unlock()
	encMap[encType] = enc
}

// EncoderForType will return the registered Encoder for the encType.
//
// Deprecated: Encoded connections are no longer supported.
func EncoderForType(encType string) Encoder {
	encLock.Lock()
	defer encLock.Unlock()
	return encMap[encType]
}

// Publish publishes the data argument to the given subject. The data argument
// will be encoded using the associated encoder.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) Publish(subject string, v any) error {
	b, err := c.Enc.Encode(subject, v)
	if err != nil {
		return err
	}
	return c.Conn.publish(subject, _EMPTY_, false, nil, b)
}

// PublishRequest will perform a Publish() expecting a response on the
// reply subject. Use Request() for automatically waiting for a response
// inline.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) PublishRequest(subject, reply string, v any) error {
	b, err := c.Enc.Encode(subject, v)
	if err != nil {
		return err
	}
	return c.Conn.publish(subject, reply, true, nil, b)
}

// Request will create an Inbox and perform a Request() call
// with the Inbox reply for the data v. A response will be
// decoded into the vPtr Response.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) Request(subject string, v any, vPtr any, timeout time.Duration) error {
	b, err := c.Enc.Encode(subject, v)
	if err != nil {
		return err
	}
	m, err := c.Conn.Request(subject, b, timeout)
	if err != nil {
		return err
	}
	if reflect.TypeOf(vPtr) == emptyMsgType {
		mPtr := vPtr.(*Msg)
		*mPtr = *m
	} else {
		err = c.Enc.Decode(m.Subject, m.Data, vPtr)
	}
	return err
}

// Handler is a specific callback used for Subscribe. It is generalized to
// an any, but we will discover its format and arguments at runtime
// and perform the correct callback, including demarshaling encoded data
// back into the appropriate struct based on the signature of the Handler.
//
// Handlers are expected to have one of four signatures.
//
//	type person struct {
//		Name string `json:"name,omitempty"`
//		Age  uint   `json:"age,omitempty"`
//	}
//
//	handler := func(m *Msg)
//	handler := func(p *person)
//	handler := func(subject string, o *obj)
//	handler := func(subject, reply string, o *obj)
//
// These forms allow a callback to request a raw Msg ptr, where the processing
// of the message from the wire is untouched. Process a JSON representation
// and demarshal it into the given struct, e.g. person.
// There are also variants where the callback wants either the subject, or the
// subject and the reply subject.
//
// Deprecated: Encoded connections are no longer supported.
type Handler any

// Dissect the cb Handler's signature
func argInfo(cb Handler) (reflect.Type, int) {
	cbType := reflect.TypeOf(cb)
	if cbType.Kind() != reflect.Func {
		panic("nats: Handler needs to be a func")
	}
	numArgs := cbType.NumIn()
	if numArgs == 0 {
		return nil, numArgs
	}
	return cbType.In(numArgs - 1), numArgs
}

var emptyMsgType = reflect.TypeOf(&Msg{})

// Subscribe will create a subscription on the given subject and process incoming
// messages using the specified Handler. The Handler should be a func that matches
// a signature from the description of Handler from above.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) Subscribe(subject string, cb Handler) (*Subscription, error) {
	return c.subscribe(subject, _EMPTY_, cb)
}

// QueueSubscribe will create a queue subscription on the given subject and process
// incoming messages using the specified Handler. The Handler should be a func that
// matches a signature from the description of Handler from above.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) QueueSubscribe(subject, queue string, cb Handler) (*Subscription, error) {
	return c.subscribe(subject, queue, cb)
}

// Internal implementation that all public functions will use.
func (c *EncodedConn) subscribe(subject, queue string, cb Handler) (*Subscription, error) {
	if cb == nil {
		return nil, errors.New("nats: Handler required for EncodedConn Subscription")
	}
	argType, numArgs := argInfo(cb)
	if argType == nil {
		return nil, errors.New("nats: Handler requires at least one argument")
	}

	cbValue := reflect.ValueOf(cb)
	wantsRaw := (argType == emptyMsgType)

	natsCB := func(m *Msg) {
		var oV []reflect.Value
		if wantsRaw {
			oV = []reflect.Value{reflect.ValueOf(m)}
		} else {
			var oPtr reflect.Value
			if argType.Kind() != reflect.Ptr {
				oPtr = reflect.New(argType)
			} else {
				oPtr = reflect.New(argType.Elem())
			}
			if err := c.Enc.Decode(m.Subject, m.Data, oPtr.Interface()); err != nil {
				if c.Conn.Opts.AsyncErrorCB != nil {
					c.Conn.ach.push(func() {
						c.Conn.Opts.AsyncErrorCB(c.Conn, m.Sub, errors.New("nats: Got an error trying to unmarshal: "+err.Error()))
					})
				}
				return
			}
			if argType.Kind() != reflect.Ptr {
				oPtr = reflect.Indirect(oPtr)
			}

			// Callback Arity
			switch numArgs {
			case 1:
				oV = []reflect.Value{oPtr}
			case 2:
				subV := reflect.ValueOf(m.Subject)
				oV = []reflect.Value{subV, oPtr}
			case 3:
				subV := reflect.ValueOf(m.Subject)
				replyV := reflect.ValueOf(m.Reply)
				oV = []reflect.Value{subV, replyV, oPtr}
			}

		}
		cbValue.Call(oV)
	}

	return c.Conn.subscribe(subject, queue, natsCB, nil, nil, false, nil)
}

// FlushTimeout allows a Flush operation to have an associated timeout.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) FlushTimeout(timeout time.Duration) (err error) {
	return c.Conn.FlushTimeout(timeout)
}

// Flush will perform a round trip to the server and return when it
// receives the internal reply.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) Flush() error {
	return c.Conn.Flush()
}

// Close will close the connection to the server. This call will release
// all blocking calls, such as Flush(), etc.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) Close() {
	c.Conn.Close()
}

// Drain will put a connection into a drain state. All subscriptions will
// immediately be put into a drain state. Upon completion, the publishers
// will be drained and can not publish any additional messages. Upon draining
// of the publishers, the connection will be closed. Use the ClosedCB()
// option to know when the connection has moved from draining to closed.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) Drain() error {
	return c.Conn.Drain()
}

// LastError reports the last error encountered via the Connection.
//
// Deprecated: Encoded connections are no longer supported.
func (c *EncodedConn) LastError() error {
	return c.Conn.LastError()
}

```

### Core Architecture Module: `encoders/builtin/default_enc.go`
```
// Copyright 2012-2023 The NATS Authors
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

package builtin

import (
	"bytes"
	"fmt"
	"reflect"
	"strconv"
	"unsafe"
)

// DefaultEncoder implementation for EncodedConn.
// This encoder will leave []byte and string untouched, but will attempt to
// turn numbers into appropriate strings that can be decoded. It will also
// properly encoded and decode bools. If will encode a struct, but if you want
// to properly handle structures you should use JsonEncoder.
//
// Deprecated: Encoded connections are no longer supported.
type DefaultEncoder struct {
	// Empty
}

var trueB = []byte("true")
var falseB = []byte("false")
var nilB = []byte("")

// Encode
//
// Deprecated: Encoded connections are no longer supported.
func (je *DefaultEncoder) Encode(subject string, v any) ([]byte, error) {
	switch arg := v.(type) {
	case string:
		bytes := *(*[]byte)(unsafe.Pointer(&arg))
		return bytes, nil
	case []byte:
		return arg, nil
	case bool:
		if arg {
			return trueB, nil
		} else {
			return falseB, nil
		}
	case nil:
		return nilB, nil
	default:
		var buf bytes.Buffer
		fmt.Fprintf(&buf, "%+v", arg)
		return buf.Bytes(), nil
	}
}

// Decode
//
// Deprecated: Encoded connections are no longer supported.
func (je *DefaultEncoder) Decode(subject string, data []byte, vPtr any) error {
	// Figure out what it's pointing to...
	sData := *(*string)(unsafe.Pointer(&data))
	switch arg := vPtr.(type) {
	case *string:
		*arg = sData
		return nil
	case *[]byte:
		*arg = data
		return nil
	case *int:
		n, err := strconv.ParseInt(sData, 10, 64)
		if err != nil {
			return err
		}
		*arg = int(n)
		return nil
	case *int32:
		n, err := strconv.ParseInt(sData, 10, 64)
		if err != nil {
			return err
		}
		*arg = int32(n)
		return nil
	case *int64:
		n, err := strconv.ParseInt(sData, 10, 64)
		if err != nil {
			return err
		}
		*arg = int64(n)
		return nil
	case *float32:
		n, err := strconv.ParseFloat(sData, 32)
		if err != nil {
			return err
		}
		*arg = float32(n)
		return nil
	case *float64:
		n, err := strconv.ParseFloat(sData, 64)
		if err != nil {
			return err
		}
		*arg = float64(n)
		return nil
	case *bool:
		b, err := strconv.ParseBool(sData)
		if err != nil {
			return err
		}
		*arg = b
		return nil
	default:
		vt := reflect.TypeOf(arg).Elem()
		return fmt.Errorf("nats: Default Encoder can't decode to type %s", vt)
	}
}

```

### Core Architecture Module: `encoders/builtin/gob_enc.go`
```
// Copyright 2013-2023 The NATS Authors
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

package builtin

import (
	"bytes"
	"encoding/gob"
)

// GobEncoder is a Go specific GOB Encoder implementation for EncodedConn.
// This encoder will use the builtin encoding/gob to Marshal
// and Unmarshal most types, including structs.
//
// Deprecated: Encoded connections are no longer supported.
type GobEncoder struct {
	// Empty
}

// FIXME(dlc) - This could probably be more efficient.

// Encode
//
// Deprecated: Encoded connections are no longer supported.
func (ge *GobEncoder) Encode(subject string, v any) ([]byte, error) {
	b := new(bytes.Buffer)
	enc := gob.NewEncoder(b)
	if err := enc.Encode(v); err != nil {
		return nil, err
	}
	return b.Bytes(), nil
}

// Decode
//
// Deprecated: Encoded connections are no longer supported.
func (ge *GobEncoder) Decode(subject string, data []byte, vPtr any) (err error) {
	dec := gob.NewDecoder(bytes.NewBuffer(data))
	err = dec.Decode(vPtr)
	return
}

```

### Core Architecture Module: `encoders/builtin/json_enc.go`
```
// Copyright 2012-2023 The NATS Authors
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

package builtin

import (
	"encoding/json"
	"strings"
)

// JsonEncoder is a JSON Encoder implementation for EncodedConn.
// This encoder will use the builtin encoding/json to Marshal
// and Unmarshal most types, including structs.
//
// Deprecated: Encoded connections are no longer supported.
type JsonEncoder struct {
	// Empty
}

// Encode
//
// Deprecated: Encoded connections are no longer supported.
func (je *JsonEncoder) Encode(subject string, v any) ([]byte, error) {
	b, err := json.Marshal(v)
	if err != nil {
		return nil, err
	}
	return b, nil
}

// Decode
//
// Deprecated: Encoded connections are no longer supported.
func (je *JsonEncoder) Decode(subject string, data []byte, vPtr any) (err error) {
	switch arg := vPtr.(type) {
	case *string:
		// If they want a string and it is a JSON string, strip quotes
		// This allows someone to send a struct but receive as a plain string
		// This cast should be efficient for Go 1.3 and beyond.
		str := string(data)
		if strings.HasPrefix(str, `"`) && strings.HasSuffix(str, `"`) {
			*arg = str[1 : len(str)-1]
		} else {
			*arg = str
		}
	case *[]byte:
		*arg = data
	default:
		err = json.Unmarshal(data, arg)
	}
	return
}

```

### Core Architecture Module: `encoders/protobuf/protobuf_enc.go`
```
// Copyright 2015-2023 The NATS Authors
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

package protobuf

import (
	"errors"

	"github.com/nats-io/nats.go"
	"google.golang.org/protobuf/proto"
)

//lint:file-ignore SA1019 Ignore deprecation warnings for EncodedConn

// Additional index for registered Encoders.
const (
	PROTOBUF_ENCODER = "protobuf"
)

func init() {
	// Register protobuf encoder
	nats.RegisterEncoder(PROTOBUF_ENCODER, &ProtobufEncoder{})
}

// ProtobufEncoder is a protobuf implementation for EncodedConn
// This encoder will use the builtin protobuf lib to Marshal
// and Unmarshal structs.
//
// Deprecated: Encoded connections are no longer supported.
type ProtobufEncoder struct {
	// Empty
}

var (
	ErrInvalidProtoMsgEncode = errors.New("nats: Invalid protobuf proto.Message object passed to encode")
	ErrInvalidProtoMsgDecode = errors.New("nats: Invalid protobuf proto.Message object passed to decode")
)

// Encode
//
// Deprecated: Encoded connections are no longer supported.
func (pb *ProtobufEncoder) Encode(subject string, v any) ([]byte, error) {
	if v == nil {
		return nil, nil
	}
	i, found := v.(proto.Message)
	if !found {
		return nil, ErrInvalidProtoMsgEncode
	}

	b, err := proto.Marshal(i)
	if err != nil {
		return nil, err
	}
	return b, nil
}

// Decode
//
// Deprecated: Encoded connections are no longer supported.
func (pb *ProtobufEncoder) Decode(subject string, data []byte, vPtr any) error {
	if _, ok := vPtr.(*any); ok {
		return nil
	}
	i, found := vPtr.(proto.Message)
	if !found {
		return ErrInvalidProtoMsgDecode
	}

	return proto.Unmarshal(data, i)
}

```

### Core Architecture Module: `examples/jetstream/js-consume/main.go`
```
// Copyright 2022-2023 The NATS Authors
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

package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/nats-io/nats.go"
	"github.com/nats-io/nats.go/jetstream"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 60*time.Minute)
	defer cancel()

	nc, err := nats.Connect("nats://127.0.0.1:4222")
	if err != nil {
		log.Fatal(err)
	}

	js, err := jetstream.New(nc)
	if err != nil {
		log.Fatal(err)
	}
	s, err := js.CreateStream(ctx, jetstream.StreamConfig{
		Name:     "TEST_STREAM",
		Subjects: []string{"FOO.*"},
	})
	if err != nil {
		log.Fatal(err)
	}

	cons, err := s.CreateOrUpdateConsumer(ctx, jetstream.ConsumerConfig{
		Durable:   "TestConsumerConsume",
		AckPolicy: jetstream.AckExplicitPolicy,
	})
	if err != nil {
		log.Fatal(err)
	}
	go endlessPublish(ctx, nc, js)

	cc, err := cons.Consume(func(msg jetstream.Msg) {
		fmt.Println(string(msg.Data()))
		msg.Ack()
	}, jetstream.ConsumeErrHandler(func(consumeCtx jetstream.ConsumeContext, err error) {
		fmt.Println(err)
	}))
	if err != nil {
		log.Fatal(err)
	}
	defer cc.Stop()

	sig := make(chan os.Signal, 1)
	signal.Notify(sig, syscall.SIGINT, syscall.SIGTERM)
	<-sig

}

func endlessPublish(ctx context.Context, nc *nats.Conn, js jetstream.JetStream) {
	var i int
	for {
		time.Sleep(500 * time.Millisecond)
		if nc.Status() != nats.CONNECTED {
			continue
		}
		if _, err := js.Publish(ctx, "FOO.TEST1", []byte(fmt.Sprintf("msg %d", i))); err != nil {
			fmt.Println("pub error: ", err)
		}
		i++
	}
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1370** (2024-01-12): **JetStream OrderedConsumer fails to Consume messages upon reconnecting**
  *Symptoms*: ## Defect JetStream OrderedConsumer fails to reconnect upon hard reset on NATs server. Looking at the GoLang package [here](https://github.com/nats-io/nats.go/blob/e2ac73b92f5baae9aff730a65a8d8cee9d069e4c/jetstream/ordered.go#L138), it feels like we should add a conditional check if the err received from the server is "Consumer not found" err so we can perform a "reset" on the client which then recreates the Consumer for processing.   Have a Slack channel going [here](https://natsio.slack.com/archives/CM3T6T7JQ/p1692318754831879).  Make sure that these boxes are checked before submitting your issue -- thank you!   - [x] Included nats.go version  - [x] Included a [Minimal, Complete, and Verifiable example] (https://stackoverflow.com/help/mcve)  #### Versions of `nats.go` and the `nats-server` if one was involved: nats.go: 1.28.0 nats-server:  2.9.21  #### OS/Container environment: Kubernetes Minikube Cluster. GoLang Linux  #### Steps or code to reproduce the issue: 1. Create Jetstream 2. Send messages to Stream 3. Create Ordered Consumer 4. Hard restart NATs server (Kill/restart pod) 5. Observe the client reconnect handler successfully reconnects 6. Consumer attempts to process messages but fails with "Consumer not found" error  #### Expected result: Expect OrderedConsumer to recreate the Consumer and continue processing messages where it had left off  before the NATs server restarted.  #### Actual result: Consumer fails to "reset" and fails to co

- **Issue #1369** (2023-08-26): **stream.CreateOrUpdateConsumer with FilterSubjects error**
  *Symptoms*:    nats.go version v1.28.0   nats-server version  2.9.21-beta  code : 	cons, err := stream.CreateOrUpdateConsumer(ctx, jetstream.ConsumerConfig{ 		Durable:           durable, 		AckPolicy:         jetstream.AckExplicitPolicy, 		FilterSubjects: []string{"foo.p1.p2"}, // has erro. get foo.u1 subject messags 		// FilterSubject:    "foo.p1.p2", // this works ok  	})   cmd: nats pub foo.u1 msg1   use FilterSubjects: []string{"foo.p1.p2"} for subject, I get foo.u1 messags. but use FilterSubject:    "foo.p1.p2", It works ok, not get foo.u1 messags.   
  **Post-Mortem & Fix Analysis**:
  > Hey @elkmi , thanks for submitting the issue. Unfortunately `FilterSubjects` will only be available as an option in nats-server v2.10.0. This field was already added in `nats.go`, but for now you will have to use `FilterSubject`.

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

### Incident Patch 1: `f2242ec2` (2026-12-01)
**Commit Message**: [FIXED] KV and object store listers blocking after their context is done (#2277)

* [FIXED] KV and object store listers blocking after their context is done

KeyValueStoreNames, KeyValueStores, ObjectStoreNames and ObjectStores sent on an unbuffered channel without watching the context. A caller that stopped reading and canceled the context left the goroutine blocked forever, Error() stayed nil and the next read still returned a bucket. Select on ctx.Done() and set the error, as ListStreams and ListConsumers already do.

* [FIXED] KV and object store listers hanging without a context deadline

Wrap the context with the default timeout at the start of each lister
goroutine, as ListStreams, StreamNames and ListConsumers already do, so a
lister whose caller stops reading still exits when the context has no
deadline.
---------

Signed-off-by: Dostonbek Soliyev <[REDACTED_EMAIL]>

**File**: `jetstream/kv.go` (modified, +20/-2)
```diff
@@ -760,6 +760,10 @@ func (js *jetStream) KeyValueStoreNames(ctx context.Context) KeyValueNamesLister
 	}
 	go func() {
 		defer close(res.kvNames)
+		ctx, cancel := js.wrapContextWithoutDeadline(ctx)
+		if cancel != nil {
+			defer cancel()
+		}
 		for {
 			page, err := l.streamNames(ctx, streamsReq)
 			if err != nil && !errors.Is(err, ErrEndOfData) {
@@ -770,7 +774,12 @@ func (js *jetStream) KeyValueStoreNames(ctx context.Context) KeyValueNamesLister
 				if !strings.HasPrefix(name, kvBucketNamePre) {
 					continue
 				}
-				res.kvNames <- strings.TrimPrefix(name, kvBucketNamePre)
+				select {
+				case res.kvNames <- strings.TrimPrefix(name, kvBucketNamePre):
+				case <-ctx.Done():
+					res.err = ctx.Err()
+					return
+				}
 			}
 			if errors.Is(err, ErrEndOfData) {
 				return
@@ -791,6 +800,10 @@ func (js *jetStream) KeyValueStores(ctx context.Context) KeyValueLister {
 	}
 	go func() {
 		defer close(res.kvs)
+		ctx, cancel := js.wrapContextWithoutDeadline(ctx)
+		if cancel != nil {
+			defer cancel()
+		}
 		for {
 			page, err := l.streamInfos(ctx, streamsReq)
 			if err != nil && !errors.Is(err, ErrEndOfData) {
@@ -801,7 +814,12 @@ func (js *jetStream) KeyValueStores(ctx context.Context) KeyValueLister {
 				if !strings.HasPrefix(info.Config.Name, kvBucketNamePre) {
 					continue
 				}
-				res.kvs <- &KeyValueBucketStatus{info: info, bucket: strings.TrimPrefix(info.Config.Name, kvBucketNamePre)}
+				select {
+				case res.kvs <- &KeyValueBucketStatus{info: info, bucket: strings.TrimPrefix(info.Config.Name, kvBucketNamePre)}:
+				case <-ctx.Done():
+					res.err = ctx.Err()
+					return
+				}
 			}
 			if errors.Is(err, ErrEndOfData) {
 				return
```

**File**: `jetstream/object.go` (modified, +20/-2)
```diff
@@ -1548,6 +1548,10 @@ func (js *jetStream) ObjectStoreNames(ctx context.Context) ObjectStoreNamesListe
 
 	go func() {
 		defer close(res.obsNames)
+		ctx, cancel := js.wrapContextWithoutDeadline(ctx)
+		if cancel != nil {
+			defer cancel()
+		}
 		for {
 			page, err := l.streamNames(ctx, streamsReq)
 			if err != nil && !errors.Is(err, ErrEndOfData) {
@@ -1558,7 +1562,12 @@ func (js *jetStream) ObjectStoreNames(ctx context.Context) ObjectStoreNamesListe
 				if !strings.HasPrefix(name, "OBJ_") {
 					continue
 				}
-				res.obsNames <- strings.TrimPrefix(name, "OBJ_")
+				select {
+				case res.obsNames <- strings.TrimPrefix(name, "OBJ_"):
+				case <-ctx.Done():
+					res.err = ctx.Err()
+					return
+				}
 			}
 			if errors.Is(err, ErrEndOfData) {
 				return
@@ -1580,6 +1589,10 @@ func (js *jetStream) ObjectStores(ctx context.Context) ObjectStoresLister {
 	}
 	go func() {
 		defer close(res.obs)
+		ctx, cancel := js.wrapContextWithoutDeadline(ctx)
+		if cancel != nil {
+			defer cancel()
+		}
 		for {
 			page, err := l.streamInfos(ctx, streamsReq)
 			if err != nil && !errors.Is(err, ErrEndOfData) {
@@ -1590,9 +1603,14 @@ func (js *jetStream) ObjectStores(ctx context.Context) ObjectStoresLister {
 				if !strings.HasPrefix(info.Config.Name, "OBJ_") {
 					continue
 				}
-				res.obs <- &ObjectBucketStatus{
+				select {
+				case res.obs <- &ObjectBucketStatus{
 					nfo:    info,
 					bucket: strings.TrimPrefix(info.Config.Name, "OBJ_"),
+				}:
+				case <-ctx.Done():
+					res.err = ctx.Err()
+					return
 				}
 			}
 			if errors.Is(err, ErrEndOfData) {
```

**File**: `jetstream/test/kv_test.go` (modified, +95/-0)
```diff
@@ -1517,6 +1517,101 @@ func TestListKeyValueStores(t *testing.T) {
 	}
 }
 
+func TestListKeyValueStoresStopsWhenContextDone(t *testing.T) {
+	withJSServer(t, func(t *testing.T, nc *nats.Conn, js jetstream.JetStream) {
+		for i := 0; i < 3; i++ {
+			_, err := js.CreateKeyValue(context.Background(), jetstream.KeyValueConfig{Bucket: fmt.Sprintf("KVS_%d", i)})
+			expectOk(t, err)
+		}
+
+		t.Run("names", func(t *testing.T) {
+			ctx, cancel := context.WithCancel(context.Background())
+			defer cancel()
+			kvNames := js.KeyValueStoreNames(ctx)
+			// Read one name, then stop reading and cancel the context.
+			<-kvNames.Name()
+			cancel()
+			time.Sleep(100 * time.Millisecond)
+
+			select {
+			case name, ok := <-kvNames.Name():
+				if ok {
+					t.Fatalf("Expected no more names after the context is done; got %q", name)
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the names list to be closed")
+			}
+			if !errors.Is(kvNames.Error(), context.Canceled) {
+				t.Fatalf("Expected error: %v; got: %v", context.Canceled, kvNames.Error())
+			}
+		})
+
+		t.Run("statuses", func(t *testing.T) {
+			ctx, cancel := context.WithCancel(context.Background())
+			defer cancel()
+			kvs := js.KeyValueStores(ctx)
+			// Read one status, then stop reading and cancel the context.
+			<-kvs.Status()
+			cancel()
+			time.Sleep(100 * time.Millisecond)
+
+			select {
+			case status, ok := <-kvs.Status():
+				if ok {
+					t.Fatalf("Expected no more statuses after the context is done; got %q", status.Bucket())
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the status list to be closed")
+			}
+			if !errors.Is(kvs.Error(), context.Canceled) {
+				t.Fatalf("Expected error: %v; got: %v", context.Canceled, kvs.Error())
+			}
+		})
+
+		t.Run("names without a deadline", func(t *testing.T) {
+			js, err := jetstream.New(nc, jetstream.WithDefaultTimeout(200*time.Millisecond))
+			expectOk(t, err)
+			list := js.KeyValueStoreNames(context.Background())
+			// Read one entry, then stop reading. The default timeout must end the lister.
+			<-list.Name()
+			time.Sleep(500 * time.Millisecond)
+
+			select {
+			case _, ok := <-list.Name():
+				if ok {
+					t.Fatal("Expected no more entries after the default timeout")
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the list to be closed")
+			}
+			if !errors.Is(list.Error(), context.DeadlineExceeded) {
+				t.Fatalf("Expected error: %v; got: %v", context.DeadlineExceeded, list.Error())
+			}
+		})
+
+		t.Run("statuses without a deadline", func(t *testing.T) {
+			js, err := jetstream.New(nc, jetstream.WithDefaultTimeout(200*time.Millisecond))
+			expectOk(t, err)
+			list := js.KeyValueStores(context.Background())
+			// Read one entry, then stop reading. The default timeout must end the lister.
+			<-list.Status()
+			time.Sleep(500 * time.Millisecond)
+
+			select {
+			case _, ok := <-list.Status():
+				if ok {
+					t.Fatal("Expected no more entries after the default timeout")
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the list to be closed")
+			}
+			if !errors.Is(list.Error(), context.DeadlineExceeded) {
+				t.Fatalf("Expected error: %v; got: %v", context.DeadlineExceeded, list.Error())
+			}
+		})
+	})
+}
+
 func TestKeyValueMirrorCrossDomains(t *testing.T) {
 	keyExists := func(t *testing.T, kv jetstream.KeyValue, key string, expected string) jetstream.KeyValueEntry {
 		var e jetstream.KeyValueEntry
```

**File**: `jetstream/test/object_test.go` (modified, +95/-0)
```diff
@@ -1159,6 +1159,101 @@ func TestListObjectStores(t *testing.T) {
 	}
 }
 
+func TestListObjectStoresStopsWhenContextDone(t *testing.T) {
+	withJSServer(t, func(t *testing.T, nc *nats.Conn, js jetstream.JetStream) {
+		for i := 0; i < 3; i++ {
+			_, err := js.CreateObjectStore(context.Background(), jetstream.ObjectStoreConfig{Bucket: fmt.Sprintf("OBJS_%d", i)})
+			expectOk(t, err)
+		}
+
+		t.Run("names", func(t *testing.T) {
+			ctx, cancel := context.WithCancel(context.Background())
+			defer cancel()
+			objNames := js.ObjectStoreNames(ctx)
+			// Read one name, then stop reading and cancel the context.
+			<-objNames.Name()
+			cancel()
+			time.Sleep(100 * time.Millisecond)
+
+			select {
+			case name, ok := <-objNames.Name():
+				if ok {
+					t.Fatalf("Expected no more names after the context is done; got %q", name)
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the names list to be closed")
+			}
+			if !errors.Is(objNames.Error(), context.Canceled) {
+				t.Fatalf("Expected error: %v; got: %v", context.Canceled, objNames.Error())
+			}
+		})
+
+		t.Run("statuses", func(t *testing.T) {
+			ctx, cancel := context.WithCancel(context.Background())
+			defer cancel()
+			objStores := js.ObjectStores(ctx)
+			// Read one status, then stop reading and cancel the context.
+			<-objStores.Status()
+			cancel()
+			time.Sleep(100 * time.Millisecond)
+
+			select {
+			case status, ok := <-objStores.Status():
+				if ok {
+					t.Fatalf("Expected no more statuses after the context is done; got %q", status.Bucket())
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the status list to be closed")
+			}
+			if !errors.Is(objStores.Error(), context.Canceled) {
+				t.Fatalf("Expected error: %v; got: %v", context.Canceled, objStores.Error())
+			}
+		})
+
+		t.Run("names without a deadline", func(t *testing.T) {
+			js, err := jetstream.New(nc, jetstream.WithDefaultTimeout(200*time.Millisecond))
+			expectOk(t, err)
+			list := js.ObjectStoreNames(context.Background())
+			// Read one entry, then stop reading. The default timeout must end the lister.
+			<-list.Name()
+			time.Sleep(500 * time.Millisecond)
+
+			select {
+			case _, ok := <-list.Name():
+				if ok {
+					t.Fatal("Expected no more entries after the default timeout")
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the list to be closed")
+			}
+			if !errors.Is(list.Error(), context.DeadlineExceeded) {
+				t.Fatalf("Expected error: %v; got: %v", context.DeadlineExceeded, list.Error())
+			}
+		})
+
+		t.Run("statuses without a deadline", func(t *testing.T) {
+			js, err := jetstream.New(nc, jetstream.WithDefaultTimeout(200*time.Millisecond))
+			expectOk(t, err)
+			list := js.ObjectStores(context.Background())
+			// Read one entry, then stop reading. The default timeout must end the lister.
+			<-list.Status()
+			time.Sleep(500 * time.Millisecond)
+
+			select {
+			case _, ok := <-list.Status():
+				if ok {
+					t.Fatal("Expected no more entries after the default timeout")
+				}
+			case <-time.After(5 * time.Second):
+				t.Fatal("Timeout waiting for the list to be closed")
+			}
+			if !errors.Is(list.Error(), context.DeadlineExceeded) {
+				t.Fatalf("Expected error: %v; got: %v", context.DeadlineExceeded, list.Error())
+			}
+		})
+	})
+}
+
 func TestGetObjectDigestValue(t *testing.T) {
 	tests := []struct {
 		inputFile string
```

---

### Incident Patch 2: `161742d3` (2026-12-01)
**Commit Message**: [FIXED] Unblock KV key lister when stopped with a full keys channel (#2271)

ListKeys and ListKeysFiltered forward keys from a watcher with a plain
send on the 256-entry Keys() channel. If the caller stopped reading
early and then called Stop() or cancelled the context, the forwarding
goroutine stayed blocked on that send forever.

The key lister now has its own stop channel, closed by Stop(), and the
send gives up once the lister is stopped or the context ends. Both
listers share the same forwarding loop.

Signed-off-by: Sparshal Kothari <[REDACTED_EMAIL]>

**File**: `jetstream/kv.go` (modified, +28/-25)
```diff
@@ -1443,8 +1443,10 @@ func (kv *kvs) Keys(ctx context.Context, opts ...WatchOpt) ([]string, error) {
 }
 
 type keyLister struct {
-	watcher KeyWatcher
-	keys    chan string
+	watcher  KeyWatcher
+	keys     chan string
+	stop     chan struct{}
+	stopOnce sync.Once
 }
 
 // ListKeys will return all keys.
@@ -1456,24 +1458,7 @@ func (kv *kvs) ListKeys(ctx context.Context, opts ...WatchOpt) (KeyLister, error
 	if err != nil {
 		return nil, err
 	}
-	kl := &keyLister{watcher: watcher, keys: make(chan string, 256)}
-
-	go func() {
-		defer close(kl.keys)
-		defer watcher.Stop()
-		for {
-			select {
-			case entry := <-watcher.Updates():
-				if entry == nil {
-					return
-				}
-				kl.keys <- entry.Key()
-			case <-ctx.Done():
-				return
-			}
-		}
-	}()
-	return kl, nil
+	return newKeyLister(ctx, watcher), nil
 }
 
 // ListKeysFiltered returns a KeyLister for filtered keys in the bucket.
@@ -1485,8 +1470,14 @@ func (kv *kvs) ListKeysFiltered(ctx context.Context, filters ...string) (KeyList
 		return nil, err
 	}
 
-	// Reuse the existing keyLister implementation
-	kl := &keyLister{watcher: watcher, keys: make(chan string, 256)}
+	return newKeyLister(ctx, watcher), nil
+}
+
+// newKeyLister forwards the watcher's initial keys to the lister's channel.
+// It gives up once the lister is stopped or the context ends, even if nothing
+// is reading the keys.
+func newKeyLister(ctx context.Context, watcher KeyWatcher) *keyLister {
+	kl := &keyLister{watcher: watcher, keys: make(chan string, 256), stop: make(chan struct{})}
 
 	go func() {
 		defer close(kl.keys)
@@ -1498,22 +1489,34 @@ func (kv *kvs) ListKeysFiltered(ctx context.Context, filters ...string) (KeyList
 				if entry == nil { // Indicates all initial values are received
 					return
 				}
-				kl.keys <- entry.Key()
+				select {
+				case kl.keys <- entry.Key():
+				case <-kl.stop:
+					return
+				case <-ctx.Done():
+					return
+				}
+			case <-kl.stop:
+				return
 			case <-ctx.Done():
 				return
 			}
 		}
 	}()
 
-	return kl, nil
+	return kl
 }
 
 func (kl *keyLister) Keys() <-chan string {
 	return kl.keys
 }
 
 func (kl *keyLister) Stop() error {
-	return kl.watcher.Stop()
+	// Stop the watcher before waking the forwarding goroutine, so its deferred
+	// watcher.Stop() can't race this one to delete the consumer.
+	err := kl.watcher.Stop()
+	kl.stopOnce.Do(func() { close(kl.stop) })
+	return err
 }
 
 // History will return all historical values for the key.
```

**File**: `jetstream/test/kv_test.go` (modified, +70/-0)
```diff
@@ -1169,6 +1169,76 @@ func TestListKeysFiltered(t *testing.T) {
 	})
 }
 
+func TestKeyValueListKeysStopWithFullBuffer(t *testing.T) {
+	listers := map[string]func(context.Context, jetstream.KeyValue) (jetstream.KeyLister, error){
+		"ListKeys": func(ctx context.Context, kv jetstream.KeyValue) (jetstream.KeyLister, error) {
+			return kv.ListKeys(ctx)
+		},
+		"ListKeysFiltered": func(ctx context.Context, kv jetstream.KeyValue) (jetstream.KeyLister, error) {
+			return kv.ListKeysFiltered(ctx, "key.>")
+		},
+	}
+	for name, list := range listers {
+		for _, cancelContext := range []bool{false, true} {
+			t.Run(fmt.Sprintf("%s cancel context %v", name, cancelContext), func(t *testing.T) {
+				withJSServer(t, func(t *testing.T, _ *nats.Conn, js jetstream.JetStream) {
+					ctx := newTesterCtx(t, 10*time.Second)
+
+					kv, err := js.CreateKeyValue(ctx, jetstream.KeyValueConfig{Bucket: "LISTSTOP"})
+					expectOk(t, err)
+
+					// One more key than the lister can buffer.
+					const numKeys = 257
+					for i := range numKeys {
+						_, err := kv.PutString(ctx, fmt.Sprintf("key.%d", i), "value")
+						expectOk(t, err)
+					}
+
+					listCtx, cancelList := context.WithCancel(ctx)
+					defer cancelList()
+					lister, err := list(listCtx, kv)
+					expectOk(t, err)
+					defer func() { _ = lister.Stop() }()
+
+					// Nothing reads the keys, so the lister blocks on a full channel.
+					keys := lister.Keys()
+					checkFor(t, 5*time.Second, 20*time.Millisecond, func() error {
+						if len(keys) < cap(keys) {
+							return errors.New("keys channel is not full")
+						}
+						return nil
+					})
+					// Let the lister block on the key that does not fit.
+					time.Sleep(250 * time.Millisecond)
+
+					if cancelContext {
+						cancelList()
+					} else {
+						expectOk(t, lister.Stop())
+					}
+
+					// A lister still blocked on that key would deliver it now.
+					var received int
+					for {
+						select {
+						case _, ok := <-keys:
+							if !ok {
+								if received != cap(keys) {
+									t.Fatalf("Expected %d keys before the channel closed, got %d", cap(keys), received)
+								}
+								return
+							}
+							received++
+						case <-time.After(2 * time.Second):
+							t.Fatal("Keys channel was not closed")
+						}
+					}
+				})
+			})
+		}
+	}
+}
+
 func contains(slice []string, key string) bool {
 	for _, k := range slice {
 		if k == key {
```

---

### Incident Patch 3: `88c40743` (2026-12-01)
**Commit Message**: [FIXED] KV WatchFiltered modifying the caller's keys slice (#2276)

WatchFiltered (and ListKeysFiltered through it) wrote the bucket subject
prefix into the keys slice it was given, so reusing the slice for another
call failed with an invalid key error. Prefix a copy instead, in both the
jetstream and the legacy KV.

Signed-off-by: Dostonbek Soliyev <[REDACTED_EMAIL]>

**File**: `jetstream/kv.go` (modified, +2/-0)
```diff
@@ -1264,6 +1264,8 @@ func (kv *kvs) WatchFiltered(ctx context.Context, keys []string, opts ...WatchOp
 		}
 	}
 
+	// Prefix a copy so the caller's slice is left untouched.
+	keys = slices.Clone(keys)
 	// Could be a pattern so don't check for validity as we normally do.
 	for i, key := range keys {
 		var b strings.Builder
```

**File**: `jetstream/test/kv_test.go` (modified, +5/-1)
```diff
@@ -1150,11 +1150,15 @@ func TestListKeysFiltered(t *testing.T) {
 			}
 		}
 
+		// The caller's filters must not be modified.
+		if filters[0] != "apple" {
+			t.Fatalf("Expected filters to be unchanged, got %q", filters)
+		}
+
 		// delete apple so we can ensure we do not see it later after another filtered search
 		err = kv.Delete(ctx, "apple")
 		expectOk(t, err)
 
-		filters = []string{"apple"}
 		keyLister, err = kv.ListKeysFiltered(ctx, filters...)
 		expectOk(t, err)
 
```

**File**: `kv.go` (modified, +2/-0)
```diff
@@ -1089,6 +1089,8 @@ func (kv *kvs) WatchFiltered(keys []string, opts ...WatchOpt) (KeyWatcher, error
 		}
 	}
 
+	// Prefix a copy so the caller's slice is left untouched.
+	keys = slices.Clone(keys)
 	// Could be a pattern so don't check for validity as we normally do.
 	for i, key := range keys {
 		var b strings.Builder
```

**File**: `test/kv_test.go` (modified, +6/-1)
```diff
@@ -280,8 +280,13 @@ func TestKeyValueWatch(t *testing.T) {
 			watcher.Stop()
 
 			// test watcher with multiple filters
-			watcher, err = kv.WatchFiltered([]string{"t.name", "name"})
+			filters := []string{"t.name", "name"}
+			watcher, err = kv.WatchFiltered(filters)
 			expectOk(t, err)
+			// The caller's filters must not be modified.
+			if filters[0] != "t.name" || filters[1] != "name" {
+				t.Fatalf("Expected filters to be unchanged, got %q", filters)
+			}
 			expectInitDone = expectInitDoneF(t, watcher)
 			expectUpdate = expectUpdateF(t, watcher)
 			expectPurge := expectPurgeF(t, watcher)
```

#### Recent Merged Pull Requests:
- **PR #2277** (2026-12-01): [FIXED] KV and object store listers blocking after their context is done (@ruziba3vich)
- **PR #2276** (2026-12-01): [FIXED] KV WatchFiltered modifying the caller's keys slice (@ruziba3vich)
- **PR #2272** (closed): jetstream: close KV watcher updates when the subscription ends early (@Skavya-06)
- **PR #2271** (2026-12-01): [FIXED] Unblock KV key lister when stopped with a full keys channel (@spor3006)
- **PR #2268** (2026-11-26): [IMPROVED] Update CLAUDE.md test placement and contributor conventions (@piotrpio)
- **PR #2266** (2026-11-30): [FIXED] ListConsumers goroutine blocking after its context is done (@LemonCondor)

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

## X. [FIXED] KV and object store listers blocking after their context is done

**RULE**:
When implementing operations in `jetstream/kv.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nats-io/nats.go. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f2242ec2`: [FIXED] KV and object store listers blocking after their context is done. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `jetstream/kv.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		ctx, cancel := js.wrapContextWithoutDeadline(ctx)
		if cancel != nil {
			defer cancel()
		}
				select {
				case res.kvNames <- strings.TrimPrefix(name, kvBucketNamePre):
				case <-ctx.Done():
					res.err = ctx.Err()
					return
				}
		ctx, cancel := js.wrapContextWithoutDeadline(ctx)
		if cancel != nil {
			defer cancel()
		}
				select {
				case res.kvs <- &KeyValueBucketStatus{info: info, bucket: strings.TrimPrefix(info.Config.Name, kvBucketNamePre)}:
				case <-ctx.Done():
					res.err = ctx.Err()
					return
				}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
				res.kvNames <- strings.TrimPrefix(name, kvBucketNamePre)
				res.kvs <- &KeyValueBucketStatus{info: info, bucket: strings.TrimPrefix(info.Config.Name, kvBucketNamePre)}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f2242ec2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
