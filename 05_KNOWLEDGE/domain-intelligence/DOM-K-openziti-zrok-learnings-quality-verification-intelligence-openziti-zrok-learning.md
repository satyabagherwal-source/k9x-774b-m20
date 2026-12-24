# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: openziti-zrok-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "openziti-zrok-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T00:11:58.173Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-openziti-zrok-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [openziti-zrok-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T00:11:58.173Z`  
> **Learning ID**: `LEARN-EVO-openziti-zrok-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from openziti-zrok-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/openziti-zrok-learnings.md`  
> **Source**: github ([https://github.com/openziti/zrok](https://github.com/openziti/zrok))  
> **Source Version**: `0cd93b9d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T00:11:46.991Z  
> **Learning ID**: `learn-github-openziti-zrok`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): openziti/zrok

> **Canonical Artifact**: `07_PROJECT_LEARNING/openziti-zrok-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/openziti/zrok](https://github.com/openziti/zrok))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T00:11:46.985Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `openziti/zrok`
- **Description**: Secure internet sharing made simple.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 4868 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agent/publicWorker.go`
```
package agent

import (
	"context"
	"errors"
	"fmt"
	"slices"
	"strings"

	"github.com/michaelquigley/df/dl"
	"github.com/openziti/zrok/v2/agent/proctree"
	"github.com/openziti/zrok/v2/cmd/zrok2/subordinate"
	"github.com/openziti/zrok/v2/sdk/golang/sdk"
)

// publicCreateError distinguishes a refused create from a later backend or cleanup failure.
type publicCreateError struct{ cause error }

func (e *publicCreateError) Error() string { return e.cause.Error() }
func (e *publicCreateError) Unwrap() error { return e.cause }

func (a *Agent) launchPublic(op *operation, attempt *startAttempt, req *SharePublicRequest) (*share, error) {
	prepared, err := a.preparePublicRequest(req)
	if err != nil {
		return nil, err
	}
	if err := errors.Join(attempt.ctx.Err(), attempt.caller.Err()); err != nil {
		return nil, err
	}
	// once dispatched, let the bounded request settle even if the caller or agent stops.
	// a returned token must enter the registered operation before any cancellation is handled.
	ctx, cancel := context.WithTimeout(context.Background(), a.options.create)
	created, err := a.deps.createPublic(ctx, prepared)
	cancel()
	if err != nil {
		return nil, &publicCreateError{cause: err}
	}
	if created == nil || strings.TrimSpace(created.Token) == "" {
		return nil, errors.New("controller returned a public share without a token")
	}
	var names []NameSelection
	for _, selection := range prepared.NameSelections {
		names = append(names, NameSelection{NamespaceToken: selection.NamespaceToken, Name: selection.Name})
	}
	shr := &share{token: created.Token, frontendEndpoints: slices.Clone(created.FrontendEndpoints),
		shareMode: sdk.PublicShareMode, backendMode: prepared.BackendMode, target: prepared.Target,
		nameSelections: names, insecure: req.Insecure,
		oauthProvider: prepared.OauthProvider, oauthEmailAddressPatterns: prepared.OauthEmailAddressPatterns,
		closed: req.Closed, accessGrants: prepared.AccessGrants}
	a.mu.Lock()
	op.shr = shr
	stopping := op.stop || op.released || a.stopping
	a.mu.Unlock()
	if err := errors.Join(attempt.ctx.Err(), attempt.caller.Err()); err != nil {
		return shr, err
	}
	if stopping {
		return shr, errors.New("public share stopped during creation")
	}
	boot := &legacyBoot{shr: shr}
	handler := NewPublicWorkerBootHandler(shr, &boot.err)
	sub := subordinate.NewMessageHandler()
	sub.BootHandler = func(kind string, msg subordinate.Message) {
		boot.mu.Lock()
		defer boot.mu.Unlock()
		handler.HandleBoot(kind, msg)
	}
	sub.MalformedHandler = handler.HandleMalformed
	sub.MessageHandler = func(msg subordinate.Message) { dl.Info(msg) }
	command := NewSharePublicCommand().ShareToken(shr.token).BackendMode(string(prepared.BackendMode)).Insecure(req.Insecure).Target(prepared.Target).Build()
	startup, stop := context.WithTimeout(attempt.ctx, a.options.startup)
	defer stop()
	child, err := a.deps.startPublic(proctree.ControlledOptions{
		Stdout: sub.Tail, StdoutClosed: sub.Close,
		Stderr: func(data []byte) { dl.Infof("public worker stderr: '%s'", data) },
	}, command...)
	if err != nil {
		return shr, err
	}
	a.mu.Lock()
	op.child = child
	a.mu.Unlock()
	select {
	case <-sub.BootComplete:
		_, _, err := boot.snapshot()
		select {
		case <-child.Done():
			err = errors.Join(err, errors.New("public worker exited during startup"), proctree.WaitChild(child))
		default:
		}
		return shr, err
	case <-child.Done():
		return shr, fmt.Errorf("public worker exited before startup completed: %w", errors.Join(proctree.WaitChild(child), errors.New("worker is not running")))
	case <-startup.Done():
		return shr, startup.Err()
	}
}

```

### Core Architecture Module: `canary/looper.go`
```
package canary

import (
	"time"

	"github.com/michaelquigley/df/dl"
	"github.com/openziti/zrok/v2/util"
)

type LooperOptions struct {
	Iterations     uint
	StatusInterval uint
	Timeout        time.Duration
	MinPayload     uint64
	MaxPayload     uint64
	MinDwell       time.Duration
	MaxDwell       time.Duration
	MinPacing      time.Duration
	MaxPacing      time.Duration
	BatchSize      uint
	MinBatchPacing time.Duration
	MaxBatchPacing time.Duration
	TargetName     string
	BindAddress    string
	FrontendScheme string
	FrontendPort   uint16
	SnapshotQueue  chan *Snapshot
}

type LooperResults struct {
	StartTime  time.Time
	StopTime   time.Time
	Loops      uint
	Errors     uint
	Mismatches uint
	Bytes      uint64
}

func ReportLooperResults(results []*LooperResults) {
	totalBytes := uint64(0)
	totalXferRate := uint64(0)
	totalErrors := uint(0)
	totalMismatches := uint(0)
	totalLoops := uint(0)
	for i, result := range results {
		totalBytes += result.Bytes
		deltaSeconds := result.StopTime.Sub(result.StartTime).Seconds()
		xferRate := uint64(float64(result.Bytes) / deltaSeconds)
		totalXferRate += xferRate
		totalErrors += result.Errors
		totalMismatches += result.Mismatches
		totalLoops += result.Loops
		dl.Infof("looper #%d: %d loops, %v, %d errors, %d mismatches, %s/sec", i, result.Loops, util.BytesToSize(int64(result.Bytes)), result.Errors, result.Mismatches, util.BytesToSize(int64(xferRate)))
	}
	dl.Infof("total: %d loops, %v, %d errors, %d mismatches, %s/sec", totalLoops, util.BytesToSize(int64(totalBytes)), totalErrors, totalMismatches, util.BytesToSize(int64(totalXferRate)))
}

```

### Core Architecture Module: `canary/privateHttpLooper.go`
```
package canary

import (
	"bytes"
	"context"
	cryptorand "crypto/rand"
	"encoding/base64"
	"io"
	"math/rand"
	"net"
	"net/http"
	"time"

	"github.com/michaelquigley/df/dl"
	"github.com/openziti/sdk-golang/ziti"
	"github.com/openziti/sdk-golang/ziti/edge"
	"github.com/openziti/zrok/v2/environment/env_core"
	"github.com/openziti/zrok/v2/sdk/golang/sdk"
	"github.com/pkg/errors"
)

type PrivateHttpLooper struct {
	id          uint
	target      string
	bindAddress string
	acc         *sdk.Access
	opt         *LooperOptions
	root        env_core.Root
	shr         *sdk.Share
	listener    edge.Listener
	abort       bool
	done        chan struct{}
	results     *LooperResults
}

func NewPrivateHttpLooper(id uint, opt *LooperOptions, root env_core.Root) *PrivateHttpLooper {
	return &PrivateHttpLooper{
		id:      id,
		opt:     opt,
		root:    root,
		done:    make(chan struct{}),
		results: &LooperResults{},
	}
}

func (l *PrivateHttpLooper) Run() {
	defer close(l.done)
	defer dl.Infof("#%d stopping", l.id)
	defer l.shutdown()
	dl.Infof("#%d starting", l.id)

	if err := l.startup(); err != nil {
		dl.Fatalf("#%d error starting: %v", l.id, err)
	}

	if err := l.bind(); err != nil {
		dl.Fatalf("#%d error binding: %v", l.id, err)
	}

	l.dwell()

	l.iterate()

	dl.Infof("#%d completed", l.id)
}

func (l *PrivateHttpLooper) Abort() {
	l.abort = true
}

func (l *PrivateHttpLooper) Done() <-chan struct{} {
	return l.done
}

func (l *PrivateHttpLooper) Results() *LooperResults {
	return l.results
}

func (l *PrivateHttpLooper) startup() error {
	target := "canary.PrivateHttpLooper"
	if l.opt.TargetName != "" {
		target = l.opt.TargetName
	}

	snapshotCreateShare := NewSnapshot("create-share", l.id, 0)
	shr, err := sdk.CreateShare(l.root, &sdk.ShareRequest{
		ShareMode:      sdk.PrivateShareMode,
		BackendMode:    sdk.ProxyBackendMode,
		Target:         target,
		PermissionMode: sdk.ClosedPermissionMode,
	})
	snapshotCreateShare.Complete()
	if err != nil {
		snapshotCreateShare.Failure(err).Send(l.opt.SnapshotQueue)
		return err
	}
	snapshotCreateShare.Success().Send(l.opt.SnapshotQueue)
	l.shr = shr

	bindAddress := ""
	if l.opt.BindAddress != "" {
		bindAddress = l.opt.BindAddress
	}
	snapshotCreateAccess := NewSnapshot("create-access", l.id, 0)
	acc, err := sdk.CreateAccess(l.root, &sdk.AccessRequest{
		ShareToken:  shr.Token,
		BindAddress: bindAddress,
	})
	snapshotCreateAccess.Complete()
	if err != nil {
		snapshotCreateAccess.Failure(err).Send(l.opt.SnapshotQueue)
		return err
	}
	snapshotCreateAccess.Success().Send(l.opt.SnapshotQueue)
	l.acc = acc

	dl.Infof("#%d allocated share '%v', allocated frontend '%v'", l.id, shr.Token, acc.Token)

	return nil
}

func (l *PrivateHttpLooper) bind() error {
	zif, err := l.root.ZitiIdentityNamed(l.root.EnvironmentIdentityName())
	if err != nil {
		return errors.Wrapf(err, "#%d error getting identity", l.id)
	}
	zcfg, err := ziti.NewConfigFromFile(zif)
	if err != nil {
		return errors.Wrapf(err, "#%d error loading ziti config", l.id)
	}
	options := ziti.ListenOptions{
		ConnectTimeout:               5 * time.Minute,
		WaitForNEstablishedListeners: 1,
	}
	zctx, err := ziti.NewContext(zcfg)
	if err != nil {
		return errors.Wrapf(err, "#%d error creating ziti context", l.id)
	}

	snapshotListen := NewSnapshot("listen", l.id, 0)
	if l.listener, err = zctx.ListenWithOptions(l.shr.Token, &options); err != nil {
		snapshotListen.Complete().Failure(err).Send(l.opt.SnapshotQueue)
		return errors.Wrapf(err, "#%d error binding listener", l.id)
	}
	snapshotListen.Complete().Success().Send(l.opt.SnapshotQueue)

	go func() {
		if err := http.Serve(l.listener, l); err != nil {
			dl.Errorf("#%d error in http listener: %v", l.id, err)
		}
	}()

	return nil
}

func (l *PrivateHttpLooper) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	buf := new(bytes.Buffer)
	io.Copy(buf, r.Body)
	w.Write(buf.Bytes())
}

func (l *PrivateHttpLooper) dwell() {
	dwell := l.opt.MinDwell.Milliseconds()
	dwelta := l.opt.MaxDwell.Milliseconds() - l.opt.MinDwell.Milliseconds()
	if dwelta > 0 {
		dwell = int64(rand.Intn(int(dwelta)) + int(l.opt.MinDwell.Milliseconds()))
	}
	time.Sleep(time.Duration(dwell) * time.Millisecond)
}

type connDialer struct {
	c net.Conn
}

func (cd connDialer) Dial(_ context.Context, network, addr string) (net.Conn, error) {
	return cd.c, nil
}

func (l *PrivateHttpLooper) iterate() {
	l.results.StartTime = time.Now()
	defer func() { l.results.StopTime = time.Now() }()

	for i := uint(0); i < l.opt.Iterations && !l.abort; i++ {
		if i > 0 && l.opt.BatchSize > 0 && i%l.opt.BatchSize == 0 {
			batchPacingMs := l.opt.MaxBatchPacing.Milliseconds()
			batchPacingDelta := l.opt.MaxBatchPacing.Milliseconds() - l.opt.MinBatchPacing.Milliseconds()
			if batchPacingDelta > 0 {
				batchPacingMs = (rand.Int63() % batchPacingDelta) + l.opt.MinBatchPacing.Milliseconds()
			}
			dl.Debugf("sleeping %d ms for batch pacing", batchPacingMs)
			time.Sleep(time.Duration(batchPacingMs) * time.Millisecond)
		}

		snapshot := NewSnapshot("private-proxy", l.id, uint64(i))

		if i > 0 && i%l.opt.StatusInterval == 0 {
			dl.Infof("#%d: iteration %d", l.id, i)
		}

		conn, err := sdk.NewDialer(l.shr.Token, l.root)
		if err != nil {
			dl.Errorf("#%d: error dialing: %v", l.id, err)
			l.results.Errors++
			time.Sleep(1 * time.Second)
			continue
		}

		payloadSize := l.opt.MaxPayload
		payloadRange := l.opt.MaxPayload - l.opt.MinPayload
		if payloadRange > 0 {
			payloadSize = (rand.Uint64() % payloadRange) + l.opt.MinPayload
		}
		outPayload := make([]byte, payloadSize)
		cryptorand.Read(outPayload)
		outBase64 := base64.StdEncoding.EncodeToString(outPayload)
		snapshot.Size = uint64(len(outBase64))

		if req, err := http.NewRequest("POST", "http://"+l.shr.Token, bytes.NewBufferString(outBase64)); err == nil {
			client := &http.Client{Timeout: l.opt.Timeout, Transport: &http.Transport{DialContext: connDialer{conn}.Dial}}
			if resp, err := client.Do(req); err == nil {
				if resp.StatusCode != 200 {
					dl.Errorf("#%d: unexpected status code: %v", l.id, resp.StatusCode)
					l.results.Errors++
				}
				inPayload := new(bytes.Buffer)
				io.Copy(inPayload, resp.Body)
				inBase64 := inPayload.String()
				if inBase64 != outBase64 {
					dl.Errorf("#%d: payload mismatch", l.id)
					l.results.Mismatches++

					snapshot.Complete().Failure(err)
				} else {
					l.results.Bytes += uint64(len(outBase64))
					dl.Debugf("#%d: payload match", l.id)

					snapshot.Complete().Success()
				}
			} else {
				dl.Errorf("#%d: error: %v", l.id, err)
				l.results.Errors++
			}
		} else {
			dl.Errorf("#%d: error creating request: %v", l.id, err)
			l.results.Errors++
		}

		snapshot.Send(l.opt.SnapshotQueue)

		if err := conn.Close(); err != nil {
			dl.Errorf("#%d: error closing connection: %v", l.id, err)
		}

		pacingMs := l.opt.MaxPacing.Milliseconds()
		pacingDelta := l.opt.MaxPacing.Milliseconds() - l.opt.MinPacing.Milliseconds()
		if pacingDelta > 0 {
			pacingMs = (rand.Int63() % pacingDelta) + l.opt.MinPacing.Milliseconds()
		}
		time.Sleep(time.Duration(pacingMs) * time.Millisecond)

		l.results.Loops++
	}
}

func (l *PrivateHttpLooper) shutdown() {
	if l.listener != nil {
		if err := l.listener.Close(); err != nil {
			dl.Errorf("#%d error closing listener: %v", l.id, err)
		}
	}

	if err := sdk.DeleteAccess(l.root, l.acc); err != nil {
		dl.Errorf("#%d error deleting access '%v': %v", l.id, l.acc.Token, err)
	}

	if err := sdk.DeleteShare(l.root, l.shr); err != nil {
		dl.Errorf("#%d error deleting share '%v': %v", l.id, l.shr.Token, err)
	}
}

```

### Core Architecture Module: `canary/publicHttpLooper.go`
```
package canary

import (
	"bytes"
	cryptorand "crypto/rand"
	"encoding/base64"
	"fmt"
	"io"
	"math/rand"
	"net/http"
	"strings"
	"time"

	"github.com/michaelquigley/df/dl"
	"github.com/openziti/sdk-golang/ziti"
	"github.com/openziti/sdk-golang/ziti/edge"
	"github.com/openziti/zrok/v2/environment/env_core"
	"github.com/openziti/zrok/v2/sdk/golang/sdk"
	"github.com/pkg/errors"
)

type PublicHttpLooper struct {
	id        uint
	namespace string
	opt       *LooperOptions
	root      env_core.Root
	shr       *sdk.Share
	listener  edge.Listener
	abort     bool
	done      chan struct{}
	results   *LooperResults
}

func NewPublicHttpLooper(id uint, namespace string, opt *LooperOptions, root env_core.Root) *PublicHttpLooper {
	return &PublicHttpLooper{
		id:        id,
		namespace: namespace,
		opt:       opt,
		root:      root,
		done:      make(chan struct{}),
		results:   &LooperResults{},
	}
}

func (l *PublicHttpLooper) Run() {
	defer close(l.done)
	defer dl.Infof("#%d stopping", l.id)
	defer l.shutdown()
	dl.Infof("#%d starting", l.id)

	if err := l.startup(); err != nil {
		dl.Fatalf("#%d error starting: %v", l.id, err)
	}

	if err := l.bind(); err != nil {
		dl.Fatalf("#%d error binding: %v", l.id, err)
	}

	l.dwell()

	l.iterate()

	dl.Infof("#%d completed", l.id)
}

func (l *PublicHttpLooper) Abort() {
	l.abort = true
}

func (l *PublicHttpLooper) Done() <-chan struct{} {
	return l.done
}

func (l *PublicHttpLooper) Results() *LooperResults {
	return l.results
}

func (l *PublicHttpLooper) startup() error {
	target := "canary.PublicHttpLooper"
	if l.opt.TargetName != "" {
		target = l.opt.TargetName
	}

	snapshotCreateShare := NewSnapshot("create-share", l.id, 0)
	shr, err := sdk.CreateShare(l.root, &sdk.ShareRequest{
		ShareMode:      sdk.PublicShareMode,
		BackendMode:    sdk.ProxyBackendMode,
		Target:         target,
		NameSelections: []sdk.NameSelection{{NamespaceToken: l.namespace}},
		PermissionMode: sdk.ClosedPermissionMode,
	})
	snapshotCreateShare.Complete()
	if err != nil {
		snapshotCreateShare.Failure(err).Send(l.opt.SnapshotQueue)
		return err
	}
	snapshotCreateShare.Success().Send(l.opt.SnapshotQueue)
	l.shr = shr

	dl.Infof("#%d allocated share '%v'", l.id, l.shr.Token)

	// The controller returns frontend endpoints as bare name.namespace
	// (e.g., "abc123.public"). Prefix with the URI scheme so HTTP clients
	// can reach the frontend proxy.
	for i, ep := range l.shr.FrontendEndpoints {
		if !strings.Contains(ep, "://") {
			if l.opt.FrontendPort != 0 {
				l.shr.FrontendEndpoints[i] = fmt.Sprintf("%s://%s:%d", l.opt.FrontendScheme, ep, l.opt.FrontendPort)
			} else {
				l.shr.FrontendEndpoints[i] = fmt.Sprintf("%s://%s", l.opt.FrontendScheme, ep)
			}
			dl.Infof("#%d rewrote frontend endpoint: %v", l.id, l.shr.FrontendEndpoints[i])
		}
	}

	return nil
}

func (l *PublicHttpLooper) bind() error {
	zif, err := l.root.ZitiIdentityNamed(l.root.EnvironmentIdentityName())
	if err != nil {
		return errors.Wrapf(err, "#%d error getting identity", l.id)
	}
	zcfg, err := ziti.NewConfigFromFile(zif)
	if err != nil {
		return errors.Wrapf(err, "#%d error loading ziti config", l.id)
	}
	options := ziti.ListenOptions{
		ConnectTimeout:               5 * time.Minute,
		WaitForNEstablishedListeners: 1,
	}
	zctx, err := ziti.NewContext(zcfg)
	if err != nil {
		return errors.Wrapf(err, "#%d error creating ziti context", l.id)
	}

	snapshotListen := NewSnapshot("listen", l.id, 0)
	if l.listener, err = zctx.ListenWithOptions(l.shr.Token, &options); err != nil {
		snapshotListen.Complete().Failure(err).Send(l.opt.SnapshotQueue)
		return errors.Wrapf(err, "#%d error binding listener", l.id)
	}
	snapshotListen.Complete().Success().Send(l.opt.SnapshotQueue)

	go func() {
		if err := http.Serve(l.listener, l); err != nil {
			dl.Errorf("#%d error in http listener: %v", l.id, err)
		}
	}()

	return nil
}

func (l *PublicHttpLooper) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	buf := new(bytes.Buffer)
	io.Copy(buf, r.Body)
	w.Write(buf.Bytes())
}

func (l *PublicHttpLooper) dwell() {
	dwell := l.opt.MinDwell.Milliseconds()
	dwelta := l.opt.MaxDwell.Milliseconds() - l.opt.MinDwell.Milliseconds()
	if dwelta > 0 {
		dwell = int64(rand.Intn(int(dwelta)) + int(l.opt.MinDwell.Milliseconds()))
	}
	time.Sleep(time.Duration(dwell) * time.Millisecond)
}

func (l *PublicHttpLooper) iterate() {
	l.results.StartTime = time.Now()
	defer func() { l.results.StopTime = time.Now() }()

	for i := uint(0); i < l.opt.Iterations && !l.abort; i++ {
		if i > 0 && l.opt.BatchSize > 0 && i%l.opt.BatchSize == 0 {
			batchPacingMs := l.opt.MaxBatchPacing.Milliseconds()
			batchPacingDelta := l.opt.MaxBatchPacing.Milliseconds() - l.opt.MinBatchPacing.Milliseconds()
			if batchPacingDelta > 0 {
				batchPacingMs = (rand.Int63() % batchPacingDelta) + l.opt.MinBatchPacing.Milliseconds()
			}
			dl.Debugf("sleeping %d ms for batch pacing", batchPacingMs)
			time.Sleep(time.Duration(batchPacingMs) * time.Millisecond)
		}

		snapshot := NewSnapshot("public-proxy", l.id, uint64(i))

		if i > 0 && i%l.opt.StatusInterval == 0 {
			dl.Infof("#%d: iteration %d", l.id, i)
		}

		payloadSize := l.opt.MaxPayload
		payloadRange := l.opt.MaxPayload - l.opt.MinPayload
		if payloadRange > 0 {
			payloadSize = (rand.Uint64() % payloadRange) + l.opt.MinPayload
		}
		outPayload := make([]byte, payloadSize)
		cryptorand.Read(outPayload)
		outBase64 := base64.StdEncoding.EncodeToString(outPayload)
		snapshot.Size = uint64(len(outBase64))

		if req, err := http.NewRequest("POST", l.shr.FrontendEndpoints[0], bytes.NewBufferString(outBase64)); err == nil {
			client := &http.Client{Timeout: l.opt.Timeout}
			if resp, err := client.Do(req); err == nil {
				if resp.StatusCode != 200 {
					dl.Errorf("#%d: unexpected status code: %v", l.id, resp.StatusCode)
					l.results.Errors++
				}
				inPayload := new(bytes.Buffer)
				io.Copy(inPayload, resp.Body)
				inBase64 := inPayload.String()
				if inBase64 != outBase64 {
					dl.Errorf("#%d: payload mismatch", l.id)
					l.results.Mismatches++

					snapshot.Complete().Failure(err)
				} else {
					l.results.Bytes += uint64(len(outBase64))
					dl.Debugf("#%d: payload match", l.id)

					snapshot.Complete().Success()
				}
			} else {
				dl.Errorf("#%d: error: %v", l.id, err)
				l.results.Errors++
			}
		} else {
			dl.Errorf("#%d: error creating request: %v", l.id, err)
			l.results.Errors++
		}

		snapshot.Send(l.opt.SnapshotQueue)

		pacingMs := l.opt.MaxPacing.Milliseconds()
		pacingDelta := l.opt.MaxPacing.Milliseconds() - l.opt.MinPacing.Milliseconds()
		if pacingDelta > 0 {
			pacingMs = (rand.Int63() % pacingDelta) + l.opt.MinPacing.Milliseconds()
		}
		time.Sleep(time.Duration(pacingMs) * time.Millisecond)

		l.results.Loops++
	}
}

func (l *PublicHttpLooper) shutdown() {
	if l.listener != nil {
		if err := l.listener.Close(); err != nil {
			dl.Errorf("#%d error closing listener: %v", l.id, err)
		}
	}

	if err := sdk.DeleteShare(l.root, l.shr); err != nil {
		dl.Errorf("#%d error deleting share '%v': %v", l.id, l.shr.Token, err)
	}
}

```

### Core Architecture Module: `cmd/zrok2/subordinate/worker.go`
```
package subordinate

import (
	"context"
	"fmt"
	"io"
	"os"
	"os/signal"
	"sync"
	"syscall"
)

// WorkerContext registers both terminal signals and parent-pipe EOF before the caller constructs a backend.
// input must be a closeable pipe: cleanup closes the control reader and joins the watcher when the backend returns first.
func WorkerContext(parent context.Context, input io.ReadCloser) (context.Context, func(), error) {
	control, err := workerInput(input)
	if err != nil {
		return nil, nil, fmt.Errorf("unable to prepare worker control input: %w", err)
	}
	ctx, stop := signal.NotifyContext(parent, os.Interrupt, syscall.SIGTERM)
	done := make(chan struct{})
	go func() {
		defer close(done)
		_, _ = io.Copy(io.Discard, control)
		stop()
	}()
	var once sync.Once
	return ctx, func() { once.Do(func() { stop(); _ = control.Close(); <-done }) }, nil
}

```

### Core Architecture Module: `cmd/zrok2/subordinate/workerInput_posix.go`
```
//go:build !windows

package subordinate

import (
	"io"
	"os"
	"time"

	"golang.org/x/sys/unix"
)

// inherited stdin may be a blocking descriptor. a pollable duplicate lets Close interrupt its watcher.
func workerInput(input io.ReadCloser) (io.ReadCloser, error) {
	file, ok := input.(*os.File)
	if !ok || file.SetReadDeadline(time.Time{}) == nil {
		return input, nil
	}
	conn, err := file.SyscallConn()
	if err != nil {
		return nil, err
	}
	var fd int
	var duplicateErr error
	if err := conn.Control(func(handle uintptr) { fd, duplicateErr = unix.FcntlInt(handle, unix.F_DUPFD_CLOEXEC, 0) }); err != nil {
		return nil, err
	}
	if duplicateErr != nil {
		return nil, duplicateErr
	}
	if err := unix.SetNonblock(fd, true); err != nil {
		_ = unix.Close(fd)
		return nil, err
	}
	return os.NewFile(uintptr(fd), "worker control input"), nil
}

```

### Core Architecture Module: `cmd/zrok2/subordinate/workerInput_windows.go`
```
//go:build windows

package subordinate

import "io"

func workerInput(input io.ReadCloser) (io.ReadCloser, error) { return input, nil }

```

### Core Architecture Module: `cmd/zrok2/util.go`
```
package main

import (
	"fmt"
	"os"
	"strings"

	"github.com/go-openapi/runtime"
	httptransport "github.com/go-openapi/runtime/client"
	"github.com/openziti/zrok/v2/agent/agentClient"
	"github.com/openziti/zrok/v2/environment"
	"github.com/openziti/zrok/v2/environment/env_core"
	"github.com/openziti/zrok/v2/internal/sharepublic"
	"github.com/openziti/zrok/v2/tui"
	"github.com/pkg/errors"
)

func mustGetAdminAuth() runtime.ClientAuthInfoWriter {
	auth, err := getAdminAuth()
	if err != nil {
		panic(err.Error())
	}
	return auth
}

func getAdminAuth() (runtime.ClientAuthInfoWriter, error) {
	adminToken := os.Getenv("ZROK2_ADMIN_TOKEN")
	if adminToken == "" {
		return nil, newPermanentError("please set ZROK2_ADMIN_TOKEN to a valid admin token for your zrok instance")
	}
	return httptransport.APIKeyAuth("X-TOKEN", "header", adminToken), nil
}

func mustGetEnvironmentAuth() (env_core.Root, runtime.ClientAuthInfoWriter) {
	env, err := environment.LoadRoot()
	if err != nil {
		panic(err)
	}
	if !env.IsEnabled() {
		panic("environment is not enabled; run 'zrok2 enable' first")
	}
	auth := httptransport.APIKeyAuth("X-TOKEN", "header", env.Environment().AccountToken)
	return env, auth
}

// getEnvironmentAuthOptional returns environment and auth from either local environment or provided account token (for
// non-enabled shells).
func getEnvironmentAuthOptional(accountToken string) (env_core.Root, runtime.ClientAuthInfoWriter, error) {
	env, err := environment.LoadRoot()

	if err == nil && env.IsEnabled() && accountToken != "" {
		return nil, nil, fmt.Errorf("cannot use --account-token when an enabled environment exists")
	}

	var token string
	if err == nil && env != nil && env.IsEnabled() {
		token = env.Environment().AccountToken
	} else if accountToken != "" {
		token = accountToken
	} else {
		return nil, nil, fmt.Errorf("no local environemnt found and no --acount-token provider; either enable an environ")
	}

	auth := httptransport.APIKeyAuth("X-TOKEN", "header", token)
	return env, auth, nil
}

func parseUrl(in string) (string, error) {
	return sharepublic.ParseURL(in)
}

// detectAndRouteToAgent handles the common pattern of checking if the agent is running
// and routing to either agent or local execution paths. This eliminates duplicate code
// found in sharePrivate, sharePublic, and accessPrivate commands.
func detectAndRouteToAgent(
	subordinate, forceLocal, forceAgent bool,
	root env_core.Root,
	localFn func(),
	agentFn func(),
) {
	// if running in subordinate mode or forced local, always use local
	if subordinate || forceLocal {
		localFn()
		return
	}

	// determine if agent is running
	agent := forceAgent
	if !forceAgent {
		var err error
		agent, err = agentClient.IsAgentRunning(root)
		if err != nil {
			tui.Error("error checking if agent is running", err)
		}
	}

	// route to appropriate handler
	if agent {
		agentFn()
	} else {
		localFn()
	}
}

// backendModeConfig holds the configuration for validating and processing backend modes
type backendModeConfig struct {
	expectsTarget bool
	parseTarget   func(string) (string, error)
	forceHeadless bool
}

// validateBackendMode validates the backend mode and processes the target argument.
// This eliminates the duplicate switch statements found across share commands.
// Returns the processed target string and whether headless mode should be forced.
// Set allowedModes to nil to allow all backend modes, or provide a list to restrict.
func validateBackendMode(mode string, args []string, allowedModes []string) (target string, forceHeadless bool, err error) {
	configs := map[string]backendModeConfig{
		"proxy": {
			expectsTarget: true,
			parseTarget:   parseUrl,
			forceHeadless: false,
		},
		"web": {
			expectsTarget: true,
			parseTarget:   func(s string) (string, error) { return s, nil },
			forceHeadless: false,
		},
		"tcpTunnel": {
			expectsTarget: true,
			parseTarget:   func(s string) (string, error) { return s, nil },
			forceHeadless: false,
		},
		"udpTunnel": {
			expectsTarget: true,
			parseTarget:   func(s string) (string, error) { return s, nil },
			forceHeadless: false,
		},
		"caddy": {
			expectsTarget: true,
			parseTarget:   func(s string) (string, error) { return s, nil },
			forceHeadless: true,
		},
		"drive": {
			expectsTarget: true,
			parseTarget:   func(s string) (string, error) { return s, nil },
			forceHeadless: false,
		},
		"socks": {
			expectsTarget: false,
			parseTarget:   nil,
			forceHeadless: false,
		},
	}

	// check if mode is allowed
	if allowedModes != nil {
		allowed := false
		for _, m := range allowedModes {
			if m == mode {
				allowed = true
				break
			}
		}
		if !allowed {
			return "", false, fmt.Errorf("invalid backend mode '%v'; expected {%s}", mode, strings.Join(allowedModes, ", "))
		}
	}

	config, ok := configs[mode]
	if !ok {
		// build list of valid modes - either from allowedModes or all available
		validModes := allowedModes
		if validModes == nil {
			validModes = make([]string, 0, len(configs))
			for k := range configs {
				validModes = append(validModes, k)
			}
		}
		return "", false, fmt.Errorf("invalid backend mode '%v'; expected {%s}", mode, strings.Join(validModes, ", "))
	}

	// handle special cases
	switch mode {
	case "socks":
		// socks doesn't expect arguments
		if len(args) != 0 {
			return "", false, errors.New("the 'socks' backend mode does not expect a <target>")
		}
		return "socks", config.forceHeadless, nil

	default:
		// standard modes that expect exactly one target
		if config.expectsTarget {
			if len(args) != 1 {
				return "", false, fmt.Errorf("the '%s' backend mode expects a <target>", mode)
			}

			target, err = config.parseTarget(args[0])
			if err != nil {
				if mode == "proxy" {
					return "", false, errors.Wrap(err, "invalid target endpoint URL")
				}
				return "", false, errors.Wrapf(err, "invalid target for backend mode '%s'", mode)
			}
			return target, config.forceHeadless, nil
		}
	}

	return "", false, fmt.Errorf("unexpected backend mode configuration for '%s'", mode)
}

func (cmd *agentStatusCommand) wrapString(s string, maxWidth int) string {
	if len(s) <= maxWidth {
		return s
	}

	var result []rune
	line := []rune{}
	words := [][]rune{}
	currentWord := []rune{}

	// split input into words
	for _, r := range s {
		if r == ' ' || r == '\t' || r == '\n' {
			if len(currentWord) > 0 {
				words = append(words, currentWord)
				currentWord = []rune{}
			}
			if r == '\n' {
				// preserve existing newlines
				words = append(words, []rune{r})
			}
		} else {
			currentWord = append(currentWord, r)
		}
	}
	if len(currentWord) > 0 {
		words = append(words, currentWord)
	}

	// wrap words into lines
	for _, word := range words {
		if len(word) == 1 && word[0] == '\n' {
			// handle preserved newlines
			result = append(result, line...)
			result = append(result, '\n')
			line = []rune{}
			continue
		}

		// check if adding this word would exceed the width
		spaceNeeded := 0
		if len(line) > 0 {
			spaceNeeded = 1 // for the space between words
		}

		if len(line)+spaceNeeded+len(word) > maxWidth {
			// word doesn't fit on current line
			if len(line) > 0 {
				// flush current line
				result = append(result, line...)
				result = append(result, '\n')
				line = []rune{}
			}

			// if word itself is longer than maxWidth, break it
			if len(word) > maxWidth {
				for i := 0; i < len(word); {
					end := i + maxWidth
					if end > len(word) {
						end = len(word)
					}
					if i > 0 {
						result = append(result, '\n')
					}
					result = append(result, word[i:end]...)
					i = end
				}
				if len(word) > 0 && len(word)%maxWidth != 0 {
					result = append(result, '\n')
				}
			} else {
				// word fits on new line
				line = append(line, word...)
			}
		} else {
			// word fits on current line
			if len(line) > 0 {
				line = append(line, ' ')
			}
			line = append(line, word...)
		}
	}

	// append any remaining line content
	if len(line) > 0 {
		result = append(result, line...)
	}

	return string(result)
}

```

### Core Architecture Module: `controller/util.go`
```
package controller

import (
	"fmt"
	"net"
	"net/http"
	"strings"
	"unicode"

	errors2 "github.com/go-openapi/errors"
	"github.com/jaevor/go-nanoid"
	"github.com/jmoiron/sqlx"
	"github.com/michaelquigley/df/dl"
	"github.com/openziti/zrok/v2/controller/config"
	"github.com/openziti/zrok/v2/controller/store"
	"github.com/openziti/zrok/v2/rest_model_zrok"
	"github.com/openziti/zrok/v2/util"
	"github.com/pkg/errors"
)

type zrokAuthenticator struct {
	cfg *config.Config
}

func newZrokAuthenticator(cfg *config.Config) *zrokAuthenticator {
	return &zrokAuthenticator{cfg}
}

func (za *zrokAuthenticator) authenticate(token string) (*rest_model_zrok.Principal, error) {
	trx, err := str.Begin()
	if err != nil {
		dl.Errorf("error starting transaction for '%v': %v", token, err)
		return nil, err
	}
	defer func() { _ = trx.Rollback() }()

	if a, err := str.FindAccountWithToken(token, trx); err == nil {
		principal := &rest_model_zrok.Principal{
			ID:        int64(a.Id),
			Token:     a.Token,
			Email:     a.Email,
			Limitless: a.Limitless,
		}
		return principal, nil
	} else {
		// check for admin secret
		if cfg.Admin != nil {
			for _, secret := range cfg.Admin.Secrets {
				if token == secret {
					principal := &rest_model_zrok.Principal{
						ID:    int64(-1),
						Admin: true,
					}
					return principal, nil
				}
			}
		}

		// no match
		dl.Warnf("invalid api key '%v'", token)
		return nil, errors2.New(401, "invalid api key")
	}
}

func createShareToken() (string, error) {
	gen, err := nanoid.CustomASCII("abcdefghijklmnopqrstuvwxyz0123456789", 12)
	if err != nil {
		return "", err
	}
	return gen(), nil
}

func CreateToken() (string, error) {
	gen, err := nanoid.CustomASCII("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789", 12)
	if err != nil {
		return "", err
	}
	return gen(), nil
}

func realRemoteAddress(req *http.Request) string {
	ip, _, err := net.SplitHostPort(req.RemoteAddr)
	if err != nil {
		ip = req.RemoteAddr
	}
	fwdAddress := req.Header.Get("X-Forwarded-For")
	if fwdAddress != "" {
		ip = fwdAddress

		ips := strings.Split(fwdAddress, ", ")
		if len(ips) > 1 {
			ip = ips[0]
		}
	}
	return ip
}

func validatePassword(cfg *config.Config, password string) error {
	if len(password) < 8 {
		return fmt.Errorf("password length: expected (8), got (%d)", len(password))
	}
	if !hasCapital(password) {
		return fmt.Errorf("password requires capital, found none")
	}
	if !hasNumeric(password) {
		return fmt.Errorf("password requires numeric, found none")
	}
	if !strings.ContainsAny(password, "!@#$%^&*()_+-=[]{};':\"\\|,.<>") {
		return fmt.Errorf("password requires special character, found none")
	}
	return nil
}

func hasCapital(check string) bool {
	for _, c := range check {
		if unicode.IsUpper(c) {
			return true
		}
	}
	return false
}

func hasNumeric(check string) bool {
	for _, c := range check {
		if unicode.IsDigit(c) {
			return true
		}
	}
	return false
}

// buildFrontendEndpointsForShare retrieves names for a share and builds frontend endpoints
// from those names. Falls back to the deprecated FrontendEndpoint field if no names are
// mapped (for backwards compatibility).
// buildFrontendEndpointsForShare returns the share's frontend endpoints from its names. a store error is
// returned rather than logged past: on postgresql it has aborted the caller's transaction.
func buildFrontendEndpointsForShare(shareId int, shareToken string, deprecatedEndpoint *string, trx *sqlx.Tx) ([]string, error) {
	// retrieve names for this share using the new mapping table
	shareNames, err := str.FindNamesForShare(shareId, trx)
	if err != nil {
		return nil, errors.Wrapf(err, "error finding names for share '%v'", shareToken)
	}

	// build frontend endpoints from the names
	var frontendEndpoints []string
	for _, sn := range shareNames {
		endpoint := util.NameInNamespace(sn.Name.Name, sn.NamespaceName)
		frontendEndpoints = append(frontendEndpoints, endpoint)
	}

	// fallback to deprecated field if no names are mapped (for backwards compatibility)
	if len(frontendEndpoints) == 0 && deprecatedEndpoint != nil {
		frontendEndpoints = []string{*deprecatedEndpoint}
	}

	return frontendEndpoints, nil
}

// isAccountLimited checks if an account has an active bandwidth limit restriction.
// returns true if the account is currently limited, false otherwise.
func isAccountLimited(accountId int, trx *sqlx.Tx) (bool, error) {
	// check if journal is empty first to avoid unnecessary queries
	jEmpty, err := str.IsBandwidthLimitJournalEmpty(accountId, trx)
	if err != nil {
		return false, err
	}

	// if journal is empty, account is not limited
	if jEmpty {
		return false, nil
	}

	// retrieve the latest journal entry
	je, err := str.FindLatestBandwidthLimitJournal(accountId, trx)
	if err != nil {
		return false, err
	}

	// account is limited if latest entry exists and action is "limit"
	return je != nil && je.Action == store.LimitLimitAction, nil
}

```

### Core Architecture Module: `endpoints/util.go`
```
package endpoints

import (
	"net/url"
	"strings"

	"github.com/michaelquigley/df/dl"
	"github.com/openziti/edge-api/rest_model"
	"github.com/openziti/sdk-golang/ziti"
)

func GetRefreshedService(svcName string, ctx ziti.Context) (*rest_model.ServiceDetail, bool) {
	svc, found := ctx.GetService(svcName)
	if !found {
		svc, err := ctx.RefreshService(svcName)
		if err != nil {
			dl.Errorf("error refreshing service '%v': %v", svcName, err)
			return nil, false
		}
		if svc == nil {
			dl.Errorf("service '%v' not found", svcName)
			return nil, false
		}
		return svc, true
	}
	return svc, found
}

func JoinURLPath(a, b *url.URL) (path, rawpath string) {
	if a.RawPath == "" && b.RawPath == "" {
		return singleJoiningSlash(a.Path, b.Path), ""
	}
	// Same as singleJoiningSlash, but uses EscapedPath to determine
	// whether a slash should be added
	apath := a.EscapedPath()
	bpath := b.EscapedPath()

	aslash := strings.HasSuffix(apath, "/")
	bslash := strings.HasPrefix(bpath, "/")

	switch {
	case aslash && bslash:
		return a.Path + b.Path[1:], apath + bpath[1:]
	case !aslash && !bslash:
		return a.Path + "/" + b.Path, apath + "/" + bpath
	}
	return a.Path + b.Path, apath + bpath
}

func singleJoiningSlash(a, b string) string {
	aslash := strings.HasSuffix(a, "/")
	bslash := strings.HasPrefix(b, "/")
	switch {
	case aslash && bslash:
		return a + b[1:]
	case !aslash && !bslash:
		return a + "/" + b
	}
	return a + b
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1314** (2026-12-23): **v2.0.13**
  *Symptoms*: NOTICE: **Disable `acme_server` in Caddyfile shares**, including on v2.0.12. A remote client can cause excessive CPU use or crash the share. Remove the directive, restart the share and leave it disabled until zrok ships the upstream Caddy fix.  NOTICE: **One request can crash Node.js SDK applications that use the Express adapter with `express.json()` or other `body-parser` middleware.** Run `npm update express body-parser` in your application. Use `npm ls body-parser` to confirm every copy is [patched](https://github.com/advisories/GHSA-27r3-jxmh-p828) to 1.20.9 or later on 1.x or 2.4.0 or later on 2.x.  CHANGE: **Caddyfile shares using `http://` for telemetry can now send credentials in plaintext even with `OTEL_EXPORTER_OTLP_INSECURE=false`.** Before upgrading, use `https://` with a trusted certificate wherever you send credentials. The URL scheme now takes precedence for both traces and metrics. With `http://`, `INSECURE=false` and `OTEL_EXPORTER_OTLP_CERTIFICATE` set, OTLP/HTTP shares fail to start and OTLP/gRPC still uses TLS. gRPC endpoints without a scheme still follow the insecure setting.  CHANGE: **Caddyfile authentication portals need new settings for HTTPS sign-in.** Without them, redirects can use HTTP and provider sign-in can fail. For HTTPS-only shares, put the [`zrok_https` directives](https://github.com/openziti/zrok/blob/main/etc/caddy/README.md#authentication-portals) inside `route` before every `authenticate with` and `authorize with`, then restart the sha

- **Issue #1312** (2026-12-18): **Add the NetFoundry CLA check**
  *Symptoms*: Adds the CLA check from netfoundry/cla. External contributors sign the CLA once, by PR comment. Members and collaborators with write access are exempt.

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

### Incident Patch 1: `5f36a92b` (2026-12-22)
**Commit Message**: stage 8: correct Node namespace lookup and eliminate streaming test timer race

**File**: `docs/journal/2026-12-22.md` (modified, +2/-0)
```diff
@@ -30,3 +30,5 @@
 - Vitest 5's JUnit reporter reports a failed `beforeAll` as a failed testcase named for the suite, and that suite's tests as skipped. Without a controller every integration test is `<skipped/>` and vitest exits 0. `check-results.py` fails both runs.
 - The Node SDK, the Python SDK and the CLI all read the endpoint from `config.json`'s `api_endpoint`. A `config.json` written with another key is ignored. The packed consumer passes the endpoint as `ZROK2_API_ENDPOINT` instead.
 - `TestForwardingChecks/event_incomplete_fails_the_streaming_check_for_that_alone,_over_both_protocols` failed once in a guarded `make test` that overlapped other heavy work. Its HTTP/1.1 streaming check failed with "the first event is 'data: first\n', not 'data: first\n\n'", which is not the reason the control expects. It passed 10 consecutive runs alone, and the full `make test` passed on rerun. It is intermittent, and was not investigated.
+- The intermittent `TestForwardingChecks` failure above is explained and fixed. The streaming check had a timer of its own beside the request's deadline, and the two could end in either order: a read ended by the deadline handed over the partial event before the timer reported it as incomplete. Both orders rejected the event, with different messages, and the fault control accepts only one. The check now reads exactly the first event's bytes with `io.ReadFull` under the request's deadline alone. Running the test alone does not show the race; 32 concurrent processes do.
+- A namespace's token and its name are different things. The compose instance's public namespace has the token `public` and the DNS zone as its name, so the Node suite looks it up by `namespaceToken`. A stand-in controller that answers `public` for both hides a lookup by the wrong field.
```

**File**: `sdk/nodejs/sdk/test/integration/name-lifecycle.test.ts` (modified, +1/-1)
```diff
@@ -30,7 +30,7 @@ describe.skipIf(shouldSkip())("name lifecycle integration", () => {
 
     it("should list namespaces including public", async () => {
         let nss = await listNamespaces(root);
-        let publicNs = nss.find(ns => ns.name === "public");
+        let publicNs = nss.find(ns => ns.namespaceToken === "public");
         expect(publicNs).toBeDefined();
     });
 
```

**File**: `tests/proxy-scenario/forwarding_test.go` (modified, +9/-24)
```diff
@@ -13,7 +13,6 @@ package proxyscenario
 // back fails it. only the client's hop is held to the protocol; the hops behind the frontend are not.
 
 import (
-	"bufio"
 	"context"
 	"crypto/tls"
 	"crypto/x509"
@@ -197,29 +196,15 @@ func (f *forwarding) streaming() (problems, string) {
 	if resp.StatusCode != http.StatusOK {
 		p.add("answered %d, not 200", resp.StatusCode)
 	}
-	// an event ends with a blank line; the first is complete when that line arrives, without waiting for the stream to end
-	var read lockedBuffer
-	first := make(chan string, 1)
-	go func() {
-		r := bufio.NewReader(resp.Body)
-		for {
-			line, err := r.ReadString('\n')
-			_, _ = read.Write([]byte(line))
-			if line == "\n" || err != nil {
-				break
-			}
-		}
-		first <- read.String()
-	}()
-	var after time.Duration
-	select {
-	case event := <-first:
-		after = time.Since(start)
-		if event != firstEvent {
-			p.add("the first event is '%v', not '%v'", escaped(event), escaped(firstEvent))
-		}
-	case <-time.After(time.Until(start.Add(f.wait))):
-		p.add("the first event did not arrive complete within %v while the service held the response open; received '%v'", f.wait, escaped(read.String()))
+	// an event ends with a blank line, which firstEvent includes: exactly its bytes are read, without waiting for the
+	// stream to end, and the request's deadline bounds the read
+	event := make([]byte, len(firstEvent))
+	n, err := io.ReadFull(resp.Body, event)
+	after := time.Since(start)
+	if err != nil {
+		p.add("the first event did not arrive complete within %v while the service held the response open; received '%v': %v", f.wait, escaped(string(event[:n])), err)
+	} else if string(event) != firstEvent {
+		p.add("the first event is '%v', not '%v'", escaped(string(event)), escaped(firstEvent))
 	}
 	f.received(&p, "/events", marker)
 	return p, fmt.Sprintf("%v: the first event arrived complete after %v, while the service still held the response open", how, after.Round(time.Millisecond))
```

---

### Incident Patch 2: `f243d2cb` (2026-12-20)
**Commit Message**: stage 8: prevent integration test output from issuing github actions workflow commands

**File**: `docker/compose/zrok2-instance/dangerous.docker.test.bash` (modified, +51/-12)
```diff
@@ -110,18 +110,57 @@ redact() {
     _redacted="${_text}"
 }
 
-# redact_stream: copies its input with every line redacted and prefixed, so that no line a command prints can act as
-# a workflow command. it fails at the first line it cannot write. under 'redacted --registering', a line that is
-# exactly a mask command registers its value, in this shell, instead of being copied.
+# print_lines <format> <text>: prints text so that no line of it can act as a workflow command. a runner ends a line
+# at a line feed, a carriage return or both, and takes a line beginning '::', after blanks, or holding '##[' anywhere
+# as a command; so the text's line breaks become line feeds, one at its end dropped, its first line is printed with
+# the format, whose one %s is followed by a line break, every further line is prefixed '    | ', and '##[' becomes
+# '##[\', which names no command. the format must begin with a printable character or a line break. it fails at the
+# first line it cannot write.
+print_lines() {
+    local _format="$1" _text="$2" _lines _i _command='##[' _inert='##[\'
+    _text="${_text//"${_command}"/"${_inert}"}"
+    if [[ "${_text}" != *[$'\r\n']* ]]; then
+        # shellcheck disable=SC2059
+        printf "${_format}" "${_text}"
+        return
+    fi
+    _text="${_text//$'\r\n'/$'\n'}"
+    _text="${_text//$'\r'/$'\n'}"
+    mapfile -t _lines <<< "${_text%$'\n'}"
+    # shellcheck disable=SC2059
+    printf "${_format}" "${_lines[0]}" || return
+    for (( _i = 1; _i < ${#_lines[@]}; _i++ )); do
+        printf '    | %s\n' "${_lines[_i]}" || return
+    done
+}
+
+# redact_stream: copies its input with every line redacted and printed by print_lines, prefixed, so that no line a
+# command prints can act as a workflow command, whether it ends at a line feed, a carriage return or neither. it fails
+# at the first line it cannot write. under 'redacted --registering', a line, or a part of one between carriage
+# returns, that is exactly a mask command registers its value, in this shell, instead of being copied.
 redact_stream() {
-    local _line
+    local _line _rest _part _kept
     while IFS= read -r _line || [[ -n "${_line}" ]]; do
-        if (( ${_registering:-0} )) && [[ "${_line}" == ::add-mask::?* ]]; then
-            register_secret "${_line#::add-mask::}"
-            continue
+        _line="${_line%$'\r'}"
+        if (( ${_registering:-0} )) && [[ "${_line}" == *::add-mask::?* ]]; then
+            _rest="${_line}"
+            _kept=()
+            while :; do
+                _part="${_rest%%$'\r'*}"
+                if [[ "${_part}" == ::add-mask::?* ]]; then
+                    register_secret "${_part#::add-mask::}"
+                else
+                    _kept+=("${_part}")
+                fi
+                [[ "${_rest}" == *$'\r'* ]] || break
+                _rest="${_rest#*$'\r'}"
+            done
+            (( ${#_kept[@]} )) || continue
+            printf -v _line '%s\r' "${_kept[@]}"
+            _line="${_line%$'\r'}"
         fi
         redact "${_line}"
-        printf '    | %s\n' "${_redacted}" || return
+        print_lines '    | %s\n' "${_redacted}" || return
     done
 }
 
@@ -149,10 +188,10 @@ redacted() {
 # Logging
 # ============================================================
 
-log_section() { redact "$1"; printf '\n\033[1;36m=== %s ===\033[0m\n\n' "${_redacted}" >&2; }
-log_info()    { redact "$1"; printf '\033[34mINFO:\033[0m %s\n' "${_redacted}" >&2; }
-log_error()   { redact "$1"; printf '\033[31mERROR:\033[0m %s\n' "${_redacted}" >&2; }
-log_pass()    { redact "$1"; printf '\033[32mPASS:\033[0m %s\n' "${_redacted}" >&2; }
+log_section() { redact "$1"; print_lines '\n\033[1;36m=== %s ===\033[0m\n\n' "${_redacted}" >&2; }
+log_info()    { redact "$1"; print_lines '\033[34mINFO:\033[0m %s\n' "${_redacted}" >&2; }
+log_error()   { redact "$1"; print_lines '\033[31mERROR:\033[0m %s\n' "${_redacted}" >&2; }
+log_pass()    { redact "$1"; print_lines '\033[32mPASS:\033[0m %s\n' "${_redacted}" >&2; }
 
 # ============================================================
 # Utilities
```

**File**: `docs/journal/2026-12-19.md` (modified, +3/-0)
```diff
@@ -27,3 +27,6 @@
 - The Python SDK refuses, rather than drops, the v1 share settings v2 has no field for: public `Frontends`, public `UniqueName` (and `ProxyShare`'s `unique_name`), and a configured v1 `default_frontend` with no v2 default when `DefaultNameSelection` chooses one. Dropping them created shares the caller did not ask for, and with `ProxyShare` left them running after exit. A stable public address in v2 is a created name selected with `NameSelection(NamespaceToken=..., Name=...)`. The name outlives each share, and the controller releases it when the share holding it is deleted.
 - The controller's `frontendProxyEndpoints` is `null`, not `[]`, when a share has no endpoint, and the generated Python model reads it as `None`. The SDK's `CreateShare` normalizes it to a list. Its "Unsupported content type" fallback cannot trigger with the current generated client, whose deserializer accepts any `application/*+json`.
 - A test that picks a port for a child process to bind later must not take it from the ephemeral range. `tests/integration-workflow`'s `frontendPort` takes ports from 20000 to 31999: a port picked with `127.0.0.1:0` and released was later handed to the examples harness's own port-0 target server, and `make test` failed with "Address already in use".
+- How a GitHub runner reads step output, from `actions/runner`: lines end at LF, CR or CRLF, and a last line without a break still counts. A line is a command if, after any Unicode white space, it starts `::name::` with a registered name, or if it holds `##[name]` anywhere, the legacy form. Neither rule strips ANSI escapes. A `    | ` prefix therefore defuses `::` commands but not `##[`. The runner defuses its own markers by writing `##[\`, and the deployment scripts and the test log now do the same. Log archives downloaded from Actions are the runner's processed output and contain its own `##[group]` markers, so scanning them for commands says nothing about the raw step output.
+- The deployment scripts' shared credential block has `print_lines <format> <text>`. It turns every CR, LF or CRLF into a line feed, prints the first line with the format and prefixes the rest `    | `, and defuses `##[`. `redact_stream` and every `log_*` helper print through it. Under `redacted --registering`, a mask command after a carriage return is registered as one at the start of a line is, since the runner would have taken it as one. On bash 5.2, which the runners use, `patsub_replacement` is on, so the `##[` replacement passes its strings as quoted variable expansions, which are literal there and in earlier versions.
+- `tests/integration-workflow` keeps every captured output raw for its assertions, and shows it only when a test fails, or with `ITW_SHOW_OUTPUT=1`. Shown output, and every value in a failure message, passes through `inert` or `oneLine`. Each line is prefixed, control characters become escapes, `##[` is defused, and synthetic credentials are replaced. `TestTestLogIsInert` reruns the package in a child three ways: with everything shown, with `TestOutputProbe` failing on purpose (`ITW_OUTPUT_PROBE=fail`), and as a plain passing run. It fails on any line the runner would act on, any synthetic credential, or captured output in a passing run, so a new `t.Logf` of raw child output fails it. The two variables configure only the children, which it sets explicitly. The check itself runs whatever they hold, and `ITW_LOG_CHILD` marks a child, where selecting the check fails rather than recursing. The rerun adds about 45 seconds to the package, accepted to keep the check in the default suite.
```

**File**: `nfpm/dangerous.linux.test.bash` (modified, +52/-13)
```diff
@@ -138,18 +138,57 @@ redact() {
     _redacted="${_text}"
 }
 
-# redact_stream: copies its input with every line redacted and prefixed, so that no line a command prints can act as
-# a workflow command. it fails at the first line it cannot write. under 'redacted --registering', a line that is
-# exactly a mask command registers its value, in this shell, instead of being copied.
+# print_lines <format> <text>: prints text so that no line of it can act as a workflow command. a runner ends a line
+# at a line feed, a carriage return or both, and takes a line beginning '::', after blanks, or holding '##[' anywhere
+# as a command; so the text's line breaks become line feeds, one at its end dropped, its first line is printed with
+# the format, whose one %s is followed by a line break, every further line is prefixed '    | ', and '##[' becomes
+# '##[\', which names no command. the format must begin with a printable character or a line break. it fails at the
+# first line it cannot write.
+print_lines() {
+    local _format="$1" _text="$2" _lines _i _command='##[' _inert='##[\'
+    _text="${_text//"${_command}"/"${_inert}"}"
+    if [[ "${_text}" != *[$'\r\n']* ]]; then
+        # shellcheck disable=SC2059
+        printf "${_format}" "${_text}"
+        return
+    fi
+    _text="${_text//$'\r\n'/$'\n'}"
+    _text="${_text//$'\r'/$'\n'}"
+    mapfile -t _lines <<< "${_text%$'\n'}"
+    # shellcheck disable=SC2059
+    printf "${_format}" "${_lines[0]}" || return
+    for (( _i = 1; _i < ${#_lines[@]}; _i++ )); do
+        printf '    | %s\n' "${_lines[_i]}" || return
+    done
+}
+
+# redact_stream: copies its input with every line redacted and printed by print_lines, prefixed, so that no line a
+# command prints can act as a workflow command, whether it ends at a line feed, a carriage return or neither. it fails
+# at the first line it cannot write. under 'redacted --registering', a line, or a part of one between carriage
+# returns, that is exactly a mask command registers its value, in this shell, instead of being copied.
 redact_stream() {
-    local _line
+    local _line _rest _part _kept
     while IFS= read -r _line || [[ -n "${_line}" ]]; do
-        if (( ${_registering:-0} )) && [[ "${_line}" == ::add-mask::?* ]]; then
-            register_secret "${_line#::add-mask::}"
-            continue
+        _line="${_line%$'\r'}"
+        if (( ${_registering:-0} )) && [[ "${_line}" == *::add-mask::?* ]]; then
+            _rest="${_line}"
+            _kept=()
+            while :; do
+                _part="${_rest%%$'\r'*}"
+                if [[ "${_part}" == ::add-mask::?* ]]; then
+                    register_secret "${_part#::add-mask::}"
+                else
+                    _kept+=("${_part}")
+                fi
+                [[ "${_rest}" == *$'\r'* ]] || break
+                _rest="${_rest#*$'\r'}"
+            done
+            (( ${#_kept[@]} )) || continue
+            printf -v _line '%s\r' "${_kept[@]}"
+            _line="${_line%$'\r'}"
         fi
         redact "${_line}"
-        printf '    | %s\n' "${_redacted}" || return
+        print_lines '    | %s\n' "${_redacted}" || return
     done
 }
 
@@ -212,11 +251,11 @@ collect_config_secrets() {
 # Logging
 # ============================================================
 
-log_section() { redact "$1"; printf '\n\033[1;36m=== %s ===\033[0m\n\n' "${_redacted}" >&2; }
-log_info()    { redact "$1"; printf '\033[34mINFO:\033[0m %s\n' "${_redacted}" >&2; }
-log_error()   { redact "$1"; printf '\033[31mERROR:\033[0m %s\n' "${_redacted}" >&2; }
-log_pass()    { redact "$1"; printf '\033[32mPASS:\033[0m %s\n' "${_redacted}" >&2; }
-log_fail()    { redact "$1"; printf '\033[31mFAIL:\033[0m %s\n' "${_redacted}" >&2; }
+log_section() { redact "$1"; print_lines '\n\033[1;36m=== %s ===\033[0m\n\n' "${_redacted}" >&2; }
+log_info()    { redact "$1"; print_lines '\033[34mINFO:\033[0m %s\n' "${_redacted}" >&2; }
+log_error()   { redact "$1"; print_lines '\033[31mERROR:\033[0m %s\n' "${_redacted}" >&2; }
+log_pass()    { redact "$1"; print_lines '\033[32mPASS:\033[0m %s\n' "${_redacted}" >&2; }
+log_fail()    { redact "$1"; print_lines '\033[31mFAIL:\033[0m %s\n' "${_redacted}" >&2; }
 
 # ============================================================
 # Utilities
```

**File**: `tests/integration-workflow/deploy_test.go` (modified, +152/-51)
```diff
@@ -10,6 +10,7 @@ import (
 	"os"
 	"os/exec"
 	"path/filepath"
+	"regexp"
 	"slices"
 	"sort"
 	"strings"
@@ -279,7 +280,7 @@ func (r *deployRepo) writeCanary(t *testing.T, path string) {
 	for k, v := range canary.Environment {
 		sv, ok := v.(string)
 		if !ok || strings.ContainsAny(sv, "\"`\\\n") {
-			t.Fatalf("canary environment '%s' is not a value this test models: %v", k, v)
+			t.Fatalf("canary environment '%s' is not a value this test models: '%s'", k, oneLine(fmt.Sprint(v)))
 		}
 		lines = append(lines, k+"="+sv)
 	}
@@ -350,24 +351,26 @@ func (r *deployRepo) run(t *testing.T, opts deployOpts, name string, args ...str
 	}
 	status, finished, err := r.fakes.start(t, r.dir, env, 90*time.Second, stdout, stderr, name, args...)
 	if err != nil {
-		t.Fatalf("not running '%s', which could reach the host: %v", name, err)
+		t.Fatalf("not running '%s', which could reach the host: %s", name, oneLine(err.Error()))
 	}
 	so, _ := os.ReadFile(stdoutPath)
 	se, _ := os.ReadFile(stderrPath)
 	res := deployRun{status: status, stdout: string(so), stderr: string(se)}
-	t.Logf("'%s %s' exited with status %d\n--- stdout\n%s\n--- stderr\n%s", name, strings.Join(args, " "), status, res.stdout, res.stderr)
+	command := oneLine(strings.Join(append([]string{name}, args...), " "))
+	logOnFailure(t, fmt.Sprintf("'%s' exited with status %d; its standard output", command, status), res.stdout)
+	logOnFailure(t, fmt.Sprintf("'%s'; its standard error", command), res.stderr)
 	if !finished {
-		t.Fatalf("'%s' did not finish in time", name)
+		t.Fatalf("'%s' did not finish in time", command)
 	}
 	res.registered = checkDeployOutput(t, res.stdout, res.stderr, opts.runner, opts.masked)
 	if summary, err := os.ReadFile(r.summary); err == nil && strings.Contains(string(summary), secretMarker) {
-		t.Errorf("the step summary shows a credential:\n%s", summary)
+		t.Errorf("the step summary shows a credential")
 	}
 	if refused, err := os.ReadFile(filepath.Join(r.state, "refused")); err == nil {
-		t.Errorf("a fake refused commands the test does not model:\n%s", refused)
+		t.Errorf("a fake refused commands the test does not model:\n%s", inert(string(refused)))
 	}
 	if unregistered, err := os.ReadFile(filepath.Join(r.state, "unregistered")); err == nil {
-		t.Errorf("credentials reached a consumer before they were registered for masking:\n%s", unregistered)
+		t.Errorf("credentials reached a consumer before they were registered for masking:\n%s", inert(string(unregistered)))
 	}
 	if strings.Contains(res.stdout+res.stderr, "earlier instance") {
 		t.Errorf("the output shows a journal line of an earlier instance")
@@ -381,34 +384,34 @@ func (r *deployRepo) run(t *testing.T, opts deployOpts, name string, args ...str
 	}
 	for _, e := range entries {
 		if e.Name() != "runner-temp" {
-			t.Errorf("'%s' left '%s' in its temporary directory", name, e.Name())
+			t.Errorf("'%s' left '%s' in its temporary directory", name, oneLine(e.Name()))
 		}
 	}
 	return res
 }
 
-// checkDeployOutput fails the test where a synthetic credential is printed. on standard output it reads the lines
-// as a runner does: a '::add-mask::' line registers its value and is not shown, and a line still showing a
-// credential after the masks registered so far is a credential printed before its registration, or never
-// registered. independently of masking, no line other than a mask command may contain a credential at all, on
-// either stream. a mask command on standard error, which the runner might show, or outside a runner, where it
-// prints the value, fails the test, as does a line that would act as a workflow command. it returns the values
-// registered.
+// checkDeployOutput fails the test where a synthetic credential is printed. it reads both streams as a runner reads
+// them, in the lines runnerLines splits. on standard output a mask command registers its value and is not shown, and
+// a line still showing a credential after the masks registered so far is a credential printed before its
+// registration, or never registered. independently of masking, no line other than a mask command may contain a
+// credential at all, on either stream. a mask command on standard error, which the runner might show, or outside a
+// runner, where it prints the value, fails the test, as does any other line a runner would act on. messages name the
+// line by number and never show a credential. it returns the values registered.
 func checkDeployOutput(t *testing.T, stdout, stderr string, runner bool, prior []string) []string {
 	t.Helper()
 	masks := slices.Clone(prior)
 	var registered []string
-	for _, line := range strings.Split(stdout, "\n") {
-		if v, ok := strings.CutPrefix(line, "::add-mask::"); ok {
+	for i, line := range runnerLines(stdout) {
+		if command := runnerCommand(line); command == "add-mask" && strings.HasPrefix(line, "::add-mask::") {
 			if !runner {
-				t.Errorf("registered a mask outside a runner, which prints the value")
+				t.Errorf("standard
```

**File**: `tests/integration-workflow/examples_test.go` (modified, +3/-3)
```diff
@@ -152,7 +152,7 @@ func TestExamplesHarness(t *testing.T) {
 			assertContains(t, res.output, "----- "+name+": ")
 			for _, line := range strings.Split(r.requests(t), "\n") {
 				if strings.HasPrefix(line, name+" ") {
-					t.Errorf("the harness sent a request for a refused endpoint: %s", line)
+					t.Errorf("the harness sent a request for a refused endpoint: '%s'", oneLine(line))
 				}
 			}
 		}
@@ -243,7 +243,7 @@ func TestExamplesHarness(t *testing.T) {
 			}
 			res := r.run(t, c.vars)
 			if (res.status == 0) != c.pass {
-				t.Fatalf("status %d, want pass=%v:\n%s", res.status, c.pass, res.output)
+				t.Fatalf("status %d, want pass=%v", res.status, c.pass)
 			}
 			assertContains(t, res.output, c.wants...)
 			if !c.pass {
@@ -253,7 +253,7 @@ func TestExamplesHarness(t *testing.T) {
 				c.check(t, r, res)
 			}
 			if left := r.leftovers(t); !c.keeps && len(left) > 0 {
-				t.Errorf("the harness left '%s' in its temporary directory", strings.Join(left, "', '"))
+				t.Errorf("the harness left '%s' in its temporary directory", oneLine(strings.Join(left, "', '")))
 			}
 		})
 	}
```

**File**: `tests/integration-workflow/fixture_test.go` (modified, +131/-10)
```diff
@@ -6,15 +6,18 @@ import (
 	"bytes"
 	"context"
 	"errors"
+	"fmt"
 	"io"
 	"io/fs"
 	"os"
 	"os/exec"
 	"path/filepath"
+	"regexp"
 	"strings"
 	"syscall"
 	"testing"
 	"time"
+	"unicode"
 )
 
 // synthetic credentials; no test output may contain them. the admin token uses the base64 characters the
@@ -31,7 +34,7 @@ func requireTools(t *testing.T, tools ...string) {
 	t.Helper()
 	for _, tool := range tools {
 		if _, err := exec.LookPath(tool); err != nil {
-			t.Fatalf("'%s' is required: %v", tool, err)
+			t.Fatalf("'%s' is required: %s", tool, oneLine(err.Error()))
 		}
 	}
 }
@@ -101,15 +104,16 @@ type result struct {
 }
 
 // run executes a command in its own process group and fails the test if any process in that group outlives it.
-// such a leftover is killed through the group, which holds only processes this test started.
+// such a leftover is killed through the group, which holds only processes this test started. the output is kept for
+// the test's assertions and shown, made inert, only if the test fails.
 func run(t *testing.T, dir string, env []string, timeout time.Duration, name string, args ...string) result {
 	t.Helper()
 	var out bytes.Buffer
 	status, finished := execute(t, dir, env, timeout, &out, &out, name, args...)
 	if !finished {
-		t.Fatalf("'%s' did not finish within %s:\n%s", name, timeout, out.String())
+		t.Fatalf("'%s' did not finish within %s; its output:\n%s", name, timeout, inert(out.String()))
 	}
-	t.Logf("'%s' exited with status %d:\n%s", name, status, out.String())
+	logOnFailure(t, fmt.Sprintf("'%s' exited with status %d; its output", name, status), out.String())
 	return result{status: status, output: out.String()}
 }
 
@@ -141,30 +145,147 @@ func execute(t *testing.T, dir string, env []string, timeout time.Duration, stdo
 	if errors.As(err, &exitErr) {
 		status = exitErr.ExitCode()
 	} else if err != nil {
-		t.Fatalf("unable to run '%s': %v", name, err)
+		t.Fatalf("unable to run '%s': %s", name, oneLine(err.Error()))
 	}
 	return status, true
 }
 
-// assertNoSecrets fails the test if the output contains any synthetic credential.
+// assertNoSecrets fails the test if the output contains any synthetic credential. the message names the runner line
+// and not the credential; a failing test shows the output it came from (logOnFailure).
 func assertNoSecrets(t *testing.T, output string) {
 	t.Helper()
-	for _, secret := range []string{syntheticAdminToken, syntheticZitiPwd, syntheticDbPassword} {
-		if strings.Contains(output, secret) {
-			t.Errorf("output contains a synthetic credential:\n%s", output)
+	for i, line := range runnerLines(output) {
+		for _, secret := range []string{syntheticAdminToken, syntheticZitiPwd, syntheticDbPassword} {
+			if strings.Contains(line, secret) {
+				t.Errorf("output line %d contains a synthetic credential", i+1)
+			}
 		}
 	}
 }
 
+// assertContains fails the test for each want the output lacks; a failing test shows the output it came from
+// (logOnFailure)
 func assertContains(t *testing.T, output string, wants ...string) {
 	t.Helper()
 	for _, want := range wants {
 		if !strings.Contains(output, want) {
-			t.Errorf("output lacks '%s':\n%s", want, output)
+			t.Errorf("output lacks '%s'", oneLine(want))
 		}
 	}
 }
 
+// the test log reaches a GitHub runner as step output: ci-build.yml runs 'go test -v', so every line the tests log,
+// including the captured output of the scripts they run, is read by the runner as it reads any step's output. the
+// helpers below model that reading after actions/runner: process output is split into lines by StreamReader.ReadLine,
+// at LF, CR and CRLF; a line is a command when, after leading whitespace, it starts with '::' and names a registered
+// command before a second '::' (ActionCommand.TryParseV2), or when it holds '##[' anywhere, followed by a registered
+// command name and a ']' (ActionCommand.TryParse). a recognized command is acted on and not shown.
+
+// runnerCommands are the commands a runner registers
+var runnerCommands = map[string]bool{"stop-commands": true, "set-env": true, "add-path": true, "set-output": true,
+	"save-state": true, "add-mask": true, "add-matcher": true, "remove-matcher": true, "debug": true, "warning": true,
+	"error": true, "notice": true, "group": true, "endgroup": true, "echo": true}
+
+var runnerLineBreak = regexp.MustCompile("\r\n|\r|\n")
+
+// runnerLines splits text into the lines a runner reads. a final line break ends the last line and adds none.
+func runnerLines(s string) []string {
+	lines := runnerLineBreak.Split(s, -1)
+	if len(lines) > 1 && lines[len(lines)-1] == "" {
+		lines = lines[:len(lines)-1]
+	}
+	return lines
+}
+
+// runnerCommand returns the name of the workflow command a runner would take the line for, or "" for output
+func runnerCommand(line string) string {
+	if s := strings.TrimLeftFunc(line, unicode.IsSpace); strings.HasPrefix(s, "::") {
+		if end := strings.Index(s[2:], "::"); end >= 0 {
+			if name := strings.ToLow
```

**File**: `tests/integration-workflow/output_test.go` (added, +193/-0)
```diff
@@ -0,0 +1,193 @@
+//go:build linux
+
+package integrationworkflow
+
+import (
+	"bytes"
+	"os"
+	"strings"
+	"testing"
+	"time"
+)
+
+// hostileOutput is what a captured command may print: workflow commands at the start of a line, indented, after a
+// carriage return, in the legacy form inside a line and on an unterminated last line, with CRLF endings, an escape
+// sequence and synthetic credentials
+const hostileOutput = "::error::SYNTHPROBE an error annotation\n" +
+	"        ::warning::SYNTHPROBE indented as t.Logf indents\n" +
+	"::add-mask::" + syntheticAdminToken + "\n" +
+	"progress 50%\r::error::SYNTHPROBE after a carriage return\r\n" +
+	"text with a legacy ##[error]SYNTHPROBE command inside\n" +
+	"\x1b[31mcolored\x1b[0m " + secretMarker + "probe\n" +
+	"::stop-commands::SYNTHPROBE\n" +
+	"::error::SYNTHPROBE an unterminated last line"
+
+// hostileCommands is the command a runner would take each line of hostileOutput for
+var hostileCommands = []string{"error", "warning", "add-mask", "", "error", "error", "", "stop-commands", "error"}
+
+// TestOutputProbe checks the output sanitizers against hostileOutput: the runner model finds each command in it, and
+// what the test log would show of it holds none, and no credential. TestTestLogIsInert also runs it in a child with
+// ITW_OUTPUT_PROBE=fail, where it fails on purpose through every failure path of the test log.
+func TestOutputProbe(t *testing.T) {
+	switch mode := os.Getenv("ITW_OUTPUT_PROBE"); mode {
+	case "fail":
+		failingProbe(t)
+		return
+	case "":
+	default:
+		t.Fatalf("ITW_OUTPUT_PROBE is '%s', want 'fail' or nothing", oneLine(mode))
+	}
+	lines := runnerLines(hostileOutput)
+	if len(lines) != len(hostileCommands) {
+		t.Fatalf("the runner model reads %d lines of the hostile output, want %d", len(lines), len(hostileCommands))
+	}
+	for i, line := range lines {
+		if got := runnerCommand(line); got != hostileCommands[i] {
+			t.Errorf("the runner model reads hostile line %d as the command '%s', want '%s'", i+1, got, hostileCommands[i])
+		}
+	}
+	if single := oneLine(hostileOutput); len(runnerLines(single)) != 1 {
+		t.Errorf("a message value spans %d lines", len(runnerLines(single)))
+	}
+	// a message shows a value through oneLine quoted, at its start or after its text, never bare at the start of a line
+	shownAs := map[string]string{
+		"inert":                     inert(hostileOutput),
+		"a quoted value":            "'" + oneLine(hostileOutput) + "'",
+		"a value after the message": "        output lacks '" + oneLine(hostileOutput) + "'",
+	}
+	for name, shown := range shownAs {
+		got := runnerLines(shown)
+		if name == "inert" && len(got) != len(hostileCommands) {
+			t.Errorf("inert shows %d lines, want %d", len(got), len(hostileCommands))
+		}
+		for i, line := range got {
+			if command := runnerCommand(line); command != "" {
+				t.Errorf("'%s' line %d acts as the workflow command '%s'", name, i+1, command)
+			}
+			if syntheticValue.MatchString(line) {
+				t.Errorf("'%s' line %d shows a synthetic credential", name, i+1)
+			}
+		}
+	}
+}
+
+// failingProbe fails through the test log's assertion, dump and timeout paths, with hostileOutput as the captured output
+func failingProbe(t *testing.T) {
+	requireTools(t, "bash")
+	printArg := `printf '%s' "$1"`
+	t.Run("assertions", func(t *testing.T) {
+		res := run(t, t.TempDir(), []string{"PATH=" + pathWith(t)}, 30*time.Second, "bash", "-c", printArg, "probe", hostileOutput)
+		assertContains(t, res.output, "absent\r::error::SYNTHPROBE in a want")
+		assertNoSecrets(t, res.output)
+		checkDeployOutput(t, hostileOutput, hostileOutput, false, nil)
+		t.Errorf("a value in a message: '%s'", oneLine(hostileOutput))
+	})
+	t.Run("timeout", func(t *testing.T) {
+		run(t, t.TempDir(), []string{"PATH=" + pathWith(t)}, 2*time.Second, "bash", "-c", printArg+"; exec sleep 30", "probe", hostileOutput)
+	})
+}
+
+// the test log is safe for the runner that reads it: ci-build.yml runs 'go test -v', so the runner reads this package's
+// log as step output. the package runs again in a child, with every captured output shown as if each test had failed,
+// as a passing run with output hidden, and with the probe failing on purpose; no line of any of these logs may be one
+// the runner would act on, or show a synthetic credential. ITW_SHOW_OUTPUT and ITW_OUTPUT_PROBE configure the
+// children alone: each child's are set here, whatever this run's are, and this check runs whatever they are.
+func TestTestLogIsInert(t *testing.T) {
+	// no child selects this test; one that does would recurse, so it fails rather than passes
+	if os.Getenv(logChild) != "" {
+		t.Fatalf("TestTestLogIsInert ran in its own child run")
+	}
+	child := func(t *testing.T, settings []string, args ...string) (int, string) {
+		t.Helper()
+		// the package's tests find their testdata and the repository from the package directory, as go test runs them
+		dir, err := os.Getwd()
+		if err != nil {
+			t.Fatal(err)
+		}
+		e
```

**File**: `tests/integration-workflow/testdata/deploy/bin/dpkg` (modified, +3/-0)
```diff
@@ -4,4 +4,7 @@ set -o errexit -o nounset -o pipefail
 # shellcheck source=../fakelib.bash
 source "$(dirname "$(readlink -f "$0")")/../fakelib.bash"
 fake_record "dpkg $*"
+# dpkg's progress, which ends each step with a carriage return only, and a last line without a line break
+printf '(Reading database ... \r(Reading database ... 5%%\r(Reading database ... 100%%\r(Reading database ... 12 files and directories currently installed.)\n'
 fake_command_line
+printf 'Purging configuration files ...\r::warning::SYNTHCOMMAND on an unterminated last line'
```

---

### Incident Patch 3: `e4f990a1` (2026-12-19)
**Commit Message**: stage 8: protect deployment credentials and isolate integration test fixtures

**File**: `.github/workflows/integration-tests.yml` (modified, +13/-16)
```diff
@@ -130,11 +130,12 @@ jobs:
           export ZROK2_ADMIN_TOKEN
           bash sdk/python/examples/test-examples.bash
 
-      - name: Dump container logs on failure
+      # each service's state, redacted with the credentials in the instance's .env. the deployment step shows the
+      # container logs itself when it fails: this separate invocation cannot know every credential they carry, the
+      # canary's account token among them, so it withholds them.
+      - name: Show stack status on failure
         if: failure()
-        run: |
-          cd docker/compose/zrok2-instance
-          docker compose logs --tail=200 || true
+        run: bash docker/compose/zrok2-instance/dangerous.docker.test.bash --diagnostics
 
       - name: Tear down
         if: always()
@@ -232,18 +233,14 @@ jobs:
           python3 tests/integration-workflow/check-results.py --format gotest --exit-status "${status}" \
             --summary "${GITHUB_STEP_SUMMARY:-/dev/null}" --redact-env ZROK2_ADMIN_TOKEN "${RESULTS}"
 
+      # each unit's state, redacted with the credentials in the controller configuration. the deployment step shows
+      # the journals itself when it fails: this separate invocation knows neither every credential they carry nor
+      # where the instance's journal begins, so it withholds them. it runs before the tear down, which removes that
+      # configuration.
+      - name: Show unit status on failure
+        if: failure()
+        run: bash ./nfpm/dangerous.linux.test.bash --diagnostics
+
       - name: Tear down Linux instance
         if: always()
         run: bash ./nfpm/dangerous.linux.test.bash --only-clean
-
-      - name: Dump journals on failure
-        if: failure()
-        run: |
-          for svc in ziti-controller ziti-router \
-            zrok2-controller zrok2-frontend \
-            zrok2-metrics-bridge rabbitmq-server \
-            postgresql influxdb; do
-            echo "=== ${svc} ==="
-            sudo journalctl -u "${svc}" \
-              --no-pager -n 200 2>/dev/null || true
-          done
```

**File**: `docker/compose/zrok2-instance/compose.canary.yml` (modified, +10/-2)
```diff
@@ -14,6 +14,8 @@ services:
       ZROK2_DANGEROUS_CANARY: "1"
       ZROK2_FRONTEND_PORT: ${ZROK2_FRONTEND_PORT:-8080}
       ZROK2_DNS_ZONE: ${ZROK2_DNS_ZONE:-localhost}
+      # set by dangerous.docker.test.bash, which takes the account token over and registers it
+      ZROK2_CANARY_HANDOVER: ${ZROK2_CANARY_HANDOVER:-}
       HOME: /tmp/canary
     entrypoint: ["/bin/bash", "-c"]
     command:
@@ -25,10 +27,16 @@ services:
 
         # Create a throwaway canary account and enable an environment.
         # ZROK2_API_ENDPOINT is already set — zrok2 enable bootstraps
-        # the environment in one shot.
+        # the environment in one shot. The account token is a credential:
+        # it is never printed. Run by dangerous.docker.test.bash, which sets
+        # ZROK2_CANARY_HANDOVER, it is handed over as a mask command, which
+        # the script registers in place of showing it.
         TOKEN=$$(zrok2 admin create account \
           "canary-$$(date +%s)@zrok.internal" "canarypass")
-        echo "canary account token: $${TOKEN}"
+        if [[ -n "$${ZROK2_CANARY_HANDOVER:-}" ]]; then
+          echo "::add-mask::$${TOKEN}"
+        fi
+        echo "canary account created"
         zrok2 enable "$${TOKEN}" --description canary-test
 
         # ── Test 1: Canary looper (random share token) ──────────────────
```

**File**: `docker/compose/zrok2-instance/dangerous.docker.test.bash` (modified, +221/-50)
```diff
@@ -5,42 +5,51 @@
 # integration tests against the live API, then tears down.
 #
 # Usage:
-#   docker.test.bash [OPTIONS]
+#   dangerous.docker.test.bash [OPTIONS]
 #
 # Options:
 #   --source-dir <dir>       zrok source tree root (default: auto-detected)
 #   --ziti-repo <repo>       Ziti image repo prefix (default: docker.io/openziti)
 #   --ziti-tag <tag>         Ziti controller+router image tag (default: latest)
 #   --keep                   keep the stack running on exit (for inspection)
 #   --only-clean             tear down a kept instance and exit
+#   --diagnostics            print the stack's status, redacted, and exit
 #
 # Environment variables:
 #   COMPOSE_FILE  Override compose file list (default: compose.yml:compose.build.yml)
 #
 # Examples:
-#   bash docker.test.bash
-#   bash docker.test.bash --ziti-repo docker.io/openziti --ziti-tag 1.6.14 --keep
-#   bash docker.test.bash --ziti-repo docker.io/kbingham --ziti-tag latest --keep
-#   bash docker.test.bash --only-clean
+#   bash dangerous.docker.test.bash
+#   bash dangerous.docker.test.bash --ziti-repo docker.io/openziti --ziti-tag 1.6.14 --keep
+#   bash dangerous.docker.test.bash --ziti-repo docker.io/kbingham --ziti-tag latest --keep
+#   bash dangerous.docker.test.bash --only-clean
+#
+# Credentials: the script generates the stack's secrets and prints none of them. Its own messages pass through
+# redact, which hides each registered credential, Ziti session tokens and JWTs; the output of every command it runs
+# and every diagnostic is redacted as well, and prefixed so that no line of it can act as a workflow command. On a
+# GitHub runner (GITHUB_ACTIONS=true) each generated secret is also registered for masking before anything uses
+# it. Container logs are shown only within the run that created the stack, where every credential they may carry
+# is known; --diagnostics shows status alone. Shell tracing is off because it would print every secret as it is
+# used.
 
 set -o errexit
 set -o nounset
 set -o pipefail
 set -o errtrace
-set -o xtrace
 
 # Handle --help/-h before traps and heavy setup
 for _arg in "$@"; do
     case "$_arg" in
         --help|-h)
             cat <<'EOF'
-Usage: docker.test.bash [OPTIONS]
+Usage: dangerous.docker.test.bash [OPTIONS]
 
   --source-dir <dir>       zrok source tree root (default: auto-detected)
   --ziti-repo <repo>       Ziti image repo prefix (default: docker.io/openziti)
   --ziti-tag <tag>         Ziti controller+router image tag (default: latest)
   --keep                   keep the stack running on exit (for inspection)
   --only-clean             tear down a kept instance (volumes included) and exit
+  --diagnostics            print the stack's status, redacted, and exit
 
 State from a prior run is always destroyed at the start via 'docker compose
 down -v'. Use --keep to leave the stack running for post-mortem inspection.
@@ -51,14 +60,99 @@ EOF
     esac
 done
 
+# ============================================================
+# Credentials
+# ============================================================
+
+# every credential the script generates or reads is registered here as soon as it is known, before anything uses
+# it. on a GitHub runner, registering also masks it: the command goes to the descriptor saved below, so it reaches
+# the runner from inside a command substitution too. elsewhere nothing is printed.
+exec {_mask_fd}>&1
+_secrets=()
+
+# the last command of a pipeline runs in this shell, so that redact_stream, at the end of one, registers what a
+# command hands over (redacted --registering) where the rest of the script, and its later diagnostics, see it
+shopt -s lastpipe
+
+register_secret() {
+    local _value _line _known
+    for _value in "$@"; do
+        while IFS= read -r _line; do
+            [[ -n "${_line}" ]] || continue
+            for _known in "${_secrets[@]}"; do
+                [[ "${_known}" != "${_line}" ]] || continue 2
+            done
+            _secrets+=("${_line}")
+            [[ "${GITHUB_ACTIONS:-}" != "true" ]] || printf '::add-mask::%s\n' "${_line}" >&"${_mask_fd}"
+        done <<< "${_value}"
+    done
+}
+
+# redacted whatever their value: the session token 'ziti edge login' prints, and JWTs such as enrollment tokens
+_redact_patterns=('Token:[[:space:]]+[^[:space:]]+' 'eyJ[[:alnum:]_-]+[.][[:alnum:]_-]+[.][[:alnum:]_-]*')
+
+# redact <text>: sets _redacted to the text with every registered credential and pattern match replaced
+redact() {
+    local _text="$1" _secret _re _match _before _out
+    for _secret in "${_secrets[@]}"; do
+        _text="${_text//"${_secret}"/[redacted]}"
+    done
+    for _re in "${_redact_patterns[@]}"; do
+        _out=""
+        while [[ "${_text}" =~ ${_re} ]]; do
+            _match="${BASH_REMATCH[0]}"
+            _before="${_text%%"${_match}"*}"
+            _out+="${_before}[redacted]"
+            _text="${_text:$(( ${#_before} + ${#_match} ))}"
+        done
+        _text="${_out}${_text
```

**File**: `docs/journal/2026-12-19.md` (modified, +10/-0)
```diff
@@ -8,3 +8,13 @@
 - Credentials in the integration steps: each step registers the admin token with `::add-mask::` before using it, only when `GITHUB_ACTIONS` is `true`, since the line prints the value anywhere else. The step summary gets only counts, outcomes and test identifiers, with the token replaced and other characters reduced. For Go, the output of a test that did not pass goes to the log alone, with the token replaced and every line prefixed so none reads as a workflow command. pytest's own console output is protected only by the runner's masking; run locally, nothing hides a token a test prints.
 - `tests/integration-workflow` finds workflow steps by name and runs their scripts as a runner would, with fake `pytest`, `go` and `sudo`. Renaming one of the three test steps, or adding a `${{ }}` expression the test does not model to one of them, fails `make test` until the test follows. The tests build only on Linux, where the workflow runs; `doc.go` keeps the package present elsewhere.
 - `ci-build.yml` runs `pytest src/` from `sdk/python`, which collects only the generated API tests under `sdk/python/src/test`. The SDK's own unit tests in `sdk/python/tests` run in no workflow. No workflow runs the Node SDK's controller-backed suites either.
+- The deployment scripts `docker/compose/zrok2-instance/dangerous.docker.test.bash` and `nfpm/dangerous.linux.test.bash` no longer trace, and carry one identical credential block (`register_secret`, `redact`, `redact_stream`, `redacted`). `TestDeploymentCredentialHandlingMatches` fails if the two copies drift. `register_secret` writes `::add-mask::` only when `GITHUB_ACTIONS` is `true`, and to a descriptor saved at start, so the command reaches the runner's standard output from inside a command substitution too.
+- `ziti edge login` prints the session token it receives on standard output (`Token: …`). The Linux script discards that stream on both logins, and `redact` hides any `Token:` value and any JWT wherever it is applied.
+- `BASH_COMMAND` holds the unexpanded source text, so the old ERR handlers never printed a value. Their `${LINENO}` was the handler's own line; `BASH_LINENO[0]` is the failing one. The leak besides tracing and the explicit prints was `retry`, whose message prints `$*` expanded: the Linux login passed the Ziti password as an argument. With `errtrace`, a function that returns nonzero fires the trap once, in the caller's frame, while `BASH_COMMAND` still reads `return …`, and errexit exits there. The handlers report that as a function call failing on the caller's line.
+- `redacted` runs its command on the left of a pipeline inside `||`, where errexit does not apply, so it takes one command. A function with several steps would carry on past a failing one. It returns the command's status or, when the command passed, the redaction's, so output that could not be written fails the step. Every line it and the dumps show is prefixed `    | `. The one exception is `redacted --registering`, used only for the Compose canary. There a line that is exactly `::add-mask::<value>` registers the value and is not shown. Both scripts set `shopt -s lastpipe`, so `redact_stream` at the end of the pipeline runs in the script's own shell and the registration survives it; without it, the value is registered in a subshell and lost, and the script's later output and logs show it. `lastpipe` holds only while job control is off, as it is in a non-interactive script. The canary emits its token this way only when `ZROK2_CANARY_HANDOVER` is set, which the Docker script does on a runner and locally alike.
+- `zrok2-bootstrap.bash` generates the database password and the InfluxDB token and password when it is not given them. It sets up PostgreSQL and InfluxDB with them before it writes `ctrl.yml`, so after an early failure the services hold credentials no file records. The Linux script therefore generates all three in the bootstrap's own format (`head -c 24` or `48` of `/dev/urandom` through `base64 -w0`) and passes them in. Leave the production bootstrap alone.
+- Diagnostics show journals or container logs only within the run that set up the instance, from the end of its pre-test cleanup. From then on the run has registered every credential its services hold, the account tokens and test password included, and the Linux journals are read `--since` that moment, which leaves an earlier instance's lines out. A separate `--diagnostics` invocation can read the generated credentials back from `ctrl.yml` or the `.env`, but not the accounts' credentials or the journal boundary, so it always prints unit or service status alone. The readback stays to register masks and redact that status. The workflow's failure steps ("Show stack status on failure", "Show unit status on failure") call that mode, so on a runner the logs come from the failing deployment step itself.
+- The Linux script's non-root Ziti login keeps its session in a per-run `XDG_CONFIG_HOME`, through `ziti_cli`, as the ro
```

**File**: `nfpm/dangerous.linux.test.bash` (modified, +356/-93)
```diff
@@ -10,55 +10,67 @@
 # Use --pkg-dir to skip building and install pre-built packages instead.
 #
 # Usage:
-#   linux.test.bash --ziti-version <version> [--source-dir <dir>] [--pkg-dir <dir>] [--keep]
+#   dangerous.linux.test.bash --ziti-version <version> [--source-dir <dir>] [--pkg-dir <dir>] [--keep]
 #
 # Options:
 #   --ziti-version <version>  Ziti package version to install (e.g., 2.0.0, 2.0.0-rc5)
 #   --source-dir <dir>        zrok source tree root (default: auto-detected from
 #                             script location)
 #   --pkg-dir <dir>           use pre-built packages from <dir> (skip building)
 #   --keep                    keep the test instance running on exit (for inspection)
+#   --only-clean              tear down a kept instance and exit
+#   --diagnostics             print each service's state, redacted, and exit
 #
 # Environment variables:
 #   ZITIPAX_DEB   Override the Debian repo (default: zitipax-openziti-deb-stable)
 #   ZITIPAX_RPM   Override the RedHat repo (default: zitipax-openziti-rpm-stable)
 #
 # Examples:
 #   # Build packages and test (typical CI workflow):
-#   bash linux.test.bash --ziti-version 2.0.0
+#   bash dangerous.linux.test.bash --ziti-version 2.0.0
 #
 #   # Use pre-built packages (typical local workflow):
-#   bash linux.test.bash --ziti-version 2.0.0 --pkg-dir ./dist
+#   bash dangerous.linux.test.bash --ziti-version 2.0.0 --pkg-dir ./dist
 #
 #   # Install a pre-release from the test repo:
-#   ZITIPAX_DEB=zitipax-openziti-deb-test bash linux.test.bash --ziti-version 2.0.0-rc5
+#   ZITIPAX_DEB=zitipax-openziti-deb-test bash dangerous.linux.test.bash --ziti-version 2.0.0-rc5
 #
 #   # Explicit source dir:
-#   bash linux.test.bash --ziti-version 2.0.0 --source-dir ~/src/zrok
+#   bash dangerous.linux.test.bash --ziti-version 2.0.0 --source-dir ~/src/zrok
 #
 #   # Capture output to a log and preserve the exit code:
-#   bash linux.test.bash --ziti-version 2.0.0 </dev/null 2>&1 | tee /tmp/test.log; echo "exit: ${PIPESTATUS[0]}"
+#   bash dangerous.linux.test.bash --ziti-version 2.0.0 </dev/null 2>&1 | tee /tmp/test.log; echo "exit: ${PIPESTATUS[0]}"
 #   # NOTE: |& (or 2>&1 |) pipes both streams to tee, but the shell reports
 #   # tee's exit code (always 0). Use ${PIPESTATUS[0]} to get the script's exit.
+#
+# Credentials: the script generates the Ziti and zrok2 admin secrets, the database password and InfluxDB
+# credentials it passes to zrok2-bootstrap.bash, and the test account's password, and prints none of them, nor the
+# account tokens it receives. Its own messages pass through redact, which hides each registered credential, Ziti
+# session tokens and JWTs; the output of every command it runs and every diagnostic is redacted as well, and
+# prefixed so that no line of it can act as a workflow command. On a GitHub runner (GITHUB_ACTIONS=true) each
+# credential is also registered for masking as soon as it is known. Journals are shown only within the run that set
+# up the instance, from where it began, where every credential they may carry is known; --diagnostics shows unit
+# state alone. The Ziti CLI logins use configuration directories of their own, and temporary files holding
+# credentials are removed on exit. Shell tracing is off because it would print every secret as it is used.
 
 set -o errexit
 set -o nounset
 set -o pipefail
 set -o errtrace
-set -o xtrace
 
 # Handle --help/-h before anything else (no sudo, no traps needed)
 for _arg in "$@"; do
     case "$_arg" in
         --help|-h)
             cat <<'EOF'
-Usage: linux.test.bash --ziti-version <version> [--source-dir <dir>] [--pkg-dir <dir>] [--keep]
+Usage: dangerous.linux.test.bash --ziti-version <version> [--source-dir <dir>] [--pkg-dir <dir>] [--keep]
 
   --ziti-version <version>  Ziti package version to install from APT (e.g., 2.0.0)
   --source-dir <dir>        zrok source tree (default: auto-detected)
   --pkg-dir <dir>           use pre-built packages (skip building)
   --keep                    keep the test instance running on exit (for inspection)
   --only-clean              run cleanup only (tear down a kept instance) and exit
+  --diagnostics             print each service's state, redacted, and exit
 
 State from a prior run is always destroyed at the start. By default, the
 test also cleans up on exit. Use --keep to leave services running for
@@ -76,15 +88,135 @@ if ! sudo -v; then
     exit 1
 fi
 
+# ============================================================
+# Credentials
+# ============================================================
+
+# every credential the script generates or reads is registered here as soon as it is known, before anything uses
+# it. on a GitHub runner, registering also masks it: the command goes to the descriptor saved below, so it reaches
+# the runner from inside a command substitution too. elsewhere nothing is printed.
+exec {_mask_fd}>&1
+_secrets=()
+
+# the last command of a pipeline runs in this shell, so that redact_stream, at th
```

**File**: `tests/integration-workflow/deploy_test.go` (added, +1326/-0)
```diff
@@ -0,0 +1,1326 @@
+//go:build linux
+
+package integrationworkflow
+
+import (
+	"bufio"
+	"errors"
+	"fmt"
+	"io"
+	"os"
+	"os/exec"
+	"path/filepath"
+	"slices"
+	"sort"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/michaelquigley/df/dd"
+)
+
+// the deployment scripts' credentials, as the fakes in testdata/deploy produce them. every one contains secretMarker,
+// so an output can be searched for all of them at once.
+const (
+	secretMarker    = "SYNTHSECRET"
+	workflowCommand = "::warning::SYNTHCOMMAND" // a log line the fakes print that would act as a workflow command
+	fakeEnrollJWT   = "eyJSYNTHSECRETenroll.eyJzdWIiOiJyb3V0ZXIxIn0.c2lnbmF0dXJl"
+)
+
+// generated is the n-th secret a script generates, in the order it generates them
+func generated(n int) string { return fmt.Sprintf("SYNTHSECRET+gen%d/Qx=", n) }
+
+// accountToken is the n-th account token the fake controller issues
+func accountToken(n int) string { return fmt.Sprintf("SYNTHSECRETacct%d", n) }
+
+// deployRepo is a scratch checkout holding the deployment scripts and what they read: the real Docker Compose
+// instance directory, and the real Linux script with the four host paths it hard-codes pointed at fakes. every
+// command either script runs that would touch the host is a fake from testdata/deploy/bin.
+type deployRepo struct {
+	dir, bin, state, etc, pkgs, tmp, summary, home string
+	fakes                                          hostFakes
+}
+
+// approvedUtilities are the host's commands the deployment scripts, their fakes and the job steps may run: ordinary
+// utilities that read and write files and text, none of which acts on the host's packages, services, containers,
+// journals, processes or network. the scripts' PATH holds the fakes and these alone, so that a host command a script
+// comes to run without a fake fails to resolve.
+var approvedUtilities = []string{"awk", "basename", "bash", "cat", "chmod", "cp", "cut", "date", "dirname", "env",
+	"grep", "head", "jq", "ls", "mkdir", "mktemp", "mv", "python3", "readlink", "rm", "sed", "seq", "sha256sum", "sort",
+	"tail", "tee", "touch", "tr", "uniq", "wc", "xargs"}
+
+// the user's own ziti CLI configuration, which no run may read or change
+const userZitiConfig = `{"sentinel":"the user's ziti CLI configuration"}`
+
+// a line an earlier instance's controller logged, at the start of 1970, with a credential of its own
+const earlierJournal = "Jan 01 00:16:40 runner fake[1]: earlier instance: credential SYNTHSECRET+earlier/Qx=\n"
+
+// hostCommands are the commands the deployment scripts run that would act on the host: its packages, services,
+// containers, journals, processes or network. base64 and sleep are among them because the tests depend on their fakes:
+// the real base64 would make generated secrets that no check could recognize.
+var hostCommands = []string{"apt-get", "base64", "curl", "docker", "dpkg", "dpkg-query", "fuser", "goreleaser", "influx",
+	"journalctl", "nc", "node", "npm", "rabbitmqctl", "sleep", "sudo", "systemctl", "ziti", "zrok2"}
+
+// hostFakes describes the fakes a deployment script must reach in place of the host's commands
+type hostFakes struct {
+	dir      string   // the fakes' directory
+	approved []string // the directories of approved commands that follow it on PATH, and nothing else does
+	commands []string // commands the scripts find on PATH, each of which must resolve to dir/<command>
+	paths    []string // fakes the linux script names by path
+}
+
+// linkCommands fills dir with links to the named commands, each found on the test's own PATH or at the given path.
+// a command the host lacks is left out, and fails to resolve where it is used.
+func linkCommands(t *testing.T, dir string, commands map[string]string) {
+	t.Helper()
+	if err := os.MkdirAll(dir, 0o755); err != nil {
+		t.Fatal(err)
+	}
+	for name, target := range commands {
+		if target == "" {
+			var err error
+			if target, err = exec.LookPath(name); err != nil {
+				continue
+			}
+		}
+		if err := os.Symlink(target, filepath.Join(dir, name)); err != nil {
+			t.Fatal(err)
+		}
+	}
+}
+
+// verify proves, before a deployment script starts, that it cannot reach the host's commands: the PATH it will have is
+// exactly the fakes' directory and the given directories of approved commands, none of which holds a host command;
+// every fake is an executable file; and bash, given that environment, resolves each command to its fake. it asks
+// bash itself, which passes over a file that is not executable and takes the next command of that name on PATH.
+func (h hostFakes) verify(env []string) error {
+	var problems []string
+	var path string
+	for _, e := range env {
+		if v, ok := strings.CutPrefix(e, "PATH="); ok {
+			path = v
+		}
+	}
+	if want := strings.Join(append([]string{h.dir}, h.approved...), string(os.PathListSeparator)); path != want {
+		problems = append(problems, fmt.Sprintf("PATH is '%s', not the fakes and approved commands '%s'", path, want))
+	}
+	fo
```

**File**: `tests/integration-workflow/doc.go` (modified, +11/-5)
```diff
@@ -1,9 +1,15 @@
 // Package integrationworkflow holds the regression tests for the required integration run in
 // .github/workflows/integration-tests.yml: the test steps' handling of configuration, credentials and structured
-// results (check-results.py), and the Python SDK examples harness (sdk/python/examples/test-examples.bash).
+// results (check-results.py), the Python SDK examples harness (sdk/python/examples/test-examples.bash), and the
+// credential handling of the deployment scripts the jobs run (docker/compose/zrok2-instance/dangerous.docker.test.bash
+// with compose.canary.yml, and nfpm/dangerous.linux.test.bash) and of the steps that dump their diagnostics.
 //
-// the tests run the workflow's own step scripts and the harness itself against local fixtures in testdata: fake
-// pytest, go and sudo commands, recorded go test -json streams, fake examples served on loopback, and stub SDK
-// modules. they contact no controller, no network beyond loopback, and nothing outside their temporary directories.
-// they build only on linux, where the workflow runs; this file keeps the package present on every platform.
+// the tests run the workflow's own step scripts, the harness and the deployment scripts themselves against local
+// fixtures in testdata: fake pytest, go and sudo commands, recorded go test -json streams, fake examples served on
+// loopback, stub SDK modules, and fakes for every command a deployment script would run against the host, which
+// print synthetic credentials wherever a script claims to protect the output. a deployment script runs on a PATH of
+// those fakes and a list of approved ordinary utilities alone, checked before it starts, so that a host command
+// without a fake does not resolve. they contact no controller, no network beyond loopback, and nothing outside their
+// temporary directories. they build only on linux, where the workflow runs; this file keeps the package present on
+// every platform.
 package integrationworkflow
```

**File**: `tests/integration-workflow/fixture_test.go` (modified, +18/-6)
```diff
@@ -6,6 +6,7 @@ import (
 	"bytes"
 	"context"
 	"errors"
+	"io"
 	"io/fs"
 	"os"
 	"os/exec"
@@ -102,6 +103,19 @@ type result struct {
 // run executes a command in its own process group and fails the test if any process in that group outlives it.
 // such a leftover is killed through the group, which holds only processes this test started.
 func run(t *testing.T, dir string, env []string, timeout time.Duration, name string, args ...string) result {
+	t.Helper()
+	var out bytes.Buffer
+	status, finished := execute(t, dir, env, timeout, &out, &out, name, args...)
+	if !finished {
+		t.Fatalf("'%s' did not finish within %s:\n%s", name, timeout, out.String())
+	}
+	t.Logf("'%s' exited with status %d:\n%s", name, status, out.String())
+	return result{status: status, output: out.String()}
+}
+
+// execute runs a command as run does, with its standard output and error going where given. it returns the exit
+// status, and false if the command was killed for running past the timeout.
+func execute(t *testing.T, dir string, env []string, timeout time.Duration, stdout, stderr io.Writer, name string, args ...string) (int, bool) {
 	t.Helper()
 	ctx, cancel := context.WithTimeout(context.Background(), timeout)
 	defer cancel()
@@ -111,17 +125,16 @@ func run(t *testing.T, dir string, env []string, timeout time.Duration, name str
 	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
 	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL) }
 	cmd.WaitDelay = 5 * time.Second
-	var out bytes.Buffer
-	cmd.Stdout = &out
-	cmd.Stderr = &out
+	cmd.Stdout = stdout
+	cmd.Stderr = stderr
 	err := cmd.Run()
 	pgid := cmd.Process.Pid
 	if syscall.Kill(-pgid, 0) == nil {
 		_ = syscall.Kill(-pgid, syscall.SIGKILL)
 		t.Errorf("processes started by '%s' outlived it", name)
 	}
 	if ctx.Err() != nil {
-		t.Fatalf("'%s' did not finish within %s:\n%s", name, timeout, out.String())
+		return -1, false
 	}
 	status := 0
 	var exitErr *exec.ExitError
@@ -130,8 +143,7 @@ func run(t *testing.T, dir string, env []string, timeout time.Duration, name str
 	} else if err != nil {
 		t.Fatalf("unable to run '%s': %v", name, err)
 	}
-	t.Logf("'%s' exited with status %d:\n%s", name, status, out.String())
-	return result{status: status, output: out.String()}
+	return status, true
 }
 
 // assertNoSecrets fails the test if the output contains any synthetic credential.
```

#### Recent Merged Pull Requests:
- **PR #1314** (2026-12-23): v2.0.13 (@michaelquigley)
- **PR #1312** (2026-12-18): Add the NetFoundry CLA check (@dovholuknf)
- **PR #1311** (closed): fix(sdk/python): unpack openziti.load() result in Listener (@Beehtrix)
- **PR #1302** (2026-12-11): use main not v1, remove unneeded lines when using main (@dovholuknf)
- **PR #1301** (2026-12-10): add .nfpreview.yml so pull request previews build only when the docs … (@dovholuknf)
- **PR #1300** (2026-12-09): V2012 namespace grants (@michaelquigley)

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

## X. stage 8: correct Node namespace lookup and eliminate streaming test timer race

**RULE**:
When implementing operations in `docs/journal/2026-12-22.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in openziti/zrok. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5f36a92b`: stage 8: correct Node namespace lookup and eliminate streaming test timer race. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/journal/2026-12-22.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- The intermittent `TestForwardingChecks` failure above is explained and fixed. The streaming check had a timer of its own beside the request's deadline, and the two could end in either order: a read ended by the deadline handed over the partial event before the timer reported it as incomplete. Both orders rejected the event, with different messages, and the fault control accepts only one. The check now reads exactly the first event's bytes with `io.ReadFull` under the request's deadline alone. Running the test alone does not show the race; 32 concurrent processes do.
- A namespace's token and its name are different things. The compose instance's public namespace has the token `public` and the DNS zone as its name, so the Node suite looks it up by `namespaceToken`. A stand-in controller that answers `public` for both hides a lookup by the wrong field.
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5f36a92b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
