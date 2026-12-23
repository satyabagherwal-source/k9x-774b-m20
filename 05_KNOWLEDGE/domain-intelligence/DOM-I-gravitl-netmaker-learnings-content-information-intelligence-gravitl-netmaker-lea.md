# Domain I — Content & Information Intelligence: Content & Information Intelligence: gravitl-netmaker-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gravitl-netmaker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T15:59:12.161Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gravitl-netmaker-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl-netmaker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T15:59:12.161Z`  
> **Learning ID**: `LEARN-EVO-gravitl-netmaker-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gravitl-netmaker-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gravitl-netmaker-learnings.md`  
> **Source**: github ([https://github.com/gravitl/netmaker](https://github.com/gravitl/netmaker))  
> **Source Version**: `33388992`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T15:57:26.662Z  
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
> **Harvest Timestamp**: 2026-12-23T15:57:26.657Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gravitl/netmaker`
- **Description**: Netmaker is a WireGuard-powered Zero Trust networking platform for building fast, secure, and scalable virtual networks across clouds, devices, and infrastructure.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11915 stars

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

	if logic.UsesHybridTrafficKey(host) {
		key, err := deriveHybridHostKey(host, serverPrivTKey, nodePubTKey, ncutils.HybridHostToServer)
		if err != nil {
			return nil, err
		}
		return ncutils.BoxOpenWithKey(msg, key)
	}

	return ncutils.DeChunk(msg, nodePubTKey, serverPrivTKey)
}

// deriveHybridHostKey computes the hybrid key shared with host for one direction.
func deriveHybridHostKey(host *schema.Host, serverPrivKey, hostPubKey *[32]byte, direction string) (*[32]byte, error) {
	mlkemKey, err := logic.RetrieveMLKEMKey()
	if err != nil {
		return nil, err
	}
	secret, err := mlkemKey.Decapsulate(host.MLKEMCiphertext)
	if err != nil {
		return nil, err
	}
	return ncutils.DeriveHybridKey(serverPrivKey, hostPubKey, secret, host.MLKEMCiphertext, direction)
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
// ECDH between the server's private traffic key and the host's public one, and
// mixed with an ML-KEM secret for hosts that use hybrid keys.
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
	if logic.UsesHybridTrafficKey(host) {
		key, err := deriveHybridHostKey(host, serverPrivKey, hostPubKey, ncutils.HybridServerToHost)
		if err != nil {
			return nil, err
		}
		return key[:], nil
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

### Core Architecture Module: `netclient/ncutils/hybrid.go`
```
package ncutils

import (
	"crypto/hkdf"
	"crypto/mlkem"
	"crypto/rand"
	"crypto/sha256"
	"fmt"
	"io"

	"golang.org/x/crypto/nacl/box"
)

// HybridTrafficKeyMinVersion is the first release, of both server and client,
// with hybrid (X25519 + ML-KEM-768) traffic keys. It and newer versions use them.
const HybridTrafficKeyMinVersion = "v1.8.5"

// HKDF labels for DeriveHybridKey. Each direction gets its own key because the
// two directions use different ciphers.
const (
	HybridServerToHost = "netmaker-hybrid-traffic-key-v1 server-to-host"
	HybridHostToServer = "netmaker-hybrid-traffic-key-v1 host-to-server"
)

// DeriveHybridKey derives a 256-bit key from both the X25519 shared secret of
// the two traffic keys and an ML-KEM-768 shared secret, so recovering it
// requires breaking both. ciphertext is the ML-KEM ciphertext that carried
// mlkemSecret, and direction is one of the Hybrid* labels.
func DeriveHybridKey(localPrivate, remotePublic *[32]byte, mlkemSecret, ciphertext []byte, direction string) (*[32]byte, error) {
	if len(mlkemSecret) != mlkem.SharedKeySize || len(ciphertext) != mlkem.CiphertextSize768 {
		return nil, fmt.Errorf("invalid ML-KEM secret or ciphertext size: %d, %d", len(mlkemSecret), len(ciphertext))
	}
	var shared [32]byte
	box.Precompute(&shared, remotePublic, localPrivate)

	secret := make([]byte, 0, len(mlkemSecret)+len(shared))
	secret = append(secret, mlkemSecret...)
	secret = append(secret, shared[:]...)
	key, err := hkdf.Key(sha256.New, secret, ciphertext, direction, 32)
	if err != nil {
		return nil, err
	}
	return (*[32]byte)(key), nil
}

// BoxSealWithKey seals message as a single NaCl box with an already derived
// key: the nonce followed by the box. This is the layout of a one-chunk Chunk
// message. It is never split, so pieces of a message cannot be dropped or
// reordered without detection.
func BoxSealWithKey(message []byte, key *[32]byte) ([]byte, error) {
	var nonce [24]byte
	if _, err := io.ReadFull(rand.Reader, nonce[:]); err != nil {
		return nil, err
	}
	return box.SealAfterPrecomputation(nonce[:], message, &nonce, key), nil
}

// BoxOpenWithKey opens a message sealed by BoxSealWithKey.
func BoxOpenWithKey(encrypted []byte, key *[32]byte) ([]byte, error) {
	if len(encrypted) < 24 {
		return nil, fmt.Errorf("encrypted message too short: %d bytes", len(encrypted))
	}
	decrypted, ok := box.OpenAfterPrecomputation(nil, encrypted[24:], (*[24]byte)(encrypted[:24]), key)
	if !ok {
		return nil, fmt.Errorf("could not decrypt message")
	}
	return decrypted, nil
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

### Incident Patch 1: `8ddc5729` (2026-12-23)
**Commit Message**: Security Fixes (#4327)

* fix: remove unused github actions files;

* fix: remove unused mq topic;

* fix: prevent panic on invalid host id;

* fix: check resource directly;

* fix: add flag to allow preauth token as valid;

* fix: redact value for enrollment key subject audit logs;

* fix: redact secret fields in audit log events;

---------

Co-authored-by: Abhishek Kondur <[REDACTED_EMAIL]>

**File**: `.github/workflows/branchtest.yml` (removed, +0/-67)
```diff
@@ -1,67 +0,0 @@
-name: Deploy and Test Branch
-
-on:
-  workflow_dispatch:
-    inputs:
-      branch:
-        description: 'Branch to deploy and test'
-        required: true
-        default: 'develop'
-  pull_request:
-      types: [opened, synchronize, reopened]
-      branches: [develop]
-
-jobs:
-  skip-check:
-    runs-on: ubuntu-latest
-    outputs:
-      skip: ${{ steps.skip.outputs.skip }}
-    steps:
-      - id: skip
-        uses: fkirc/skip-duplicate-actions@v5
-        with:
-          concurrent_skipping: 'always'
-  
-  getbranch:
-    runs-on: ubuntu-latest
-    needs: skip-check
-    if: ${{ needs.skip-check.outputs.skip != 'true' }}
-    outputs:
-      netclientbranch: ${{ steps.getbranch.outputs.netclientbranch }}
-      netmakerbranch: ${{ steps.getbranch.outputs.netmakerbranch }}
-    steps:
-      - name: Determine branches
-        id: determine_branches
-        run: |
-          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
-            echo "NETMAKER_BRANCH=${{ github.event.inputs.branch }}" >> $GITHUB_ENV
-            echo "NETCLIENT_BRANCH=${{ github.event.inputs.branch }}" >> $GITHUB_ENV
-          else
-            echo "NETMAKER_BRANCH=${{ github.head_ref }}" >> $GITHUB_ENV
-            echo "NETCLIENT_BRANCH=develop" >> $GITHUB_ENV
-          fi
-      - name: Checkout netclient repository
-        uses: actions/checkout@v7
-        with:
-          repository: gravitl/netclient
-          fetch-depth: 0
-      - name: Check if netclient branch exists and set output
-        id: getbranch 
-        run: |
-          if git ls-remote --heads origin ${{ env.NETCLIENT_BRANCH }} | grep -q ${{ env.NETCLIENT_BRANCH }}; then
-            echo "netclient branch ${{ env.NETCLIENT_BRANCH }} exists"
-            echo "netclientbranch=${{ env.NETCLIENT_BRANCH }}" >> $GITHUB_OUTPUT
-          else
-            echo "netclient branch ${{ env.NETCLIENT_BRANCH }} does not exist, using develop"
-            echo "netclientbranch=develop" >> $GITHUB_OUTPUT
-          fi
-          echo "netmakerbranch=${{ env.NETMAKER_BRANCH }}" >> $GITHUB_OUTPUT
-
-  branchtest:
-    uses: gravitl/devops/.github/workflows/testdeploybranch.yml@master
-    needs: [getbranch, skip-check]
-    with:
-      netclientbranch: ${{ needs.getbranch.outputs.netclientbranch }}
-      netmakerbranch: ${{ needs.getbranch.outputs.netmakerbranch }}
-      tag: ${{ github.run_id }}-${{ github.run_attempt }}
-    secrets: inherit
```

**File**: `.github/workflows/deletedroplets.yml` (removed, +0/-143)
```diff
@@ -1,143 +0,0 @@
-name: Delete Droplets
-
-on:
-  workflow_run:
-    workflows: [Deploy and Test Branch]
-    types:
-      - completed
-
-jobs:
-  on-success:
-    runs-on: ubuntu-latest
-    if: ${{ github.event.workflow_run.conclusion == 'success' }}
-    steps:
-      - name: get logs
-        uses: dawidd6/action-download-artifact@v28
-        with:
-          run_id: ${{ github.event.workflow_run.id}}
-          if_no_artifact_found: warn
-      - name: get server name
-        run: |
-          echo "SERVER=$(cat ./server/server)" >> $GITHUB_ENV
-      - name: get PR
-        env:
-          GH_TOKEN: ${{ github.token }}
-        run: |
-          echo "pull_request=$(gh api -H 'Accept: application/vnd.github+json' -H 'X-Github-Api-Version: 2022-11-28' \
-            /repos/${{ github.repository}}/actions/runs/${{ github.event.workflow_run.id }} | jq .pull_requests[0].number)" >> $GITHUB_ENV
-      - name: discord success message
-        uses: appleboy/discord-action@master
-        with:
-          webhook_id: ${{ secrets.DISCORD_WEBHOOK_ID }}
-          webhook_token: ${{ secrets.DISCORD_WEBHOOK_TOKEN }}
-          color: "#42f545"
-          username: "GitHub Bot"
-          message: " ${{ github.repository }}:${{ github.event.workflow_run.name }}:PR ${{ env.pull_request }} was successful: droplets from this workflow (tag ${{ github.event.workflow_run.id }}-${{ github.event.workflow_run.run_attempt}}) will be deleted in 15 min"
-          file: ./results/results.log
-      - name: delete droplets
-        if: success() || failure()
-        run: |
-          sleep 30m
-          response=$(curl -X DELETE \
-            -H "Content-Type: application/json" \
-            -H "Authorization: Bearer $DIGITALOCEAN_TOKEN" \
-            -w "\n%{http_code}" \
-            "https://api.digitalocean.com/v2/droplets?tag_name=$TAG")
-          
-          status_code=$(echo "$response" | tail -n1)
-          body=$(echo "$response" | sed '$d')
-          
-          echo "Response body: $body"
-          echo "Status code: $status_code"
-          
-          if [ "$status_code" -eq 204 ]; then
-            echo "Droplets deleted successfully"
-          else
-            echo "Failed to delete droplets. Status code: $status_code"
-            exit 1
-          fi
-          sleep 1m
-        env:
-          DIGITALOCEAN_TOKEN: ${{ secrets.DO_TEST_TOKEN }}
-          TAG: ${{ github.event.workflow_run.id }}-${{ github.event.workflow_run.run_attempt }}
-      - name: mark server as available
-        if: success() || failure()
-        uses: appleboy/ssh-action@master
-        with:
-          host: server.${{ env.SERVER }}.clustercat.com
-          username: root
-          key: ${{ secrets.TESTING_SSH_KEY }}
-          script: |
-            rm /tmp/branchtest
-
-  on-failure:
-    runs-on: ubuntu-latest
-    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
-    steps:
-      - name: get logs
-        uses: dawidd6/action-download-artifact@v28
-        with:
-          run_id: ${{ github.event.workflow_run.id}}
-          if_no_artifact_found: warn
-      - name: get server name
-        run: |
-          echo "SERVER=$(cat ./server/server)" >> $GITHUB_ENV
-      - name: get PR
-        env:
-          GH_TOKEN: ${{ github.token }}
-        run: |
-          echo "pull_request=$(gh api -H 'Accept: application/vnd.github+json' -H 'X-Github-Api-Version: 2022-11-28' \
-            /repos/${{ github.repository}}/actions/runs/${{ github.event.workflow_run.id }} | jq .pull_requests[0].number)" >> $GITHUB_ENV
-      - name: discord failure message
-        uses: appleboy/discord-action@master
-        with:
-          webhook_id: ${{ secrets.DISCORD_WEBHOOK_ID }}
-          webhook_token: ${{ secrets.DISCORD_WEBHOOK_TOKEN }}
-          color: "#990000"
-          username: "GitHub Bot"
-          message: " ${{ github.repository}}:${{ github.event.workflow_run.name }}:PR ${{ env.pull_request}} failed: droplets from this workflow (tag ${{ github.event.workflow_run.id }}-${{ github.event.workflow_run.run_attempt }}) will be deleted in 3 hours"
-          file: ./results/results.log
-      - name: discord error message
-        uses: appleboy/discord-action@master
-        with:
-          webhook_id: ${{ secrets.DISCORD_WEBHOOK_ID }}
-          webhook_token: ${{ secrets.DISCORD_WEBHOOK_TOKEN }}
-          color: "#990000"
-          username: "GitHub Bot"
-          message: "errors from ${{ github.event.workflow_run.name }}"
-          file: ./results/errors.log
-      - name: delete droplets
-        if: success() || failure()
-        run: |
-          sleep 30m
-          response=$(curl -X DELETE \
-            -H "Content-Type: application/json" \
-            -H "Authorization: Bearer $DIGITALOCEAN_TOKEN" \
-            -w "\n%{http_code}" \
-            "https://api.digitalocean.com/v2/droplets?tag_name=$TAG")
-          
-          status_code=$(echo "$response" | tail -n1)
-          body=$(e
```

**File**: `auth/host_session.go` (modified, +1/-1)
```diff
@@ -138,7 +138,7 @@ func joinHostToNetworks(ctx context.Context, key models.EnrollmentKey, host *sch
 			logic.LogEvent(ctx, &models.Event{
 				Action: schema.JoinHostToNet,
 				Source: models.Subject{
-					ID:   key.Value,
+					ID:   key.ID,
 					Name: sourceName,
 					Type: schema.EnrollmentKeySub,
 				},
```

**File**: `controllers/enrollmentkeys.go` (modified, +5/-5)
```diff
@@ -233,7 +233,7 @@ func regenerateEnrollmentKeyToken(w http.ResponseWriter, r *http.Request) {
 		},
 		TriggeredBy: r.Header.Get("user"),
 		Target: models.Subject{
-			ID:   newKey.Value,
+			ID:   newKey.ID,
 			Name: enrollmentKeyName(newKey),
 			Type: schema.EnrollmentKeySub,
 		},
@@ -277,7 +277,7 @@ func deleteEnrollmentKey(w http.ResponseWriter, r *http.Request) {
 		},
 		TriggeredBy: r.Header.Get("user"),
 		Target: models.Subject{
-			ID:   keyID,
+			ID:   key.ID,
 			Name: enrollmentKeyName(key),
 			Type: schema.EnrollmentKeySub,
 		},
@@ -392,7 +392,7 @@ func createEnrollmentKey(w http.ResponseWriter, r *http.Request) {
 		},
 		TriggeredBy: r.Header.Get("user"),
 		Target: models.Subject{
-			ID:   newKey.Value,
+			ID:   newKey.ID,
 			Name: enrollmentKeyName(newKey),
 			Type: schema.EnrollmentKeySub,
 		},
@@ -457,7 +457,7 @@ func updateEnrollmentKey(w http.ResponseWriter, r *http.Request) {
 		},
 		TriggeredBy: r.Header.Get("user"),
 		Target: models.Subject{
-			ID:   newKey.Value,
+			ID:   newKey.ID,
 			Name: enrollmentKeyName(newKey),
 			Type: schema.EnrollmentKeySub,
 		},
@@ -641,7 +641,7 @@ func enrollmentKeyName(key *schema.EnrollmentKey) string {
 		return key.Name
 	}
 	if key != nil {
-		return key.Value
+		return key.ID
 	}
 	return ""
 }
```

**File**: `controllers/node.go` (modified, +1/-1)
```diff
@@ -222,7 +222,7 @@ func authorizeHostIdentity(r *http.Request, authToken string) (string, error) {
 		return hostID, nil
 	}
 
-	username, _, _, userErr := logic.VerifyUserToken(r.Context(), authToken)
+	username, _, _, userErr := logic.VerifyUserToken(r.Context(), authToken, false)
 	if userErr != nil || username == "" || username == logic.MasterUser {
 		return "", logic.Unauthorized_Err
 	}
```

**File**: `controllers/server.go` (modified, +2/-1)
```diff
@@ -184,7 +184,8 @@ func allowUsers(next http.Handler) http.HandlerFunc {
 		} else {
 			authToken = tokenSplit[1]
 		}
-		user, _, _, err := logic.VerifyUserToken(r.Context(), authToken)
+		// pre-MFA tokens are accepted so that clients can tell if MFA is enforced.
+		user, _, _, err := logic.VerifyUserToken(r.Context(), authToken, true)
 		if err != nil || user == "" {
 			if err != nil {
 				logger.Log(4, "unauthorized:", err.Error())
```

**File**: `logic/enrollmentkey.go` (modified, +2/-0)
```diff
@@ -264,6 +264,7 @@ func ModelsEnrollmentKeyFromSchema(key schema.EnrollmentKey) models.EnrollmentKe
 		tags = append(tags, key.Name)
 	}
 	return models.EnrollmentKey{
+		ID:                key.ID,
 		Expiration:        key.Expiration,
 		UsesRemaining:     key.UsesRemaining,
 		Value:             key.Value,
@@ -283,6 +284,7 @@ func ModelsEnrollmentKeyFromSchema(key schema.EnrollmentKey) models.EnrollmentKe
 // SchemaEnrollmentKeyFromModels converts a models enrollment key to the schema type.
 func SchemaEnrollmentKeyFromModels(key models.EnrollmentKey) *schema.EnrollmentKey {
 	sk := &schema.EnrollmentKey{
+		ID:                key.ID,
 		Value:             key.Value,
 		Networks:          append(datatypes.JSONSlice[string](nil), key.Networks...),
 		Unlimited:         key.Unlimited,
```

**File**: `logic/jwts.go` (modified, +8/-2)
```diff
@@ -7,6 +7,7 @@ import (
 	"encoding/hex"
 	"errors"
 	"fmt"
+	"slices"
 	"strings"
 	"sync"
 	"time"
@@ -292,8 +293,7 @@ func GetUserNameFromToken(ctx context.Context, authtoken string) (username strin
 	return "", Unauthorized_Err
 }
 
-// VerifyUserToken func will used to Verify the JWT Token while using APIS
-func VerifyUserToken(ctx context.Context, tokenString string) (username string, issuperadmin, isadmin bool, err error) {
+func VerifyUserToken(ctx context.Context, tokenString string, allowPreAuth bool) (username string, issuperadmin, isadmin bool, err error) {
 	claims := &models.UserClaims{}
 
 	if tokenString == servercfg.GetMasterKey() && servercfg.GetMasterKey() != "" {
@@ -304,6 +304,9 @@ func VerifyUserToken(ctx context.Context, tokenString string) (username string,
 	if err != nil {
 		return "", false, false, err
 	}
+	if !allowPreAuth && slices.Contains(claims.Audience, "auth:mfa") {
+		return "", false, false, Unauthorized_Err
+	}
 	if claims.TokenType == models.AccessTokenType {
 		jti := claims.ID
 		if jti != "" {
@@ -329,6 +332,9 @@ func VerifyUserToken(ctx context.Context, tokenString string) (username string,
 		if err != nil {
 			return "", false, false, err
 		}
+		if user.AccountDisabled {
+			return "", false, false, errors.New("user account disabled")
+		}
 
 		err = checkUserAccess(ctx, user.ID, claims)
 		if err != nil {
```

---

### Incident Patch 2: `38e2b5b5` (2026-12-23)
**Commit Message**: Merge pull request #4325 from gravitl/pre-release-v1-8-5-fixes

Pre release v1.8.5 fixes

**File**: `db/expr/json.go` (modified, +48/-2)
```diff
@@ -50,10 +50,25 @@ const (
 	Lte Op = "<="
 )
 
+// sqliteKeyEscaper escapes the characters that would end, or start an escape
+// in, a quoted JSONPath label.
+var sqliteKeyEscaper = strings.NewReplacer(`\`, `\\`, `"`, `\"`)
+
+// sqliteLabel returns key as a quoted JSONPath label, e.g. "netmaker.asdfasdf".
+func sqliteLabel(key string) string {
+	return `"` + sqliteKeyEscaper.Replace(key) + `"`
+}
+
 // sqlitePath returns a JSONPath string that safely handles keys containing
-// dots or other special characters, e.g. $."netmaker.asdfasdf"
+// dots, quotes or other special characters, e.g. $."netmaker.asdfasdf"
 func sqlitePath(key string) string {
-	return fmt.Sprintf(`$."%s"`, key)
+	return "$." + sqliteLabel(key)
+}
+
+// sqliteNestedPath returns the JSONPath of key inside the object at parent,
+// e.g. $."prefs"."theme".
+func sqliteNestedPath(parent, key string) string {
+	return "$." + sqliteLabel(parent) + "." + sqliteLabel(key)
 }
 
 // keyVar returns the bind value addressing key: the key itself on Postgres,
@@ -129,6 +144,24 @@ func Remove(col string, keys ...string) clause.Expr {
 	}
 }
 
+// RemoveNested deletes key from the object at parent inside col.
+//
+//	db.Model(&u).UpdateColumn("meta", expr.RemoveNested("meta", "prefs", "theme"))
+func RemoveNested(col, parent, key string) clause.Expr {
+	switch d := CurrentDialect(); d {
+	case DialectPostgres:
+		return clause.Expr{
+			SQL:  fmt.Sprintf("%s #- ARRAY[?::text, ?::text]", col),
+			Vars: []interface{}{parent, key},
+		}
+	default:
+		return clause.Expr{
+			SQL:  fmt.Sprintf("json_remove(%s, ?)", col),
+			Vars: []interface{}{sqliteNestedPath(parent, key)},
+		}
+	}
+}
+
 // RemoveByValue returns a SET expression that rebuilds col without any entries
 // whose value equals targetValue.
 //
@@ -234,6 +267,19 @@ func WhereHasKey(col, key string) clause.Expr {
 	}
 }
 
+// WhereHasNestedKey matches rows where key is present in the object at parent
+// inside col, whatever its value (including JSON null).
+//
+//	db.Where(expr.WhereHasNestedKey("meta", "prefs", "theme")).Find(&rows)
+func WhereHasNestedKey(col, parent, key string) clause.Expr {
+	switch CurrentDialect() {
+	case DialectPostgres:
+		return clause.Expr{SQL: fmt.Sprintf("jsonb_exists(%s->?::text, ?::text)", col), Vars: []interface{}{parent, key}}
+	default:
+		return clause.Expr{SQL: fmt.Sprintf("json_type(%s, ?) IS NOT NULL", col), Vars: []interface{}{sqliteNestedPath(parent, key)}}
+	}
+}
+
 // WhereHasKeyIn matches rows where any key of col is returned by query, a
 // single-column subquery.
 //
```

**File**: `db/expr/json_test.go` (modified, +32/-0)
```diff
@@ -55,3 +55,35 @@ func TestKeysAreBound(t *testing.T) {
 		})
 	}
 }
+
+func TestNestedKeysAreBound(t *testing.T) {
+	const key = `o'brien{x}@corp.com`
+	tests := []struct {
+		dialect string
+		remove  string
+		hasKey  string
+		vars    []interface{}
+	}{
+		{"sqlite", "json_remove(m, ?)", "json_type(m, ?) IS NOT NULL", []interface{}{`$."p"."o'brien{x}@corp.com"`}},
+		{"postgres", "m #- ARRAY[?::text, ?::text]", "jsonb_exists(m->?::text, ?::text)", []interface{}{"p", key}},
+	}
+	for _, tt := range tests {
+		t.Run(tt.dialect, func(t *testing.T) {
+			t.Setenv("DATABASE", tt.dialect)
+
+			rm := RemoveNested("m", "p", key)
+			assert.Equal(t, tt.remove, rm.SQL)
+			assert.Equal(t, tt.vars, rm.Vars)
+
+			hk := WhereHasNestedKey("m", "p", key)
+			assert.Equal(t, tt.hasKey, hk.SQL)
+			assert.Equal(t, tt.vars, hk.Vars)
+		})
+	}
+}
+
+func TestSQLiteKeysAreEscaped(t *testing.T) {
+	t.Setenv("DATABASE", "sqlite")
+	assert.Equal(t, []interface{}{`$."a\"b\\c"`}, Remove("m", `a"b\c`).Vars)
+	assert.Equal(t, []interface{}{`$."p\""."a\"b\\c"`}, RemoveNested("m", `p"`, `a"b\c`).Vars)
+}
```

**File**: `main.go` (modified, +4/-1)
```diff
@@ -302,7 +302,10 @@ func runMessageQueue(wg *sync.WaitGroup, ctx context.Context) {
 					err.Error(),
 				)
 			}
-			if err := logic.DeleteNode(ctx, node, true); err != nil {
+			// scoped to the node's tenant, so that its metrics, and the
+			// cached metrics of its peers, are cleaned up.
+			nodeCtx := scope.WithContext(ctx, scope.TenantScope, node.TenantID)
+			if err := logic.DeleteNode(nodeCtx, node, true); err != nil {
 				slog.Error(
 					"error deleting expired node",
 					"nodeid",
```

**File**: `pro/logic/metrics.go` (modified, +67/-18)
```diff
@@ -67,6 +67,14 @@ func LoadNodeMetricsToCache(ctx context.Context) error {
 	if err != nil {
 		return err
 	}
+	if removeDeletedPeers(ctx, records) {
+		// reloaded, rather than edited in memory, so that only what is stored
+		// gets cached.
+		records, err = (&schema.MetricsRecord{}).List(ctx)
+		if err != nil {
+			return err
+		}
+	}
 	for _, r := range records {
 		if servercfg.CacheEnabled() {
 			storeMetricsInCache(ctx, r.Key, r.Value.Data())
@@ -76,6 +84,54 @@ func LoadNodeMetricsToCache(ctx context.Context) error {
 	return nil
 }
 
+// livePeerIDs returns the IDs that can be keys of a metrics record's
+// connectivity: those of the nodes and of the ext clients.
+func livePeerIDs(ctx context.Context) (map[string]struct{}, error) {
+	nodes, err := logic.GetAllNodes(ctx)
+	if err != nil {
+		return nil, err
+	}
+	clients, err := logic.GetAllExtClients(ctx)
+	if err != nil {
+		return nil, err
+	}
+	live := make(map[string]struct{}, len(nodes)+len(clients))
+	for i := range nodes {
+		live[nodes[i].ID.String()] = struct{}{}
+	}
+	for i := range clients {
+		live[clients[i].ClientID] = struct{}{}
+	}
+	return live, nil
+}
+
+// removeDeletedPeers removes the peers that no longer exist from the
+// connectivity of the metrics records, e.g. nodes deleted before their removal
+// from the metrics of their peers was reliable. Each peer is removed with
+// RemovePeer, so that metrics saved meanwhile aren't overwritten. Reports
+// whether any was removed.
+func removeDeletedPeers(ctx context.Context, records []schema.MetricsRecord) bool {
+	live, err := livePeerIDs(ctx)
+	if err != nil {
+		slog.Error("failed to list peers, skipping removal of deleted peers from metrics", "error", err)
+		return false
+	}
+	deleted := make(map[string]struct{})
+	for _, r := range records {
+		for id := range r.Value.Data().Connectivity {
+			if _, ok := live[id]; !ok {
+				deleted[id] = struct{}{}
+			}
+		}
+	}
+	for id := range deleted {
+		if err := (&schema.MetricsRecord{}).RemovePeer(ctx, id); err != nil {
+			slog.Error("failed to remove deleted peer from metrics", "peer", id, "error", err)
+		}
+	}
+	return len(deleted) > 0
+}
+
 // GetMetrics - gets the metrics
 func GetMetrics(ctx context.Context, nodeid string) (*models.Metrics, error) {
 	var metrics models.Metrics
@@ -125,27 +181,20 @@ func DeleteMetrics(ctx context.Context, nodeid string) error {
 
 // DeleteNodeMetricsFromPeers - removes a deleted node's entry from all peers' connectivity maps
 func DeleteNodeMetricsFromPeers(ctx context.Context, nodeID string) {
-	peers, err := logic.GetAllNodes(ctx)
-	if err != nil {
-		slog.Error("failed to fetch nodes for peer metrics cleanup", "error", err)
+	// a single update, so that removals of nodes deleted together can't undo
+	// each other, as a read, edit and write of each peer's metrics would.
+	if err := (&schema.MetricsRecord{}).RemovePeer(ctx, nodeID); err != nil {
+		slog.Error("failed to remove deleted node from peer metrics", "deleted_node", nodeID, "error", err)
 		return
 	}
-	for _, peer := range peers {
-		peerID := peer.ID.String()
-		if peerID == nodeID {
-			continue
-		}
-		peerMetrics, err := GetMetrics(ctx, peerID)
-		if err != nil || peerMetrics.Connectivity == nil {
-			continue
-		}
-		if _, exists := peerMetrics.Connectivity[nodeID]; exists {
-			delete(peerMetrics.Connectivity, nodeID)
-			if err := UpdateMetrics(ctx, peerID, peerMetrics); err != nil {
-				slog.Error("failed to update peer metrics after removing deleted node",
-					"peer", peerID, "deleted_node", nodeID, "error", err)
+	if servercfg.CacheEnabled() {
+		// the cached metrics that list the node are reloaded on their next read.
+		getTenantMetricsCache(scope.ID(ctx)).Range(func(key, value any) bool {
+			if _, ok := value.(models.Metrics).Connectivity[nodeID]; ok {
+				deleteMetricsFromCache(ctx, key.(string))
 			}
-		}
+			return true
+		})
 	}
 }
 
```

**File**: `schema/metrics_record.go` (modified, +11/-0)
```diff
@@ -6,6 +6,7 @@ import (
 	"time"
 
 	"github.com/gravitl/netmaker/db"
+	"github.com/gravitl/netmaker/db/expr"
 	dbtypes "github.com/gravitl/netmaker/db/types"
 	"github.com/gravitl/netmaker/scope"
 	"gorm.io/datatypes"
@@ -69,6 +70,16 @@ func (r *MetricsRecord) Delete(ctx context.Context) error {
 	return db.FromContext(ctx).Where(fmt.Sprintf("key = ? AND %s.tenant_id = ?", metricsRecordsTable), r.Key, scope.ID(ctx)).Delete(r).Error
 }
 
+// RemovePeer removes the peer from the connectivity of every metrics record.
+func (*MetricsRecord) RemovePeer(ctx context.Context, peerID string) error {
+	query := db.FromContext(ctx).Model(&MetricsRecord{}).
+		Where(expr.WhereHasNestedKey("value", "connectivity", peerID))
+	if tenantID := scope.ID(ctx); tenantID != "" {
+		query = dbtypes.WithFilter(fmt.Sprintf("%s.tenant_id", metricsRecordsTable), tenantID)(query)
+	}
+	return query.UpdateColumn("value", expr.RemoveNested("value", "connectivity", peerID)).Error
+}
+
 func (*MetricsRecord) List(ctx context.Context) ([]MetricsRecord, error) {
 	var records []MetricsRecord
 	query := db.FromContext(ctx).Model(&MetricsRecord{})
```

#### Recent Merged Pull Requests:
- **PR #4328** (2026-12-23): v1.8.5: add relese notes, bump up version (@abhishek9686)
- **PR #4327** (2026-12-23): Security Fixes (@VishalDalwadi)
- **PR #4326** (2026-12-22): NM-433: allow Post-Quantum Protection only on netclient v1.8.5+ (@abhishek9686)
- **PR #4325** (2026-12-23): Pre release v1.8.5 fixes (@VishalDalwadi)
- **PR #4323** (2026-12-23): Post Quantum Encryption Keys for MQ messages (@VishalDalwadi)
- **PR #4317** (2026-12-21): Master (@abhishek9686)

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
