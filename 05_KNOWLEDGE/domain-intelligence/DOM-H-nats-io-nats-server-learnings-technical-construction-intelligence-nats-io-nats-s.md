# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nats-io-nats-server-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nats-io-nats-server-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T16:12:37.888Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nats-io-nats-server-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io-nats-server-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T16:12:37.888Z`  
> **Learning ID**: `LEARN-EVO-nats-io-nats-server-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nats-io-nats-server-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nats-io-nats-server-learnings.md`  
> **Source**: github ([https://github.com/nats-io/nats-server](https://github.com/nats-io/nats-server))  
> **Source Version**: `01e4ab57`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T16:11:52.541Z  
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
> **Harvest Timestamp**: 2026-12-11T16:11:52.536Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nats-io/nats-server`
- **Description**: High-Performance server for NATS.io, the cloud and edge native messaging system.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 21422 stars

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

// copyStrings make a new slice of the same size than `src` and copy its content.
// If `src` is nil, then this returns `nil`
func copyStrings(src []string) []string {
	if src == nil {
		return nil
	}
	dst := make([]string, len(src))
	copy(dst, src)
	return dst
}

// Returns a byte slice for the INFO protocol.
func generateInfoJSON(info *Info) []byte {
	b, _ := json.Marshal(info)
	pcs := [][]byte{[]byte("INFO"), b, []byte(CR_LF)}
	return bytes.Join(pcs, []byte(" "))
}

// parallelTaskQueue starts a number of g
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

### Core Architecture Module: `logger/log.go`
```
// Copyright 2012-2025 The NATS Authors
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

// Package logger provides logging facilities for the NATS server
package logger

import (
	"fmt"
	"log"
	"os"
	"path/filepath"
	"strings"
	"sync"
	"sync/atomic"
	"time"
)

// Default file permissions for log files.
const defaultLogPerms = os.FileMode(0640)

// Logger is the server logger
type Logger struct {
	sync.Mutex
	logger     *log.Logger
	debug      bool
	trace      bool
	infoLabel  string
	warnLabel  string
	errorLabel string
	fatalLabel string
	debugLabel string
	traceLabel string
	fl         *fileLogger
}

type LogOption interface {
	isLoggerOption()
}

// LogUTC controls whether timestamps in the log output should be UTC or local time.
type LogUTC bool

func (l LogUTC) isLoggerOption() {}

func logFlags(time bool, opts ...LogOption) int {
	flags := 0
	if time {
		flags = log.LstdFlags | log.Lmicroseconds
	}

	for _, opt := range opts {
		switch v := opt.(type) {
		case LogUTC:
			if time && bool(v) {
				flags |= log.LUTC
			}
		}
	}

	return flags
}

// NewStdLogger creates a logger with output directed to Stderr
func NewStdLogger(time, debug, trace, colors, pid bool, opts ...LogOption) *Logger {
	flags := logFlags(time, opts...)

	pre := ""
	if pid {
		pre = pidPrefix()
	}

	l := &Logger{
		logger: log.New(os.Stderr, pre, flags),
		debug:  debug,
		trace:  trace,
	}

	if colors {
		setColoredLabelFormats(l)
	} else {
		setPlainLabelFormats(l)
	}

	return l
}

// NewFileLogger creates a logger with output directed to a file
func NewFileLogger(filename string, time, debug, trace, pid bool, opts ...LogOption) *Logger {
	flags := logFlags(time, opts...)

	pre := ""
	if pid {
		pre = pidPrefix()
	}

	fl, err := newFileLogger(filename, pre, time)
	if err != nil {
		log.Fatalf("error opening file: %v", err)
		return nil
	}

	l := &Logger{
		logger: log.New(fl, pre, flags),
		debug:  debug,
		trace:  trace,
		fl:     fl,
	}
	fl.Lock()
	fl.l = l
	fl.Unlock()

	setPlainLabelFormats(l)
	return l
}

type writerAndCloser interface {
	Write(b []byte) (int, error)
	Close() error
	Name() string
}

type fileLogger struct {
	out       int64
	canRotate int32
	sync.Mutex
	l           *Logger
	f           writerAndCloser
	limit       int64
	olimit      int64
	pid         string
	time        bool
	closed      bool
	maxNumFiles int
}

func newFileLogger(filename, pidPrefix string, time bool) (*fileLogger, error) {
	fileflags := os.O_WRONLY | os.O_APPEND | os.O_CREATE
	f, err := os.OpenFile(filename, fileflags, defaultLogPerms)
	if err != nil {
		return nil, err
	}
	stats, err := f.Stat()
	if err != nil {
		f.Close()
		return nil, err
	}
	fl := &fileLogger{
		canRotate: 0,
		f:         f,
		out:       stats.Size(),
		pid:       pidPrefix,
		time:      time,
	}
	return fl, nil
}

func (l *fileLogger) setLimit(limit int64) {
	l.Lock()
	l.olimit, l.limit = limit, limit
	atomic.StoreInt32(&l.canRotate, 1)
	rotateNow := l.out > l.limit
	l.Unlock()
	if rotateNow {
		l.l.Noticef("Rotating logfile...")
	}
}

func (l *fileLogger) setMaxNumFiles(max int) {
	l.Lock()
	l.maxNumFiles = max
	l.Unlock()
}

func (l *fileLogger) logDirect(label, format string, v ...any) int {
	var entrya = [256]byte{}
	var entry = entrya[:0]
	if l.pid != "" {
		entry = append(entry, l.pid...)
	}
	if l.time {
		now := time.Now()
		year, month, day := now.Date()
		hour, min, sec := now.Clock()
		microsec := now.Nanosecond() / 1000
		entry = append(entry, fmt.Sprintf("%04d/%02d/%02d %02d:%02d:%02d.%06d ",
			year, month, day, hour, min, sec, microsec)...)
	}
	entry = append(entry, label...)
	entry = append(entry, fmt.Sprintf(format, v...)...)
	entry = append(entry, '\r', '\n')
	l.f.Write(entry)
	return len(entry)
}

func (l *fileLogger) logPurge(fname string) {
	var backups []string
	lDir := filepath.Dir(fname)
	lBase := filepath.Base(fname)
	entries, err := os.ReadDir(lDir)
	if err != nil {
		l.logDirect(l.l.errorLabel, "Unable to read directory %q for log purge (%v), will attempt next rotation", lDir, err)
		return
	}
	for _, entry := range entries {
		if entry.IsDir() || entry.Name() == lBase || !strings.HasPrefix(entry.Name(), lBase) {
			continue
		}
		if stamp, found := strings.CutPrefix(entry.Name(), fmt.Sprintf("%s%s", lBase, ".")); found {
			_, err := time.Parse("2006:01:02:15:04:05.999999999", strings.Replace(stamp, ".", ":", 5))
			if err == nil {
				backups = append(backups, entry.Name())
			}
		}
	}
	currBackups := len(backups)
	maxBackups := l.maxNumFiles - 1
	if currBackups > maxBackups {
		// backups sorted oldest to latest based on timestamped lexical filename (ReadDir)
		for i := 0; i < currBackups-maxBackups; i++ {
			if err := os.Remove(filepath.Join(lDir, string(os.PathSeparator), backups[i])); err != nil {
				l.logDirect(l.l.errorLabel, "Unable to remove backup log file %q (%v), will attempt next rotation", backups[i], err)
				// Bail fast, we'll try again next rotation
				return
			}
			l.logDirect(l.l.infoLabel, "Purged log file %q", backups[i])
		}
	}
}

func (l *fileLogger) Write(b []byte) (int, error) {
	if atomic.LoadInt32(&l.canRotate) == 0 {
		n, err := l.f.Write(b)
		if err == nil {
			atomic.AddInt64(&l.out, int64(n))
		}
		return n, err
	}
	l.Lock()
	n, err := l.f.Write(b)
	if err == nil {
		l.out += int64(n)
		if l.out > l.limit {
			if err := l.f.Close(); err != nil {
				l.limit *= 2
				l.logDirect(l.l.errorLabel, "Unable to close logfile for rotation (%v), will attempt next rotation at size %v", err, l.limit)
				l.Unlock()
				return n, err
			}
			fname := l.f.Name()
			now := time.Now()
			bak := fmt.Sprintf("%s.%04d.%02d.%02d.%02d.%02d.%02d.%09d", fname,
				now.Year(), now.Month(), now.Day(), now.Hour(), now.Minute(),
				now.Second(), now.Nanosecond())
			os.Rename(fname, bak)
			fileflags := os.O_WRONLY | os.O_APPEND | os.O_CREATE
			f, err := os.OpenFile(fname, fileflags, defaultLogPerms)
			if err != nil {
				l.Unlock()
				panic(fmt.Sprintf("Unable to re-open the logfile %q after rotation: %v", fname, err))
			}
			l.f = f
			n := l.logDirect(l.l.infoLabel, "Rotated log, backup saved as %q", bak)
			l.out = int64(n)
			l.limit = l.olimit
			if l.maxNumFiles > 0 {
				l.logPurge(fname)
			}
		}
	}
	l.Unlock()
	return n, err
}

func (l *fileLogger) close() error {
	l.Lock()
	if l.closed {
		l.Unlock()
		return nil
	}
	l.closed = true
	l.Unlock()
	return l.f.Close()
}

// SetSizeLimit sets the size of a logfile after which a backup
// is created with the file name + "year.month.day.hour.min.sec.nanosec"
// and the current log is truncated.
func (l *Logger) SetSizeLimit(limit int64) error {
	l.Lock()
	if l.fl == nil {
		l.Unlock()
		return fmt.Errorf("can set log size limit only for file logger")
	}
	fl := l.fl
	l.Unlock()
	fl.setLimit(limit)
	return nil
}

// SetMaxNumFiles sets the number of archived log files that will be retained
func (l *Logger) SetMaxNumFiles(max int) error {
	l.Lock()
	if l.fl == nil {
		l.Unlock()
		return fmt.Errorf("can set log max number of files only for file logger")
	}
	fl := l.fl
	l.Unlock()
	fl.setMaxNumFiles(max)
	return nil
}

// NewTestLogger creates a logger with output directed to Stderr with a prefix.
// Useful for tracing in tests when multiple servers are in the same pid
func NewTestLogger(prefix string, time bool) *Logger {
	flags := 0
	if time {
		flags = log.LstdFlags | log.Lmicroseconds
	}
	l := &Logger{
		logger: log.New(os.Stderr, prefix, flags),
		debug:  true,
		trace:  true,
	}
	setColoredLabelFormats(l)
	return l
}

// Close implements the io.Closer interface to clean up
// resources in the server's logger implementation.
// Caller must ensure threadsafety.
func (l *Logger) Close() error {
	if l.fl != nil {
		return l.fl.close()
	}
	return nil
}

// Generate the pid prefix string
func pidPrefix() string {
	return fmt.Sprintf("[%d] ", os.Getpid())
}

func setPlainLabelFormats(l *Logger) {
	l.infoLabel = "[INF] "
	l.debugLabel = "[DBG] "
	l.warnLabel = "[WRN] "
	l.errorLabel = "[ERR] "
	l.fatalLabel = "[FTL] "
	l.traceLabel = "[TRC] "
}

func setColoredLabelFormats(l *Logger) {
	colorFormat := "[\x1b[%sm%s\x1b[0m] "
	l.infoLabel = fmt.Sprintf(colorFormat, "32", "INF")
	l.debugLabel = fmt.Sprintf(colorFormat, "36", "DBG")
	l.warnLabel = fmt.Sprintf(colorFormat, "0;93", "WRN")
	l.errorLabel = fmt.Sprintf(colorFormat, "31", "ERR")
	l.fatalLabel = fmt.Sprintf(colorFormat, "31", "FTL")
	l.traceLabel = fmt.Sprintf(colorFormat, "33", "TRC")
}

// Noticef logs a notice statement
func (l *Logger) Noticef(format string, v ...any) {
	l.logger.Printf(l.infoLabel+format, v...)
}

// Warnf logs a notice statement
func (l *Logger) Warnf(format string, v ...any) {
	l.logger.Printf(l.warnLabel+format, v...)
}

// Errorf logs an error statement
func (l *Logger) Errorf(format string, v ...any) {
	l.logger.Printf(l.errorLabel+format, v...)
}

// Fatalf logs a fatal error
func (l *Logger) Fatalf(format string, v ...any) {
	l.logger.Fatalf(l.fatalLabel+format, v...)
}

// Debugf logs a debug statement
func (l *Logger) Debugf(format string, v ...any) {
	if l.debug {
		l.logger.Printf(l.debugLabel+format, v...)
	}
}

// Tracef logs a trace statement
func (l *Logger) Tracef(format string, v ...any) {
	if l.trace {
		l.logger.Printf(l.traceLabel+format, v...)
	}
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

### Incident Patch 1: `e6b5c4f7` (2026-12-11)
**Commit Message**: [FIXED] Stream imports and reloads racing an account claims update (#9023)

`updateAccountClaimsWithRefresh` moved `a.imports.streams` aside and set
it to `nil` while it rebuilt the stream imports, so a SUB processed
during the update got no shadow subscriptions for them, and kept missing
them after the update. Each update, including a nested one (resolving an
import can update the same account again), now builds its own list and
swaps it in when done, comparing against the list it replaces. Lists
still being built are also checked when an export changes, an activation
expires or a reload revalidates imports, so those changes aren't lost.

Also fixes a reload rolling back a claims update, moved here from
https://github.com/nats-io/nats-server/pull/9024 since it shares the
root cause. Reapplying the loaded accounts' claims after a reload
checked that they hadn't changed outside the claim-update lock, so an
update landing in between was rolled back to the older JWT. An update
also only stored `claimJWT` once done, after releasing the lock to
resolve its imports, so a reload in that window reapplied the older JWT,
or kept trusting a signing key the update removed. `claimJWT` is now
st

**File**: `server/accounts.go` (modified, +71/-33)
```diff
@@ -21,6 +21,7 @@ import (
 	"fmt"
 	"io"
 	"io/fs"
+	"iter"
 	"math"
 	"math/rand/v2"
 	"net/http"
@@ -429,11 +430,32 @@ type exportMap struct {
 // importMap tracks the imported streams and services.
 // For services we will also track the response mappings as well.
 type importMap struct {
-	streams  []*streamImport
+	streams []*streamImport
+	// Stream imports that claims updates are still building, so export changes reach them too.
+	building []*[]*streamImport
 	services map[string][]*serviceImport
 	rrMap    map[string]respEntries
 }
 
+// allStreamImports iterates over the current stream imports and those still being built.
+// Lock should be held.
+func (a *Account) allStreamImports() iter.Seq[*streamImport] {
+	return func(yield func(*streamImport) bool) {
+		for _, si := range a.imports.streams {
+			if !yield(si) {
+				return
+			}
+		}
+		for _, b := range a.imports.building {
+			for _, si := range *b {
+				if !yield(si) {
+					return
+				}
+			}
+		}
+	}
+}
+
 // addRespEntry records an outstanding response entry under reply.
 // Lock should be held on the owning account.
 func (im *importMap) addRespEntry(reply string, sre *serviceRespEntry) {
@@ -2850,10 +2872,10 @@ func (a *Account) addRespServiceImport(dest *Account, to string, osi *serviceImp
 
 // AddStreamImportWithClaim will add in the stream import from a specific account with optional token.
 func (a *Account) AddStreamImportWithClaim(account *Account, from, prefix string, imClaim *jwt.Import) error {
-	return a.addStreamImportWithClaim(account, from, prefix, false, imClaim)
+	return a.addStreamImportWithClaim(account, from, prefix, false, imClaim, nil)
 }
 
-func (a *Account) addStreamImportWithClaim(account *Account, from, prefix string, allowTrace bool, imClaim *jwt.Import) error {
+func (a *Account) addStreamImportWithClaim(account *Account, from, prefix string, allowTrace bool, imClaim *jwt.Import, streams *[]*streamImport) error {
 	if account == nil {
 		return ErrMissingAccount
 	}
@@ -2876,7 +2898,7 @@ func (a *Account) addStreamImportWithClaim(account *Account, from, prefix string
 		}
 	}
 
-	return a.addMappedStreamImportWithClaim(account, from, prefix+from, allowTrace, imClaim)
+	return a.addMappedStreamImportWithClaim(account, from, prefix+from, allowTrace, imClaim, streams)
 }
 
 // AddMappedStreamImport helper for AddMappedStreamImportWithClaim
@@ -2886,10 +2908,10 @@ func (a *Account) AddMappedStreamImport(account *Account, from, to string) error
 
 // AddMappedStreamImportWithClaim will add in the stream import from a specific account with optional token.
 func (a *Account) AddMappedStreamImportWithClaim(account *Account, from, to string, imClaim *jwt.Import) error {
-	return a.addMappedStreamImportWithClaim(account, from, to, false, imClaim)
+	return a.addMappedStreamImportWithClaim(account, from, to, false, imClaim, nil)
 }
 
-func (a *Account) addMappedStreamImportWithClaim(account *Account, from, to string, allowTrace bool, imClaim *jwt.Import) error {
+func (a *Account) addMappedStreamImportWithClaim(account *Account, from, to string, allowTrace bool, imClaim *jwt.Import, streams *[]*streamImport) error {
 	if account == nil {
 		return ErrMissingAccount
 	}
@@ -2932,22 +2954,26 @@ func (a *Account) addMappedStreamImportWithClaim(account *Account, from, to stri
 	}
 
 	a.mu.Lock()
-	if a.isStreamImportDuplicate(account, from) {
+	// Add to the current stream imports, unless a claims update builds its own.
+	if streams == nil {
+		streams = &a.imports.streams
+	}
+	if a.isStreamImportDuplicate(*streams, account, from) {
 		a.mu.Unlock()
 		return ErrStreamImportDuplicate
 	}
 	if imClaim != nil {
 		allowTrace = imClaim.AllowTrace
 	}
 	si := &streamImport{account, from, to, tr, nil, imClaim, usePub, false, allowTrace}
-	a.imports.streams = append(a.imports.streams, si)
+	*streams = append(*streams, si)
 	a.mu.Unlock()
 	if imClaim != nil && imClaim.Token != _EMPTY_ && account.getSignerGen() != signerGen {
 		if !account.checkStreamImportAuthorized(a, from, imClaim) {
 			a.mu.Lock()
-			for i, im := range a.imports.streams {
+			for i, im := range *streams {
 				if im == si {
-					a.imports.streams = append(a.imports.streams[:i], a.imports.streams[i+1:]...)
+					*streams = append((*streams)[:i], (*streams)[i+1:]...)
 					break
 				}
 			}
@@ -2960,8 +2986,8 @@ func (a *Account) addMappedStreamImportWithClaim(account *Account, from, to stri
 
 // isStreamImportDuplicate checks for duplicate.
 // Lock should be held.
-func (a *Account) isStreamImportDuplicate(acc *Account, from string) bool {
-	for _, si := range a.imports.streams {
+func (a *Account) isStreamImportDuplicate(streams []*streamImport, acc *Account, from string) bool {
+	for _, si := range streams {
 		if si.acc == acc && si.from == from {
 			return true
 		}
@@ -2971,7 +2997,7 @@ func (a *Account) isStreamImportDuplicate(acc *Account, from string) bool {
 
 // AddStreamImport will add in the stream import from a specific account.
 func (
```

**File**: `server/jwt_test.go` (modified, +544/-0)
```diff
@@ -2438,6 +2438,161 @@ func TestJWTUserSigningKey(t *testing.T) {
 	}
 }
 
+func TestJWTAccountClaimsRefreshSkipsReplacedClaims(t *testing.T) {
+	s := opTrustBasicSetup()
+	defer s.Shutdown()
+	buildMemAccResolver(s)
+
+	akp, _ := nkeys.CreateAccount()
+	apub, _ := akp.PublicKey()
+	ac := jwt.NewAccountClaims(apub)
+	snapshotJWT, err := ac.Encode(oKp)
+	require_NoError(t, err)
+	addAccountToMemResolver(s, apub, snapshotJWT)
+	acc, err := s.LookupAccount(apub)
+	require_NoError(t, err)
+	snapshot, _, err := s.verifyAccountClaims(snapshotJWT)
+	require_NoError(t, err)
+
+	// A claim update lands after a reload took its snapshot.
+	ac.Exports.Add(&jwt.Export{Subject: "foo", Type: jwt.Stream})
+	newerJWT, err := ac.Encode(oKp)
+	require_NoError(t, err)
+	require_NoError(t, s.updateAccountWithClaimJWT(acc, newerJWT))
+
+	// Reapplying the snapshot must not roll the update back.
+	require_NoError(t, s.updateAccountClaimsWithRefresh(acc, snapshot, snapshotJWT, false, true))
+	acc.mu.RLock()
+	claimJWT, exports := acc.claimJWT, len(acc.exports.streams)
+	acc.mu.RUnlock()
+	require_Equal(t, claimJWT, newerJWT)
+	require_Len(t, exports, 1)
+}
+
+// Blocks each Fetch of the gated account until it is released, in the order of the calls.
+type gatedFetchAccResolver struct {
+	AccountResolver
+	mu      sync.Mutex
+	acc     string
+	gated   bool
+	gates   []chan struct{}
+	blocked chan struct{}
+}
+
+func (r *gatedFetchAccResolver) Fetch(name string) (string, error) {
+	r.mu.Lock()
+	if r.gated && name == r.acc {
+		gate := make(chan struct{})
+		r.gates = append(r.gates, gate)
+		r.mu.Unlock()
+		r.blocked <- struct{}{}
+		<-gate
+	} else {
+		r.mu.Unlock()
+	}
+	return r.AccountResolver.Fetch(name)
+}
+
+func (r *gatedFetchAccResolver) release(call int) {
+	r.mu.Lock()
+	defer r.mu.Unlock()
+	close(r.gates[call])
+}
+
+func TestJWTAccountClaimsRefreshOverlapsClaimsUpdate(t *testing.T) {
+	for _, test := range []struct {
+		name            string
+		snapshotBefore  bool // the reload took its snapshot before the update started
+		updateEndsFirst bool
+	}{
+		{name: "snapshot before update", snapshotBefore: true},
+		{name: "snapshot during update, update ends first", updateEndsFirst: true},
+		{name: "snapshot during update, reload ends first"},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			_, missingAcc, _ := NewJwtAccountClaim("missing")
+			resolver := &gatedFetchAccResolver{AccountResolver: &MemAccResolver{}, acc: missingAcc, blocked: make(chan struct{}, 2)}
+			opPub, err := oKp.PublicKey()
+			require_NoError(t, err)
+			opts := DefaultOptions()
+			opts.TrustedKeys = []string{opPub}
+			opts.AccountResolver = resolver
+			s := RunServer(opts)
+			defer s.Shutdown()
+
+			skp, err := nkeys.CreateAccount()
+			require_NoError(t, err)
+			skPub, err := skp.PublicKey()
+			require_NoError(t, err)
+
+			// The import from the missing account is where a claims update blocks.
+			_, apub, ac := NewJwtAccountClaim("acc")
+			ac.Imports.Add(&jwt.Import{Type: jwt.Stream, Subject: "foo.>", Account: missingAcc})
+			ac.SigningKeys.Add(skPub)
+			snapshotJWT, err := ac.Encode(oKp)
+			require_NoError(t, err)
+			require_NoError(t, resolver.Store(apub, snapshotJWT))
+			acc, err := s.LookupAccount(apub)
+			require_NoError(t, err)
+
+			// The update removes the signing key, then blocks while it resolves the import.
+			ac.SigningKeys = jwt.SigningKeys{}
+			newerJWT, err := ac.Encode(oKp)
+			require_NoError(t, err)
+			resolver.mu.Lock()
+			resolver.gated = true
+			resolver.mu.Unlock()
+			updated := make(chan error, 1)
+			go func() { updated <- s.updateAccountWithClaimJWT(acc, newerJWT) }()
+			<-resolver.blocked
+
+			// A reload reapplies the claims it found, unless they were replaced since.
+			claimJWT := snapshotJWT
+			if !test.snapshotBefore {
+				acc.mu.RLock()
+				claimJWT = acc.claimJWT
+				acc.mu.RUnlock()
+				require_Equal(t, claimJWT, newerJWT)
+			}
+			snapshot, _, err := s.verifyAccountClaims(claimJWT)
+			require_NoError(t, err)
+			reloaded := make(chan error, 1)
+			go func() { reloaded <- s.updateAccountClaimsWithRefresh(acc, snapshot, claimJWT, false, true) }()
+
+			if test.snapshotBefore {
+				select {
+				case err := <-reloaded:
+					require_NoError(t, err)
+				case <-resolver.blocked:
+					t.Fatal("reload reapplied the replaced claims")
+				}
+				resolver.release(0)
+				require_NoError(t, <-updated)
+			} else {
+				<-resolver.blocked
+				if test.updateEndsFirst {
+					resolver.release(0)
+					require_NoError(t, <-updated)
+					resolver.release(1)
+					require_NoError(t, <-reloaded)
+				} else {
+					resolver.release(1)
+					require_NoError(t, <-reloaded)
+					resolver.release(0)
+					require_NoError(t, <-updated)
+				}
+			}
+
+			acc.mu.RLock()
+			claimJWT = acc.claimJWT
+			_, signerValid := acc.hasIssuerNoLock(skPub)
+			acc.mu.RUnlock()
+			require_Equal(t, claimJWT, newerJWT)
+			require_False(t, signerValid)
+		})
+	}
+}
+
 func TestJWTAccountImportSignerRemov
```

**File**: `server/opts.go` (modified, +2/-2)
```diff
@@ -4150,13 +4150,13 @@ func parseAccounts(v any, opts *Options, errors *[]error, warnings *[]error) err
 			continue
 		}
 		if stream.pre != _EMPTY_ {
-			if err := stream.acc.addStreamImportWithClaim(ta, stream.sub, stream.pre, stream.atrc, nil); err != nil {
+			if err := stream.acc.addStreamImportWithClaim(ta, stream.sub, stream.pre, stream.atrc, nil, nil); err != nil {
 				msg := fmt.Sprintf("Error adding stream import %q: %v", stream.sub, err)
 				*errors = append(*errors, &configErr{tk, msg})
 				continue
 			}
 		} else {
-			if err := stream.acc.addMappedStreamImportWithClaim(ta, stream.sub, stream.to, stream.atrc, nil); err != nil {
+			if err := stream.acc.addMappedStreamImportWithClaim(ta, stream.sub, stream.to, stream.atrc, nil, nil); err != nil {
 				msg := fmt.Sprintf("Error adding stream import %q: %v", stream.sub, err)
 				*errors = append(*errors, &configErr{tk, msg})
 				continue
```

**File**: `server/reload.go` (modified, +8/-10)
```diff
@@ -792,13 +792,16 @@ func (s *Server) enforceAllowedAlgorithmsAfterReload() {
 				// Re-enabling a previously expired account still requires full verification
 				// (including an active non-expired operator), failing safe when expired.
 				if ac, _, err := s.verifyAccountClaims(claimJWT); err == nil && ac != nil {
-					// Skip if a newer claim update landed after our snapshot.
+					// Skip if a newer claim update landed after our snapshot, checked under
+					// the claim-update lock so one can't land in between.
+					acc.cmu.Lock()
 					acc.mu.RLock()
 					unchanged := acc.claimJWT == claimJWT
 					acc.mu.RUnlock()
 					if unchanged {
 						acc.checkExpiration(&ac.ClaimsData)
 					}
+					acc.cmu.Unlock()
 				}
 			}
 		}
@@ -864,7 +867,7 @@ func (s *Server) revalidateAllCrossAccountImports() {
 	s.accounts.Range(func(_, v any) bool {
 		acc := v.(*Account)
 		acc.mu.RLock()
-		for _, im := range acc.imports.streams {
+		for im := range acc.allStreamImports() {
 			if im != nil && im.acc != nil && im.acc != acc {
 				exporters[im.acc] = struct{}{}
 			}
@@ -893,7 +896,7 @@ func (s *Server) revalidateAllCrossAccountImports() {
 				return true
 			}
 			acc.mu.Lock()
-			for _, im := range acc.imports.streams {
+			for im := range acc.allStreamImports() {
 				if im != nil && im.acc == expAcc {
 					var valid bool
 					if !expAllowed {
@@ -993,13 +996,8 @@ func (s *Server) enforceTrustedOperatorsAfterReload() {
 				acc.expired.Store(true)
 			} else if aIssuer != _EMPTY_ && s.isTrustedIssuer(aIssuer) {
 				if ac, _, err := s.verifyAccountClaims(claimJWT); err == nil && ac != nil {
-					// Skip if a newer claim update landed after our snapshot.
-					acc.mu.RLock()
-					unchanged := acc.claimJWT == claimJWT
-					acc.mu.RUnlock()
-					if unchanged {
-						_ = s.updateAccountClaimsWithRefresh(acc, ac, claimJWT, false)
-					}
+					// Skipped if a newer claim update landed after our snapshot.
+					_ = s.updateAccountClaimsWithRefresh(acc, ac, claimJWT, false, true)
 				}
 			}
 		} else if acc == sysAcc {
```

**File**: `server/server.go` (modified, +1/-1)
```diff
@@ -2801,7 +2801,7 @@ func (s *Server) updateAccountWithClaimJWT(acc *Account, claimJWT string) error
 	}
 	accClaims, _, err := s.verifyAccountClaims(claimJWT)
 	if err == nil && accClaims != nil {
-		return s.updateAccountClaimsWithRefresh(acc, accClaims, claimJWT, true)
+		return s.updateAccountClaimsWithRefresh(acc, accClaims, claimJWT, true, false)
 	}
 	return err
 }
```

---

### Incident Patch 2: `01e4ab57` (2026-12-11)
**Commit Message**: [FIXED] Post-quantum follow-ups for reload, imports, resolvers and auth callout (#9024)

Follow-up of https://github.com/nats-io/nats-server/pull/9004:

- **Imports**: a reload invalidates the imports from an account it
expires, but a claims update that renewed the account didn't recheck
them. When a reload revoked a stream import, JetStream kept storing
messages through it, since rebuilding the import subscriptions skipped
internal clients. Revalidating imports on reload also visited every
account per exporter, now only the importing ones.
- **Resolvers**: the config check for a reload (`-t` with
`--test_reload`) created a resolver for the new options and never closed
it, and `NewDirAccResolver` and `NewCacheDirAccResolver` leaked their
store when an option failed.
- **allowed_algorithms**: lowercase ML-DSA names were accepted, while
the jwt library matches them case-sensitively. A config-mode X-Wing
`auth_callout` `xkey` makes the server sign callout requests with an
ML-DSA key, but wasn't rejected when `allowed_algorithms` held no ML-DSA
algorithm.
- **max_connect_line**: cloned options kept the default derived for the
old options, so a reload adding or removing PQ algorithms th

**File**: `server/accounts.go` (modified, +10/-3)
```diff
@@ -3593,7 +3593,9 @@ func (a *Account) hasIssuerWithGen(issuer string) (jwt.Scope, bool, uint64) {
 	return scope, ok, gen
 }
 
-func (a *Account) checkIssuerStillValid(issuer string, gen uint64) bool {
+// signersUnchangedSince reports whether the account's signing keys and their scopes are unchanged
+// since gen was read. Any signer change fails it, not only one to the signer in use.
+func (a *Account) signersUnchangedSince(gen uint64) bool {
 	a.mu.RLock()
 	defer a.mu.RUnlock()
 	return a.signerGen == gen
@@ -3773,7 +3775,10 @@ func (s *Server) updateAccountClaimsWithRefresh(a *Account, ac *jwt.AccountClaim
 	}
 
 	s.Debugf("Updating account claims: %s/%s", a.Name, ac.Name)
+	wasExpired := a.expired.Load()
 	a.checkExpiration(ac.Claims())
+	// A reload invalidates the imports from an account it expires, so recheck them once it's renewed.
+	renewed := wasExpired && !a.expired.Load()
 
 	a.mu.Lock()
 	if ac.Issuer != _EMPTY_ {
@@ -4083,7 +4088,7 @@ func (s *Server) updateAccountClaimsWithRefresh(a *Account, ac *jwt.AccountClaim
 		}
 	}
 	// Now check if stream exports have changed.
-	if !a.checkStreamExportsEqual(old) || signersChanged {
+	if !a.checkStreamExportsEqual(old) || signersChanged || renewed {
 		clients := map[*client]struct{}{}
 		// We need to check all accounts that have an import claim from this account.
 		awcsti := map[string]struct{}{}
@@ -4118,7 +4123,7 @@ func (s *Server) updateAccountClaimsWithRefresh(a *Account, ac *jwt.AccountClaim
 		}
 	}
 	// Now check if service exports have changed.
-	if !a.checkServiceExportsEqual(old) || signersChanged {
+	if !a.checkServiceExportsEqual(old) || signersChanged || renewed {
 		// We must only allow one goroutine to go through here, otherwise we could deadlock
 		// due to locking two accounts in succession.
 		s.mu.Lock()
@@ -5242,6 +5247,7 @@ func NewDirAccResolver(path string, limit int64, syncInterval time.Duration, del
 
 	res := &DirAccResolver{store, nil, syncInterval, DEFAULT_ACCOUNT_FETCH_TIMEOUT}
 	if err := res.apply(opts...); err != nil {
+		store.Close()
 		return nil, err
 	}
 	return res, nil
@@ -5328,6 +5334,7 @@ func NewCacheDirAccResolver(path string, limit int64, ttl time.Duration, opts ..
 	}
 	res := &CacheDirAccResolver{DirAccResolver{store, nil, 0, DEFAULT_ACCOUNT_FETCH_TIMEOUT}, ttl}
 	if err := res.apply(opts...); err != nil {
+		store.Close()
 		return nil, err
 	}
 	return res, nil
```

**File**: `server/auth.go` (modified, +18/-6)
```diff
@@ -1207,8 +1207,8 @@ func (s *Server) processClientOrLeafAuthentication(c *client, opts *Options, isR
 			return false
 		}
 		// Recheck signer if active account signers changed while auth was in flight.
-		if !acc.checkIssuerStillValid(juc.Issuer, signerGen) {
-			c.Debugf("User JWT issuer is no longer valid")
+		if !acc.signersUnchangedSince(signerGen) {
+			c.Debugf("Account signing keys changed while the user JWT was verified")
 			return false
 		}
 
@@ -1840,11 +1840,23 @@ func validateAuth(o *Options) error {
 			return fmt.Errorf("invalid permissions for nkey %q: %w", u.Nkey, err)
 		}
 	}
-	if o.AuthCallout != nil && o.AuthCallout.Issuer != _EMPTY_ && len(o.AllowedAlgorithms) > 0 {
+	if o.AuthCallout != nil && len(o.AllowedAlgorithms) > 0 {
 		allowed := allowedKeyAlgsFromList(o.AllowedAlgorithms)
-		if alg := nkeys.Algorithm(o.AuthCallout.Issuer); alg != nkeys.AlgUnknown {
-			if _, ok := allowed[alg]; !ok {
-				return fmt.Errorf("auth_callout issuer %q uses disallowed algorithm %q", o.AuthCallout.Issuer, alg)
+		if o.AuthCallout.Issuer != _EMPTY_ {
+			if alg := nkeys.Algorithm(o.AuthCallout.Issuer); alg != nkeys.AlgUnknown {
+				if _, ok := allowed[alg]; !ok {
+					return fmt.Errorf("auth_callout issuer %q uses disallowed algorithm %q", o.AuthCallout.Issuer, alg)
+				}
+			}
+		}
+		// An X-Wing xkey makes the server sign callout requests with an ML-DSA key.
+		if nkeys.Algorithm(o.AuthCallout.XKey) == nkeys.AlgXWingMLDSA44 {
+			var pqAllowed bool
+			for alg := range allowed {
+				pqAllowed = pqAllowed || alg.IsPostQuantum()
+			}
+			if !pqAllowed {
+				return fmt.Errorf("auth_callout xkey %q requires an ML-DSA algorithm in allowed_algorithms", o.AuthCallout.XKey)
 			}
 		}
 	}
```

**File**: `server/auth_callout.go` (modified, +2/-4)
```diff
@@ -140,7 +140,6 @@ func (s *Server) processClientOrLeafCallout(c *client, opts *Options, proxyRequi
 	s.mu.RUnlock()
 	respCh := make(chan string, 1)
 	var replied atomic.Bool
-	var raccIssuer string
 	var raccGen, targetGen uint64
 
 	decodeResponse := func(rc *client, rmsg []byte, acc *Account) (*jwt.UserClaims, string, error) {
@@ -217,7 +216,6 @@ func (s *Server) processClientOrLeafCallout(c *client, opts *Options, proxyRequi
 			if scope, ok, gen := acc.hasIssuerWithGen(cr.Issuer); !ok || scope != nil {
 				return nil, _EMPTY_, errors.New("auth callout signing key is unknown")
 			} else {
-				raccIssuer = cr.Issuer
 				raccGen = gen
 			}
 		} else if opts.AuthCallout == nil || cr.Issuer != canonicalKeyID(opts.AuthCallout.Issuer) {
@@ -465,9 +463,9 @@ func (s *Server) processClientOrLeafCallout(c *client, opts *Options, proxyRequi
 			return
 		}
 		if isOperatorMode {
-			if !racc.checkIssuerStillValid(raccIssuer, raccGen) || !targetAcc.checkIssuerStillValid(arc.Issuer, targetGen) {
+			if !racc.signersUnchangedSince(raccGen) || !targetAcc.signersUnchangedSince(targetGen) {
 				c.authViolation()
-				respCh <- "Auth callout signing key is no longer valid"
+				respCh <- "Auth callout signing keys changed during the callout"
 				return
 			}
 		}
```

**File**: `server/auth_callout_test.go` (modified, +296/-40)
```diff
@@ -5308,7 +5308,6 @@ func TestAuthCalloutPQDualXKeyAndCutover(t *testing.T) {
 	// Auth service users: one classical Ed25519 + one PQ ML-DSA-44.
 	svcEd, _ := nkeys.CreatePairWithAlg(nkeys.PrefixByteUser, nkeys.AlgEd25519)
 	svcEdPub, _ := svcEd.PublicKey()
-	svcEdSeed, _ := svcEd.Seed()
 	svcPQ, _ := nkeys.CreatePairWithAlg(nkeys.PrefixByteUser, nkeys.AlgMLDSA44)
 	svcPQPub, _ := svcPQ.PublicKey()
 	svcPQID, _ := svcPQ.ID()
@@ -5370,7 +5369,6 @@ func TestAuthCalloutPQDualXKeyAndCutover(t *testing.T) {
 	require_NoError(t, err)
 	svcCredsFile := filepath.Join(t.TempDir(), "svc.creds")
 	require_NoError(t, os.WriteFile(svcCredsFile, svcCreds, 0600))
-	_ = svcEdSeed
 
 	ncSvc, err := nats.Connect(s.ClientURL(), pqUserCredentials(t, svcCredsFile))
 	require_NoError(t, err)
@@ -5557,18 +5555,21 @@ func TestAuthCalloutNegativeSignerChecks(t *testing.T) {
 	// Operator-mode negative checks for both classical Ed25519 and PQ ML-DSA-44,
 	// covering plaintext and encrypted responses:
 	// 1. Scoped signing key rejected
-	// 2. Account identity key rejected under operator StrictSigningKeyUsage
+	// 2. Account identity key rejected under operator or account StrictSigningKeyUsage
 	// 3. Unknown signing key rejected (including when encrypted)
 	for _, alg := range []struct {
-		name      string
-		alg       nkeys.Alg
-		xkeyAlg   nkeys.Alg
-		encrypted bool
+		name          string
+		alg           nkeys.Alg
+		xkeyAlg       nkeys.Alg
+		encrypted     bool
+		accountStrict bool
 	}{
-		{"ed25519_plain", nkeys.AlgEd25519, nkeys.AlgX25519, false},
-		{"ed25519_encrypted", nkeys.AlgEd25519, nkeys.AlgX25519, true},
-		{"mldsa44_plain", nkeys.AlgMLDSA44, nkeys.AlgXWingMLDSA44, false},
-		{"mldsa44_encrypted", nkeys.AlgMLDSA44, nkeys.AlgXWingMLDSA44, true},
+		{"ed25519_plain", nkeys.AlgEd25519, nkeys.AlgX25519, false, false},
+		{"ed25519_encrypted", nkeys.AlgEd25519, nkeys.AlgX25519, true, false},
+		{"mldsa44_plain", nkeys.AlgMLDSA44, nkeys.AlgXWingMLDSA44, false, false},
+		{"mldsa44_encrypted", nkeys.AlgMLDSA44, nkeys.AlgXWingMLDSA44, true, false},
+		{"ed25519_plain_account_strict", nkeys.AlgEd25519, nkeys.AlgX25519, false, true},
+		{"mldsa44_encrypted_account_strict", nkeys.AlgMLDSA44, nkeys.AlgXWingMLDSA44, true, true},
 	} {
 		t.Run(alg.name, func(t *testing.T) {
 			if alg.encrypted && fips140.Enabled() {
@@ -5589,7 +5590,7 @@ func TestAuthCalloutNegativeSignerChecks(t *testing.T) {
 			oc := jwt.NewOperatorClaims(opPub)
 			oc.Name = "OP-STRICT"
 			oc.SystemAccount = sysID
-			oc.StrictSigningKeyUsage = true
+			oc.StrictSigningKeyUsage = !alg.accountStrict
 			oc.SigningKeys.Add(opSKPub)
 			_, err = oc.Encode(opKP)
 			require_NoError(t, err)
@@ -5639,6 +5640,7 @@ func TestAuthCalloutNegativeSignerChecks(t *testing.T) {
 			ac.Authorization.AuthUsers.Add(svcUserID)
 			ac.Authorization.AllowedAccounts.Add(accID)
 			ac.Authorization.XKey = xpub
+			ac.StrictSigningKeyUsage = alg.accountStrict
 			acJWT, err := ac.Encode(opSK)
 			require_NoError(t, err)
 
@@ -5745,38 +5747,39 @@ func TestAuthCalloutNegativeSignerChecks(t *testing.T) {
 			require_NoError(t, err)
 			ncOK.Close()
 
-			// Case 1: scoped signing key rejected.
-			mu.Lock()
-			respSigner = scopedSK
-			respIssAcc = accID
-			mu.Unlock()
-			ncBad, err := nats.Connect(s.ClientURL(), nats.NoReconnect())
-			if ncBad != nil {
-				ncBad.Close()
+			logger := &captureWarnLogger{warn: make(chan string, 100)}
+			s.SetLogger(logger, false, false)
+			requireRejected := func(signer nkeys.KeyPair, issAcc string) {
+				t.Helper()
+				mu.Lock()
+				respSigner = signer
+				respIssAcc = issAcc
+				mu.Unlock()
+				ncBad, err := nats.Connect(s.ClientURL(), nats.NoReconnect())
+				if ncBad != nil {
+					ncBad.Close()
+				}
+				require_Error(t, err)
+				for {
+					select {
+					case w := <-logger.warn:
+						if w == "Auth callout signing key is unknown" {
+							return
+						}
+					case <-time.After(time.Second):
+						t.Fatal("Expected the auth callout signing key to be rejected as unknown")
+					}
+				}
 			}
-			require_Error(t, err)
 
-			// Case 2: account identity key rejected under operator StrictSigningKeyUsage.
-			mu.Lock()
-			respSigner = accKP
-			respIssAcc = ""
-			mu.Unlock()
-			ncBad, err = nats.Connect(s.ClientURL(), nats.NoReconnect())
-			if ncBad != nil {
-				ncBad.Close()
-			}
-			require_Error(t, err)
+			// Case 1: scoped signing key rejected.
+			requireRejected(scopedSK, accID)
+
+			// Case 2: account identity key rejected under operator or account StrictSigningKeyUsage.
+			requireRejected(accKP, "")
 
 			// Case 3: unknown key rejected (even when encrypted).
-			mu.Lock()
-			respSigner = unknownKP
-			respIssAcc = accID
-			mu.Unlock()
-			ncBad, err = nats.Connect(s.ClientURL(), nats.NoReconnect())
-			if ncBad != nil {
-				ncBad.Close()
-			}
-			require_Error(t, err)
+			requireRejected(unknownKP, accID)
 		})
 	}
 
@@ -6035,6 +6038,180 @@ func TestAuthCalloutAltServerIDSystemRequests(t *testing.T) {
 
```

**File**: `server/client_test.go` (modified, +63/-14)
```diff
@@ -5374,6 +5374,23 @@ func TestMaxConnectLineDefaults(t *testing.T) {
 	oAllowedPQ.AllowedAlgorithms = []string{"ML-DSA-44", "ed25519-nkey"}
 	setBaselineOptions(oAllowedPQ)
 	require_Equal(t, oAllowedPQ.MaxConnectLine, int32(MAX_CONNECT_LINE_SIZE))
+
+	// 7. A trusted proxy with a PQ key defaults max_connect_line to 64 KiB, with an Ed25519 key it doesn't.
+	for _, tc := range []struct {
+		alg      nkeys.Alg
+		expected int32
+	}{
+		{nkeys.AlgEd25519, MAX_CONTROL_LINE_SIZE},
+		{nkeys.AlgMLDSA87, MAX_CONNECT_LINE_SIZE},
+	} {
+		proxyKP, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteUser, tc.alg)
+		require_NoError(t, err)
+		proxyPub, _ := proxyKP.PublicKey()
+		oProxy := DefaultOptions()
+		oProxy.Proxies = &ProxiesConfig{Trusted: []*ProxyConfig{{Key: proxyPub}}}
+		setBaselineOptions(oProxy)
+		require_Equal(t, oProxy.MaxConnectLine, tc.expected)
+	}
 }
 
 func TestMaxConnectLineEnforcementAndReload(t *testing.T) {
@@ -5391,16 +5408,25 @@ func TestMaxConnectLineEnforcementAndReload(t *testing.T) {
 	s, opts := RunServerWithConfig(conf)
 	defer s.Shutdown()
 
-	sendConnect := func(addr string, payloadLen int, splitAt int, isRoute bool) string {
+	var sendConnectOn func(conn net.Conn, br *bufio.Reader, payloadLen int, splitAt int, isRoute bool) string
+	dial := func(addr string) (net.Conn, *bufio.Reader) {
 		conn, err := net.DialTimeout("tcp", addr, 2*time.Second)
 		require_NoError(t, err)
-		defer conn.Close()
 		require_NoError(t, conn.SetDeadline(time.Now().Add(2*time.Second)))
 		br := bufio.NewReader(conn)
 		infoLine, err := br.ReadString('\n')
 		require_NoError(t, err)
 		require_True(t, strings.HasPrefix(infoLine, "INFO "))
+		return conn, br
+	}
 
+	sendConnect := func(addr string, payloadLen int, splitAt int, isRoute bool) string {
+		conn, br := dial(addr)
+		defer conn.Close()
+		return sendConnectOn(conn, br, payloadLen, splitAt, isRoute)
+	}
+	sendConnectOn = func(conn net.Conn, br *bufio.Reader, payloadLen int, splitAt int, isRoute bool) string {
+		var err error
 		prefix := `CONNECT {"verbose":false,"pedantic":false,"name":"`
 		if isRoute {
 			prefix = `CONNECT {"verbose":false,"pedantic":false,"cluster":"mccl-test","name":"`
@@ -5445,19 +5471,42 @@ func TestMaxConnectLineEnforcementAndReload(t *testing.T) {
 	routeOver := sendConnect(routeAddr, 4500, 0, true)
 	require_Contains(t, routeOver, "maximum control line exceeded")
 
-	// Reload max_connect_line higher (2048) and verify previously rejected client CONNECT now succeeds.
-	newConf := fmt.Sprintf(`
-		port: %d
-		max_control_line: 256
-		max_connect_line: 2048
-		cluster {
-			name: "mccl-test"
-			listen: 127.0.0.1:%d
-		}
-	`, opts.Port, opts.Cluster.Port)
-	require_NoError(t, os.WriteFile(conf, []byte(newConf), 0600))
-	require_NoError(t, s.Reload())
+	// A CONNECT without a newline is rejected once it's over the limit.
+	conn, br := dial(clientAddr)
+	_, err := conn.Write([]byte(`CONNECT {"name":"` + strings.Repeat("a", 1200)))
+	require_NoError(t, err)
+	line, _ := br.ReadString('\n')
+	require_Contains(t, line, "maximum control line exceeded")
+	conn.Close()
+
+	reloadMaxConnectLine := func(mccl int) {
+		t.Helper()
+		newConf := fmt.Sprintf(`
+			port: %d
+			max_control_line: 256
+			max_connect_line: %d
+			cluster {
+				name: "mccl-test"
+				listen: 127.0.0.1:%d
+			}
+		`, opts.Port, mccl, opts.Cluster.Port)
+		require_NoError(t, os.WriteFile(conf, []byte(newConf), 0600))
+		require_NoError(t, s.Reload())
+	}
+
+	// Reload max_connect_line higher (2048) and verify previously rejected client CONNECT now succeeds,
+	// also on a connection that was accepted before the reload.
+	preAuth, preAuthBr := dial(clientAddr)
+	defer preAuth.Close()
+	reloadMaxConnectLine(2048)
+	require_Equal(t, sendConnectOn(preAuth, preAuthBr, 1500, 600, false), "PONG\r\n")
 
 	require_Equal(t, sendConnect(clientAddr, 1500, 600, false), "PONG\r\n")
 	require_Contains(t, sendConnect(clientAddr, 2200, 0, false), "maximum control line exceeded")
+
+	// Lowering it applies to connections accepted before the reload too.
+	preAuth2, preAuth2Br := dial(clientAddr)
+	defer preAuth2.Close()
+	reloadMaxConnectLine(1024)
+	require_Contains(t, sendConnectOn(preAuth2, preAuth2Br, 1500, 0, false), "maximum control line exceeded")
 }
```

**File**: `server/dirstore.go` (modified, +3/-14)
```diff
@@ -705,19 +705,6 @@ func (store *DirJWTStore) save(publicKey string, theJWT string) error {
 	return err
 }
 
-func (store *DirJWTStore) readFile(path string) ([]byte, error) {
-	rel, err := filepath.Rel(store.directory, path)
-	if err != nil {
-		return nil, err
-	}
-	root, err := os.OpenRoot(store.directory)
-	if err != nil {
-		return nil, err
-	}
-	defer root.Close()
-	return root.ReadFile(rel)
-}
-
 // Assumes the lock is NOT held, and only updates if the jwt is new, or the one on disk is older
 // When changed, invokes jwt changed callback
 func (store *DirJWTStore) saveIfNewer(publicKey string, theJWT string) error {
@@ -764,7 +751,9 @@ func (store *DirJWTStore) saveUnlessOlder(publicKey string, theJWT string, updat
 	store.Lock()
 	var verifiedUntrusted []byte
 	for {
-		existing, err := store.readFile(path)
+		// Not through os.Root, which refuses symlinks out of the store that load and write follow.
+		// pathForKey already keeps the path inside the store.
+		existing, err := os.ReadFile(path)
 		if errors.Is(err, os.ErrNotExist) {
 			break
 		}
```

**File**: `server/dirstore_test.go` (modified, +45/-4)
```diff
@@ -403,6 +403,40 @@ func TestMergeOnlyOnNewer(t *testing.T) {
 	require_Equal(t, newerJWT, fromStore)
 }
 
+func TestDirStoreSaveIfNewerThroughSymlink(t *testing.T) {
+	t.Parallel()
+	dir, outside := t.TempDir(), t.TempDir()
+
+	dirStore, err := NewDirJWTStore(dir, false, false)
+	require_NoError(t, err)
+	defer dirStore.Close()
+
+	accountKey, err := nkeys.CreateAccount()
+	require_NoError(t, err)
+	pubKey, err := accountKey.PublicKey()
+	require_NoError(t, err)
+
+	account := jwt.NewAccountClaims(pubKey)
+	olderJWT, err := account.Encode(accountKey)
+	require_NoError(t, err)
+	time.Sleep(time.Second)
+	newerJWT, err := account.Encode(accountKey)
+	require_NoError(t, err)
+
+	// The JWT file links to a file outside the store directory.
+	target := filepath.Join(outside, pubKey+fileExtension)
+	require_NoError(t, os.WriteFile(target, []byte(olderJWT), defaultFilePerms))
+	require_NoError(t, os.Symlink(target, dirStore.pathForKey(pubKey)))
+	fromStore, err := dirStore.LoadAcc(pubKey)
+	require_NoError(t, err)
+	require_Equal(t, fromStore, olderJWT)
+
+	require_NoError(t, dirStore.saveIfNewer(pubKey, newerJWT))
+	fromStore, err = dirStore.LoadAcc(pubKey)
+	require_NoError(t, err)
+	require_Equal(t, fromStore, newerJWT)
+}
+
 func TestDirStoreMergeTieBreak(t *testing.T) {
 	accKey, err := nkeys.CreateAccount()
 	require_NoError(t, err)
@@ -1268,6 +1302,8 @@ func TestDirStoreClassicalAndPQRoundTrip(t *testing.T) {
 	}{
 		{"ed25519", nkeys.AlgEd25519},
 		{"mldsa44", nkeys.AlgMLDSA44},
+		{"mldsa65", nkeys.AlgMLDSA65},
+		{"mldsa87", nkeys.AlgMLDSA87},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
 			opKP, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteOperator, tc.alg)
@@ -1291,17 +1327,22 @@ func TestDirStoreClassicalAndPQRoundTrip(t *testing.T) {
 			require_NoError(t, err)
 			defer s2.Close()
 
-			require_NoError(t, s1.SaveAcc(accID, acJWT))
-			got, err := s1.LoadAcc(accID)
-			require_NoError(t, err)
-			require_Equal(t, got, acJWT)
+			// The full public key and the ID name the same stored JWT.
+			require_NoError(t, s1.SaveAcc(accPub, acJWT))
+			for _, key := range []string{accID, accPub} {
+				got, err := s1.LoadAcc(key)
+				require_NoError(t, err)
+				require_Equal(t, got, acJWT)
+			}
+			require_NotEqual(t, s1.Hash(), [sha256.Size]byte{})
 
 			pack, err := s1.Pack(-1)
 			require_NoError(t, err)
 			require_NoError(t, s2.Merge(pack))
 			got2, err := s2.LoadAcc(accID)
 			require_NoError(t, err)
 			require_Equal(t, got2, acJWT)
+			require_Equal(t, s2.Hash(), s1.Hash())
 
 			require_NoError(t, s1.delete(accID, time.Now().UTC().Unix()+5, nil))
 			var delPacks []string
```

**File**: `server/events.go` (modified, +76/-21)
```diff
@@ -26,6 +26,7 @@ import (
 	"net/http"
 	"runtime"
 	"runtime/debug"
+	"slices"
 	"strconv"
 	"strings"
 	"sync"
@@ -144,7 +145,7 @@ type internal struct {
 	inboxPre       string
 	remoteStatsSub *subscription
 	lastStatsz     time.Time
-	altServerIDs   map[string]struct{}
+	altServerIDs   map[string][]*subscription
 }
 
 // ServerStatsMsg is sent periodically with stats updates.
@@ -241,6 +242,8 @@ type ServerID struct {
 	Name string `json:"name"`
 	Host string `json:"host"`
 	ID   string `json:"id"`
+	// AltIDs are the other server IDs that sign auth callout requests, which address this server too.
+	AltIDs []string `json:"alt_ids,omitempty"`
 }
 
 // Type for our server capabilities.
@@ -1299,7 +1302,7 @@ func (s *Server) initEventTracking() {
 		s.Errorf("Error setting up internal tracking: %v", err)
 		return
 	}
-	if err := s.subscribeServerDirectHandlers(s.info.ID, true); err != nil {
+	if _, err := s.subscribeServerDirectHandlers(s.info.ID, true); err != nil {
 		s.Errorf("Error setting up %v", err)
 		return
 	}
@@ -1442,7 +1445,23 @@ func (s *Server) initEventTracking() {
 	}
 }
 
-func (s *Server) subscribeServerDirectHandlers(serverID string, includePing bool) error {
+// subscribeServerDirectHandlers returns the subscriptions it made, or none if one of them failed.
+func (s *Server) subscribeServerDirectHandlers(serverID string, includePing bool) (subs []*subscription, err error) {
+	defer func() {
+		if err != nil {
+			for _, sub := range subs {
+				s.sysUnsubscribe(sub)
+			}
+			subs = nil
+		}
+	}()
+	subscribe := func(subject string, cb msgHandler) error {
+		sub, err := s.sysSubscribe(subject, cb)
+		if err == nil {
+			subs = append(subs, sub)
+		}
+		return err
+	}
 	monSrvc := map[string]sysMsgHandler{
 		"IDZ":    s.idzReq,
 		"STATSZ": s.statszReq,
@@ -1520,29 +1539,29 @@ func (s *Server) subscribeServerDirectHandlers(serverID string, includePing bool
 			h = s.noInlineCallback(req)
 		}
 		subject := fmt.Sprintf(serverDirectReqSubj, serverID, name)
-		if _, err := s.sysSubscribe(subject, h); err != nil {
-			return fmt.Errorf("internal tracking: %w", err)
+		if err := subscribe(subject, h); err != nil {
+			return subs, fmt.Errorf("internal tracking: %w", err)
 		}
 		if includePing {
 			subject = fmt.Sprintf(serverPingReqSubj, name)
-			if _, err := s.sysSubscribe(subject, h); err != nil {
-				return fmt.Errorf("internal tracking: %w", err)
+			if err := subscribe(subject, h); err != nil {
+				return subs, fmt.Errorf("internal tracking: %w", err)
 			}
 		}
 	}
 	// Listen for requests to reload the server configuration.
-	if _, err := s.sysSubscribe(fmt.Sprintf(serverReloadReqSubj, serverID), s.noInlineCallback(s.reloadConfig)); err != nil {
-		return fmt.Errorf("server reload handler: %w", err)
+	if err := subscribe(fmt.Sprintf(serverReloadReqSubj, serverID), s.noInlineCallback(s.reloadConfig)); err != nil {
+		return subs, fmt.Errorf("server reload handler: %w", err)
 	}
 	// Client connection kick
-	if _, err := s.sysSubscribe(fmt.Sprintf(clientKickReqSubj, serverID), s.noInlineCallback(s.kickClient)); err != nil {
-		return fmt.Errorf("client kick service: %w", err)
+	if err := subscribe(fmt.Sprintf(clientKickReqSubj, serverID), s.noInlineCallback(s.kickClient)); err != nil {
+		return subs, fmt.Errorf("client kick service: %w", err)
 	}
 	// Client connection LDM
-	if _, err := s.sysSubscribe(fmt.Sprintf(clientLDMReqSubj, serverID), s.noInlineCallback(s.ldmClient)); err != nil {
-		return fmt.Errorf("client LDM service: %w", err)
+	if err := subscribe(fmt.Sprintf(clientLDMReqSubj, serverID), s.noInlineCallback(s.ldmClient)); err != nil {
+		return subs, fmt.Errorf("client LDM service: %w", err)
 	}
-	return nil
+	return subs, nil
 }
 
 // ensureAltServerIDSubscribed registers $SYS.REQ.SERVER.<altID>.* aliases for an
@@ -1553,26 +1572,56 @@ func (s *Server) ensureAltServerIDSubscribed(altID string) {
 		return
 	}
 	s.mu.Lock()
-	if altID == s.info.ID || s.sys == nil {
+	// A caller may still hold a key that was replaced since, its ID is no longer subscribed.
+	if altID == s.info.ID || s.sys == nil || (altID != s.legacyPub && altID != s.pqPub) {
 		s.mu.Unlock()
 		return
 	}
 	if s.sys.altServerIDs == nil {
-		s.sys.altServerIDs = make(map[string]struct{})
+		s.sys.altServerIDs = make(map[string][]*subscription)
 	}
 	if _, ok := s.sys.altServerIDs[altID]; ok {
 		s.mu.Unlock()
 		return
 	}
-	s.sys.altServerIDs[altID] = struct{}{}
+	// Reserved before subscribing, so concurrent callers don't subscribe it twice.
+	s.sys.altServerIDs[altID] = nil
 	s.mu.Unlock()
 
-	if err := s.subscribeServerDirectHandlers(altID, false); err != nil {
-		s.mu.Lock()
-		if s.sys != nil {
+	subs, err := s.subscribeServerDirectHandlers(altID, false)
+	var reserved bool
+	s.mu.Lock()
+	if s.sys != nil {
+		_, reserved = s.sys.altServerIDs[altID]
+		if err != nil {
 			delete(s.sys.altServerIDs, altID)
+		} else if reserved {
+			s.sys.altServerIDs[altID] = subs
 		}
-		s.mu.Unlock()
+	}
+	
```

---

### Incident Patch 3: `00e50dfb` (2026-12-11)
**Commit Message**: [FIXED] Trusted operator expiry on reload and in healthz (#9022)

Follow-up of https://github.com/nats-io/nats-server/pull/9004. A reload
skipped the operator expiry check only when every trusted operator was
unchanged, so renewing one operator while another was expired was
rejected for the expired one. It also required an unchanged operator to
be self-signed, even though only a changed one is verified against the
active operator's key. Only operators identical to the active ones are
now exempt from the expiry check, and only changed ones need to be
self-signed.
 
Also adds an opt-in `/healthz?operators-valid=true` check that reports
once no trusted operator is valid anymore, naming the operator that
expired last, since logins and account updates then fail until a renewed
operator JWT is reloaded. It's opt-in since a restart can't recover from
it, the server won't start with an expired operator.

**File**: `server/jwt.go` (modified, +9/-2)
```diff
@@ -18,6 +18,8 @@ import (
 	"fmt"
 	"net"
 	"os"
+	"reflect"
+	"slices"
 	"strings"
 	"time"
 
@@ -239,7 +241,9 @@ func firstBlockingValidationIssue(vr *jwt.ValidationResults, includeTimeChecks b
 	return nil
 }
 
-func validateTrustedOperatorsWithTimeCheck(o *Options, checkTime bool) error {
+// validateTrustedOperatorsWithTimeCheck validates the trusted operators.
+// An operator unchanged from activeOps is not rejected for its expiry or not-before time.
+func validateTrustedOperatorsWithTimeCheck(o *Options, activeOps []*jwt.OperatorClaims) error {
 	if len(o.TrustedOperators) == 0 {
 		// if we have no operator, default sentinel shouldn't be set
 		if o.DefaultSentinel != _EMPTY_ {
@@ -331,7 +335,10 @@ func validateTrustedOperatorsWithTimeCheck(o *Options, checkTime bool) error {
 		opCopy.OperatorServiceURLs = nil
 		vr := jwt.CreateValidationResults()
 		opCopy.Validate(vr)
-		if issue := firstBlockingValidationIssue(vr, checkTime); issue != nil {
+		unchanged := slices.ContainsFunc(activeOps, func(active *jwt.OperatorClaims) bool {
+			return reflect.DeepEqual(active, opc)
+		})
+		if issue := firstBlockingValidationIssue(vr, !unchanged); issue != nil {
 			return fmt.Errorf("operator %s is not valid: %v", opc.Subject, issue)
 		}
 		if _, ok := allowedKeyAlgs[nkeys.Algorithm(opc.Issuer)]; !ok {
```

**File**: `server/monitor.go` (modified, +20/-0)
```diff
@@ -3044,6 +3044,7 @@ type HealthzOptions struct {
 	JSServerOnly         bool   `json:"js-server-only,omitempty"`
 	JSMetaOnly           bool   `json:"js-meta-only,omitempty"`
 	LeafRemotesConnected bool   `json:"leaf-remotes-connected,omitempty"`
+	OperatorsValid       bool   `json:"operators-valid,omitempty"`
 	Account              string `json:"account,omitempty"`
 	Stream               string `json:"stream,omitempty"`
 	Consumer             string `json:"consumer,omitempty"`
@@ -3625,6 +3626,10 @@ func (s *Server) HandleHealthz(w http.ResponseWriter, r *http.Request) {
 	if err != nil {
 		return
 	}
+	operatorsValid, err := decodeBool(w, r, "operators-valid")
+	if err != nil {
+		return
+	}
 
 	includeDetails, err := decodeBool(w, r, "details")
 	if err != nil {
@@ -3637,6 +3642,7 @@ func (s *Server) HandleHealthz(w http.ResponseWriter, r *http.Request) {
 		JSServerOnly:         jsServerOnly,
 		JSMetaOnly:           jsMetaOnly,
 		LeafRemotesConnected: leafRemotesConnected,
+		OperatorsValid:       operatorsValid,
 		Account:              r.URL.Query().Get("account"),
 		Stream:               r.URL.Query().Get("stream"),
 		Consumer:             r.URL.Query().Get("consumer"),
@@ -3747,6 +3753,20 @@ func (s *Server) healthz(opts *HealthzOptions) *HealthStatus {
 		}
 	}
 
+	// If requested, make sure a trusted operator is still valid, opt-in since a restart can't recover from it.
+	if opts.OperatorsValid {
+		if err := s.expiredTrustedOperatorsError(); err != nil {
+			health.StatusCode = http.StatusServiceUnavailable
+			health.Status = na
+			if !details {
+				health.Error = err.Error()
+			} else {
+				health.Errors = append(health.Errors, HealthzError{Type: HealthzErrorConn, Error: err.Error()})
+			}
+			return health
+		}
+	}
+
 	// If JSServerOnly is true, then do not check further accounts, streams and consumers.
 	if opts.JSServerOnly {
 		return health
```

**File**: `server/monitor_test.go` (modified, +118/-0)
```diff
@@ -7305,6 +7305,124 @@ func TestMonitorHealthzLeafRemotes(t *testing.T) {
 	checkStatus("?leaf-remotes-connected=true", http.StatusOK)
 }
 
+func TestMonitorHealthzExpiredTrustedOperator(t *testing.T) {
+	for _, withJS := range []bool{false, true} {
+		t.Run(fmt.Sprintf("jetstream=%v", withJS), func(t *testing.T) {
+			opKP, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteOperator, nkeys.AlgEd25519)
+			require_NoError(t, err)
+			opPub, _ := opKP.PublicKey()
+			sysKP, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteAccount, nkeys.AlgEd25519)
+			require_NoError(t, err)
+			sysPub, _ := sysKP.PublicKey()
+			sysJWT, err := jwt.NewAccountClaims(sysPub).Encode(opKP)
+			require_NoError(t, err)
+
+			js := _EMPTY_
+			if withJS {
+				js = fmt.Sprintf("jetstream: {store_dir: %q}", t.TempDir())
+			}
+			render := func(expires int64) []byte {
+				t.Helper()
+				oc := jwt.NewOperatorClaims(opPub)
+				oc.SystemAccount = sysPub
+				oc.Expires = expires
+				opJWT, err := oc.Encode(opKP)
+				require_NoError(t, err)
+				return fmt.Appendf(nil, `
+					listen: 127.0.0.1:-1
+					http: 127.0.0.1:-1
+					%s
+					operator: %q
+					system_account: %q
+					resolver: MEMORY
+					resolver_preload: {
+						%s: %q
+					}
+				`, js, opJWT, sysPub, sysPub, sysJWT)
+			}
+
+			exp := time.Now().Add(2 * time.Second).Unix()
+			conf := createConfFile(t, render(exp))
+			s, _ := RunServerWithConfig(conf)
+			defer s.Shutdown()
+
+			get := func(query string) (int, HealthStatus) {
+				t.Helper()
+				resp, err := http.Get(fmt.Sprintf("http://%s/healthz%s", s.MonitorAddr(), query))
+				require_NoError(t, err)
+				defer resp.Body.Close()
+				var hs HealthStatus
+				require_NoError(t, json.NewDecoder(resp.Body).Decode(&hs))
+				return resp.StatusCode, hs
+			}
+			checkStatus := func(query string, expected int) {
+				t.Helper()
+				checkFor(t, 10*time.Second, 50*time.Millisecond, func() error {
+					if code, hs := get(query); code != expected {
+						return fmt.Errorf("status %d, expected %d: %s", code, expected, hs.Error)
+					}
+					return nil
+				})
+			}
+			checkStatus(_EMPTY_, http.StatusOK)
+			checkStatus("?operators-valid=true", http.StatusOK)
+
+			// Once expired, only the opt-in check reports it.
+			for time.Now().Unix() <= exp {
+				time.Sleep(100 * time.Millisecond)
+			}
+			for _, query := range []string{"?operators-valid=true", "?operators-valid=true&js-server-only=true"} {
+				code, hs := get(query)
+				require_Equal(t, code, http.StatusServiceUnavailable)
+				require_Contains(t, hs.Error, "JWT expired at")
+			}
+			code, hs := get("?operators-valid=true&details=true")
+			require_Equal(t, code, http.StatusServiceUnavailable)
+			require_Equal(t, len(hs.Errors), 1)
+			require_Equal(t, hs.Errors[0].Type, HealthzErrorConn)
+			for _, query := range []string{_EMPTY_, "?js-server-only=true", "?js-enabled-only=true", "?js-meta-only=true"} {
+				code, _ = get(query)
+				require_Equal(t, code, http.StatusOK)
+			}
+
+			// Reloading a renewed operator recovers.
+			changeCurrentConfigContentWithNewContent(t, conf, render(0))
+			require_NoError(t, s.Reload())
+			code, _ = get("?operators-valid=true")
+			require_Equal(t, code, http.StatusOK)
+		})
+	}
+}
+
+func TestMonitorHealthzExpiredTrustedOperatorsReportsLastExpired(t *testing.T) {
+	now := time.Now()
+	op := func(name string, nbf, exp time.Duration) *jwt.OperatorClaims {
+		oc := jwt.NewOperatorClaims(name)
+		if nbf != 0 {
+			oc.NotBefore = now.Add(nbf).Unix()
+		}
+		if exp != 0 {
+			oc.Expires = now.Add(exp).Unix()
+		}
+		return oc
+	}
+	check := func(expected string, ops ...*jwt.OperatorClaims) {
+		t.Helper()
+		s := &Server{opts: &Options{TrustedOperators: ops}}
+		err := s.expiredTrustedOperatorsError()
+		if expected == _EMPTY_ {
+			require_NoError(t, err)
+			return
+		}
+		require_Error(t, err)
+		require_Contains(t, err.Error(), expected)
+	}
+	check(`"B" JWT expired at`, op("A", 0, -2*time.Hour), op("B", 0, -time.Hour), op("C", 0, -3*time.Hour))
+	check(`"B" JWT is not valid before`, op("A", 2*time.Hour, 0), op("B", time.Hour, 0))
+	check(`"A" JWT expired at`, op("A", 0, -time.Hour), op("B", time.Hour, 0))
+	check(_EMPTY_, op("A", 0, -time.Hour), op("B", 0, time.Hour))
+}
+
 func TestMonitorHealthzLeafRemotesMultipleAndDisabled(t *testing.T) {
 	// None of these remotes can complete a connection.
 	a, b, c := monitorHealthzStalledRemoteURL(t), monitorHealthzStalledRemoteURL(t), monitorHealthzStalledRemoteURL(t)
```

**File**: `server/opts.go` (modified, +6/-1)
```diff
@@ -6748,7 +6748,12 @@ func ConfigureOptions(fs *flag.FlagSet, args []string, printVersion, printHelp,
 	if opts.CheckConfig {
 		copts := opts.Clone()
 		setBaselineOptions(copts)
-		if err = validateOptionsWithOperatorTimeCheck(copts, opts.CheckReloadTo == _EMPTY_); err != nil {
+		// When checking a reload, these are the options of a server that's already running.
+		var activeOps []*jwt.OperatorClaims
+		if opts.CheckReloadTo != _EMPTY_ {
+			activeOps = copts.TrustedOperators
+		}
+		if err = validateOptionsWithOperatorTimeCheck(copts, activeOps); err != nil {
 			return nil, err
 		}
 		// Check whether a server running with these options can reload the config file.
```

**File**: `server/reload.go` (modified, +7/-49)
```diff
@@ -1109,11 +1109,11 @@ func validateTrustedOperatorsReload(oldOpts, newOpts *Options) error {
 		if canonicalKeyID(oldOp.SystemAccount) != canonicalKeyID(newOp.SystemAccount) {
 			return fmt.Errorf("system_account changed for operator %q", oldOp.Subject)
 		}
-		if !newOp.IsSelfSigned() {
-			return fmt.Errorf("updated operator %q must be self-signed", newOp.Subject)
-		}
 		// Verify any changed same-subject operator directly against the active operator's public key.
 		if !reflect.DeepEqual(oldOp, newOp) {
+			if !newOp.IsSelfSigned() {
+				return fmt.Errorf("updated operator %q must be self-signed", newOp.Subject)
+			}
 			oldPub := oldOp.SubjectPublicKey()
 			if oldPub == _EMPTY_ {
 				return fmt.Errorf("missing active operator public key for %q", oldOp.Subject)
@@ -2103,7 +2103,7 @@ func prepareReloadOptions(curOpts, newOpts *Options) *Options {
 // Both options are changed by the check and should not be re-used.
 func CheckReload(curOpts, newOpts *Options) error {
 	setBaselineOptions(curOpts)
-	if err := validateOptionsWithOperatorTimeCheck(curOpts, false); err != nil {
+	if err := validateOptionsWithOperatorTimeCheck(curOpts, curOpts.TrustedOperators); err != nil {
 		return err
 	}
 	return checkReload(curOpts, newOpts)
@@ -2194,13 +2194,9 @@ func checkReloadOptions(s *Server, curOpts, newOpts *Options) ([]option, error)
 	// effects of calling validateOptions(), in that some default values
 	// may be set, etc... but that should be ok since the current options
 	// went through the same process on startup/previous reload.
-	// Allow unrelated reloads (e.g. TLS cert rotation) to proceed when the
-	// trusted operators themselves are unchanged, even if an operator is expired.
-	checkOperatorTime := true
-	if curOpts != nil && len(curOpts.TrustedOperators) > 0 && sameTrustedOperators(curOpts.TrustedOperators, newOpts.TrustedOperators) {
-		checkOperatorTime = false
-	}
-	if err := validateOptionsWithOperatorTimeCheck(newOpts, checkOperatorTime); err != nil {
+	// Allow unrelated reloads (e.g. TLS cert rotation), and renewing one operator,
+	// while an unchanged operator is expired.
+	if err := validateOptionsWithOperatorTimeCheck(newOpts, curOpts.TrustedOperators); err != nil {
 		return nil, err
 	}
 	if err := validateResolverPreloadsForOpts(newOpts); err != nil {
@@ -2209,44 +2205,6 @@ func checkReloadOptions(s *Server, curOpts, newOpts *Options) ([]option, error)
 	return diffOptions(s, curOpts, newOpts)
 }
 
-// sameTrustedOperators reports whether a and b contain the same operator claims
-// regardless of slice order, without mutating either slice (imposeOrder sorts
-// TrustedOperators in place during diffOptions).
-func sameTrustedOperators(a, b []*jwt.OperatorClaims) bool {
-	if len(a) != len(b) {
-		return false
-	}
-	if len(a) == 0 {
-		return true
-	}
-	sa := append([]*jwt.OperatorClaims(nil), a...)
-	sb := append([]*jwt.OperatorClaims(nil), b...)
-	cmpOp := func(x, y *jwt.OperatorClaims) int {
-		if x == nil || y == nil {
-			if x == y {
-				return 0
-			}
-			if x == nil {
-				return -1
-			}
-			return 1
-		}
-		if c := cmp.Compare(x.Issuer, y.Issuer); c != 0 {
-			return c
-		}
-		if c := cmp.Compare(x.Subject, y.Subject); c != 0 {
-			return c
-		}
-		if c := cmp.Compare(x.IssuedAt, y.IssuedAt); c != 0 {
-			return c
-		}
-		return cmp.Compare(x.ID, y.ID)
-	}
-	slices.SortFunc(sa, cmpOp)
-	slices.SortFunc(sb, cmpOp)
-	return reflect.DeepEqual(sa, sb)
-}
-
 // For the purpose of comparing, impose a order on slice data types where order does not matter
 func imposeOrder(value any) error {
 	switch value := value.(type) {
```

**File**: `server/reload_test.go` (modified, +292/-3)
```diff
@@ -9506,7 +9506,7 @@ func TestReloadTrustedOperatorUpdatesVarzAndAllowsUnrelatedReloadWhenExpired(t *
 
 	// Wait until operator is expired.
 	checkFor(t, 5*time.Second, 100*time.Millisecond, func() error {
-		if time.Now().UTC().Unix() < ocExp.Expires {
+		if time.Now().UTC().Unix() <= ocExp.Expires {
 			return fmt.Errorf("waiting for operator expiry")
 		}
 		return nil
@@ -9517,6 +9517,15 @@ func TestReloadTrustedOperatorUpdatesVarzAndAllowsUnrelatedReloadWhenExpired(t *
 	require_NoError(t, s.Reload())
 	require_Equal(t, s.getOpts().MaxPayload, int32(2*1024*1024))
 
+	// Populate the cached /varz before the renewal, like a monitoring scrape would.
+	httpVarz := func() *Varz {
+		rr := httptest.NewRecorder()
+		s.HandleVarz(rr, httptest.NewRequest("GET", "/varz", nil))
+		var hv Varz
+		require_NoError(t, json.Unmarshal(rr.Body.Bytes(), &hv))
+		return &hv
+	}
+	httpVarz()
 	// Renew operator with a new JWT and verify /varz reflects the updated operator JWT & claim.
 	ocRenew := jwt.NewOperatorClaims(opPub)
 	ocRenew.Name = "OP-RENEWED"
@@ -9526,14 +9535,294 @@ func TestReloadTrustedOperatorUpdatesVarzAndAllowsUnrelatedReloadWhenExpired(t *
 	require_NoError(t, os.WriteFile(opFile, []byte(opRenewJWT), 0600))
 	require_NoError(t, s.Reload())
 
-	v, err := s.Varz(nil)
-	require_NoError(t, err)
+	v := httpVarz()
 	require_Len(t, len(v.TrustedOperatorsJwt), 1)
 	require_Equal(t, v.TrustedOperatorsJwt[0], opRenewJWT)
 	require_Len(t, len(v.TrustedOperatorsClaim), 1)
 	require_Equal(t, v.TrustedOperatorsClaim[0].Name, "OP-RENEWED")
 }
 
+func TestConfigReloadRenewOperatorWhileAnotherIsExpired(t *testing.T) {
+	opA, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteOperator, nkeys.AlgEd25519)
+	require_NoError(t, err)
+	opAPub, _ := opA.PublicKey()
+	opB, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteOperator, nkeys.AlgMLDSA44)
+	require_NoError(t, err)
+	opBPub, _ := opB.PublicKey()
+	sysKP, err := nkeys.CreatePairWithAlg(nkeys.PrefixByteAccount, nkeys.AlgEd25519)
+	require_NoError(t, err)
+	sysPub, _ := sysKP.PublicKey()
+
+	exp := time.Now().Add(2 * time.Second).Unix()
+	encodeOp := func(kp nkeys.KeyPair, pub, name string, expires int64) string {
+		t.Helper()
+		oc := jwt.NewOperatorClaims(pub)
+		oc.Name = name
+		oc.SystemAccount = sysPub
+		oc.Expires = expires
+		opJWT, err := oc.Encode(kp)
+		require_NoError(t, err)
+		return opJWT
+	}
+	opAJWT := encodeOp(opA, opAPub, "OP-A", exp)
+	opBJWT := encodeOp(opB, opBPub, "OP-B", exp)
+
+	sysJWT, err := jwt.NewAccountClaims(sysPub).Encode(opA)
+	require_NoError(t, err)
+	accAKP, err := nkeys.CreateAccount()
+	require_NoError(t, err)
+	accAPub, _ := accAKP.PublicKey()
+	accAJWT, err := jwt.NewAccountClaims(accAPub).Encode(opA)
+	require_NoError(t, err)
+	accBKP, err := nkeys.CreateAccount()
+	require_NoError(t, err)
+	accBPub, _ := accBKP.PublicKey()
+	accBJWT, err := jwt.NewAccountClaims(accBPub).Encode(opB)
+	require_NoError(t, err)
+
+	render := func(opBJWT string) []byte {
+		return fmt.Appendf(nil, `
+			listen: 127.0.0.1:-1
+			operators: [%q, %q]
+			system_account: %q
+			resolver: MEMORY
+			resolver_preload: {
+				%s: %q
+				%s: %q
+				%s: %q
+			}
+		`, opAJWT, opBJWT, sysPub, sysPub, sysJWT, accAPub, accAJWT, accBPub, accBJWT)
+	}
+
+	conf := createConfFile(t, render(opBJWT))
+	defer removeFile(t, conf)
+	s, _ := RunServerWithConfig(conf)
+	defer s.Shutdown()
+
+	ncA := natsConnect(t, s.ClientURL(), createUserCreds(t, s, accAKP), nats.NoReconnect())
+	defer ncA.Close()
+	ncB := natsConnect(t, s.ClientURL(), createUserCreds(t, s, accBKP), nats.NoReconnect())
+	defer ncB.Close()
+
+	for time.Now().Unix() <= exp {
+		time.Sleep(100 * time.Millisecond)
+	}
+
+	// Replacing OP-B by another expired JWT is rejected.
+	changeCurrentConfigContentWithNewContent(t, conf, render(encodeOp(opB, opBPub, "OP-B2", exp)))
+	err = s.Reload()
+	require_Error(t, err)
+	require_Contains(t, err.Error(), fmt.Sprintf("operator %s is not valid", canonicalKeyID(opBPub)), "expired")
+
+	// Renewing OP-B succeeds while the unchanged OP-A stays expired, also on later reloads.
+	changeCurrentConfigContentWithNewContent(t, conf, render(encodeOp(opB, opBPub, "OP-B", 0)))
+	require_NoError(t, s.Reload())
+	require_NoError(t, s.Reload())
+
+	// Existing connections under both operators survive.
+	require_NoError(t, ncA.Flush())
+	require_NoError(t, ncB.Flush())
+
+	// New logins work under the renewed OP-B, but not under the expired OP-A.
+	nc, err := nats.Connect(s.ClientURL(), createUserCreds(t, s, accBKP))
+	require_NoError(t, err)
+	nc.Close()
+	_, err = nats.Connect(s.ClientURL(), createUserCreds(t, s, accAKP))
+	require_True(t, errors.Is(err, nats.ErrAuthorization))
+}
+
+func TestConfigReloadUnrelatedWhileSameSubjectOperatorIsExpired(t *testing.T) {
+	opKP, err := nkeys.CreateOperator()
+	require_NoError(t, err)
+	opPub, _ := opKP.PublicKey()
+	sysKP, err := nkeys.CreateAccount()
+	require_NoError(t, err)
+	sysPub, _ := sysKP.PublicKey()
+
+	encodeOp := func(name string, e
```

**File**: `server/server.go` (modified, +35/-3)
```diff
@@ -1253,10 +1253,12 @@ func validatePinnedCerts(pinned PinnedCertSet) error {
 }
 
 func validateOptions(o *Options) error {
-	return validateOptionsWithOperatorTimeCheck(o, true)
+	return validateOptionsWithOperatorTimeCheck(o, nil)
 }
 
-func validateOptionsWithOperatorTimeCheck(o *Options, checkOperatorTime bool) error {
+// validateOptionsWithOperatorTimeCheck validates the options like validateOptions,
+// but an operator unchanged from activeOps may be expired or not yet valid.
+func validateOptionsWithOperatorTimeCheck(o *Options, activeOps []*jwt.OperatorClaims) error {
 	if o.LameDuckDuration > 0 && o.LameDuckGracePeriod >= o.LameDuckDuration {
 		return fmt.Errorf("lame duck grace period (%v) should be strictly lower than lame duck duration (%v)",
 			o.LameDuckGracePeriod, o.LameDuckDuration)
@@ -1272,7 +1274,7 @@ func validateOptionsWithOperatorTimeCheck(o *Options, checkOperatorTime bool) er
 		return err
 	}
 	// Check that the trust configuration is correct.
-	if err := validateTrustedOperatorsWithTimeCheck(o, checkOperatorTime); err != nil {
+	if err := validateTrustedOperatorsWithTimeCheck(o, activeOps); err != nil {
 		return err
 	}
 	// Check on leaf nodes which will require a system
@@ -2132,6 +2134,36 @@ func (s *Server) resolveOperatorKeyWithTimeCheckLocked(issuerID string, checkTim
 	return _EMPTY_, false
 }
 
+// expiredTrustedOperatorsError returns an error once no trusted operator is valid anymore.
+// Logins and account updates then fail until a renewed operator JWT is reloaded.
+func (s *Server) expiredTrustedOperatorsError() error {
+	ops := s.getOpts().TrustedOperators
+	if len(ops) == 0 {
+		return nil
+	}
+	now := time.Now().Unix()
+	// Report the operator that expired last, or else the one that becomes valid first.
+	var expired, notYetValid *jwt.OperatorClaims
+	for _, op := range ops {
+		switch {
+		case op.Expires > 0 && now >= op.Expires:
+			if expired == nil || op.Expires > expired.Expires {
+				expired = op
+			}
+		case op.NotBefore > now:
+			if notYetValid == nil || op.NotBefore < notYetValid.NotBefore {
+				notYetValid = op
+			}
+		default:
+			return nil
+		}
+	}
+	if expired != nil {
+		return fmt.Errorf("trusted operator %q JWT expired at %s", expired.Subject, time.Unix(expired.Expires, 0).UTC().Format(time.RFC3339))
+	}
+	return fmt.Errorf("trusted operator %q JWT is not valid before %s", notYetValid.Subject, time.Unix(notYetValid.NotBefore, 0).UTC().Format(time.RFC3339))
+}
+
 func (s *Server) resolveOperatorKey(issuerID string) (string, bool) {
 	s.mu.RLock()
 	defer s.mu.RUnlock()
```

#### Recent Merged Pull Requests:
- **PR #9024** (2026-12-11): [FIXED] Post-quantum follow-ups for reload, imports, resolvers and auth callout (@MauriceVanVeen)
- **PR #9023** (2026-12-11): [FIXED] Stream imports and reloads racing an account claims update (@MauriceVanVeen)
- **PR #9022** (2026-12-11): [FIXED] Trusted operator expiry on reload and in healthz (@MauriceVanVeen)
- **PR #9020** (2026-12-10): Update nkeys to v0.5.1 and jwt/v2 to v2.9.1 for RFC 9964 ML-DSA JWTs (@derekcollison)
- **PR #9019** (2026-12-10): [IMPROVED] Avoid consumer flusher polling on shutdown (@sciascid)
- **PR #9016** (2026-12-10): Refuse an account claims update with an older JWT (@derekcollison)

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

## X. [FIXED] Stream imports and reloads racing an account claims update

**RULE**:
When implementing operations in `server/accounts.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nats-io/nats-server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e6b5c4f7`: [FIXED] Stream imports and reloads racing an account claims update. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/accounts.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"iter"
	streams []*streamImport
	// Stream imports that claims updates are still building, so export changes reach them too.
	building []*[]*streamImport
// allStreamImports iterates over the current stream imports and those still being built.
// Lock should be held.
func (a *Account) allStreamImports() iter.Seq[*streamImport] {
	return func(yield func(*streamImport) bool) {
		for _, si := range a.imports.streams {
			if !yield(si) {
				return
			}
		}
		for _, b := range a.imports.building {
			for _, si := range *b {
				if !yield(si) {
					return
				}
			}
		}
	}
}

	return a.addStreamImportWithClaim(account, from, prefix, false, imClaim, nil)
func (a *Account) addStreamImportWithClaim(account *Account, from, prefix string, allowTrace bool, imClaim *jwt.Import, streams *[]*streamImport) error {
	return a.addMappedStreamImportWithClaim(account, from, prefix+from, allowTrace, imClaim, streams)
	return a.addMappedStreamImportWithClaim(account, from, to, false, imClaim, nil)
func (a *Account) addMappedStreamImportWithClaim(account *Account, from, to string, allowTrace bool, imClaim *jwt.Import, streams *[]*streamImport) error {
	// Add to the current stream imports, unless a cla
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	streams  []*streamImport
	return a.addStreamImportWithClaim(account, from, prefix, false, imClaim)
func (a *Account) addStreamImportWithClaim(account *Account, from, prefix string, allowTrace bool, imClaim *jwt.Import) error {
	return a.addMappedStreamImportWithClaim(account, from, prefix+from, allowTrace, imClaim)
	return a.addMappedStreamImportWithClaim(account, from, to, false, imClaim)
func (a *Account) addMappedStreamImportWithClaim(account *Account, from, to string, allowTrace bool, imClaim *jwt.Import) error {
	if a.isStreamImportDuplicate(account, from) {
	a.imports.streams = append(a.imports.streams, si)
			for i, im := range a.imports.streams {
					a.imports.streams = append(a.imports.streams[:i], a.imports.streams[i+1:]...)
func (a *Account) isStreamImportDuplicate(acc *Account, from string) bool {
	for _, si := range a.imports.streams {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6b5c4f7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
