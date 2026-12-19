# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: mvanhorn-last30days-skill-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mvanhorn-last30days-skill-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T14:18:22.457Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mvanhorn-last30days-skill-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mvanhorn-last30days-skill-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T14:18:22.457Z`  
> **Learning ID**: `LEARN-EVO-mvanhorn-last30days-skill-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mvanhorn-last30days-skill-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mvanhorn-last30days-skill-learnings.md`  
> **Source**: github ([https://github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill))  
> **Source Version**: `1a95be48`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T14:17:56.230Z  
> **Learning ID**: `learn-github-mvanhorn-last30days-skill`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mvanhorn/last30days-skill

> **Canonical Artifact**: `07_PROJECT_LEARNING/mvanhorn-last30days-skill-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T14:17:56.074Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mvanhorn/last30days-skill`
- **Description**: The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 85807 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `mcp/internal/engine/cache_lock.go`
```
package engine

import (
	"fmt"
	"os"
	"path/filepath"
	"time"
)

const cacheLockTimeout = 5 * time.Second

func openPublicationLock(cacheDir string, wait bool) (*os.File, error) {
	if err := verifyPrivateDir(filepath.Dir(cacheDir)); err != nil {
		return nil, err
	}
	file, err := openNoFollowFile(cacheDir+".lock", os.O_CREATE|os.O_RDWR, 0o600)
	if err != nil {
		return nil, err
	}
	if wait {
		err = lockCacheFile(file)
	} else {
		var locked bool
		locked, err = tryLockCacheFile(file)
		if !locked && err == nil {
			_ = file.Close()
			return nil, nil
		}
	}
	if err != nil {
		_ = file.Close()
		return nil, err
	}
	return file, nil
}

func lockCacheFile(file *os.File) error {
	deadline := time.Now().Add(cacheLockTimeout)
	for {
		locked, err := tryLockCacheFile(file)
		if err != nil {
			return err
		}
		if locked {
			return nil
		}
		remaining := time.Until(deadline)
		if remaining <= 0 {
			return fmt.Errorf("cache lock unavailable after %s: %w", cacheLockTimeout, os.ErrDeadlineExceeded)
		}
		time.Sleep(min(25*time.Millisecond, remaining))
	}
}

```

### Core Architecture Module: `mcp/internal/engine/cache_lock_other.go`
```
//go:build !darwin && !dragonfly && !freebsd && !illumos && !linux && !netbsd && !openbsd && !windows

package engine

import (
	"fmt"
	"os"
	"runtime"
)

func tryLockCacheFile(file *os.File) (bool, error) {
	return false, fmt.Errorf("cache locking is unsupported on %s", runtime.GOOS)
}

```

### Core Architecture Module: `mcp/internal/engine/cache_lock_unix.go`
```
//go:build darwin || dragonfly || freebsd || illumos || linux || netbsd || openbsd

package engine

import (
	"errors"
	"os"
	"syscall"
)

func tryLockCacheFile(file *os.File) (bool, error) {
	err := syscall.Flock(int(file.Fd()), syscall.LOCK_EX|syscall.LOCK_NB)
	if errors.Is(err, syscall.EWOULDBLOCK) || errors.Is(err, syscall.EAGAIN) || errors.Is(err, syscall.EINTR) {
		return false, nil
	}
	return err == nil, err
}

```

### Core Architecture Module: `mcp/internal/engine/cache_lock_windows.go`
```
package engine

import (
	"os"
	"syscall"
	"unsafe"
)

var lockFileEx = syscall.NewLazyDLL("kernel32.dll").NewProc("LockFileEx")

func tryLockCacheFile(file *os.File) (bool, error) {
	const exclusiveLock = 0x00000002
	const failImmediately = 0x00000001
	const lockViolation = syscall.Errno(33)
	var overlapped syscall.Overlapped
	result, _, err := lockFileEx.Call(file.Fd(), exclusiveLock|failImmediately, 0, 1, 0, uintptr(unsafe.Pointer(&overlapped)))
	if result == 0 {
		if err == lockViolation {
			return false, nil
		}
		return false, err
	}
	return true, nil
}

```

### Core Architecture Module: `mcp/internal/engine/cache_security_acl.go`
```
package engine

import "strings"

const (
	windowsSystemSID         = "S-1-5-18"
	windowsAdministratorsSID = "S-1-5-32-544"

	// Access mask bits that allow modifying, deleting, or taking control of a
	// cached directory or Python file on Windows:
	// FILE_WRITE_DATA (0x2) | FILE_APPEND_DATA (0x4) | FILE_WRITE_EA (0x10) |
	// FILE_DELETE_CHILD (0x40) | FILE_WRITE_ATTRIBUTES (0x100) |
	// DELETE (0x10000) | WRITE_DAC (0x40000) | WRITE_OWNER (0x80000) |
	// GENERIC_ALL (0x10000000) | GENERIC_WRITE (0x40000000).
	windowsUntrustedWriteMask uint32 = 0x500D0156
)

func buildPrivateWindowsSDDL(userSID, ownerSID string) string {
	var b strings.Builder
	b.WriteString("D:P")
	if userSID != "" {
		b.WriteString("(A;OICI;FA;;;")
		b.WriteString(userSID)
		b.WriteString(")")
	}
	if ownerSID != "" &&
		!strings.EqualFold(ownerSID, userSID) &&
		!strings.EqualFold(ownerSID, windowsSystemSID) &&
		!strings.EqualFold(ownerSID, windowsAdministratorsSID) {
		b.WriteString("(A;OICI;FA;;;")
		b.WriteString(ownerSID)
		b.WriteString(")")
	}
	b.WriteString("(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)")
	return b.String()
}

func isTrustedWindowsTrusteeSID(trusteeSID, userSID, ownerSID string) bool {
	if trusteeSID == "" {
		return false
	}
	return (userSID != "" && strings.EqualFold(trusteeSID, userSID)) ||
		(ownerSID != "" && strings.EqualFold(trusteeSID, ownerSID)) ||
		strings.EqualFold(trusteeSID, windowsSystemSID) ||
		strings.EqualFold(trusteeSID, windowsAdministratorsSID)
}

func hasUntrustedWindowsWriteAccess(mask uint32) bool {
	return mask&windowsUntrustedWriteMask != 0
}

```

### Core Architecture Module: `mcp/internal/engine/cache_security_other.go`
```
//go:build !darwin && !dragonfly && !freebsd && !illumos && !linux && !netbsd && !openbsd && !windows

package engine

import (
	"errors"
	"fmt"
	"os"
	"path/filepath"
)

func cacheParentDir(baseDir string) string {
	return filepath.Join(filepath.Clean(baseDir), cacheSubdir)
}

func mkdirPrivate(path string) error {
	return os.Mkdir(path, 0o700)
}

func ensurePrivateParentDir(parent string) error {
	if err := os.MkdirAll(parent, 0o700); err != nil {
		return err
	}
	return verifyPrivateDir(parent)
}

func verifyPrivateDir(path string) error {
	info, err := os.Lstat(path)
	if err != nil {
		return err
	}
	if info.Mode()&os.ModeSymlink != 0 {
		return fmt.Errorf("engine: refusing symlink cache directory %s", path)
	}
	if !info.IsDir() {
		return fmt.Errorf("engine: cache path %s is not a directory", path)
	}
	return nil
}

func verifyOwnedRegularFile(info os.FileInfo, path string) error {
	if info.Mode()&os.ModeSymlink != 0 || !info.Mode().IsRegular() {
		return fmt.Errorf("engine: refusing non-regular cache file %s", path)
	}
	return nil
}

func openNoFollowFile(path string, flag int, perm os.FileMode) (*os.File, error) {
	if info, err := os.Lstat(path); err == nil {
		if err := verifyOwnedRegularFile(info, path); err != nil {
			return nil, err
		}
	} else if !errors.Is(err, os.ErrNotExist) {
		return nil, err
	}
	file, err := os.OpenFile(path, flag, perm)
	if err != nil {
		return nil, err
	}
	info, err := file.Stat()
	if err != nil {
		_ = file.Close()
		return nil, err
	}
	if !info.Mode().IsRegular() {
		_ = file.Close()
		return nil, fmt.Errorf("engine: refusing non-regular cache file %s", path)
	}
	return file, nil
}

func openRootRegularNoFollow(root *os.Root, cacheDir, nativeRel string) (*os.File, error) {
	fullPath := filepath.Join(cacheDir, nativeRel)
	linfo, err := root.Lstat(nativeRel)
	if err != nil {
		return nil, err
	}
	if err := verifyOwnedRegularFile(linfo, fullPath); err != nil {
		return nil, err
	}
	file, err := root.Open(nativeRel)
	if err != nil {
		return nil, err
	}
	info, err := file.Stat()
	if err != nil {
		_ = file.Close()
		return nil, err
	}
	if err := verifyOwnedRegularFile(info, fullPath); err != nil {
		_ = file.Close()
		return nil, err
	}
	return file, nil
}

```

### Core Architecture Module: `mcp/internal/engine/cache_security_unix.go`
```
//go:build darwin || dragonfly || freebsd || illumos || linux || netbsd || openbsd

package engine

import (
	"fmt"
	"os"
	"path/filepath"
	"syscall"
)

func cacheParentDir(baseDir string) string {
	return filepath.Join(filepath.Clean(baseDir), fmt.Sprintf("%s-%d", cacheSubdir, os.Geteuid()))
}

func mkdirPrivate(path string) error {
	return os.Mkdir(path, 0o700)
}

func ensurePrivateParentDir(parent string) error {
	if err := os.MkdirAll(parent, 0o700); err != nil {
		return err
	}
	return verifyPrivateDir(parent)
}

func verifyPrivateDir(path string) error {
	info, err := os.Lstat(path)
	if err != nil {
		return err
	}
	if info.Mode()&os.ModeSymlink != 0 {
		return fmt.Errorf("engine: refusing symlink cache directory %s", path)
	}
	if !info.IsDir() {
		return fmt.Errorf("engine: cache path %s is not a directory", path)
	}
	st, ok := info.Sys().(*syscall.Stat_t)
	if !ok {
		return fmt.Errorf("engine: unable to verify owner of %s", path)
	}
	if st.Uid != uint32(os.Geteuid()) {
		return fmt.Errorf("engine: cache directory %s is not owned by current user", path)
	}
	if info.Mode().Perm()&0o022 != 0 {
		return fmt.Errorf("engine: cache directory %s is writable by group or others (mode %04o)", path, info.Mode().Perm())
	}
	return nil
}

func verifyOwnedRegularFile(info os.FileInfo, path string) error {
	if !info.Mode().IsRegular() {
		return fmt.Errorf("engine: refusing non-regular cache file %s", path)
	}
	st, ok := info.Sys().(*syscall.Stat_t)
	if !ok {
		return fmt.Errorf("engine: unable to verify owner of %s", path)
	}
	if st.Uid != uint32(os.Geteuid()) {
		return fmt.Errorf("engine: cache file %s is not owned by current user", path)
	}
	return nil
}

func openNoFollowFile(path string, flag int, perm os.FileMode) (*os.File, error) {
	openFlags := flag | syscall.O_NOFOLLOW
	if flag&(os.O_WRONLY|os.O_RDWR) == 0 {
		openFlags |= syscall.O_NONBLOCK
	}
	file, err := os.OpenFile(path, openFlags, perm)
	if err != nil {
		return nil, err
	}
	info, err := file.Stat()
	if err != nil {
		_ = file.Close()
		return nil, err
	}
	if err := verifyOwnedRegularFile(info, path); err != nil {
		_ = file.Close()
		return nil, err
	}
	return file, nil
}

func openRootRegularNoFollow(root *os.Root, cacheDir, nativeRel string) (*os.File, error) {
	file, err := root.OpenFile(nativeRel, os.O_RDONLY|syscall.O_NONBLOCK|syscall.O_NOFOLLOW, 0)
	if err != nil {
		return nil, err
	}
	info, err := file.Stat()
	if err != nil {
		_ = file.Close()
		return nil, err
	}
	if err := verifyOwnedRegularFile(info, filepath.Join(cacheDir, nativeRel)); err != nil {
		_ = file.Close()
		return nil, err
	}
	return file, nil
}

```

### Core Architecture Module: `mcp/internal/engine/cache_security_windows.go`
```
package engine

import (
	"errors"
	"fmt"
	"os"
	"os/user"
	"path/filepath"
	"strings"
	"syscall"
	"unsafe"
)

const (
	fileAttributeReparsePoint = 0x0400

	sddlRevision1 = 1

	seFileObject            = 1
	ownerSecurityInfo       = 0x00000001
	daclSecurityInfo        = 0x00000004
	seDACLPresent    uint16 = 0x0004

	aclSizeInformationClass = 2
	accessAllowedACEType    = 0
	accessDeniedACEType     = 1

	tokenOwnerInfoClass = 4
)

var (
	modAdvapi32                              = syscall.NewLazyDLL("advapi32.dll")
	procConvertStringSecurityDescriptorToSDW = modAdvapi32.NewProc("ConvertStringSecurityDescriptorToSecurityDescriptorW")
	procGetNamedSecurityInfoW                = modAdvapi32.NewProc("GetNamedSecurityInfoW")
	procGetSecurityInfo                      = modAdvapi32.NewProc("GetSecurityInfo")
	procGetSecurityDescriptorControl         = modAdvapi32.NewProc("GetSecurityDescriptorControl")
	procGetAclInformation                    = modAdvapi32.NewProc("GetAclInformation")
	procGetAce                               = modAdvapi32.NewProc("GetAce")
)

type windowsTokenOwner struct {
	Owner *syscall.SID
}

type windowsACLSizeInformation struct {
	AceCount      uint32
	AceBytesInUse uint32
	AceBytesFree  uint32
}

type windowsACEHeader struct {
	AceType  byte
	AceFlags byte
	AceSize  uint16
}

type windowsAccessAllowedACE struct {
	Header   windowsACEHeader
	Mask     uint32
	SidStart uint32
}

func sanitizeUserScope(raw string) string {
	var b strings.Builder
	for _, r := range raw {
		if (r >= 'a' && r <= 'z') || (r >= 'A' && r <= 'Z') || (r >= '0' && r <= '9') || r == '.' || r == '_' || r == '-' {
			b.WriteRune(r)
		}
	}
	return b.String()
}

func currentWindowsTokenSIDs() (string, string, error) {
	token, err := syscall.OpenCurrentProcessToken()
	if err != nil {
		return "", "", fmt.Errorf("engine: open process token: %w", err)
	}
	defer func() { _ = token.Close() }()

	tu, err := token.GetTokenUser()
	if err != nil || tu == nil || tu.User.Sid == nil {
		return "", "", fmt.Errorf("engine: read token user SID: %w", err)
	}
	userSID, err := tu.User.Sid.String()
	if err != nil {
		return "", "", fmt.Errorf("engine: format token user SID: %w", err)
	}

	ownerSID := userSID
	var needed uint32
	_ = syscall.GetTokenInformation(token, tokenOwnerInfoClass, nil, 0, &needed)
	if needed > 0 {
		buf := make([]byte, needed)
		if err := syscall.GetTokenInformation(token, tokenOwnerInfoClass, &buf[0], needed, &needed); err == nil {
			to := (*windowsTokenOwner)(unsafe.Pointer(&buf[0]))
			if to.Owner != nil {
				if s, sErr := to.Owner.String(); sErr == nil && s != "" {
					ownerSID = s
				}
			}
		}
	}
	return userSID, ownerSID, nil
}

func cacheParentDir(baseDir string) string {
	scope := ""
	if userSID, _, err := currentWindowsTokenSIDs(); err == nil {
		scope = sanitizeUserScope(userSID)
	}
	if scope == "" {
		if u, err := user.Current(); err == nil && u != nil {
			scope = sanitizeUserScope(u.Uid)
			if scope == "" {
				scope = sanitizeUserScope(u.Username)
			}
		}
	}
	if scope == "" {
		scope = sanitizeUserScope(os.Getenv("USERNAME"))
	}
	if scope == "" {
		return filepath.Join(filepath.Clean(baseDir), cacheSubdir)
	}
	return filepath.Join(filepath.Clean(baseDir), fmt.Sprintf("%s-%s", cacheSubdir, scope))
}

func isReparsePoint(info os.FileInfo) bool {
	if info.Mode()&os.ModeSymlink != 0 {
		return true
	}
	if attr, ok := info.Sys().(*syscall.Win32FileAttributeData); ok {
		return attr.FileAttributes&fileAttributeReparsePoint != 0
	}
	return false
}

func mkdirPrivate(path string) error {
	userSID, ownerSID, err := currentWindowsTokenSIDs()
	if err != nil {
		return err
	}
	sddl := buildPrivateWindowsSDDL(userSID, ownerSID)
	sddlPtr, err := syscall.UTF16PtrFromString(sddl)
	if err != nil {
		return err
	}
	var sd uintptr
	r1, _, callErr := procConvertStringSecurityDescriptorToSDW.Call(
		uintptr(unsafe.Pointer(sddlPtr)),
		uintptr(sddlRevision1),
		uintptr(unsafe.Pointer(&sd)),
		0,
	)
	if r1 == 0 {
		return fmt.Errorf("engine: build private Windows security descriptor: %w", callErr)
	}
	defer func() { _, _ = syscall.LocalFree(syscall.Handle(sd)) }()

	pathPtr, err := syscall.UTF16PtrFromString(path)
	if err != nil {
		return err
	}
	sa := syscall.SecurityAttributes{
		Length:             uint32(unsafe.Sizeof(syscall.SecurityAttributes{})),
		SecurityDescriptor: sd,
	}
	if err := syscall.CreateDirectory(pathPtr, &sa); err != nil {
		return &os.PathError{Op: "mkdir", Path: path, Err: err}
	}
	return nil
}

func ensurePrivateParentDir(parent string) error {
	if err := os.MkdirAll(filepath.Dir(parent), 0o700); err != nil {
		return err
	}
	if err := mkdirPrivate(parent); err != nil && !errors.Is(err, os.ErrExist) && !errors.Is(err, syscall.ERROR_ALREADY_EXISTS) {
		return err
	}
	return verifyPrivateDir(parent)
}

func verifyWindowsObjectSecurity(path string) error {
	pathPtr, err := syscall.UTF16PtrFromString(path)
	if err != nil {
		return err
	}
	var (
		ownerSIDPtr *syscall.SID
		dacl        uintptr
		sd          uintptr
	)
	status, _, _ := procGetNamedSecurityInfoW.Call(
		uintptr(unsafe.Pointer(pathPtr)),
		uintptr(seFileObject),
		uintptr(ownerSecurityInfo|daclSecurityInfo),
		uintptr(unsafe.Pointer(&ownerSIDPtr)),
		0,
		uintptr(unsafe.Pointer(&dacl)),
		0,
		uintptr(unsafe.Pointer(&sd)),
	)
	if status != 0 {
		return fmt.Errorf("engine: read Windows security info for %s: %w", path, syscall.Errno(status))
	}
	defer func() { _, _ = syscall.LocalFree(syscall.Handle(sd)) }()
	return verifyWindowsSecurityDescriptor(path, ownerSIDPtr, dacl, sd)
}

func verifyWindowsHandleSecurity(handle syscall.Handle, path string) error {
	var (
		ownerSIDPtr *syscall.SID
		dacl        uintptr
		sd          uintptr
	)
	status, _, _ := procGetSecurityInfo.Call(
		uintptr(handle),
		uintptr(seFileObject),
		uintptr(ownerSecurityInfo|daclSecurityInfo),
		uintptr(unsafe.Pointer(&ownerSIDPtr)),
		0,
		uintptr(unsafe.Pointer(&dacl)),
		0,
		uintptr(unsafe.Pointer(&sd)),
	)
	if status != 0 {
		return fmt.Errorf("engine: read Windows handle security info for %s: %w", path, syscall.Errno(status))
	}
	defer func() { _, _ = syscall.LocalFree(syscall.Handle(sd)) }()
	return verifyWindowsSecurityDescriptor(path, ownerSIDPtr, dacl, sd)
}

func verifyWindowsSecurityDescriptor(path string, ownerSIDPtr *syscall.SID, dacl, sd uintptr) error {
	userSID, tokenOwnerSID, err := currentWindowsTokenSIDs()
	if err != nil {
		return err
	}
	if ownerSIDPtr == nil {
		return fmt.Errorf("engine: cache path %s has no owner SID", path)
	}
	objOwner, err := ownerSIDPtr.String()
	if err != nil {
		return fmt.Errorf("engine: decode owner SID for %s: %w", path, err)
	}
	if !strings.EqualFold(objOwner, userSID) && !strings.EqualFold(objOwner, tokenOwnerSID) {
		return fmt.Errorf("engine: cache path %s is owned by unexpected principal %s", path, objOwner)
	}

	var (
		control uint16
		rev     uint32
	)
	r1, _, callErr := procGetSecurityDescriptorControl.Call(
		sd,
		uintptr(unsafe.Pointer(&control)),
		uintptr(unsafe.Pointer(&rev)),
	)
	if r1 == 0 {
		return fmt.Errorf("engine: inspect security descriptor control for %s: %w", path, callErr)
	}
	if control&seDACLPresent == 0 || dacl == 0 {
		return fmt.Errorf("engine: cache path %s has a null or missing DACL", path)
	}

	var aclSize windowsACLSizeInformation
	r1, _, callErr = procGetAclInformation.Call(
		dacl,
		uintptr(unsafe.Pointer(&aclSize)),
		uintptr(unsafe.Sizeof(aclSize)),
		uintptr(aclSizeInformationClass),
	)
	if r1 == 0 {
		return fmt.Errorf("engine: read DACL size for %s: %w", path, callErr)
	}

	minACESize := uint16(unsafe.Sizeof(windowsAccessAllowedACE{}))
	for i := uint32(0); i < aclSize.AceCount; i++ {
		var hdr *windowsACEHeader
		r1, _, callErr = procGetAce.Call(dacl, uintptr(i), uintptr(unsafe.Pointer(&hdr)))
		if r1 == 0 || hdr == nil {
			return fmt.Errorf("engine: read DACL entry %d for %s: %w", i, path, callErr)
		}
		if hdr.AceType == accessDeniedACEType {
			continue
		}
		if hdr.AceType != accessAllowedACEType {
			return fmt.Errorf("engine: cache path %s has unsupported ACE type %d", path, hdr.AceType)
		}
		if hdr.AceSize < minACESize {
			return fmt.Errorf("engine: cache path %s has malformed ACE size %d", path, hdr.AceSize)
		}
		ace := (*windowsAccessAllowedACE)(unsafe.Pointer(hdr))
		trustee := (*syscall.SID)(unsafe.Pointer(&ace.SidStart))
		trusteeSID, err := trustee.String()
		if err != nil {
			return fmt.Errorf("engine: decode ACE trustee SID for %s: %w", path, err)
		}
		if !isTrustedWindowsTrusteeSID(trusteeSID, userSID, tokenOwnerSID) && hasUntrustedWindowsWriteAccess(ace.Mask) {
			return fmt.Errorf("engine: cache path %s grants write access to untrusted principal %s (mask 0x%08x)", path, trusteeSID, ace.Mask)
		}
	}
	return nil
}

func verifyPrivateDir(path string) error {
	info, err := os.Lstat(path)
	if err != nil {
		return err
	}
	if isReparsePoint(info) {
		return fmt.Errorf("engine: refusing symlink or junction cache directory %s", path)
	}
	if !info.IsDir() {
		return fmt.Errorf("engine: cache path %s is not a directory", path)
	}
	return verifyWindowsObjectSecurity(path)
}

func verifyOwnedRegularFile(info os.FileInfo, path string) error {
	if isReparsePoint(info) || !info.Mode().IsRegular() {
		return fmt.Errorf("engine: refusing non-regular cache file %s", path)
	}
	return verifyWindowsObjectSecurity(path)
}

func openNoFollowFile(path string, flag int, perm os.FileMode) (*os.File, error) {
	if info, err := os.Lstat(path); err == nil {
		if err := verifyOwnedRegularFile(info, path); err != nil {
			return nil, err
		}
	} else if !errors.Is(err, os.ErrNotExist) {
		return nil, err
	}
	file, err := os.OpenFile(path, flag, perm)
	if err != nil {
		return nil, err
	}
	info, err := file.Stat()
	if err != nil {
		_ = file.Close()
		return nil, err
	}
	if !info.Mode().IsRegular() {
		_ = file.Close()
		return nil, fmt.Errorf("engine: refusing non-regular cache file %s", path)
	}
	if err := verifyWindowsHandleSecurity(syscall.Handle(file.Fd()), path); err != nil {
		_ = fi
```

### Core Architecture Module: `mcp/internal/engine/cache_staging.go`
```
package engine

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
	"strings"
)

func prepareCacheStage(src fs.FS, cacheDir, version string) (string, *os.File, error) {
	publication, err := openPublicationLock(cacheDir, true)
	if err != nil {
		return "", nil, fmt.Errorf("engine: lock cache staging: %w", err)
	}
	defer publication.Close()
	if err := reclaimCacheStages(cacheDir); err != nil {
		return "", nil, fmt.Errorf("engine: reclaim cache staging: %w", err)
	}
	if verifyCachedTree(src, cacheDir, version) {
		return "", nil, nil
	}
	owner, err := os.CreateTemp(filepath.Dir(cacheDir), filepath.Base(cacheDir)+".tmp-*.lock")
	if err != nil {
		return "", nil, fmt.Errorf("engine: create staging ownership file: %w", err)
	}
	stage := strings.TrimSuffix(owner.Name(), ".lock")
	locked, err := tryLockCacheFile(owner)
	if !locked && err == nil {
		err = errors.New("new staging ownership file is already locked")
	}
	if err == nil {
		err = mkdirPrivate(stage)
	}
	if err != nil {
		_ = owner.Close()
		_ = os.Remove(owner.Name())
		return "", nil, fmt.Errorf("engine: create cache staging: %w", err)
	}
	return stage, owner, nil
}

// Registration and reclamation both hold the publication lock. A stage's
// separate ownership lock stays held until extraction and publication finish.
func reclaimCacheStages(cacheDir string) error {
	parent := filepath.Dir(cacheDir)
	entries, err := os.ReadDir(parent)
	if err != nil {
		return err
	}
	prefix := filepath.Base(cacheDir) + ".tmp-"
	for _, entry := range entries {
		if !entry.Type().IsRegular() || !strings.HasPrefix(entry.Name(), prefix) || !strings.HasSuffix(entry.Name(), ".lock") {
			continue
		}
		path := filepath.Join(parent, entry.Name())
		owner, err := openNoFollowFile(path, os.O_RDWR, 0o600)
		if errors.Is(err, os.ErrNotExist) {
			continue
		}
		if err != nil {
			return err
		}
		locked, err := tryLockCacheFile(owner)
		if err != nil || !locked {
			_ = owner.Close()
			if err != nil {
				return err
			}
			continue
		}
		err = os.RemoveAll(strings.TrimSuffix(path, ".lock"))
		_ = owner.Close()
		if err != nil {
			return err
		}
		if err := os.Remove(path); err != nil && !errors.Is(err, os.ErrNotExist) {
			return err
		}
	}
	return nil
}

```

### Core Architecture Module: `mcp/internal/engine/embed.go`
```
// Package engine wraps the vendored Python last30days engine. The engine
// is embedded at build time via //go:embed and extracted into a per-user
// cache directory on first use, then invoked through python3 in a
// subprocess. Consumers should call EnsureUserCache to materialize the
// engine and Run to execute it.
package engine

import (
	"embed"
	"io/fs"
)

// EngineSourceDir is the embed root inside the binary. scripts/sync-engine.sh
// mirrors skills/last30days/scripts/ into this directory before each build.
// The all: prefix preserves files starting with "." or "_" so the .gitkeep
// anchor file survives - without it the embed would error before sync runs.
//
//go:embed all:vendored
var vendored embed.FS

// EngineFS returns the embedded engine as a filesystem rooted at the
// vendored/ directory contents (so callers see "last30days.py" at the
// root, not "vendored/last30days.py").
func EngineFS() (fs.FS, error) {
	return fs.Sub(vendored, "vendored")
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1546** (2026-11-21): **fix: attach_comments unpacks 2 values from a 3-tuple, so host-lane comments never attach**
  *Symptoms*: ### Summary  `attach_comments` unpacks two values from `_attach_comments`, which returns three, so every host-lane / Arctic comment attach raises `ValueError: too many values to unpack (expected 2)`. The exception is swallowed by `except Exception` in `reddit_envelope.py`, logged only as `host thread comments failed: ValueError`, so threads come back with no `top_comments` and the report never quotes community comments. One-line fix included below.  ### Steps to Reproduce  Precondition: Reddit's JSON endpoints return HTTP 403 "blocked by network security" from this network, so the host lane is used instead of the built-in session/site-search paths.  1. Build a host envelope of real threads (schema `last30days-reddit-threads/1`), e.g. 15 URLs of the form `https://www.reddit.com/r/openwrt/comments/<id>/` 2. Run:  ```bash python3 scripts/last30days.py "openwrt" --quick --search reddit \     --reddit-threads threads.json --emit=json --json-profile=raw ```  3. stderr shows: `[reddit] host thread comments failed: ValueError` 4. stdout has threads (title / score / num_comments / date) but no `top_comments` anywhere.  Direct call reproduces it without the engine:  ```python from lib import reddit_hydrate items = reddit_hydrate.hydrate(refs, topic="openwrt", depth="quick", comments=False, deadline=deadline).items reddit_hydrate.attach_comments(items, "quick", deadline) ```  ### Expected Behavior  Threads hydrated through the Arctic/host lane should get comments attached (`top_comments

- **Issue #1351** (2026-12-11): **ChatGPT Work installation blocked: “skill did not pass the safety scan” (v3.31.0)**
  *Symptoms*: ### Summary  Hi, I’m trying to install last30days inside ChatGPT Work and would appreciate help confirming whether this environment is supported.  ChatGPT’s installation agent downloaded the skill and attempted to save it as a personal skill. The save was rejected with: “invalid push content: skill did not pass the safety scan”.  I’m new to GitHub, so the technical details below come from the installation agent. The rejection does not identify a specific file or behaviour, and I’m not claiming that the project is unsafe.  Could you please confirm whether installation inside ChatGPT Work is supported and, if so, whether there is a compatible package or a known fix? If this needs investigation by OpenAI instead, please let me know.  ### Steps to Reproduce  1. In ChatGPT Work, ask the agent to install https://github.com/mvanhorn/last30days-skill using its instructions. 2. The agent downloaded the main branch at commit 7efc0ef764765ed9ceff5ce1204462b35b89d680. The skill identified itself as v3.31.0. 3. The agent prepared skills/last30days for ChatGPT’s personal-skill installation process. 4. Basic skill-format validation passed, and the Python engine’s --help command completed successfully. 5. Saving the skill failed repeatedly. The underlying response was: “invalid push content: skill did not pass the safety scan”.  Important reproduction details: - This was an agent-assisted installation inside ChatGPT Work, not the documented npx installation on my computer. - The agent adapte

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

### Incident Patch 1: `50796793` (2026-12-19)
**Commit Message**: Fix source dates, Threads engagement, DripStack parsing and GitHub owner selection (#1942)

Co-authored-by: Matt Van Horn <[REDACTED_EMAIL]>

**File**: `changelog.d/1746.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+DripStack keeps usable articles when other rows have malformed fields and recognizes numeric publication dates during search.
```

**File**: `changelog.d/1748.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Pinterest now filters pins by their creation date in UTC and keeps undated pins.
```

**File**: `changelog.d/1755.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Instagram keyword searches keep reels with unreadable timestamps alongside dated matches and use the UTC day for valid timestamps.
```

**File**: `changelog.d/1789.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Threads now counts replies, reposts and quotes from nested post data. An explicit zero on the post still takes precedence.
```

**File**: `changelog.d/1793.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+GitHub account and repository lookups now ignore platform links such as Apps, Marketplace, Sponsors and Notifications.
```

**File**: `skills/last30days/scripts/lib/dripstack.py` (modified, +35/-15)
```diff
@@ -24,13 +24,12 @@
 from __future__ import annotations
 
 import datetime
-import json
 import re
 import sys
 import urllib.parse
 from typing import Any
 
-from . import http
+from . import dates, http
 
 _BASE_URL = "https://dripstack.xyz"
 _SEARCH_URL = f"{_BASE_URL}/api/v1/search"
@@ -52,10 +51,24 @@ def _log(msg: str) -> None:
         print(f"[DripStack] {msg}", file=sys.stderr)
 
 
-def _get_json(url: str, timeout: int = 20) -> dict[str, Any]:
+def _get_json(url: str, timeout: int = 20) -> Any:
     return http.get(url, headers={"User-Agent": _UA}, timeout=timeout, retries=2)
 
 
+def _published_day(value: Any) -> str | None:
+    # Compact calendar dates may arrive as JSON numbers instead of strings.
+    if isinstance(value, int) and 10_000_000 <= value <= 99_999_999:
+        value = str(value)
+    published = dates.parse_date(value)
+    return published.date().isoformat() if published else None
+
+
+def _text(value: Any) -> str:
+    if isinstance(value, (str, int, float)) and not isinstance(value, bool):
+        return str(value).strip()
+    return ""
+
+
 def search_dripstack(
     topic: str,
     from_date: str | None = None,
@@ -87,12 +100,14 @@ def search_dripstack(
         _log(f"search failed for '{topic}': {e}")
         return []
 
-    items = data.get("items") or []
+    if not isinstance(data, dict) or not isinstance(data.get("items"), list):
+        return []
+    items = [item for item in data["items"] if isinstance(item, dict)]
     if from_date or to_date:
         windowed = []
         dropped = 0
         for item in items:
-            published = str(item.get("publishedAt") or "")[:10]
+            published = _published_day(item.get("publishedAt"))
             if published and from_date and published < from_date:
                 dropped += 1
                 continue
@@ -123,12 +138,15 @@ def parse_dripstack_response(
     """
     parsed: list[dict[str, Any]] = []
     for i, item in enumerate(items):
-        title = (item.get("title") or "").strip()
-        subtitle = (item.get("subtitle") or "").strip()
-        snippet_text = (item.get("snippet") or "").strip()
-        pub_slug = (item.get("publicationSlug") or "").strip()
-        post_slug = (item.get("slug") or "").strip()
-        published_at = (item.get("publishedAt") or "")[:10] or None
+        if not isinstance(item, dict):
+            continue
+        title = _text(item.get("title"))
+        subtitle = _text(item.get("subtitle"))
+        snippet_text = _text(item.get("snippet"))
+        pub_slug = item.get("publicationSlug")
+        pub_slug = pub_slug.strip() if isinstance(pub_slug, str) else ""
+        post_slug = _text(item.get("slug"))
+        published_at = _published_day(item.get("publishedAt"))
 
         tweet = _TWEET_PUBLICATION.fullmatch(pub_slug)
         if tweet and _TWEET_ID.fullmatch(post_slug):
@@ -141,13 +159,15 @@ def parse_dripstack_response(
         raw_score = item.get("relevanceScore", 0)
         try:
             relevance = round(min(1.0, max(0.0, float(raw_score) / 100.0)), 2)
-        except (TypeError, ValueError):
+        except (TypeError, ValueError, OverflowError):
             relevance = 0.5
 
-        why_parts = item.get("whyMatched") or []
+        why_parts = item.get("whyMatched")
+        if not isinstance(why_parts, list):
+            why_parts = [why_parts]
         why_clean = [
-            w for w in why_parts
-            if "RRF" not in w and "Hybrid" not in w
+            w.strip() for w in why_parts
+            if isinstance(w, str) and w.strip() and "RRF" not in w and "Hybrid" not in w
         ]
         why_relevant = "; ".join(why_clean) if why_clean else f"DripStack newsletter match for: {query}"
 
```

**File**: `skills/last30days/scripts/lib/instagram.py` (modified, +7/-20)
```diff
@@ -215,25 +215,8 @@ def _parse_date(item: Dict[str, Any]) -> Optional[str]:
     Handles taken_at as ISO string (e.g. "2026-02-26T16:00:00.000Z")
     or unix timestamp.
     """
-    ts = item.get("taken_at")
-    if not ts:
-        return None
-
-    if isinstance(ts, str):
-        try:
-            dt = datetime.fromisoformat(ts.replace("Z", "+00:00"))
-            return dt.strftime("%Y-%m-%d")
-        except (ValueError, TypeError):
-            pass
-        if len(ts) >= 10 and not ts.strip().isdigit():
-            return ts[:10]
-
-    try:
-        return dates.timestamp_to_date(int(ts))
-    except (ValueError, TypeError):
-        pass
-
-    return None
+    published = dates.parse_date(item.get("taken_at"))
+    return published.date().isoformat() if published else None
 
 
 def _extract_hashtags(caption_text: str) -> List[str]:
@@ -797,7 +780,11 @@ def search_instagram(
 
     items = _parse_items(raw_items, core_topic)
 
-    in_range = [i for i in items if i["date"] and from_date <= i["date"] <= to_date]
+    # Google discovery requires a verified date. Keyword hits may stay undated.
+    in_range = [
+        item for item in items
+        if (from_date <= item["date"] <= to_date if item["date"] else not used_google_fallback)
+    ]
     out_of_range = len(items) - len(in_range)
     if used_google_fallback:
         items = in_range
```

**File**: `skills/last30days/scripts/lib/pinterest.py` (modified, +24/-6)
```diff
@@ -7,9 +7,9 @@
 API docs: https://scrapecreators.com/docs
 """
 
-import re
-import sys
-from typing import Any, Dict, List, Optional, Set
+from datetime import timezone
+from email.utils import parsedate_to_datetime
+from typing import Any, Dict, List, Optional
 
 from . import auth_safety, dates, http, log
 
@@ -41,6 +41,22 @@ def _log(msg: str):
     log.source_log("Pinterest", msg, tty_only=False)
 
 
+def _created_day(value: Any) -> Optional[str]:
+    """Read a pin's UTC day, including Pinterest's RFC 2822 timestamps."""
+    published = dates.parse_date(value)
+    if published:
+        return published.date().isoformat()
+    if not isinstance(value, str):
+        return None
+    try:
+        published = parsedate_to_datetime(value)
+        if published.tzinfo is not None:
+            published = published.astimezone(timezone.utc)
+        return published.date().isoformat()
+    except (ValueError, TypeError, OverflowError):
+        return None
+
+
 def _parse_items(raw_items: List[Dict[str, Any]], core_topic: str) -> List[Dict[str, Any]]:
     """Parse raw Pinterest items into normalized dicts.
 
@@ -77,6 +93,7 @@ def _parse_items(raw_items: List[Dict[str, Any]], core_topic: str) -> List[Dict[
 
         items.append({
             "pin_id": pin_id,
+            "date": _created_day(raw.get("created_at")),
             "description": description,
             "url": url,
             "author": author_name,
@@ -147,9 +164,10 @@ def search_pinterest(
 
     raw_items = data.get("pins") or data.get("results") or data.get("data") or data.get("items") or []
 
-    raw_items = raw_items[:config["results_per_page"]]
-
-    items = _parse_items(raw_items, core_topic)
+    items = [
+        item for item in _parse_items(raw_items, core_topic)
+        if item["date"] is None or from_date <= item["date"] <= to_date
+    ][:config["results_per_page"]]
 
     items.sort(key=lambda x: x["engagement"]["saves"], reverse=True)
 
```

---

### Incident Patch 2: `488c25e0` (2026-12-18)
**Commit Message**: fix(cli): keep the previous report if writing its replacement fails (#1912)

Co-authored-by: Rudy Celekli <[REDACTED_EMAIL]>
Co-authored-by: Matt Van Horn <[REDACTED_EMAIL]>

**File**: `.github/workflows/validate.yml` (modified, +3/-0)
```diff
@@ -58,6 +58,9 @@ jobs:
       - name: Check installed CLI discovery on Windows
         run: uv run pytest tests/test_health_probe_taxonomy.py tests/test_windows_printing_press_path.py
 
+      - name: Check report replacement and Windows access permissions
+        run: uv run pytest tests/test_atomic_rendered_output.py
+
   eval:
     runs-on: ubuntu-latest
     permissions:
```

**File**: `changelog.d/+atomic-explicit-output.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+If writing a new report with `--output` fails, the previous report stays intact. Thanks to [@rudycelekli](https://github.com/rudycelekli) for [#1708](https://github.com/mvanhorn/last30days-skill/pull/1708).
```

**File**: `skills/last30days/scripts/last30days.py` (modified, +29/-12)
```diff
@@ -15,7 +15,9 @@
 import re
 import signal
 import sqlite3
+import stat
 import sys
+import tempfile
 import time
 import uuid
 from collections.abc import Callable, Iterator
@@ -59,7 +61,7 @@ def ensure_supported_python(version_info: tuple[int, int, int] | object | None =
 sys.path.insert(0, str(SCRIPT_DIR))
 
 from lib import company_resolve, competitors as competitors_mod, corpus, dates, discovery_handoff, env, fetch_memo, freshness, health, html_render, http, patents, permission_preflight, person, pipeline, proxy, reddit, reddit_arctic, reddit_discover, reddit_envelope, reddit_health, reddit_search, reddit_session, registers, render, report_checklist, schema, shortform_envelope, subproc, treg, ui, web_search_keyless, x_envelope, yahoo_finance
-from lib.private_files import replace_private_text
+from lib.private_files import preserve_report_access, replace_private_text, replace_staged_file
 
 atexit.register(subproc.cleanup_children)
 
@@ -453,17 +455,32 @@ def save_rendered_output(
 ) -> Path:
     out_path = Path(output_file).expanduser().resolve()
     _ensure_output_directory(out_path.parent, private=private)
-    if private and out_path.exists():
-        out_path.chmod(0o600)
-    fd = os.open(
-        out_path,
-        os.O_CREAT | os.O_TRUNC | os.O_WRONLY,
-        0o600 if private else 0o644,
-    )
-    with os.fdopen(fd, "w", encoding="utf-8") as handle:
-        handle.write(rendered_content)
-    if private:
-        out_path.chmod(0o600)
+    try:
+        original = out_path.stat()
+    except FileNotFoundError:
+        original = None
+    if original is not None:
+        if not stat.S_ISREG(original.st_mode):
+            with os.fdopen(os.open(out_path, os.O_WRONLY), "w", encoding="utf-8") as handle:
+                handle.write(rendered_content)
+            return out_path
+        # Rename checks directory permissions, so check write access without truncating.
+        os.close(os.open(out_path, os.O_WRONLY | getattr(os, "O_NONBLOCK", 0)))
+
+    with tempfile.TemporaryDirectory(dir=out_path.parent, prefix=".report-") as staging_dir:
+        target = Path(staging_dir) / "output"
+        fd = os.open(
+            target,
+            os.O_CREAT | os.O_EXCL | os.O_WRONLY,
+            0o600 if private else 0o644,
+        )
+        with os.fdopen(fd, "w", encoding="utf-8") as handle:
+            if private:
+                target.chmod(0o600)
+            handle.write(rendered_content)
+        if original is not None and not private:
+            preserve_report_access(out_path, target, original)
+        replace_staged_file(target, out_path)
     return out_path
 
 
```

**File**: `skills/last30days/scripts/lib/private_files.py` (modified, +73/-13)
```diff
@@ -4,6 +4,7 @@
 import os
 import secrets
 import stat
+import sys
 import tempfile
 import time
 from pathlib import Path
@@ -182,6 +183,77 @@ def _resolve_parent_only(path: Path, *, allow_root_owner: bool = False) -> Path:
     return resolved
 
 
+def _copy_windows_dacl(source: Path, target: Path) -> None:
+    """Apply the old file's discretionary access list before publishing the new file."""
+    import ctypes
+    from ctypes import wintypes
+
+    security = ctypes.WinDLL("advapi32", use_last_error=True)
+    get = security.GetFileSecurityW
+    get.argtypes = (wintypes.LPCWSTR, wintypes.DWORD, ctypes.c_void_p,
+                    wintypes.DWORD, ctypes.POINTER(wintypes.DWORD))
+    put = security.SetFileSecurityW
+    put.argtypes = (wintypes.LPCWSTR, wintypes.DWORD, ctypes.c_void_p)
+    dacl = 0x00000004  # DACL_SECURITY_INFORMATION
+    size = wintypes.DWORD()
+    get(str(source), dacl, None, 0, ctypes.byref(size))
+    if not size.value:
+        raise ctypes.WinError(ctypes.get_last_error())
+    descriptor = ctypes.create_string_buffer(size.value)
+    if not get(str(source), dacl, descriptor, size, ctypes.byref(size)):
+        raise ctypes.WinError(ctypes.get_last_error())
+    if not put(str(target), dacl, descriptor):
+        raise ctypes.WinError(ctypes.get_last_error())
+
+
+def preserve_report_access(source: Path, target: Path, original: os.stat_result) -> None:
+    """Preserve sharing on a non-private report or fail before replacing it."""
+    if sys.platform == "win32":
+        _copy_windows_dacl(source, target)
+        return
+
+    staged = target.stat()
+    if (staged.st_uid, staged.st_gid) != (original.st_uid, original.st_gid):
+        os.chown(target, original.st_uid, original.st_gid)
+    target.chmod(stat.S_IMODE(original.st_mode))
+    if sys.platform == "darwin":
+        import ctypes
+
+        copyfile = ctypes.CDLL(None, use_errno=True).copyfile
+        copyfile.argtypes = (ctypes.c_char_p, ctypes.c_char_p, ctypes.c_void_p, ctypes.c_uint)
+        if copyfile(os.fsencode(source), os.fsencode(target), None, 1):  # COPYFILE_ACL
+            code = ctypes.get_errno()
+            raise OSError(code, os.strerror(code), str(source))
+    elif sys.platform == "linux":
+        key = "system.posix_acl_access"
+        try:
+            acl = os.getxattr(source, key)
+        except OSError as exc:
+            if exc.errno not in (errno.ENODATA, errno.ENOTSUP):
+                raise
+            # A directory default ACL can grant access absent on the original.
+            if key in os.listxattr(target):
+                os.removexattr(target, key)
+        else:
+            os.setxattr(target, key, acl)
+
+
+def replace_staged_file(source: str | Path, destination: Path) -> None:
+    """Retry only when a Windows reader briefly blocks atomic replacement."""
+    for retries_left in range(3, -1, -1):
+        try:
+            os.replace(source, destination)
+            return
+        except OSError as exc:
+            if (
+                not retries_left
+                or os.name != "nt"
+                or getattr(exc, "winerror", None) != _WINDOWS_SHARING_VIOLATION
+            ):
+                raise
+            time.sleep(0.05)
+
+
 def replace_private_text(path: Path, content: str) -> None:
     """Publish UTF-8 text atomically from an owner-only temporary file."""
     if os.name == "posix":
@@ -197,19 +269,7 @@ def replace_private_text(path: Path, content: str) -> None:
                 os.fchmod(staged.fileno(), 0o600)
             staged.write(content)
         _reject_symlink_or_nonregular(path)
-        # On Windows, a reader without delete sharing can briefly block atomic replacement.
-        for retries_left in range(3, -1, -1):
-            try:
-                os.replace(staged.name, path)
-                break
-            except OSError as exc:
-                if (
-                    not retries_left
-                    or os.name != "nt"
-                    or getattr(exc, "winerror", None) != _WINDOWS_SHARING_VIOLATION
-                ):
-                    raise
-                time.sleep(0.05)
+        replace_staged_file(staged.name, path)
     finally:
         Path(staged.name).unlink(missing_ok=True)
 
```

**File**: `tests/test_atomic_rendered_output.py` (added, +197/-0)
```diff
@@ -0,0 +1,197 @@
+"""An unsuccessful --output replacement leaves the existing report intact."""
+
+import errno
+import os
+import struct
+import subprocess
+import sys
+from contextlib import contextmanager
+from unittest.mock import Mock
+
+import pytest
+
+import last30days as cli
+from lib import private_files
+
+
+def test_explicit_output_keeps_previous_report_on_mid_write(tmp_path, monkeypatch):
+    destination = tmp_path / "report.json"
+    destination.write_text('{"previous": true}', encoding="utf-8")
+    fdopen = cli.os.fdopen
+
+    class IncompleteWrite:
+        def __init__(self, handle):
+            self.handle = handle
+
+        def write(self, content):
+            self.handle.write(content[:5])
+            self.handle.flush()
+            raise OSError("simulated full filesystem")
+
+    @contextmanager
+    def fail_mid_write(fd, *args, **kwargs):
+        with fdopen(fd, *args, **kwargs) as handle:
+            yield IncompleteWrite(handle)
+
+    monkeypatch.setattr(cli.os, "fdopen", fail_mid_write)
+    with pytest.raises(OSError, match="simulated full filesystem"):
+        cli.save_rendered_output('{"replacement":true}', str(destination))
+
+    assert destination.read_text(encoding="utf-8") == '{"previous": true}'
+    assert list(tmp_path.iterdir()) == [destination]
+
+
+@pytest.mark.skipif(cli.os.name != "posix", reason="POSIX filename limits")
+def test_explicit_output_replaces_long_filename(tmp_path):
+    destination = tmp_path / ("a" * 250 + ".json")
+    destination.write_text("old", encoding="utf-8")
+
+    cli.save_rendered_output("new", str(destination))
+
+    assert destination.read_text(encoding="utf-8") == "new"
+    assert list(tmp_path.iterdir()) == [destination]
+
+
+@pytest.mark.skipif(cli.os.name != "posix", reason="POSIX file modes")
+@pytest.mark.parametrize("private, expected_mode", [(False, 0o640), (True, 0o600)])
+def test_explicit_output_replaces_content_at_expected_mode(tmp_path, private, expected_mode):
+    destination = tmp_path / "report.json"
+    destination.write_text('{"previous": true}', encoding="utf-8")
+    destination.chmod(0o640)
+
+    assert cli.save_rendered_output("{}", str(destination), private=private) == destination.resolve()
+
+    assert destination.read_text(encoding="utf-8") == "{}"
+    assert destination.stat().st_mode & 0o777 == expected_mode
+
+
+@pytest.mark.skipif(cli.os.name != "posix", reason="POSIX file modes")
+def test_explicit_output_respects_read_only_file(tmp_path):
+    destination = tmp_path / "report.md"
+    destination.write_text("old", encoding="utf-8")
+    destination.chmod(0o444)
+    if cli.os.access(destination, cli.os.W_OK):
+        pytest.skip("Current user can write read-only files")
+
+    with pytest.raises(PermissionError):
+        cli.save_rendered_output("new", str(destination))
+    assert destination.read_text(encoding="utf-8") == "old"
+
+
+@pytest.mark.skipif(os.name != "posix", reason="POSIX groups")
+def test_shared_report_keeps_its_group(tmp_path):
+    report = tmp_path / "report.md"
+    report.write_text("old")
+    group = next((g for g in os.getgroups() if g != report.stat().st_gid), None)
+    if group is None:
+        pytest.skip("No second group available")
+    os.chown(report, -1, group)
+    report.chmod(0o640)
+
+    cli.save_rendered_output("new", str(report))
+
+    assert report.read_text() == "new"
+    assert report.stat().st_gid == group
+    assert report.stat().st_mode & 0o777 == 0o640
+
+
+def test_access_copy_failure_preserves_previous_report(tmp_path, monkeypatch):
+    report = tmp_path / "report.md"
+    report.write_text("old")
+    monkeypatch.setattr(cli, "preserve_report_access", Mock(side_effect=PermissionError("denied")))
+
+    with pytest.raises(PermissionError, match="denied"):
+        cli.save_rendered_output("new", str(report))
+    assert report.read_text() == "old"
+    assert list(tmp_path.iterdir()) == [report]
+
+
+@pytest.mark.skipif(sys.platform != "darwin", reason="macOS ACLs")
+def test_shared_report_keeps_macos_acl(tmp_path):
+    report = tmp_path / "report.md"
+    report.write_text("old")
+    report.chmod(0o600)
+    subprocess.run(["chmod", "+a", "group:everyone allow read", report], check=True)
+
+    cli.save_rendered_output("new", str(report))
+
+    assert report.read_text() == "new"
+    assert "group:everyone allow read" in subprocess.check_output(["ls", "-le", report], text=True)
+
+
+@pytest.mark.skipif(sys.platform != "linux", reason="Linux POSIX ACLs")
+@pytest.mark.parametrize("private", [False, True])
+def test_report_access_acl(tmp_path, private):
+    report = tmp_path / "report.md"
+    report.write_text("old")
+    # Linux posix_acl_xattr v2: owner, named reader, group, mask, other.
+    entries = [(1, 6, -1), (2, 4, 12345), (4, 0, -1), (16, 4, -1), (32, 0, -1)]
+    acl = struct.pack("<I", 2) + b"".join(struct.pack("<HHi", *e) for e in entries)
+    key = "system.posix_acl_access"
+    try:
+        os.setxattr(repo
```

---

### Incident Patch 3: `a085ad68` (2026-12-19)
**Commit Message**: fix: name matching, library badge and date parsing, Rust parity (#1943)

Co-authored-by: Matt Van Horn <[REDACTED_EMAIL]>

**File**: `changelog.d/1676.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Entity grounding now matches an ASCII name only as a whole word, so "Stripe" no longer grounds on "striped", while a name next to Chinese or Japanese text and non-ASCII names still match.
```

**File**: `changelog.d/1729.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The Rust core now accepts the same whitespace as the Python parser around "- Evidence:" and "What I learned" (non-breaking spaces, form feeds and other Unicode spaces), so both engines index the same summary.
```

**File**: `changelog.d/1730.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The library no longer skips a saved report whose Date range or file name holds an impossible date such as 2026-02-30; it uses the next date source (file name, then modification time), as the Rust core already did.
```

**File**: `changelog.d/1742.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Saved reports and finished briefs whose topic contains " · " (for example "US · China trade") keep their full topic and slug in the library instead of the first fragment, in both the Python parser and the Rust core, including badges that end in `v?`.
```

**File**: `changelog.d/1754.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The employer-site lane now matches a person's name across accents and apostrophe styles ("José Álvarez" and "Jose Alvarez", "O’Connor" and "O'Connor"), and the bio comes from the text around that person on long team pages.
```

**File**: `changelog.d/1886.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Patent applicants and company names now match when one spells a leading "The" and the other omits it ("The Boeing Company" and "Boeing"), and the official-site lookup accepts the domain with or without the article.
```

**File**: `rust/crates/last30days-core/src/markdown.rs` (modified, +49/-29)
```diff
@@ -997,8 +997,9 @@ static BADGE_SYNCED_DATE_RE: LazyLock<Regex> = LazyLock::new(|| {
         .expect("BADGE_SYNCED_DATE_RE is a valid literal regex")
 });
 
+/// A version segment, including `v?` from an install with no readable version.
 static BADGE_VERSION_RE: LazyLock<Regex> = LazyLock::new(|| {
-    Regex::new(r"^v\d+\.\d+(?:\.\d+)*(?:[-+][A-Za-z0-9._-]+)?$")
+    Regex::new(r"^v(?:\?|\d+\.\d+(?:\.\d+)*(?:[-+][A-Za-z0-9._-]+)?)$")
         .expect("BADGE_VERSION_RE is a valid literal regex")
 });
 
@@ -1041,14 +1042,22 @@ static PROSE_LABEL_LINE_RE: LazyLock<Regex> = LazyLock::new(|| {
     .expect("PROSE_LABEL_LINE_RE is a valid literal regex")
 });
 
+/// Python's `\s` for `str` patterns: Rust's Unicode `\s` plus the four
+/// information separators U+001C..U+001F, which Python also counts as space.
+const PY_SPACE: &str = r"[\s\x1C-\x1F]";
+
 static EVIDENCE_LINE_RE: LazyLock<Regex> = LazyLock::new(|| {
-    Regex::new(r"(?im)^[ \t]*-\s*Evidence:\s*(.+?)\s*$")
-        .expect("EVIDENCE_LINE_RE is a valid literal regex")
+    Regex::new(&format!(
+        r"(?im)^{PY_SPACE}*-{PY_SPACE}*Evidence:{PY_SPACE}*(.+?){PY_SPACE}*$"
+    ))
+    .expect("EVIDENCE_LINE_RE is a valid regex")
 });
 
 static LEARNED_HEADING_RE: LazyLock<Regex> = LazyLock::new(|| {
-    Regex::new(r"(?im)^(?:##\s+What I learned|(?:\*\*|__)?What I learned:?(?:\*\*|__)?)[ \t]*$")
-        .expect("LEARNED_HEADING_RE is a valid literal regex")
+    Regex::new(&format!(
+        r"(?im)^(?:##{PY_SPACE}+What I learned|(?:\*\*|__)?What I learned:?(?:\*\*|__)?){PY_SPACE}*$"
+    ))
+    .expect("LEARNED_HEADING_RE is a valid regex")
 });
 
 /// Sanitizes and fingerprints a batch of Markdown documents in parallel using Rayon.
@@ -1148,6 +1157,12 @@ fn parse_badge_date(text: &str) -> Option<String> {
     None
 }
 
+/// Topic and window end date from the badge line (`library._parse_badge_line`).
+///
+/// The renderer joins topic, window and version with `" · "`, and a topic may
+/// contain that separator itself (`US · China trade`), so the line is read
+/// from the right: trailing version and depth segments, then the window, and
+/// every segment left is the topic.
 fn parse_badge_line(content: &str) -> (String, Option<String>) {
     if !content.contains('🌐') {
         return (String::new(), None);
@@ -1156,37 +1171,42 @@ fn parse_badge_line(content: &str) -> (String, Option<String>) {
         return (String::new(), None);
     };
     let line = m.as_str().trim();
-    let parts: Vec<&str> = line
+    if let Some(caps) = BADGE_SYNCED_DATE_RE.captures(line) {
+        let published = crate::signals::parse_ymd_days(&caps[1])
+            .is_ok()
+            .then(|| caps[1].to_owned());
+        return (String::new(), published);
+    }
+    let mut segments: Vec<&str> = line
         .split('·')
         .map(str::trim)
         .filter(|p| !p.is_empty())
+        .skip(1)
         .collect();
-    let mut topic = String::new();
-    let mut published: Option<String> = None;
-    if let Some(caps) = BADGE_SYNCED_DATE_RE.captures(line) {
-        if crate::signals::parse_ymd_days(&caps[1]).is_ok() {
-            published = Some(caps[1].to_owned());
+    while let Some(&last) = segments.last() {
+        let depth = matches!(
+            last.to_ascii_lowercase().as_str(),
+            "quick" | "default" | "deep" | "cached"
+        );
+        if !(BADGE_VERSION_RE.is_match(last) || depth) {
+            break;
         }
-    } else {
-        for &segment in parts.iter().skip(1) {
-            if published.is_none() {
-                if let Some(parsed) = parse_badge_date(segment) {
-                    published = Some(parsed);
-                    continue;
-                }
-            }
-            if topic.is_empty()
-                && !BADGE_VERSION_RE.is_match(segment)
-                && !matches!(
-                    segment.to_ascii_lowercase().as_str(),
-                    "quick" | "default" | "deep" | "cached"
-                )
-            {
-                segment.clone_into(&mut topic);
-            }
+        segments.pop();
+    }
+    let mut published = None;
+    if let Some(&last) = segments.last() {
+        if looks_like_badge_date(last) {
+            published = parse_badge_date(last);
+            segments.pop();
         }
     }
-    (topic, published)
+    (segments.join(" · "), published)
+}
+
+/// Whether `text` is shaped like the badge's window, whether or not its dates
+/// are on the calendar (`library._looks_like_badge_date`).
+fn looks_like_badge_date(text: &str) -> bool {
+    BADGE_MONTH_DAY_YEAR_RE.is_match(text) || BADGE_ISO_DATE_RE.is_match(text)
 }
 
 /// Strips inline Markdown emphasis/code/links and collapses whitespace (`library._clean_inline`).
```

**File**: `rust/crates/last30days-core/tests/parity_tests.rs` (modified, +186/-0)
```diff
@@ -842,3 +842,189 @@ fn markdown_unicode_case_variants_from_your_files_are_redacted() {
         assert_eq!(redacted, "## Public\nVisible\n", "mismatch for {heading:?}");
     }
 }
+
+// ---------------------------------------------------------------------------
+// Ported from tests/test_library_badge_and_dates.py
+// ---------------------------------------------------------------------------
+
+fn finished_brief_meta(doc: &str) -> markdown::MarkdownFileMeta {
+    markdown::parse_markdown_meta(
+        doc,
+        "/tmp/brief.md",
+        "brief",
+        "finished-brief",
+        "2026-06-01",
+    )
+    .expect("finished brief has a topic")
+}
+
+#[test]
+fn markdown_badge_topic_keeps_separators_inside_the_topic() {
+    let cases = [
+        (
+            "🌐 last30days · US · China trade · Oct 22 to Nov 21, 2026 · v4.5.0",
+            "US · China trade",
+            "us-china-trade",
+        ),
+        (
+            "🌐 last30days · AI · agents · 2026 outlook · Oct 22 to Nov 21, 2026 · v4.5.0",
+            "AI · agents · 2026 outlook",
+            "ai-agents-2026-outlook",
+        ),
+        (
+            "🌐 last30days · US · China trade · Oct 22 to Nov 21, 2026 · v4.5.0 · cached",
+            "US · China trade",
+            "us-china-trade",
+        ),
+        (
+            "🌐 last30days · Anthropic · Oct 22 to Nov 21, 2026 · v4.5.0",
+            "Anthropic",
+            "anthropic",
+        ),
+        (
+            "🌐 last30days · C# · Oct 22 to Nov 21, 2026 · v4.5.0",
+            "C#",
+            "c",
+        ),
+        (
+            "🌐 last30days · Codex vs Cursor · Oct 22 to Nov 21, 2026 · v4.5.0",
+            "Codex vs Cursor",
+            "codex-vs-cursor",
+        ),
+    ];
+    for (badge, topic, slug) in cases {
+        let meta = finished_brief_meta(&format!("{badge}\n\nIntro paragraph.\n"));
+        assert_eq!(meta.topic, topic, "topic for {badge:?}");
+        assert_eq!(meta.slug, slug, "slug for {badge:?}");
+        assert_eq!(meta.published_date, "2026-11-21", "date for {badge:?}");
+    }
+}
+
+#[test]
+fn markdown_badge_with_unknown_version_keeps_topic_and_date() {
+    for badge in [
+        "🌐 last30days · Anthropic · Oct 22 to Nov 21, 2026 · v?",
+        "🌐 last30days · US · China trade · Oct 22 to Nov 21, 2026 · v?",
+    ] {
+        let meta = finished_brief_meta(&format!("{badge}\n\nIntro paragraph.\n"));
+        assert!(
+            !meta.topic.contains("v?") && !meta.topic.contains("Nov 21"),
+            "version or window leaked into topic for {badge:?}: {:?}",
+            meta.topic
+        );
+        assert_eq!(meta.published_date, "2026-11-21", "date for {badge:?}");
+    }
+    let meta = finished_brief_meta(
+        "🌐 last30days · US · China trade · Oct 22 to Nov 21, 2026 · v?\n\nIntro.\n",
+    );
+    assert_eq!(meta.topic, "US · China trade");
+}
+
+#[test]
+fn markdown_badge_without_topic_or_window_matches_python() {
+    let synced =
+        finished_brief_meta("🌐 last30days v3.32.0 · synced 2026-11-09\n\n# Rust\n\nBody.\n");
+    assert_eq!(
+        synced.topic, "Rust",
+        "synced badge has no topic; heading wins"
+    );
+    assert_eq!(synced.published_date, "2026-11-09");
+
+    let no_window = finished_brief_meta("🌐 last30days · Anthropic\n\nBody.\n");
+    assert_eq!(no_window.topic, "Anthropic");
+    assert_eq!(
+        no_window.published_date, "2026-06-01",
+        "falls back to the given date"
+    );
+
+    let impossible_window = finished_brief_meta(
+        "🌐 last30days · US · China trade · Feb 1 to Feb 30, 2026 · v4.5.0\n\nBody.\n",
+    );
+    assert_eq!(
+        impossible_window.topic, "US · China trade",
+        "a window with an off-calendar date is still the window"
+    );
+    assert_eq!(impossible_window.published_date, "2026-06-01");
+}
+
+#[test]
+fn markdown_invalid_iso_dates_fall_back_to_the_next_source() {
+    let doc = "# last30days v4.8.1: AI agents\n\n- Date range: 2026-01-01 to 2026-02-30\n";
+    let filename = markdown::parse_markdown_meta(
+        doc,
+        "/tmp/ai-agents-2026-03-04.md",
+        "ai-agents-2026-03-04",
+        "markdown",
+        "2026-07-10",
+    )
+    .unwrap();
+    assert_eq!(filename.published_date, "2026-03-04", "filename date used");
+
+    let mtime = markdown::parse_markdown_meta(
+        doc,
+        "/tmp/ai-agents-2026-02-30.md",
+        "ai-agents-2026-02-30",
+        "markdown",
+        "2026-07-10",
+    )
+    .unwrap();
+    assert_eq!(mtime.published_date, "2026-07-10", "mtime fallback used");
+}
+
+/// Python's `\s` (and so `library._markdown_summary`) accepts these around
+/// the Evidence bullet and the "What I learned" heading.
+const PYTHON_ONLY_AND_UNICODE_SPACES: [&str; 9] = [
+    "\u{00a0}", "\u{2003}", "\u{3000}", "\x0b", "\x0c", "\x1c", "\x1d", "\x1e", "\x1f",
+];
+
+#[test]
+fn markdown_evidence_bullet_accepts_python_whitespace() {
+    for space in PYTHON_ONLY_AND_UNICODE_SPACES {
+    
```

#### Recent Merged Pull Requests:
- **PR #1944** (2026-12-19): feat: add one-time post-value GitHub star prompt, HTML attribution, and README star badges (@mvanhorn)
- **PR #1943** (2026-12-19): fix: name matching, library badge and date parsing, Rust parity (@mvanhorn)
- **PR #1942** (2026-12-19): Fix source dates, Threads engagement, DripStack parsing and GitHub owner selection (@mvanhorn)
- **PR #1941** (2026-12-19): docs(skill): align setup-wizard summaries and quick-depth person checks (@mvanhorn)
- **PR #1938** (2026-12-19): ci(release): harden release prep, unify tag-to-release flow, and publish CHANGELOG notes (@tmchow)
- **PR #1937** (closed): chore(release): bump version to 5.0.2 (@github-actions[bot])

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

## X. source dates, Threads engagement, DripStack parsing and GitHub owner selection

**RULE**:
When implementing operations in `changelog.d/1746.fixed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mvanhorn/last30days-skill. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `50796793`: source dates, Threads engagement, DripStack parsing and GitHub owner selection. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/1746.fixed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
DripStack keeps usable articles when other rows have malformed fields and recognizes numeric publication dates during search.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `50796793` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
