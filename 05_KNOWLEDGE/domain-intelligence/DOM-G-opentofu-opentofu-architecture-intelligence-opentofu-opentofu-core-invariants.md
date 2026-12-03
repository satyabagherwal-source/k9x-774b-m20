# Domain G — Architecture Intelligence: Architecture Intelligence: opentofu/opentofu Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "opentofu/opentofu",
  "source_url": "https://github.com/opentofu/opentofu",
  "source_version": "ed7638d7",
  "license": "MPL-2.0",
  "timestamp": "2026-12-03T18:26:51.970Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-opentofu-opentofu",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [opentofu/opentofu](https://github.com/opentofu/opentofu) (Revision: `ed7638d7`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-03T18:26:51.970Z`  
> **Learning ID**: `learn-github-opentofu-opentofu`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from opentofu/opentofu:

# Forensic Learning Record (Deep Inspection): opentofu/opentofu

> **Canonical Artifact**: `07_PROJECT_LEARNING/opentofu-opentofu-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/opentofu/opentofu](https://github.com/opentofu/opentofu))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T18:26:50.572Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `opentofu/opentofu`
- **Description**: OpenTofu lets you declaratively manage your cloud infrastructure.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 31069 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `internal/backend/local/hook_state.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package local

import (
	"context"
	"log"
	"sync"
	"time"

	"github.com/opentofu/opentofu/internal/states"
	"github.com/opentofu/opentofu/internal/states/statemgr"
	"github.com/opentofu/opentofu/internal/tofu"
)

// StateHook is a hook that continuously updates the state by calling
// WriteState on a statemgr.Full.
type StateHook struct {
	tofu.NilHook
	sync.Mutex

	StateMgr statemgr.Writer

	// If PersistInterval is nonzero then for any new state update after
	// the duration has elapsed we'll try to persist a state snapshot
	// to the persistent backend too.
	// That's only possible if field Schemas is valid, because the
	// StateMgr.PersistState function for some backends needs schemas.
	PersistInterval time.Duration

	// Schemas are the schemas to use when persisting state due to
	// PersistInterval. This is ignored if PersistInterval is zero,
	// and PersistInterval is ignored if this is nil.
	Schemas *tofu.Schemas

	intermediatePersist IntermediateStatePersistInfo
}

type IntermediateStatePersistInfo struct {
	// RequestedPersistInterval is the persist interval requested by whatever
	// instantiated the StateHook.
	//
	// Implementations of [IntermediateStateConditionalPersister] should ideally
	// respect this, but may ignore it if they use something other than the
	// passage of time to make their decision.
	RequestedPersistInterval time.Duration

	// LastPersist is the time when the last intermediate state snapshot was
	// persisted, or the time of the first report for OpenTofu Core if there
	// hasn't yet been a persisted snapshot.
	LastPersist time.Time

	// ForcePersist is true when OpenTofu CLI has received an interrupt
	// signal and is therefore trying to create snapshots more aggressively
	// in anticipation of possibly being terminated ungracefully.
	// [IntermediateStateConditionalPersister] implementations should ideally
	// persist every snapshot they get when this flag is set, unless they have
	// some external information that implies this shouldn't be necessary.
	ForcePersist bool
}

var _ tofu.Hook = (*StateHook)(nil)

func (h *StateHook) PostStateUpdate(mutate func(*states.State)) (tofu.HookAction, error) {
	h.Lock()
	defer h.Unlock()

	h.intermediatePersist.RequestedPersistInterval = h.PersistInterval

	if h.intermediatePersist.LastPersist.IsZero() {
		// The first PostStateUpdate starts the clock for intermediate
		// calls to PersistState.
		h.intermediatePersist.LastPersist = time.Now()
	}

	if h.StateMgr != nil {
		err := h.StateMgr.MutateState(func(state *states.State) *states.State {
			if state == nil {
				state = states.NewState()
			}
			mutate(state)
			return state
		})
		if err != nil {
			return tofu.HookActionHalt, err
		}

		if mgrPersist, ok := h.StateMgr.(statemgr.Persister); ok && h.PersistInterval != 0 && h.Schemas != nil {
			if h.shouldPersist() {
				err := mgrPersist.PersistState(context.TODO(), h.Schemas)
				if err != nil {
					return tofu.HookActionHalt, err
				}
				h.intermediatePersist.LastPersist = time.Now()
			} else {
				log.Printf("[DEBUG] State storage %T declined to persist a state snapshot", h.StateMgr)
			}
		}
	}

	return tofu.HookActionContinue, nil
}

func (h *StateHook) Stopping() {
	h.Lock()
	defer h.Unlock()

	// If OpenTofu has been asked to stop then that might mean that a hard
	// kill signal will follow shortly in case OpenTofu doesn't stop
	// quickly enough, and so we'll try to persist the latest state
	// snapshot in the hope that it'll give the user less recovery work to
	// do if they _do_ subsequently hard-kill OpenTofu during an apply.

	if mgrPersist, ok := h.StateMgr.(statemgr.Persister); ok && h.Schemas != nil {
		// While we're in the stopping phase we'll try to persist every
		// new state update to maximize every opportunity we get to avoid
		// losing track of objects that have been created or updated.
		// OpenTofu Core won't start any new operations after it's been
		// stopped, so at most we should see one more PostStateUpdate
		// call per already-active request.
		h.intermediatePersist.ForcePersist = true

		if h.shouldPersist() {
			err := mgrPersist.PersistState(context.TODO(), h.Schemas)
			if err != nil {
				// This hook can't affect OpenTofu Core's ongoing behavior,
				// but it's a best effort thing anyway, so we'll just emit a
				// log to aid with debugging.
				log.Printf("[ERROR] Failed to persist state after interruption: %s", err)
			}
		} else {
			log.Printf("[DEBUG] State storage %T declined to persist a state snapshot", h.StateMgr)
		}
	}

}

func (h *StateHook) shouldPersist() bool {
	if m, ok := h.StateMgr.(IntermediateStateConditionalPersister); ok {
		return m.ShouldPersistIntermediateState(&h.intermediatePersist)
	}
	return DefaultIntermediateStatePersistRule(&h.intermediatePersist)
}

// DefaultIntermediateStatePersistRule is the default implementation of
// [IntermediateStateConditionalPersister.ShouldPersistIntermediateState] used
// when the selected state manager doesn't implement that interface.
//
// Implementers of that interface can optionally wrap a call to this function
// if they want to combine the default behavior with some logic of their own.
func DefaultIntermediateStatePersistRule(info *IntermediateStatePersistInfo) bool {
	return info.ForcePersist || time.Since(info.LastPersist) >= info.RequestedPersistInterval
}

// IntermediateStateConditionalPersister is an optional extension of
// [statemgr.Persister] that allows an implementation to tailor the rules for
// whether to create intermediate state snapshots when OpenTofu Core emits
// events reporting that the state might have changed.
//
// For state managers that don't implement this interface, [StateHook] uses
// a default set of rules that aim to be a good compromise between how long
// a state change can be active before it gets committed as a snapshot vs.
// how many intermediate snapshots will get created. That compromise is subject
// to change over time, but a state manager can implement this interface to
// exert full control over those rules.
type IntermediateStateConditionalPersister interface {
	// ShouldPersistIntermediateState will be called each time OpenTofu Core
	// emits an intermediate state event that is potentially eligible to be
	// persisted.
	//
	// The implementation should return true to signal that the state snapshot
	// most recently provided to the object's WriteState should be persisted,
	// or false if it should not be persisted. If this function returns true
	// then the receiver will see a subsequent call to
	// [statemgr.Persister.PersistState] to request persistence.
	//
	// The implementation must not modify anything reachable through the
	// arguments, and must not retain pointers to anything reachable through
	// them after the function returns. However, implementers can assume that
	// nothing will write to anything reachable through the arguments while
	// this function is active.
	ShouldPersistIntermediateState(info *IntermediateStatePersistInfo) bool
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/ado_auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"context"
	"fmt"
	"os"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	"github.com/opentofu/opentofu/internal/httpclient"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

type ADOAuthConfig struct {
	ADOServiceConnectionId string
}

type adoAuth struct{}

var _ AuthMethod = &adoAuth{}

func (cred *adoAuth) Name() string {
	return "Azure DevOps Auth"
}

func (cred *adoAuth) Construct(ctx context.Context, config *Config) (azcore.TokenCredential, error) {
	clientId, err := consolidateClientId(config)
	if err != nil {
		return nil, err
	}

	return azidentity.NewAzurePipelinesCredential(
		config.TenantID,
		clientId,
		config.ADOServiceConnectionId,
		config.OIDCRequestToken,
		&azidentity.AzurePipelinesCredentialOptions{
			ClientOptions: clientOptions(httpclient.New(ctx), config.CloudConfig),
		},
	)
}

func (cred *adoAuth) Validate(ctx context.Context, config *Config) tfdiags.Diagnostics {
	var diags tfdiags.Diagnostics
	if !config.UseOIDC || config.ADOServiceConnectionId == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure DevOps Auth",
			"To use Azure DevOps Auth, use_oidc must be set directly or via environment variable ARM_USE_OIDC. Additionally, the Azure DevOps Service Connection ID must be provided. If you are running in Azure DevOps, make sure you have serviceConnection configured for the pipeline task.",
		))
		return diags
	}
	if os.Getenv("SYSTEM_OIDCREQUESTURI") == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure DevOps Auth",
			"ADO System OIDC Request URI is missing. This should be set by the Azure DevOps pipeline service via the SYSTEM_OIDCREQUESTURI environment variable.",
		))
	}
	if config.OIDCRequestToken == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure DevOps Auth",
			"An access token for fetching a federation token must be provided.",
		))
	}
	if config.TenantID == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure DevOps Auth",
			"Tenant ID is missing.",
		))
	}
	_, err := cred.Construct(ctx, config)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure DevOps Auth",
			fmt.Sprintf("Tried to create the credential, but received this error instead: %s.", tfdiags.FormatError(err)),
		))
	}
	return diags
}

func (cred *adoAuth) AugmentConfig(_ context.Context, config *Config) error {
	return checkNamesForAccessKeyCredentials(config.StorageAddresses)
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"context"
	"log"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

type Config struct {
	ADOAuthConfig
	AzureCLIAuthConfig
	ClientSecretCredentialAuthConfig
	ClientCertificateAuthConfig
	OIDCAuthConfig
	MSIAuthConfig
	StorageAddresses
	WorkloadIdentityAuthConfig
}

type AuthMethod interface {
	// Construct takes the configuration and obtains an Azure-native
	// authentication method, appropriate for the Azure sdk's various clients.
	Construct(ctx context.Context, config *Config) (azcore.TokenCredential, error)

	// Validate ensures this authentication method has the configuration variables and is
	// the appropriate method to use. A nil return for diagnostics implies that there is no
	// need to look further for authentication methods.
	Validate(ctx context.Context, config *Config) tfdiags.Diagnostics

	// AugmentConfig should be called to ensure the config has all proper storage names
	// when attempting to get the storage account's access keys. It will return an error if
	// the expected storage names, IDs, and addresses are not present.
	//
	// Note: only the CLI is really able to actually *change* the config, by obtaining information
	// out of the azure profile saved on the filesystem.
	AugmentConfig(ctx context.Context, config *Config) error

	// Name provides a simple english name for the auth method; used for debugging
	Name() string
}

func GetAuthMethod(ctx context.Context, config *Config) (AuthMethod, error) {
	authMethods := []AuthMethod{
		&clientCertAuth{},
		&clientSecretCredentialAuth{},
		// make sure this comes before oidcAuth, since adoAuth is a more specific OIDC auth
		&adoAuth{},
		&oidcAuth{},
		&managedIdentityAuth{},
		&workloadIdentityAuth{},
		&azureCLICredentialAuth{},
	}
	var diags tfdiags.Diagnostics
	for _, authMethod := range authMethods {
		if d := authMethod.Validate(ctx, config); d.HasErrors() {
			diags = diags.Append(d)
			continue
		}
		log.Printf("[DEBUG] Selected Azure auth method: %s", authMethod.Name())
		return authMethod, nil
	}
	diags = diags.Append(tfdiags.Sourceless(
		tfdiags.Error,
		"No valid azure auth methods found",
		"Please see above warnings for details about what each auth method needs to properly work.",
	))
	return nil, diags.ErrWithWarnings()
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/cli_auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"os/exec"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

type AzureCLIAuthConfig struct {
	CLIAuthEnabled bool
}

type azureCLICredentialAuth struct{}

var _ AuthMethod = &azureCLICredentialAuth{}

func (cred *azureCLICredentialAuth) Name() string {
	return "Azure CLI Auth"
}

func (cred *azureCLICredentialAuth) Construct(_ context.Context, config *Config) (azcore.TokenCredential, error) {
	// The SubscriptionID and TenantID can be empty, and the logic of this will still be okay
	return azidentity.NewAzureCLICredential(&azidentity.AzureCLICredentialOptions{
		Subscription: config.StorageAddresses.SubscriptionID,
		TenantID:     config.StorageAddresses.TenantID,
	})
}

func (cred *azureCLICredentialAuth) Validate(ctx context.Context, config *Config) tfdiags.Diagnostics {
	var diags tfdiags.Diagnostics
	if !config.CLIAuthEnabled {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Command Line Auth",
			"Setting use_cli to false prevents the use of command-line auth (az).",
		))
		return diags
	}
	_, err := exec.LookPath("az")
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Command Line Auth",
			"Error looking for command az in your PATH. Make sure the Azure Command Line tool is installed and executable.",
		))
		return diags
	}
	// Make sure the user is logged in by attempting to get the subscription
	_, err = getCurrentSubscriptionInfo(ctx)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Command Line Auth",
			fmt.Sprintf("Error using the az command: %s.", tfdiags.FormatError(err)),
		))
	}
	return diags
}

func (cred *azureCLICredentialAuth) AugmentConfig(ctx context.Context, config *Config) (err error) {
	if config.StorageAddresses.SubscriptionID == "" {
		config.StorageAddresses.SubscriptionID, err = getCliAzureSubscriptionID(ctx)
		if err != nil {
			return err
		}
	}
	return checkNamesForAccessKeyCredentials(config.StorageAddresses)
}

type Subscription struct {
	Id        string `json:"id"`
	Name      string `json:"name"`
	IsDefault bool   `json:"isDefault"`
}

// getCliAzureSubscriptionID obtains the subscription ID currently active in the
// Azure profile. This assumes the user has the Azure CLI installed on their machine.
func getCliAzureSubscriptionID(ctx context.Context) (string, error) {
	rawSubscription, err := getCurrentSubscriptionInfo(ctx)
	if err != nil {
		return "", err
	}

	var subscription Subscription
	err = json.Unmarshal(rawSubscription, &subscription)
	if err != nil {
		return "", fmt.Errorf("json error for azure subscription: %w", err)
	}

	return subscription.Id, nil
}

// getCurrentSubscriptionInfo is adapted from azure-sdk-for-go's CLI token retrieval
func getCurrentSubscriptionInfo(ctx context.Context) ([]byte, error) {
	cliCmd := exec.CommandContext(ctx, "az", "account", "show", "-o", "json")
	var stderr bytes.Buffer
	cliCmd.Stderr = &stderr

	stdout, err := cliCmd.Output()
	if err != nil {
		msg := stderr.String()
		return nil, fmt.Errorf("error getting subscription info: error: %w\nmore information: %s", err, msg)
	}

	return stdout, nil
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/client_cert_auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"bytes"
	"context"
	"crypto/x509"
	"encoding/base64"
	"errors"
	"fmt"
	"os"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	"github.com/opentofu/opentofu/internal/httpclient"
	"github.com/opentofu/opentofu/internal/tfdiags"
	"golang.org/x/crypto/pkcs12"
)

type ClientCertificateAuthConfig struct {
	ClientCertificate         string
	ClientCertificatePassword string
	ClientCertificatePath     string
}

type clientCertAuth struct{}

var _ AuthMethod = &clientCertAuth{}

func (cred *clientCertAuth) Name() string {
	return "Client Certificate Auth"
}

func (cred *clientCertAuth) Construct(ctx context.Context, config *Config) (azcore.TokenCredential, error) {
	client := httpclient.New(ctx)

	clientCertificate, err := consolidateCertificate(config.ClientCertificate, config.ClientCertificatePath)
	if err != nil {
		// This should never happen; this is checked in the Validate function
		return nil, err
	}

	privateKey, certificate, err := pkcs12.Decode(
		clientCertificate,
		config.ClientCertificatePassword,
	)
	if err != nil {
		return nil, err
	}

	clientId, err := consolidateClientId(config)
	if err != nil {
		// This should never happen; this is checked in the Validate function
		return nil, err
	}

	return azidentity.NewClientCertificateCredential(
		config.TenantID,
		clientId,
		[]*x509.Certificate{certificate},
		privateKey,
		&azidentity.ClientCertificateCredentialOptions{
			ClientOptions: clientOptions(client, config.CloudConfig),
		},
	)
}

func (cred *clientCertAuth) Validate(_ context.Context, config *Config) tfdiags.Diagnostics {
	var diags tfdiags.Diagnostics
	if config.TenantID == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Client Certificate Auth",
			"Tenant ID is missing.",
		))
	}

	_, err := consolidateClientId(config)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Client Certificate Auth",
			fmt.Sprintf("The Client ID is misconfigured: %s.", tfdiags.FormatError(err)),
		))
	}
	clientCertificate, err := consolidateCertificate(config.ClientCertificate, config.ClientCertificatePath)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Client Certificate Auth",
			fmt.Sprintf("The Client Certificate is misconfigured: %s.", tfdiags.FormatError(err)),
		))
	} else {
		_, _, err := pkcs12.Decode(
			clientCertificate,
			config.ClientCertificatePassword,
		)
		if err != nil {
			diags = diags.Append(tfdiags.Sourceless(
				tfdiags.Error,
				"Invalid Azure Client Certificate Auth",
				fmt.Sprintf("The Client Certificate is invalid: %s.", tfdiags.FormatError(err)),
			))
		}
	}
	return diags
}

func (cred *clientCertAuth) AugmentConfig(_ context.Context, config *Config) error {
	return checkNamesForAccessKeyCredentials(config.StorageAddresses)
}

func consolidateCertificate(base64EncodedCertificate, certificateFilename string) ([]byte, error) {
	var certBytes []byte
	var fileBytes []byte

	if len(base64EncodedCertificate) > 0 {
		var err error
		certBytes, err = base64.StdEncoding.DecodeString(base64EncodedCertificate)
		if err != nil {
			return nil, fmt.Errorf("error decoding client certificate: %w", err)
		}
	}
	if len(certificateFilename) > 0 {
		var err error
		fileBytes, err = os.ReadFile(certificateFilename)
		if err != nil {
			return nil, fmt.Errorf("error reading client certificate file: %w", err)
		}
	}

	hasCert := len(certBytes) > 0
	hasFile := len(fileBytes) > 0

	if !hasCert && !hasFile {
		return nil, errors.New("missing certificate, client certificate is required")
	}

	if !hasCert {
		return fileBytes, nil
	}

	if !hasFile {
		return certBytes, nil
	}

	if !bytes.Equal(certBytes, fileBytes) {
		return nil, errors.New("client certificate provided directly and through file do not match; either make them the same value or only provide one")
	}
	return fileBytes, nil
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/client_secret_auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"context"
	"fmt"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	"github.com/opentofu/opentofu/internal/httpclient"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

type ClientSecretCredentialAuthConfig struct {
	ClientID             string
	ClientIDFilePath     string
	ClientSecret         string
	ClientSecretFilePath string
}

type clientSecretCredentialAuth struct{}

var _ AuthMethod = &clientSecretCredentialAuth{}

func (cred *clientSecretCredentialAuth) Name() string {
	return "Client Secret Auth"
}

func (cred *clientSecretCredentialAuth) Construct(ctx context.Context, config *Config) (azcore.TokenCredential, error) {
	client := httpclient.New(ctx)
	clientId, err := consolidateClientId(config)
	if err != nil {
		// This should never happen; this is checked in the Validate function
		return nil, err
	}
	clientSecret, err := consolidateClientSecret(config)
	if err != nil {
		// This should never happen; this is checked in the Validate function
		return nil, err
	}

	return azidentity.NewClientSecretCredential(
		config.StorageAddresses.TenantID,
		clientId,
		clientSecret,
		&azidentity.ClientSecretCredentialOptions{
			ClientOptions: clientOptions(client, config.CloudConfig),
		},
	)
}

func (cred *clientSecretCredentialAuth) Validate(_ context.Context, config *Config) tfdiags.Diagnostics {
	var diags tfdiags.Diagnostics
	if config.StorageAddresses.TenantID == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Client Secret Auth",
			"Tenant ID is missing.",
		))
	}
	_, err := consolidateClientId(config)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Client Secret Auth",
			fmt.Sprintf("The Client ID is misconfigured: %s.", tfdiags.FormatError(err)),
		))
	}
	_, err = consolidateClientSecret(config)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Client Secret Auth",
			fmt.Sprintf("The Client Secret is misconfigured: %s.", tfdiags.FormatError(err)),
		))
	}
	return diags
}

func (cred *clientSecretCredentialAuth) AugmentConfig(_ context.Context, config *Config) error {
	return checkNamesForAccessKeyCredentials(config.StorageAddresses)
}

func consolidateClientId(config *Config) (string, error) {
	return consolidateFileAndValue(config.ClientID, config.ClientIDFilePath, "client ID", false)
}

func consolidateClientSecret(config *Config) (string, error) {
	return consolidateFileAndValue(config.ClientSecret, config.ClientSecretFilePath, "client secret", false)
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/clients.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azcore/arm"
	"github.com/Azure/azure-sdk-for-go/sdk/azcore/cloud"
	"github.com/Azure/azure-sdk-for-go/sdk/azcore/policy"
	"github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/resources/armresources"
	"github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/storage/armstorage"
	"github.com/Azure/azure-sdk-for-go/sdk/storage/azblob/container"
	"github.com/opentofu/opentofu/internal/httpclient"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

func clientOptions(client *http.Client, cloudConfig cloud.Configuration) policy.ClientOptions {
	return policy.ClientOptions{
		Telemetry: policy.TelemetryOptions{
			Disabled: true,
		},
		Transport: client,
		Cloud:     cloudConfig,
	}
}

// NewResourceClient gets a client for resource groups. This is strictly only used in testing.
func NewResourceClient(client *http.Client, authCred azcore.TokenCredential, subscriptionID string) (*armresources.ResourceGroupsClient, error) {
	resourceClient, err := armresources.NewResourceGroupsClient(subscriptionID, authCred, &arm.ClientOptions{
		ClientOptions:         clientOptions(client, cloud.AzurePublic),
		DisableRPRegistration: false,
	})
	if err != nil {
		return nil, fmt.Errorf("error getting resource client: %w", err)
	}
	return resourceClient, nil
}

// NewStorageAccountsClient gets a client for the storage account with the given auth credentials.
// This should only be used for testing and internally within this package.
func NewStorageAccountsClient(client *http.Client, authCred azcore.TokenCredential, cloudConfig cloud.Configuration, subscriptionID string) (*armstorage.AccountsClient, error) {
	storageClient, err := armstorage.NewAccountsClient(subscriptionID, authCred, &arm.ClientOptions{
		ClientOptions:         clientOptions(client, cloudConfig),
		DisableRPRegistration: false,
	})
	if err != nil {
		return nil, fmt.Errorf("error getting storage client: %w", err)
	}
	return storageClient, nil
}

type StorageAddresses struct {
	CloudConfig      cloud.Configuration
	ResourceGroup    string
	StorageAccount   string
	StorageContainer string
	StorageSuffix    string
	SubscriptionID   string
	TenantID         string
}

// NewContainerClientWithSharedKeyCredential gets a container client authenticated with
// a shared Storage Account Access Key, using previously obtained authentication credentials to
// obtain said key from the Storage Account.
func NewContainerClientWithSharedKeyCredential(ctx context.Context, names StorageAddresses, authCred azcore.TokenCredential) (*container.Client, error) {
	containerClient, _, err := NewContainerClientWithSharedKeyCredentialAndKey(ctx, names, authCred)
	return containerClient, err
}

func checkNamesForAccessKeyCredentials(names StorageAddresses) error {
	var diags tfdiags.Diagnostics
	if names.ResourceGroup == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Resource Group is empty",
			"In order to obtain a Storage Account Access Key, a resource group is necessary",
		))
	}
	if names.StorageAccount == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Storage Account is empty",
			"In order to obtain a Storage Account Access Key, a storage account name is necessary",
		))
	}
	if names.SubscriptionID == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Subscription ID is empty",
			"In order to obtain a Storage Account Access Key, a subscription id is necessary",
		))
	}
	return diags.Err()
}

// NewContainerClientWithSharedKeyCredentialAndKey gets a container client and shared key
// that it's authenticated with. This function should only be used for testing and internally within this package.
func NewContainerClientWithSharedKeyCredentialAndKey(ctx context.Context, names StorageAddresses, authCred azcore.TokenCredential) (*container.Client, string, error) {
	client := httpclient.New(ctx)
	// Lookup the key with an account client
	accountsClient, err := NewStorageAccountsClient(client, authCred, names.CloudConfig, names.SubscriptionID)
	if err != nil {
		return nil, "", err
	}
	keys, err := accountsClient.ListKeys(ctx, names.ResourceGroup, names.StorageAccount, nil)
	if err != nil {
		return nil, "", fmt.Errorf("error listing access keys on the storage account: %w", err)
	}
	if len(keys.Keys) == 0 || keys.Keys[0] == nil || keys.Keys[0].Value == nil {
		return nil, "", errors.New("malformed structure returned from the ListKeys function")
	}

	storageAccessKey := *keys.Keys[0].Value

	return newContainerClientFromStorageAccessKey(client, names, storageAccessKey)
}

const STORAGE cloud.ServiceName = "storage"

func CloudConfigFromAddresses(ctx context.Context, environment, metadataHost string) (cloud.Configuration, string, error) {
	if metadataHost != "" {
		config, err := CloudConfigFromMetadataHost(ctx, metadataHost)
		return config, config.Services[STORAGE].Endpoint, err
	}

	// These environments come from the hamilton Azure library, which was the predecessor to this implementation
	// https://github.com/manicminer/hamilton/blob/v0.44.0/environments/environments.go#L103-L118

	// Note: if these URLs ever change, double-check them against the way we select audiences in OIDC auth:
	// oidc_auth.go:requestURLAudience
	switch environment {
	case "", "public", "global", "canary":
		return cloud.AzurePublic, "core.windows.net", nil
	case "usgovernment", "usgovernmentl4", "dod", "usgovernmentl5":
		return cloud.AzureGovernment, "core.usgovcloudapi.net", nil
	case "china":
		return cloud.AzureChina, "core.chinacloudapi.cn", nil
	}
	return cloud.Configuration{}, "", fmt.Errorf("unknown environment identifier: %s", environment)
}

type Authentication struct {
	LoginEndpoint string   `json:"loginEndpoint"`
	Audiences     []string `json:"audiences"`
}

type Environment struct {
	Authentication  Authentication    `json:"authentication"`
	ResourceManager string            `json:"resourceManager"`
	Suffixes        map[string]string `json:"suffixes"`
}

func CloudConfigFromMetadataHost(ctx context.Context, metadataHost string) (cloud.Configuration, error) {
	// Obtaining cloud config from the metadata host
	client := httpclient.New(ctx)

	// If you change the API version here, verify the JSON response format is accurate to that version
	// You can check with this URL:
	// https://management.azure.com/metadata/endpoints?api-version=2023-11-01
	resp, err := client.Get(fmt.Sprintf("https://%s/metadata/endpoints?api-version=2023-11-01", metadataHost))
	if err != nil {
		return cloud.Configuration{}, fmt.Errorf("retrieving environments from Azure MetaData service: %w", err)
	}
	defer resp.Body.Close()

	var environment Environment
	if err := json.NewDecoder(resp.Body).Decode(&environment); err != nil {
		return cloud.Configuration{}, fmt.Errorf("decoding json in metadata response: %w", err)
	}

	storageSuffix, ok := environment.Suffixes["storage"]
	if !ok {
		return cloud.Configuration{}, errors.New("could not find storage endpoint in given metadata host")
	}
	if len(environment.Authentication.Audiences) == 0 {
		return cloud.Configuration{}, errors.New("could not find token audience in given metadata host")
	}
	audience := environment.Authentication.Audiences[0]

	return cloud.Configuration{
		ActiveDirectoryAuthorityHost: environment.Authentication.LoginEndpoint,
		Services: map[cloud.ServiceName]cloud.ServiceConfiguration{
			cloud.ResourceManager: {
				Endpoint: environment.ResourceManager,
				Audience: audience,
			},
			STORAGE: {
				Endpoint: storageSuffix,
				Audience: audience,
			},
		},
	}, nil
}

// NewContainerClientFromStorageAccessKey gets a container client authenticated with
// the provided Storage Account Access Key.
func NewContainerClientFromStorageAccessKey(ctx context.Context, names StorageAddresses, storageAccessKey string) (*container.Client, error) {
	client := httpclient.New(ctx)
	containerClient, _, err := newContainerClientFromStorageAccessKey(client, names, storageAccessKey)
	return containerClient, err
}

// containerURL must only be called once it is verified that the StorageAccount and StorageContainer
// names are valid in Azure.
func containerURL(names StorageAddresses) string {
	return fmt.Sprintf("https://%s.blob.%s/%s", names.StorageAccount, names.StorageSuffix, names.StorageContainer)
}

func newContainerClientFromStorageAccessKey(client *http.Client, names StorageAddresses, storageAccessKey string) (*container.Client, string, error) {
	sharedKeyCredential, err := container.NewSharedKeyCredential(names.StorageAccount, storageAccessKey)
	if err != nil {
		return nil, "", fmt.Errorf("error creating credential from shared access key: %w", err)
	}
	containerURL := containerURL(names)

	containerClient, err := container.NewClientWithSharedKeyCredential(containerURL, sharedKeyCredential, &container.ClientOptions{
		ClientOptions: clientOptions(client, names.CloudConfig),
	})
	if err != nil {
		return nil, "", fmt.Errorf("error obtaining container client from access key: %w", err)
	}
	return containerClient, storageAccessKey, nil
}

// NewContainerClientFromSAS gets a client authenticated with a Shared Access Signature
func NewContainerClientFromSAS(ctx context.Context, names StorageAddresses, sasToken string) (*container.Client, error) {
	client := httpclient.New(ctx)
	url := containerURL(names)

	containerURL := fmt.Sprintf("%s?%s", url, sasToken)

	return container.NewClientWithNoCredential(containerURL, &container.ClientOptions{
		ClientOptions: clientOptions(client, names.CloudConfig),
	})
}

// NewContainerClient gets a client authenticated with the given auth credentials.
func NewContainerClient(ctx context.Context, names StorageAddresses, authCred azcore.TokenCredential) (*container.Client,
```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/msi_auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"context"
	"os"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azcore/policy"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	"github.com/opentofu/opentofu/internal/httpclient"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

type MSIAuthConfig struct {
	UseMsi   bool
	Endpoint string
}

type managedIdentityAuth struct{}

var _ AuthMethod = &managedIdentityAuth{}

func (cred *managedIdentityAuth) Name() string {
	return "Managed Service Identity Auth"
}

// msiTokenCredentialWrapper wraps the ManagedIdentityCredential with a bit of logic
// to manage the MSI_ENDPOINT environment variable. See the reconcileMSIEndpoint documentation
// for details.
type msiTokenCredentialWrapper struct {
	cred *azidentity.ManagedIdentityCredential

	Endpoint string
}

func (cred *managedIdentityAuth) Construct(ctx context.Context, config *Config) (azcore.TokenCredential, error) {
	client := httpclient.New(ctx)
	var id azidentity.ManagedIDKind
	if config.ClientID != "" {
		id = azidentity.ClientID(config.ClientID)
	}
	c, err := azidentity.NewManagedIdentityCredential(
		&azidentity.ManagedIdentityCredentialOptions{
			ClientOptions: clientOptions(client, config.CloudConfig),
			ID:            id,
		},
	)
	endpoint := reconcileMSIEndpoint(config.Endpoint)
	if endpoint != "" {
		return &msiTokenCredentialWrapper{
			cred:     c,
			Endpoint: endpoint,
		}, err
	}
	return c, err
}

const MSI_ENDPOINT string = "MSI_ENDPOINT"

func (credWrapper *msiTokenCredentialWrapper) GetToken(ctx context.Context, options policy.TokenRequestOptions) (token azcore.AccessToken, err error) {
	os.Setenv(MSI_ENDPOINT, credWrapper.Endpoint)
	token, err = credWrapper.cred.GetToken(ctx, options)
	os.Unsetenv(MSI_ENDPOINT)
	return
}

// reconcileMSIEndpoint helps to set MSI_ENDPOINT, if it has not already set.
// This is a bit of a hack, but we do this to ensure backwards compatibility.
// The microsoft-authentication-library-for-go uses the MSI_ENDPOINT environment variable
// to automatically set the endpoint, in the case OpenTofu is running in
// Cloud Shell or AzureML. There isn't another way to get the endpoint information
// to the library...
func reconcileMSIEndpoint(msiEndpointFromConfig string) string {
	_, ok := os.LookupEnv(MSI_ENDPOINT)
	if ok {
		return ""
	}
	return msiEndpointFromConfig
}

func (cred *managedIdentityAuth) Validate(_ context.Context, config *Config) tfdiags.Diagnostics {
	var diags tfdiags.Diagnostics
	if !config.MSIAuthConfig.UseMsi {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure Managed Service Identity Auth",
			"The Managed Service Identity (MSI) needs to have \"use_msi\" (or ARM_USE_MSI) set to true in order to be used.",
		))
	}
	return diags
}

func (cred *managedIdentityAuth) AugmentConfig(_ context.Context, config *Config) error {
	return checkNamesForAccessKeyCredentials(config.StorageAddresses)
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/oidc_auth.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
	"github.com/Azure/azure-sdk-for-go/sdk/azcore/cloud"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	"github.com/opentofu/opentofu/internal/httpclient"
	"github.com/opentofu/opentofu/internal/tfdiags"
)

type OIDCAuthConfig struct {
	UseOIDC           bool
	OIDCToken         string
	OIDCTokenFilePath string
	OIDCRequestURL    string
	OIDCRequestToken  string
}

type oidcAuth struct{}

var _ AuthMethod = &oidcAuth{}

func (cred *oidcAuth) Name() string {
	return "OpenID Connect Auth"
}

func (cred *oidcAuth) Construct(ctx context.Context, config *Config) (azcore.TokenCredential, error) {
	clientId, err := consolidateClientId(config)
	if err != nil {
		return nil, err
	}

	return azidentity.NewClientAssertionCredential(
		config.TenantID,
		clientId,
		// The azure sdk calls this callback whenever it needs client assertion
		//
		// Previously, the OIDC token was fetched once and returned statically,
		// which caused failures when using short-lived tokens in azure devops
		// pipelines during long-running operations.
		//
		// By resolving the token dynamically here, we allow the sdk to obtain
		// a fresh OIDC token as needed, enabling proper token refresh behavior.
		func(ctx context.Context) (string, error) {
			client := httpclient.New(ctx)

			if config.OIDCToken == "" && config.OIDCTokenFilePath == "" {
				return getTokenFromRemote(client, config.OIDCAuthConfig, config.CloudConfig)
			}
			return consolidateToken(config)
		},
		&azidentity.ClientAssertionCredentialOptions{
			ClientOptions: clientOptions(httpclient.New(ctx), config.CloudConfig),
		},
	)
}

type TokenResponse struct {
	Value string `json:"value"`
}

func getTokenFromRemote(client *http.Client, config OIDCAuthConfig, env cloud.Configuration) (string, error) {
	// GET from the request URL, using the bearer token
	req, err := http.NewRequest(http.MethodGet, config.OIDCRequestURL, nil)
	if err != nil {
		return "", fmt.Errorf("malformed token request: %w", err)
	}
	req.Header.Add("Authorization", "Bearer "+config.OIDCRequestToken)
	req.Header.Add("Accept", "application/json; api-version=2.0")
	req.Header.Add("Content-Type", "application/json")

	if !req.URL.Query().Has("audience") {
		query := req.URL.Query()
		query.Set("audience", requestURLAudience(env))
		req.URL.RawQuery = query.Encode()
	}

	// Read the response
	resp, err := client.Do(req)
	if err != nil {
		return "", fmt.Errorf("error obtaining token: %w", err)
	}
	defer resp.Body.Close()
	rawToken, err := io.ReadAll(resp.Body)
	if err != nil {
		return "", fmt.Errorf("io error reading token response body: %w", err)
	}
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return "", fmt.Errorf("non-2xx response: status code %d, body: %s", resp.StatusCode, rawToken)
	}
	var token TokenResponse
	// Provide that response as the access token.
	err = json.Unmarshal(rawToken, &token)
	if err != nil {
		return "", fmt.Errorf("error parsing json of token response body: %w", err)
	}
	return token.Value, nil
}

// requestURLAudience ensures the audience is configured appropriately for
// its target cloud authority
//
// Reference:
// https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity
func requestURLAudience(env cloud.Configuration) string {
	// Note: if these URLs ever change, double-check them against the way we obtain cloud configurations:
	// clients.go:CloudConfigFromAddresses
	switch env.ActiveDirectoryAuthorityHost {
	case cloud.AzureChina.ActiveDirectoryAuthorityHost:
		return "api://AzureADTokenExchangeChina"
	case cloud.AzureGovernment.ActiveDirectoryAuthorityHost:
		return "api://AzureADTokenExchangeUSGov"
	default:
		return "api://AzureADTokenExchange"
	}
}

func consolidateToken(config *Config) (string, error) {
	return consolidateFileAndValue(config.OIDCToken, config.OIDCTokenFilePath, "token", true)
}

func (cred *oidcAuth) Validate(ctx context.Context, config *Config) tfdiags.Diagnostics {
	var diags tfdiags.Diagnostics
	if !config.UseOIDC {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure OpenID Connect Auth",
			"OpenID Connect Auth is disabled when use_oidc or the environment variable ARM_USE_OIDC are unset or set explicitly to false.",
		))
		return diags
	}
	if config.TenantID == "" {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure OpenID Connect Auth",
			"Tenant ID is missing.",
		))
	}
	_, err := consolidateClientId(config)
	if err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure OpenID Connect Auth",
			fmt.Sprintf("The Client ID is misconfigured: %s.", tfdiags.FormatError(err)),
		))
	}
	directTokenUnset := config.OIDCToken == "" && config.OIDCTokenFilePath == ""
	indirectTokenUnset := config.OIDCRequestURL == "" || config.OIDCRequestToken == ""
	if directTokenUnset && indirectTokenUnset {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure OpenID Connect Auth",
			"An access token must be provided, either directly with a variable or through a file, or indirectly through a request URL and request token (as in GitHub Actions).",
		))
	}
	if directTokenUnset {
		// check request URL and token
		_, err := getTokenFromRemote(httpclient.New(ctx), config.OIDCAuthConfig, config.CloudConfig)
		if err != nil {
			diags = diags.Append(tfdiags.Sourceless(
				tfdiags.Error,
				"Invalid Azure OpenID Connect Auth",
				fmt.Sprintf("Tried to test fetching the token, but received this error instead: %s.", tfdiags.FormatError(err)),
			))
		}
	}
	// This will work, even if both token and file path are empty
	if _, err := consolidateToken(config); err != nil {
		diags = diags.Append(tfdiags.Sourceless(
			tfdiags.Error,
			"Invalid Azure OpenID Connect Auth",
			fmt.Sprintf("The token is misconfigured: %s", err.Error()),
		))
	}
	return diags
}

func (cred *oidcAuth) AugmentConfig(_ context.Context, config *Config) error {
	return checkNamesForAccessKeyCredentials(config.StorageAddresses)
}

```

### Core Architecture Module: `internal/backend/remote-state/azure/auth/utility.go`
```
// Copyright (c) The OpenTofu Authors
// SPDX-License-Identifier: MPL-2.0
// Copyright (c) 2023 HashiCorp, Inc.
// SPDX-License-Identifier: MPL-2.0

package auth

import (
	"fmt"
	"os"
)

// consolidateFileAndValue takes the (potentially empty) values of a directly-set configuration string and
// the string value of a plaintext file and picks the one that's nonempty. If both are set and nonempty,
// it checks that they share an identical value and returns that value. If they're both empty, it returns
// an error unless acceptEmpty is true.
func consolidateFileAndValue(value, fileName, fieldName string, acceptEmpty bool) (string, error) {
	var fileValue string
	if fileName != "" {
		b, err := os.ReadFile(fileName)
		if err != nil {
			return "", fmt.Errorf("error reading %s file: %w", fieldName, err)
		}
		fileValue = string(b)
	}

	hasValue := value != ""
	hasFile := fileValue != ""

	if !hasValue && !hasFile {
		if acceptEmpty {
			return "", nil
		}
		return "", fmt.Errorf("missing %s, a %s is required", fieldName, fieldName)
	}

	if !hasValue {
		return fileValue, nil
	}

	if !hasFile {
		return value, nil
	}

	if value != fileValue {
		return "", fmt.Errorf("%s provided directly and through file do not match; either make them the same value or only provide one", fieldName)
	}
	return fileValue, nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4905** (2026-12-03): **S3 backend ignores -lock-timeout when the lock is released between the lock write and the lock-info read**
  *Symptoms*: ### Community note  > [!TIP] > 👋 Hi there, OpenTofu community! The OpenTofu team prioritizes issues based on upvotes. Please make sure to upvote this issue and describe how it affects you in detail in the comments to show your support.  ### OpenTofu Version  ```shell OpenTofu v1.13.10 on linux_arm64 ```  The same code is on `main` today.  ### OpenTofu Configuration Files  ```hcl terraform {   backend "s3" {     bucket       = "example-state"     key          = "example/terraform.tfstate"     region       = "ap-southeast-1"     use_lockfile = true   } } ```  ### Debug Output  From CI, request and host IDs removed:  ``` Error: Error acquiring the state lock  Error message: 2 errors occurred: 	* operation error S3: PutObject, https response error StatusCode: 412, api error PreconditionFailed: At least one of the pre-conditions you specified did not hold 	* operation error S3: GetObject, https response error StatusCode: 404, NoSuchKey: The specified key does not exist. ```  The run used `tofu plan -lock-timeout=15m` and failed 0 seconds after it started planning that root.  ### Expected Behavior  When the lock is released between the conditional lock write and the lock-info read, OpenTofu should retry the lock, as `-lock-timeout` asks it to. The lock is free at that point.  ### Actual Behavior  The command fails at once with the error above, ignoring `-lock-timeout`.  In `s3Lock` (`internal/backend/remote-state/s3/client.go`), a failed conditional `PutObject` reads the lock file

- **Issue #4883** (2026-12-03): **tofu plan memory grows with old x new lines when a multi-line string changes**
  *Symptoms*: ### Community note  > [!TIP] > 👋 Hi there, OpenTofu community! The OpenTofu team prioritizes issues based on upvotes. Please make sure to upvote this issue and describe how it affects you in detail in the comments to show your support.   ### OpenTofu Version  ```shell OpenTofu v1.13.10 on linux_amd64 ```  ### OpenTofu Configuration Files  ```hcl output "big" {   value = file("${path.module}/big.txt") } ``` big.txt is any multi-line text file. added a script below that generates one  ### Debug Output  the memory is used while the plan is rendered, after planning finishes, and the trace log shows nothing unusual  ### Expected Behavior  rendering the diff of a changed multi-line string uses memory roughly proportional to its size  ### Actual Behavior  Peak memory grows with old lines x new lines. My reproduction, on 15 lines of a 18k-line output:  Lines | Peak RSS | Wall time -- | -- | -- 2,000 | 0.15 GB | 0.4 s 4,000 | 0.37 GB | 1.4 s 8,000 | 1.2 GB | 5.1 s 13,797 | 3.4 GB | 15 s  Doubling the line count roughly triples to quadruples the memory.   With the output marked sensitive = true, the same plan peaks at under 0.1 GB  Any changed multi-line value can hit this, whether it's an output or an attribute.   ### Steps to Reproduce  Linux, GNU time:  ``` #!/usr/bin/env sh set -eu TOFU=${TOFU:-tofu} LINES=${LINES:-13797} dir=$(mktemp -d) && cd "$dir" cat > main.tf <<'TF' output "big" {   value = file("${path.module}/big.txt") } TF seq 1 "$LINES" | awk '{printf "  line_%05d: some 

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

### Incident Patch 1: `38d0abd6` (2026-12-02)
**Commit Message**: Fix race condition in cross-provider moved with instances

Signed-off-by: Christian Mesh <[REDACTED_EMAIL]>

**File**: `internal/tofu/node_resource_abstract.go` (modified, +8/-4)
```diff
@@ -666,12 +666,16 @@ func (n *NodeAbstractResourceInstance) readResourceInstanceState(ctx context.Con
 
 func (n *NodeAbstractResourceInstance) getResourceProviderAddrs(evalCtx EvalContext, addr addrs.AbsResourceInstance) (addrs.Provider, addrs.Provider) {
 	// temporarily set prevProviderAddr to the current one,
-	// and use it if prevRunState is not set in this context
+	// and use it if providerInState is not set in this context
 	providerAddr := n.Provider()
 	prevProviderAddr := providerAddr
-	prevRunState := evalCtx.PrevRunState()
-	if prevRunState != nil {
-		prevProviderAddr = prevRunState.ResourceProvider(addr.AffectedAbsResource()).Provider
+	if n.providerInState.Type != "" {
+		// We can't use storeProviderConfig (updated during DynamicExpand before we hit here) or
+		// PrevRunState (updated during readState move path, which calls this per instance)
+		//
+		// We previously used PrevRunState, but it resulted in race conditions
+		// https://github.com/opentofu/opentofu/issues/4880
+		prevProviderAddr = n.providerInState
 	}
 	return providerAddr, prevProviderAddr
 }
```

**File**: `internal/tofu/node_resource_abstract_instance.go` (modified, +19/-0)
```diff
@@ -93,6 +93,25 @@ type NodeAbstractResourceInstance struct {
 
 	ResolvedProviderKey addrs.InstanceKey
 
+	// Record the provider in the state during expansion.
+	// This is necessary as DynamicExpand changes the provider
+	// address to the configured provider address in the working
+	// state, which is then used in storedProviderConfig.
+	//
+	// During the execute of the expanded instance, we overwrite
+	// the provider in the previous state during a move or upgrade.
+	// This resulted in a race condition where a move would only
+	// be processed for the first instance that made it into that block
+	// (or multiple depending on parallelism level and interleaving).
+	//
+	// Therefore we save this during the expansion process before any
+	// changes are made to the previous state and use it during the
+	// upgrade or move state read path.
+	//
+	// This entire class of bugs is simply not possible in the new
+	// runtime due to it's design and separation of concerns.
+	providerInState addrs.Provider
+
 	// These are the fields that should be strictly used when this node is acting upon an ephemeral resource.
 	// The ephemeralCloseFn is initialized right before scheduling the renewal process.
 	//
```

**File**: `internal/tofu/node_resource_plan.go` (modified, +7/-0)
```diff
@@ -375,6 +375,13 @@ func (n *nodeExpandPlannableResource) resourceInstanceSubgraph(ctx context.Conte
 		a.preDestroyRefresh = n.preDestroyRefresh
 		a.generateConfigPath = n.generateConfigPath
 
+		// We must use the PrevRunState here as State has already had it's
+		// provider updated by the expander (because it's cursed)
+		prevProvider := evalCtx.PrevRunState().ResourceProvider(a.Addr.ContainingResource())
+		if prevProvider != nil {
+			a.providerInState = prevProvider.Provider
+		}
+
 		m = &NodePlannableResourceInstance{
 			NodeAbstractResourceInstance: a,
 
```

---

### Incident Patch 2: `d143688f` (2026-12-03)
**Commit Message**: Changes the implementation for multiline strings diff for the plan rendering (#4867)

Signed-off-by: Andrei Ciobanu <[REDACTED_EMAIL]>

**File**: `internal/command/jsonformat/collections/slice.go` (modified, +10/-22)
```diff
@@ -16,13 +16,13 @@ import (
 
 type TransformIndices func(before, after int) computed.Diff
 type ProcessIndices func(before, after int)
-type ShouldDiffElement[Input any] func(inputA, inputB Input) bool
+type IsComparableType[Input any] func(input Input) bool
 
 // TransformSlice compares two slices and returns a slice of computed.Diff and the action that was taken for the entire slice.
 // This function calls ProcessSlice to process the elements in the slices, which in turn uses the TransformIndices function to create the computed.Diff for each element based on their type.
-// ShouldDiffElement argument is used to determine if before and after elements should be 'diffed' with each other instead of marking the old element as deleted and the new element as created.
-// ShouldDiffElement argument is primarily useful to provide detailed differences for Object types and strings with multiple lines. It is called for each element in the both slices.
-func TransformSlice[Input any](before, after []Input, process TransformIndices, shouldDiffElement ShouldDiffElement[Input]) ([]computed.Diff, plans.Action) {
+// IsComparableType argument is used to determine if before and after elements should be 'diffed' with each other instead of marking the old element as deleted.
+// IsComparableType argument is primarily useful to provide detailed differences for Object types and strings. It is called for each element in the both slices.
+func TransformSlice[Input any](before, after []Input, process TransformIndices, isComparableType IsComparableType[Input]) ([]computed.Diff, plans.Action) {
 	current := plans.NoOp
 	if before != nil && after == nil {
 		current = plans.Delete
@@ -36,15 +36,15 @@ func TransformSlice[Input any](before, after []Input, process TransformIndices,
 		element := process(before, after)
 		elements = append(elements, element)
 		current = CompareActions(current, element.Action)
-	}, shouldDiffElement)
+	}, isComparableType)
 	return elements, current
 }
 
 // ProcessSlice compares two slices and returns a slice of computed.Diff, this function handles everything TransformSlice does, other than determining the operation.
 // Uses TransformIndices function to create the computed.Diff for each element based on their type.
-// ShouldDiffElement argument is used to determine if before and after elements should be 'diffed' with each other instead of marking the old element as deleted and the new element as created.
-// ShouldDiffElement argument is primarily useful to provide detailed differences for Object types and strings with multiple lines.
-func ProcessSlice[Input any](before, after []Input, process ProcessIndices, shouldDiffElement ShouldDiffElement[Input]) {
+// IsComparableType argument is used to determine if before and after elements should be 'diffed' with each other instead of marking the old element as deleted.
+// IsComparableType argument is primarily useful to provide detailed differences for Object types and strings. It is called for each element in the both slices.
+func ProcessSlice[Input any](before, after []Input, process ProcessIndices, isComparableType IsComparableType[Input]) {
 	lcs := objchange.LongestCommonSubsequence(before, after, func(before, after Input) bool {
 		return reflect.DeepEqual(before, after)
 	})
@@ -55,12 +55,8 @@ func ProcessSlice[Input any](before, after []Input, process ProcessIndices, shou
 		// longest common subsequence. We are going to just say that all of
 		// these have been deleted.
 		for beforeIx < len(before) && (lcsIx >= len(lcs) || !reflect.DeepEqual(before[beforeIx], lcs[lcsIx])) {
-			diffElements := afterIx < len(after) && shouldDiffElement(before[beforeIx], after[afterIx])
-			afterIsPartOfLCS := lcsIx < len(lcs) && reflect.DeepEqual(after[afterIx], lcs[lcsIx])
-			// After the longest common sequence, we've reached elements in before that are different and want to determine whether or not to diff them
-			// At this point, if the following becomes false, we will have two Changes in ChangeSlice, one for delete and one for create
-			// if the expression is true, we are processing the two before and after elements as a single change of Update type.
-			if diffElements && !afterIsPartOfLCS {
+			isObjectDiff := isComparableType(before[beforeIx]) && afterIx < len(after) && isComparableType(after[afterIx]) && (lcsIx >= len(lcs) || !reflect.DeepEqual(after[afterIx], lcs[lcsIx]))
+			if isObjectDiff {
 				process(beforeIx, afterIx)
 				beforeIx++
 				afterIx++
@@ -74,14 +70,6 @@ func ProcessSlice[Input any](before, after []Input, process ProcessIndices, shou
 		// Now, step through all the after values until hit the next item in the
 		// LCS. We are going to say that all of these have been created.
 		for afterIx < len(after) && (lcsIx >= len(lcs) || !reflect.DeepEqual(after[afterIx], lcs[lcsIx])) {
-			diffElements := beforeIx < len(before) && shouldDiffElement(before[beforeIx], after[afterIx])
-			if diffElements {
-				// If we are diffing the 
```

**File**: `internal/command/jsonformat/computed/renderers/primitive.go` (modified, +17/-2)
```diff
@@ -153,6 +153,20 @@ func (renderer primitiveRenderer) renderStringDiff(diff computed.Diff, indent in
 
 		if !beforeString.IsMultiline && !afterString.IsMultiline {
 			return fmt.Sprintf("%s %s %s%s", beforeString.RenderSimple(), opts.Colorize.Color("[yellow]->[reset]"), afterString.RenderSimple(), forcesReplacement(diff.Replace, opts))
+		} else if beforeString.IsMultiline && !afterString.IsMultiline {
+			beforeLines := strings.Split(beforeString.String, "\n")
+			res := make([]string, len(beforeLines))
+			for i, line := range beforeLines {
+				res[i] = fmt.Sprintf("%s%s", formatIndent(indent+2), line)
+			}
+			return fmt.Sprintf("<<-EOT%s\n%s\n%sEOT %s %s", forcesReplacement(diff.Replace, opts), strings.Join(res, "\n"), formatIndent(indent+1), opts.Colorize.Color("[yellow]->[reset]"), afterString.RenderSimple())
+		} else if afterString.IsMultiline && !beforeString.IsMultiline {
+			afterLines := strings.Split(afterString.String, "\n")
+			res := make([]string, len(afterLines))
+			for i, line := range afterLines {
+				res[i] = fmt.Sprintf("%s%s", formatIndent(indent+2), line)
+			}
+			return fmt.Sprintf("%s %s <<-EOT%s\n%s\n%sEOT", beforeString.RenderSimple(), opts.Colorize.Color("[yellow]->[reset]"), forcesReplacement(diff.Replace, opts), strings.Join(res, "\n"), formatIndent(indent+1))
 		}
 
 		beforeLines := strings.Split(beforeString.String, "\n")
@@ -171,11 +185,12 @@ func (renderer primitiveRenderer) renderStringDiff(diff computed.Diff, indent in
 
 			lines = append(lines, fmt.Sprintf("%s%s%s", formatIndent(indent+1), writeDiffActionSymbol(plans.NoOp, opts), beforeLines[beforeIx]))
 		}
-		isObjType := func(_, _ string) bool {
+		// The slice items type is already known so we don't need to run the inner comparison again
+		isComparableType := func(_ string) bool {
 			return false
 		}
 
-		collections.ProcessSlice(beforeLines, afterLines, processIndices, isObjType)
+		collections.ProcessSlice(beforeLines, afterLines, processIndices, isComparableType)
 	}
 
 	// We return early if we find non-multiline strings or JSON strings, so we
```

**File**: `internal/command/jsonformat/computed/renderers/renderer_test.go` (modified, +14/-18)
```diff
@@ -68,10 +68,9 @@ func TestRenderers_Human(t *testing.T) {
 			},
 			expected: `
 <<-EOT
-      - nu
-      - ll
-      + null
-    EOT
+        nu
+        ll
+    EOT -> null
 `,
 		},
 		"primitive_update_multiline_string_from_null": {
@@ -80,10 +79,9 @@ func TestRenderers_Human(t *testing.T) {
 				Action:   plans.Update,
 			},
 			expected: `
-<<-EOT
-      - null
-      + nu
-      + ll
+null -> <<-EOT
+        nu
+        ll
     EOT
 `,
 		},
@@ -366,10 +364,9 @@ jsonencode(
 			},
 			expected: `
 <<-EOT
-      - hello
-      - world
-      + hello world
-    EOT
+        hello
+        world
+    EOT -> "hello world"
 `,
 		},
 		"primitive_single_to_multi_update": {
@@ -378,10 +375,9 @@ jsonencode(
 				Action:   plans.Update,
 			},
 			expected: `
-<<-EOT
-      - hello world
-      + hello
-      + world
+"hello world" -> <<-EOT
+        hello
+        world
     EOT
 `,
 		},
@@ -2315,8 +2311,8 @@ jsonencode(
         EOT,
       ~ <<-EOT
             line1
-          - linex
-        EOT,
+            linex
+        EOT -> "line1",
     ]
 `,
 		},
```

**File**: `internal/command/jsonformat/differ/differ_test.go` (modified, +41/-15)
```diff
@@ -1579,10 +1579,8 @@ func TestValue_Outputs(t *testing.T) {
 				},
 			},
 			validateDiff: renderers.ValidateList([]renderers.ValidateDiffFunction{
-				renderers.ValidatePrimitive("old_one", nil, plans.Delete, false),
-				renderers.ValidatePrimitive("old_two", nil, plans.Delete, false),
-				renderers.ValidatePrimitive(nil, "new_one", plans.Create, false),
-				renderers.ValidatePrimitive(nil, "new_two", plans.Create, false),
+				renderers.ValidatePrimitive("old_one", "new_one", plans.Update, false),
+				renderers.ValidatePrimitive("old_two", "new_two", plans.Update, false),
 			}, plans.Update, false),
 		},
 		"primitive_delete": {
@@ -1759,8 +1757,9 @@ func TestValue_MultilineStringsInList(t *testing.T) {
 				},
 			},
 			validateDiff: renderers.ValidateList([]renderers.ValidateDiffFunction{
-				renderers.ValidatePrimitive("line1\nline2", "line1\nline2+", plans.Update, false),
-				renderers.ValidatePrimitive("line1", "line1\nline2", plans.Update, false),
+				renderers.ValidatePrimitive(nil, "line1\nline2+", plans.Create, false),
+				renderers.ValidatePrimitive("line1\nline2", "line1\nline2", plans.NoOp, false),
+				renderers.ValidatePrimitive("line1", nil, plans.Delete, false),
 			}, plans.Update, false),
 		},
 		"multiline_string_list_update_2": {
@@ -1779,9 +1778,9 @@ func TestValue_MultilineStringsInList(t *testing.T) {
 			},
 			validateDiff: renderers.ValidateList([]renderers.ValidateDiffFunction{
 				renderers.ValidatePrimitive("unchanged line", "unchanged line", plans.NoOp, false),
-				renderers.ValidatePrimitive("deleted line", nil, plans.Delete, false),
-				renderers.ValidatePrimitive("line1\nline2", "line1\nline2+", plans.Update, false),
-				renderers.ValidatePrimitive("line1", "line1\nline2", plans.Update, false),
+				renderers.ValidatePrimitive("deleted line", "line1\nline2+", plans.Update, false),
+				renderers.ValidatePrimitive("line1\nline2", "line1\nline2", plans.NoOp, false),
+				renderers.ValidatePrimitive("line1", nil, plans.Delete, false),
 			}, plans.Update, false),
 		},
 	}
@@ -1807,10 +1806,11 @@ func TestValue_PrimitiveAttributes(t *testing.T) {
 	// contexts of collections.
 
 	tcs := map[string]struct {
-		input              structured.Change
-		attribute          cty.Type
-		validateDiff       renderers.ValidateDiffFunction
-		validateSliceDiffs []renderers.ValidateDiffFunction // Lists are special in some cases.
+		input                 structured.Change
+		attribute             cty.Type
+		validateDiff          renderers.ValidateDiffFunction
+		validateSliceDiffs    []renderers.ValidateDiffFunction // Lists are special in some cases.
+		validateSetSliceDiffs []renderers.ValidateDiffFunction // Sets have a special rendering compared with lists.
 	}{
 		"primitive_create": {
 			input: structured.Change{
@@ -1834,6 +1834,9 @@ func TestValue_PrimitiveAttributes(t *testing.T) {
 			attribute:    cty.String,
 			validateDiff: renderers.ValidatePrimitive("old", "new", plans.Update, false),
 			validateSliceDiffs: []renderers.ValidateDiffFunction{
+				renderers.ValidatePrimitive("old", "new", plans.Update, false),
+			},
+			validateSetSliceDiffs: []renderers.ValidateDiffFunction{
 				renderers.ValidatePrimitive("old", nil, plans.Delete, false),
 				renderers.ValidatePrimitive(nil, "new", plans.Create, false),
 			},
@@ -1847,6 +1850,9 @@ func TestValue_PrimitiveAttributes(t *testing.T) {
 			attribute:    cty.String,
 			validateDiff: renderers.ValidatePrimitive("old", nil, plans.Update, false),
 			validateSliceDiffs: []renderers.ValidateDiffFunction{
+				renderers.ValidatePrimitive("old", nil, plans.Update, false),
+			},
+			validateSetSliceDiffs: []renderers.ValidateDiffFunction{
 				renderers.ValidatePrimitive("old", nil, plans.Delete, false),
 				renderers.ValidatePrimitive(nil, nil, plans.Create, false),
 			},
@@ -1860,6 +1866,9 @@ func TestValue_PrimitiveAttributes(t *testing.T) {
 			attribute:    cty.String,
 			validateDiff: renderers.ValidatePrimitive(nil, "new", plans.Update, false),
 			validateSliceDiffs: []renderers.ValidateDiffFunction{
+				renderers.ValidatePrimitive(nil, "new", plans.Update, false),
+			},
+			validateSetSliceDiffs: []renderers.ValidateDiffFunction{
 				renderers.ValidatePrimitive(nil, nil, plans.Delete, false),
 				renderers.ValidatePrimitive(nil, "new", plans.Create, false),
 			},
@@ -1892,6 +1901,9 @@ func TestValue_PrimitiveAttributes(t *testing.T) {
 			attribute:    cty.String,
 			validateDiff: renderers.ValidateSensitive(renderers.ValidatePrimitive("old", "new", plans.Update, false), true, true, plans.Update, false),
 			validateSliceDiffs: []renderers.ValidateDiffFunction{
+				renderers.ValidateSensitive(renderers.ValidatePrimitive("old", "new", plans.Update, false), true, true, plans.Update, false),
+			},
+			validateSetSliceDiffs: []renderers.ValidateDiffFunction{
 				renderers.ValidateSensitive(renderers.ValidatePrimitive("old", nil, plans.Delete, false), true, false, plans.Delete, false),
 			
```

**File**: `internal/command/jsonformat/differ/list.go` (modified, +6/-6)
```diff
@@ -6,15 +6,15 @@
 package differ
 
 import (
+	"github.com/zclconf/go-cty/cty"
+
 	"github.com/opentofu/opentofu/internal/command/jsonformat/collections"
 	"github.com/opentofu/opentofu/internal/command/jsonformat/computed"
 	"github.com/opentofu/opentofu/internal/command/jsonformat/computed/renderers"
-	"github.com/opentofu/opentofu/internal/command/jsonformat/jsondiff"
 	"github.com/opentofu/opentofu/internal/command/jsonformat/structured"
 	"github.com/opentofu/opentofu/internal/command/jsonformat/structured/attribute_path"
 	"github.com/opentofu/opentofu/internal/command/jsonprovider"
 	"github.com/opentofu/opentofu/internal/plans"
-	"github.com/zclconf/go-cty/cty"
 )
 
 func computeAttributeDiffAsList(change structured.Change, elementType cty.Type) computed.Diff {
@@ -46,11 +46,11 @@ func computeAttributeDiffAsList(change structured.Change, elementType cty.Type)
 		return ComputeDiffForType(value, elementType)
 	}
 
-	// This callback is used to determine if we should diff the elements in the slices instead of marking them as deleted and created.
-	shouldDiffElement := func(a, b interface{}) bool {
-		return elementType.IsObjectType() || jsondiff.ShouldDiffMultilineStrings(a, b)
+	isComparableType := func(_ interface{}) bool {
+		return elementType.IsObjectType() || elementType == cty.String
 	}
-	elements, current := collections.TransformSlice(sliceValue.Before, sliceValue.After, processIndices, shouldDiffElement)
+
+	elements, current := collections.TransformSlice(sliceValue.Before, sliceValue.After, processIndices, isComparableType)
 	return computed.NewDiff(renderers.List(elements), current, change.ReplacePaths.Matches())
 }
 
```

**File**: `internal/command/jsonformat/jsondiff/diff.go` (modified, +5/-5)
```diff
@@ -6,9 +6,10 @@
 package jsondiff
 
 import (
-	"github.com/zclconf/go-cty/cty"
 	"reflect"
 
+	"github.com/zclconf/go-cty/cty"
+
 	"github.com/opentofu/opentofu/internal/command/jsonformat/collections"
 	"github.com/opentofu/opentofu/internal/command/jsonformat/computed"
 	"github.com/opentofu/opentofu/internal/command/jsonformat/structured"
@@ -116,12 +117,11 @@ func (opts JsonOpts) processArray(change structured.ChangeSlice) computed.Diff {
 		return opts.Transform(change.GetChild(beforeIx, afterIx))
 	}
 
-	// This callback is used to determine if we should diff the elements in the slices instead of marking them as deleted and created.
-	shouldDiffElement := func(a, b interface{}) bool {
-		return (GetType(a) == Object && GetType(b) == Object) || ShouldDiffMultilineStrings(a, b)
+	isComparableType := func(v interface{}) bool {
+		return GetType(v) == Object || GetType(v) == String
 	}
 
-	return opts.Array(collections.TransformSlice(change.Before, change.After, processIndices, shouldDiffElement))
+	return opts.Array(collections.TransformSlice(change.Before, change.After, processIndices, isComparableType))
 }
 
 func (opts JsonOpts) processObject(change structured.ChangeMap) computed.Diff {
```

**File**: `internal/command/jsonformat/jsondiff/types.go` (modified, +0/-27)
```diff
@@ -8,7 +8,6 @@ package jsondiff
 import (
 	"encoding/json"
 	"fmt"
-	"strings"
 )
 
 type Type string
@@ -42,29 +41,3 @@ func GetType(val interface{}) Type {
 		panic(fmt.Sprintf("unrecognized json type %T", val))
 	}
 }
-
-// ShouldDiffMultilineStrings Checks if two values should be diffed as multiline strings.
-// It checks if both values are strings, and if they have a common line, without checking for a common line, we might end up mistaking a deletion as an update.
-// This function is used to determine if we should diff the elements in the slices instead of marking them as deleted and created.
-// Primarily used for collections.ShouldDiffElement callback.
-func ShouldDiffMultilineStrings(a, b any) bool {
-	isMultilineString := false
-	tA, tB := GetType(a), GetType(b)
-	// If the values are both string, we check if one of them contains newlines to determine if we should diff them,
-	if tA == String && tB == String {
-		isMultilineString = strings.Contains(a.(string), "\n") || strings.Contains(b.(string), "\n")
-	}
-	// Only in case the strings have a common line we should diff them,
-	if isMultilineString {
-		linesA := strings.Split(a.(string), "\n")
-		linesB := strings.Split(b.(string), "\n")
-		for _, line := range linesA {
-			for _, lineB := range linesB {
-				if line == lineB {
-					return true
-				}
-			}
-		}
-	}
-	return false
-}
```

**File**: `internal/command/jsonformat/plan_test.go` (modified, +33/-20)
```diff
@@ -979,9 +979,9 @@ new line`),
 			ExpectedOutput: `  # test_instance.example must be replaced
 -/+ resource "test_instance" "example" {
       ~ id         = "i-02ae66f368e8518a9" -> (known after apply)
-      ~ more_lines = <<-EOT # forces replacement
+      ~ more_lines = "original" -> <<-EOT # forces replacement
             original
-          + new line
+            new line
         EOT
     }`,
 		},
@@ -2289,8 +2289,7 @@ func TestResourceChange_primitiveList(t *testing.T) {
       ~ id         = "i-02ae66f368e8518a9" -> (known after apply)
       ~ list_field = [
             "aaaa",
-          - "bbbb",
-          + (known after apply),
+          ~ "bbbb" -> (known after apply),
             "cccc",
         ]
         # (1 unchanged attribute hidden)
@@ -2335,8 +2334,7 @@ func TestResourceChange_primitiveList(t *testing.T) {
       ~ id         = "i-02ae66f368e8518a9" -> (known after apply)
       ~ list_field = [
             "aaaa",
-          - "bbbb",
-          + (known after apply),
+          ~ "bbbb" -> (known after apply),
           + (known after apply),
             "cccc",
             # (2 unchanged elements hidden)
@@ -2356,6 +2354,7 @@ func TestResourceChange_primitiveList(t *testing.T) {
 					cty.StringVal("bbbb"),
 					cty.StringVal("cccc"),
 					cty.StringVal("line1\nline2\nline3"),
+					cty.StringVal("line4\nline5\nline6"),
 					cty.StringVal("dddd"),
 					cty.StringVal("ffff"),
 				}),
@@ -2367,6 +2366,8 @@ func TestResourceChange_primitiveList(t *testing.T) {
 					cty.StringVal("aaaa"),
 					cty.StringVal("line1\nline2+\nline3"),
 					cty.StringVal("ffff\nline2"),
+					cty.StringVal("ggggg"),
+					cty.StringVal("line8\nline8\nline9"),
 				}),
 			}),
 			Schema: &configschema.Block{
@@ -2381,19 +2382,30 @@ func TestResourceChange_primitiveList(t *testing.T) {
       ~ id         = "i-02ae66f368e8518a9" -> (known after apply)
       ~ list_field = [
             "aaaa",
-          - "bbbb",
-          - "cccc",
-          ~ <<-EOT
+          ~ "bbbb" -> <<-EOT
                 line1
-              - line2
-              + line2+
+                line2+
                 line3
             EOT,
-          - "dddd",
-          ~ <<-EOT
+          ~ "cccc" -> <<-EOT
                 ffff
-              + line2
+                line2
+            EOT,
+          ~ <<-EOT
+                line1
+                line2
+                line3
+            EOT -> "ggggg",
+          ~ <<-EOT
+              - line4
+              - line5
+              - line6
+              + line8
+              + line8
+              + line9
             EOT,
+          - "dddd",
+          - "ffff",
         ]
         # (1 unchanged attribute hidden)
     }`,
@@ -6717,8 +6729,9 @@ func TestResourceChange_sensitiveVariable(t *testing.T) {
       ~ list_field  = [
             # (1 unchanged element hidden)
             "friends",
-          - (sensitive value),
-          + ".",
+          # Warning: this attribute value will no longer be marked as sensitive
+          # after applying this change.
+          ~ (sensitive value),
         ]
       ~ map_key     = {
           # Warning: this attribute value will no longer be marked as sensitive
@@ -6836,8 +6849,9 @@ func TestResourceChange_sensitiveVariable(t *testing.T) {
   ~ resource "test_instance" "example" {
         id         = "i-02ae66f368e8518a9"
       ~ list_field = [
-          - "hello",
-          + (sensitive value),
+          # Warning: this attribute value will be marked as sensitive and will not
+          # display in UI output after applying this change.
+          ~ (sensitive value),
             "friends",
         ]
       ~ map_key    = {
@@ -6972,8 +6986,7 @@ func TestResourceChange_sensitiveVariable(t *testing.T) {
       ~ ami        = (sensitive value)
         id         = "i-02ae66f368e8518a9"
       ~ list_field = [
-          - (sensitive value),
-          + (sensitive value),
+          ~ (sensitive value),
             "friends",
         ]
       ~ map_key    = {
```

#### Recent Merged Pull Requests:
- **PR #4911** (2026-12-03): s3: Adopt inconsistent read mechanism from gcs backend (@cam72cam)
- **PR #4910** (2026-12-03): Fix race condition in cross-provider moved with instances (@cam72cam)
- **PR #4909** (closed): fix(backend/s3): bump aws-sdk-go-base/v2 to v2.0.0-beta.76 to fix debug logging corruption (@gomitrah)
- **PR #4906** (2026-12-03): Use paulhankin diff library for more efficient string diffs (@cam72cam)
- **PR #4902** (2026-12-01): e2etest: gitignore plugin dir for TestPlanShowWithEmbeddedSchema (@apparentlymart)
- **PR #4901** (closed): tofu: register checkable outputs during apply when omitted from targeted plan (@aplatogg)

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

## X. race condition in cross-provider moved with instances

**RULE**:
When implementing operations in `internal/tofu/node_resource_abstract.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in opentofu/opentofu. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `38d0abd6`: race condition in cross-provider moved with instances. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/tofu/node_resource_abstract.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// and use it if providerInState is not set in this context
	if n.providerInState.Type != "" {
		// We can't use storeProviderConfig (updated during DynamicExpand before we hit here) or
		// PrevRunState (updated during readState move path, which calls this per instance)
		//
		// We previously used PrevRunState, but it resulted in race conditions
		// https://github.com/opentofu/opentofu/issues/4880
		prevProviderAddr = n.providerInState
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	// and use it if prevRunState is not set in this context
	prevRunState := evalCtx.PrevRunState()
	if prevRunState != nil {
		prevProviderAddr = prevRunState.ResourceProvider(addr.AffectedAbsResource()).Provider
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `38d0abd6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
