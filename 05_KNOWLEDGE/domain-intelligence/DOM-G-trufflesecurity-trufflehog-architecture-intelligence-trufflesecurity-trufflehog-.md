# Domain G — Architecture Intelligence: Architecture Intelligence: trufflesecurity/trufflehog Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trufflesecurity/trufflehog",
  "source_url": "https://github.com/trufflesecurity/trufflehog",
  "source_version": "569617c8",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-23T13:05:54.829Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-trufflesecurity-trufflehog",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) (Revision: `569617c8`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-23T13:05:54.829Z`  
> **Learning ID**: `learn-github-trufflesecurity-trufflehog`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trufflesecurity/trufflehog:

# Forensic Learning Record (Deep Inspection): trufflesecurity/trufflehog

> **Canonical Artifact**: `07_PROJECT_LEARNING/trufflesecurity-trufflehog-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T13:05:53.125Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trufflesecurity/trufflehog`
- **Description**: Find, verify, and analyze leaked credentials
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 30301 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `pkg/common/utils.go`
```
package common

import (
	"bufio"
	"crypto/rand"
	"io"
	"math/big"
	mrand "math/rand"
	"strings"
)

func AddStringSliceItem(item string, slice *[]string) {
	for _, i := range *slice {
		if i == item {
			return
		}
	}
	*slice = append(*slice, item)
}

func RemoveStringSliceItem(item string, slice *[]string) {
	// Walk backwards so the element swapped in from the end has already been
	// checked and the index never passes the shrinking length.
	for i := len(*slice) - 1; i >= 0; i-- {
		if item == (*slice)[i] {
			(*slice)[i] = (*slice)[len(*slice)-1]
			*slice = (*slice)[:len(*slice)-1]
		}
	}
}

func ResponseContainsSubstring(reader io.ReadCloser, target string) (bool, error) {
	scanner := bufio.NewScanner(reader)
	for scanner.Scan() {
		if strings.Contains(scanner.Text(), target) {
			return true, nil
		}
	}
	if err := scanner.Err(); err != nil {
		return false, err
	}
	return false, nil
}

var letters = []rune("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789")

// RandomID returns a random string of the given length.
func RandomID(length int) string {
	b := make([]rune, length)
	for i := range b {
		randInt, _ := rand.Int(rand.Reader, big.NewInt(int64(len(letters))))
		b[i] = letters[randInt.Int64()]
	}

	return string(b)
}

// SliceContainsString searches a slice to determine if it contains a specified string.
// Returns the index of the first match in the slice.
func SliceContainsString(origTargetString string, stringSlice []string, ignoreCase bool) (bool, string, int) {
	targetString := origTargetString
	if ignoreCase {
		targetString = strings.ToLower(origTargetString)
	}
	for i, origStringFromSlice := range stringSlice {
		stringFromSlice := origStringFromSlice
		if ignoreCase {
			stringFromSlice = strings.ToLower(origStringFromSlice)
		}
		if targetString == stringFromSlice {
			return true, targetString, i
		}
	}
	return false, "", 0
}

// GoFakeIt Password generator does not guarantee inclusion of characters.
// Using a custom random password generator with guaranteed inclusions (atleast) of lower, upper, numeric and special characters
func GenerateRandomPassword(lower, upper, numeric, special bool, length int) string {
	if length < 1 {
		return ""
	}

	var password []rune
	var required []rune
	var allowed []rune

	lowerChars := []rune("abcdefghijklmnopqrstuvwxyz")
	upperChars := []rune("ABCDEFGHIJKLMNOPQRSTUVWXYZ")
	specialChars := []rune("!@#$%^&*()-_=+[]{}|;:',.<>?/")
	numberChars := []rune("0123456789")

	// Ensure inclusion from each requested category
	if lower {
		rand, _ := rand.Int(rand.Reader, big.NewInt(int64(len(lowerChars))))
		ch := lowerChars[rand.Int64()]
		required = append(required, ch)
		allowed = append(allowed, lowerChars...)
	}
	if upper {
		rand, _ := rand.Int(rand.Reader, big.NewInt(int64(len(upperChars))))
		ch := upperChars[rand.Int64()]
		required = append(required, ch)
		allowed = append(allowed, upperChars...)
	}
	if numeric {
		rand, _ := rand.Int(rand.Reader, big.NewInt(int64(len(numberChars))))
		ch := numberChars[rand.Int64()]
		required = append(required, ch)
		allowed = append(allowed, numberChars...)
	}
	if special {
		rand, _ := rand.Int(rand.Reader, big.NewInt(int64(len(specialChars))))
		ch := specialChars[rand.Int64()]
		required = append(required, ch)
		allowed = append(allowed, specialChars...)
	}

	if len(allowed) == 0 {
		return "" // No character sets enabled
	}

	// Fill the rest of the password
	for i := 0; i < length-len(required); i++ {
		rand, _ := rand.Int(rand.Reader, big.NewInt(int64(len(allowed))))
		ch := allowed[rand.Int64()]
		password = append(password, ch)
	}

	// Combine required and random characters, then shuffle
	password = append(password, required...)
	mrand.Shuffle(len(password), func(i, j int) {
		password[i], password[j] = password[j], password[i]
	})

	return string(password)
}

```

### Core Architecture Module: `pkg/detectors/aws/utils.go`
```
package aws

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/base32"
	"encoding/binary"
	"encoding/hex"
	"fmt"
	"strings"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
)

// ResourceTypes derived from: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html#identifiers-unique-ids
var ResourceTypes = map[string]string{
	"ABIA": "AWS STS service bearer token",
	"ACCA": "Context-specific credential",
	"AGPA": "User group",
	"AIDA": "IAM user",
	"AIPA": "Amazon EC2 instance profile",
	"AKIA": "Access key",
	"ANPA": "Managed policy",
	"ANVA": "Version in a managed policy",
	"APKA": "Public key",
	"AROA": "Role",
	"ASCA": "Certificate",
	"ASIA": "Temporary (AWS STS) access key IDs",
}

// UrlEncodedReplacer helps capture base64-encoded results that may be url-encoded.
// TODO: Add this as a decoder, or make it a more generic.
var UrlEncodedReplacer = strings.NewReplacer(
	"%2B", "+",
	"%2b", "+",
	"%2F", "/",
	"%2f", "/",
	"%3d", "=",
	"%3D", "=",
)

// Hashes, like those for git, do technically match the secret pattern.
// But they are extremely unlikely to be generated as an actual AWS secret.
// So when we find them, if they're not verified, we should ignore the result.
var FalsePositiveSecretPat = regexp.MustCompile(`[a-f0-9]{40}`)

func GetAccountNumFromID(id string) (string, error) {
	// Function to get the account number from an AWS ID (no verification required)
	// Source: https://medium.com/@TalBeerySec/a-short-note-on-aws-key-id-f88cc4317489
	if len(id) < 4 {
		return "", fmt.Errorf("AWSID is too short")
	}
	if id[4] == 'I' || id[4] == 'J' {
		return "", fmt.Errorf("can't get account number from AKIAJ/ASIAJ or AKIAI/ASIAI keys")
	}
	trimmedAWSID := id[4:]
	decodedBytes, err := base32.StdEncoding.WithPadding(base32.NoPadding).DecodeString(strings.ToUpper(trimmedAWSID))
	if err != nil {
		return "", err
	}

	if len(decodedBytes) < 6 {
		return "", fmt.Errorf("decoded AWSID is too short")
	}

	data := make([]byte, 8)
	copy(data[2:], decodedBytes[0:6])
	z := binary.BigEndian.Uint64(data)
	const mask uint64 = 0x7fffffffff80
	accountNum := (z & mask) >> 7
	return fmt.Sprintf("%012d", accountNum), nil
}

func GetHash(input string) string {
	data := []byte(input)
	hasher := sha256.New()
	hasher.Write(data)
	return hex.EncodeToString(hasher.Sum(nil))
}

func GetHMAC(key []byte, data []byte) []byte {
	hasher := hmac.New(sha256.New, key)
	hasher.Write(data)
	return hasher.Sum(nil)
}

func CleanResults(results []detectors.Result, verificationEnabled bool) []detectors.Result {
	if len(results) == 0 {
		return results
	}
	if !verificationEnabled {
		return results
	}
	// For every ID, we want at most one result, preferably verified.
	idResults := map[string]detectors.Result{}
	for _, result := range results {
		// Always accept the verified result as the result for the given ID.
		if result.Verified {
			idResults[result.Redacted] = result
			continue
		}

		// Only include an unverified result if we don't already have a result for a given ID.
		if _, exist := idResults[result.Redacted]; !exist {
			idResults[result.Redacted] = result
		}
	}

	var out []detectors.Result
	for _, r := range idResults {
		out = append(out, r)
	}
	return out
}

```

### Core Architecture Module: `pkg/detectors/discordwebhook/discordwebhook.go`
```
package discordwebhook

import (
	"context"
	"net/http"
	"strings"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct{}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)

var (
	client = detectors.DetectorHttpClientWithNoLocalAddresses

	// Make sure that your group is surrounded in boundary characters such as below to reduce false positives.
	keyPat = regexp.MustCompile(`(https:\/\/discord\.com\/api\/webhooks\/[0-9]{18,19}\/[0-9a-zA-Z-]{68})`)
)

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string { return []string{"https://discord.com/api/webhooks/"} }

// FromData will find and optionally verify DiscordWebhook secrets in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	matches := keyPat.FindAllStringSubmatch(dataStr, -1)

	for _, match := range matches {
		resMatch := strings.TrimSpace(match[1])
		s1 := detectors.Result{
			DetectorType: detector_typepb.DetectorType_DiscordWebhook,
			Raw:          []byte(resMatch),
			SecretParts:  map[string]string{"key": resMatch},
		}

		if verify {
			req, err := http.NewRequestWithContext(ctx, http.MethodGet, resMatch, nil)
			if err != nil {
				continue
			}
			res, err := client.Do(req)
			if err == nil {
				defer func() { _ = res.Body.Close() }()
				if res.StatusCode >= 200 && res.StatusCode < 300 {
					s1.Verified = true
				}
			}
		}

		results = append(results, s1)
	}

	return results, nil
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_DiscordWebhook
}

func (s Scanner) Description() string {
	return "Discord webhooks are used to send messages to a Discord channel. They can be used to automate messages and send data updates."
}

```

### Core Architecture Module: `pkg/detectors/loops/loops.go`
```
package loops

import (
	"cmp"
	"context"
	"encoding/json"
	"fmt"
	"hash/crc32"
	"io"
	"net/http"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct {
	client *http.Client
}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)

const (
	verifyURL                = "https://app.loops.so/api/v1/api-key"
	apiAccessDisabledMessage = "API access disabled"
)

var (
	defaultClient = common.SaneHttpClient()

	// API keys are loops_ak_<48 base62 random>_<6 base62 CRC32 checksum>.
	keyPat = regexp.MustCompile(`\b((loops_ak_[0-9A-Za-z]{48})_([0-9A-Za-z]{6}))\b`)
)

const base62Alphabet = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string {
	return []string{"loops_ak_"}
}

// FromData will find and optionally verify Loops API keys in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	keys := make(map[string]struct{})
	for _, match := range keyPat.FindAllStringSubmatch(dataStr, -1) {
		// A failed checksum means the match is not a Loops-issued key.
		if keyChecksum(match[2]) != match[3] {
			continue
		}
		keys[match[1]] = struct{}{}
	}

	for key := range keys {
		r := detectors.Result{
			DetectorType: detector_typepb.DetectorType_Loops,
			Raw:          []byte(key),
			SecretParts:  map[string]string{"key": key},
		}

		if verify {
			client := cmp.Or(s.client, defaultClient)
			isVerified, vErr := verifyKey(ctx, client, key)
			r.Verified = isVerified
			r.SetVerificationError(vErr, key)
		}

		results = append(results, r)
	}

	return results, nil
}

// keyChecksum mirrors the Loops issuer: CRC32 (IEEE) of the text before the
// last underscore, written big-endian as six base62 digits.
func keyChecksum(text string) string {
	sum := crc32.ChecksumIEEE([]byte(text))
	out := make([]byte, 6)
	for i := len(out) - 1; i >= 0; i-- {
		out[i] = base62Alphabet[sum%62]
		sum /= 62
	}
	return string(out)
}

// verifyKey calls the endpoint that tests an API key.
//
// The error is non-nil only when verification is indeterminate. Loops
// answers 401 for an invalid key and 403 with the message "API access
// disabled" for a key of a team that cannot use the API. A 403 with a
// different body does not come from the Loops API.
func verifyKey(ctx context.Context, client *http.Client, key string) (bool, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, verifyURL, nil)
	if err != nil {
		return false, err
	}
	req.Header.Set("Authorization", "Bearer "+key)
	req.Header.Set("Accept", "application/json")

	res, err := client.Do(req)
	if err != nil {
		return false, err
	}
	defer func() {
		_, _ = io.Copy(io.Discard, res.Body)
		_ = res.Body.Close()
	}()

	switch res.StatusCode {
	case http.StatusOK:
		return true, nil
	case http.StatusUnauthorized:
		return false, nil
	case http.StatusForbidden:
		var body struct {
			Message string `json:"message"`
		}
		if err := json.NewDecoder(res.Body).Decode(&body); err != nil {
			return false, fmt.Errorf("failed to decode 403 response body: %w", err)
		}
		if body.Message == apiAccessDisabledMessage {
			return false, nil
		}
		return false, fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
	default:
		return false, fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
	}
}

// IsFalsePositive keeps the default placeholder checks but skips the English
// word check: Loops keys have a fixed prefix and length, and their random
// characters often contain a short word by chance.
func (s Scanner) IsFalsePositive(result detectors.Result) (bool, string) {
	return detectors.IsKnownFalsePositive(string(result.Raw), detectors.DefaultFalsePositives, false)
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_Loops
}

func (s Scanner) Description() string {
	return "Loops is an email platform for marketing and transactional email. Loops API keys can be used to send email and to read and change the contacts of a team."
}

```

### Core Architecture Module: `pkg/detectors/microsoftteamswebhook/v1/microsoftteamswebhook.go`
```
package microsoftteamswebhook

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"strings"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct {
	client *http.Client
	detectors.DefaultMultiPartCredentialProvider
}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)
var _ detectors.Versioner = (*Scanner)(nil)

func (s Scanner) Version() int { return 1 }

var (
	defaultClient = detectors.DetectorHttpClientWithNoLocalAddresses

	// Make sure that your group is surrounded in boundary characters such as below to reduce false positives.
	keyPat = regexp.MustCompile(`(https:\/\/[a-zA-Z-0-9]+\.webhook\.office\.com\/webhookb2\/[a-zA-Z-0-9]{8}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{12}\@[a-zA-Z-0-9]{8}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{12}\/IncomingWebhook\/[a-zA-Z-0-9]{32}\/[a-zA-Z-0-9]{8}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{4}-[a-zA-Z-0-9]{12})`)
)

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string {
	return []string{"webhook.office.com"}
}

// FromData will find and optionally verify MicrosoftTeamsWebhook secrets in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	matches := keyPat.FindAllStringSubmatch(dataStr, -1)

	for _, match := range matches {
		resMatch := strings.TrimSpace(match[1])

		s1 := detectors.Result{
			DetectorType: detector_typepb.DetectorType_MicrosoftTeamsWebhook,
			Raw:          []byte(resMatch),
			SecretParts:  map[string]string{"key": resMatch},
		}
		s1.ExtraData = map[string]string{
			"rotation_guide": "https://howtorotate.com/docs/tutorials/microsoftteams/",
			"version":        fmt.Sprintf("%d", s.Version()),
		}

		if verify {
			client := s.client
			if client == nil {
				client = defaultClient
			}

			isVerified, verificationErr := verifyWebhook(ctx, client, resMatch)
			s1.Verified = isVerified
			s1.SetVerificationError(verificationErr, resMatch)
		}

		results = append(results, s1)
	}

	return results, nil
}

func verifyWebhook(ctx context.Context, client *http.Client, webhookURL string) (bool, error) {
	payload := strings.NewReader(`{'text':''}`)
	req, err := http.NewRequestWithContext(ctx, "POST", webhookURL, payload)
	if err != nil {
		return false, err
	}
	req.Header.Add("Content-Type", "application/json")

	res, err := client.Do(req)
	if err != nil {
		return false, err
	}
	defer func() { _ = res.Body.Close() }()

	body, err := io.ReadAll(res.Body)
	if err != nil {
		return false, err
	}

	switch {
	case res.StatusCode == http.StatusBadRequest:
		if strings.Contains(string(body), "Text is required") {
			return true, nil
		}
		return false, fmt.Errorf("unexpected response body: %s", string(body))
	case res.StatusCode < 200 || res.StatusCode >= 500:
		return false, fmt.Errorf("unexpected HTTP response status: %d", res.StatusCode)
	default:
		return false, nil
	}
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_MicrosoftTeamsWebhook
}

func (s Scanner) Description() string {
	return "Microsoft Teams Webhooks allow external services to communicate with Teams channels by sending messages to a unique URL."
}

```

### Core Architecture Module: `pkg/detectors/microsoftteamswebhook/v2/microsoftteamswebhook.go`
```
package microsoftteamswebhook

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"strings"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct {
	client *http.Client
}

var _ detectors.Detector = (*Scanner)(nil)
var _ detectors.Versioner = (*Scanner)(nil)
var _ detectors.CustomFalsePositiveChecker = (*Scanner)(nil)

func (s Scanner) Version() int { return 2 }

var (
	defaultClient = detectors.DetectorHttpClientWithNoLocalAddresses

	// urlPat matches the base Power Automate webhook URL plus its query string.
	// The path is matched strictly; the query string is matched loosely so that
	// parameter ordering changes in the future do not break detection.
	// Example: https://default<envId>.<region>.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/<workflowId>/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=<sig>
	urlPat = regexp.MustCompile(`https://[a-z0-9]+\.\d+\.environment\.api\.powerplatform\.com(?::\d+)?/powerautomate/automations/direct/workflows/[a-f0-9]{32}/triggers/manual/paths/invoke\?[^\s"'<>]+`)

	// sigPat extracts the sig parameter value from anywhere in the query string.
	sigPat = regexp.MustCompile(`[?&]sig=([A-Za-z0-9_\-]+)`)
)

func (s Scanner) Keywords() []string {
	return []string{"environment.api.powerplatform.com"}
}

func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	uniqueMatches := make(map[string]struct{})
	for _, urlMatch := range urlPat.FindAllString(dataStr, -1) {
		// sig is the signing key that authenticates the request; without it the URL is not a valid credential.
		if sigPat.MatchString(urlMatch) {
			uniqueMatches[strings.TrimSpace(urlMatch)] = struct{}{}
		}
	}

	for secret := range uniqueMatches {
		r := detectors.Result{
			DetectorType: detector_typepb.DetectorType_MicrosoftTeamsWebhook,
			Raw:          []byte(secret),
			SecretParts:  map[string]string{"key": secret},
			ExtraData: map[string]string{
				"version": fmt.Sprintf("%d", s.Version()),
			},
		}

		if verify {
			client := s.client
			if client == nil {
				client = defaultClient
			}
			isVerified, verificationErr := verifyWebhook(ctx, client, secret)
			r.Verified = isVerified
			r.SetVerificationError(verificationErr, secret)
		}

		results = append(results, r)
	}
	return results, nil
}

// verifyWebhook sends a POST request to the webhook URL to verify it is active.
// A 202 response indicates the credential is valid; 400 means the webhook is disabled
// or deleted; 401 means unauthorized.
// The payload sends an empty text and intentionally omits the "type" field so the Power Automate flow accepts
// the request (returning 202) but does not deliver any message to the Teams channel.
func verifyWebhook(ctx context.Context, client *http.Client, webhookURL string) (bool, error) {
	payload := strings.NewReader(`{"text":""}`)
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, webhookURL, payload)
	if err != nil {
		return false, fmt.Errorf("failed to create request: %w", err)
	}
	req.Header.Set("Content-Type", "application/json")

	res, err := client.Do(req)
	if err != nil {
		return false, fmt.Errorf("failed to make request: %w", err)
	}
	defer func() {
		_, _ = io.Copy(io.Discard, res.Body)
		_ = res.Body.Close()
	}()

	switch res.StatusCode {
	case http.StatusAccepted:
		return true, nil
	case http.StatusUnauthorized, http.StatusBadRequest:
		return false, nil
	default:
		return false, fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
	}
}

// IsFalsePositive implements detectors.CustomFalsePositiveChecker.
// The raw value is a full webhook URL, not a short token, so wordlist-based
// false positive detection is not applicable.
func (s Scanner) IsFalsePositive(_ detectors.Result) (bool, string) {
	return false, ""
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_MicrosoftTeamsWebhook
}

func (s Scanner) Description() string {
	return "Microsoft Teams Webhooks (Power Automate) allow external services to communicate with Teams channels by sending messages to a unique Power Automate workflow URL."
}

```

### Core Architecture Module: `pkg/detectors/overloop/overloop.go`
```
package overloop

import (
	"context"
	"fmt"
	regexp "github.com/wasilibs/go-re2"
	"net/http"
	"strings"

	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct {
	client *http.Client
}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)

var (
	defaultClient = common.SaneHttpClient()
	// Make sure that your group is surrounded in boundary characters such as below to reduce false positives.
	keyPat = regexp.MustCompile(detectors.PrefixRegex([]string{"overloop"}) + `\b([a-zA-Z\_\-0-9]{50})\b`)
)

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string {
	return []string{"overloop"}
}

// FromData will find and optionally verify Overloop secrets in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	matches := keyPat.FindAllStringSubmatch(dataStr, -1)

	for _, match := range matches {
		resMatch := strings.TrimSpace(match[1])

		s1 := detectors.Result{
			DetectorType: detector_typepb.DetectorType_Overloop,
			Raw:          []byte(resMatch),
			SecretParts:  map[string]string{"key": resMatch},
		}

		if verify {
			client := s.client
			if client == nil {
				client = defaultClient
			}
			req, err := http.NewRequestWithContext(ctx, "GET", "https://api.overloop.com/public/v1/users", nil)
			if err != nil {
				continue
			}
			req.Header.Set("Authorization", resMatch)
			res, err := client.Do(req)
			if err == nil {
				defer func() { _ = res.Body.Close() }()
				if res.StatusCode >= 200 && res.StatusCode < 300 {
					s1.Verified = true
				} else if res.StatusCode == 401 {
					// The secret is determinately not verified (nothing to do)
				} else {
					err = fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
					s1.SetVerificationError(err, resMatch)
				}
			} else {
				s1.SetVerificationError(err, resMatch)
			}
		}

		results = append(results, s1)
	}

	return results, nil
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_Overloop
}

func (s Scanner) Description() string {
	return "Overloop is a service that provides API keys for accessing its platform. These keys can be used to interact with the Overloop API to manage and retrieve user data."
}

```

### Core Architecture Module: `pkg/detectors/pandascore/pandascore.go`
```
package pandascore

import (
	"context"
	"fmt"
	"net/http"
	"strings"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct{}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)

var (
	client = common.SaneHttpClient()

	// Make sure that your group is surrounded in boundary characters such as below to reduce false positives.
	keyPat = regexp.MustCompile(detectors.PrefixRegex([]string{"pandascore"}) + `([ \r\n]{0,1}[0-9A-Za-z\-\_]{51}[ \r\n]{1})`)
)

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string {
	return []string{"pandascore"}
}

// FromData will find and optionally verify PandaScore secrets in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	matches := keyPat.FindAllStringSubmatch(dataStr, -1)

	for _, match := range matches {
		resMatch := strings.TrimSpace(match[1])

		s1 := detectors.Result{
			DetectorType: detector_typepb.DetectorType_PandaScore,
			Raw:          []byte(resMatch),
			SecretParts:  map[string]string{"key": resMatch},
		}

		if verify {
			req, err := http.NewRequestWithContext(ctx, "GET", "https://api.pandascore.co/videogames", nil)
			if err != nil {
				continue
			}
			req.Header.Add("Accept", "application/json")
			req.Header.Add("Authorization", fmt.Sprintf("Bearer %s", resMatch))
			res, err := client.Do(req)
			if err == nil {
				defer func() { _ = res.Body.Close() }()
				if res.StatusCode >= 200 && res.StatusCode < 300 {
					s1.Verified = true
				} else {
					s1.Verified = false
				}
			}
		}

		results = append(results, s1)
	}

	return results, nil
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_PandaScore
}

func (s Scanner) Description() string {
	return "PandaScore is an esports data provider offering a wide range of statistics and live data for various video games. PandaScore API keys can be used to access and retrieve this data."
}

```

### Core Architecture Module: `pkg/detectors/slackwebhook/slackwebhook.go`
```
package slackwebhook

import (
	"bytes"
	"context"
	"fmt"
	"io"
	"net/http"
	"strings"

	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
	regexp "github.com/wasilibs/go-re2"
)

type Scanner struct {
	client *http.Client
	detectors.DefaultMultiPartCredentialProvider
}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)
var _ detectors.CustomFalsePositiveChecker = (*Scanner)(nil)

var (
	defaultClient = detectors.DetectorHttpClientWithNoLocalAddresses
	// Make sure that your group is surrounded in boundary characters such as below to reduce false positives.
	keyPats = map[string]*regexp.Regexp{
		"Slack Service Web Hook":   regexp.MustCompile(`(https://hooks\.slack\.com/services/T[A-Z0-9]+/B[A-Z0-9]+/[A-Za-z0-9]{23,25})`),
		"Slack Workflow Web Hook ": regexp.MustCompile(`(https://hooks\.slack\.com/workflows/T[A-Z0-9]+/A[A-Z0-9]+/[0-9]{17,19}/[A-Za-z0-9]{23,25})`),
	}
)

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string {
	return []string{"hooks.slack.com"}
}

// FromData will find and optionally verify SlackWebhook secrets in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	for _, keyPat := range keyPats {
		matches := keyPat.FindAllStringSubmatch(dataStr, -1)

		for _, match := range matches {
			resMatch := strings.TrimSpace(match[1])

			s1 := detectors.Result{
				DetectorType: detector_typepb.DetectorType_SlackWebhook,
				Raw:          []byte(resMatch),
				SecretParts:  map[string]string{"key": resMatch},
			}
			s1.ExtraData = map[string]string{
				"rotation_guide": "https://howtorotate.com/docs/tutorials/slack-webhook/",
			}

			if verify {

				client := s.client
				if client == nil {
					client = defaultClient
				}

				isVerified, verificationErr := verifyMatch(ctx, client, resMatch)
				s1.Verified = isVerified
				s1.SetVerificationError(verificationErr, resMatch)
			}

			results = append(results, s1)
		}
	}

	return results, nil
}

func verifyMatch(ctx context.Context, client *http.Client, resMatch string) (bool, error) {
	// We don't want to actually send anything to webhooks we find. To verify them without spamming them, we
	// send an intentionally malformed message and look for a particular expected error message.
	payload := strings.NewReader(`intentionally malformed JSON from TruffleHog scan`)
	req, err := http.NewRequestWithContext(ctx, "POST", resMatch, payload)
	if err != nil {
		return false, err
	}
	req.Header.Add("Content-Type", "application/json")

	res, err := client.Do(req)
	if err != nil {
		return false, err
	}
	defer func() { _ = res.Body.Close() }()

	bodyBytes, err := io.ReadAll(res.Body)
	if err != nil {
		return false, err
	}

	switch {
	case res.StatusCode >= http.StatusOK && res.StatusCode < http.StatusMultipleChoices:
		// Hopefully this never happens - it means we actually sent something to a channel somewhere. But
		// we at least know the secret is verified.
		return true, nil
	case res.StatusCode == http.StatusBadRequest && bytes.Equal(bodyBytes, []byte("invalid_payload")):
		return true, nil
	case res.StatusCode == http.StatusBadRequest && bytes.Contains(bodyBytes, []byte("invalid_token")):
		// Slack may return the bare error code or embed it in a longer body, hence Contains not Equal.
		// Revoked webhook / gone workspace or channel is determinate verified=false.
		return false, nil
	case res.StatusCode == http.StatusNotFound || res.StatusCode == http.StatusForbidden:
		// Not a real webhook or the owning app's OAuth token has been revoked or the app has been deleted
		// You might want to handle this case or log it.
		return false, nil
	default:
		return false, fmt.Errorf("unexpected HTTP response status %d: %s", res.StatusCode, bodyBytes)
	}
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_SlackWebhook
}

func (s Scanner) Description() string {
	return "Slack webhooks are used to send messages from external sources into Slack channels. If compromised, they can be used to send unauthorized messages."
}

func (s Scanner) IsFalsePositive(result detectors.Result) (bool, string) {
	// ignore "https:" as a false positive for slack webhook detector
	if strings.Contains(string(result.Raw), "https:") {
		return false, ""
	}

	// back to the default false positive checks
	return detectors.IsKnownFalsePositive(string(result.Raw), detectors.DefaultFalsePositives, true)

}

```

### Core Architecture Module: `pkg/detectors/tineswebhook/tineswebhook.go`
```
package tineswebhook

import (
	"context"
	"net/http"
	"strings"

	regexp "github.com/wasilibs/go-re2"

	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
)

type Scanner struct{}

// Ensure the Scanner satisfies the interface at compile time.
var _ detectors.Detector = (*Scanner)(nil)

var (
	client = detectors.DetectorHttpClientWithNoLocalAddresses

	// Make sure that your group is surrounded in boundary characters such as below to reduce false positives.
	keyPat = regexp.MustCompile(`(https://[\w-]+\.tines\.com/webhook/[a-z0-9]{32}/[a-z0-9]{32})`)
)

// Keywords are used for efficiently pre-filtering chunks.
// Use identifiers in the secret preferably, or the provider name.
func (s Scanner) Keywords() []string {
	return []string{"tines.com"}
}

// FromData will find and optionally verify TinesWebhook secrets in a given set of bytes.
func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
	dataStr := string(data)

	matches := keyPat.FindAllStringSubmatch(dataStr, -1)

	for _, match := range matches {
		resMatch := strings.TrimSpace(match[1])

		s1 := detectors.Result{
			DetectorType: detector_typepb.DetectorType_TinesWebhook,
			Raw:          []byte(resMatch),
			SecretParts:  map[string]string{"key": resMatch},
		}

		if verify {
			payload := strings.NewReader(``)
			req, err := http.NewRequestWithContext(ctx, "GET", resMatch, payload)
			if err != nil {
				continue
			}
			res, err := client.Do(req)
			if err == nil {
				defer func() { _ = res.Body.Close() }()
				if res.StatusCode >= 200 && res.StatusCode < 300 {
					s1.Verified = true
				}
			}
		}

		results = append(results, s1)
	}

	return results, nil
}

func (s Scanner) Type() detector_typepb.DetectorType {
	return detector_typepb.DetectorType_TinesWebhook
}

func (s Scanner) Description() string {
	return "Tines is an automation platform. Tines Webhook URLs can be used to trigger and interact with Tines workflows."
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5754** (2026-12-22): **Missing binary in v3.101.0**
  *Symptoms*: ### TruffleHog Version v3.101.0  ### Expected Behavior  Prebuilt binaries are available in the github release https://github.com/trufflesecurity/trufflehog/releases/tag/v3.101.0  ### Actual Behavior  Only zip files are available  Similar to https://github.com/trufflesecurity/trufflehog/issues/4750
  **Post-Mortem & Fix Analysis**:
  > Looks like it's fixed already 🎉

- **Issue #5181** (2026-09-11): **Trufflehog fails with TRUFFLEHOG_PRE_COMMIT if worktrees enabled**
  *Symptoms*: Please review the [Community Note](https://github.com/trufflesecurity/trufflehog/blob/main/.github/community_note.md) before submitting  ### TruffleHog Version trufflehog 3.96.0  ### Trace Output https://gist.github.com/marpulli/40b2d7831a25d6207d053a4465db264a  ### Expected Behavior  Not errored  ### Actual Behavior  Errored with `encountered errors during scan  {"job": 1, "source_name": "trufflehog - git", "errors": ["error chunking dir \".\": core.repositoryformatversion does not support extension: worktreeconfig"]}`  ### Steps to Reproduce  Run trufflehog with `TRUFFLEHOG_PRE_COMMIT=1` in a git repo with worktrees enabled. Full command I'm running is `TRUFFLEHOG_PRE_COMMIT=1 trufflehog git file://. --no-update`   ## Environment  * OS: MacOS   * Version 26.5.2  ## Additional Context The issue seems to be that go-git doesn't support worktreeConfig = true setting in git config. Upstream issue is [here](https://github.com/go-git/go-git/issues/1943) - it looks like v6 will support it when released.   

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

### Incident Patch 1: `569617c8` (2026-12-23)
**Commit Message**: Fix TUI scan commands and remove unused TUI code (#5740)

The TUI could run the wrong scan in two ways.

Empty required fields were filled with their placeholder text. An empty
GitLab token ran with --token=glpat-, an empty filesystem path scanned
path/to/file.txt, and syslog scans always got --cert=/path/to/cert. The
form now returns only what the user typed. Next is blocked until
required fields are filled in, with a message naming the missing ones.
The Run page checks again, since Tab can reach it without pressing Next.
GitHub needs an organization or a repository. Syslog protocol, address,
cert and key are optional and use the source's own defaults.

The command was built as one string and split on spaces, so a value
with a space, like a path or token, broke into several arguments. Each
source now returns a list of arguments that the TUI runs as is. The
command shown on the Run page is shell quoted so it can be copied and
run again.

This also removes seven TUI component packages that nothing imports:
viewport, footer, confirm, statusbar, header, textinput and formfield.

**File**: `pkg/tui/components/confirm/confirm.go` (removed, +0/-115)
```diff
@@ -1,115 +0,0 @@
-package confirm
-
-import (
-	"fmt"
-	"unicode"
-
-	"github.com/charmbracelet/bubbles/key"
-	tea "github.com/charmbracelet/bubbletea"
-	"github.com/trufflesecurity/trufflehog/v3/pkg/tui/common"
-)
-
-type Confirm struct {
-	common            common.Common
-	message           string
-	affirmativeChoice string
-	negativeChoice    string
-	affirmativeUpdate func() (tea.Model, tea.Cmd)
-	negativeUpdate    func() (tea.Model, tea.Cmd)
-	choice            bool
-}
-
-type Msg struct {
-	Choice  bool
-	Message string
-}
-
-type ConfirmOpt func(*Confirm)
-
-func WithAffirmativeMessage(msg string) ConfirmOpt {
-	return func(c *Confirm) { c.affirmativeChoice = msg }
-}
-
-func WithNegativeMessage(msg string) ConfirmOpt {
-	return func(c *Confirm) { c.negativeChoice = msg }
-}
-
-func WithDefault(choice bool) ConfirmOpt {
-	return func(c *Confirm) { c.choice = choice }
-}
-
-func WithAffirmativeTransition(m tea.Model, cmd tea.Cmd) ConfirmOpt {
-	return func(c *Confirm) {
-		c.affirmativeUpdate = func() (tea.Model, tea.Cmd) {
-			return m, cmd
-		}
-	}
-}
-
-func WithNegativeTransition(m tea.Model, cmd tea.Cmd) ConfirmOpt {
-	return func(c *Confirm) {
-		c.negativeUpdate = func() (tea.Model, tea.Cmd) {
-			return m, cmd
-		}
-	}
-}
-
-func New(c common.Common, msg string, opts ...ConfirmOpt) Confirm {
-	confirm := Confirm{
-		common:            c,
-		message:           msg,
-		affirmativeChoice: "Yes",
-		negativeChoice:    "Cancel",
-		affirmativeUpdate: func() (tea.Model, tea.Cmd) { return nil, nil },
-		negativeUpdate:    func() (tea.Model, tea.Cmd) { return nil, nil },
-	}
-	for _, opt := range opts {
-		opt(&confirm)
-	}
-	return confirm
-}
-
-func (Confirm) Init() tea.Cmd {
-	return nil
-}
-
-func (c Confirm) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
-	keyMsg, ok := msg.(tea.KeyMsg)
-	if !ok {
-		return c, nil
-	}
-	switch {
-	case key.Matches(keyMsg, c.common.KeyMap.Left) || keyMatchesFirstChar(keyMsg, c.negativeChoice):
-		c.choice = false
-	case key.Matches(keyMsg, c.common.KeyMap.Right) || keyMatchesFirstChar(keyMsg, c.affirmativeChoice):
-		c.choice = true
-	case key.Matches(keyMsg, c.common.KeyMap.Select):
-		model, cmd := c.negativeUpdate()
-		if c.choice {
-			model, cmd = c.affirmativeUpdate()
-		}
-
-		return model, cmd
-	}
-	return c, nil
-}
-
-func (c Confirm) View() string {
-	var affirmative, negative string
-	if c.choice {
-		affirmative = fmt.Sprintf("[ %s ]", c.affirmativeChoice)
-		negative = fmt.Sprintf("  %s  ", c.negativeChoice)
-	} else {
-		affirmative = fmt.Sprintf("  %s  ", c.affirmativeChoice)
-		negative = fmt.Sprintf("[ %s ]", c.negativeChoice)
-	}
-	return fmt.Sprintf("%s\t%s\t%s", c.message, negative, affirmative)
-}
-
-func keyMatchesFirstChar(msg tea.KeyMsg, s string) bool {
-	if s == "" {
-		return false
-	}
-	firstChar := rune(s[0])
-	return msg.String() == string(unicode.ToLower(firstChar))
-}
```

**File**: `pkg/tui/components/footer/footer.go` (removed, +0/-96)
```diff
@@ -1,96 +0,0 @@
-package footer
-
-import (
-	"github.com/charmbracelet/bubbles/help"
-	"github.com/charmbracelet/bubbles/key"
-	tea "github.com/charmbracelet/bubbletea"
-	"github.com/charmbracelet/lipgloss"
-	"github.com/trufflesecurity/trufflehog/v3/pkg/tui/common"
-)
-
-// ToggleFooterMsg is a message sent to show/hide the footer.
-type ToggleFooterMsg struct{}
-
-// Footer is a Bubble Tea model that displays help and other info.
-type Footer struct {
-	common common.Common
-	help   help.Model
-	keymap help.KeyMap
-}
-
-// New creates a new Footer.
-func New(c common.Common, keymap help.KeyMap) *Footer {
-	h := help.New()
-	h.Styles.ShortKey = c.Styles.HelpKey
-	h.Styles.ShortDesc = c.Styles.HelpValue
-	h.Styles.FullKey = c.Styles.HelpKey
-	h.Styles.FullDesc = c.Styles.HelpValue
-	f := &Footer{
-		common: c,
-		help:   h,
-		keymap: keymap,
-	}
-	f.SetSize(c.Width, c.Height)
-	return f
-}
-
-// SetSize implements common.Component.
-func (f *Footer) SetSize(width, height int) {
-	f.common.SetSize(width, height)
-	f.help.Width = width -
-		f.common.Styles.Footer.GetHorizontalFrameSize()
-}
-
-// Init implements tea.Model.
-func (f *Footer) Init() tea.Cmd {
-	return nil
-}
-
-// Update implements tea.Model.
-func (f *Footer) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
-	return f, nil
-}
-
-// View implements tea.Model.
-func (f *Footer) View() string {
-	if f.keymap == nil {
-		return ""
-	}
-	s := f.common.Styles.Footer.
-		Width(f.common.Width)
-	helpView := f.help.View(f.keymap)
-	return f.common.Zone.Mark(
-		"footer",
-		s.Render(helpView),
-	)
-}
-
-// ShortHelp returns the short help key bindings.
-func (f *Footer) ShortHelp() []key.Binding {
-	return f.keymap.ShortHelp()
-}
-
-// FullHelp returns the full help key bindings.
-func (f *Footer) FullHelp() [][]key.Binding {
-	return f.keymap.FullHelp()
-}
-
-// ShowAll returns whether the full help is shown.
-func (f *Footer) ShowAll() bool {
-	return f.help.ShowAll
-}
-
-// SetShowAll sets whether the full help is shown.
-func (f *Footer) SetShowAll(show bool) {
-	f.help.ShowAll = show
-}
-
-// Height returns the height of the footer.
-func (f *Footer) Height() int {
-	return lipgloss.Height(f.View())
-}
-
-// ToggleFooterCmd sends a ToggleFooterMsg to show/hide the help footer.
-func ToggleFooterCmd() tea.Msg {
-	return ToggleFooterMsg{}
-}
```

**File**: `pkg/tui/components/formfield/formfield.go` (removed, +0/-38)
```diff
@@ -1,38 +0,0 @@
-package formfield
-
-import (
-	"strings"
-
-	tea "github.com/charmbracelet/bubbletea"
-	"github.com/trufflesecurity/trufflehog/v3/pkg/tui/common"
-	"github.com/trufflesecurity/trufflehog/v3/pkg/tui/styles"
-)
-
-type FormField struct {
-	Label     string
-	Required  bool
-	Help      string
-	Component tea.Model
-}
-
-func NewFormField(common common.Common) *FormField {
-	return &FormField{}
-}
-
-func (field *FormField) ViewLabel() string {
-	var label strings.Builder
-	if field.Required {
-		label.WriteString(styles.BoldTextStyle.Render(field.Label) + "*\n")
-	} else {
-		label.WriteString(styles.BoldTextStyle.Render(field.Label) + "\n")
-	}
-
-	return label.String()
-}
-
-func (field *FormField) ViewHelp() string {
-	var help strings.Builder
-	help.WriteString(styles.HintTextStyle.Render(field.Help) + "\n")
-
-	return help.String()
-}
```

**File**: `pkg/tui/components/header/header.go` (removed, +0/-42)
```diff
@@ -1,42 +0,0 @@
-package header
-
-import (
-	"strings"
-
-	tea "github.com/charmbracelet/bubbletea"
-	"github.com/trufflesecurity/trufflehog/v3/pkg/tui/common"
-)
-
-// Header represents a header component.
-type Header struct {
-	common common.Common
-	text   string
-}
-
-// New creates a new header component.
-func New(c common.Common, text string) *Header {
-	return &Header{
-		common: c,
-		text:   text,
-	}
-}
-
-// SetSize implements common.Component.
-func (h *Header) SetSize(width, height int) {
-	h.common.SetSize(width, height)
-}
-
-// Init implements tea.Model.
-func (h *Header) Init() tea.Cmd {
-	return nil
-}
-
-// Update implements tea.Model.
-func (h *Header) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
-	return h, nil
-}
-
-// View implements tea.Model.
-func (h *Header) View() string {
-	return h.common.Styles.ServerName.Render(strings.TrimSpace(h.text))
-}
```

**File**: `pkg/tui/components/statusbar/statusbar.go` (removed, +0/-88)
```diff
@@ -1,88 +0,0 @@
-package statusbar
-
-import (
-	tea "github.com/charmbracelet/bubbletea"
-	"github.com/charmbracelet/lipgloss"
-	"github.com/muesli/reflow/truncate"
-	"github.com/trufflesecurity/trufflehog/v3/pkg/tui/common"
-)
-
-// StatusBarMsg is a message sent to the status bar.
-type StatusBarMsg struct {
-	Key    string
-	Value  string
-	Info   string
-	Branch string
-}
-
-// StatusBar is a status bar model.
-type StatusBar struct {
-	common common.Common
-	msg    StatusBarMsg
-}
-
-// Model is an interface that supports setting the status bar information.
-type Model interface {
-	StatusBarValue() string
-	StatusBarInfo() string
-}
-
-// New creates a new status bar component.
-func New(c common.Common) *StatusBar {
-	s := &StatusBar{
-		common: c,
-	}
-	return s
-}
-
-// SetSize implements common.Component.
-func (s *StatusBar) SetSize(width, height int) {
-	s.common.Width = width
-	s.common.Height = height
-}
-
-// Init implements tea.Model.
-func (s *StatusBar) Init() tea.Cmd {
-	return nil
-}
-
-// Update implements tea.Model.
-func (s *StatusBar) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
-	switch msg := msg.(type) {
-	case StatusBarMsg:
-		s.msg = msg
-	}
-	return s, nil
-}
-
-// View implements tea.Model.
-func (s *StatusBar) View() string {
-	st := s.common.Styles
-	w := lipgloss.Width
-	help := s.common.Zone.Mark(
-		"repo-help",
-		st.StatusBarHelp.Render("? Help"),
-	)
-	key := st.StatusBarKey.Render(s.msg.Key)
-	info := ""
-	if s.msg.Info != "" {
-		info = st.StatusBarInfo.Render(s.msg.Info)
-	}
-	branch := st.StatusBarBranch.Render(s.msg.Branch)
-	maxWidth := s.common.Width - w(key) - w(info) - w(branch) - w(help)
-	v := truncate.StringWithTail(s.msg.Value, uint(maxWidth-st.StatusBarValue.GetHorizontalFrameSize()), "…")
-	value := st.StatusBarValue.
-		Width(maxWidth).
-		Render(v)
-
-	return lipgloss.NewStyle().MaxWidth(s.common.Width).
-		Render(
-			lipgloss.JoinHorizontal(lipgloss.Top,
-				key,
-				value,
-				info,
-				branch,
-				help,
-			),
-		)
-}
```

**File**: `pkg/tui/components/textinput/textinput.go` (removed, +0/-51)
```diff
@@ -1,51 +0,0 @@
-package textinput
-
-import (
-	"github.com/charmbracelet/bubbles/textinput"
-	tea "github.com/charmbracelet/bubbletea"
-)
-
-type (
-	errMsg error
-)
-
-type TextInput struct {
-	textInput textinput.Model
-	err       error
-}
-
-func New(placeholder string) TextInput {
-	ti := textinput.New()
-	ti.Placeholder = placeholder
-	ti.Focus()
-	ti.CharLimit = 156
-	ti.Width = 60
-
-	return TextInput{
-		textInput: ti,
-		err:       nil,
-	}
-}
-
-func (m TextInput) Init() tea.Cmd {
-	return textinput.Blink
-}
-
-func (m TextInput) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
-	var cmd tea.Cmd
-
-	switch msg := msg.(type) {
-
-	// We handle errors just like any other message
-	case errMsg:
-		m.err = msg
-		return m, nil
-	}
-
-	m.textInput, cmd = m.textInput.Update(msg)
-	return m, cmd
-}
-
-func (m TextInput) View() string {
-	return m.textInput.View()
-}
```

**File**: `pkg/tui/components/textinputs/textinputs.go` (modified, +80/-22)
```diff
@@ -4,6 +4,7 @@ package textinputs
 
 import (
 	"fmt"
+	"slices"
 	"strings"
 
 	"github.com/charmbracelet/bubbles/textinput"
@@ -16,6 +17,7 @@ var (
 	blurredStyle = lipgloss.NewStyle().Foreground(lipgloss.Color("240"))
 	noStyle      = lipgloss.NewStyle()
 	helpStyle    = blurredStyle
+	errorStyle   = lipgloss.NewStyle().Foreground(lipgloss.Color("196"))
 	// cursorStyle         = focusedStyle.
 	// cursorModeHelpStyle = lipgloss.NewStyle().Foreground(lipgloss.Color("244"))
 )
@@ -44,6 +46,9 @@ type Model struct {
 	submitMsg  string
 	header     string
 	footer     string
+	// oneOf lists keys where at least one must be filled in.
+	oneOf []string
+	err   string
 }
 
 type InputConfig struct {
@@ -56,26 +61,58 @@ type InputConfig struct {
 }
 
 type Input struct {
-	Value     string
-	IsDefault bool
+	Value string
 }
 
+// GetInputs returns what the user typed. Placeholders are hints only and are
+// never returned as values.
 func (m Model) GetInputs() map[string]Input {
 	inputs := make(map[string]Input)
 
 	for i, input := range m.inputs {
-		isDefault := false
-		value := input.Value()
-		if value == "" && m.configs[i].Required {
-			isDefault = true
-			value = input.Placeholder
-		}
-		inputs[m.configs[i].Key] = Input{Value: value, IsDefault: isDefault}
+		inputs[m.configs[i].Key] = Input{Value: input.Value()}
 	}
 
 	return inputs
 }
 
+// Validate returns a message naming the missing fields and the index of the
+// first one to focus, or "" and -1 when the form can be submitted.
+func (m Model) Validate() (string, int) {
+	var missing []string
+	first := -1
+	for i, conf := range m.configs {
+		if conf.Required && m.inputs[i].Value() == "" {
+			missing = append(missing, conf.Label)
+			if first == -1 {
+				first = i
+			}
+		}
+	}
+	if len(missing) > 0 {
+		return "Required: " + strings.Join(missing, ", "), first
+	}
+
+	if len(m.oneOf) == 0 {
+		return "", -1
+	}
+	var labels []string
+	first = -1
+	for i, conf := range m.configs {
+		if !slices.Contains(m.oneOf, conf.Key) {
+			continue
+		}
+		if m.inputs[i].Value() != "" {
+			return "", -1
+		}
+		labels = append(labels, conf.Label)
+		if first == -1 {
+			first = i
+		}
+	}
+	return "Fill in one of: " + strings.Join(labels, ", "), first
+}
+
 func (m Model) GetLabels() map[string]string {
 	labels := make(map[string]string)
 
@@ -124,6 +161,12 @@ func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
 			// Did the user press enter while the submit or skip button was focused?
 			// If so, emit the appropriate command.
 			if s == "enter" && m.focusIndex == len(m.inputs) {
+				if msg, idx := m.Validate(); msg != "" {
+					m.err = msg
+					m.focusIndex = idx
+					return m, m.updateFocus()
+				}
+				m.err = ""
 				return m, func() tea.Msg { return SelectNextMsg(0) }
 			} else if s == "enter" && m.focusIndex == -1 {
 				return m, func() tea.Msg { return SelectSkipMsg(0) }
@@ -144,18 +187,7 @@ func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
 				m.focusIndex = len(m.inputs)
 			}
 
-			cmds := make([]tea.Cmd, len(m.inputs))
-			for i := 0; i < len(m.inputs); i++ {
-				if i == m.focusIndex {
-					// Set focused state
-					cmds[i] = m.focusInput(i)
-					continue
-				}
-				// Remove focused state
-				m.unfocusInput(i)
-			}
-
-			return m, tea.Batch(cmds...)
+			return m, m.updateFocus()
 		}
 	}
 
@@ -165,6 +197,21 @@ func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
 	return m, cmd
 }
 
+// updateFocus focuses the input at focusIndex and blurs the others.
+func (m *Model) updateFocus() tea.Cmd {
+	cmds := make([]tea.Cmd, len(m.inputs))
+	for i := 0; i < len(m.inputs); i++ {
+		if i == m.focusIndex {
+			// Set focused state
+			cmds[i] = m.focusInput(i)
+			continue
+		}
+		// Remove focused state
+		m.unfocusInput(i)
+	}
+	return tea.Batch(cmds...)
+}
+
 func (m *Model) updateInputs(msg tea.Msg) tea.Cmd {
 	cmds := make([]tea.Cmd, len(m.inputs))
 
@@ -214,6 +261,10 @@ func (m Model) View() string {
 		fmt.Fprintf(&b, "\n\n%s", m.footer)
 	}
 
+	if m.err != "" {
+		fmt.Fprintf(&b, "\n\n%s", errorStyle.Render(m.err))
+	}
+
 	button := blurredStyle.Render(m.submitMsg)
 	if m.focusIndex == len(m.inputs) {
 		button = focusedStyle.Render(fmt.Sprintf("[ %s ]", m.submitMsg))
@@ -232,7 +283,8 @@ func (m Model) GetLabel(c InputConfig) string {
 	}
 
 	if len(c.Help) > 0 {
-		label.WriteString("\n" + helpStyle.Render(c.Help))
+		label.WriteString("\n")
+		label.WriteString(helpStyle.Render(c.Help))
 	}
 
 	label.WriteString("\n")
@@ -250,6 +302,12 @@ func (m Model) SetSkip(skip bool) Model {
 	return m
 }
 
+// SetRequireOneOf makes the form require at least one of the given keys.
+func (m Model) SetRequireOneOf(keys ...string) Model {
+	m.oneOf = keys
+	return m
+}
+
 func (m Model) SetSubmitMsg(msg string) Model {
 	m.submitMsg = msg
 	return m
```

**File**: `pkg/tui/components/textinputs/textinputs_test.go` (modified, +47/-0)
```diff
@@ -3,6 +3,8 @@ package textinputs
 import (
 	"strings"
 	"testing"
+
+	tea "github.com/charmbracelet/bubbletea"
 )
 
 func TestSkipButtonViewIsRenderedLazily(t *testing.T) {
@@ -24,3 +26,48 @@ func TestSkipButtonViewIsHiddenByDefault(t *testing.T) {
 		t.Fatalf("did not expect skip button text in default view, got %q", view)
 	}
 }
+
+// pressNext presses Enter on the Next button and returns the message sent.
+func pressNext(m Model) (Model, tea.Msg) {
+	m.focusIndex = len(m.inputs)
+	updated, cmd := m.Update(tea.KeyMsg{Type: tea.KeyEnter})
+	var msg tea.Msg
+	if cmd != nil {
+		msg = cmd()
+	}
+	return updated.(Model), msg
+}
+
+func TestNextBlockedWhenRequiredFieldEmpty(t *testing.T) {
+	m := New([]InputConfig{{Label: "Path", Key: "path", Required: true, Placeholder: "path/to/file.txt"}})
+
+	if got := m.GetInputs()["path"].Value; got != "" {
+		t.Fatalf("placeholder used as value: %q", got)
+	}
+	m, msg := pressNext(m)
+	if _, ok := msg.(SelectNextMsg); ok {
+		t.Fatal("expected Next to be blocked")
+	}
+	if !strings.Contains(m.View(), "Required: Path") {
+		t.Fatalf("expected error in view, got %q", m.View())
+	}
+
+	m.inputs[0].SetValue("/tmp")
+	if _, msg = pressNext(m); msg != SelectNextMsg(0) {
+		t.Fatalf("expected SelectNextMsg, got %T", msg)
+	}
+}
+
+func TestNextRequiresOneOf(t *testing.T) {
+	m := New([]InputConfig{{Label: "Organization", Key: "org"}, {Label: "Repository", Key: "repo"}}).
+		SetRequireOneOf("org", "repo")
+
+	if _, msg := pressNext(m); msg == SelectNextMsg(0) {
+		t.Fatal("expected Next to be blocked")
+	}
+
+	m.inputs[1].SetValue("https://github.com/trufflesecurity/test_keys")
+	if _, msg := pressNext(m); msg != SelectNextMsg(0) {
+		t.Fatalf("expected SelectNextMsg, got %T", msg)
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #5748** (2026-12-22): Fix detection and verification of new GitHub App tokens (ghs_) (@kashifkhan0771)
- **PR #5747** (2026-12-21): Update module github.com/go-git/go-git/v5 to v5.19.5 (@renovate[bot])
- **PR #5746** (2026-12-21): Update module github.com/envoyproxy/protoc-gen-validate to v1.3.4 (@renovate[bot])
- **PR #5745** (2026-12-21): Update github-actions (@renovate[bot])
- **PR #5742** (2026-12-22): [SCAN-608] Fix round-tripping errors in detectors (@camgunz)
- **PR #5740** (2026-12-23): Fix TUI scan commands and remove unused TUI code (@kashifkhan0771)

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
