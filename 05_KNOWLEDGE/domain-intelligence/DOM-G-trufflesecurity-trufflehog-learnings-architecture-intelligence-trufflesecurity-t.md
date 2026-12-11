# Domain G — Architecture Intelligence: Architecture Intelligence: trufflesecurity-trufflehog-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trufflesecurity-trufflehog-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T05:45:32.230Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-trufflesecurity-trufflehog-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trufflesecurity-trufflehog-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T05:45:32.230Z`  
> **Learning ID**: `LEARN-EVO-trufflesecurity-trufflehog-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trufflesecurity-trufflehog-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/trufflesecurity-trufflehog-learnings.md`  
> **Source**: github ([https://github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog))  
> **Source Version**: `068c0746`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T05:45:20.803Z  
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
> **Harvest Timestamp**: 2026-12-11T05:45:20.796Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trufflesecurity/trufflehog`
- **Description**: Find, verify, and analyze leaked credentials
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 30005 stars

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

### Incident Patch 1: `068c0746` (2026-12-10)
**Commit Message**: Apply --archive-timeout to stdin only when the input is an archive (#5678)

**File**: `pkg/handlers/handlers.go` (modified, +16/-3)
```diff
@@ -213,7 +213,7 @@ type FileHandler interface {
 }
 
 // fileHandlingConfig encapsulates configuration settings that control the behavior of file processing.
-type fileHandlingConfig struct{ skipArchives bool }
+type fileHandlingConfig struct{ skipArchives, archiveOnlyTimeout bool }
 
 // newFileHandlingConfig creates a default fileHandlingConfig with default settings.
 // Optional functional parameters can customize the configuration.
@@ -232,6 +232,13 @@ func WithSkipArchives(skip bool) func(*fileHandlingConfig) {
 	return func(c *fileHandlingConfig) { c.skipArchives = skip }
 }
 
+// WithArchiveOnlyTimeout applies the archive timeout only to archive input, so
+// plain input that never ends, like a piped log stream, is read until it ends.
+// Plain input is also not buffered after its type is detected.
+func WithArchiveOnlyTimeout() func(*fileHandlingConfig) {
+	return func(c *fileHandlingConfig) { c.archiveOnlyTimeout = true }
+}
+
 type handlerType string
 
 const (
@@ -392,12 +399,18 @@ func HandleFile(
 		return nil
 	}
 
-	processingCtx, cancel := logContext.WithTimeout(ctx, maxTimeout)
+	handler := selectHandler(mimeT, rdr.isGenericArchive)
+
+	processingCtx, cancel := ctx, context.CancelFunc(func() {})
+	if _, plain := handler.(*defaultHandler); plain && config.archiveOnlyTimeout {
+		rdr.DisableBuffering()
+	} else {
+		processingCtx, cancel = logContext.WithTimeout(ctx, maxTimeout)
+	}
 	defer cancel()
 
 	// The handler owns rdr from here and closes it, so HandleFile can return
 	// early without closing a reader the handler is still reading.
-	handler := selectHandler(mimeT, rdr.isGenericArchive)
 	dataOrErrChan := handler.HandleFile(processingCtx, rdr) // Delegate to the specific handler to process the file.
 
 	return handleChunksWithError(processingCtx, dataOrErrChan, chunkSkel, reporter)
```

**File**: `pkg/iobuf/bufferedreaderseeker.go` (modified, +39/-0)
```diff
@@ -62,9 +62,32 @@ type BufferedReadSeeker struct {
 	totalSize int64 // Total size of the reader
 	sizeKnown bool  // Whether the total size of the reader is known
 
+	// Set by DisableBuffering. Bytes from retained on are read through without
+	// being kept, so they cannot be read again.
+	noRetain bool
+	retained int64
+
 	closed bool // Set by Close
 }
 
+// ErrNotRetained is returned by a seek to data that was read after
+// DisableBuffering, which is not kept.
+var ErrNotRetained = errors.New("iobuf: data read after DisableBuffering is not retained")
+
+// DisableBuffering stops keeping data read from a non-seekable reader, so
+// reading a stream that never ends does not grow memory or a temp file without
+// limit. Data already buffered can still be read again. Data read from now on
+// can be read only once, and seeking back to it returns ErrNotRetained.
+//
+// It does nothing for a seekable reader, or once data has spilled to a temp file.
+func (br *BufferedReadSeeker) DisableBuffering() {
+	if br.seeker != nil || br.tempFile != nil {
+		return
+	}
+	br.noRetain = true
+	br.retained = br.bytesRead
+}
+
 // ErrClosed is returned by reads and seeks on a closed BufferedReadSeeker.
 var ErrClosed = errors.New("iobuf: BufferedReadSeeker is closed")
 
@@ -159,6 +182,13 @@ func (br *BufferedReadSeeker) Read(out []byte) (int, error) {
 		out = out[totalBytesRead:]
 	}
 
+	if br.noRetain && br.index < br.bytesRead {
+		if totalBytesRead > 0 {
+			return totalBytesRead, nil
+		}
+		return 0, ErrNotRetained
+	}
+
 	// If we've exceeded the in-memory threshold and have a temp file.
 	if br.tempFile != nil && br.index < br.diskBufferSize {
 		if _, err := br.tempFile.Seek(br.index-int64(br.buf.Len()), io.SeekStart); err != nil {
@@ -233,6 +263,10 @@ func (br *BufferedReadSeeker) Seek(offset int64, whence int) (int64, error) {
 		return 0, errors.New("can not seek to before start of reader")
 	}
 
+	if br.noRetain && newIndex >= br.retained && newIndex < br.bytesRead {
+		return 0, ErrNotRetained
+	}
+
 	// For non-seekable readers, we need to ensure we've read up to the new index.
 	if br.seeker == nil && newIndex > br.bytesRead {
 		if err := br.readUntil(newIndex); err != nil {
@@ -289,6 +323,11 @@ func (br *BufferedReadSeeker) readToEnd() error {
 }
 
 func (br *BufferedReadSeeker) writeData(data []byte) error {
+	if br.noRetain {
+		br.bytesRead += int64(len(data))
+		return nil
+	}
+
 	if br.buf == nil {
 		br.buf = br.bufPool.Get()
 	}
```

**File**: `pkg/iobuf/bufferedreaderseeker_noretain_test.go` (added, +56/-0)
```diff
@@ -0,0 +1,56 @@
+package iobuf
+
+import (
+	"io"
+	"strings"
+	"testing"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+)
+
+func TestBufferedReadSeekerDisableBuffering(t *testing.T) {
+	data := "head" + strings.Repeat("x", 64)
+	// Not seekable, with a tiny threshold, so keeping the data would spill it to a temp file.
+	br := NewBufferedReaderSeeker(struct{ io.Reader }{strings.NewReader(data)})
+	br.threshold = 8
+	t.Cleanup(func() { _ = br.Close() })
+
+	head := make([]byte, 4)
+	_, err := io.ReadFull(br, head)
+	require.NoError(t, err)
+	_, err = br.Seek(0, io.SeekStart)
+	require.NoError(t, err)
+
+	br.DisableBuffering()
+	got, err := io.ReadAll(br)
+	require.NoError(t, err)
+	assert.Equal(t, data, string(got), "data buffered before DisableBuffering is replayed, the rest is read through")
+	assert.Nil(t, br.tempFile, "data read after DisableBuffering must not spill to a temp file")
+	assert.Equal(t, 4, br.buf.Len(), "data read after DisableBuffering must not be kept in memory")
+
+	_, err = br.Seek(0, io.SeekStart)
+	require.NoError(t, err, "data buffered before DisableBuffering can still be seeked to")
+	_, err = br.Seek(10, io.SeekStart)
+	assert.ErrorIs(t, err, ErrNotRetained)
+}
+
+func TestBufferedReadSeekerDisableBufferingReadPastRetained(t *testing.T) {
+	br := NewBufferedReaderSeeker(struct{ io.Reader }{strings.NewReader("headtail")})
+	t.Cleanup(func() { _ = br.Close() })
+
+	_, err := io.ReadFull(br, make([]byte, 4))
+	require.NoError(t, err)
+	br.DisableBuffering()
+	_, err = io.ReadFull(br, make([]byte, 4))
+	require.NoError(t, err)
+
+	_, err = br.Seek(0, io.SeekStart)
+	require.NoError(t, err)
+	got := make([]byte, 8)
+	n, err := br.Read(got)
+	require.NoError(t, err)
+	assert.Equal(t, "head", string(got[:n]), "a read stops at the end of the retained data")
+	_, err = br.Read(got)
+	assert.ErrorIs(t, err, ErrNotRetained, "reading on into data that was not kept must fail, not skip it")
+}
```

**File**: `pkg/sources/stdin/README.md` (modified, +5/-5)
```diff
@@ -61,9 +61,9 @@ Results from this source do not include a file name, line number, or link. The s
 
 ### Time Limit
 
-The time limit set with `--archive-timeout` is 60 seconds by default. It is applied to the whole time TruffleHog spends processing the piped input, not only to unpacking archives. If your input takes longer than that to read and process, raise it with `--archive-timeout`.
+The time limit set with `--archive-timeout` is 60 seconds by default. It only applies when the piped input is an archive. Plain input has no time limit and is scanned until it ends, so streams like `docker logs -f` or `tail -f` are scanned for as long as they run.
 
-When the limit is hit, input not scanned by then is dropped, and the scan reports the error `stdin input was not fully scanned: it took longer than the --archive-timeout limit`. Like other scan errors, it only makes TruffleHog exit with a non-zero code when `--fail-on-scan-errors` is set. This matters for streams that never end on their own, like `docker logs -f` or `tail -f`.
+When the limit is hit for an archive, contents not scanned by then are dropped, and the scan reports the error `stdin archive was not fully scanned: it took longer than the --archive-timeout limit`. Like other scan errors, it only makes TruffleHog exit with a non-zero code when `--fail-on-scan-errors` is set.
 
 ## Usage Examples
 
@@ -99,7 +99,7 @@ With debug on for this source, the scan logs:
 - `V(1)`: `Stdin source initialized` with whether verification is on, and `Finished scanning stdin` with `bytes_read` and its `duration`. A `bytes_read` of 0 means nothing was piped in.
 - `V(5)`: `empty reader, skipping file` when the input is empty, and `skipping archive file` when an archive is piped in with `--force-skip-archives`.
 
-A failure to read or process the input, including hitting the `--archive-timeout` limit, is reported as a scan error in `encountered errors during scan`.
+A failure to read or process the input, including hitting the `--archive-timeout` limit on a piped archive, is reported as a scan error in `encountered errors during scan`.
 
 ## Troubleshooting
 
@@ -120,5 +120,5 @@ A failure to read or process the input, including hitting the `--archive-timeout
 
 ---
 
-**Issue**: `stdin input was not fully scanned: it took longer than the --archive-timeout limit`
-**Solution**: The input was still being read when the time limit ran out. It defaults to 60 seconds and can be raised with `--archive-timeout`.
+**Issue**: `stdin archive was not fully scanned: it took longer than the --archive-timeout limit`
+**Solution**: The piped archive was still being unpacked when the time limit ran out. It defaults to 60 seconds and can be raised with `--archive-timeout`.
```

**File**: `pkg/sources/stdin/stdin.go` (modified, +4/-4)
```diff
@@ -81,12 +81,12 @@ func (s *Source) Chunks(ctx context.Context, chunksChan chan *sources.Chunk, _ .
 
 	ctx.Logger().Info("scanning stdin for secrets")
 	start := time.Now()
-	err := handlers.HandleFile(ctx, stdin, chunkSkel, sources.ChanReporter{Ch: chunksChan})
+	err := handlers.HandleFile(ctx, stdin, chunkSkel, sources.ChanReporter{Ch: chunksChan}, handlers.WithArchiveOnlyTimeout())
 	ctx.Logger().V(1).Info("Finished scanning stdin", "bytes_read", stdin.n, "duration", time.Since(start))
-	// HandleFile bounds the whole input by --archive-timeout. A deadline while the scan
-	// itself is still running means that limit was hit, so say how to raise it.
+	// --archive-timeout bounds piped archives. A deadline while the scan itself is
+	// still running means that limit was hit, so say how to raise it.
 	if errors.Is(err, stdctx.DeadlineExceeded) && ctx.Err() == nil {
-		return fmt.Errorf("stdin input was not fully scanned: it took longer than the --archive-timeout limit "+
+		return fmt.Errorf("stdin archive was not fully scanned: it took longer than the --archive-timeout limit "+
 			"(default 60s), raise it with --archive-timeout: %w", err)
 	}
 	return err
```

**File**: `pkg/sources/stdin/stdin_test.go` (modified, +30/-12)
```diff
@@ -1,7 +1,6 @@
 package stdin
 
 import (
-	stdctx "context"
 	"os"
 	"strings"
 	"testing"
@@ -101,26 +100,45 @@ func TestSource_ChunkUnitReportsReadError(t *testing.T) {
 	assert.Len(t, reporter.errs, 1)
 }
 
-// Input that is still open when --archive-timeout runs out is reported with a hint
-// about the flag.
-func TestSource_ChunkUnitReportsArchiveTimeout(t *testing.T) {
+// Plain input that stays open past --archive-timeout is still scanned until it ends.
+func TestSource_PlainInputIgnoresArchiveTimeout(t *testing.T) {
+	const testSecret = "stdinlatesecretafterthetimeout"
 	handlers.SetArchiveMaxTimeout(100 * time.Millisecond)
 	t.Cleanup(func() { handlers.SetArchiveMaxTimeout(60 * time.Second) })
 
 	r, w, err := os.Pipe()
 	require.NoError(t, err)
-	t.Cleanup(func() { _ = w.Close(); _ = r.Close() })
-	// Enough data for the type check, then the pipe stays open like a stream.
-	_, err = w.WriteString(strings.Repeat("line of log output\n", 1000))
-	require.NoError(t, err)
+	t.Cleanup(func() { _ = r.Close() })
+	go func() {
+		// Enough data for the type check, then the pipe stays open like a stream.
+		_, _ = w.WriteString(strings.Repeat("line of log output\n", 1000))
+		time.Sleep(300 * time.Millisecond)
+		_, _ = w.WriteString("token = " + testSecret + "\n")
+		_ = w.Close()
+	}()
 	setStdin(t, r)
 
 	ctx := context.Background()
 	s := new(Source)
 	require.NoError(t, s.Init(ctx, "test source", 1, 1, false, nil, 1))
-	reporter := &errReporter{}
+	reporter := &dataReporter{}
 	require.NoError(t, s.ChunkUnit(ctx, sources.CommonSourceUnit{ID: "<stdin>"}, reporter))
-	require.Len(t, reporter.errs, 1)
-	assert.ErrorIs(t, reporter.errs[0], stdctx.DeadlineExceeded)
-	assert.Contains(t, reporter.errs[0].Error(), "--archive-timeout")
+	assert.Empty(t, reporter.errs)
+	assert.Contains(t, reporter.data.String(), testSecret)
+}
+
+// dataReporter records chunk data and errors.
+type dataReporter struct {
+	data strings.Builder
+	errs []error
+}
+
+func (r *dataReporter) ChunkOk(_ context.Context, c sources.Chunk) error {
+	r.data.Write(c.Data)
+	return nil
+}
+
+func (r *dataReporter) ChunkErr(_ context.Context, err error) error {
+	r.errs = append(r.errs, err)
+	return nil
 }
```

#### Recent Merged Pull Requests:
- **PR #5681** (closed): Add a Terraform Cloud source for scanning workspace state (@joebarbere)
- **PR #5678** (2026-12-10): Apply --archive-timeout to stdin only when the input is an archive (@jordanTunstill)
- **PR #5673** (2026-12-10): Keep Datadog analysis going when a permission probe gets an unexpected status (@kashifkhan0771)
- **PR #5672** (2026-12-09): clarifying how --fail and --fail-on-scan-errors interact in docs (@jordanTunstill)
- **PR #5671** (2026-12-07): Update module github.com/google/go-containerregistry to v0.22.1 (@renovate[bot])
- **PR #5670** (2026-12-07): Update alpine Docker tag to v3.25 (@renovate[bot])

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

## X. Apply --archive-timeout to stdin only when the input is an archive

**RULE**:
When implementing operations in `pkg/handlers/handlers.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trufflesecurity/trufflehog. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `068c0746`: Apply --archive-timeout to stdin only when the input is an archive. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/handlers/handlers.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
type fileHandlingConfig struct{ skipArchives, archiveOnlyTimeout bool }
// WithArchiveOnlyTimeout applies the archive timeout only to archive input, so
// plain input that never ends, like a piped log stream, is read until it ends.
// Plain input is also not buffered after its type is detected.
func WithArchiveOnlyTimeout() func(*fileHandlingConfig) {
	return func(c *fileHandlingConfig) { c.archiveOnlyTimeout = true }
}

	handler := selectHandler(mimeT, rdr.isGenericArchive)

	processingCtx, cancel := ctx, context.CancelFunc(func() {})
	if _, plain := handler.(*defaultHandler); plain && config.archiveOnlyTimeout {
		rdr.DisableBuffering()
	} else {
		processingCtx, cancel = logContext.WithTimeout(ctx, maxTimeout)
	}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
type fileHandlingConfig struct{ skipArchives bool }
	processingCtx, cancel := logContext.WithTimeout(ctx, maxTimeout)
	handler := selectHandler(mimeT, rdr.isGenericArchive)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `068c0746` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
