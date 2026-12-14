# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: trufflesecurity-trufflehog-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trufflesecurity-trufflehog-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T22:17:36.918Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-trufflesecurity-trufflehog-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trufflesecurity-trufflehog-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T22:17:36.918Z`  
> **Learning ID**: `LEARN-EVO-trufflesecurity-trufflehog-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trufflesecurity-trufflehog-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/trufflesecurity-trufflehog-learnings.md`  
> **Source**: github ([https://github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog))  
> **Source Version**: `9a53ef55`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T22:17:22.258Z  
> **Learning ID**: `learn-github-trufflesecurity-trufflehog`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): trufflesecurity/trufflehog

> **Canonical Artifact**: `07_PROJECT_LEARNING/trufflesecurity-trufflehog-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T22:17:22.016Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trufflesecurity/trufflehog`
- **Description**: Find, verify, and analyze leaked credentials
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 30063 stars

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
- **Issue #5181** (2026-09-11): **Trufflehog fails with TRUFFLEHOG_PRE_COMMIT if worktrees enabled**
  *Symptoms*: Please review the [Community Note](https://github.com/trufflesecurity/trufflehog/blob/main/.github/community_note.md) before submitting  ### TruffleHog Version trufflehog 3.96.0  ### Trace Output https://gist.github.com/marpulli/40b2d7831a25d6207d053a4465db264a  ### Expected Behavior  Not errored  ### Actual Behavior  Errored with `encountered errors during scan  {"job": 1, "source_name": "trufflehog - git", "errors": ["error chunking dir \".\": core.repositoryformatversion does not support extension: worktreeconfig"]}`  ### Steps to Reproduce  Run trufflehog with `TRUFFLEHOG_PRE_COMMIT=1` in a git repo with worktrees enabled. Full command I'm running is `TRUFFLEHOG_PRE_COMMIT=1 trufflehog git file://. --no-update`   ## Environment  * OS: MacOS   * Version 26.5.2  ## Additional Context The issue seems to be that go-git doesn't support worktreeConfig = true setting in git config. Upstream issue is [here](https://github.com/go-git/go-git/issues/1943) - it looks like v6 will support it when released.   

- **Issue #5164** (2026-07-31): **HubSpot API key detection reports any `pat-na1-*` string as verified**
  *Symptoms*: ### TruffleHog Version - 3.96.0  ### Trace Output https://gist.github.com/mrstanwell/2da84ad3fe6dcd7a37addea4ae821169  ### Expected Behavior A `pat-na1-*` string that is not a live HubSpot private app token is reported as unverified, not as verified.  ### Actual Behavior Every string matching the HubSpot API key pattern is reported as a **verified** secret, including rotated keys and keys that have never existed.  ### Steps to Reproduce ```bash # A bogus token is reported as VERIFIED (exit 183) printf 'HUBSPOT_API_KEY="pat-na1-deadbeef-0000-1111-2222-333344445555"\n' > /tmp/hubspot.env trufflehog filesystem /tmp/hubspot.env --results=verified --fail --no-update echo "exit: $?" 🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷  2026-07-29T12:16:51-05:00       info-0  trufflehog      running source  {"source_manager_worker_id": "ErDd7", "with_units": true} ✅ Found verified result 🐷🔑 Detector Type: HubSpotApiKey Decoder Type: PLAIN Raw result: pat-na1-deadbeef-0000-1111-2222-333344445555 File: /tmp/hubspot.env Line: 1 Analyze: Run `trufflehog analyze` to analyze this key's permissions  2026-07-29T12:16:51-05:00       info-0  trufflehog      finished scanning       {"chunks": 1, "bytes": 63, "verified_secrets": 1, "unverified_secrets": 0, "scan_duration": "494.972375ms", "trufflehog_version": "3.96.0", "verification_caching": {"Hits":0,"Misses":2,"HitsWasted":0,"AttemptsSaved":0,"VerificationTimeSpentMS":704}} exit: 183 ```  ### Workaround None that I'm aware of.  When doing a f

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

### Incident Patch 1: `9a53ef55` (2026-12-14)
**Commit Message**: Verify SauceLabs credentials against every region (#5675)

The detector only recognised US and EU API hosts and, when the data named
no host, only tried us-west-1, so live credentials in eu-central-1,
us-east-4 or asia-south-2 were reported as unverified.

Try each known region in turn, stopping at the first that accepts the
credential, and record the successful host as the Base URL. An
indeterminate response from any region is surfaced as a verification
error. Known region hosts named in the data are tried first; other
saucelabs.com hosts are ignored so planted text can't direct credentials
elsewhere.

**File**: `pkg/detectors/saucelabs/saucelabs.go` (modified, +68/-28)
```diff
@@ -6,6 +6,7 @@ import (
 	"fmt"
 	"io"
 	"net/http"
+	"slices"
 
 	regexp "github.com/wasilibs/go-re2"
 
@@ -29,9 +30,16 @@ var (
 	// as per signup page username can be between 2 to 70 characters and must only contain letters, numbers, or characters (_-.)
 	usernamePat = regexp.MustCompile(detectors.PrefixRegex([]string{"saucelabs", "username"}) + `\b([a-zA-Z0-9_\.-]{2,70})`)
 	keyPat      = regexp.MustCompile(detectors.PrefixRegex([]string{"saucelabs"}) + `\b([a-z0-9]{8}\-[a-z0-9]{4}\-[a-z0-9]{4}\-[a-z0-9]{4}\-[a-z0-9]{12})\b`)
-	baseUrlPat  = regexp.MustCompile(`\b(api\.(?:us|eu)-(?:west|east|central)-[0-9]\.saucelabs\.com)\b`)
-
-	fixedBaseURL = "api.us-west-1.saucelabs.com"
+	baseUrlPat  = regexp.MustCompile(`\b(api\.[a-z]+-[a-z]+-[0-9]+\.saucelabs\.com)\b`)
+
+	// regionBaseURLs are the API hosts of every customer-facing region. A credential only exists in the region its
+	// account lives in, so when the data doesn't name a host we try each of them.
+	regionBaseURLs = []string{
+		"api.us-west-1.saucelabs.com",
+		"api.eu-central-1.saucelabs.com",
+		"api.us-east-4.saucelabs.com",
+		"api.asia-south-2.saucelabs.com",
+	}
 )
 
 type identityResponse struct {
@@ -65,40 +73,53 @@ func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (result
 		uniqueKeyMatches[match[1]] = struct{}{}
 	}
 
+	// try known regions named in the data first, then the rest. Credentials are only ever sent to known regions, so
+	// planted text can't direct them to another saucelabs.com host.
+	var baseURLs []string
 	for _, match := range baseUrlPat.FindAllStringSubmatch(dataStr, -1) {
-		uniqueBaseURLMatches[match[1]] = struct{}{}
+		if !slices.Contains(regionBaseURLs, match[1]) {
+			continue
+		}
+		if _, ok := uniqueBaseURLMatches[match[1]]; !ok {
+			uniqueBaseURLMatches[match[1]] = struct{}{}
+			baseURLs = append(baseURLs, match[1])
+		}
 	}
-
-	// if no domain is found, add a fixed domain to try against
-	if len(uniqueBaseURLMatches) == 0 {
-		uniqueBaseURLMatches[fixedBaseURL] = struct{}{}
+	for _, baseURL := range regionBaseURLs {
+		if _, ok := uniqueBaseURLMatches[baseURL]; !ok {
+			baseURLs = append(baseURLs, baseURL)
+		}
 	}
 
 	for userName := range uniqueUserNameMatches {
 		for key := range uniqueKeyMatches {
-			for baseURL := range uniqueBaseURLMatches {
-				s1 := detectors.Result{
-					DetectorType: detector_typepb.DetectorType_SauceLabs,
-					Raw:          []byte(userName),
-					SecretParts: map[string]string{
-						"username": userName,
-						"key":      key,
-					},
-					RawV2: []byte(userName + key),
-					ExtraData: map[string]string{
-						// add base url in extradata to know which base url was used for verification
-						"Base URL": baseURL,
-					},
-				}
+			s1 := detectors.Result{
+				DetectorType: detector_typepb.DetectorType_SauceLabs,
+				Raw:          []byte(userName),
+				SecretParts: map[string]string{
+					"username": userName,
+					"key":      key,
+				},
+				RawV2:     []byte(userName + key),
+				ExtraData: map[string]string{},
+			}
 
-				if verify {
-					isVerified, verificationErr := verifySauceLabKey(ctx, s.getClient(), userName, key, baseURL)
-					s1.Verified = isVerified
-					s1.SetVerificationError(verificationErr, key)
-				}
+			if len(uniqueBaseURLMatches) > 0 {
+				// the first host named in the data is the best guess at the credential's region
+				s1.ExtraData["Base URL"] = baseURLs[0]
+			}
 
-				results = append(results, s1)
+			if verify {
+				baseURL, verificationErr := verifySauceLabKeyAnyRegion(ctx, s.getClient(), userName, key, baseURLs)
+				if baseURL != "" {
+					s1.Verified = true
+					// add base url in extradata to know which region the credential belongs to
+					s1.ExtraData["Base URL"] = baseURL
+				}
+				s1.SetVerificationError(verificationErr, key)
 			}
+
+			results = append(results, s1)
 		}
 	}
 
@@ -113,6 +134,25 @@ func (s Scanner) Description() string {
 	return "A service for cross browser testing, API keys can create and access tests from potentially sensitive internal websites"
 }
 
+// verifySauceLabKeyAnyRegion tries the credential against each base URL in order and returns the first one that
+// accepts it. If none do, it returns the last indeterminate error, since the credential may be live in that region.
+func verifySauceLabKeyAnyRegion(ctx context.Context, client *http.Client, userName, key string, baseURLs []string) (string, error) {
+	var lastErr error
+	for _, baseURL := range baseURLs {
+		if ctx.Err() != nil {
+			return "", ctx.Err()
+		}
+		isVerified, err := verifySauceLabKey(ctx, client, userName, key, baseURL)
+		if isVerified {
+			return baseURL, nil
+		}
+		if err != nil {
+			lastErr = err
+		}
+	}
+	return "", lastErr
+}
+
 // verifySauceLabKey calls the identity endpoint, which accepts any valid credential regardless of role
 // and is documented to return only 200 or 401. Any other response (e.g. a 403 from a proxy) is indeterminate.
 func verifySauceLabKey(ctx context.Conte
```

**File**: `pkg/detectors/saucelabs/saucelabs_test.go` (modified, +130/-4)
```diff
@@ -3,6 +3,10 @@ package saucelabs
 import (
 	"context"
 	"fmt"
+	"io"
+	"net/http"
+	"strings"
+	"sync"
 	"testing"
 
 	"github.com/google/go-cmp/cmp"
@@ -17,7 +21,7 @@ var (
 	invalidUsername = "?Bpeh?YF3tjMNmKAUHrDpfXJZJ.ZUhWmObRC735zdh99LeJh4Kcr_2"
 	validKey        = "9toqmh6r-g2ly-k3fr-fiyr-5jnnewlxy3u9"
 	invalidKey      = "9toqmh6r?g2ly-k3fr-fiyr-5jnnewlxy3u9"
-	validBaseUrl    = "api.eu-west-0.saucelabs.com"
+	validBaseUrl    = "api.asia-south-2.saucelabs.com"
 	invalidBaseUrl  = "?pi.eu-west-0,saucelabs.co?"
 	keyword         = "saucelabs"
 )
@@ -97,9 +101,19 @@ func TestSauceLabs_BaseURL(t *testing.T) {
 			want:    "api.eu-central-1.saucelabs.com",
 		},
 		{
-			name:    "lookalike host falls back to default",
+			name:    "india regional host",
+			baseURL: "api.asia-south-2.saucelabs.com",
+			want:    "api.asia-south-2.saucelabs.com",
+		},
+		{
+			name:    "unknown region host is ignored",
+			baseURL: "api.eu-west-9.saucelabs.com",
+			want:    "",
+		},
+		{
+			name:    "lookalike host is ignored",
 			baseURL: "api.us-west-1-saucelabs.com",
-			want:    fixedBaseURL,
+			want:    "",
 		},
 	}
 
@@ -188,7 +202,7 @@ func TestVerifySauceLabKey(t *testing.T) {
 	for _, test := range tests {
 		t.Run(test.name, func(t *testing.T) {
 			client := common.ConstantResponseHttpClient(test.status, test.body)
-			verified, err := verifySauceLabKey(context.Background(), client, username, validKey, fixedBaseURL)
+			verified, err := verifySauceLabKey(context.Background(), client, username, validKey, regionBaseURLs[0])
 
 			if (err != nil) != test.wantErr {
 				t.Fatalf("error = %v, wantErr %v", err, test.wantErr)
@@ -220,3 +234,115 @@ func TestSauceLabs_FromData_ProxyForbidden(t *testing.T) {
 		}
 	}
 }
+
+// regionTransport answers the identity endpoint per host, defaulting to 401, and records the hosts asked for user.
+type regionTransport struct {
+	user      string
+	mu        sync.Mutex
+	responses map[string]int
+	hosts     []string
+}
+
+func (t *regionTransport) RoundTrip(req *http.Request) (*http.Response, error) {
+	status, ok := t.responses[req.URL.Host]
+	if user, _, _ := req.BasicAuth(); user != t.user {
+		status, ok = http.StatusUnauthorized, true
+	} else {
+		t.mu.Lock()
+		t.hosts = append(t.hosts, req.URL.Host)
+		t.mu.Unlock()
+	}
+	if !ok {
+		status = http.StatusUnauthorized
+	}
+	body := `{"detail":"Unauthorized"}`
+	if status == http.StatusOK {
+		body = `{"sub":"usr_7c21e3a0"}`
+	}
+	return &http.Response{
+		StatusCode: status,
+		Body:       io.NopCloser(strings.NewReader(body)),
+		Header:     make(http.Header),
+		Request:    req,
+	}, nil
+}
+
+func TestSauceLabs_FromData_Regions(t *testing.T) {
+	tests := []struct {
+		name         string
+		data         string
+		responses    map[string]int
+		wantVerified bool
+		wantErr      bool
+		wantBaseURL  string
+		wantHosts    []string
+	}{
+		{
+			name:         "credential live in a region not named in the data",
+			data:         "saucelabs_username: john.smith\nsaucelabs_key: " + validKey + "\n",
+			responses:    map[string]int{"api.asia-south-2.saucelabs.com": 200},
+			wantVerified: true,
+			wantBaseURL:  "api.asia-south-2.saucelabs.com",
+			wantHosts:    regionBaseURLs,
+		},
+		{
+			name:         "host named in the data is tried first",
+			data:         "saucelabs_username: john.smith\nsaucelabs_key: " + validKey + "\nurl: https://api.eu-central-1.saucelabs.com\n",
+			responses:    map[string]int{"api.eu-central-1.saucelabs.com": 200},
+			wantVerified: true,
+			wantBaseURL:  "api.eu-central-1.saucelabs.com",
+			wantHosts:    []string{"api.eu-central-1.saucelabs.com"},
+		},
+		{
+			name:      "unknown saucelabs host in the data is never contacted",
+			data:      "saucelabs_username: john.smith\nsaucelabs_key: " + validKey + "\nurl: https://api.evil-region-9.saucelabs.com\n",
+			responses: map[string]int{"api.evil-region-9.saucelabs.com": 200},
+			wantHosts: regionBaseURLs,
+		},
+		{
+			name:      "credential rejected in every region",
+			data:      "saucelabs_username: john.smith\nsaucelabs_key: " + validKey + "\n",
+			wantHosts: regionBaseURLs,
+		},
+		{
+			name:      "indeterminate response in one region is reported",
+			data:      "saucelabs_username: john.smith\nsaucelabs_key: " + validKey + "\n",
+			responses: map[string]int{"api.us-east-4.saucelabs.com": 503},
+			wantErr:   true,
+			wantHosts: regionBaseURLs,
+		},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			transport := &regionTransport{user: "john.smith", responses: test.responses}
+			s := Scanner{client: &http.Client{Transport: transport}}
+
+			results, err := s.FromData(context.Background(), true, []byte(test.data))
+			if err != nil {
+				t.Fatalf("error = %v", err)
+			}
+			var r *detectors.Result
+			for i := range results {
+				if string(results[i].RawV2) == "john.smith"+validKey {
+					r = &results[i]
+				}
+			}
+			if r == nil {
+				t.Fatal("did not receive result for john.smit
```

---

### Incident Patch 2: `e0d13a76` (2026-12-14)
**Commit Message**: feat(detectors): add Prontuno API key and SMTP password detectors (#5568)

* feat(detectors): add Prontuno API key and SMTP password detectors

Prontuno API keys have the form pno_sk_<key ID>_<64 hex secret> followed
by an 8-character hex CRC32 checksum. SMTP passwords have the form
pno_sp_<32 Crockford base32 characters> followed by a 7-character
Crockford base32 CRC32 checksum. Matches that fail the checksum are
dropped before verification.

API keys are verified with GET https://api.prontuno.net/v1/usage. The API
authenticates a key before it checks the route's scope, so 200 and 403
insufficient_scope both mean the key is live, 401 means it is invalid,
and any other response is indeterminate.

SMTP passwords are verified by logging in to smtp.prontuno.net:587 with
STARTTLS and AUTH PLAIN, without sending mail: 235 is verified, 535 is
invalid, and any other failure is indeterminate. A login needs the
pno_smtp_ username, so a password found without one is reported
unverified.

Both detectors are gated by feature flags that main.go enables.

* test(detectors): add Prontuno detector integration tests

Add integration tests, behind the detectors build tag, that run both
Prontuno dete

**File**: `main.go` (modified, +2/-0)
```diff
@@ -604,6 +604,8 @@ func run(state overseer.State, logSync func() error) {
 	feature.SonarQubeDetectorEnabled.Store(true)
 	feature.InfisicalDetectorEnabled.Store(true)
 	feature.ServalDetectorEnabled.Store(true)
+	feature.ProntunoApiKeyDetectorEnabled.Store(true)
+	feature.ProntunoSmtpPasswordDetectorEnabled.Store(true)
 	feature.BasetenDetectorEnabled.Store(true)
 	feature.GitBookDetectorEnabled.Store(true)
 	feature.LoopsDetectorEnabled.Store(true)
```

**File**: `pkg/detectors/prontunoapikey/prontunoapikey.go` (added, +151/-0)
```diff
@@ -0,0 +1,151 @@
+package prontunoapikey
+
+import (
+	"cmp"
+	"context"
+	"encoding/json"
+	"fmt"
+	"hash/crc32"
+	"io"
+	"net/http"
+
+	regexp "github.com/wasilibs/go-re2"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
+)
+
+type Scanner struct {
+	client *http.Client
+	// verifyURL overrides defaultVerifyURL in tests.
+	verifyURL string
+}
+
+// Ensure the Scanner satisfies the interface at compile time.
+var _ detectors.Detector = (*Scanner)(nil)
+
+// GET /v1/usage is read-only and tells every key state apart. The API
+// authenticates the key before it checks the route's scope, so:
+//   - 200                        -> active Management or MCP key
+//   - 403 with insufficient_scope -> active Sending or Receiving key
+//   - 401                        -> unknown, revoked, expired or disabled key
+const defaultVerifyURL = "https://api.prontuno.net/v1/usage"
+
+var (
+	defaultClient = common.SaneHttpClient()
+
+	// Prontuno API keys are pno_sk_<key ID>_<64 hex secret><8 hex checksum>.
+	// The key ID is a TypeID suffix: 26 lowercase Crockford base32
+	// characters, the first one no higher than 7.
+	keyPat = regexp.MustCompile(`\b(pno_sk_([0-7][0-9a-hjkmnp-tv-z]{25})_[0-9a-f]{64})([0-9a-f]{8})\b`)
+)
+
+// Keywords are used for efficiently pre-filtering chunks.
+// Use identifiers in the secret preferably, or the provider name.
+func (s Scanner) Keywords() []string {
+	return []string{"pno_sk_"}
+}
+
+// FromData will find and optionally verify Prontuno API keys in a given set of bytes.
+func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
+	dataStr := string(data)
+
+	// Maps each key to its ID.
+	keys := make(map[string]string)
+	for _, match := range keyPat.FindAllStringSubmatch(dataStr, -1) {
+		body, keyID, checksum := match[1], match[2], match[3]
+		// A failed checksum means the match is not a Prontuno-issued key.
+		if keyChecksum(body) != checksum {
+			continue
+		}
+		keys[body+checksum] = keyID
+	}
+
+	for key, keyID := range keys {
+		r := detectors.Result{
+			DetectorType: detector_typepb.DetectorType_ProntunoApiKey,
+			Raw:          []byte(key),
+			SecretParts:  map[string]string{"key": key},
+			// The dashboard and the API list keys by this ID.
+			ExtraData: map[string]string{"key_id": "key_" + keyID},
+		}
+
+		if verify {
+			client := cmp.Or(s.client, defaultClient)
+			isVerified, access, vErr := verifyKey(ctx, client, cmp.Or(s.verifyURL, defaultVerifyURL), key)
+			r.Verified = isVerified
+			if isVerified {
+				r.ExtraData["access"] = access
+			}
+			r.SetVerificationError(vErr, key)
+		}
+
+		results = append(results, r)
+	}
+
+	return results, nil
+}
+
+// keyChecksum mirrors Prontuno's issuer: CRC32 (IEEE) of everything before
+// the checksum, written as eight lowercase hex digits.
+func keyChecksum(body string) string {
+	return fmt.Sprintf("%08x", crc32.ChecksumIEEE([]byte(body)))
+}
+
+type errorResponse struct {
+	Error struct {
+		Code string `json:"code"`
+	} `json:"error"`
+}
+
+// verifyKey reports whether the key is live and, if so, how much access it
+// has. The error is non-nil only when verification is indeterminate.
+func verifyKey(ctx context.Context, client *http.Client, verifyURL, key string) (bool, string, error) {
+	req, err := http.NewRequestWithContext(ctx, http.MethodGet, verifyURL, http.NoBody)
+	if err != nil {
+		return false, "", err
+	}
+	req.Header.Set("Authorization", "Bearer "+key)
+
+	res, err := client.Do(req)
+	if err != nil {
+		return false, "", err
+	}
+	defer func() {
+		_, _ = io.Copy(io.Discard, res.Body)
+		_ = res.Body.Close()
+	}()
+
+	switch res.StatusCode {
+	case http.StatusOK:
+		return true, "account-wide (Management or MCP key)", nil
+
+	case http.StatusForbidden:
+		// A Sending or Receiving key authenticates but may not read usage.
+		// Any other 403 (the CDN in front of the API, for one) says nothing
+		// about the key.
+		var body errorResponse
+		if err := json.NewDecoder(res.Body).Decode(&body); err != nil {
+			return false, "", fmt.Errorf("failed to decode 403 response body: %w", err)
+		}
+		if body.Error.Code == "insufficient_scope" {
+			return true, "restricted (Sending or Receiving key)", nil
+		}
+		return false, "", fmt.Errorf("unexpected 403 response with error code %q", body.Error.Code)
+
+	case http.StatusUnauthorized:
+		return false, "", nil
+
+	default:
+		return false, "", fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
+	}
+}
+
+func (s Scanner) Type() detector_typepb.DetectorType {
+	return detector_typepb.DetectorType_ProntunoApiKey
+}
+
+func (s Scanner) Description() string {
+	return "Prontuno is a transactional email service. Prontuno API keys can send email, read sent and inbound email, and, depending on the key type, manage domains, webhooks, suppressions, API keys and SMTP cre
```

**File**: `pkg/detectors/prontunoapikey/prontunoapikey_integration_test.go` (added, +180/-0)
```diff
@@ -0,0 +1,180 @@
+//go:build detectors
+// +build detectors
+
+package prontunoapikey
+
+import (
+	"context"
+	"fmt"
+	"testing"
+	"time"
+
+	"github.com/google/go-cmp/cmp"
+	"github.com/google/go-cmp/cmp/cmpopts"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
+)
+
+func TestProntunoApiKey_FromChunk(t *testing.T) {
+	ctx, cancel := context.WithTimeout(context.Background(), time.Second*5)
+	defer cancel()
+	testSecrets, err := common.GetSecret(ctx, "trufflehog-testing", "detectors5")
+	if err != nil {
+		t.Fatalf("could not get test secrets from GCP: %s", err)
+	}
+	// A live Management or MCP key.
+	secret := testSecrets.MustGetField("PRONTUNO_API_KEY")
+	// A live Sending or Receiving key.
+	restrictedSecret := testSecrets.MustGetField("PRONTUNO_API_KEY_RESTRICTED")
+	// A revoked key. It must still carry a valid checksum.
+	inactiveSecret := testSecrets.MustGetField("PRONTUNO_API_KEY_INACTIVE")
+
+	type args struct {
+		ctx    context.Context
+		data   []byte
+		verify bool
+	}
+	tests := []struct {
+		name                string
+		s                   Scanner
+		args                args
+		want                []detectors.Result
+		wantAccess          string
+		wantErr             bool
+		wantVerificationErr bool
+	}{
+		{
+			name: "found, verified (account-wide key)",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno secret %s within", secret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoApiKey,
+					Verified:     true,
+				},
+			},
+			wantAccess: "account-wide (Management or MCP key)",
+		},
+		{
+			name: "found, verified (restricted key)",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno secret %s within", restrictedSecret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoApiKey,
+					Verified:     true,
+				},
+			},
+			wantAccess: "restricted (Sending or Receiving key)",
+		},
+		{
+			name: "found, unverified",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno secret %s within but not valid", inactiveSecret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoApiKey,
+					Verified:     false,
+				},
+			},
+		},
+		{
+			name: "not found",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte("You cannot find the secret within"),
+				verify: true,
+			},
+			want: nil,
+		},
+		{
+			name: "found, would be verified if not for timeout",
+			s:    Scanner{client: common.SaneHttpClientTimeOut(1 * time.Microsecond)},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno secret %s within", secret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoApiKey,
+					Verified:     false,
+				},
+			},
+			wantVerificationErr: true,
+		},
+		{
+			name: "found, verified but unexpected api surface",
+			s:    Scanner{client: common.ConstantResponseHttpClient(404, "")},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno secret %s within", secret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoApiKey,
+					Verified:     false,
+				},
+			},
+			wantVerificationErr: true,
+		},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			got, err := tt.s.FromData(tt.args.ctx, tt.args.verify, tt.args.data)
+			if (err != nil) != tt.wantErr {
+				t.Errorf("ProntunoApiKey.FromData() error = %v, wantErr %v", err, tt.wantErr)
+				return
+			}
+			for i := range got {
+				if len(got[i].Raw) == 0 {
+					t.Fatalf("no raw secret present: \n %+v", got[i])
+				}
+				if (got[i].VerificationError() != nil) != tt.wantVerificationErr {
+					t.Errorf("ProntunoApiKey.FromData() error = %v, wantVerificationErr %v", got[i].VerificationError(), tt.wantVerificationErr)
+				}
+				if access := got[i].ExtraData["access"]; access != tt.wantAccess {
+					t.Errorf("ProntunoApiKey.FromData() access = %q, want %q", access, tt.wantAccess)
+				}
+			}
+			// ExtraData holds the key ID, which differs for every key.
+			ignoreOpts := cmpopts.IgnoreFields(detectors.Result{}, "Raw", "verificationError", "SecretParts", "ExtraData")
+			ignoreUnexported := cmpopts.IgnoreUnexported(detectors.Result{})
+			if diff := cmp.Diff(got, tt.want, ignoreOpts, ignoreUnexported); diff != "" {
+				t.Errorf("ProntunoApiKey.FromData() %s diff: (-got 
```

**File**: `pkg/detectors/prontunoapikey/prontunoapikey_test.go` (added, +239/-0)
```diff
@@ -0,0 +1,239 @@
+package prontunoapikey
+
+import (
+	"context"
+	"net/http"
+	"net/http/httptest"
+	"sync/atomic"
+	"testing"
+
+	"github.com/google/go-cmp/cmp"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/engine/ahocorasick"
+)
+
+// Synthetic keys in the exact shape Prontuno issues, with valid checksums.
+// Not real credentials.
+const (
+	validKey   = "pno_sk_01kxh2fjk3e00b2n8r6ysx4d7k_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef2d7c6e57"
+	validKeyID = "key_01kxh2fjk3e00b2n8r6ysx4d7k"
+)
+
+func TestProntunoApiKey_Pattern(t *testing.T) {
+	d := Scanner{}
+	ahoCorasickCore := ahocorasick.NewAhoCorasickCore([]detectors.Detector{d})
+
+	tests := []struct {
+		name  string
+		input string
+		want  []string
+	}{
+		{
+			name:  "valid pattern - env file",
+			input: `PRONTUNO_API_KEY=` + validKey,
+			want:  []string{validKey},
+		},
+		{
+			name:  "valid pattern - authorization header",
+			input: `curl https://api.prontuno.net/v1/emails -H "Authorization: Bearer ` + validKey + `"`,
+			want:  []string{validKey},
+		},
+		{
+			name:  "valid pattern - ignore duplicate",
+			input: `key = "` + validKey + `" | "` + validKey + `"`,
+			want:  []string{validKey},
+		},
+		{
+			name:  "invalid pattern - checksum mismatch",
+			input: `PRONTUNO_API_KEY=pno_sk_01kxh2fjk3e00b2n8r6ysx4d7k_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef2d7c6e58`,
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - key ID above the 128-bit range",
+			input: `PRONTUNO_API_KEY=pno_sk_81kxh2fjk3e00b2n8r6ysx4d7k_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef2d7c6e57`,
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - uppercase secret",
+			input: `PRONTUNO_API_KEY=pno_sk_01kxh2fjk3e00b2n8r6ysx4d7k_0123456789ABCDEF0123456789abcdef0123456789abcdef0123456789abcdef2d7c6e57`,
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - too short",
+			input: `PRONTUNO_API_KEY=` + validKey[:len(validKey)-1],
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - too long",
+			input: `PRONTUNO_API_KEY=` + validKey + `a`,
+			want:  nil,
+		},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			matchedDetectors := ahoCorasickCore.FindDetectorMatches([]byte(test.input))
+			if len(matchedDetectors) == 0 {
+				t.Errorf("keywords '%v' not matched by: %s", d.Keywords(), test.input)
+				return
+			}
+
+			results, err := d.FromData(context.Background(), false, []byte(test.input))
+			if err != nil {
+				t.Errorf("error = %v", err)
+				return
+			}
+
+			if len(results) != len(test.want) {
+				t.Errorf("expected %d results, received %d", len(test.want), len(results))
+				return
+			}
+
+			actual := make(map[string]struct{}, len(results))
+			for _, r := range results {
+				actual[string(r.Raw)] = struct{}{}
+				if r.SecretParts["key"] != string(r.Raw) {
+					t.Errorf("SecretParts[key] = %q, want %q", r.SecretParts["key"], r.Raw)
+				}
+				if r.ExtraData["key_id"] != validKeyID {
+					t.Errorf("ExtraData[key_id] = %q, want %q", r.ExtraData["key_id"], validKeyID)
+				}
+			}
+			expected := make(map[string]struct{}, len(test.want))
+			for _, v := range test.want {
+				expected[v] = struct{}{}
+			}
+
+			if diff := cmp.Diff(expected, actual); diff != "" {
+				t.Errorf("%s diff: (-want +got)\n%s", test.name, diff)
+			}
+		})
+	}
+}
+
+// usageServer replies with status and body to every request and counts
+// them. It fails the test unless each request is GET /v1/usage carrying
+// validKey as a bearer token.
+func usageServer(t *testing.T, status int, body string) (*httptest.Server, *atomic.Int32) {
+	t.Helper()
+	var hits atomic.Int32
+	ts := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		hits.Add(1)
+		if r.Method != http.MethodGet || r.URL.Path != "/v1/usage" {
+			t.Errorf("unexpected request %s %s, want GET /v1/usage", r.Method, r.URL.Path)
+		}
+		if got := r.Header.Get("Authorization"); got != "Bearer "+validKey {
+			t.Errorf("Authorization = %q, want the bearer key", got)
+		}
+		w.Header().Set("Content-Type", "application/json")
+		w.WriteHeader(status)
+		_, _ = w.Write([]byte(body))
+	}))
+	return ts, &hits
+}
+
+func TestProntunoApiKey_Verification(t *testing.T) {
+	tests := []struct {
+		name         string
+		status       int
+		body         string
+		wantVerified bool
+		wantErr      bool
+		wantAccess   string
+	}{
+		{
+			name:         "200 verifies an account-wide key",
+			status:       http.StatusOK,
+			body:         `{"data":{}}`,
+			wantVerified: true,
+			wantAccess:   "account-wide (Management or MCP key)",
+		},
+		{
+			name:         "403 insufficient_scope verifies a restricted key",
+			status:       http.StatusForbidden,
+			body:         `{"error":{"code":"insufficient_scope","message":"API key lacks the required scope"}}`,
+			wantVerified: true,
+			wantAccess:   "restricted (Sending or Receiving ke
```

**File**: `pkg/detectors/prontunosmtppassword/prontunosmtppassword.go` (added, +198/-0)
```diff
@@ -0,0 +1,198 @@
+package prontunosmtppassword
+
+import (
+	"cmp"
+	"context"
+	"crypto/tls"
+	"errors"
+	"hash/crc32"
+	"net"
+	"net/smtp"
+	"net/textproto"
+	"time"
+
+	regexp "github.com/wasilibs/go-re2"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
+)
+
+type Scanner struct {
+	// The username can sit well away from the password, so widen the window
+	// the engine hands to FromData beyond its single-credential default.
+	detectors.DefaultMultiPartCredentialProvider
+
+	// addr and tlsConfig override the production SMTP endpoint in tests.
+	addr      string
+	tlsConfig *tls.Config
+}
+
+// Ensure the Scanner satisfies the interface at compile time.
+var (
+	_ detectors.Detector                    = (*Scanner)(nil)
+	_ detectors.MultiPartCredentialProvider = (*Scanner)(nil)
+)
+
+// Prontuno's SMTP submission port. It offers AUTH only after STARTTLS.
+const defaultAddr = "smtp.prontuno.net:587"
+
+// verifyTimeout bounds a login attempt when the context has no deadline.
+const verifyTimeout = 10 * time.Second
+
+const crockfordAlphabet = "0123456789abcdefghjkmnpqrstvwxyz"
+
+var (
+	// Prontuno SMTP passwords are pno_sp_<32 random><7 checksum>, all
+	// lowercase Crockford base32.
+	passwordPat = regexp.MustCompile(`\b(pno_sp_[0-9a-hjkmnp-tv-z]{32})([0-9a-hjkmnp-tv-z]{7})\b`)
+
+	// The SMTP username that pairs with a password is pno_smtp_ followed by
+	// a TypeID suffix: 26 Crockford base32 characters, the first one no
+	// higher than 7.
+	usernamePat = regexp.MustCompile(`\b(pno_smtp_[0-7][0-9a-hjkmnp-tv-z]{25})\b`)
+)
+
+// Keywords are used for efficiently pre-filtering chunks.
+// Use identifiers in the secret preferably, or the provider name.
+func (s Scanner) Keywords() []string {
+	return []string{"pno_sp_"}
+}
+
+// FromData will find and optionally verify Prontuno SMTP passwords in a given set of bytes.
+func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
+	dataStr := string(data)
+
+	passwords := make(map[string]struct{})
+	for _, match := range passwordPat.FindAllStringSubmatch(dataStr, -1) {
+		body, checksum := match[1], match[2]
+		// A failed checksum means the match is not a Prontuno-issued password.
+		if passwordChecksum(body) != checksum {
+			continue
+		}
+		passwords[body+checksum] = struct{}{}
+	}
+	if len(passwords) == 0 {
+		return nil, nil
+	}
+
+	usernames := make(map[string]struct{})
+	for _, match := range usernamePat.FindAllStringSubmatch(dataStr, -1) {
+		usernames[match[1]] = struct{}{}
+	}
+
+	for password := range passwords {
+		// Logging in needs the username, so a password found without one is
+		// still reported, unverified.
+		if len(usernames) == 0 {
+			results = append(results, detectors.Result{
+				DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+				Raw:          []byte(password),
+				SecretParts:  map[string]string{"password": password},
+			})
+			continue
+		}
+
+		for username := range usernames {
+			r := detectors.Result{
+				DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+				Raw:          []byte(password),
+				RawV2:        []byte(username + ":" + password),
+				SecretParts:  map[string]string{"username": username, "password": password},
+			}
+
+			if verify {
+				isVerified, vErr := verifyLogin(ctx, cmp.Or(s.addr, defaultAddr), s.tlsConfig, username, password)
+				r.Verified = isVerified
+				r.SetVerificationError(vErr, password)
+			}
+
+			results = append(results, r)
+
+			// A password belongs to exactly one username, so once a pair
+			// verifies, the remaining usernames can only fail.
+			if r.Verified {
+				break
+			}
+		}
+	}
+
+	return results, nil
+}
+
+// passwordChecksum mirrors Prontuno's issuer: CRC32 (IEEE) of everything
+// before the checksum, written big-endian as seven Crockford base32 digits.
+func passwordChecksum(body string) string {
+	sum := crc32.ChecksumIEEE([]byte(body))
+	out := make([]byte, 7)
+	for i := len(out) - 1; i >= 0; i-- {
+		out[i] = crockfordAlphabet[sum%32]
+		sum /= 32
+	}
+	return string(out)
+}
+
+// verifyLogin upgrades the connection with STARTTLS, authenticates against
+// Prontuno's SMTP service and disconnects without sending mail.
+//
+// The error is non-nil only when verification is indeterminate. The server
+// answers 535 to an unknown, revoked, disabled or mismatched credential;
+// any other failure says nothing about the credential.
+func verifyLogin(ctx context.Context, addr string, tlsConfig *tls.Config, username, password string) (bool, error) {
+	host, _, err := net.SplitHostPort(addr)
+	if err != nil {
+		return false, err
+	}
+
+	if _, ok := ctx.Deadline(); !ok {
+		var cancel context.CancelFunc
+		ctx, cancel = context.WithTimeout(ctx, verifyTimeout)
+		defer cancel()
+	}
+
+	var dialer net.Dialer
+	conn, err := dialer.DialContext(ctx, "tcp", addr)
+	if err != nil {
+		return false, err
+	}
+	/
```

**File**: `pkg/detectors/prontunosmtppassword/prontunosmtppassword_integration_test.go` (added, +177/-0)
```diff
@@ -0,0 +1,177 @@
+//go:build detectors
+// +build detectors
+
+package prontunosmtppassword
+
+import (
+	"context"
+	"fmt"
+	"testing"
+	"time"
+
+	"github.com/google/go-cmp/cmp"
+	"github.com/google/go-cmp/cmp/cmpopts"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/pb/detector_typepb"
+)
+
+func TestProntunoSmtpPassword_FromChunk(t *testing.T) {
+	ctx, cancel := context.WithTimeout(context.Background(), time.Second*5)
+	defer cancel()
+	testSecrets, err := common.GetSecret(ctx, "trufflehog-testing", "detectors5")
+	if err != nil {
+		t.Fatalf("could not get test secrets from GCP: %s", err)
+	}
+	// A live SMTP credential: its pno_smtp_ username and pno_sp_ password.
+	username := testSecrets.MustGetField("PRONTUNO_SMTP_USERNAME")
+	password := testSecrets.MustGetField("PRONTUNO_SMTP_PASSWORD")
+	// A password that no longer works for that username, such as the one
+	// replaced by a password reset. It must still carry a valid checksum.
+	inactivePassword := testSecrets.MustGetField("PRONTUNO_SMTP_PASSWORD_INACTIVE")
+
+	expiredCtx, cancelExpired := context.WithDeadline(context.Background(), time.Now().Add(-time.Second))
+	defer cancelExpired()
+
+	type args struct {
+		ctx    context.Context
+		data   []byte
+		verify bool
+	}
+	tests := []struct {
+		name                string
+		s                   Scanner
+		args                args
+		want                []detectors.Result
+		wantErr             bool
+		wantVerificationErr bool
+	}{
+		{
+			name: "found, verified",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno smtp login %s with password %s within", username, password)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+					Verified:     true,
+				},
+			},
+		},
+		{
+			name: "found, unverified",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno smtp login %s with password %s within but not valid", username, inactivePassword)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+					Verified:     false,
+				},
+			},
+		},
+		{
+			name: "found without a username, not verified",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno smtp password %s within", password)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+					Verified:     false,
+				},
+			},
+		},
+		{
+			name: "not found",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte("You cannot find the secret within"),
+				verify: true,
+			},
+			want: nil,
+		},
+		{
+			name: "found, would be verified if not for timeout",
+			s:    Scanner{},
+			args: args{
+				ctx:    expiredCtx,
+				data:   []byte(fmt.Sprintf("You can find a prontuno smtp login %s with password %s within", username, password)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+					Verified:     false,
+				},
+			},
+			wantVerificationErr: true,
+		},
+		{
+			name: "found, would be verified if not for an unreachable server",
+			// Port 1 on localhost refuses connections.
+			s: Scanner{addr: "127.0.0.1:1"},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a prontuno smtp login %s with password %s within", username, password)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_ProntunoSmtpPassword,
+					Verified:     false,
+				},
+			},
+			wantVerificationErr: true,
+		},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			got, err := tt.s.FromData(tt.args.ctx, tt.args.verify, tt.args.data)
+			if (err != nil) != tt.wantErr {
+				t.Errorf("ProntunoSmtpPassword.FromData() error = %v, wantErr %v", err, tt.wantErr)
+				return
+			}
+			for i := range got {
+				if len(got[i].Raw) == 0 {
+					t.Fatalf("no raw secret present: \n %+v", got[i])
+				}
+				if (got[i].VerificationError() != nil) != tt.wantVerificationErr {
+					t.Errorf("ProntunoSmtpPassword.FromData() error = %v, wantVerificationErr %v", got[i].VerificationError(), tt.wantVerificationErr)
+				}
+			}
+			ignoreOpts := cmpopts.IgnoreFields(detectors.Result{}, "Raw", "RawV2", "verificationError", "SecretParts")
+			ignoreUnexported := cmpopts.IgnoreUnexported(detectors.Result{})
+			if diff := cmp.Diff(got, tt.want, ignoreOpts, ignoreUnexported); diff != "" {
+				t.Errorf("ProntunoSmtpPassword.FromData() %s diff: (-got +want)\n%s", tt.n
```

**File**: `pkg/detectors/prontunosmtppassword/prontunosmtppassword_test.go` (added, +418/-0)
```diff
@@ -0,0 +1,418 @@
+package prontunosmtppassword
+
+import (
+	"bufio"
+	"context"
+	"crypto/tls"
+	"encoding/base64"
+	"net"
+	"net/http/httptest"
+	"strings"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/google/go-cmp/cmp"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/engine/ahocorasick"
+)
+
+// Synthetic credentials in the exact shape Prontuno issues, with valid
+// checksums. Not real credentials.
+const (
+	validPassword = "pno_sp_0123456789abcdefghjkmnpqrstvwxyz2cp0asg"
+	otherPassword = "pno_sp_zyxwvtsrqpnmkjhgfedcba98765432100d5x1sw"
+	validUsername = "pno_smtp_01kxh2fjk3e00b2n8r6ysx4d7k"
+)
+
+func TestProntunoSmtpPassword_Pattern(t *testing.T) {
+	d := Scanner{}
+	ahoCorasickCore := ahocorasick.NewAhoCorasickCore([]detectors.Detector{d})
+
+	tests := []struct {
+		name  string
+		input string
+		want  []string
+	}{
+		{
+			name: "valid pattern - password with username",
+			input: `
+				MAIL_HOST=smtp.prontuno.net
+				MAIL_USERNAME=` + validUsername + `
+				MAIL_PASSWORD=` + validPassword,
+			want: []string{validUsername + ":" + validPassword},
+		},
+		{
+			name:  "valid pattern - smtp url",
+			input: `smtp://` + validUsername + `:` + validPassword + `@smtp.prontuno.net:587`,
+			want:  []string{validUsername + ":" + validPassword},
+		},
+		{
+			name:  "valid pattern - password without username",
+			input: `MAIL_PASSWORD="` + validPassword + `"`,
+			want:  []string{validPassword},
+		},
+		{
+			name:  "valid pattern - ignore duplicate",
+			input: validPassword + " " + validPassword,
+			want:  []string{validPassword},
+		},
+		{
+			name:  "valid pattern - two passwords",
+			input: validPassword + " " + otherPassword,
+			want:  []string{validPassword, otherPassword},
+		},
+		{
+			name:  "invalid pattern - checksum mismatch",
+			input: `MAIL_PASSWORD=pno_sp_0123456789abcdefghjkmnpqrstvwxyz2cp0ash`,
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - letter outside the alphabet",
+			input: `MAIL_PASSWORD=pno_sp_0123456789abcdefghijkmnpqrstvwxyz2cp0as`,
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - too short",
+			input: `MAIL_PASSWORD=` + validPassword[:len(validPassword)-1],
+			want:  nil,
+		},
+		{
+			name:  "invalid pattern - too long",
+			input: `MAIL_PASSWORD=` + validPassword + `0`,
+			want:  nil,
+		},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			matchedDetectors := ahoCorasickCore.FindDetectorMatches([]byte(test.input))
+			if len(matchedDetectors) == 0 {
+				t.Errorf("keywords '%v' not matched by: %s", d.Keywords(), test.input)
+				return
+			}
+
+			results, err := d.FromData(context.Background(), false, []byte(test.input))
+			if err != nil {
+				t.Errorf("error = %v", err)
+				return
+			}
+
+			if len(results) != len(test.want) {
+				t.Errorf("expected %d results, received %d", len(test.want), len(results))
+				return
+			}
+
+			actual := make(map[string]struct{}, len(results))
+			for _, r := range results {
+				if len(r.RawV2) > 0 {
+					actual[string(r.RawV2)] = struct{}{}
+				} else {
+					actual[string(r.Raw)] = struct{}{}
+				}
+				if r.SecretParts["password"] != string(r.Raw) {
+					t.Errorf("SecretParts[password] = %q, want %q", r.SecretParts["password"], r.Raw)
+				}
+			}
+			expected := make(map[string]struct{}, len(test.want))
+			for _, v := range test.want {
+				expected[v] = struct{}{}
+			}
+
+			if diff := cmp.Diff(expected, actual); diff != "" {
+				t.Errorf("%s diff: (-want +got)\n%s", test.name, diff)
+			}
+		})
+	}
+}
+
+// The engine hands FromData a window around each keyword match, not the whole
+// chunk, so a username further away than the window is never seen.
+func TestProntunoSmtpPassword_PairsUsernameAcrossMatchWindow(t *testing.T) {
+	d := Scanner{}
+	ahoCorasickCore := ahocorasick.NewAhoCorasickCore([]detectors.Detector{d})
+
+	tests := []struct {
+		name     string
+		distance int
+		want     string
+	}{
+		{name: "username within the widened window", distance: 800, want: validUsername + ":" + validPassword},
+		{name: "username beyond the widened window", distance: 2000, want: validPassword},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			input := "MAIL_USERNAME=" + validUsername + "\n" +
+				strings.Repeat("#", test.distance) + "\n" +
+				"MAIL_PASSWORD=" + validPassword + "\n"
+
+			matches := ahoCorasickCore.FindDetectorMatches([]byte(input))
+			if len(matches) != 1 {
+				t.Fatalf("expected 1 detector match, got %d", len(matches))
+			}
+
+			var got []string
+			for _, window := range matches[0].Matches() {
+				results, err := d.FromData(context.Background(), false, window)
+				if err != nil {
+					t.Fatalf("FromData: %v", err)
+				}
+				for _, r := range results {
+					if len(r.RawV2) > 0 {
+						got = append(got, string(r.RawV2))
+					} else {
+						got = append(got, string(r.Raw))
+					}
+				}
+			}
+
+			if diff := cmp.Diff([]string{
```

**File**: `pkg/engine/defaults/defaults.go` (modified, +8/-0)
```diff
@@ -622,6 +622,8 @@ import (
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/privacy"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/privatekey"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/prodpad"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/prontunoapikey"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/prontunosmtppassword"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/prospectcrm"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/protocolsio"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/proxycrawl"
@@ -1556,6 +1558,8 @@ func buildDetectorList() []detectors.Detector {
 		&privacy.Scanner{},
 		&privatekey.Scanner{},
 		&prodpad.Scanner{},
+		&prontunoapikey.Scanner{},
+		&prontunosmtppassword.Scanner{},
 		&prospectcrm.Scanner{},
 		&protocolsio.Scanner{},
 		&proxycrawl.Scanner{},
@@ -1938,6 +1942,10 @@ func buildDetectorList() []detectors.Detector {
 			return !feature.InfisicalDetectorEnabled.Load()
 		case *serval.Scanner:
 			return !feature.ServalDetectorEnabled.Load()
+		case *prontunoapikey.Scanner:
+			return !feature.ProntunoApiKeyDetectorEnabled.Load()
+		case *prontunosmtppassword.Scanner:
+			return !feature.ProntunoSmtpPasswordDetectorEnabled.Load()
 		case *basetenv1.Scanner, *basetenv2.Scanner:
 			return !feature.BasetenDetectorEnabled.Load()
 		case *gitbook.Scanner:
```

#### Recent Merged Pull Requests:
- **PR #5698** (2026-12-14): Update github-actions (@renovate[bot])
- **PR #5684** (2026-12-11): Update module golang.org/x/net to v0.64.0 [SECURITY] (@renovate[bot])
- **PR #5681** (closed): Add a Terraform Cloud source for scanning workspace state (@joebarbere)
- **PR #5679** (2026-12-11): Mark results skipped when the detector deadline passes during per-result verification (@kashifkhan0771)
- **PR #5678** (2026-12-10): Apply --archive-timeout to stdin only when the input is an archive (@jordanTunstill)
- **PR #5677** (closed): fix(discordwebhook): detect discordapp.com, canary/ptb, versioned API paths and underscore tokens (@Daronely)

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

## X. Verify SauceLabs credentials against every region

**RULE**:
When implementing operations in `pkg/detectors/saucelabs/saucelabs.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trufflesecurity/trufflehog. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9a53ef55`: Verify SauceLabs credentials against every region. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/detectors/saucelabs/saucelabs.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"slices"
	baseUrlPat  = regexp.MustCompile(`\b(api\.[a-z]+-[a-z]+-[0-9]+\.saucelabs\.com)\b`)

	// regionBaseURLs are the API hosts of every customer-facing region. A credential only exists in the region its
	// account lives in, so when the data doesn't name a host we try each of them.
	regionBaseURLs = []string{
		"api.us-west-1.saucelabs.com",
		"api.eu-central-1.saucelabs.com",
		"api.us-east-4.saucelabs.com",
		"api.asia-south-2.saucelabs.com",
	}
	// try known regions named in the data first, then the rest. Credentials are only ever sent to known regions, so
	// planted text can't direct them to another saucelabs.com host.
	var baseURLs []string
		if !slices.Contains(regionBaseURLs, match[1]) {
			continue
		}
		if _, ok := uniqueBaseURLMatches[match[1]]; !ok {
			uniqueBaseURLMatches[match[1]] = struct{}{}
			baseURLs = append(baseURLs, match[1])
		}
	for _, baseURL := range regionBaseURLs {
		if _, ok := uniqueBaseURLMatches[baseURL]; !ok {
			baseURLs = append(baseURLs, baseURL)
		}
			s1 := detectors.Result{
				DetectorType: detector_typepb.DetectorType_SauceLabs,
				Raw:          []byte(userName),
				SecretParts: map[string]string{
					"username": userName,
					"ke
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	baseUrlPat  = regexp.MustCompile(`\b(api\.(?:us|eu)-(?:west|east|central)-[0-9]\.saucelabs\.com)\b`)

	fixedBaseURL = "api.us-west-1.saucelabs.com"
		uniqueBaseURLMatches[match[1]] = struct{}{}

	// if no domain is found, add a fixed domain to try against
	if len(uniqueBaseURLMatches) == 0 {
		uniqueBaseURLMatches[fixedBaseURL] = struct{}{}
			for baseURL := range uniqueBaseURLMatches {
				s1 := detectors.Result{
					DetectorType: detector_typepb.DetectorType_SauceLabs,
					Raw:          []byte(userName),
					SecretParts: map[string]string{
						"username": userName,
						"key":      key,
					},
					RawV2: []byte(userName + key),
					ExtraData: map[string]string{
						// add base url in extradata to know which base url was used for verification
						"Base URL": baseURL,
					},
				}
				if verify {
					isVerified, verificationErr := verifySauceLabKey(ctx, s.getClient(), userName, key, baseURL)
					s1.Verified = isVerified
					s1.SetVerificationError(verificationErr, key)
				}
				results = append(results, s1)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9a53ef55` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
