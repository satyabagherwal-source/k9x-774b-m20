# Domain G — Architecture Intelligence: Architecture Intelligence: mattermost-mattermost-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T14:50:19.710Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T14:50:19.710Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mattermost-mattermost-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mattermost-mattermost-learnings.md`  
> **Source**: github ([https://github.com/mattermost/mattermost](https://github.com/mattermost/mattermost))  
> **Source Version**: `b88f85b6`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T14:50:07.647Z  
> **Learning ID**: `learn-github-mattermost-mattermost`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mattermost/mattermost

> **Canonical Artifact**: `07_PROJECT_LEARNING/mattermost-mattermost-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mattermost/mattermost](https://github.com/mattermost/mattermost))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T14:50:07.639Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mattermost/mattermost`
- **Description**: Mattermost is an open source platform for secure collaboration across the entire software development lifecycle..
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 39838 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `server/channels/api4/post_utils.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package api4

import (
	"net/http"

	"github.com/mattermost/mattermost/server/public/model"
	"github.com/mattermost/mattermost/server/v8/channels/app"
	"github.com/mattermost/mattermost/server/v8/channels/utils"
)

func userCreatePostPermissionCheckWithContext(c *Context, channelId string) {
	hasPermission := false
	if ok, _ := c.App.SessionHasPermissionToChannel(c.AppContext, *c.AppContext.Session(), channelId, model.PermissionCreatePost); ok {
		hasPermission = true
	} else if channel, err := c.App.GetChannel(c.AppContext, channelId); err == nil {
		// Temporary permission check method until advanced permissions, please do not copy
		if channel.Type == model.ChannelTypeOpen && c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionCreatePostPublic) {
			hasPermission = true
		}
	}

	if !hasPermission {
		c.SetPermissionError(model.PermissionCreatePost)
		return
	}

	if !requireChannelWriteAccessByID(c, channelId) {
		return
	}
}

func postHardenedModeCheckWithContext(where string, c *Context, props model.StringInterface) {
	if appErr := app.PostHardenedModeCheckWithApp(c.App, c.AppContext.Session().IsIntegration(), props); appErr != nil {
		appErr.Where = where
		c.Err = appErr
	}
}

func postPriorityCheckWithContext(where string, c *Context, priority *model.PostPriority, rootId string) {
	appErr := app.PostPriorityCheckWithApp(where, c.App, c.AppContext, c.AppContext.Session().UserId, priority, rootId)
	if appErr != nil {
		appErr.Where = where
		c.Err = appErr
	}
}

// postBurnOnReadCheckWithContext runs the channel/participant checks and then
// the ABAC create_burn_on_read_post policy check.
//
// The policy check is here rather than inside PostBurnOnReadCheckWithApp
// because the scheduled-post send job calls that function too: a post that was
// allowed when the user scheduled it must still send, even if the policy has
// since tightened.
//
// It must also stay after the create-post permission check that both callers
// run first. A user who cannot post in the channel at all is refused on that
// basis rather than told burn-on-read is unavailable, and a burn-on-read allow
// must never override a create-post deny.
func postBurnOnReadCheckWithContext(where string, c *Context, post *model.Post, channel *model.Channel) {
	appErr := app.PostBurnOnReadCheckWithApp(where, c.App, c.AppContext, post.UserId, post.ChannelId, post.Type, channel)
	if appErr != nil {
		appErr.Where = where
		c.Err = appErr
		return
	}

	if post.Type != model.PostTypeBurnOnRead {
		return
	}

	if !c.App.HasPermissionToChannelAction(c.AppContext, post.UserId, c.AppContext.Session().Roles, post.ChannelId, model.AccessControlPolicyActionCreateBurnOnReadPost) {
		c.Err = model.NewAppError(where, "api.post.create_post.burn_on_read.abac_denied.app_error", nil, "", http.StatusForbidden)
	}
}

// checkUploadFilePermissionForNewFiles checks upload_file permission only when
// adding new files to a post, preventing permission bypass via cross-channel file attachments.
func checkUploadFilePermissionForNewFiles(c *Context, newFileIds []string, originalPost *model.Post) {
	if len(newFileIds) == 0 {
		return
	}

	originalFileIDsMap := make(map[string]bool, len(originalPost.FileIds))
	for _, fileID := range originalPost.FileIds {
		originalFileIDsMap[fileID] = true
	}

	hasNewFiles := false
	for _, fileID := range newFileIds {
		if !originalFileIDsMap[fileID] {
			hasNewFiles = true
			break
		}
	}

	if hasNewFiles {
		checkUploadFileAttachmentPermission(c, "checkUploadFilePermissionForNewFiles", originalPost.ChannelId)
	}
}

// checkUploadFileAttachmentPermission checks both the upload_file permission and
// the upload_file_attachment permission policy for the channel. Every path that
// uploads a file or attaches one to content in a channel must run it.
func checkUploadFileAttachmentPermission(c *Context, where string, channelID string) {
	if ok, _ := c.App.SessionHasPermissionToChannel(c.AppContext, *c.AppContext.Session(), channelID, model.PermissionUploadFile); !ok {
		c.SetPermissionError(model.PermissionUploadFile)
		return
	}

	if !c.App.HasPermissionToChannelAction(c.AppContext, c.AppContext.Session().UserId, c.AppContext.Session().Roles, channelID, model.AccessControlPolicyActionUploadFileAttachment) {
		c.Err = model.NewAppError(where, "api.file.upload_file.abac_denied.app_error", nil, "", http.StatusForbidden)
	}
}

// checkEditFileAttachmentPermission checks edit_file_attachment permission
// when file IDs are being changed (files added or removed) during post edit.
func checkEditFileAttachmentPermission(c *Context, newFileIds []string, originalPost *model.Post) {
	if utils.SliceEqualUnordered(newFileIds, originalPost.FileIds) {
		return
	}
	if ok, _ := c.App.SessionHasPermissionToChannel(c.AppContext, *c.AppContext.Session(), originalPost.ChannelId, model.PermissionEditFileAttachment); !ok {
		c.SetPermissionError(model.PermissionEditFileAttachment)
	}
}

// postAttributeValuesForCreate turns the submitted metadata values into PropertyValues to
// write with the post.
//
// When nothing was submitted this returns (nil, nil) before any lookup, channel or property,
// which is what keeps createPost byte-identical to its pre-feature behaviour — the reason
// this is safe to add to the most-used endpoint in the product.
func postAttributeValuesForCreate(c *Context, post *model.Post) ([]*model.PropertyValue, *model.AppError) {
	items := post.Metadata.GetPropertyValues()
	if len(items) == 0 {
		return nil, nil
	}

	if !c.App.Config().FeatureFlags.PostAttributes {
		return nil, model.NewAppError("Api4.createPost", "api.post.create_post.attributes_feature_disabled.app_error", nil, "", http.StatusBadRequest)
	}
	if !model.MinimumEnterpriseAdvancedLicense(c.App.License()) {
		return nil, model.NewAppError("Api4.createPost", "api.property.post_attributes.license.app_error", nil, "", http.StatusNotImplemented)
	}

	// Fetched only once there are values to check: the team ID decides which team-scoped
	// fields apply. CreatePostAsUserWithFlags reads the same channel again a moment later.
	channel, appErr := c.App.GetChannel(c.AppContext, post.ChannelId)
	if appErr != nil {
		return nil, appErr
	}

	values, fields, err := c.App.PreparePostPropertyValuesForCreate(c.AppContext, items, channel)
	if err != nil {
		return nil, model.AsAppError(err)
	}

	for _, field := range fields {
		if !c.App.CanSetPostPropertyValueOnCreate(c.AppContext, c.AppContext.Session().UserId, field, channel) {
			return nil, model.NewAppError("Api4.createPost", "api.post.create_post.attribute_no_permission.app_error", nil, "", http.StatusForbidden)
		}
	}

	return values, nil
}

```

### Core Architecture Module: `server/channels/api4/webhook.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package api4

import (
	"cmp"
	"encoding/json"
	"net/http"

	"github.com/mattermost/mattermost/server/public/model"
	"github.com/mattermost/mattermost/server/public/shared/mlog"
)

func (api *API) InitWebhook() {
	api.BaseRoutes.IncomingHooks.Handle("", api.APISessionRequired(createIncomingHook)).Methods(http.MethodPost)
	api.BaseRoutes.IncomingHooks.Handle("", api.APISessionRequired(getIncomingHooks)).Methods(http.MethodGet)
	api.BaseRoutes.IncomingHook.Handle("", api.APISessionRequired(getIncomingHook)).Methods(http.MethodGet)
	api.BaseRoutes.IncomingHook.Handle("", api.APISessionRequired(updateIncomingHook)).Methods(http.MethodPut)
	api.BaseRoutes.IncomingHook.Handle("", api.APISessionRequired(deleteIncomingHook)).Methods(http.MethodDelete)

	api.BaseRoutes.OutgoingHooks.Handle("", api.APISessionRequired(createOutgoingHook)).Methods(http.MethodPost)
	api.BaseRoutes.OutgoingHooks.Handle("", api.APISessionRequired(getOutgoingHooks)).Methods(http.MethodGet)
	api.BaseRoutes.OutgoingHook.Handle("", api.APISessionRequired(getOutgoingHook)).Methods(http.MethodGet)
	api.BaseRoutes.OutgoingHook.Handle("", api.APISessionRequired(updateOutgoingHook)).Methods(http.MethodPut)
	api.BaseRoutes.OutgoingHook.Handle("", api.APISessionRequired(deleteOutgoingHook)).Methods(http.MethodDelete)
	api.BaseRoutes.OutgoingHook.Handle("/regen_token", api.APISessionRequired(regenOutgoingHookToken)).Methods(http.MethodPost)
}

func createIncomingHook(c *Context, w http.ResponseWriter, r *http.Request) {
	var hook model.IncomingWebhook
	if jsonErr := json.NewDecoder(r.Body).Decode(&hook); jsonErr != nil {
		c.SetInvalidParamWithErr("incoming_webhook", jsonErr)
		return
	}

	channel, err := c.App.GetChannel(c.AppContext, hook.ChannelId)
	if err != nil {
		c.Err = err
		return
	}

	auditRec := c.MakeAuditRecord(model.AuditEventCreateIncomingHook, model.AuditStatusFail)
	defer c.LogAuditRec(auditRec)
	model.AddEventParameterAuditableToAuditRec(auditRec, "incoming_webhook", &hook)
	model.AddEventParameterAuditableToAuditRec(auditRec, "channel", channel)
	c.LogAudit("attempt")

	if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionManageOwnIncomingWebhooks) {
		c.SetPermissionError(model.PermissionManageOwnIncomingWebhooks)
		return
	}

	// Channel access policies do not apply to incoming webhooks, so this is the RBAC check alone.
	if ok, _ := c.App.SessionHasPermissionToReadChannelRBACOnly(c.AppContext, *c.AppContext.Session(), channel); !ok {
		c.LogAudit("fail - bad channel permissions")
		c.SetPermissionError(model.PermissionReadChannelContent)
		return
	}

	userId := c.AppContext.Session().UserId
	if hook.UserId != "" && hook.UserId != userId {
		if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionManageOthersIncomingWebhooks) {
			c.LogAudit("fail - inappropriate permissions")
			c.SetPermissionError(model.PermissionManageOthersIncomingWebhooks)
			return
		}

		var hookUser *model.User
		if hookUser, err = c.App.GetUser(c.AppContext, hook.UserId); err != nil {
			c.Err = err
			return
		}

		if err := c.App.ValidateIncomingWebhookUser(c.AppContext, *c.AppContext.Session(), hookUser, channel); err != nil {
			c.LogAudit("fail - invalid webhook user")
			c.SetError(err)
			return
		}

		userId = hook.UserId
	}

	if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionBypassIncomingWebhookChannelLock) {
		hook.ChannelLocked = true
		hook.ChannelId = channel.Id
	}

	incomingHook, err := c.App.CreateIncomingWebhookForChannel(userId, channel, &hook)
	if err != nil {
		c.Err = err
		return
	}

	auditRec.Success()
	auditRec.AddEventResultState(incomingHook)
	auditRec.AddEventObjectType("hook")
	c.LogAudit("success")

	w.WriteHeader(http.StatusCreated)
	if err := json.NewEncoder(w).Encode(incomingHook); err != nil {
		c.Logger.Warn("Error while writing response", mlog.Err(err))
	}
}

func updateIncomingHook(c *Context, w http.ResponseWriter, r *http.Request) {
	c.RequireHookId()
	if c.Err != nil {
		return
	}

	var updatedHook model.IncomingWebhook
	if jsonErr := json.NewDecoder(r.Body).Decode(&updatedHook); jsonErr != nil {
		c.SetInvalidParamWithErr("incoming_webhook", jsonErr)
		return
	}

	// The hook being updated in the payload must be the same one as indicated in the URL.
	if updatedHook.Id != c.Params.HookId {
		c.SetInvalidParam("hook_id")
		return
	}

	auditRec := c.MakeAuditRecord(model.AuditEventUpdateIncomingHook, model.AuditStatusFail)
	model.AddEventParameterToAuditRec(auditRec, "hook_id", c.Params.HookId)
	model.AddEventParameterAuditableToAuditRec(auditRec, "updated_hook", &updatedHook)
	defer c.LogAuditRec(auditRec)
	c.LogAudit("attempt")

	oldHook, err := c.App.GetIncomingWebhook(c.Params.HookId)
	if err != nil {
		c.Err = err
		return
	}
	auditRec.AddEventPriorState(oldHook)
	auditRec.AddEventObjectType("incoming_webhook")

	updatedHook.TeamId = cmp.Or(updatedHook.TeamId, oldHook.TeamId)

	if updatedHook.TeamId != oldHook.TeamId {
		c.Err = model.NewAppError("updateIncomingHook", "api.webhook.team_mismatch.app_error", nil, "user_id="+c.AppContext.Session().UserId, http.StatusBadRequest)
		return
	}

	channel, err := c.App.GetChannel(c.AppContext, updatedHook.ChannelId)
	if err != nil {
		c.Err = err
		return
	}
	auditRec.AddMeta("channel_id", channel.Id)
	auditRec.AddMeta("channel_name", channel.Name)

	if channel.TeamId != updatedHook.TeamId {
		c.SetInvalidParam("channel_id")
		return
	}

	if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionManageOwnIncomingWebhooks) {
		c.SetPermissionError(model.PermissionManageOwnIncomingWebhooks)
		return
	}

	if c.AppContext.Session().UserId != oldHook.UserId && !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionManageOthersIncomingWebhooks) {
		c.LogAudit("fail - inappropriate permissions")
		c.SetPermissionError(model.PermissionManageOthersIncomingWebhooks)
		return
	}

	if channel.Type != model.ChannelTypeOpen {
		if ok, _ := c.App.SessionHasPermissionToReadChannelRBACOnly(c.AppContext, *c.AppContext.Session(), channel); !ok {
			c.LogAudit("fail - bad channel permissions")
			c.SetPermissionError(model.PermissionReadChannelContent)
			return
		}
	}

	// Moving the hook must not attribute its owner's posts to a channel they cannot access.
	if updatedHook.ChannelId != oldHook.ChannelId {
		if err := c.App.ValidateIncomingWebhookUserChannelAccess(c.AppContext, oldHook.UserId, channel); err != nil {
			c.LogAudit("fail - invalid webhook user")
			c.SetError(err)
			return
		}
	}

	if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionBypassIncomingWebhookChannelLock) {
		updatedHook.ChannelLocked = true
		updatedHook.ChannelId = channel.Id
	}

	incomingHook, err := c.App.UpdateIncomingWebhook(oldHook, &updatedHook)
	if err != nil {
		c.Err = err
		return
	}

	auditRec.AddEventResultState(incomingHook)
	auditRec.Success()
	c.LogAudit("success")

	w.WriteHeader(http.StatusCreated)
	if err := json.NewEncoder(w).Encode(incomingHook); err != nil {
		c.Logger.Warn("Error while writing response", mlog.Err(err))
	}
}

func getIncomingHooks(c *Context, w http.ResponseWriter, r *http.Request) {
	var (
		teamID = r.URL.Query().Get("team_id")
		userID = c.AppContext.Session().UserId

		hooks  []*model.IncomingWebhook
		appErr *model.AppError
		js     []byte
		err    error
	)

	if teamID != "" {
		if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), teamID, model.PermissionManageOwnIncomingWebhooks) {
			c.SetPermissionError(model.PermissionManageOwnIncomingWebhooks)
			return
		}

		// Remove userId as a filter if they have permission to manage others.
		if c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), teamID, model.PermissionManageOthersIncomingWebhooks) {
			userID = ""
		}

		hooks, appErr = c.App.GetIncomingWebhooksForTeamPageByUser(teamID, userID, c.Params.Page, c.Params.PerPage)
	} else {
		if !c.App.SessionHasPermissionTo(*c.AppContext.Session(), model.PermissionManageOwnIncomingWebhooks) {
			c.SetPermissionError(model.PermissionManageOwnIncomingWebhooks)
			return
		}

		// Remove userId as a filter if they have permission to manage others.
		if c.App.SessionHasPermissionTo(*c.AppContext.Session(), model.PermissionManageOthersIncomingWebhooks) {
			userID = ""
		}

		hooks, appErr = c.App.GetIncomingWebhooksPageByUser(userID, c.Params.Page, c.Params.PerPage)
	}

	if appErr != nil {
		c.Err = appErr
		return
	}

	if c.Params.IncludeTotalCount {
		totalCount, appErr := c.App.GetIncomingWebhooksCount(teamID, userID)

		if appErr != nil {
			c.Err = appErr
			return
		}

		hooksWithCount := model.IncomingWebhooksWithCount{Webhooks: hooks, TotalCount: totalCount}
		js, err = json.Marshal(hooksWithCount)
	} else {
		js, err = json.Marshal(hooks)
	}

	if err != nil {
		c.Err = model.NewAppError("getIncomingHooks", "api.marshal_error", nil, "", http.StatusInternalServerError).Wrap(err)
		return
	}

	if _, err := w.Write(js); err != nil {
		c.Logger.Warn("Error while writing response", mlog.Err(err))
	}
}

func getIncomingHook(c *Context, w http.ResponseWriter, r *http.Request) {
	c.RequireHookId()
	if c.Err != nil {
		return
	}

	hookId := c.Params.HookId

	var err *model.AppError
	var hook *model.IncomingWebhook
	var channel *model.Channel

	hook, err = c.App.GetIncomingWebhook(hookId)
	if err != nil {
		c.Err = err
		return
	}

	auditRec := c.MakeAuditRecord(model.AuditEventGetIncomingHook, model.AuditStatusFail)
	defer c.LogAuditRec(auditRec)
	model.AddEventParameterToAuditRec(auditRec, "hook_id", c.Params.HookId)
	auditRec.AddMeta("hook_id", hook.Id)
	auditRec.AddMeta("hook_display", hook.DisplayName)
	auditRec.AddMeta("channel_id", hook.ChannelId)
	auditRec.AddMeta("team_id", hook.TeamId)
	c.LogAudit("attempt")

	channe
```

### Core Architecture Module: `server/channels/api4/webhook_local.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package api4

import (
	"encoding/json"
	"net/http"

	"github.com/mattermost/mattermost/server/public/model"
	"github.com/mattermost/mattermost/server/public/shared/mlog"
)

func (api *API) InitWebhookLocal() {
	api.BaseRoutes.IncomingHooks.Handle("", api.APILocal(localCreateIncomingHook)).Methods(http.MethodPost)
	api.BaseRoutes.IncomingHooks.Handle("", api.APILocal(getIncomingHooks)).Methods(http.MethodGet)
	api.BaseRoutes.IncomingHook.Handle("", api.APILocal(getIncomingHook)).Methods(http.MethodGet)
	api.BaseRoutes.IncomingHook.Handle("", api.APILocal(updateIncomingHook)).Methods(http.MethodPut)
	api.BaseRoutes.IncomingHook.Handle("", api.APILocal(deleteIncomingHook)).Methods(http.MethodDelete)

	api.BaseRoutes.OutgoingHooks.Handle("", api.APILocal(localCreateOutgoingHook)).Methods(http.MethodPost)
	api.BaseRoutes.OutgoingHooks.Handle("", api.APILocal(getOutgoingHooks)).Methods(http.MethodGet)
	api.BaseRoutes.OutgoingHook.Handle("", api.APILocal(getOutgoingHook)).Methods(http.MethodGet)
	api.BaseRoutes.OutgoingHook.Handle("", api.APILocal(updateOutgoingHook)).Methods(http.MethodPut)
	api.BaseRoutes.OutgoingHook.Handle("", api.APILocal(deleteOutgoingHook)).Methods(http.MethodDelete)
}

func localCreateIncomingHook(c *Context, w http.ResponseWriter, r *http.Request) {
	var hook model.IncomingWebhook
	if jsonErr := json.NewDecoder(r.Body).Decode(&hook); jsonErr != nil {
		c.SetInvalidParamWithErr("incoming_webhook", jsonErr)
		return
	}

	if hook.UserId == "" {
		c.SetInvalidParam("user_id")
		return
	}

	channel, err := c.App.GetChannel(c.AppContext, hook.ChannelId)
	if err != nil {
		c.Err = err
		return
	}

	if _, err = c.App.GetUser(c.AppContext, hook.UserId); err != nil {
		c.Err = err
		return
	}

	auditRec := c.MakeAuditRecord(model.AuditEventLocalCreateIncomingHook, model.AuditStatusFail)
	defer c.LogAuditRec(auditRec)
	model.AddEventParameterAuditableToAuditRec(auditRec, "hook", &hook)
	model.AddEventParameterAuditableToAuditRec(auditRec, "channel", channel)
	c.LogAudit("attempt")

	incomingHook, err := c.App.CreateIncomingWebhookForChannel(hook.UserId, channel, &hook)
	if err != nil {
		c.Err = err
		return
	}

	auditRec.Success()
	auditRec.AddEventResultState(incomingHook)
	auditRec.AddEventObjectType("incoming_webhook")
	c.LogAudit("success")

	w.WriteHeader(http.StatusCreated)
	if err := json.NewEncoder(w).Encode(incomingHook); err != nil {
		c.Logger.Warn("Error while writing response", mlog.Err(err))
	}
}

func localCreateOutgoingHook(c *Context, w http.ResponseWriter, r *http.Request) {
	var hook model.OutgoingWebhook
	if jsonErr := json.NewDecoder(r.Body).Decode(&hook); jsonErr != nil {
		c.SetInvalidParamWithErr("outgoing_webhook", jsonErr)
		return
	}

	auditRec := c.MakeAuditRecord(model.AuditEventCreateOutgoingHook, model.AuditStatusFail)
	defer c.LogAuditRec(auditRec)
	model.AddEventParameterAuditableToAuditRec(auditRec, "hook", &hook)
	c.LogAudit("attempt")

	if hook.CreatorId == "" {
		c.SetInvalidParam("creator_id")
		return
	}

	_, err := c.App.GetUser(c.AppContext, hook.CreatorId)
	if err != nil {
		c.Err = err
		return
	}

	rhook, err := c.App.CreateOutgoingWebhook(&hook)
	if err != nil {
		c.LogAudit("fail")
		c.Err = err
		return
	}

	auditRec.Success()
	auditRec.AddEventResultState(rhook)
	auditRec.AddEventObjectType("outgoing_webhook")
	c.LogAudit("success")

	w.WriteHeader(http.StatusCreated)
	if err := json.NewEncoder(w).Encode(rhook); err != nil {
		c.Logger.Warn("Error while writing response", mlog.Err(err))
	}
}

```

### Core Architecture Module: `server/channels/app/email/utils.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package email

import (
	"cmp"

	"github.com/mattermost/mattermost/server/v8/channels/utils"
	"github.com/mattermost/mattermost/server/v8/platform/shared/mail"
)

func (es *Service) mailServiceConfig(replyToAddress string) *mail.SMTPConfig {
	emailSettings := es.config().EmailSettings
	hostname := utils.GetHostnameFromSiteURL(*es.config().ServiceSettings.SiteURL)

	replyToAddress = cmp.Or(replyToAddress, *emailSettings.ReplyToAddress)

	cfg := mail.SMTPConfig{
		Hostname:                          hostname,
		ConnectionSecurity:                *emailSettings.ConnectionSecurity,
		SkipServerCertificateVerification: *emailSettings.SkipServerCertificateVerification,
		ServerName:                        *emailSettings.SMTPServer,
		Server:                            *emailSettings.SMTPServer,
		Port:                              *emailSettings.SMTPPort,
		ServerTimeout:                     *emailSettings.SMTPServerTimeout,
		Username:                          *emailSettings.SMTPUsername,
		Password:                          *emailSettings.SMTPPassword,
		EnableSMTPAuth:                    *emailSettings.EnableSMTPAuth,
		SendEmailNotifications:            *emailSettings.SendEmailNotifications,
		FeedbackName:                      *emailSettings.FeedbackName,
		FeedbackEmail:                     *emailSettings.FeedbackEmail,
		ReplyToAddress:                    replyToAddress,
	}
	return &cfg
}

func (es *Service) GetTrackFlowStartedByRole(isFirstAdmin bool, isSystemAdmin bool) string {
	trackFlowStartedByRole := "su"

	if isFirstAdmin {
		trackFlowStartedByRole = "fa"
	} else if isSystemAdmin {
		trackFlowStartedByRole = "sa"
	}

	return trackFlowStartedByRole
}

```

### Core Architecture Module: `server/channels/app/entities/core.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package entities

import (
	"context"
	"encoding/json"
	"fmt"
	"regexp"
	"strconv"
	"strings"
	"time"
	"unicode"

	"github.com/mattermost/mattermost/server/public/model"
)

const (
	CoreTimeTypeID         = CoreOwner + refSeparator + "time"
	coreTimeRFC3339Pattern = `[0-9]{4}-[0-9]{2}-[0-9]{2}[Tt][0-9]{2}:[0-9]{2}:[0-9]{2}(?:\.[0-9]{1,9})?(?:[Zz]|[+-][0-9]{2}:[0-9]{2})`
	// Clock + required zone keeps bare times and issue ids from matching.
	// Accepts 16:30 CET, 16.30 CET, 4:30pm CET, 4.30 p.m. CET, 4pm CET.
	coreTimeClockZonePattern = `(?i)(?:(?:[01]?\d|2[0-3])[:.][0-5]\d(?::[0-5]\d)?(?:\s*[ap]\.?m\.?)?|(?:0?[1-9]|1[0-2])(?:[:.][0-5]\d)?\s*[ap]\.?m\.?)\s*(?:UTC|GMT|Z|CET|CEST|EET|EEST|WET|WEST|BST|EST|EDT|CST|CDT|MST|MDT|PST|PDT|AKST|AKDT|HST|IST|JST|KST|AEST|AEDT|ACST|ACDT|AWST|NZST|NZDT)`
)

// Fixed offsets for the abbreviations we recognize. The abbreviation itself
// encodes daylight-saving (CET vs CEST), so we do not need a geo zone database.
var coreTimeZoneOffsets = map[string]int{
	"UTC": 0, "GMT": 0, "Z": 0,
	"CET": 3600, "CEST": 7200,
	"EET": 7200, "EEST": 10800,
	"WET": 0, "WEST": 3600, "BST": 3600,
	"EST": -5 * 3600, "EDT": -4 * 3600,
	"CST": -6 * 3600, "CDT": -5 * 3600,
	"MST": -7 * 3600, "MDT": -6 * 3600,
	"PST": -8 * 3600, "PDT": -7 * 3600,
	"AKST": -9 * 3600, "AKDT": -8 * 3600,
	"HST": -10 * 3600,
	"IST": 5*3600 + 30*60,
	"JST": 9 * 3600, "KST": 9 * 3600,
	"AEST": 10 * 3600, "AEDT": 11 * 3600,
	"ACST": 9*3600 + 30*60, "ACDT": 10*3600 + 30*60,
	"AWST": 8 * 3600,
	"NZST": 12 * 3600, "NZDT": 13 * 3600,
}

var (
	coreTimeClockZoneRE = regexp.MustCompile(`(?i)^(\d{1,2})(?:[:.](\d{2}))?(?::(\d{2}))?\s*([ap]\.?m\.?)?\s*([A-Za-z]{1,5})$`)
	coreTimeHourPMRE    = regexp.MustCompile(`(?i)^(\d{1,2})\s*([ap]\.?m\.?)\s*([A-Za-z]{1,5})$`)
)

func init() {
	ensureCore()
}

func ensureCore() {
	must(AddType(CoreOwner, &model.EntityType{Name: "time", DisplayName: "Time"}))
	must(AddMatcher(CoreOwner, &model.EntityMatcher{Name: "time.rfc3339", Type: "time", Pattern: coreTimeRFC3339Pattern, Boundary: "token"}))
	must(AddMatcher(CoreOwner, &model.EntityMatcher{Name: "time.clock_zone", Type: "time", Pattern: coreTimeClockZonePattern, Boundary: "token"}))
}

func must(err error) {
	if err != nil {
		panic(err)
	}
}

// CoreLookup describes a value using a built-in type. createAt is the post's
// creation time in Unix milliseconds. It dates a clock that names no day.
// Zero means the current time.
func CoreLookup(_ context.Context, typeID, value string, createAt int64) (*model.EntityCard, error) {
	switch typeID {
	case CoreTimeTypeID:
		return coreTimeCard(value, createAt)
	default:
		return nil, fmt.Errorf("unsupported entity")
	}
}

func coreTimeCard(value string, createAt int64) (*model.EntityCard, error) {
	parsed, err := parseCoreTime(value, createAt)
	if err != nil {
		return nil, err
	}
	utc := parsed.UTC()
	blocks, err := json.Marshal([]map[string]any{
		{
			"type": "text",
			"text": fmt.Sprintf("**UTC:** %s", utc.Format("15:04 MST")),
		},
		{
			"type":      "text",
			"text":      fmt.Sprintf("As written: %s", value),
			"is_subtle": true,
		},
	})
	if err != nil {
		return nil, err
	}
	return &model.EntityCard{
		TypeID:  CoreTimeTypeID,
		Value:   value,
		Title:   "Timestamp",
		Instant: utc.UnixMilli(),
		Blocks:  blocks,
	}, nil
}

func parseCoreTime(value string, createAt int64) (time.Time, error) {
	value = strings.TrimSpace(value)
	if value == "" {
		return time.Time{}, fmt.Errorf("unsupported entity")
	}
	normalized := strings.ToUpper(value)
	if parsed, err := time.Parse(time.RFC3339Nano, normalized); err == nil {
		return parsed, nil
	}
	if parsed, err := time.Parse(time.RFC3339, normalized); err == nil {
		return parsed, nil
	}
	if parsed, err := parseCoreTimeClockZone(value, createAt); err == nil {
		return parsed, nil
	}
	return time.Time{}, fmt.Errorf("unsupported entity")
}

func parseCoreTimeClockZone(value string, createAt int64) (time.Time, error) {
	compact := collapseSpaces(value)
	if m := coreTimeClockZoneRE.FindStringSubmatch(compact); m != nil {
		hour, err := strconv.Atoi(m[1])
		if err != nil {
			return time.Time{}, fmt.Errorf("unsupported entity")
		}
		minute := 0
		if m[2] != "" {
			minute, err = strconv.Atoi(m[2])
			if err != nil {
				return time.Time{}, fmt.Errorf("unsupported entity")
			}
		}
		second := 0
		if m[3] != "" {
			second, err = strconv.Atoi(m[3])
			if err != nil {
				return time.Time{}, fmt.Errorf("unsupported entity")
			}
		}
		meridiem := m[4]
		zone := strings.ToUpper(m[5])
		if meridiem == "" && m[2] == "" {
			return time.Time{}, fmt.Errorf("unsupported entity")
		}
		hour, err = applyMeridiem(hour, meridiem)
		if err != nil {
			return time.Time{}, err
		}
		return clockInZone(hour, minute, second, zone, createAt)
	}
	if m := coreTimeHourPMRE.FindStringSubmatch(compact); m != nil {
		hour, err := strconv.Atoi(m[1])
		if err != nil {
			return time.Time{}, fmt.Errorf("unsupported entity")
		}
		hour, err = applyMeridiem(hour, m[2])
		if err != nil {
			return time.Time{}, err
		}
		return clockInZone(hour, 0, 0, strings.ToUpper(m[3]), createAt)
	}
	return time.Time{}, fmt.Errorf("unsupported entity")
}

func collapseSpaces(value string) string {
	var b strings.Builder
	b.Grow(len(value))
	prevSpace := false
	for _, r := range value {
		if unicode.IsSpace(r) {
			if !prevSpace {
				b.WriteByte(' ')
				prevSpace = true
			}
			continue
		}
		prevSpace = false
		b.WriteRune(r)
	}
	return strings.TrimSpace(b.String())
}

func applyMeridiem(hour int, meridiem string) (int, error) {
	meridiem = strings.ToLower(strings.ReplaceAll(meridiem, ".", ""))
	switch meridiem {
	case "":
		if hour < 0 || hour > 23 {
			return 0, fmt.Errorf("unsupported entity")
		}
		return hour, nil
	case "am":
		if hour < 1 || hour > 12 {
			return 0, fmt.Errorf("unsupported entity")
		}
		if hour == 12 {
			return 0, nil
		}
		return hour, nil
	case "pm":
		if hour < 1 || hour > 12 {
			return 0, fmt.Errorf("unsupported entity")
		}
		if hour == 12 {
			return 12, nil
		}
		return hour + 12, nil
	default:
		return 0, fmt.Errorf("unsupported entity")
	}
}

func clockInZone(hour, minute, second int, zone string, createAt int64) (time.Time, error) {
	if minute < 0 || minute > 59 || second < 0 || second > 59 {
		return time.Time{}, fmt.Errorf("unsupported entity")
	}
	offset, ok := coreTimeZoneOffsets[zone]
	if !ok {
		return time.Time{}, fmt.Errorf("unsupported entity")
	}
	loc := time.FixedZone(zone, offset)
	ref := time.Now()
	if createAt > 0 {
		ref = time.UnixMilli(createAt)
	}
	ref = ref.In(loc)
	return time.Date(ref.Year(), ref.Month(), ref.Day(), hour, minute, second, 0, loc), nil
}

```

### Core Architecture Module: `server/channels/app/guarded_hooks.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

// Channel-guard dispatch helpers.
//
// Each runGuarded<Hook> helper implements two-phase plugin dispatch: Phase A fans out to non-guard
// plugins via RunMultiHookExcluding (fail-open, preserving RunMultiHook semantics — when guards is
// empty the exclude list is empty and the iteration is identical to plain RunMultiHook); Phase B
// calls each guard claimant in PluginId-sorted order via the *WithRPCErr companion, and fail-closed
// on transport errors. Phase B's for-range is a no-op when there are no guards, so unguarded
// channels traverse the same single linear flow with zero extra work beyond the Phase A dispatch.
//
// Allow-by-default for non-implementing claimants: a plugin may register a channel guard without
// implementing every guarded hook. When Phase B reaches such a claimant, the *WithRPCErr
// companion's g.implemented[<HookID>] gate skips the RPC call entirely and returns zero values with
// a nil error. The helper's three guard branches all skip in that case, so the claimant contributes
// nothing, basically: "this plugin had no opinion on this hook." Iteration continues to the next
// claimant.
package app

import (
	"cmp"
	"net/http"
	"slices"

	"github.com/mattermost/mattermost/server/public/model"
	"github.com/mattermost/mattermost/server/public/plugin"
	"github.com/mattermost/mattermost/server/public/shared/mlog"
	"github.com/mattermost/mattermost/server/public/shared/request"
	"github.com/mattermost/mattermost/server/v8/channels/store"
)

// resolveGuards returns the (sorted-by-PluginId) guard slice for channelID along with a
// non-nil rejectErr when the request must fail-close (plugin system disabled, or a specific
// claimant is inactive). The helper picks the right operator-facing log message internally.
// (nil, nil) means the channel is unguarded — Phase A still runs (with no exclusions) and
// Phase B's loop becomes a no-op. (guards, nil) means proceed with two-phase dispatch.
func (a *App) resolveGuards(rctx request.CTX, channelID, callerName string) (guards []*store.ChannelGuard, rejectErr *model.AppError) {
	ch := a.Channels()
	raw := ch.getGuardsForChannel(channelID)
	if len(raw) == 0 {
		return nil, nil
	}
	sorted := append([]*store.ChannelGuard(nil), raw...)
	slices.SortFunc(sorted, func(a, b *store.ChannelGuard) int { return cmp.Compare(a.PluginId, b.PluginId) })
	env := ch.GetPluginsEnvironment()
	if env == nil {
		// Plugin system disabled in config or not yet initialized, but guards exist for this
		// channel. Operator action: flip PluginSettings.Enable on, or remove the guards.
		return sorted, logAndErrPluginsDisabled(rctx, channelID, callerName)
	}
	var inactive []string
	for _, g := range sorted {
		if !env.IsActive(g.PluginId) {
			inactive = append(inactive, g.PluginId)
		}
	}
	if len(inactive) > 0 {
		return sorted, logAndErrPluginInactive(rctx, channelID, inactive, callerName)
	}
	return sorted, nil
}

// logAndErrPluginInactive emits an operator-facing Error log identifying the specific guard
// plugins that are currently inactive, then returns a generic 503 AppError. A guard plugin
// being down is an operational failure: the request must be rejected, but internal plugin IDs
// do not belong in the user-facing response. Operators read the log to diagnose which plugin
// to recover.
func logAndErrPluginInactive(rctx request.CTX, channelID string, pluginIDs []string, callerName string) *model.AppError {
	rctx.Logger().Error("Channel guard rejected operation: claiming plugin is not active",
		mlog.String("error_id", "guard_plugin_inactive"),
		mlog.String("channel_id", channelID),
		mlog.Array("plugin_ids", pluginIDs),
		mlog.String("caller", callerName),
	)
	return model.NewAppError(callerName, "app.plugin.inactive_guard.app_error", nil, "", http.StatusServiceUnavailable)
}

// logAndErrPluginsDisabled emits an operator-facing Error log when the plugin system is off
// (PluginSettings.Enable == false or not yet initialized) but guards are still cached for the
// channel. Distinct from logAndErrPluginInactive: the cause is the global plugin switch, not
// a specific plugin failure. Returns the same generic 503 to the user.
func logAndErrPluginsDisabled(rctx request.CTX, channelID, callerName string) *model.AppError {
	rctx.Logger().Error("Channel guard rejected operation: plugin system is disabled but guards exist for this channel",
		mlog.String("error_id", "plugins_disabled_with_guards"),
		mlog.String("channel_id", channelID),
		mlog.String("caller", callerName),
	)
	return model.NewAppError(callerName, "app.plugin.inactive_guard.app_error", nil, "", http.StatusServiceUnavailable)
}

func appErrHookFailed(pluginID, callerName string, err error) *model.AppError {
	appErr := model.NewAppError(callerName, "app.plugin.guard_hook_failed.app_error",
		map[string]any{"PluginID": pluginID}, "", http.StatusServiceUnavailable)
	if err != nil {
		return appErr.Wrap(err)
	}
	return appErr
}

func pluginIDsOf(guards []*store.ChannelGuard) []string {
	ids := make([]string, len(guards))
	for i, g := range guards {
		ids[i] = g.PluginId
	}
	return ids
}

// runGuardedMessageWillBePosted dispatches MessageWillBePosted. Returns the (possibly
// replaced) post, the IDs of plugins that received the post content (for delivery tracking),
// or an AppError on rejection or RPC failure. The returned IDs are non-nil only on success;
// the caller records delivery after the post is saved, since the post has no ID at hook time.
func (a *App) runGuardedMessageWillBePosted(rctx request.CTX, post *model.Post) (*model.Post, []string, *model.AppError) {
	guards, rejectErr := a.resolveGuards(rctx, post.ChannelId, "createPost")

	// Guard plugin is unavailable — fail-closed (logged with attribution).
	if rejectErr != nil {
		return nil, nil, rejectErr
	}

	var metadata *model.PostMetadata
	if post.Metadata != nil {
		metadata = post.Metadata.Copy()
	}

	trackPluginDelivery := a.deliveryTrackingEnabled()
	var deliveredPluginIDs []string

	// Phase A: fan out to non-guard plugins, fail-open. With empty guards the exclude list is
	// empty and behavior is identical to plain RunMultiHook.
	var rejectionError *model.AppError
	pCtx := pluginContext(rctx)
	a.ch.RunMultiHookExcluding(pluginIDsOf(guards), func(hooks plugin.Hooks, manifest *model.Manifest) bool {
		replacementPost, rejectionReason := hooks.MessageWillBePosted(pCtx, post.ForPlugin())
		if trackPluginDelivery && manifest != nil {
			deliveredPluginIDs = append(deliveredPluginIDs, manifest.Id)
		}

		if rejectionReason != "" {
			id := "Post rejected by plugin. " + rejectionReason
			if rejectionReason == plugin.DismissPostError {
				id = plugin.DismissPostError
			}
			rejectionError = model.NewAppError("createPost", id, nil, "", http.StatusBadRequest)
			return false
		}
		if replacementPost != nil {
			post = replacementPost
			restorePriorityAndValues(post, metadata)
		}
		return true
	}, plugin.MessageWillBePostedID)
	if rejectionError != nil {
		return nil, nil, rejectionError
	}

	// Phase B: call each guard claimant in PluginId-sorted order, fail-closed.
	for _, g := range guards {
		hooks, err := a.Channels().HooksForPluginWithRPCErr(g.PluginId)
		if err != nil {
			// Active→inactive race: plugin deactivated between resolveGuards and now.
			return nil, nil, logAndErrPluginInactive(rctx, post.ChannelId, []string{g.PluginId}, "CreatePost")
		}
		replacement, reason, rpcErr := hooks.MessageWillBePostedWithRPCErr(pCtx, post.ForPlugin())
		if rpcErr != nil {
			return nil, nil, appErrHookFailed(g.PluginId, "CreatePost", rpcErr)
		}
		if reason != "" {
			id := "Post rejected by plugin. " + reason
			if reason == plugin.DismissPostError {
				id = plugin.DismissPostError
			}
			return nil, nil, model.NewAppError("createPost", id, nil, "", http.StatusBadRequest)
		}
		if replacement != nil {
			post = replacement
			restorePriorityAndValues(post, metadata)
		}
		if trackPluginDelivery {
			deliveredPluginIDs = append(deliveredPluginIDs, g.PluginId)
		}
	}

	return post, deliveredPluginIDs, nil
}

// restorePriorityAndValues puts the original post's priority and property values back on a
// plugin's replacement post. Values are validated before the hooks run, and a plugin sets
// values through the plugin API, not by rewriting the post here.
func restorePriorityAndValues(replacement *model.Post, original *model.PostMetadata) {
	if replacement.Metadata != nil && original != nil {
		replacement.Metadata.Priority = original.Priority
		replacement.Metadata.PropertyValues = original.PropertyValues
	} else {
		replacement.Metadata = original
	}
}

// runGuardedMessageWillBeUpdated dispatches MessageWillBeUpdated. In the non-guarded
// hook variant, either newPost == nil OR rejectionReason != "" signals rejection.
func (a *App) runGuardedMessageWillBeUpdated(rctx request.CTX, newPost, oldPost *model.Post) (*model.Post, *model.AppError) {
	guards, rejectErr := a.resolveGuards(rctx, oldPost.ChannelId, "UpdatePost")

	// Guard plugin is unavailable — fail-closed (logged with attribution).
	if rejectErr != nil {
		return nil, rejectErr
	}

	// buildUpdateRejectionErr mirrors the legacy error shape at post.go UpdatePost.
	buildUpdateRejectionErr := func(reason string) *model.AppError {
		id := "Post rejected by plugin. " + reason
		if reason == plugin.DismissPostError {
			id = plugin.DismissPostError
		}
		return model.NewAppError("UpdatePost", id, nil, "", http.StatusBadRequest)
	}

	trackPluginDelivery := a.deliveryTrackingEnabled()
	var deliveredPluginIDs []string

	// Deferred so a later rejection cannot discard plugins that already received the content.
	// oldPost carries the same id and channel as newPost, and is non-nil on every exit.
	defer func() {
		a.RecordPostDeliveryToPlugins(rctx, deliveredPluginIDs, oldPost)
	}()

	// Phase A: fan out to non-guard plugins, fail-open. With empty guards the exclude list is
	// empty 
```

### Core Architecture Module: `server/channels/app/imaging/utils.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package imaging

import (
	"image"
	"image/color"

	"github.com/boxes-ltd/imaging"
)

type rawImg interface {
	Set(x, y int, c color.Color)
	Opaque() bool
}

func isFullyTransparent(c color.Color) bool {
	// TODO: This can be optimized by checking the color type and
	// only extract the needed alpha value.
	_, _, _, a := c.RGBA()
	return a == 0
}

// FillImageTransparency fills in-place all the fully transparent pixels of the
// input image with the given color.
func FillImageTransparency(img image.Image, c color.Color) {
	var i rawImg

	bounds := img.Bounds()

	fillFunc := func() {
		for y := bounds.Min.Y; y < bounds.Max.Y; y++ {
			for x := bounds.Min.X; x < bounds.Max.X; x++ {
				if isFullyTransparent(img.At(x, y)) {
					i.Set(x, y, c)
				}
			}
		}
	}

	switch raw := img.(type) {
	case *image.Alpha:
		i = raw
	case *image.Alpha16:
		i = raw
	case *image.Gray:
		i = raw
	case *image.Gray16:
		i = raw
	case *image.NRGBA:
		i = raw
		col := color.NRGBAModel.Convert(c).(color.NRGBA)
		fillFunc = func() {
			for y := bounds.Min.Y; y < bounds.Max.Y; y++ {
				for x := bounds.Min.X; x < bounds.Max.X; x++ {
					i := raw.PixOffset(x, y)
					if raw.Pix[i+3] == 0x00 {
						raw.Pix[i] = col.R
						raw.Pix[i+1] = col.G
						raw.Pix[i+2] = col.B
						raw.Pix[i+3] = col.A
					}
				}
			}
		}
	case *image.NRGBA64:
		i = raw
		col := color.NRGBA64Model.Convert(c).(color.NRGBA64)
		fillFunc = func() {
			for y := bounds.Min.Y; y < bounds.Max.Y; y++ {
				for x := bounds.Min.X; x < bounds.Max.X; x++ {
					i := raw.PixOffset(x, y)
					a := uint16(raw.Pix[i+6])<<8 | uint16(raw.Pix[i+7])
					if a == 0 {
						raw.Pix[i] = uint8(col.R >> 8)
						raw.Pix[i+1] = uint8(col.R)
						raw.Pix[i+2] = uint8(col.G >> 8)
						raw.Pix[i+3] = uint8(col.G)
						raw.Pix[i+4] = uint8(col.B >> 8)
						raw.Pix[i+5] = uint8(col.B)
						raw.Pix[i+6] = uint8(col.A >> 8)
						raw.Pix[i+7] = uint8(col.A)
					}
				}
			}
		}
	case *image.Paletted:
		i = raw
		fillFunc = func() {
			for i := range raw.Palette {
				if isFullyTransparent(raw.Palette[i]) {
					raw.Palette[i] = c
				}
			}
		}
	case *image.RGBA:
		i = raw
		col := color.RGBAModel.Convert(c).(color.RGBA)
		fillFunc = func() {
			for y := bounds.Min.Y; y < bounds.Max.Y; y++ {
				for x := bounds.Min.X; x < bounds.Max.X; x++ {
					i := raw.PixOffset(x, y)
					if raw.Pix[i+3] == 0x00 {
						raw.Pix[i] = col.R
						raw.Pix[i+1] = col.G
						raw.Pix[i+2] = col.B
						raw.Pix[i+3] = col.A
					}
				}
			}
		}
	case *image.RGBA64:
		i = raw
		col := color.RGBA64Model.Convert(c).(color.RGBA64)
		fillFunc = func() {
			for y := bounds.Min.Y; y < bounds.Max.Y; y++ {
				for x := bounds.Min.X; x < bounds.Max.X; x++ {
					i := raw.PixOffset(x, y)
					a := uint16(raw.Pix[i+6])<<8 | uint16(raw.Pix[i+7])
					if a == 0 {
						raw.Pix[i] = uint8(col.R >> 8)
						raw.Pix[i+1] = uint8(col.R)
						raw.Pix[i+2] = uint8(col.G >> 8)
						raw.Pix[i+3] = uint8(col.G)
						raw.Pix[i+4] = uint8(col.B >> 8)
						raw.Pix[i+5] = uint8(col.B)
						raw.Pix[i+6] = uint8(col.A >> 8)
						raw.Pix[i+7] = uint8(col.A)
					}
				}
			}
		}
	default:
		return
	}

	if !i.Opaque() {
		fillFunc()
	}
}

// FillCenter creates an image with the specified dimensions and fills it with
// the centered and scaled source image.
func FillCenter(img image.Image, w, h int) *image.NRGBA {
	return imaging.Fill(img, w, h, imaging.Center, imaging.Lanczos)
}

// Fit scales down the image to fit within the specified maximum dimensions,
// preserving the aspect ratio.
func Fit(img image.Image, maxW, maxH int) *image.NRGBA {
	return imaging.Fit(img, maxW, maxH, imaging.Lanczos)
}

```

### Core Architecture Module: `server/channels/app/import_utils.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package app

import (
	"crypto/rand"
	"math/big"
)

const (
	passwordSpecialChars     = "!$%^&*(),."
	passwordNumbers          = "0123456789"
	passwordUpperCaseLetters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
	passwordLowerCaseLetters = "abcdefghijklmnopqrstuvwxyz"
	passwordAllChars         = passwordSpecialChars + passwordNumbers + passwordUpperCaseLetters + passwordLowerCaseLetters
)

func randInt(maxInt int) (int, error) {
	val, err := rand.Int(rand.Reader, big.NewInt(int64(maxInt)))
	if err != nil {
		return 0, err
	}
	return int(val.Int64()), nil
}

func generatePassword(minimumLength int) (string, error) {
	upperIdx, err := randInt(len(passwordUpperCaseLetters))
	if err != nil {
		return "", err
	}
	numberIdx, err := randInt(len(passwordNumbers))
	if err != nil {
		return "", err
	}
	lowerIdx, err := randInt(len(passwordLowerCaseLetters))
	if err != nil {
		return "", err
	}
	specialIdx, err := randInt(len(passwordSpecialChars))
	if err != nil {
		return "", err
	}

	// Make sure we are guaranteed at least one of each type to meet any possible password complexity requirements.
	password := string([]rune(passwordUpperCaseLetters)[upperIdx]) +
		string([]rune(passwordNumbers)[numberIdx]) +
		string([]rune(passwordLowerCaseLetters)[lowerIdx]) +
		string([]rune(passwordSpecialChars)[specialIdx])

	for len(password) < minimumLength {
		i, err := randInt(len(passwordAllChars))
		if err != nil {
			return "", err
		}
		password = password + string([]rune(passwordAllChars)[i])
	}

	return password, nil
}

```

### Core Architecture Module: `server/channels/app/platform/searchengine.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package platform

import (
	"github.com/mattermost/mattermost/server/public/model"
	"github.com/mattermost/mattermost/server/public/shared/mlog"
)

func (ps *PlatformService) StartSearchEngine() (string, string) {
	if ps.SearchEngine.ElasticsearchEngine != nil {
		ps.esWatcher = newSearchEngineWatcher(ps)
		ps.esWatcher.start()
	}

	configListenerId := ps.AddConfigListener(func(oldConfig *model.Config, newConfig *model.Config) {
		if ps.SearchEngine == nil {
			return
		}

		if err := ps.SearchEngine.UpdateConfig(newConfig); err != nil {
			ps.Log().Error("Failed to update search engine config", mlog.Err(err))
		}

		oldESCfg := oldConfig.ElasticsearchSettings
		newESCfg := newConfig.ElasticsearchSettings
		startingES := ps.SearchEngine.ElasticsearchEngine != nil &&
			!model.SafeDereference(oldESCfg.EnableIndexing) &&
			model.SafeDereference(newESCfg.EnableIndexing)
		stoppingES := ps.SearchEngine.ElasticsearchEngine != nil &&
			model.SafeDereference(oldESCfg.EnableIndexing) &&
			!model.SafeDereference(newESCfg.EnableIndexing)
		connectionChanged := ps.SearchEngine.ElasticsearchEngine != nil &&
			(model.SafeDereference(oldESCfg.ConnectionURL) != model.SafeDereference(newESCfg.ConnectionURL) ||
				model.SafeDereference(oldESCfg.Username) != model.SafeDereference(newESCfg.Username) ||
				model.SafeDereference(oldESCfg.Password) != model.SafeDereference(newESCfg.Password) ||
				model.SafeDereference(oldESCfg.Sniff) != model.SafeDereference(newESCfg.Sniff))
		startingBackfill := !model.SafeDereference(oldESCfg.EnableSearchPublicChannelsWithoutMembership) &&
			model.SafeDereference(newESCfg.EnableSearchPublicChannelsWithoutMembership)

		if connectionChanged {
			// Signal the watcher to tear down the stale client before
			// re-evaluating. The watcher will call Stop() + Start()
			// with the new settings on its next tick.
			ps.esWatcher.requestRestart()
		} else if startingES || stoppingES {
			ps.esWatcher.reevaluate()
		}

		// Backfill was enabled but ES was already running (not starting fresh).
		if startingBackfill && !startingES {
			ps.Go(func() {
				engine := ps.SearchEngine.ElasticsearchEngine
				if engine == nil || !engine.IsActive() || !engine.IsIndexingEnabled() {
					ps.Log().Warn("Elasticsearch not available for channel_type backfill")
					return
				}
				ps.backfillPostsChannelType(engine)
			})
		}
	})

	licenseListenerId := ps.AddLicenseListener(func(oldLicense, newLicense *model.License) {
		if ps.SearchEngine == nil {
			return
		}
		if oldLicense == nil && newLicense != nil {
			// License added -- watcher will try Start() on next evaluation.
			ps.esWatcher.reevaluate()
		} else if oldLicense != nil && newLicense == nil {
			// License removed -- tell the watcher to stop the engine.
			// The watcher will then retry Start() which returns nil
			// without a license, so it backs off gracefully.
			if ps.SearchEngine.ElasticsearchEngine != nil {
				ps.esWatcher.requestRestart()
			}
		}
	})

	return configListenerId, licenseListenerId
}

// SearchEngineConnectionTested is called after a successful connection test
// with the given settings. Testing doesn't start the engine, so if it isn't
// running, wake the watcher to retry Start() now rather than after its backoff.
// The watcher starts the engine with the saved config, so a test of other
// connection settings is ignored; waking the watcher also resets its backoff.
func (ps *PlatformService) SearchEngineConnectionTested(tested model.ElasticsearchSettings) {
	engine := ps.SearchEngine.ElasticsearchEngine
	if engine == nil || engine.IsActive() || !sameSearchEngineConnection(tested, ps.Config().ElasticsearchSettings) {
		return
	}
	ps.esWatcher.reevaluate()
}

// sameSearchEngineConnection reports whether a and b connect to the same
// cluster in the same way.
func sameSearchEngineConnection(a, b model.ElasticsearchSettings) bool {
	return model.SafeDereference(a.Backend) == model.SafeDereference(b.Backend) &&
		model.SafeDereference(a.ConnectionURL) == model.SafeDereference(b.ConnectionURL) &&
		model.SafeDereference(a.Username) == model.SafeDereference(b.Username) &&
		model.SafeDereference(a.Password) == model.SafeDereference(b.Password) &&
		model.SafeDereference(a.Sniff) == model.SafeDereference(b.Sniff) &&
		model.SafeDereference(a.SkipTLSVerification) == model.SafeDereference(b.SkipTLSVerification) &&
		model.SafeDereference(a.CA) == model.SafeDereference(b.CA) &&
		model.SafeDereference(a.ClientCert) == model.SafeDereference(b.ClientCert) &&
		model.SafeDereference(a.ClientKey) == model.SafeDereference(b.ClientKey)
}

func (ps *PlatformService) StopSearchEngine() {
	if ps.esWatcher != nil {
		ps.esWatcher.stop()
	}
	ps.RemoveConfigListener(ps.searchConfigListenerId)
	ps.RemoveLicenseListener(ps.searchLicenseListenerId)
	if ps.SearchEngine != nil && ps.SearchEngine.ElasticsearchEngine != nil && ps.SearchEngine.ElasticsearchEngine.IsActive() {
		if err := ps.SearchEngine.ElasticsearchEngine.Stop(); err != nil {
			ps.Log().Error("Failed to stop Elasticsearch engine", mlog.Err(err))
		}
	}
}

```

### Core Architecture Module: `server/channels/app/platform/searchengine_watcher.go`
```
// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
// See LICENSE.txt for license information.

package platform

import (
	"context"
	"sync"
	"sync/atomic"
	"time"

	"github.com/mattermost/mattermost/server/public/model"
	"github.com/mattermost/mattermost/server/public/shared/mlog"
	"github.com/mattermost/mattermost/server/public/shared/request"
	"github.com/mattermost/mattermost/server/v8/platform/services/searchengine"
)

// Watcher tuning knobs -- declared as vars so tests can override them.
var (
	searchEngineRetryInitial        = 15 * time.Second
	searchEngineRetryMax            = 5 * time.Minute
	searchEngineHealthInterval      = 60 * time.Second
	searchEngineHealthFailThreshold = 3
	searchEngineStopTimeout         = 15 * time.Second
)

// searchEngineWatcher monitors an Elasticsearch engine's health and manages
// its lifecycle (Start / Stop) in a single background goroutine. All engine
// state mutations happen inside this goroutine, eliminating races between
// concurrent callers.
//
// External code communicates with the watcher through two signals:
//   - reevaluate():     wake the watcher for immediate re-evaluation
//   - requestRestart(): tell the watcher to Stop() before re-evaluating
type searchEngineWatcher struct {
	ps     *PlatformService
	engine searchengine.SearchEngineInterface

	// Coordination -- accessed from multiple goroutines.
	mu           sync.Mutex
	cancel       context.CancelFunc // nil when not running
	done         chan struct{}      // closed when goroutine exits
	notifyCh     chan struct{}      // buffered(1), non-blocking wake signal
	forceRestart int32              // atomic: 1 = stop engine before next evaluation
}

// watcherLoopState holds per-goroutine loop state. Declared locally in run()
// and passed by pointer to helpers, so an abandoned goroutine and a fresh one
// never share these fields.
type watcherLoopState struct {
	backoff             time.Duration
	consecutiveFailures int
}

func newSearchEngineWatcher(ps *PlatformService) *searchEngineWatcher {
	return &searchEngineWatcher{
		ps:     ps,
		engine: ps.SearchEngine.ElasticsearchEngine,
	}
}

// start launches the watcher goroutine. Idempotent: no-op if already running.
func (w *searchEngineWatcher) start() {
	w.mu.Lock()
	defer w.mu.Unlock()

	if w.cancel != nil {
		return
	}

	ctx, cancel := context.WithCancel(context.Background())
	w.cancel = cancel
	w.done = make(chan struct{})
	w.notifyCh = make(chan struct{}, 1)

	done := w.done
	notifyCh := w.notifyCh
	go func() {
		defer close(done)
		w.run(ctx, notifyCh)
	}()
}

// stop cancels the watcher and waits for it to exit with a bounded timeout.
// If the watcher is stuck (e.g. in a blocking Start() call), the goroutine is
// abandoned and will self-terminate when the blocking call returns. The mutex
// is NOT held during the wait.
func (w *searchEngineWatcher) stop() {
	w.mu.Lock()
	cancel := w.cancel
	done := w.done
	w.cancel = nil
	w.done = nil
	w.notifyCh = nil
	w.mu.Unlock()

	if cancel == nil {
		return
	}

	cancel()

	select {
	case <-done:
	case <-time.After(searchEngineStopTimeout):
		w.ps.Log().Warn("Search engine watcher did not stop in time; abandoning goroutine",
			mlog.Duration("timeout", searchEngineStopTimeout))
	}
}

// reevaluate sends a non-blocking signal to the watcher to re-evaluate engine
// state immediately. Safe to call on a nil receiver.
func (w *searchEngineWatcher) reevaluate() {
	if w == nil {
		return
	}

	w.mu.Lock()
	ch := w.notifyCh
	w.mu.Unlock()

	if ch != nil {
		select {
		case ch <- struct{}{}:
		default:
		}
	}
}

// requestRestart sets a flag that tells the watcher to Stop() the engine
// before its next evaluation cycle, then wakes it for immediate re-evaluation.
// Used when connection settings change or the license is removed.
// Safe to call on a nil receiver.
func (w *searchEngineWatcher) requestRestart() {
	if w == nil {
		return
	}
	atomic.StoreInt32(&w.forceRestart, 1)
	w.reevaluate()
}

// run is the watcher's main loop. It drives a simple state machine:
//
//	(start)
//	   |
//	   v
//	forceRestart? --yes--> Stop()
//	   |
//	   v
//	IsEnabled()? --no---> PARK (wait for notify or cancel)
//	   |
//	  yes
//	   |
//	   v
//	IsActive()? --yes---> HEALTH CHECK (periodic)
//	   |                        |
//	  no                 N consecutive failures
//	   |                        |
//	   v                   Stop() engine
//	RETRY <---------------------+
//	   |
//	   | wait (exponential backoff, interruptible)
//	   v
//	Start()
//	   |--error--> backoff*2 (capped), retry
//	   |--ok-----> reset backoff, HEALTH CHECK
//
//	Any state -- ctx.Done() --> EXIT
//	Any state -- reevaluate --> immediate re-evaluation
func (w *searchEngineWatcher) run(ctx context.Context, notifyCh <-chan struct{}) {
	if w.engine == nil {
		return
	}

	// Safety net: if the engine is still active when the goroutine exits
	// (e.g. Start() completed just as the context was canceled), stop it so
	// it is not left running with no goroutine to manage it.
	defer func() {
		if w.engine.IsActive() {
			w.ps.Log().Info("Search engine watcher: stopping engine on goroutine exit",
				mlog.String("engine", w.engine.GetName()))
			if err := w.engine.Stop(); err != nil {
				w.ps.Log().Warn("Search engine watcher: Stop() failed on goroutine exit",
					mlog.Err(err),
					mlog.String("engine", w.engine.GetName()))
			}
		}
	}()

	s := &watcherLoopState{backoff: searchEngineRetryInitial}
	rctx := request.EmptyContext(w.ps.logger)

	timer := time.NewTimer(0) // immediate first evaluation
	defer timer.Stop()

	for {
		if !w.waitForEvent(ctx, timer, notifyCh, s) {
			return
		}
		w.applyForceRestart()
		if w.parkIfDisabled(timer) {
			continue
		}
		if w.startIfInactive(ctx, timer, s) {
			continue
		}
		w.healthCheck(rctx, timer, s)
	}
}

// waitForEvent blocks until the timer fires, a notify arrives, or the context
// is cancelled. Returns false when the watcher should exit.
func (w *searchEngineWatcher) waitForEvent(ctx context.Context, timer *time.Timer, notifyCh <-chan struct{}, s *watcherLoopState) bool {
	for {
		select {
		case <-ctx.Done():
			return false
		case <-notifyCh:
			// Something changed -- re-evaluate immediately.
			timer.Reset(0)
			s.backoff = searchEngineRetryInitial
			s.consecutiveFailures = 0
			continue
		case <-timer.C:
		}

		// Prioritize shutdown: if select picked timer.C and ctx.Done()
		// simultaneously (random when both are ready), exit now.
		return ctx.Err() == nil
	}
}

// applyForceRestart checks and clears the force-restart flag. If set and the
// engine is active, it stops the engine so the next evaluation cycle will
// create a fresh client.
func (w *searchEngineWatcher) applyForceRestart() {
	if !atomic.CompareAndSwapInt32(&w.forceRestart, 1, 0) {
		return
	}
	if w.engine.IsActive() {
		w.ps.Log().Info("Search engine watcher: force-restart requested, stopping engine",
			mlog.String("engine", w.engine.GetName()))
		if err := w.engine.Stop(); err != nil {
			w.ps.Log().Warn("Search engine watcher: Stop() failed during force-restart",
				mlog.Err(err),
				mlog.String("engine", w.engine.GetName()))
		}
	}
}

// parkIfDisabled stops the engine (if active) and parks the watcher when the
// engine is disabled. Returns true when parked (caller should continue the
// loop without scheduling a timer -- the next wake comes from reevaluate).
func (w *searchEngineWatcher) parkIfDisabled(timer *time.Timer) bool {
	if w.engine.IsEnabled() {
		return false
	}
	if w.engine.IsActive() {
		if err := w.engine.Stop(); err != nil {
			w.ps.Log().Warn("Search engine watcher: Stop() returned error while disabling",
				mlog.Err(err),
				mlog.String("engine", w.engine.GetName()))
		}
	}
	w.ps.Log().Info("Search engine watcher: engine disabled, parking")
	timer.Stop()
	return true
}

// parkIfUnlicensed parks the watcher when the server has no Elasticsearch
// license. Returns true when parked (caller should continue the loop).
func (w *searchEngineWatcher) parkIfUnlicensed(timer *time.Timer) bool {
	license := w.ps.License()
	if license != nil && model.SafeDereference(license.Features.Elasticsearch) {
		return false
	}
	w.ps.Log().Info("Search engine watcher: engine not active (no Elasticsearch license), parking",
		mlog.String("engine", w.engine.GetName()))
	timer.Stop()
	return true
}

// startIfInactive attempts to start the engine when it is not active.
// Returns true when it handled the state (caller should continue the loop).
func (w *searchEngineWatcher) startIfInactive(ctx context.Context, timer *time.Timer, s *watcherLoopState) bool {
	if w.engine.IsActive() {
		return false
	}

	if err := w.engine.Start(ctx); err != nil {
		s.consecutiveFailures++
		w.ps.Log().Error("Search engine watcher: Start() failed, will retry",
			mlog.Err(err),
			mlog.Int("consecutive_failures", s.consecutiveFailures),
			mlog.Duration("next_backoff", s.backoff),
			mlog.String("engine", w.engine.GetName()))
		timer.Reset(s.backoff)
		s.backoff = min(s.backoff*2, searchEngineRetryMax)
		return true
	}

	if ctx.Err() != nil {
		return true // shutting down
	}

	// Start() returned nil but engine may not be active (e.g. no license).
	if !w.engine.IsActive() {
		if w.parkIfUnlicensed(timer) {
			return true
		}

		s.consecutiveFailures++
		w.ps.Log().Warn("Search engine watcher: Start() returned no error but engine is not active, will retry",
			mlog.Int("consecutive_failures", s.consecutiveFailures),
			mlog.Duration("next_backoff", s.backoff),
			mlog.String("engine", w.engine.GetName()))
		timer.Reset(s.backoff)
		s.backoff = min(s.backoff*2, searchEngineRetryMax)
		return true
	}

	w.ps.Log().Info("Search engine watcher: engine started successfully",
		mlog.String("engine", w.engine.GetName()))
	s.backoff = searchEngineRetryInitial
	s.consecutiveFailures = 0

	if model.SafeDereference(w.ps.Config().ElasticsearchSettings.EnableSearchPublicChannelsWithoutMembership) {
		engine := w.engine
		w.ps.Go(func() {
			w.ps.backfill
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #30689** (2025-04-28): **[MM-61105] Fix errcheck linter errors in config_test.go**
  *Symptoms*: #### Summary - Fixed multiple instances of unchecked error returns in `channels/app/config_test.go` - Removed the errcheck linter exclusion for this file in `.golangci.yml` - Fixed variable shadowing issues for error variables  This PR addresses an existing help-wanted issue to fix error handling in the config_test.go file by properly checking error return values that were previously ignored.  #### Ticket Link Fixes https://github.com/mattermost/mattermost/issues/28811  #### Release Note ```release-note NONE ```
  **Post-Mortem & Fix Analysis**:
  > @hanzei: Adding the "do-not-merge/release-note-label-needed" label because no release-note block was detected, please follow our [release note process](https://github.com/mattermost/chewbacca#release-notes-process) to remove it.  <details>  I understand the commands that are listed [here](https://chewbacca.core.cloud.mattermost.com/command-help.html) </details>
  > @hanzei: Adding the "do-not-merge/release-note-label-needed" label because no release-note block was detected, please follow our [release note process](https://github.com/mattermost/chewbacca#release-notes-process) to remove it.  <details>  I understand the commands that are listed [here](https://chewbacca.core.cloud.mattermost.com/command-help.html) </details>

- **Issue #30609** (2025-04-11): **[MM-61463] Fix errcheck issues in post_helpers_test.go**
  *Symptoms*: #### Summary Fixed errcheck issues in post_helpers_test.go by properly handling errors from th.App.Srv().Store().System().Save() calls and removed post_helpers_test.go from errcheck ignore list in .golangci.yml.  This change improves code quality by ensuring all errors are properly checked rather than being ignored.  #### Ticket Link Fixes https://github.com/mattermost/mattermost/issues/29078 Jira https://mattermost.atlassian.net/browse/MM-61463  #### Screenshots <!-- N/A - No UI changes -->  #### Release Note ```release-note NONE ```  🤖 Generated with [Claude Code](https://claude.ai/code)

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

### Incident Patch 1: `21ed4bf2` (2026-12-10)
**Commit Message**: [MM-72863] Cap plugin bundles installed from a URL and stop buffering them in memory (#40853)

* [MM-72863] Cap plugin bundles installed from a URL and stream them to a temp file

POST /api/v4/plugins/install_from_url (and its local-mode route) read the
whole response into memory with no size limit, so a large or endless
response could exhaust server memory. The Marketplace install shares the
same download path.

downloadFromURL now streams the response into a temp file through
io.LimitReader, rejects a Content-Length above the limit before reading the
body, resets the file between retry attempts, and returns the file with a
cleanup that closes and removes it. An oversized response returns
ErrDownloadTooLarge without retrying, which install_from_url maps to a 413.

The limit is max(FileSettings.MaxFileSize, 1 GiB), moved from web into
app.MaxPluginBundleSize so plugin uploads and URL/Marketplace installs share
one cap.

Co-authored-by: mattermost-code <[REDACTED_EMAIL]>

* fix(plugins): avoid overflow in download size limit

When MaxFileSize is set to the largest int64, maxBytes+1 overflowed to a
negative value, io.LimitReader read nothing, and an empty file was
returned as a succe

**File**: `api/v4/source/plugins.yaml` (modified, +6/-1)
```diff
@@ -96,7 +96,8 @@
       summary: Install plugin from url
       description: >
         Supply a URL to a plugin compressed in a .tar.gz file. Plugins must be
-        enabled in the server's config settings.
+        enabled in the server's config settings. The plugin bundle can be at
+        most 1 GiB, or `FileSettings.MaxFileSize` when that is larger.
 
 
         ##### Permissions
@@ -131,6 +132,8 @@
           $ref: "#/components/responses/BadRequest"
         "403":
           $ref: "#/components/responses/Forbidden"
+        "413":
+          $ref: "#/components/responses/TooLarge"
         "501":
           $ref: "#/components/responses/NotImplemented"
   "/api/v4/plugins/{plugin_id}":
@@ -353,6 +356,8 @@
           $ref: "#/components/responses/Forbidden"
         "404":
           $ref: "#/components/responses/NotFound"
+        "413":
+          $ref: "#/components/responses/TooLarge"
         "501":
           $ref: "#/components/responses/NotImplemented"
     get:
```

**File**: `docs/main/administration-guide/configure/manage-plugins.mdx` (modified, +1/-1)
```diff
@@ -24,7 +24,7 @@ Plugin availability and the actions you can take depend on a few configuration s
 
 <Note>
 
-If you receive a `Received invalid response from the server` error when uploading a plugin, a proxy or load balancer in front of Mattermost is likely rejecting the request because of its size. Increase its request size limit. From Mattermost v12.3, plugin uploads are limited to 1 GiB, or to the [maximum file size](/administration-guide/configure/environment-configuration-settings#maximum-file-size) when that is set higher. To upload a larger plugin bundle, increase the maximum file size.
+If you receive a `Received invalid response from the server` error when uploading a plugin, a proxy or load balancer in front of Mattermost is likely rejecting the request because of its size. Increase its request size limit. From Mattermost v12.3, plugin bundles are limited to 1 GiB, or to the [maximum file size](/administration-guide/configure/environment-configuration-settings#maximum-file-size) when that is set higher. The limit applies whether you upload a bundle, install it from a URL, or install it from the Marketplace. A larger bundle installed from a URL or the Marketplace is rejected with a `Plugin bundle is too large` error. To install a larger plugin bundle, increase the maximum file size.
 
 </Note>
 
```

**File**: `server/channels/api4/plugin.go` (modified, +8/-3)
```diff
@@ -4,7 +4,6 @@
 package api4
 
 import (
-	"bytes"
 	"encoding/json"
 	"io"
 	"net/http"
@@ -15,6 +14,7 @@ import (
 
 	"github.com/mattermost/mattermost/server/public/model"
 	"github.com/mattermost/mattermost/server/public/shared/mlog"
+	"github.com/mattermost/mattermost/server/v8/channels/app"
 	"github.com/mattermost/mattermost/server/v8/channels/store"
 	"github.com/mattermost/mattermost/server/v8/channels/utils/fileutils"
 )
@@ -117,13 +117,18 @@ func installPluginFromURL(c *Context, w http.ResponseWriter, r *http.Request) {
 	downloadURL := r.URL.Query().Get("plugin_download_url")
 	model.AddEventParameterToAuditRec(auditRec, "url", downloadURL)
 
-	pluginFileBytes, err := c.App.DownloadFromURL(downloadURL)
+	pluginFile, cleanup, err := c.App.DownloadFromURL(downloadURL, app.MaxPluginBundleSize(c.App.Config()))
+	if errors.Is(err, app.ErrDownloadTooLarge) {
+		c.Err = model.NewAppError("installPluginFromURL", "api.plugin.install.file_too_large.app_error", nil, "", http.StatusRequestEntityTooLarge).Wrap(err)
+		return
+	}
 	if err != nil {
 		c.Err = model.NewAppError("installPluginFromURL", "api.plugin.install.download_failed.app_error", nil, "", http.StatusBadRequest).Wrap(err)
 		return
 	}
+	defer cleanup()
 
-	installPlugin(c, w, bytes.NewReader(pluginFileBytes), force)
+	installPlugin(c, w, pluginFile, force)
 	auditRec.Success()
 }
 
```

**File**: `server/channels/api4/plugin_test.go` (modified, +129/-0)
```diff
@@ -20,7 +20,9 @@ import (
 	"os"
 	"path/filepath"
 	"slices"
+	"strconv"
 	"strings"
+	"sync/atomic"
 	"testing"
 	"time"
 
@@ -32,6 +34,7 @@ import (
 	"github.com/mattermost/mattermost/server/public/plugin"
 	"github.com/mattermost/mattermost/server/public/plugin/utils"
 	"github.com/mattermost/mattermost/server/v8"
+	"github.com/mattermost/mattermost/server/v8/channels/app"
 	"github.com/mattermost/mattermost/server/v8/channels/testlib"
 	"github.com/mattermost/mattermost/server/v8/channels/utils/fileutils"
 	"github.com/mattermost/mattermost/server/v8/channels/web"
@@ -497,6 +500,96 @@ func TestUploadPluginSizeLimit(t *testing.T) {
 	})
 }
 
+func TestInstallPluginFromURLSizeLimit(t *testing.T) {
+	mainHelper.Parallel(t)
+	th := Setup(t)
+
+	const gib = 1024 * 1024 * 1024
+	th.App.UpdateConfig(func(cfg *model.Config) {
+		*cfg.PluginSettings.Enable = true
+		*cfg.PluginSettings.EnableUploads = true
+		*cfg.PluginSettings.AllowInsecureDownloadURL = true
+		*cfg.FileSettings.MaxFileSize = 10 * 1024 * 1024
+	})
+
+	// Claims a bundle of the given size but only sends a few bytes of it.
+	testServer := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		w.Header().Set("Content-Length", r.URL.Query().Get("size"))
+		w.WriteHeader(http.StatusOK)
+		_, _ = w.Write([]byte("not a full bundle"))
+		w.(http.Flusher).Flush()
+		panic(http.ErrAbortHandler)
+	}))
+	t.Cleanup(testServer.Close)
+	bundleURL := func(size int64) string { return fmt.Sprintf("%s/?size=%d", testServer.URL, size) }
+
+	th.TestForSystemAdminAndLocal(t, func(t *testing.T, client *model.Client4) {
+		_, resp, err := client.InstallPluginFromURL(context.Background(), bundleURL(gib+1), false)
+		require.Error(t, err)
+		CheckRequestEntityTooLargeStatus(t, resp)
+		CheckErrorID(t, err, "api.plugin.install.file_too_large.app_error")
+	}, "bundle over 1 GiB is rejected when MaxFileSize is lower")
+
+	t.Run("MaxFileSize above 1 GiB raises the limit", func(t *testing.T) {
+		th.App.UpdateConfig(func(cfg *model.Config) { *cfg.FileSettings.MaxFileSize = 2 * gib })
+
+		_, resp, err := th.SystemAdminClient.InstallPluginFromURL(context.Background(), bundleURL(gib+1), false)
+		require.Error(t, err)
+		CheckBadRequestStatus(t, resp)
+		CheckErrorID(t, err, "api.plugin.install.download_failed.app_error")
+
+		_, resp, err = th.SystemAdminClient.InstallPluginFromURL(context.Background(), bundleURL(2*gib+1), false)
+		require.Error(t, err)
+		CheckRequestEntityTooLargeStatus(t, resp)
+		CheckErrorID(t, err, "api.plugin.install.file_too_large.app_error")
+	})
+}
+
+func TestInstallPluginFromURLRemovesTempFiles(t *testing.T) {
+	// Not parallel: t.Setenv redirects the download temp files for the whole process.
+	tmpDir := t.TempDir()
+	th := Setup(t)
+	t.Setenv("TMPDIR", tmpDir)
+
+	th.App.UpdateConfig(func(cfg *model.Config) {
+		*cfg.PluginSettings.Enable = true
+		*cfg.PluginSettings.EnableUploads = true
+		*cfg.PluginSettings.AllowInsecureDownloadURL = true
+	})
+
+	path, _ := fileutils.FindDir("tests")
+	tarData, err := os.ReadFile(filepath.Join(path, "testplugin.tar.gz"))
+	require.NoError(t, err)
+
+	testServer := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		if r.URL.Path == "/bad.tar.gz" {
+			_, _ = w.Write([]byte("not a gzip file"))
+			return
+		}
+		_, _ = w.Write(tarData)
+	}))
+	t.Cleanup(testServer.Close)
+
+	requireNoTempFiles := func(t *testing.T) {
+		t.Helper()
+		leftovers, globErr := filepath.Glob(filepath.Join(tmpDir, "mattermost-download-*"))
+		require.NoError(t, globErr)
+		assert.Empty(t, leftovers)
+	}
+
+	manifest, _, err := th.SystemAdminClient.InstallPluginFromURL(context.Background(), testServer.URL+"/testplugin.tar.gz", true)
+	require.NoError(t, err)
+	t.Cleanup(func() { _, _ = th.SystemAdminClient.RemovePlugin(context.Background(), manifest.Id) })
+	assert.Equal(t, "testplugin", manifest.Id)
+	requireNoTempFiles(t)
+
+	_, resp, err := th.SystemAdminClient.InstallPluginFromURL(context.Background(), testServer.URL+"/bad.tar.gz", true)
+	require.Error(t, err)
+	CheckBadRequestStatus(t, resp)
+	CheckErrorID(t, err, "app.plugin.extract.app_error")
+	requireNoTempFiles(t)
+}
+
 func TestUploadPluginRemovesMultipartTempFiles(t *testing.T) {
 	// Not parallel: t.Setenv redirects the multipart temp files for the whole process.
 	tmpDir := t.TempDir()
@@ -1854,6 +1947,42 @@ func TestInstallMarketplacePlugin(t *testing.T) {
 		require.NoError(t, err)
 	}, "verify, install and remove plugin")
 
+	th.TestForSystemAdminAndLocal(t, func(t *testing.T, client *model.Client4) {
+		var downloads atomic.Int32
+		oversizedPluginServer := httptest.NewServer(http.HandlerFunc(func(res http.ResponseWriter, req *http.Request) {
+			downloads.Add(1)
+			res.Header().Set("Content-Length", strconv.FormatInt(app.MaxPluginBundleSize(th.App.Config())+1, 10))
+			res.WriteHeader(http.StatusOK)
+			res.(http.Flusher).Flush()
+			panic(http.ErrAbortHandler)
+		}))
+		defer oversizedPluginS
```

**File**: `server/channels/app/download.go` (modified, +60/-15)
```diff
@@ -5,8 +5,8 @@ package app
 
 import (
 	"io"
-	"net/http"
 	"net/url"
+	"os"
 	"time"
 
 	"github.com/pkg/errors"
@@ -21,47 +21,92 @@ const (
 	HTTPRequestTimeout = 1 * time.Hour
 )
 
-func (a *App) DownloadFromURL(downloadURL string) ([]byte, error) {
-	return a.Srv().downloadFromURL(downloadURL)
+// ErrDownloadTooLarge is returned when a download exceeds the size limit passed to DownloadFromURL.
+var ErrDownloadTooLarge = errors.New("download exceeds the size limit")
+
+// DownloadFromURL downloads at most maxBytes from downloadURL into a temporary file,
+// positioned at its start. The caller must call cleanup once done with the file.
+func (a *App) DownloadFromURL(downloadURL string, maxBytes int64) (file *os.File, cleanup func(), err error) {
+	return a.Srv().downloadFromURL(downloadURL, maxBytes)
 }
 
-func (s *Server) downloadFromURL(downloadURL string) ([]byte, error) {
+func (s *Server) downloadFromURL(downloadURL string, maxBytes int64) (_ *os.File, _ func(), retErr error) {
 	if !model.IsValidHTTPURL(downloadURL) {
-		return nil, errors.Errorf("invalid url %s", downloadURL)
+		return nil, nil, errors.Errorf("invalid url %s", downloadURL)
 	}
 
 	u, err := url.ParseRequestURI(downloadURL)
 	if err != nil {
-		return nil, errors.Errorf("failed to parse url %s", downloadURL)
+		return nil, nil, errors.Errorf("failed to parse url %s", downloadURL)
 	}
 	if !*s.platform.Config().PluginSettings.AllowInsecureDownloadURL && u.Scheme != "https" {
-		return nil, errors.Errorf("insecure url not allowed %s", downloadURL)
+		return nil, nil, errors.Errorf("insecure url not allowed %s", downloadURL)
 	}
 
 	client := s.HTTPService().MakeClient(true)
 	client.Timeout = HTTPRequestTimeout
 
-	var resp *http.Response
-	err = utils.ProgressiveRetry(func() error {
-		resp, err = client.Get(downloadURL)
+	file, err := os.CreateTemp("", "mattermost-download-*")
+	if err != nil {
+		return nil, nil, errors.Wrap(err, "failed to create download file")
+	}
+	cleanup := func() {
+		_ = file.Close()
+		_ = os.Remove(file.Name())
+	}
+	defer func() {
+		if retErr != nil {
+			cleanup()
+		}
+	}()
 
+	// Retrying would only download the same oversized response again.
+	tooLarge := false
+	retryErr := utils.ProgressiveRetry(func() error {
+		if err := file.Truncate(0); err != nil {
+			return errors.Wrap(err, "failed to reset download file")
+		}
+		if _, err := file.Seek(0, io.SeekStart); err != nil {
+			return errors.Wrap(err, "failed to reset download file")
+		}
+
+		resp, err := client.Get(downloadURL)
 		if err != nil {
 			return errors.Wrapf(err, "failed to fetch from %s", downloadURL)
 		}
+		defer resp.Body.Close()
 
 		if !(resp.StatusCode >= 200 && resp.StatusCode < 300) {
 			_, _ = io.Copy(io.Discard, resp.Body)
-			_ = resp.Body.Close()
 			return errors.Errorf("failed to fetch from %s", downloadURL)
 		}
 
+		if resp.ContentLength > maxBytes {
+			tooLarge = true
+			return nil
+		}
+
+		_, err = io.Copy(file, utils.NewLimitedReaderWithError(resp.Body, maxBytes))
+		if errors.Is(err, utils.ErrSizeLimitExceeded) {
+			tooLarge = true
+			return nil
+		}
+		if err != nil {
+			return errors.Wrapf(err, "failed to download from %s", downloadURL)
+		}
+
 		return nil
 	})
-	if err != nil {
-		return nil, errors.Wrap(err, "download failed after multiple retries.")
+	if retryErr != nil {
+		return nil, nil, errors.Wrap(retryErr, "download failed after multiple retries.")
+	}
+	if tooLarge {
+		return nil, nil, ErrDownloadTooLarge
 	}
 
-	defer resp.Body.Close()
+	if _, err := file.Seek(0, io.SeekStart); err != nil {
+		return nil, nil, errors.Wrap(err, "failed to rewind download file")
+	}
 
-	return io.ReadAll(resp.Body)
+	return file, cleanup, nil
 }
```

**File**: `server/channels/app/download_test.go` (modified, +135/-37)
```diff
@@ -4,69 +4,167 @@
 package app
 
 import (
-	"fmt"
+	"bytes"
+	"io"
+	"math"
 	"net/http"
 	"net/http/httptest"
+	"os"
+	"path/filepath"
+	"strconv"
+	"sync/atomic"
 	"testing"
+	"time"
 
+	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
 )
 
 func TestDownloadFromURL(t *testing.T) {
-	mainHelper.Parallel(t)
+	// Not parallel: t.Setenv redirects the download temp files for the whole process.
 	th := Setup(t)
+	tmpDir := t.TempDir()
+	t.Setenv("TMPDIR", tmpDir)
 
-	app := th.App
-	app.Config().PluginSettings.AllowInsecureDownloadURL = new(true)
+	th.App.Config().PluginSettings.AllowInsecureDownloadURL = new(true)
 
-	// To keep track of how many times an endpoint is retried. This needs to be reset
-	// for each test run.
-	retries := 0
+	const maxBytes = 1024
+	var requests atomic.Int32
 
 	mux := http.NewServeMux()
 	mux.HandleFunc("/succeeds-after-retry", func(w http.ResponseWriter, r *http.Request) {
-		if retries < 2 {
+		if requests.Add(1) <= 2 {
 			http.Error(w, "Request Timed out", http.StatusGatewayTimeout)
-			retries++
 			return
 		}
-
 		_, _ = w.Write([]byte("Your request is successful."))
 	})
-
 	mux.HandleFunc("/fails-forever", func(w http.ResponseWriter, r *http.Request) {
+		requests.Add(1)
 		http.Error(w, "This would fail forever", http.StatusInternalServerError)
 	})
-
+	mux.HandleFunc("/partial-then-complete", func(w http.ResponseWriter, r *http.Request) {
+		if requests.Add(1) == 1 {
+			// Promise more than is sent, so the client sees the connection drop mid-body.
+			w.Header().Set("Content-Length", "100")
+			_, _ = w.Write(bytes.Repeat([]byte("x"), 50))
+			w.(http.Flusher).Flush()
+			panic(http.ErrAbortHandler)
+		}
+		_, _ = w.Write([]byte("complete"))
+	})
+	mux.HandleFunc("/exactly-at-limit", func(w http.ResponseWriter, r *http.Request) {
+		requests.Add(1)
+		_, _ = w.Write(bytes.Repeat([]byte("a"), maxBytes))
+	})
+	mux.HandleFunc("/content-length-over-limit", func(w http.ResponseWriter, r *http.Request) {
+		requests.Add(1)
+		w.Header().Set("Content-Length", strconv.Itoa(maxBytes+1))
+		w.WriteHeader(http.StatusOK)
+		w.(http.Flusher).Flush()
+		// Hold the body back: a client that waits for it instead of checking Content-Length stalls here.
+		select {
+		case <-r.Context().Done():
+		case <-time.After(5 * time.Second):
+		}
+	})
+	// Bounded so a client that ignores the limit finishes instead of hanging the test.
+	const endlessBytes = 64 * 1024 * 1024
+	var endlessSent atomic.Int64
+	mux.HandleFunc("/endless-chunked", func(w http.ResponseWriter, r *http.Request) {
+		requests.Add(1)
+		endlessSent.Store(0)
+		chunk := bytes.Repeat([]byte("z"), 64*1024)
+		for endlessSent.Load() < endlessBytes {
+			n, err := w.Write(chunk)
+			endlessSent.Add(int64(n))
+			if err != nil {
+				return
+			}
+			w.(http.Flusher).Flush()
+		}
+	})
 	testServer := httptest.NewServer(mux)
+	t.Cleanup(testServer.Close)
 
-	tests := []struct {
-		name        string
-		downloadURL string
-		wantErr     bool
-	}{
-		{
-			name:        "Should succeed after two retries",
-			downloadURL: fmt.Sprintf("%s/succeeds-after-retry", testServer.URL),
-			wantErr:     false,
-		},
-		{
-			name:        "Should not retry forever",
-			downloadURL: fmt.Sprintf("%s/fails-forever", testServer.URL),
-			wantErr:     true,
-		},
+	requireNoTempFiles := func(t *testing.T) {
+		t.Helper()
+		leftovers, err := filepath.Glob(filepath.Join(tmpDir, "mattermost-download-*"))
+		require.NoError(t, err)
+		assert.Empty(t, leftovers)
 	}
 
-	for _, tt := range tests {
-		t.Run(tt.name, func(t *testing.T) {
-			retries = 0 // reset the retires
-			_, err := th.App.DownloadFromURL(tt.downloadURL)
+	download := func(t *testing.T, path string) (*os.File, func(), error) {
+		t.Helper()
+		requests.Store(0)
+		return th.App.DownloadFromURL(testServer.URL+path, maxBytes)
+	}
 
-			if tt.wantErr {
-				require.Error(t, err)
-			} else {
-				require.NoError(t, err)
-			}
-		})
+	readAndCleanup := func(t *testing.T, file *os.File, cleanup func()) string {
+		t.Helper()
+		data, err := io.ReadAll(file)
+		require.NoError(t, err)
+		cleanup()
+		requireNoTempFiles(t)
+		return string(data)
 	}
+
+	t.Run("succeeds after two retries", func(t *testing.T) {
+		file, cleanup, err := download(t, "/succeeds-after-retry")
+		require.NoError(t, err)
+		assert.Equal(t, "Your request is successful.", readAndCleanup(t, file, cleanup))
+		assert.EqualValues(t, 3, requests.Load())
+	})
+
+	t.Run("does not retry forever", func(t *testing.T) {
+		_, _, err := download(t, "/fails-forever")
+		require.Error(t, err)
+		assert.NotErrorIs(t, err, ErrDownloadTooLarge)
+		assert.Greater(t, requests.Load(), int32(1))
+		requireNoTempFiles(t)
+	})
+
+	t.Run("discards a partial download before retrying", func(t *testing.T) {
+		file, cleanup, err := download(t, "/partial-then-complete")
+		require.NoError(t, err)
+		assert.Equal(t, "complete", readAndCleanup(t, file, cleanup))
+		assert.EqualValues(t, 2, requests.Load())
+	})

```

**File**: `server/channels/app/plugin_install.go` (modified, +16/-3)
```diff
@@ -74,8 +74,8 @@
 package app
 
 import (
-	"bytes"
 	"cmp"
+	"errors"
 	"fmt"
 	"io"
 	"net/http"
@@ -93,6 +93,15 @@ import (
 // fileStorePluginFolder is the folder name in the file store of the plugin bundles installed.
 const fileStorePluginFolder = "plugins"
 
+// minPluginBundleSize keeps typical plugin bundles installable when
+// FileSettings.MaxFileSize is set low to restrict post attachments.
+const minPluginBundleSize = 1024 * 1024 * 1024
+
+// MaxPluginBundleSize is the largest plugin bundle that can be uploaded or installed from a URL.
+func MaxPluginBundleSize(cfg *model.Config) int64 {
+	return max(*cfg.FileSettings.MaxFileSize, minPluginBundleSize)
+}
+
 // installPluginFromClusterMessage is called when a peer activates a plugin in the filestore,
 // signalling all other servers to do the same.
 func (ch *Channels) installPluginFromClusterMessage(pluginID string) {
@@ -341,15 +350,19 @@ func (ch *Channels) InstallMarketplacePlugin(request *model.InstallMarketplacePl
 			if prepackagedVersion.LessThan(marketplaceVersion) { // Always true if no prepackaged plugin was found
 				logger.Debug("Found upgraded plugin from remote marketplace", mlog.String("version", plugin.Manifest.Version), mlog.String("download_url", plugin.DownloadURL))
 
-				downloadedPluginBytes, err := ch.srv.downloadFromURL(plugin.DownloadURL)
+				downloadedPluginFile, cleanup, err := ch.srv.downloadFromURL(plugin.DownloadURL, MaxPluginBundleSize(ch.cfgSvc.Config()))
+				if errors.Is(err, ErrDownloadTooLarge) {
+					return nil, model.NewAppError("InstallMarketplacePlugin", "api.plugin.install.file_too_large.app_error", nil, "", http.StatusRequestEntityTooLarge).Wrap(err)
+				}
 				if err != nil {
 					return nil, model.NewAppError("InstallMarketplacePlugin", "app.plugin.install_marketplace_plugin.app_error", nil, "", http.StatusInternalServerError).Wrap(err)
 				}
+				defer cleanup()
 				signature, err := plugin.DecodeSignature()
 				if err != nil {
 					return nil, model.NewAppError("InstallMarketplacePlugin", "app.plugin.signature_decode.app_error", nil, "", http.StatusNotImplemented).Wrap(err)
 				}
-				pluginFile = bytes.NewReader(downloadedPluginBytes)
+				pluginFile = downloadedPluginFile
 				signatureFile = signature
 			} else {
 				logger.Debug("Preferring pre-packaged plugin over version in remote marketplace", mlog.String("version", plugin.Manifest.Version), mlog.String("download_url", plugin.DownloadURL))
```

**File**: `server/channels/utils/file.go` (modified, +7/-1)
```diff
@@ -6,6 +6,7 @@ package utils
 import (
 	"errors"
 	"io"
+	"math"
 )
 
 var ErrSizeLimitExceeded = errors.New("size limit exceeded")
@@ -15,8 +16,13 @@ type LimitedReaderWithError struct {
 }
 
 func NewLimitedReaderWithError(reader io.Reader, maxBytes int64) *LimitedReaderWithError {
+	// Read one byte past the limit to detect an oversized input, unless that would overflow.
+	n := maxBytes
+	if n < math.MaxInt64 {
+		n++
+	}
 	return &LimitedReaderWithError{
-		limitedReader: &io.LimitedReader{R: reader, N: maxBytes + 1},
+		limitedReader: &io.LimitedReader{R: reader, N: n},
 	}
 }
 
```

---

### Incident Patch 2: `19fc7bd0` (2026-12-10)
**Commit Message**: Remove the retired built-in move-thread feature (#40836)

* Remove the retired built-in move-thread feature and MoveThreadsEnabled flag

* Remove the moveThread audit event from the audit log schema docs

**File**: `api/v4/source/posts.yaml` (modified, +0/-55)
```diff
@@ -1314,61 +1314,6 @@
           $ref: "#/components/responses/Forbidden"
         "404":
           $ref: "#/components/responses/NotFound"
-  "/api/v4/posts/{post_id}/move":
-    post:
-      tags:
-        - posts
-      summary: Move a post (and any posts within that post's thread)
-      description: >
-        Move a post/thread to another channel.
-
-        THIS IS A BETA FEATURE. The API is subject to change without notice.
-
-        ##### Permissions
-
-        Must have `read_channel` permission for the channel the post is in.
-        Must have `write_post` permission for the channel the post is being moved to.
-
-
-        __Minimum server version__: 9.3
-      operationId: MoveThread
-      parameters:
-        - name: post_id
-          in: path
-          description: The identifier of the post to move
-          required: true
-          schema:
-            type: string
-      requestBody:
-        content:
-          application/json:
-            schema:
-              type: object
-              required:
-                - channel_id
-              properties:
-                channel_id:
-                  type: string
-                  description: The channel identifier of where the post/thread is to be moved
-        description: The channel identifier of where the post/thread is to be moved
-        required: true
-      responses:
-        "200":
-          description: Post moved successfully
-          content:
-            application/json:
-              schema:
-                $ref: "#/components/schemas/StatusOK"
-        "400":
-          $ref: "#/components/responses/BadRequest"
-        "401":
-          $ref: "#/components/responses/Unauthorized"
-        "403":
-          $ref: "#/components/responses/Forbidden"
-        "404":
-          $ref: "#/components/responses/NotFound"
-        "501":
-          $ref: "#/components/responses/NotImplemented"
 
   "/api/v4/posts/{post_id}/restore/{restore_version_id}":
     post:
```

**File**: `docs/main/administration-guide/comply/embedded-json-audit-log-schema.mdx` (modified, +0/-4)
```diff
@@ -531,10 +531,6 @@ The following tables list the comprehensive audit event types (`event_name` valu
 <td>Deleting scheduled posts</td>
 </tr>
 <tr>
-<td><code>moveThread</code></td>
-<td>Moving message threads</td>
-</tr>
-<tr>
 <td><code>patchPost</code></td>
 <td>Updating post properties</td>
 </tr>
```

**File**: `e2e-tests/cypress/tests/support/api/cloud_default_config.json` (modified, +0/-9)
```diff
@@ -442,14 +442,5 @@
     "ExportSettings": {
         "Directory": "./export",
         "RetentionDays": 30
-    },
-    "WranglerSettings": {
-        "PermittedWranglerRoles": [],
-        "AllowedEmailDomain": [],
-        "MoveThreadMaxCount": 100,
-        "MoveThreadToAnotherTeamEnable": false,
-        "MoveThreadFromPrivateChannelEnable": false,
-        "MoveThreadFromDirectMessageChannelEnable": false,
-        "MoveThreadFromGroupMessageChannelEnable": false
     }
 }
```

**File**: `e2e-tests/cypress/tests/support/api/on_prem_default_config.json` (modified, +0/-9)
```diff
@@ -585,14 +585,5 @@
     "ExportSettings": {
         "Directory": "./export",
         "RetentionDays": 30
-    },
-    "WranglerSettings": {
-        "PermittedWranglerRoles": [],
-        "AllowedEmailDomain": [],
-        "MoveThreadMaxCount": 100,
-        "MoveThreadToAnotherTeamEnable": false,
-        "MoveThreadFromPrivateChannelEnable": false,
-        "MoveThreadFromDirectMessageChannelEnable": false,
-        "MoveThreadFromGroupMessageChannelEnable": false
     }
 }
```

**File**: `e2e-tests/playwright/lib/src/server/default_feature_flags.ts` (modified, +0/-1)
```diff
@@ -34,7 +34,6 @@ export const defaultFeatureFlags: Record<string, string> = {
     MmBlocksEnabled: 'true',
     MobileEphemeralMode: 'false',
     MobileSSOCodeExchange: 'false',
-    MoveThreadsEnabled: 'false',
     NormalizeLdapDNs: 'false',
     NotificationMonitoring: 'true',
     OpenIdAttributeSync: 'true',
```

**File**: `e2e-tests/playwright/lib/src/ui/components/channels/post_dot_menu.ts` (modified, +0/-2)
```diff
@@ -17,7 +17,6 @@ export default class PostDotMenu {
     readonly removeFromSavedMenuItem;
     readonly pinToChannelMenuItem;
     readonly unpinFromChannelMenuItem;
-    readonly moveThreadMenuItem;
     readonly copyLinkMenuItem;
     readonly editMenuItem;
     readonly copyTextMenuItem;
@@ -40,7 +39,6 @@ export default class PostDotMenu {
         this.removeFromSavedMenuItem = getMenuItem('Remove from Saved');
         this.pinToChannelMenuItem = getMenuItem('Pin to Channel');
         this.unpinFromChannelMenuItem = getMenuItem('Unpin from Channel');
-        this.moveThreadMenuItem = getMenuItem('Move Thread');
         this.copyLinkMenuItem = getMenuItem('Copy Link');
         this.editMenuItem = getMenuItem('Edit');
         this.copyTextMenuItem = getMenuItem('Copy Text');
```

**File**: `e2e-tests/playwright/lib/src/ui/components/system_console/sidebar.ts` (modified, +0/-2)
```diff
@@ -244,7 +244,6 @@ class SiteConfigurationCategory extends SidebarCategory {
     readonly emoji: SidebarSection;
     readonly posts: SidebarSection;
     readonly contentFlagging: SidebarSection;
-    readonly moveThread: SidebarSection;
     readonly fileSharingAndDownloads: SidebarSection;
     readonly publicLinks: SidebarSection;
     readonly notices: SidebarSection;
@@ -259,7 +258,6 @@ class SiteConfigurationCategory extends SidebarCategory {
         this.emoji = this.section('Emoji');
         this.posts = this.section('Posts');
         this.contentFlagging = this.section('Data Spillage Handling');
-        this.moveThread = this.section('Move Thread (Beta)');
         this.fileSharingAndDownloads = this.section('File Sharing and Downloads');
         this.publicLinks = this.section('Public Links');
         this.notices = this.section('Notices');
```

**File**: `e2e-tests/playwright/specs/accessibility/channels/intro_channel.spec.ts` (modified, +3/-14)
```diff
@@ -27,7 +27,6 @@ test('Post actions tab support', async ({pw, axe}) => {
     // # Create and sign in a new user
     const {user, adminClient} = await pw.initSetup();
     const config = await adminClient.getConfig();
-    const license = await adminClient.getClientLicenseOld();
 
     // # Log in a user in new browser context
     const {page, channelsPage} = await pw.testBrowser.login(user);
@@ -85,19 +84,9 @@ test('Post actions tab support', async ({pw, axe}) => {
     await channelsPage.postDotMenu.remindMenuItem.press('ArrowDown');
     await expect(channelsPage.postDotMenu.pinToChannelMenuItem).toBeFocused();
 
-    if (config.FeatureFlags.MoveThreadsEnabled && license.IsLicensed === 'true') {
-        // * Should move focus to Move Thread after arrow down
-        await channelsPage.postDotMenu.pinToChannelMenuItem.press('ArrowDown');
-        await expect(channelsPage.postDotMenu.moveThreadMenuItem).toBeFocused();
-
-        // * Should move focus to Copy Text after arrow down
-        await channelsPage.postDotMenu.moveThreadMenuItem.press('ArrowDown');
-        await expect(channelsPage.postDotMenu.copyTextMenuItem).toBeFocused();
-    } else {
-        // * Should move focus to Copy Text after arrow down
-        await channelsPage.postDotMenu.pinToChannelMenuItem.press('ArrowDown');
-        await expect(channelsPage.postDotMenu.copyTextMenuItem).toBeFocused();
-    }
+    // * Should move focus to Copy Text after arrow down
+    await channelsPage.postDotMenu.pinToChannelMenuItem.press('ArrowDown');
+    await expect(channelsPage.postDotMenu.copyTextMenuItem).toBeFocused();
 
     // * Should move focus to Copy Link after arrow down
     await channelsPage.postDotMenu.copyTextMenuItem.press('ArrowDown');
```

---

### Incident Patch 3: `7a3e58aa` (2026-12-10)
**Commit Message**: Fix custom emoji pages being skipped and reduce emoji picker load cost (#40827)

* Fix custom emoji pages being skipped in the emoji picker

InfiniteLoader calls loadMoreItems again whenever the row count changes,
so a second call could start while the previous page was still in flight.
Both calls read the same customEmojiPage and both incremented it, which
refetched one page and skipped the next. Those emoji stayed missing from
the picker for the rest of the session.

Guard the handler so only one page is requested at a time.

* Reduce per-emoji work when loading custom emojis into the picker

Each arriving emoji copied the whole custom emoji store, so a page of 200
copied it 200 times. On a server with 41k custom emojis a full load spent
about 160 seconds copying objects, during which the browser is unresponsive.

Merge each batch with a single copy of state, and return the existing state
when a batch adds nothing so subscribers are not notified.

EmojiMap copied every custom emoji into an array on construction, and it is
reconstructed whenever the store changes; iterate the map directly instead.
getUpdatedCategoriesAndAllEmojis built each entry with two object copies
where one s

**File**: `webapp/channels/src/components/emoji_picker/components/emoji_picker_current_results.test.tsx` (modified, +109/-2)
```diff
@@ -3,13 +3,28 @@
 
 import React from 'react';
 
-import {CATEGORIES_CONTAINER_HEIGHT, EMOJI_CONTAINER_HEIGHT} from 'components/emoji_picker/constants';
+import type {CustomEmoji} from '@mattermost/types/emojis';
 
-import {renderWithContext} from 'tests/react_testing_utils';
+import {CATEGORIES_CONTAINER_HEIGHT, CUSTOM_EMOJIS_PER_PAGE, EMOJI_CONTAINER_HEIGHT} from 'components/emoji_picker/constants';
+
+import {act, renderWithContext} from 'tests/react_testing_utils';
 import {WindowSizes} from 'utils/constants';
 
 import EmojiPickerCurrentResults from './emoji_picker_current_results';
 
+let mockLoadMoreItems: () => Promise<void>;
+
+jest.mock('react-window-infinite-loader', () => ({
+    __esModule: true,
+    default: ({children, loadMoreItems}: {
+        children: (childProps: {onItemsRendered: () => void; ref: () => void}) => React.ReactNode;
+        loadMoreItems: () => Promise<void>;
+    }) => {
+        mockLoadMoreItems = loadMoreItems;
+        return <>{children({onItemsRendered: () => {}, ref: () => {}})}</>;
+    },
+}));
+
 describe('EmojiPickerCurrentResults', () => {
     const baseProps = {
         categoryOrEmojisRows: [],
@@ -63,4 +78,96 @@ describe('EmojiPickerCurrentResults', () => {
         expect(getListStyle(container).height).toBe('100px');
         expect(getListStyle(container).width).toBe('100px');
     });
+
+    describe('loading custom emoji pages', () => {
+        const fullPage = () => new Array(CUSTOM_EMOJIS_PER_PAGE).fill({id: 'emojiId'}) as CustomEmoji[];
+
+        test('should request the page once when called again while a page is in flight', async () => {
+            const resolvers: Array<(result: {data: CustomEmoji[]}) => void> = [];
+            const getCustomEmojis = jest.fn(() => new Promise<{data: CustomEmoji[]}>((resolve) => {
+                resolvers.push(resolve);
+            }));
+            const incrementEmojiPickerPage = jest.fn();
+
+            renderWithContext(
+                <EmojiPickerCurrentResults
+                    {...baseProps}
+                    customEmojisEnabled={true}
+                    getCustomEmojis={getCustomEmojis}
+                    incrementEmojiPickerPage={incrementEmojiPickerPage}
+                />,
+            );
+
+            const first = mockLoadMoreItems();
+            const second = mockLoadMoreItems();
+
+            resolvers.forEach((resolve) => resolve({data: fullPage()}));
+            await Promise.all([first, second]);
+
+            expect(getCustomEmojis).toHaveBeenCalledTimes(1);
+            expect(getCustomEmojis).toHaveBeenCalledWith(0, CUSTOM_EMOJIS_PER_PAGE);
+            expect(incrementEmojiPickerPage).toHaveBeenCalledTimes(1);
+        });
+
+        test('should pick up a skipped call once the page moves on', async () => {
+            const resolvers: Array<(result: {data: CustomEmoji[]}) => void> = [];
+            const getCustomEmojis = jest.fn(() => new Promise<{data: CustomEmoji[]}>((resolve) => {
+                resolvers.push(resolve);
+            }));
+
+            const renderAtPage = (customEmojiPage: number) => (
+                <EmojiPickerCurrentResults
+                    {...baseProps}
+                    customEmojisEnabled={true}
+                    customEmojiPage={customEmojiPage}
+                    getCustomEmojis={getCustomEmojis}
+                />
+            );
+
+            const {rerender} = renderWithContext(renderAtPage(0));
+
+            const first = mockLoadMoreItems();
+            const skipped = mockLoadMoreItems();
+
+            resolvers.forEach((resolve) => resolve({data: fullPage()}));
+            await Promise.all([first, skipped]);
+
+            // InfiniteLoader will not ask for the skipped range again, so the next page has to come from the retry
+            await act(async () => {
+                rerender(renderAtPage(1));
+            });
+
+            expect(getCustomEmojis).toHaveBeenCalledTimes(2);
+            expect(getCustomEmojis).toHaveBeenNthCalledWith(2, 1, CUSTOM_EMOJIS_PER_PAGE);
+        });
+
+        test('should request the next page once the page in flight resolves', async () => {
+            const getCustomEmojis = jest.fn().mockResolvedValue({data: fullPage()});
+
+            const {rerender} = renderWithContext(
+                <EmojiPickerCurrentResults
+                    {...baseProps}
+                    customEmojisEnabled={true}
+                    getCustomEmojis={getCustomEmojis}
+                />,
+            );
+
+            await mockLoadMoreItems();
+
+            rerender(
+                <EmojiPickerCurrentResults
+                    {...baseProps}
+                    customEmojisEnabled={true}
+                    customEmojiPage={1}
+                    getCustomEmojis={getCustomEmojis}
+                />,
+            );
+
+            await mockLoadMoreItems();
+
+            expect(getCustomEmojis).toHaveBeenCalledTimes(2);
+            expect(getCustomEmojis).t
```

**File**: `webapp/channels/src/components/emoji_picker/components/emoji_picker_current_results.tsx` (modified, +35/-6)
```diff
@@ -2,7 +2,7 @@
 // See LICENSE.txt for license information.
 
 import throttle from 'lodash/throttle';
-import React, {forwardRef, memo, useCallback, useMemo} from 'react';
+import React, {forwardRef, memo, useCallback, useEffect, useMemo, useRef} from 'react';
 import {useSelector} from 'react-redux';
 import AutoSizer from 'react-virtualized-auto-sizer';
 import {FixedSizeList} from 'react-window';
@@ -81,21 +81,50 @@ const EmojiPickerCurrentResults = forwardRef<InfiniteLoader, Props>(({categoryOr
         return index < categoryOrEmojisRows.length;
     };
 
+    // Overlapping calls read the same customEmojiPage and each increment it, which refetches that page and skips the next
+    const isLoadingMore = useRef(false);
+    const missedLoadMore = useRef(false);
+
     const handleLoadMoreItems = async () => {
         if (customEmojisEnabled === false) {
             return;
         }
 
-        const {data} = await getCustomEmojis(customEmojiPage, CUSTOM_EMOJIS_PER_PAGE);
-
-        // If data came back empty, or data is less than the perPage, then we know there are no more pages
-        if (!data || data.length < CUSTOM_EMOJIS_PER_PAGE) {
+        if (isLoadingMore.current) {
+            missedLoadMore.current = true;
             return;
         }
 
-        incrementEmojiPickerPage();
+        isLoadingMore.current = true;
+
+        try {
+            const {data} = await getCustomEmojis(customEmojiPage, CUSTOM_EMOJIS_PER_PAGE);
+
+            // If data came back empty, or data is less than the perPage, then we know there are no more pages
+            if (!data || data.length < CUSTOM_EMOJIS_PER_PAGE) {
+                return;
+            }
+
+            incrementEmojiPickerPage();
+        } finally {
+            isLoadingMore.current = false;
+        }
     };
 
+    // InfiniteLoader records a range as requested even when the call above returns early, so it will not ask for that
+    // range again on its own. Retry once the next page is in props, rather than from the call that was skipped.
+    const loadMoreItemsRef = useRef(handleLoadMoreItems);
+    loadMoreItemsRef.current = handleLoadMoreItems;
+
+    useEffect(() => {
+        if (!missedLoadMore.current || isLoadingMore.current) {
+            return;
+        }
+
+        missedLoadMore.current = false;
+        loadMoreItemsRef.current();
+    }, [customEmojiPage]);
+
     const context = useMemo(() => ({
         cursorRowIndex,
         cursorEmojiId,
```

**File**: `webapp/channels/src/components/emoji_picker/utils/index.ts` (modified, +34/-38)
```diff
@@ -52,52 +52,49 @@ function convertEmojisToUserSkinTone(emojiIds: string[], allEmojis: Record<strin
     });
 }
 
-function isEmojiIdEqual(firstEmoji: Emoji, secondEmoji: Emoji): boolean {
-    const firstEmojiId = isSystemEmoji(firstEmoji) ? firstEmoji.unified : firstEmoji.id;
-    const secondEmojId = isSystemEmoji(secondEmoji) ? secondEmoji.unified : secondEmoji.id;
-    return firstEmojiId === secondEmojId;
+function getEmojiId(emoji: Emoji): string {
+    return isSystemEmoji(emoji) ? emoji.unified : emoji.id;
 }
 
 export function getFilteredEmojis(allEmojis: Record<string, Emoji>, filter: string, recentEmojisString: string[], userSkinTone: string): Emoji[] {
-    const filteredEmojisWithRecent = Object.values(allEmojis).filter((emoji) => {
+    const lowercaseFilter = filter.toLowerCase();
+
+    const recentEmojiIds = new Set(
+        convertEmojisToUserSkinTone(recentEmojisString, allEmojis, userSkinTone).
+            map((emoji) => getEmojiId(emoji)),
+    );
+
+    const matchedRecentEmojis: Emoji[] = [];
+    const matchedOtherEmojis: Emoji[] = [];
+
+    for (const emoji of Object.values(allEmojis)) {
         const aliases = isSystemEmoji(emoji) ? emoji.short_names : [emoji.name];
 
+        let matched = false;
         for (let i = 0; i < aliases.length; i++) {
-            if (aliases[i].toLowerCase().includes(filter.toLowerCase())) {
-                return true;
+            if (aliases[i].toLowerCase().includes(lowercaseFilter)) {
+                matched = true;
+                break;
             }
         }
 
-        return false;
-    });
-
-    // Form a separate array of recent emojis
-    const recentEmojis = convertEmojisToUserSkinTone(recentEmojisString, allEmojis, userSkinTone);
-
-    const filteredRecentEmojis = filteredEmojisWithRecent.filter((emoji) => {
-        return recentEmojis.some((recentEmojis) => isEmojiIdEqual(recentEmojis, emoji));
-    });
-
-    const sortedRecentEmojis = filteredRecentEmojis.sort((firstEmoji, secondEmoji) =>
-        compareEmojis(firstEmoji, secondEmoji, filter),
-    );
-
-    // Seprate out recent emojis from the rest of the emoji result
-    const filtertedEmojisMinusRecent = filteredEmojisWithRecent.filter((emoji) => {
-        return !recentEmojis.some((recentEmojis) => isEmojiIdEqual(recentEmojis, emoji));
-    });
+        if (!matched || !emojiMatchesSkin(emoji, userSkinTone)) {
+            continue;
+        }
 
-    const sortedFiltertedEmojisMinusRecent = filtertedEmojisMinusRecent.sort((firstEmoji, secondEmoji) =>
-        compareEmojis(firstEmoji, secondEmoji, filter),
-    );
+        if (recentEmojiIds.has(getEmojiId(emoji))) {
+            matchedRecentEmojis.push(emoji);
+        } else {
+            matchedOtherEmojis.push(emoji);
+        }
+    }
 
-    const filteredEmojis = [...sortedRecentEmojis, ...sortedFiltertedEmojisMinusRecent];
+    const byRelevance = (firstEmoji: Emoji, secondEmoji: Emoji) => compareEmojis(firstEmoji, secondEmoji, filter);
 
-    const filteredEmojisUserSkinTone = filteredEmojis.filter((emoji) => {
-        return emojiMatchesSkin(emoji, userSkinTone);
-    });
+    matchedRecentEmojis.sort(byRelevance);
+    matchedOtherEmojis.sort(byRelevance);
 
-    return filteredEmojisUserSkinTone;
+    return [...matchedRecentEmojis, ...matchedOtherEmojis];
 }
 
 function getEmojisByCategory(
@@ -150,11 +147,10 @@ export function getUpdatedCategoriesAndAllEmojis(
 
         // populate allEmojis with emoji objects
         categoryEmojis.forEach((currentEmoji: Emoji) => {
-            const currentEmojiId = isSystemEmoji(currentEmoji) ? currentEmoji.unified.toLowerCase() : currentEmoji.id;
-            allEmojis[currentEmojiId] = {...allEmojis[currentEmojiId], ...currentEmoji};
-
-            if (!isSystemEmoji(currentEmoji)) {
-                allEmojis[currentEmojiId] = {...allEmojis[currentEmojiId], category: 'custom'};
+            if (isSystemEmoji(currentEmoji)) {
+                allEmojis[currentEmoji.unified.toLowerCase()] = {...currentEmoji};
+            } else {
+                allEmojis[currentEmoji.id] = {...currentEmoji, category: 'custom'};
             }
         });
     });
```

**File**: `webapp/channels/src/packages/mattermost-redux/src/reducers/entities/emojis.ts` (modified, +29/-3)
```diff
@@ -20,7 +20,7 @@ export function customEmoji(state: IDMappedObjects<CustomEmoji> = {}, action: MM
     case EmojiTypes.RECEIVED_CUSTOM_EMOJIS: {
         const emojis: CustomEmoji[] = action.data;
 
-        return emojis.reduce(storeEmoji, state);
+        return storeEmojis(state, emojis);
     }
     case EmojiTypes.DELETED_CUSTOM_EMOJI: {
         const emoji: CustomEmoji = action.data;
@@ -47,7 +47,14 @@ export function customEmoji(state: IDMappedObjects<CustomEmoji> = {}, action: MM
     case PostTypes.RECEIVED_POSTS: {
         const posts: Post[] = Object.values(action.data.posts);
 
-        return posts.reduce(storeEmojisForPost, state);
+        const emojis: CustomEmoji[] = [];
+        for (const post of posts) {
+            if (post.metadata?.emojis) {
+                emojis.push(...post.metadata.emojis);
+            }
+        }
+
+        return storeEmojis(state, emojis);
     }
 
     default:
@@ -67,12 +74,31 @@ function storeEmoji(state: IDMappedObjects<CustomEmoji>, emoji: CustomEmoji) {
     };
 }
 
+// Merges a batch into the store with a single copy of state
+function storeEmojis(state: IDMappedObjects<CustomEmoji>, emojis: CustomEmoji[]): IDMappedObjects<CustomEmoji> {
+    let nextState: IDMappedObjects<CustomEmoji> | undefined;
+
+    for (const emoji of emojis) {
+        if (!emoji || state[emoji.id] || nextState?.[emoji.id]) {
+            continue;
+        }
+
+        if (!nextState) {
+            nextState = {...state};
+        }
+
+        nextState[emoji.id] = emoji;
+    }
+
+    return nextState ?? state;
+}
+
 function storeEmojisForPost(state: IDMappedObjects<CustomEmoji>, post: Post): IDMappedObjects<CustomEmoji> {
     if (!post.metadata || !post.metadata.emojis) {
         return state;
     }
 
-    return post.metadata.emojis.reduce(storeEmoji, state);
+    return storeEmojis(state, post.metadata.emojis);
 }
 
 function nonExistentEmoji(state: Set<string> = new Set(), action: MMReduxAction): Set<string> {
```

**File**: `webapp/channels/src/utils/emoji_map.ts` (modified, +4/-12)
```diff
@@ -10,13 +10,9 @@ import {EmojiIndicesByAlias, EmojiIndicesByUnicode, Emojis} from 'utils/emoji';
 // that it can be used in for..of loops
 export default class EmojiMap {
     public customEmojis: Map<string, CustomEmoji>; // This should probably be private
-    private customEmojisArray: Array<[string, CustomEmoji]>;
 
     constructor(customEmojis: Map<string, CustomEmoji>) {
         this.customEmojis = customEmojis;
-
-        // Store customEmojis to an array so we can iterate it more easily
-        this.customEmojisArray = [...customEmojis];
     }
 
     has(name: string): boolean {
@@ -44,10 +40,9 @@ export default class EmojiMap {
     }
 
     [Symbol.iterator](): Iterator<[string, Emoji]> {
-        const customEmojisArray = this.customEmojisArray;
+        const customEmojisIterator = this.customEmojis.values();
 
         let systemIndex = 0;
-        let customIndex = 0;
 
         return {
             next(): IteratorResult<[string, Emoji]> {
@@ -61,12 +56,9 @@ export default class EmojiMap {
                 }
 
                 // Then we loop through custom emojis
-                if (customIndex < customEmojisArray.length) {
-                    const customEmoji = customEmojisArray[customIndex][1] as CustomEmoji;
-
-                    customIndex += 1;
-
-                    return {value: [customEmoji.name, customEmoji]};
+                const customEmoji = customEmojisIterator.next();
+                if (!customEmoji.done) {
+                    return {value: [customEmoji.value.name, customEmoji.value]};
                 }
 
                 // When we have looped through all, we return done
```

#### Recent Merged Pull Requests:
- **PR #40953** (closed): Test: temporary file (@edgarbellot)
- **PR #40950** (closed): [release-11.7] fix(e2e): create the permissions migration job through the API (@amyblais)
- **PR #40949** (2026-12-11): Automated cherry pick of #40871 (@mattermost-build)
- **PR #40948** (2026-12-11): drip: go 1.27: generic AuditRecord.AddEventParameter methods (MM-70632) (@cursor[bot])
- **PR #40940** (2026-12-11): Automated cherry pick of #40826 (@mattermost-code)
- **PR #40939** (2026-12-11): Automated cherry pick of #40912 (@mattermost-code)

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

## X. [MM-72863] Cap plugin bundles installed from a URL and stop buffering them in me

**RULE**:
When implementing operations in `api/v4/source/plugins.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mattermost/mattermost. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `21ed4bf2`: [MM-72863] Cap plugin bundles installed from a URL and stop buffering them in memory. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `api/v4/source/plugins.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
        enabled in the server's config settings. The plugin bundle can be at
        most 1 GiB, or `FileSettings.MaxFileSize` when that is larger.
        "413":
          $ref: "#/components/responses/TooLarge"
        "413":
          $ref: "#/components/responses/TooLarge"
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
        enabled in the server's config settings.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `21ed4bf2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
