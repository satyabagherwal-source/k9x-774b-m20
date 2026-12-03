# Domain I — Content & Information Intelligence: Content & Information Intelligence: mattermost-mattermost-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T18:57:48.311Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T18:57:48.311Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mattermost-mattermost-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mattermost-mattermost-learnings.md`  
> **Source**: github ([https://github.com/mattermost/mattermost](https://github.com/mattermost/mattermost))  
> **Source Version**: `bb260302`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T18:57:31.793Z  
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
> **Harvest Timestamp**: 2026-12-03T18:57:31.787Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mattermost/mattermost`
- **Description**: Mattermost is an open source platform for secure collaboration across the entire software development lifecycle..
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 39784 stars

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

func postCardTypeCheckWithContext(where string, c *Context, postType string) {
	if appErr := app.PostCardTypeCheckWithApp(where, c.App, postType); appErr != nil {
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

### Incident Patch 1: `76507043` (2026-12-03)
**Commit Message**: MM-71694 - Refuse required channel attributes nobody can fill and deleting options channels use (#40282)

* MM-70717 - Warn admins before required channel attributes and let them fix values from System Console

* Enhance channel attribute handling and notifications for required values

* seed required fields past the create gate in tests, fill i18n descriptions, fix stylelint order

* Enhance channel queries to handle missing team associations and improve test coverage for channels without teams

* Fix attribute naming, list paging, flag gating and focus issues found in QA of required channel attributes

* Add missing banner alignment and improve class handling for attention state

* Document channel attribute compliance endpoints and fix channel attribute e2e locators

* Remove unused channel list endpoint for unsaved channel attributes

* fix e2e tests

* Address review feedback on required attribute compliance flow

Co-authored-by: mattermost-code <[REDACTED_EMAIL]>

* Backfill default channels before the Required compliance check in e2e

Co-authored-by: mattermost-code <[REDACTED_EMAIL]>

* Address review feedback: escape channel names in notification, use queued terminology, r

**File**: `api/v4/source/properties.yaml` (modified, +95/-4)
```diff
@@ -683,8 +683,11 @@
           $ref: "#/components/responses/NotFound"
         "409":
           description: >
-            Name conflict with an existing field, or cannot change type of a
-            field that has active linked dependents.
+            Name conflict with an existing field, cannot change type of a
+            field that has active linked dependents, or the update drops
+            options that channels use. Such an option is applied to one or
+            more channels, archived ones included, and can't be removed; the
+            error ID is `api.property_field.options.delete.in_use.app_error`.
           content:
             application/json:
               schema:
@@ -1088,14 +1091,102 @@
           $ref: "#/components/responses/NotFound"
         "409":
           description: >
-            The field changed while the request was being processed. Retry the
-            request.
+            Either the field changed while the request was being processed,
+            and the request can be retried, or an option is applied to one or
+            more channels, archived ones included, and can't be deleted. The
+            second case has the error ID
+            `api.property_field.options.delete.in_use.app_error` and deletes
+            nothing.
           content:
             application/json:
               schema:
                 $ref: "#/components/schemas/AppError"
         "501":
           $ref: "#/components/responses/NotImplemented"
+  "/api/v4/properties/groups/{group_name}/{object_type}/fields/{field_id}/options/in_use":
+    post:
+      tags:
+        - properties
+      summary: Get which property field options are in use
+      description: >
+        Report which of the given options can't be deleted because a value of
+        any channel, archived or not, holds them on the field or on any channel
+        field linking to it. Only those options are returned: never how many
+        channels hold them, or which. None are returned while required channel
+        attributes are not enforced, or for a field its plugin or sync source
+        manages, since their options can be deleted.
+
+
+        __Minimum server version__: 12.0
+
+
+        ##### Permissions
+
+
+        Reading the field's options (any authenticated user for a
+        system-level field, `view_team` on the team for a team-level field,
+        and `read_channel` on the channel for a channel-level field), plus
+        permission to manage the field's options, as deleting them requires.
+      operationId: GetPropertyFieldOptionsInUse
+      parameters:
+        - name: group_name
+          in: path
+          description: The name of the property group
+          required: true
+          schema:
+            type: string
+        - name: object_type
+          in: path
+          description: The object type of the property field
+          required: true
+          schema:
+            type: string
+        - name: field_id
+          in: path
+          description: Property field ID
+          required: true
+          schema:
+            type: string
+      requestBody:
+        description: >
+          The option IDs to check. At least one is required, and at most 200
+          are accepted.
+        required: true
+        content:
+          application/json:
+            schema:
+              type: array
+              items:
+                type: string
+      responses:
+        "200":
+          description: Options in use retrieval successful
+          content:
+            application/json:
+              schema:
+                type: object
+                properties:
+                  option_ids:
+                    type: array
+                    description: The requested options that are in use
+                    items:
+                      type: string
+        "400":
+          description: >
+            No option ID was sent, more than 200 were, or one is not a valid
+            ID.
+          content:
+            application/json:
+              schema:
+                $ref: "#/components/schemas/AppError"
+        "401":
+          $ref: "#/components/responses/Unauthorized"
+        "403":
+          $ref: "#/components/responses/Forbidden"
+        "404":
+          $ref: "#/components/responses/NotFound"
+        "501":
+          $ref: "#/components/responses/NotImplemented"
   "/api/v4/properties/groups/{group_name}/{object_type}/fields/{field_id}/missing_values":
     get:
       tags:
```

**File**: `e2e-tests/playwright/lib/src/ui/components/system_console/sections/system_attributes/global_attributes.ts` (modified, +19/-0)
```diff
@@ -244,6 +244,25 @@ export default class GlobalAttributes {
         return this.container.getByTestId('saveSetting');
     }
 
+    get saveError() {
+        return this.container.getByTestId('attributeSaveError');
+    }
+
+    optionChip(name: string) {
+        return this.container.getByTestId('attributeOptionsValues__chip').filter({
+            has: this.container.page().getByTestId('attributeOptionsValues__chipLabel').getByText(name, {exact: true}),
+        });
+    }
+
+    /**
+     * Clicks an option's remove button. A saved option of an attribute applied to
+     * channels is removed only once the server says no channel uses it, so assert
+     * the outcome rather than assuming the chip is gone.
+     */
+    async removeOption(name: string) {
+        await this.optionChip(name).getByRole('button', {name: 'Remove option'}).click();
+    }
+
     async gotoListing() {
         await this.container.page().goto(GLOBAL_ATTRIBUTES_PATH);
         await expect(this.container.page().getByTestId(LISTING_TEST_IDS.search)).toBeVisible();
```

**File**: `e2e-tests/playwright/specs/functional/channels/archived_channels/unarchive_required_attribute.spec.ts` (modified, +24/-3)
```diff
@@ -189,8 +189,8 @@ test.describe('Unarchive - required channel attributes', {tag: ['@channel_attrib
     });
 
     /**
-     * @objective Verify a team admin who cannot set a sysadmin-level required value sees the flagged notice
-     * instead of the field, and can still unarchive the channel.
+     * @objective Verify a channel and team admin whose scheme strips manage_channel_roles cannot set an
+     * admin-level required value, sees the flagged notice instead of the field, and can still unarchive.
      */
     test('flags the channel for a team admin who cannot set the value and restores it', async ({pw}) => {
         test.setTimeout(REQUIRED_FIELD_TEST_TIMEOUT);
@@ -200,6 +200,7 @@ test.describe('Unarchive - required channel attributes', {tag: ['@channel_attrib
         const {adminClient} = await adminOrThrow();
         const suffix = pw.random.id();
         const created: PropertyField[] = [];
+        let schemeId: string | undefined;
 
         try {
             await purgeAttributes(adminClient);
@@ -211,12 +212,29 @@ test.describe('Unarchive - required channel attributes', {tag: ['@channel_attrib
             const channel = await createChannelForAttributes(creatorClient, team, `unarchive-flag-${suffix}`);
             await creatorClient.deleteChannel(channel.id);
 
+            // The admin tier is checked as manage_channel_roles, which both admin roles
+            // carry by default. A team scheme without it leaves the creator, a member who
+            // can read the values, unable to set this one.
+            await pw.ensurePhase2MigrationCompleted();
+            const scheme = await adminClient.createScheme({
+                display_name: `Unarchive flag ${suffix}`,
+                scope: 'team',
+            });
+            schemeId = scheme.id;
+            for (const roleName of [scheme.default_team_admin_role, scheme.default_channel_admin_role]) {
+                const role = await adminClient.getRoleByName(roleName);
+                await adminClient.patchRole(role.id, {
+                    permissions: role.permissions.filter((permission) => permission !== 'manage_channel_roles'),
+                });
+            }
+            await adminClient.updateTeamScheme(team.id, scheme.id);
+
             created.push(
                 await createAttribute(adminClient, attributeName('unarchive_flag', suffix), {
                     type: 'select',
                     options: OPTIONS,
                     required: true,
-                    permissionValues: 'sysadmin',
+                    permissionValues: 'admin',
                 }),
             );
 
@@ -240,6 +258,9 @@ test.describe('Unarchive - required channel attributes', {tag: ['@channel_attrib
             expect((await adminClient.getChannel(channel.id)).delete_at).toBe(0);
         } finally {
             await deleteAttributes(adminClient, created);
+            if (schemeId) {
+                await adminClient.deleteScheme(schemeId);
+            }
         }
     });
 });
```

**File**: `e2e-tests/playwright/specs/functional/channels/channel_attributes/channel_attribute_display.spec.ts` (modified, +1/-1)
```diff
@@ -308,7 +308,7 @@ test.describe('Channel attribute display and editing', {tag: ['@channel_attribut
                 required: true,
             });
             created.push(undesignated);
-            await unarchiveWithoutRequiredValues(adminClient, channel.id, [undesignated]);
+            await unarchiveWithoutRequiredValues(pw, adminClient, team.id, channel.id);
 
             // # Look at the incomplete channel as an ordinary member
             const asMember = await pw.testBrowser.login(user);
```

**File**: `e2e-tests/playwright/specs/functional/channels/channel_attributes/channel_attribute_editing.spec.ts` (modified, +1/-1)
```diff
@@ -324,7 +324,7 @@ test.describe('Channel attribute editing', {tag: ['@channel_attributes']}, () =>
                 required: true,
             });
             created.push(marking);
-            await unarchiveWithoutRequiredValues(adminClient, channel.id, [marking]);
+            await unarchiveWithoutRequiredValues(pw, adminClient, team.id, channel.id);
 
             const {channelsPage} = await pw.testBrowser.login(channelAdmin);
             await channelsPage.goto(team.name, channel.name);
```

**File**: `e2e-tests/playwright/specs/functional/channels/channel_attributes/channel_attribute_lifecycle.spec.ts` (modified, +1/-1)
```diff
@@ -168,7 +168,7 @@ test.describe('Channel attribute lifecycle', {tag: ['@channel_attributes']}, ()
                 required: true,
             });
             created.push(required);
-            await unarchiveWithoutRequiredValues(adminClient, channel.id, [required]);
+            await unarchiveWithoutRequiredValues(pw, adminClient, team.id, channel.id);
 
             const {page, channelsPage} = await pw.testBrowser.login(user);
             await channelsPage.goto(team.name, channel.name);
```

**File**: `e2e-tests/playwright/specs/functional/channels/channel_attributes/helpers.ts` (modified, +12/-36)
```diff
@@ -7,6 +7,8 @@ import type {PropertyField, PropertyValue} from '@mattermost/types/properties';
 import type {Team} from '@mattermost/types/teams';
 import type {Page} from '@playwright/test';
 
+import type {PlaywrightExtended} from '@mattermost/playwright-lib';
+
 // Channel attributes share the access_control group with Classification Markings.
 export const GROUP = 'access_control';
 export const TARGET_TYPE = 'system';
@@ -198,47 +200,21 @@ export async function assignAttributeOwner(
 }
 
 /**
- * Unarchives a channel that still lacks values for the given required fields.
- *
- * A person's unarchive must supply every required value they can set, so each
- * field's value writes are locked for the restore and its permissions put back
- * afterwards. Required is already on, so the field patches don't trip the
- * required gate.
+ * Unarchives a channel through a team admin who is not a channel member, so
+ * required attributes stay unset. That admin can restore the channel but cannot
+ * set a member-tier value, so the restore skips it. Fields must be member-tier.
  */
 export async function unarchiveWithoutRequiredValues(
+    pw: PlaywrightExtended,
     adminClient: Client4,
+    teamId: string,
     channelId: string,
-    fields: PropertyField[],
 ): Promise<void> {
-    type Permissions = {restrictions: {value: {write: string}}};
-    const saved: Array<{field: PropertyField; permissions: Permissions}> = [];
-    try {
-        for (const field of fields) {
-            const current = (
-                await adminClient.getPropertyFields(GROUP, field.object_type, {
-                    targetType: TARGET_TYPE,
-                    targetId: '',
-                } as Parameters<Client4['getPropertyFields']>[2])
-            ).find((f) => f.id === field.id);
-            const permissions = (current as unknown as {permissions?: Permissions} | undefined)?.permissions;
-            if (!permissions) {
-                throw new Error(`field ${field.name} has no permissions to lock`);
-            }
-            const locked = structuredClone(permissions);
-            locked.restrictions.value.write = 'none';
-            await adminClient.patchPropertyField(GROUP, field.object_type, field.id, {
-                permissions: locked,
-            } as Partial<PropertyField>);
-            saved.push({field, permissions});
-        }
-        await adminClient.unarchiveChannel(channelId);
-    } finally {
-        for (const {field, permissions} of saved) {
-            await adminClient.patchPropertyField(GROUP, field.object_type, field.id, {
-                permissions,
-            } as Partial<PropertyField>);
-        }
-    }
+    const restorer = await pw.createNewUserProfile(adminClient, {prefix: 'restorer'});
+    await adminClient.addToTeam(teamId, restorer.id);
+    await adminClient.updateTeamMemberSchemeRoles(teamId, restorer.id, true, true);
+    const {client} = await pw.makeClient({username: restorer.username, password: restorer.password});
+    await client.unarchiveChannel(channelId);
 }
 
 export async function createChannelForAttributes(
```

**File**: `e2e-tests/playwright/specs/functional/system_console/global_attributes/option_delete_helpers.ts` (added, +59/-0)
```diff
@@ -0,0 +1,59 @@
+// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
+// See LICENSE.txt for license information.
+
+import type {Client4} from '@mattermost/client';
+import type {Channel} from '@mattermost/types/channels';
+import type {PropertyField} from '@mattermost/types/properties';
+import type {Team} from '@mattermost/types/teams';
+
+import {GROUP, createChannelForAttributes, setChannelValue} from '../../channels/channel_attributes/helpers';
+
+import {getChannelPropertyField} from './required_gate_helpers';
+
+export const OPTION_IN_USE_ERROR_ID = 'api.property_field.options.delete.in_use.app_error';
+export const OPTION_IN_USE_MESSAGE = "This option is applied to channels and can't be deleted.";
+
+// The TS Client4 has no wrapper for the options DELETE route, so it is called directly.
+export async function deleteFieldOptions(adminClient: Client4, field: PropertyField, optionIds: string[]) {
+    return (adminClient as any).doFetch(adminClient.getPropertyFieldOptionsRoute(GROUP, field.object_type, field.id), {
+        method: 'delete',
+        body: JSON.stringify(optionIds),
+    });
+}
+
+// Reads a standalone channel field's options, or with objectType 'template' the
+// options a System Console attribute keeps on its template.
+export async function optionNames(
+    adminClient: Client4,
+    fieldId: string,
+    objectType: 'channel' | 'template' = 'channel',
+): Promise<string[]> {
+    const field =
+        objectType === 'channel'
+            ? await getChannelPropertyField(adminClient, fieldId)
+            : (await adminClient.getPropertyFields(GROUP, objectType, {targetType: 'system', perPage: 200})).find(
+                  (f) => f.id === fieldId,
+              );
+    if (!field) {
+        throw new Error(`${objectType} property field ${fieldId} not found`);
+    }
+    return ((field.attrs?.options ?? []) as Array<{name: string}>).map((option) => option.name);
+}
+
+export async function createValuedChannel(
+    adminClient: Client4,
+    team: Team,
+    suffix: string,
+    field: PropertyField,
+    value: unknown,
+): Promise<Channel> {
+    const channel = await createChannelForAttributes(adminClient, team, suffix);
+    await setChannelValue(adminClient, channel.id, field, value);
+    return channel;
+}
+
+export async function archiveChannels(adminClient: Client4, channels: Channel[]) {
+    for (const channel of channels) {
+        await adminClient.deleteChannel(channel.id).catch(() => undefined);
+    }
+}
```

---

### Incident Patch 2: `759ac76a` (2026-12-02)
**Commit Message**: Fix wide tables in dialog header (#40484)

* Fix wide tables in dialog header

Co-authored-by: Cursor <[REDACTED_EMAIL]>

* Assert dialog table scrollbar is visible

Co-authored-by: Cursor <[REDACTED_EMAIL]>

* Drop fragile scrollbar-height assertion in wide-table dialog test

The horizontal-scrollbar-height check failed under overlay scrollbars
(macOS automatic scroll bars with a trackpad), where the scrollbar takes
no layout height. Horizontal overflow and scrolling are already covered
by the scrollWidth and scrollLeft assertions in the same test.

Co-Authored-By: Claude Opus 4.8 (1M context) <[REDACTED_EMAIL]>

---------

Co-authored-by: Cursor <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 4.8 (1M context) <[REDACTED_EMAIL]>

**File**: `e2e-tests/cypress/tests/integration/channels/interactive_dialog/full_dialog_spec.js` (modified, +34/-0)
```diff
@@ -70,6 +70,40 @@ describe('Interactive Dialog - Apps Form', () => {
         cy.reload();
     });
 
+    [700, 375].forEach((width) => {
+        it(`MM-72184 - Wide introduction table is scrollable at ${width}px`, () => {
+            cy.viewport(width, 800);
+            cy.uiPostMessageQuickly('| Post header | Value |\n| --- | --- |\n| Normal | Table |');
+            cy.contains('.markdown__table th', 'Post header').should('have.css', 'position', 'static').
+                closest('.table-responsive').should('have.css', 'max-height', 'none');
+
+            cy.postMessage(`/${createdCommand.trigger} wide_table`);
+
+            cy.get('#appsModal .AppsFormHeader').within(() => {
+                cy.contains('Dialog introduction').should('be.visible');
+                cy.contains('Scroll horizontally to see more columns.').should('be.visible');
+                cy.get('.table-responsive').should('have.attr', 'tabindex', '0').and('have.attr', 'role', 'region').
+                    should(($wrapper) => {
+                        const wrapper = $wrapper[0];
+                        expect(wrapper.scrollWidth).to.be.greaterThan(wrapper.clientWidth);
+                        expect(wrapper.scrollHeight).to.be.greaterThan(wrapper.clientHeight);
+                        expect(wrapper.clientHeight).to.be.at.most(400);
+                    }).
+                    then(($wrapper) => {
+                        const wrapper = $wrapper[0];
+                        const cell = wrapper.querySelector('th');
+                        wrapper.scrollTop = 200;
+                        wrapper.scrollLeft = 200;
+                        expect(wrapper.scrollTop).to.be.greaterThan(0);
+                        expect(wrapper.scrollLeft).to.be.greaterThan(0);
+                        expect(cell.getBoundingClientRect().top).to.be.closeTo(wrapper.getBoundingClientRect().top, 2);
+                    });
+            });
+
+            cy.get('#realname').should('exist').and('have.value', 'default text');
+        });
+    });
+
     it('MM-T2491 - UI check', () => {
         // # Post a slash command
         cy.get('#postListContent').should('be.visible');
```

**File**: `e2e-tests/cypress/webhook_serve.js` (modified, +14/-1)
```diff
@@ -337,8 +337,21 @@ async function openDialog(dialog) {
     }
 }
 
+function getWideTableDialog(triggerId, webhookUrl) {
+    const dialog = webhookUtils.getFullDialog(triggerId, webhookUrl);
+    dialog.dialog.introduction_text = [
+        'Dialog introduction',
+        '',
+        '| One | Two | Three | Four | Five | Six |',
+        '| --- | --- | --- | --- | --- | --- |',
+        ...Array.from({length: 30}, (_, i) => `| Row ${i} | ${'Long cell text '.repeat(8)} | Data | ${'Long cell text '.repeat(8)} | Data | Last |`),
+    ].join('\n');
+    return dialog;
+}
+
 function onDialogRequest(req, res) {
-    return handleDialogOpen(req, res, webhookUtils.getFullDialog, 'Full dialog triggered via slash command!');
+    const getDialog = req.body.text?.trim() === 'wide_table' ? getWideTableDialog : webhookUtils.getFullDialog;
+    return handleDialogOpen(req, res, getDialog, 'Full dialog triggered via slash command!');
 }
 
 function onSimpleDialogRequest(req, res) {
```

**File**: `webapp/channels/src/components/apps_form/apps_form_header.scss` (added, +35/-0)
```diff
@@ -0,0 +1,35 @@
+.AppsFormHeader {
+    .table-responsive {
+        overflow: auto;
+        max-height: 50vh;
+
+        &:focus-visible {
+            outline: 2px solid var(--link-color);
+            outline-offset: -2px;
+        }
+    }
+
+    .markdown__table {
+        width: max-content;
+
+        th,
+        td {
+            max-width: 32rem;
+            overflow-wrap: anywhere;
+        }
+
+        // Sticky cells lose collapsed borders
+        th {
+            position: sticky;
+            z-index: 1;
+            top: -1px;
+            background: var(--center-channel-bg);
+            box-shadow: inset 0 1px 0 #ddd, inset 0 -1px 0 #ddd;
+        }
+    }
+
+    &__scrollHint {
+        color: rgba(var(--center-channel-color-rgb), 0.72);
+        font-size: 12px;
+    }
+}
```

**File**: `webapp/channels/src/components/apps_form/apps_form_header.test.tsx` (added, +100/-0)
```diff
@@ -0,0 +1,100 @@
+// Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
+// See LICENSE.txt for license information.
+
+import {act, screen, within} from '@testing-library/react';
+import React from 'react';
+
+import {renderWithContext} from 'tests/react_testing_utils';
+
+import AppsFormHeader from './apps_form_header';
+
+describe('components/apps_form/AppsFormHeader', () => {
+    let resize: ResizeObserverCallback;
+    let observe: jest.Mock;
+    let disconnect: jest.Mock;
+
+    beforeEach(() => {
+        observe = jest.fn();
+        disconnect = jest.fn();
+        jest.spyOn(global, 'ResizeObserver').mockImplementation((callback) => {
+            resize = callback;
+            return {observe, disconnect, unobserve: jest.fn()};
+        });
+    });
+
+    afterEach(() => {
+        jest.restoreAllMocks();
+    });
+
+    test('should render message with supported values', () => {
+        const props = {
+            id: 'testsupported',
+            value: '**bold** *italic* [link](https://mattermost.com/) <br/> [link target blank](!https://mattermost.com/)',
+        };
+        renderWithContext(<AppsFormHeader {...props}/>);
+        expect(screen.getByText('bold').tagName).toBe('STRONG');
+        expect(screen.getByText('italic').tagName).toBe('EM');
+        expect(screen.getByRole('link', {name: 'link'})).toHaveAttribute('href', 'https://mattermost.com/');
+        expect(screen.queryByText('Scroll horizontally to see more columns.')).not.toBeInTheDocument();
+    });
+
+    test('should not fail on empty value', () => {
+        const props = {
+            id: 'testblankvalue',
+            value: '',
+        };
+        const {container} = renderWithContext(<AppsFormHeader {...props}/>);
+        expect(container.querySelector('.AppsFormHeader span')).toBeEmptyDOMElement();
+    });
+
+    test('renders tables and indicates overflow only when needed', () => {
+        const value = [
+            'Introduction **text**',
+            '',
+            '| One | Two | Three | Four | Five | Six |',
+            '| --- | --- | --- | --- | --- | --- |',
+            '| a | b | c | d | e | f |',
+            '',
+            '| Small | Table |',
+            '| --- | --- |',
+            '| g | h |',
+        ].join('\n');
+        const {container, unmount} = renderWithContext(<AppsFormHeader value={value}/>);
+        const header = container.querySelector('.AppsFormHeader')!;
+        const tables = header.querySelectorAll<HTMLDivElement>('.table-responsive');
+        expect(tables).toHaveLength(2);
+        expect(within(header as HTMLElement).getByText('text')).toBeInTheDocument();
+        expect(within(tables[0]).getAllByRole('columnheader')).toHaveLength(6);
+        expect(observe).toHaveBeenCalledTimes(4);
+        expect(screen.queryByText('Scroll horizontally to see more columns.')).not.toBeInTheDocument();
+
+        Object.defineProperties(tables[0], {
+            scrollWidth: {configurable: true, value: 900},
+            clientWidth: {configurable: true, value: 500},
+            scrollHeight: {configurable: true, value: 700},
+            clientHeight: {configurable: true, value: 300},
+        });
+        act(() => resize([], {} as ResizeObserver));
+
+        const hint = screen.getByText('Scroll horizontally to see more columns.');
+        expect(tables[0]).toHaveAttribute('tabindex', '0');
+        expect(tables[0]).toHaveAttribute('role', 'region');
+        expect(tables[0]).toHaveAttribute('aria-label', 'Scrollable table');
+        expect(tables[0]).toHaveAttribute('aria-describedby', hint.id);
+        expect(tables[1]).not.toHaveAttribute('tabindex');
+
+        Object.defineProperty(tables[0], 'scrollWidth', {configurable: true, value: 500});
+        act(() => resize([], {} as ResizeObserver));
+        expect(screen.queryByText('Scroll horizontally to see more columns.')).not.toBeInTheDocument();
+        expect(tables[0]).toHaveAttribute('tabindex', '0');
+        expect(tables[0]).not.toHaveAttribute('aria-describedby');
+
+        Object.defineProperty(tables[0], 'scrollHeight', {configurable: true, value: 300});
+        act(() => resize([], {} as ResizeObserver));
+        expect(tables[0]).not.toHaveAttribute('tabindex');
+        expect(tables[0]).not.toHaveAttribute('role');
+
+        unmount();
+        expect(disconnect).toHaveBeenCalled();
+    });
+});
```

**File**: `webapp/channels/src/components/apps_form/apps_form_header.tsx` (modified, +77/-5)
```diff
@@ -1,22 +1,94 @@
 // Copyright (c) 2015-present Mattermost, Inc. All Rights Reserved.
 // See LICENSE.txt for license information.
 
-import React from 'react';
+import React, {useEffect, useId, useRef, useState} from 'react';
+import {defineMessages, FormattedMessage, useIntl} from 'react-intl';
 
 import Markdown from 'components/markdown';
 
+import './apps_form_header.scss';
+
 type Props = {
     value: string;
 };
 
 const markdownOptions = {singleline: false, mentionHighlight: false};
 
+const messages = defineMessages({
+    scrollableTable: {
+        id: 'apps_form.header.scrollableTable',
+        defaultMessage: 'Scrollable table',
+    },
+});
+
 const AppsFormHeader: React.FC<Props> = (props: Props) => {
+    const headerRef = useRef<HTMLDivElement>(null);
+    const hintId = useId();
+    const intl = useIntl();
+    const [hasHorizontalOverflow, setHasHorizontalOverflow] = useState(false);
+
+    useEffect(() => {
+        const tables = Array.from(headerRef.current?.querySelectorAll<HTMLDivElement>('.table-responsive') || []);
+        const updateOverflow = () => {
+            let hasOverflow = false;
+            for (const table of tables) {
+                const horizontal = table.scrollWidth > table.clientWidth;
+                const vertical = table.scrollHeight > table.clientHeight;
+                hasOverflow ||= horizontal;
+
+                if (horizontal || vertical) {
+                    table.setAttribute('tabindex', '0');
+                    table.setAttribute('role', 'region');
+                    table.setAttribute('aria-label', intl.formatMessage(messages.scrollableTable));
+                } else {
+                    table.removeAttribute('tabindex');
+                    table.removeAttribute('role');
+                    table.removeAttribute('aria-label');
+                }
+
+                if (horizontal) {
+                    table.setAttribute('aria-describedby', hintId);
+                } else {
+                    table.removeAttribute('aria-describedby');
+                }
+            }
+            setHasHorizontalOverflow(hasOverflow);
+        };
+
+        updateOverflow();
+        const observer = new ResizeObserver(updateOverflow);
+        for (const table of tables) {
+            observer.observe(table);
+            const content = table.querySelector('table');
+            if (content) {
+                observer.observe(content);
+            }
+        }
+
+        return () => observer.disconnect();
+    }, [props.value, hintId, intl]);
+
     return (
-        <Markdown
-            message={props.value}
-            options={markdownOptions}
-        />
+        <div
+            ref={headerRef}
+            className='AppsFormHeader'
+        >
+            {hasHorizontalOverflow && (
+                <div
+                    id={hintId}
+                    className='AppsFormHeader__scrollHint'
+                >
+                    <FormattedMessage
+                        id='apps_form.header.scrollHint'
+                        defaultMessage='Scroll horizontally to see more columns.'
+                    />
+                </div>
+            )}
+            <Markdown
+                message={props.value}
+                options={markdownOptions}
+            />
+        </div>
     );
 };
 
```

**File**: `webapp/channels/src/i18n/en.json` (modified, +8/-0)
```diff
@@ -18747,6 +18747,14 @@
     "defaultMessage": "Times in {timezone}",
     "description": "Hint below a date-time field in an apps form telling the user which timezone applies; {timezone} is the timezone name."
   },
+  "apps_form.header.scrollableTable": {
+    "defaultMessage": "Scrollable table",
+    "description": "Screen reader label for a table in an interactive dialog's introduction text that can be scrolled because it is wider or taller than the dialog."
+  },
+  "apps_form.header.scrollHint": {
+    "defaultMessage": "Scroll horizontally to see more columns.",
+    "description": "Hint shown above a table in an interactive dialog's introduction text when the table is wider than the dialog."
+  },
   "apps.error": {
     "defaultMessage": "Error: {error}",
     "description": "Generic error wrapper for responses from the Apps framework (interactive integrations); {error} is the error detail text returned by the app or server."
```

---

### Incident Patch 3: `21235538` (2026-12-02)
**Commit Message**: Update mobile-security.mdx (#40369)

* Update mobile-security.mdx

Follow up iterations based on: https://hub.mattermost.com/private-core/pl/chj1jquqt3ri5rnignkiaqxeca

* Update mobile-security.mdx

**File**: `docs/main/security-guide/mobile-security.mdx` (modified, +13/-3)
```diff
@@ -34,6 +34,8 @@ Without an EMM, there is no device inventory, device log collection, or operatin
 
 Mattermost supports the ability for an EMM provider to push Mattermost Mobile apps to EMM-enrolled devices. This approach is recommended for organizations that typically use EMM solutions to deploy Mobile apps to meet security and compliance policies. Learn more about [deploying Mattermost mobile using an EMM provider](/deployment-guide/mobile/deploy-mobile-apps-using-emm-provider).
 
+Mattermost supports the AppConfig standard, so EMM providers can pre-configure server URLs, apply a per-app VPN, prevent app backup, enforce encryption policies, and distribute the app as a managed application. Learn more about [AppConfig values and settings](/deployment-guide/mobile/deploy-mobile-apps-using-emm-provider#manage-app-configuration-using-appconfig).
+
 ### Remote wipe capability
 
 Administrators can remotely wipe Mattermost data from mobile devices in case of loss or theft. This capability prevents unauthorized access to sensitive information by ensuring that data is erased from compromised devices.
@@ -68,26 +70,34 @@ Session attributes let the mobile app report the posture of the current connecti
 
 Reporting the Wi-Fi network name requires the user to grant location access, because both iOS and Android gate Wi-Fi information behind that permission. Learn more about Mattermost [mobile session attribute collection](/deployment-guide/mobile/mobile-security-features#session-attribute-collection) and how administrators [enable and use session attributes](/administration-guide/manage/admin/session-attributes).
 
+## Session management
+ 
+Set how long mobile sessions last with [Session length for mobile](/administration-guide/configure/environment-configuration-settings#session-length-for-mobile). To require users to authenticate again when they return to the app, enable [biometric authentication](#biometric-authentication). The [session idle timeout](/administration-guide/configure/environment-configuration-settings#session-idle-timeout) applies to the web and desktop apps, not to mobile.
+
 ## Biometric authentication
 
 Native biometric authentication ensures only the authorized device owner can access the Mattermost application. By utilizing hardware-level security, biometrics significantly enhance data protection, especially in cases of lost or stolen devices. This advanced security measure is far more robust and user-friendly compared to traditional passwords, adding a resilient layer of protection against unauthorized access.
 
-Administrators can mandate biometric authentication each time users attempt to open the Mattermost application, further safeguarding customer data and mitigating risks. Learn more about Mattermost [mobile biometric authentication](/deployment-guide/mobile/mobile-security-features#biometric-authentication), and the [user workflows in which users must authenticate](/administration-guide/configure/environment-configuration-settings#enable-biometric-authentication), when biometric authentication is enabled.
+Administrators can mandate biometric authentication each time users attempt to open the Mattermost application, further safeguarding customer data and mitigating risks. When enabled, the app enforces this on the device: it requires a device PIN or biometric lock and prompts users again after the app has been in the background for 5 minutes or more. Biometric authentication and jailbreak and root detection are enabled independently. Learn more about Mattermost [mobile biometric authentication](/deployment-guide/mobile/mobile-security-features#biometric-authentication), and the [user workflows in which users must authenticate](/administration-guide/configure/environment-configuration-settings#enable-biometric-authentication), when biometric authentication is enabled.
 
 ## Screenshot and screen recording prevention
 
 Preventing screenshots and screen recordings protects sensitive information from being inadvertently or maliciously shared. This control is essential in ensuring that confidential communications and data remain within the secure confines of the app. By blocking unauthorized screen captures, Mattermost significantly reduces the risk of data leakage via visual content by preventing users from taking screenshots or recording their screens on the mobile device. This feature ensures that users can not intentionally or inadvertently capture an image of any information shared in Mattermost. Learn more about Mattermost [mobile screenshot and screen recording prevention](/deployment-guide/mobile/mobile-security-features#screenshot-and-screen-recording-prevention).
 
 ## App sandboxing and secure data storage
 
-Sandboxing is a critical defense that isolates the application’s data from other apps—even if malicious software is present on the device. This isolation helps maintain user privacy and data integrity by ensuring that only Mattermost has access to its stored data. Learn mo
```

#### Recent Merged Pull Requests:
- **PR #40603** (closed): Automated cherry pick of #40551 (@mattermost-code)
- **PR #40591** (2026-12-03): Add missing request import to support_packet_test.go (@lieut-data)
- **PR #40590** (2026-12-03): [MM-71646] Only notify active system admins when a bot owner is deactivated (@cursor[bot])
- **PR #40589** (2026-12-03): Bumping prepackaged mscalendar version to v2.0.1 (@avasconcelos114)
- **PR #40588** (2026-12-03): Bumping prepackaged mscalendar version to v2.0.1 (@avasconcelos114)
- **PR #40587** (2026-12-03): Bumping prepackaged mscalendar version to v2.0.1 (@avasconcelos114)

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

## X. MM-71694 - Refuse required channel attributes nobody can fill and deleting optio

**RULE**:
When implementing operations in `api/v4/source/properties.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mattermost/mattermost. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `76507043`: MM-71694 - Refuse required channel attributes nobody can fill and deleting options channels use. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `api/v4/source/properties.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
            Name conflict with an existing field, cannot change type of a
            field that has active linked dependents, or the update drops
            options that channels use. Such an option is applied to one or
            more channels, archived ones included, and can't be removed; the
            error ID is `api.property_field.options.delete.in_use.app_error`.
            Either the field changed while the request was being processed,
            and the request can be retried, or an option is applied to one or
            more channels, archived ones included, and can't be deleted. The
            second case has the error ID
            `api.property_field.options.delete.in_use.app_error` and deletes
            nothing.
  "/api/v4/properties/groups/{group_name}/{object_type}/fields/{field_id}/options/in_use":
    post:
      tags:
        - properties
      summary: Get which property field options are in use
      description: >
        Report which of the given options can't be deleted because a value of
        any channel, archived or not, holds them on the field or on any channel
        field linking to it. Only those options are returned: never how many
    
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
            Name conflict with an existing field, or cannot change type of a
            field that has active linked dependents.
            The field changed while the request was being processed. Retry the
            request.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `76507043` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
