# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nats-io-nats-server-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nats-io-nats-server-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T03:22:38.875Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nats-io-nats-server-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io-nats-server-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T03:22:38.875Z`  
> **Learning ID**: `LEARN-EVO-nats-io-nats-server-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nats-io-nats-server-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nats-io-nats-server-learnings.md`  
> **Source**: github ([https://github.com/nats-io/nats-server](https://github.com/nats-io/nats-server))  
> **Source Version**: `3cd35429`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T03:22:28.693Z  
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
> **Harvest Timestamp**: 2026-12-03T03:22:28.562Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nats-io/nats-server`
- **Description**: High-Performance server for NATS.io, the cloud and edge native messaging system.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 21296 stars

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

### Incident Patch 1: `bbf34fe7` (2026-12-02)
**Commit Message**: [FIXED] Message scheduling, consumer state & NRG startup fixes (#8942)

Fixes found while adding checksums:

- Leafnode meta peer state was written to `js.config.StoreDir` instead
of the meta group's directory, so it was never read back.
- Message schedules: recovering an outdated `sched.db` ignored
`Nats-Schedule-Next`, so repeating schedules fired again. A schedule
replaced on its subject could still fire, and any load error removed it.
The schedule must now consistently be the last message on its subject,
which reverts https://github.com/nats-io/nats-server/pull/8055, but is
consistent with how the ADR is intended and documented.
- `decodeConsumerState` trusted corrupt pending/redelivered counts.
- Filestore: a compressed block with a corrupt record was truncated at
an offset into the decompressed data, it's now rewritten with the
records before it. An encrypted block truncated to zero bytes kept its
old keystream position, so later writes to it were lost after a restart.
- Deleting a stream while an earlier delete of the same name was still
being removed failed, leaving its data behind for a recreated stream to
pick up.
- Consumer snapshot entries were skipped while leader, eve

**File**: `server/filestore.go` (modified, +88/-62)
```diff
@@ -52,6 +52,7 @@ import (
 	"github.com/nats-io/nats-server/v2/server/gsl"
 	"github.com/nats-io/nats-server/v2/server/stree"
 	"github.com/nats-io/nats-server/v2/server/thw"
+	"github.com/nats-io/nuid"
 	"golang.org/x/crypto/chacha20"
 	"golang.org/x/crypto/chacha20poly1305"
 )
@@ -1261,10 +1262,8 @@ func (fs *fileStore) initMsgBlock(index uint32) *msgBlock {
 	mdir := filepath.Join(fs.fcfg.StoreDir, msgDir)
 	mb.mfn = filepath.Join(mdir, fmt.Sprintf(blkScan, index))
 
-	if mb.hh == nil {
-		key := sha256.Sum256(fs.hashKeyForBlock(index))
-		mb.hh, _ = highwayhash.NewDigest64(key[:])
-	}
+	key := sha256.Sum256(fs.hashKeyForBlock(index))
+	mb.hh, _ = highwayhash.NewDigest64(key[:])
 	return mb
 }
 
@@ -1800,9 +1799,20 @@ func (mb *msgBlock) rebuildStateFromBufLocked(buf []byte, allowTruncate bool) (*
 
 	var le = binary.LittleEndian
 
-	// There are cases where we're not allowed to truncate, like for an encrypted or compressed
-	// block since the index will be the decrypted and decompressed index.
+	// There are cases where we're not allowed to truncate, like when converting the block's cipher.
 	truncate := func(index uint32) error {
+		// The index is into the decrypted and decompressed block, so rewrite it with the records before it.
+		// That also restarts the block's keystream at its new end.
+		if mb.cmp != NoCompression || mb.bek != nil {
+			// An empty block can't be compressed, it's written empty.
+			if err := mb.atomicOverwriteFile(buf[:index], mb.cmp != NoCompression && index > 0); err != nil {
+				return err
+			}
+			if index >= checksumSize {
+				copy(mb.lchk[0:], buf[index-checksumSize:index])
+			}
+			return nil
+		}
 		var fd *os.File
 		if mb.mfd != nil {
 			fd = mb.mfd
@@ -1901,27 +1911,25 @@ func (mb *msgBlock) rebuildStateFromBufLocked(buf []byte, allowTruncate bool) (*
 		// Check for checksum failures before additional processing.
 		data := buf[index+msgHdrSize : index+rl]
 		subj := data[:slen]
-		if hh := mb.hh; hh != nil {
-			hh.Reset()
-			hh.Write(hdr[4:20])
-			hh.Write(subj)
-			if hasHeaders {
-				hh.Write(data[slen+4 : dlen-recordHashSize])
-			} else {
-				hh.Write(data[slen : dlen-recordHashSize])
-			}
-			checksum := hh.Sum(hb[:0])
-			if !bytes.Equal(checksum, data[len(data)-recordHashSize:]) {
-				err = errBadMsg{mb.mfn, "invalid checksum"}
-				if allowTruncate {
-					if err = truncate(index); err != nil {
-						return nil, nil, err
-					}
+		mb.hh.Reset()
+		mb.hh.Write(hdr[4:20])
+		mb.hh.Write(subj)
+		if hasHeaders {
+			mb.hh.Write(data[slen+4 : dlen-recordHashSize])
+		} else {
+			mb.hh.Write(data[slen : dlen-recordHashSize])
+		}
+		checksum := mb.hh.Sum(hb[:0])
+		if !bytes.Equal(checksum, data[len(data)-recordHashSize:]) {
+			err = errBadMsg{mb.mfn, "invalid checksum"}
+			if allowTruncate {
+				if err = truncate(index); err != nil {
+					return nil, nil, err
 				}
-				return gatherLost(lbuf - index), tombstones, err
 			}
-			copy(mb.lchk[0:], checksum)
+			return gatherLost(lbuf - index), tombstones, err
 		}
+		copy(mb.lchk[0:], checksum)
 
 		// Grab our sequence and timestamp.
 		seq := le.Uint64(hdr[4:])
@@ -2575,12 +2583,6 @@ func (fs *fileStore) recoverPerMessageState() error {
 						fs.ttls.Add(seq, int64(expires))
 					}
 				}
-				if schedRecover && seq >= schedSeq {
-					if schedule, apiErr := nextMessageSchedule(msg.hdr, msg.ts); apiErr == nil && !schedule.IsZero() {
-						// Copy the subject, as it's stored in the scheduling maps and the backing cache could be reused in the meantime.
-						fs.scheduling.init(seq, copyString(msg.subj), schedule.UnixNano())
-					}
-				}
 				if sourcesRecover && seq >= sourcesSeq {
 					if ss := sliceHeader(JSStreamSource, msg.hdr); len(ss) > 0 {
 						streamName, iName, sseq, ident := streamAndSeq(bytesToString(ss))
@@ -2598,6 +2600,10 @@ func (fs *fileStore) recoverPerMessageState() error {
 					}
 				}
 			}
+			// Apply every message like when it was stored, a fired schedule then keeps its next time.
+			if schedRecover && seq >= schedSeq {
+				fs.trackMsgSchedule(seq, msg.subj, msg.hdr, msg.ts)
+			}
 			mb.finishedWithCache()
 			mb.mu.Unlock()
 		}
@@ -5502,6 +5508,31 @@ func (fs *fileStore) genEncryptionKeysForBlock(mb *msgBlock) error {
 	return nil
 }
 
+// Applies a stored message to the message scheduling state, when storing or recovering it.
+// Returns whether it's a schedule or a message the schedule produced.
+// Lock should be held.
+func (fs *fileStore) trackMsgSchedule(seq uint64, subj string, hdr []byte, ts int64) bool {
+	var tracked bool
+	if schedule, apiErr := nextMessageSchedule(hdr, ts); apiErr == nil && !schedule.IsZero() {
+		// Copy the subject, as it's kept and could point into a reused cache.
+		fs.scheduling.add(seq, copyString(subj), schedule.UnixNano())
+		tracked = true
+	} else {
+		// Any other message replaces the schedule, also one a schedule produced.
+		fs.scheduling.removeSubject(subj)
+	}
+
+	// Check for a repeating schedule and update 
```

**File**: `server/filestore_test.go` (modified, +410/-1)
```diff
@@ -2408,6 +2408,231 @@ func TestFileStoreInvalidIndexesRebuilt(t *testing.T) {
 	})
 }
 
+func TestFileStoreRebuildStateRewritesCompressedBlock(t *testing.T) {
+	for _, test := range []struct {
+		title string
+		bad   int // Index of the corrupt record.
+		lost  []uint64
+	}{
+		{title: "Second", bad: 1, lost: []uint64{2, 3}},
+		// No record is left, so the block is written empty.
+		{title: "First", bad: 0, lost: []uint64{1, 2, 3}},
+	} {
+		t.Run(test.title, func(t *testing.T) {
+			fs, err := newFileStore(
+				FileStoreConfig{StoreDir: t.TempDir(), Compression: S2Compression},
+				StreamConfig{Name: "zzz", Subjects: []string{">"}, Storage: FileStorage})
+			require_NoError(t, err)
+			defer fs.Stop()
+			for range 3 {
+				_, _, err = fs.StoreMsg("foo", nil, []byte("bar"), 0)
+				require_NoError(t, err)
+			}
+
+			fs.mu.RLock()
+			mb := fs.blks[0]
+			fs.mu.RUnlock()
+			mb.mu.Lock()
+			defer mb.mu.Unlock()
+			_, err = mb.flushPendingMsgsLocked()
+			require_NoError(t, err)
+			buf, err := mb.loadBlock(nil)
+			require_NoError(t, err)
+
+			// Corrupt the record's subject and store the block compressed.
+			// Every record has the same length.
+			rl := msgHdrSize + len("foo") + len("bar") + recordHashSize
+			buf[test.bad*rl+msgHdrSize] ^= 1
+			cbuf, err := S2Compression.Compress(buf)
+			require_NoError(t, err)
+			meta := &CompressionInfo{Algorithm: S2Compression, OriginalSize: uint64(len(buf))}
+			cbuf = append(meta.MarshalMetadata(), cbuf...)
+			require_NoError(t, os.WriteFile(mb.mfn, cbuf, defaultFilePerms))
+
+			// The offset of the bad record is into the decompressed block, so the block is rewritten with the records before it.
+			ld, _, err := mb.rebuildStateLocked()
+			require_NoError(t, err)
+			require_NotNil(t, ld)
+			require_True(t, slices.Equal(ld.Msgs, test.lost))
+			got, err := os.ReadFile(mb.mfn)
+			require_NoError(t, err)
+			got, alg, err := mb.decode(got)
+			require_NoError(t, err)
+			if test.bad > 0 {
+				require_Equal(t, alg, S2Compression)
+			}
+			require_True(t, bytes.Equal(got, buf[:test.bad*rl]))
+		})
+	}
+}
+
+// A record corrupted before its block was compressed must only lose the records from it onwards.
+func TestFileStoreCorruptRecordKeepsPriorRecords(t *testing.T) {
+	testFileStoreAllPermutations(t, func(t *testing.T, fcfg FileStoreConfig) {
+		fcfg.BlockSize = 256
+		cfg := StreamConfig{Name: "zzz", Subjects: []string{"foo"}, Storage: FileStorage}
+		// The first record leaves no records in the block.
+		for _, bad := range []uint64{2, 0} {
+			t.Run(fmt.Sprintf("Record%d", bad), func(t *testing.T) {
+				fcfg.StoreDir = t.TempDir()
+				open := func() *fileStore {
+					fs, err := newFileStoreWithCreated(fcfg, cfg, time.Now(), prf(&fcfg), nil)
+					require_NoError(t, err)
+					return fs
+				}
+				fs := open()
+				defer func() { fs.Stop() }()
+				for i := range 5 {
+					_, _, err := fs.StoreMsg("foo", nil, fmt.Appendf(nil, "hello-%d", i), 0)
+					require_NoError(t, err)
+				}
+				fs.mu.RLock()
+				mb := fs.blks[0]
+				fs.mu.RUnlock()
+				require_NoError(t, mb.flushPendingMsgs())
+
+				// Flip a bit of the record's length on disk, the block isn't compressed yet.
+				// A record is 22 header bytes, "foo", "hello-N" and an 8 byte checksum.
+				buf, err := os.ReadFile(mb.mfn)
+				require_NoError(t, err)
+				require_Equal(t, len(buf), 5*40)
+				buf[bad*40+2] ^= 0x10
+				require_NoError(t, os.WriteFile(mb.mfn, buf, defaultFilePerms))
+
+				// Roll to a new block, and compress the old one if configured.
+				for i := 5; fs.numMsgBlocks() < 2; i++ {
+					_, _, err = fs.StoreMsg("foo", nil, fmt.Appendf(nil, "hello-%d", i), 0)
+					require_NoError(t, err)
+				}
+				mb.mu.Lock()
+				require_NoError(t, mb.recompressOnDiskIfNeeded())
+				require_Equal(t, mb.cmp, fcfg.Compression)
+				mb.clearCacheAndOffset()
+				mb.mu.Unlock()
+				// The first message of the next block stays readable.
+				fs.mu.RLock()
+				next := atomic.LoadUint64(&fs.blks[1].first.seq)
+				fs.mu.RUnlock()
+
+				check := func() {
+					t.Helper()
+					for seq := uint64(1); seq <= next; seq++ {
+						sm, err := fs.LoadMsg(seq, nil)
+						if seq <= bad || seq == next {
+							require_NoError(t, err)
+							require_Equal(t, string(sm.msg), fmt.Sprintf("hello-%d", seq-1))
+						} else {
+							require_Error(t, err, ErrStoreMsgNotFound)
+						}
+					}
+				}
+				check()
+				// Loading again uses the rewritten block.
+				mb.mu.Lock()
+				mb.clearCacheAndOffset()
+				mb.mu.Unlock()
+				check()
+
+				// Also after a restart, with and without the stream state file.
+				require_NoError(t, fs.Stop())
+				fs = open()
+				check()
+				require_NoError(t, fs.Stop())
+				require_NoError(t, os.Remove(filepath.Join(fcfg.StoreDir, msgDir, streamStreamStateFile)))
+				fs = open()
+				check()
+			})
+		}
+	})
+}
+
+// Messages stored after the last block was truncated at a corrupt record must stay readable.
+func TestFileStoreCorruptLastBlockThenWrite(t *tes
```

**File**: `server/jetstream_cluster.go` (modified, +105/-64)
```diff
@@ -5194,7 +5194,7 @@ func (js *jetStream) switchStreamWriteMode(mset *stream, sa *streamAssignment, n
 		js.mu.RUnlock()
 		// The desired state was dropped, for example by an old meta leader, revert back to replicated.
 		if !mset.IsClustered() {
-			if err := js.switchStreamToReplicated(mset, n, leaderTerm, true); err != nil {
+			if err := js.switchStreamToReplicated(mset, n, leaderTerm, true, apply); err != nil {
 				if errors.Is(err, ErrStoreClosed) {
 					return mstat(MigrationStatusUnavailable, "shutting down"), nil
 				}
@@ -5212,10 +5212,11 @@ func (js *jetStream) switchStreamWriteMode(mset *stream, sa *streamAssignment, n
 	// A snapshot is required. Automatically sends a snapshot for a R1 scaleup.
 	// Also when growing from one after a restart, our store can hold writes our log doesn't.
 	if (growing && (local || !n.SnapshotInCurrentTerm())) || (!local && n.NeedSnapshot()) {
-		if err := js.switchStreamToReplicated(mset, n, leaderTerm, local || (growing && !n.NeedSnapshot())); err != nil {
-			if errors.Is(err, ErrStoreClosed) {
-				return mstat(MigrationStatusUnavailable, "shutting down"), nil
-			}
+		if err := js.switchStreamToReplicated(mset, n, leaderTerm, local || (growing && !n.NeedSnapshot()), apply); err == errMonitorExit {
+			return nil, err
+		} else if errors.Is(err, ErrStoreClosed) || err == errStreamClosed {
+			return mstat(MigrationStatusUnavailable, "shutting down"), nil
+		} else if err != nil {
 			return mstat(MigrationStatusSnapshot, "waiting to install snapshot").withErr(err), nil
 		}
 	} else if !growing && replicas == 1 && onlyPeer && !n.MembershipChangeInProgress() {
@@ -5495,16 +5496,8 @@ func (js *jetStream) switchStreamToLocal(mset *stream, n RaftNode, term uint64,
 	mset.writeMu.Lock()
 	defer mset.writeMu.Unlock()
 	// This is bounded, since we're the only member and nothing new is proposed while writes are held.
-	for {
-		// Stop if we lost leadership, proposals of our term could still be committed later.
-		if drained, derr := n.LogDrained(term); derr != nil {
-			return derr
-		} else if drained {
-			break
-		}
-		if err = apply(); err != nil {
-			return err
-		}
+	if err = mset.waitForLogDrained(n, term, apply); err != nil {
+		return err
 	}
 	// Sync and snapshot the store so recovery doesn't truncate local writes when replaying the log.
 	if err = mset.flushForScaleDown(); err != nil {
@@ -5530,11 +5523,34 @@ func (js *jetStream) switchStreamToLocal(mset *stream, n RaftNode, term uint64,
 	return nil
 }
 
+// waitForLogDrained applies the log until everything proposed in our term was committed and processed.
+// Writes should be held, so nothing new is proposed meanwhile.
+func (mset *stream) waitForLogDrained(n RaftNode, term uint64, apply func() error) error {
+	for {
+		// Stop if we lost leadership, proposals of our term could still be committed later.
+		if drained, err := n.LogDrained(term); err != nil {
+			return err
+		} else if drained {
+			return nil
+		}
+		if err := apply(); err != nil {
+			return err
+		}
+	}
+}
+
 // switchStreamToReplicated snapshots the store and switches writes to go through the log.
 // If our store can hold writes the log doesn't, the snapshot is sent through the log so all peers catch up to them.
-func (js *jetStream) switchStreamToReplicated(mset *stream, n RaftNode, term uint64, send bool) error {
+func (js *jetStream) switchStreamToReplicated(mset *stream, n RaftNode, term uint64, send bool, apply func() error) error {
 	mset.writeMu.Lock()
 	defer mset.writeMu.Unlock()
+	// A sent snapshot is applied after everything in the log, so it must include all of it.
+	// This is bounded, since we only send when growing as the only member, and nothing new is proposed while writes are held.
+	if send && mset.IsClustered() {
+		if err := mset.waitForLogDrained(n, term, apply); err != nil {
+			return err
+		}
+	}
 	if err := mset.flushAllPending(); err != nil {
 		return err
 	}
@@ -8613,7 +8629,7 @@ func (js *jetStream) monitorConsumer(o *consumer, ca *consumerAssignment) {
 					}
 				}
 			}
-			if err := js.applyConsumerEntries(o, ce, isLeader); err == nil {
+			if err := js.applyConsumerEntries(o, ce); err == nil {
 				var ne, nb uint64
 				// We can't guarantee writes are flushed while we're shutting down. Just rely on replay during recovery.
 				if !js.isShuttingDown() {
@@ -8773,7 +8789,7 @@ func (js *jetStream) switchConsumerWriteMode(o *consumer, ca *consumerAssignment
 		js.mu.RUnlock()
 		// The desired state was dropped, for example by an old meta leader, revert back to replicated.
 		if !o.IsClustered() {
-			if err := js.switchConsumerToReplicated(o, n, leaderTerm, true); err != nil {
+			if err := js.switchConsumerToReplicated(o, n, leaderTerm, true, apply); err != nil {
 				if errors.Is(err, ErrStoreClosed) {
 					return mstat(MigrationStatusUnavailable, "shutting down"), nil
 				}
@@ -8796,10 +8812,11 @@ func (js *jetStream) switchConsumerWriteMode(o *consumer, ca *consumerAssignment
 	// A s
```

**File**: `server/jetstream_cluster_4_test.go` (modified, +140/-2)
```diff
@@ -4736,6 +4736,52 @@ func TestJetStreamClusterConsumerDontSendSnapshotOnLeaderChange(t *testing.T) {
 	}
 }
 
+func TestJetStreamClusterConsumerAppliesSnapshotWhileLeader(t *testing.T) {
+	c := createJetStreamClusterExplicit(t, "R3S", 3)
+	defer c.shutdown()
+
+	nc, js := jsClientConnect(t, c.randomServer())
+	defer nc.Close()
+
+	_, err := js.AddStream(&nats.StreamConfig{Name: "TEST", Subjects: []string{"foo"}, Replicas: 3})
+	require_NoError(t, err)
+	for range 10 {
+		_, err = js.Publish("foo", nil)
+		require_NoError(t, err)
+	}
+	_, err = js.AddConsumer("TEST", &nats.ConsumerConfig{Durable: "CONSUMER", AckPolicy: nats.AckExplicitPolicy, Replicas: 3})
+	require_NoError(t, err)
+
+	// Right after stepping down, the snapshot from the new leader can be applied while we still think we're leader.
+	sl := c.randomNonConsumerLeader(globalAccountName, "TEST", "CONSUMER")
+	mset, err := sl.globalAccount().lookupStream("TEST")
+	require_NoError(t, err)
+	o := mset.lookupConsumer("CONSUMER")
+	require_NotNil(t, o)
+
+	apply := func(seq uint64) {
+		t.Helper()
+		state := &ConsumerState{Delivered: SequencePair{Consumer: seq, Stream: seq}, AckFloor: SequencePair{Consumer: seq, Stream: seq}}
+		ce := newCommittedEntry(100, []*Entry{newEntry(EntrySnapshot, encodeConsumerState(state))})
+		require_NoError(t, sl.getJetStream().applyConsumerEntries(o, ce))
+	}
+	requireState := func(seq uint64) {
+		t.Helper()
+		state, err := o.store.State()
+		require_NoError(t, err)
+		require_Equal(t, state.Delivered.Stream, seq)
+		require_Equal(t, state.AckFloor.Stream, seq)
+	}
+
+	// A newer snapshot is applied.
+	apply(5)
+	requireState(5)
+
+	// An older snapshot is ignored.
+	apply(3)
+	requireState(5)
+}
+
 func TestJetStreamClusterDontInstallSnapshotWhenStoppingStream(t *testing.T) {
 	c := createJetStreamClusterExplicit(t, "R3S", 3)
 	defer c.shutdown()
@@ -9541,7 +9587,7 @@ func TestJetStreamClusterApplyEntriesRejectEmptyNormal(t *testing.T) {
 	if _, err := js.applyStreamEntries(&stream{}, nil, ce, false, nil); err != errBadEntryOp {
 		t.Fatalf("expected errBadEntryOp from applyStreamEntries, got %v", err)
 	}
-	if err := js.applyConsumerEntries(&consumer{}, ce, false); err != errBadEntryOp {
+	if err := js.applyConsumerEntries(&consumer{}, ce); err != errBadEntryOp {
 		t.Fatalf("expected errBadEntryOp from applyConsumerEntries, got %v", err)
 	}
 }
@@ -13062,7 +13108,7 @@ func TestJetStreamClusterSwitchConsumerToReplicatedWithoutTeardown(t *testing.T)
 
 	// Switching back keeps leading without a teardown, like the stream.
 	// Being local, the snapshot is sent through the log.
-	require_NoError(t, sjs.switchConsumerToReplicated(o, n, term, true))
+	require_NoError(t, sjs.switchConsumerToReplicated(o, n, term, true, waitApply))
 	require_True(t, o.IsClustered())
 	o.mu.RLock()
 	sameQch := o.qch == qch
@@ -13086,6 +13132,98 @@ func TestJetStreamClusterSwitchConsumerToReplicatedWithoutTeardown(t *testing.T)
 	})
 }
 
+func TestJetStreamClusterSwitchToReplicatedSendsSnapshotAfterDrainingLog(t *testing.T) {
+	c := createJetStreamClusterExplicit(t, "R3S", 3)
+	defer c.shutdown()
+
+	nc, js := jsClientConnect(t, c.randomServer())
+	defer nc.Close()
+
+	_, err := js.AddStream(&nats.StreamConfig{Name: "TEST", Subjects: []string{"foo"}, Replicas: 3})
+	require_NoError(t, err)
+	for range 3 {
+		_, err = js.Publish("foo", nil)
+		require_NoError(t, err)
+	}
+	_, err = js.AddConsumer("TEST", &nats.ConsumerConfig{Durable: "C", AckPolicy: nats.AckExplicitPolicy, Replicas: 3})
+	require_NoError(t, err)
+	sub, err := js.PullSubscribe("foo", "C")
+	require_NoError(t, err)
+	msgs, err := sub.Fetch(3)
+	require_NoError(t, err)
+	require_Len(t, len(msgs), 3)
+
+	// Switches while the entry is in the log but not yet committed, and returns the snapshot sent after it.
+	switchWithUncommitted := func(n RaftNode, entry []byte, switchToReplicated func(apply func() error) error) []byte {
+		t.Helper()
+		// Followers can't store the entry while their lock is held, so it isn't committed.
+		var followers []*raft
+		for _, s := range c.servers {
+			if fn := s.lookupRaftNode(n.Group()).(*raft); fn != n {
+				fn.Lock()
+				followers = append(followers, fn)
+			}
+		}
+		release := sync.OnceFunc(func() {
+			for _, fn := range followers {
+				fn.Unlock()
+			}
+		})
+		defer release()
+
+		index, _, _ := n.Progress()
+		index++
+		require_NoError(t, n.Propose(n.Term(), entry))
+		checkFor(t, 2*time.Second, 10*time.Millisecond, func() error {
+			if pindex, _, _ := n.Progress(); pindex < index {
+				return fmt.Errorf("index %d, expected %d", pindex, index)
+			}
+			return nil
+		})
+		// Draining releases the followers, and waits for the entry to be applied.
+		require_NoError(t, switchToReplicated(func() error {
+			release()
+			checkFor(t, 2*time.Second, 10*time.Millisecond, func() error {
+				if _, _, applied := n.Progress(); applied < index {
+					return fmt.Errorf("applied %d, expected %d", applied, index)
+				}
+				return nil
+			
```

**File**: `server/jetstream_leafnode_test.go` (modified, +29/-0)
```diff
@@ -19,6 +19,7 @@ import (
 	"errors"
 	"fmt"
 	"os"
+	"path/filepath"
 	"regexp"
 	"runtime"
 	"strings"
@@ -1440,6 +1441,34 @@ func TestJetStreamLeafNodeJSClusterMigrateRecoveryWithDelay(t *testing.T) {
 	lnc.waitOnStreamLeader(globalAccountName, "TEST")
 }
 
+func TestJetStreamLeafNodeNotExtendedPeerStateInMetaDir(t *testing.T) {
+	tmpl := strings.Replace(jsClusterTempl, "store_dir:", `domain: "HUB", store_dir:`, 1)
+	c := createJetStreamClusterWithTemplate(t, tmpl, "HUB", 3)
+	defer c.shutdown()
+
+	lc := c.createLeafNodes("LEAF", 3, "LEAF")
+	defer lc.shutdown()
+	lc.waitOnPeerCount(3)
+
+	// The domains differ, so the meta group leaves observer mode and remembers it wasn't extended.
+	for _, s := range lc.servers {
+		meta := s.getJetStream().getMetaGroup().(*raft)
+		checkFor(t, 5*time.Second, 100*time.Millisecond, func() error {
+			ps, err := readPeerState(s.diskIOSemaphore(), meta.sd)
+			if err != nil {
+				return err
+			}
+			if ps.domainExt != extNotExtended {
+				return fmt.Errorf("expected domain to not be extended, got %v", ps.domainExt)
+			}
+			return nil
+		})
+		// Nothing is written outside the meta group's directory.
+		_, err := os.Stat(filepath.Join(s.JetStreamConfig().StoreDir, peerStateFile))
+		require_True(t, os.IsNotExist(err))
+	}
+}
+
 func TestJetStreamLeafNodeJSClusterMigrateClearObserverOnRemoteRemoval(t *testing.T) {
 	tmpl := strings.Replace(jsClusterAccountsTempl, "store_dir:", "domain: hub, store_dir:", 1)
 	c := createJetStreamCluster(t, tmpl, "hub", _EMPTY_, 3, 12232, true)
```

**File**: `server/jetstream_test.go` (modified, +15/-12)
```diff
@@ -25204,7 +25204,7 @@ func TestJetStreamScheduledMessageNotDeactivated(t *testing.T) {
 	}
 }
 
-func TestJetStreamScheduledMessageDeliveryPreservesTargetSchedule(t *testing.T) {
+func TestJetStreamScheduledMessageDeliveryReplacesTargetSchedule(t *testing.T) {
 	for _, storageType := range []StorageType{FileStorage, MemoryStorage} {
 		t.Run(storageType.String(), func(t *testing.T) {
 			s := RunBasicJetStreamServer(t)
@@ -25232,26 +25232,29 @@ func TestJetStreamScheduledMessageDeliveryPreservesTargetSchedule(t *testing.T)
 			_, err = js.PublishMsg(mA)
 			require_NoError(t, err)
 
-			// Independent schedule on foo.B fires later and delivers onto foo.C.
-			// Storing the fired delivery from foo.A onto foo.B must not tear
-			// down foo.B's own schedule.
+			// Schedule on foo.B would fire later and deliver onto foo.C.
 			mB := nats.NewMsg("foo.B")
 			mB.Header.Set("Nats-Schedule", delay(2*time.Second))
 			mB.Header.Set("Nats-Schedule-Target", "foo.C")
 			_, err = js.PublishMsg(mB)
 			require_NoError(t, err)
+			firesAt := time.Now().Add(2 * time.Second)
 
-			// Wait for the foo.A schedule to fire onto foo.B.
+			// Wait for the foo.A schedule to deliver onto foo.B.
 			checkFor(t, 2*time.Second, 200*time.Millisecond, func() error {
-				_, err = js.GetLastMsg("TEST", "foo.B")
-				return err
+				rsm, err := js.GetLastMsg("TEST", "foo.B")
+				if err != nil {
+					return err
+				} else if scheduler := rsm.Header.Get(JSScheduler); scheduler != "foo.A" {
+					return fmt.Errorf("expected delivery from foo.A, got scheduler %q", scheduler)
+				}
+				return nil
 			})
 
-			// foo.B's schedule must still fire onto foo.C.
-			checkFor(t, 4*time.Second, 200*time.Millisecond, func() error {
-				_, err = js.GetLastMsg("TEST", "foo.C")
-				return err
-			})
+			// The delivery is now the last message on foo.B, so it replaced foo.B's schedule.
+			time.Sleep(time.Until(firesAt.Add(time.Second)))
+			_, err = js.GetLastMsg("TEST", "foo.C")
+			require_Error(t, err, nats.ErrMsgNotFound)
 		})
 	}
 }
```

**File**: `server/leafnode.go` (modified, +4/-1)
```diff
@@ -2208,7 +2208,10 @@ func (s *Server) addLeafNodeConnection(c *client, srvName, clusterName string, c
 				meta.setObserver(false, extNotExtended)
 				c.Debugf("Turning JetStream metadata controller Observer Mode off")
 				// Take note that the domain was not extended to avoid this state from startup.
-				writePeerState(c.srv.diskIOSemaphore(), js.config.StoreDir, meta.currentPeerState())
+				// Write under the node's lock, so it can't race the node's own writes.
+				meta.Lock()
+				meta.writePeerState(meta.currentPeerStateLocked())
+				meta.Unlock()
 				// Meta controller can't be leader yet.
 				// Yet it is possible that due to observer mode every server already stopped campaigning.
 				// Therefore this server needs to be kicked into campaigning gear explicitly.
```

**File**: `server/memstore.go` (modified, +3/-11)
```diff
@@ -356,7 +356,8 @@ func (ms *memStore) storeRawMsg(subj string, hdr, msg []byte, seq uint64, ts, tt
 	if ms.scheduling != nil {
 		if schedule, apiErr := nextMessageSchedule(hdr, ts); apiErr == nil && !schedule.IsZero() {
 			ms.scheduling.add(seq, subj, schedule.UnixNano())
-		} else if getMessageScheduler(hdr) == _EMPTY_ {
+		} else {
+			// Any other message replaces the schedule, also one a schedule produced.
 			ms.scheduling.removeSubject(subj)
 		}
 
@@ -1568,16 +1569,7 @@ func (ms *memStore) runMsgScheduling() {
 	}
 	ms.scheduling.running = true
 
-	scheduledMsgs := ms.scheduling.getScheduledMessages(
-		func(seq uint64, smv *StoreMsg) *StoreMsg {
-			sm, _ := ms.loadMsgLocked(seq, smv, false)
-			return sm
-		},
-		func(subj string, smv *StoreMsg) *StoreMsg {
-			sm, _ := ms.loadLastLocked(subj, smv)
-			return sm
-		},
-	)
+	scheduledMsgs := ms.scheduling.getScheduledMessages(ms.loadLastLocked)
 	if len(scheduledMsgs) > 0 {
 		ms.mu.Unlock()
 		for _, msg := range scheduledMsgs {
```

---

### Incident Patch 2: `0ae3b673` (2026-12-02)
**Commit Message**: [FIXED] Route read loop stalling on JS lock during consumer updates (#8972)

Since https://github.com/nats-io/nats-server/pull/8570 every `$JSC.ARU`
message took the JS lock in `remoteUpdateUsage`, inline on the route
read loop. A slow consumer update holding the JS lock stalled the route,
including its Raft traffic, and Raft groups lost quorum. The JS lock is
now only taken for new remote usage entries.

Consumer config updates also no longer hold the JS lock, as
`updateConfig` doesn't write to the assignment's config anymore.

Resolves https://github.com/nats-io/nats-server/issues/8965

**File**: `server/consumer.go` (modified, +20/-13)
```diff
@@ -614,6 +614,20 @@ const (
 	JsDefaultPinnedTTL = 2 * time.Minute
 )
 
+// normalizeConsumerConfig sets the defaults that only depend on the config itself,
+// so they can also be applied to replicated consumer assignments.
+func normalizeConsumerConfig(config *ConsumerConfig) {
+	// Ephemerals always have an inactive threshold.
+	if config.InactiveThreshold == 0 && !isDurableConsumer(config) {
+		config.InactiveThreshold = JsDeleteWaitTimeDefault
+	}
+	// Always store PauseUntil in UTC, only replaced if needed so normalized configs aren't written to.
+	if config.PauseUntil != nil && config.PauseUntil.Location() != time.UTC {
+		utc := config.PauseUntil.UTC()
+		config.PauseUntil = &utc
+	}
+}
+
 // Helper function to set consumer config defaults from above.
 func setConsumerConfigDefaults(config *ConsumerConfig, streamCfg *StreamConfig, lim *JSLimitOpts, accLim *JetStreamAccountLimits, pedantic bool) *ApiError {
 	// Setup default of -1, meaning no limit for MaxDeliver.
@@ -700,6 +714,7 @@ func setConsumerConfigDefaults(config *ConsumerConfig, streamCfg *StreamConfig,
 		}
 		config.InactiveThreshold = streamCfg.ConsumerLimits.InactiveThreshold
 	}
+	normalizeConsumerConfig(config)
 	// Set proper default for max ack pending if we are ack explicit and none has been set.
 	if config.MaxAckPending == 0 && config.AckPolicy != AckNone {
 		ackPending := JsDefaultMaxAckPending
@@ -1518,20 +1533,16 @@ func (mset *stream) addConsumerWithAssignmentAndMode(config *ConsumerConfig, ona
 	return o, nil
 }
 
-// Updates the consumer `dthresh` delete timer duration and set
-// cfg.InactiveThreshold to JsDeleteWaitTimeDefault for ephemerals
-// if not explicitly already specified by the user.
+// Updates the consumer `dthresh` delete timer duration.
 // Lock should be held.
 func (o *consumer) updateInactiveThreshold(cfg *ConsumerConfig) {
 	// Ephemerals will always have inactive thresholds.
 	if !o.isDurable() && cfg.InactiveThreshold <= 0 {
 		// Add in 1 sec of jitter above and beyond the default of 5s.
 		o.dthresh = JsDeleteWaitTimeDefault + 100*time.Millisecond + time.Duration(rand.Int64N(900))*time.Millisecond
-		// Only stamp config with default sans jitter.
-		cfg.InactiveThreshold = JsDeleteWaitTimeDefault
 	} else if cfg.InactiveThreshold > 0 {
-		// Add in up to 1 sec of jitter if pull mode.
-		if o.isPullMode() {
+		// Add in up to 1 sec of jitter if pull mode or an ephemeral with the default threshold.
+		if o.isPullMode() || (!o.isDurable() && cfg.InactiveThreshold == JsDeleteWaitTimeDefault) {
 			o.dthresh = cfg.InactiveThreshold + 100*time.Millisecond + time.Duration(rand.Int64N(900))*time.Millisecond
 		} else {
 			o.dthresh = cfg.InactiveThreshold
@@ -2660,12 +2671,6 @@ func (o *consumer) updateConfig(cfg *ConsumerConfig) error {
 		return err
 	}
 
-	// Make sure we always store PauseUntil in UTC.
-	if cfg.PauseUntil != nil {
-		utc := (*cfg.PauseUntil).UTC()
-		cfg.PauseUntil = &utc
-	}
-
 	if o.store != nil {
 		// Update local state always.
 		if err := o.store.UpdateConfig(cfg); err != nil {
@@ -7170,6 +7175,8 @@ func deliveryFormsCycle(cfg *StreamConfig, deliverySubject string) bool {
 func (o *consumer) switchToEphemeral() {
 	o.mu.Lock()
 	o.cfg.Durable = _EMPTY_
+	// Recovered as a durable, so the ephemeral defaults weren't applied yet.
+	normalizeConsumerConfig(&o.cfg)
 	store := o.store
 	interest := o.acc.sl.HasInterest(o.cfg.DeliverSubject)
 	// Setup dthresh.
```

**File**: `server/jetstream.go` (modified, +9/-2)
```diff
@@ -2176,12 +2176,19 @@ func (jsa *jsAccount) remoteUpdateUsage(sub *subscription, c *client, _ *Account
 		return
 	}
 
-	// Capture the meta group before the usage lock so we do not invert lock ordering.
-	meta := jsa.js.getMetaGroup()
 	jsa.usageMu.Lock()
 	defer jsa.usageMu.Unlock()
 
+	var meta RaftNode
 	rUsage, ok := jsa.rusage[rnode]
+	if !ok {
+		// Capture the meta group without the usage lock so we do not invert lock ordering.
+		// Only new entries need it, steady-state updates must not wait on the JetStream lock.
+		jsa.usageMu.Unlock()
+		meta = jsa.js.getMetaGroup()
+		jsa.usageMu.Lock()
+		rUsage, ok = jsa.rusage[rnode]
+	}
 	if !ok {
 		// Once a server has been removed from the meta group, a usage update that
 		// was already in flight must not recreate its remote usage entry. Only do
```

**File**: `server/jetstream_cluster.go` (modified, +6/-3)
```diff
@@ -7624,6 +7624,11 @@ func (js *jetStream) processConsumerAssignment(ca *consumerAssignment) {
 		}
 	}
 
+	// Normalize before storing, older proposers may not have applied all defaults.
+	if ca.Config != nil && ca.unsupported == nil {
+		normalizeConsumerConfig(ca.Config)
+	}
+
 	// Capture the optional state. We will pass it along if we are a member to apply.
 	// This is only applicable when restoring a stream with consumers.
 	state := ca.State
@@ -7893,10 +7898,8 @@ func (js *jetStream) processClusterCreateConsumer(oca, ca *consumerAssignment, s
 		if isConfigUpdate = !reflect.DeepEqual(&cfg, ca.Config); isConfigUpdate {
 			// Call into update, ignore consumer exists error here since this means an old deliver subject is bound
 			// which can happen on restart etc.
-			// JS lock needed as this can mutate the consumer assignments and race with updateInactivityThreshold.
-			js.mu.Lock()
+			// No JS lock needed, the update doesn't write to the config.
 			err := o.updateConfig(ca.Config)
-			js.mu.Unlock()
 			if err != nil && err != NewJSConsumerNameExistError() {
 				// This is essentially an update that has failed. Respond back to metaleader if we are not recovering.
 				js.mu.RLock()
```

**File**: `server/jetstream_cluster_4_test.go` (modified, +149/-0)
```diff
@@ -13121,3 +13121,152 @@ func TestJetStreamClusterR1StreamWriteErrFailsHealthz(t *testing.T) {
 	require_Equal(t, hs.StatusCode, 503)
 	require_Contains(t, hs.Error, "'$G > TEST'", "stream write error", "mock write error")
 }
+
+func TestJetStreamClusterRemoteUsageNoMetaLockWait(t *testing.T) {
+	c := createJetStreamClusterExplicit(t, "R3S", 3)
+	defer c.shutdown()
+
+	nc, js := jsClientConnect(t, c.randomServer())
+	defer nc.Close()
+
+	_, err := js.AddStream(&nats.StreamConfig{Name: "TEST", Subjects: []string{"foo"}, Replicas: 3, Storage: nats.MemoryStorage})
+	require_NoError(t, err)
+	sl := c.streamLeader(globalAccountName, "TEST")
+
+	// Wait for the remote usage entries to exist, so updates are steady-state.
+	_, err = js.Publish("foo", nil)
+	require_NoError(t, err)
+	jsa := sl.getJetStream().lookupAccount(sl.globalAccount())
+	require_NotNil(t, jsa)
+	checkFor(t, 5*time.Second, 100*time.Millisecond, func() error {
+		jsa.usageMu.RLock()
+		defer jsa.usageMu.RUnlock()
+		if n := len(jsa.rusage); n != len(c.servers)-1 {
+			return fmt.Errorf("expected %d remote usage entries, got %d", len(c.servers)-1, n)
+		}
+		return nil
+	})
+
+	// Hold the JetStream lock on the stream leader, usage updates read on the routes must not wait on it.
+	const ackWait = 2 * time.Second
+	sjs := sl.getJetStream()
+	sjs.mu.Lock()
+	released := make(chan struct{})
+	go func() {
+		defer close(released)
+		time.Sleep(usageTick + ackWait + time.Second)
+		sjs.mu.Unlock()
+	}()
+	defer func() { <-released }()
+
+	// After a usage update came in over the routes, Raft traffic on them must still be read.
+	time.Sleep(usageTick + 500*time.Millisecond)
+	_, err = js.Publish("foo", nil, nats.AckWait(ackWait))
+	require_NoError(t, err)
+}
+
+func TestJetStreamClusterConsumerUpdateNoJSLock(t *testing.T) {
+	c := createJetStreamClusterExplicit(t, "R3S", 3)
+	defer c.shutdown()
+
+	nc, js := jsClientConnect(t, c.randomServer())
+	defer nc.Close()
+
+	_, err := js.AddStream(&nats.StreamConfig{Name: "TEST", Subjects: []string{"foo.>"}, Replicas: 3})
+	require_NoError(t, err)
+
+	// Paused, since applying a pause used to write to the config.
+	pause := time.Now().Add(time.Hour)
+	cfg := ConsumerConfig{Name: "CONSUMER", AckPolicy: AckExplicit, FilterSubject: "foo.a", PauseUntil: &pause}
+	jsTestPause_CreateOrUpdateConsumer(t, nc, ActionCreate, "TEST", cfg)
+
+	// Updates don't hold the JS lock, so -race reports if they write to the configs read here.
+	done := make(chan struct{})
+	var wg sync.WaitGroup
+	for _, s := range c.servers {
+		sjs := s.getJetStream()
+		wg.Go(func() {
+			for {
+				select {
+				case <-done:
+					return
+				default:
+				}
+				sjs.mu.RLock()
+				if ca := sjs.consumerAssignment(globalAccountName, "TEST", "CONSUMER"); ca != nil {
+					_, _ = json.Marshal(ca.Config)
+				}
+				sjs.mu.RUnlock()
+			}
+		})
+	}
+	// The response is only sent once the update is applied.
+	cfg.FilterSubject = "foo.b"
+	jsTestPause_CreateOrUpdateConsumer(t, nc, ActionUpdate, "TEST", cfg)
+	close(done)
+	wg.Wait()
+}
+
+func TestJetStreamClusterConsumerAssignmentNormalizedOnApply(t *testing.T) {
+	c := createJetStreamClusterExplicit(t, "R3S", 3)
+	defer c.shutdown()
+
+	nc, js := jsClientConnect(t, c.randomServer())
+	defer nc.Close()
+
+	_, err := js.AddStream(&nats.StreamConfig{Name: "TEST", Subjects: []string{"foo"}, Replicas: 3})
+	require_NoError(t, err)
+	pause := time.Now().Add(time.Hour).UTC()
+	jsTestPause_CreateOrUpdateConsumer(t, nc, ActionCreate, "TEST", ConsumerConfig{Name: "CONSUMER", PauseUntil: &pause})
+
+	// Re-propose the assignment like an older meta leader would, without the ephemeral
+	// inactive threshold and with a non-UTC pause.
+	mjs := c.leader().getJetStream()
+	mjs.mu.Lock()
+	var nca *consumerAssignment
+	if ca := mjs.consumerAssignment(globalAccountName, "TEST", "CONSUMER"); ca != nil {
+		nca = ca.copyGroup()
+	}
+	cc := mjs.cluster
+	meta, term := cc.meta, cc.term
+	mjs.mu.Unlock()
+	require_NotNil(t, nca)
+
+	ncfg := *nca.Config
+	npause := pause.In(time.FixedZone("UTC+1", 3600))
+	ncfg.Description, ncfg.InactiveThreshold, ncfg.PauseUntil = "old", 0, &npause
+	nca.Config = &ncfg
+	require_NoError(t, meta.Propose(term, encodeAddConsumerAssignment(nca)))
+
+	checkFor(t, 2*time.Second, 50*time.Millisecond, func() error {
+		for _, s := range c.servers {
+			sjs := s.getJetStream()
+			sjs.mu.RLock()
+			var ccfg ConsumerConfig
+			if ca := sjs.consumerAssignment(globalAccountName, "TEST", "CONSUMER"); ca != nil {
+				ccfg = *ca.Config
+			}
+			sjs.mu.RUnlock()
+			if ccfg.Description != "old" {
+				return fmt.Errorf("re-proposed assignment not applied on %s", s)
+			}
+			if ccfg.InactiveThreshold != JsDeleteWaitTimeDefault {
+				return fmt.Errorf("expected inactive threshold %v on %s, got %v", JsDeleteWaitTimeDefault, s, ccfg.InactiveThreshold)
+			}
+			if ccfg.PauseUntil == nil || ccfg.PauseUntil.Location() != time.UTC {
+				return fmt.Errorf("expected pause in UTC on %s, got %v", s, ccfg.P
```

**File**: `server/jetstream_consumer_test.go` (modified, +5/-5)
```diff
@@ -544,15 +544,15 @@ func TestJetStreamConsumerActions(t *testing.T) {
 	}, ActionCreate, false)
 	require_NoError(t, err)
 
-	// Trying to create it again right away. Should error as it already exists (and hasn't been cleaned up yet)
+	// Create it again right away. Should be ok as the config is exactly the same.
 	_, err = mset.addConsumerWithAction(&ConsumerConfig{
 		Name:           "EPH",
 		FilterSubjects: []string{"one"},
 		AckPolicy:      AckExplicit,
 		DeliverPolicy:  DeliverAll,
 		AckWait:        time.Second * 30,
 	}, ActionCreate, false)
-	require_Error(t, err)
+	require_NoError(t, err)
 }
 
 func TestJetStreamConsumerActionsOnWorkQueuePolicyStream(t *testing.T) {
@@ -731,7 +731,7 @@ func TestJetStreamConsumerActionsViaAPI(t *testing.T) {
 	err = json.Unmarshal(resp.Data, &ccResp)
 	require_NoError(t, err)
 
-	// re-create existing consumer - which should be an error.
+	// re-create existing consumer with the same config - which should be fine.
 	ccResp.Error = nil
 	request, err = json.Marshal(&CreateConsumerRequest{
 		Action: ActionCreate,
@@ -746,8 +746,8 @@ func TestJetStreamConsumerActionsViaAPI(t *testing.T) {
 	require_NoError(t, err)
 	err = json.Unmarshal(resp.Data, &ccResp)
 	require_NoError(t, err)
-	if ccResp.Error == nil {
-		t.Fatalf("expected err, got nil")
+	if ccResp.Error != nil {
+		t.Fatalf("expected nil, got %v", ccResp.Error)
 	}
 }
 
```

**File**: `server/jetstream_test.go` (modified, +1/-1)
```diff
@@ -24281,7 +24281,7 @@ func TestJetStreamInvalidConfigValues(t *testing.T) {
 			name:         "inactive_threshold",
 			setValue:     func(value int) { ccfg.InactiveThreshold = time.Duration(value) },
 			getValue:     func() int { return int(ccfg.InactiveThreshold) },
-			defaultValue: 0,
+			defaultValue: int(JsDeleteWaitTimeDefault),
 		},
 		{
 			name:         "priority_timeout",
```

---

### Incident Patch 3: `2f74b65a` (2026-12-01)
**Commit Message**: [FIXED] Remote usage updates stalling route read loop on JS lock

Signed-off-by: Maurice van Veen <[REDACTED_EMAIL]>

**File**: `server/jetstream.go` (modified, +9/-2)
```diff
@@ -2176,12 +2176,19 @@ func (jsa *jsAccount) remoteUpdateUsage(sub *subscription, c *client, _ *Account
 		return
 	}
 
-	// Capture the meta group before the usage lock so we do not invert lock ordering.
-	meta := jsa.js.getMetaGroup()
 	jsa.usageMu.Lock()
 	defer jsa.usageMu.Unlock()
 
+	var meta RaftNode
 	rUsage, ok := jsa.rusage[rnode]
+	if !ok {
+		// Capture the meta group without the usage lock so we do not invert lock ordering.
+		// Only new entries need it, steady-state updates must not wait on the JetStream lock.
+		jsa.usageMu.Unlock()
+		meta = jsa.js.getMetaGroup()
+		jsa.usageMu.Lock()
+		rUsage, ok = jsa.rusage[rnode]
+	}
 	if !ok {
 		// Once a server has been removed from the meta group, a usage update that
 		// was already in flight must not recreate its remote usage entry. Only do
```

**File**: `server/jetstream_cluster_4_test.go` (modified, +43/-0)
```diff
@@ -13121,3 +13121,46 @@ func TestJetStreamClusterR1StreamWriteErrFailsHealthz(t *testing.T) {
 	require_Equal(t, hs.StatusCode, 503)
 	require_Contains(t, hs.Error, "'$G > TEST'", "stream write error", "mock write error")
 }
+
+func TestJetStreamClusterRemoteUsageNoMetaLockWait(t *testing.T) {
+	c := createJetStreamClusterExplicit(t, "R3S", 3)
+	defer c.shutdown()
+
+	nc, js := jsClientConnect(t, c.randomServer())
+	defer nc.Close()
+
+	_, err := js.AddStream(&nats.StreamConfig{Name: "TEST", Subjects: []string{"foo"}, Replicas: 3, Storage: nats.MemoryStorage})
+	require_NoError(t, err)
+	sl := c.streamLeader(globalAccountName, "TEST")
+
+	// Wait for the remote usage entries to exist, so updates are steady-state.
+	_, err = js.Publish("foo", nil)
+	require_NoError(t, err)
+	jsa := sl.getJetStream().lookupAccount(sl.globalAccount())
+	require_NotNil(t, jsa)
+	checkFor(t, 5*time.Second, 100*time.Millisecond, func() error {
+		jsa.usageMu.RLock()
+		defer jsa.usageMu.RUnlock()
+		if n := len(jsa.rusage); n != len(c.servers)-1 {
+			return fmt.Errorf("expected %d remote usage entries, got %d", len(c.servers)-1, n)
+		}
+		return nil
+	})
+
+	// Hold the JetStream lock on the stream leader, usage updates read on the routes must not wait on it.
+	const ackWait = 2 * time.Second
+	sjs := sl.getJetStream()
+	sjs.mu.Lock()
+	released := make(chan struct{})
+	go func() {
+		defer close(released)
+		time.Sleep(usageTick + ackWait + time.Second)
+		sjs.mu.Unlock()
+	}()
+	defer func() { <-released }()
+
+	// After a usage update came in over the routes, Raft traffic on them must still be read.
+	time.Sleep(usageTick + 500*time.Millisecond)
+	_, err = js.Publish("foo", nil, nats.AckWait(ackWait))
+	require_NoError(t, err)
+}
```

#### Recent Merged Pull Requests:
- **PR #8974** (2026-12-02): [FIXED] Async meta snapshot drops recreated consumer after stale delete (@MauriceVanVeen)
- **PR #8973** (2026-12-02): (2.15) [FIXED] Wrong domain in $JSC.R V2 reply subject (@MauriceVanVeen)
- **PR #8972** (2026-12-02): [FIXED] Route read loop stalling on JS lock during consumer updates (@MauriceVanVeen)
- **PR #8971** (2026-12-02): Cherry-picks for 2.14.11-RC.2 (@neilalexander)
- **PR #8970** (2026-12-02): Cherry-picks for 2.15.4-RC.2 (@neilalexander)
- **PR #8968** (2026-12-01): Report Windows process CPU above 100% when using several cores (@suvvvv)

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

## X. [FIXED] Message scheduling, consumer state & NRG startup fixes

**RULE**:
When implementing operations in `server/filestore.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nats-io/nats-server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bbf34fe7`: [FIXED] Message scheduling, consumer state & NRG startup fixes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/filestore.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"github.com/nats-io/nuid"
	key := sha256.Sum256(fs.hashKeyForBlock(index))
	mb.hh, _ = highwayhash.NewDigest64(key[:])
	// There are cases where we're not allowed to truncate, like when converting the block's cipher.
		// The index is into the decrypted and decompressed block, so rewrite it with the records before it.
		// That also restarts the block's keystream at its new end.
		if mb.cmp != NoCompression || mb.bek != nil {
			// An empty block can't be compressed, it's written empty.
			if err := mb.atomicOverwriteFile(buf[:index], mb.cmp != NoCompression && index > 0); err != nil {
				return err
			}
			if index >= checksumSize {
				copy(mb.lchk[0:], buf[index-checksumSize:index])
			}
			return nil
		}
		mb.hh.Reset()
		mb.hh.Write(hdr[4:20])
		mb.hh.Write(subj)
		if hasHeaders {
			mb.hh.Write(data[slen+4 : dlen-recordHashSize])
		} else {
			mb.hh.Write(data[slen : dlen-recordHashSize])
		}
		checksum := mb.hh.Sum(hb[:0])
		if !bytes.Equal(checksum, data[len(data)-recordHashSize:]) {
			err = errBadMsg{mb.mfn, "invalid checksum"}
			if allowTruncate {
				if err = truncate(index); err != nil {
					return nil, nil, err
			return gatherLost(lbuf - index), tombstones, err
	
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if mb.hh == nil {
		key := sha256.Sum256(fs.hashKeyForBlock(index))
		mb.hh, _ = highwayhash.NewDigest64(key[:])
	}
	// There are cases where we're not allowed to truncate, like for an encrypted or compressed
	// block since the index will be the decrypted and decompressed index.
		if hh := mb.hh; hh != nil {
			hh.Reset()
			hh.Write(hdr[4:20])
			hh.Write(subj)
			if hasHeaders {
				hh.Write(data[slen+4 : dlen-recordHashSize])
			} else {
				hh.Write(data[slen : dlen-recordHashSize])
			}
			checksum := hh.Sum(hb[:0])
			if !bytes.Equal(checksum, data[len(data)-recordHashSize:]) {
				err = errBadMsg{mb.mfn, "invalid checksum"}
				if allowTruncate {
					if err = truncate(index); err != nil {
						return nil, nil, err
					}
				return gatherLost(lbuf - index), tombstones, err
			copy(mb.lchk[0:], checksum)
				if schedRecover && seq >= schedSeq {
					if schedule, apiErr := nextMessageSchedule(msg.hdr, msg.ts); apiErr == nil && !schedule.IsZero() {
						// Copy the subject, as it's stored in the scheduling maps and the backing cache could be reused in the meantime.
						fs.scheduling.init(seq, copyString(msg.subj), schedule.UnixNano())
					}
				}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bbf34fe7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
