# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: dnscontrol-dnscontrol-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "dnscontrol-dnscontrol-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T15:01:06.185Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dnscontrol-dnscontrol-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dnscontrol-dnscontrol-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T15:01:06.185Z`  
> **Learning ID**: `LEARN-EVO-dnscontrol-dnscontrol-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dnscontrol-dnscontrol-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/dnscontrol-dnscontrol-learnings.md`  
> **Source**: github ([https://github.com/DNSControl/dnscontrol](https://github.com/DNSControl/dnscontrol))  
> **Source Version**: `4ae6a72a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T15:00:13.264Z  
> **Learning ID**: `learn-github-dnscontrol-dnscontrol`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): DNSControl/dnscontrol

> **Canonical Artifact**: `07_PROJECT_LEARNING/dnscontrol-dnscontrol-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/DNSControl/dnscontrol](https://github.com/DNSControl/dnscontrol))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T15:00:13.259Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `DNSControl/dnscontrol`
- **Description**: Infrastructure as code for DNS!
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 4043 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `commands/init_render.go`
```
package commands

import (
	"bytes"
	"encoding/json"
	"fmt"
	"maps"
	"strings"

	"github.com/DNSControl/dnscontrol/v5/models"
)

// InitCredsEntry represents a single provider entry ready to be written
// into creds.json.
type InitCredsEntry struct {
	// Name is the top level key inside creds.json (for example
	// "cloudflare").
	Name string
	// TypeName is the provider TYPE (for example "CLOUDFLAREAPI").
	TypeName string
	// Fields holds all non TYPE values for this entry.
	Fields map[string]string
}

// renderCredsJSON serialises the provided entries to creds.json bytes,
// merging them on top of the provided existing map. Output uses Go's
// encoding/json so the format matches the rest of the project.
func renderCredsJSON(existing map[string]map[string]string, entries []InitCredsEntry) ([]byte, error) {
	merged := map[string]map[string]string{}
	for outerKey, innerMap := range existing {
		copyOfInner := map[string]string{}
		maps.Copy(copyOfInner, innerMap)
		merged[outerKey] = copyOfInner
	}
	for _, entry := range entries {
		inner := map[string]string{"TYPE": entry.TypeName}
		maps.Copy(inner, entry.Fields)
		merged[entry.Name] = inner
	}
	output, err := json.MarshalIndent(merged, "", "  ")
	if err != nil {
		return nil, err
	}
	return append(output, '\n'), nil
}

// InitDnsconfigChoice describes the providers chosen during `dnscontrol
// init` for the starter dnsconfig.js output.
type InitDnsconfigChoice struct {
	// RegistrarName is the creds.json entry key for the registrar.
	RegistrarName string
	// DNSName is the creds.json entry key for the DNS provider.
	DNSName string
	// Domains lists the domain names to include in the starter.
	Domains []string
	// DomainRecords maps domain names to their imported DNS records.
	// Domains with an entry here get real records instead of the
	// placeholder A("@", "1.2.3.4").
	DomainRecords map[string]DomainImport
}

// DomainImport holds the imported record lines and optional DefaultTTL
// for a single domain.
type DomainImport struct {
	DefaultTTL uint32
	Records    []string
}

// renderDnsconfigJS produces a minimal dnsconfig.js body for the provided
// choice. It matches the style of
// documentation/assets/getting-started/dnsconfig.js.
func renderDnsconfigJS(choice InitDnsconfigChoice) []byte {
	var buf bytes.Buffer
	buf.WriteString("/*\n")
	buf.WriteString("   dnsconfig.js: dnscontrol configuration generated by `dnscontrol init`.\n")
	buf.WriteString("*/\n\n")
	regName := choice.RegistrarName
	if regName == "" {
		regName = "none"
	}
	registrar := "REGISTRAR()"
	if regName != "none" {
		registrar = fmt.Sprintf("REGISTRAR(%q)", regName)
	}
	dnsName := choice.DNSName
	buf.WriteString("// Domains:\n\n")
	domains := choice.Domains
	if len(domains) == 0 {
		domains = []string{"example.com"}
	}
	for _, domain := range domains {
		if dnsName != "" {
			fmt.Fprintf(&buf, "D(%q, %s, SERVICE(%q),\n", domain, registrar, dnsName)
		} else {
			fmt.Fprintf(&buf, "D(%q, %s,\n", domain, registrar)
		}
		if imp, ok := choice.DomainRecords[domain]; ok && len(imp.Records) > 0 {
			if imp.DefaultTTL != 0 && imp.DefaultTTL != models.DefaultTTL {
				fmt.Fprintf(&buf, "    DefaultTTL(%d),\n", imp.DefaultTTL)
			}
			for _, line := range imp.Records {
				fmt.Fprintf(&buf, "    %s,\n", line)
			}
		} else {
			buf.WriteString("    A(\"@\", \"1.2.3.4\")\n")
		}
		buf.WriteString(");\n\n")
	}
	return buf.Bytes()
}

// defaultEntryName returns a sensible default creds.json entry key for the
// given provider type. "CLOUDFLAREAPI" -> "cloudflareapi_primary".
func defaultEntryName(providerType string) string {
	return strings.ToLower(providerType) + "_primary"
}

```

### Core Architecture Module: `pkg/nameutil/nameutil.go`
```
package nameutil

import (
	dnsutilv2 "codeberg.org/miekg/dns/dnsutil"
)

// ToFqdnWithDot converts a shortname to a FQDN+".".
// ToFqdnWithDot("foo", "bar.com")       = "foo.bar.com."   // Typical use.
// ToFqdnWithDot("@", "bar.com")         = "bar.com."       // Apex returns the apex.
// ToFqdnWithDot("", "bar.com")          = "bar.com."       // Apex returns the apex.
// ToFqdnWithDot("foo.com."," "bar.com") = "foo.com."       // FQDNs are unmodified.
// ToFqdnWithDot("foo", "bar.com.")      = "foo.bar.com."   // If origin ends with a ".", DTRT.
// Similar to DomainConfig.ToFqdnWithDot() but it takes origin from dc.Name.
func ToFqdnWithDot(s, origin string) string {
	if s == "" || s == "@" {
		return dnsutilv2.Join(origin, ".")
	}
	if dnsutilv2.IsFqdn(s) {
		return s
	}
	return dnsutilv2.Join(s, origin)
}

// ToFqdnNoDot is the same as ToFqdnWithDot but the result does not include a trailing ".".
// Similar to DomainConfig.ToFqdnNoDot() but it takes origin from dc.Name.
func ToFqdnNoDot(s, origin string) string {
	t := ToFqdnWithDot(s, origin)
	return t[0 : len(t)-1]
}

// ToShort trims origin from name. If name is not below origin, name is returned unchanged.
// If the name was shortened, it does not end with a ".". If the name was untouched, it ends with a ".".
// Calling ToShort on a string that is already a shortname is unsupported. Names that do not end with "." are assumed to be FQDNs without a trailing ".".
// Similar to DomainConfig.ToShort() but you can specify the origin.
func ToShort(name, origin string) string {
	if name == "" || name == "@" {
		return "@"
	}

	// if !dnsutilv2.IsFqdn(name) {
	// 	//return name
	// 	name = name + "."
	// }

	origin = dnsutilv2.Fqdn(origin)
	name = dnsutilv2.Fqdn(name)
	canonicalName := dnsutilv2.Canonical(name)
	canonicalOrigin := dnsutilv2.Canonical(origin)
	if canonicalName == canonicalOrigin {
		return "@"
	}
	if dnsutilv2.IsBelow(canonicalOrigin, canonicalName) {
		return dnsutilv2.Trim(name, origin)
	}

	return name
}

```

### Core Architecture Module: `pkg/privatetypes/rdata/rdata_cf_worker_route.go`
```
package privatetypesrdata

// Code generated by "go run types_generate.go"; DO NOT EDIT.

import (
	"fmt"
	"strings"

	dnsv2 "codeberg.org/miekg/dns"
	"github.com/DNSControl/dnscontrol/v5/pkg/mustbe"
	"github.com/DNSControl/dnscontrol/v5/pkg/nrc"
	"github.com/DNSControl/dnscontrol/v5/pkg/txtutil"
)

type CFWORKERROUTE struct {
	When string
	Then string
}

func (rd CFWORKERROUTE) Len() int {
	return len(rd.String())
}

func (rd CFWORKERROUTE) String() string {
	parts := make([]string, 0, 2)
	parts = append(parts, txtutil.ZoneifyString(rd.When))
	parts = append(parts, txtutil.ZoneifyString(rd.Then))
	return strings.Join(parts, " ")
}

func MakeCFWORKERROUTE(origin string, _ map[string]string, _ nrc.Flags, args ...any) (dnsv2.RDATA, error) {
	mustbe.ValidArgs(args)
	if len(args) != 2 {
		return nil, fmt.Errorf("CF_WORKER_ROUTE expects 2 arguments, got %d: %+v", len(args), args)
	}
	return CFWORKERROUTE{
		When: mustbe.RawString(args[0]),
		Then: mustbe.RawString(args[1]),
	}, nil
}

// Code generated by "go run types_generate.go"; DO NOT EDIT.

```

### Core Architecture Module: `pkg/privatetypes/t_cf_worker_route.go`
```
package privatetypes

// Code generated by "go run types_generate.go"; DO NOT EDIT.

import (
	"fmt"
	"strconv"

	dnsv2 "codeberg.org/miekg/dns"
	dnsutilv2 "codeberg.org/miekg/dns/dnsutil"
	"github.com/DNSControl/dnscontrol/v5/pkg/mustbe"
	privatetypesrdata "github.com/DNSControl/dnscontrol/v5/pkg/privatetypes/rdata"
)

// CF_WORKER_ROUTE

func init() {
	Register(TypeCFWORKERROUTE, "CF_WORKER_ROUTE", func() dnsv2.RR { return new(CFWORKERROUTE) }, privatetypesrdata.MakeCFWORKERROUTE)
}

const TypeCFWORKERROUTE = uint16(65288)

type CFWORKERROUTE struct {
	Hdr dnsv2.Header

	privatetypesrdata.CFWORKERROUTE
	// When                 string
	// Then                 string
}

// Typer interface.

func (rr *CFWORKERROUTE) Type() uint16 { return TypeCFWORKERROUTE }

// RR interface.

func (rr *CFWORKERROUTE) Header() *dnsv2.Header { return &rr.Hdr }
func (rr *CFWORKERROUTE) Len() int {
	return rr.Hdr.Len() + rr.Data().Len()
}
func (rr *CFWORKERROUTE) Data() dnsv2.RDATA {
	return privatetypesrdata.CFWORKERROUTE{When: rr.When, Then: rr.Then}
}
func (rr *CFWORKERROUTE) Clone() dnsv2.RR {
	return &CFWORKERROUTE{
		Hdr:  rr.Hdr,
		When: rr.When,
		Then: rr.Then}
}
func (rr *CFWORKERROUTE) String() string {
	return (rr.Header().Name + "\t" +
		strconv.FormatInt(int64(rr.Header().TTL), 10) + "\t" +
		dnsutilv2.ClassToString(rr.Header().Class) + "\tCF_WORKER_ROUTE\t" + rr.Data().String())
}

// Parse makes an RDATA for this type using the tokens from dnsv2's parser.
func (rr *CFWORKERROUTE) Parse(tokens []string, s string) error {
	args := TokensToArgs(tokens)
	if len(args) != 2 {
		return fmt.Errorf("CF_WORKER_ROUTE requires exactly 2 arguments, got %d: %v", len(args), args)
	}
	rr.When = mustbe.RawString(args[0])
	rr.Then = mustbe.RawString(args[1])
	return nil
}

// Code generated by "go run types_generate.go"; DO NOT EDIT.

```

### Core Architecture Module: `pkg/soautil/soautil.go`
```
package soautil

import "strings"

// RFC5322MailToBind converts a user@host email address to BIND format.
func RFC5322MailToBind(rfc5322Mail string) string {
	res := strings.SplitN(rfc5322Mail, "@", 2)
	user, domain := res[0], res[1]
	// RFC-1035 [Section-8]
	user = strings.ReplaceAll(user, ".", "\\.")
	return user + "." + domain
}

// BindMailToRFC5322 converts a BIND format mailbox to a user@host email address.
// It returns "" if there is no unescaped dot to split on.
func BindMailToRFC5322(bindMail string) string {
	bindMail = strings.TrimRight(bindMail, ".")
	for i := 0; i < len(bindMail); i++ {
		if bindMail[i] == '\\' {
			i++
			continue
		}
		if bindMail[i] != '.' {
			continue
		}
		user, domain := bindMail[:i], bindMail[i+1:]
		if user == "" {
			return ""
		}
		// RFC-1035 [Section-8]
		return strings.ReplaceAll(user, "\\.", ".") + "@" + domain
	}
	return ""
}

```

### Core Architecture Module: `pkg/txtutil/miekg.go`
```
package txtutil

import (
	"fmt"

	"codeberg.org/miekg/dns/pkg/pool"
	dnsrdatav2 "codeberg.org/miekg/dns/rdata"
)

var builderPool = pool.NewBuilder()

// ZoneifyQuoted prints strings, each individually quoted and escaped, as used by Txt records.
// This is useful for spewing untrusted data into a zonefile, or URLs and other things that private types might want to use.
// Example: []string{"one", "tw o", "three"} outputs: `"one" "tw o" "three"`.
func ZoneifyQuoted(txts []string) string {
	rdtxt := dnsrdatav2.TXT{Txt: txts}
	return rdtxt.String()
}

// Zoneify is like ZoneifyQuoted, but omits the quotes when not needed. (Note:
// It might quote things that don't strictly need quoting, but it won't fail to
// quote things that do need quoting.)
// Example: []string{"one", "tw o", "three"} outputs: `one "tw o" three`.
func Zoneify(txts []string) string {
	sb := builderPool.Get()
	defer builderPool.Put(sb)

	for i, s := range txts {
		if i > 0 {
			sb.Grow(1)
			sb.WriteString(` `)
		}

		if isPlain(s) {
			sb.Grow(len(s))
			sb.WriteString(s)
		} else {
			q := ZoneifyStringQuoted(s)
			sb.Grow(2 + len(q))
			sb.WriteString(q)
		}
	}
	return sb.String()
}

// ZoneifyString is a convenience function for Zoneify when you have only one string.
func ZoneifyString(s string) string {
	if isPlain(s) {
		return s
	}
	return ZoneifyStringQuoted(s)
}

// ZoneifyStringQuoted returns s as a quoted zonefile string.
func ZoneifyStringQuoted(s string) string {
	rdtxt := dnsrdatav2.TXT{Txt: []string{s}}
	return rdtxt.String()
}

// ZoneifyManyAny is a convenience function for Zoneify when you have a []any and want a string.
func ZoneifyManyAny(args []any) string {
	n := make([]string, len(args))
	for i, arg := range args {
		n[i] = fmt.Sprint(arg)
	}
	return Zoneify(n)
}

// isPlain returns true if the string doesn't need to be quoted.
// It errs on the side of caution, including only A-Z, a-z, 0-9, and ".", "@", and "*".
// TODO: Optimize this code. Maybe use strings.ContainsAny() ?
func isPlain(s string) bool {
	if s == "" {
		return false // Null string always requires quotes.
	}
	for _, r := range s {
		// continue if we are safe: a-z A-Z 0-9 . @ *

		if (r >= 'a' && r <= 'z') ||
			(r >= 'A' && r <= 'Z') ||
			(r >= '0' && r <= '9') ||
			(r == '.') ||
			(r == '@') ||
			(r == '*') {
			continue
		}
		// it isn't any of those. We are NOT plain.
		return false
	}
	return true
}

```

### Core Architecture Module: `pkg/txtutil/stripzone.go`
```
package txtutil

import (
	"strings"

	dnsutilv2 "codeberg.org/miekg/dns/dnsutil"
)

// StripZone returns label relative to zone.
func StripZone(label, zone string) string {
	// Special cases.
	if label == "" || label == "@" {
		return "@"
	}
	if label == "*" {
		return label
	}

	// Normalize to make future logic easier.
	nlabel := strings.TrimSuffix(label, ".")
	nzone := zone
	if before, ok := strings.CutSuffix(zone, "."); ok {
		nzone = before
	}
	nzone = strings.TrimPrefix(nzone, ".")

	if before, found := strings.CutSuffix(nlabel, "."+nzone); found {
		return before
	}
	if nlabel == nzone {
		return "@"
	}
	return label
}

// Extend returns host as an FQDN within zone.
func Extend(host, zone string) string {
	if zone == "" {
		// TODO(tlim): Issue a warning? This is a "flag" that means
		// "just return the host". It is generally used in legacy code
		// that doesn't know the origin/zone name. Adding a warning
		// here would help find legacy code that needs to be replaced.
		return host
	}
	if dnsutilv2.IsFqdn(host) {
		return host
	}
	return dnsutilv2.Absolute(host, zone)
}

```

### Core Architecture Module: `pkg/txtutil/txtcode.go`
```
package txtutil

import (
	"strings"

	dnsv2 "codeberg.org/miekg/dns"
	dnsrdatav2 "codeberg.org/miekg/dns/rdata"
)

// ParseQuoted parses a string of RFC1035-style quoted items. The resulting
// items are then joined into one string. This is useful for parsing TXT
// records.
// Examples:
// `foo` => foo
// `"foo"` => foo
// `"f\"oo"` => f"oo
// `"f\\oo"` => f\oo
// `"foo" "bar"` => foobar
// `"foo" bar` => foobar.
func ParseQuoted(s string) (string, error) {
	return txtDecode(s)
}

// EncodeQuoted encodes a string into a series of quoted 255-octet chunks. That
// is, when decoded each chunk would be 255-octets with the remainder in the
// last chunk.
//
// The output looks like:
//
//	`""`                                      empty
//	`"255\"octets"`                           quotes are escaped
//	`"255\\octets"`                           backslashes are escaped
//	`"255octets" "255octets" "remainder"`     long strings are chunked
func EncodeQuoted(t string) string {
	return txtEncode(ToChunks(t))
}

// EncodeSingle encodes a string as a single quoted value without splitting
// into 255-octet chunks. This is intended for user-facing display (e.g., diff
// preview) where the chunked representation is confusing.
func EncodeSingle(t string) string {
	return txtEncode([]string{t})
}

// txtDecode decodes TXT strings quoted/escaped as Tom interprets RFC10225.
func txtDecode(s string) (string, error) {

	rd, err := dnsv2.NewData(dnsv2.TypeTXT, s)
	if err != nil {
		return "", err
	}
	rdtxt := rd.(dnsrdatav2.TXT)
	return strings.Join(rdtxt.Txt, ""), nil
}

// txtEncode encodes TXT strings in RFC1035 format as interpreted by Tom.
func txtEncode(ts []string) string {
	// printer.Printf("DEBUG: txtEncode txt outboundv=%v\n", ts)
	if (len(ts) == 0) || (strings.Join(ts, "") == "") {
		return `""`
	}

	rd := dnsrdatav2.TXT{Txt: ts}
	t := rd.String()

	// printer.Printf("DEBUG: txtEncode txt  encodedv=%v\n", t)
	return t
}

```

### Core Architecture Module: `pkg/txtutil/txtutil.go`
```
package txtutil

// ToChunks returns the string as chunks of 255-octet strings (the last string being the remainder).
func ToChunks(s string) []string {
	return splitChunks(s, 255)
}

func splitChunks(buf string, lim int) []string {
	if len(buf) == 0 {
		return []string{}
	}
	if len(buf) < lim {
		return []string{buf}
	}
	var chunk string
	chunks := make([]string, 0, len(buf)/lim+1)
	for len(buf) >= lim {
		chunk, buf = buf[:lim], buf[lim:]
		chunks = append(chunks, chunk)
	}
	if len(buf) > 0 {
		chunks = append(chunks, buf)
	}
	return chunks
}

```

### Core Architecture Module: `providers/gcore/auditrecords.go`
```
package gcore

import (
	"github.com/DNSControl/dnscontrol/v5/models"
	"github.com/DNSControl/dnscontrol/v5/pkg/rejectif"
)

// AuditRecords returns a list of errors corresponding to the records
// that aren't supported by this provider.  If all records are
// supported, an empty list is returned.
func (*gcoreProvider) AuditRecords(records models.Records) []error {
	a := rejectif.Auditor{}
	a.Add("SRV", rejectif.SrvHasNullTarget)
	return a.Audit(records)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5275** (2026-12-24): **fix(get-zones): Generate R53_HEALTH_CHECK_ID and R53_WEIGHT records**
  *Symptoms*: Not verified: I used a test provider that returns the metadata which ROUTE53 sets, not a real Route 53 zone.  `dnscontrol get-zones` drops the routing of weighted ROUTE53 records. Two records with a weight, one of them with a health check, come out as:  ```js 	A("www", "192.0.2.1"), 	A("www", "192.0.2.2"), ```  The provider reads the weight, the set identifier and the health check into the metadata of the record, but get-zones doesn't print them. So for someone who imports a zone this way, the first preview wants to delete the weighted records and create plain ones.  ## Change  The `js` and `djs` formats now write the modifiers that #4175 added:  ```js 	A("www", "192.0.2.1", R53_WEIGHT(70, "east"), R53_HEALTH_CHECK_ID("hc-1")), 	A("www", "192.0.2.2", R53_WEIGHT(30, "west")), ```  `CAA` and `R53_ALIAS` records are built in their own functions, and get them too. In the `tsv` format the three values are in the last column, next to the Cloudflare and HEDNS ones.  Latency, failover and geolocation records still come out without their routing, because there is no modifier for it in dnsconfig.js. Only `tsv` now shows their set identifier and health check.  What stops working: a script that reads the last column of the `tsv` format and expects it to be empty for ROUTE53.  Callers and twins: `git grep -n 'makeR53routing(' -- commands` gives 2 hits, the function and `formatDsl()`, which passes the result on to `makeCaa()` and `makeR53alias()`. `dnscontrol init` prints records with `for

- **Issue #5272** (2026-12-24): **fix(p/AZURE_DNS): report record listing errors in both Azure providers**
  *Symptoms*: **What:** `AZURE_DNS` and `AZURE_PRIVATE_DNS` now return the error when listing a zone's records fails, including `AZURE_DNS`'s NS listing used to find nameservers.  **Why:** `fetchRecordSets` only handled 429. Any other error was ignored, and because the SDK's pager stops after a failed page, the loop ended and returned what it had. A refused request (for example 403) read as an empty zone, and a failure on a later page as a smaller zone, so `preview` would propose creating records that already exist. `AZURE_DNS`'s NS listing did the same: if it failed while the full listing worked, `preview` proposed deleting the zone's extra apex NS records.  **How:** `return nil, err` for errors other than 429, in all three listing loops.  **Before/After:** With a fake HTTP transport that answers 403:  | Failing request | Before | After | |---|---|---| | First page | 0 records, no error | the 403 error | | Second page | first page only, no error | the 403 error | | `GetNameservers`, NS listing (`AZURE_DNS`) | default nameservers only, no error | the 403 error |  **Testing and validation results:** - New `TestFetchRecordSetsReturnsListErrors` in both providers and `TestGetNameserversReturnsListErrors` (`AZURE_DNS`): they fail without the change and pass with it. - `go test ./providers/azuredns/ ./providers/azureprivatedns/` passes. - `go vet`, `gofmt` and `go fix -diff` on both packages, and `go mod tidy -diff`, report nothing. - `bin/generate-all.sh` changes no files, golangci-lint report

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

### Incident Patch 1: `55c38543` (2026-12-24)
**Commit Message**: fix(p/AZURE_PRIVATE_DNS): remove unused maps written by concurrent fetches (#5271)

**What:** Removes two maps from `AZURE_PRIVATE_DNS` (`rawRecords`,
`zoneName`) that every zone fetch writes and nothing reads.

**Why:** `preview` and `push` gather zones concurrently by default,
using one provider instance per `creds.json` entry. With two or more
Azure private zones, two fetches can write these maps at once, and Go
ends the run with `fatal error: concurrent map writes`. It depends on
timing, so it would show up as an intermittent crash. I found it by
reading the code and reproduced it in a test; I have not seen it against
a real Azure account.

**How:** Deletes the fields, their initialisation and the two writes. A
lock would only protect data that nothing uses. `AZURE_DNS` had the same
two maps; #2873 removed them when it enabled concurrency there.

**Before/After:** The new test fetches four zones concurrently from one
provider, with a fake HTTP transport (old code with the maps added to
the test, see below).

Before (without `-race`):
```
fatal error: concurrent map writes
  ...azureprivatedns.(*azurednsProvider).getExistingRecords
  providers/azureprivatedns/azurePrivateDnsProv

**File**: `providers/azureprivatedns/azurePrivateDnsProvider.go` (modified, +0/-7)
```diff
@@ -28,8 +28,6 @@ type azurednsProvider struct {
 	zones          map[string]*adns.PrivateZone
 	resourceGroup  *string
 	subscriptionID *string
-	rawRecords     map[string][]*adns.RecordSet
-	zoneName       map[string]string
 }
 
 func (a *azurednsProvider) SetConversionObserver(observer providers.ConversionObserver) {
@@ -80,8 +78,6 @@ func (a *azurednsProvider) Initialize(m map[string]string, _ json.RawMessage, op
 		recordsClient:  recordsClient,
 		resourceGroup:  new(rg),
 		subscriptionID: new(subID),
-		rawRecords:     map[string][]*adns.RecordSet{},
-		zoneName:       map[string]string{},
 	}
 	if err := a.getZones(); err != nil {
 		return err
@@ -235,9 +231,6 @@ func (a *azurednsProvider) getExistingRecords(dc *models.DomainConfig) (models.R
 		existingRecords = append(existingRecords, records...)
 	}
 
-	a.rawRecords[domain] = rawRecords
-	a.zoneName[domain] = zoneName
-
 	return existingRecords, rawRecords, zoneName, nil
 }
 
```

**File**: `providers/azureprivatedns/azurePrivateDnsProvider_test.go` (modified, +49/-0)
```diff
@@ -5,11 +5,60 @@ import (
 	"io"
 	"net/http"
 	"strings"
+	"sync"
 	"testing"
 
 	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
+	"github.com/Azure/azure-sdk-for-go/sdk/azcore/arm"
+	"github.com/Azure/azure-sdk-for-go/sdk/azcore/fake"
+	adns "github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/privatedns/armprivatedns/v2"
+	"github.com/DNSControl/dnscontrol/v5/models"
 )
 
+type noRecordSets struct{}
+
+func (noRecordSets) Do(req *http.Request) (*http.Response, error) {
+	return &http.Response{
+		StatusCode: http.StatusOK,
+		Header:     http.Header{},
+		Body:       io.NopCloser(strings.NewReader(`{"value":[]}`)),
+		Request:    req,
+	}, nil
+}
+
+// preview and push gather zones concurrently from one provider instance. The
+// loop lets the runtime catch concurrent map writes even without -race.
+func TestGetZoneRecordsConcurrently(t *testing.T) {
+	client, err := adns.NewRecordSetsClient("sub", &fake.TokenCredential{},
+		&arm.ClientOptions{Transport: noRecordSets{}})
+	if err != nil {
+		t.Fatal(err)
+	}
+	a := &azurednsProvider{
+		recordsClient: client,
+		resourceGroup: new("rg"),
+		zones:         map[string]*adns.PrivateZone{},
+	}
+	names := []string{"a.example", "b.example", "c.example", "d.example"}
+	for _, name := range names {
+		a.zones[name] = &adns.PrivateZone{Name: new(name)}
+	}
+
+	var wg sync.WaitGroup
+	for _, name := range names {
+		dc := models.MustNewDomainConfig(name)
+		wg.Go(func() {
+			for range 1000 {
+				if _, err := a.GetZoneRecords(dc); err != nil {
+					t.Error(err)
+					return
+				}
+			}
+		})
+	}
+	wg.Wait()
+}
+
 func TestRetryableRecordSetMutation(t *testing.T) {
 	tests := []struct {
 		name string
```

---

### Incident Patch 2: `4ae6a72a` (2026-12-24)
**Commit Message**: fix(get-zones): keep the weight and health check of ROUTE53 records (#5275)

Not verified: I used a test provider that returns the metadata which
ROUTE53 sets, not a real Route 53 zone.

`dnscontrol get-zones` drops the routing of weighted ROUTE53 records.
Two records with a weight, one of them with a health check, come out as:

```js
	A("www", "192.0.2.1"),
	A("www", "192.0.2.2"),
```

The provider reads the weight, the set identifier and the health check
into the metadata of the record, but get-zones doesn't print them. So
for someone who imports a zone this way, the first preview wants to
delete the weighted records and create plain ones.

## Change

The `js` and `djs` formats now write the modifiers that #4175 added:

```js
	A("www", "192.0.2.1", R53_WEIGHT(70, "east"), R53_HEALTH_CHECK_ID("hc-1")),
	A("www", "192.0.2.2", R53_WEIGHT(30, "west")),
```

`CAA` and `R53_ALIAS` records are built in their own functions, and get
them too. In the `tsv` format the three values are in the last column,
next to the Cloudflare and HEDNS ones.

Latency, failover and geolocation records still come out without their
routing, because there is no modifier for it in dnsconfig.js. Only `tsv`
now s

**File**: `commands/getZones.go` (modified, +30/-7)
```diff
@@ -357,6 +357,13 @@ func GetZone(args GetZoneArgs) error {
 					}
 				}
 
+				// Route 53 metadata
+				for _, key := range []string{"r53_weight", "r53_set_identifier", "r53_health_check_id"} {
+					if v := rec.Metadata[key]; v != "" {
+						providerMeta += "," + key + "=" + v
+					}
+				}
+
 				if providerMeta != "" {
 					providerMeta = "\t" + providerMeta[1:] // Remove leading comma, add tab
 				}
@@ -463,12 +470,14 @@ func formatDsl(rec *models.RecordConfig, defaultTTL uint32) string {
 		}
 	}
 
+	r53routing := makeR53routing(rec)
+
 	fj, _ := models.RDtoFieldsJS(rec.GetRDATA())
 
 	var target string
 	switch rec.Type {
 	case "CAA":
-		return makeCaa(rec, ttlop)
+		return makeCaa(rec, r53routing+ttlop)
 	case "SOA":
 		rec.Type = "//SOA" // Most providers don't need an SOA. Users can remove comments if they want it.
 		noserial := append(fj[:2], fj[3:]...)
@@ -510,30 +519,44 @@ func formatDsl(rec *models.RecordConfig, defaultTTL uint32) string {
 		f := rec.AsSVCB()
 		target = fmt.Sprintf("%d, %s, %s", f.Priority, jsonQuoted(f.Target), jsonQuoted(models.Svcbv2ValueToString(f.Value)))
 	case "R53_ALIAS":
-		return makeR53alias(rec, ttl)
+		return makeR53alias(rec, r53routing, ttl)
 	case "UNKNOWN":
 		return makeUknown(rec, ttl)
 	default:
 		target = strings.Join(fj, ", ")
 	}
 
-	return fmt.Sprintf(`%s(%s, %s%s%s%s%s%s%s%s)`, rec.Type, jsonQuoted(rec.Name), target, cfproxy, cfflatten, cfcomment, cftags, mtmeta, hednsDynamic, ttlop)
+	return fmt.Sprintf(`%s(%s, %s%s%s%s%s%s%s%s%s)`, rec.Type, jsonQuoted(rec.Name), target, cfproxy, cfflatten, cfcomment, cftags, mtmeta, hednsDynamic, r53routing, ttlop)
 }
 
-func makeCaa(rec *models.RecordConfig, ttlop string) string {
+func makeCaa(rec *models.RecordConfig, modifiers string) string {
 	f := rec.AsCAA()
 	var target string
 	if f.Flag == 128 {
 		target = fmt.Sprintf(`%s, %s, CAA_CRITICAL`, jsonQuoted(f.Tag), jsonQuoted(f.Value))
 	} else {
 		target = fmt.Sprintf(`%s, %s`, jsonQuoted(f.Tag), jsonQuoted(f.Value))
 	}
-	return fmt.Sprintf(`%s(%s, %s%s)`, rec.Type, jsonQuoted(rec.Name), target, ttlop)
+	return fmt.Sprintf(`%s(%s, %s%s)`, rec.Type, jsonQuoted(rec.Name), target, modifiers)
 
 	// TODO(tlim): Generate a CAA_BUILDER() instead?
 }
 
-func makeR53alias(rec *models.RecordConfig, ttl uint32) string {
+// makeR53routing returns the modifiers of a Route 53 weighted record.
+// There are no modifiers for the other routing policies.
+func makeR53routing(rec *models.RecordConfig) string {
+	weight := rec.Metadata["r53_weight"]
+	if weight == "" {
+		return ""
+	}
+	routing := fmt.Sprintf(", R53_WEIGHT(%s, %s)", weight, jsonQuoted(rec.Metadata["r53_set_identifier"]))
+	if id := rec.Metadata["r53_health_check_id"]; id != "" {
+		routing += fmt.Sprintf(", R53_HEALTH_CHECK_ID(%s)", jsonQuoted(id))
+	}
+	return routing
+}
+
+func makeR53alias(rec *models.RecordConfig, routing string, ttl uint32) string {
 	f := rec.AsR53ALIAS()
 	items := []string{
 		jsonQuoted(rec.Name),
@@ -549,7 +572,7 @@ func makeR53alias(rec *models.RecordConfig, ttl uint32) string {
 	if ttl != 0 {
 		items = append(items, fmt.Sprintf("TTL(%d)", ttl))
 	}
-	return rec.Type + "(" + strings.Join(items, ", ") + ")"
+	return rec.Type + "(" + strings.Join(items, ", ") + routing + ")"
 }
 
 func makeUknown(rc *models.RecordConfig, ttl uint32) string {
```

**File**: `commands/gz_r53_test.go` (added, +126/-0)
```diff
@@ -0,0 +1,126 @@
+package commands
+
+import (
+	"encoding/json"
+	"maps"
+	"os"
+	"strings"
+	"testing"
+
+	"github.com/DNSControl/dnscontrol/v5/models"
+	"github.com/DNSControl/dnscontrol/v5/pkg/js"
+	"github.com/DNSControl/dnscontrol/v5/pkg/providers"
+)
+
+const getZonesR53TestType = "TEST_GET_ZONES_R53"
+
+// getZonesR53TestProvider has a zone with weighted records, with the metadata
+// that ROUTE53 gives them.
+type getZonesR53TestProvider struct {
+	syntaxTestProvider
+}
+
+func init() {
+	providers.Register[*getZonesR53TestProvider](getZonesR53TestType, providers.Definition{FriendlyName: "Get-zones Route 53 test"})
+}
+
+func (*getZonesR53TestProvider) Initialize(map[string]string, json.RawMessage, *providers.CreateOptions) error {
+	return nil
+}
+
+func (*getZonesR53TestProvider) GetZoneRecords(dc *models.DomainConfig) (models.Records, error) {
+	var records models.Records
+	for _, r := range []struct {
+		label, rtype string
+		args         []any
+		meta         map[string]string
+	}{
+		{"www", "A", []any{"192.0.2.1"}, map[string]string{"r53_weight": "70", "r53_set_identifier": "east", "r53_health_check_id": "hc-1"}},
+		{"www", "A", []any{"192.0.2.2"}, map[string]string{"r53_weight": "0", "r53_set_identifier": `west "2"`}},
+		{"caa", "CAA", []any{0, "issue", "ca.example.net"}, map[string]string{"r53_weight": "10", "r53_set_identifier": "caa"}},
+		{"alias", "R53_ALIAS", []any{"A", "lb.example.net.", "false", "Z1"}, map[string]string{"r53_weight": "20", "r53_set_identifier": "alias"}},
+		{"plain", "A", []any{"192.0.2.3"}, nil},
+	} {
+		rc, err := dc.NewRecordConfig(r.label, 300, r.rtype, r.args...)
+		if err != nil {
+			return nil, err
+		}
+		rc.Metadata = r.meta
+		records = append(records, rc)
+	}
+	return records, nil
+}
+
+func getZonesR53(t *testing.T, format string) string {
+	t.Helper()
+	dir := t.TempDir()
+	credsFile := dir + "/creds.json"
+	if err := os.WriteFile(credsFile, []byte(`{"account":{"TYPE":"`+getZonesR53TestType+`"}}`), 0o600); err != nil {
+		t.Fatal(err)
+	}
+	outputFile := dir + "/zone"
+	if err := GetZone(GetZoneArgs{
+		ZoneNames:    []string{"example.com"},
+		OutputFormat: format,
+		OutputFile:   outputFile,
+		CredName:     "account",
+		CredsFile:    credsFile,
+	}); err != nil {
+		t.Fatal(err)
+	}
+	out, err := os.ReadFile(outputFile)
+	if err != nil {
+		t.Fatal(err)
+	}
+	return string(out)
+}
+
+// The generated file must give each record the routing metadata of the zone.
+func TestGetZonesR53Weighted(t *testing.T) {
+	want, err := (&getZonesR53TestProvider{}).GetZoneRecords(&models.DomainConfig{Name: "example.com"})
+	if err != nil {
+		t.Fatal(err)
+	}
+	wantMeta := map[string]map[string]string{}
+	for _, rc := range want {
+		wantMeta[rc.Name+" "+rc.GetRDATA().String()] = rc.Metadata
+	}
+
+	for _, format := range []string{"js", "djs"} {
+		t.Run(format, func(t *testing.T) {
+			script := getZonesR53(t, format)
+			conf, err := js.ExecuteJavascriptString([]byte(script), false, nil)
+			if err != nil {
+				t.Fatalf("generated file does not parse: %v\n%s", err, script)
+			}
+			records := conf.Domains[0].Records
+			if len(records) != len(want) {
+				t.Fatalf("got %d records, want %d:\n%s", len(records), len(want), script)
+			}
+			for _, rc := range records {
+				got := map[string]string{}
+				for key, value := range rc.Metadata {
+					if strings.HasPrefix(key, "r53_") {
+						got[key] = value
+					}
+				}
+				key := rc.Name + " " + rc.GetRDATA().String()
+				if !maps.Equal(got, wantMeta[key]) {
+					t.Errorf("%s: got metadata %v, want %v", key, got, wantMeta[key])
+				}
+			}
+		})
+	}
+
+	t.Run("tsv", func(t *testing.T) {
+		out := getZonesR53(t, "tsv")
+		for _, want := range []string{
+			"192.0.2.1\tr53_weight=70,r53_set_identifier=east,r53_health_check_id=hc-1\n",
+			"192.0.2.3\n",
+		} {
+			if !strings.Contains(out, want) {
+				t.Errorf("output does not contain %q:\n%s", want, out)
+			}
+		}
+	})
+}
```

---

### Incident Patch 3: `f3d9f6a4` (2026-12-24)
**Commit Message**: fix(p/AZURE_DNS): report record listing errors in both Azure providers (#5272)

**What:** `AZURE_DNS` and `AZURE_PRIVATE_DNS` now return the error when
listing a zone's records fails, including `AZURE_DNS`'s NS listing used
to find nameservers.

**Why:** `fetchRecordSets` only handled 429. Any other error was
ignored, and because the SDK's pager stops after a failed page, the loop
ended and returned what it had. A refused request (for example 403) read
as an empty zone, and a failure on a later page as a smaller zone, so
`preview` would propose creating records that already exist.
`AZURE_DNS`'s NS listing did the same: if it failed while the full
listing worked, `preview` proposed deleting the zone's extra apex NS
records.

**How:** `return nil, err` for errors other than 429, in all three
listing loops.

**Before/After:** With a fake HTTP transport that answers 403:

| Failing request | Before | After |
|---|---|---|
| First page | 0 records, no error | the 403 error |
| Second page | first page only, no error | the 403 error |
| `GetNameservers`, NS listing (`AZURE_DNS`) | default nameservers only,
no error | the 403 error |

**Testing and validation results:**
- New `TestFetchRe

**File**: `providers/azuredns/azureDnsProvider.go` (modified, +2/-0)
```diff
@@ -254,6 +254,7 @@ func (a *azurednsProvider) getNameNonDefaultNameServers(domain string, nss []str
 					goto retry
 				}
 			}
+			return nil, err
 		}
 
 		for _, record := range nextResult.Value {
@@ -658,6 +659,7 @@ func (a *azurednsProvider) fetchRecordSets(zoneName string) ([]*adns.RecordSet,
 					goto retry
 				}
 			}
+			return nil, err
 		}
 
 		records = append(records, nextResult.Value...)
```

**File**: `providers/azuredns/listerrors_test.go` (added, +63/-0)
```diff
@@ -0,0 +1,63 @@
+package azuredns
+
+import (
+	"io"
+	"net/http"
+	"strings"
+	"testing"
+
+	"github.com/Azure/azure-sdk-for-go/sdk/azcore/arm"
+	"github.com/Azure/azure-sdk-for-go/sdk/azcore/fake"
+	adns "github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/dns/armdns"
+)
+
+// forbiddenAfter serves the given number of empty pages and then refuses.
+type forbiddenAfter struct{ pages int }
+
+func (f *forbiddenAfter) Do(req *http.Request) (*http.Response, error) {
+	status, body := http.StatusForbidden, `{"error":{"code":"AuthorizationFailed"}}`
+	if f.pages > 0 {
+		f.pages--
+		status, body = http.StatusOK, `{"value":[],"nextLink":"https://management.azure.com/next"}`
+	}
+	return &http.Response{
+		StatusCode: status,
+		Header:     http.Header{},
+		Body:       io.NopCloser(strings.NewReader(body)),
+		Request:    req,
+	}, nil
+}
+
+// A refused listing must not look like an empty or a smaller zone.
+func TestFetchRecordSetsReturnsListErrors(t *testing.T) {
+	for name, pages := range map[string]int{"first page": 0, "later page": 1} {
+		t.Run(name, func(t *testing.T) {
+			client, err := adns.NewRecordSetsClient("sub", &fake.TokenCredential{},
+				&arm.ClientOptions{Transport: &forbiddenAfter{pages}})
+			if err != nil {
+				t.Fatal(err)
+			}
+			a := &azurednsProvider{recordsClient: client, resourceGroup: new("rg")}
+			if _, err := a.fetchRecordSets("a.example"); err == nil {
+				t.Fatal("want the listing error, got nil")
+			}
+		})
+	}
+}
+
+// A failed NS listing must not drop the zone's extra apex nameservers.
+func TestGetNameserversReturnsListErrors(t *testing.T) {
+	client, err := adns.NewRecordSetsClient("sub", &fake.TokenCredential{},
+		&arm.ClientOptions{Transport: &forbiddenAfter{}})
+	if err != nil {
+		t.Fatal(err)
+	}
+	a := &azurednsProvider{
+		recordsClient: client,
+		resourceGroup: new("rg"),
+		zones:         map[string]*adns.Zone{"a.example": {Name: new("a.example"), Properties: &adns.ZoneProperties{}}},
+	}
+	if _, err := a.GetNameservers("a.example"); err == nil {
+		t.Fatal("want the listing error, got nil")
+	}
+}
```

**File**: `providers/azureprivatedns/azurePrivateDnsProvider.go` (modified, +1/-0)
```diff
@@ -549,6 +549,7 @@ func (a *azurednsProvider) fetchRecordSets(zoneName string) ([]*adns.RecordSet,
 					goto retry
 				}
 			}
+			return nil, err
 		}
 
 		records = append(records, nextResult.Value...)
```

**File**: `providers/azureprivatedns/listerrors_test.go` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+package azureprivatedns
+
+import (
+	"io"
+	"net/http"
+	"strings"
+	"testing"
+
+	"github.com/Azure/azure-sdk-for-go/sdk/azcore/arm"
+	"github.com/Azure/azure-sdk-for-go/sdk/azcore/fake"
+	adns "github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/privatedns/armprivatedns/v2"
+)
+
+// forbiddenAfter serves the given number of empty pages and then refuses.
+type forbiddenAfter struct{ pages int }
+
+func (f *forbiddenAfter) Do(req *http.Request) (*http.Response, error) {
+	status, body := http.StatusForbidden, `{"error":{"code":"AuthorizationFailed"}}`
+	if f.pages > 0 {
+		f.pages--
+		status, body = http.StatusOK, `{"value":[],"nextLink":"https://management.azure.com/next"}`
+	}
+	return &http.Response{
+		StatusCode: status,
+		Header:     http.Header{},
+		Body:       io.NopCloser(strings.NewReader(body)),
+		Request:    req,
+	}, nil
+}
+
+// A refused listing must not look like an empty or a smaller zone.
+func TestFetchRecordSetsReturnsListErrors(t *testing.T) {
+	for name, pages := range map[string]int{"first page": 0, "later page": 1} {
+		t.Run(name, func(t *testing.T) {
+			client, err := adns.NewRecordSetsClient("sub", &fake.TokenCredential{},
+				&arm.ClientOptions{Transport: &forbiddenAfter{pages}})
+			if err != nil {
+				t.Fatal(err)
+			}
+			a := &azurednsProvider{recordsClient: client, resourceGroup: new("rg")}
+			if _, err := a.fetchRecordSets("a.example"); err == nil {
+				t.Fatal("want the listing error, got nil")
+			}
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #5275** (2026-12-24): fix(get-zones): Generate R53_HEALTH_CHECK_ID and R53_WEIGHT records (@pacocartones)
- **PR #5272** (2026-12-24): fix(p/AZURE_DNS): report record listing errors in both Azure providers (@Neaj-Morshad-101)
- **PR #5271** (2026-12-24): fix(p/AZURE_PRIVATE_DNS): remove unused maps written by concurrent fetches (@Neaj-Morshad-101)
- **PR #5268** (2026-12-23): fix(LOC_BUILDER_STR): carry seconds that round up to 60 (@Bungic)
- **PR #5267** (2026-12-23): fix(p/DOMAINNAMESHOP): keep TTLs above 65535 (@pacocartones)
- **PR #5266** (2026-12-23): fix(DMARC_BUILDER): name SPF in the alignmentSPF error (@pacocartones)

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
