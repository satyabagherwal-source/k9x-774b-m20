# Domain G — Architecture Intelligence: Architecture Intelligence: trufflesecurity-trufflehog-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trufflesecurity-trufflehog-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T13:35:06.011Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-trufflesecurity-trufflehog-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trufflesecurity-trufflehog-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T13:35:06.011Z`  
> **Learning ID**: `LEARN-EVO-trufflesecurity-trufflehog-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trufflesecurity-trufflehog-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/trufflesecurity-trufflehog-learnings.md`  
> **Source**: github ([https://github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog))  
> **Source Version**: `a6483ef0`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T13:34:51.053Z  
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
> **Harvest Timestamp**: 2026-12-08T13:34:51.046Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trufflesecurity/trufflehog`
- **Description**: Find, verify, and analyze leaked credentials
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 29926 stars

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

### Incident Patch 1: `29cdc3d5` (2026-12-08)
**Commit Message**: fix(common): remove every copy of an item without panicking (#5543)

**File**: `pkg/common/utils.go` (modified, +4/-2)
```diff
@@ -19,8 +19,10 @@ func AddStringSliceItem(item string, slice *[]string) {
 }
 
 func RemoveStringSliceItem(item string, slice *[]string) {
-	for i, listItem := range *slice {
-		if item == listItem {
+	// Walk backwards so the element swapped in from the end has already been
+	// checked and the index never passes the shrinking length.
+	for i := len(*slice) - 1; i >= 0; i-- {
+		if item == (*slice)[i] {
 			(*slice)[i] = (*slice)[len(*slice)-1]
 			*slice = (*slice)[:len(*slice)-1]
 		}
```

**File**: `pkg/common/utils_test.go` (modified, +10/-0)
```diff
@@ -65,6 +65,16 @@ func TestRemoveItem(t *testing.T) {
 			Modifier: []string{"d"},
 			Expected: []string{"a", "b", "c"},
 		},
+		"repeatedItem": {
+			Slice:    []string{"a", "b", "a"},
+			Modifier: []string{"a"},
+			Expected: []string{"b"},
+		},
+		"repeatedItemOnly": {
+			Slice:    []string{"a", "a"},
+			Modifier: []string{"a"},
+			Expected: []string{},
+		},
 	}
 
 	for name, test := range tests {
```

---

### Incident Patch 2: `a6483ef0` (2026-12-08)
**Commit Message**: feat: add loops detector (#5640)

* feat: add loops detector

* refactor: remove the test-only endpoint from the loops detector

**File**: `main.go` (modified, +1/-0)
```diff
@@ -606,6 +606,7 @@ func run(state overseer.State, logSync func() error) {
 	feature.ServalDetectorEnabled.Store(true)
 	feature.BasetenDetectorEnabled.Store(true)
 	feature.GitBookDetectorEnabled.Store(true)
+	feature.LoopsDetectorEnabled.Store(true)
 
 	conf := &config.Config{}
 	if *configFilename != "" {
```

**File**: `pkg/detectors/loops/loops.go` (added, +148/-0)
```diff
@@ -0,0 +1,148 @@
+package loops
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
+}
+
+// Ensure the Scanner satisfies the interface at compile time.
+var _ detectors.Detector = (*Scanner)(nil)
+
+const (
+	verifyURL                = "https://app.loops.so/api/v1/api-key"
+	apiAccessDisabledMessage = "API access disabled"
+)
+
+var (
+	defaultClient = common.SaneHttpClient()
+
+	// API keys are loops_ak_<48 base62 random>_<6 base62 CRC32 checksum>.
+	keyPat = regexp.MustCompile(`\b((loops_ak_[0-9A-Za-z]{48})_([0-9A-Za-z]{6}))\b`)
+)
+
+const base62Alphabet = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
+
+// Keywords are used for efficiently pre-filtering chunks.
+// Use identifiers in the secret preferably, or the provider name.
+func (s Scanner) Keywords() []string {
+	return []string{"loops_ak_"}
+}
+
+// FromData will find and optionally verify Loops API keys in a given set of bytes.
+func (s Scanner) FromData(ctx context.Context, verify bool, data []byte) (results []detectors.Result, err error) {
+	dataStr := string(data)
+
+	keys := make(map[string]struct{})
+	for _, match := range keyPat.FindAllStringSubmatch(dataStr, -1) {
+		// A failed checksum means the match is not a Loops-issued key.
+		if keyChecksum(match[2]) != match[3] {
+			continue
+		}
+		keys[match[1]] = struct{}{}
+	}
+
+	for key := range keys {
+		r := detectors.Result{
+			DetectorType: detector_typepb.DetectorType_Loops,
+			Raw:          []byte(key),
+			SecretParts:  map[string]string{"key": key},
+		}
+
+		if verify {
+			client := cmp.Or(s.client, defaultClient)
+			isVerified, vErr := verifyKey(ctx, client, key)
+			r.Verified = isVerified
+			r.SetVerificationError(vErr, key)
+		}
+
+		results = append(results, r)
+	}
+
+	return results, nil
+}
+
+// keyChecksum mirrors the Loops issuer: CRC32 (IEEE) of the text before the
+// last underscore, written big-endian as six base62 digits.
+func keyChecksum(text string) string {
+	sum := crc32.ChecksumIEEE([]byte(text))
+	out := make([]byte, 6)
+	for i := len(out) - 1; i >= 0; i-- {
+		out[i] = base62Alphabet[sum%62]
+		sum /= 62
+	}
+	return string(out)
+}
+
+// verifyKey calls the endpoint that tests an API key.
+//
+// The error is non-nil only when verification is indeterminate. Loops
+// answers 401 for an invalid key and 403 with the message "API access
+// disabled" for a key of a team that cannot use the API. A 403 with a
+// different body does not come from the Loops API.
+func verifyKey(ctx context.Context, client *http.Client, key string) (bool, error) {
+	req, err := http.NewRequestWithContext(ctx, http.MethodGet, verifyURL, nil)
+	if err != nil {
+		return false, err
+	}
+	req.Header.Set("Authorization", "Bearer "+key)
+	req.Header.Set("Accept", "application/json")
+
+	res, err := client.Do(req)
+	if err != nil {
+		return false, err
+	}
+	defer func() {
+		_, _ = io.Copy(io.Discard, res.Body)
+		_ = res.Body.Close()
+	}()
+
+	switch res.StatusCode {
+	case http.StatusOK:
+		return true, nil
+	case http.StatusUnauthorized:
+		return false, nil
+	case http.StatusForbidden:
+		var body struct {
+			Message string `json:"message"`
+		}
+		if err := json.NewDecoder(res.Body).Decode(&body); err != nil {
+			return false, fmt.Errorf("failed to decode 403 response body: %w", err)
+		}
+		if body.Message == apiAccessDisabledMessage {
+			return false, nil
+		}
+		return false, fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
+	default:
+		return false, fmt.Errorf("unexpected HTTP response status %d", res.StatusCode)
+	}
+}
+
+// IsFalsePositive keeps the default placeholder checks but skips the English
+// word check: Loops keys have a fixed prefix and length, and their random
+// characters often contain a short word by chance.
+func (s Scanner) IsFalsePositive(result detectors.Result) (bool, string) {
+	return detectors.IsKnownFalsePositive(string(result.Raw), detectors.DefaultFalsePositives, false)
+}
+
+func (s Scanner) Type() detector_typepb.DetectorType {
+	return detector_typepb.DetectorType_Loops
+}
+
+func (s Scanner) Description() string {
+	return "Loops is an email platform for marketing and transactional email. Loops API keys can be used to send email and to read and change the contacts of a team."
+}
```

**File**: `pkg/detectors/loops/loops_integration_test.go` (added, +142/-0)
```diff
@@ -0,0 +1,142 @@
+//go:build detectors
+// +build detectors
+
+package loops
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
+func TestLoops_FromChunk(t *testing.T) {
+	ctx, cancel := context.WithTimeout(context.Background(), time.Second*5)
+	defer cancel()
+	testSecrets, err := common.GetSecret(ctx, "trufflehog-testing", "detectors5")
+	if err != nil {
+		t.Fatalf("could not get test secrets from GCP: %s", err)
+	}
+	secret := testSecrets.MustGetField(t, "LOOPS")
+	inactiveSecret := testSecrets.MustGetField(t, "LOOPS_INACTIVE")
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
+				data:   []byte(fmt.Sprintf("You can find a loops secret %s within", secret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_Loops,
+					Verified:     true,
+				},
+			},
+			wantErr:             false,
+			wantVerificationErr: false,
+		},
+		{
+			name: "found, unverified",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a loops secret %s within", inactiveSecret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_Loops,
+					Verified:     false,
+				},
+			},
+			wantErr:             false,
+			wantVerificationErr: false,
+		},
+		{
+			name: "not found",
+			s:    Scanner{},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte("You cannot find the secret within"),
+				verify: true,
+			},
+			want:                nil,
+			wantErr:             false,
+			wantVerificationErr: false,
+		},
+		{
+			name: "found, would be verified if not for timeout",
+			s:    Scanner{client: common.SaneHttpClientTimeOut(1 * time.Microsecond)},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a loops secret %s within", secret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_Loops,
+					Verified:     false,
+				},
+			},
+			wantErr:             false,
+			wantVerificationErr: true,
+		},
+		{
+			name: "found, verified but unexpected api surface",
+			s:    Scanner{client: common.ConstantResponseHttpClient(404, "")},
+			args: args{
+				ctx:    context.Background(),
+				data:   []byte(fmt.Sprintf("You can find a loops secret %s within", secret)),
+				verify: true,
+			},
+			want: []detectors.Result{
+				{
+					DetectorType: detector_typepb.DetectorType_Loops,
+					Verified:     false,
+				},
+			},
+			wantErr:             false,
+			wantVerificationErr: true,
+		},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			got, err := tt.s.FromData(tt.args.ctx, tt.args.verify, tt.args.data)
+			if (err != nil) != tt.wantErr {
+				t.Errorf("Scanner.FromData() error = %v, wantErr %v", err, tt.wantErr)
+				return
+			}
+			for i := range got {
+				if (got[i].VerificationError() != nil) != tt.wantVerificationErr {
+					t.Errorf("Scanner.FromData() verification error = %v, wantVerificationErr %v", got[i].VerificationError(), tt.wantVerificationErr)
+				}
+			}
+			opts := cmpopts.IgnoreFields(detectors.Result{}, "Raw", "RawV2", "ExtraData", "SecretParts", "verificationError")
+			if diff := cmp.Diff(got, tt.want, opts, cmpopts.IgnoreUnexported(detectors.Result{})); diff != "" {
+				t.Errorf("Scanner.FromData() %s diff: (-got +want)\n%s", tt.name, diff)
+			}
+		})
+	}
+}
```

**File**: `pkg/detectors/loops/loops_test.go` (added, +161/-0)
```diff
@@ -0,0 +1,161 @@
+package loops
+
+import (
+	"context"
+	"io"
+	"net/http"
+	"strings"
+	"testing"
+
+	"github.com/google/go-cmp/cmp"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/common"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/engine/ahocorasick"
+)
+
+// Synthetic keys in the exact shape Loops issues. Not real credentials.
+var (
+	apiKey  = "loops_ak_0123456789ABCDEFGHIJKLMNabcdefghijklmnOPQRSTUVWX_16euND"
+	apiKey2 = "loops_ak_9876543210ZYXWVUTSRQPONMzyxwvutsrqponmLKJIHGFEDC_0jXdSH"
+)
+
+func TestLoops_Pattern(t *testing.T) {
+	d := Scanner{}
+	ahoCorasickCore := ahocorasick.NewAhoCorasickCore([]detectors.Detector{d})
+
+	tests := []struct {
+		name  string
+		input string
+		want  map[string]struct{}
+	}{
+		{
+			name:  "API key",
+			input: `LOOPS_API_KEY=` + apiKey,
+			want:  map[string]struct{}{apiKey: {}},
+		},
+		{
+			name:  "keys separated by a single character",
+			input: apiKey + "," + apiKey2,
+			want: map[string]struct{}{
+				apiKey:  {},
+				apiKey2: {},
+			},
+		},
+		{
+			name:  "API key too long",
+			input: `LOOPS_API_KEY=` + apiKey + `X`,
+		},
+		{
+			name:  "API key too short",
+			input: `LOOPS_API_KEY=` + apiKey[:len(apiKey)-1],
+		},
+		{
+			name:  "API key with an incorrect checksum",
+			input: `LOOPS_API_KEY=` + apiKey[:len(apiKey)-6] + `a1B2c3`,
+		},
+		{
+			name:  "API key without the suffix",
+			input: `LOOPS_API_KEY=` + apiKey[:len(apiKey)-7],
+		},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			matchedDetectors := ahoCorasickCore.FindDetectorMatches([]byte(test.input))
+			if len(matchedDetectors) == 0 {
+				t.Fatalf("keywords '%v' not matched by: %s", d.Keywords(), test.input)
+			}
+
+			results, err := d.FromData(context.Background(), false, []byte(test.input))
+			if err != nil {
+				t.Fatalf("FromData: %v", err)
+			}
+
+			got := make(map[string]struct{}, len(results))
+			for _, r := range results {
+				if r.SecretParts["key"] != string(r.Raw) {
+					t.Errorf("SecretParts[key] = %q, want %q", r.SecretParts["key"], r.Raw)
+				}
+				got[string(r.Raw)] = struct{}{}
+			}
+			want := test.want
+			if want == nil {
+				want = map[string]struct{}{}
+			}
+			if diff := cmp.Diff(want, got); diff != "" {
+				t.Errorf("(-want +got)\n%s", diff)
+			}
+		})
+	}
+}
+
+func TestLoops_Verification(t *testing.T) {
+	tests := []struct {
+		name                string
+		status              int
+		body                string
+		wantVerified        bool
+		wantVerificationErr bool
+	}{
+		{name: "valid key", status: http.StatusOK, wantVerified: true},
+		{name: "invalid key", status: http.StatusUnauthorized},
+		{name: "API access disabled", status: http.StatusForbidden, body: `{"success":false,"message":"API access disabled"}`},
+		{name: "forbidden by a different service", status: http.StatusForbidden, body: `<html>Forbidden</html>`, wantVerificationErr: true},
+		{name: "forbidden with a different message", status: http.StatusForbidden, body: `{"message":"Forbidden"}`, wantVerificationErr: true},
+		{name: "unexpected response", status: http.StatusInternalServerError, wantVerificationErr: true},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			s := Scanner{client: &http.Client{Transport: common.FakeTransport{
+				CreateResponse: func(r *http.Request) (*http.Response, error) {
+					if r.Method != http.MethodGet || r.URL.String() != verifyURL {
+						t.Errorf("request = %s %s, want GET %s", r.Method, r.URL, verifyURL)
+					}
+					if got, want := r.Header.Get("Authorization"), "Bearer "+apiKey; got != want {
+						t.Errorf("Authorization = %q, want %q", got, want)
+					}
+					return &http.Response{
+						Request:    r,
+						StatusCode: test.status,
+						Body:       io.NopCloser(strings.NewReader(test.body)),
+					}, nil
+				},
+			}}}
+			results, err := s.FromData(context.Background(), true, []byte(apiKey))
+			if err != nil {
+				t.Fatalf("FromData: %v", err)
+			}
+			if len(results) != 1 {
+				t.Fatalf("got %d results, want 1", len(results))
+			}
+			if results[0].Verified != test.wantVerified {
+				t.Errorf("Verified = %v, want %v", results[0].Verified, test.wantVerified)
+			}
+			if gotErr := results[0].VerificationError() != nil; gotErr != test.wantVerificationErr {
+				t.Errorf("verification error = %v, wantVerificationErr %v", results[0].VerificationError(), test.wantVerificationErr)
+			}
+		})
+	}
+}
+
+func TestLoops_IsFalsePositive(t *testing.T) {
+	tests := []struct {
+		name  string
+		token string
+		want  bool
+	}{
+		{name: "random key containing a word", token: "loops_ak_q7Vh2HelloWz9Kp4Rm8Tn3Jx6Ld1Fy5Bc0Gs2Nq7Pv4Tk8Wm_36DcCe", want: false},
+		{name: "placeholder key", token: "loops_ak_exampleExampleExampleExampleExampleExample000000_4Yq32c", want: true},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			got, _ := Scanner{}.IsFalsePositive(detectors.Res
```

**File**: `pkg/engine/defaults/defaults.go` (modified, +4/-0)
```diff
@@ -466,6 +466,7 @@ import (
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/loginradius"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/logzio"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/lokalisetoken"
+	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/loops"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/loyverse"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/lunchmoney"
 	"github.com/trufflesecurity/trufflehog/v3/pkg/detectors/luno"
@@ -1393,6 +1394,7 @@ func buildDetectorList() []detectors.Detector {
 		&loginradius.Scanner{},
 		&logzio.Scanner{},
 		&lokalisetoken.Scanner{},
+		&loops.Scanner{},
 		&loyverse.Scanner{},
 		&lunchmoney.Scanner{},
 		&luno.Scanner{},
@@ -1938,6 +1940,8 @@ func buildDetectorList() []detectors.Detector {
 			return !feature.BasetenDetectorEnabled.Load()
 		case *gitbook.Scanner:
 			return !feature.GitBookDetectorEnabled.Load()
+		case *loops.Scanner:
+			return !feature.LoopsDetectorEnabled.Load()
 		default:
 			return false
 		}
```

**File**: `pkg/engine/defaults/defaults_test.go` (modified, +1/-0)
```diff
@@ -159,6 +159,7 @@ var excludedFromDefaultList = map[detector_typepb.DetectorType]struct{}{
 	detector_typepb.DetectorType_Serval:                    {},
 	detector_typepb.DetectorType_Baseten:                   {},
 	detector_typepb.DetectorType_GitBook:                   {},
+	detector_typepb.DetectorType_Loops:                     {},
 	detector_typepb.DetectorType_Composio:                  {},
 
 	// Reserved / special types.
```

**File**: `pkg/feature/feature.go` (modified, +1/-0)
```diff
@@ -62,6 +62,7 @@ var (
 	ServalDetectorEnabled                    atomic.Bool
 	BasetenDetectorEnabled                   atomic.Bool
 	GitBookDetectorEnabled                   atomic.Bool
+	LoopsDetectorEnabled                     atomic.Bool
 )
 
 type AtomicString struct {
```

**File**: `pkg/pb/detector_typepb/detector_type.pb.go` (modified, +10/-7)
```diff
@@ -1136,6 +1136,7 @@ const (
 	DetectorType_Serval                         DetectorType = 1078
 	DetectorType_Baseten                        DetectorType = 1079
 	DetectorType_GitBook                        DetectorType = 1080
+	DetectorType_Loops                          DetectorType = 1081
 )
 
 // Enum value maps for DetectorType.
@@ -2218,6 +2219,7 @@ var (
 		1078: "Serval",
 		1079: "Baseten",
 		1080: "GitBook",
+		1081: "Loops",
 	}
 	DetectorType_value = map[string]int32{
 		"Alibaba":                               0,
@@ -3297,6 +3299,7 @@ var (
 		"Serval":                            1078,
 		"Baseten":                           1079,
 		"GitBook":                           1080,
+		"Loops":                             1081,
 	}
 )
 
@@ -3332,7 +3335,7 @@ var File_detector_type_proto protoreflect.FileDescriptor
 var file_detector_type_proto_rawDesc = []byte{
 	0x0a, 0x13, 0x64, 0x65, 0x74, 0x65, 0x63, 0x74, 0x6f, 0x72, 0x5f, 0x74, 0x79, 0x70, 0x65, 0x2e,
 	0x70, 0x72, 0x6f, 0x74, 0x6f, 0x12, 0x0d, 0x64, 0x65, 0x74, 0x65, 0x63, 0x74, 0x6f, 0x72, 0x5f,
-	0x74, 0x79, 0x70, 0x65, 0x2a, 0xa0, 0x8d, 0x01, 0x0a, 0x0c, 0x44, 0x65, 0x74, 0x65, 0x63, 0x74,
+	0x74, 0x79, 0x70, 0x65, 0x2a, 0xac, 0x8d, 0x01, 0x0a, 0x0c, 0x44, 0x65, 0x74, 0x65, 0x63, 0x74,
 	0x6f, 0x72, 0x54, 0x79, 0x70, 0x65, 0x12, 0x0b, 0x0a, 0x07, 0x41, 0x6c, 0x69, 0x62, 0x61, 0x62,
 	0x61, 0x10, 0x00, 0x12, 0x08, 0x0a, 0x04, 0x41, 0x4d, 0x51, 0x50, 0x10, 0x01, 0x12, 0x07, 0x0a,
 	0x03, 0x41, 0x57, 0x53, 0x10, 0x02, 0x12, 0x09, 0x0a, 0x05, 0x41, 0x7a, 0x75, 0x72, 0x65, 0x10,
@@ -4462,12 +4465,12 @@ var file_detector_type_proto_rawDesc = []byte{
 	0x12, 0x0d, 0x0a, 0x08, 0x43, 0x6f, 0x6d, 0x70, 0x6f, 0x73, 0x69, 0x6f, 0x10, 0xb5, 0x08, 0x12,
 	0x0b, 0x0a, 0x06, 0x53, 0x65, 0x72, 0x76, 0x61, 0x6c, 0x10, 0xb6, 0x08, 0x12, 0x0c, 0x0a, 0x07,
 	0x42, 0x61, 0x73, 0x65, 0x74, 0x65, 0x6e, 0x10, 0xb7, 0x08, 0x12, 0x0c, 0x0a, 0x07, 0x47, 0x69,
-	0x74, 0x42, 0x6f, 0x6f, 0x6b, 0x10, 0xb8, 0x08, 0x42, 0x41, 0x5a, 0x3f, 0x67, 0x69, 0x74, 0x68,
-	0x75, 0x62, 0x2e, 0x63, 0x6f, 0x6d, 0x2f, 0x74, 0x72, 0x75, 0x66, 0x66, 0x6c, 0x65, 0x73, 0x65,
-	0x63, 0x75, 0x72, 0x69, 0x74, 0x79, 0x2f, 0x74, 0x72, 0x75, 0x66, 0x66, 0x6c, 0x65, 0x68, 0x6f,
-	0x67, 0x2f, 0x76, 0x33, 0x2f, 0x70, 0x6b, 0x67, 0x2f, 0x70, 0x62, 0x2f, 0x64, 0x65, 0x74, 0x65,
-	0x63, 0x74, 0x6f, 0x72, 0x5f, 0x74, 0x79, 0x70, 0x65, 0x70, 0x62, 0x62, 0x06, 0x70, 0x72, 0x6f,
-	0x74, 0x6f, 0x33,
+	0x74, 0x42, 0x6f, 0x6f, 0x6b, 0x10, 0xb8, 0x08, 0x12, 0x0a, 0x0a, 0x05, 0x4c, 0x6f, 0x6f, 0x70,
+	0x73, 0x10, 0xb9, 0x08, 0x42, 0x41, 0x5a, 0x3f, 0x67, 0x69, 0x74, 0x68, 0x75, 0x62, 0x2e, 0x63,
+	0x6f, 0x6d, 0x2f, 0x74, 0x72, 0x75, 0x66, 0x66, 0x6c, 0x65, 0x73, 0x65, 0x63, 0x75, 0x72, 0x69,
+	0x74, 0x79, 0x2f, 0x74, 0x72, 0x75, 0x66, 0x66, 0x6c, 0x65, 0x68, 0x6f, 0x67, 0x2f, 0x76, 0x33,
+	0x2f, 0x70, 0x6b, 0x67, 0x2f, 0x70, 0x62, 0x2f, 0x64, 0x65, 0x74, 0x65, 0x63, 0x74, 0x6f, 0x72,
+	0x5f, 0x74, 0x79, 0x70, 0x65, 0x70, 0x62, 0x62, 0x06, 0x70, 0x72, 0x6f, 0x74, 0x6f, 0x33,
 }
 
 var (
```

---

### Incident Patch 3: `a2c21ff6` (2026-12-08)
**Commit Message**: fix(giturl): preserve filename encoding through line updates (#5531)

**File**: `pkg/giturl/giturl.go` (modified, +12/-8)
```diff
@@ -134,11 +134,8 @@ func NormalizeOrgRepoURL(provider provider, repoURL string) (string, error) {
 // Supports GitHub, GitLab, Bitbucket, and Azure Repos.
 // If the provider supports hyperlinks to specific lines, the line number will be included.
 func GenerateLink(repo, commit, file string, line int64) string {
-	// Some paths contain '%' which breaks |url.Parse| if not encoded.
-	// https://developer.mozilla.org/en-US/docs/Glossary/Percent-encoding
-	file = strings.ReplaceAll(file, "%", "%25")
-	file = strings.ReplaceAll(file, "[", "%5B")
-	file = strings.ReplaceAll(file, "]", "%5D")
+	// Escape filenames as paths, preserving directory separators.
+	file = (&url.URL{Path: file}).EscapedPath()
 
 	switch determineProvider(repo) {
 	case providerBitbucket:
@@ -212,14 +209,21 @@ func GenerateLink(repo, commit, file string, line int64) string {
 }
 
 var (
-	linePattern        = regexp.MustCompile(`L\d+`)
-	bbCloudLinePattern = regexp.MustCompile(`lines-\d+(:\d+)?`)
+	percentEscapePattern = regexp.MustCompile(`%(?:[0-9a-fA-F]{2})?`)
+	linePattern          = regexp.MustCompile(`L\d+`)
+	bbCloudLinePattern   = regexp.MustCompile(`lines-\d+(:\d+)?`)
 )
 
 // UpdateLinkLineNumber updates the line number in a repository link.
 // Used post-link generation to refine reported issue locations within large scanned blocks.
 func UpdateLinkLineNumber(ctx context.Context, link string, newLine int64) string {
-	link = strings.ReplaceAll(link, "%", "%25")
+	// Preserve existing escapes from GenerateLink, while accepting bare percent signs.
+	link = percentEscapePattern.ReplaceAllStringFunc(link, func(match string) string {
+		if match == "%" {
+			return "%25"
+		}
+		return match
+	})
 	link = strings.ReplaceAll(link, "[", "%5B")
 	link = strings.ReplaceAll(link, "]", "%5D")
 	parsedURL, err := url.Parse(link)
```

**File**: `pkg/giturl/giturl_encoding_test.go` (added, +75/-0)
```diff
@@ -0,0 +1,75 @@
+package giturl
+
+import (
+	"testing"
+
+	"github.com/trufflesecurity/trufflehog/v3/pkg/context"
+)
+
+// TestGenerateLinkEncodingSurvivesLineUpdates exercises the finding link pipeline.
+func TestGenerateLinkEncodingSurvivesLineUpdates(t *testing.T) {
+	t.Parallel()
+	files := []struct {
+		name, file, escaped string
+	}{
+		{"carriage return", "\rexit", "%0Dexit"},
+		{"newline", "dir/line\nbreak.txt", "dir/line%0Abreak.txt"},
+		{"tab", "dir/tab\tname.txt", "dir/tab%09name.txt"},
+		{"delete", "dir/delete\x7f.txt", "dir/delete%7F.txt"},
+		{"literal escape", "dir/%0Dexit", "dir/%250Dexit"},
+		{"brackets and percent", "dir/[100%]/file.txt", "dir/%5B100%25%5D/file.txt"},
+		{"reserved characters", "dir/file #1?.txt", "dir/file%20%231%3F.txt"},
+	}
+	providers := []struct {
+		name, repo, prefix, fragment string
+	}{
+		{"github", "https://github.com/org/repo.git", "https://github.com/org/repo/blob/abc123/", "L"},
+		{"gitlab", "https://gitlab.com/org/repo.git", "https://gitlab.com/org/repo/blob/abc123/", "L"},
+		{"bitbucket", "https://bitbucket.org/org/repo.git", "https://bitbucket.org/org/repo/src/abc123/", "lines-"},
+		{"on-prem", "https://git.example.com/org/repo.git", "https://git.example.com/org/repo/blob/abc123/", "L"},
+	}
+	for _, provider := range providers {
+		for _, file := range files {
+			t.Run(provider.name+"/"+file.name, func(t *testing.T) {
+				link := GenerateLink(provider.repo, "abc123", file.file, 1)
+				want := provider.prefix + file.escaped + "#" + provider.fragment + "1"
+				if link != want {
+					t.Fatalf("GenerateLink() = %q, want %q", link, want)
+				}
+				if got := UpdateLinkLineNumber(context.Background(), link, 0); got != want {
+					t.Fatalf("zero-line update = %q, want unchanged %q", got, want)
+				}
+				link = UpdateLinkLineNumber(context.Background(), link, 7)
+				want = provider.prefix + file.escaped + "#" + provider.fragment + "7"
+				if link != want {
+					t.Fatalf("line update = %q, want %q", link, want)
+				}
+				if got := UpdateLinkLineNumber(context.Background(), link, 7); got != want {
+					t.Fatalf("repeated line update = %q, want %q", got, want)
+				}
+			})
+		}
+	}
+}
+
+// TestUpdateLinkLineNumberPreservesEscapes covers valid and malformed percent escapes.
+func TestUpdateLinkLineNumberPreservesEscapes(t *testing.T) {
+	t.Parallel()
+	tests := []struct{ file, want string }{
+		{"%0Dexit", "%0Dexit"},
+		{"%0dexit", "%0dexit"},
+		{"%250Dexit", "%250Dexit"},
+		{"%0D/100%/file", "%0D/100%25/file"},
+		{"file%2", "file%252"},
+		{"file%zz", "file%25zz"},
+	}
+	for _, tt := range tests {
+		t.Run(tt.file, func(t *testing.T) {
+			prefix := "https://github.com/org/repo/blob/abc123/"
+			got := UpdateLinkLineNumber(context.Background(), prefix+tt.file+"#L1", 7)
+			if want := prefix + tt.want + "#L7"; got != want {
+				t.Errorf("UpdateLinkLineNumber() = %q, want %q", got, want)
+			}
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #5671** (2026-12-07): Update module github.com/google/go-containerregistry to v0.22.1 (@renovate[bot])
- **PR #5670** (2026-12-07): Update alpine Docker tag to v3.25 (@renovate[bot])
- **PR #5669** (2026-12-07): Update module github.com/go-git/go-git/v5 to v5.19.4 (@renovate[bot])
- **PR #5668** (2026-12-07): Update module github.com/charmbracelet/lipgloss to v1.1.1 (@renovate[bot])
- **PR #5667** (2026-12-07): Update module github.com/charmbracelet/bubbletea to v1.3.11 (@renovate[bot])
- **PR #5666** (2026-12-07): Update module github.com/aws/smithy-go to v1.28.13 (@renovate[bot])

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

## X. common): remove every copy of an item without panicking

**RULE**:
When implementing operations in `pkg/common/utils.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trufflesecurity/trufflehog. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `29cdc3d5`: common): remove every copy of an item without panicking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/common/utils.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// Walk backwards so the element swapped in from the end has already been
	// checked and the index never passes the shrinking length.
	for i := len(*slice) - 1; i >= 0; i-- {
		if item == (*slice)[i] {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	for i, listItem := range *slice {
		if item == listItem {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `29cdc3d5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
