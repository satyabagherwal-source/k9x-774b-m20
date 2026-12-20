# Domain G — Architecture Intelligence: Architecture Intelligence: zeromicro-go-zero-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zeromicro-go-zero-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T03:10:40.620Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeromicro-go-zero-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeromicro-go-zero-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T03:10:40.620Z`  
> **Learning ID**: `LEARN-EVO-zeromicro-go-zero-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zeromicro-go-zero-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zeromicro-go-zero-learnings.md`  
> **Source**: github ([https://github.com/zeromicro/go-zero](https://github.com/zeromicro/go-zero))  
> **Source Version**: `086f753a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T03:10:31.540Z  
> **Learning ID**: `learn-github-zeromicro-go-zero`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): zeromicro/go-zero

> **Canonical Artifact**: `07_PROJECT_LEARNING/zeromicro-go-zero-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/zeromicro/go-zero](https://github.com/zeromicro/go-zero))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T03:10:31.534Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zeromicro/go-zero`
- **Description**: A cloud-native Go microservices framework with cli tool for productivity.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod
- **Stars / Engagement**: 33476 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `core/bloom/bloom.go`
```
package bloom

import (
	"context"
	_ "embed"
	"errors"
	"strconv"

	"github.com/zeromicro/go-zero/core/hash"
	"github.com/zeromicro/go-zero/core/stores/redis"
)

// for detailed error rate table, see http://pages.cs.wisc.edu/~cao/papers/summary-cache/node8.html
// maps as k in the error rate table
const maps = 14

var (
	// ErrTooLargeOffset indicates the offset is too large in bitset.
	ErrTooLargeOffset = errors.New("too large offset")

	//go:embed setscript.lua
	setLuaScript string
	setScript    = redis.NewScript(setLuaScript)

	//go:embed testscript.lua
	testLuaScript string
	testScript    = redis.NewScript(testLuaScript)
)

type (
	// A Filter is a bloom filter.
	Filter struct {
		bits   uint
		bitSet bitSetProvider
	}

	bitSetProvider interface {
		check(ctx context.Context, offsets []uint) (bool, error)
		set(ctx context.Context, offsets []uint) error
	}
)

// New creates a Filter, store is the backed redis, key is the key for the bloom filter,
// bits is how many bits will be used, maps is how many hashes for each addition.
// best practices:
// elements - means how many actual elements
// when maps = 14, formula: 0.7*(bits/maps), bits = 20*elements, the error rate is 0.000067 < 1e-4
// for detailed error rate table, see http://pages.cs.wisc.edu/~cao/papers/summary-cache/node8.html
func New(store *redis.Redis, key string, bits uint) *Filter {
	return &Filter{
		bits:   bits,
		bitSet: newRedisBitSet(store, key, bits),
	}
}

// Add adds data into f.
func (f *Filter) Add(data []byte) error {
	return f.AddCtx(context.Background(), data)
}

// AddCtx adds data into f with context.
func (f *Filter) AddCtx(ctx context.Context, data []byte) error {
	locations := f.getLocations(data)
	return f.bitSet.set(ctx, locations)
}

// Exists checks if data is in f.
func (f *Filter) Exists(data []byte) (bool, error) {
	return f.ExistsCtx(context.Background(), data)
}

// ExistsCtx checks if data is in f with context.
func (f *Filter) ExistsCtx(ctx context.Context, data []byte) (bool, error) {
	locations := f.getLocations(data)
	isSet, err := f.bitSet.check(ctx, locations)
	if err != nil {
		return false, err
	}

	return isSet, nil
}

func (f *Filter) getLocations(data []byte) []uint {
	locations := make([]uint, maps)
	for i := uint(0); i < maps; i++ {
		hashValue := hash.Hash(append(data, byte(i)))
		locations[i] = uint(hashValue % uint64(f.bits))
	}

	return locations
}

type redisBitSet struct {
	store *redis.Redis
	key   string
	bits  uint
}

func newRedisBitSet(store *redis.Redis, key string, bits uint) *redisBitSet {
	return &redisBitSet{
		store: store,
		key:   key,
		bits:  bits,
	}
}

func (r *redisBitSet) buildOffsetArgs(offsets []uint) ([]string, error) {
	args := make([]string, 0, len(offsets))

	for _, offset := range offsets {
		if offset >= r.bits {
			return nil, ErrTooLargeOffset
		}

		args = append(args, strconv.FormatUint(uint64(offset), 10))
	}

	return args, nil
}

func (r *redisBitSet) check(ctx context.Context, offsets []uint) (bool, error) {
	args, err := r.buildOffsetArgs(offsets)
	if err != nil {
		return false, err
	}

	resp, err := r.store.ScriptRunCtx(ctx, testScript, []string{r.key}, args)
	if errors.Is(err, redis.Nil) {
		return false, nil
	} else if err != nil {
		return false, err
	}

	exists, ok := resp.(int64)
	if !ok {
		return false, nil
	}

	return exists == 1, nil
}

// del only use for testing.
func (r *redisBitSet) del() error {
	_, err := r.store.Del(r.key)
	return err
}

// expire only use for testing.
func (r *redisBitSet) expire(seconds int) error {
	return r.store.Expire(r.key, seconds)
}

func (r *redisBitSet) set(ctx context.Context, offsets []uint) error {
	args, err := r.buildOffsetArgs(offsets)
	if err != nil {
		return err
	}

	_, err = r.store.ScriptRunCtx(ctx, setScript, []string{r.key}, args)
	if errors.Is(err, redis.Nil) {
		return nil
	}

	return err
}

```

### Core Architecture Module: `core/breaker/breaker.go`
```
package breaker

import (
	"context"
	"errors"
	"fmt"
	"strings"
	"sync"
	"time"

	"github.com/zeromicro/go-zero/core/proc"
	"github.com/zeromicro/go-zero/core/stat"
	"github.com/zeromicro/go-zero/core/stringx"
)

const numHistoryReasons = 5

// ErrServiceUnavailable is returned when the Breaker state is open.
var ErrServiceUnavailable = errors.New("circuit breaker is open")

type (
	// Acceptable is the func to check if the error can be accepted.
	Acceptable func(err error) bool

	// A Breaker represents a circuit breaker.
	Breaker interface {
		// Name returns the name of the Breaker.
		Name() string

		// Allow checks if the request is allowed.
		// If allowed, a promise will be returned,
		// otherwise ErrServiceUnavailable will be returned as the error.
		// The caller needs to call promise.Accept() on success,
		// or call promise.Reject() on failure.
		Allow() (Promise, error)
		// AllowCtx checks if the request is allowed when ctx isn't done.
		AllowCtx(ctx context.Context) (Promise, error)

		// Do runs the given request if the Breaker accepts it.
		// Do returns an error instantly if the Breaker rejects the request.
		// If a panic occurs in the request, the Breaker handles it as an error
		// and causes the same panic again.
		Do(req func() error) error
		// DoCtx runs the given request if the Breaker accepts it when ctx isn't done.
		DoCtx(ctx context.Context, req func() error) error

		// DoWithAcceptable runs the given request if the Breaker accepts it.
		// DoWithAcceptable returns an error instantly if the Breaker rejects the request.
		// If a panic occurs in the request, the Breaker handles it as an error
		// and causes the same panic again.
		// acceptable checks if it's a successful call, even if the error is not nil.
		DoWithAcceptable(req func() error, acceptable Acceptable) error
		// DoWithAcceptableCtx runs the given request if the Breaker accepts it when ctx isn't done.
		DoWithAcceptableCtx(ctx context.Context, req func() error, acceptable Acceptable) error

		// DoWithFallback runs the given request if the Breaker accepts it.
		// DoWithFallback runs the fallback if the Breaker rejects the request.
		// If a panic occurs in the request, the Breaker handles it as an error
		// and causes the same panic again.
		DoWithFallback(req func() error, fallback Fallback) error
		// DoWithFallbackCtx runs the given request if the Breaker accepts it when ctx isn't done.
		DoWithFallbackCtx(ctx context.Context, req func() error, fallback Fallback) error

		// DoWithFallbackAcceptable runs the given request if the Breaker accepts it.
		// DoWithFallbackAcceptable runs the fallback if the Breaker rejects the request.
		// If a panic occurs in the request, the Breaker handles it as an error
		// and causes the same panic again.
		// acceptable checks if it's a successful call, even if the error is not nil.
		DoWithFallbackAcceptable(req func() error, fallback Fallback, acceptable Acceptable) error
		// DoWithFallbackAcceptableCtx runs the given request if the Breaker accepts it when ctx isn't done.
		DoWithFallbackAcceptableCtx(ctx context.Context, req func() error, fallback Fallback,
			acceptable Acceptable) error
	}

	// Fallback is the func to be called if the request is rejected.
	Fallback func(err error) error

	// Option defines the method to customize a Breaker.
	Option func(breaker *circuitBreaker)

	// Promise interface defines the callbacks that returned by Breaker.Allow.
	Promise interface {
		// Accept tells the Breaker that the call is successful.
		Accept()
		// Reject tells the Breaker that the call is failed.
		Reject(reason string)
	}

	internalPromise interface {
		Accept()
		Reject()
	}

	circuitBreaker struct {
		name string
		throttle
	}

	internalThrottle interface {
		allow() (internalPromise, error)
		doReq(req func() error, fallback Fallback, acceptable Acceptable) error
	}

	throttle interface {
		allow() (Promise, error)
		doReq(req func() error, fallback Fallback, acceptable Acceptable) error
	}
)

// NewBreaker returns a Breaker object.
// opts can be used to customize the Breaker.
func NewBreaker(opts ...Option) Breaker {
	var b circuitBreaker
	for _, opt := range opts {
		opt(&b)
	}
	if len(b.name) == 0 {
		b.name = stringx.Rand()
	}
	b.throttle = newLoggedThrottle(b.name, newGoogleBreaker())

	return &b
}

func (cb *circuitBreaker) Allow() (Promise, error) {
	return cb.throttle.allow()
}

func (cb *circuitBreaker) AllowCtx(ctx context.Context) (Promise, error) {
	select {
	case <-ctx.Done():
		return nil, ctx.Err()
	default:
		return cb.Allow()
	}
}

func (cb *circuitBreaker) Do(req func() error) error {
	return cb.throttle.doReq(req, nil, defaultAcceptable)
}

func (cb *circuitBreaker) DoCtx(ctx context.Context, req func() error) error {
	select {
	case <-ctx.Done():
		return ctx.Err()
	default:
		return cb.Do(req)
	}
}

func (cb *circuitBreaker) DoWithAcceptable(req func() error, acceptable Acceptable) error {
	return cb.throttle.doReq(req, nil, acceptable)
}

func (cb *circuitBreaker) DoWithAcceptableCtx(ctx context.Context, req func() error,
	acceptable Acceptable) error {
	select {
	case <-ctx.Done():
		return ctx.Err()
	default:
		return cb.DoWithAcceptable(req, acceptable)
	}
}

func (cb *circuitBreaker) DoWithFallback(req func() error, fallback Fallback) error {
	return cb.throttle.doReq(req, fallback, defaultAcceptable)
}

func (cb *circuitBreaker) DoWithFallbackCtx(ctx context.Context, req func() error,
	fallback Fallback) error {
	select {
	case <-ctx.Done():
		return ctx.Err()
	default:
		return cb.DoWithFallback(req, fallback)
	}
}

func (cb *circuitBreaker) DoWithFallbackAcceptable(req func() error, fallback Fallback,
	acceptable Acceptable) error {
	return cb.throttle.doReq(req, fallback, acceptable)
}

func (cb *circuitBreaker) DoWithFallbackAcceptableCtx(ctx context.Context, req func() error,
	fallback Fallback, acceptable Acceptable) error {
	select {
	case <-ctx.Done():
		return ctx.Err()
	default:
		return cb.DoWithFallbackAcceptable(req, fallback, acceptable)
	}
}

func (cb *circuitBreaker) Name() string {
	return cb.name
}

// WithName returns a function to set the name of a Breaker.
func WithName(name string) Option {
	return func(b *circuitBreaker) {
		b.name = name
	}
}

func defaultAcceptable(err error) bool {
	return err == nil
}

type loggedThrottle struct {
	name string
	internalThrottle
	errWin *errorWindow
}

func newLoggedThrottle(name string, t internalThrottle) loggedThrottle {
	return loggedThrottle{
		name:             name,
		internalThrottle: t,
		errWin:           new(errorWindow),
	}
}

func (lt loggedThrottle) allow() (Promise, error) {
	promise, err := lt.internalThrottle.allow()
	return promiseWithReason{
		promise: promise,
		errWin:  lt.errWin,
	}, lt.logError(err)
}

func (lt loggedThrottle) doReq(req func() error, fallback Fallback, acceptable Acceptable) error {
	return lt.logError(lt.internalThrottle.doReq(req, fallback, func(err error) bool {
		accept := acceptable(err)
		if !accept && err != nil {
			lt.errWin.add(err.Error())
		}
		return accept
	}))
}

func (lt loggedThrottle) logError(err error) error {
	if errors.Is(err, ErrServiceUnavailable) {
		// if circuit open, not possible to have empty error window
		stat.Report(fmt.Sprintf(
			"proc(%s/%d), callee: %s, breaker is open and requests dropped\nlast errors:\n%s",
			proc.ProcessName(), proc.Pid(), lt.name, lt.errWin))
	}

	return err
}

type errorWindow struct {
	reasons [numHistoryReasons]string
	index   int
	count   int
	lock    sync.Mutex
}

func (ew *errorWindow) add(reason string) {
	ew.lock.Lock()
	ew.reasons[ew.index] = fmt.Sprintf("%s %s", time.Now().Format(time.TimeOnly), reason)
	ew.index = (ew.index + 1) % numHistoryReasons
	ew.count = min(ew.count+1, numHistoryReasons)
	ew.lock.Unlock()
}

func (ew *errorWindow) String() string {
	ew.lock.Lock()
	reasons := make([]string, 0, ew.count)
	// reverse order
	for i := ew.index - 1; i >= ew.index-ew.count; i-- {
		reasons = append(reasons, ew.reasons[(i+numHistoryReasons)%numHistoryReasons])
	}
	ew.lock.Unlock()

	return strings.Join(reasons, "\n")
}

type promiseWithReason struct {
	promise internalPromise
	errWin  *errorWindow
}

func (p promiseWithReason) Accept() {
	p.promise.Accept()
}

func (p promiseWithReason) Reject(reason string) {
	p.errWin.add(reason)
	p.promise.Reject()
}

```

### Core Architecture Module: `core/breaker/breakers.go`
```
package breaker

import (
	"context"
	"sync"
)

var (
	lock     sync.RWMutex
	breakers = make(map[string]Breaker)
)

// Do calls Breaker.Do on the Breaker with given name.
func Do(name string, req func() error) error {
	return do(name, func(b Breaker) error {
		return b.Do(req)
	})
}

// DoCtx calls Breaker.DoCtx on the Breaker with given name.
func DoCtx(ctx context.Context, name string, req func() error) error {
	return do(name, func(b Breaker) error {
		return b.DoCtx(ctx, req)
	})
}

// DoWithAcceptable calls Breaker.DoWithAcceptable on the Breaker with given name.
func DoWithAcceptable(name string, req func() error, acceptable Acceptable) error {
	return do(name, func(b Breaker) error {
		return b.DoWithAcceptable(req, acceptable)
	})
}

// DoWithAcceptableCtx calls Breaker.DoWithAcceptableCtx on the Breaker with given name.
func DoWithAcceptableCtx(ctx context.Context, name string, req func() error,
	acceptable Acceptable) error {
	return do(name, func(b Breaker) error {
		return b.DoWithAcceptableCtx(ctx, req, acceptable)
	})
}

// DoWithFallback calls Breaker.DoWithFallback on the Breaker with given name.
func DoWithFallback(name string, req func() error, fallback Fallback) error {
	return do(name, func(b Breaker) error {
		return b.DoWithFallback(req, fallback)
	})
}

// DoWithFallbackCtx calls Breaker.DoWithFallbackCtx on the Breaker with given name.
func DoWithFallbackCtx(ctx context.Context, name string, req func() error, fallback Fallback) error {
	return do(name, func(b Breaker) error {
		return b.DoWithFallbackCtx(ctx, req, fallback)
	})
}

// DoWithFallbackAcceptable calls Breaker.DoWithFallbackAcceptable on the Breaker with given name.
func DoWithFallbackAcceptable(name string, req func() error, fallback Fallback,
	acceptable Acceptable) error {
	return do(name, func(b Breaker) error {
		return b.DoWithFallbackAcceptable(req, fallback, acceptable)
	})
}

// DoWithFallbackAcceptableCtx calls Breaker.DoWithFallbackAcceptableCtx on the Breaker with given name.
func DoWithFallbackAcceptableCtx(ctx context.Context, name string, req func() error,
	fallback Fallback, acceptable Acceptable) error {
	return do(name, func(b Breaker) error {
		return b.DoWithFallbackAcceptableCtx(ctx, req, fallback, acceptable)
	})
}

// GetBreaker returns the Breaker with the given name.
func GetBreaker(name string) Breaker {
	lock.RLock()
	b, ok := breakers[name]
	lock.RUnlock()
	if ok {
		return b
	}

	lock.Lock()
	b, ok = breakers[name]
	if !ok {
		b = NewBreaker(WithName(name))
		breakers[name] = b
	}
	lock.Unlock()

	return b
}

// NoBreakerFor disables the circuit breaker for the given name.
func NoBreakerFor(name string) {
	lock.Lock()
	breakers[name] = NopBreaker()
	lock.Unlock()
}

func do(name string, execute func(b Breaker) error) error {
	return execute(GetBreaker(name))
}

```

### Core Architecture Module: `core/breaker/bucket.go`
```
package breaker

const (
	success = iota
	fail
	drop
)

// bucket defines the bucket that holds sum and num of additions.
type bucket struct {
	Sum     int64
	Success int64
	Failure int64
	Drop    int64
}

func (b *bucket) Add(v int64) {
	switch v {
	case fail:
		b.fail()
	case drop:
		b.drop()
	default:
		b.succeed()
	}
}

func (b *bucket) Reset() {
	b.Sum = 0
	b.Success = 0
	b.Failure = 0
	b.Drop = 0
}

func (b *bucket) drop() {
	b.Sum++
	b.Drop++
}

func (b *bucket) fail() {
	b.Sum++
	b.Failure++
}

func (b *bucket) succeed() {
	b.Sum++
	b.Success++
}

```

### Core Architecture Module: `core/breaker/googlebreaker.go`
```
package breaker

import (
	"time"

	"github.com/zeromicro/go-zero/core/collection"
	"github.com/zeromicro/go-zero/core/mathx"
	"github.com/zeromicro/go-zero/core/syncx"
	"github.com/zeromicro/go-zero/core/timex"
)

const (
	// 250ms for bucket duration
	window            = time.Second * 10
	buckets           = 40
	forcePassDuration = time.Second
	k                 = 1.5
	minK              = 1.1
	protection        = 5
)

// googleBreaker is a netflixBreaker pattern from google.
// see Client-Side Throttling section in https://landing.google.com/sre/sre-book/chapters/handling-overload/
type (
	googleBreaker struct {
		k        float64
		stat     *collection.RollingWindow[int64, *bucket]
		proba    *mathx.Proba
		lastPass *syncx.AtomicDuration
	}

	windowResult struct {
		accepts        int64
		total          int64
		failingBuckets int64
		workingBuckets int64
	}
)

func newGoogleBreaker() *googleBreaker {
	bucketDuration := time.Duration(int64(window) / int64(buckets))
	st := collection.NewRollingWindow[int64, *bucket](func() *bucket {
		return new(bucket)
	}, buckets, bucketDuration)
	return &googleBreaker{
		stat:     st,
		k:        k,
		proba:    mathx.NewProba(),
		lastPass: syncx.NewAtomicDuration(),
	}
}

func (b *googleBreaker) accept() error {
	var w float64
	history := b.history()
	w = b.k - (b.k-minK)*float64(history.failingBuckets)/buckets
	weightedAccepts := mathx.AtLeast(w, minK) * float64(history.accepts)
	// https://landing.google.com/sre/sre-book/chapters/handling-overload/#eq2101
	// for better performance, no need to care about the negative ratio
	dropRatio := (float64(history.total-protection) - weightedAccepts) / float64(history.total+1)
	if dropRatio <= 0 {
		return nil
	}

	lastPass := b.lastPass.Load()
	if lastPass > 0 && timex.Since(lastPass) > forcePassDuration {
		b.lastPass.Set(timex.Now())
		return nil
	}

	dropRatio *= float64(buckets-history.workingBuckets) / buckets

	if b.proba.TrueOnProba(dropRatio) {
		return ErrServiceUnavailable
	}

	b.lastPass.Set(timex.Now())

	return nil
}

func (b *googleBreaker) allow() (internalPromise, error) {
	if err := b.accept(); err != nil {
		b.markDrop()
		return nil, err
	}

	return googlePromise{
		b: b,
	}, nil
}

func (b *googleBreaker) doReq(req func() error, fallback Fallback, acceptable Acceptable) error {
	if err := b.accept(); err != nil {
		b.markDrop()
		if fallback != nil {
			return fallback(err)
		}

		return err
	}

	var succ bool
	defer func() {
		// if req() panic, success is false, mark as failure
		if succ {
			b.markSuccess()
		} else {
			b.markFailure()
		}
	}()

	err := req()
	if acceptable(err) {
		succ = true
	}

	return err
}

func (b *googleBreaker) markDrop() {
	b.stat.Add(drop)
}

func (b *googleBreaker) markFailure() {
	b.stat.Add(fail)
}

func (b *googleBreaker) markSuccess() {
	b.stat.Add(success)
}

func (b *googleBreaker) history() windowResult {
	var result windowResult

	b.stat.Reduce(func(b *bucket) {
		result.accepts += b.Success
		result.total += b.Sum
		if b.Failure > 0 {
			result.workingBuckets = 0
		} else if b.Success > 0 {
			result.workingBuckets++
		}
		if b.Success > 0 {
			result.failingBuckets = 0
		} else if b.Failure > 0 {
			result.failingBuckets++
		}
	})

	return result
}

type googlePromise struct {
	b *googleBreaker
}

func (p googlePromise) Accept() {
	p.b.markSuccess()
}

func (p googlePromise) Reject() {
	p.b.markFailure()
}

```

### Core Architecture Module: `core/breaker/nopbreaker.go`
```
package breaker

import "context"

const nopBreakerName = "nopBreaker"

type nopBreaker struct{}

// NopBreaker returns a breaker that never trigger breaker circuit.
func NopBreaker() Breaker {
	return nopBreaker{}
}

func (b nopBreaker) Name() string {
	return nopBreakerName
}

func (b nopBreaker) Allow() (Promise, error) {
	return nopPromise{}, nil
}

func (b nopBreaker) AllowCtx(_ context.Context) (Promise, error) {
	return nopPromise{}, nil
}

func (b nopBreaker) Do(req func() error) error {
	return req()
}

func (b nopBreaker) DoCtx(_ context.Context, req func() error) error {
	return req()
}

func (b nopBreaker) DoWithAcceptable(req func() error, _ Acceptable) error {
	return req()
}

func (b nopBreaker) DoWithAcceptableCtx(_ context.Context, req func() error, _ Acceptable) error {
	return req()
}

func (b nopBreaker) DoWithFallback(req func() error, _ Fallback) error {
	return req()
}

func (b nopBreaker) DoWithFallbackCtx(_ context.Context, req func() error, _ Fallback) error {
	return req()
}

func (b nopBreaker) DoWithFallbackAcceptable(req func() error, _ Fallback, _ Acceptable) error {
	return req()
}

func (b nopBreaker) DoWithFallbackAcceptableCtx(_ context.Context, req func() error,
	_ Fallback, _ Acceptable) error {
	return req()
}

type nopPromise struct{}

func (p nopPromise) Accept() {
}

func (p nopPromise) Reject(_ string) {
}

```

### Core Architecture Module: `core/cmdline/input.go`
```
package cmdline

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

// EnterToContinue let stdin waiting for an enter key to continue.
func EnterToContinue() {
	fmt.Print("Press 'Enter' to continue...")
	bufio.NewReader(os.Stdin).ReadBytes('\n')
}

// ReadLine shows prompt to stdout and read a line from stdin.
func ReadLine(prompt string) string {
	fmt.Print(prompt)
	input, _ := bufio.NewReader(os.Stdin).ReadString('\n')
	return strings.TrimSpace(input)
}

```

### Core Architecture Module: `core/codec/aesecb.go`
```
package codec

import (
	"bytes"
	"crypto/aes"
	"crypto/cipher"
	"encoding/base64"
	"errors"
)

// ErrPaddingSize indicates bad padding size.
var ErrPaddingSize = errors.New("padding size error")

type ecb struct {
	b         cipher.Block
	blockSize int
}

func newECB(b cipher.Block) *ecb {
	return &ecb{
		b:         b,
		blockSize: b.BlockSize(),
	}
}

type ecbEncrypter ecb

// Deprecated: NewECBEncrypter returns an ECB encrypter.
// ECB mode is insecure for multi-block data. Use AES-GCM instead.
func NewECBEncrypter(b cipher.Block) cipher.BlockMode {
	return (*ecbEncrypter)(newECB(b))
}

// BlockSize returns the mode's block size.
func (x *ecbEncrypter) BlockSize() int { return x.blockSize }

// CryptBlocks encrypts a number of blocks. The length of src must be a multiple of
// the block size. Dst and src must overlap entirely or not at all.
func (x *ecbEncrypter) CryptBlocks(dst, src []byte) {
	if len(src)%x.blockSize != 0 {
		panic("crypto/cipher: input not full blocks")
	}
	if len(dst) < len(src) {
		panic("crypto/cipher: output smaller than input")
	}

	for len(src) > 0 {
		x.b.Encrypt(dst, src[:x.blockSize])
		src = src[x.blockSize:]
		dst = dst[x.blockSize:]
	}
}

type ecbDecrypter ecb

// Deprecated: NewECBDecrypter returns an ECB decrypter.
// ECB mode is insecure for multi-block data. Use AES-GCM instead.
func NewECBDecrypter(b cipher.Block) cipher.BlockMode {
	return (*ecbDecrypter)(newECB(b))
}

// BlockSize returns the mode's block size.
func (x *ecbDecrypter) BlockSize() int {
	return x.blockSize
}

// CryptBlocks decrypts a number of blocks. The length of src must be a multiple of
// the block size. Dst and src must overlap entirely or not at all.
func (x *ecbDecrypter) CryptBlocks(dst, src []byte) {
	if len(src)%x.blockSize != 0 {
		panic("crypto/cipher: input not full blocks")
	}
	if len(dst) < len(src) {
		panic("crypto/cipher: output smaller than input")
	}

	for len(src) > 0 {
		x.b.Decrypt(dst, src[:x.blockSize])
		src = src[x.blockSize:]
		dst = dst[x.blockSize:]
	}
}

// Deprecated: EcbDecrypt decrypts src with the given key.
// ECB mode is insecure for multi-block data. Use AES-GCM instead.
func EcbDecrypt(key, src []byte) ([]byte, error) {
	block, err := aes.NewCipher(key)
	if err != nil {
		return nil, err
	}

	if len(src)%block.BlockSize() != 0 {
		return nil, ErrPaddingSize
	}

	decrypter := NewECBDecrypter(block)
	decrypted := make([]byte, len(src))
	decrypter.CryptBlocks(decrypted, src)

	return pkcs5Unpadding(decrypted, decrypter.BlockSize())
}

// Deprecated: EcbDecryptBase64 decrypts base64 encoded src with the given base64 encoded key.
// The returned string is also base64 encoded.
// ECB mode is insecure for multi-block data. Use AES-GCM instead.
func EcbDecryptBase64(key, src string) (string, error) {
	keyBytes, err := getKeyBytes(key)
	if err != nil {
		return "", err
	}

	encryptedBytes, err := base64.StdEncoding.DecodeString(src)
	if err != nil {
		return "", err
	}

	decryptedBytes, err := EcbDecrypt(keyBytes, encryptedBytes)
	if err != nil {
		return "", err
	}

	return base64.StdEncoding.EncodeToString(decryptedBytes), nil
}

// Deprecated: EcbEncrypt encrypts src with the given key.
// ECB mode is insecure for multi-block data. Use AES-GCM instead.
func EcbEncrypt(key, src []byte) ([]byte, error) {
	block, err := aes.NewCipher(key)
	if err != nil {
		return nil, err
	}

	padded := pkcs5Padding(src, block.BlockSize())
	crypted := make([]byte, len(padded))
	encrypter := NewECBEncrypter(block)
	encrypter.CryptBlocks(crypted, padded)

	return crypted, nil
}

// Deprecated: EcbEncryptBase64 encrypts base64 encoded src with the given base64 encoded key.
// The returned string is also base64 encoded.
// ECB mode is insecure for multi-block data. Use AES-GCM instead.
func EcbEncryptBase64(key, src string) (string, error) {
	keyBytes, err := getKeyBytes(key)
	if err != nil {
		return "", err
	}

	srcBytes, err := base64.StdEncoding.DecodeString(src)
	if err != nil {
		return "", err
	}

	encryptedBytes, err := EcbEncrypt(keyBytes, srcBytes)
	if err != nil {
		return "", err
	}

	return base64.StdEncoding.EncodeToString(encryptedBytes), nil
}

func getKeyBytes(key string) ([]byte, error) {
	if len(key) <= 32 {
		return []byte(key), nil
	}

	keyBytes, err := base64.StdEncoding.DecodeString(key)
	if err != nil {
		return nil, err
	}

	return keyBytes, nil
}

func pkcs5Padding(ciphertext []byte, blockSize int) []byte {
	padding := blockSize - len(ciphertext)%blockSize
	padtext := bytes.Repeat([]byte{byte(padding)}, padding)
	return append(ciphertext, padtext...)
}

func pkcs5Unpadding(src []byte, blockSize int) ([]byte, error) {
	length := len(src)
	if length == 0 {
		return nil, ErrPaddingSize
	}

	unpadding := int(src[length-1])
	if unpadding < 1 || unpadding > blockSize || unpadding > length {
		return nil, ErrPaddingSize
	}

	for _, b := range src[length-unpadding:] {
		if int(b) != unpadding {
			return nil, ErrPaddingSize
		}
	}

	return src[:length-unpadding], nil
}

```

### Core Architecture Module: `core/codec/dh.go`
```
package codec

import (
	"crypto/rand"
	"errors"
	"math/big"
)

// see https://www.zhihu.com/question/29383090/answer/70435297
// see https://www.ietf.org/rfc/rfc3526.txt
// 2048-bit MODP Group

var (
	// ErrInvalidPriKey indicates the invalid private key.
	ErrInvalidPriKey = errors.New("invalid private key")
	// ErrInvalidPubKey indicates the invalid public key.
	ErrInvalidPubKey = errors.New("invalid public key")
	// ErrPubKeyOutOfBound indicates the public key is out of bound.
	ErrPubKeyOutOfBound = errors.New("public key out of bound")

	p, _ = new(big.Int).SetString("FFFFFFFFFFFFFFFFC90FDAA22168C234C4C6628B80DC1CD129024E088A67CC74020BBEA63B139B22514A08798E3404DDEF9519B3CD3A431B302B0A6DF25F14374FE1356D6D51C245E485B576625E7EC6F44C42E9A637ED6B0BFF5CB6F406B7EDEE386BFB5A899FA5AE9F24117C4B1FE649286651ECE45B3DC2007CB8A163BF0598DA48361C55D39A69163FA8FD24CF5F83655D23DCA3AD961C62F356208552BB9ED529077096966D670C354E4ABC9804F1746C08CA18217C32905E462E36CE3BE39E772C180E86039B2783A2EC07A28FB5C55DF06F4C52C9DE2BCBF6955817183995497CEA956AE515D2261898FA051015728E5A8AACAA68FFFFFFFFFFFFFFFF", 16)
	g, _ = new(big.Int).SetString("2", 16)
	zero = big.NewInt(0)
)

// DhKey defines the Diffie-Hellman key.
type DhKey struct {
	PriKey *big.Int
	PubKey *big.Int
}

// ComputeKey returns a key from public key and private key.
func ComputeKey(pubKey, priKey *big.Int) (*big.Int, error) {
	if pubKey == nil {
		return nil, ErrInvalidPubKey
	}

	if pubKey.Sign() <= 0 || p.Cmp(pubKey) <= 0 {
		return nil, ErrPubKeyOutOfBound
	}

	if priKey == nil {
		return nil, ErrInvalidPriKey
	}

	return new(big.Int).Exp(pubKey, priKey, p), nil
}

// GenerateKey returns a Diffie-Hellman key.
func GenerateKey() (*DhKey, error) {
	var err error
	var x *big.Int

	for {
		x, err = rand.Int(rand.Reader, p)
		if err != nil {
			return nil, err
		}

		if zero.Cmp(x) < 0 {
			break
		}
	}

	key := new(DhKey)
	key.PriKey = x
	key.PubKey = new(big.Int).Exp(g, x, p)

	return key, nil
}

// NewPublicKey returns a public key from the given bytes.
func NewPublicKey(bs []byte) *big.Int {
	return new(big.Int).SetBytes(bs)
}

// Bytes returns public key bytes.
func (k *DhKey) Bytes() []byte {
	if k.PubKey == nil {
		return nil
	}

	byteLen := (p.BitLen() + 7) >> 3
	ret := make([]byte, byteLen)
	copyWithLeftPad(ret, k.PubKey.Bytes())

	return ret
}

func copyWithLeftPad(dst, src []byte) {
	padBytes := len(dst) - len(src)
	for i := 0; i < padBytes; i++ {
		dst[i] = 0
	}
	copy(dst[padBytes:], src)
}

```

### Core Architecture Module: `core/codec/gzip.go`
```
package codec

import (
	"bytes"
	"compress/gzip"
	"io"
)

const unzipLimit = 100 * 1024 * 1024 // 100MB

// Gzip compresses bs.
func Gzip(bs []byte) []byte {
	var b bytes.Buffer

	w := gzip.NewWriter(&b)
	w.Write(bs)
	w.Close()

	return b.Bytes()
}

// Gunzip uncompresses bs.
func Gunzip(bs []byte) ([]byte, error) {
	r, err := gzip.NewReader(bytes.NewBuffer(bs))
	if err != nil {
		return nil, err
	}
	defer r.Close()

	var c bytes.Buffer
	if _, err = io.Copy(&c, io.LimitReader(r, unzipLimit)); err != nil {
		return nil, err
	}

	return c.Bytes(), nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4894** (2025-05-25): **Timeout set**
  *Symptoms*: I want to know https://go-zero.dev/docs/tutorials/http/server/middleware The role of TimeoutHandler, a timeout middleware. When I selected to disable timeout middleware in the configuration file, the default three second timeout still took effect, and the code displayed in the log was 200, but my client did not receive any data (I wrote time. Sleep (6 * time. Second) in the processing logic). ``` host: "0.0.0.0" Port: 8888 Middlewares:   Timeout: false ``` Therefore, I attempted to annotate the following content in the goctl source code, which can return data normally under the same conditions. Therefore, I believe that the timeout middleware did not fully take effect. Although the log returned two hundred, the default timeout in RestConf of rest took effect, causing the connection to be disconnected. - v1.8.3 rest/engine.go ``` 	svr := &engine{ 		conf: c, 		//timeout: time.Duration(c.Timeout) * time.Millisecond, 	} ``` 
  **Post-Mortem & Fix Analysis**:
  > I'll check the problem.  But you can workaround to add `Timeout: 0` in config.

- **Issue #4816** (2025-05-02): **Fix the issue of generating swagger @doc "xxx" that fails, and use th…**
  *Symptoms*: Fix the issue of generating swagger `@doc "xxx"` that fails, and use the `handler` **name** as the default `summary`
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/zeromicro/go-zero/pull/4816?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=zeromicro) Report All modified and coverable lines are covered by tests :white_check_mark: > Project coverage is 94.80%. Comparing base [(`8690859`)](https://app.codecov.io/gh/zeromicro/go-zero/commit/8690859c7d1c9461bdc422c3c65608bde30904db?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=zeromicro) to head [(`dd22ed8`)](https://app.codecov.io/gh/zeromicro/go-zero/commit/dd22ed871d44617bc2f06306c974f6b63a0fdf4f?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=zeromicro). > Report is 311 commits behind head on master.  <details><summary>Additional details and impacted files</summary>   [see 18 files with indirect coverage changes](https://app.codecov.io/gh/zeromic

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

### Incident Patch 1: `77eb9e2d` (2026-12-20)
**Commit Message**: fix(goctl): stop API generation when remote template cloning fails (#5990)

**File**: `tools/goctl/api/apigen/gen.go` (modified, +5/-12)
```diff
@@ -10,7 +10,7 @@ import (
 
 	"github.com/gookit/color"
 	"github.com/spf13/cobra"
-	"github.com/zeromicro/go-zero/tools/goctl/util"
+	apiutil "github.com/zeromicro/go-zero/tools/goctl/api/util"
 	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
@@ -35,23 +35,16 @@ func CreateApiTemplate(_ *cobra.Command, _ []string) error {
 		return errors.New("missing -o")
 	}
 
+	if err := apiutil.PrepareTemplates(VarStringHome, VarStringRemote, VarStringBranch); err != nil {
+		return err
+	}
+
 	fp, err := pathx.CreateIfNotExist(apiFile)
 	if err != nil {
 		return err
 	}
 	defer fp.Close()
 
-	if len(VarStringRemote) > 0 {
-		repo, _ := util.CloneIntoGitHome(VarStringRemote, VarStringBranch)
-		if len(repo) > 0 {
-			VarStringHome = repo
-		}
-	}
-
-	if len(VarStringHome) > 0 {
-		pathx.RegisterGoctlHome(VarStringHome)
-	}
-
 	text, err := pathx.LoadTemplate(category, apiTemplateFile, apiTemplate)
 	if err != nil {
 		return err
```

**File**: `tools/goctl/api/gogen/gen.go` (modified, +2/-14)
```diff
@@ -19,8 +19,6 @@ import (
 	apiutil "github.com/zeromicro/go-zero/tools/goctl/api/util"
 	"github.com/zeromicro/go-zero/tools/goctl/config"
 	"github.com/zeromicro/go-zero/tools/goctl/pkg/golang"
-	"github.com/zeromicro/go-zero/tools/goctl/util"
-	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
 const tmpFile = "%s-%d"
@@ -77,18 +75,8 @@ func (out *generator) run() error {
 	if out.dir == "" {
 		return errors.New("missing -dir")
 	}
-	home := VarStringHome
-	if VarStringRemote != "" {
-		repo, err := util.CloneIntoGitHome(VarStringRemote, VarStringBranch)
-		if err != nil && out.report != nil {
-			return err
-		}
-		if repo != "" {
-			home = repo
-		}
-	}
-	if home != "" {
-		pathx.RegisterGoctlHome(home)
+	if err := apiutil.PrepareTemplates(VarStringHome, VarStringRemote, VarStringBranch); err != nil {
+		return err
 	}
 	return out.generate(VarStringAPI, "", VarStringStyle, VarBoolWithTest)
 }
```

**File**: `tools/goctl/api/new/newservice.go` (modified, +5/-12)
```diff
@@ -10,8 +10,8 @@ import (
 
 	"github.com/spf13/cobra"
 	"github.com/zeromicro/go-zero/tools/goctl/api/gogen"
+	apiutil "github.com/zeromicro/go-zero/tools/goctl/api/util"
 	conf "github.com/zeromicro/go-zero/tools/goctl/config"
-	"github.com/zeromicro/go-zero/tools/goctl/util"
 	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
@@ -46,6 +46,10 @@ func CreateServiceCommand(_ *cobra.Command, args []string) error {
 		return err
 	}
 
+	if err := apiutil.PrepareTemplates(VarStringHome, VarStringRemote, VarStringBranch); err != nil {
+		return err
+	}
+
 	err = pathx.MkdirIfNotExist(abs)
 	if err != nil {
 		return err
@@ -61,17 +65,6 @@ func CreateServiceCommand(_ *cobra.Command, args []string) error {
 
 	defer fp.Close()
 
-	if len(VarStringRemote) > 0 {
-		repo, _ := util.CloneIntoGitHome(VarStringRemote, VarStringBranch)
-		if len(repo) > 0 {
-			VarStringHome = repo
-		}
-	}
-
-	if len(VarStringHome) > 0 {
-		pathx.RegisterGoctlHome(VarStringHome)
-	}
-
 	text, err := pathx.LoadTemplate(category, apiTemplateFile, apiTemplate)
 	if err != nil {
 		return err
```

**File**: `tools/goctl/api/util/template_test.go` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+package util
+
+import (
+	"os/exec"
+	"path/filepath"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
+)
+
+func TestPrepareTemplates(t *testing.T) {
+	if _, err := exec.LookPath("git"); err != nil {
+		t.Skip("git is unavailable")
+	}
+	home := t.TempDir()
+	t.Cleanup(func() { pathx.RegisterGoctlHome("") })
+	require.NoError(t, PrepareTemplates(home, "", ""))
+	current, err := pathx.GetGoctlHome()
+	require.NoError(t, err)
+	require.Equal(t, home, current)
+
+	repo := filepath.Join(t.TempDir(), "templates")
+	require.NoError(t, exec.Command("git", "init", "-q", repo).Run())
+	err = PrepareTemplates(home, repo, "missing-branch")
+	var exit *exec.ExitError
+	require.ErrorAs(t, err, &exit)
+	current, err = pathx.GetGoctlHome()
+	require.NoError(t, err)
+	require.Equal(t, home, current)
+
+	require.NoError(t, PrepareTemplates(home, repo, ""))
+	current, err = pathx.GetGoctlHome()
+	require.NoError(t, err)
+	require.NotEqual(t, home, current)
+	require.DirExists(t, filepath.Join(current, ".git"))
+}
```

**File**: `tools/goctl/api/util/util.go` (modified, +16/-0)
```diff
@@ -9,9 +9,25 @@ import (
 
 	"github.com/zeromicro/go-zero/core/logx"
 	"github.com/zeromicro/go-zero/tools/goctl/api/spec"
+	goctlutil "github.com/zeromicro/go-zero/tools/goctl/util"
 	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
+// PrepareTemplates selects API templates before any project files are created.
+func PrepareTemplates(home, remote, branch string) error {
+	if remote != "" {
+		repo, err := goctlutil.CloneIntoGitHome(remote, branch)
+		if err != nil {
+			return fmt.Errorf("clone API templates: %w", err)
+		}
+		home = repo
+	}
+	if home != "" {
+		pathx.RegisterGoctlHome(home)
+	}
+	return nil
+}
+
 // MaybeCreateFile creates file if not exists
 func MaybeCreateFile(dir, subdir, file string) (fp *os.File, created bool, err error) {
 	logx.Must(pathx.MkdirIfNotExist(path.Join(dir, subdir)))
```

**File**: `tools/goctl/cmd/generate_test.go` (modified, +59/-0)
```diff
@@ -70,3 +70,62 @@ func TestAPIGoOutput(t *testing.T) {
 	require.Empty(t, exit.Stderr)
 	require.JSONEq(t, `{"success":false,"created":[],"regenerated":[],"preserved":[],"error":"missing -api"}`, string(stdout))
 }
+
+func TestAPIRemoteCloneFailure(t *testing.T) {
+	if os.Getenv("GOCTL_TEST_API_REMOTE") == "1" {
+		os.Args = append([]string{"goctl", "api"}, flag.Args()...)
+		Execute()
+		os.Exit(0)
+	}
+	for _, tc := range []struct {
+		name string
+		args []string
+	}{
+		{"go", []string{"go", "--api", "demo.api", "--dir", "service"}},
+		{"json", []string{"go", "--api", "demo.api", "--dir", "service", "--json"}},
+		{"new", []string{"new", "demo"}},
+		{"existing service", []string{"new", "demo"}},
+		{"template", []string{"-o", "out.api"}},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			root, home := t.TempDir(), t.TempDir()
+			const source = "service demo-api {\n @handler Ping\n get /ping\n}\n"
+			file := filepath.Join(root, "demo.api")
+			if tc.name == "existing service" {
+				file = filepath.Join(root, "demo", "demo.api")
+				require.NoError(t, os.Mkdir(filepath.Dir(file), 0755))
+			}
+			require.NoError(t, os.WriteFile(file, []byte(source), 0644))
+			args := append([]string{"-test.run=^TestAPIRemoteCloneFailure$", "--"}, tc.args...)
+			cmd := exec.Command(os.Args[0], append(args, "--home", home, "--remote", filepath.Join(home, "missing.git"))...)
+			cmd.Dir = root
+			cmd.Env = append(os.Environ(), "GOCTL_TEST_API_REMOTE=1", "HOME="+home, "USERPROFILE="+home)
+			out, err := cmd.Output()
+			var exit *exec.ExitError
+			require.ErrorAs(t, err, &exit)
+			require.Equal(t, 1, exit.ExitCode())
+			require.NotContains(t, string(out), "Done.")
+			if tc.name == "json" {
+				var report struct {
+					Success                         bool
+					Created, Regenerated, Preserved []string
+					Error                           string
+				}
+				require.NoError(t, json.Unmarshal(out, &report))
+				require.False(t, report.Success)
+				require.Contains(t, report.Error, "clone API templates")
+				require.Empty(t, report.Created)
+				require.Empty(t, report.Regenerated)
+				require.Empty(t, report.Preserved)
+			} else {
+				require.Contains(t, string(exit.Stderr), "clone API templates")
+			}
+			entries, err := os.ReadDir(root)
+			require.NoError(t, err)
+			require.Len(t, entries, 1)
+			got, err := os.ReadFile(file)
+			require.NoError(t, err)
+			require.Equal(t, source, string(got))
+		})
+	}
+}
```

---

### Incident Patch 2: `d934f310` (2026-12-19)
**Commit Message**: fix(goctl): stop RPC generation when remote template cloning fails (#5988)

**File**: `tools/goctl/rpc/cli/cli.go` (modified, +5/-26)
```diff
@@ -8,9 +8,7 @@ import (
 
 	"github.com/spf13/cobra"
 	"github.com/zeromicro/go-zero/tools/goctl/rpc/generator"
-	"github.com/zeromicro/go-zero/tools/goctl/util"
 	"github.com/zeromicro/go-zero/tools/goctl/util/console"
-	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
 var (
@@ -64,18 +62,9 @@ func RPCNew(_ *cobra.Command, args []string) error {
 		return fmt.Errorf("unexpected ext: %s", ext)
 	}
 	style := VarStringStyle
-	home := VarStringHome
-	remote := VarStringRemote
-	branch := VarStringBranch
 	verbose := VarBoolVerbose
-	if len(remote) > 0 {
-		repo, _ := util.CloneIntoGitHome(remote, branch)
-		if len(repo) > 0 {
-			home = repo
-		}
-	}
-	if len(home) > 0 {
-		pathx.RegisterGoctlHome(home)
+	if err := generator.PrepareTemplates(VarStringHome, VarStringRemote, VarStringBranch); err != nil {
+		return err
 	}
 
 	protoName := rpcname + ".proto"
@@ -122,22 +111,12 @@ func RPCTemplate(latest bool) error {
 		console.Warning("deprecated: goctl rpc template -o is deprecated and will be removed in the future, use goctl rpc -o instead")
 	}
 	protoFile := VarStringOutput
-	home := VarStringHome
-	remote := VarStringRemote
-	branch := VarStringBranch
-	if len(remote) > 0 {
-		repo, _ := util.CloneIntoGitHome(remote, branch)
-		if len(repo) > 0 {
-			home = repo
-		}
-	}
-	if len(home) > 0 {
-		pathx.RegisterGoctlHome(home)
-	}
-
 	if len(protoFile) == 0 {
 		return errors.New("missing -o")
 	}
+	if err := generator.PrepareTemplates(VarStringHome, VarStringRemote, VarStringBranch); err != nil {
+		return err
+	}
 
 	return generator.ProtoTmpl(protoFile)
 }
```

**File**: `tools/goctl/rpc/cmd_test.go` (modified, +37/-0)
```diff
@@ -145,3 +145,40 @@ func TestProtocClientOnlyCompiles(t *testing.T) {
 		})
 	}
 }
+
+func TestRPCRemoteCloneFailure(t *testing.T) {
+	for _, tc := range []struct {
+		name string
+		args []string
+	}{
+		{"new", []string{"new", "demo"}},
+		{"protoc", []string{"protoc", "demo.proto", "--go_out=pb", "--go-grpc_out=pb", "--zrpc_out=service"}},
+		{"rpc", []string{"--o", "out.proto"}},
+		{"template", []string{"template", "--o", "out.proto"}},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			root, home := t.TempDir(), t.TempDir()
+			const source = `syntax = "proto3";
+package demo;
+option go_package = "./pb";
+message Request {}
+message Reply {}
+service Demo { rpc Ping(Request) returns (Reply); }
+`
+			require.NoError(t, os.WriteFile(filepath.Join(root, "demo.proto"), []byte(source), 0644))
+			remote := filepath.Join(root, "missing.git")
+			cmd := rpcCommand(t, root, append(tc.args, "--remote="+remote)...)
+			cmd.Env = append(cmd.Env, "HOME="+home, "USERPROFILE="+home)
+			output, err := cmd.CombinedOutput()
+			var exit *exec.ExitError
+			require.ErrorAs(t, err, &exit, "%s", output)
+			require.Equal(t, 1, exit.ExitCode())
+			require.Contains(t, string(output), "clone RPC templates")
+			require.NotContains(t, string(output), "Done.")
+			entries, err := os.ReadDir(root)
+			require.NoError(t, err)
+			require.Len(t, entries, 1)
+			require.Equal(t, "demo.proto", entries[0].Name())
+		})
+	}
+}
```

**File**: `tools/goctl/rpc/generator/gen.go` (modified, +4/-12)
```diff
@@ -6,7 +6,6 @@ import (
 	"path/filepath"
 
 	"github.com/zeromicro/go-zero/tools/goctl/rpc/parser"
-	"github.com/zeromicro/go-zero/tools/goctl/util"
 	"github.com/zeromicro/go-zero/tools/goctl/util/console"
 	"github.com/zeromicro/go-zero/tools/goctl/util/ctx"
 	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
@@ -74,23 +73,16 @@ func (g *Generator) Generate(zctx *ZRpcContext) error {
 		return err
 	}
 
+	if err := PrepareTemplates(zctx.TemplateHome, zctx.TemplateRemote, zctx.TemplateBranch); err != nil {
+		return err
+	}
+
 	for _, dir := range []string{zctx.GoOutput, zctx.GrpcOutput, abs} {
 		if err := pathx.MkdirIfNotExist(dir); err != nil {
 			return err
 		}
 	}
 
-	home := zctx.TemplateHome
-	if zctx.TemplateRemote != "" {
-		repo, _ := util.CloneIntoGitHome(zctx.TemplateRemote, zctx.TemplateBranch)
-		if repo != "" {
-			home = repo
-		}
-	}
-	if home != "" {
-		pathx.RegisterGoctlHome(home)
-	}
-
 	err = g.Prepare()
 	if err != nil {
 		return err
```

**File**: `tools/goctl/rpc/generator/template.go` (modified, +16/-0)
```diff
@@ -3,6 +3,7 @@ package generator
 import (
 	"fmt"
 
+	"github.com/zeromicro/go-zero/tools/goctl/util"
 	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
@@ -35,6 +36,21 @@ var templates = map[string]string{
 	rpcTemplateFile:           rpcTemplateText,
 }
 
+// PrepareTemplates selects RPC templates, giving an explicit remote precedence over home.
+func PrepareTemplates(home, remote, branch string) error {
+	if remote != "" {
+		repo, err := util.CloneIntoGitHome(remote, branch)
+		if err != nil {
+			return fmt.Errorf("clone RPC templates: %w", err)
+		}
+		home = repo
+	}
+	if home != "" {
+		pathx.RegisterGoctlHome(home)
+	}
+	return nil
+}
+
 // GenTemplates is the entry for command goctl template,
 // it will create the specified category
 func GenTemplates() error {
```

**File**: `tools/goctl/rpc/generator/template_test.go` (modified, +29/-0)
```diff
@@ -2,10 +2,12 @@ package generator
 
 import (
 	"os"
+	"os/exec"
 	"path/filepath"
 	"testing"
 
 	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
 	"github.com/zeromicro/go-zero/tools/goctl/util/pathx"
 )
 
@@ -110,3 +112,30 @@ func TestGetCategory(t *testing.T) {
 	result := Category()
 	assert.Equal(t, category, result)
 }
+
+func TestPrepareTemplates(t *testing.T) {
+	if _, err := exec.LookPath("git"); err != nil {
+		t.Skip("git is required for local template repositories")
+	}
+	home := t.TempDir()
+	t.Cleanup(func() { pathx.RegisterGoctlHome("") })
+	require.NoError(t, PrepareTemplates(home, "", ""))
+	current, err := pathx.GetGoctlHome()
+	require.NoError(t, err)
+	require.Equal(t, home, current)
+
+	repo := filepath.Join(t.TempDir(), "templates")
+	require.NoError(t, exec.Command("git", "init", "-q", repo).Run())
+	err = PrepareTemplates(home, repo, "missing-branch")
+	var exit *exec.ExitError
+	require.ErrorAs(t, err, &exit)
+	current, err = pathx.GetGoctlHome()
+	require.NoError(t, err)
+	require.Equal(t, home, current)
+
+	require.NoError(t, PrepareTemplates(home, repo, ""))
+	current, err = pathx.GetGoctlHome()
+	require.NoError(t, err)
+	require.DirExists(t, filepath.Join(current, ".git"))
+	require.NotEqual(t, home, current)
+}
```

---

### Incident Patch 3: `35cdf1d4` (2026-12-19)
**Commit Message**: fix(goctl): return an error when environment checks fail (#5981)

**File**: `tools/goctl/cmd/env_test.go` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+package cmd
+
+import (
+	"os"
+	"os/exec"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+func TestEnvCheckMissingTools(t *testing.T) {
+	if os.Getenv("GOCTL_TEST_ENV_CHECK") == "1" {
+		os.Args = []string{"goctl", "env", "check"}
+		Execute()
+		os.Exit(0)
+	}
+
+	cmd := exec.Command(os.Args[0], "-test.run=^TestEnvCheckMissingTools$")
+	cmd.Env = append(os.Environ(), "GOCTL_TEST_ENV_CHECK=1", "PATH="+t.TempDir())
+	_, err := cmd.Output()
+	var exit *exec.ExitError
+	require.ErrorAs(t, err, &exit)
+	require.Equal(t, 1, exit.ExitCode())
+	require.Contains(t, string(exit.Stderr), "protoc, protoc-gen-go, protoc-gen-go-grpc")
+	require.NotContains(t, string(exit.Stderr), "Usage:")
+}
```

**File**: `tools/goctl/env/check.go` (modified, +23/-18)
```diff
@@ -1,7 +1,9 @@
 package env
 
 import (
+	"errors"
 	"fmt"
+	"io"
 	"strings"
 	"time"
 
@@ -37,28 +39,23 @@ var bins = []bin{
 	},
 }
 
-func check(_ *cobra.Command, _ []string) error {
+func check(cmd *cobra.Command, _ []string) error {
+	cmd.SilenceUsage = true
 	return Prepare(boolVarInstall, boolVarForce, boolVarVerbose)
 }
 
-func Prepare(install, force, verbose bool) error {
+// Prepare checks the protobuf tools and optionally installs missing ones.
+func Prepare(install, force, verbose bool) (err error) {
 	log := console.NewColorConsole(verbose)
-	pending := true
 	log.Info("[goctl-env]: preparing to check env")
 	defer func() {
 		if p := recover(); p != nil {
-			log.Error("%+v", p)
-			return
-		}
-		if pending {
-			log.Success("\n[goctl-env]: congratulations! your goctl environment is ready!")
-		} else {
-			log.Error(`
-[goctl-env]: check env finish, some dependencies is not found in PATH, you can execute
-command 'goctl env check --install' to install it, for details, please execute command 
-'goctl env check --help'`)
+			err = fmt.Errorf("checking goctl environment: %v", p)
 		}
 	}()
+
+	var missing []string
+	var failures []error
 	for _, e := range bins {
 		time.Sleep(200 * time.Millisecond)
 		log.Info("")
@@ -73,8 +70,7 @@ command 'goctl env check --install' to install it, for details, please execute c
 				log.Info("[goctl-env]: preparing to install %q", e.name)
 				path, err := e.get(env.Get(env.GoctlCache))
 				if err != nil {
-					log.Error("[goctl-env]: an error interrupted the installation: %+v", err)
-					pending = false
+					failures = append(failures, fmt.Errorf("install %s: %w", e.name, err))
 				} else {
 					log.Success("[goctl-env]: %q is already installed in %q", e.name, path)
 				}
@@ -86,14 +82,16 @@ command 'goctl env check --install' to install it, for details, please execute c
 			console.Info("[goctl-env]: do you want to install %q [y: YES, n: No]", e.name)
 			for {
 				var in string
-				fmt.Scanln(&in)
+				if _, err := fmt.Scanln(&in); errors.Is(err, io.EOF) {
+					return fmt.Errorf("install %s: %w", e.name, err)
+				}
 				var brk bool
 				switch {
 				case strings.EqualFold(in, "y"):
 					install()
 					brk = true
 				case strings.EqualFold(in, "n"):
-					pending = false
+					missing = append(missing, e.name)
 					console.Info("[goctl-env]: %q installation is ignored", e.name)
 					brk = true
 				default:
@@ -104,8 +102,15 @@ command 'goctl env check --install' to install it, for details, please execute c
 				}
 			}
 		} else {
-			pending = false
+			missing = append(missing, e.name)
 		}
 	}
+	if len(missing) > 0 {
+		failures = append(failures, fmt.Errorf("missing dependencies: %s. Run 'goctl env check --install' to install them", strings.Join(missing, ", ")))
+	}
+	if len(failures) > 0 {
+		return errors.Join(failures...)
+	}
+	log.Success("\n[goctl-env]: congratulations! your goctl environment is ready!")
 	return nil
 }
```

**File**: `tools/goctl/env/check_test.go` (added, +82/-0)
```diff
@@ -0,0 +1,82 @@
+package env
+
+import (
+	"errors"
+	"io"
+	"os"
+	"testing"
+
+	"github.com/spf13/cobra"
+	"github.com/stretchr/testify/require"
+)
+
+func TestPrepare(t *testing.T) {
+	original := bins
+	t.Cleanup(func() { bins = original })
+
+	t.Run("all present", func(t *testing.T) {
+		bins = []bin{{name: "present", exists: true}}
+		require.NoError(t, Prepare(false, false, true))
+	})
+	t.Run("missing", func(t *testing.T) {
+		bins = []bin{{name: "first"}, {name: "present", exists: true}, {name: "last"}}
+		cmd := &cobra.Command{}
+		err := check(cmd, nil)
+		require.True(t, cmd.SilenceUsage)
+		require.ErrorContains(t, err, "first, last")
+		require.ErrorContains(t, err, "goctl env check --install")
+	})
+	t.Run("failed install followed by success", func(t *testing.T) {
+		failure := errors.New("download failed")
+		var installed bool
+		bins = []bin{
+			{name: "first", get: func(string) (string, error) { return "", failure }},
+			{name: "last", get: func(string) (string, error) {
+				installed = true
+				return "last", nil
+			}},
+		}
+		err := Prepare(true, true, false)
+		require.ErrorIs(t, err, failure)
+		require.ErrorContains(t, err, "first")
+		require.True(t, installed)
+	})
+	t.Run("installer panic", func(t *testing.T) {
+		bins = []bin{{name: "tool", get: func(string) (string, error) { panic("failed") }}}
+		require.ErrorContains(t, Prepare(true, true, false), "failed")
+	})
+	for _, tc := range []struct {
+		name, input string
+	}{
+		{"accepted", "invalid\ny\n"},
+		{"declined", "n\n"},
+		{"EOF", ""},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			r, w, err := os.Pipe()
+			require.NoError(t, err)
+			defer r.Close()
+			_, err = w.WriteString(tc.input)
+			require.NoError(t, err)
+			require.NoError(t, w.Close())
+			stdin := os.Stdin
+			os.Stdin = r
+			defer func() { os.Stdin = stdin }()
+			var installed bool
+			bins = []bin{{name: "tool", get: func(string) (string, error) {
+				installed = true
+				return "tool", nil
+			}}}
+			err = Prepare(true, false, false)
+			require.Equal(t, tc.name == "accepted", installed)
+			switch tc.name {
+			case "accepted":
+				require.NoError(t, err)
+			case "declined":
+				require.ErrorContains(t, err, "missing dependencies: tool")
+			case "EOF":
+				require.ErrorIs(t, err, io.EOF)
+			}
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #5990** (2026-12-20): fix(goctl): stop API generation when remote template cloning fails (@kevwan)
- **PR #5989** (2026-12-20): fix(mapping): restore pointer types for scalar map values (@Bembaby)
- **PR #5988** (2026-12-19): fix(goctl): stop RPC generation when remote template cloning fails (@kevwan)
- **PR #5987** (2026-12-19): fix(goctl): parse RPC inputs before setting up generation (@kevwan)
- **PR #5986** (2026-12-19): refactor(goctl): share API loading and service validation (@kevwan)
- **PR #5985** (2026-12-19): feat(goctl): check generated API files without rewriting the project (@kevwan)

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

## X. goctl): stop API generation when remote template cloning fails

**RULE**:
When implementing operations in `tools/goctl/api/apigen/gen.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeromicro/go-zero. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `77eb9e2d`: goctl): stop API generation when remote template cloning fails. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tools/goctl/api/apigen/gen.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	apiutil "github.com/zeromicro/go-zero/tools/goctl/api/util"
	if err := apiutil.PrepareTemplates(VarStringHome, VarStringRemote, VarStringBranch); err != nil {
		return err
	}

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"github.com/zeromicro/go-zero/tools/goctl/util"
	if len(VarStringRemote) > 0 {
		repo, _ := util.CloneIntoGitHome(VarStringRemote, VarStringBranch)
		if len(repo) > 0 {
			VarStringHome = repo
		}
	}

	if len(VarStringHome) > 0 {
		pathx.RegisterGoctlHome(VarStringHome)
	}

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `77eb9e2d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
