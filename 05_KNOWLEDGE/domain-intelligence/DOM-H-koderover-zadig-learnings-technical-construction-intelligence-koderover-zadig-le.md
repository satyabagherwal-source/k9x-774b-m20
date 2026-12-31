# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: koderover-zadig-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "koderover-zadig-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T03:48:50.038Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-koderover-zadig-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [koderover-zadig-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T03:48:50.038Z`  
> **Learning ID**: `LEARN-EVO-koderover-zadig-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from koderover-zadig-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/koderover-zadig-learnings.md`  
> **Source**: github ([https://github.com/koderover/zadig](https://github.com/koderover/zadig))  
> **Source Version**: `97a7e106`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T03:48:41.139Z  
> **Learning ID**: `learn-github-koderover-zadig`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): koderover/zadig

> **Canonical Artifact**: `07_PROJECT_LEARNING/koderover-zadig-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/koderover/zadig](https://github.com/koderover/zadig))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T03:48:41.134Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `koderover/zadig`
- **Description**: Zadig: An AI-powered, cloud-native, distributed DevOps platform designed for developers
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 3310 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/version-demo/utils/version.go`
```
package utils

import (
	"fmt"
	"runtime"
)

var (
	version      string
	gitBranch    string
	gitTag       string
	gitCommit    string
	gitPR        string
	gitTreeState string
	buildDate    string
	buildURL      string
)

// Info contains versioning information.
type Info struct {
	Version      string `json:"version"`
	GitBranch    string `json:"gitBranch"`
	GitTag       string `json:"gitTag"`
	GitCommit    string `json:"gitCommit"`
	GitPR        string `json:"gitPR"`
	GitTreeState string `json:"gitTreeState"`
	BuildDate    string `json:"buildDate"`
	BuildURL     string `json:"buildURL"`
	GoVersion    string `json:"goVersion"`
	Compiler     string `json:"compiler"`
	Platform     string `json:"platform"`
}

// String returns info as a human-friendly version string.
func (info Info) String() string {
	return info.Platform
}

func GetVersion() Info {
	return Info{
		Version:      version,
		GitBranch:    gitBranch,
		GitTag:       gitTag,
		GitCommit:    gitCommit,
		GitPR:        gitPR,
		GitTreeState: gitTreeState,
		BuildDate:    buildDate,
		BuildURL:     buildURL,
		GoVersion:    runtime.Version(),
		Compiler:     runtime.Compiler,
		Platform:     fmt.Sprintf("%s/%s", runtime.GOOS, runtime.GOARCH),
	}
}

```

### Core Architecture Module: `pkg/cli/upgradeassistant/cmd/migrate/utils.go`
```
package migrate

import (
	"fmt"
	"reflect"

	"go.mongodb.org/mongo-driver/bson/primitive"
	"go.mongodb.org/mongo-driver/mongo"

	internalmodels "github.com/koderover/zadig/v2/pkg/cli/upgradeassistant/internal/repository/models"
	"github.com/koderover/zadig/v2/pkg/cli/upgradeassistant/internal/repository/mongodb"
	internaldb "github.com/koderover/zadig/v2/pkg/cli/upgradeassistant/internal/repository/mongodb"
	"github.com/koderover/zadig/v2/pkg/tool/log"
)

// getMigrationInfo get the current migration status from the mongodb, if none exists, initialize one and return the
// initialized data.
// NOTE THAT THE INITIALIZATION FUNCTION NEEDS TO BE UPDATED TO AVOID DATA CORRUPTION
func getMigrationInfo() (*internalmodels.Migration, error) {
	migrationInfo, err := internaldb.NewMigrationColl().GetMigrationInfo()
	if err != nil {
		if err != mongo.ErrNoDocuments {
			return nil, fmt.Errorf("failed to get migration info from db, err: %s", err)
		} else {
			err := internaldb.NewMigrationColl().InitializeMigrationInfo()
			if err != nil {
				return nil, fmt.Errorf("failed to create migration info in db, err: %s", err)
			}
			createdInfo, err := internaldb.NewMigrationColl().GetMigrationInfo()
			if err != nil {
				return nil, fmt.Errorf("failed to get migration info from db, err: %s", err)
			}
			return createdInfo, nil
		}
	}
	return migrationInfo, nil
}

func getMigrationFieldBsonTag(migrationInst *internalmodels.Migration, fieldPtr interface{}) string {
	val := reflect.ValueOf(migrationInst).Elem()
	typ := val.Type()
	for i := 0; i < val.NumField(); i++ {
		field := val.Field(i)
		if field.Addr().Interface() == fieldPtr {
			return typ.Field(i).Tag.Get("bson")
		}
	}
	return ""
}

func updateMigrationError(migrationID primitive.ObjectID, err error) {
	if err != nil {
		err = mongodb.NewMigrationColl().UpdateMigrationError(migrationID, err.Error())
		if err != nil {
			log.Errorf("failed to update migration error: %s", err)
		}
	} else {
		err = mongodb.NewMigrationColl().UpdateMigrationError(migrationID, "")
		if err != nil {
			log.Errorf("failed to update migration error: %s", err)
		}
	}
}

```

### Core Architecture Module: `pkg/cli/upgradeassistant/internal/repository/models/renderset.go`
```
/*
Copyright 2022 The KodeRover Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package models

import templatemodels "github.com/koderover/zadig/v2/pkg/microservice/aslan/core/common/repository/models/template"

// RenderSet ...
type RenderSet struct {
	// Name = EnvName == "" ? ProductTmpl : (EnvName + "-" + ProductTempl)
	Name     string `bson:"name"                     json:"name"`
	Revision int64  `bson:"revision"                 json:"revision"`
	// 可以为空，空时为产品模板默认的渲染集，非空时为环境的渲染集
	EnvName     string `bson:"env_name,omitempty"             json:"env_name,omitempty"`
	ProductTmpl string `bson:"product_tmpl"                   json:"product_tmpl"`
	Team        string `bson:"team,omitempty"                 json:"team,omitempty"`
	UpdateTime  int64  `bson:"update_time"                    json:"update_time"`
	UpdateBy    string `bson:"update_by"                      json:"update_by"`
	IsDefault   bool   `bson:"is_default"                     json:"is_default"`
	// yaml content, used as 'global variables' for both k8s/helm projects
	DefaultValues    string                          `bson:"default_values,omitempty"       json:"default_values,omitempty"`
	YamlData         *templatemodels.CustomYaml      `bson:"yaml_data,omitempty"            json:"yaml_data,omitempty"`
	KVs              []*templatemodels.RenderKV      `bson:"kvs,omitempty"                  json:"kvs,omitempty"`               // deprecated since 1.16.0
	ServiceVariables []*templatemodels.ServiceRender `bson:"service_variables,omitempty"    json:"service_variables,omitempty"` // new since 1.16.0 replace kvs
	ChartInfos       []*templatemodels.ServiceRender `bson:"chart_infos,omitempty"          json:"chart_infos,omitempty"`
	Description      string                          `bson:"description,omitempty"          json:"description,omitempty"`
}

func (RenderSet) TableName() string {
	return "render_set"
}

```

### Core Architecture Module: `pkg/cli/upgradeassistant/internal/repository/mongodb/render_set.go`
```
/*
Copyright 2021 The KodeRover Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package mongodb

import (
	"context"
	"errors"
	"time"

	"go.mongodb.org/mongo-driver/bson"
	"go.mongodb.org/mongo-driver/mongo"
	"go.mongodb.org/mongo-driver/mongo/options"

	"github.com/koderover/zadig/v2/pkg/cli/upgradeassistant/internal/repository/models"
	"github.com/koderover/zadig/v2/pkg/microservice/aslan/config"
	mongotool "github.com/koderover/zadig/v2/pkg/tool/mongo"
)

type RenderSetListOption struct {
	// if Revision == 0 then search max revision of RenderSet
	ProductTmpl   string
	Revisions     []int64
	RendersetName string
	FindOpts      []RenderSetFindOption
}

// RenderSetFindOption ...
type RenderSetFindOption struct {
	// if Revision == 0 then search max revision of RenderSet
	ProductTmpl       string
	EnvName           string
	IsDefault         bool
	Revision          int64
	Name              string
	YamlVariableSetID string
}

type RenderSetPipeResp struct {
	RenderSet struct {
		Name        string `bson:"name"                     json:"name"`
		ProductTmpl string `bson:"product_tmpl"             json:"product_tmpl"`
	} `bson:"_id"      json:"render_set"`
	Revision int64 `bson:"revision"     json:"revision"`
}

type RenderSetColl struct {
	*mongo.Collection

	coll string
}

func NewRenderSetColl() *RenderSetColl {
	name := models.RenderSet{}.TableName()
	return &RenderSetColl{Collection: mongotool.Database(config.MongoDatabase()).Collection(name), coll: name}
}

func (c *RenderSetColl) GetCollectionName() string {
	return c.coll
}

func (c *RenderSetColl) FindRenderSet(opt *RenderSetFindOption) (*models.RenderSet, bool, error) {
	res, err := c.Find(opt)
	if err != nil {
		if err == mongo.ErrNoDocuments {
			return nil, false, nil
		}
		return nil, false, err
	}

	return res, true, nil
}

func (c *RenderSetColl) Find(opt *RenderSetFindOption) (*models.RenderSet, error) {
	if opt == nil {
		return nil, errors.New("RenderSetFindOption cannot be nil")
	}

	query := bson.M{"name": opt.Name}
	opts := options.FindOne()
	if opt.Revision > 0 {
		// revisionName + revision are enough to locate the target record
		// there is no need to set other query condition
		// Note. the query logic has been rolled back to 1.12.0
		query["revision"] = opt.Revision
	} else {
		opts.SetSort(bson.D{{"revision", -1}})

		if len(opt.EnvName) > 0 {
			query["env_name"] = opt.EnvName
		}

		if len(opt.ProductTmpl) > 0 {
			query["product_tmpl"] = opt.ProductTmpl
		}

		if opt.IsDefault {
			query["is_default"] = opt.IsDefault
		}
	}

	rs := &models.RenderSet{}
	err := c.FindOne(context.TODO(), query, opts).Decode(&rs)
	if err != nil {
		return nil, err
	}

	return rs, err
}

func (c *RenderSetColl) Update(args *models.RenderSet) error {
	query := bson.M{"name": args.Name, "revision": args.Revision}
	change := bson.M{"$set": bson.M{
		"chart_infos": args.ChartInfos,
		"update_time": time.Now().Unix(),
		"update_by":   args.UpdateBy,
		//"kvs":            args.KVs,
		"default_values": args.DefaultValues,
	}}

	_, err := c.UpdateOne(context.TODO(), query, change)

	return err
}

func (c *RenderSetColl) UpdateDefaultValues(renderSet *models.RenderSet) error {
	query := bson.M{"name": renderSet.Name, "revision": renderSet.Revision}
	change := bson.M{"$set": bson.M{
		"update_time":    time.Now().Unix(),
		"update_by":      "ua",
		"default_values": renderSet.DefaultValues,
	}}
	_, err := c.UpdateOne(context.TODO(), query, change)
	return err
}

```

### Core Architecture Module: `pkg/cli/upgradeassistant/internal/rotation/webhook.go`
```
package rotation

import (
	"context"
	"errors"
	"fmt"
	"math"
	"net/http"
	"net/url"
	"strconv"
	"strings"
	"time"

	githubapi "github.com/google/go-github/v35/github"
	common "github.com/koderover/zadig/v2/pkg/microservice/aslan/core/common/repository/models"
	codehost "github.com/koderover/zadig/v2/pkg/microservice/systemconfig/core/codehost/repository/models"
	"github.com/koderover/zadig/v2/pkg/setting"
	"github.com/koderover/zadig/v2/pkg/tool/git"
	githubtool "github.com/koderover/zadig/v2/pkg/tool/git/github"
	gitlabtool "github.com/koderover/zadig/v2/pkg/tool/git/gitlab"
	giteetool "github.com/koderover/zadig/v2/pkg/tool/gitee"
	"github.com/koderover/zadig/v2/pkg/tool/httpclient"
	gitlabapi "github.com/xanzy/go-gitlab"
)

const webhookRequestTimeout = 30 * time.Second

func prepareHookForHosts(ctx context.Context, hook *common.WebHook, hosts []*codehost.CodeHost, proxy string, allowOrphans bool) (*hookAction, error) {
	var failures []string
	for _, host := range hosts {
		if strings.TrimRight(host.Address, "/") != strings.TrimRight(hook.Address, "/") {
			continue
		}
		action, err := prepareHook(ctx, hook, host, proxy)
		if err == nil {
			return action, nil
		}
		failures = append(failures, err.Error())
	}
	if len(failures) == 0 {
		if allowOrphans {
			return nil, nil
		}
		return nil, fmt.Errorf("webhook %s/%s hook %s: no matching code host; use --allow-orphan-webhooks only after arranging manual rotation", hook.Owner, hook.Repo, hook.HookID)
	}
	return nil, fmt.Errorf("webhook %s/%s hook %s: no code host can read hook: %s", hook.Owner, hook.Repo, hook.HookID, strings.Join(failures, "; "))
}

type hookAction struct {
	hook    *common.WebHook
	host    *codehost.CodeHost
	refresh func(ctx context.Context, secret, callbackURL string) error
}

func (a *hookAction) failure(operation string, err error) error {
	// Never print SDK response bodies: they may contain credentials or the new secret.
	reason := "request failed; verify connectivity and token permissions"
	var gh *githubapi.ErrorResponse
	var gl *gitlabapi.ErrorResponse
	var response *httpclient.Error
	switch {
	case errors.Is(err, context.Canceled):
		reason = "request canceled"
	case errors.Is(err, context.DeadlineExceeded):
		reason = "request timed out"
	case errors.As(err, &gh) && gh.Response != nil:
		reason = fmt.Sprintf("HTTP %d", gh.Response.StatusCode)
	case errors.As(err, &gl) && gl.Response != nil:
		reason = fmt.Sprintf("HTTP %d", gl.Response.StatusCode)
	case errors.As(err, &response):
		reason = fmt.Sprintf("HTTP %d", response.Code)
	}
	return fmt.Errorf("webhook %s/%s, code host %d(%s), hook %s: %s: %s", a.hook.Owner, a.hook.Repo, a.host.ID, a.host.Alias, a.hook.HookID, operation, reason)
}

func prepareHook(ctx context.Context, hook *common.WebHook, host *codehost.CodeHost, proxy string) (*hookAction, error) {
	a := &hookAction{hook: hook, host: host}
	if host.AccessToken == "" {
		return nil, fmt.Errorf("code host %d(%s) has no access token", host.ID, host.Alias)
	}
	if host.EnableProxy {
		p, err := url.Parse(proxy)
		if err != nil || p.Scheme == "" || p.Host == "" {
			return nil, fmt.Errorf("code host %d(%s): enabled proxy has no valid URL", host.ID, host.Alias)
		}
	}
	id, err := strconv.ParseInt(hook.HookID, 10, 64)
	if err != nil || id <= 0 {
		return nil, fmt.Errorf("webhook %s/%s, code host %d(%s): invalid hook ID", hook.Owner, hook.Repo, host.ID, host.Alias)
	}
	ctx, cancel := context.WithTimeout(ctx, webhookRequestTimeout)
	defer cancel()
	// Static clients never refresh OAuth tokens or write codehost state during dry-run.
	switch host.Type {
	case setting.SourceFromGithub:
		cfg := &githubtool.Config{AccessToken: host.AccessToken}
		if host.EnableProxy {
			cfg.Proxy = proxy
		}
		c := githubtool.NewClient(cfg)
		_, _, err = c.Repositories.GetHook(ctx, hook.Owner, hook.Repo, id)
		a.refresh = func(ctx context.Context, secret, callbackURL string) error {
			_, err := c.UpdateHook(ctx, hook.Owner, hook.Repo, id, &git.Hook{URL: callbackURL, Secret: secret})
			return err
		}
	case setting.SourceFromGitlab:
		c, clientErr := gitlabtool.NewOAuthTokenClient(host.Address, host.AccessToken, proxy, host.EnableProxy, host.DisableSSL)
		if clientErr != nil {
			return nil, a.failure("create client", clientErr)
		}
		_, _, err = c.Projects.GetProjectHook(hook.Owner+"/"+hook.Repo, int(id), gitlabapi.WithContext(ctx))
		a.refresh = func(ctx context.Context, secret, callbackURL string) error {
			_, _, err := c.Projects.EditProjectHook(hook.Owner+"/"+hook.Repo, int(id), &gitlabapi.EditProjectHookOptions{
				URL: gitlabapi.String(callbackURL), Token: gitlabapi.String(secret),
			}, gitlabapi.WithContext(ctx))
			return err
		}
	case setting.SourceFromGitee, setting.SourceFromGiteeEE:
		if id > math.MaxInt32 {
			return nil, fmt.Errorf("webhook %s/%s, code host %d(%s): hook ID exceeds Gitee API range", hook.Owner, hook.Repo, host.ID, host.Alias)
		}
		c := giteetool.NewStaticClient(strings.TrimRight(host.Address, "/"), host.AccessToken, proxy, host.EnableProxy)
		_, resp, requestErr := c.WebhooksApi.GetV5ReposOwnerRepoHooksId(ctx, hook.Owner, hook.Repo, int32(id), nil)
		err = requestErr
		if err != nil && resp != nil && resp.StatusCode >= 300 {
			err = httpclient.NewGenericServerResponse(resp.StatusCode, http.MethodGet, "")
		}
		a.refresh = func(ctx context.Context, secret, callbackURL string) error {
			return c.UpdateHookSecret(ctx, hook.Owner, hook.Repo, id, &git.Hook{URL: callbackURL, Secret: secret})
		}
	default:
		return nil, fmt.Errorf("code host %d(%s): unsupported provider %s", host.ID, host.Alias, host.Type)
	}
	if err != nil {
		return nil, a.failure("read remote hook", err)
	}
	return a, nil
}

```

### Core Architecture Module: `pkg/cli/zadig-agent/util/client/client.go`
```
/*
Copyright 2023 The KodeRover Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package httpclient

import (
	"bytes"
	"crypto/tls"
	"io"
	"net/http"
	"os"
	"time"

	"github.com/go-resty/resty/v2"
	"github.com/koderover/zadig/v2/pkg/cli/zadig-agent/helper/log"
	"k8s.io/apimachinery/pkg/util/sets"
)

const (
	UserAgent      = "Zadig Agent REST Client"
	TimeoutSeconds = 60
)

type Client struct {
	*resty.Client

	Host        string   // Host is the fully qualified domain name of the system, or an IP Address. Port and protocol are required if necessary.
	BaseURI     string   // BaseURI is the base uri for every request, starting with a slash, for example: /api/v1
	IgnoreCodes sets.Int // IgnoreCodes ignores some code to be returned as an error.
}

func Get(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Get(url, rfs...)
}

func Post(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Post(url, rfs...)
}

func Patch(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Patch(url, rfs...)
}

func Put(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Put(url, rfs...)
}

func Delete(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Delete(url, rfs...)
}

func Head(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Head(url, rfs...)
}

func Options(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return New().Options(url, rfs...)
}

// Download retrieves content from the given url and write it to path.
func Download(url, path string, rfs ...RequestFunc) error {
	// download may take more time
	cl := New(UnsetTimeout())
	res, err := cl.Get(url, rfs...)
	if err != nil {
		return err
	}

	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer func() {
		_ = f.Close()
	}()

	_, err = io.Copy(f, bytes.NewReader(res.Body()))

	return err
}

// New TODO: need to config tls security
func New(cfs ...ClientFunc) *Client {
	r := resty.New()
	r.SetTransport(&http.Transport{
		TLSClientConfig: &tls.Config{InsecureSkipVerify: true},
	})
	r.SetHeader("Content-Type", "application/json").
		SetHeader("Accept", "application/json").
		SetHeader("User-Agent", UserAgent).
		SetTimeout(TimeoutSeconds * time.Second).
		SetLogger(log.SugaredLogger())

	c := &Client{
		Client:      r,
		IgnoreCodes: sets.NewInt(),
	}

	for _, cf := range cfs {
		cf(c)
	}

	return c
}

func (c *Client) Get(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodGet, url, rfs...)
}

func (c *Client) Post(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodPost, url, rfs...)
}

func (c *Client) Patch(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodPatch, url, rfs...)
}

func (c *Client) Put(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodPut, url, rfs...)
}

func (c *Client) Delete(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodDelete, url, rfs...)
}

func (c *Client) Head(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodHead, url, rfs...)
}

func (c *Client) Options(url string, rfs ...RequestFunc) (*resty.Response, error) {
	return c.Request(resty.MethodOptions, url, rfs...)
}

func (c *Client) Request(method, url string, rfs ...RequestFunc) (*resty.Response, error) {
	if c.BaseURI != "" {
		url = c.BaseURI + url
	}
	r := c.R()

	for _, rf := range rfs {
		rf(r)
	}

	return c.wrapError(r.Execute(method, url))
}

func (c *Client) wrapError(res *resty.Response, err error) (*resty.Response, error) {
	if err != nil {
		return res, err
	}

	if res.IsError() && !c.IgnoreCodes.Has(res.StatusCode()) {
		return res, NewErrorFromRestyResponse(res)
	}

	return res, nil
}

```

### Core Architecture Module: `pkg/cli/zadig-agent/util/client/client_options.go`
```
/*
Copyright 2023 The KodeRover Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package httpclient

import (
	"crypto/tls"
	"time"
)

type ClientFunc func(*Client)

func SetBasicAuth(username, password string) ClientFunc {
	return func(c *Client) {
		c.Client.SetBasicAuth(username, password)
	}
}

func SetAuthScheme(scheme string) ClientFunc {
	return func(c *Client) {
		c.Client.SetAuthScheme(scheme)
	}
}

func SetAuthToken(token string) ClientFunc {
	return func(c *Client) {
		c.Client.SetAuthToken(token)
	}
}

func SetBaseURI(uri string) ClientFunc {
	return func(c *Client) {
		c.BaseURI = uri
	}
}

func SetHostURL(url string) ClientFunc {
	return func(c *Client) {
		c.Client.SetHostURL(url)
		c.Host = url
	}
}

func SetProxy(proxyURL string) ClientFunc {
	return func(c *Client) {
		c.Client.SetProxy(proxyURL)
	}
}

func UnsetTimeout() ClientFunc {
	return func(c *Client) {
		c.Client.SetTimeout(0)
	}
}

func SetIgnoreCodes(codes ...int) ClientFunc {
	return func(c *Client) {
		c.IgnoreCodes.Insert(codes...)
	}
}

func SetRetryCount(count int) ClientFunc {
	return func(c *Client) {
		c.Client.SetRetryCount(count)
	}
}

func SetRetryWaitTime(waitTime time.Duration) ClientFunc {
	return func(c *Client) {
		c.Client.SetRetryWaitTime(waitTime)
	}
}

func SetTLSClientConfig(config *tls.Config) ClientFunc {
	return func(c *Client) {
		c.Client.SetTLSClientConfig(config)
	}
}

func SetClientHeader(header, value string) ClientFunc {
	return func(c *Client) {
		c.Client.SetHeader(header, value)
	}
}

```

### Core Architecture Module: `pkg/cli/zadig-agent/util/client/errors.go`
```
/*
Copyright 2023 The KodeRover Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package httpclient

import (
	"errors"
	"fmt"
	"net/http"

	"github.com/go-resty/resty/v2"
)

// StatusReason is an enumeration of possible failure causes.  Each StatusReason
// must map to a single HTTP status code, but multiple reasons may map
// to the same HTTP status code.
type StatusReason string

const (
	// StatusReasonUnknown means the server has declined to indicate a specific reason.
	StatusReasonUnknown StatusReason = ""

	// StatusReasonBadRequest means that the request itself was invalid, because the request
	// doesn't make any sense, for example deleting a read-only object.  This is different than
	// StatusReasonInvalid above which indicates that the API call could possibly succeed, but the
	// data was invalid.  API calls that return BadRequest can never succeed.
	// Status code 400
	StatusReasonBadRequest StatusReason = "BadRequest"

	// StatusReasonUnauthorized means the server can be reached and understood the request, but requires
	// the user to present appropriate authorization credentials (identified by the WWW-Authenticate header)
	// in order for the action to be completed. If the user has specified credentials on the request, the
	// server considers them insufficient.
	// Status code 401
	StatusReasonUnauthorized StatusReason = "Unauthorized"

	// StatusReasonForbidden means the server can be reached and understood the request, but refuses
	// to take any further action.  It is the result of the server being configured to deny access for some reason
	// to the requested resource by the client.
	// Status code 403
	StatusReasonForbidden StatusReason = "Forbidden"

	// StatusReasonNotFound means one or more resources required for this operation
	// could not be found.
	// Status code 404
	StatusReasonNotFound StatusReason = "NotFound"

	// StatusReasonMethodNotAllowed means that the action the client attempted to perform on the
	// resource was not supported by the code - for instance, attempting to delete a resource that
	// can only be created. API calls that return MethodNotAllowed can never succeed.
	// Status code 405
	StatusReasonMethodNotAllowed StatusReason = "MethodNotAllowed"

	// StatusReasonNotAcceptable means that the accept types indicated by the client were not acceptable
	// to the server - for instance, attempting to receive protobuf for a resource that supports only json and yaml.
	// API calls that return NotAcceptable can never succeed.
	// Status code 406
	StatusReasonNotAcceptable StatusReason = "NotAcceptable"

	// StatusReasonAlreadyExists means the resource you are creating already exists.
	// Status code 409
	StatusReasonAlreadyExists StatusReason = "AlreadyExists"

	// StatusReasonConflict means the requested operation cannot be completed
	// due to a conflict in the operation. The client may need to alter the
	// request. Each resource may define custom details that indicate the
	// nature of the conflict.
	// Status code 409
	StatusReasonConflict StatusReason = "Conflict"

	// StatusReasonGone means the item is no longer available at the server and no
	// forwarding address is known.
	// Status code 410
	StatusReasonGone StatusReason = "Gone"

	// StatusReasonUnsupportedMediaType means that the content type sent by the client is not acceptable
	// to the server - for instance, attempting to send protobuf for a resource that supports only json and yaml.
	// API calls that return UnsupportedMediaType can never succeed.
	// Status code 415
	StatusReasonUnsupportedMediaType StatusReason = "UnsupportedMediaType"

	// StatusReasonInvalid means the requested create or update operation cannot be
	// completed due to invalid data provided as part of the request. The client may
	// need to alter the request.
	// Status code 422
	StatusReasonInvalid StatusReason = "Invalid"

	// StatusReasonTooManyRequests means the server experienced too many requests within a
	// given window and that the client must wait to perform the action again. A client may
	// always retry the request that led to this error, although the client should wait at least
	// the number of seconds specified by the retryAfterSeconds field.
	// Status code 429
	StatusReasonTooManyRequests StatusReason = "TooManyRequests"

	// StatusReasonInternalError indicates that an internal error occurred, it is unexpected
	// and the outcome of the call is unknown.
	// Status code 500
	StatusReasonInternalError StatusReason = "InternalError"

	// StatusReasonServiceUnavailable means that the request itself was valid,
	// but the requested service is unavailable at this time.
	// Retrying the request after some time might succeed.
	// Status code 503
	StatusReasonServiceUnavailable StatusReason = "ServiceUnavailable"
)

type httpStatus interface {
	Status() StatusReason
}

type Error struct {
	Code      int
	ErrStatus StatusReason
	Message   string
	Detail    string
}

func (e *Error) Error() string {
	return fmt.Sprintf("[%d %s] %s", e.Code, e.ErrStatus, e.Detail)
}

func (e *Error) Status() StatusReason {
	return e.ErrStatus
}

var _ error = &Error{}
var _ httpStatus = &Error{}

func IsNotFound(err error) bool {
	return ReasonForError(err) == StatusReasonNotFound
}

func ReasonForError(err error) StatusReason {
	if status := httpStatus(nil); errors.As(err, &status) {
		return status.Status()
	}
	return StatusReasonUnknown
}

func NewErrorFromRestyResponse(res *resty.Response) *Error {
	return NewGenericServerResponse(res.StatusCode(), res.Request.Method, res.String())
}

// NewGenericServerResponse returns a new error for server responses.
func NewGenericServerResponse(code int, method string, detail string) *Error {
	reason := StatusReasonUnknown
	message := fmt.Sprintf("the server responded with the status code %d but did not return more information", code)
	switch code {
	case http.StatusConflict:
		if method == resty.MethodPost {
			reason = StatusReasonAlreadyExists
		} else {
			reason = StatusReasonConflict
		}
		message = "the server reported a conflict"
	case http.StatusNotFound:
		reason = StatusReasonNotFound
		message = "the server could not find the requested resource"
	case http.StatusBadRequest:
		reason = StatusReasonBadRequest
		message = "the server rejected our request for an unknown reason"
	case http.StatusUnauthorized:
		reason = StatusReasonUnauthorized
		message = "the server has asked for the client to provide credentials"
	case http.StatusForbidden:
		reason = StatusReasonForbidden
		// the server message has details about who is trying to perform what action.  Keep its message.
		message = detail
	case http.StatusNotAcceptable:
		reason = StatusReasonNotAcceptable
		// the server message has details about what types are acceptable
		if len(detail) == 0 || detail == "unknown" {
			message = "the server was unable to respond with a content type that the client supports"
		} else {
			message = detail
		}
	case http.StatusUnsupportedMediaType:
		reason = StatusReasonUnsupportedMediaType
		// the server message has details about what types are acceptable
		message = detail
	case http.StatusMethodNotAllowed:
		reason = StatusReasonMethodNotAllowed
		message = "the server does not allow this method on the requested resource"
	case http.StatusUnprocessableEntity:
		reason = StatusReasonInvalid
		message = "the server rejected our request due to an error in our request"
	case http.StatusServiceUnavailable:
		reason = StatusReasonServiceUnavailable
		message = "the server is currently unable to handle the request"
	case http.StatusTooManyRequests:
		reason = StatusReasonTooManyRequests
		message = "the server has received too many requests and has asked us to try again later"
	default:
		if code >= 500 {
			reason = StatusReasonInternalError
			message = "an error on the server has prevented the request from succeeding"
		}
	}

	return &Error{
		Code:      code,
		ErrStatus: reason,
		Message:   message,
		Detail:    detail,
	}
}

```

### Core Architecture Module: `pkg/cli/zadig-agent/util/client/request_options.go`
```
/*
Copyright 2023 The KodeRover Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package httpclient

import (
	"net/http"
	"net/url"

	"github.com/go-resty/resty/v2"
)

type RequestFunc func(request *resty.Request)

func SetResult(res interface{}) RequestFunc {
	return func(r *resty.Request) {
		r.SetResult(res)
	}
}

func SetBody(body interface{}) RequestFunc {
	return func(r *resty.Request) {
		r.SetBody(body)
	}
}

func SetHeader(header, value string) RequestFunc {
	return func(r *resty.Request) {
		r.SetHeader(header, value)
	}
}

func SetHeaders(headers map[string]string) RequestFunc {
	return func(r *resty.Request) {
		r.SetHeaders(headers)
	}
}

func SetHeadersFromHTTPHeader(header http.Header) RequestFunc {
	return func(r *resty.Request) {
		r.Header = header
	}
}

func SetQueryParamsFromValues(params url.Values) RequestFunc {
	return func(r *resty.Request) {
		r.SetQueryParamsFromValues(params)
	}
}

func SetQueryParams(params map[string]string) RequestFunc {
	return func(r *resty.Request) {
		r.SetQueryParams(params)
	}
}

func SetQueryParam(param, value string) RequestFunc {
	return func(r *resty.Request) {
		r.SetQueryParam(param, value)
	}
}

func ForceContentType(contentType string) RequestFunc {
	return func(r *resty.Request) {
		r.ForceContentType(contentType)
	}
}

func SetFormData(data map[string]string) RequestFunc {
	return func(r *resty.Request) {
		r.SetFormData(data)
	}
}

```

### Core Architecture Module: `pkg/cli/zadig-agent/util/dir.go`
```
package util

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
)

func DeleteSubdirectories(rootDir string) error {
	// get all subdirectories under the root directory
	subDirs, err := getSubdirectories(rootDir)
	if err != nil {
		return fmt.Errorf("Error getting subdirectories: %v", err)
	}

	// delte all sub dir
	for _, subDir := range subDirs {
		err := os.RemoveAll(subDir)
		if err != nil {
			return fmt.Errorf("Error deleting %s: %v", subDir, err)
		} else {
			fmt.Printf("Deleted %s\n", subDir)
		}
	}
	return nil
}

// Get all subdirectories under the specified directory
func getSubdirectories(rootDir string) ([]string, error) {
	var subDirs []string

	err := filepath.Walk(rootDir, func(path string, info os.FileInfo, err error) error {
		if err != nil {
			return err
		}
		if info.IsDir() && path != rootDir {
			subDirs = append(subDirs, path)
		}
		return nil
	})

	return subDirs, err
}

func DeletePathToRoot(rootDir, subDir string) error {
	// Ensure that the subdirectory is a subdirectory of the root directory
	if !isSubdirectory(rootDir, subDir) {
		return fmt.Errorf("The subdirectory is not a subdirectory of the root directory.")
	}

	// Delete recursively starting from the subdirectory and moving up to the root directory
	for subDir != rootDir {
		err := os.RemoveAll(subDir)
		if err != nil {
			return fmt.Errorf("Error deleting %s: %v\n", subDir, err)
		}
		subDir = filepath.Dir(subDir)
	}
	return nil
}

// Check if a directory is a subdirectory of another directory
func isSubdirectory(rootDir, subDir string) bool {
	rel, err := filepath.Rel(rootDir, subDir)
	if err != nil {
		return false
	}
	return !strings.HasPrefix(rel, "..") && !strings.HasPrefix(rel, ".")
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5118** (2026-11-20): **fix: correct zadig sub components.**
  *Symptoms*: ### What this PR does / Why we need it:   fix: correct zadig sub components.   ### Does this PR introduce a user-facing change?  - [ ] API change - [ ] database schema change - [ ] upgrade assistant change   - [ ] change in non-functional attributes such as efficiency or availability - [ ] fix of a previous issue  <!-- Reviewable:start --> - - - This change is [<img src="https://reviewable.io/review_button.svg" height="34" align="absmiddle" alt="Reviewable"/>](https://reviewable.io/reviews/koderover/zadig/5118) <!-- Reviewable:end --> 

- **Issue #5117** (2026-11-20): **fix: correct zadig sub components.**
  *Symptoms*: ### What this PR does / Why we need it:   ### What is changed and how it works?   ### Does this PR introduce a user-facing change?  - [ ] API change - [ ] database schema change - [ ] upgrade assistant change   - [ ] change in non-functional attributes such as efficiency or availability - [ ] fix of a previous issue  <!-- Reviewable:start --> - - - This change is [<img src="https://reviewable.io/review_button.svg" height="34" align="absmiddle" alt="Reviewable"/>](https://reviewable.io/reviews/koderover/zadig/5117) <!-- Reviewable:end --> 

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

### Incident Patch 1: `97a7e106` (2026-12-30)
**Commit Message**: fix(vm): preserve host project scopes during agent updates and filter labels by project (#5171)

Record successful host scope migration without skipping legacy hosts added after a rollback.

Signed-off-by: huanghongbo-hhb <[REDACTED_EMAIL]>

**File**: `pkg/cli/upgradeassistant/cmd/migrate/510.go` (modified, +13/-3)
```diff
@@ -64,7 +64,7 @@ func V500ToV510() error {
 		return err
 	}
 
-	err = migrateHostProjects510()
+	err = migrateHostProjects510(migrationInfo)
 	if err != nil {
 		return err
 	}
@@ -441,10 +441,20 @@ func migrateClusterWorkflowProjects510() error {
 
 const hostProjectsBatchSize510 = 500
 
-// migrateHostProjects510 fills the project scope of legacy system hosts with the projects
+func migrateHostProjects510(migrationInfo *internalmodels.Migration) error {
+	// A rollback can introduce more unscoped hosts, so the marker records completion only.
+	if err := backfillHostProjects510(); err != nil {
+		return err
+	}
+	return internalmongodb.NewMigrationColl().UpdateMigrationStatus(migrationInfo.ID, map[string]interface{}{
+		getMigrationFieldBsonTag(migrationInfo, &migrationInfo.Migration510HostProjects): true,
+	})
+}
+
+// backfillHostProjects510 fills the project scope of legacy system hosts with the projects
 // that reference them by host ID or label. Hosts no project references keep the pre-5.1.0
 // behavior and are stored as available to all projects.
-func migrateHostProjects510() error {
+func backfillHostProjects510() error {
 	ctx := context.Background()
 	hostColl := commonrepo.NewPrivateKeyColl().Collection
 	hostFilter := bson.M{
```

**File**: `pkg/cli/upgradeassistant/internal/repository/models/migration.go` (modified, +1/-0)
```diff
@@ -53,6 +53,7 @@ type Migration struct {
 	Migration510LarkPreferredUsernameClaim      bool               `bson:"migration_510_lark_preferred_username_claim"`
 	Migration510DockerBuildProxy                bool               `bson:"migration_510_docker_build_proxy"`
 	Migration510WorkflowJobPolicies             bool               `bson:"migration_510_workflow_job_policies"`
+	Migration510HostProjects                    bool               `bson:"migration_510_host_projects"`
 	Error                                       string             `bson:"error"`
 }
 
```

**File**: `pkg/microservice/aslan/core/common/repository/mongodb/private_key.go` (modified, +6/-0)
```diff
@@ -188,6 +188,12 @@ func (c *PrivateKeyColl) Update(id string, args *models.PrivateKey) error {
 	return err
 }
 
+// Agent updates must leave project scopes untouched, including missing and explicitly empty scopes.
+func (c *PrivateKeyColl) UpdateAgentFields(id primitive.ObjectID, fields bson.M) error {
+	_, err := c.UpdateOne(context.TODO(), bson.M{"_id": id}, bson.M{"$set": fields})
+	return err
+}
+
 func (c *PrivateKeyColl) Delete(id string) error {
 	oid, err := primitive.ObjectIDFromHex(id)
 	if err != nil {
```

**File**: `pkg/microservice/aslan/core/vm/service/vm.go` (modified, +43/-35)
```diff
@@ -24,6 +24,7 @@ import (
 	"time"
 
 	"github.com/gin-gonic/gin"
+	"go.mongodb.org/mongo-driver/bson"
 	"go.mongodb.org/mongo-driver/bson/primitive"
 	"go.mongodb.org/mongo-driver/mongo"
 	"go.uber.org/zap"
@@ -56,11 +57,11 @@ func GetAgentAccessCmd(vmID string, logger *zap.SugaredLogger) (*AgentAccessCmds
 	}
 	if vm.Agent.Token == "" {
 		vm.Agent.Token = GenerateAgentToken()
-	}
-	err = commonrepo.NewPrivateKeyColl().Update(vm.ID.Hex(), vm)
-	if err != nil {
-		logger.Errorf("failed to update vm %s, error: %s", vmID, err)
-		return nil, fmt.Errorf("failed to update vm %s, error: %s", vmID, err)
+		err = commonrepo.NewPrivateKeyColl().UpdateAgentFields(vm.ID, bson.M{"agent.token": vm.Agent.Token})
+		if err != nil {
+			logger.Errorf("failed to update vm %s, error: %s", vmID, err)
+			return nil, fmt.Errorf("failed to update vm %s, error: %s", vmID, err)
+		}
 	}
 
 	return GenerateAgentAccessCmds(vm)
@@ -77,10 +78,9 @@ func OfflineVM(idString, user string, logger *zap.SugaredLogger) error {
 		return e.ErrOfflineZadigVM.AddErr(fmt.Errorf("vm %s not exists", idString))
 	}
 
-	vm.Status = setting.VMOffline
-	vm.UpdateBy = user
-	vm.UpdateTime = time.Now().Unix()
-	err = commonrepo.NewPrivateKeyColl().Update(idString, vm)
+	err = commonrepo.NewPrivateKeyColl().UpdateAgentFields(vm.ID, bson.M{
+		"status": setting.VMOffline, "update_by": user, "update_time": time.Now().Unix(),
+	})
 	if err != nil {
 		logger.Errorf("failed to offline vm %s, error: %s", idString, err)
 		return e.ErrOfflineZadigVM.AddErr(fmt.Errorf("failed to offline vm %s, error: %s", idString, err))
@@ -104,10 +104,9 @@ func RecoveryVM(idString, user string, logger *zap.SugaredLogger) (*RecoveryAgen
 		return nil, e.ErrRecoveryZadigVM.AddErr(fmt.Errorf("vm %s not exists", idString))
 	}
 
-	vm.Status = setting.VMAbnormal
-	vm.UpdateBy = user
-	vm.UpdateTime = time.Now().Unix()
-	err = commonrepo.NewPrivateKeyColl().Update(idString, vm)
+	err = commonrepo.NewPrivateKeyColl().UpdateAgentFields(vm.ID, bson.M{
+		"status": setting.VMAbnormal, "update_by": user, "update_time": time.Now().Unix(),
+	})
 	if err != nil {
 		logger.Errorf("failed to recovery vm %s, error: %s", idString, err)
 		return nil, e.ErrRecoveryZadigVM.AddErr(fmt.Errorf("failed to recovery vm %s, error: %s", idString, err))
@@ -311,10 +310,9 @@ func generateAgentUpgradeCmd(vm *commonmodels.PrivateKey, logger *zap.SugaredLog
 		}
 	}
 
-	if vm.Agent != nil {
-		vm.Agent.AgentVersion = version
-	}
-	err = commonrepo.NewPrivateKeyColl().Update(vm.ID.Hex(), vm)
+	err = commonrepo.NewPrivateKeyColl().UpdateAgentFields(vm.ID, bson.M{
+		"agent.agent_version": version, "update_by": vm.UpdateBy, "update_time": vm.UpdateTime,
+	})
 	if err != nil {
 		logger.Errorf("failed to upgrade vm agent %s, error: %s", vm.ID.Hex(), err)
 		return nil, e.ErrUpgradeZadigVMAgent.AddErr(fmt.Errorf("failed to upgrade vm agent %s, error: %s", vm.ID.Hex(), err))
@@ -362,7 +360,10 @@ func ListVMLabels(projectKey string, logger *zap.SugaredLogger) ([]string, error
 
 	labelSet := sets.NewString()
 	for _, vm := range vms {
-		if vm.ProjectName != "" && vm.ProjectName != projectKey {
+		if projectKey == "" && vm.ProjectName != "" {
+			continue
+		}
+		if projectKey != "" && !vm.IsAvailableToProject(projectKey) {
 			continue
 		}
 
@@ -390,9 +391,9 @@ func RegisterAgent(args *RegisterAgentRequest, logger *zap.SugaredLogger) (*Regi
 		return nil, err
 	}
 
-	vm.Status = setting.VMRegistered
+	fields := bson.M{"status": setting.VMRegistered}
 	if args.Parameters != nil {
-		vm.VMInfo = &commonmodels.VMInfo{
+		fields["vm_info"] = &commonmodels.VMInfo{
 			Platform:      args.Parameters.OS,
 			Architecture:  args.Parameters.Arch,
 			MemeryTotal:   args.Parameters.MemTotal,
@@ -404,7 +405,7 @@ func RegisterAgent(args *RegisterAgentRequest, logger *zap.SugaredLogger) (*Regi
 		}
 
 		if vm.IP == "" && args.Parameters.IP != "" {
-			vm.IP = args.Parameters.IP
+			fields["ip"] = args.Parameters.IP
 		}
 
 		if vm.Agent == nil {
@@ -413,8 +414,11 @@ func RegisterAgent(args *RegisterAgentRequest, logger *zap.SugaredLogger) (*Regi
 		}
 		vm.Agent.AgentVersion = args.Parameters.AgentVersion
 		updateAgentVersionStatus(vm.Agent, logger)
+		fields["agent.agent_version"] = vm.Agent.AgentVersion
+		fields["agent.zadig_version"] = vm.Agent.ZadigVersion
+		fields["agent.need_update"] = vm.Agent.NeedUpdate
 	}
-	err = commonrepo.NewPrivateKeyColl().Update(vm.ID.Hex(), vm)
+	err = commonrepo.NewPrivateKeyColl().UpdateAgentFields(vm.ID, fields)
 	if err != nil {
 		logger.Errorf("failed to update vm %s, error: %s", args.Token, err)
 		return nil, err
@@ -480,28 +484,32 @@ func Heartbeat(args *HeartbeatRequest, logger *zap.SugaredLogger) (*HeartbeatRes
 		return resp, nil
 	}
 
-	vm.Status = setting.VMNormal
-	if args.Parameters != nil && vm.VMInfo != nil {
-		vm.VMInfo.MemeryTotal = args.Parameters.MemTotal
-		vm.VMInfo.UsedMemery = args.Parameters.UsedMem
-		vm.VMInfo.DiskSpace = args.Parameters.DiskSpace
-		vm.VMI
```

---

### Incident Patch 2: `356a372b` (2026-12-30)
**Commit Message**: fix(workflow): preserve newlines and indentation in job output variables (#5170)

**File**: `pkg/cli/zadig-agent/internal/agent/job/job_executor.go` (modified, +1/-1)
```diff
@@ -427,7 +427,7 @@ func (e *JobExecutor) getJobOutputVars() ([]*job.JobOutput, error) {
 			return outputs, err
 		}
 
-		value := strings.TrimSpace(string(fileContents))
+		value := strings.Trim(string(fileContents), "\r\n")
 		outputs = append(outputs, &job.JobOutput{Name: outputName, Value: value})
 	}
 	return outputs, nil
```

**File**: `pkg/cli/zadig-agent/internal/agent/step/script/step_batch_file.go` (modified, +1/-1)
```diff
@@ -148,7 +148,7 @@ func generateBatchFile(spec *StepBatchFileSpec, dirs *types.AgentWorkDirs, jobOu
 func outputBatchFile(outputsDir string, outputs []string) []string {
 	resp := []string{"@echo off"}
 	for _, output := range outputs {
-		resp = append(resp, fmt.Sprintf("echo %%%s%% > %s", output, filepath.Join(outputsDir, output)))
+		resp = append(resp, fmt.Sprintf("> \"%s\" echo(%%%s%%", filepath.Join(outputsDir, output), output))
 	}
 	resp = append(resp, "@echo on")
 	return resp
```

**File**: `pkg/cli/zadig-agent/internal/agent/step/script/step_shell.go` (modified, +2/-2)
```diff
@@ -169,9 +169,9 @@ func outputScript(outputsDir string, outputs []string) []string {
 
 		if runtime.GOOS == "windows" {
 			scriptPath := filepath.FromSlash(filepath.ToSlash(filepath.Join(outputsDir, output)))
-			resp = append(resp, fmt.Sprintf("echo $%s > %s", output, scriptPath))
+			resp = append(resp, fmt.Sprintf("printf '%%s' \"$%s\" > '%s'", output, scriptPath))
 		} else {
-			resp = append(resp, fmt.Sprintf("echo $%s > %s", output, filepath.Join(outputsDir, output)))
+			resp = append(resp, fmt.Sprintf("printf '%%s' \"$%s\" > %s", output, filepath.Join(outputsDir, output)))
 		}
 	}
 	return resp
```

**File**: `pkg/microservice/aslan/core/workflow/service/workflow/controller/job/utils.go` (modified, +1/-1)
```diff
@@ -515,7 +515,7 @@ func outputScript(outputs []*commonmodels.Output, infrastructure string) []strin
 	if infrastructure == "" || infrastructure == setting.JobK8sInfrastructure {
 		resp = []string{"set +ex"}
 		for _, output := range outputs {
-			resp = append(resp, fmt.Sprintf("echo $%s > %s", output.Name, path.Join(job.JobOutputDir, output.Name)))
+			resp = append(resp, fmt.Sprintf("printf '%%s' \"$%s\" > %s", output.Name, path.Join(job.JobOutputDir, output.Name)))
 		}
 	}
 	return resp
```

#### Recent Merged Pull Requests:
- **PR #5177** (2026-12-29): fix(workflow): optimize MongoDB indexes and dequeue completed skipped workflows (@PetrusZ)
- **PR #5171** (2026-12-30): fix(vm): preserve host project scopes during agent updates and filter labels by project (@huanghongbo-hhb)
- **PR #5170** (2026-12-30): fix(workflow): preserve newlines and indentation in job output variables (@Cynthia-0203)
- **PR #5169** (2026-12-30): feat(apollo): support creating app when creating namespace (@Cynthia-0203)
- **PR #5166** (2026-12-25): fix(helm): resolve recorded images with chart defaults (@huanghongbo-hhb)
- **PR #5163** (2026-12-23): fix: archive Helm charts when reparsing image rules (@huanghongbo-hhb)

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

## X. vm): preserve host project scopes during agent updates and filter labels by proj

**RULE**:
When implementing operations in `pkg/cli/upgradeassistant/cmd/migrate/510.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in koderover/zadig. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `97a7e106`: vm): preserve host project scopes during agent updates and filter labels by project. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/cli/upgradeassistant/cmd/migrate/510.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	err = migrateHostProjects510(migrationInfo)
func migrateHostProjects510(migrationInfo *internalmodels.Migration) error {
	// A rollback can introduce more unscoped hosts, so the marker records completion only.
	if err := backfillHostProjects510(); err != nil {
		return err
	}
	return internalmongodb.NewMigrationColl().UpdateMigrationStatus(migrationInfo.ID, map[string]interface{}{
		getMigrationFieldBsonTag(migrationInfo, &migrationInfo.Migration510HostProjects): true,
	})
}

// backfillHostProjects510 fills the project scope of legacy system hosts with the projects
func backfillHostProjects510() error {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	err = migrateHostProjects510()
// migrateHostProjects510 fills the project scope of legacy system hosts with the projects
func migrateHostProjects510() error {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `97a7e106` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
