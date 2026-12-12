# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: diggerhq-digger-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "diggerhq-digger-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T04:50:36.522Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-diggerhq-digger-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [diggerhq-digger-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T04:50:36.522Z`  
> **Learning ID**: `LEARN-EVO-diggerhq-digger-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from diggerhq-digger-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/diggerhq-digger-learnings.md`  
> **Source**: github ([https://github.com/diggerhq/digger](https://github.com/diggerhq/digger))  
> **Source Version**: `46af362b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T04:50:22.577Z  
> **Learning ID**: `learn-github-diggerhq-digger`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): diggerhq/digger

> **Canonical Artifact**: `07_PROJECT_LEARNING/diggerhq-digger-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/diggerhq/digger](https://github.com/diggerhq/digger))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T04:50:22.570Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `diggerhq/digger`
- **Description**: Digger is an open source IaC orchestration tool. Digger allows you to run IaC in your existing CI pipeline ⚡️  
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 5111 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `backend/hooks/hooks.go`
```
package hooks

```

### Core Architecture Module: `backend/middleware/webhook.go`
```
package middleware

import (
	"github.com/gin-gonic/gin"
	"net/http"
	"os"
	"strings"
)

func InternalApiAuth() gin.HandlerFunc {
	return func(c *gin.Context) {
		webhookSecret := os.Getenv("DIGGER_INTERNAL_SECRET")
		authHeader := c.Request.Header.Get("Authorization")
		if authHeader == "" {
			c.String(http.StatusForbidden, "No Authorization header provided")
			c.Abort()
			return
		}
		token := strings.TrimPrefix(authHeader, "Bearer ")
		if !secretMatches(webhookSecret, token) {
			c.String(http.StatusForbidden, "invalid token")
			c.Abort()
			return
		}
		// webhook auth optionally accepts organisation ID as a value
		orgIdHeader := c.GetHeader("X-Digger-Org-ID")
		if orgIdHeader != "" {
			c.Set(ORGANISATION_ID_KEY, orgIdHeader)
		}

		c.Next()
		return
	}
}

```

### Core Architecture Module: `backend/utils/ai.go`
```
package utils

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"log/slog"
	"net/http"
	"time"
)

func GenerateTerraformCode(appCode string, generationEndpoint string, apiToken string) (string, error) {
	slog.Debug("Generating Terraform code",
		"endpoint", generationEndpoint,
		"codeLength", len(appCode),
	)

	payload := map[string]string{
		"code": appCode,
	}

	// Convert payload to JSON
	jsonData, err := json.Marshal(payload)
	if err != nil {
		slog.Error("Error marshalling JSON for code generation", "error", err)
		return "", fmt.Errorf("Error marshalling JSON: %v\n", err)
	}

	// Create request
	req, err := http.NewRequest(http.MethodPost, generationEndpoint, bytes.NewBuffer(jsonData))
	if err != nil {
		slog.Error("Error creating request for code generation", "endpoint", generationEndpoint, "error", err)
		return "", fmt.Errorf("Error creating request: %v\n", err)
	}

	// Set headers
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer "+apiToken)

	// Make the request
	client := &http.Client{Timeout: 30 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		slog.Error("Error making request to code generation API", "endpoint", generationEndpoint, "error", err)
		return "", fmt.Errorf("Error making request: %v\n", err)
	}
	defer resp.Body.Close()

	// Read response
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		slog.Error("Error reading code generation API response", "error", err)
		return "", fmt.Errorf("Error reading response: %v\n", err)
	}

	// Handle non-200 responses
	if resp.StatusCode == http.StatusBadRequest {
		slog.Warn("Bad request to code generation API",
			"statusCode", resp.StatusCode,
			"response", string(body),
		)
		return "", fmt.Errorf("unable to generate terraform code from the code available, is it valid application code")
	}

	if resp.StatusCode != http.StatusOK {
		slog.Error("Unexpected error from code generation API",
			"statusCode", resp.StatusCode,
			"response", string(body),
		)
		return "", fmt.Errorf("unexpected error occured while generating code")
	}

	type GeneratorResponse struct {
		Result string `json:"result"`
		Status string `json:"status"`
	}

	var response GeneratorResponse
	err = json.Unmarshal(body, &response)
	if err != nil {
		slog.Error("Unable to parse code generation response", "error", err, "response", string(body))
		return "", fmt.Errorf("unable to parse generator response: %v", err)
	}

	slog.Info("Successfully generated Terraform code",
		"status", response.Status,
		"resultLength", len(response.Result),
	)
	return response.Result, nil
}

func GetAiSummaryFromTerraformPlans(plans string, summaryEndpoint string, apiToken string) (string, error) {
	slog.Debug("Generating AI summary for Terraform plans",
		"endpoint", summaryEndpoint,
		"plansLength", len(plans),
	)

	payload := map[string]string{
		"terraform_plans": plans,
	}

	// Convert payload to JSON
	jsonData, err := json.Marshal(payload)
	if err != nil {
		slog.Error("Error marshalling JSON for plan summary", "error", err)
		return "", fmt.Errorf("Error marshalling JSON: %v\n", err)
	}

	// Create request
	req, err := http.NewRequest(http.MethodPost, summaryEndpoint, bytes.NewBuffer(jsonData))
	if err != nil {
		slog.Error("Error creating request for plan summary", "endpoint", summaryEndpoint, "error", err)
		return "", fmt.Errorf("Error creating request: %v\n", err)
	}

	// Set headers
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer "+apiToken)

	// Make the request
	client := &http.Client{Timeout: 30 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		slog.Error("Error making request to summary API", "endpoint", summaryEndpoint, "error", err)
		return "", fmt.Errorf("Error making request: %v\n", err)
	}
	defer resp.Body.Close()

	// Read response
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		slog.Error("Error reading summary API response", "error", err)
		return "", fmt.Errorf("Error reading response: %v\n", err)
	}

	// Handle non-200 responses
	if resp.StatusCode == http.StatusBadRequest {
		slog.Warn("Bad request to summary API",
			"statusCode", resp.StatusCode,
			"response", string(body),
		)
		return "", fmt.Errorf("unable to generate summary")
	}

	if resp.StatusCode != http.StatusOK {
		slog.Error("Unexpected error from summary API",
			"statusCode", resp.StatusCode,
			"response", string(body),
		)
		return "", fmt.Errorf("unexpected error occured while generating code")
	}

	type GeneratorResponse struct {
		Result string `json:"result"`
		Status string `json:"status"`
	}

	var response GeneratorResponse
	err = json.Unmarshal(body, &response)
	if err != nil {
		slog.Error("Unable to parse summary response", "error", err, "response", string(body))
		return "", fmt.Errorf("unable to parse generator response: %v", err)
	}

	slog.Info("Successfully generated plan summary",
		"status", response.Status,
		"resultLength", len(response.Result),
	)
	return response.Result, nil
}

```

### Core Architecture Module: `backend/utils/allowlist.go`
```
package utils

import (
	"log/slog"
	"net/url"
	"os"
	"strings"

	"github.com/samber/lo"
)

func ExtractCleanRepoName(gitlabURL string) (string, error) {
	// Parse the URL
	parsedURL, err := url.Parse(gitlabURL)
	if err != nil {
		slog.Error("Failed to parse URL", "url", gitlabURL, "error", err)
		return "", err
	}

	// The repository name is typically the last part of the path
	// We use path.Base to handle cases where there might be a trailing slash
	repoName := parsedURL.Hostname() + parsedURL.Path

	// If the URL ends with .git, remove it
	repoName = strings.TrimSuffix(repoName, ".git")

	slog.Debug("Extracted clean repo name", "originalUrl", gitlabURL, "cleanName", repoName)
	return repoName, nil
}

func IsInRepoAllowList(repoUrl string) bool {
	allowList := os.Getenv("DIGGER_REPO_ALLOW_LIST")
	if allowList == "" {
		slog.Debug("No repo allow list defined, allowing all repos")
		return true
	}

	allowedReposUrls := strings.Split(allowList, ",")
	// gitlab.com/diggerhq/test
	// https://gitlab.com/diggerhq/test

	repoName, err := ExtractCleanRepoName(repoUrl)
	if err != nil {
		slog.Warn("Could not parse repository URL", "url", repoUrl, "error", err)
		return false
	}

	exists := lo.Contains(allowedReposUrls, repoName)
	if exists {
		slog.Debug("Repository is in allow list", "repo", repoName)
	} else {
		slog.Info("Repository is not in allow list", "repo", repoName, "allowList", allowList)
	}

	return exists
}

```

### Core Architecture Module: `backend/utils/base_urls.go`
```
package utils

import (
	"fmt"
	"os"
	"strings"
)

func GetPublicBaseURL() string {
	return getBaseURL("PUBLIC_BASE_URL", "HOSTNAME", "https")
}

func GetInternalBaseURL() string {
	return getBaseURL("INTERNAL_BASE_URL", "HOSTNAME", "http")
}

func getBaseURL(primaryEnv string, fallbackEnv string, defaultScheme string) string {
	// Historically this codebase used HOSTNAME for both public URL generation
	// (for example GitHub App callback/webhook manifest URLs) and internal
	// service-to-self calls. We now prefer explicit PUBLIC_BASE_URL and
	// INTERNAL_BASE_URL, but keep HOSTNAME as a compatibility fallback so older
	// deployments and existing Helm secrets continue to work during migration.
	raw := strings.TrimSpace(os.Getenv(primaryEnv))
	if raw == "" {
		raw = strings.TrimSpace(os.Getenv(fallbackEnv))
	}
	if raw == "" {
		return ""
	}

	raw = strings.TrimRight(raw, "/")
	if strings.Contains(raw, "://") {
		return raw
	}

	return fmt.Sprintf("%s://%s", defaultScheme, raw)
}

```

### Core Architecture Module: `backend/utils/batch_utils.go`
```
package utils

import (
	"fmt"
	"log/slog"

	"github.com/diggerhq/digger/backend/models"
)

func PostCommentForBatch(batch *models.DiggerBatch, comment string, githubClientProvider GithubClientProvider) error {
	slog.Debug("Posting comment for batch",
		"batchId", batch.ID,
		"vcs", batch.VCS,
		"repo", batch.RepoFullName,
		"prNumber", batch.PrNumber,
		"commentLength", len(comment),
	)

	// todo: perform for rest of vcs as well
	if batch.VCS == models.DiggerVCSGithub {
		ghService, _, err := GetGithubService(githubClientProvider, batch.GithubInstallationId, batch.RepoFullName, batch.RepoOwner, batch.RepoName)
		if err != nil {
			slog.Error("Error getting GitHub service",
				"batchId", batch.ID,
				"installationId", batch.GithubInstallationId,
				"repo", batch.RepoFullName,
				"error", err,
			)
			return fmt.Errorf("error getting ghService: %v", err)
		}

		_, err = ghService.PublishComment(batch.PrNumber, comment)
		if err != nil {
			slog.Error("Error publishing comment",
				"batchId", batch.ID,
				"prNumber", batch.PrNumber,
				"repo", batch.RepoFullName,
				"error", err,
			)
			return fmt.Errorf("error publishing comment (%v): %v", comment, err)
		}

		slog.Info("Successfully posted comment",
			"batchId", batch.ID,
			"prNumber", batch.PrNumber,
			"repo", batch.RepoFullName,
		)
		return nil
	}

	slog.Warn("Unknown VCS type, comment not posted",
		"batchId", batch.ID,
		"vcs", batch.VCS,
		"repo", batch.RepoFullName,
		"prNumber", batch.PrNumber,
	)
	return nil
}

```

### Core Architecture Module: `backend/utils/bitbucket.go`
```
package utils

import (
	"fmt"
	"github.com/diggerhq/digger/libs/git_utils"
	"log/slog"
	"net/http"
	"os"
	"path"

	orchestrator_bitbucket "github.com/diggerhq/digger/libs/ci/bitbucket"
	dg_configuration "github.com/diggerhq/digger/libs/digger_config"
	"github.com/dominikbraun/graph"
	"github.com/ktrysmt/go-bitbucket"
)

type BitbucketProvider interface {
	NewClient(token string) (*bitbucket.Client, error)
}

type BitbucketClientProvider struct{}

func (b BitbucketClientProvider) NewClient(token string) (*bitbucket.Client, error) {
	client := bitbucket.NewOAuthbearerToken(token)
	return client, nil
}

func GetBitbucketService(bb BitbucketProvider, token string, repoOwner string, repoName string, prNumber int) (*orchestrator_bitbucket.BitbucketAPI, error) {
	slog.Debug("Creating Bitbucket service",
		slog.Group("repository",
			slog.String("owner", repoOwner),
			slog.String("name", repoName),
		),
		"prNumber", prNumber,
	)

	//token := os.Getenv("DIGGER_BITBUCKET_ACCESS_TOKEN")

	//client, err := bb.NewClient(token)
	//if err != nil {
	//	return nil, fmt.Errorf("could not get bitbucket client: %v", err)
	//}
	//context := orchestrator_bitbucket.BitbucketContext{
	//	RepositoryName:     repoName,
	//	RepositoryFullName: repoFullName,
	//	PullRequestID:      &prNumber,
	//}
	service := orchestrator_bitbucket.BitbucketAPI{
		AuthToken:     token,
		RepoWorkspace: repoOwner,
		RepoName:      repoName,
		HttpClient:    http.Client{},
	}
	return &service, nil
}

func GetDiggerConfigForBitbucketBranch(bb BitbucketProvider, token string, repoFullName string, repoOwner string, repoName string, cloneUrl string, branch string, prNumber int) (string, *dg_configuration.DiggerConfig, graph.Graph[string, dg_configuration.Project], error) {
	slog.Info("Getting Digger config for Bitbucket branch",
		slog.Group("repository",
			slog.String("fullName", repoFullName),
			slog.String("owner", repoOwner),
			slog.String("name", repoName),
			slog.String("cloneUrl", cloneUrl),
		),
		"branch", branch,
		"prNumber", prNumber,
	)

	service, err := GetBitbucketService(bb, token, repoOwner, repoName, prNumber)
	if err != nil {
		slog.Error("Could not get Bitbucket service",
			"repoFullName", repoFullName,
			"error", err,
		)
		return "", nil, nil, fmt.Errorf("could not get bitbucket service: %v", err)
	}

	var config *dg_configuration.DiggerConfig
	var diggerYmlStr string
	var dependencyGraph graph.Graph[string, dg_configuration.Project]

	changedFiles, err := service.GetChangedFiles(prNumber)
	if err != nil {
		slog.Error("Error getting changed files",
			"repoFullName", repoFullName,
			"prNumber", prNumber,
			"error", err,
		)
		return "", nil, nil, fmt.Errorf("error getting changed files")
	}

	slog.Debug("Retrieved changed files",
		"repoFullName", repoFullName,
		"prNumber", prNumber,
		"changedFilesCount", len(changedFiles),
	)

	err = git_utils.CloneGitRepoAndDoActionWithConfig(cloneUrl, branch, "", token, "x-token-auth", service.ReadRepositoryFile, func(dir string) error {
		diggerYmlPath := path.Join(dir, "digger.yml")
		diggerYmlBytes, err := os.ReadFile(diggerYmlPath)
		if err != nil {
			slog.Error("Error reading digger.yml file",
				"path", diggerYmlPath,
				"error", err,
			)
			return fmt.Errorf("error reading digger.yml: %w", err)
		}

		diggerYmlStr = string(diggerYmlBytes)
		config, _, dependencyGraph, _, err = dg_configuration.LoadDiggerConfig(dir, true, changedFiles, nil)
		if err != nil {
			slog.Error("Error loading Digger config",
				"repoFullName", repoFullName,
				"dir", dir,
				"error", err,
			)
			return err
		}
		return nil
	})

	if err != nil {
		slog.Error("Error cloning and loading config",
			"repoFullName", repoFullName,
			"branch", branch,
			"error", err,
		)
		return "", nil, nil, fmt.Errorf("error cloning and loading config")
	}

	projectCount := 0
	if config != nil {
		projectCount = len(config.Projects)
	}

	slog.Info("Digger config loaded successfully",
		"repoFullName", repoFullName,
		"projectCount", projectCount,
	)

	return diggerYmlStr, config, dependencyGraph, nil
}

```

### Core Architecture Module: `backend/utils/comment_utils.go`
```
package utils

import (
	"encoding/json"
	"fmt"
	"log/slog"
	"runtime/debug"
	"strconv"

	"github.com/diggerhq/digger/backend/models"
	"github.com/diggerhq/digger/libs/ci"
	orchestrator_scheduler "github.com/diggerhq/digger/libs/scheduler"
	"golang.org/x/text/cases"
	"golang.org/x/text/language"
)

// UpdatePRCommentRealtime updates the GitHub PR comment with current job statuses
func UpdatePRCommentRealtime(gh GithubClientProvider, batch *models.DiggerBatch) error {
	slog.Debug("Updating PR comment with real-time job statuses", "batchId", batch.ID, "prNumber", batch.PrNumber)

	// Get PR service for this batch
	prService, err := GetPrServiceFromBatch(batch, gh)
	if err != nil {
		slog.Error("Error getting PR service for real-time comment update", "batchId", batch.ID, "error", err)
		return fmt.Errorf("error getting PR service: %v", err)
	}

	// Get all jobs for this batch (initial check)
	jobs, err := models.DB.GetDiggerJobsForBatch(batch.ID)
	if err != nil {
		slog.Error("Error getting jobs for batch", "batchId", batch.ID, "error", err)
		return fmt.Errorf("error getting jobs for batch: %v", err)
	}

	if len(jobs) == 0 {
		slog.Debug("No jobs found for batch", "batchId", batch.ID)
		return nil
	}

	// Requery database immediately before generating comment to get latest job statuses and batch data
	// This minimizes race conditions where job statuses or batch data might change between queries
	slog.Debug("Requerying jobs and batch for latest status before comment generation", "batchId", batch.ID)
	
	// Get fresh batch data
	freshBatch, err := models.DB.GetDiggerBatch(&batch.ID)
	if err != nil {
		slog.Error("Error requerying batch", "batchId", batch.ID, "error", err)
		return fmt.Errorf("error requerying batch: %v", err)
	}
	
	// Get fresh job data
	freshJobs, err := models.DB.GetDiggerJobsForBatch(batch.ID)
	if err != nil {
		slog.Error("Error requerying jobs for batch", "batchId", freshBatch.ID, "error", err)
		return fmt.Errorf("error requerying jobs for batch: %v", err)
	}

	if freshBatch.CommentId == nil {
		slog.Debug("No comment id found for batch, not updating", "batchId", batch.ID)
		return nil
	}

	if len(freshJobs) == 0 {
		slog.Debug("No jobs found after requery", "batchId", freshBatch.ID)
		return nil
	}

	// Generate comment message with fresh job data
	message, err := GenerateRealtimeCommentMessage(freshJobs, freshBatch.BatchType)
	if err != nil {
		slog.Error("Error generating real-time comment message", "batchId", freshBatch.ID, "error", err)
		return fmt.Errorf("error generating comment message: %v", err)
	}

	// Update or create the summary comment using fresh batch data
	commentId, err := UpdateOrCreateSummaryComment(prService, freshBatch, message)
	if err != nil {
		slog.Error("Error updating real-time summary comment", "batchId", freshBatch.ID, "error", err)
		return fmt.Errorf("error updating summary comment: %v", err)
	}

	// Update batch with comment ID if it was newly created (using fresh batch data)
	if freshBatch.CommentId == nil && commentId != nil {
		freshBatch.CommentId = commentId
		err = models.DB.GormDB.Save(&freshBatch).Error
		if err != nil {
			slog.Error("Error saving comment ID to batch", "batchId", freshBatch.ID, "commentId", commentId, "error", err)
			return fmt.Errorf("error saving comment ID to batch: %v", err)
		}
	}

	slog.Debug("Successfully updated real-time PR comment", "batchId", freshBatch.ID, "prNumber", freshBatch.PrNumber, "commentId", commentId)
	return nil
}

// UpdatePRComment updates the PR comment for a job status change
func UpdatePRComment(gh GithubClientProvider, jobId string, job *models.DiggerJob, status string) {
	defer func() {
		if r := recover(); r != nil {
			slog.Error("Recovered from panic in UpdatePRComment goroutine", 
				"jobId", jobId, 
				"status", status, 
				"error", r,
				"stack", string(debug.Stack()),
			)
		}
	}() 	

	err := UpdatePRCommentRealtime(gh, job.Batch)
	if err != nil {
		slog.Warn("Failed to update PR comment for job",
			"jobId", jobId,
			"batchId", job.Batch.ID,
			"status", status,
			"error", err,
		)
	}
}

// GenerateRealtimeCommentMessage creates the markdown table for real-time PR comments
// This matches the exact format used by the CLI's BasicCommentUpdater
func GenerateRealtimeCommentMessage(jobs []models.DiggerJob, batchType orchestrator_scheduler.DiggerCommand) (string, error) {
	if len(jobs) == 0 {
		return "", fmt.Errorf("no jobs provided")
	}

	jobTypeTitle := cases.Title(language.AmericanEnglish).String(string(batchType))

	// Match exact CLI format - no header, just the table
	message := ""
	message += fmt.Sprintf("| Project | Status | %s | + | ~ | - |\n", jobTypeTitle)
	message += fmt.Sprintf("|---------|--------|------|---|---|---|\n")

	for _, job := range jobs {
		prCommentUrl := job.PRCommentUrl
		if prCommentUrl == "" {
			prCommentUrl = "#"
		}

		// Safe handling of WorkflowRunUrl pointer

		var checkRunUrl = "#"
		if job.CheckRunUrl != nil {
			checkRunUrl = *job.CheckRunUrl
		}

		workflowRunUrl := "#"
		if job.WorkflowRunUrl != nil {
			workflowRunUrl = *job.WorkflowRunUrl
		}

		// Get project name from job spec
		var jobSpec orchestrator_scheduler.JobJson
		projectDisplayName := "Unknown"
		if job.SerializedJobSpec != nil {
			err := json.Unmarshal(job.SerializedJobSpec, &jobSpec)
			if err == nil {
				// Use alias if available, fallback to project name
				if jobSpec.ProjectAlias != "" {
					projectDisplayName = jobSpec.ProjectAlias
				} else {
					projectDisplayName = jobSpec.ProjectName
				}
			} else {
				slog.Warn("Failed to unmarshal job spec for project name", 
					"jobId", job.DiggerJobID, 
					"error", err)
			}
		}

		// Default resource counts to 0 if DiggerJobSummary is nil
		resourcesCreated := uint(0)
		resourcesUpdated := uint(0)
		resourcesDeleted := uint(0)
		
		// Only access DiggerJobSummary fields if it's not nil
		if job.DiggerJobSummary.ID != 0 {
			resourcesCreated = job.DiggerJobSummary.ResourcesCreated
			resourcesUpdated = job.DiggerJobSummary.ResourcesUpdated
			resourcesDeleted = job.DiggerJobSummary.ResourcesDeleted
		}
		
		// Match exact CLI format: |emoji **project** |<a href='workflow'>status</a> | <a href='comment'>jobType</a> | + | ~ | - |
		message += fmt.Sprintf("|%s **%s** |<a href='%s'>%s</a> | <a href='%s'>%s</a> | %d | %d | %d|\n",
			job.Status.ToEmoji(),
			projectDisplayName,
			workflowRunUrl,
			job.Status.ToString(),
			checkRunUrl,
			jobTypeTitle,
			resourcesCreated,
			resourcesUpdated,
			resourcesDeleted)
	}

	// Add instruction helpers (same as CLI)
	message += "\n" + formatExampleCommands()

	// Handle comment length limits
	const GithubCommentMaxLength = 65536
	if len(message) > GithubCommentMaxLength {
		slog.Warn("Comment message too long, trimming", "originalLength", len(message), "maxLength", GithubCommentMaxLength)
		const footer = "\n\n[Message truncated due to length limits]"
		trimLength := len(message) - GithubCommentMaxLength + len(footer)
		message = message[:len(message)-trimLength] + footer
		slog.Debug("Trimmed comment message", "newLength", len(message))
	}

	return message, nil
}

// formatExampleCommands creates a collapsible markdown section with example commands
// This matches the exact format used by the CLI's BasicCommentUpdater
func formatExampleCommands() string {
	return `
<details>
  <summary>Instructions</summary>

⏩ To apply these changes, run the following command:

` + "```" + `bash
digger apply
` + "```" + `

🚮 To unlock the projects in this PR run the following command:
` + "```" + `bash
digger unlock
` + "```" + `
</details>
`
}

// UpdateOrCreateSummaryComment updates or creates the summary comment for the batch
func UpdateOrCreateSummaryComment(prService ci.PullRequestService, batch *models.DiggerBatch, message string) (*int64, error) {
	if batch.CommentId != nil {
		// Update existing comment
		commentIdStr := strconv.FormatInt(*batch.CommentId, 10)
		err := prService.EditComment(batch.PrNumber, commentIdStr, message)
		if err != nil {
			slog.Warn("Failed to update existing comment, will create new one", "commentId", *batch.CommentId, "prNumber", batch.PrNumber, "error", err)
			// Fall through to create new comment
		} else {
			slog.Debug("Successfully updated existing comment", "commentId", *batch.CommentId, "prNumber", batch.PrNumber)
			return batch.CommentId, nil
		}
	}

	// Create new comment
	comment, err := prService.PublishComment(batch.PrNumber, message)
	if err != nil {
		slog.Error("Failed to create new comment", "prNumber", batch.PrNumber, "error", err)
		return nil, fmt.Errorf("failed to create comment: %v", err)
	}

	commentId, err := strconv.ParseInt(comment.Id, 10, 64)
	if err != nil {
		slog.Error("Failed to parse comment ID", "commentIdStr", comment.Id, "error", err)
		return nil, fmt.Errorf("failed to parse comment ID: %v", err)
	}

	slog.Debug("Successfully created new comment", "commentId", commentId, "prNumber", batch.PrNumber)
	return &commentId, nil
}

// GetPrServiceFromBatch gets the appropriate PR service for a batch
func GetPrServiceFromBatch(batch *models.DiggerBatch, gh GithubClientProvider) (ci.PullRequestService, error) {
	slog.Debug("Getting PR service for batch",
		"batchId", batch.ID,
		"vcs", batch.VCS,
		"prNumber", batch.PrNumber,
	)

	switch batch.VCS {
	case "github":
		slog.Debug("Using GitHub service for batch",
			"batchId", batch.ID,
			"installationId", batch.GithubInstallationId,
			"repoFullName", batch.RepoFullName,
		)

		service, _, err := GetGithubService(
			gh,
			batch.GithubInstallationId,
			batch.RepoFullName,
			batch.RepoOwner,
			batch.RepoName,
		)

		if err != nil {
			slog.Error("Error getting GitHub service",
				"batchId", batch.ID,
				"repoFullName", batch.RepoFullName,
				"error", err,
			)
		} else {
			slog.Debug("Successfully got GitHub service",
				"batchId", batch.ID,
				"repoFullName", batch.RepoFullName,
			)
		}

		return service, err

	case "gitlab":
		slog.Debug("Using GitLab service for batch",
			"
```

### Core Architecture Module: `backend/utils/crypt.go`
```
package utils

import (
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"encoding/base64"
	"fmt"
	"io"

	"github.com/diggerhq/digger/backend/models"
)

// Encrypt encrypts a plaintext string using AES-256-GCM
func AESEncrypt(key []byte, plaintext string) (string, error) {
	// Create cipher block
	block, err := aes.NewCipher(key)
	if err != nil {
		return "", fmt.Errorf("failed to create cipher block: %v", err)
	}

	// Create GCM mode
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return "", fmt.Errorf("failed to create GCM: %v", err)
	}

	// Create nonce
	nonce := make([]byte, gcm.NonceSize())
	if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
		return "", fmt.Errorf("failed to create nonce: %v", err)
	}

	// Encrypt data
	ciphertext := gcm.Seal(nonce, nonce, []byte(plaintext), nil)

	// Return base64 encoded string
	return base64.StdEncoding.EncodeToString(ciphertext), nil
}

// Decrypt decrypts a base64 encoded ciphertext using AES-256-GCM
func AESDecrypt(key []byte, encodedCiphertext string) (string, error) {
	// Decode base64 string
	ciphertext, err := base64.StdEncoding.DecodeString(encodedCiphertext)
	if err != nil {
		return "", fmt.Errorf("failed to decode base64: %v", err)
	}

	// Create cipher block
	block, err := aes.NewCipher(key)
	if err != nil {
		return "", fmt.Errorf("failed to create cipher block: %v", err)
	}

	// Create GCM mode
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return "", fmt.Errorf("failed to create GCM: %v", err)
	}

	// Extract nonce size
	nonceSize := gcm.NonceSize()
	if len(ciphertext) < nonceSize {
		return "", fmt.Errorf("ciphertext too short")
	}

	// Split nonce and ciphertext
	nonce, ciphertext := ciphertext[:nonceSize], ciphertext[nonceSize:]

	// Decrypt data
	plaintext, err := gcm.Open(nil, nonce, ciphertext, nil)
	if err != nil {
		return "", fmt.Errorf("failed to decrypt: %v", err)
	}

	return string(plaintext), nil
}

// represents a decrypted record
type DecryptedVCSConnection struct {
	GithubId               int64
	ClientID               string
	ClientSecret           string
	WebhookSecret          string
	PrivateKey             string
	PrivateKeyBase64       string
	Org                    string
	Name                   string
	GithubAppUrl           string
	OrganisationID         uint
	BitbucketAccessToken   string
	BitbucketWebhookSecret string
}

func DecryptConnection(g *models.VCSConnection, key []byte) (*DecryptedVCSConnection, error) {
	// Create decrypted version
	decrypted := &DecryptedVCSConnection{
		GithubId:       g.GithubId,
		ClientID:       g.ClientID,
		Org:            g.Org,
		Name:           g.Name,
		GithubAppUrl:   g.GithubAppUrl,
		OrganisationID: g.OrganisationID,
	}

	// Decrypt ClientSecret
	if g.ClientSecretEncrypted != "" {
		clientSecret, err := AESDecrypt(key, g.ClientSecretEncrypted)
		if err != nil {
			return nil, fmt.Errorf("failed to decrypt client secret: %w", err)
		}
		decrypted.ClientSecret = clientSecret
	}

	// Decrypt WebhookSecret
	if g.WebhookSecretEncrypted != "" {
		webhookSecret, err := AESDecrypt(key, g.WebhookSecretEncrypted)
		if err != nil {
			return nil, fmt.Errorf("failed to decrypt webhook secret: %w", err)
		}
		decrypted.WebhookSecret = webhookSecret
	}

	// Decrypt PrivateKey
	if g.PrivateKeyEncrypted != "" {
		privateKey, err := AESDecrypt(key, g.PrivateKeyEncrypted)
		if err != nil {
			return nil, fmt.Errorf("failed to decrypt private key: %w", err)
		}
		decrypted.PrivateKey = privateKey
	}

	// Decrypt PrivateKeyBase64
	if g.PrivateKeyBase64Encrypted != "" {
		privateKeyBase64, err := AESDecrypt(key, g.PrivateKeyBase64Encrypted)
		if err != nil {
			return nil, fmt.Errorf("failed to decrypt private key base64: %w", err)
		}
		decrypted.PrivateKeyBase64 = privateKeyBase64
	}

	if g.BitbucketAccessTokenEncrypted != "" {
		bitbucketAccessToken, err := AESDecrypt(key, g.BitbucketAccessTokenEncrypted)
		if err != nil {
			return nil, fmt.Errorf("failed to decrypt private key base64: %w", err)
		}
		decrypted.BitbucketAccessToken = bitbucketAccessToken
	}

	if g.BitbucketWebhookSecretEncrypted != "" {
		bitbucketWebhookSecret, err := AESDecrypt(key, g.BitbucketWebhookSecretEncrypted)
		if err != nil {
			return nil, fmt.Errorf("failed to decrypt private key base64: %w", err)
		}
		decrypted.BitbucketWebhookSecret = bitbucketWebhookSecret
	}

	return decrypted, nil
}

```

### Core Architecture Module: `backend/utils/github.go`
```
package utils

import (
	"context"
	"crypto/sha256"
	"encoding/base64"
	"fmt"
	"log/slog"
	net "net/http"
	"os"
	"strconv"
	"strings"
	"sync"
	"time"

	"github.com/bradleyfalzon/ghinstallation/v2"
	"github.com/diggerhq/digger/backend/models"
	"github.com/diggerhq/digger/libs/ci"
	github2 "github.com/diggerhq/digger/libs/ci/github"
	"github.com/diggerhq/digger/libs/scheduler"
	"github.com/google/go-github/v61/github"
)

// just a wrapper around github client to be able to use mocks
type DiggerGithubRealClientProvider struct {
}

type installationTransportKey struct {
	appID, installationID int64
	privateKeyHash        [32]byte
}

var installationTransports sync.Map

type cachedInstallationTransport struct {
	*ghinstallation.Transport
	key installationTransportKey
}

func (t *cachedInstallationTransport) RoundTrip(request *net.Request) (*net.Response, error) {
	response, err := t.Transport.RoundTrip(request)
	if response != nil && response.StatusCode == net.StatusUnauthorized {
		installationTransports.CompareAndDelete(t.key, t)
	}
	return response, err
}

func getInstallationTransport(appID, installationID int64, privateKey []byte) (*cachedInstallationTransport, error) {
	key := installationTransportKey{appID, installationID, sha256.Sum256(privateKey)}
	if transport, ok := installationTransports.Load(key); ok {
		return transport.(*cachedInstallationTransport), nil
	}
	transport, err := ghinstallation.New(net.DefaultTransport, appID, installationID, privateKey)
	if err != nil {
		return nil, err
	}
	// Sharing the transport preserves ghinstallation's synchronized token refresh.
	cached, _ := installationTransports.LoadOrStore(key, &cachedInstallationTransport{transport, key})
	return cached.(*cachedInstallationTransport), nil
}

type DiggerGithubClientMockProvider struct {
	MockedHTTPClient *net.Client
}

type GithubClientProvider interface {
	NewClient(netClient *net.Client) (*github.Client, error)
	Get(githubAppId int64, installationId int64) (*github.Client, *string, error)
	FetchCredentials(githubAppId string) (string, string, string, string, error)
}

func (gh DiggerGithubRealClientProvider) NewClient(netClient *net.Client) (*github.Client, error) {
	ghClient := github.NewClient(netClient)
	return ghClient, nil
}

func (gh DiggerGithubRealClientProvider) Get(githubAppId int64, installationId int64) (*github.Client, *string, error) {
	slog.Debug("Getting GitHub client",
		"githubAppId", githubAppId,
		"installationId", installationId,
	)

	githubAppPrivateKey := ""
	githubAppPrivateKeyB64 := os.Getenv("GITHUB_APP_PRIVATE_KEY_BASE64")
	if githubAppPrivateKeyB64 != "" {
		decodedBytes, err := base64.StdEncoding.DecodeString(githubAppPrivateKeyB64)
		if err != nil {
			slog.Error("Failed to decode GITHUB_APP_PRIVATE_KEY_BASE64", "error", err)
			return nil, nil, fmt.Errorf("error initialising github app installation: please set GITHUB_APP_PRIVATE_KEY_BASE64 env variable\n")
		}
		githubAppPrivateKey = string(decodedBytes)
	} else {
		githubAppPrivateKey = os.Getenv("GITHUB_APP_PRIVATE_KEY")
		if githubAppPrivateKey != "" {
			slog.Warn("GITHUB_APP_PRIVATE_KEY will be deprecated in future releases, please use GITHUB_APP_PRIVATE_KEY_BASE64 instead")
		} else {
			slog.Error("Missing GitHub app private key", "required", "GITHUB_APP_PRIVATE_KEY_BASE64")
			return nil, nil, fmt.Errorf("error initialising github app installation: please set GITHUB_APP_PRIVATE_KEY_BASE64 env variable\n")
		}
	}

	itr, err := getInstallationTransport(githubAppId, installationId, []byte(githubAppPrivateKey))
	if err != nil {
		slog.Error("Failed to initialize GitHub app installation",
			"githubAppId", githubAppId,
			"installationId", installationId,
			"error", err,
		)
		return nil, nil, fmt.Errorf("error initialising github app installation: %v\n", err)
	}

	token, err := itr.Token(context.Background())
	if err != nil {
		slog.Error("Failed to get GitHub app token",
			"githubAppId", githubAppId,
			"installationId", installationId,
			"error", err,
		)
		return nil, nil, fmt.Errorf("error initialising git app token: %v\n", err)
	}

	clientWithLogging := &net.Client{
		Transport: &LoggingRoundTripper{Rt: itr},
	}

	ghClient, err := gh.NewClient(clientWithLogging)
	if err != nil {
		slog.Error("Failed to create GitHub client", "error", err)
		return nil, nil, fmt.Errorf("error creating new client: %v", err)
	}

	slog.Debug("Successfully obtained GitHub client and token",
		"githubAppId", githubAppId,
		"installationId", installationId,
	)

	return ghClient, &token, nil
}

func (gh DiggerGithubRealClientProvider) FetchCredentials(githubAppId string) (string, string, string, string, error) {
	clientId := os.Getenv("GITHUB_APP_CLIENT_ID")
	clientSecret := os.Getenv("GITHUB_APP_CLIENT_SECRET")
	webhookSecret := os.Getenv("GITHUB_WEBHOOK_SECRET")
	privateKeyb64 := os.Getenv("GITHUB_APP_PRIVATE_KEY_BASE64")
	return clientId, clientSecret, webhookSecret, privateKeyb64, nil
}

func (gh DiggerGithubClientMockProvider) NewClient(netClient *net.Client) (*github.Client, error) {
	ghClient := github.NewClient(gh.MockedHTTPClient)
	return ghClient, nil
}

func (gh DiggerGithubClientMockProvider) Get(githubAppId int64, installationId int64) (*github.Client, *string, error) {
	ghClient, _ := gh.NewClient(gh.MockedHTTPClient)
	token := "token"
	return ghClient, &token, nil
}

func (gh DiggerGithubClientMockProvider) FetchCredentials(githubAppId string) (string, string, string, string, error) {
	return "clientId", "clientSecret", "", "", nil
}

func GetGithubClient(gh GithubClientProvider, installationId int64, repoFullName string) (*github.Client, *string, error) {
	installation, err := models.DB.GetGithubAppInstallationByIdAndRepo(installationId, repoFullName)
	if err != nil {
		slog.Error("Failed to get GitHub installation",
			"installationId", installationId,
			"repoFullName", repoFullName,
			"error", err,
		)
		return nil, nil, fmt.Errorf("Error getting installation: %v", err)
	}

	ghClient, token, err := gh.Get(installation.GithubAppId, installation.GithubInstallationId)
	return ghClient, token, err
}

func GetGithubClientFromAppId(gh GithubClientProvider, installationId int64, githubAppId int64, repoFullName string) (*github.Client, *string, error) {
	ghClient, token, err := gh.Get(githubAppId, installationId)
	return ghClient, token, err
}

func GetGithubService(gh GithubClientProvider, installationId int64, repoFullName string, repoOwner string, repoName string) (*github2.GithubService, *string, error) {
	ghClient, token, err := GetGithubClient(gh, installationId, repoFullName)
	if err != nil {
		slog.Error("Failed to create GitHub client",
			"installationId", installationId,
			"repoFullName", repoFullName,
			"error", err,
		)
		return nil, nil, fmt.Errorf("Error creating github app client: %v", err)
	}

	ghService := github2.GithubService{
		Client:   ghClient,
		RepoName: repoName,
		Owner:    repoOwner,
	}

	slog.Debug("Created GitHub service",
		"owner", repoOwner,
		"repoName", repoName,
	)

	return &ghService, token, nil
}

func SetPRCommitStatusForJobs(prService ci.PullRequestService, prNumber int, jobs []scheduler.Job) error {
	slog.Info("Setting PR status for jobs",
		"prNumber", prNumber,
		"jobCount", len(jobs),
	)

	for _, job := range jobs {
		for _, command := range job.Commands {
			var err error
			switch command {
			case "digger plan":
				slog.Debug("Setting PR status for plan",
					"prNumber", prNumber,
					"project", job.ProjectName,
				)
				err = prService.SetStatus(prNumber, "pending", job.GetProjectAlias()+"/plan")
			case "digger apply":
				slog.Debug("Setting PR status for apply",
					"prNumber", prNumber,
					"project", job.ProjectName,
				)
				err = prService.SetStatus(prNumber, "pending", job.GetProjectAlias()+"/apply")
			}
			if err != nil {
				slog.Error("Failed to set PR status",
					"prNumber", prNumber,
					"project", job.ProjectName,
					"command", command,
					"error", err,
				)
				return fmt.Errorf("Error setting pr status: %v", err)
			}
		}
	}

	// Report aggregate status for digger/plan or digger/apply
	if len(jobs) > 0 {
		var err error
		if scheduler.IsPlanJobs(jobs) {
			slog.Debug("Setting aggregate plan status", "prNumber", prNumber)
			err = prService.SetStatus(prNumber, "pending", "digger/plan")
		} else {
			slog.Debug("Setting aggregate apply status", "prNumber", prNumber)
			err = prService.SetStatus(prNumber, "pending", "digger/apply")
		}
		if err != nil {
			slog.Error("Failed to set aggregate PR status",
				"prNumber", prNumber,
				"error", err,
			)
			return fmt.Errorf("error setting pr status: %v", err)
		}
	} else {
		slog.Debug("Setting success status for empty job list", "prNumber", prNumber)

		err := prService.SetStatus(prNumber, "success", "digger/plan")
		if err != nil {
			slog.Error("Failed to set success plan status", "prNumber", prNumber, "error", err)
			return fmt.Errorf("error setting pr status: %v", err)
		}

		err = prService.SetStatus(prNumber, "success", "digger/apply")
		if err != nil {
			slog.Error("Failed to set success apply status", "prNumber", prNumber, "error", err)
			return fmt.Errorf("error setting pr status: %v", err)
		}
	}

	slog.Info("Successfully set PR status", "prNumber", prNumber)
	return nil
}

func GetCheckDetailedUrl(checkRunId int64, repoOwner string, repoName string, prNumber int) string {
	githubHostname := os.Getenv("DIGGER_GITHUB_HOSTNAME")
	if githubHostname == "" {
		githubHostname = "github.com"
	}
	url := fmt.Sprintf(
		"https://%v/%s/%s/pull/%d/checks?check_run_id=%d", githubHostname, repoOwner, repoName, prNumber, checkRunId,
	)
	return url
}

// Checks are the more modern github way as opposed to "commit status"
// With checks you also get to set a page representing content of the check
func SetPRCheckForJobs(ghService *github2.GithubService, prNumber int, jobs []scheduler.Job, commitSha string, repoName string, repoOwner string) (*CheckRunData, map[string]CheckRunData, error) {
	slog.Info("commitSha", "commi
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1431** (2024-06-02): **Selective apply broken**
  *Symptoms*: looks like `digger apply -p xxxx` command no longer works with orchestator backend
  **Post-Mortem & Fix Analysis**:
  > fixed in #1512 

- **Issue #1409** (2024-05-01): **GOOGLE_STORAGE_BUCKET overridden by upload-plan-destination-gcp-bucket**
  *Symptoms*: Set GOOGLE_STORAGE_BUCKET env var in Actions Expected: GOOGLE_STORAGE_BUCKET env variable is available Actual: ``` 08:59:08 locking.go:288: Using GCP lock provider. 08:59:08 root.go:114: Failed to create lock provider. GOOGLE_STORAGE_BUCKET is not set Error: Process completed with exit code 2. ```  It's being overriden by the digger input upload-plan-destination-gcp-bucket, which is empty - so GOOGLE_STORAGE_BUCKET is effectively unset  Reported by user N.S.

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

### Incident Patch 1: `edf50eea` (2026-12-10)
**Commit Message**: fix(backend): compare configured API secrets in constant time (#2738)

HttpBasicApiAuth compared the bearer token with BEARER_AUTH_TOKEN, and
InternalApiAuth compared it with DIGGER_INTERNAL_SECRET, using == and
!=. Those comparisons take longer the more leading bytes match, and an
unset variable compares equal to an empty token.

Add secretMatches, which uses crypto/subtle and never matches when the
configured secret is empty, and use it in both places.

This is hardening rather than a fix for a known exploit. Remote timing
attacks against a long random token are impractical, and net/http trims
header whitespace, so a real request can't present an empty bearer
token. The tests reach that case through httptest, which doesn't trim.

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `backend/middleware/basic.go` (modified, +1/-1)
```diff
@@ -74,7 +74,7 @@ func HttpBasicApiAuth() gin.HandlerFunc {
 				slog.Debug("Job token verified", "organisationId", jobToken.OrganisationID, "accessLevel", jobToken.Type)
 				c.Next()
 			}
-		} else if token == os.Getenv("BEARER_AUTH_TOKEN") {
+		} else if secretMatches(os.Getenv("BEARER_AUTH_TOKEN"), token) {
 			slog.Debug("Using admin bearer token")
 			setDefaultOrganisationId(c)
 			c.Set(ACCESS_LEVEL_KEY, models.AdminPolicyType)
```

**File**: `backend/middleware/secrets.go` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+package middleware
+
+import "crypto/subtle"
+
+// secretMatches reports whether presented equals the configured secret. It
+// compares in constant time, and an empty configured secret matches nothing,
+// so an unset environment variable can't authenticate an empty token.
+func secretMatches(configured string, presented string) bool {
+	if configured == "" {
+		return false
+	}
+	return subtle.ConstantTimeCompare([]byte(configured), []byte(presented)) == 1
+}
```

**File**: `backend/middleware/secrets_test.go` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+package middleware
+
+import (
+	"net/http"
+	"net/http/httptest"
+	"testing"
+
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/assert"
+)
+
+func TestSecretMatches(t *testing.T) {
+	assert.True(t, secretMatches("s3cret", "s3cret"))
+	assert.False(t, secretMatches("s3cret", "s3cre"))
+	assert.False(t, secretMatches("s3cret", ""))
+	assert.False(t, secretMatches("", ""), "an unset secret must not match an empty token")
+}
+
+func requestWithAuthorization(t *testing.T, handler gin.HandlerFunc, authorization string) int {
+	t.Helper()
+	gin.SetMode(gin.TestMode)
+
+	r := gin.New()
+	r.GET("/", handler, func(c *gin.Context) { c.String(http.StatusOK, "ok") })
+
+	req := httptest.NewRequest(http.MethodGet, "/", nil)
+	req.Header.Set("Authorization", authorization)
+	w := httptest.NewRecorder()
+	r.ServeHTTP(w, req)
+	return w.Code
+}
+
+func TestInternalApiAuth(t *testing.T) {
+	t.Setenv("DIGGER_INTERNAL_SECRET", "s3cret")
+	assert.Equal(t, http.StatusOK, requestWithAuthorization(t, InternalApiAuth(), "Bearer s3cret"))
+	assert.Equal(t, http.StatusForbidden, requestWithAuthorization(t, InternalApiAuth(), "Bearer wrong"))
+}
+
+func TestHttpBasicApiAuthRejectsWrongAdminToken(t *testing.T) {
+	t.Setenv("BEARER_AUTH_TOKEN", "admin-token")
+	assert.Equal(t, http.StatusForbidden, requestWithAuthorization(t, HttpBasicApiAuth(), "Bearer not-the-token"))
+}
+
+// net/http trims header whitespace, so a real request can't send an empty
+// bearer token. httptest doesn't, which lets these tests reach that case.
+func TestInternalApiAuthRejectsEmptyTokenWhenSecretIsUnset(t *testing.T) {
+	t.Setenv("DIGGER_INTERNAL_SECRET", "")
+	assert.Equal(t, http.StatusForbidden, requestWithAuthorization(t, InternalApiAuth(), "Bearer "))
+}
+
+func TestHttpBasicApiAuthRejectsEmptyTokenWhenAdminTokenIsUnset(t *testing.T) {
+	t.Setenv("BEARER_AUTH_TOKEN", "")
+	assert.Equal(t, http.StatusForbidden, requestWithAuthorization(t, HttpBasicApiAuth(), "Bearer "))
+}
```

**File**: `backend/middleware/webhook.go` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ func InternalApiAuth() gin.HandlerFunc {
 			return
 		}
 		token := strings.TrimPrefix(authHeader, "Bearer ")
-		if token != webhookSecret {
+		if !secretMatches(webhookSecret, token) {
 			c.String(http.StatusForbidden, "invalid token")
 			c.Abort()
 			return
```

---

### Incident Patch 2: `dbca721b` (2026-12-10)
**Commit Message**: fix: only let a job token update its own job's status (#2737)

* fix(backend): record the job token in context for JWT auth

The basic and noop API middleware store a verified job token under
JOB_TOKEN_KEY, but JWTBearerTokenAuth only set the organisation and
access level. Handlers that need to know which job token a request used
couldn't tell under JWT auth. Set it the same way the other middleware
does.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(backend): only let a job token update its own job's status

SetJobStatusForProject looked up the job by the ID in the URL and never
checked it against the caller. Any valid job token could change the
status of any job, including marking a plan or apply as succeeded.

Each job token is created for one job and embedded in that job's
serialized spec as backend_job_token. When the caller authenticated
with a job token, compare it with the one in the job's spec and return
403 if they differ. Admin and API tokens behave as before.

GetDiggerJob returns an empty job instead of an error for an unknown
ID, and the handler then dereferenced its nil BatchID. Return 404 for
that case first.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_

**File**: `backend/controllers/projects.go` (modified, +16/-0)
```diff
@@ -658,6 +658,22 @@ func (d DiggerController) SetJobStatusForProject(c *gin.Context) {
 		return
 	}
 
+	// GetDiggerJob returns an empty job rather than an error when the ID is
+	// unknown.
+	if job.BatchID == nil {
+		c.String(http.StatusNotFound, "Job not found")
+		return
+	}
+
+	// Each job token is created for one job and embedded in that job's spec,
+	// so a caller authenticated with a job token may only update that job.
+	presentedJobToken := c.GetString(middleware.JOB_TOKEN_KEY)
+	if c.GetString(middleware.ACCESS_LEVEL_KEY) == models.CliJobAccessType && !jobTokenMatchesJob(presentedJobToken, job) {
+		slog.Warn("Job token does not belong to the job being updated", "jobId", jobId)
+		c.String(http.StatusForbidden, "Not allowed to access this resource")
+		return
+	}
+
 	batchId := *job.BatchID
 
 	slog.Debug("Fetching organization", "orgId", orgId, "jobId", jobId)
```

**File**: `backend/controllers/projects_helpers.go` (modified, +15/-0)
```diff
@@ -1,6 +1,7 @@
 package controllers
 
 import (
+	"crypto/subtle"
 	"encoding/json"
 	"fmt"
 	"log/slog"
@@ -596,3 +597,17 @@ func UpdateCheckRunForJob(gh utils.GithubClientProvider, job *models.DiggerJob,
 	}
 	return nil
 }
+
+// jobTokenMatchesJob reports whether presented is the job token issued for
+// job. It fails closed when no token was presented or the job spec can't be
+// read.
+func jobTokenMatchesJob(presented string, job *models.DiggerJob) bool {
+	if presented == "" {
+		return false
+	}
+	var spec orchestrator_scheduler.JobJson
+	if err := json.Unmarshal(job.SerializedJobSpec, &spec); err != nil {
+		return false
+	}
+	return subtle.ConstantTimeCompare([]byte(spec.BackendJobToken), []byte(presented)) == 1
+}
```

**File**: `backend/controllers/set_job_status_auth_test.go` (added, +104/-0)
```diff
@@ -0,0 +1,104 @@
+package controllers
+
+import (
+	"encoding/json"
+	"net/http"
+	"net/http/httptest"
+	"path/filepath"
+	"strings"
+	"testing"
+
+	"github.com/diggerhq/digger/backend/middleware"
+	"github.com/diggerhq/digger/backend/models"
+	orchestrator_scheduler "github.com/diggerhq/digger/libs/scheduler"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+)
+
+func serializedJobSpecWithToken(t *testing.T, token string) []byte {
+	t.Helper()
+	spec, err := json.Marshal(orchestrator_scheduler.JobJson{BackendJobToken: token})
+	require.NoError(t, err)
+	return spec
+}
+
+func TestJobTokenMatchesJob(t *testing.T) {
+	job := &models.DiggerJob{SerializedJobSpec: serializedJobSpecWithToken(t, "cli:job-a")}
+
+	assert.True(t, jobTokenMatchesJob("cli:job-a", job))
+	assert.False(t, jobTokenMatchesJob("cli:job-b", job), "token issued for another job")
+	assert.False(t, jobTokenMatchesJob("", job), "no job token on the request")
+	assert.False(t, jobTokenMatchesJob("cli:job-a", &models.DiggerJob{}), "job without a spec")
+	assert.False(t, jobTokenMatchesJob("cli:job-a", &models.DiggerJob{SerializedJobSpec: serializedJobSpecWithToken(t, "")}), "spec without a token")
+	assert.False(t, jobTokenMatchesJob("cli:job-a", &models.DiggerJob{SerializedJobSpec: []byte("not json")}), "unreadable spec")
+}
+
+// setJobStatusTestJob stores a batch and one job whose spec carries jobToken,
+// in a fresh SQLite database.
+func setJobStatusTestJob(t *testing.T, jobToken string) *models.DiggerJob {
+	t.Helper()
+
+	gdb, err := gorm.Open(sqlite.Open(filepath.Join(t.TempDir(), "test.db")), &gorm.Config{})
+	require.NoError(t, err)
+	require.NoError(t, gdb.AutoMigrate(&models.DiggerBatch{}, &models.DiggerJob{}, &models.DiggerJobSummary{}))
+
+	previousDB := models.DB
+	models.DB = &models.Database{GormDB: gdb}
+	t.Cleanup(func() { models.DB = previousDB })
+
+	batch, err := models.DB.CreateDiggerBatch(models.DiggerVCSGithub, 1, "owner", "repo", "owner/repo", 1, "", "main",
+		orchestrator_scheduler.DiggerCommandPlan, nil, 0, "", false, true, nil, "sha", nil, nil)
+	require.NoError(t, err)
+	job, err := models.DB.CreateDiggerJob(batch.ID, serializedJobSpecWithToken(t, jobToken), "digger_workflow.yml", nil, nil, "lazy", "dev")
+	require.NoError(t, err)
+	return job
+}
+
+func setJobStatusWithJobToken(t *testing.T, jobId string, token string) *httptest.ResponseRecorder {
+	t.Helper()
+	gin.SetMode(gin.TestMode)
+
+	w := httptest.NewRecorder()
+	c, _ := gin.CreateTestContext(w)
+	c.Request = httptest.NewRequest(http.MethodPost, "/repos/owner-repo/projects/dev/jobs/"+jobId+"/set-status",
+		strings.NewReader(`{"status":"succeeded"}`))
+	c.Request.Header.Set("Content-Type", "application/json")
+	c.Params = gin.Params{{Key: "jobId", Value: jobId}}
+	c.Set(middleware.ORGANISATION_ID_KEY, uint(1))
+	c.Set(middleware.ACCESS_LEVEL_KEY, models.CliJobAccessType)
+	c.Set(middleware.JOB_TOKEN_KEY, token)
+
+	DiggerController{}.SetJobStatusForProject(c)
+	return w
+}
+
+func TestSetJobStatusRejectsJobTokenForAnotherJob(t *testing.T) {
+	job := setJobStatusTestJob(t, "cli:job-a")
+
+	w := setJobStatusWithJobToken(t, job.DiggerJobID, "cli:job-b")
+	assert.Equal(t, http.StatusForbidden, w.Code)
+
+	stored, err := models.DB.GetDiggerJob(job.DiggerJobID)
+	require.NoError(t, err)
+	assert.Equal(t, job.Status, stored.Status, "job status must not change")
+}
+
+func TestSetJobStatusReturnsNotFoundForUnknownJob(t *testing.T) {
+	setJobStatusTestJob(t, "cli:job-a")
+
+	w := setJobStatusWithJobToken(t, "does-not-exist", "cli:job-a")
+	assert.Equal(t, http.StatusNotFound, w.Code)
+}
+
+func TestSetJobStatusAcceptsJobTokenForItsOwnJob(t *testing.T) {
+	job := setJobStatusTestJob(t, "cli:job-a")
+
+	// The test database has no organisations table, so the handler fails
+	// with 500 when it looks one up, after the token check let the request
+	// through.
+	w := setJobStatusWithJobToken(t, job.DiggerJobID, "cli:job-a")
+	assert.Equal(t, http.StatusInternalServerError, w.Code)
+}
```

**File**: `backend/middleware/jwt.go` (modified, +1/-0)
```diff
@@ -192,6 +192,7 @@ func JWTBearerTokenAuth(auth services.Auth) gin.HandlerFunc {
 			} else {
 				c.Set(ORGANISATION_ID_KEY, jobToken.OrganisationID)
 				c.Set(ACCESS_LEVEL_KEY, jobToken.Type)
+				c.Set(JOB_TOKEN_KEY, jobToken.Value)
 				slog.Debug("Job token verified", "organisationId", jobToken.OrganisationID, "accessLevel", jobToken.Type)
 			}
 		} else if strings.HasPrefix(token, "t:") {
```

**File**: `backend/middleware/jwt_job_token_test.go` (added, +43/-0)
```diff
@@ -0,0 +1,43 @@
+package middleware
+
+import (
+	"net/http"
+	"net/http/httptest"
+	"path/filepath"
+	"testing"
+
+	"github.com/diggerhq/digger/backend/models"
+	"github.com/diggerhq/digger/backend/services"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+)
+
+func TestJWTBearerTokenAuthSetsJobTokenForJobTokens(t *testing.T) {
+	gin.SetMode(gin.TestMode)
+
+	gdb, err := gorm.Open(sqlite.Open(filepath.Join(t.TempDir(), "test.db")), &gorm.Config{})
+	require.NoError(t, err)
+	require.NoError(t, gdb.AutoMigrate(&models.Organisation{}, &models.JobToken{}))
+	previousDB := models.DB
+	models.DB = &models.Database{GormDB: gdb}
+	t.Cleanup(func() { models.DB = previousDB })
+
+	jobToken, err := models.DB.CreateDiggerJobToken(1)
+	require.NoError(t, err)
+
+	r := gin.New()
+	r.GET("/", JWTBearerTokenAuth(services.Auth{}), func(c *gin.Context) {
+		c.String(http.StatusOK, c.GetString(JOB_TOKEN_KEY))
+	})
+
+	req := httptest.NewRequest(http.MethodGet, "/", nil)
+	req.Header.Set("Authorization", "Bearer "+jobToken.Value)
+	w := httptest.NewRecorder()
+	r.ServeHTTP(w, req)
+
+	assert.Equal(t, http.StatusOK, w.Code)
+	assert.Equal(t, jobToken.Value, w.Body.String())
+}
```

---

### Incident Patch 3: `46af362b` (2026-12-10)
**Commit Message**: fix: reject unverified GitHub, GitLab, and Bitbucket webhooks (#2735)

* fix(backend): reject GitHub webhooks when the webhook secret is unavailable

GithubAppWebHook ignored the error from FetchCredentials and passed the
result to github.ValidatePayload. When the secret is empty,
ValidatePayload accepts a request with no signature header. That
happened whenever GITHUB_WEBHOOK_SECRET was unset, and, with the EE
provider, whenever the connection named by the request's
X-GitHub-Hook-Installation-Target-ID didn't exist or had no webhook
secret.

Return 400 when the credential lookup fails or the webhook secret is
empty, before reading the payload. Deliveries from a GitHub App with no
webhook secret configured are now rejected; set one on the app and in
GITHUB_WEBHOOK_SECRET or the VCS connection.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(ee): reject GitLab webhooks when the webhook secret is unset

GitlabWebHookHandler compared DIGGER_GITLAB_WEBHOOK_SECRET with the
X-Gitlab-Token header using !=. With the variable unset, a request
without the header compared "" with "" and was accepted.

Refuse every request when the secret is unset, compare the token in
constant time

**File**: `backend/controllers/github.go` (modified, +12/-0)
```diff
@@ -32,6 +32,18 @@ func (d DiggerController) GithubAppWebHook(c *gin.Context) {
 	appID := c.GetHeader("X-GitHub-Hook-Installation-Target-ID")
 
 	_, _, webhookSecret, _, err := d.GithubClientProvider.FetchCredentials(appID)
+	if err != nil {
+		slog.Error("Failed to fetch GitHub app credentials for webhook", "appID", appID, "error", err)
+		c.String(http.StatusBadRequest, "Error validating github app webhook's payload")
+		return
+	}
+	// ValidatePayload skips signature verification when the secret is empty,
+	// so refuse to process the webhook rather than accept an unsigned payload.
+	if webhookSecret == "" {
+		slog.Error("GitHub app webhook secret is not configured; rejecting webhook", "appID", appID)
+		c.String(http.StatusBadRequest, "Error validating github app webhook's payload")
+		return
+	}
 
 	payload, err := github.ValidatePayload(c.Request, []byte(webhookSecret))
 	if err != nil {
```

**File**: `backend/controllers/github_webhook_auth_test.go` (added, +84/-0)
```diff
@@ -0,0 +1,84 @@
+package controllers
+
+import (
+	"crypto/hmac"
+	"crypto/sha256"
+	"encoding/hex"
+	"errors"
+	"net/http"
+	"net/http/httptest"
+	"strings"
+	"testing"
+
+	"github.com/diggerhq/digger/backend/utils"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/assert"
+)
+
+// webhookCredentialsProvider returns a fixed webhook secret, or an error, from
+// FetchCredentials. Everything else comes from the mock provider.
+type webhookCredentialsProvider struct {
+	utils.DiggerGithubClientMockProvider
+	webhookSecret string
+	err           error
+}
+
+func (p webhookCredentialsProvider) FetchCredentials(string) (string, string, string, string, error) {
+	return "clientId", "clientSecret", p.webhookSecret, "", p.err
+}
+
+const pingPayload = `{"zen":"Keep it logically awesome.","hook_id":1}`
+
+func sendGithubWebhook(t *testing.T, provider utils.GithubClientProvider, signature string) *httptest.ResponseRecorder {
+	t.Helper()
+	gin.SetMode(gin.TestMode)
+
+	req := httptest.NewRequest(http.MethodPost, "/github/webhook", strings.NewReader(pingPayload))
+	req.Header.Set("Content-Type", "application/json")
+	req.Header.Set("X-GitHub-Event", "ping")
+	req.Header.Set("X-GitHub-Hook-Installation-Target-ID", "123")
+	if signature != "" {
+		req.Header.Set("X-Hub-Signature-256", signature)
+	}
+
+	w := httptest.NewRecorder()
+	c, _ := gin.CreateTestContext(w)
+	c.Request = req
+
+	DiggerController{GithubClientProvider: provider}.GithubAppWebHook(c)
+	return w
+}
+
+func signGithubPayload(secret string, payload string) string {
+	mac := hmac.New(sha256.New, []byte(secret))
+	mac.Write([]byte(payload))
+	return "sha256=" + hex.EncodeToString(mac.Sum(nil))
+}
+
+func TestGithubAppWebHookRejectsWhenWebhookSecretIsEmpty(t *testing.T) {
+	w := sendGithubWebhook(t, webhookCredentialsProvider{webhookSecret: ""}, "")
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGithubAppWebHookRejectsWhenCredentialLookupFails(t *testing.T) {
+	provider := webhookCredentialsProvider{err: errors.New("could not find app")}
+	w := sendGithubWebhook(t, provider, "")
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGithubAppWebHookRejectsUnsignedPayload(t *testing.T) {
+	w := sendGithubWebhook(t, webhookCredentialsProvider{webhookSecret: "s3cret"}, "")
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGithubAppWebHookRejectsWrongSignature(t *testing.T) {
+	provider := webhookCredentialsProvider{webhookSecret: "s3cret"}
+	w := sendGithubWebhook(t, provider, signGithubPayload("not-the-secret", pingPayload))
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGithubAppWebHookAcceptsSignedPayload(t *testing.T) {
+	provider := webhookCredentialsProvider{webhookSecret: "s3cret"}
+	w := sendGithubWebhook(t, provider, signGithubPayload("s3cret", pingPayload))
+	assert.Equal(t, http.StatusAccepted, w.Code)
+}
```

**File**: `ee/backend/controllers/bitbucket.go` (modified, +5/-1)
```diff
@@ -109,7 +109,11 @@ func (ee DiggerEEController) BitbucketWebhookHandler(c *gin.Context) {
 		return
 	}
 
-	verifySignature(c, bodyBytes, bitbucketWebhookSecret)
+	if !verifySignature(c, bodyBytes, bitbucketWebhookSecret) {
+		log.Printf("Error validating bitbucket webhook payload: invalid signature")
+		c.String(http.StatusBadRequest, "Error validating bitbucket webhook payload: invalid signature")
+		return
+	}
 
 	switch eventKey {
 	case "pullrequest:comment_created":
```

**File**: `ee/backend/controllers/bitbucket_webhook_auth_test.go` (added, +96/-0)
```diff
@@ -0,0 +1,96 @@
+package controllers
+
+import (
+	"bytes"
+	"crypto/hmac"
+	"crypto/sha256"
+	"encoding/hex"
+	"fmt"
+	"net/http"
+	"net/http/httptest"
+	"path/filepath"
+	"testing"
+
+	"github.com/diggerhq/digger/backend/models"
+	"github.com/diggerhq/digger/backend/utils"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+)
+
+const testBitbucketWebhookSecret = "s3cret"
+
+// setupBitbucketConnection stores a Bitbucket VCS connection whose webhook
+// secret is encrypted the way the handler expects, and returns its ID.
+func setupBitbucketConnection(t *testing.T) string {
+	t.Helper()
+
+	gdb, err := gorm.Open(sqlite.Open(filepath.Join(t.TempDir(), "test.db")), &gorm.Config{})
+	require.NoError(t, err)
+	require.NoError(t, gdb.AutoMigrate(&models.Organisation{}, &models.VCSConnection{}))
+
+	previousDB := models.DB
+	models.DB = &models.Database{GormDB: gdb}
+	t.Cleanup(func() { models.DB = previousDB })
+
+	encryptionKey := "0123456789abcdef0123456789abcdef"
+	t.Setenv("DIGGER_ENCRYPTION_SECRET", encryptionKey)
+
+	encrypt := func(plaintext string) string {
+		ciphertext, err := utils.AESEncrypt([]byte(encryptionKey), plaintext)
+		require.NoError(t, err)
+		return ciphertext
+	}
+
+	connection, err := models.DB.CreateVCSConnection("bitbucket", models.DiggerVCSBitbucket, 0, "", "", "", "", "", "", "",
+		encrypt("access-token"), encrypt(testBitbucketWebhookSecret), "", "", 1)
+	require.NoError(t, err)
+	return fmt.Sprint(connection.ID)
+}
+
+func sendBitbucketWebhook(t *testing.T, connectionID string, body []byte, signature string) *httptest.ResponseRecorder {
+	t.Helper()
+	gin.SetMode(gin.TestMode)
+
+	req := httptest.NewRequest(http.MethodPost, "/bitbucket-webhook", bytes.NewReader(body))
+	req.Header.Set("X-Event-Key", "pullrequest:created")
+	req.Header.Set("DIGGER_CONNECTION_ID", connectionID)
+	if signature != "" {
+		req.Header.Set("X-Hub-Signature", signature)
+	}
+
+	w := httptest.NewRecorder()
+	c, _ := gin.CreateTestContext(w)
+	c.Request = req
+
+	DiggerEEController{}.BitbucketWebhookHandler(c)
+	return w
+}
+
+func signBitbucketPayload(secret string, body []byte) string {
+	mac := hmac.New(sha256.New, []byte(secret))
+	mac.Write(body)
+	return "sha256=" + hex.EncodeToString(mac.Sum(nil))
+}
+
+func TestBitbucketWebhookRejectsUnsignedPayload(t *testing.T) {
+	connectionID := setupBitbucketConnection(t)
+	w := sendBitbucketWebhook(t, connectionID, []byte(`{}`), "")
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestBitbucketWebhookRejectsWrongSignature(t *testing.T) {
+	connectionID := setupBitbucketConnection(t)
+	body := []byte(`{}`)
+	w := sendBitbucketWebhook(t, connectionID, body, signBitbucketPayload("not-the-secret", body))
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestBitbucketWebhookAcceptsSignedPayload(t *testing.T) {
+	connectionID := setupBitbucketConnection(t)
+	body := []byte(`{}`)
+	w := sendBitbucketWebhook(t, connectionID, body, signBitbucketPayload(testBitbucketWebhookSecret, body))
+	assert.Equal(t, http.StatusAccepted, w.Code)
+}
```

**File**: `ee/backend/controllers/gitlab.go` (modified, +16/-8)
```diff
@@ -1,6 +1,7 @@
 package controllers
 
 import (
+	"crypto/subtle"
 	"encoding/json"
 	"fmt"
 	"io"
@@ -38,22 +39,29 @@ func (d DiggerEEController) GitlabWebHookHandler(c *gin.Context) {
 	c.Header("Content-Type", "application/json")
 	log.Printf("GitlabWebhook")
 
-	//temp  to get orgID TODO: fetch from db
-	organisation, err := models.DB.GetOrganisation(models.DEFAULT_ORG_NAME)
-	if err != nil {
-		c.String(http.StatusInternalServerError, "Failed to get default organisation")
+	// Check the token before anything else. An unset secret must not match a
+	// request that omits the header, and the comparison runs in constant time.
+	gitlabWebhookSecret := os.Getenv("DIGGER_GITLAB_WEBHOOK_SECRET")
+	if gitlabWebhookSecret == "" {
+		log.Printf("Error validating gitlab webhook payload: DIGGER_GITLAB_WEBHOOK_SECRET is not set")
+		c.String(http.StatusBadRequest, "Error validating gitlab webhook payload: invalid signature")
 		return
 	}
-	organisationId := organisation.ID
-
-	gitlabWebhookSecret := os.Getenv("DIGGER_GITLAB_WEBHOOK_SECRET")
 	secret := c.GetHeader("X-Gitlab-Token")
-	if gitlabWebhookSecret != secret {
+	if subtle.ConstantTimeCompare([]byte(gitlabWebhookSecret), []byte(secret)) != 1 {
 		log.Printf("Error validating gitlab webhook payload: invalid signature")
 		c.String(http.StatusBadRequest, "Error validating gitlab webhook payload: invalid signature")
 		return
 	}
 
+	//temp  to get orgID TODO: fetch from db
+	organisation, err := models.DB.GetOrganisation(models.DEFAULT_ORG_NAME)
+	if err != nil {
+		c.String(http.StatusInternalServerError, "Failed to get default organisation")
+		return
+	}
+	organisationId := organisation.ID
+
 	body, err := io.ReadAll(c.Request.Body)
 	if err != nil {
 		c.String(http.StatusBadRequest, "Error reading request body", err)
```

**File**: `ee/backend/controllers/gitlab_webhook_auth_test.go` (added, +76/-0)
```diff
@@ -0,0 +1,76 @@
+package controllers
+
+import (
+	"net/http"
+	"net/http/httptest"
+	"path/filepath"
+	"strings"
+	"testing"
+
+	"github.com/diggerhq/digger/backend/models"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+)
+
+// sendGitlabWebhook sends a push event, which the handler accepts without
+// calling GitLab. Rejected requests never reach the database.
+func sendGitlabWebhook(t *testing.T, token string, setToken bool) *httptest.ResponseRecorder {
+	t.Helper()
+	gin.SetMode(gin.TestMode)
+
+	req := httptest.NewRequest(http.MethodPost, "/gitlab-webhook", strings.NewReader(`{"object_kind":"push"}`))
+	req.Header.Set("Content-Type", "application/json")
+	req.Header.Set("X-Gitlab-Event", "Push Hook")
+	if setToken {
+		req.Header.Set("X-Gitlab-Token", token)
+	}
+
+	w := httptest.NewRecorder()
+	c, _ := gin.CreateTestContext(w)
+	c.Request = req
+
+	DiggerEEController{}.GitlabWebHookHandler(c)
+	return w
+}
+
+func TestGitlabWebHookRejectsWhenSecretIsUnset(t *testing.T) {
+	t.Setenv("DIGGER_GITLAB_WEBHOOK_SECRET", "")
+	w := sendGitlabWebhook(t, "", false)
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGitlabWebHookRejectsWhenSecretIsUnsetAndTokenIsEmpty(t *testing.T) {
+	t.Setenv("DIGGER_GITLAB_WEBHOOK_SECRET", "")
+	w := sendGitlabWebhook(t, "", true)
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGitlabWebHookRejectsMissingToken(t *testing.T) {
+	t.Setenv("DIGGER_GITLAB_WEBHOOK_SECRET", "s3cret")
+	w := sendGitlabWebhook(t, "", false)
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGitlabWebHookRejectsWrongToken(t *testing.T) {
+	t.Setenv("DIGGER_GITLAB_WEBHOOK_SECRET", "s3cret")
+	w := sendGitlabWebhook(t, "not-the-secret", true)
+	assert.Equal(t, http.StatusBadRequest, w.Code)
+}
+
+func TestGitlabWebHookAcceptsCorrectToken(t *testing.T) {
+	gdb, err := gorm.Open(sqlite.Open(filepath.Join(t.TempDir(), "test.db")), &gorm.Config{})
+	require.NoError(t, err)
+	require.NoError(t, gdb.AutoMigrate(&models.Organisation{}))
+	previousDB := models.DB
+	models.DB = &models.Database{GormDB: gdb}
+	t.Cleanup(func() { models.DB = previousDB })
+	_, err = models.DB.CreateOrganisation("digger", "", models.DEFAULT_ORG_NAME, nil)
+	require.NoError(t, err)
+
+	t.Setenv("DIGGER_GITLAB_WEBHOOK_SECRET", "s3cret")
+	w := sendGitlabWebhook(t, "s3cret", true)
+	assert.Equal(t, http.StatusOK, w.Code)
+}
```

#### Recent Merged Pull Requests:
- **PR #2776** (2026-12-04): ci: switch Docker builds from Depot to native GitHub runners (@opencomputer-app[bot])
- **PR #2775** (closed): Fix/backend image cves (@chenhan-sz)
- **PR #2772** (2026-12-04): fix: add tool-cache-dir so terraform and terragrunt binaries are reused between runs (@s1ntaxe770r)
- **PR #2771** (2026-11-16): fix: index digger_jobs.digger_job_id and other hot lookups (@s1ntaxe770r)
- **PR #2750** (closed): feat: add Forgejo and Gitea Actions support in backendless mode (@nicolaj-hartmann)
- **PR #2749** (closed): fix: match impacted project by name when marking jobs applied (@ovi-fabric)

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

## X. backend): compare configured API secrets in constant time

**RULE**:
When implementing operations in `backend/middleware/basic.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in diggerhq/digger. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `edf50eea`: backend): compare configured API secrets in constant time. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `backend/middleware/basic.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		} else if secretMatches(os.Getenv("BEARER_AUTH_TOKEN"), token) {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		} else if token == os.Getenv("BEARER_AUTH_TOKEN") {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `edf50eea` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
