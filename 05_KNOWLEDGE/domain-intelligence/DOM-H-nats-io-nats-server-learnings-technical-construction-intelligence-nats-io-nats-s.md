# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nats-io-nats-server-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nats-io-nats-server-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T20:32:01.040Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nats-io-nats-server-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io-nats-server-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T20:32:01.040Z`  
> **Learning ID**: `LEARN-EVO-nats-io-nats-server-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nats-io-nats-server-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nats-io-nats-server-learnings.md`  
> **Source**: github ([https://github.com/nats-io/nats-server](https://github.com/nats-io/nats-server))  
> **Source Version**: `16441874`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T20:31:51.447Z  
> **Learning ID**: `learn-github-nats-io-nats-server`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): nats-io/nats-server

> **Canonical Artifact**: `07_PROJECT_LEARNING/nats-io-nats-server-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/nats-io/nats-server](https://github.com/nats-io/nats-server))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T20:31:51.440Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nats-io/nats-server`
- **Description**: High-Performance server for NATS.io, the cloud and edge native messaging system.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 21423 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `server/ipqueue.go`
```
// Copyright 2021-2026 The NATS Authors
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

package server

import (
	"errors"
	"iter"
	"sync"
	"sync/atomic"
)

const ipQueueDefaultMaxRecycleSize = 4 * 1024

// This is a generic intra-process queue.
type ipQueue[T any] struct {
	inprogress int64
	sync.Mutex
	ch   chan struct{}
	elts []T
	pos  int
	pool *sync.Pool
	sz   uint64 // Calculated size (only if calc != nil)
	name string
	m    *sync.Map
	ipQueueOpts[T]
}

type ipQueueOpts[T any] struct {
	mrs  int              // Max recycle size
	calc func(e T) uint64 // Calc function for tracking size
	msz  uint64           // Limit by total calculated size
	mlen int              // Limit by number of entries
}

type ipQueueOpt[T any] func(*ipQueueOpts[T])

// This option allows to set the maximum recycle size when attempting
// to put back a slice to the pool.
func ipqMaxRecycleSize[T any](max int) ipQueueOpt[T] {
	return func(o *ipQueueOpts[T]) {
		o.mrs = max
	}
}

// This option enables total queue size counting by passing in a function
// that evaluates the size of each entry as it is pushed/popped. This option
// enables the size() function.
func ipqSizeCalculation[T any](calc func(e T) uint64) ipQueueOpt[T] {
	return func(o *ipQueueOpts[T]) {
		o.calc = calc
	}
}

// This option allows setting the maximum queue size. Once the limit is
// reached, then push() will stop returning true and no more entries will
// be stored until some more are popped. The ipQueue_SizeCalculation must
// be provided for this to work.
func ipqLimitBySize[T any](max uint64) ipQueueOpt[T] {
	return func(o *ipQueueOpts[T]) {
		o.msz = max
	}
}

// This option allows setting the maximum queue length. Once the limit is
// reached, then push() will stop returning true and no more entries will
// be stored until some more are popped.
func ipqLimitByLen[T any](max int) ipQueueOpt[T] {
	return func(o *ipQueueOpts[T]) {
		o.mlen = max
	}
}

var errIPQLenLimitReached = errors.New("IPQ len limit reached")
var errIPQSizeLimitReached = errors.New("IPQ size limit reached")

func newIPQueue[T any](s *Server, name string, opts ...ipQueueOpt[T]) *ipQueue[T] {
	q := &ipQueue[T]{
		ch: make(chan struct{}, 1),
		pool: &sync.Pool{
			New: func() any {
				// Reason we use pointer to slice instead of slice is explained
				// here: https://staticcheck.io/docs/checks#SA6002
				res := make([]T, 0, 32)
				return &res
			},
		},
		name: name,
		m:    &s.ipQueues,
		ipQueueOpts: ipQueueOpts[T]{
			mrs: ipQueueDefaultMaxRecycleSize,
		},
	}
	for _, o := range opts {
		o(&q.ipQueueOpts)
	}
	s.ipQueues.Store(name, q)
	return q
}

// Add the element `e` to the queue, notifying the queue channel's `ch` if the
// entry is the first to be added, and returns the length of the queue after
// this element is added.
func (q *ipQueue[T]) push(e T) (int, error) {
	q.Lock()
	l := len(q.elts) - q.pos
	if q.mlen > 0 && l == q.mlen {
		q.Unlock()
		return l, errIPQLenLimitReached
	}
	if q.calc != nil {
		sz := q.calc(e)
		if q.msz > 0 && q.sz+sz > q.msz {
			q.Unlock()
			return l, errIPQSizeLimitReached
		}
		q.sz += sz
	}
	if q.elts == nil {
		// What comes out of the pool is already of size 0, so no need for [:0].
		q.elts = *(q.pool.Get().(*[]T))
	}
	q.elts = append(q.elts, e)
	q.Unlock()
	if l == 0 {
		select {
		case q.ch <- struct{}{}:
		default:
		}
	}
	return l + 1, nil
}

// Add all elements yielded by seq to the queue while holding the queue
// lock, preventing other producers from pushing interleaving elements.
// On success, it returns the queue length after adding all yielded elements.
// If a queue limit is reached, no yielded elements are retained, and it
// returns the unchanged queue length and the first limit error.
func (q *ipQueue[T]) pushMany(seq iter.Seq[T]) (int, error) {
	q.Lock()
	l, added, start := len(q.elts)-q.pos, 0, len(q.elts)
	initialSize := q.sz
	revert := func() {
		clear(q.elts[start:])
		q.elts = q.elts[:start]
		q.sz, added = initialSize, 0
	}
	defer func() {
		q.Unlock()
		if l == 0 && added > 0 {
			select {
			case q.ch <- struct{}{}:
			default:
			}
		}
	}()

	for e := range seq {
		if q.mlen > 0 && l+added == q.mlen {
			revert()
			return l, errIPQLenLimitReached
		}
		if q.calc != nil {
			sz := q.calc(e)
			if q.msz > 0 && q.sz+sz > q.msz {
				revert()
				return l, errIPQSizeLimitReached
			}
			q.sz += sz
		}
		if q.elts == nil {
			// What comes out of the pool is already of size 0, so no need for [:0].
			q.elts = *(q.pool.Get().(*[]T))
		}
		q.elts = append(q.elts, e)
		added++
	}
	return l + added, nil
}

// Returns the whole list of elements currently present in the queue,
// emptying the queue. This should be called after receiving a notification
// from the queue's `ch` notification channel that indicates that there
// is something in the queue.
// However, in cases where `drain()` may be called from another go
// routine, it is possible that a routine is notified that there is
// something, but by the time it calls `pop()`, the drain() would have
// emptied the queue. So the caller should never assume that pop() will
// return a slice of 1 or more, it could return `nil`.
func (q *ipQueue[T]) pop() []T {
	if q == nil {
		return nil
	}
	q.Lock()
	if len(q.elts)-q.pos == 0 {
		q.Unlock()
		return nil
	}
	var elts []T
	if q.pos == 0 {
		elts = q.elts
	} else {
		elts = q.elts[q.pos:]
	}
	q.elts, q.pos, q.sz = nil, 0, 0
	atomic.AddInt64(&q.inprogress, int64(len(elts)))
	q.Unlock()
	return elts
}

// Returns the first element from the queue, if any. See comment above
// regarding calling after being notified that there is something and
// the use of drain(). In short, the caller should always check the
// boolean return value to ensure that the value is genuine and not a
// default empty value.
func (q *ipQueue[T]) popOne() (T, bool) {
	q.Lock()
	l := len(q.elts) - q.pos
	if l == 0 {
		q.Unlock()
		var empty T
		return empty, false
	}
	e := q.elts[q.pos]
	if l--; l > 0 {
		q.pos++
		if q.calc != nil {
			q.sz -= q.calc(e)
		}
		// We need to re-signal
		select {
		case q.ch <- struct{}{}:
		default:
		}
	} else {
		// We have just emptied the queue, so we can reuse unless it is too big.
		if cap(q.elts) <= q.mrs {
			q.elts = q.elts[:0]
		} else {
			q.elts = nil
		}
		q.pos, q.sz = 0, 0
	}
	q.Unlock()
	return e, true
}

// After a pop(), the slice can be recycled for the next push() when
// a first element is added to the queue.
// This will also decrement the "in progress" count with the length
// of the slice.
// WARNING: The caller MUST never reuse `elts`.
func (q *ipQueue[T]) recycle(elts *[]T) {
	// If invoked with a nil list, nothing to do.
	if elts == nil || *elts == nil {
		return
	}
	// Update the in progress count.
	if len(*elts) > 0 {
		atomic.AddInt64(&q.inprogress, int64(-(len(*elts))))
	}
	// We also don't want to recycle huge slices, so check against the max.
	// q.mrs is normally immutable but can be changed, in a safe way, in some tests.
	if cap(*elts) > q.mrs {
		return
	}
	(*elts) = (*elts)[:0]
	q.pool.Put(elts)
}

// Returns the current length of the queue.
func (q *ipQueue[T]) len() int {
	q.Lock()
	defer q.Unlock()
	return len(q.elts) - q.pos
}

// Returns the calculated size of the queue (if ipQueue_SizeCalculation has been
// passed in), otherwise returns zero.
func (q *ipQueue[T]) size() uint64 {
	q.Lock()
	defer q.Unlock()
	return q.sz
}

// Empty the queue and consumes the notification signal if present.
// Returns the number of items that were drained from the queue.
// Note that this could cause a reader go routine that has been
// notified that there is something in the queue (reading from queue's `ch`)
// may then get nothing if `drain()` is invoked before the `pop()` or `popOne()`.
func (q *ipQueue[T]) drain() int {
	if q == nil {
		return 0
	}
	q.Lock()
	olen := len(q.elts) - q.pos
	q.elts, q.pos, q.sz = nil, 0, 0
	// Consume the signal if it was present to reduce the chance of a reader
	// routine to be think that there is something in the queue...
	select {
	case <-q.ch:
	default:
	}
	q.Unlock()
	return olen
}

// Since the length of the queue goes to 0 after a pop(), it is good to
// have an insight on how many elements are yet to be processed after a pop().
// For that reason, the queue maintains a count of elements returned through
// the pop() API. When the caller will call q.recycle(), this count will
// be reduced by the size of the slice returned by pop().
func (q *ipQueue[T]) inProgress() int64 {
	return atomic.LoadInt64(&q.inprogress)
}

// Remove this queue from the server's map of ipQueues.
// All ipQueue operations (such as push/pop/etc..) are still possible.
func (q *ipQueue[T]) unregister() {
	if q == nil {
		return
	}
	q.m.Delete(q.name)
}

```

### Core Architecture Module: `server/stree/util.go`
```
// Copyright 2023-2026 The NATS Authors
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

package stree

// For subject matching.
const (
	pwc  = '*'
	fwc  = '>'
	tsep = '.'
)

// Determine index of common prefix. No match at all is 0, etc.
func commonPrefixLen(s1, s2 []byte) int {
	limit := min(len(s1), len(s2))
	var i int
	for ; i < limit; i++ {
		if s1[i] != s2[i] {
			break
		}
	}
	return i
}

type position interface{ int | uint16 }

// No pivot available.
const noPivot = byte(127)

// Can return 127 (DEL) if we have all the subject as prefixes.
// We used to use 0, but when that was in the subject would cause infinite recursion in some situations.
func pivot[N position](subject []byte, pos N) byte {
	if int(pos) >= len(subject) {
		return noPivot
	}
	return subject[pos]
}

```

### Core Architecture Module: `server/util.go`
```
// Copyright 2012-2026 The NATS Authors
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

package server

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"math"
	"math/bits"
	"net"
	"net/url"
	"reflect"
	"runtime"
	"strconv"
	"strings"
	"time"
)

// This map is used to store URLs string as the key with a reference count as
// the value. This is used to handle gossiped URLs such as connect_urls, etc..
type refCountedUrlSet map[string]int

// Ascii numbers 0-9
const (
	asciiZero = 48
	asciiNine = 57
)

func versionComponents(version string) (major, minor, patch int, err error) {
	m := semVerRe.FindStringSubmatch(version)
	if len(m) == 0 {
		return 0, 0, 0, errors.New("invalid semver")
	}
	major, err = strconv.Atoi(m[1])
	if err != nil {
		return -1, -1, -1, err
	}
	minor, err = strconv.Atoi(m[2])
	if err != nil {
		return -1, -1, -1, err
	}
	patch, err = strconv.Atoi(m[3])
	if err != nil {
		return -1, -1, -1, err
	}
	return major, minor, patch, err
}

func versionAtLeastCheckError(version string, emajor, eminor, epatch int) (bool, error) {
	major, minor, patch, err := versionComponents(version)
	if err != nil {
		return false, err
	}
	if major > emajor ||
		(major == emajor && minor > eminor) ||
		(major == emajor && minor == eminor && patch >= epatch) {
		return true, nil
	}
	return false, err
}

func versionAtLeast(version string, emajor, eminor, epatch int) bool {
	res, _ := versionAtLeastCheckError(version, emajor, eminor, epatch)
	return res
}

// parseSize expects decimal positive numbers. We
// return -1 to signal error.
func parseSize(d []byte) (n int) {
	const maxParseSizeLen = 9 //999M

	l := len(d)
	if l == 0 || l > maxParseSizeLen {
		return -1
	}
	var (
		i   int
		dec byte
	)

	// Note: Use `goto` here to avoid for loop in order
	// to have the function be inlined.
	// See: https://github.com/golang/go/issues/14768
loop:
	dec = d[i]
	if dec < asciiZero || dec > asciiNine {
		return -1
	}
	n = n*10 + (int(dec) - asciiZero)

	i++
	if i < l {
		goto loop
	}
	return n
}

// Largest queue weight parseSize accepts on the wire.
const maxQueueWeight = 999_999_999

// Converts a queue weight total to the weight sent to a route or leaf.
func queueWeight(n int64) int32 {
	return int32(min(n, maxQueueWeight))
}

// parseInt64 expects decimal positive numbers. We
// return -1 to signal error
func parseInt64(d []byte) (n int64) {
	if len(d) == 0 {
		return -1
	}
	for _, dec := range d {
		if dec < asciiZero || dec > asciiNine {
			return -1
		}
		n = n*10 + (int64(dec) - asciiZero)
	}
	return n
}

// parseUint64 expects decimal positive numbers. Returns the value and true on success,
// or 0 and false on invalid input or overflow.
func parseUint64(d []byte) (uint64, bool) {
	if len(d) == 0 {
		return 0, false
	}
	var n uint64
	for _, dec := range d {
		if dec < asciiZero || dec > asciiNine {
			return 0, false
		}
		digit := uint64(dec) - asciiZero
		if n > math.MaxUint64/10 || (n == math.MaxUint64/10 && digit > math.MaxUint64%10) {
			return 0, false
		}
		n = n*10 + digit
	}
	return n, true
}

// Helper to move from float seconds to time.Duration
func secondsToDuration(seconds float64) time.Duration {
	ttl := seconds * float64(time.Second)
	return time.Duration(ttl)
}

// Parse a host/port string with a default port to use
// if none (or 0 or -1) is specified in `hostPort` string.
func parseHostPort(hostPort string, defaultPort int) (host string, port int, err error) {
	if hostPort != "" {
		host, sPort, err := net.SplitHostPort(hostPort)
		if ae, ok := err.(*net.AddrError); ok && strings.Contains(ae.Err, "missing port") {
			// try appending the current port
			host, sPort, err = net.SplitHostPort(fmt.Sprintf("%s:%d", hostPort, defaultPort))
		}
		if err != nil {
			return "", -1, err
		}
		port, err = strconv.Atoi(strings.TrimSpace(sPort))
		if err != nil {
			return "", -1, err
		}
		if port == 0 || port == -1 {
			port = defaultPort
		}
		return strings.TrimSpace(host), port, nil
	}
	return "", -1, errors.New("no hostport specified")
}

// Parse a comma-separated list of host/port strings, using defaultPort when one has no port.
func parseHostPorts(hostPorts string, defaultPort int) ([]hostPort, error) {
	var hps []hostPort
	for _, hp := range strings.Split(hostPorts, ",") {
		// Trim first, a leading space hides the brackets of an IPv6 address.
		host, port, err := parseHostPort(strings.TrimSpace(hp), defaultPort)
		if err != nil {
			return nil, err
		}
		hps = append(hps, hostPort{host, port})
	}
	return hps, nil
}

// Returns true if URL u1 represents the same URL than u2,
// false otherwise.
func urlsAreEqual(u1, u2 *url.URL) bool {
	return reflect.DeepEqual(u1, u2)
}

// comma produces a string form of the given number in base 10 with
// commas after every three orders of magnitude.
//
// e.g. comma(834142) -> 834,142
//
// This function was copied from the github.com/dustin/go-humanize
// package (MIT License) and is Copyright Dustin Sallings <dustin@spy.net>
func comma(v int64) string {
	sign := ""

	// Min int64 can't be negated to a usable value, so it has to be special cased.
	if v == math.MinInt64 {
		return "-9,223,372,036,854,775,808"
	}

	if v < 0 {
		sign = "-"
		v = 0 - v
	}

	parts := []string{"", "", "", "", "", "", ""}
	j := len(parts) - 1

	for v > 999 {
		parts[j] = strconv.FormatInt(v%1000, 10)
		switch len(parts[j]) {
		case 2:
			parts[j] = "0" + parts[j]
		case 1:
			parts[j] = "00" + parts[j]
		}
		v = v / 1000
		j--
	}
	parts[j] = strconv.Itoa(int(v))
	return sign + strings.Join(parts[j:], ",")
}

// Adds urlStr to the given map. If the string was already present, simply
// bumps the reference count.
// Returns true only if it was added for the first time.
func (m refCountedUrlSet) addUrl(urlStr string) bool {
	m[urlStr]++
	return m[urlStr] == 1
}

// Removes urlStr from the given map. If the string is not present, nothing
// is done and false is returned.
// If the string was present, its reference count is decreased. Returns true
// if this was the last reference, false otherwise.
func (m refCountedUrlSet) removeUrl(urlStr string) bool {
	removed := false
	if ref, ok := m[urlStr]; ok {
		if ref == 1 {
			removed = true
			delete(m, urlStr)
		} else {
			m[urlStr]--
		}
	}
	return removed
}

// Returns the unique URLs in this map as a slice
func (m refCountedUrlSet) getAsStringSlice() []string {
	a := make([]string, 0, len(m))
	for u := range m {
		a = append(a, u)
	}
	return a
}

// natsListenConfig provides a common configuration to match the one used by
// net.Listen() but with our own defaults.
// Go 1.13 introduced default-on TCP keepalives with aggressive timings and
// there's no sane portable way in Go with stdlib to split the initial timer
// from the retry timer.  Linux/BSD defaults are 2hrs/75s and Go sets both
// to 15s; the issue re making them indepedently tunable has been open since
// 2014 and this code here is being written in 2020.
// The NATS protocol has its own L7 PING/PONG keepalive system and the Go
// defaults are inappropriate for IoT deployment scenarios.
// Replace any NATS-protocol calls to net.Listen(...) with
// natsListenConfig.Listen(ctx,...) or use natsListen(); leave calls for HTTP
// monitoring, etc, on the default.
var natsListenConfig = &net.ListenConfig{
	KeepAlive: -1,
}

// natsListen() is the same as net.Listen() except that TCP keepalives are
// disabled (to match Go's behavior before Go 1.13).
func natsListen(network, address string) (net.Listener, error) {
	return natsListenConfig.Listen(context.Background(), network, address)
}

// natsDialTimeout is the same as net.DialTimeout() except the TCP keepalives
// are disabled (to match Go's behavior before Go 1.13).
func natsDialTimeout(network, address string, timeout time.Duration) (net.Conn, error) {
	d := net.Dialer{
		Timeout:   timeout,
		KeepAlive: -1,
	}
	return d.Dial(network, address)
}

// redactURLList() returns a copy of a list of URL pointers where each item
// in the list will either be the same pointer if the URL does not contain a
// password, or to a new object if there is a password.
// The intended use-case is for logging lists of URLs safely.
func redactURLList(unredacted []*url.URL) []*url.URL {
	r := make([]*url.URL, len(unredacted))
	// In the common case of no passwords, if we don't let the new object leave
	// this function then GC should be easier.
	needCopy := false
	for i := range unredacted {
		if unredacted[i] == nil {
			r[i] = nil
			continue
		}
		if _, has := unredacted[i].User.Password(); !has {
			r[i] = unredacted[i]
			continue
		}
		needCopy = true
		ru := *unredacted[i]
		ru.User = url.UserPassword(ru.User.Username(), "xxxxx")
		r[i] = &ru
	}
	if needCopy {
		return r
	}
	return unredacted
}

// redactURLString() attempts to redact a URL string.
func redactURLString(raw string) string {
	if !strings.ContainsRune(raw, '@') {
		return raw
	}
	u, err := url.Parse(raw)
	if err != nil {
		return raw
	}
	return u.Redacted()
}

// getURLsAsString returns a slice of u.Host from the given slice of url.URL's
func getURLsAsString(urls []*url.URL) []string {
	a := make([]string, 0, len(urls))
	for _, u := range urls {
		a = append(a, u.Host)
	}
	return a
}

// copyBytes make a new slice of the same size as `src` and copy its content.
// If `src` is nil or its length is 0, then this returns `nil`
func copyBytes(src []byte) []byte {
	if len(src) == 0 {
		return nil
	}
	dst := make([]byte, len(src))
	copy(dst, src)
	return dst
}

// copyStrings make a n
```

### Core Architecture Module: `conf/fuzz.go`
```
// Copyright 2020-2025 The NATS Authors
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

//go:build gofuzz

package conf

func Fuzz(data []byte) int {
	_, err := Parse(string(data))
	if err != nil {
		return 0
	}
	return 1
}

```

### Core Architecture Module: `conf/lex.go`
```
// Copyright 2013-2024 The NATS Authors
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

// Customized heavily from
// https://github.com/BurntSushi/toml/blob/master/lex.go, which is based on
// Rob Pike's talk: http://cuddle.googlecode.com/hg/talk/lex.html

// The format supported is less restrictive than today's formats.
// Supports mixed Arrays [], nested Maps {}, multiple comment types (# and //)
// Also supports key value assignments using '=' or ':' or whiteSpace()
//   e.g. foo = 2, foo : 2, foo 2
// maps can be assigned with no key separator as well
// semicolons as value terminators in key/value assignments are optional
//
// see lex_test.go for more examples.

package conf

import (
	"encoding/hex"
	"fmt"
	"strings"
	"unicode"
	"unicode/utf8"
)

type itemType int

const (
	itemError itemType = iota
	itemNIL            // used in the parser to indicate no type
	itemEOF
	itemKey
	itemText
	itemString
	itemBool
	itemInteger
	itemFloat
	itemDatetime
	itemArrayStart
	itemArrayEnd
	itemMapStart
	itemMapEnd
	itemCommentStart
	itemVariable
	itemInclude
)

const (
	eof               = 0
	mapStart          = '{'
	mapEnd            = '}'
	keySepEqual       = '='
	keySepColon       = ':'
	arrayStart        = '['
	arrayEnd          = ']'
	arrayValTerm      = ','
	mapValTerm        = ','
	commentHashStart  = '#'
	commentSlashStart = '/'
	dqStringStart     = '"'
	dqStringEnd       = '"'
	sqStringStart     = '\''
	sqStringEnd       = '\''
	optValTerm        = ';'
	topOptStart       = '{'
	topOptValTerm     = ','
	topOptTerm        = '}'
	blockStart        = '('
	blockEnd          = ')'
	mapEndString      = string(mapEnd)
)

type stateFn func(lx *lexer) stateFn

type lexer struct {
	input string
	start int
	pos   int
	width int
	line  int
	state stateFn
	items chan item

	// A stack of state functions used to maintain context.
	// The idea is to reuse parts of the state machine in various places.
	// For example, values can appear at the top level or within arbitrarily
	// nested arrays. The last state on the stack is used after a value has
	// been lexed. Similarly for comments.
	stack []stateFn

	// Used for processing escapable substrings in double-quoted and raw strings
	stringParts   []string
	stringStateFn stateFn

	// lstart is the start position of the current line.
	lstart int

	// ilstart is the start position of the line from the current item.
	ilstart int
}

type item struct {
	typ  itemType
	val  string
	line int
	pos  int
}

func (lx *lexer) nextItem() item {
	for {
		select {
		case item := <-lx.items:
			return item
		default:
			lx.state = lx.state(lx)
		}
	}
}

func lex(input string) *lexer {
	lx := &lexer{
		input:       input,
		state:       lexTop,
		line:        1,
		items:       make(chan item, 10),
		stack:       make([]stateFn, 0, 10),
		stringParts: []string{},
	}
	return lx
}

func (lx *lexer) push(state stateFn) {
	lx.stack = append(lx.stack, state)
}

func (lx *lexer) pop() stateFn {
	if len(lx.stack) == 0 {
		return lx.errorf("BUG in lexer: no states to pop.")
	}
	li := len(lx.stack) - 1
	last := lx.stack[li]
	lx.stack = lx.stack[0:li]
	return last
}

func (lx *lexer) emit(typ itemType) {
	val := strings.Join(lx.stringParts, "") + lx.input[lx.start:lx.pos]
	// Position of item in line where it started.
	pos := lx.pos - lx.ilstart - len(val)
	lx.items <- item{typ, val, lx.line, pos}
	lx.start = lx.pos
	lx.ilstart = lx.lstart
}

func (lx *lexer) emitString() {
	var finalString string
	if len(lx.stringParts) > 0 {
		finalString = strings.Join(lx.stringParts, "") + lx.input[lx.start:lx.pos]
		lx.stringParts = []string{}
	} else {
		finalString = lx.input[lx.start:lx.pos]
	}
	// Position of string in line where it started.
	pos := lx.pos - lx.ilstart - len(finalString)
	lx.items <- item{itemString, finalString, lx.line, pos}
	lx.start = lx.pos
	lx.ilstart = lx.lstart
}

func (lx *lexer) addCurrentStringPart(offset int) {
	lx.stringParts = append(lx.stringParts, lx.input[lx.start:lx.pos-offset])
	lx.start = lx.pos
}

func (lx *lexer) addStringPart(s string) stateFn {
	lx.stringParts = append(lx.stringParts, s)
	lx.start = lx.pos
	return lx.stringStateFn
}

func (lx *lexer) hasEscapedParts() bool {
	return len(lx.stringParts) > 0
}

func (lx *lexer) next() (r rune) {
	if lx.pos >= len(lx.input) {
		lx.width = 0
		return eof
	}

	if lx.input[lx.pos] == '\n' {
		lx.line++

		// Mark start position of current line.
		lx.lstart = lx.pos
	}
	r, lx.width = utf8.DecodeRuneInString(lx.input[lx.pos:])
	lx.pos += lx.width

	return r
}

// ignore skips over the pending input before this point.
func (lx *lexer) ignore() {
	lx.start = lx.pos
	lx.ilstart = lx.lstart
}

// backup steps back one rune. Can be called only once per call of next.
func (lx *lexer) backup() {
	lx.pos -= lx.width
	if lx.pos < len(lx.input) && lx.input[lx.pos] == '\n' {
		lx.line--
	}
}

// peek returns but does not consume the next rune in the input.
func (lx *lexer) peek() rune {
	r := lx.next()
	lx.backup()
	return r
}

// errorf stops all lexing by emitting an error and returning `nil`.
// Note that any value that is a character is escaped if it's a special
// character (new lines, tabs, etc.).
func (lx *lexer) errorf(format string, values ...any) stateFn {
	for i, value := range values {
		if v, ok := value.(rune); ok {
			values[i] = escapeSpecial(v)
		}
	}

	// Position of error in current line.
	pos := lx.pos - lx.lstart
	lx.items <- item{
		itemError,
		fmt.Sprintf(format, values...),
		lx.line,
		pos,
	}
	return nil
}

// lexTop consumes elements at the top level of data structure.
func lexTop(lx *lexer) stateFn {
	r := lx.next()
	if unicode.IsSpace(r) {
		return lexSkip(lx, lexTop)
	}

	switch r {
	case topOptStart:
		lx.push(lexTop)
		return lexSkip(lx, lexBlockStart)
	case commentHashStart:
		lx.push(lexTop)
		return lexCommentStart
	case commentSlashStart:
		rn := lx.next()
		if rn == commentSlashStart {
			lx.push(lexTop)
			return lexCommentStart
		}
		lx.backup()
		fallthrough
	case eof:
		if lx.pos > lx.start {
			return lx.errorf("Unexpected EOF.")
		}
		lx.emit(itemEOF)
		return nil
	}

	// At this point, the only valid item can be a key, so we back up
	// and let the key lexer do the rest.
	lx.backup()
	lx.push(lexTopValueEnd)
	return lexKeyStart
}

// lexTopValueEnd is entered whenever a top-level value has been consumed.
// It must see only whitespace, and will turn back to lexTop upon a new line.
// If it sees EOF, it will quit the lexer successfully.
func lexTopValueEnd(lx *lexer) stateFn {
	r := lx.next()
	switch {
	case r == commentHashStart:
		// a comment will read to a new line for us.
		lx.push(lexTop)
		return lexCommentStart
	case r == commentSlashStart:
		rn := lx.next()
		if rn == commentSlashStart {
			lx.push(lexTop)
			return lexCommentStart
		}
		lx.backup()
		fallthrough
	case isWhitespace(r):
		return lexTopValueEnd
	case isNL(r) || r == eof || r == optValTerm || r == topOptValTerm || r == topOptTerm:
		lx.ignore()
		return lexTop
	}
	return lx.errorf("Expected a top-level value to end with a new line, "+
		"comment or EOF, but got '%v' instead.", r)
}

func lexBlockStart(lx *lexer) stateFn {
	r := lx.next()
	if unicode.IsSpace(r) {
		return lexSkip(lx, lexBlockStart)
	}

	switch r {
	case topOptStart:
		lx.push(lexBlockEnd)
		return lexSkip(lx, lexBlockStart)
	case topOptTerm:
		lx.ignore()
		return lx.pop()
	case commentHashStart:
		lx.push(lexBlockStart)
		return lexCommentStart
	case commentSlashStart:
		rn := lx.next()
		if rn == commentSlashStart {
			lx.push(lexBlockStart)
			return lexCommentStart
		}
		lx.backup()
		fallthrough
	case eof:
		if lx.pos > lx.start {
			return lx.errorf("Unexpected EOF.")
		}
		lx.emit(itemEOF)
		return nil
	}

	// At this point, the only valid item can be a key, so we back up
	// and let the key lexer do the rest.
	lx.backup()
	lx.push(lexBlockValueEnd)
	return lexKeyStart
}

// lexBlockValueEnd is entered whenever a block-level value has been consumed.
// It must see only whitespace, and will turn back to lexBlockStart upon a new line.
// If it sees EOF, it will quit the lexer successfully.
func lexBlockValueEnd(lx *lexer) stateFn {
	r := lx.next()
	switch {
	case r == commentHashStart:
		// a comment will read to a new line for us.
		lx.push(lexBlockValueEnd)
		return lexCommentStart
	case r == commentSlashStart:
		rn := lx.next()
		if rn == commentSlashStart {
			lx.push(lexBlockValueEnd)
			return lexCommentStart
		}
		lx.backup()
		fallthrough
	case isWhitespace(r):
		return lexBlockValueEnd
	case isNL(r) || r == optValTerm || r == topOptValTerm:
		lx.ignore()
		return lexBlockStart
	case r == topOptTerm:
		lx.backup()
		return lexBlockEnd
	}
	return lx.errorf("Expected a block-level value to end with a new line, "+
		"comment or EOF, but got '%v' instead.", r)
}

// lexBlockEnd is entered whenever a block-level value has been consumed.
// It must see only whitespace, and will turn back to lexTop upon a "}".
func lexBlockEnd(lx *lexer) stateFn {
	r := lx.next()
	switch {
	case r == commentHashStart:
		// a comment will read to a new line for us.
		lx.push(lexBlockStart)
		return lexCommentStart
	case r == commentSlashStart:
		rn := lx.next()
		if rn == commentSlashStart {
			lx.push(lexBlockStart)
			return lexCommentStart
		}
		lx.backup()
		fallthrough
	case isNL(r) || isWhitespace(r):
		return lexBlockEnd
	case r == optValTerm || r == topOptValTerm:
		lx.ignore()
		return lexBlockStart
	case r == topOptTerm:
		lx.ignore()
		return lx.pop()
	}
	return lx
```

### Core Architecture Module: `conf/parse.go`
```
// Copyright 2013-2026 The NATS Authors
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

// Package conf supports a configuration file format used by gnatsd. It is
// a flexible format that combines the best of traditional
// configuration formats and newer styles such as JSON and YAML.
package conf

// The format supported is less restrictive than today's formats.
// Supports mixed Arrays [], nested Maps {}, multiple comment types (# and //)
// Also supports key value assignments using '=' or ':' or whiteSpace()
//   e.g. foo = 2, foo : 2, foo 2
// maps can be assigned with no key separator as well
// semicolons as value terminators in key/value assignments are optional
//
// see parse_test.go for more examples.

import (
	"crypto/sha256"
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"time"
	"unicode"
)

const _EMPTY_ = ""

type parser struct {
	mapping map[string]any
	lx      *lexer

	// The current scoped context, can be array or map
	ctx any

	// stack of contexts, either map or array/slice stack
	ctxs []any

	// Keys stack
	keys []string

	// Keys stack as items
	ikeys []item

	// The config file path, empty by default.
	fp string

	// pedantic reports error when configuration is not correct.
	pedantic bool

	// Tracks environment variable references, to avoid cycles
	envVarReferences map[string]bool
}

// Parse will return a map of keys to any, although concrete types
// underly them. The values supported are string, bool, int64, float64, DateTime.
// Arrays and nested Maps are also supported.
func Parse(data string) (map[string]any, error) {
	p, err := parse(data, "", false)
	if err != nil {
		return nil, err
	}
	return p.mapping, nil
}

// ParseWithChecks is equivalent to Parse but runs in pedantic mode.
func ParseWithChecks(data string) (map[string]any, error) {
	p, err := parse(data, "", true)
	if err != nil {
		return nil, err
	}
	return p.mapping, nil
}

// ParseFile is a helper to open file, etc. and parse the contents.
func ParseFile(fp string) (map[string]any, error) {
	data, err := os.ReadFile(fp)
	if err != nil {
		return nil, fmt.Errorf("error opening config file: %v", err)
	}

	p, err := parse(string(data), fp, false)
	if err != nil {
		return nil, err
	}
	return p.mapping, nil
}

// ParseFileWithChecks is equivalent to ParseFile but runs in pedantic mode.
func ParseFileWithChecks(fp string) (map[string]any, error) {
	data, err := os.ReadFile(fp)
	if err != nil {
		return nil, err
	}

	p, err := parse(string(data), fp, true)
	if err != nil {
		return nil, err
	}

	return p.mapping, nil
}

// configDigest returns a digest for the parsed config.
func configDigest(m map[string]any) (string, error) {
	digest := sha256.New()
	e := json.NewEncoder(digest)
	if err := e.Encode(m); err != nil {
		return _EMPTY_, err
	}
	return fmt.Sprintf("sha256:%x", digest.Sum(nil)), nil
}

// ParseFileWithChecksDigest returns the processed config and a digest
// that represents the configuration.
func ParseFileWithChecksDigest(fp string) (map[string]any, string, error) {
	m, err := ParseFileWithChecks(fp)
	if err != nil {
		return nil, _EMPTY_, err
	}
	digest, err := configDigest(m)
	if err != nil {
		return nil, _EMPTY_, err
	}
	return m, digest, nil
}

type token struct {
	item         item
	value        any
	usedVariable bool
	sourceFile   string
}

func (t *token) MarshalJSON() ([]byte, error) {
	return json.Marshal(t.value)
}

func (t *token) Value() any {
	return t.value
}

func (t *token) Line() int {
	return t.item.line
}

func (t *token) IsUsedVariable() bool {
	return t.usedVariable
}

func (t *token) SourceFile() string {
	return t.sourceFile
}

func (t *token) Position() int {
	return t.item.pos
}

func newParser(data, fp string, pedantic bool) *parser {
	return &parser{
		mapping:          make(map[string]any),
		lx:               lex(data),
		ctxs:             make([]any, 0, 4),
		keys:             make([]string, 0, 4),
		ikeys:            make([]item, 0, 4),
		fp:               filepath.Dir(fp),
		pedantic:         pedantic,
		envVarReferences: make(map[string]bool),
	}
}

func parse(data, fp string, pedantic bool) (*parser, error) {
	p := newParser(data, fp, pedantic)
	if err := p.parse(fp); err != nil {
		return nil, err
	}
	return p, nil
}

func parseEnv(data string, parent *parser) (*parser, error) {
	p := newParser(data, "", false)
	p.envVarReferences = parent.envVarReferences
	if err := p.parse(""); err != nil {
		return nil, err
	}
	return p, nil
}

func (p *parser) parse(fp string) error {
	p.pushContext(p.mapping)

	var prevItem item
	for {
		it := p.next()
		if it.typ == itemEOF {
			// Here we allow the final character to be a bracket '}'
			// in order to support JSON like configurations.
			if prevItem.typ == itemKey && prevItem.val != mapEndString {
				return fmt.Errorf("config is invalid (%s:%d:%d)", fp, it.line, it.pos)
			}
			break
		}
		prevItem = it
		if err := p.processItem(it, fp); err != nil {
			return err
		}
	}
	return nil
}

func (p *parser) next() item {
	return p.lx.nextItem()
}

func (p *parser) pushContext(ctx any) {
	p.ctxs = append(p.ctxs, ctx)
	p.ctx = ctx
}

func (p *parser) popContext() any {
	if len(p.ctxs) == 0 {
		panic("BUG in parser, context stack empty")
	}
	li := len(p.ctxs) - 1
	last := p.ctxs[li]
	p.ctxs = p.ctxs[0:li]
	p.ctx = p.ctxs[len(p.ctxs)-1]
	return last
}

func (p *parser) pushKey(key string) {
	p.keys = append(p.keys, key)
}

func (p *parser) popKey() string {
	if len(p.keys) == 0 {
		panic("BUG in parser, keys stack empty")
	}
	li := len(p.keys) - 1
	last := p.keys[li]
	p.keys = p.keys[0:li]
	return last
}

func (p *parser) pushItemKey(key item) {
	p.ikeys = append(p.ikeys, key)
}

func (p *parser) popItemKey() item {
	if len(p.ikeys) == 0 {
		panic("BUG in parser, item keys stack empty")
	}
	li := len(p.ikeys) - 1
	last := p.ikeys[li]
	p.ikeys = p.ikeys[0:li]
	return last
}

func (p *parser) processItem(it item, fp string) error {
	setValue := func(it item, v any) {
		if p.pedantic {
			p.setValue(&token{it, v, false, fp})
		} else {
			p.setValue(v)
		}
	}

	switch it.typ {
	case itemError:
		return fmt.Errorf("Parse error on line %d: '%s'", it.line, it.val)
	case itemKey:
		// Keep track of the keys as items and strings,
		// we do this in order to be able to still support
		// includes without many breaking changes.
		p.pushKey(it.val)

		if p.pedantic {
			p.pushItemKey(it)
		}
	case itemMapStart:
		newCtx := make(map[string]any)
		p.pushContext(newCtx)
	case itemMapEnd:
		setValue(it, p.popContext())
	case itemString:
		// FIXME(dlc) sanitize string?
		setValue(it, it.val)
	case itemInteger:
		lastDigit := 0
		for _, r := range it.val {
			if !unicode.IsDigit(r) && r != '-' {
				break
			}
			lastDigit++
		}
		numStr := it.val[:lastDigit]
		num, err := strconv.ParseInt(numStr, 10, 64)
		if err != nil {
			if e, ok := err.(*strconv.NumError); ok &&
				e.Err == strconv.ErrRange {
				return fmt.Errorf("integer '%s' is out of the range", it.val)
			}
			return fmt.Errorf("expected integer, but got '%s'", it.val)
		}
		// Process a suffix
		suffix := strings.ToLower(strings.TrimSpace(it.val[lastDigit:]))

		switch suffix {
		case "":
			setValue(it, num)
		case "k":
			setValue(it, num*1000)
		case "kb", "ki", "kib":
			setValue(it, num*1024)
		case "m":
			setValue(it, num*1000*1000)
		case "mb", "mi", "mib":
			setValue(it, num*1024*1024)
		case "g":
			setValue(it, num*1000*1000*1000)
		case "gb", "gi", "gib":
			setValue(it, num*1024*1024*1024)
		case "t":
			setValue(it, num*1000*1000*1000*1000)
		case "tb", "ti", "tib":
			setValue(it, num*1024*1024*1024*1024)
		case "p":
			setValue(it, num*1000*1000*1000*1000*1000)
		case "pb", "pi", "pib":
			setValue(it, num*1024*1024*1024*1024*1024)
		case "e":
			setValue(it, num*1000*1000*1000*1000*1000*1000)
		case "eb", "ei", "eib":
			setValue(it, num*1024*1024*1024*1024*1024*1024)
		}
	case itemFloat:
		num, err := strconv.ParseFloat(it.val, 64)
		if err != nil {
			if e, ok := err.(*strconv.NumError); ok &&
				e.Err == strconv.ErrRange {
				return fmt.Errorf("float '%s' is out of the range", it.val)
			}
			return fmt.Errorf("expected float, but got '%s'", it.val)
		}
		setValue(it, num)
	case itemBool:
		switch strings.ToLower(it.val) {
		case "true", "yes", "on":
			setValue(it, true)
		case "false", "no", "off":
			setValue(it, false)
		default:
			return fmt.Errorf("expected boolean value, but got '%s'", it.val)
		}

	case itemDatetime:
		dt, err := time.Parse("2006-01-02T15:04:05Z", it.val)
		if err != nil {
			return fmt.Errorf(
				"expected Zulu formatted DateTime, but got '%s'", it.val)
		}
		setValue(it, dt)
	case itemArrayStart:
		var array = make([]any, 0)
		p.pushContext(array)
	case itemArrayEnd:
		array := p.ctx
		p.popContext()
		setValue(it, array)
	case itemVariable:
		value, found, err := p.lookupVariable(it.val)
		if err != nil {
			return fmt.Errorf("variable reference for '%s' on line %d could not be parsed: %s",
				it.val, it.line, err)
		}
		if !found {
			return fmt.Errorf("variable reference for '%s' on line %d can not be found",
				it.val, it.line)
		}

		if p.pedantic {
			switch tk := value.(type) {
			case *token:
				// Mark the looked up variable as used, and make
				// the variable reference become handled as a token.
				tk.usedVariable = true
				p.setValue(&token{it, tk.Value(), false, fp})
			default:
				// Special case to add position context to bcrypt references.
				p.setValue(&token{it, value, false, fp})
			}
		} else {
			
```

### Core Architecture Module: `internal/antithesis/noop.go`
```
// Copyright 2022-2024 The NATS Authors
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

// This file is used iff the `enable_antithesis_sdk` build tag is not present
//go:build !enable_antithesis_sdk

package antithesis

import (
	"testing"
)

// AssertUnreachable this implementation is a NOOP
func AssertUnreachable(_ testing.TB, _ string, _ map[string]any) {}

// Assert this implementation is a NOOP
func Assert(_ testing.TB, _ bool, _ string, _ map[string]any) {}

```

### Core Architecture Module: `internal/ldap/dn.go`
```
// Copyright (c) 2011-2015 Michael Mitton (mmitton@gmail.com)
// Portions copyright (c) 2015-2016 go-ldap Authors
package ldap

import (
	"bytes"
	"crypto/x509/pkix"
	"encoding/asn1"
	enchex "encoding/hex"
	"errors"
	"fmt"
	"strings"
)

var attributeTypeNames = map[string]string{
	"2.5.4.3":  "CN",
	"2.5.4.5":  "SERIALNUMBER",
	"2.5.4.6":  "C",
	"2.5.4.7":  "L",
	"2.5.4.8":  "ST",
	"2.5.4.9":  "STREET",
	"2.5.4.10": "O",
	"2.5.4.11": "OU",
	"2.5.4.17": "POSTALCODE",
	// FIXME: Add others.
	"0.9.2342.19200300.100.1.25": "DC",
}

// AttributeTypeAndValue represents an attributeTypeAndValue from https://tools.ietf.org/html/rfc4514
type AttributeTypeAndValue struct {
	// Type is the attribute type
	Type string
	// Value is the attribute value
	Value string
}

// RelativeDN represents a relativeDistinguishedName from https://tools.ietf.org/html/rfc4514
type RelativeDN struct {
	Attributes []*AttributeTypeAndValue
}

// DN represents a distinguishedName from https://tools.ietf.org/html/rfc4514
type DN struct {
	RDNs []*RelativeDN
}

// FromCertSubject takes a pkix.Name from a cert and returns a DN
// that uses the same set.  Does not support multi value RDNs.
func FromCertSubject(subject pkix.Name) (*DN, error) {
	dn := &DN{
		RDNs: make([]*RelativeDN, 0),
	}
	for i := len(subject.Names) - 1; i >= 0; i-- {
		name := subject.Names[i]
		oidString := name.Type.String()
		typeName, ok := attributeTypeNames[oidString]
		if !ok {
			return nil, fmt.Errorf("invalid type name: %+v", name)
		}
		v, ok := name.Value.(string)
		if !ok {
			return nil, fmt.Errorf("invalid type value: %+v", v)
		}
		rdn := &RelativeDN{
			Attributes: []*AttributeTypeAndValue{
				{
					Type:  typeName,
					Value: v,
				},
			},
		}
		dn.RDNs = append(dn.RDNs, rdn)
	}
	return dn, nil
}

// FromRawCertSubject takes a raw subject from a certificate
// and uses asn1.Unmarshal to get the individual RDNs in the
// original order, including multi-value RDNs.
func FromRawCertSubject(rawSubject []byte) (*DN, error) {
	dn := &DN{
		RDNs: make([]*RelativeDN, 0),
	}
	var rdns pkix.RDNSequence
	_, err := asn1.Unmarshal(rawSubject, &rdns)
	if err != nil {
		return nil, err
	}

	for i := len(rdns) - 1; i >= 0; i-- {
		rdn := rdns[i]
		if len(rdn) == 0 {
			continue
		}

		r := &RelativeDN{}
		attrs := make([]*AttributeTypeAndValue, 0)
		for j := len(rdn) - 1; j >= 0; j-- {
			atv := rdn[j]

			typeName := ""
			name := atv.Type.String()
			typeName, ok := attributeTypeNames[name]
			if !ok {
				return nil, fmt.Errorf("invalid type name: %+v", name)
			}
			value, ok := atv.Value.(string)
			if !ok {
				return nil, fmt.Errorf("invalid type value: %+v", atv.Value)
			}
			attr := &AttributeTypeAndValue{
				Type:  typeName,
				Value: value,
			}
			attrs = append(attrs, attr)
		}
		r.Attributes = attrs
		dn.RDNs = append(dn.RDNs, r)
	}

	return dn, nil
}

// ParseDN returns a distinguishedName or an error.
// The function respects https://tools.ietf.org/html/rfc4514
func ParseDN(str string) (*DN, error) {
	dn := new(DN)
	dn.RDNs = make([]*RelativeDN, 0)
	rdn := new(RelativeDN)
	rdn.Attributes = make([]*AttributeTypeAndValue, 0)
	buffer := bytes.Buffer{}
	attribute := new(AttributeTypeAndValue)
	escaping := false

	unescapedTrailingSpaces := 0
	stringFromBuffer := func() string {
		s := buffer.String()
		s = s[0 : len(s)-unescapedTrailingSpaces]
		buffer.Reset()
		unescapedTrailingSpaces = 0
		return s
	}

	for i := 0; i < len(str); i++ {
		char := str[i]
		switch {
		case escaping:
			unescapedTrailingSpaces = 0
			escaping = false
			switch char {
			case ' ', '"', '#', '+', ',', ';', '<', '=', '>', '\\':
				buffer.WriteByte(char)
				continue
			}
			// Not a special character, assume hex encoded octet
			if len(str) == i+1 {
				return nil, errors.New("got corrupted escaped character")
			}

			dst := []byte{0}
			n, err := enchex.Decode([]byte(dst), []byte(str[i:i+2]))
			if err != nil {
				return nil, fmt.Errorf("failed to decode escaped character: %s", err)
			} else if n != 1 {
				return nil, fmt.Errorf("expected 1 byte when un-escaping, got %d", n)
			}
			buffer.WriteByte(dst[0])
			i++
		case char == '\\':
			unescapedTrailingSpaces = 0
			escaping = true
		case char == '=':
			attribute.Type = stringFromBuffer()
			// Special case: If the first character in the value is # the following data
			// is BER encoded. Throw an error since not supported right now.
			if len(str) > i+1 && str[i+1] == '#' {
				return nil, errors.New("unsupported BER encoding")
			}
		case char == ',' || char == '+':
			// We're done with this RDN or value, push it
			if len(attribute.Type) == 0 {
				return nil, errors.New("incomplete type, value pair")
			}
			attribute.Value = stringFromBuffer()
			rdn.Attributes = append(rdn.Attributes, attribute)
			attribute = new(AttributeTypeAndValue)
			if char == ',' {
				dn.RDNs = append(dn.RDNs, rdn)
				rdn = new(RelativeDN)
				rdn.Attributes = make([]*AttributeTypeAndValue, 0)
			}
		case char == ' ' && buffer.Len() == 0:
			// ignore unescaped leading spaces
			continue
		default:
			if char == ' ' {
				// Track unescaped spaces in case they are trailing and we need to remove them
				unescapedTrailingSpaces++
			} else {
				// Reset if we see a non-space char
				unescapedTrailingSpaces = 0
			}
			buffer.WriteByte(char)
		}
	}
	if buffer.Len() > 0 {
		if len(attribute.Type) == 0 {
			return nil, errors.New("DN ended with incomplete type, value pair")
		}
		attribute.Value = stringFromBuffer()
		rdn.Attributes = append(rdn.Attributes, attribute)
		dn.RDNs = append(dn.RDNs, rdn)
	}
	return dn, nil
}

// Equal returns true if the DNs are equal as defined by rfc4517 4.2.15 (distinguishedNameMatch).
// Returns true if they have the same number of relative distinguished names
// and corresponding relative distinguished names (by position) are the same.
func (d *DN) Equal(other *DN) bool {
	if len(d.RDNs) != len(other.RDNs) {
		return false
	}
	for i := range d.RDNs {
		if !d.RDNs[i].Equal(other.RDNs[i]) {
			return false
		}
	}
	return true
}

// RDNsMatch returns true if the individual RDNs of the DNs
// are the same regardless of ordering.
func (d *DN) RDNsMatch(other *DN) bool {
	if len(d.RDNs) != len(other.RDNs) {
		return false
	}
	matched := make([]bool, len(other.RDNs))
	for _, irdn := range d.RDNs {
		found := false
		for j, ordn := range other.RDNs {
			if !matched[j] && irdn.Equal(ordn) {
				matched[j] = true
				found = true
				break
			}
		}
		if !found {
			return false
		}
	}
	return true
}

// AncestorOf returns true if the other DN consists of at least one RDN followed by all the RDNs of the current DN.
// "ou=widgets,o=acme.com" is an ancestor of "ou=sprockets,ou=widgets,o=acme.com"
// "ou=widgets,o=acme.com" is not an ancestor of "ou=sprockets,ou=widgets,o=foo.com"
// "ou=widgets,o=acme.com" is not an ancestor of "ou=widgets,o=acme.com"
func (d *DN) AncestorOf(other *DN) bool {
	if len(d.RDNs) >= len(other.RDNs) {
		return false
	}
	// Take the last `len(d.RDNs)` RDNs from the other DN to compare against
	otherRDNs := other.RDNs[len(other.RDNs)-len(d.RDNs):]
	for i := range d.RDNs {
		if !d.RDNs[i].Equal(otherRDNs[i]) {
			return false
		}
	}
	return true
}

// Equal returns true if the RelativeDNs are equal as defined by rfc4517 4.2.15 (distinguishedNameMatch).
// Relative distinguished names are the same if and only if they have the same number of AttributeTypeAndValues
// and each attribute of the first RDN is the same as the attribute of the second RDN with the same attribute type.
// The order of attributes is not significant.
// Case of attribute types is not significant.
func (r *RelativeDN) Equal(other *RelativeDN) bool {
	if len(r.Attributes) != len(other.Attributes) {
		return false
	}
	return r.hasAllAttributes(other.Attributes) && other.hasAllAttributes(r.Attributes)
}

func (r *RelativeDN) hasAllAttributes(attrs []*AttributeTypeAndValue) bool {
	for _, attr := range attrs {
		found := false
		for _, myattr := range r.Attributes {
			if myattr.Equal(attr) {
				found = true
				break
			}
		}
		if !found {
			return false
		}
	}
	return true
}

// Equal returns true if the AttributeTypeAndValue is equivalent to the specified AttributeTypeAndValue
// Case of the attribute type is not significant
func (a *AttributeTypeAndValue) Equal(other *AttributeTypeAndValue) bool {
	return strings.EqualFold(a.Type, other.Type) && a.Value == other.Value
}

```

### Core Architecture Module: `internal/ocsp/ocsp.go`
```
// Copyright 2019-2024 The NATS Authors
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

package testhelper

import (
	"crypto"
	"crypto/tls"
	"crypto/x509"
	"encoding/base64"
	"encoding/pem"
	"fmt"
	"io"
	"net/http"
	"os"
	"strconv"
	"strings"
	"sync"
	"testing"
	"time"

	"golang.org/x/crypto/ocsp"
)

const (
	defaultResponseTTL = 4 * time.Second
	defaultAddress     = "127.0.0.1:8888"
)

func NewOCSPResponderCustomAddress(t *testing.T, issuerCertPEM, issuerKeyPEM string, addr string) *http.Server {
	t.Helper()
	return NewOCSPResponderBase(t, issuerCertPEM, issuerCertPEM, issuerKeyPEM, false, addr, defaultResponseTTL, "")
}

func NewOCSPResponder(t *testing.T, issuerCertPEM, issuerKeyPEM string) *http.Server {
	t.Helper()
	return NewOCSPResponderBase(t, issuerCertPEM, issuerCertPEM, issuerKeyPEM, false, defaultAddress, defaultResponseTTL, "")
}

func NewOCSPResponderDesignatedCustomAddress(t *testing.T, issuerCertPEM, respCertPEM, respKeyPEM string, addr string) *http.Server {
	t.Helper()
	return NewOCSPResponderBase(t, issuerCertPEM, respCertPEM, respKeyPEM, true, addr, defaultResponseTTL, "")
}

func NewOCSPResponderPreferringHTTPMethod(t *testing.T, issuerCertPEM, issuerKeyPEM, method string) *http.Server {
	t.Helper()
	return NewOCSPResponderBase(t, issuerCertPEM, issuerCertPEM, issuerKeyPEM, false, defaultAddress, defaultResponseTTL, method)
}

func NewOCSPResponderCustomTimeout(t *testing.T, issuerCertPEM, issuerKeyPEM string, responseTTL time.Duration) *http.Server {
	t.Helper()
	return NewOCSPResponderBase(t, issuerCertPEM, issuerCertPEM, issuerKeyPEM, false, defaultAddress, responseTTL, "")
}

func NewOCSPResponderBase(t *testing.T, issuerCertPEM, respCertPEM, respKeyPEM string, embed bool, addr string, responseTTL time.Duration, method string) *http.Server {
	t.Helper()
	var mu sync.Mutex
	status := make(map[string]int)

	issuerCert := parseCertPEM(t, issuerCertPEM)
	respCert := parseCertPEM(t, respCertPEM)
	respKey := parseKeyPEM(t, respKeyPEM)

	mux := http.NewServeMux()
	// The "/statuses/" endpoint is for directly setting a key-value pair in
	// the CA's status database.
	mux.HandleFunc("/statuses/", func(rw http.ResponseWriter, r *http.Request) {
		defer r.Body.Close()

		key := r.URL.Path[len("/statuses/"):]
		switch r.Method {
		case "GET":
			mu.Lock()
			n, ok := status[key]
			if !ok {
				n = ocsp.Unknown
			}
			mu.Unlock()

			fmt.Fprintf(rw, "%s %d", key, n)
		case "POST":
			data, err := io.ReadAll(r.Body)
			if err != nil {
				http.Error(rw, err.Error(), http.StatusBadRequest)
				return
			}

			n, err := strconv.Atoi(string(data))
			if err != nil {
				http.Error(rw, err.Error(), http.StatusBadRequest)
				return
			}

			mu.Lock()
			status[key] = n
			mu.Unlock()

			fmt.Fprintf(rw, "%s %d", key, n)
		default:
			http.Error(rw, "Method Not Allowed", http.StatusMethodNotAllowed)
			return
		}
	})
	// The "/" endpoint is for normal OCSP requests. This actually parses an
	// OCSP status request and signs a response with a CA. Lightly based off:
	// https://www.ietf.org/rfc/rfc2560.txt
	mux.HandleFunc("/", func(rw http.ResponseWriter, r *http.Request) {
		var reqData []byte
		var err error

		switch {
		case r.Method == "GET":
			if method != "" && r.Method != method {
				http.Error(rw, "", http.StatusBadRequest)
				return
			}
			reqData, err = base64.StdEncoding.DecodeString(r.URL.Path[1:])
		case r.Method == "POST":
			if method != "" && r.Method != method {
				http.Error(rw, "", http.StatusBadRequest)
				return
			}
			reqData, err = io.ReadAll(r.Body)
			r.Body.Close()
		default:
			http.Error(rw, "Method Not Allowed", http.StatusMethodNotAllowed)
			return
		}
		if err != nil {
			http.Error(rw, err.Error(), http.StatusBadRequest)
			return
		}

		ocspReq, err := ocsp.ParseRequest(reqData)
		if err != nil {
			http.Error(rw, err.Error(), http.StatusBadRequest)
			return
		}

		mu.Lock()
		n, ok := status[ocspReq.SerialNumber.String()]
		if !ok {
			n = ocsp.Unknown
		}
		mu.Unlock()

		tmpl := ocsp.Response{
			Status:       n,
			SerialNumber: ocspReq.SerialNumber,
			ThisUpdate:   time.Now(),
		}
		if responseTTL != 0 {
			tmpl.NextUpdate = tmpl.ThisUpdate.Add(responseTTL)
		}
		if embed {
			tmpl.Certificate = respCert
		}
		respData, err := ocsp.CreateResponse(issuerCert, respCert, tmpl, respKey)
		if err != nil {
			http.Error(rw, err.Error(), http.StatusInternalServerError)
			return
		}

		rw.Header().Set("Content-Type", "application/ocsp-response")
		rw.Header().Set("Content-Length", fmt.Sprint(len(respData)))

		fmt.Fprint(rw, string(respData))
	})

	srv := &http.Server{
		Addr:        addr,
		Handler:     mux,
		ReadTimeout: time.Second * 5,
	}
	go srv.ListenAndServe()
	time.Sleep(1 * time.Second)
	return srv
}

func parseCertPEM(t *testing.T, certPEM string) *x509.Certificate {
	t.Helper()
	block := parsePEM(t, certPEM)

	cert, err := x509.ParseCertificate(block.Bytes)
	if err != nil {
		t.Fatalf("failed to parse cert '%s': %s", certPEM, err)
	}
	return cert
}

func parseKeyPEM(t *testing.T, keyPEM string) crypto.Signer {
	t.Helper()
	block := parsePEM(t, keyPEM)

	key, err := x509.ParsePKCS8PrivateKey(block.Bytes)
	if err != nil {
		key, err = x509.ParsePKCS1PrivateKey(block.Bytes)
		if err != nil {
			t.Fatalf("failed to parse ikey %s: %s", keyPEM, err)
		}
	}
	keyc := key.(crypto.Signer)
	return keyc
}

func parsePEM(t *testing.T, pemPath string) *pem.Block {
	t.Helper()
	data, err := os.ReadFile(pemPath)
	if err != nil {
		t.Fatal(err)
	}

	block, _ := pem.Decode(data)
	if block == nil {
		t.Fatalf("failed to decode PEM %s", pemPath)
	}
	return block
}

func GetOCSPStatus(s tls.ConnectionState) (*ocsp.Response, error) {
	if len(s.VerifiedChains) == 0 {
		return nil, fmt.Errorf("missing TLS verified chains")
	}
	chain := s.VerifiedChains[0]

	if got, want := len(chain), 2; got < want {
		return nil, fmt.Errorf("incomplete cert chain, got %d, want at least %d", got, want)
	}
	leaf, issuer := chain[0], chain[1]

	resp, err := ocsp.ParseResponseForCert(s.OCSPResponse, leaf, issuer)
	if err != nil {
		return nil, fmt.Errorf("failed to parse OCSP response: %w", err)
	}
	if err := resp.CheckSignatureFrom(issuer); err != nil {
		return resp, err
	}
	return resp, nil
}

func SetOCSPStatus(t *testing.T, ocspURL, certPEM string, status int) {
	t.Helper()

	cert := parseCertPEM(t, certPEM)

	hc := &http.Client{Timeout: 10 * time.Second}
	resp, err := hc.Post(
		fmt.Sprintf("%s/statuses/%s", ocspURL, cert.SerialNumber),
		"",
		strings.NewReader(fmt.Sprint(status)),
	)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()

	data, err := io.ReadAll(resp.Body)
	if err != nil {
		t.Fatalf("failed to read OCSP HTTP response body: %s", err)
	}

	if got, want := resp.Status, "200 OK"; got != want {
		t.Error(strings.TrimSpace(string(data)))
		t.Fatalf("unexpected OCSP HTTP set status, got %q, want %q", got, want)
	}
}

```

### Core Architecture Module: `internal/subject/tokenize.go`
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

// Package subject provides helpers for NATS subject tokens.
package subject

import (
	"encoding/binary"
	"math/bits"
)

// Tokenize subject into the given tokens slice.
func Tokenize(tokens []string, subject string) []string {
	data := []byte(subject)
	start, offset := 0, 0
	for len(data)-offset >= 8 {
		word := binary.LittleEndian.Uint64(data[offset : offset+8])
		for mask := subjectDotMask(word); mask != 0; mask = removeFirstDot(mask) {
			end := offset + firstDotIndex(mask)
			tokens = append(tokens, subject[start:end])
			start = end + 1
		}
		offset += 8
	}
	for i := offset; i < len(subject); i++ {
		if subject[i] == '.' {
			tokens = append(tokens, subject[start:i])
			start = i + 1
		}
	}
	return append(tokens, subject[start:])
}

// TokenizeNoEmpty is like Tokenize but returns nil if subject contains an empty token.
func TokenizeNoEmpty(tokens []string, subject string) []string {
	data := []byte(subject)
	start, offset := 0, 0
	for len(data)-offset >= 8 {
		word := binary.LittleEndian.Uint64(data[offset : offset+8])
		for mask := subjectDotMask(word); mask != 0; mask = removeFirstDot(mask) {
			end := offset + firstDotIndex(mask)
			if end == start {
				return nil
			}
			tokens = append(tokens, subject[start:end])
			start = end + 1
		}
		offset += 8
	}
	for i := offset; i < len(subject); i++ {
		if subject[i] == '.' {
			if i == start {
				return nil
			}
			tokens = append(tokens, subject[start:i])
			start = i + 1
		}
	}
	if start >= len(subject) {
		return nil
	}
	return append(tokens, subject[start:])
}

// firstDotIndex returns the byte index of the first dot in a nonzero mask.
func firstDotIndex(mask uint64) int {
	return bits.TrailingZeros64(mask) / 8
}

// removeFirstDot clears the lowest set bit, which marks the first dot.
func removeFirstDot(mask uint64) uint64 {
	return mask & (mask - 1)
}

// subjectDotMask returns a mask with 0b10000000 for each '.' byte in word
// and 0b00000000 for every other byte.
func subjectDotMask(word uint64) uint64 {
	const highBits uint64 = 0x8080808080808080
	const eightDots uint64 = 0x2e2e2e2e2e2e2e2e
	// Turn each dot into a zero byte.
	x := word ^ eightDots
	// If any bit in a byte in x is set, the shifts set that byte's high bit.
	x |= x << 1
	x |= x << 2
	x |= x << 4
	return ^x & highBits
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6558** (2026-09-02): **Fix the MOVE and CANCEL behaviours on Assets**
  *Symptoms*: ### Proposed change  There are several consistency and behaviour issues with moving assets:   * It's quite brittle and bandwidth expensive  * If it fails or get cancelled the stream might end up with the incorrect configuration - tags that does not reflect where the stream actually runs  * The cancel API is poorly implemented and does not respond with useful data   * The cancel API is not in the user account  There are some back story in https://github.com/nats-io/natscli/issues/724#issuecomment-1968986511  Dereks suggest we might pick 1 node in the target tag/cluster and bring it up to current, then make that the leader and only then expand the replicas in the target location so they sync from the leader that is then in their cluster.  This would greatly improve the performance and cost of super cluster moves.  This might be a bug fix in 2.11.x  ### Use case  We want to build tooling that proactively balances clusters using moves and cancels, users need to be able to do so manually without fear.  ### Contribution  _No response_

- **Issue #4707** (2023-10-30): **Different behavior between single node and clustered nats-servers regarding 'DeliverLastPerSubjectPolicy' with multiple subjects.**
  *Symptoms*: ### Observed behavior  We have go code that runs an ordered consumer with two subjects and the 'DeliverLastPerSubjectPolicy'. It works great using a nats-server 2.10.3 as single node. But if we use the same code on the three nodes cluster, we get a strange error.  I checked out 'nats.go' and added a line to debug what is sent to nats-server. See image for reference:  <img width="1285" alt="image" src="https://github.com/nats-io/nats-server/assets/719156/a90fb3b2-b3b7-4712-997c-976e82953e8b">  This is the local server, single-server with no auth setup:  ``` "$JS.API.CONSUMER.CREATE.kcl-orderlist.faQrdj1mbBnQdTMzO7DpLJ_1" / {"stream_name":"kcl-orderlist","config":{"name":"faQrdj1mbBnQdTMzO7DpLJ_1","deliver_policy":"last_per_subject","ack_policy":"none","replay_policy":"instant","inactive_threshold":300000000000,"num_replicas":1,"mem_storage":true,"filter_subjects":["kcl.v1.orderlist.*.*.*.*.data","kcl.v1.orderlist.*.*.info"]},"action":""} / (*jetstream.APIError)(nil) ```  This is the same code against our 3 node cluster running with an admin user (full access) on the:  ``` "$JS.API.CONSUMER.CREATE.kcl-orderlist.b0bjYmCvgD8ZONdSKx3CuF_1" / {"stream_name":"kcl-orderlist","config":{"name":"b0bjYmCvgD8ZONdSKx3CuF_1","deliver_policy":"last_per_subject","ack_policy":"none","replay_policy":"instant","inactive_threshold":300000000000,"num_replicas":1,"mem_storage":true,"filter_subjects":["kcl.v1.orderlist.*.*.*.*.data","kcl.v1.orderlist.*.*.info"]},"action":""} / &jets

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

### Incident Patch 1: `a4604496` (2026-12-23)
**Commit Message**: [FIXED] Push consumer only redelivers a failed delivery after AckWait (#8906)

When a push delivery failed because nobody was subscribed, the message
waited for AckWait even if a subscriber came back sooner. Pull consumers
already requeue in that case.

If no delivery interest is left, a still pending message goes on the
redelivery queue and is sent once interest returns. Closed subscriptions
don't count as interest, because on disconnect they stay in the sublist
briefly after closing.

With the exception if interest is still there, delivery failed for
another reason, so it's left to AckWait to avoid a retry loop. A message
that has already reached MaxDeliver is also left to AckWait.

**File**: `server/consumer.go` (modified, +34/-0)
```diff
@@ -6248,6 +6248,19 @@ func (o *consumer) didNotDeliver(seq uint64, subj string) {
 	o.mu.Unlock()
 
 	if checkDeliveryInterest {
+		// Queue up for redelivery once interest returns.
+		// With interest left the delivery failed for another reason, AckWait prevents retrying in a loop.
+		if !o.hasDeliveryInterest(o.hasOpenLocalInterest()) {
+			o.mu.Lock()
+			// If it can't be redelivered anymore, AckWait handles max deliveries.
+			maxed := o.maxdc > 0 && o.rdc[seq]+1 >= o.maxdc
+			if _, ok := o.pending[seq]; ok && !maxed && !o.onRedeliverQueue(seq) {
+				o.addToRedeliverQueue(seq)
+				// Interest could have returned already.
+				o.signalNewMessages()
+			}
+			o.mu.Unlock()
+		}
 		localInterest := !o.hasNoLocalInterest()
 		o.updateDeliveryInterest(localInterest)
 	}
@@ -6806,6 +6819,27 @@ func (o *consumer) hasNoLocalInterest() bool {
 	return !interest
 }
 
+// hasOpenLocalInterest returns whether we have local interest, ignoring closed subscriptions.
+// On disconnect these are closed before they are removed, but can't be delivered to anymore.
+func (o *consumer) hasOpenLocalInterest() bool {
+	o.mu.RLock()
+	r := o.acc.sl.Match(o.cfg.DeliverSubject)
+	o.mu.RUnlock()
+	for _, sub := range r.psubs {
+		if !sub.isClosed() {
+			return true
+		}
+	}
+	for _, qsubs := range r.qsubs {
+		for _, sub := range qsubs {
+			if !sub.isClosed() {
+				return true
+			}
+		}
+	}
+	return false
+}
+
 // This is when the underlying stream has been purged.
 // sseq is the new first seq for the stream after purge.
 // Consumer lock should NOT be held but the parent stream
```

**File**: `server/jetstream_consumer_test.go` (modified, +128/-0)
```diff
@@ -15775,3 +15775,131 @@ func TestJetStreamConsumerNakDelayWithBackOff(t *testing.T) {
 	require_NoError(t, err)
 	require_LessThan(t, time.Since(start), 300*time.Millisecond)
 }
+
+func TestJetStreamConsumerPushDidNotDeliverRedeliversOnInterest(t *testing.T) {
+	test := func(t *testing.T, disconnect bool) {
+		s := RunBasicJetStreamServer(t)
+		defer s.Shutdown()
+
+		nc, js := jsClientConnect(t, s)
+		defer nc.Close()
+
+		mset, err := s.globalAccount().addStream(&StreamConfig{Name: "TEST", Subjects: []string{"foo"}})
+		require_NoError(t, err)
+
+		sl := s.globalAccount().sl
+		var ssub *subscription
+		if disconnect {
+			sub := natsSubSync(t, nc, "deliver")
+			defer sub.Unsubscribe()
+			natsFlush(t, nc)
+			r := sl.Match("deliver")
+			require_Len(t, len(r.psubs), 1)
+			ssub = r.psubs[0]
+		}
+
+		// Paused, so redeliveries are only sent once resumed.
+		pauseUntil := time.Now().Add(time.Hour)
+		o, err := mset.addConsumer(&ConsumerConfig{
+			Durable:        "CONSUMER",
+			DeliverSubject: "deliver",
+			AckPolicy:      AckExplicit,
+			AckWait:        time.Minute,
+			PauseUntil:     &pauseUntil,
+		})
+		require_NoError(t, err)
+		_, err = js.Publish("foo", nil)
+		require_NoError(t, err)
+
+		// Simulate the message being delivered right as the last subscriber leaves.
+		o.mu.Lock()
+		o.sseq, o.dseq = 2, 2
+		o.trackPending(1, 1)
+		o.mu.Unlock()
+		if disconnect {
+			// On disconnect the subscription is closed before it's removed from the sublist.
+			ssub.close()
+		}
+		o.didNotDeliver(1, "deliver")
+		o.mu.RLock()
+		requeued := o.onRedeliverQueue(1)
+		o.mu.RUnlock()
+		require_True(t, requeued)
+		if disconnect {
+			require_NoError(t, sl.Remove(ssub))
+		}
+
+		// Should be redelivered when interest returns, not only after AckWait.
+		nc2 := natsConnect(t, s.ClientURL())
+		defer nc2.Close()
+		sub := natsSubSync(t, nc2, "deliver")
+		natsFlush(t, nc2)
+		o.mu.Lock()
+		o.cfg.PauseUntil = nil
+		o.signalNewMessages()
+		o.mu.Unlock()
+		msg, err := sub.NextMsg(2 * time.Second)
+		require_NoError(t, err)
+		meta, err := msg.Metadata()
+		require_NoError(t, err)
+		require_Equal(t, meta.Sequence.Stream, 1)
+	}
+
+	t.Run("NoInterest", func(t *testing.T) { test(t, false) })
+	t.Run("Disconnect", func(t *testing.T) { test(t, true) })
+}
+
+func TestJetStreamConsumerPushDidNotDeliverNoRequeue(t *testing.T) {
+	s := RunBasicJetStreamServer(t)
+	defer s.Shutdown()
+
+	nc := natsConnect(t, s.ClientURL())
+	defer nc.Close()
+
+	mset, err := s.globalAccount().addStream(&StreamConfig{Name: "TEST", Subjects: []string{"foo"}})
+	require_NoError(t, err)
+	natsPub(t, nc, "foo", nil)
+
+	requireNotRequeued := func(o *consumer) {
+		t.Helper()
+		o.didNotDeliver(1, o.cfg.DeliverSubject)
+		o.mu.RLock()
+		requeued := o.onRedeliverQueue(1)
+		o.mu.RUnlock()
+		require_False(t, requeued)
+	}
+
+	// With interest the delivery failed for another reason, must not be retried in a loop.
+	sub := natsSubSync(t, nc, "deliver.explicit")
+	defer sub.Unsubscribe()
+	natsFlush(t, nc)
+	o, err := mset.addConsumer(&ConsumerConfig{Durable: "EXPLICIT", DeliverSubject: "deliver.explicit", AckPolicy: AckExplicit, AckWait: time.Minute})
+	require_NoError(t, err)
+	_, err = sub.NextMsg(2 * time.Second)
+	require_NoError(t, err)
+	requireNotRequeued(o)
+	_, err = sub.NextMsg(250 * time.Millisecond)
+	require_Error(t, err, nats.ErrTimeout)
+
+	// Can't be redelivered after reaching MaxDeliver, that's left to AckWait.
+	sub = natsSubSync(t, nc, "deliver.max")
+	natsFlush(t, nc)
+	o, err = mset.addConsumer(&ConsumerConfig{Durable: "MAX", DeliverSubject: "deliver.max", AckPolicy: AckExplicit, AckWait: time.Minute, MaxDeliver: 1})
+	require_NoError(t, err)
+	_, err = sub.NextMsg(2 * time.Second)
+	require_NoError(t, err)
+	require_NoError(t, sub.Unsubscribe())
+	natsFlush(t, nc)
+	requireNotRequeued(o)
+
+	// AckNone has nothing pending to redeliver.
+	sub = natsSubSync(t, nc, "deliver.none")
+	natsFlush(t, nc)
+	o, err = mset.addConsumer(&ConsumerConfig{Durable: "NONE", DeliverSubject: "deliver.none", AckPolicy: AckNone})
+	require_NoError(t, err)
+	_, err = sub.NextMsg(2 * time.Second)
+	require_NoError(t, err)
+	require_NoError(t, sub.Unsubscribe())
+	natsFlush(t, nc)
+	requireNotRequeued(o)
+}
```

---

### Incident Patch 2: `b2638f78` (2026-12-23)
**Commit Message**: [FIXED] Leaked shadow subscriptions and interest on account reload (#9087)

When stream imports change on a config reload or account JWT update,
`processSubsOnConfigReload` replaces the shadow subscriptions in the
exporting accounts. These could leak:

- If the subscription was closed while `addShadowSubscriptions` was
running, `unsubscribe` had already cleaned up and the new shadows were
never removed. The ones already added before an error weren't tracked
either.
- The old shadows were removed without lowering their route, gateway and
leafnode interest, so it remained after the import was removed or the
client unsubscribed.
- A `SUB` or another reload running concurrently overwrote `sub.shadow`,
so the shadows it replaced were never removed. `sub.shadow` is now nil
while adding, and if others were added in the meantime it retries with
the latest imports.

**File**: `server/accounts_test.go` (modified, +199/-0)
```diff
@@ -17,6 +17,7 @@ import (
 	"bufio"
 	"encoding/base64"
 	"encoding/json"
+	"errors"
 	"fmt"
 	"io"
 	"net"
@@ -5006,3 +5007,201 @@ func TestAccountImportQueueSubUnsubscribeClosesShadowSubs(t *testing.T) {
 	})
 	require_True(t, stale[0].isClosed())
 }
+
+func TestAccountImportNoShadowSubsLeakOnClosedSub(t *testing.T) {
+	test := func(t *testing.T, closeSub func(nc *nats.Conn, sub *nats.Subscription)) {
+		conf := createConfFile(t, []byte(`
+			listen: 127.0.0.1:-1
+			cluster { name: C, listen: 127.0.0.1:-1 }
+			accounts {
+				A { users: [{user: a, password: a}], exports: [{stream: "foo"}] }
+				B { users: [{user: b, password: b}], imports: [{stream: {account: A, subject: "foo"}}] }
+			}
+		`))
+		s, _ := RunServerWithConfig(conf)
+		defer s.Shutdown()
+
+		nc := natsConnect(t, s.ClientURL(), nats.UserInfo("b", "b"))
+		defer nc.Close()
+		sub := natsSubSync(t, nc, "foo")
+		natsFlush(t, nc)
+
+		accA, err := s.lookupAccount("A")
+		require_NoError(t, err)
+		accB, err := s.lookupAccount("B")
+		require_NoError(t, err)
+		routeInterest := func() int64 {
+			accA.mu.RLock()
+			defer accA.mu.RUnlock()
+			return accA.rm["R foo"]
+		}
+		require_True(t, accA.sl.HasInterest("foo"))
+		require_Equal(t, routeInterest(), 1)
+		r := accB.sl.Match("foo")
+		require_Len(t, len(r.psubs), 1)
+		ssub := r.psubs[0]
+
+		closeSub(nc, sub)
+		checkFor(t, 2*time.Second, 10*time.Millisecond, func() error {
+			if !ssub.isClosed() {
+				return errors.New("subscription not closed yet")
+			}
+			return nil
+		})
+
+		// A reload can still be adding shadow subscriptions when the subscription is closed.
+		require_NoError(t, ssub.client.addShadowSubscriptions(accB, ssub))
+		checkFor(t, 2*time.Second, 10*time.Millisecond, func() error {
+			if accA.sl.HasInterest("foo") {
+				return errors.New("expected no shadow subscription")
+			}
+			if n := routeInterest(); n != 0 {
+				return fmt.Errorf("expected no route interest, got %d", n)
+			}
+			return nil
+		})
+	}
+
+	t.Run("Unsubscribe", func(t *testing.T) {
+		test(t, func(_ *nats.Conn, sub *nats.Subscription) { require_NoError(t, sub.Unsubscribe()) })
+	})
+	t.Run("Disconnect", func(t *testing.T) {
+		test(t, func(nc *nats.Conn, _ *nats.Subscription) { nc.Close() })
+	})
+}
+
+func TestAccountImportReloadKeepsShadowSubsRouteInterest(t *testing.T) {
+	template := `
+		listen: 127.0.0.1:-1
+		cluster { name: C, listen: 127.0.0.1:-1 }
+		accounts {
+			A { users: [{user: a, password: a}], exports: [{stream: ">"}] }
+			B { users: [{user: b, password: b}], imports: [%s] }
+		}
+	`
+	const foo, bar = `{stream: {account: A, subject: "foo"}}`, `{stream: {account: A, subject: "bar"}}`
+	conf := createConfFile(t, fmt.Appendf(nil, template, foo))
+	s, _ := RunServerWithConfig(conf)
+	defer s.Shutdown()
+
+	nc := natsConnect(t, s.ClientURL(), nats.UserInfo("b", "b"))
+	defer nc.Close()
+	natsSubSync(t, nc, "foo")
+	sub := natsSubSync(t, nc, "bar")
+	natsFlush(t, nc)
+
+	accA, err := s.lookupAccount("A")
+	require_NoError(t, err)
+	requireRouteInterest := func(foo, bar int64) {
+		t.Helper()
+		accA.mu.RLock()
+		defer accA.mu.RUnlock()
+		require_Equal(t, accA.rm["R foo"], foo)
+		require_Equal(t, accA.rm["R bar"], bar)
+	}
+	requireRouteInterest(1, 0)
+
+	// Still a single subscription on "foo".
+	reloadUpdateConfig(t, s, conf, fmt.Sprintf(template, foo+", "+bar))
+	requireRouteInterest(1, 1)
+
+	// Not imported anymore.
+	reloadUpdateConfig(t, s, conf, fmt.Sprintf(template, bar))
+	requireRouteInterest(0, 1)
+
+	require_NoError(t, sub.Unsubscribe())
+	natsFlush(t, nc)
+	requireRouteInterest(0, 0)
+}
+
+func TestAccountImportShadowSubsMatchImportsOnConcurrentReload(t *testing.T) {
+	conf := createConfFile(t, []byte(`
+		listen: 127.0.0.1:-1
+		cluster { name: C, listen: 127.0.0.1:-1 }
+		accounts {
+			A { users: [{user: a, password: a}], exports: [{stream: "foo"}, {stream: "bar"}] }
+			B {
+				users: [{user: b, password: b}]
+				imports: [{stream: {account: A, subject: "foo"}}, {stream: {account: A, subject: "bar"}}]
+			}
+		}
+	`))
+	s, _ := RunServerWithConfig(conf)
+	defer s.Shutdown()
+
+	nc := natsConnect(t, s.ClientURL(), nats.UserInfo("b", "b"))
+	defer nc.Close()
+	cid, err := nc.GetClientID()
+	require_NoError(t, err)
+	c := s.getClient(cid)
+	require_NotNil(t, c)
+	accA, err := s.lookupAccount("A")
+	require_NoError(t, err)
+	accB, err := s.lookupAccount("B")
+	require_NoError(t, err)
+
+	imports := accB.imports.streams
+	require_Len(t, len(imports), 2)
+	setImports := func(n int) {
+		accB.mu.Lock()
+		accB.imports.streams = imports[:n]
+		accB.mu.Unlock()
+	}
+	requireShadowSubs := func(subject string, expected int) {
+		t.Helper()
+		require_Len(t, len(accA.sl.Match(subject).psubs), expected)
+		accA.mu.RLock()
+		defer accA.mu.RUnlock()
+		require_Equal(t, accA.rm["R "+subject], int64(expected))
+	}
+
+	for i := range 5000 {
+		// Change the imports and reload, while also reloading and subscribing concurrently.
+		n := i % 3
+		var wg sync.WaitGroup
+		wg.Ad
```

**File**: `server/client.go` (modified, +52/-36)
```diff
@@ -3284,12 +3284,19 @@ type ime struct {
 
 // If the client's account has stream imports and there are matches for this
 // subscription's subject, then add shadow subscriptions in the other accounts
-// that export this subject.
+// that export this subject. Replaces the shadow subscriptions we already had.
 func (c *client) addShadowSubscriptions(acc *Account, sub *subscription) error {
 	if acc == nil {
 		return ErrMissingAccount
 	}
 
+retry:
+	// Must be nil while adding, so we can detect if they were added concurrently.
+	c.mu.Lock()
+	stale := sub.shadow
+	sub.shadow = nil
+	c.mu.Unlock()
+
 	var (
 		_ims           [16]ime
 		ims            = _ims[:0]
@@ -3378,30 +3385,61 @@ func (c *client) addShadowSubscriptions(acc *Account, sub *subscription) error {
 	}
 	acc.mu.RUnlock()
 
-	var shadow []*subscription
-
-	if len(ims) > 0 {
-		shadow = make([]*subscription, 0, len(ims))
-	}
+	// Not nil, even if there are no matches.
+	shadow := make([]*subscription, 0, len(ims))
 
 	// Now walk through collected stream imports that matched.
+	var err error
 	for i := 0; i < len(ims); i++ {
 		ime := &ims[i]
 		// We will create a shadow subscription.
-		nsub, err := c.addShadowSub(sub, ime)
-		if err != nil {
-			return err
+		var nsub *subscription
+		if nsub, err = c.addShadowSub(sub, ime); err != nil {
+			// Still track the ones we did add, so they get removed on unsubscribe.
+			break
 		}
 		shadow = append(shadow, nsub)
 	}
 
-	if shadow != nil {
-		c.mu.Lock()
-		sub.shadow = shadow
+	c.mu.Lock()
+	if sub.isClosed() {
+		// If closed in the meantime, unsubscribe can't remove these anymore.
+		stale = append(stale, shadow...)
+		for _, nsub := range stale {
+			nsub.close()
+		}
+	} else if sub.shadow != nil {
+		// Added concurrently, retry since either could have used outdated imports.
 		c.mu.Unlock()
+		c.removeShadowSubs(append(stale, shadow...))
+		goto retry
+	} else {
+		sub.shadow = shadow
 	}
+	c.mu.Unlock()
 
-	return nil
+	c.removeShadowSubs(stale)
+	return err
+}
+
+// Removes the shadow subscriptions from their accounts and updates remote interest.
+// Client lock should not be held.
+func (c *client) removeShadowSubs(shadow []*subscription) {
+	if len(shadow) == 0 {
+		return
+	}
+	isSpokeLeaf := c.isSpokeLeafNode()
+	updateRoute := !isSpokeLeaf && (c.kind == CLIENT || c.kind == SYSTEM || c.kind == LEAF || c.kind == JETSTREAM) && c.srv != nil
+	for _, nsub := range shadow {
+		if err := nsub.im.acc.sl.Remove(nsub); err != nil {
+			c.Debugf("Could not remove shadow import subscription for account %q", nsub.im.acc.Name)
+		}
+		if updateRoute {
+			c.srv.updateRemoteSubscription(nsub.im.acc, nsub, -1)
+		} else if isSpokeLeaf {
+			nsub.im.acc.updateLeafNodesEx(nsub, -1, true, nil)
+		}
+	}
 }
 
 // Add in the shadow subscription.
@@ -3607,31 +3645,16 @@ func (c *client) unsubscribe(acc *Account, sub *subscription, force, remove bool
 	}
 
 	// Check to see if we have shadow subscriptions.
-	var updateRoute bool
-	var isSpokeLeaf bool
 	shadowSubs := sub.shadow
 	sub.shadow = nil
-	if len(shadowSubs) > 0 {
-		isSpokeLeaf = c.isSpokeLeafNode()
-		updateRoute = !isSpokeLeaf && (c.kind == CLIENT || c.kind == SYSTEM || c.kind == LEAF || c.kind == JETSTREAM) && c.srv != nil
-	}
 	sub.close()
 	for _, nsub := range shadowSubs {
 		nsub.close()
 	}
 	c.mu.Unlock()
 
 	// Process shadow subs if we have them.
-	for _, nsub := range shadowSubs {
-		if err := nsub.im.acc.sl.Remove(nsub); err != nil {
-			c.Debugf("Could not remove shadow import subscription for account %q", nsub.im.acc.Name)
-		}
-		if updateRoute {
-			c.srv.updateRemoteSubscription(nsub.im.acc, nsub, -1)
-		} else if isSpokeLeaf {
-			nsub.im.acc.updateLeafNodesEx(nsub, -1, true, nil)
-		}
-	}
+	c.removeShadowSubs(shadowSubs)
 
 	// Now check to see if this was part of a respMap entry for service imports.
 	// We can skip subscriptions on service import, JetStream ack and gateway routed replies.
@@ -6566,14 +6589,7 @@ func (c *client) processSubsOnConfigReload(awcsti map[string]struct{}) {
 
 	// This list is all subs who are allowed and we need to check accounts.
 	for _, sub := range subs {
-		c.mu.Lock()
-		oldShadows := sub.shadow
-		sub.shadow = nil
-		c.mu.Unlock()
 		c.addShadowSubscriptions(acc, sub)
-		for _, nsub := range oldShadows {
-			nsub.im.acc.sl.Remove(nsub)
-		}
 	}
 
 	// Unsubscribe all that need to be removed and report back to client and logs.
```

---

### Incident Patch 3: `33c953cf` (2026-12-22)
**Commit Message**: [FIXED] Escape client-supplied values in logs

Signed-off-by: Maurice van Veen <[REDACTED_EMAIL]>

**File**: `server/auth.go` (modified, +1/-1)
```diff
@@ -1037,7 +1037,7 @@ func (s *Server) processClientOrLeafAuthentication(c *client, opts *Options, isR
 		}
 		if pinnedAcounts != nil {
 			if _, ok := pinnedAcounts[issuer]; !ok {
-				c.Debugf("Account %s not listed as operator pinned account", issuer)
+				c.Debugf("Account %q not listed as operator pinned account", issuer)
 				atomic.AddUint64(&s.pinnedAccFail, 1)
 				return false
 			}
```

**File**: `server/client.go` (modified, +13/-8)
```diff
@@ -806,9 +806,6 @@ func (c *client) initClient() {
 					}
 					conn = fmt.Sprintf("%s/%s", cip, conn)
 				}
-				// Now that we have extracted host and port, escape
-				// the string because it is going to be used in Sprintf
-				conn = strings.ReplaceAll(conn, "%", "%%")
 			}
 		}
 	}
@@ -2157,7 +2154,7 @@ func (c *client) markConnAsClosed(reason ClosedState) {
 				remoteURL = c.gw.connectURL
 			}
 			if remoteName != _EMPTY_ {
-				tags = append(tags, fmt.Sprintf("Remote: %s", remoteName))
+				tags = append(tags, fmt.Sprintf("Remote: %q", remoteName))
 			}
 			if remoteURL != nil {
 				tags = append(tags, fmt.Sprintf("Host: %s", remoteURL.Host))
@@ -7159,7 +7156,8 @@ func (c *client) doTLSHandshake(typ string, solicit bool, url *url.URL, tlsConfi
 			for _, cert := range ve.UnverifiedCertificates {
 				fp := sha256.Sum256(cert.Raw)
 				fph := hex.EncodeToString(fp[:])
-				subjs = append(subjs, fmt.Sprintf("%s SHA-256: %s", cert.Subject.String(), fph))
+				// Quote the subject, the certificate isn't trusted.
+				subjs = append(subjs, fmt.Sprintf("%q SHA-256: %s", cert.Subject.String(), fph))
 			}
 		}
 		if len(subjs) > 0 {
@@ -7346,7 +7344,8 @@ func (c *client) isClosed() bool {
 
 func (c *client) format(format string) string {
 	if s := c.String(); s != _EMPTY_ {
-		return fmt.Sprintf("%s - %s", s, format)
+		// Escape since the client info becomes part of the format.
+		return fmt.Sprintf("%s - %s", strings.ReplaceAll(s, "%", "%%"), format)
 	} else {
 		return format
 	}
@@ -7355,7 +7354,8 @@ func (c *client) format(format string) string {
 func (c *client) formatNoClientInfo(format string) string {
 	acc := c.ncsAcc.Load()
 	if acc != nil {
-		return fmt.Sprintf("%s - Account:%s", format, acc)
+		// Escape since the account becomes part of the format.
+		return fmt.Sprintf("%s - Account:%s", format, strings.ReplaceAll(strconv.Quote(acc.(string)), "%", "%%"))
 	} else {
 		return format
 	}
@@ -7366,7 +7366,12 @@ func (c *client) formatClientSuffix() string {
 	if user == nil || user.(string) == _EMPTY_ {
 		return _EMPTY_
 	}
-	return fmt.Sprintf(" - %s", user)
+	// The label is "<type>:<value>", or only the type for tokens.
+	typ, value, ok := strings.Cut(user.(string), ":")
+	if !ok {
+		return fmt.Sprintf(" - %s", typ)
+	}
+	return fmt.Sprintf(" - %s:%q", typ, value)
 }
 
 // Logging functionality scoped to a client or route.
```

**File**: `server/client_test.go` (modified, +68/-0)
```diff
@@ -16,12 +16,17 @@ package server
 import (
 	"bufio"
 	"bytes"
+	"crypto/ed25519"
+	"crypto/rand"
 	"crypto/tls"
+	"crypto/x509"
+	"crypto/x509/pkix"
 	"encoding/base64"
 	"encoding/json"
 	"fmt"
 	"io"
 	"math"
+	"math/big"
 	"net"
 	"net/url"
 	"os"
@@ -3078,6 +3083,69 @@ func TestClientConnectionName(t *testing.T) {
 	}
 }
 
+func TestClientLogsEscapeClientInfo(t *testing.T) {
+	s, err := NewServer(DefaultOptions())
+	require_NoError(t, err)
+	l := &DummyLogger{}
+	s.SetLogger(l, true, true)
+
+	c := &client{srv: s, kind: CLIENT}
+	c.ncs.Store(`cid:1 - "%s%d"`)
+	c.ncsAcc.Store("%s")
+	c.ncsUser.Store("user:%s\nforged")
+
+	c.Errorf("invalid %q", "a\nb")
+	l.CheckContent(t, `cid:1 - "%s%d" - invalid "a\nb"`)
+	expected := `cid:1 - "%s%d" - invalid "a\nb" - Account:"%s" - user:"%s\nforged"`
+	c.RateLimitWarnf("invalid %q", "a\nb")
+	l.CheckContent(t, expected)
+	c.rateLimitFormatWarnf("invalid %q", "a\nb")
+	l.CheckContent(t, expected)
+
+	c.ncsUser.Store("token")
+	c.RateLimitWarnf("other")
+	l.CheckContent(t, `cid:1 - "%s%d" - other - Account:"%s" - token`)
+}
+
+func TestClientTLSHandshakeErrorQuotesCertSubject(t *testing.T) {
+	tlsConfig, err := GenTLSConfig(&TLSConfigOpts{
+		CertFile: "../test/configs/certs/server-cert.pem",
+		KeyFile:  "../test/configs/certs/server-key.pem",
+		CaFile:   "../test/configs/certs/ca.pem",
+		Verify:   true,
+	})
+	require_NoError(t, err)
+	o := DefaultOptions()
+	o.TLSConfig = tlsConfig
+	s := RunServer(o)
+	defer s.Shutdown()
+	l := &captureErrorLogger{errCh: make(chan string, 10)}
+	s.SetLogger(l, false, false)
+
+	pub, key, err := ed25519.GenerateKey(rand.Reader)
+	require_NoError(t, err)
+	tmpl := &x509.Certificate{
+		SerialNumber: big.NewInt(1),
+		Subject:      pkix.Name{CommonName: "a\nforged"},
+		NotAfter:     time.Now().Add(time.Hour),
+	}
+	cert, err := x509.CreateCertificate(rand.Reader, tmpl, tmpl, pub, key)
+	require_NoError(t, err)
+
+	nc, err := nats.Connect(s.ClientURL(), nats.Secure(&tls.Config{
+		InsecureSkipVerify: true,
+		GetClientCertificate: func(*tls.CertificateRequestInfo) (*tls.Certificate, error) {
+			return &tls.Certificate{Certificate: [][]byte{cert}, PrivateKey: key}, nil
+		},
+	}))
+	if err == nil {
+		nc.Close()
+	}
+	require_Error(t, err)
+	line := require_ChanRead(t, l.errCh, 2*time.Second)
+	require_Contains(t, line, "TLS handshake error", `("CN=a\nforged" SHA-256: `)
+}
+
 func TestClientLimits(t *testing.T) {
 	uKp, err := nkeys.CreateUser()
 	if err != nil {
```

**File**: `server/gateway_test.go` (modified, +1/-1)
```diff
@@ -8074,7 +8074,7 @@ func TestGatewayLogsRemoteURL(t *testing.T) {
 	checkNoticeContains(t, l, `Creating outbound gateway connection to "B" (`+gwHost+")")
 
 	s2.Shutdown()
-	checkNoticeContains(t, l, "Gateway connection closed: "+ClientClosed.String()+" - Remote: "+s2.Name()+", Host: "+gwHost)
+	checkNoticeContains(t, l, fmt.Sprintf("Gateway connection closed: %s - Remote: %q, Host: %s", ClientClosed, s2.Name(), gwHost))
 	s1.Shutdown()
 	checkNoticeNotContains(t, l, remoteURLLogUser, remoteURLLogPassword)
 }
```

**File**: `server/jwt_test.go` (modified, +33/-0)
```diff
@@ -7394,6 +7394,39 @@ func TestJWTOperatorPinnedAccounts(t *testing.T) {
 	connectFail(kps[1])                 // make sure the other user does not work
 }
 
+func TestJWTOperatorPinnedAccountsLogQuotesAccount(t *testing.T) {
+	_, pinned := createKey(t)
+	conf := createConfFile(t, []byte(fmt.Sprintf(`
+		listen: 127.0.0.1:-1
+		operator: %s
+		resolver: MEMORY
+		resolver_pinned_accounts: [%s]
+	`, ojwt, pinned)))
+	s, _ := RunServerWithConfig(conf)
+	defer s.Shutdown()
+	l := &captureDebugLogger{dbgCh: make(chan string, 100)}
+	s.SetLogger(l, true, false)
+
+	akp, _ := createKey(t)
+	ukp, _ := nkeys.CreatePairWithAlg(nkeys.PrefixByteUser, nkeys.AlgEd25519)
+	seed, _ := ukp.Seed()
+	uclaim := newJWTTestUserClaims()
+	uclaim.Subject, _ = ukp.PublicKey()
+	uclaim.IssuerAccount = "A\nforged"
+	ujwt, err := uclaim.Encode(akp)
+	require_NoError(t, err)
+
+	_, err = nats.Connect(s.ClientURL(), nats.UserCredentials(genCredsFile(t, ujwt, seed)))
+	require_Error(t, err)
+	for {
+		line := require_ChanRead(t, l.dbgCh, time.Second)
+		if strings.Contains(line, "not listed as operator pinned account") {
+			require_Contains(t, line, `Account "A\nforged" not listed`)
+			return
+		}
+	}
+}
+
 func TestJWTNoSystemAccountButNatsResolver(t *testing.T) {
 	dirSrv := t.TempDir()
 	for _, resType := range []string{"full", "cache"} {
```

**File**: `server/leafnode.go` (modified, +2/-2)
```diff
@@ -2212,7 +2212,7 @@ func (s *Server) addLeafNodeConnection(c *client, srvName, clusterName string, c
 		// If domain names mismatch always deny. This applies to system accounts as well as non system accounts.
 		// Not having a system account, account or JetStream disabled is considered a mismatch as well.
 		if acc != nil && acc == sysAcc {
-			c.Noticef("System account connected from %s", srvDecorated())
+			c.Noticef("System account connected from %q", srvDecorated())
 			c.Noticef("JetStream not extended, domains differ")
 			c.mergeDenyPermissionsLocked(both, denyAllJs)
 			// When a remote with a system account is present in a server, unless otherwise disabled, the server will be
@@ -2237,7 +2237,7 @@ func (s *Server) addLeafNodeConnection(c *client, srvName, clusterName string, c
 		blockMappingOutgoing = true
 	} else if acc == sysAcc {
 		// system account and same domain
-		s.sys.client.Noticef("Extending JetStream domain %q as System Account connected from server %s",
+		s.sys.client.Noticef("Extending JetStream domain %q as System Account connected from server %q",
 			myRemoteDomain, srvDecorated())
 		// In an extension use case, pin leadership to server remotes connect to.
 		// Therefore, server with a remote that are not already in observer mode, need to be put into it.
```

**File**: `server/leafnode_test.go` (modified, +23/-1)
```diff
@@ -15334,11 +15334,33 @@ func TestLeafNodeLogsRemoteURL(t *testing.T) {
 	checkNoticeContains(t, l, "Leafnode connection created for account: $G ("+leafHost+")")
 
 	s1.Shutdown()
-	checkNoticeContains(t, l, "Leafnode connection closed: "+ClientClosed.String()+" - Remote: "+s1.Name()+", Host: "+leafHost)
+	checkNoticeContains(t, l, fmt.Sprintf("Leafnode connection closed: %s - Remote: %q, Host: %s", ClientClosed, s1.Name(), leafHost))
 	s2.Shutdown()
 	checkNoticeNotContains(t, l, remoteURLLogUser, remoteURLLogPassword)
 }
 
+func TestLeafNodeLogsQuoteRemoteName(t *testing.T) {
+	conf := createConfFile(t, []byte(`
+		listen: 127.0.0.1:-1
+		server_name: S
+		accounts { SYS { users: [{user: sys, password: pwd}] } }
+		system_account: SYS
+		leafnodes { listen: 127.0.0.1:-1 }
+	`))
+	s, l := runServerWithNoticeLogger(t, LoadConfig(conf))
+	defer s.Shutdown()
+
+	c, err := net.Dial("tcp", fmt.Sprintf("127.0.0.1:%d", s.getOpts().LeafNode.Port))
+	require_NoError(t, err)
+	defer c.Close()
+	_, err = c.Write([]byte(`CONNECT {"user":"sys","pass":"pwd","name":"a\nforged"}` + "\r\nPING\r\n"))
+	require_NoError(t, err)
+	checkNoticeContains(t, l, `System account connected from "a\nforged"`)
+
+	require_NoError(t, c.Close())
+	checkNoticeContains(t, l, `Remote: "a\nforged"`)
+}
+
 // A leafnode can send a pull request with an _R_ reply and its own Nats-Request-Info.
 // It may only speak for its own account, so the consumer must not track interest of another account.
 func TestLeafNodeJetStreamPullForgedRequestInfo(t *testing.T) {
```

**File**: `server/mqtt.go` (modified, +3/-2)
```diff
@@ -1075,7 +1075,8 @@ func mqttCheckRemainingLength(packetType byte, pl int) error {
 func (c *client) mqttTraceMsg(msg []byte) {
 	maxTrace := c.srv.getOpts().MaxTracedMsgLen
 	if maxTrace > 0 && len(msg) > maxTrace {
-		c.Tracef("<<- MSG_PAYLOAD: [\"%s...\"]", msg[:maxTrace])
+		tm := fmt.Sprintf("%q", msg[:maxTrace])
+		c.Tracef("<<- MSG_PAYLOAD: [\"%s...\"]", tm[1:len(tm)-1])
 	} else {
 		c.Tracef("<<- MSG_PAYLOAD: [%q]", msg)
 	}
@@ -4067,7 +4068,7 @@ func (c *client) mqttConnectTrace(cp *mqttConnectProto) string {
 		trace += " clean"
 	}
 	if c.opts.Username != _EMPTY_ {
-		trace += fmt.Sprintf(" username=%s", c.opts.Username)
+		trace += fmt.Sprintf(" username=%q", c.opts.Username)
 	}
 	if c.opts.Password != _EMPTY_ {
 		trace += " password=****"
```

#### Recent Merged Pull Requests:
- **PR #9091** (2026-12-23): [IMPROVED] Log account on JWT auth failures (@MauriceVanVeen)
- **PR #9087** (2026-12-23): [FIXED] Leaked shadow subscriptions and interest on account reload (@MauriceVanVeen)
- **PR #9084** (2026-12-23): [ADDED] List of addresses for one server in cluster routes (@MauriceVanVeen)
- **PR #9083** (2026-12-23): [ADDED] Support a list of addresses in client and websocket advertise (@MauriceVanVeen)
- **PR #9081** (2026-12-22): Make consumer pending maps value based (@sciascid)
- **PR #9075** (2026-12-22): [FIXED] Staged message IDs surviving a stream leader change (@MauriceVanVeen)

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

## X. [FIXED] Push consumer only redelivers a failed delivery after AckWait

**RULE**:
When implementing operations in `server/consumer.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nats-io/nats-server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a4604496`: [FIXED] Push consumer only redelivers a failed delivery after AckWait. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/consumer.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		// Queue up for redelivery once interest returns.
		// With interest left the delivery failed for another reason, AckWait prevents retrying in a loop.
		if !o.hasDeliveryInterest(o.hasOpenLocalInterest()) {
			o.mu.Lock()
			// If it can't be redelivered anymore, AckWait handles max deliveries.
			maxed := o.maxdc > 0 && o.rdc[seq]+1 >= o.maxdc
			if _, ok := o.pending[seq]; ok && !maxed && !o.onRedeliverQueue(seq) {
				o.addToRedeliverQueue(seq)
				// Interest could have returned already.
				o.signalNewMessages()
			}
			o.mu.Unlock()
		}
// hasOpenLocalInterest returns whether we have local interest, ignoring closed subscriptions.
// On disconnect these are closed before they are removed, but can't be delivered to anymore.
func (o *consumer) hasOpenLocalInterest() bool {
	o.mu.RLock()
	r := o.acc.sl.Match(o.cfg.DeliverSubject)
	o.mu.RUnlock()
	for _, sub := range r.psubs {
		if !sub.isClosed() {
			return true
		}
	}
	for _, qsubs := range r.qsubs {
		for _, sub := range qsubs {
			if !sub.isClosed() {
				return true
			}
		}
	}
	return false
}

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a4604496` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
