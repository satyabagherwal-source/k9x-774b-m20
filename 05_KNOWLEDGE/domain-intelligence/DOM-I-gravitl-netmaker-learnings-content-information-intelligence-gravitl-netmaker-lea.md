# Domain I — Content & Information Intelligence: Content & Information Intelligence: gravitl-netmaker-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gravitl-netmaker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T06:55:02.586Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gravitl-netmaker-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl-netmaker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T06:55:02.586Z`  
> **Learning ID**: `LEARN-EVO-gravitl-netmaker-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gravitl-netmaker-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gravitl-netmaker-learnings.md`  
> **Source**: github ([https://github.com/gravitl/netmaker](https://github.com/gravitl/netmaker))  
> **Source Version**: `d10b8ca1`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T06:54:01.010Z  
> **Learning ID**: `learn-github-gravitl-netmaker`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): gravitl/netmaker

> **Canonical Artifact**: `07_PROJECT_LEARNING/gravitl-netmaker-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/gravitl/netmaker](https://github.com/gravitl/netmaker))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T06:54:01.007Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gravitl/netmaker`
- **Description**: Netmaker is a WireGuard-powered Zero Trust networking platform for building fast, secure, and scalable virtual networks across clouds, devices, and infrastructure.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11914 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `logger/util.go`
```
package logger

import (
	"strings"
)

// Verbosity - current logging verbosity level (optionally set)
var Verbosity = 0

// MakeString - makes a string using golang string builder
func MakeString(delimeter string, message ...string) string {
	var builder strings.Builder
	for i := range message {
		builder.WriteString(message[i])
		if delimeter != "" && i != len(message)-1 {
			builder.WriteString(delimeter)
		}
	}
	return builder.String()
}

func getVerbose() int32 {
	if Verbosity >= 1 && Verbosity <= 4 {
		return int32(Verbosity)
	}
	return int32(Verbosity)
}

```

### Core Architecture Module: `logic/hooks.go`
```
package logic

import "context"

type ServerSyncType string

const (
	SyncTypeSettings   ServerSyncType = "settings"
	SyncTypePeerUpdate ServerSyncType = "peer_update"
	SyncTypeIDPSync    ServerSyncType = "idp_sync"
	SyncTypeIDPReset   ServerSyncType = "idp_reset"
)

// PublishServerSync is set by the mq package at startup to broadcast
// sync signals to peer servers in HA mode. The callback avoids a
// circular import (logic -> mq).
var PublishServerSync func(ctx context.Context, syncType ServerSyncType)

```

### Core Architecture Module: `logic/util.go`
```
// package for logicing client and server code
package logic

import (
	"context"
	"crypto/rand"
	"encoding/base32"
	"encoding/base64"
	"fmt"
	"log/slog"
	"net"
	"net/http"
	"os"
	"reflect"
	"regexp"
	"strings"
	"time"
	"unicode"

	"github.com/blang/semver"
	"github.com/c-robinson/iplib"
	"github.com/gravitl/netmaker/logger"
	"github.com/gravitl/netmaker/schema"
)

// IsBase64 - checks if a string is in base64 format
// This is used to validate public keys (make sure they're base64 encoded like all public keys should be).
func IsBase64(s string) bool {
	_, err := base64.StdEncoding.DecodeString(s)
	return err == nil
}

// CheckEndpoint - checks if an endpoint is valid
func CheckEndpoint(endpoint string) bool {
	endpointarr := strings.Split(endpoint, ":")
	return len(endpointarr) == 2
}

// FileExists - checks if local file exists
func FileExists(f string) bool {
	info, err := os.Stat(f)
	if os.IsNotExist(err) {
		return false
	}
	return !info.IsDir()
}

// IsAddressInCIDR - util to see if an address is in a cidr or not
func IsAddressInCIDR(address net.IP, cidr string) bool {
	var _, currentCIDR, cidrErr = net.ParseCIDR(cidr)
	if cidrErr != nil {
		return false
	}
	return currentCIDR.Contains(address)
}

// SetNetworkNodesLastModified - sets the network nodes last modified
func SetNetworkNodesLastModified(ctx context.Context, networkName string) error {
	_network := &schema.Network{
		Name:           networkName,
		NodesUpdatedAt: time.Now(),
	}
	return _network.UpdateNodesUpdatedAt(ctx)
}

// RandomString - returns a random string in a charset
func RandomString(length int) string {
	randombytes := make([]byte, length)
	_, err := rand.Read(randombytes)
	if err != nil {
		logger.Log(0, "random string", err.Error())
		return ""
	}
	return base32.StdEncoding.EncodeToString(randombytes)[:length]
}

// StringSliceContains - sees if a string slice contains a string element
func StringSliceContains(slice []string, item string) bool {
	for _, s := range slice {
		if s == item {
			return true
		}
	}
	return false
}
func SetVerbosity(logLevel int) {
	var level slog.Level
	switch logLevel {

	case 0:
		level = slog.LevelInfo
	case 1:
		level = slog.LevelError
	case 2:
		level = slog.LevelWarn
	case 3:
		level = slog.LevelDebug

	default:
		level = slog.LevelInfo
	}
	// Create the logger with the chosen level
	handler := slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		Level: level,
	})
	logger := slog.New(handler)
	slog.SetDefault(logger)

}

// NormalizeCIDR - returns the first address of CIDR
func NormalizeCIDR(address string) (string, error) {
	ip, IPNet, err := net.ParseCIDR(address)
	if err != nil {
		return "", err
	}
	if ip.To4() == nil {
		net6 := iplib.Net6FromStr(IPNet.String())
		IPNet.IP = net6.FirstAddress()
	} else {
		net4 := iplib.Net4FromStr(IPNet.String())
		IPNet.IP = net4.NetworkAddress()
	}
	return IPNet.String(), nil
}

// StringDifference - returns the elements in `a` that aren't in `b`.
func StringDifference(a, b []string) []string {
	mb := make(map[string]struct{}, len(b))
	for _, x := range b {
		mb[x] = struct{}{}
	}
	var diff []string
	for _, x := range a {
		if _, found := mb[x]; !found {
			diff = append(diff, x)
		}
	}
	return diff
}

// CheckIfFileExists - checks if file exists or not in the given path
func CheckIfFileExists(filePath string) bool {
	if _, err := os.Stat(filePath); os.IsNotExist(err) {
		return false
	}
	return true
}

// RemoveStringSlice - removes an element at given index i
// from a given string slice
func RemoveStringSlice(slice []string, i int) []string {
	return append(slice[:i], slice[i+1:]...)
}

// RemoveAllFromSlice removes every occurrence of val from s (stable order).
func RemoveAllFromSlice[T comparable](s []T, val T) []T {
	// Reuse the underlying array: write filtered items back into s[:0].
	out := s[:0]
	for _, v := range s {
		if v != val {
			out = append(out, v)
		}
	}
	// out now contains only the kept items; capacity unchanged, len shrunk.
	return out
}

// IsSlicesEqual tells whether a and b contain the same elements.
// A nil argument is equivalent to an empty slice.
func IsSlicesEqual(a, b []string) bool {
	if len(a) != len(b) {
		return false
	}
	for i, v := range a {
		if v != b[i] {
			return false
		}
	}
	return true
}

// VersionLessThan checks if v1 < v2 semantically
// dev is the latest version
func VersionLessThan(v1, v2 string) (bool, error) {
	if v1 == "dev" {
		return false, nil
	}
	if v2 == "dev" {
		return true, nil
	}
	semVer1 := strings.TrimFunc(v1, func(r rune) bool {
		return !unicode.IsNumber(r)
	})
	semVer2 := strings.TrimFunc(v2, func(r rune) bool {
		return !unicode.IsNumber(r)
	})
	sv1, err := semver.Parse(semVer1)
	if err != nil {
		return false, fmt.Errorf("failed to parse semver1 (%s): %w", semVer1, err)
	}
	sv2, err := semver.Parse(semVer2)
	if err != nil {
		return false, fmt.Errorf("failed to parse semver2 (%s): %w", semVer2, err)
	}
	return sv1.LT(sv2), nil
}

// Compare any two maps with any key and value types
func CompareMaps[K comparable, V any](a, b map[K]V) bool {
	if len(a) != len(b) {
		return false
	}

	for key, valA := range a {
		valB, ok := b[key]
		if !ok {
			return false
		}

		if !reflect.DeepEqual(valA, valB) {
			return false
		}
	}

	return true
}

func UniqueStrings(input []string) []string {
	seen := make(map[string]struct{})
	var result []string

	for _, val := range input {
		if _, ok := seen[val]; !ok {
			seen[val] = struct{}{}
			result = append(result, val)
		}
	}

	return result
}
func GetClientIP(r *http.Request) string {
	// Trust X-Forwarded-For first
	if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
		parts := strings.Split(xff, ",")
		return strings.TrimSpace(parts[0])
	}
	if xrip := r.Header.Get("X-Real-IP"); xrip != "" {
		return xrip
	}

	ip, _, err := net.SplitHostPort(r.RemoteAddr)
	if err != nil {
		return r.RemoteAddr
	}
	return ip
}

// CompareIfaceSlices compares two slices of Iface for deep equality (order-sensitive)
func CompareIfaceSlices(a, b []schema.Iface) bool {
	if len(a) != len(b) {
		return false
	}
	for i := range a {
		if !compareIface(a[i], b[i]) {
			return false
		}
	}
	return true
}
func compareIface(a, b schema.Iface) bool {
	return a.Name == b.Name &&
		a.Address.IP.Equal(b.Address.IP) &&
		a.Address.Mask.String() == b.Address.Mask.String() &&
		a.AddressString == b.AddressString
}

// IsEgressDomainPattern returns true for a normal FQDN or a single-label wildcard prefix form (*.example.com).
func IsEgressDomainPattern(domain string) bool {
	domain = strings.TrimSpace(domain)
	if domain == "" {
		return false
	}
	if strings.HasPrefix(domain, "*.") {
		return IsFQDN(strings.TrimPrefix(domain, "*."))
	}
	return IsFQDN(domain)
}

// IsFQDN checks if the given string is a valid Fully Qualified Domain Name (FQDN)
func IsFQDN(domain string) bool {
	// Basic check to ensure the domain is not empty and has at least one dot (.)
	if domain == "" || !strings.Contains(domain, ".") {
		return false
	}

	// Regular expression for validating FQDN (basic check for valid characters and structure)
	fqdnRegex := `^(?i)([a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$`
	re := regexp.MustCompile(fqdnRegex)

	return re.MatchString(domain)
}

```

### Core Architecture Module: `mq/device_hooks.go`
```
package mq

import (
	"context"

	"github.com/gravitl/netmaker/db"
	"github.com/gravitl/netmaker/logic"
	"github.com/gravitl/netmaker/models"
	"github.com/gravitl/netmaker/schema"
	"github.com/gravitl/netmaker/scope"
	"github.com/gravitl/netmaker/servercfg"
)

func init() {
	logic.PublishHostRegistrationUpdates = publishHostRegistrationUpdates
	logic.RequestHostPullUpdate = requestHostPullUpdate
	logic.ProvisionDeviceHostMessaging = provisionDeviceHostMessaging
	logic.CleanupDeviceHostForOwnershipTransfer = cleanupDeviceHostForOwnershipTransfer
	logic.PublishPeerUpdateAfterExitNodeChange = func(ctx context.Context) {
		_ = PublishPeerUpdate(ctx, false)
	}
	logic.PublishExitClientsFailOpen = func(ctx context.Context, clients []models.Node) {
		_ = PublishPeerUpdatesToExitClientHosts(ctx, clients)
	}
}

func provisionDeviceHostMessaging(host *schema.Host) error {
	if host == nil || servercfg.GetBrokerType() != servercfg.EmqxBrokerType {
		return nil
	}
	return GetEmqxHandler().CreateEmqxUser(host.ID.String(), host.HostPass)
}

func publishHostRegistrationUpdates(ctx context.Context, host *schema.Host) error {
	if host == nil || !servercfg.IsMessageQueueBackend() {
		return nil
	}
	if err := HostUpdate(&models.HostUpdate{
		Action: models.RequestAck,
		Host:   *host,
	}); err != nil {
		return err
	}
	return PublishPeerUpdate(ctx, false)
}

func requestHostPullUpdate(host *schema.Host) error {
	if host == nil {
		return nil
	}
	return HostUpdate(&models.HostUpdate{
		Action: models.RequestPull,
		Host:   *host,
	})
}

func cleanupDeviceHostForOwnershipTransfer(ctx context.Context, host *schema.Host) error {
	if host == nil {
		return nil
	}
	var nodes []models.Node
	for _, nodeID := range host.Nodes {
		node, err := logic.GetNodeByID(nodeID)
		if err == nil {
			nodes = append(nodes, node)
		}
	}
	if err := logic.DefaultCleanupDeviceHostForOwnershipTransfer(ctx, host); err != nil {
		return err
	}
	for _, node := range nodes {
		detachedCtx := scope.WithContext(db.WithContext(context.Background()), scope.Level(ctx), scope.ID(ctx))
		go PublishMqUpdatesForDeletedNode(detachedCtx, host, node, false)
	}
	if servercfg.IsMessageQueueBackend() {
		return HostUpdate(&models.HostUpdate{
			Action: models.RequestPull,
			Host:   *host,
		})
	}
	return nil
}

```

### Core Architecture Module: `mq/util.go`
```
package mq

import (
	"bytes"
	"context"
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"errors"
	"fmt"
	"io"
	"math"
	"strings"
	"sync"
	"time"

	"github.com/gravitl/netmaker/db"
	"github.com/gravitl/netmaker/logic"
	"github.com/gravitl/netmaker/models"
	"github.com/gravitl/netmaker/netclient/ncutils"
	"github.com/gravitl/netmaker/schema"
	"github.com/klauspost/compress/gzip"
	"golang.org/x/exp/slog"
)

func decryptMsgWithHost(host *schema.Host, msg []byte) ([]byte, error) {
	trafficKey, trafficErr := logic.RetrievePrivateTrafficKey() // get server private key
	if trafficErr != nil {
		return nil, trafficErr
	}
	serverPrivTKey, err := ncutils.ConvertBytesToKey(trafficKey)
	if err != nil {
		return nil, err
	}
	nodePubTKey, err := ncutils.ConvertBytesToKey(host.TrafficKeyPublic)
	if err != nil {
		return nil, err
	}

	return ncutils.DeChunk(msg, nodePubTKey, serverPrivTKey)
}

func DecryptMsg(node *models.Node, msg []byte) ([]byte, error) {
	if len(msg) <= 24 { // make sure message is of appropriate length
		return nil, fmt.Errorf("received invalid message from broker %v", msg)
	}
	host := &schema.Host{ID: node.HostID}
	if err := host.Get(db.WithContext(context.TODO())); err != nil {
		return nil, err
	}

	return decryptMsgWithHost(host, msg)
}

func BatchItems[T any](items []T, batchSize int) [][]T {
	if batchSize <= 0 {
		return nil
	}
	remainderBatchSize := len(items) % batchSize
	nBatches := int(math.Ceil(float64(len(items)) / float64(batchSize)))
	batches := make([][]T, nBatches)
	for i := range batches {
		if i == nBatches-1 && remainderBatchSize > 0 {
			batches[i] = make([]T, remainderBatchSize)
		} else {
			batches[i] = make([]T, batchSize)
		}
		for j := range batches[i] {
			batches[i][j] = items[i*batchSize+j]
		}
	}
	return batches
}

var gzipWriterPool = sync.Pool{
	New: func() any {
		w, _ := gzip.NewWriterLevel(io.Discard, gzip.BestSpeed)
		return w
	},
}

var bufferPool = sync.Pool{
	New: func() any {
		return new(bytes.Buffer)
	},
}

func compressPayload(data []byte) ([]byte, error) {
	buf := bufferPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer bufferPool.Put(buf)

	zw := gzipWriterPool.Get().(*gzip.Writer)
	zw.Reset(buf)
	defer func() {
		zw.Reset(io.Discard)
		gzipWriterPool.Put(zw)
	}()

	if _, err := zw.Write(data); err != nil {
		return nil, err
	}
	if err := zw.Close(); err != nil {
		return nil, err
	}

	result := make([]byte, buf.Len())
	copy(result, buf.Bytes())
	return result, nil
}
func encryptAESGCM(key, plaintext []byte) ([]byte, error) {
	// Create AES block cipher
	block, err := aes.NewCipher(key)
	if err != nil {
		return nil, err
	}

	// Create GCM (Galois/Counter Mode) cipher
	aesGCM, err := cipher.NewGCM(block)
	if err != nil {
		return nil, err
	}

	// Create a random nonce
	nonce := make([]byte, aesGCM.NonceSize())
	if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
		return nil, err
	}

	// Encrypt the data
	ciphertext := aesGCM.Seal(nonce, nonce, plaintext, nil)
	return ciphertext, nil
}

func encryptMsg(host *schema.Host, msg []byte) ([]byte, error) {
	// fetch server public key to be certain hasn't changed in transit
	trafficKey, trafficErr := logic.RetrievePrivateTrafficKey()
	if trafficErr != nil {
		return nil, trafficErr
	}

	serverPrivKey, err := ncutils.ConvertBytesToKey(trafficKey)
	if err != nil {
		return nil, err
	}

	nodePubKey, err := ncutils.ConvertBytesToKey(host.TrafficKeyPublic)
	if err != nil {
		return nil, err
	}

	if strings.Contains(host.Version, "0.10.0") {
		return ncutils.BoxEncrypt(msg, nodePubKey, serverPrivKey)
	}

	return ncutils.Chunk(msg, nodePubKey, serverPrivKey)
}

// deriveHostTrafficKey computes the AES-256 key shared with host, derived via
// ECDH between the server's private traffic key and the host's public one.
func deriveHostTrafficKey(host *schema.Host) ([]byte, error) {
	trafficKey, err := logic.RetrievePrivateTrafficKey()
	if err != nil {
		return nil, err
	}
	serverPrivKey, err := ncutils.ConvertBytesToKey(trafficKey)
	if err != nil {
		return nil, err
	}
	hostPubKey, err := ncutils.ConvertBytesToKey(host.TrafficKeyPublic)
	if err != nil {
		return nil, err
	}
	return ncutils.DeriveSharedKey(serverPrivKey, hostPubKey)
}

// encryptMsgAESGCM compresses and AES-GCM encrypts msg for delivery to host.
// Hosts that have upgraded past v1.8.0 get a key derived via
// ECDH; older hosts, which only know how to decrypt with the host's raw
// public key as the AES key (no real confidentiality), keep getting that
// legacy scheme until they upgrade.
func encryptMsgAESGCM(host *schema.Host, msg []byte) ([]byte, error) {
	zipped, err := compressPayload(msg)
	if err != nil {
		return nil, err
	}

	legacyScheme, err := logic.VersionLessThan(host.Version, "v1.8.0")
	if err != nil {
		return nil, err
	}
	if legacyScheme {
		return encryptAESGCM(host.TrafficKeyPublic[0:32], zipped)
	}

	key, err := deriveHostTrafficKey(host)
	if err != nil {
		return nil, err
	}
	return encryptAESGCM(key, zipped)
}

func publish(host *schema.Host, dest string, msg []byte) error {

	var encrypted []byte
	var encryptErr error
	vlt, err := logic.VersionLessThan(host.Version, "v0.30.0")
	if err != nil {
		slog.Warn("error checking version less than", "error", err)
		return err
	}
	if vlt {
		encrypted, encryptErr = encryptMsg(host, msg)
		if encryptErr != nil {
			return encryptErr
		}
	} else {
		encrypted, encryptErr = encryptMsgAESGCM(host, msg)
		if encryptErr != nil {
			return encryptErr
		}
	}

	for attempt := 0; attempt < 2; attempt++ {
		if mqclient == nil || !mqclient.IsConnectionOpen() {
			ok := false
			for i := 0; i < 5; i++ {
				time.Sleep(time.Second)
				if mqclient != nil && mqclient.IsConnectionOpen() {
					ok = true
					break
				}
			}
			if !ok {
				return errors.New("cannot publish ... mqclient not connected")
			}
		}

		token := mqclient.Publish(dest, 0, true, encrypted)
		if token.WaitTimeout(MQ_TIMEOUT*time.Second) && token.Error() == nil {
			return nil
		}
		if attempt == 0 {
			slog.Warn("publish failed, retrying after reconnect", "dest", dest)
			time.Sleep(2 * time.Second)
			continue
		}
		if token.Error() != nil {
			slog.Error("publish to mq error", "error", token.Error().Error())
			return token.Error()
		}
		return errors.New("connection timeout")
	}
	return nil
}

// decodes a message queue topic and returns the embedded node.ID
func GetID(topic string) (string, error) {
	parts := strings.Split(topic, "/")
	count := len(parts)
	if count == 1 {
		return "", fmt.Errorf("invalid topic")
	}
	//the last part of the topic will be the node.ID
	return parts[count-1], nil
}

```

### Core Architecture Module: `netclient/ncutils/constants.go`
```
package ncutils

const (
	// ACK - acknowledgement signal for MQ
	ACK = 1
	// DONE - done signal for MQ
	DONE = 2
)

```

### Core Architecture Module: `netclient/ncutils/encryption.go`
```
package ncutils

import (
	"bytes"
	"crypto/rand"
	"crypto/sha256"
	"fmt"
	"io"

	"golang.org/x/crypto/hkdf"
	"golang.org/x/crypto/nacl/box"
)

const (
	chunkSize = 16000 // 16000 bytes max message size

	// trafficKeyHKDFInfo is the HKDF context label for keys derived by
	// DeriveSharedKey. It must be identical on both ends of a connection.
	trafficKeyHKDFInfo = "netmaker-traffic-key-v1"
)

// DeriveSharedKey derives a symmetric AES-256 key from the X25519 ECDH shared
// secret between localPrivate and remotePublic, via HKDF-SHA256.
//
// This must be used instead of either key's raw bytes as a symmetric key:
// a public key is, by definition, not secret (it is readable via the API),
// so using it directly as an AES key provides no confidentiality. The ECDH
// shared secret cannot be computed by anyone who only knows the two public
// keys -- it also requires one of the two private keys.
func DeriveSharedKey(localPrivate, remotePublic *[32]byte) ([]byte, error) {
	var shared [32]byte
	box.Precompute(&shared, remotePublic, localPrivate)
	key := make([]byte, 32)
	if _, err := io.ReadFull(hkdf.New(sha256.New, shared[:], nil, []byte(trafficKeyHKDFInfo)), key); err != nil {
		return nil, err
	}
	return key, nil
}

// BoxEncrypt - encrypts traffic box
func BoxEncrypt(message []byte, recipientPubKey *[32]byte, senderPrivateKey *[32]byte) ([]byte, error) {
	var nonce [24]byte // 192 bits of randomization
	if _, err := io.ReadFull(rand.Reader, nonce[:]); err != nil {
		return nil, err
	}

	encrypted := box.Seal(nonce[:], message, &nonce, recipientPubKey, senderPrivateKey)
	return encrypted, nil
}

// BoxDecrypt - decrypts traffic box
func BoxDecrypt(encrypted []byte, senderPublicKey *[32]byte, recipientPrivateKey *[32]byte) ([]byte, error) {
	if len(encrypted) < 24 {
		return nil, fmt.Errorf("encrypted message too short: %d bytes", len(encrypted))
	}
	var decryptNonce [24]byte
	copy(decryptNonce[:], encrypted[:24])
	decrypted, ok := box.Open(nil, encrypted[24:], &decryptNonce, senderPublicKey, recipientPrivateKey)
	if !ok {
		return nil, fmt.Errorf("could not decrypt message, %v", encrypted)
	}
	return decrypted, nil
}

// Chunk - chunks a message and encrypts each chunk
func Chunk(message []byte, recipientPubKey *[32]byte, senderPrivateKey *[32]byte) ([]byte, error) {
	var chunks [][]byte
	for i := 0; i < len(message); i += chunkSize {
		end := i + chunkSize

		if end > len(message) {
			end = len(message)
		}

		encryptedMsgSlice, err := BoxEncrypt(message[i:end], recipientPubKey, senderPrivateKey)
		if err != nil {
			return nil, err
		}

		chunks = append(chunks, encryptedMsgSlice)
	}

	chunkedMsg, err := convertBytesToMsg(chunks) // encode the array into some bytes to decode on receiving end
	if err != nil {
		return nil, err
	}

	return chunkedMsg, nil
}

// DeChunk - "de" chunks and decrypts a message
func DeChunk(chunkedMsg []byte, senderPublicKey *[32]byte, recipientPrivateKey *[32]byte) ([]byte, error) {
	chunks, err := convertMsgToBytes(chunkedMsg) // convert the message to it's original chunks form
	if err != nil {
		return nil, err
	}

	var totalMsg []byte
	for i := range chunks {
		decodedMsg, err := BoxDecrypt(chunks[i], senderPublicKey, recipientPrivateKey)
		if err != nil {
			return nil, err
		}
		totalMsg = append(totalMsg, decodedMsg...)
	}
	return totalMsg, nil
}

// == private ==

var splitKey = []byte("|(,)(,)|")

// ConvertMsgToBytes - converts a message (MQ) to it's chunked version
// decode action
func convertMsgToBytes(msg []byte) ([][]byte, error) {
	splitMsg := bytes.Split(msg, splitKey)
	return splitMsg, nil
}

// ConvertBytesToMsg - converts the chunked message into a MQ message
// encode action
func convertBytesToMsg(b [][]byte) ([]byte, error) {

	var buffer []byte  // allocate a buffer with adequate sizing
	for i := range b { // append bytes to it with key
		buffer = append(buffer, b[i]...)
		if i != len(b)-1 {
			buffer = append(buffer, splitKey...)
		}
	}
	return buffer, nil
}

```

### Core Architecture Module: `netclient/ncutils/iface.go`
```
package ncutils

import (
	"net"
)

// StringSliceContains - sees if a string slice contains a string element
func StringSliceContains(slice []string, item string) bool {
	for _, s := range slice {
		if s == item {
			return true
		}
	}
	return false
}

func IpIsPrivate(ipnet net.IP) bool {
	return ipnet.IsPrivate() || ipnet.IsLoopback()
}

```

### Core Architecture Module: `netclient/ncutils/netclientutils.go`
```
package ncutils

import (
	"bytes"
	"encoding/gob"
)

// DEFAULT_GC_PERCENT - garbage collection percent
const DEFAULT_GC_PERCENT = 100

// == OS PATH FUNCTIONS ==

// ConvertKeyToBytes - util to convert a key to bytes to use elsewhere
func ConvertKeyToBytes(key *[32]byte) ([]byte, error) {
	var buffer bytes.Buffer
	var enc = gob.NewEncoder(&buffer)
	if err := enc.Encode(key); err != nil {
		return nil, err
	}
	return buffer.Bytes(), nil
}

// ConvertBytesToKey - util to convert bytes to a key to use elsewhere
func ConvertBytesToKey(data []byte) (*[32]byte, error) {
	var buffer = bytes.NewBuffer(data)
	var dec = gob.NewDecoder(buffer)
	var result = new([32]byte)
	var err = dec.Decode(result)
	if err != nil {
		return nil, err
	}
	return result, err
}

```

### Core Architecture Module: `netclient/ncutils/util.go`
```
package ncutils

// CheckInInterval - the interval for check-in time in units/minute
const CheckInInterval = 1

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4086** (2026-07-15): **[Bug]: NAT/Masquarade dont work since Update to v1.6**
  *Symptoms*: ### Contact Details  _No response_  ### What happened?  Since ive updated to v1.6 the Site-2-Site Access isnt working anymore when no routes are set. It worked like a charm until update ...  ### Version  v1.6.0  ### What OS are you using?  Linux  ### Relevant log output  ```shell  ```  ### Contributing guidelines  - [x] Yes, I did.
  **Post-Mortem & Fix Analysis**:
  > Hi @maieredv-manuel,  Thanks for reporting this.  Could you provide a few more details about your setup?  1. Can you describe your Site-to-Site topology (how many egress gateways/sites are connected)? 2. When you say "no routes are set", do you mean there are no Site-to-Site routes configured at all? 3. Is NAT enabled on the egress gateways? 4. What traffic are you expecting to pass through the egress gateway (source subnet → destination subnet)? 5. Was this same configuration working on v1.5.x without any additional routes configured?  If you could also share your Site-to-Site configuration (screenshots or relevant settings), that would help us understand the scenario and try to reproduce it.  Best, Majdi
  > Hi @Mejdii   sorry ... i was in hurry ...   1. we have a "Cloud-Hub" as Node and Gateway, all Site Nodes (in that case 3) are connection to the "Cloud-Hub" (so we need no Portforwarding on the Sites). We have one Egress rule for every Side via the Site-Node.  2. Sure, Site-to-Site Routes in netmaker are set. But we are using Direct-NAT via Netmaker > so we dont needed to create any Static Routes per Site. 3. Yes, is enabled, and worked like it should until Update to 1.6.0 4. Yes, "simple" Site-to-Site and access from "Config-Nodes" to the Sites. 5. Yes, worked, ive changed nothing, only Updated to 1.6  Ive found an workaround for that:    When i enable masquarade via: "nft add rule inet nat POSTROUTING iifname "eth0" masquerade" then it works again. But netclient flushes all nft rules every XX Hours, then it again stopes working :-(  I also get this Log Output:  Jul 10 14:14:30 WBG-NM-NODE01 netclient[302]: [netclient] 2026-07-10 14:14:30 InsertEgressRoutingRules called for egress f0dd

- **Issue #4084** (2026-07-20): **[Bug]: Can't create admin user in self-hosted setup**
  *Symptoms*: ### Contact Details  _No response_  ### What happened?  After successful setup I'm unable to create first user. I'm following https://docs.netmaker.io/docs/server-installation/quick-install and log in part says:  `On the login screen, use the initial admin credentials created during installation.`  but the installation process does not display or ask for any credentials. I tried:  nmctl user create --admin --name admin --password password  2026/07/11 15:28:08 Error Status: 400 Response: {"Code":400,"Message":"record not found","Response":null}  nmctl server has_admin 2026/07/11 15:28:33 Error Status: 404 Response: 404 page not found  Why can't I use nmctl? I specifically downloaded 1.6.0 version of nmctl. How can I crate the admin user?   ### Version  v1.6.0  ### What OS are you using?  Linux  ### Relevant log output  ```shell  ```  ### Contributing guidelines  - [x] Yes, I did.
  **Post-Mortem & Fix Analysis**:
  > Removing the user from db in  /var/lib/docker/volumes/netmaker_sqldata/_data/netmaker.db gave me the registration page again. 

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

### Incident Patch 1: `7e066b7d` (2026-12-18)
**Commit Message**: Fix: Host Register Blocking (#4299)

* fix(go): remove host zombie checks;

* fix(go): start tenant zombie management for new tenants;

* fix(go): stop worker when tenant is deleted; skip channel close to prevent panic;

**File**: `logic/hosts.go` (modified, +0/-1)
```diff
@@ -187,7 +187,6 @@ func CreateHost(ctx context.Context, h *schema.Host) error {
 	}
 	h.ManageSSH = GetServerSettings(ctx).ManageSSH
 
-	checkForZombieHosts(ctx, h)
 	return h.Upsert(ctx)
 }
 
```

**File**: `logic/zombie.go` (modified, +44/-68)
```diff
@@ -19,24 +19,20 @@ const (
 	ZOMBIE_TIMEOUT = 6
 	// ZOMBIE_DELETE_TIME - timeout in minutes for zombie node deletion
 	ZOMBIE_DELETE_TIME = 10
+	// ZOMBIE_TENANT_CHECK_INTERVAL - interval in hours for picking up new and deleted tenants
+	ZOMBIE_TENANT_CHECK_INTERVAL = 1
 )
 
 var (
-	// zombieChans and hostZombieChans map tenant ID -> that tenant's zombie-candidate channel.
-	zombieChans     sync.Map
-	hostZombieChans sync.Map
+	// zombieChans maps tenant ID -> that tenant's zombie-candidate channel.
+	zombieChans sync.Map
 )
 
 func zombieChan(tenantID string) chan uuid.UUID {
 	ch, _ := zombieChans.LoadOrStore(tenantID, make(chan uuid.UUID, 10))
 	return ch.(chan uuid.UUID)
 }
 
-func hostZombieChan(tenantID string) chan uuid.UUID {
-	ch, _ := hostZombieChans.LoadOrStore(tenantID, make(chan uuid.UUID, 10))
-	return ch.(chan uuid.UUID)
-}
-
 // CheckZombies - checks if new node has same hostid as existing node
 // if so, existing node is added to zombie node quarantine list
 // also cleans up nodes past their expiration date
@@ -59,58 +55,59 @@ func CheckZombies(ctx context.Context, _node *schema.Node) {
 	}
 }
 
-// checkForZombieHosts - checks if new host has the same macAddress as an existing host
-// if true, existing host is added to host zombie collection
-func checkForZombieHosts(ctx context.Context, h *schema.Host) {
-	hosts, err := (&schema.Host{}).ListAll(db.WithContext(ctx))
-	if err != nil {
-		logger.Log(3, "error retrieving all hosts", err.Error())
-	}
-	hostZombies := hostZombieChan(scope.ID(ctx))
-	for _, existing := range hosts {
-		if existing.ID == h.ID {
-			//probably an unnecessary check as new host should not be in database yet, but just in case
-			//skip self
-			continue
+// ManageZombies - runs a zombie-management worker for each tenant. Every hour it starts
+// workers for new tenants and stops those of deleted ones.
+func ManageZombies(ctx context.Context) {
+	logger.Log(2, "Zombie management started")
+	// tenant ID -> cancel func of that tenant's worker
+	workers := make(map[string]context.CancelFunc)
+	syncWorkers := func() {
+		tenants, err := (&schema.Tenant{}).List(db.WithContext(ctx))
+		if err != nil {
+			logger.Log(1, "failed to list tenants for zombie management", err.Error())
+			return
 		}
-		if existing.MacAddress.String() == h.MacAddress.String() {
-			//add to hostZombies
-			hostZombies <- existing.ID
-			//add all nodes belonging to host to zombile list
-			for _, node := range existing.Nodes {
-				id, err := uuid.Parse(node)
-				if err != nil {
-					logger.Log(3, "error parsing uuid from host.Nodes", err.Error())
-					continue
-				}
-				hostZombies <- id
+		current := make(map[string]struct{}, len(tenants))
+		for _, tenant := range tenants {
+			current[tenant.ID] = struct{}{}
+			if _, ok := workers[tenant.ID]; ok {
+				continue
+			}
+			workerCtx, cancel := context.WithCancel(db.WithContext(ctx))
+			workers[tenant.ID] = cancel
+			go manageTenantZombies(scope.WithContext(workerCtx, scope.TenantScope, tenant.ID))
+		}
+		for tenantID, cancel := range workers {
+			if _, ok := current[tenantID]; !ok {
+				logger.Log(1, "stopping zombie management for deleted tenant", tenantID)
+				cancel()
+				delete(workers, tenantID)
+				zombieChans.Delete(tenantID)
 			}
 		}
 	}
-}
 
-// ManageZombies - lists tenants and starts a per-tenant zombie-management worker for each.
-func ManageZombies(ctx context.Context) {
-	logger.Log(2, "Zombie management started")
-	tenants, err := (&schema.Tenant{}).List(db.WithContext(ctx))
-	if err != nil {
-		logger.Log(1, "failed to list tenants for zombie management", err.Error())
-	}
-	for _, tenant := range tenants {
-		tenantCtx := scope.WithContext(db.WithContext(ctx), scope.TenantScope, tenant.ID)
-		go manageTenantZombies(tenantCtx)
+	syncWorkers()
+	ticker := time.NewTicker(time.Hour * ZOMBIE_TENANT_CHECK_INTERVAL)
+	defer ticker.Stop()
+	for {
+		select {
+		case <-ctx.Done():
+			// DeleteNodesCh is left open: other goroutines may still be sending on it,
+			// and a send on a closed channel panics.
+			return
+		case <-ticker.C:
+			syncWorkers()
+		}
 	}
-	<-ctx.Done()
-	close(DeleteNodesCh)
 }
 
 // manageTenantZombies - goroutine which adds/removes/deletes nodes from a single tenant's
 // zombie node quarantine list.
 func manageTenantZombies(ctx context.Context) {
 	tenantID := scope.ID(ctx)
 	zombieCh := zombieChan(tenantID)
-	hostZombieCh := hostZombieChan(tenantID)
-	var zombies, hostZombies []uuid.UUID
+	var zombies []uuid.UUID
 
 	go initializeZombies(ctx)
 	go checkPendingRemovalNodes(ctx)
@@ -124,8 +121,6 @@ func manageTenantZombies(ctx context.Context) {
 			return
 		case id := <-zombieCh:
 			zombies = append(zombies, id)
-		case id := <-hostZombieCh:
-			hostZombies = append(hostZombies, id)
 		case <-ticker.C: // run this check 4 times a day
 			logger.Log(3, "checking for zombie nodes", "tenant", tenantID)
 			cleanupOrphanedNodes(ctx)
@@ -151,25 +146,6 @@ func manageTenantZombies(ctx context
```

---

### Incident Patch 2: `8a943658` (2026-12-17)
**Commit Message**: Enhance security policy with detailed reporting and guidelines

Expanded the security policy to include detailed reporting guidelines, vulnerability assessment processes, and responsible disclosure expectations.

**File**: `SECURITY.md` (modified, +56/-5)
```diff
@@ -1,12 +1,63 @@
 # Security Policy
 
-Netmaker is reliant on secure networking. If you find a vulnerability or bug please report it.
-Depending on complexity or severity, the Gravitl team may compensate (aka. bug bounty) the reporter. 
-However, there is no official bug bounty program up yet for the Netmaker project.
+Netmaker takes the security of its products and services seriously and welcomes responsible vulnerability disclosures from the security community.
 
 ## Supported Versions
-- We currently are only able to support work on the latest version(s)
+
+Security and maintenance fixes are generally provided for the latest supported releases of Netmaker.
+
+Netmaker may deliver security and maintenance fixes to existing release branches and container images without incrementing the product version.
+
+Individual component builds may be identified by their build revision, Git commit SHA, or container image digest.
+
+Security researchers should validate their findings against the latest patched build and corresponding supported release branch. Reports based on an original release tag may reference issues that have already been addressed.
+
+Customers are encouraged to keep their deployments updated with the latest patched builds of supported releases.
 
 ## Reporting a Vulnerability
 
-Security vulnerabilities may be reported to `security@netmaker.io`. Netmaker maintains a coordinated vulnerability disclosure process and reviews all reports in accordance with our [Vulnerability Disclosure Policy](https://www.netmaker.io/cybersecurity-incident-disclosure-policy).
+Security vulnerabilities should be reported to [security@netmaker.io](mailto\:security@netmaker.io).
+
+Reports should include:
+
+- Affected product, version, and component.
+- Affected build revision or Git commit, where available.
+- A clear description of the vulnerability.
+- Reproducible steps or a proof of concept.
+- Demonstrated security impact and exploitation prerequisites.
+
+Reports based solely on automated scanning or theoretical findings without sufficient supporting evidence may be deprioritised.
+
+Please avoid submitting multiple reports for the same underlying vulnerability.
+
+## Vulnerability Assessment and Remediation
+
+Netmaker assesses and prioritises reported vulnerabilities based on severity, exploitability, affected components, and potential impact.
+
+Confirmed vulnerabilities are addressed through our internal vulnerability management process. Security fixes may be delivered through component-specific patches or subsequent product releases.
+
+Reports concerning previously resolved vulnerabilities may be classified as duplicates.
+
+Due to the volume of submissions, Netmaker does not guarantee individual responses, ongoing status updates, or specific remediation timelines for every report. We may contact reporters when additional information is required.
+
+Security advisories will be published where appropriate, identifying affected versions, fixed builds, and recommended remediation steps.
+
+## Responsible Disclosure
+
+Researchers are expected to:
+
+- Conduct testing only within authorised environments.
+- Avoid accessing, modifying, or exposing customer data.
+- Avoid disrupting Netmaker services, infrastructure, or other users.
+- Avoid destructive testing, unsolicited bulk communications, and abuse of production services.
+- Provide Netmaker a reasonable opportunity to investigate and remediate reported vulnerabilities before public disclosure.
+
+## Bug Bounty
+
+Netmaker does not currently operate a formal bug bounty program. Submission of a vulnerability report does not establish any entitlement to financial compensation.
+
+## Cybersecurity Incidents
+
+Cybersecurity incidents affecting Netmaker services or customer data are handled separately under our [Cybersecurity Incident Disclosure Policy](https://www.netmaker.io/cybersecurity-incident-disclosure-policy).
+
+Nothing in this policy limits Netmaker's applicable legal, regulatory, or contractual obligations.
```

---

### Incident Patch 3: `e706dd73` (2026-12-18)
**Commit Message**: build(deps): bump google.golang.org/api from 0.278.0 to 0.317.0 (#4276)

Bumps [google.golang.org/api](https://github.com/googleapis/google-api-go-client) from 0.278.0 to 0.317.0.
- [Release notes](https://github.com/googleapis/google-api-go-client/releases)
- [Changelog](https://github.com/googleapis/google-api-go-client/blob/main/CHANGES.md)
- [Commits](https://github.com/googleapis/google-api-go-client/compare/v0.278.0...v0.317.0)

---
updated-dependencies:
- dependency-name: google.golang.org/api
  dependency-version: 0.317.0
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

**File**: `go.mod` (modified, +20/-19)
```diff
@@ -14,11 +14,11 @@ require (
 	github.com/skip2/go-qrcode v0.0.0-20200617195104-da1b6568686e
 	github.com/stretchr/testify v1.12.1
 	go.uber.org/automaxprocs v1.6.0
-	golang.org/x/crypto v0.57.0
-	golang.org/x/net v0.58.0 // indirect
-	golang.org/x/oauth2 v0.37.0
-	golang.org/x/sys v0.48.0 // indirect
-	golang.org/x/text v0.42.0 // indirect
+	golang.org/x/crypto v0.59.0
+	golang.org/x/net v0.63.0 // indirect
+	golang.org/x/oauth2 v0.38.0
+	golang.org/x/sys v0.50.0 // indirect
+	golang.org/x/text v0.44.0 // indirect
 	golang.zx2c4.com/wireguard/wgctrl v0.0.0-20221104135756-97bc4ad4a1cb
 	gopkg.in/yaml.v3 v3.0.1
 )
@@ -48,9 +48,9 @@ require (
 	github.com/pquerna/otp v1.5.0
 	github.com/sams96/rgeo v1.3.0
 	github.com/spf13/cobra v1.10.2
-	golang.org/x/time v0.15.0
-	google.golang.org/api v0.278.0
-	google.golang.org/grpc v1.84.0
+	golang.org/x/time v0.16.0
+	google.golang.org/api v0.317.0
+	google.golang.org/grpc v1.85.0
 	google.golang.org/protobuf v1.36.12
 	gopkg.in/mail.v2 v2.3.1
 	gorm.io/datatypes v1.2.7
@@ -62,9 +62,9 @@ require (
 require github.com/hashicorp/go-cleanhttp v0.5.2 // indirect
 
 require (
-	cloud.google.com/go/auth v0.20.0 // indirect
-	cloud.google.com/go/auth/oauth2adapt v0.2.8 // indirect
-	cloud.google.com/go/compute/metadata v0.9.0 // indirect
+	cloud.google.com/go/auth v0.24.1-0.20261001053825-dbc26066f70a // indirect
+	cloud.google.com/go/auth/oauth2adapt v0.3.1 // indirect
+	cloud.google.com/go/compute/metadata v0.10.0 // indirect
 	github.com/ClickHouse/ch-go v0.74.0 // indirect
 	github.com/andybalholm/brotli v1.2.6 // indirect
 	github.com/boombuler/barcode v1.0.1-0.20190219062509-6c824513bacc // indirect
@@ -78,9 +78,9 @@ require (
 	github.com/go-sql-driver/mysql v1.8.1 // indirect
 	github.com/goccy/go-json v0.10.6 // indirect
 	github.com/golang/geo v0.0.0-20230421003525-6adc56603217 // indirect
-	github.com/google/s2a-go v0.1.9 // indirect
-	github.com/googleapis/enterprise-certificate-proxy v0.3.15 // indirect
-	github.com/googleapis/gax-go/v2 v2.22.0 // indirect
+	github.com/google/s2a-go v0.1.11 // indirect
+	github.com/googleapis/enterprise-certificate-proxy v0.3.25 // indirect
+	github.com/googleapis/gax-go/v2 v2.27.0 // indirect
 	github.com/hashicorp/golang-lru/v2 v2.0.7 // indirect
 	github.com/inconshreveable/mousetrap v1.1.0 // indirect
 	github.com/jackc/pgpassfile v1.0.0 // indirect
@@ -99,11 +99,12 @@ require (
 	github.com/twpayne/go-geom v1.6.0 // indirect
 	go.opentelemetry.io/auto/sdk v1.2.1 // indirect
 	go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.69.0 // indirect
-	go.opentelemetry.io/otel v1.46.0 // indirect
-	go.opentelemetry.io/otel/metric v1.46.0 // indirect
-	go.opentelemetry.io/otel/trace v1.46.0 // indirect
+	go.opentelemetry.io/otel v1.47.0 // indirect
+	go.opentelemetry.io/otel/log v1.47.0 // indirect
+	go.opentelemetry.io/otel/metric v1.47.0 // indirect
+	go.opentelemetry.io/otel/trace v1.47.0 // indirect
 	go.yaml.in/yaml/v3 v3.0.5 // indirect
-	google.golang.org/genproto/googleapis/rpc v0.0.0-20260706201446-f0a921348800 // indirect
+	google.golang.org/genproto/googleapis/rpc v0.0.0-20261118221215-c8830f628b3f // indirect
 	gopkg.in/alexcesaro/quotedprintable.v3 v3.0.0-20150716171945-2caba252f4dc // indirect
 	gorm.io/driver/mysql v1.5.6 // indirect
 )
@@ -115,5 +116,5 @@ require (
 	github.com/hashicorp/go-version v1.9.0
 	github.com/leodido/go-urn v1.5.0 // indirect
 	github.com/mattn/go-runewidth v0.0.16 // indirect
-	golang.org/x/sync v0.23.0 // indirect
+	golang.org/x/sync v0.25.0 // indirect
 )
```

**File**: `go.sum` (modified, +48/-46)
```diff
@@ -1,9 +1,9 @@
-cloud.google.com/go/auth v0.20.0 h1:kXTssoVb4azsVDoUiF8KvxAqrsQcQtB53DcSgta74CA=
-cloud.google.com/go/auth v0.20.0/go.mod h1:942/yi/itH1SsmpyrbnTMDgGfdy2BUqIKyd0cyYLc5Q=
-cloud.google.com/go/auth/oauth2adapt v0.2.8 h1:keo8NaayQZ6wimpNSmW5OPc283g65QNIiLpZnkHRbnc=
-cloud.google.com/go/auth/oauth2adapt v0.2.8/go.mod h1:XQ9y31RkqZCcwJWNSx2Xvric3RrU88hAYYbjDWYDL+c=
-cloud.google.com/go/compute/metadata v0.9.0 h1:pDUj4QMoPejqq20dK0Pg2N4yG9zIkYGdBtwLoEkH9Zs=
-cloud.google.com/go/compute/metadata v0.9.0/go.mod h1:E0bWwX5wTnLPedCKqk3pJmVgCBSM6qQI1yTBdEb3C10=
+cloud.google.com/go/auth v0.24.1-0.20261001053825-dbc26066f70a h1:jW1ZLFy9oa5ai8LOI40z6s+DL1cO/L1KSm9hVGnibn8=
+cloud.google.com/go/auth v0.24.1-0.20261001053825-dbc26066f70a/go.mod h1:1dmBXa9xfBvBr39ZnDUDkaaA91ccq9CcqENDgJA4d7c=
+cloud.google.com/go/auth/oauth2adapt v0.3.1 h1:BKLDdbWS7pafd820dsyFDF6fPEzIGqr7ny6hbTzCCgE=
+cloud.google.com/go/auth/oauth2adapt v0.3.1/go.mod h1:B1nM4FJDxoDqAt3PXFG4IflUoQ5kvWAOOM3R+5wAszg=
+cloud.google.com/go/compute/metadata v0.10.0 h1:pyKMUQSwchgkIBBJGdILqQbs/BNJXqwSA7Ej6LAvvtY=
+cloud.google.com/go/compute/metadata v0.10.0/go.mod h1:rGFHRrIif570kSibjFTMbt6/4/tzgJWFGI/HVol4GIk=
 filippo.io/edwards25519 v1.2.0 h1:crnVqOiS4jqYleHd9vaKZ+HKtHfllngJIiOpNpoJsjo=
 filippo.io/edwards25519 v1.2.0/go.mod h1:xzAOLCNug/yB62zG1bQ8uziwrIqIuxhctzJT18Q77mc=
 github.com/ClickHouse/ch-go v0.74.0 h1:uYs2m4wIt0ZHSM1E72rg0maCfzhR2V3xWb/vZEgpeWE=
@@ -79,14 +79,14 @@ github.com/golang/protobuf v1.5.4 h1:i7eJL8qZTpSEXOPTxNKhASYpMn+8e5Q6AdndVa1dWek
 github.com/golang/protobuf v1.5.4/go.mod h1:lnTiLA8Wa4RWRcIUkrtSVa5nRhsEGBg48fD6rSs7xps=
 github.com/google/go-cmp v0.7.0 h1:wk8382ETsv4JYUZwIsn6YpYiWiBsYLSJiTsyBybVuN8=
 github.com/google/go-cmp v0.7.0/go.mod h1:pXiqmnSA92OHEEa9HXL2W4E7lf9JzCmGVUdgjX3N/iU=
-github.com/google/s2a-go v0.1.9 h1:LGD7gtMgezd8a/Xak7mEWL0PjoTQFvpRudN895yqKW0=
-github.com/google/s2a-go v0.1.9/go.mod h1:YA0Ei2ZQL3acow2O62kdp9UlnvMmU7kA6Eutn0dXayM=
+github.com/google/s2a-go v0.1.11 h1:7v1V1TraNGP63WptsAkNqr2w8jgm4vM6A6qx6Lsw9iM=
+github.com/google/s2a-go v0.1.11/go.mod h1:pz4tyvwXvJLLbyrkh6FW1eS2zPUXMaTmyNhYtyP2tNw=
 github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
 github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=
-github.com/googleapis/enterprise-certificate-proxy v0.3.15 h1:xolVQTEXusUcAA5UgtyRLjelpFFHWlPQ4XfWGc7MBas=
-github.com/googleapis/enterprise-certificate-proxy v0.3.15/go.mod h1:vqVt9yG9480NtzREnTlmGSBmFrA+bzb0yl0TxoBQXOg=
-github.com/googleapis/gax-go/v2 v2.22.0 h1:PjIWBpgGIVKGoCXuiCoP64altEJCj3/Ei+kSU5vlZD4=
-github.com/googleapis/gax-go/v2 v2.22.0/go.mod h1:irWBbALSr0Sk3qlqb9SyJ1h68WjgeFuiOzI4Rqw5+aY=
+github.com/googleapis/enterprise-certificate-proxy v0.3.25 h1:n/6K8rCcoQQjGZ+o5irYrdwAFZIclQMXq0yeJyK2FaI=
+github.com/googleapis/enterprise-certificate-proxy v0.3.25/go.mod h1:hEjCmnoakQzv5ImLUp6alkY7XgLlNoAxwTXmhHHNIsI=
+github.com/googleapis/gax-go/v2 v2.27.0 h1:qe2iQOUzxb3fd6x6ewpIEixPQhJ+0Ihc/RRZhKA/2g0=
+github.com/googleapis/gax-go/v2 v2.27.0/go.mod h1:RofiqDw3ehcG4L0H1zO3D2Itpwd3/uS/7wdmbNDF1DE=
 github.com/goombaio/namegenerator v0.0.0-20181006234301-989e774b106e h1:XmA6L9IPRdUr28a+SK/oMchGgQy159wvzXA5tJ7l+40=
 github.com/goombaio/namegenerator v0.0.0-20181006234301-989e774b106e/go.mod h1:AFIo+02s+12CEg8Gzz9kzhCbmbq6JcKNrhHffCGA9z4=
 github.com/gorilla/handlers v1.5.2 h1:cLTUSsNkgcwhgRqvCNmdbRWG0A3N4F+M2nWKdScwyEE=
@@ -188,51 +188,53 @@ go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc v0.6
 go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc v0.67.0/go.mod h1:NoUCKYWK+3ecatC4HjkRktREheMeEtrXoQxrqYFeHSc=
 go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.69.0 h1:8tvICD4vSTOOsNrsI4Ljf6C+6UKvpTEH5XY3JMoyPoo=
 go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.69.0/go.mod h1:z9+yiacE0IHRqM4qFfkbt/JYlmYXgss8GY/jXoNuPJI=
-go.opentelemetry.io/otel v1.46.0 h1:FHt5/CDyVxi/8IM1CH7VE/rRgq3kLHa2mSTVMO8AWyc=
-go.opentelemetry.io/otel v1.46.0/go.mod h1:Gj3SEScelsNC45tp4nSxRYlS+f5iez7W8XPMCt905kE=
-go.opentelemetry.io/otel/metric v1.46.0 h1:yBnkXvgV7AXFILZc5K6IZe/CBFF3OS7BJ8ov6/lj0K8=
-go.opentelemetry.io/otel/metric v1.46.0/go.mod h1:iPmdWqifKUdzziPkvvzIJXITl56fQx2mGM/DHLB3/2o=
-go.opentelemetry.io/otel/sdk v1.44.0 h1:nHYwb9lK+fJPU/dnT6s7W7Z8itMWyqrnVfbheVYrZ58=
-go.opentelemetry.io/otel/sdk v1.44.0/go.mod h1:Osuydd3Se74nqjAKxid74N5eC+jfEqfTegHRnq58oK0=
-go.opentelemetry.io/otel/sdk/metric v1.44.0 h1:3LlKgI+VjbVsjNRFZJZAJ30WjXC5VkNRks6si09iEfI=
-go.opentelemetry.io/otel/sdk/metric v1.44.0/go.mod h1:5B5pMARnXxKhltooO4xUuCBorl65a4EpnTalObqOigA=
-go.opentelemetry.io/otel/trace v1.46.0 h1:OULy7ccdJnZtJ0UDYFOIGaCmiWzJ8Vi2G/Rsu60qs1c=
-go.opentelemetry.io/otel/trace v1.46.0/go.mod h1:J7GAXweO77XSFkB/rmAqk9D6ihszhFjLU+d9WuUxDLI=
+go.opentelemetry.io/otel v1.47.0 h1:j7ALJ/zgkS7Z6aeJW09p8VC9804bC+PpeTfCD4XPnOM=
+go.opentelemetry.io/otel v1.47.0/go.mod h1:8wS9O2qfXrYrzp6hIF/HOYJ
```

#### Recent Merged Pull Requests:
- **PR #4304** (2026-12-18): Master (@abhishek9686)
- **PR #4303** (2026-12-17): NM-438: Enhance security policy with detailed reporting and guidelines (@abhishek9686)
- **PR #4301** (2026-12-17): NM-438: Enhance security policy with detailed reporting and guidelines (@abhishek9686)
- **PR #4299** (2026-12-18): Fix: Host Register Blocking (@VishalDalwadi)
- **PR #4298** (2026-12-15): Master (@abhishek9686)
- **PR #4297** (2026-12-15): Release v1.8.0 (@abhishek9686)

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
