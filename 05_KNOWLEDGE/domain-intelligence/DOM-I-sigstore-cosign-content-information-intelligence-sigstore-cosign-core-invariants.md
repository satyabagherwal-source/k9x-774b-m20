# Domain I — Content & Information Intelligence: Content & Information Intelligence: sigstore/cosign Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sigstore/cosign",
  "source_url": "https://github.com/sigstore/cosign",
  "source_version": "f2d5b2a4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T01:14:42.743Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sigstore-cosign",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sigstore/cosign](https://github.com/sigstore/cosign) (Revision: `f2d5b2a4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T01:14:42.743Z`  
> **Learning ID**: `learn-github-sigstore-cosign`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sigstore/cosign:

# Forensic Learning Record (Deep Inspection): sigstore/cosign

> **Canonical Artifact**: `07_PROJECT_LEARNING/sigstore-cosign-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sigstore/cosign](https://github.com/sigstore/cosign))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T01:14:41.477Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sigstore/cosign`
- **Description**: Code signing and transparency for containers and binaries
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 6527 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `pkg/cosign/pivkey/util.go`
```
//go:build pivkey && cgo
// +build pivkey,cgo

// Copyright 2021 The Sigstore Authors
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//      http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package pivkey

import (
	"github.com/go-piv/piv-go/v2/piv"
)

func SlotForName(slotName string) *piv.Slot {
	switch slotName {
	case "":
		return &piv.SlotSignature
	case "authentication":
		return &piv.SlotAuthentication
	case "signature":
		return &piv.SlotSignature
	case "card-authentication":
		return &piv.SlotCardAuthentication
	case "key-management":
		return &piv.SlotKeyManagement
	default:
		return nil
	}
}

func PINPolicyForName(policyName string, slot piv.Slot) piv.PINPolicy {
	switch policyName {
	case "":
		return defaultPINPolicyForSlot(slot)
	case "never":
		return piv.PINPolicyNever
	case "once":
		return piv.PINPolicyOnce
	case "always":
		return piv.PINPolicyAlways
	default:
		return -1
	}
}

func TouchPolicyForName(policyName string, slot piv.Slot) piv.TouchPolicy {
	switch policyName {
	case "":
		return defaultTouchPolicyForSlot(slot)
	case "never":
		return piv.TouchPolicyNever
	case "cached":
		return piv.TouchPolicyCached
	case "always":
		return piv.TouchPolicyAlways
	default:
		return -1
	}
}

func defaultPINPolicyForSlot(slot piv.Slot) piv.PINPolicy {
	//
	// Defaults from https://developers.yubico.com/PIV/Introduction/Certificate_slots.html
	//

	switch slot {
	case piv.SlotAuthentication:
		return piv.PINPolicyOnce
	case piv.SlotSignature:
		return piv.PINPolicyAlways
	case piv.SlotKeyManagement:
		return piv.PINPolicyOnce
	case piv.SlotCardAuthentication:
		return piv.PINPolicyNever
	default:
		// This should never happen
		panic("invalid value for slot")
	}
}

func defaultTouchPolicyForSlot(slot piv.Slot) piv.TouchPolicy {
	//
	// Defaults from https://developers.yubico.com/PIV/Introduction/Certificate_slots.html
	//

	switch slot {
	case piv.SlotAuthentication:
		return piv.TouchPolicyCached
	case piv.SlotSignature:
		return piv.TouchPolicyAlways
	case piv.SlotKeyManagement:
		return piv.TouchPolicyCached
	case piv.SlotCardAuthentication:
		return piv.TouchPolicyNever
	default:
		// This should never happen
		panic("invalid value for slot")
	}
}

```

### Core Architecture Module: `pkg/cosign/pkcs11key/util.go`
```
// Copyright 2021 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package pkcs11key

import (
	"errors"
	"fmt"
	"net/url"
	"strconv"
	"strings"

	"github.com/sigstore/cosign/v4/pkg/cosign/env"
)

const (
	ReferenceScheme = "pkcs11:"
)

var pathAttrValueChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-._~:[]@!$'()*+,=&"
var queryAttrValueChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-._~:[]@!$'()*+,=/?|"

func percentEncode(input []byte) string {
	if len(input) == 0 {
		return ""
	}

	var stringBuilder strings.Builder
	for i := range input {
		stringBuilder.WriteByte('%')
		fmt.Fprintf(&stringBuilder, "%.2x", input[i])
	}

	return stringBuilder.String()
}

func EncodeURIComponent(uriString string, isForPath bool, usePercentEncoding bool) (string, error) {
	var stringBuilder strings.Builder
	var allowedChars string

	if isForPath {
		allowedChars = pathAttrValueChars
	} else {
		allowedChars = queryAttrValueChars
	}

	for i := 0; i < len(uriString); i++ {
		allowedChar := false

		for j := 0; j < len(allowedChars); j++ {
			if uriString[i] == allowedChars[j] {
				allowedChar = true
				break
			}
		}

		if allowedChar {
			stringBuilder.WriteByte(uriString[i])
		} else {
			if usePercentEncoding {
				stringBuilder.WriteString(percentEncode([]byte{uriString[i]}))
			} else {
				return "", errors.New("string contains an invalid character")
			}
		}
	}

	return stringBuilder.String(), nil
}

type Pkcs11UriConfig struct {
	uriPathAttributes  url.Values
	uriQueryAttributes url.Values

	ModulePath string
	SlotID     *int
	TokenLabel string
	KeyLabel   []byte
	KeyID      []byte
	Pin        string
}

func NewPkcs11UriConfig() *Pkcs11UriConfig {
	return &Pkcs11UriConfig{
		uriPathAttributes:  make(url.Values),
		uriQueryAttributes: make(url.Values),
	}
}

func NewPkcs11UriConfigFromInput(modulePath string, slotID *int, tokenLabel string, keyLabel []byte, keyID []byte, pin string) *Pkcs11UriConfig {
	return &Pkcs11UriConfig{
		uriPathAttributes:  make(url.Values),
		uriQueryAttributes: make(url.Values),
		ModulePath:         modulePath,
		SlotID:             slotID,
		TokenLabel:         tokenLabel,
		KeyLabel:           keyLabel,
		KeyID:              keyID,
		Pin:                pin,
	}
}

func (conf *Pkcs11UriConfig) Parse(uriString string) error {
	var slotID *int
	var pin string

	uri, err := url.Parse(uriString)
	if err != nil {
		return fmt.Errorf("parse uri: %w", err)
	}
	if uri.Scheme != "pkcs11" {
		return errors.New("invalid uri: not a PKCS11 uri")
	}

	// Semicolons are no longer valid separators, therefore,
	// we need to replace all occurrences of ";" with "&"
	// in uri.Opaque and uri.RawQuery before passing them to url.ParseQuery().
	uri.Opaque = strings.ReplaceAll(uri.Opaque, ";", "&")
	uriPathAttributes, err := url.ParseQuery(uri.Opaque)
	if err != nil {
		return fmt.Errorf("parse uri path: %w", err)
	}
	uri.RawQuery = strings.ReplaceAll(uri.RawQuery, ";", "&")
	uriQueryAttributes, err := url.ParseQuery(uri.RawQuery)
	if err != nil {
		return fmt.Errorf("parse uri query: %w", err)
	}
	modulePath := uriQueryAttributes.Get("module-path")
	pinValue := uriQueryAttributes.Get("pin-value")
	tokenLabel := uriPathAttributes.Get("token")
	slotIDStr := uriPathAttributes.Get("slot-id")
	keyLabel := uriPathAttributes.Get("object")
	keyID := uriPathAttributes.Get("id")

	// At least one of token and slot-id must be specified.
	if tokenLabel == "" && slotIDStr == "" {
		return errors.New("invalid uri: one of token and slot-id must be set")
	}

	// slot-id, if specified, should be a number.
	if slotIDStr != "" {
		slot, err := strconv.Atoi(slotIDStr)
		if err != nil {
			return fmt.Errorf("invalid uri: slot-id '%s' is not a valid number", slotIDStr)
		}
		slotID = &slot
	}

	// If pin-value is specified, take it as it is.
	if pinValue != "" {
		pin = pinValue
	}

	// module-path should be specified and should point to the absolute path of the PKCS11 module.
	// If it is not, COSIGN_PKCS11_MODULE_PATH environment variable must be set.
	if modulePath == "" {
		modulePath = env.Getenv(env.VariablePKCS11ModulePath)
		if modulePath == "" {
			return errors.New("invalid uri: module-path or COSIGN_PKCS11_MODULE_PATH must be set to the absolute path of the PKCS11 module")
		}
	}

	// At least one of object and id must be specified.
	if keyLabel == "" && keyID == "" {
		return errors.New("invalid uri: one of object and id must be set")
	}

	conf.uriPathAttributes = uriPathAttributes
	conf.uriQueryAttributes = uriQueryAttributes
	conf.ModulePath = modulePath
	conf.TokenLabel = tokenLabel
	conf.SlotID = slotID
	conf.KeyLabel = []byte(keyLabel)
	conf.KeyID = []byte(keyID) // url.ParseQuery() already calls url.QueryUnescape() on the id, so we only need to cast the result into byte array
	conf.Pin = pin

	return nil
}

func (conf *Pkcs11UriConfig) Construct() (string, error) {
	var modulePath, pinValue, tokenLabel, slotID, keyID, keyLabel string
	var err error

	uriString := "pkcs11:"

	// module-path should be specified and should point to the absolute path of the PKCS11 module.
	if conf.ModulePath == "" {
		return "", errors.New("module path must be set to the absolute path of the PKCS11 module")
	}

	// At least one of keyLabel and keyID must be specified.
	if len(conf.KeyLabel) == 0 && len(conf.KeyID) == 0 {
		return "", errors.New("one of keyLabel and keyID must be set")
	}

	// At least one of tokenLabel and slotID must be specified.
	if conf.TokenLabel == "" && conf.SlotID == nil {
		return "", errors.New("one of tokenLabel and slotID must be set")
	}

	// Construct the URI.
	if conf.TokenLabel != "" {
		tokenLabel, err = EncodeURIComponent(conf.TokenLabel, true, true)
		if err != nil {
			return "", fmt.Errorf("encode token label: %w", err)
		}
		uriString += "token=" + tokenLabel
	}
	if conf.SlotID != nil {
		slotID = fmt.Sprintf("%d", *conf.SlotID)
		uriString += ";slot-id=" + slotID
	}
	if len(conf.KeyID) != 0 {
		keyID = percentEncode(conf.KeyID)
		uriString += ";id=" + keyID
	}
	if len(conf.KeyLabel) != 0 {
		keyLabel, err = EncodeURIComponent(string(conf.KeyLabel), true, true)
		if err != nil {
			return "", fmt.Errorf("encode key label: %w", err)
		}
		uriString += ";object=" + keyLabel
	}
	modulePath, err = EncodeURIComponent(conf.ModulePath, false, true)
	if err != nil {
		return "", fmt.Errorf("encode module path: %w", err)
	}
	uriString += "?module-path=" + modulePath
	if conf.Pin != "" {
		pinValue, err = EncodeURIComponent(conf.Pin, false, true)
		if err != nil {
			return "", fmt.Errorf("encode pin: %w", err)
		}
		uriString += "&pin-value=" + pinValue
	}

	return uriString, nil
}

```

### Core Architecture Module: `cmd/conformance/main.go`
```
// Copyright 2024 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package main

import (
	"fmt"
	"log"
	"os"
	"os/exec"
	"path/filepath"
	"strings"

	"github.com/sigstore/sigstore-go/pkg/bundle"
)

var bundlePath *string
var certOIDC *string
var certSAN *string
var identityToken *string
var trustedRootPath *string
var signingConfigPath *string
var keyPath *string
var inToto bool
var staging bool

func usage() {
	fmt.Println("Usage:")
	fmt.Printf("\t%s sign-bundle [--staging] [--in-toto] --identity-token TOKEN [--signing-config FILE] [--trusted-root FILE] --bundle FILE FILE\n", os.Args[0])
	fmt.Printf("\t%s verify-bundle [--staging] --bundle FILE [--certificate-identity IDENTITY --certificate-oidc-issuer URL] [--key FILE] [--trusted-root FILE] FILE\n", os.Args[0])
}

func parseArgs() {
	for i := 2; i < len(os.Args); {
		switch os.Args[i] {
		case "--bundle":
			bundlePath = &os.Args[i+1]
			i += 2
		case "--certificate-oidc-issuer":
			certOIDC = &os.Args[i+1]
			i += 2
		case "--certificate-identity":
			certSAN = &os.Args[i+1]
			i += 2
		case "--identity-token":
			identityToken = &os.Args[i+1]
			i += 2
		case "--trusted-root":
			trustedRootPath = &os.Args[i+1]
			i += 2
		case "--signing-config":
			signingConfigPath = &os.Args[i+1]
			i += 2
		case "--key":
			keyPath = &os.Args[i+1]
			i += 2
		case "--in-toto":
			inToto = true
			i++
		case "--staging":
			staging = true
			i++
		default:
			i++
		}
	}
}

func main() {
	if len(os.Args) < 2 {
		usage()
		os.Exit(1)
	}

	parseArgs()

	args := []string{}

	switch os.Args[1] {
	case "sign-bundle":
		if inToto {
			args = append(args, "attest-blob")
		} else {
			args = append(args, "sign-blob")
		}
		args = append(args, "-y")

	case "verify-bundle":
		args = append(args, "verify-blob")

		// How do we know if we should expect signed timestamps or not?
		// Let's crack open the bundle
		if bundlePath != nil {
			b, err := bundle.LoadJSONFromPath(*bundlePath)
			if err != nil {
				log.Fatal(err)
			}
			ts, err := b.Timestamps()
			if err != nil {
				log.Fatal(err)
			}
			if len(ts) > 0 {
				args = append(args, "--timestamp-threshold=1")
			}
		}

	default:
		log.Fatalf("Unsupported command %q", os.Args[1]) // #nosec G706 -- CLI tool, args are operator-supplied
	}

	if bundlePath != nil {
		args = append(args, "--bundle", *bundlePath)
	}
	if identityToken != nil {
		args = append(args, "--identity-token", *identityToken)
	}
	if certSAN != nil {
		args = append(args, "--certificate-identity", *certSAN)
	}
	if certOIDC != nil {
		args = append(args, "--certificate-oidc-issuer", *certOIDC)
	}
	if trustedRootPath != nil {
		args = append(args, "--trusted-root", *trustedRootPath)
	}
	if signingConfigPath != nil {
		args = append(args, "--signing-config", *signingConfigPath)
	}
	if keyPath != nil {
		args = append(args, "--key", *keyPath)
	}
	if inToto {
		args = append(args, "--statement")
	}
	args = append(args, os.Args[len(os.Args)-1])

	dir := filepath.Dir(os.Args[0])
	initArgs := []string{"initialize"}
	if staging {
		initArgs = append(initArgs, "--staging")
	}
	initCmd := exec.Command(filepath.Join(dir, "cosign"), initArgs...) // #nosec G204,G702 -- conformance harness invokes the sibling cosign binary
	initCmd.Stdout = os.Stdout
	initCmd.Stderr = os.Stderr
	err := initCmd.Run()
	if err != nil {
		log.Fatal(err)
	}
	cmd := exec.Command(filepath.Join(dir, "cosign"), args...) // #nosec G204,G702 -- conformance harness invokes the sibling cosign binary
	var out strings.Builder
	cmd.Stdout = &out
	cmd.Stderr = &out
	err = cmd.Run()

	fmt.Println(out.String())

	if err != nil {
		log.Fatal(err)
	}
}

```

### Core Architecture Module: `cmd/cosign/cli/bundle.go`
```
//
// Copyright 2024 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package cli

import (
	"context"

	"github.com/sigstore/cosign/v4/cmd/cosign/cli/bundle"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
	"github.com/spf13/cobra"
)

func Bundle() *cobra.Command {
	cmd := &cobra.Command{
		Use:   "bundle",
		Short: "Interact with a Sigstore protobuf bundle",
		Long:  "Tools for interacting with a Sigstore protobuf bundle",
	}

	cmd.AddCommand(bundleCreate())
	cmd.AddCommand(bundleCreateFromContainer())
	cmd.AddCommand(bundleUpgrade())
	cmd.AddCommand(bundleInspect())

	return cmd
}

func bundleCreate() *cobra.Command {
	o := &options.BundleCreateOptions{}

	cmd := &cobra.Command{
		Use:   "create",
		Short: "Create a Sigstore protobuf bundle",
		Long:  "Create a Sigstore protobuf bundle by supplying signed material",
		Example: `  # create a bundle from a signature and certificate
  cosign bundle create --artifact <path> --signature <sig> --certificate <cert> --out bundle.sigstore.json

  # create a bundle from an attestation
  cosign bundle create --artifact <path> --attestation <att> --out bundle.sigstore.json`,
		RunE: func(cmd *cobra.Command, _ []string) error {
			bundleCreateCmd := &bundle.CreateCmd{
				Artifact:                  o.Artifact,
				AttestationPath:           o.AttestationPath,
				BundlePath:                o.BundlePath,
				CertificatePath:           o.CertificatePath,
				Out:                       o.Out,
				RFC3161TimestampPath:      o.RFC3161TimestampPath,
				SignaturePath:             o.SignaturePath,
				CommonBundleCreateOptions: o.CommonBundleCreateOptions,
			}

			ctx, cancel := context.WithTimeout(cmd.Context(), ro.Timeout)
			defer cancel()

			return bundleCreateCmd.Exec(ctx)
		},
	}

	o.AddFlags(cmd)
	return cmd
}

func bundleCreateFromContainer() *cobra.Command {
	o := &options.BundleCreateFromContainerOptions{}

	cmd := &cobra.Command{
		Use:   "create-from-container IMAGE",
		Short: "Create Sigstore protobuf bundles from legacy container attestations",
		Long: `Create Sigstore protobuf bundles from attestations stored in the
legacy tag-based format (.att) for a container image, and attach them to
the image as OCI 1.1 referrers. Bundles that are already attached are skipped.`,
		Example: `  # convert keyless attestations
	cosign bundle create-from-container <IMAGE>

  # convert attestations created with a key
			cosign bundle create-from-container --key cosign.pub <IMAGE>`,
		Args: cobra.ExactArgs(1),
		RunE: func(cmd *cobra.Command, args []string) error {
			bundleCreateFromContainerCmd := &bundle.CreateFromContainerCmd{
				Registry:                  o.Registry,
				CommonBundleCreateOptions: o.CommonBundleCreateOptions,
			}

			ctx, cancel := context.WithTimeout(cmd.Context(), ro.Timeout)
			defer cancel()

			return bundleCreateFromContainerCmd.Exec(ctx, args[0])
		},
	}

	o.AddFlags(cmd)
	return cmd
}

func bundleUpgrade() *cobra.Command {
	o := &options.BundleUpgradeOptions{}

	cmd := &cobra.Command{
		Use:   "upgrade <bundle>",
		Short: "Upgrade a Sigstore protobuf bundle",
		Long:  "Upgrade a Sigstore Protobuf bundle to the latest version. This command only supports standardized bundles.",
		Args:  cobra.ExactArgs(1),
		RunE: func(cmd *cobra.Command, args []string) error {
			bundleUpgradeCmd := &bundle.UpgradeCmd{
				Out:      o.Out,
				RekorURL: o.RekorURL,
			}

			ctx, cancel := context.WithTimeout(cmd.Context(), ro.Timeout)
			defer cancel()

			return bundleUpgradeCmd.Exec(ctx, args[0])
		},
	}

	o.AddFlags(cmd)
	return cmd
}

func bundleInspect() *cobra.Command {
	cmd := &cobra.Command{
		Use:   "inspect BUNDLE",
		Short: "Inspect a Sigstore protobuf bundle",
		Args:  cobra.ExactArgs(1),
		RunE: func(_ *cobra.Command, args []string) error {
			bundleInspectCmd := &bundle.InspectCmd{
				BundlePath: args[0],
			}

			return bundleInspectCmd.Exec()
		},
	}

	return cmd
}

```

### Core Architecture Module: `cmd/cosign/cli/bundle/bundle.go`
```
//
// Copyright 2024 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package bundle

import (
	"context"
	"crypto/x509"
	"encoding/base64"
	"encoding/json"
	"encoding/pem"
	"fmt"
	"os"

	"github.com/secure-systems-lab/go-securesystemslib/dsse"
	"github.com/sigstore/rekor/pkg/generated/client"
	"github.com/sigstore/sigstore/pkg/cryptoutils"
	"github.com/sigstore/sigstore/pkg/signature"

	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/rekor"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/verify"
	"github.com/sigstore/cosign/v4/pkg/cosign"
	"github.com/sigstore/cosign/v4/pkg/cosign/bundle"
	"github.com/sigstore/cosign/v4/pkg/cosign/pivkey"
	"github.com/sigstore/cosign/v4/pkg/cosign/pkcs11key"
	sigs "github.com/sigstore/cosign/v4/pkg/signature"
)

type CreateCmd struct {
	Artifact             string
	AttestationPath      string
	BundlePath           string
	CertificatePath      string
	Out                  string
	RFC3161TimestampPath string
	SignaturePath        string
	options.CommonBundleCreateOptions
}

func (c *CreateCmd) Exec(ctx context.Context) (err error) {
	if c.Artifact == "" {
		return fmt.Errorf("must supply --artifact")
	}

	// We require some signature
	if options.NOf(c.BundlePath, c.SignaturePath) == 0 {
		return fmt.Errorf("must at least supply signature via --bundle or --signature")
	}

	var cert *x509.Certificate
	var envelope dsse.Envelope
	var rekorClient *client.Rekor
	var sigBytes, signedTimestamp []byte
	var sigVerifier signature.Verifier

	if c.BundlePath != "" {
		b, err := cosign.FetchLocalSignedPayloadFromPath(c.BundlePath)
		if err != nil {
			return err
		}

		if c.IgnoreTlog && b.Bundle != nil && len(b.Bundle.SignedEntryTimestamp) > 0 {
			return fmt.Errorf("cannot ignore transparency log when the provided bundle contains a Signed Entry Timestamp")
		}

		if b.Cert != "" {
			certPEM, err := base64.StdEncoding.DecodeString(b.Cert)
			if err != nil {
				return err
			}
			certs, err := cryptoutils.UnmarshalCertificatesFromPEM(certPEM)
			if err != nil {
				return err
			}
			if len(certs) == 0 {
				return fmt.Errorf("no certs found in bundle")
			}
			cert = certs[0]
		}

		if b.Base64Signature != "" {
			// Could be a DSSE envelope or plain signature
			signature, err := base64.StdEncoding.DecodeString(b.Base64Signature)
			if err != nil {
				return err
			}

			// See if DSSE JSON unmashalling succeeds
			err = json.Unmarshal(signature, &envelope)
			if err != nil {
				// Guess that it is a plain signature
				sigBytes = signature
			}
		}
	}

	if c.SignaturePath != "" {
		signatureB64, err := os.ReadFile(c.SignaturePath)
		if err != nil {
			return err
		}

		sigBytes, err = base64.StdEncoding.DecodeString(string(signatureB64))
		if err != nil {
			return err
		}
	}

	if c.RFC3161TimestampPath != "" {
		timestampBytes, err := os.ReadFile(c.RFC3161TimestampPath)
		if err != nil {
			return err
		}

		var rfc3161Timestamp bundle.RFC3161Timestamp
		err = json.Unmarshal(timestampBytes, &rfc3161Timestamp)
		if err != nil {
			return err
		}

		signedTimestamp = rfc3161Timestamp.SignedRFC3161Timestamp
	}

	if c.CertificatePath != "" {
		certBytes, err := os.ReadFile(c.CertificatePath)
		if err != nil {
			return err
		}

		certDecoded, err := base64.StdEncoding.DecodeString(string(certBytes))
		if err != nil {
			return err
		}

		block, _ := pem.Decode(certDecoded)
		if block == nil {
			return fmt.Errorf("unable to decode provided certificate")
		}

		cert, err = x509.ParseCertificate(block.Bytes)
		if err != nil {
			return err
		}
	}

	if c.AttestationPath != "" {
		attestationBytes, err := os.ReadFile(c.AttestationPath)
		if err != nil {
			return err
		}

		err = json.Unmarshal(attestationBytes, &envelope)
		if err != nil {
			return err
		}
	}

	if c.KeyRef != "" {
		sigVerifier, err = sigs.PublicKeyFromKeyRef(ctx, c.KeyRef)
		if err != nil {
			return fmt.Errorf("loading public key: %w", err)
		}
		pkcs11Key, ok := sigVerifier.(*pkcs11key.Key)
		if ok {
			defer pkcs11Key.Close()
		}
	} else if c.Sk {
		sk, err := pivkey.GetKeyWithSlot(c.Slot)
		if err != nil {
			return fmt.Errorf("opening piv token: %w", err)
		}
		defer sk.Close()
		sigVerifier, err = sk.Verifier()
		if err != nil {
			return fmt.Errorf("loading public key from token: %w", err)
		}
	}

	if c.RekorURL != "" {
		rekorClient, err = rekor.NewClient(c.RekorURL)
		if err != nil {
			return err
		}
	}

	bundle, err := verify.AssembleNewBundle(ctx, sigBytes, signedTimestamp, &envelope, c.Artifact, cert, c.IgnoreTlog, sigVerifier, nil, rekorClient)
	if err != nil {
		return err
	}

	bundleBytes, err := bundle.MarshalJSON()
	if err != nil {
		return err
	}

	if c.Out != "" {
		err = os.WriteFile(c.Out, bundleBytes, 0600) // #nosec G703 -- user-supplied output path is intentional
		if err != nil {
			return err
		}
	} else {
		fmt.Println(string(bundleBytes))
	}

	return nil
}

```

### Core Architecture Module: `cmd/cosign/cli/bundle/create_from_container.go`
```
//
// Copyright 2026 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package bundle

import (
	"context"
	"encoding/base64"
	"encoding/json"
	"errors"
	"fmt"

	"github.com/google/go-containerregistry/pkg/name"
	"github.com/secure-systems-lab/go-securesystemslib/dsse"
	protobundle "github.com/sigstore/protobuf-specs/gen/pb-go/bundle/v1"
	"github.com/sigstore/rekor/pkg/generated/client"
	sgbundle "github.com/sigstore/sigstore-go/pkg/bundle"
	"github.com/sigstore/sigstore/pkg/signature"

	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/rekor"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/verify"
	"github.com/sigstore/cosign/v4/internal/ui"
	"github.com/sigstore/cosign/v4/pkg/cosign"
	"github.com/sigstore/cosign/v4/pkg/cosign/pivkey"
	"github.com/sigstore/cosign/v4/pkg/cosign/pkcs11key"
	"github.com/sigstore/cosign/v4/pkg/oci"
	ociremote "github.com/sigstore/cosign/v4/pkg/oci/remote"
	sigs "github.com/sigstore/cosign/v4/pkg/signature"
)

type CreateFromContainerCmd struct {
	Registry options.RegistryOptions
	options.CommonBundleCreateOptions
}

func (c *CreateFromContainerCmd) Exec(ctx context.Context, imageRef string) (err error) {
	ociremoteOpts, err := c.Registry.ClientOpts(ctx)
	if err != nil {
		return fmt.Errorf("constructing client options: %w", err)
	}
	nameOpts := c.Registry.NameOptions()
	if c.Registry.AllowHTTPRegistry || c.Registry.AllowInsecure {
		ociremoteOpts = append(ociremoteOpts, ociremote.WithNameOptions(name.Insecure))
		nameOpts = append(nameOpts, name.Insecure)
	}

	ref, err := name.ParseReference(imageRef, nameOpts...)
	if err != nil {
		return fmt.Errorf("parsing reference: %w", err)
	}
	digest, err := ociremote.ResolveDigest(ref, ociremoteOpts...)
	if err != nil {
		return fmt.Errorf("resolving digest: %w", err)
	}
	se, err := ociremote.SignedEntity(digest, ociremoteOpts...)
	if err != nil {
		return fmt.Errorf("fetching signed entity: %w", err)
	}

	var sigVerifier signature.Verifier
	if c.KeyRef != "" {
		sigVerifier, err = sigs.PublicKeyFromKeyRef(ctx, c.KeyRef)
		if err != nil {
			return fmt.Errorf("loading public key: %w", err)
		}
		pkcs11Key, ok := sigVerifier.(*pkcs11key.Key)
		if ok {
			defer pkcs11Key.Close()
		}
	} else if c.Sk {
		sk, err := pivkey.GetKeyWithSlot(c.Slot)
		if err != nil {
			return fmt.Errorf("opening piv token: %w", err)
		}
		defer sk.Close()
		sigVerifier, err = sk.Verifier()
		if err != nil {
			return fmt.Errorf("loading public key from token: %w", err)
		}
	}

	var rekorClient *client.Rekor
	if !c.IgnoreTlog && c.RekorURL != "" {
		rekorClient, err = rekor.NewClient(c.RekorURL)
		if err != nil {
			return err
		}
	}

	existing, err := existingSignatures(ctx, digest, ociremoteOpts, nameOpts)
	if err != nil {
		return err
	}

	signatures, err := se.Signatures()
	if err != nil {
		return fmt.Errorf("fetching signatures: %w", err)
	}
	sigLayers, err := signatures.Get()
	if err != nil {
		return fmt.Errorf("fetching signatures: %w", err)
	}

	attestations, err := se.Attestations()
	if err != nil {
		return fmt.Errorf("fetching attestations: %w", err)
	}
	attLayers, err := attestations.Get()
	if err != nil {
		return fmt.Errorf("fetching attestations: %w", err)
	}

	if len(sigLayers) != 0 {
		ui.Warnf(ctx, "unable to convert signatures into attestations; skipping")
	}

	if len(attLayers) == 0 {
		return fmt.Errorf("no attestations found for %s", digest.String())
	}

	var converted, skipped int

	for _, layer := range attLayers {
		payload, err := layer.Payload()
		if err != nil {
			return err
		}
		var envelope dsse.Envelope
		if err := json.Unmarshal(payload, &envelope); err != nil {
			return fmt.Errorf("parsing attestation envelope: %w", err)
		}
		if len(envelope.Signatures) == 0 {
			return fmt.Errorf("attestation envelope has no signatures")
		}
		sigBytes, err := base64.StdEncoding.DecodeString(envelope.Signatures[0].Sig)
		if err != nil {
			return err
		}
		if _, ok := existing[string(sigBytes)]; ok {
			skipped++
			continue
		}

		predicateType, err := predicateTypeFromEnvelope(&envelope)
		if err != nil {
			return err
		}

		b, err := c.assemble(ctx, layer, payload, nil, &envelope, sigVerifier, rekorClient)
		if err != nil {
			return fmt.Errorf("assembling attestation bundle: %w", err)
		}
		bundleBytes, err := b.MarshalJSON()
		if err != nil {
			return err
		}
		if err := ociremote.WriteAttestationNewBundleFormat(digest, bundleBytes, predicateType, ociremoteOpts...); err != nil {
			return fmt.Errorf("writing attestation bundle: %w", err)
		}
		existing[string(sigBytes)] = struct{}{}
		converted++
	}

	ui.Infof(ctx, "Converted %d legacy attestation(s) for %s; skipped %d already present", converted, digest.String(), skipped)
	return nil
}

func (c *CreateFromContainerCmd) assemble(ctx context.Context, layer oci.Signature, payload, sigBytes []byte, envelope *dsse.Envelope, sigVerifier signature.Verifier, rekorClient *client.Rekor) (*sgbundle.Bundle, error) {
	cert, err := layer.Cert()
	if err != nil {
		return nil, err
	}
	if cert == nil && sigVerifier == nil {
		return nil, fmt.Errorf("layer has no certificate; supply --key or --sk")
	}

	rekorBundle, err := layer.Bundle()
	if err != nil {
		return nil, err
	}
	if c.IgnoreTlog && rekorBundle != nil && len(rekorBundle.SignedEntryTimestamp) > 0 {
		return nil, fmt.Errorf("cannot ignore transparency log when the legacy signature contains a Signed Entry Timestamp")
	}

	var signedTimestamp []byte
	ts, err := layer.RFC3161Timestamp()
	if err != nil {
		return nil, err
	}
	if ts != nil {
		signedTimestamp = ts.SignedRFC3161Timestamp
	}

	return verify.AssembleNewBundleFromPayload(ctx, payload, sigBytes, signedTimestamp, envelope, cert, c.IgnoreTlog, sigVerifier, nil, rekorClient)
}

// existingSignatures returns the raw signature bytes of bundles already attached as referrers.
func existingSignatures(ctx context.Context, digest name.Digest, ociremoteOpts []ociremote.Option, nameOpts []name.Option) (map[string]struct{}, error) {
	existing := map[string]struct{}{}
	bundles, _, err := cosign.GetBundles(ctx, digest, ociremoteOpts, nameOpts...)
	if err != nil {
		if _, ok := errors.AsType[*cosign.ErrNoMatchingAttestations](err); ok {
			return existing, nil
		}
		return nil, fmt.Errorf("fetching existing bundles: %w", err)
	}
	for _, b := range bundles {
		switch content := b.Content.(type) {
		case *protobundle.Bundle_MessageSignature:
			existing[string(content.MessageSignature.GetSignature())] = struct{}{}
		case *protobundle.Bundle_DsseEnvelope:
			for _, s := range content.DsseEnvelope.GetSignatures() {
				existing[string(s.GetSig())] = struct{}{}
			}
		}
	}
	return existing, nil
}

func predicateTypeFromEnvelope(envelope *dsse.Envelope) (string, error) {
	statementBytes, err := base64.StdEncoding.DecodeString(envelope.Payload)
	if err != nil {
		return "", fmt.Errorf("decoding attestation payload: %w", err)
	}
	var statement struct {
		PredicateType string `json:"predicateType"`
	}
	if err := json.Unmarshal(statementBytes, &statement); err != nil {
		return "", fmt.Errorf("parsing attestation statement: %w", err)
	}
	return statement.PredicateType, nil
}

```

### Core Architecture Module: `cmd/cosign/cli/bundle/upgrade.go`
```
//
// Copyright 2026 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package bundle

import (
	"context"
	"crypto/x509"
	"fmt"
	"os"

	protobundle "github.com/sigstore/protobuf-specs/gen/pb-go/bundle/v1"
	rekor "github.com/sigstore/rekor/pkg/client"
	"github.com/sigstore/rekor/pkg/generated/client"
	"github.com/sigstore/rekor/pkg/generated/client/entries"
	"github.com/sigstore/rekor/pkg/tle"
	"google.golang.org/protobuf/encoding/protojson"

	"github.com/sigstore/cosign/v4/internal/ui"
)

type UpgradeCmd struct {
	Out      string
	RekorURL string
}

func (c *UpgradeCmd) Exec(ctx context.Context, bundlePath string) error {
	data, err := os.ReadFile(bundlePath)
	if err != nil {
		return fmt.Errorf("reading input file: %w", err)
	}

	rekorClient, err := rekor.GetRekorClient(c.RekorURL)
	if err != nil {
		return fmt.Errorf("creating rekor client: %w", err)
	}

	upgradedBundle, err := upgradeBundle(ctx, data, rekorClient)
	if err != nil {
		return fmt.Errorf("upgrading bundle: %w", err)
	}

	if c.Out != "" {
		err = os.WriteFile(c.Out, upgradedBundle, 0600) // #nosec G703 -- user-supplied output path is intentional
		if err != nil {
			return fmt.Errorf("writing upgraded bundle: %w", err)
		}
		ui.Infof(ctx, "Successfully upgraded bundle written to %s", c.Out)
	} else {
		fmt.Println(string(upgradedBundle))
	}

	return nil
}

func upgradeBundle(ctx context.Context, data []byte, rekorClient *client.Rekor) ([]byte, error) {
	var bundle protobundle.Bundle
	if err := protojson.Unmarshal(data, &bundle); err != nil {
		return nil, fmt.Errorf("unmarshaling bundle: %w", err)
	}

	if bundle.VerificationMaterial == nil {
		return nil, fmt.Errorf("bundle is missing verification material")
	}
	if bundle.VerificationMaterial.Content == nil {
		return nil, fmt.Errorf("bundle verification material is missing content (public key or certificate)")
	}

	switch bundle.MediaType {
	case "application/vnd.dev.sigstore.bundle.v0.3+json", "application/vnd.dev.sigstore.bundle+json;version=0.3":
		ui.Infof(ctx, "Bundle is already at v0.3, no upgrade needed.")
		return data, nil
	case "application/vnd.dev.sigstore.bundle+json;version=0.1":
		ui.Infof(ctx, "Upgrading from v0.1 to v0.3...")
	case "application/vnd.dev.sigstore.bundle+json;version=0.2":
		ui.Infof(ctx, "Upgrading from v0.2 to v0.3...")
	default:
		return nil, fmt.Errorf("unsupported bundle version: %s", bundle.MediaType)
	}

	if chainContent, ok := bundle.VerificationMaterial.Content.(*protobundle.VerificationMaterial_X509CertificateChain); ok {
		certChain := chainContent.X509CertificateChain.Certificates
		if len(certChain) > 0 {
			ui.Infof(ctx, "Truncating certificate chain to only the leaf certificate...")
			for i, cert := range certChain {
				parsedCert, err := x509.ParseCertificate(cert.RawBytes)
				if err != nil {
					ui.Infof(ctx, "  Certificate %d: <unable to parse: %v>", i, err)
					continue
				}

				var identity string
				if len(parsedCert.EmailAddresses) > 0 {
					identity = parsedCert.EmailAddresses[0]
				} else if len(parsedCert.URIs) > 0 {
					identity = parsedCert.URIs[0].String()
				} else if s := parsedCert.Subject.String(); s != "" {
					identity = s
				} else {
					identity = "<none>"
				}
				ui.Infof(ctx, "  Certificate %d Identity: %s", i, identity)
			}
			bundle.VerificationMaterial.Content = &protobundle.VerificationMaterial_Certificate{
				Certificate: certChain[0],
			}
		}
	}

	for i, entry := range bundle.VerificationMaterial.TlogEntries {
		if entry.InclusionPromise != nil && entry.InclusionProof == nil {
			ui.Infof(ctx, "Fetching missing inclusion proof from Rekor for log index %d...", entry.LogIndex)

			params := entries.NewGetLogEntryByIndexParams()
			params.SetLogIndex(entry.LogIndex)

			resp, err := rekorClient.Entries.GetLogEntryByIndexContext(ctx, params)
			if err != nil {
				return nil, fmt.Errorf("fetching log entry by index: %w", err)
			}

			if len(resp.Payload) != 1 {
				return nil, fmt.Errorf("expected exactly 1 entry from Rekor for index %d, got %d", entry.LogIndex, len(resp.Payload))
			}

			for _, e := range resp.Payload {
				protoEntry, err := tle.GenerateTransparencyLogEntry(e)
				if err != nil {
					return nil, fmt.Errorf("generating proto entry: %w", err)
				}
				bundle.VerificationMaterial.TlogEntries[i] = protoEntry
			}
		}
	}

	bundle.MediaType = "application/vnd.dev.sigstore.bundle.v0.3+json"

	out, err := protojson.Marshal(&bundle)
	if err != nil {
		return nil, fmt.Errorf("marshaling bundle: %w", err)
	}

	return out, nil
}

```

### Core Architecture Module: `cmd/cosign/cli/clean.go`
```
//
// Copyright 2021 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package cli

import (
	"context"
	"errors"
	"fmt"
	"net/http"
	"os"

	"github.com/google/go-containerregistry/pkg/name"
	"github.com/google/go-containerregistry/pkg/v1/remote"
	"github.com/google/go-containerregistry/pkg/v1/remote/transport"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
	"github.com/sigstore/cosign/v4/internal/ui"
	"github.com/sigstore/cosign/v4/pkg/cosign/bundle"
	ociremote "github.com/sigstore/cosign/v4/pkg/oci/remote"
	"github.com/spf13/cobra"
)

func Clean() *cobra.Command {
	c := &options.CleanOptions{}

	cmd := &cobra.Command{
		Use:              "clean",
		Short:            "Remove all signatures from an image",
		Example:          "  cosign clean <IMAGE>",
		Args:             cobra.ExactArgs(1),
		PersistentPreRun: options.BindViper,
		RunE: func(cmd *cobra.Command, args []string) error {
			return CleanCmd(cmd.Context(), c.Registry, c.CleanType, args[0], c.Force)
		},
	}

	c.AddFlags(cmd)
	return cmd
}

func CleanCmd(ctx context.Context, regOpts options.RegistryOptions, cleanType options.CleanType, imageRef string, force bool) error {
	if !force {
		ui.Warnf(ctx, prompt(cleanType)) //nolint:govet // practically const
		if err := ui.ConfirmContinue(ctx); err != nil {
			return err
		}
	}
	ref, err := name.ParseReference(imageRef, regOpts.NameOptions()...)
	if err != nil {
		return err
	}

	remoteOpts := regOpts.GetRegistryClientOpts(ctx)
	ociRemoteOpts, err := regOpts.ClientOpts(ctx)
	if err != nil {
		return err
	}

	sigRef, err := ociremote.SignatureTag(ref, ociRemoteOpts...)
	if err != nil {
		return err
	}

	attRef, err := ociremote.AttestationTag(ref, ociRemoteOpts...)
	if err != nil {
		return err
	}

	sbomRef, err := ociremote.SBOMTag(ref, ociRemoteOpts...)
	if err != nil {
		return err
	}

	referrerRefs := []name.Reference{}
	digest, ok := ref.(name.Digest)
	if !ok {
		var err error
		digest, err = ociremote.ResolveDigest(ref, ociRemoteOpts...)
		if err != nil {
			return fmt.Errorf("resolving digest: %w", err)
		}
	}
	targetRepo := ref.Context()
	if overrideRepo := ociremote.TargetRepositoryFromOptions(ociRemoteOpts...); (overrideRepo != name.Repository{}) {
		targetRepo = overrideRepo
	}
	idx, err := remote.Referrers(targetRepo.Digest(digest.DigestStr()), remoteOpts...)
	if err != nil {
		return err
	}
	if idx != nil {
		// Delete manifest
		imgDigest, err := idx.Digest()
		if err != nil {
			return err
		}
		referrerDigestStr := fmt.Sprintf("%s@%s", targetRepo.Name(), imgDigest.String())
		referrerDigest, err := name.NewDigest(referrerDigestStr, regOpts.NameOptions()...)
		if err != nil {
			return err
		}
		referrerRefs = append(referrerRefs, referrerDigest)

		// Delete layers in the manifest
		idxManifest, err := idx.IndexManifest()
		if err != nil {
			return err
		}
		if idxManifest != nil {
			for _, manifest := range idxManifest.Manifests {
				layerDigestStr := fmt.Sprintf("%s@%s", targetRepo.Name(), manifest.Digest.String())
				layerDigest, err := name.NewDigest(layerDigestStr, regOpts.NameOptions()...)
				if err != nil {
					return err
				}
				layerImage, err := remote.Image(layerDigest, remoteOpts...)
				if err != nil {
					return err
				}
				layerManifest, err := layerImage.Manifest()
				if err != nil {
					return err
				}
				if layerManifest != nil {
					if layerManifest.Config.ArtifactType == bundle.BundleV03MediaType {
						referrerRefs = append(referrerRefs, layerDigest)
					}
				}
			}
		}
	}

	var cleanTags []name.Reference
	switch cleanType {
	case options.CleanTypeSignature:
		cleanTags = []name.Reference{sigRef}
		if len(referrerRefs) > 0 {
			ui.Warnf(ctx, "image has referrers, consider using --type referrer")
		}
	case options.CleanTypeSbom:
		cleanTags = []name.Reference{sbomRef}
	case options.CleanTypeAttestation:
		cleanTags = []name.Reference{attRef}
		if len(referrerRefs) > 0 {
			ui.Warnf(ctx, "image has referrers, consider using --type referrer")
		}
	case options.CleanTypeReferrer:
		cleanTags = referrerRefs
	case options.CleanTypeAll:
		cleanTags = append([]name.Reference{sigRef, attRef, sbomRef}, referrerRefs...)
	default:
		return errors.New("invalid CleanType value")
	}

	for _, t := range cleanTags {
		if err := remote.Delete(t, remoteOpts...); err != nil {
			var te *transport.Error
			switch {
			case errors.As(err, &te) && te.StatusCode == http.StatusNotFound:
				// If the tag doesn't exist, some registries may
				// respond with a 404, which shouldn't be considered an
				// error.
			case errors.As(err, &te) && te.StatusCode == http.StatusBadRequest:
				// Docker registry >=v2.3 requires does not allow deleting the OCI object name directly, must use the digest instead.
				// See https://github.com/distribution/distribution/blob/main/docs/content/spec/api.md#deleting-an-image
				tTag, ok := t.(name.Tag)
				if ok {
					if err := deleteByDigest(tTag, remoteOpts...); err != nil {
						if errors.As(err, &te) && te.StatusCode == http.StatusNotFound { //nolint: revive
						} else {
							fmt.Fprintf(os.Stderr, "could not delete %s by digest from %s:\n%v\n", t, imageRef, err)
						}
					} else {
						fmt.Fprintf(os.Stderr, "Removed %s from %s\n", t, imageRef)
					}
				}
			default:
				fmt.Fprintf(os.Stderr, "could not delete %s from %s:\n%v\n", t, imageRef, err)
			}
		} else {
			fmt.Fprintf(os.Stderr, "Removed %s from %s\n", t, imageRef)
		}
	}

	return nil
}

func deleteByDigest(tag name.Tag, opts ...remote.Option) error {
	digestTag, err := ociremote.DockerContentDigest(tag, ociremote.WithRemoteOptions(opts...))
	if err != nil {
		return err
	}
	return remote.Delete(digestTag, opts...)
}

func prompt(cleanType options.CleanType) string {
	switch cleanType {
	case options.CleanTypeSignature:
		return "this will remove all signatures from the image"
	case options.CleanTypeSbom:
		return "this will remove all SBOMs from the image"
	case options.CleanTypeAttestation:
		return "this will remove all attestations from the image"
	case options.CleanTypeReferrer:
		return "this will remove all referrer attestations and/or signatures from the image"
	case options.CleanTypeAll:
		return "this will remove all signatures, SBOMs and attestations from the image"
	}
	panic("invalid CleanType value")
}

```

### Core Architecture Module: `cmd/cosign/cli/commands.go`
```
//
// Copyright 2021 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package cli

import (
	"fmt"
	"os"

	cranecmd "github.com/google/go-containerregistry/cmd/crane/cmd"
	"github.com/google/go-containerregistry/pkg/logs"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
	"github.com/sigstore/cosign/v4/cmd/cosign/cli/templates"
	"github.com/spf13/cobra"
	"github.com/spf13/pflag"
	cobracompletefig "github.com/withfig/autocomplete-tools/integrations/cobra"
	"sigs.k8s.io/release-utils/version"
)

var (
	ro = &options.RootOptions{}
)

func normalizeCertificateFlags(_ *pflag.FlagSet, name string) pflag.NormalizedName {
	switch name {
	case "cert":
		name = "certificate"
	case "cert-email":
		name = "certificate-email"
	case "cert-chain":
		name = "certificate-chain"
	case "cert-oidc-issuer":
		name = "certificate-oidc-issuer"
	case "output-cert":
		name = "output-certificate"
	case "cert-identity":
		name = "certificate-identity"
	}
	return pflag.NormalizedName(name)
}

func New() *cobra.Command {
	var (
		out, stdout *os.File
	)

	cmd := &cobra.Command{
		Use:               "cosign",
		Short:             "A tool for Container Signing, Verification and Storage in an OCI registry",
		DisableAutoGenTag: true,
		SilenceUsage:      true, // Don't show usage on errors
		PersistentPreRunE: func(cmd *cobra.Command, _ []string) error {
			if ro.OutputFile != "" {
				var err error
				out, err = os.Create(ro.OutputFile)
				if err != nil {
					return fmt.Errorf("error creating output file %s: %w", ro.OutputFile, err)
				}
				stdout = os.Stdout
				os.Stdout = out // TODO: don't do this.
				cmd.SetOut(out)
			}

			if ro.Verbose {
				logs.Debug.SetOutput(os.Stderr)
			}

			return nil
		},
		PersistentPostRun: func(_ *cobra.Command, _ []string) {
			if out != nil {
				_ = out.Close()
			}
			os.Stdout = stdout
		},
	}
	ro.AddFlags(cmd)

	templates.SetCustomUsageFunc(cmd)

	// Add sub-commands.
	cmd.AddCommand(Attest())
	cmd.AddCommand(AttestBlob())
	cmd.AddCommand(Bundle())
	cmd.AddCommand(Clean())
	cmd.AddCommand(Debug())
	cmd.AddCommand(Tree())
	cmd.AddCommand(Completion())
	cmd.AddCommand(Copy())
	cmd.AddCommand(Download())
	cmd.AddCommand(GenerateKeyPair())
	cmd.AddCommand(ImportKeyPair())
	cmd.AddCommand(Initialize())
	cmd.AddCommand(Load())
	cmd.AddCommand(Manifest())
	cmd.AddCommand(PIVTool())
	cmd.AddCommand(PKCS11Tool())
	cmd.AddCommand(PublicKey())
	cmd.AddCommand(Save())
	cmd.AddCommand(Sign())
	cmd.AddCommand(SignBlob())
	cmd.AddCommand(Upload())
	cmd.AddCommand(Verify())
	cmd.AddCommand(VerifyAttestation())
	cmd.AddCommand(VerifyBlob())
	cmd.AddCommand(VerifyBlobAttestation())
	cmd.AddCommand(Triangulate())
	cmd.AddCommand(TrustedRoot())
	cmd.AddCommand(SigningConfig())
	cmd.AddCommand(Env())
	cmd.AddCommand(version.WithFont("starwars"))

	cmd.AddCommand(cranecmd.NewCmdAuthLogin("cosign"))

	cmd.SetGlobalNormalizationFunc(normalizeCertificateFlags)
	cmd.AddCommand(cobracompletefig.CreateCompletionSpecCommand())

	return cmd
}

```

### Core Architecture Module: `cmd/cosign/cli/completion.go`
```
//
// Copyright 2021 The Sigstore Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package cli

import (
	"os"

	"github.com/spf13/cobra"
)

func Completion() *cobra.Command {
	completionCmd := &cobra.Command{
		Use:   "completion [bash|zsh|fish|powershell]",
		Short: "Generate completion script",
		Long: `To load completions:
Bash:
  $ source <(cosign completion bash)
  # To load completions for each session, execute once:
  # Linux:
  $ cosign completion bash > /etc/bash_completion.d/cosign
  # macOS:
  $ cosign completion bash > /usr/local/etc/bash_completion.d/cosign
Zsh:
  # If shell completion is not already enabled in your environment,
  # you will need to enable it.  You can execute the following once:
  $ echo "autoload -U compinit; compinit" >> ~/.zshrc
  # To load completions for each session, execute once:
  $ cosign completion zsh > "${fpath[1]}/_cosign"
  # You will need to start a new shell for this setup to take effect.
fish:
  $ cosign completion fish | source
  # To load completions for each session, execute once:
  $ cosign completion fish > ~/.config/fish/completions/cosign.fish
PowerShell:
  PS> cosign completion powershell | Out-String | Invoke-Expression
  # To load completions for every new session, run:
  PS> cosign completion powershell > cosign.ps1
  # and source this file from your PowerShell profile.
`,
		DisableFlagsInUseLine: true,
		ValidArgs:             []string{"bash", "zsh", "fish", "powershell"},
		Args:                  cobra.MatchAll(cobra.ExactArgs(1), cobra.OnlyValidArgs),
		Run: func(cmd *cobra.Command, args []string) {
			switch args[0] {
			case "bash":
				_ = cmd.Root().GenBashCompletion(os.Stdout)
			case "zsh":
				_ = cmd.Root().GenZshCompletion(os.Stdout)
			case "fish":
				_ = cmd.Root().GenFishCompletion(os.Stdout, true)
			case "powershell":
				_ = cmd.Root().GenPowerShellCompletionWithDesc(os.Stdout)
			}
		},
	}

	return completionCmd
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5292** (2026-12-10): **fix: cosign env drops unregistered variable values containing '='**
  *Symptoms*: ## Describe the bug In `cmd/cosign/cli/env.go`, `printEnv` parses environment entries with `strings.Split(e, "=")` and only reads the value when `len(envSplit) == 2`:  ```go envSplit := strings.Split(e, "=") key := envSplit[0] ... val := "" if len(envSplit) == 2 {     val = envSplit[1] } ```  When an unregistered environment variable with a `COSIGN_`, `SIGSTORE_`, or `TUF_` prefix has a value containing `=` (such as a URL with query parameters or a base64-encoded string), `len(envSplit)` is greater than 2 and `val` is left empty: - With `--show-sensitive-values`: prints `KEY=` instead of `KEY=<value>`. - Without `--show-sensitive-values`: prints `KEY=` instead of `KEY=******`, making a set variable look unset.  ## Steps to reproduce 1. Set an unregistered `COSIGN_*` variable whose value contains `=`, e.g. `COSIGN_CUSTOM_URL="https://example.com/?a=b"`. 2. Run `cosign env` and `cosign env --show-sensitive-values`. 3. Observe both print `COSIGN_CUSTOM_URL=` instead of `COSIGN_CUSTOM_URL=******` and `COSIGN_CUSTOM_URL=https://example.com/?a=b`.  ## Expected behavior `printEnv` should split only on the first `=` (e.g., via `strings.Cut(e, "=")`), preserving values that contain `=`.

- **Issue #5084** (2026-09-20): **Update golang.org/x/crypto to 0.55 - CVE-2026-56854**
  *Symptoms*: **Description**  go.mod contains package golang.org/x/crypto in version 0.53. Since crypto in version < 0.55 are having critical [CVE-2026-56854](https://www.strix.ai/cve/CVE-2026-56854), please update it's version to 0.55.  **Version**  3.1.3 
  **Post-Mortem & Fix Analysis**:
  > I found a PR which will resolve this issue when it's merged: https://github.com/sigstore/cosign/pull/5082
  > I'd like to work on this.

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

### Incident Patch 1: `f2d5b2a4` (2026-12-11)
**Commit Message**: remove generate command

Signed-off-by: Eric Pickard <[REDACTED_EMAIL]>

**File**: `README.md` (modified, +0/-2)
```diff
@@ -414,8 +414,6 @@ That looks like:
 }
 ```
 
-**Note:** This can be generated for an image reference using `cosign generate $IMAGE_URI_DIGEST`.
-
 I'm happy to switch this format to something else if it makes sense.
 See https://github.com/notaryproject/notation/issues/40 for one option.
 
```

**File**: `cmd/cosign/cli/commands.go` (modified, +0/-1)
```diff
@@ -100,7 +100,6 @@ func New() *cobra.Command {
 	cmd.AddCommand(Completion())
 	cmd.AddCommand(Copy())
 	cmd.AddCommand(Download())
-	cmd.AddCommand(Generate())
 	cmd.AddCommand(GenerateKeyPair())
 	cmd.AddCommand(ImportKeyPair())
 	cmd.AddCommand(Initialize())
```

**File**: `cmd/cosign/cli/generate.go` (removed, +0/-58)
```diff
@@ -1,58 +0,0 @@
-//
-// Copyright 2021 The Sigstore Authors.
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-package cli
-
-import (
-	"github.com/sigstore/cosign/v4/cmd/cosign/cli/generate"
-	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
-	"github.com/spf13/cobra"
-)
-
-func Generate() *cobra.Command {
-	o := &options.GenerateOptions{}
-
-	cmd := &cobra.Command{
-		Use:   "generate",
-		Short: "Generates (unsigned) signature payloads from the supplied container image",
-		Long: `Generates an unsigned payload from the supplied container image and flags.
-This payload matches the one generated by the "cosign sign" command and can be used if you need
-to sign payloads with your own tooling or algorithms.`,
-		Deprecated: "generate will be removed in v4.0.0 (see https://github.com/sigstore/cosign/issues/4696). Instead, please use in-toto tooling",
-		Example: `  cosign generate [--a key=value] <image uri>
-
-  # Generate a simple payload for an image
-  cosign generate <IMAGE>
-
-  # Generate a payload with specific annotations
-  cosign generate -a foo=bar <IMAGE>
-
-  # Use this payload in another tool
-  gpg --output image.sig --detach-sig <(cosign generate <IMAGE>)`,
-
-		Args:             cobra.ExactArgs(1),
-		PersistentPreRun: options.BindViper,
-		RunE: func(cmd *cobra.Command, args []string) error {
-			annotationMap, err := o.AnnotationsMap()
-			if err != nil {
-				return err
-			}
-			return generate.GenerateCmd(cmd.Context(), o.Registry, args[0], annotationMap.Annotations, cmd.OutOrStdout())
-		},
-	}
-
-	o.AddFlags(cmd)
-	return cmd
-}
```

**File**: `cmd/cosign/cli/generate/generate.go` (removed, +0/-53)
```diff
@@ -1,53 +0,0 @@
-//
-// Copyright 2021 The Sigstore Authors.
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-package generate
-
-import (
-	"context"
-	"io"
-
-	"github.com/google/go-containerregistry/pkg/name"
-	"github.com/sigstore/cosign/v4/cmd/cosign/cli/options"
-	ociremote "github.com/sigstore/cosign/v4/pkg/oci/remote"
-	"github.com/sigstore/sigstore/pkg/signature/payload"
-)
-
-// nolint
-func GenerateCmd(ctx context.Context, regOpts options.RegistryOptions, imageRef string, annotations map[string]any, w io.Writer) error {
-	ref, err := name.ParseReference(imageRef, regOpts.NameOptions()...)
-	if err != nil {
-		return err
-	}
-	ociremoteOpts, err := regOpts.ClientOpts(ctx)
-	if err != nil {
-		return err
-	}
-	digest, err := ociremote.ResolveDigest(ref, ociremoteOpts...)
-	if err != nil {
-		return err
-	}
-	// Overwrite "ref" with a digest to avoid a race where we use a tag
-	// multiple times, and it potentially points to different things at
-	// each access.
-	ref = digest
-
-	json, err := (&payload.Cosign{Image: digest, Annotations: annotations}).MarshalJSON()
-	if err != nil {
-		return err
-	}
-	_, err = w.Write(json)
-	return err
-}
```

**File**: `cmd/cosign/cli/options/generate.go` (removed, +0/-34)
```diff
@@ -1,34 +0,0 @@
-//
-// Copyright 2021 The Sigstore Authors.
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-package options
-
-import (
-	"github.com/spf13/cobra"
-)
-
-// GenerateOptions is the top level wrapper for the generate command.
-type GenerateOptions struct {
-	AnnotationOptions
-	Registry RegistryOptions
-}
-
-var _ Interface = (*GenerateOptions)(nil)
-
-// AddFlags implements Interface
-func (o *GenerateOptions) AddFlags(cmd *cobra.Command) {
-	o.AnnotationOptions.AddFlags(cmd)
-	o.Registry.AddFlags(cmd)
-}
```

**File**: `test/e2e_test.go` (modified, +0/-27)
```diff
@@ -83,7 +83,6 @@ import (
 	"github.com/sigstore/sigstore-go/pkg/root"
 	"github.com/sigstore/sigstore/pkg/cryptoutils"
 	"github.com/sigstore/sigstore/pkg/signature"
-	"github.com/sigstore/sigstore/pkg/signature/payload"
 	tsaclient "github.com/sigstore/timestamp-authority/v2/pkg/client"
 	tsatimestamp "github.com/sigstore/timestamp-authority/v2/pkg/generated/client/timestamp"
 	"google.golang.org/protobuf/encoding/protojson"
@@ -3325,32 +3324,6 @@ func TestSignBlobRFC3161Timestamp(t *testing.T) {
 	must(verifyBlobCmd.Exec(ctx, bp), t)
 }
 
-func TestGenerate(t *testing.T) {
-	repo, stop := reg(t)
-	defer stop()
-
-	imgName := path.Join(repo, "cosign-e2e")
-	_, desc, cleanup := mkimage(t, imgName)
-	defer cleanup()
-
-	// Generate the payload for the image, and check the digest.
-	b := bytes.Buffer{}
-	must(generate.GenerateCmd(context.Background(), options.RegistryOptions{}, imgName, nil, &b), t)
-	ss := payload.SimpleContainerImage{}
-	must(json.Unmarshal(b.Bytes(), &ss), t)
-
-	equals(desc.Digest.String(), ss.Critical.Image.DockerManifestDigest, t)
-
-	// Now try with some annotations.
-	b.Reset()
-	a := map[string]interface{}{"foo": "bar"}
-	must(generate.GenerateCmd(context.Background(), options.RegistryOptions{}, imgName, a, &b), t)
-	must(json.Unmarshal(b.Bytes(), &ss), t)
-
-	equals(desc.Digest.String(), ss.Critical.Image.DockerManifestDigest, t)
-	equals(ss.Optional["foo"], "bar", t)
-}
-
 func TestSaveLoad(t *testing.T) {
 	tests := []struct {
 		description     string
```

---

### Incident Patch 2: `29f0f768` (2026-12-16)
**Commit Message**: Remove legacy trusted root environment variables (#5300)

* Remove legacy trusted root environment variables

Signed-off-by: Aaron Lew <[REDACTED_EMAIL]>

* Reject removed SIGSTORE_* env vars during verification

Signed-off-by: Aaron Lew <[REDACTED_EMAIL]>

* Skip removed verification env vars in cosign env

Signed-off-by: Aaron Lew <[REDACTED_EMAIL]>

---------

Signed-off-by: Aaron Lew <[REDACTED_EMAIL]>

**File**: `.golangci.yml` (modified, +1/-1)
```diff
@@ -86,7 +86,7 @@ linters:
       - linters:
           - staticcheck
         # Newly deprecated packages in github.com/sigstore/sigstore v1.10.9 awaiting migration to sigstore-go
-        text: "SA1019: github.com/sigstore/sigstore/pkg/(tuf|fulcioroots|cryptoutils/goodkey) is deprecated"
+        text: "SA1019: github.com/sigstore/sigstore/pkg/(tuf|cryptoutils/goodkey) is deprecated"
       - linters:
           - revive
         path: cmd/cosign/errors/
```

**File**: `cmd/cosign/cli/env.go` (modified, +5/-0)
```diff
@@ -117,6 +117,11 @@ func printEnv(envVars map[env.Variable]env.VariableOpts,
 					continue
 				}
 
+				// Skip removed verification environment variables so we don't imply they still work
+				if options.IsRemovedVerifyEnv(key) {
+					continue
+				}
+
 				nonRegEnv[key] = val
 			}
 		}
```

**File**: `cmd/cosign/cli/env_test.go` (modified, +40/-0)
```diff
@@ -105,6 +105,17 @@ COSIGN_TEST3=https://example.com/?a=b
 	expectedWithNonRegisteredEnvValueWithEqualsHidden = `COSIGN_TEST1=abcd
 COSIGN_TEST2=
 COSIGN_TEST3=******
+`
+
+	expectedWithUnregisteredSigstoreEnv = `# COSIGN_TEST1 is the first test variable
+# Expects: test1 value
+COSIGN_TEST1=abcd
+# COSIGN_TEST2 is the second test variable
+# Expects: test2 value
+COSIGN_TEST2=
+# Environment variables below are not registered with cosign,
+# but might still influence cosign's behavior.
+SIGSTORE_NO_CACHE=1
 `
 )
 
@@ -313,6 +324,35 @@ func TestPrintEnv(t *testing.T) {
 			showSensitiveValues: false,
 			expectedOutput:      expectedWithNonRegisteredEnvValueWithEqualsHidden,
 		},
+		{
+			name: "skip removed verification environment variables",
+			environmentVariables: map[string]string{
+				"COSIGN_TEST1":                    "abcd",
+				"COSIGN_TEST2":                    "",
+				"SIGSTORE_CT_LOG_PUBLIC_KEY_FILE": "/path/to/ctfe.pub",
+				"SIGSTORE_ROOT_FILE":              "/path/to/root.pem",
+				"SIGSTORE_REKOR_PUBLIC_KEY":       "/path/to/rekor.pub",
+				"SIGSTORE_TSA_CERTIFICATE_FILE":   "/path/to/tsa.pem",
+				"COSIGN_INSECURE_IGNORE_TLOG":     "true",
+			},
+			registeredVariables: variables,
+			showDescriptions:    true,
+			showSensitiveValues: true,
+			expectedOutput:      expectedWithDescription,
+		},
+		{
+			name: "skip removed variables while printing other unregistered SIGSTORE_ variables",
+			environmentVariables: map[string]string{
+				"COSIGN_TEST1":       "abcd",
+				"COSIGN_TEST2":       "",
+				"SIGSTORE_ROOT_FILE": "/path/to/root.pem",
+				"SIGSTORE_NO_CACHE":  "1",
+			},
+			registeredVariables: variables,
+			showDescriptions:    true,
+			showSensitiveValues: true,
+			expectedOutput:      expectedWithUnregisteredSigstoreEnv,
+		},
 	}
 
 	for _, tt := range tests {
```

**File**: `cmd/cosign/cli/options/verify.go` (modified, +27/-10)
```diff
@@ -85,21 +85,38 @@ func (o *CommonVerifyOptions) ResolveThresholds(flags *pflag.FlagSet) error {
 	return nil
 }
 
-// removedVerifyEnv lists environment variables for verify flags removed in
-// v4, with the setting that replaces a true value. Viper only binds
-// variables for registered flags, so without this check a leftover
-// COSIGN_USE_SIGNED_TIMESTAMPS=true would silently stop requiring signed
-// timestamps.
-var removedVerifyEnv = []struct{ name, replacement string }{
-	{"COSIGN_INSECURE_IGNORE_TLOG", "COSIGN_REKOR_THRESHOLD=0"},
-	{"COSIGN_PRIVATE_INFRASTRUCTURE", "COSIGN_REKOR_THRESHOLD=0"},
-	{"COSIGN_USE_SIGNED_TIMESTAMPS", "COSIGN_TIMESTAMP_THRESHOLD=1"},
+const trustedRootMigrationMsg = "use --trusted-root (created with 'cosign trusted-root create') or TUF instead, and unset it"
+
+// removedVerifyEnv lists verification environment variables removed in v4,
+// with migration guidance for each. Without this check, leftover variables
+// would be silently ignored (e.g., COSIGN_USE_SIGNED_TIMESTAMPS=true would
+// stop requiring signed timestamps, and SIGSTORE_* trust-root overrides would
+// silently fall back to the public-good TUF root).
+var removedVerifyEnv = []struct{ name, message string }{
+	{"COSIGN_INSECURE_IGNORE_TLOG", "if it is true, set COSIGN_REKOR_THRESHOLD=0 instead; otherwise unset it"},
+	{"COSIGN_PRIVATE_INFRASTRUCTURE", "if it is true, set COSIGN_REKOR_THRESHOLD=0 instead; otherwise unset it"},
+	{"COSIGN_USE_SIGNED_TIMESTAMPS", "if it is true, set COSIGN_TIMESTAMP_THRESHOLD=1 instead; otherwise unset it"},
+	{"SIGSTORE_CT_LOG_PUBLIC_KEY_FILE", trustedRootMigrationMsg},
+	{"SIGSTORE_ROOT_FILE", trustedRootMigrationMsg},
+	{"SIGSTORE_REKOR_PUBLIC_KEY", trustedRootMigrationMsg},
+	{"SIGSTORE_TSA_CERTIFICATE_FILE", trustedRootMigrationMsg},
+}
+
+// IsRemovedVerifyEnv reports whether name is a verification environment
+// variable that was removed in v4.
+func IsRemovedVerifyEnv(name string) bool {
+	for _, v := range removedVerifyEnv {
+		if v.name == name {
+			return true
+		}
+	}
+	return false
 }
 
 func checkRemovedVerifyEnv() error {
 	for _, v := range removedVerifyEnv {
 		if _, ok := os.LookupEnv(v.name); ok { //nolint:forbidigo // removed variables are not registered in pkg/cosign/env
-			return fmt.Errorf("%s is no longer supported: if it is true, set %s instead; otherwise unset it", v.name, v.replacement)
+			return fmt.Errorf("%s is no longer supported: %s", v.name, v.message)
 		}
 	}
 	return nil
```

**File**: `cmd/cosign/cli/options/verify_test.go` (modified, +38/-8)
```diff
@@ -108,23 +108,53 @@ func TestResolveThresholds(t *testing.T) {
 }
 
 func TestResolveThresholdsRemovedEnv(t *testing.T) {
-	for _, name := range []string{
-		"COSIGN_INSECURE_IGNORE_TLOG",
-		"COSIGN_PRIVATE_INFRASTRUCTURE",
-		"COSIGN_USE_SIGNED_TIMESTAMPS",
+	for _, tc := range []struct {
+		name         string
+		value        string
+		wantContains string
+	}{
+		{"COSIGN_INSECURE_IGNORE_TLOG", "true", "COSIGN_REKOR_THRESHOLD=0"},
+		{"COSIGN_PRIVATE_INFRASTRUCTURE", "true", "COSIGN_REKOR_THRESHOLD=0"},
+		{"COSIGN_USE_SIGNED_TIMESTAMPS", "true", "COSIGN_TIMESTAMP_THRESHOLD=1"},
+		{"SIGSTORE_CT_LOG_PUBLIC_KEY_FILE", "/path/to/ctfe.pub", "--trusted-root"},
+		{"SIGSTORE_ROOT_FILE", "/path/to/root.pem", "--trusted-root"},
+		{"SIGSTORE_REKOR_PUBLIC_KEY", "/path/to/rekor.pub", "--trusted-root"},
+		{"SIGSTORE_TSA_CERTIFICATE_FILE", "/path/to/tsa.pem", "--trusted-root"},
 	} {
-		t.Run(name, func(t *testing.T) {
-			t.Setenv(name, "true")
+		t.Run(tc.name, func(t *testing.T) {
+			t.Setenv(tc.name, tc.value)
 			o := &CommonVerifyOptions{}
 			cmd := &cobra.Command{}
 			o.AddFlags(cmd)
 			if err := cmd.ParseFlags(nil); err != nil {
 				t.Fatal(err)
 			}
 			err := o.ResolveThresholds(cmd.Flags())
-			if err == nil || !strings.Contains(err.Error(), name) {
-				t.Fatalf("expected error naming %s, got %v", name, err)
+			if err == nil || !strings.Contains(err.Error(), tc.name) || !strings.Contains(err.Error(), tc.wantContains) {
+				t.Fatalf("expected error naming %s and %s, got %v", tc.name, tc.wantContains, err)
 			}
 		})
 	}
 }
+
+func TestIsRemovedVerifyEnv(t *testing.T) {
+	for _, tc := range []struct {
+		name string
+		want bool
+	}{
+		{"COSIGN_INSECURE_IGNORE_TLOG", true},
+		{"COSIGN_PRIVATE_INFRASTRUCTURE", true},
+		{"COSIGN_USE_SIGNED_TIMESTAMPS", true},
+		{"SIGSTORE_CT_LOG_PUBLIC_KEY_FILE", true},
+		{"SIGSTORE_ROOT_FILE", true},
+		{"SIGSTORE_REKOR_PUBLIC_KEY", true},
+		{"SIGSTORE_TSA_CERTIFICATE_FILE", true},
+		{"SIGSTORE_ID_TOKEN", false},
+		{"SIGSTORE_NO_CACHE", false},
+		{"COSIGN_REPOSITORY", false},
+	} {
+		if got := IsRemovedVerifyEnv(tc.name); got != tc.want {
+			t.Errorf("IsRemovedVerifyEnv(%q) = %v, want %v", tc.name, got, tc.want)
+		}
+	}
+}
```

**File**: `cmd/cosign/cli/verify/common_test.go` (modified, +0/-4)
```diff
@@ -47,10 +47,6 @@ func setBrokenTrustedRootTUFEnv(t *testing.T) {
 	t.Setenv(env.VariableTUFRootDir.String(), t.TempDir())
 	t.Setenv(env.VariableTUFMirror.String(), "https://example.com/tuf")
 	t.Setenv(env.VariableTUFRootJSON.String(), filepath.Join(t.TempDir(), "missing-root.json"))
-	t.Setenv(env.VariableSigstoreCTLogPublicKeyFile.String(), "")
-	t.Setenv(env.VariableSigstoreRootFile.String(), "")
-	t.Setenv(env.VariableSigstoreRekorPublicKey.String(), "")
-	t.Setenv(env.VariableSigstoreTSACertificateFile.String(), "")
 }
 
 func TestVerifyOfflineWithKey(t *testing.T) {
```

**File**: `internal/pkg/cosign/fulcio/fulcioroots/fulcioroots.go` (removed, +0/-104)
```diff
@@ -1,104 +0,0 @@
-//
-// Copyright 2021 The Sigstore Authors.
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-package fulcioroots
-
-import (
-	"bytes"
-	"crypto/x509"
-	"fmt"
-	"os"
-	"sync"
-
-	"github.com/sigstore/cosign/v4/pkg/cosign/env"
-	"github.com/sigstore/sigstore/pkg/cryptoutils"
-	"github.com/sigstore/sigstore/pkg/fulcioroots"
-)
-
-var (
-	rootsOnce        sync.Once
-	roots            *x509.CertPool
-	intermediates    *x509.CertPool
-	singletonRootErr error
-)
-
-// Get returns the Fulcio root certificate.
-//
-// If the SIGSTORE_ROOT_FILE environment variable is set, the root config found
-// there will be used instead of the normal Fulcio roots.
-func Get() (*x509.CertPool, error) {
-	rootsOnce.Do(func() {
-		roots, intermediates, singletonRootErr = initRoots()
-	})
-	return roots, singletonRootErr
-}
-
-// GetIntermediates returns the Fulcio intermediate certificates.
-//
-// If the SIGSTORE_ROOT_FILE environment variable is set, the root config found
-// there will be used instead of the normal Fulcio intermediates.
-func GetIntermediates() (*x509.CertPool, error) {
-	rootsOnce.Do(func() {
-		roots, intermediates, singletonRootErr = initRoots()
-	})
-	return intermediates, singletonRootErr
-}
-
-// ReInit reinitializes the global roots and intermediates, overriding the sync.Once lock.
-// This is only to be used for tests, where the trust root environment variables may change after the roots are initialized in the module.
-func ReInit() error {
-	roots, intermediates, singletonRootErr = initRoots()
-	return singletonRootErr
-}
-
-func initRoots() (*x509.CertPool, *x509.CertPool, error) {
-	rootPool := x509.NewCertPool()
-	// intermediatePool should be nil if no intermediates are found
-	var intermediatePool *x509.CertPool
-
-	rootEnv := env.Getenv(env.VariableSigstoreRootFile)
-	if rootEnv != "" {
-		raw, err := os.ReadFile(rootEnv)
-		if err != nil {
-			return nil, nil, fmt.Errorf("error reading root PEM file: %w", err)
-		}
-		certs, err := cryptoutils.UnmarshalCertificatesFromPEM(raw)
-		if err != nil {
-			return nil, nil, fmt.Errorf("error unmarshalling certificates: %w", err)
-		}
-		for _, cert := range certs {
-			// root certificates are self-signed
-			if bytes.Equal(cert.RawSubject, cert.RawIssuer) {
-				rootPool.AddCert(cert)
-			} else {
-				if intermediatePool == nil {
-					intermediatePool = x509.NewCertPool()
-				}
-				intermediatePool.AddCert(cert)
-			}
-		}
-	} else {
-		var err error
-		rootPool, err = fulcioroots.Get()
-		if err != nil {
-			return nil, nil, err
-		}
-		intermediatePool, err = fulcioroots.GetIntermediates()
-		if err != nil {
-			return nil, nil, err
-		}
-	}
-	return rootPool, intermediatePool, nil
-}
```

**File**: `internal/pkg/cosign/fulcio/fulcioroots/fulcioroots_test.go` (removed, +0/-93)
```diff
@@ -1,93 +0,0 @@
-// Copyright 2022 The Sigstore Authors.
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-package fulcioroots
-
-import (
-	"os"
-	"sync"
-	"testing"
-
-	"github.com/sigstore/cosign/v4/internal/test"
-	"github.com/sigstore/sigstore/pkg/cryptoutils"
-)
-
-func resetState() {
-	rootsOnce = sync.Once{}
-}
-
-func TestGetFulcioRoots(t *testing.T) {
-	t.Cleanup(resetState)
-	rootCert, rootPriv, _ := test.GenerateRootCa()
-	rootPemCert, _ := cryptoutils.MarshalCertificateToPEM(rootCert)
-	subCert, _, _ := test.GenerateSubordinateCa(rootCert, rootPriv)
-	subPemCert, _ := cryptoutils.MarshalCertificateToPEM(subCert)
-
-	chain := make([]byte, 0, len(subPemCert)+len(rootPemCert))
-	chain = append(chain, subPemCert...)
-	chain = append(chain, rootPemCert...)
-
-	tmpCertFile, err := os.CreateTemp(t.TempDir(), "cosign_fulcio_root_*.cert")
-	if err != nil {
-		t.Fatalf("failed to create temp cert file: %v", err)
-	}
-	defer tmpCertFile.Close()
-	if _, err := tmpCertFile.Write(chain); err != nil {
-		t.Fatalf("failed to write cert file: %v", err)
-	}
-	t.Setenv("SIGSTORE_ROOT_FILE", tmpCertFile.Name())
-
-	if rootCertPool, err := Get(); err != nil {
-		t.Fatalf("failed to get roots: %v", err)
-	} else if len(rootCertPool.Subjects()) != 1 { // nolint:staticcheck
-		// ignore deprecation error because certificates do not contain from SystemCertPool
-		t.Errorf("expected 1 root certificate, got 0")
-	}
-
-	if subCertPool, err := GetIntermediates(); err != nil {
-		t.Fatalf("failed to get intermediates: %v", err)
-	} else if len(subCertPool.Subjects()) != 1 { // nolint:staticcheck
-		// ignore deprecation error because certificates do not contain from SystemCertPool
-		t.Errorf("expected 1 intermediate certificate, got 0")
-	}
-}
-
-func TestGetFulcioRootsWithoutIntermediate(t *testing.T) {
-	t.Cleanup(resetState)
-	rootCert, _, _ := test.GenerateRootCa()
-	rootPemCert, _ := cryptoutils.MarshalCertificateToPEM(rootCert)
-
-	tmpCertFile, err := os.CreateTemp(t.TempDir(), "cosign_fulcio_root_*.cert")
-	if err != nil {
-		t.Fatalf("failed to create temp cert file: %v", err)
-	}
-	defer tmpCertFile.Close()
-	if _, err := tmpCertFile.Write(rootPemCert); err != nil {
-		t.Fatalf("failed to write cert file: %v", err)
-	}
-	t.Setenv("SIGSTORE_ROOT_FILE", tmpCertFile.Name())
-
-	if rootCertPool, err := Get(); err != nil {
-		t.Fatalf("failed to get roots: %v", err)
-	} else if len(rootCertPool.Subjects()) != 1 { // nolint:staticcheck
-		// ignore deprecation error because certificates do not contain from SystemCertPool
-		t.Errorf("expected 1 root certificate, got 0")
-	}
-
-	if subCertPool, err := GetIntermediates(); err != nil {
-		t.Fatalf("failed to get intermediates: %v", err)
-	} else if subCertPool != nil {
-		t.Errorf("expected no intermediate cert pool")
-	}
-}
```

#### Recent Merged Pull Requests:
- **PR #5317** (2026-12-15): chore(deps): bump gitlab.com/gitlab-org/api/client-go/v3 from 3.60.0 to 3.63.0 (@dependabot[bot])
- **PR #5316** (2026-12-15): chore(deps): bump golang.org/x/term from 0.48.0 to 0.49.0 (@dependabot[bot])
- **PR #5315** (2026-12-15): chore(deps): bump github.com/open-policy-agent/opa from 1.22.4 to 1.23.2 (@dependabot[bot])
- **PR #5314** (2026-12-15): chore(deps): bump github.com/spiffe/go-spiffe/v2 from 2.9.0 to 2.10.0 (@dependabot[bot])
- **PR #5313** (2026-12-15): chore(deps): bump github.com/google/certificate-transparency-go from 1.4.0 to 1.5.0 (@dependabot[bot])
- **PR #5312** (2026-12-15): chore(deps): bump the all group with 2 updates (@dependabot[bot])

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
