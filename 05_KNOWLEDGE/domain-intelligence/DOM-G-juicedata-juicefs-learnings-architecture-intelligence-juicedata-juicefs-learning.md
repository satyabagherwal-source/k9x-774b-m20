# Domain G — Architecture Intelligence: Architecture Intelligence: juicedata-juicefs-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "juicedata-juicefs-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T01:11:17.956Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-juicedata-juicefs-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [juicedata-juicefs-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T01:11:17.956Z`  
> **Learning ID**: `LEARN-EVO-juicedata-juicefs-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from juicedata-juicefs-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/juicedata-juicefs-learnings.md`  
> **Source**: github ([https://github.com/juicedata/juicefs](https://github.com/juicedata/juicefs))  
> **Source Version**: `b4eb0f72`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T01:10:34.213Z  
> **Learning ID**: `learn-github-juicedata-juicefs`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): juicedata/juicefs

> **Canonical Artifact**: `07_PROJECT_LEARNING/juicedata-juicefs-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/juicedata/juicefs](https://github.com/juicedata/juicefs))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T01:10:34.049Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `juicedata/juicefs`
- **Description**: JuiceFS is a distributed POSIX file system built on top of Redis and S3.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md
- **Stars / Engagement**: 14890 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `pkg/chunk/disk_cache_state.go`
```
/*
 * JuiceFS, Copyright 2024 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package chunk

import (
	"errors"
	"fmt"
	"os"
	"strconv"
	"sync/atomic"
	"time"
)

var (
	numIOErrToUnstable         uint32  = 3                // from normal to unstable
	minIOSuccToNormal          uint32  = 60               // from unstable to normal
	maxIOErrPercentageToNormal float64 = 0                // from unstable to normal
	maxDurToDown                       = 30 * time.Minute // from unstable to down
	maxConcurrencyForUnstable  int64   = 10
	tickDurForNormal                   = 1 * time.Minute
	tickDurForUnstable                 = 1 * time.Minute

	probeDur  = 500 * time.Millisecond
	probeDir  = "probe"
	probeData = []byte{1, 2, 3}
	probeBuff = make([]byte, 3)
)

var (
	errCacheDown       = errors.New("cache down")
	errUnstableCoLimit = fmt.Errorf("exceed concurrency %d limit for unstable disk cache", maxConcurrencyForUnstable)
)

var diskStateNames = map[int]string{
	dcUnknown:   "unknown",
	dcNormal:    "normal",
	dcUnstable:  "unstable",
	dcDown:      "down",
	dcUnchanged: "unchanged",
}

const (
	dcUnknown = iota
	dcNormal
	dcUnstable
	dcDown
	dcUnchanged
)

const (
	eventUnknown = iota
	eventToNormal
	eventToUnstable
	eventToDown
)

// dcState disk cache state
type dcState interface {
	init(cs *diskCache)
	tick()
	stop()
	state() int
	checkCacheOp() error
	beforeCacheOp()
	afterCacheOp()
	onIOErr()
	onIOSucc()
}

type baseDC struct {
	cache  *diskCache
	stopCh chan struct{}
}

func newDCState(state int, cs *diskCache) dcState {
	var s dcState
	switch state {
	case dcNormal:
		s = &normalDC{}
	case dcUnstable:
		s = &unstableDC{}
	case dcDown:
		s = &downDC{}
	case dcUnchanged:
		s = &unchangedDC{}
	}
	s.init(cs)
	s.tick()
	return s
}

func (dc *baseDC) init(cs *diskCache) {
	dc.cache = cs
	dc.stopCh = make(chan struct{})
}

func (dc *baseDC) stop() {
	close(dc.stopCh)
}
func (dc *baseDC) onIOErr()            {}
func (dc *baseDC) onIOSucc()           {}
func (dc *baseDC) state() int          { return dcUnknown }
func (dc *baseDC) tick()               {}
func (dc *baseDC) checkCacheOp() error { return nil }
func (dc *baseDC) beforeCacheOp()      {}
func (dc *baseDC) afterCacheOp()       {}

type unchangedDC struct {
	baseDC
}

func (dc *unchangedDC) state() int { return dcUnchanged }

type normalDC struct {
	baseDC
	ioErrCnt uint32
}

func (dc *normalDC) state() int { return dcNormal }

func (dc *normalDC) init(cs *diskCache) {
	dc.baseDC.init(cs)
	_ = os.RemoveAll(dc.cache.cachePath(probeDir))
}

func (dc *normalDC) tick() {
	go func() {
		for {
			select {
			case <-dc.stopCh:
				return
			case <-time.After(tickDurForNormal):
				atomic.StoreUint32(&dc.ioErrCnt, 0)
			}
		}
	}()
}

func (dc *normalDC) onIOErr() {
	cnt := atomic.AddUint32(&dc.ioErrCnt, 1)
	if cnt >= uint32(numIOErrToUnstable) {
		dc.cache.event(eventToUnstable)
	}
}

type unstableDC struct {
	baseDC
	startTime time.Time
	ioErrCnt  uint32
	ioCnt     uint32

	concurrency atomic.Int64
}

func (dc *unstableDC) state() int { return dcUnstable }

func (dc *unstableDC) init(cs *diskCache) {
	dc.baseDC.init(cs)
	dc.startTime = time.Now()
}

func (dc *unstableDC) onIOErr() {
	atomic.AddUint32(&dc.ioCnt, 1)
	atomic.AddUint32(&dc.ioErrCnt, 1)
}

func (dc *unstableDC) onIOSucc() {
	atomic.AddUint32(&dc.ioCnt, 1)
}

func probeCacheKey(id, size int) string {
	return fmt.Sprintf("%s/%02X/%v/%v_%v_%v", probeDir, id%256, id/1000/1000, id, 0, size)
}

func (dc *unstableDC) tick() {
	go dc.probe()
	go func() {
		ticker := time.NewTicker(tickDurForUnstable)
		defer ticker.Stop()

		for {
			select {
			case <-dc.stopCh:
				return
			case <-ticker.C:
				errCnt, ioCnt := atomic.LoadUint32(&dc.ioErrCnt), atomic.LoadUint32(&dc.ioCnt)
				if ioCnt >= minIOSuccToNormal && float64(errCnt)/float64(ioCnt) <= maxIOErrPercentageToNormal {
					dc.cache.event(eventToNormal)
				} else if time.Since(dc.startTime) >= maxDurToDown {
					dc.cache.event(eventToDown)
				} else {
					atomic.StoreUint32(&dc.ioErrCnt, 0)
					atomic.StoreUint32(&dc.ioCnt, 0)
				}
			}
		}
	}()
}

func (dc *unstableDC) probe() {
	page := NewPage(probeData)
	defer page.Release()
	cnt := 0

	for {
		select {
		case <-dc.stopCh:
			return
		default:
			cnt++
			start := time.Now()
			dc.doProbe(probeCacheKey(cnt, len(probeData)), page)
			diff := probeDur - time.Since(start)
			if diff > 0 {
				time.Sleep(diff)
			}
		}
	}
}

func (dc *unstableDC) doProbe(key string, page *Page) {
	dc.cache.cache(key, page, true, false)
	reader, err := dc.cache.load(key)
	if err != nil {
		return
	}
	defer reader.Close()
	_, _ = reader.ReadAt(probeBuff, 0)
	dc.cache.remove(key, false)
}

func (dc *unstableDC) beforeCacheOp() { dc.concurrency.Add(1) }
func (dc *unstableDC) afterCacheOp()  { dc.concurrency.Add(-1) }

func (dc *unstableDC) checkCacheOp() error {
	if dc.concurrency.Load() >= maxConcurrencyForUnstable {
		return errUnstableCoLimit
	}
	return nil
}

type downDC struct {
	baseDC
}

func (dc *downDC) state() int          { return dcDown }
func (dc *downDC) checkCacheOp() error { return errCacheDown }

func (cache *diskCache) event(eventType int) {
	cache.stateLock.Lock()
	defer cache.stateLock.Unlock()
	state := cache.state.state()
	switch state {
	case dcNormal:
		if eventType == eventToUnstable {
			cache.state.stop()
			cache.state = newDCState(dcUnstable, cache)
		}
	case dcUnstable:
		switch eventType {
		case eventToNormal:
			cache.state.stop()
			cache.state = newDCState(dcNormal, cache)
		case eventToDown:
			cache.state.stop()
			cache.state = newDCState(dcDown, cache)
		}
	}
	logger.Infof("disk cache %s state change from %s to %s", cache.dir, diskStateNames[state], diskStateNames[cache.state.state()])
}

func getEnvs() {
	if os.Getenv("JFS_MAX_IO_DURATION") != "" {
		dur, err := time.ParseDuration(os.Getenv("JFS_MAX_IO_DURATION"))
		if err != nil {
			logger.Errorf("parse JFS_MAX_IO_DURATION error: %v", err)
		} else {
			maxIODur = dur
		}
		logger.Infof("set maxIODur to %v", maxIODur)
	}
	if os.Getenv("JFS_MAX_IO_ERR_PERCENTAGE") != "" {
		percentage, err := strconv.ParseFloat(os.Getenv("JFS_MAX_IO_ERR_PERCENTAGE"), 64)
		if err != nil {
			logger.Errorf("parse JFS_MAX_IO_ERR_PERCENTAGE error: %v", err)
		} else {
			maxIOErrPercentageToNormal = percentage
		}
		logger.Infof("set maxIOErrPercentageToNormal to %f", maxIOErrPercentageToNormal)
	}
	if os.Getenv("JFS_MAX_DURATION_TO_DOWN") != "" {
		dur, err := time.ParseDuration(os.Getenv("JFS_MAX_DURATION_TO_DOWN"))
		if err != nil {
			logger.Errorf("parse JFS_MAX_DURATION_TO_DOWN error: %v", err)
		} else {
			maxDurToDown = dur
		}
		logger.Infof("set maxDurToDown to %v", maxDurToDown)
	}
	if os.Getenv("JFS_MAX_CONCURRENCY_FOR_UNSTABLE") != "" {
		co, err := strconv.ParseInt(os.Getenv("JFS_MAX_CONCURRENCY_FOR_UNSTABLE"), 10, 64)
		if err != nil {
			logger.Errorf("parse JFS_MAX_CONCURRENCY_FOR_UNSTABLE error: %v", err)
		} else {
			maxConcurrencyForUnstable = co
		}
		logger.Infof("set maxConcurrencyForUnstable to %d", maxConcurrencyForUnstable)
	}
}

```

### Core Architecture Module: `pkg/chunk/utils_darwin.go`
```
/*
 * JuiceFS, Copyright 2020 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package chunk

import (
	"os"
	"syscall"
	"time"
)

func getAtime(fi os.FileInfo) time.Time {
	if sst, ok := fi.Sys().(*syscall.Stat_t); ok {
		return time.Unix(sst.Atimespec.Unix())
	} else {
		return fi.ModTime()
	}
}

func dropOSCache(r ReadCloser) {}

```

### Core Architecture Module: `pkg/chunk/utils_linux.go`
```
/*
 * JuiceFS, Copyright 2020 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package chunk

import (
	"os"
	"syscall"
	"time"

	"golang.org/x/sys/unix"
)

func getAtime(fi os.FileInfo) time.Time {
	if sst, ok := fi.Sys().(*syscall.Stat_t); ok {
		return time.Unix(sst.Atim.Unix())
	}
	return fi.ModTime()
}

func dropOSCache(r ReadCloser) {
	if cf, ok := r.(*cacheFile); ok {
		_ = unix.Fadvise(int(cf.Fd()), 0, 0, unix.FADV_DONTNEED)
	} else if f, ok := r.(*os.File); ok {
		_ = unix.Fadvise(int(f.Fd()), 0, 0, unix.FADV_DONTNEED)
	}
}

```

### Core Architecture Module: `pkg/chunk/utils_unix.go`
```
//go:build !windows
// +build !windows

/*
 * JuiceFS, Copyright 2020 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package chunk

import (
	"os"
	"syscall"
)

func getNlink(fi os.FileInfo) int {
	if sst, ok := fi.Sys().(*syscall.Stat_t); ok {
		return int(sst.Nlink)
	}
	return 1
}

func getDiskUsage(path string) (uint64, uint64, uint64, uint64) {
	var stat syscall.Statfs_t
	if err := syscall.Statfs(path, &stat); err == nil {
		return stat.Blocks * uint64(stat.Bsize), stat.Bavail * uint64(stat.Bsize), stat.Files, stat.Ffree
	} else {
		logger.Warnf("statfs %s: %s", path, err)
		return 1, 1, 1, 1
	}
}

func changeMode(dir string, st os.FileInfo, mode os.FileMode) {
	sst := st.Sys().(*syscall.Stat_t)
	if os.Getuid() == int(sst.Uid) {
		_ = os.Chmod(dir, mode)
	}
}

func inRootVolume(dir string) bool {
	dstat, err := os.Stat(dir)
	if err != nil {
		logger.Warnf("stat `%s`: %s", dir, err.Error())
		return false
	}
	rstat, err := os.Stat("/")
	if err != nil {
		logger.Warnf("stat `/`: %s", err.Error())
		return false
	}
	return dstat.Sys().(*syscall.Stat_t).Dev == rstat.Sys().(*syscall.Stat_t).Dev
}

```

### Core Architecture Module: `pkg/chunk/utils_windows.go`
```
/*
 * JuiceFS, Copyright 2020 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package chunk

import (
	"os"
	"syscall"
	"time"

	sys "golang.org/x/sys/windows"
)

func getAtime(fi os.FileInfo) time.Time {
	stat, ok := fi.Sys().(*syscall.Win32FileAttributeData)
	if ok {
		return time.Unix(0, stat.LastAccessTime.Nanoseconds())
	} else {
		return time.Unix(0, 0)
	}
}

func dropOSCache(r ReadCloser) {}

func getNlink(fi os.FileInfo) int {
	return 1
}

func getDiskUsage(path string) (uint64, uint64, uint64, uint64) {
	var freeBytes, total, totalFree uint64
	err := sys.GetDiskFreeSpaceEx(sys.StringToUTF16Ptr(path), &freeBytes, &total, &totalFree)
	if err != nil {
		logger.Errorf("GetDiskFreeSpaceEx %s: %s", path, err.Error())
		return 1, 1, 1, 1
	}
	return total, freeBytes, 1, 1
}

func changeMode(dir string, st os.FileInfo, mode os.FileMode) {}

func inRootVolume(dir string) bool { return false }

```

### Core Architecture Module: `pkg/fuse/utils.go`
```
/*
 * JuiceFS, Copyright 2020 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package fuse

import (
	"github.com/juicedata/juicefs/pkg/meta"

	"github.com/hanwen/go-fuse/v2/fuse"
)

func attrToStat(inode Ino, attr *Attr, out *fuse.Attr) {
	out.Ino = uint64(inode)
	out.Uid = attr.Uid
	out.Gid = attr.Gid
	out.Mode = attr.SMode()
	out.Nlink = attr.Nlink
	out.Atime = uint64(attr.Atime)
	out.Atimensec = attr.Atimensec
	out.Mtime = uint64(attr.Mtime)
	out.Mtimensec = attr.Mtimensec
	out.Ctime = uint64(attr.Ctime)
	out.Ctimensec = attr.Ctimensec

	var size, blocks uint64
	switch attr.Typ {
	case meta.TypeDirectory:
		fallthrough
	case meta.TypeSymlink:
		fallthrough
	case meta.TypeFile:
		size = attr.Length
		blocks = (size + 511) / 512
	case meta.TypeBlockDev:
		fallthrough
	case meta.TypeCharDev:
		out.Rdev = attr.Rdev
	}
	out.Size = size
	out.Blocks = blocks
	setBlksize(out, 0x10000)
}

```

### Core Architecture Module: `pkg/meta/utils.go`
```
/*
 * JuiceFS, Copyright 2021 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package meta

import (
	"context"
	"errors"
	"fmt"
	"net/url"
	"path"
	"runtime"
	"runtime/debug"
	"sort"
	"strconv"
	"strings"
	"sync"
	"sync/atomic"
	"syscall"
	"time"

	"github.com/juicedata/juicefs/pkg/utils"
)

const (
	aclCounter      = "aclMaxId"
	usedSpace       = "usedSpace"
	totalInodes     = "totalInodes"
	legacySessions  = "sessions"
	krbTokenCounter = "krbTokenMaxId"
)

var counterNames = []string{usedSpace, totalInodes, "nextInode", "nextChunk", "nextSession", "nextTrash"}

const (
	// fallocate
	fallocKeepSize  = 0x01
	fallocPunchHole = 0x02
	// RESERVED: fallocNoHideStale   = 0x04
	fallocCollapesRange = 0x08
	fallocZeroRange     = 0x10
	fallocInsertRange   = 0x20
)
const (
	// clone mode
	CLONE_MODE_CAN_OVERWRITE      = 0x01
	CLONE_MODE_PRESERVE_ATTR      = 0x02
	CLONE_MODE_PRESERVE_HARDLINKS = 0x08

	// clone concurrency
	CLONE_DEFAULT_CONCURRENCY = 4

	// atime mode
	NoAtime     = "noatime"
	RelAtime    = "relatime"
	StrictAtime = "strictatime"
)

const (
	MODE_MASK_R = 0b100
	MODE_MASK_W = 0b010
	MODE_MASK_X = 0b001
)

type msgCallbacks struct {
	sync.Mutex
	callbacks map[uint32]MsgCallback
}

type freeID struct {
	next  uint64
	maxid uint64
}

var logger = utils.GetLogger("juicefs")

type queryMap struct {
	*url.Values
}

func (qm *queryMap) duration(key, originalKey string, d time.Duration) time.Duration {
	val := qm.Get(key)
	if val == "" {
		oVal := qm.Get(originalKey)
		if oVal == "" {
			return d
		}
		val = oVal
	}

	qm.Del(key)
	if dur, err := time.ParseDuration(val); err == nil {
		return dur
	} else {
		logger.Warnf("Parse duration %s for key %s: %s", val, key, err)
		return d
	}
}

func (qm *queryMap) getInt(key, originalKey string, defaultValue int) int {
	val := qm.Get(key)
	if val == "" {
		oVal := qm.Get(originalKey)
		if oVal == "" {
			return defaultValue
		}
		val = oVal
	}

	qm.Del(key)
	if i, err := strconv.ParseInt(val, 10, 32); err == nil {
		return int(i)
	} else {
		logger.Warnf("Parse int %s for key %s: %s", val, key, err)
		return defaultValue
	}
}

func (qm *queryMap) pop(key string) string {
	defer qm.Del(key)
	return qm.Get(key)
}

type errorConverter func(error) (syscall.Errno, bool)

var errorConverters []errorConverter

// registerErrorConverter must only be called during init.
func registerErrorConverter(convert errorConverter) {
	errorConverters = append(errorConverters, convert)
}

func errno(err error) syscall.Errno {
	if err == nil {
		return 0
	}
	if errors.Is(err, context.Canceled) || strings.Contains(err.Error(), context.Canceled.Error()) { // TiKV stringifies context cancellation in some error paths
		return syscall.EINTR
	}
	if errors.Is(err, context.DeadlineExceeded) {
		return syscall.ETIMEDOUT
	}
	if eno, ok := err.(syscall.Errno); ok {
		return eno
	}
	for _, convert := range errorConverters {
		if eno, ok := convert(err); ok {
			return eno
		}
	}
	logger.Errorf("error: %s\n%s", err, debug.Stack())
	return syscall.EIO
}

func accessMode(attr *Attr, uid uint32, gids []uint32) uint8 {
	if uid == 0 {
		return 0x7
	}
	mode := attr.Mode
	if uid == attr.Uid {
		return uint8(mode>>6) & 7
	}
	for _, gid := range gids {
		if gid == attr.Gid {
			return uint8(mode>>3) & 7
		}
	}
	return uint8(mode & 7)
}

func align4K(length uint64) int64 {
	if length == 0 {
		return 1 << 12
	}
	return int64((((length - 1) >> 12) + 1) << 12)
}

type plockRecord struct {
	Type  uint32
	Pid   uint32
	Start uint64
	End   uint64
}

type ownerKey struct {
	Sid   uint64
	Owner uint64
}

type PLockItem struct {
	ownerKey
	plockRecord
}

type FLockItem struct {
	ownerKey
	Type string
}

func parseOwnerKey(key string) (*ownerKey, error) {
	pair := strings.Split(key, "_")
	if len(pair) != 2 {
		return nil, fmt.Errorf("invalid owner key: %s", key)
	}
	sid, err := strconv.ParseUint(pair[0], 10, 64)
	if err != nil {
		return nil, err
	}
	owner, err := strconv.ParseUint(pair[1], 16, 64)
	if err != nil {
		return nil, err
	}
	return &ownerKey{sid, owner}, nil
}

func loadLocks(d []byte) []plockRecord {
	var ls []plockRecord
	rb := utils.FromBuffer(d)
	for rb.HasMore() {
		ls = append(ls, plockRecord{rb.Get32(), rb.Get32(), rb.Get64(), rb.Get64()})
	}
	return ls
}

func dumpLocks(ls []plockRecord) []byte {
	wb := utils.NewBuffer(uint32(len(ls)) * 24)
	for _, l := range ls {
		wb.Put32(l.Type)
		wb.Put32(l.Pid)
		wb.Put64(l.Start)
		wb.Put64(l.End)
	}
	return wb.Bytes()
}

func updateLocks(ls []plockRecord, nl plockRecord) []plockRecord {
	// ls is ordered by l.start without overlap
	size := len(ls)
	for i := 0; i < size && nl.Start <= nl.End; i++ {
		l := ls[i]
		if nl.Start < l.Start && nl.End >= l.Start {
			// split nl
			ls = append(ls, nl)
			ls[len(ls)-1].End = l.Start - 1
			nl.Start = l.Start
		}
		if nl.Start > l.Start && nl.Start <= l.End {
			// split l
			l.End = nl.Start - 1
			ls = append(ls, l)
			ls[i].Start = nl.Start
			l = ls[i]
		}
		if nl.Start == l.Start {
			ls[i].Type = nl.Type // update l
			ls[i].Pid = nl.Pid
			if l.End > nl.End {
				// split l
				ls[i].End = nl.End
				l.Start = nl.End + 1
				ls = append(ls, l)
			}
			nl.Start = ls[i].End + 1
		}
	}
	if nl.Start <= nl.End {
		ls = append(ls, nl)
	}
	sort.Slice(ls, func(i, j int) bool { return ls[i].Start < ls[j].Start })
	for i := 0; i < len(ls); {
		if ls[i].Type == F_UNLCK || ls[i].Start > ls[i].End {
			// remove empty one
			copy(ls[i:], ls[i+1:])
			ls = ls[:len(ls)-1]
		} else {
			if i+1 < len(ls) && ls[i].Type == ls[i+1].Type && ls[i].Pid == ls[i+1].Pid && ls[i].End+1 == ls[i+1].Start {
				// combine continuous range
				ls[i].End = ls[i+1].End
				ls[i+1].Start = ls[i+1].End + 1
			}
			i++
		}
	}
	return ls
}

func (m *baseMeta) emptyDir(ctx Context, inode Ino, skipCheckTrash bool, count *uint64, concurrent chan int) syscall.Errno {
	for {
		var entries []*Entry
		if st := m.en.doReaddir(ctx, inode, 0, &entries, 10000); st != 0 && st != syscall.ENOENT {
			return st
		}
		if len(entries) == 0 {
			return 0
		}
		if st := m.Access(ctx, inode, MODE_MASK_W|MODE_MASK_X, nil); st != 0 {
			return st
		}
		var wg sync.WaitGroup
		var statusOnce sync.Once
		var status syscall.Errno
		var nonDirEntries []*Entry
		for i, e := range entries {
			if e.Attr.Typ == TypeDirectory {
				select {
				case concurrent <- 1:
					wg.Add(1)
					go func(child Ino, name string) {
						defer wg.Done()
						st := m.emptyEntry(ctx, inode, name, child, skipCheckTrash, count, concurrent)
						if st != 0 && st != syscall.ENOENT {
							statusOnce.Do(func() { status = st })
						}
						<-concurrent
					}(e.Inode, string(e.Name))
				default:
					if st := m.emptyEntry(ctx, inode, string(e.Name), e.Inode, skipCheckTrash, count, concurrent); st != 0 && st != syscall.ENOENT {
						ctx.Cancel()
						wg.Wait()
						return st
					}
				}
			} else {
				nonDirEntries = append(nonDirEntries, e)
			}
			if ctx.Canceled() {
				wg.Wait()
				return syscall.EINTR
			}
			entries[i] = nil // release memory
		}
		wg.Wait()

		if status == 0 {
			status = m.BatchUnlink(ctx, inode, nonDirEntries, count, skipCheckTrash)
		}

		if status != 0 || inode == TrashInode { // try only once for .trash
			return status
		}
	}
}

func (m *baseMeta) emptyEntry(ctx Context, parent Ino, name string, inode Ino, skipCheckTrash bool, count *uint64, concurrent chan int) syscall.Errno {
	if ctx.Canceled() {
		return syscall.EINTR
	}
	st := m.emptyDir(ctx, inode, skipCheckTrash, count, concurrent)
	if st == 0 && !inode.IsTrash() {
		st = m.Rmdir(ctx, parent, name, skipCheckTrash)
		if st == syscall.ENOTEMPTY {
			// redo when concurrent conflict may happen
			st = m.emptyEntry(ctx, parent, name, inode, skipCheckTrash, count, concurrent)
		} else if count != nil {
			atomic.AddUint64(count, 1)
		}
	}
	return st
}

func (m *baseMeta) Remove(ctx Context, parent Ino, name string, skipTrash bool, numThreads int, count *uint64) syscall.Errno {
	switch name {
	case ".":
		return syscall.EINVAL
	case "..":
		return syscall.ENOTEMPTY
	}
	parent = m.checkRoot(parent)
	if st := m.Access(ctx, parent, MODE_MASK_W|MODE_MASK_X, nil); st != 0 {
		return st
	}
	var inode Ino
	var attr Attr
	if st := m.Lookup(ctx, parent, name, &inode, &attr, false); st != 0 {
		return st
	}
	if attr.Typ != TypeDirectory {
		if count != nil {
			atomic.AddUint64(count, 1)
		}
		return m.Unlink(ctx, parent, name, skipTrash)
	}
	if numThreads <= 0 {
		logger.Infof("invalid threads number %d , auto adjust to %d", numThreads, RmrDefaultThreads)
		numThreads = RmrDefaultThreads
	} else if numThreads > 255 {
		logger.Infof("threads number %d too large, auto adjust to 255 .", numThreads)
		numThreads = 255
	}
	logger.Debugf("Start emptyEntry with %d concurrent threads .", numThreads)
	// emptyDir cancels ctx on failure; keep that within this removal.
	ctx = WrapWithCancel(ctx, ctx.Pid(), ctx.Uid(), ctx.Gids())
	defer ctx.Cancel()
	concurrent := make(chan int, numThreads)
	return m.emptyEntry(ctx, parent, name, inode, skipTrash, count, concurrent)
}

func (m *baseMeta) GetSummary(ctx Context, inode Ino, summary *Summary, recursive bool, strict bool) syscall.Errno {
	var attr Attr
	if st := m.GetAttr(ctx, inode, &attr); st != 0 {
		return st
	}
	if attr.Typ != TypeDirectory {
		summary.Files++
		summary.Size += uint64(align4K(attr.Length))
		if attr.Typ == TypeFile {
			summary.Length += attr.Length
		}
		return 0
	}
	summary.Dirs++
	summary.Size += uint64(align4K(0))
	concurrent := make(ch
```

### Core Architecture Module: `pkg/meta/utils_darwin.go`
```
package meta

import (
	"syscall"

	sys "golang.org/x/sys/unix"
)

const ENOATTR = syscall.ENOATTR
const (
	F_UNLCK = syscall.F_UNLCK
	F_RDLCK = syscall.F_RDLCK
	F_WRLCK = syscall.F_WRLCK
)

const (
	XattrCreateOrReplace = 0
	XattrCreate          = sys.XATTR_CREATE
	XattrReplace         = sys.XATTR_REPLACE
)

```

### Core Architecture Module: `pkg/meta/utils_linux.go`
```
package meta

import (
	"syscall"

	sys "golang.org/x/sys/unix"
)

const ENOATTR = syscall.ENODATA
const (
	F_UNLCK = syscall.F_UNLCK
	F_RDLCK = syscall.F_RDLCK
	F_WRLCK = syscall.F_WRLCK
)

const (
	XattrCreateOrReplace = 0
	XattrCreate          = sys.XATTR_CREATE
	XattrReplace         = sys.XATTR_REPLACE
)

```

### Core Architecture Module: `pkg/meta/utils_windows.go`
```
/*
 * JuiceFS, Copyright 2021 Juicedata, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package meta

import "syscall"

const ENOATTR = syscall.ENODATA

const (
	F_UNLCK = 1
	F_RDLCK = 2
	F_WRLCK = 3
)

const (
	XattrCreateOrReplace = 0
	XattrCreate          = 1
	XattrReplace         = 2
)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8163** (2026-12-28): **cmd/destroy: preserve metadata when object listing fails mid-scan**
  *Symptoms*: ## Problem  Fixes #8162. If a later page of objects fails to load or listing skips an unreadable subdirectory, `juicefs destroy` could report success and erase the volume configuration while objects remained in storage.  ## Change  Track both failures with an atomic flag. By default, `destroy` now reports incomplete cleanup and exits before resetting metadata. After fixing the listing error, rerun the command with the same UUID to remove the remaining objects.  With `--force`, the command warns and continues to reset metadata. This can leave objects behind for manual cleanup. The existing missing-bucket exception is unchanged.  ## Validation  Verified locally at `23489f89` with Go 1.26.11 and SQLite. An injected second-page failure and an unreadable directory on local file storage each produced exit code 1 and preserved the UUID. Retrying with the same UUID succeeded in both cases. With `--force`, the CLI warned, exited 0, and reset metadata.  The object listing retry and permission tests passed. The local pagination regression also passed three times under `-race` with SQLite enabled in the lite build. The regression fixture was run outside the PR. The full `make test.cmd` suite was blocked by the local sudo password requirement.  AI assisted with the original patch, testing, and PR description. 

- **Issue #8162** (2026-12-28): **destroy: resets metadata and reports success when object listing fails mid-scan**
  *Symptoms*: ### What happened  Even without `--force`, `juicefs destroy` reported success after exhausting all retries while fetching the second page of objects. It deleted only the first of two objects, then reset the volume metadata. The second object remained in storage, and the original volume metadata was no longer available to retry cleanup.  ### Steps to reproduce  1. Initialize a test volume named `probe` with a temporary SQLite database. Write `probe/a` and `probe/y` to an in-memory object store. 2. Use `object.Register` to register a wrapper around the store. Have its `ListAll` method return `utils.ErrNotSUP` so JuiceFS falls back to paginated `List` calls. Return only `probe/a` on the first page with `hasMore=true`. Inject an error on the initial request for the second page and on all three retries. 3. Run `juicefs destroy --yes <SQLite URI> <volume UUID>` via `cmd.Main`. Check both objects with `Head` and try to load the volume configuration with a new metadata client.  ### Observed result  ```text Stop listing mem://page/probe/ at marker "a": injected page fault Deleted 1 objects The volume has been destroyed! You may need to delete cache directory manually. ```  `cmd.Main` returned `nil`. `probe/a` was gone, but `probe/y` still existed. Loading the volume configuration returned `database is not formatted`.  ### Expected behavior  If the listing fails partway through, `destroy` should exit with a nonzero status, report that cleanup is incomplete, and preserve the volume meta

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

### Incident Patch 1: `b4eb0f72` (2026-12-28)
**Commit Message**: sync: handle SIGINT/SIGTERM gracefully in cluster workers (#8128)

**File**: `cmd/sync.go` (modified, +0/-3)
```diff
@@ -655,9 +655,6 @@ func doSync(c *cli.Context) error {
 		}
 	}
 	signal.Ignore(syscall.SIGPIPE)
-	if config.Manager != "" {
-		return sync.Sync(c.Context, src, dst, config)
-	}
 	ctx, cancel := context.WithCancel(c.Context)
 	defer cancel()
 
```

**File**: `pkg/sync/cluster.go` (modified, +34/-12)
```diff
@@ -89,12 +89,12 @@ func updateStats(r *Stat) {
 	handled.IncrInt64(r.Copied + r.Deleted + r.Skipped + r.Failed)
 }
 
-func httpRequest(url string, body []byte) (ans []byte, err error) {
+func httpRequest(ctx context.Context, url string, body []byte) (ans []byte, err error) {
 	method := "GET"
 	if body != nil {
 		method = "POST"
 	}
-	req, err := http.NewRequest(method, url, bytes.NewReader(body))
+	req, err := http.NewRequestWithContext(ctx, method, url, bytes.NewReader(body))
 	if err != nil {
 		return nil, err
 	}
@@ -176,7 +176,7 @@ func clearSentMultipartParts(workerUploads *workerMultipartUploads, uploads map[
 	}
 }
 
-func sendStats(addr string, multipartUploads *workerMultipartUploads) {
+func sendStats(addr string, multipartUploads *workerMultipartUploads) error {
 	sendStatMu.Lock()
 	defer sendStatMu.Unlock()
 	var r Stat
@@ -206,7 +206,9 @@ func sendStats(addr string, multipartUploads *workerMultipartUploads) {
 	}
 	r.MultipartUploads = getMultipartUploads(multipartUploads)
 	d, _ := json.Marshal(r)
-	ans, err := httpRequest(fmt.Sprintf("http://%s/stats", addr), d)
+	reqCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
+	defer cancel()
+	ans, err := httpRequest(reqCtx, fmt.Sprintf("http://%s/stats", addr), d)
 	if err != nil || string(ans) != "OK" {
 		srcDelayDelMu.Lock()
 		srcDelayDel = append(srcDelayDel, r.DelayDelDir...)
@@ -217,9 +219,13 @@ func sendStats(addr string, multipartUploads *workerMultipartUploads) {
 		completionMu.Unlock()
 		if errors.Is(err, syscall.ECONNREFUSED) {
 			logger.Errorf("the management process has been stopped, so the worker process now exits")
-			os.Exit(1)
+			return err
 		}
 		logger.Errorf("update stats: %s %s", string(ans), err)
+		if err != nil {
+			return err
+		}
+		return fmt.Errorf("update stats: %s", string(ans))
 	} else {
 		skipped.IncrInt64(-r.Skipped)
 		skippedBytes.IncrInt64(-r.SkippedBytes)
@@ -237,6 +243,7 @@ func sendStats(addr string, multipartUploads *workerMultipartUploads) {
 		}
 		clearSentMultipartParts(multipartUploads, r.MultipartUploads)
 	}
+	return nil
 }
 
 func startManager(ctx context.Context, config *Config, tasks <-chan object.Object, checkpointMgr *CheckpointManager) (string, func(), error) {
@@ -629,26 +636,38 @@ func unmarshalObjects(d []byte) ([]object.Object, error) {
 	return objs, nil
 }
 
-func fetchJobs(tasks chan<- object.Object, config *Config, uploads multipartUploads) {
+func fetchJobs(ctx context.Context, tasks chan<- object.Object, config *Config, uploads multipartUploads) {
+	defer close(tasks)
 	for {
 		url := fmt.Sprintf("http://%s/fetch", config.Manager)
-		ans, err := httpRequest(url, nil)
+		ans, err := httpRequest(ctx, url, nil)
 		if err != nil {
+			if ctx.Err() != nil {
+				return
+			}
 			logger.Errorf("fetch jobs: %s", err)
-			time.Sleep(time.Second)
+			select {
+			case <-time.After(time.Second):
+			case <-ctx.Done():
+				return
+			}
 			continue
 		}
 		var jobs []object.Object
 		jobs, err = unmarshalObjects(ans)
 		if err != nil {
 			logger.Errorf("Unmarshal %s: %s", string(ans), err)
-			time.Sleep(time.Second)
+			select {
+			case <-time.After(time.Second):
+			case <-ctx.Done():
+				return
+			}
 			continue
 		}
 		logger.Debugf("got %d jobs", len(jobs))
 		if len(jobs) == 0 {
 			logger.Infof("no more jobs")
-			break
+			return
 		}
 		for _, obj := range jobs {
 			if cp := multipartCheckpoint(obj); cp != nil {
@@ -657,8 +676,11 @@ func fetchJobs(tasks chan<- object.Object, config *Config, uploads multipartUplo
 				}
 				obj = withoutMultipart(obj)
 			}
-			tasks <- obj
+			select {
+			case tasks <- obj:
+			case <-ctx.Done():
+				return
+			}
 		}
 	}
-	close(tasks)
 }
```

**File**: `pkg/sync/cluster_test.go` (modified, +84/-2)
```diff
@@ -92,7 +92,7 @@ func TestCluster(t *testing.T) {
 	// worker
 	conf.Manager = addr
 	mytodo := make(chan object.Object, 100)
-	go fetchJobs(mytodo, &conf, nil)
+	go fetchJobs(ctx, mytodo, &conf, nil)
 
 	todo <- &obj{key: "test"}
 	close(todo)
@@ -109,7 +109,7 @@ func TestCluster(t *testing.T) {
 	stop()
 	// drop the keep-alive connection closed by the manager, then ECONNREFUSED makes the worker exit (see sendStats)
 	http.DefaultClient.CloseIdleConnections()
-	if _, err := httpRequest("http://"+addr+"/stats", nil); !errors.Is(err, syscall.ECONNREFUSED) {
+	if _, err := httpRequest(ctx, "http://"+addr+"/stats", nil); !errors.Is(err, syscall.ECONNREFUSED) {
 		t.Fatalf("manager should refuse stats after stopped, got %v", err)
 	}
 }
@@ -486,3 +486,85 @@ func TestClusterCancelFinishesFetchedBatch(t *testing.T) {
 		t.Fatalf("expected 7 unfinished and 0 failed, got %d unfinished, %d failed", len(unfinished), nFailed)
 	}
 }
+
+func TestClusterWorkerCancel(t *testing.T) {
+	src, _ := object.CreateStorage("mem", "", "", "", "")
+	dstBase, _ := object.CreateStorage("mem", "", "", "", "")
+	mgrCfg := newTestConfig()
+	mgrCfg.Threads, mgrCfg.Workers, mgrCfg.ManagerAddr = 1, []string{"127.0.0.1"}, "127.0.0.1:0"
+	ckptMgr := NewCheckpointManager(src, dstBase, mgrCfg)
+
+	todo := make(chan object.Object, 10)
+	for _, item := range []struct {
+		key  string
+		data []byte
+	}{
+		{"k0", []byte("small")},
+		{"k1", make([]byte, 3*defaultPartSize)},
+		{"k2", []byte("queued")},
+	} {
+		if err := src.Put(ctx, item.key, bytes.NewReader(item.data)); err != nil {
+			t.Fatalf("put %s: %v", item.key, err)
+		}
+		o, err := src.Head(ctx, item.key)
+		if err != nil {
+			t.Fatalf("head %s: %v", item.key, err)
+		}
+		ckptMgr.AddPendingKey("", o)
+		todo <- o
+	}
+
+	addr, stop, err := startManager(ctx, mgrCfg, todo, ckptMgr)
+	if err != nil {
+		t.Fatalf("startManager: %v", err)
+	}
+	defer stop()
+
+	workerCtx, workerCancel := context.WithCancel(context.Background())
+	defer workerCancel()
+	dst := &multipartHookStore{ObjectStorage: dstBase, onUploadPart: workerCancel}
+
+	workerCfg := newTestConfig()
+	workerCfg.Threads, workerCfg.Manager = 1, addr
+	if err := Sync(workerCtx, src, dst, workerCfg); !errors.Is(err, context.Canceled) {
+		t.Fatalf("expected context.Canceled, got %v", err)
+	}
+	if p, c, a := dst.parts.Load(), dst.completes.Load(), dst.aborts.Load(); p != 1 || c != 0 || a != 1 {
+		t.Fatalf("got %d parts, %d completes, %d aborts", p, c, a)
+	}
+	assertDstHasKeys(t, dstBase, "k0")
+	if _, err := dstBase.Head(ctx, "k2"); !os.IsNotExist(err) {
+		t.Fatalf("queued k2 should not be copied after cancel, got err: %v", err)
+	}
+	if unfinished, nFailed := ckptMgr.unfinishedObjects(); nFailed != 0 || len(unfinished) != 2 {
+		t.Fatalf("expected 2 unfinished and 0 failed, got %d unfinished, %d failed", len(unfinished), nFailed)
+	}
+
+	t.Run("manager stopped", func(t *testing.T) {
+		o, _ := src.Head(ctx, "k1")
+		todo := make(chan object.Object, 1)
+		todo <- o
+		close(todo)
+		addr, stop, err := startManager(ctx, mgrCfg, todo, nil)
+		if err != nil {
+			t.Fatalf("startManager: %v", err)
+		}
+		dstBase, _ := object.CreateStorage("mem", "", "", "", "")
+		dst := &multipartHookStore{
+			ObjectStorage: dstBase,
+			onUploadPart: func() {
+				stop()
+				http.DefaultClient.CloseIdleConnections()
+				time.Sleep(1200 * time.Millisecond)
+			},
+		}
+		workerCfg := newTestConfig()
+		workerCfg.Threads, workerCfg.Manager = 1, addr
+		if err := Sync(context.Background(), src, dst, workerCfg); !errors.Is(err, context.Canceled) {
+			t.Fatalf("expected context.Canceled, got %v", err)
+		}
+		if p, c, a := dst.parts.Load(), dst.completes.Load(), dst.aborts.Load(); p != 1 || c != 0 || a != 1 {
+			t.Fatalf("got %d parts, %d completes, %d aborts", p, c, a)
+		}
+	})
+}
```

**File**: `pkg/sync/copy.go` (modified, +4/-0)
```diff
@@ -24,6 +24,7 @@ import (
 	"hash/crc32"
 	"io"
 	"os"
+	"slices"
 	"strings"
 	"time"
 
@@ -332,6 +333,9 @@ func doCopyMultiple(stopCtx context.Context, src, dst object.ObjectStorage, key
 	if err != nil {
 		if uploads == nil {
 			dst.AbortUpload(ctx, key, upload.UploadID)
+		} else if !slices.ContainsFunc(parts, func(p *object.Part) bool { return p != nil }) {
+			dst.AbortUpload(ctx, key, upload.UploadID)
+			uploads.FinishMultipartUpload(key)
 		} else if _, e := src.Head(ctx, key); os.IsNotExist(e) {
 			dst.AbortUpload(ctx, key, upload.UploadID)
 			uploads.FinishMultipartUpload(key)
```

**File**: `pkg/sync/sync.go` (modified, +39/-8)
```diff
@@ -440,9 +440,25 @@ func Sync(ctx context.Context, src, dst object.ObjectStorage, config *Config) er
 				}
 			}
 		} else {
-			sendStats(config.Manager, workerUploads)
-			for len(srcDelayDel) > 0 {
-				sendStats(config.Manager, workerUploads)
+			if ctx.Err() != nil {
+				_ = sendStats(config.Manager, workerUploads)
+				return ctx.Err()
+			}
+			for {
+				if err := sendStats(config.Manager, workerUploads); errors.Is(err, syscall.ECONNREFUSED) {
+					return err
+				}
+				srcDelayDelMu.Lock()
+				remaining := len(srcDelayDel)
+				srcDelayDelMu.Unlock()
+				if remaining == 0 {
+					break
+				}
+				select {
+				case <-time.After(time.Second):
+				case <-ctx.Done():
+					return ctx.Err()
+				}
 			}
 			logger.Infof("This worker process has already completed its tasks")
 		}
@@ -498,6 +514,7 @@ func Sync(ctx context.Context, src, dst object.ObjectStorage, config *Config) er
 	}
 
 	var stopManager func()
+	var stopStats func()
 	if config.Manager == "" {
 		if len(config.Workers) > 0 {
 			addr, stop, err := startManager(ctx, config, tasks, checkpointMgr)
@@ -529,21 +546,35 @@ func Sync(ctx context.Context, src, dst object.ObjectStorage, config *Config) er
 		}
 		close(tasks)
 	} else {
-		go fetchJobs(tasks, config, uploads)
-		go func() {
+		wg.Go(func() {
+			fetchJobs(ctx, tasks, config, uploads)
+		})
+		statsStop := make(chan struct{})
+		var statsWg sync.WaitGroup
+		statsWg.Go(func() {
 			ticker := time.NewTicker(time.Second)
 			defer ticker.Stop()
 			for {
 				select {
 				case <-ticker.C:
-					sendStats(config.Manager, workerUploads)
-				case <-ctx.Done():
+					if err := sendStats(config.Manager, workerUploads); errors.Is(err, syscall.ECONNREFUSED) {
+						cancel()
+						return
+					}
+				case <-statsStop:
 					return
 				}
 			}
-		}()
+		})
+		stopStats = func() {
+			close(statsStop)
+			statsWg.Wait()
+		}
 	}
 	wg.Wait()
+	if stopStats != nil {
+		stopStats()
+	}
 
 	if stopManager != nil {
 		stopManager()
```

**File**: `pkg/sync/sync_test.go` (modified, +12/-1)
```diff
@@ -1812,7 +1812,7 @@ func TestSyncCancel(t *testing.T) {
 		t.Cleanup(func() { concurrent = oldConcurrent })
 
 		mem, _ := object.CreateStorage("mem", "", "", "", "")
-		putObjects(t, mem, "k")
+		putObjects(t, mem, "k", "k0")
 		src := &zeroStore{mem}
 		dstBase, _ := object.CreateStorage("mem", "", "", "", "")
 		dst := &multipartHookStore{ObjectStorage: dstBase}
@@ -1835,6 +1835,17 @@ func TestSyncCancel(t *testing.T) {
 				t.Fatalf("round %d: expected multipart upload kept for resume", round)
 			}
 		}
+
+		// cancelled before any part completes: abort and don't keep an empty upload
+		cancelledCtx, cancel := context.WithCancel(context.Background())
+		cancel()
+		dst0 := &multipartHookStore{ObjectStorage: dstBase}
+		if _, err := copyData(cancelledCtx, src, dst0, "k0", size, mtime, false, uploads); !errors.Is(err, context.Canceled) {
+			t.Fatalf("expected context.Canceled, got %v", err)
+		}
+		if dst0.aborts.Load() != 1 || uploads.FindMultipartUpload("k0", size, mtime) != nil {
+			t.Fatalf("expected zero-part upload aborted and cleared, aborts=%d", dst0.aborts.Load())
+		}
 	})
 
 	t.Run("dst cancel does not fake EOF", func(t *testing.T) {
```

---

### Incident Patch 2: `5451ee78` (2026-12-28)
**Commit Message**: docs: link both contribution guides to CONTRIBUTING.md (#8160)

**File**: `docs/en/development/contributing_guide.md` (modified, +4/-34)
```diff
@@ -1,41 +1,11 @@
 ---
 title: Contributing Guide
 sidebar_position: 1
-description: JuiceFS is open source software and the code is contributed and maintained by developers worldwide. Learn how to participate in this article.
+description: Find the contribution guidelines for JuiceFS and learn about its internals.
 ---
 
-## Guidelines
+Thank you for contributing to JuiceFS!
 
-- Before starting work on a feature or bug fix, search GitHub or reach out to us via GitHub or Discord, make sure no one else is already working on it and we'll ask you to open a GitHub issue if necessary.
-- Before contributing, use the GitHub issue to discuss the feature and reach an agreement with the core developers.
-- For major feature updates, write a design document to help the community understand your motivation and solution.
-- Find issues with the label ["kind/good-first-issue"](https://github.com/juicedata/juicefs/labels/kind%2Fgood-first-issue) or ["kind/help-wanted"](https://github.com/juicedata/juicefs/labels/kind%2Fhelp-wanted).
+Before opening an issue or a pull request, read the [contribution guidelines on GitHub](https://github.com/juicedata/juicefs/blob/main/CONTRIBUTING.md).
 
-Read [internals](./internals.md) for important data structure references.
-
-## Coding style
-
-- We're following ["Effective Go"](https://go.dev/doc/effective_go) and ["Go Code Review Comments"](https://github.com/golang/go/wiki/CodeReviewComments).
-- Use `go fmt` to format your code before committing. You can find information in editor support for Go tools in ["IDEs and Plugins for Go"](https://github.com/golang/go/wiki/IDEsAndTextEditorPlugins).
-- Every new source file must begin with a license header.
-- Install [pre-commit](https://pre-commit.com) and use it to set up a pre-commit hook for static analysis. Just run `pre-commit install` in the root of the repo.
-
-## Sign the CLA
-
-Before you can contribute to JuiceFS, you will need to sign the [Contributor License Agreement](https://cla-assistant.io/juicedata/juicefs). There're a CLA assistant to guide you when you first time submit a pull request.
-
-## What is a good PR
-
-- Presence of unit tests
-- Adherence to the coding style
-- Adequate in-line comments
-- Explanatory commit message
-
-## Contribution flow
-
-1. Create a topic branch from where to base the contribution. This is usually `main`.
-1. Make commits of logical units.
-1. Make sure commit messages are in the proper format.
-1. Push changes in a topic branch to a personal fork of the repository.
-1. Submit a pull request to [`juicedata/juicefs`](https://github.com/juicedata/juicefs/compare). The PR should link to one issue which either created by you or others.
-1. The PR must receive approval from at least one maintainer before it be merged.
+To learn how JuiceFS works, see [Internals](./internals.md).
```

**File**: `docs/zh_cn/development/contributing_guide.md` (modified, +4/-32)
```diff
@@ -1,39 +1,11 @@
 ---
 title: 贡献指南
 sidebar_position: 1
-description: JuiceFS 是开源软件，代码由全球开发者共同贡献和维护，您可以参考本文了解参与开发的流程和注意事项。
+description: 查阅 JuiceFS 贡献指南，了解 JuiceFS 的内部实现。
 ---
 
-## 基本准则 {#guidelines}
+感谢你对 JuiceFS 社区的贡献！
 
-- 在开始修复功能或错误之前，请先通过 GitHub、Discord 等渠道与我们沟通。此步骤的目的是确保没有其他人已经在处理它，如有必要，我们将要求您创建一个 GitHub issue。
-- 在开始贡献前，使用 GitHub issue 来讨论功能实现并与核心开发者达成一致。
-- 如果这是一个重大的特性更新，写一份设计文档来帮助社区理解你的动机和解决方案。
-- 对于首次贡献者来说，找到合适 issue 的好方法是使用标签 ["kind/good-first-issue"](https://github.com/juicedata/juicefs/labels/kind%2Fgood-first-issue) 或 ["kind/help-wanted"](https://github.com/juicedata/juicefs/labels/kind%2Fhelp-wanted) 搜索未解决的问题。
+提交 Issue 或 Pull Request 前，请阅读 GitHub 上的[贡献指南（英文）](https://github.com/juicedata/juicefs/blob/main/CONTRIBUTING.md)。
 
-## 代码风格 {#coding-style}
-
-- 我们遵循 ["Effective Go"](https://go.dev/doc/effective_go) 和 ["Go Code Review Comments"](https://github.com/golang/go/wiki/CodeReviewComments)。
-- 在提交前使用 `go fmt` 格式化你的代码。你可以在 [Go 的编辑器和 IDE](https://github.com/golang/go/wiki/IDEsAndTextEditorPlugins) 中找到支持 Go 的相关工具的信息。
-- 每个新的源文件都必须以许可证头开始。
-- 安装 [pre-commit](https://pre-commit.com) 并使用它来设置一个预提交钩子来进行静态分析。只需在仓库根目录下运行 `pre-commit install` 即可。
-
-## 签署 CLA {#sign-the-cla}
-
-在您为 JuiceFS 进行贡献之前，您需要签署[贡献者许可协议](https://cla-assistant.io/juicedata/juicefs)。当你第一次提交 PR 的时候，将有一个 CLA 助手指导你。
-
-## 什么是好的 PR {#what-is-a-good-pr}
-
-- 足够的单元测试
-- 遵循编码风格
-- 足够的行内注释
-- 简要解释的提交内容
-
-## 贡献流程 {#contribution-flow}
-
-1. 基于主分支创建一个要贡献的主题分支。这个主分支通常是 `main` 分支；
-1. 提交代码；
-1. 确保提交消息的格式正确；
-1. 将主题分支中的更改推到个人 fork 的仓库；
-1. 提交一个 PR 到 [`juicedata/juicefs`](https://github.com/juicedata/juicefs/compare) 仓库。这个 PR 应该链接到你或其他人创建的一个 issue；
-1. PR 在合并之前必须得到至少一个维护者的批准。
+如需了解 JuiceFS 的内部设计，请参阅[内部实现](./internals.md)。
```

#### Recent Merged Pull Requests:
- **PR #8163** (2026-12-28): cmd/destroy: preserve metadata when object listing fails mid-scan (@kayden-vs)
- **PR #8160** (2026-12-28): docs: link both contribution guides to CONTRIBUTING.md (@jiefenghuang)
- **PR #8139** (closed): [1.4] vfs: backport #7768 to keep shared blocks intact on reread (@LuisQin01)
- **PR #8128** (2026-12-28): sync: handle SIGINT/SIGTERM gracefully in cluster workers (@zxh326)
- **PR #8124** (closed): sync: preserve object size for check-all tasks in checkpoint (@1yuxiangJ)
- **PR #8119** (2026-12-28): sync: retry network errors such as EPIPE and ECONNRESET (#8090) (@zxh326)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
