# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: librechat-ai-librechat-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "librechat-ai-librechat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T14:38:51.411Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-librechat-ai-librechat-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [librechat-ai-librechat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T14:38:51.411Z`  
> **Learning ID**: `LEARN-EVO-librechat-ai-librechat-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from librechat-ai-librechat-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/librechat-ai-librechat-learnings.md`  
> **Source**: github ([https://github.com/LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat))  
> **Source Version**: `bb99552a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T14:38:44.910Z  
> **Learning ID**: `learn-github-librechat-ai-librechat`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): LibreChat-AI/LibreChat

> **Canonical Artifact**: `07_PROJECT_LEARNING/librechat-ai-librechat-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T14:34:45.770Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `LibreChat-AI/LibreChat`
- **Description**: The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory, Projects, Scheduled Chats, Agent Channels, multimodal chat, Voice & Image Generation, and secure multi-user access. Every AI for Everyone.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 47758 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `api/app/clients/tools/util/fileSearch.js`
```
const axios = require('axios');
const { logger } = require('@librechat/data-schemas');
const { tool } = require('@librechat/agents/langchain/tools');
const {
  logAxiosError,
  selectFileCitationSources,
  generateShortLivedToken,
  executeFileSearchQuery,
} = require('@librechat/api');
const { Tools, EToolResources } = require('librechat-data-provider');
const { filterFilesByAgentAccess } = require('~/server/services/Files/permissions');
const { getFiles } = require('~/models');

const fileSearchJsonSchema = {
  type: 'object',
  properties: {
    query: {
      type: 'string',
      description:
        "A natural language query to search for relevant information in the files. Be specific and use keywords related to the information you're looking for. The query will be used for semantic similarity matching against the file contents.",
    },
  },
  required: ['query'],
};

/**
 *
 * @param {Object} options
 * @param {ServerRequest} options.req
 * @param {Agent['tool_resources']} options.tool_resources
 * @param {string} [options.agentId] - The agent ID for file access control
 * @param {string} [options.agentResourceType] - Permission resource type for the authorized agent route
 * @returns {Promise<{
 *   files: Array<{ file_id: string; filename: string; fromAgent: boolean }>,
 *   toolContext: string
 * }>}
 */
const primeFiles = async (options) => {
  const { tool_resources, req, agentId, agentResourceType } = options;
  const file_ids = tool_resources?.[EToolResources.file_search]?.file_ids ?? [];
  const agentResourceIds = new Set(file_ids);
  const resourceFiles = tool_resources?.[EToolResources.file_search]?.files ?? [];

  // Get all files first
  const allFiles = (await getFiles({ file_id: { $in: file_ids } }, null, { text: 0 })) ?? [];

  // Filter by access if user and agent are provided
  let dbFiles;
  if (req?.user?.id && agentId) {
    dbFiles = await filterFilesByAgentAccess({
      files: allFiles,
      userId: req.user.id,
      role: req.user.role,
      agentId,
      resourceType: agentResourceType,
    });
  } else {
    dbFiles = allFiles;
  }

  dbFiles = dbFiles.concat(resourceFiles);

  let toolContext = `- Note: Semantic search is available through the ${Tools.file_search} tool but no files are currently loaded. Request the user to upload documents to search through.`;

  const files = [];
  for (let i = 0; i < dbFiles.length; i++) {
    const file = dbFiles[i];
    if (!file) {
      continue;
    }
    if (i === 0) {
      toolContext = `- Note: Use the ${Tools.file_search} tool to find relevant information within:`;
    }
    toolContext += `\n\t- ${file.filename}${
      agentResourceIds.has(file.file_id) ? '' : ' (just attached by user)'
    }`;
    files.push({
      file_id: file.file_id,
      filename: file.filename,
      fromAgent: agentResourceIds.has(file.file_id),
    });
  }

  return { files, toolContext };
};

/**
 *
 * @param {Object} options
 * @param {AppConfig} [options.appConfig]
 * @param {string} options.userId
 * @param {Array<{ file_id: string; filename: string; fromAgent?: boolean }>} options.files
 * @param {string} [options.entity_id]
 * @param {boolean} [options.fileCitations=false] - Whether to include citation instructions
 * @returns
 */
const createFileSearchTool = async ({
  userId,
  files,
  entity_id,
  fileCitations = false,
  appConfig,
}) => {
  return tool(
    ({ query }) =>
      executeFileSearchQuery({
        query,
        userId,
        files,
        entity_id,
        fileCitations,
        appConfig,
        ragApiUrl: process.env.RAG_API_URL,
        httpClient: axios,
        generateShortLivedToken,
        logAxiosError,
        selectFileCitationSources,
        logger,
      }),
    {
      name: Tools.file_search,
      responseFormat: 'content_and_artifact',
      description: `Performs semantic search across attached "${Tools.file_search}" documents using natural language queries. This tool analyzes the content of uploaded files to find relevant information, quotes, and passages that best match your query. Use this to extract specific information or find relevant sections within the available documents.${
        fileCitations
          ? `

**CITE FILE SEARCH RESULTS:**
Use the EXACT anchor markers shown below (copy them verbatim) immediately after statements derived from file content. Reference the filename in your text:
- File citation: "The document.pdf states that... \\ue202turn0file0"  
- Page reference: "According to report.docx... \\ue202turn0file1"
- Multi-file: "Multiple sources confirm... \\ue200\\ue202turn0file0\\ue202turn0file1\\ue201"

**CRITICAL:** Output these escape sequences EXACTLY as shown (e.g., \\ue202turn0file0). Do NOT substitute with other characters like † or similar symbols.
**ALWAYS mention the filename in your text before the citation marker. NEVER use markdown links or footnotes.**`
          : ''
      }`,
      schema: fileSearchJsonSchema,
    },
  );
};

module.exports = { createFileSearchTool, primeFiles, fileSearchJsonSchema };

```

### Core Architecture Module: `api/app/clients/tools/util/handleTools.js`
```
const { logger, getTenantId } = require('@librechat/data-schemas');
const { Calculator, createSearchTool, createCodeExecutionTool } = require('@librechat/agents');
const {
  checkAccess,
  createGitHubCompareTool,
  getProxyDispatcher,
  toolkitParent,
  toolRolePermissions,
  checkToolRolePermission,
  createSafeUser,
  loadMCPTools,
  createAuthIdentityContext,
  selectMCPUpstreamTokenProvider,
  mcpToolPattern,
  loadWebSearchAuth,
  splitMCPToolKey,
  buildServerNameAliases,
  findShadowedServerNames,
  isNormalizationSensitiveName,
  buildInlineMemoryTool,
  getCodeApiAuthHeaders,
  buildImageToolContext,
  SET_MEMORY_TOOL_NAME,
  buildWebSearchContext,
  DELETE_MEMORY_TOOL_NAME,
  createAskUserQuestionTool,
  ASK_USER_QUESTION_TOOL_NAME,
  resolveWebSearchSSRFAgents,
  buildWebSearchDynamicContext,
  codeExecutionAuthHeaders,
  getCodeFileLocation,
  withRequestCodeInputs,
  resolveAgentCodeExecution,
  resolveMCPClientCapabilityProfile,
  setMissingCodeFilesContext,
} = require('@librechat/api');
const {
  AuthType,
  Tools,
  Constants,
  Permissions,
  EToolResources,
  PermissionTypes,
  AgentCapabilities,
  resolveMCPAppsPolicy,
} = require('librechat-data-provider');
const {
  manifestToolMap,
  // Basic Tools
  GoogleSearchAPI,
  // Structured Tools
  FluxAPI,
  OpenWeather,
  StructuredSD,
  StructuredACS,
  TraversaalSearch,
  StructuredWolfram,
  TavilySearchResults,
  createGeminiImageTool,
  createOpenAIImageTools,
} = require('../');
const {
  createMCPTool,
  createMCPTools,
  createMCPPermissionContext,
  resolveMcpServerContext,
  resolveCollisionAuditNames,
} = require('~/server/services/MCP');
const { getMCPRequestContext } = require('~/server/services/MCPRequestContext');
const { createOpenIDSessionTokenProvider } = require('~/server/services/OpenIDSessionRefresh');
const { createFileSearchTool, primeFiles: primeSearchFiles } = require('./fileSearch');
const { primeFiles: primeCodeFiles } = require('~/server/services/Files/Code/process');
const { loadAuthValues } = require('~/server/services/Tools/credentials');
const { getMCPServerTools, checkCapability } = require('~/server/services/Config');
const { getMCPServersRegistry } = require('~/config');
const { getRoleByName, setMemory, deleteMemory, getFormattedMemories } = require('~/models');

/** @typedef {typeof import('@librechat/agents/langchain/tools').Tool} ToolConstructor */
/** @typedef {import('@librechat/agents/langchain/tools').Tool} Tool */

/**
 * Initializes a tool with authentication values for the given user, supporting alternate authentication fields.
 * Authentication fields can have alternates separated by "||", and the first defined variable will be used.
 *
 * @param {string} userId The user ID for which the tool is being loaded.
 * @param {Array<string>} authFields Array of strings representing the authentication fields. Supports alternate fields delimited by "||".
 * @param {ToolConstructor} ToolConstructor The constructor function for the tool to be initialized.
 * @param {Object} options Optional parameters to be passed to the tool constructor alongside authentication values.
 * @returns {() => Promise<Tool>} An Async function that, when called, asynchronously initializes and returns an instance of the tool with authentication.
 */
const loadToolWithAuth = (userId, authFields, ToolConstructor, options = {}) => {
  return async function () {
    const authValues = await loadAuthValues({ userId, authFields });
    const userProvidedAuthFields = new Set(
      authFields
        .flatMap((authField) => authField.split('||'))
        .filter((authField) => {
          const value = process.env[authField];
          return !value || value.trim() === '' || value === AuthType.USER_PROVIDED;
        }),
    );
    return new ToolConstructor({
      ...options,
      ...authValues,
      userId,
      userProvidedAuthFields,
    });
  };
};

/**
 * @param {string} toolKey
 * @returns {Array<string>}
 */
const getAuthFields = (toolKey) => {
  return manifestToolMap[toolKey]?.authConfig.map((auth) => auth.authField) ?? [];
};

/**
 *
 * @param {object} params
 * @param {string} params.user
 * @param {Record<string, Record<string, string>>} [object.userMCPAuthMap]
 * @param {AbortSignal} [object.signal]
 * @param {Pick<Agent, 'id' | 'provider' | 'model'>} [params.agent]
 * @param {string} [params.model]
 * @param {EModelEndpoint} [params.endpoint]
 * @param {LoadToolOptions} [params.options]
 * @param {boolean} [params.useSpecs]
 * @param {Array<string>} params.tools
 * @param {boolean} [params.returnMap]
 * @param {AppConfig['webSearch']} [params.webSearch]
 * @param {AppConfig['fileStrategy']} [params.fileStrategy]
 * @param {AppConfig['imageOutputType']} [params.imageOutputType]
 * @returns {Promise<{ loadedTools: Tool[], toolContextMap: Object<string, any>, dynamicToolContextMap?: Object<string, any> } | Record<string,Tool>>}
 */
const loadTools = async ({
  user,
  agent,
  model,
  signal,
  endpoint,
  userMCPAuthMap,
  tools = [],
  options = {},
  returnMap = false,
  webSearch,
  fileStrategy,
  imageOutputType,
}) => {
  const toolConstructors = {
    flux: FluxAPI,
    calculator: Calculator,
    google: GoogleSearchAPI,
    open_weather: OpenWeather,
    wolfram: StructuredWolfram,
    'stable-diffusion': StructuredSD,
    'azure-ai-search': StructuredACS,
    traversaal_search: TraversaalSearch,
    tavily_search_results_json: TavilySearchResults,
  };

  const customConstructors = {
    github_compare: () =>
      createGitHubCompareTool({
        config: options.req?.config?.githubCompare,
        toolRegistry: options.toolRegistry,
        fetch,
        getDispatcher: getProxyDispatcher,
      }),
    image_gen_oai: async (_toolContextMap, dynamicToolContextMap) => {
      const authFields = getAuthFields('image_gen_oai');
      const authValues = await loadAuthValues({ userId: user, authFields });
      const imageFiles = options.tool_resources?.[EToolResources.image_edit]?.files ?? [];
      const toolContext = buildImageToolContext({
        imageFiles,
        toolName: `${EToolResources.image_edit}_oai`,
        contextDescription: 'image editing',
      });
      if (toolContext) {
        dynamicToolContextMap.image_edit_oai = toolContext;
      }
      return createOpenAIImageTools({
        ...authValues,
        isAgent: !!agent,
        req: options.req,
        imageOutputType,
        fileStrategy,
        imageFiles,
      });
    },
    gemini_image_gen: async (_toolContextMap, dynamicToolContextMap) => {
      const authFields = getAuthFields('gemini_image_gen');
      const authValues = await loadAuthValues({ userId: user, authFields, throwError: false });
      const imageFiles = options.tool_resources?.[EToolResources.image_edit]?.files ?? [];
      const toolContext = buildImageToolContext({
        imageFiles,
        toolName: 'gemini_image_gen',
        contextDescription: 'image context',
      });
      if (toolContext) {
        dynamicToolContextMap.gemini_image_gen = toolContext;
      }
      return createGeminiImageTool({
        ...authValues,
        isAgent: !!agent,
        req: options.req,
        imageFiles,
        userId: user,
        fileStrategy,
      });
    },
  };

  const requestedTools = {};
  const hasMCPTools = tools.some((toolName) => toolName && mcpToolPattern.test(toolName));
  const mcpPermissionContext =
    options.mcpPermissionContext ?? createMCPPermissionContext(options.req);
  const canUseMCP = hasMCPTools
    ? await mcpPermissionContext.canUseServers(options.req?.user)
    : true;
  let loggedMCPDenied = false;

  /** @type {ImageGenOptions} */
  const imageGenOptions = {
    isAgent: !!agent,
    req: options.req,
    fileStrategy,
    processFileURL: options.processFileURL,
    returnMetadata: options.returnMetadata,
    uploadImageBuffer: options.uploadImageBuffer,
  };

  const timeoutOptions = { timeouts: options.req?.config?.timeouts };

  const toolOptions = {
    google: timeoutOptions,
    wolfram: timeoutOptions,
    open_weather: timeoutOptions,
    traversaal_search: timeoutOptions,
    tavily_search_results_json: timeoutOptions,
    flux: imageGenOptions,
    'stable-diffusion': imageGenOptions,
    gemini_image_gen: imageGenOptions,
  };

  /** @type {Record<string, string>} */
  const toolContextMap = {};
  /** @type {Record<string, string>} */
  const dynamicToolContextMap = {};
  /**
   * @type {import('@librechat/agents').CodeEnvFile[] | undefined}
   * Captured by the `execute_code` factory when files are primed. Surfaced
   * out of `loadTools` so client.js can seed `Graph.sessions[EXECUTE_CODE]`
   * before run start — without that seed, the first `execute_code` /
   * `bash_tool` call lands with empty `_injected_files` and the sandbox
   * can't see the prior turn's generated artifacts.
   */
  let primedCodeFiles;
  const requestedMCPTools = {};

  /** Resolve config-source servers for the current user/tenant context */
  let configServers;
  /** All configured names, in the normalized form tool keys carry */
  let mcpServerNames = [];
  /** All configured names in raw config form, for normalized→raw resolution */
  let mcpRawServerNames = [];
  if (hasMCPTools && canUseMCP) {
    /** Reuse the caller's context when it already resolved one, so the chat
     *  startup path reads the request app config once. */
    ({
      configServers,
      serverNames: mcpServerNames,
      rawServerNames: mcpRawServerNames = [],
    } = options.mcpServerContext ?? (await resolveMcpServerContext(options.req)));
  }
  /**
   * Collision guards need the FULL accessible set (operator + user DB): a
   * cross-tier collision (DB `foo` vs operator `foo!`) is invisible to the
   * operator-config names alone. The caller's heal may have already fetched
   * it (threaded via `mcpServerContext.accessibleServerNames`); otherwise it
   * is fetched ONLY when a configured name actually needs normalizing. When
   * the full set was needed but unavai
```

### Core Architecture Module: `api/app/clients/tools/util/index.js`
```
const { loadTools } = require('./handleTools');

module.exports = {
  loadTools,
};

```

### Core Architecture Module: `api/db/utils.js`
```
const { logger, buildRetentionVisibilityFilter } = require('@librechat/data-schemas');

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

/**
 * Batch update documents in chunks to avoid timeouts on weak instances
 * @param {mongoose.Collection} collection - MongoDB collection
 * @returns {Promise<number>} - Total modified count
 * @throws {Error} - Throws if database operations fail (e.g., network issues, connection loss, permission problems)
 */
async function batchResetMeiliFlags(collection) {
  const DEFAULT_BATCH_SIZE = 1000;

  let BATCH_SIZE = parseEnvInt('MEILI_SYNC_BATCH_SIZE', DEFAULT_BATCH_SIZE);
  if (BATCH_SIZE === 0) {
    logger.warn(
      `[batchResetMeiliFlags] MEILI_SYNC_BATCH_SIZE cannot be 0. Using default: ${DEFAULT_BATCH_SIZE}`,
    );
    BATCH_SIZE = DEFAULT_BATCH_SIZE;
  }

  const BATCH_DELAY_MS = parseEnvInt('MEILI_SYNC_DELAY_MS', 100);
  let totalModified = 0;
  let hasMore = true;

  try {
    while (hasMore) {
      const docs = await collection
        .find(
          { ...buildRetentionVisibilityFilter(), _meiliIndex: { $ne: false } },
          { projection: { _id: 1 } },
        )
        .limit(BATCH_SIZE)
        .toArray();

      if (docs.length === 0) {
        break;
      }

      const ids = docs.map((doc) => doc._id);
      const result = await collection.updateMany(
        { _id: { $in: ids } },
        { $set: { _meiliIndex: false } },
      );

      totalModified += result.modifiedCount;
      process.stdout.write(
        `\r  Updating ${collection.collectionName}: ${totalModified} documents...`,
      );

      if (docs.length < BATCH_SIZE) {
        hasMore = false;
      }

      if (hasMore && BATCH_DELAY_MS > 0) {
        await sleep(BATCH_DELAY_MS);
      }
    }

    return totalModified;
  } catch (error) {
    throw new Error(
      `Failed to batch reset Meili flags for collection '${collection.collectionName}' after processing ${totalModified} documents: ${error.message}`,
    );
  }
}

/**
 * Parse and validate an environment variable as a positive integer
 * @param {string} varName - Environment variable name
 * @param {number} defaultValue - Default value to use if invalid or missing
 * @returns {number} - Parsed value or default
 */
function parseEnvInt(varName, defaultValue) {
  const value = process.env[varName];
  if (!value) {
    return defaultValue;
  }

  const parsed = parseInt(value, 10);
  if (isNaN(parsed) || parsed < 0) {
    logger.warn(
      `[batchResetMeiliFlags] Invalid value for ${varName}="${value}". Expected a positive integer. Using default: ${defaultValue}`,
    );
    return defaultValue;
  }

  return parsed;
}

module.exports = {
  batchResetMeiliFlags,
};

```

### Core Architecture Module: `api/server/controllers/SkillStatesController.js`
```
const mongoose = require('mongoose');
const { logger, filterExistingSkillIds } = require('@librechat/data-schemas');
const {
  MAX_SKILL_STATES,
  toSkillStatesRecord,
  validateSkillStatesPayload,
  pruneOrphanSkillStates,
  getDeploymentSkillIds,
  mergeDeploymentSkillIds,
} = require('@librechat/api');
const { ResourceType, PermissionBits } = require('librechat-data-provider');
const { findAccessibleResources } = require('~/server/services/PermissionService');
const { updateUser, getUserById } = require('~/models');

/** Builds the injected deps for `pruneOrphanSkillStates` from live models. */
function buildPruneDeps(user) {
  return {
    findExistingSkillIds: async (validIds) => {
      const Skill = mongoose.models.Skill;
      if (!Skill) {
        return validIds;
      }
      const deploymentIds = new Set(getDeploymentSkillIds().map((id) => id.toString()));
      return filterExistingSkillIds(mongoose, validIds, (id) => deploymentIds.has(id));
    },
    findAccessibleSkillIds: async () =>
      mergeDeploymentSkillIds(
        await findAccessibleResources({
          userId: user.id,
          role: user.role,
          resourceType: ResourceType.SKILL,
          requiredPermissions: PermissionBits.VIEW,
        }),
      ),
  };
}

const getSkillStatesController = async (req, res) => {
  try {
    const userId = req.user.id;
    const user = await getUserById(userId, 'skillStates');

    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    const states = toSkillStatesRecord(user.skillStates);
    const pruned = await pruneOrphanSkillStates(states, buildPruneDeps(req.user));
    return res.status(200).json(pruned);
  } catch (error) {
    logger.error('[SkillStatesController] Error fetching skill states:', error);
    return res.status(500).json({ message: 'Internal server error' });
  }
};

const updateSkillStatesController = async (req, res) => {
  try {
    const { skillStates } = req.body;

    const validationError = validateSkillStatesPayload(skillStates);
    if (validationError) {
      const { message, code, limit } = validationError;
      const payload = { message };
      if (code) payload.code = code;
      if (limit != null) payload.limit = limit;
      return res.status(400).json(payload);
    }

    const pruned = await pruneOrphanSkillStates(skillStates, buildPruneDeps(req.user));

    if (Object.keys(pruned).length > MAX_SKILL_STATES) {
      return res.status(400).json({
        code: 'MAX_SKILL_STATES_EXCEEDED',
        message: `Maximum ${MAX_SKILL_STATES} skill state overrides allowed`,
        limit: MAX_SKILL_STATES,
      });
    }

    const user = await updateUser(req.user.id, { skillStates: pruned });

    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    return res.status(200).json(toSkillStatesRecord(user.skillStates));
  } catch (error) {
    logger.error('[SkillStatesController] Error updating skill states:', error);
    return res.status(500).json({ message: 'Internal server error' });
  }
};

module.exports = {
  getSkillStatesController,
  updateSkillStatesController,
};

```

### Core Architecture Module: `api/server/controllers/agents/queuedTurns.js`
```
const {
  createAgentQueuedTurnEnqueueHandlers,
  handleAgentQueuedTurnList,
  handleAgentQueuedTurnCancel,
} = require('@librechat/api');
const { logger } = require('@librechat/data-schemas');
const db = require('~/models');
const { createAgentAccessCheck } = require('./steer');
const dependencies = (req) => {
  /** Keep trigger-service composition lazy so importing the route for unrelated
   * middleware probes does not initialize or require the worker graph. */
  const {
    scheduleAgentQueuedTurn,
    cancelAgentQueuedTurn,
  } = require('~/server/services/Agents/triggers');
  return {
    methods: db,
    lifecycle: {
      schedule: scheduleAgentQueuedTurn,
      cancel: cancelAgentQueuedTurn,
    },
    getFiles: db.getFiles,
    updateFilesUsage: db.updateFilesUsage,
    checkAgentAccess: createAgentAccessCheck(req),
    isPrincipalActive: db.isAgentTriggerPrincipalActive,
  };
};

const send = (res, result) => res.status(result.status).json(result.body);

const { enqueue: AgentQueuedTurnEnqueueController, enqueueV2: AgentQueuedTurnEnqueueV2Controller } =
  createAgentQueuedTurnEnqueueHandlers(dependencies);

const AgentQueuedTurnListController = async (req, res) => {
  try {
    return send(
      res,
      await handleAgentQueuedTurnList(
        req.user ?? {},
        req.query?.conversationId,
        dependencies(req),
        req.query?.clientRequestIds,
      ),
    );
  } catch (error) {
    logger.error('[AgentQueuedTurns] Failed to list turns', error);
    return res.status(500).json({ code: 'QUEUED_TURN_LIST_FAILED' });
  }
};

const AgentQueuedTurnCancelController = async (req, res) => {
  try {
    return send(
      res,
      await handleAgentQueuedTurnCancel(
        req.user ?? {},
        req.params?.queuedTurnId,
        dependencies(req),
      ),
    );
  } catch (error) {
    logger.error('[AgentQueuedTurns] Failed to cancel turn', error);
    return res.status(500).json({ code: 'QUEUED_TURN_CANCEL_FAILED' });
  }
};

module.exports = {
  AgentQueuedTurnEnqueueController,
  AgentQueuedTurnEnqueueV2Controller,
  AgentQueuedTurnListController,
  AgentQueuedTurnCancelController,
};

```

### Core Architecture Module: `api/server/utils/fallback.js`
```
/** Static asset extensions that must 404 when missing — serving the SPA's
 * index.html for them breaks strict MIME checks and poisons SW/browser caches. */
const STATIC_ASSET_EXT =
  /\.(?:js|mjs|css|map|json|wasm|webmanifest|png|jpe?g|gif|svg|ico|webp|avif|woff2?|ttf|otf|eot)$/i;

/**
 * Creates the SPA fallback middleware: serves index.html for unmatched
 * routes while returning 404 for missing static assets.
 * @param {(req: import('express').Request, res: import('express').Response) => void} sendIndexHtml
 */
function createSpaFallback(sendIndexHtml) {
  return (req, res) => {
    if (STATIC_ASSET_EXT.test(req.path)) {
      return res.status(404).end();
    }
    return sendIndexHtml(req, res);
  };
}

module.exports = createSpaFallback;

```

### Core Architecture Module: `api/server/utils/files.js`
```
const sharp = require('sharp');

/**
 * Determines the file type of a buffer
 * @param {Buffer} dataBuffer
 * @param {boolean} [returnFileType=false] - Optional. If true, returns the file type instead of the file extension.
 * @returns {Promise<string|null|import('file-type').FileTypeResult>} - Returns the file extension if found, else null
 * */
const determineFileType = async (dataBuffer, returnFileType) => {
  const fileType = await import('file-type');
  const type = await fileType.fileTypeFromBuffer(dataBuffer);
  if (returnFileType) {
    return type;
  }
  return type ? type.ext : null; // Returns extension if found, else null
};

/**
 * Get buffer metadata
 * @param {Buffer} buffer
 * @returns {Promise<{ bytes: number, type: string, dimensions: Record<string, number>, extension: string}>}
 */
const getBufferMetadata = async (buffer) => {
  const fileType = await determineFileType(buffer, true);
  const bytes = buffer.length;
  let extension = fileType ? fileType.ext : 'unknown';

  /** @type {Record<string, number>} */
  let dimensions = {};

  if (fileType && fileType.mime.startsWith('image/') && extension !== 'unknown') {
    const imageMetadata = await sharp(buffer).metadata();
    dimensions = {
      width: imageMetadata.width,
      height: imageMetadata.height,
    };
  }

  return {
    bytes,
    type: fileType?.mime ?? 'unknown',
    dimensions,
    extension,
  };
};

/**
 * Removes UUID prefix from filename for clean display
 * Pattern: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx__filename.ext
 * @param {string} fileName - The filename to clean
 * @returns {string} - The cleaned filename without UUID prefix
 */
const cleanFileName = (fileName) => {
  if (!fileName) {
    return fileName;
  }

  // Remove UUID pattern: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx__
  const cleaned = fileName.replace(
    /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}__/i,
    '',
  );

  return cleaned;
};

const encodeRFC5987ValueChars = (value) =>
  encodeURIComponent(value).replace(
    /['()*]/g,
    (char) => `%${char.charCodeAt(0).toString(16).toUpperCase()}`,
  );

const getAsciiFilenameFallback = (fileName) => {
  const fallback = fileName
    .normalize('NFKD')
    .replace(/[^\x20-\x7e]/g, '_')
    .replace(/["\\\r\n]/g, '_');

  return fallback || 'download';
};

const getContentDisposition = (fileName, disposition = 'attachment') => {
  const cleanedFilename = cleanFileName(fileName) || 'download';
  const asciiFallback = getAsciiFilenameFallback(cleanedFilename);
  const encodedFilename = encodeRFC5987ValueChars(cleanedFilename);

  return `${disposition}; filename="${asciiFallback}"; filename*=UTF-8''${encodedFilename}`;
};

module.exports = {
  determineFileType,
  getBufferMetadata,
  cleanFileName,
  getContentDisposition,
};

```

### Core Architecture Module: `api/server/utils/getFileStrategy.js`
```
const { FileSources, FileContext } = require('librechat-data-provider');

/**
 * Determines the appropriate file storage strategy based on file type and configuration.
 *
 * @param {AppConfig} appConfig - App configuration object containing fileStrategy and fileStrategies
 * @param {Object} options - File context options
 * @param {boolean} options.isAvatar - Whether this is an avatar upload
 * @param {boolean} options.isImage - Whether this is an image upload
 * @param {string} options.context - File context from FileContext enum
 * @returns {string} Storage strategy to use (e.g., FileSources.local, 's3', 'azure')
 *
 * @example
 * // Legacy single strategy
 * getFileStrategy({ fileStrategy: 's3' }) // Returns 's3'
 *
 * @example
 * // Granular strategies
 * getFileStrategy(
 *   {
 *     fileStrategy: 's3',
 *     fileStrategies: { avatar: FileSources.local, document: 's3' }
 *   },
 *   { isAvatar: true }
 * ) // Returns FileSources.local
 */
function getFileStrategy(appConfig, { isAvatar = false, isImage = false, context = null } = {}) {
  // Fallback to legacy single strategy if no granular config
  if (!appConfig?.fileStrategies) {
    return appConfig.fileStrategy || FileSources.local; // Default to FileSources.local if undefined
  }

  const strategies = appConfig.fileStrategies;
  const defaultStrategy = strategies.default || appConfig.fileStrategy || FileSources.local;

  // Priority order for strategy selection:
  // 1. Specific file type strategy
  // 2. Default strategy from fileStrategies
  // 3. Legacy fileStrategy
  // 4. FileSources.local as final fallback

  let selectedStrategy;

  if (isAvatar || context === FileContext.avatar) {
    selectedStrategy = strategies.avatar || defaultStrategy;
  } else if (context === FileContext.skill_file) {
    // Skill files: explicit skills strategy → fall back by type → default
    selectedStrategy =
      strategies.skills || (isImage ? strategies.image : strategies.document) || defaultStrategy;
  } else if (isImage || context === FileContext.image_generation) {
    selectedStrategy = strategies.image || defaultStrategy;
  } else {
    // All other files (documents, attachments, etc.)
    selectedStrategy = strategies.document || defaultStrategy;
  }

  return selectedStrategy || FileSources.local; // Final fallback to FileSources.local
}

module.exports = { getFileStrategy };

```

### Core Architecture Module: `api/server/utils/handleText.js`
```
const partialRight = require('lodash/partialRight');
const {
  Capabilities,
  EModelEndpoint,
  isAgentsEndpoint,
  isAssistantsEndpoint,
  defaultRetrievalModels,
  defaultAssistantsVersion,
  defaultAgentCapabilities,
} = require('librechat-data-provider');
const { sendEvent, isUserProvided } = require('@librechat/api');

const addSpaceIfNeeded = (text) => (text.length > 0 && !text.endsWith(' ') ? text + ' ' : text);

const base = { message: true, initial: true };
const createOnProgress = (
  { generation = '', onProgress: _onProgress } = {
    generation: '',
    onProgress: null,
  },
) => {
  let i = 0;
  let tokens = addSpaceIfNeeded(generation);

  const basePayload = Object.assign({}, base, { text: tokens || '' });

  const progressCallback = (chunk, { res, ...rest }) => {
    basePayload.text = basePayload.text + chunk;

    const payload = Object.assign({}, basePayload, rest);
    sendEvent(res, payload);
    if (_onProgress) {
      _onProgress(payload);
    }
    if (i === 0) {
      basePayload.initial = false;
    }
    i++;
  };

  const sendIntermediateMessage = (res, payload, extraTokens = '') => {
    basePayload.text = basePayload.text + extraTokens;
    const message = Object.assign({}, basePayload, payload);
    sendEvent(res, message);
    if (i === 0) {
      basePayload.initial = false;
    }
    i++;
  };

  const onProgress = (opts) => {
    return partialRight(progressCallback, opts);
  };

  const getPartialText = () => {
    return basePayload.text;
  };

  return { onProgress, getPartialText, sendIntermediateMessage };
};

/**
 * Generate the configuration for a given key and base URL.
 * @param {string} key
 * @param {string} [baseURL]
 * @param {string} [endpoint]
 * @returns {boolean | { userProvide: boolean, userProvideURL?: boolean }}
 */
function generateConfig(key, baseURL, endpoint) {
  if (!key) {
    return false;
  }

  /** @type {{ userProvide: boolean, userProvideURL?: boolean }} */
  const config = { userProvide: isUserProvided(key) };

  if (baseURL) {
    config.userProvideURL = isUserProvided(baseURL);
  }

  const assistants = isAssistantsEndpoint(endpoint);
  const agents = isAgentsEndpoint(endpoint);
  if (assistants) {
    config.retrievalModels = defaultRetrievalModels;
    config.capabilities = [
      Capabilities.code_interpreter,
      Capabilities.image_vision,
      Capabilities.retrieval,
      Capabilities.actions,
      Capabilities.tools,
    ];
  }

  if (agents) {
    config.capabilities = defaultAgentCapabilities;
  }

  if (assistants && endpoint === EModelEndpoint.azureAssistants) {
    config.version = defaultAssistantsVersion.azureAssistants;
  } else if (assistants) {
    config.version = defaultAssistantsVersion.assistants;
  }

  return config;
}

module.exports = {
  generateConfig,
  createOnProgress,
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #19351** (2026-12-02): **📥 feat: Start Agent Runs When a GitHub Issue Is Opened or Reopened**
  *Symptoms*: ## Summary  An agent subscribed to a GitHub repository can react to pull request activity, but nothing in the catalog fires when someone files an issue. So an agent cannot read new issues as they arrive to triage them. GitHub sends issue activity as `issues` webhook events. The catalog listed `issues` among the events it ignores, so those deliveries were dropped as unlisted.  This PR adds two event types, **An issue is opened on GitHub** (`github.issues.opened`) and **An issue is reopened on GitHub** (`github.issues.reopened`). They work like the pull request types:  - **Item:** an issue is its own item kind, keyed `github:issue:<repoId>#<number>`. Grouping by item, the gathering window and the run record work for it unchanged, and a pull request keeps its `github:pr:` key. - **Fields and conditions:** the usual GitHub fields (repository, actor, labels, title) apply, plus the issue body as text. The author's relation to the repository is kept only when the account that acted wrote the issue. A reopen by a maintainer therefore does not lend the maintainer's association to an outside author. - **Reply:** a run started by an issue posts its reply as a comment on that issue through the app connection. The agent is told that is where its reply goes. A reply that names a review thread is refused for an issue, since issues have none. Token connections still get no replies. - **Origin:** the conversation's origin chip reads "Issue opened" or "Issue reopened", followed by `repo#number

- **Issue #19347** (2026-12-02): **🛑 fix: Settle an Event Run That Stop Ended Before Its Answer Was Saved**
  *Symptoms*: ## What breaks  A person presses **Stop** in a Linear agent session while the agent is working. The generation ends and its partial reply is saved, but the session keeps showing "Working on it." and is never told "Stopped.". The run's row stays `started` until the stale-run sweep ends it as interrupted, 30 minutes later by default. The same happens when the owner presses Stop in the chat of any event subscription run.  Found in the live pass: LIB-10's session got the stop 0.3 s after its "Working on it." thought; `stopRequested` was set and the job was `aborted`, but the run was still `started` minutes later.  ## Why  When Stop wins the terminal claim before the response is saved, the chat route returns early and leaves the outcome to the Stop. `stopGeneration` settles a **schedule's** run itself (`acknowledgeScheduledStopPersistence` with `settle`). An **event subscription's** run is settled only by the request that runs it, so nothing settled it, and the reply-back (which posts "Stopped." for a stopped item) never ran.  ## After  On that path, the route hands the turn to `settleStoppedTurn` (`packages/api/src/agents/authority/settle.ts`). It reads the conversation's job back. Only when the job is still this generation and ended `aborted`, as Stop leaves it, does it settle the triggered run as `interrupted` with `Scheduled run was stopped`, which is recorded as `stopped`. The run's accounting then posts "Stopped." once. A replaced generation is still left to its winner: its 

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

### Incident Patch 1: `b2c8a9af` (2026-12-01)
**Commit Message**: 🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered (#19265)

**File**: `packages/api/src/agents/events/github/app.spec.ts` (modified, +33/-11)
```diff
@@ -1087,8 +1087,8 @@ describe('createApp webhook deliveries', () => {
       ok: true,
       value: {
         items: [
-          { id: 7001, guid: listed.guid, at, status: 502, again: false },
-          { id: 7002, guid: listed.guid, at, status: 202, again: true },
+          { id: '7001', guid: listed.guid, at, status: 502, again: false },
+          { id: '7002', guid: listed.guid, at, status: 202, again: true },
         ],
         next: null,
       },
@@ -1100,6 +1100,26 @@ describe('createApp webhook deliveries', () => {
     expect(exchanges()).toHaveLength(0);
   });
 
+  it('keeps an id past 2^53 exactly as GitHub wrote it', async () => {
+    const id = '3857169343074795521';
+    const text = JSON.stringify([listed]).replace('"id":7001', `"id":${id}`);
+    const { app } = harness({
+      permission: () =>
+        new Response(text, { status: 200, headers: { 'content-type': 'application/json' } }),
+    });
+    const reply = await app.deliveries();
+    expect(reply.ok && reply.value.items.map((item) => item.id)).toEqual([id]);
+    expect(String(JSON.parse(text)[0].id)).not.toBe(id);
+  });
+
+  it('asks for an attempt past 2^53 by its exact digits', async () => {
+    const { app, calls } = harness({ permission: () => json({}, 202) });
+    await expect(app.redeliver('3857169343074795521')).resolves.toEqual({ ok: true, value: true });
+    expect(calls[0].url).toBe(
+      'https://api.github.com/app/hook/deliveries/3857169343074795521/attempts',
+    );
+  });
+
   it('takes the next cursor from the Link header and sends it back encoded', async () => {
     const { app, calls } = harness({
       permission: () =>
@@ -1156,7 +1176,9 @@ describe('createApp webhook deliveries', () => {
   it.each([
     ['a list that is not one', { deliveries: [listed] }],
     ['an attempt without an id', [{ ...listed, id: undefined }]],
-    ['an id that is not a positive integer', [{ ...listed, id: '7001' }]],
+    ['an id written as text', [{ ...listed, id: '7001' }]],
+    ['an id that is not an integer', [{ ...listed, id: 7001.5 }]],
+    ['an id that is not positive', [{ ...listed, id: -7001 }]],
     ['a guid that is not text', [{ ...listed, guid: 7 }]],
     ['a guid that could not be one', [{ ...listed, guid: `${MARKER}/../x` }]],
     ['a time that does not parse', [{ ...listed, delivered_at: 'yesterday' }]],
@@ -1180,7 +1202,7 @@ describe('createApp webhook deliveries', () => {
 
   it('asks for one attempt again with the app token', async () => {
     const { app, calls, exchanges } = harness({ permission: () => json({}, 202) });
-    await expect(app.redeliver(7001)).resolves.toEqual({ ok: true, value: true });
+    await expect(app.redeliver('7001')).resolves.toEqual({ ok: true, value: true });
     expect(calls).toHaveLength(1);
     expect(calls[0].url).toBe('https://api.github.com/app/hook/deliveries/7001/attempts');
     expect(calls[0].method).toBe('POST');
@@ -1192,13 +1214,13 @@ describe('createApp webhook deliveries', () => {
     'answers no when GitHub will not send that one again (%i)',
     async (status) => {
       const { app } = harness({ permission: () => json({ message: MARKER }, status) });
-      await expect(app.redeliver(7001)).resolves.toEqual({ ok: true, value: false });
+      await expect(app.redeliver('7001')).resolves.toEqual({ ok: true, value: false });
     },
   );
 
   it('answers no, asking nothing, for an id that is not one', async () => {
     const { app, calls } = harness();
-    for (const id of [0, -1, 1.5, Number.NaN]) {
+    for (const id of ['0', '-1', '1.5', '', '07001', '1'.repeat(21), '7001/../x']) {
       await expect(app.redeliver(id)).resolves.toEqual({ ok: true, value: false });
     }
     expect(calls).toHaveLength(0);
@@ -1210,7 +1232,7 @@ describe('createApp webhook deliveries', () => {
   ] as const)('answers GitHub status %i as %s for both', async (status, code) => {
     const { app } = harness({ permission: () => json({ message: MARKER }, status) });
     await expect(app.deliveries()).resolves.toEqual({ ok: false, error: { code } });
-    await expect(app.redeliver(7001)).resolves.toEqual({ ok: false, error: { code } });
+    await expect(app.redeliver('7001')).resolves.toEqual({ ok: false, error: { code } });
   });
 
   it('answers a rate limit as limited with the wait GitHub asked for', async () => {
@@ -1219,20 +1241,20 @@ describe('createApp webhook deliveries', () => {
     });
     const limited = { ok: false, error: { code: 'limited', retryAfterMs: 30_000 } };
     await expect(app.deliveries()).resolves.toEqual(limited);
-    await expect(app.redeliver(7001)).resolves.toEqual(limited);
+    await expect(app.redeliver('7001')).resolves.toEqual(limited);
   });
 
   it('throws an outage for a server error or a request that fails', async () => {
     expect.hasAssertions();
     const down = harness({ permission: () => json({ message: MARKER }, 503) });
     await outage(down.app.deliveries(), 'upstream', 503);
-    await ou
```

**File**: `packages/api/src/agents/events/github/app.ts` (modified, +35/-8)
```diff
@@ -148,10 +148,10 @@ export interface App {
   deliveries(cursor?: string): Promise<Reply<Attempts>>;
   /**
    * Asks GitHub to attempt delivery `id` again; the new attempt reaches the webhook signed,
-   * like any other. `false` when GitHub will not, as for a delivery it no longer keeps.
-   * Rejects with a `GitHubError` when GitHub cannot be asked.
+   * like any other. `id` is the attempt's decimal digits, as listed. `false` when GitHub will not,
+   * as for a delivery it no longer keeps. Rejects with a `GitHubError` when GitHub cannot be asked.
    */
-  redeliver(id: number): Promise<Reply<boolean>>;
+  redeliver(id: string): Promise<Reply<boolean>>;
 }
 
 const REPO = /^[A-Za-z0-9_.-]{1,100}\/[A-Za-z0-9_.-]{1,100}$/;
@@ -185,6 +185,20 @@ const PAGES = 10;
 const GUID = /^[A-Za-z0-9-]{1,100}$/;
 /** A page's cursor: opaque, taken from GitHub's `Link` header and sent back URL-encoded. */
 const CURSOR = /^[\x21-\x7e]{1,512}$/;
+/** A delivery attempt's id, kept as its digits: GitHub's are past 2^53. */
+const DELIVERY = /^[1-9][0-9]{0,19}$/;
+
+/**
+ * A `JSON.parse` reviver that keeps each `id` as the digits it was written as. GitHub writes it as
+ * a number, so any other kind is dropped. Node 21 and later pass the text as `context.source`;
+ * without it the id is dropped too, so the entry is refused instead of naming a rounded neighbour.
+ */
+function digits(key: string, value: unknown, context?: { source?: string }): unknown {
+  if (key !== 'id') {
+    return value;
+  }
+  return typeof value === 'number' ? context?.source : undefined;
+}
 /** An authorization code as GitHub issues it. */
 const CODE = /^[A-Za-z0-9_-]{1,512}$/;
 /** The token endpoint's refusals of the code itself, which it answers with HTTP 200. */
@@ -288,6 +302,18 @@ export function createApp(config: AppConfig, deps: AppDeps): App {
     return response.json().catch(() => null);
   }
 
+  /**
+   * A reply's JSON with every `id` read as the digits GitHub sent, or `null` when it does not
+   * parse. Delivery ids are past `Number.MAX_SAFE_INTEGER`, which `JSON.parse` rounds to a
+   * neighbouring number; the reviver's `source` is the text before that rounding.
+   */
+  function exact(response: Response): Promise<unknown> {
+    return response
+      .text()
+      .then((text): unknown => JSON.parse(text, digits))
+      .catch(() => null);
+  }
+
   /** A limited reply starts a pause for the installation, so a burst does not keep asking. */
   async function limited(installation: number, response: Response): Promise<Failure | null> {
     const limit = await gitHubRateLimit(response);
@@ -476,6 +502,7 @@ export function createApp(config: AppConfig, deps: AppDeps): App {
   async function asApp<T>(
     path: string,
     parse: (body: unknown, response: Response) => T | null,
+    body: (response: Response) => Promise<unknown> = read,
   ): Promise<Reply<T>> {
     const response = await request(path, jwt(), 'GET');
     if (!response.ok) {
@@ -494,7 +521,7 @@ export function createApp(config: AppConfig, deps: AppDeps): App {
       }
       throw new GitHubError('upstream', response.status);
     }
-    const value = parse(await read(response), response);
+    const value = parse(await body(response), response);
     if (value == null) {
       throw new GitHubError('upstream', response.status);
     }
@@ -503,7 +530,7 @@ export function createApp(config: AppConfig, deps: AppDeps): App {
 
   /** One attempt as GitHub lists it, or `null` when it does not read as one. */
   function attempt(entry: unknown): Attempt | null {
-    if (!isRecord(entry) || !isId(entry.id)) {
+    if (!isRecord(entry) || typeof entry.id !== 'string' || !DELIVERY.test(entry.id)) {
       return null;
     }
     const { guid, delivered_at: delivered, status_code: status } = entry;
@@ -559,11 +586,11 @@ export function createApp(config: AppConfig, deps: AppDeps): App {
       return fail('missing');
     }
     const from = cursor == null ? '' : `&cursor=${encodeURIComponent(cursor)}`;
-    return asApp(`/app/hook/deliveries?per_page=${PAGE}${from}`, listed);
+    return asApp(`/app/hook/deliveries?per_page=${PAGE}${from}`, listed, exact);
   }
 
-  async function redeliver(id: number): Promise<Reply<boolean>> {
-    if (!isId(id)) {
+  async function redeliver(id: string): Promise<Reply<boolean>> {
+    if (!DELIVERY.test(id)) {
       return { ok: true, value: false };
     }
     const response = await request(`/app/hook/deliveries/${id}/attempts`, jwt(), 'POST');
```

**File**: `packages/api/src/agents/events/provider.ts` (modified, +6/-3)
```diff
@@ -177,8 +177,11 @@ export interface Watching {
 
 /** One attempt a provider made at delivering an event to the deployment's webhook. */
 export interface Attempt {
-  /** The attempt's own id, by which the provider is asked to make another. */
-  id: number;
+  /**
+   * The attempt's own id, by which the provider is asked to make another, as its decimal digits:
+   * GitHub's exceed `Number.MAX_SAFE_INTEGER`, so a number would name a different attempt.
+   */
+  id: string;
   /** The event's id, which every attempt at delivering it shares. */
   guid: string;
   /** When the attempt was made, in Unix milliseconds. */
@@ -200,7 +203,7 @@ export interface Redelivery {
   /** One page of the attempts the provider made at the webhook, newest first. */
   deliveries(cursor?: string): Promise<Reply<Attempts>>;
   /** Asks for attempt `id` again; `false` when the provider will not, as for one it no longer keeps. */
-  redeliver(id: number): Promise<Reply<boolean>>;
+  redeliver(id: string): Promise<Reply<boolean>>;
 }
 
 /** What a setup's callback handed back, once it reads. Opaque outside the provider. */
```

**File**: `packages/api/src/agents/events/redeliver.spec.ts` (modified, +90/-24)
```diff
@@ -10,6 +10,10 @@ import { createProviders } from './providers';
 const START = Date.UTC(2026, 10, 23, 12, 0, 0);
 const MINUTE = 60_000;
 const HOUR = 3_600_000;
+/** Delivery ids the size GitHub issues, past `Number.MAX_SAFE_INTEGER`. */
+const BIG = '3857169343074795521';
+const BIG_NEXT = '3857169343074795523';
+const BIG_OK = '3857168887149756417';
 /** Text a reply or an exception carries that must never reach a log. */
 const MARKER = 'marker-9d2f41';
 const SECRET = 'whsec-example-0123456789abcdef';
@@ -48,8 +52,20 @@ function json(body: unknown, status = 200, headers: Record<string, string> = {})
 
 const RULE: Rule = { now: START, lookbackMs: 72 * HOUR, intervalMs: 15 * MINUTE, attempts: 3 };
 
-function attempt(row: Partial<Attempt> & { id: number }): Attempt {
-  return { guid: `guid-${row.id}`, at: START - HOUR, status: 503, again: false, ...row };
+function attempt(row: Partial<Omit<Attempt, 'id'>> & { id: number }): Attempt {
+  return {
+    guid: `guid-${row.id}`,
+    at: START - HOUR,
+    status: 503,
+    again: false,
+    ...row,
+    id: String(row.id),
+  };
+}
+
+/** `pick`, with the small ids these cases use read back as numbers. */
+function picked(items: Attempt[], rule: Rule): number[] {
+  return pick(items, rule).map(Number);
 }
 
 interface Options {
@@ -181,17 +197,17 @@ afterEach(() => {
 
 describe('pick', () => {
   it('asks once for an event whose only attempt the receiver failed', () => {
-    expect(pick([attempt({ id: 1 })], RULE)).toEqual([1]);
+    expect(picked([attempt({ id: 1 })], RULE)).toEqual([1]);
   });
 
   it.each([500, 502, 503, 504, 0])('counts status %i as a failure of the receiver', (status) => {
-    expect(pick([attempt({ id: 1, status })], RULE)).toEqual([1]);
+    expect(picked([attempt({ id: 1, status })], RULE)).toEqual([1]);
   });
 
   it.each([200, 202, 301, 400, 401, 404, 413, 422])(
     'leaves an attempt answered %i alone',
     (status) => {
-      expect(pick([attempt({ id: 1, status })], RULE)).toEqual([]);
+      expect(picked([attempt({ id: 1, status })], RULE)).toEqual([]);
     },
   );
 
@@ -201,50 +217,50 @@ describe('pick', () => {
       attempt({ id: 2, guid: 'a', at: START - 2 * HOUR, status: 200, again: true }),
       attempt({ id: 3, guid: 'a', at: START - HOUR, status: 503, again: true }),
     ];
-    expect(pick(delivered, RULE)).toEqual([]);
-    expect(pick(delivered.slice(0, 2), RULE)).toEqual([]);
+    expect(picked(delivered, RULE)).toEqual([]);
+    expect(picked(delivered.slice(0, 2), RULE)).toEqual([]);
   });
 
   it('lets the newest attempt decide between a failure and a refusal', () => {
     const refused = [
       attempt({ id: 1, guid: 'a', at: START - 2 * HOUR, status: 503 }),
       attempt({ id: 2, guid: 'a', at: START - HOUR, status: 401, again: true }),
     ];
-    expect(pick(refused, RULE)).toEqual([]);
+    expect(picked(refused, RULE)).toEqual([]);
     const failed = [
       attempt({ id: 3, guid: 'b', at: START - 2 * HOUR, status: 400 }),
       attempt({ id: 4, guid: 'b', at: START - HOUR, status: 503, again: true }),
     ];
-    expect(pick(failed, RULE)).toEqual([4]);
+    expect(picked(failed, RULE)).toEqual([4]);
   });
 
   it('asks for the newest attempt of an event, in whatever order they are listed', () => {
     const rows = [
       attempt({ id: 2, guid: 'a', at: START - HOUR, again: true }),
       attempt({ id: 1, guid: 'a', at: START - 2 * HOUR }),
     ];
-    expect(pick(rows, RULE)).toEqual([2]);
-    expect(pick([...rows].reverse(), RULE)).toEqual([2]);
+    expect(picked(rows, RULE)).toEqual([2]);
+    expect(picked([...rows].reverse(), RULE)).toEqual([2]);
   });
 
   it('leaves an event older than the lookback alone', () => {
     const edge = START - RULE.lookbackMs;
-    expect(pick([attempt({ id: 1, at: edge })], RULE)).toEqual([1]);
-    expect(pick([attempt({ id: 2, at: edge - 1 })], RULE)).toEqual([]);
+    expect(picked([attempt({ id: 1, at: edge })], RULE)).toEqual([1]);
+    expect(picked([attempt({ id: 2, at: edge - 1 })], RULE)).toEqual([]);
   });
 
   it('leaves an event alone when its first attempt is not in the listing', () => {
-    expect(pick([attempt({ id: 2, guid: 'a', again: true })], RULE)).toEqual([]);
+    expect(picked([attempt({ id: 2, guid: 'a', again: true })], RULE)).toEqual([]);
   });
 
   it('stops asking for an event after the most attempts', () => {
     const tries = (count: number) =>
       Array.from({ length: count + 1 }, (_, index) =>
         attempt({ id: index + 1, guid: 'a', at: START - (40 - index) * HOUR, again: index > 0 }),
       );
-    expect(pick(tries(2), RULE)).toEqual([3]);
-    expect(pick(tries(3), RULE)).toEqual([]);
-    expect(pick(tries(3), { ...RULE, attempts: 4 })).toEqual([4]);
+    expect(picked(tries(2), RULE)).toEqual([3]);
+    expect(picked(tries(3), RULE)).toEqual([]);
+    expect(picked(tries(3), { ...RULE, attempts: 4 })).toEqual([4]);
   });
 
   it('rests an event twice as long after each failed 
```

**File**: `packages/api/src/agents/events/redeliver.ts` (modified, +19/-7)
```diff
@@ -59,7 +59,7 @@ export interface RedeliverDeps {
 /** What the job remembers of one provider between passes. */
 interface Memory {
   /** Attempts already asked for, by when, so the same one is never asked for twice. */
-  asked: Map<number, number>;
+  asked: Map<string, number>;
   /** Until when the provider asked not to be asked. */
   resume: number;
 }
@@ -78,8 +78,19 @@ interface Event {
   taken: boolean;
 }
 
+/** Orders two ids written as decimal digits without leading zeros, as the numbers they are. */
+function compare(a: string, b: string): number {
+  if (a.length !== b.length) {
+    return a.length - b.length;
+  }
+  if (a === b) {
+    return 0;
+  }
+  return a < b ? -1 : 1;
+}
+
 function before(a: Attempt, b: Attempt): boolean {
-  return a.at < b.at || (a.at === b.at && a.id < b.id);
+  return a.at < b.at || (a.at === b.at && compare(a.id, b.id) < 0);
 }
 
 /**
@@ -106,7 +117,7 @@ function rest(tries: number, intervalMs: number): number {
  *   is in the listing too and the count below is whole;
  * - it has been asked for fewer than `attempts` times, and has rested since the last.
  */
-export function pick(items: Iterable<Attempt>, rule: Rule): number[] {
+export function pick(items: Iterable<Attempt>, rule: Rule): string[] {
   const events = new Map<string, Event>();
   for (const item of items) {
     const taken = item.status >= 200 && item.status < 300;
@@ -139,7 +150,7 @@ export function pick(items: Iterable<Attempt>, rule: Rule): number[] {
     }
     due.push(event);
   }
-  due.sort((a, b) => a.first.at - b.first.at || a.first.id - b.first.id);
+  due.sort((a, b) => a.first.at - b.first.at || compare(a.first.id, b.first.id));
   return due.map((event) => event.last.id);
 }
 
@@ -198,7 +209,7 @@ export function createRedeliverer(deps: RedeliverDeps): Redeliverer {
     return sources.length === 0 ? null : { sources, rule };
   }
 
-  function remember({ asked }: Memory, id: number, at: number): void {
+  function remember({ asked }: Memory, id: string, at: number): void {
     asked.delete(id);
     if (asked.size >= MEMORY) {
       for (const oldest of asked.keys()) {
@@ -223,14 +234,15 @@ export function createRedeliverer(deps: RedeliverDeps): Redeliverer {
     if (waitMs != null) {
       kept.resume = now() + waitMs;
     }
-    logger.warn('[events] redelivery pass stopped', { code });
+    // The plain console prints the message and request context only, so the code goes in both.
+    logger.warn(`[events] redelivery pass stopped: ${code}`, { code });
     return { asked: count, end: code };
   }
 
   async function work({ title, redelivery, kept }: Asked, rule: RedeliverSettings): Promise<Pass> {
     const start = now();
     const since = start - rule.lookbackMs;
-    const seen = new Map<number, Attempt>();
+    const seen = new Map<string, Attempt>();
     let cursor: string | undefined;
     let whole = false;
     for (let page = 0; page < PAGES && !stopped && !whole; page++) {
```

---

### Incident Patch 2: `1f703474` (2026-12-01)
**Commit Message**: ⎋ fix: Close a Menu Inside a Dialog on the First Escape (#19276)

**File**: `client/src/components/Agents/ResetApprovals.tsx` (modified, +1/-12)
```diff
@@ -1,4 +1,4 @@
-import { useId, useState, useEffect } from 'react';
+import { useId, useState } from 'react';
 import { ShieldOff } from 'lucide-react';
 import * as Ariakit from '@ariakit/react';
 import { useMutation } from '@tanstack/react-query';
@@ -26,17 +26,6 @@ export default function ResetApprovals({
       showToast({ message: localize('com_ui_tool_approval_reset_success'), status: 'success' });
     },
   });
-  useEffect(() => {
-    if (!open) return;
-    const dismiss = (event: KeyboardEvent) => {
-      if (event.key === 'Escape') {
-        event.preventDefault();
-        setOpen(false);
-      }
-    };
-    document.addEventListener('keydown', dismiss);
-    return () => document.removeEventListener('keydown', dismiss);
-  }, [open]);
   if (agentsConfig?.toolApproval?.agentModes !== true) return null;
   const label = localize('com_ui_tool_approval_reset');
   return (
```

**File**: `client/src/components/SidePanel/Agents/ApprovalOption.tsx` (modified, +1/-12)
```diff
@@ -1,4 +1,4 @@
-import { useId, useState, useEffect } from 'react';
+import { useId, useState } from 'react';
 import * as Ariakit from '@ariakit/react';
 import { useMutation } from '@tanstack/react-query';
 import { dataService, MutationKeys } from 'librechat-data-provider';
@@ -48,17 +48,6 @@ export default function ApprovalOption({
   const reset = useMutation(dataService.resetToolApprovalGrants, {
     mutationKey: [MutationKeys.resetToolApprovalGrants],
   });
-  useEffect(() => {
-    if (!open) return;
-    const dismiss = (event: KeyboardEvent) => {
-      if (event.key !== 'Escape') return;
-      // OGDialog prevents the native Escape before Ariakit can dismiss its popup.
-      event.preventDefault();
-      setOpen(false);
-    };
-    document.addEventListener('keydown', dismiss);
-    return () => document.removeEventListener('keydown', dismiss);
-  }, [open]);
   const selected = mode ?? 'inherit';
   const items = MODES.map((value) => ({
     id: `${menuId}-${value}`,
```

**File**: `client/src/components/SidePanel/Agents/__tests__/ApprovalOption.spec.tsx` (modified, +24/-0)
```diff
@@ -1,4 +1,6 @@
+import userEvent from '@testing-library/user-event';
 import { fireEvent, screen, waitFor } from '@testing-library/react';
+import { OGDialog, OGDialogTitle, OGDialogContent } from '@librechat/client';
 import { render } from 'test/layout-test-utils';
 import ApprovalOption from '../ApprovalOption';
 
@@ -62,3 +64,25 @@ test('reset failures stay actionable and retry only the current user’s tool',
   mockReset.mockClear();
   consoleError.mockRestore();
 });
+
+test('inside a dialog, Escape closes the menu first and the dialog second', async () => {
+  const title = 'Tool';
+  const user = userEvent.setup();
+  render(
+    <OGDialog defaultOpen={true}>
+      <OGDialogContent>
+        <OGDialogTitle>{title}</OGDialogTitle>
+        <ApprovalOption mode="chat" onChange={jest.fn()} />
+      </OGDialogContent>
+    </OGDialog>,
+  );
+  await user.click(screen.getByRole('button', { name: /com_ui_tool_approval_mode/ }));
+  expect(await screen.findByRole('menu')).toBeInTheDocument();
+
+  await user.keyboard('{Escape}');
+  await waitFor(() => expect(screen.queryByRole('menu')).not.toBeInTheDocument());
+  expect(screen.getByRole('dialog')).toBeInTheDocument();
+
+  await user.keyboard('{Escape}');
+  await waitFor(() => expect(screen.queryByRole('dialog')).not.toBeInTheDocument());
+});
```

**File**: `packages/client/src/components/DropdownPopup.dialog.spec.tsx` (added, +138/-0)
```diff
@@ -0,0 +1,138 @@
+import React, { useState } from 'react';
+import * as Ariakit from '@ariakit/react';
+import userEvent from '@testing-library/user-event';
+import { act, render, screen, waitFor } from '@testing-library/react';
+import type * as t from '~/common';
+import { OGDialog, OGDialogTitle, OGDialogContent } from './OriginalDialog';
+import useHeldEscape from '~/hooks/useHeldEscape';
+import DropdownPopup from './DropdownPopup';
+
+/** `user-event` resolves its own copy of `@testing-library/dom`, so Ariakit's animation-frame
+ *  updates would land outside `act` without this wrapper. */
+const press = (user: ReturnType<typeof userEvent.setup>, keys: string) =>
+  act(async () => {
+    await user.keyboard(keys);
+  });
+const click = (user: ReturnType<typeof userEvent.setup>, element: HTMLElement) =>
+  act(async () => {
+    await user.click(element);
+  });
+
+/** The menu renders in place by default. A portaled one lands outside the modal dialog's focus
+ *  trap, so it never takes focus and the open trigger keeps it. */
+function Example({ items, portal = false }: { items: t.MenuItemProps[]; portal?: boolean }) {
+  const [dialog, setDialog] = useState(true);
+  const [menu, setMenu] = useState(false);
+  return (
+    <OGDialog open={dialog} onOpenChange={setDialog}>
+      <OGDialogContent>
+        <OGDialogTitle>Edit</OGDialogTitle>
+        <DropdownPopup
+          menuId="dialog-menu"
+          portal={portal}
+          unmountOnHide={true}
+          isOpen={menu}
+          setIsOpen={setMenu}
+          trigger={<Ariakit.MenuButton>Insert</Ariakit.MenuButton>}
+          items={items}
+        />
+      </OGDialogContent>
+    </OGDialog>
+  );
+}
+
+const items: t.MenuItemProps[] = [
+  { label: 'Repository', onClick: jest.fn() },
+  { label: 'Branch', onClick: jest.fn() },
+];
+
+describe('DropdownPopup inside a dialog', () => {
+  /** Ariakit restores focus only to an element it considers visible, which it reads from
+   *  `getClientRects`; jsdom has no layout and returns none. */
+  beforeEach(() => {
+    jest
+      .spyOn(HTMLElement.prototype, 'getClientRects')
+      .mockImplementation(() => [new DOMRect(0, 0, 10, 10)] as unknown as DOMRectList);
+  });
+
+  it('closes the menu on the first Escape and the dialog on the second', async () => {
+    const user = userEvent.setup();
+    render(<Example items={items} />);
+    const trigger = screen.getByRole('button', { name: 'Insert' });
+    await click(user, trigger);
+    const menu = await screen.findByRole('menu');
+    await waitFor(() => expect(menu).toContainElement(document.activeElement as HTMLElement));
+
+    await press(user, '{Escape}');
+    await waitFor(() => expect(screen.queryByRole('menu')).not.toBeInTheDocument());
+    expect(screen.getByRole('dialog')).toBeInTheDocument();
+    await waitFor(() => expect(trigger).toHaveFocus());
+    expect(trigger).toHaveAttribute('aria-expanded', 'false');
+
+    await press(user, '{Escape}');
+    await waitFor(() => expect(screen.queryByRole('dialog')).not.toBeInTheDocument());
+  });
+
+  it('closes a menu opened from the keyboard and leaves its trigger focused', async () => {
+    const user = userEvent.setup();
+    render(<Example items={items} />);
+    const trigger = screen.getByRole('button', { name: 'Insert' });
+    act(() => trigger.focus());
+    await press(user, '{Enter}');
+    await waitFor(() => expect(screen.getByRole('menuitem', { name: 'Repository' })).toHaveFocus());
+
+    await press(user, '{Escape}');
+    await waitFor(() => expect(screen.queryByRole('menu')).not.toBeInTheDocument());
+    await waitFor(() => expect(trigger).toHaveFocus());
+    expect(screen.getByRole('dialog')).toBeInTheDocument();
+  });
+
+  it('closes a portaled menu while focus stays on its trigger', async () => {
+    const user = userEvent.setup();
+    render(<Example items={items} portal={true} />);
+    const trigger = screen.getByRole('button', { name: 'Insert' });
+    await click(user, trigger);
+    expect(await screen.findByRole('menu')).toBeInTheDocument();
+
+    await press(user, '{Escape}');
+    await waitFor(() => expect(screen.queryByRole('menu')).not.toBeInTheDocument());
+    expect(screen.getByRole('dialog')).toBeInTheDocument();
+    expect(trigger).toHaveAttribute('aria-expanded', 'false');
+
+    await press(user, '{Escape}');
+    await waitFor(() => expect(screen.queryByRole('dialog')).not.toBeInTheDocument());
+  });
+
+  it('lets a plain Ariakit menu close on the held Escape through useHeldEscape', async () => {
+    function Plain() {
+      const menu = Ariakit.useMenuStore();
+      useHeldEscape(menu);
+      return (
+        <OGDialog defaultOpen={true}>
+          <OGDialogContent>
+            <OGDialogTitle>Edit</OGDialogTitle>
+            <Ariakit.MenuProvider store={menu}>
+              <Ariakit.MenuButton>Insert</Ariakit.MenuButton>
+              <Ariakit.Menu portal={false} unmountOnHide={true}>
+                <Ariakit.Men
```

**File**: `packages/client/src/components/DropdownPopup.tsx` (modified, +4/-0)
```diff
@@ -2,6 +2,7 @@ import React, { useEffect } from 'react';
 import * as Ariakit from '@ariakit/react';
 import type * as t from '~/common';
 import { usePopoverZIndex } from './OriginalDialog';
+import useHeldEscape from '~/hooks/useHeldEscape';
 import { cn, disabledInkClasses } from '~/utils';
 import useRemScale from '~/hooks/useRemScale';
 import './Dropdown.css';
@@ -99,6 +100,9 @@ const Menu: React.FC<MenuProps> = ({
 }) => {
   const menu = Ariakit.useMenuContext();
   const zIndex = usePopoverZIndex();
+  /** Inside an `OGDialog`, Escape closes the menu (and any menu it opened from), as Ariakit does
+   *  everywhere else, and the dialog stays open for the next one. */
+  useHeldEscape(menu, menu?.hideAll);
   /** An item with an id is keyed by it, so a focused row stays the same element when items are added
    *  before it. A missing or repeated id falls back to the position, which cannot collide. */
   const seenIds = new Set<string>();
```

**File**: `packages/client/src/components/OriginalDialog.tsx` (modified, +11/-0)
```diff
@@ -85,6 +85,16 @@ const escapeBelongsToPopup = (ownerDocument: Document): boolean => {
   return false;
 };
 
+/** Escapes a dialog marked handled only so that it stays open for the popup that owns focus. */
+const heldEscapes = new WeakSet<Event>();
+
+/**
+ * Whether a dialog marked this Escape handled on behalf of a popup inside it. Ariakit ignores an
+ * Escape that is already handled, so its popovers check here to close on it anyway
+ * (`useHeldEscape`).
+ */
+export const isHeldEscape = (event: Event): boolean => heldEscapes.has(event);
+
 const dialogEscapeHandlers = new WeakMap<HTMLElement, (event: KeyboardEvent) => void>();
 
 /** Visual order can differ from registration order while portals mount or animate out. */
@@ -377,6 +387,7 @@ const DialogContent: React.ForwardRefExoticComponent<
         const ownerDocument = content?.ownerDocument ?? document;
         if (escapeBelongsToPopup(ownerDocument)) {
           event.preventDefault();
+          heldEscapes.add(event);
           return;
         }
 
```

**File**: `packages/client/src/hooks/index.ts` (modified, +1/-0)
```diff
@@ -11,6 +11,7 @@ export { default as useLocalize } from './useLocalize';
 export { default as useLanguage } from './useLanguage';
 export { default as useMediaQuery } from './useMediaQuery';
 export { default as useFocusTrap } from './useFocusTrap';
+export { default as useHeldEscape } from './useHeldEscape';
 export { default as useDelayedRender } from './useDelayedRender';
 export { default as useInputModality } from './useInputModality';
 export { default as useOnClickOutside } from './useOnClickOutside';
```

**File**: `packages/client/src/hooks/useHeldEscape.ts` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+import { useEffect } from 'react';
+import * as Ariakit from '@ariakit/react';
+import { isHeldEscape } from '~/components/OriginalDialog';
+
+/**
+ * Closes an open Ariakit popover on the Escape that an enclosing `OGDialog` held back for it.
+ *
+ * The dialog answers Escape in the capture phase, before the popover, and marks it handled so that
+ * it stays open itself; Ariakit then ignores the handled Escape, so without this the popover stays
+ * open too. Like Ariakit, it only acts on an Escape from inside the popover or from its trigger,
+ * and `hide` defaults to the store's.
+ */
+export default function useHeldEscape(
+  store: Ariakit.PopoverStore | null | undefined,
+  hide?: () => void,
+): void {
+  const open = Ariakit.useStoreState(store, 'open');
+  useEffect(() => {
+    if (!open || store == null) return;
+    const onKeyDown = (event: KeyboardEvent) => {
+      if (event.key !== 'Escape' || !isHeldEscape(event)) return;
+      const { target } = event;
+      if (!(target instanceof Node)) return;
+      const { contentElement, disclosureElement } = store.getState();
+      if (!contentElement?.contains(target) && !disclosureElement?.contains(target)) return;
+      (hide ?? store.hide)();
+    };
+    document.addEventListener('keydown', onKeyDown, true);
+    return () => document.removeEventListener('keydown', onKeyDown, true);
+  }, [open, store, hide]);
+}
```

---

### Incident Patch 3: `01a9d3d3` (2026-12-01)
**Commit Message**: 📐 fix: Tighten Conversation Menu and Dialog Spacing (#19288)

**File**: `client/src/components/Chat/Info.tsx` (modified, +2/-0)
```diff
@@ -212,6 +212,8 @@ export default function ConversationInfo({
         title={label}
         description={props.conversation.title ?? ''}
         className="max-w-lg"
+        size="roomy"
+        footerClassName="hidden"
         showCloseButton
         showCancelButton={false}
         main={open ? <Details {...props} /> : null}
```

**File**: `client/src/hooks/Chat/useProjectMenuItem.tsx` (modified, +6/-4)
```diff
@@ -1,7 +1,7 @@
 import { useEffect, useId, useRef } from 'react';
 import { Spinner, useToastContext } from '@librechat/client';
 import { Check, Folder, FolderInput, FolderX } from 'lucide-react';
-import type * as t from '~/common';
+import type { MenuItemProps } from '@librechat/client';
 import { useAssignConversationToProjectMutation, useProjectsInfiniteQuery } from '~/data-provider';
 import { NotificationSeverity } from '~/common';
 import { useLocalize } from '~/hooks';
@@ -26,7 +26,7 @@ export default function useProjectMenuItem({
   chatProjectId,
   enabled,
   onAssigned,
-}: ProjectMenuItemParams): t.MenuItemProps {
+}: ProjectMenuItemParams): MenuItemProps {
   const localize = useLocalize();
   const idPrefix = useId();
   const { showToast } = useToastContext();
@@ -87,9 +87,11 @@ export default function useProjectMenuItem({
     }
   };
 
-  const trigger: t.MenuItemProps = {
+  const trigger: MenuItemProps = {
     label: localize('com_ui_change_project'),
     icon: <FolderInput className={iconClass} aria-hidden="true" />,
+    // The trigger is inset by the parent menu's padding and border.
+    subMenuGutter: 11,
   };
   /** A disabled query still exposes cached data, and every row of the project page mounts this hook,
    *  so a closed menu builds nothing: the items exist only while their menu is open. */
@@ -98,7 +100,7 @@ export default function useProjectMenuItem({
   }
 
   const projects = data?.pages.flatMap((page) => page.projects) ?? [];
-  const subItems: t.MenuItemProps[] = [];
+  const subItems: MenuItemProps[] = [];
   if (projects.length > 0) {
     for (const project of projects) {
       const isCurrent = project._id === chatProjectId;
```

**File**: `packages/client/src/common/menus.ts` (modified, +2/-0)
```diff
@@ -40,4 +40,6 @@ export interface MenuItemProps {
   /** Options rendered together under a non-interactive, accessible section label. */
   groupItems?: MenuItemProps[];
   subItems?: MenuItemProps[];
+  /** Submenu gutter in pixels at the default UI scale. */
+  subMenuGutter?: number;
 }
```

**File**: `packages/client/src/components/DropdownPopup.gutter.spec.tsx` (modified, +8/-2)
```diff
@@ -32,15 +32,15 @@ beforeEach(() => {
   mockGutters.clear();
 });
 
-const renderWithSubmenu = async () => {
+const renderWithSubmenu = async (subMenuGutter?: number) => {
   const user = userEvent.setup();
   render(
     <DropdownPopup
       menuId="gutter-test"
       isOpen={true}
       setIsOpen={jest.fn()}
       trigger={<Ariakit.MenuButton>trigger</Ariakit.MenuButton>}
-      items={[{ label: 'Move', subItems: [{ label: 'Alpha', onClick: jest.fn() }] }]}
+      items={[{ label: 'Move', subMenuGutter, subItems: [{ label: 'Alpha', onClick: jest.fn() }] }]}
     />,
   );
   await act(async () => {
@@ -59,4 +59,10 @@ describe('DropdownPopup submenu gutter', () => {
     await renderWithSubmenu();
     expect(mockGutters.get('gutter-test-0')).toBe(21);
   });
+
+  it('scales an item-specific gutter with the UI scale', async () => {
+    mockRemScale = 1.5;
+    await renderWithSubmenu(11);
+    expect(mockGutters.get('gutter-test-0')).toBe(16.5);
+  });
 });
```

**File**: `packages/client/src/components/DropdownPopup.tsx` (modified, +1/-1)
```diff
@@ -276,7 +276,7 @@ const SubMenuItem: React.FC<{
       <Menu
         items={subItems}
         menuId={menuId}
-        gutter={14 * remScale}
+        gutter={(item.subMenuGutter ?? 14) * remScale}
         portal={true}
         hideAll={hideSubmenuAndParents}
         style={{ maxHeight: 'min(24rem, var(--popover-available-height, 24rem))' }}
```

**File**: `packages/client/src/components/OGDialogTemplate.tsx` (modified, +10/-2)
```diff
@@ -61,6 +61,7 @@ type DialogTemplateProps = {
    */
   selection?: SelectionProps | ReactNode;
   className?: string;
+  size?: 'default' | 'roomy';
   overlayClassName?: string;
   headerClassName?: string;
   mainClassName?: string;
@@ -85,6 +86,7 @@ const OGDialogTemplate: ForwardRefExoticComponent<
     buttons,
     selection,
     className,
+    size = 'default',
     leftButtons,
     description = '',
     mainClassName,
@@ -136,7 +138,11 @@ const OGDialogTemplate: ForwardRefExoticComponent<
       onEscapeKeyDown={onEscapeKeyDown}
       onInteractOutside={onInteractOutside}
       ref={ref}
-      className={cn('bg-surface-dialog text-text-primary w-11/12', className ?? '')}
+      className={cn(
+        'bg-surface-dialog text-text-primary w-11/12',
+        size === 'roomy' && 'gap-6 py-(--theme-dialog-padding-x)',
+        className,
+      )}
       onClick={(e) => e.stopPropagation()}
     >
       <OGDialogHeader className={cn(headerClassName ?? '')}>
@@ -147,7 +153,9 @@ const OGDialogTemplate: ForwardRefExoticComponent<
           </OGDialogDescription>
         )}
       </OGDialogHeader>
-      <div className={cn('px-0 py-2', mainClassName)}>{main != null ? main : null}</div>
+      <div className={cn('px-0', size === 'default' && 'py-2', mainClassName)}>
+        {main != null ? main : null}
+      </div>
       <OGDialogFooter className={footerClassName}>
         {leftButtons != null ? (
           <div className="me-auto flex flex-row gap-2">{leftButtons}</div>
```

#### Recent Merged Pull Requests:
- **PR #19351** (2026-12-02): 📥 feat: Start Agent Runs When a GitHub Issue Is Opened or Reopened (@danny-avila)
- **PR #19347** (2026-12-02): 🛑 fix: Settle an Event Run That Stop Ended Before Its Answer Was Saved (@danny-avila)
- **PR #19338** (2026-12-02): 💲 fix: Preserve Literal Dollar Sequences in MCP Placeholder Values (@berry-13)
- **PR #19336** (2026-12-02): 🛑 test: Wait for the Host Handler's Abort Signal Instead of Sleeping After a Worker Cancel (@berry-13)
- **PR #19335** (closed): Ops/remove public 3080 (@chaitanyadaphal)
- **PR #19334** (2026-12-02): 📡 test: Wait for the Worker's Abort Signal Instead of Sleeping After a Host Cancel (@berry-13)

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

## X. 🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered

**RULE**:
When implementing operations in `packages/api/src/agents/events/github/app.spec.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in LibreChat-AI/LibreChat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b2c8a9af`: 🔢 fix: Keep GitHub Delivery Ids Exact So Failed Deliveries Are Redelivered. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/api/src/agents/events/github/app.spec.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
          { id: '7001', guid: listed.guid, at, status: 502, again: false },
          { id: '7002', guid: listed.guid, at, status: 202, again: true },
  it('keeps an id past 2^53 exactly as GitHub wrote it', async () => {
    const id = '3857169343074795521';
    const text = JSON.stringify([listed]).replace('"id":7001', `"id":${id}`);
    const { app } = harness({
      permission: () =>
        new Response(text, { status: 200, headers: { 'content-type': 'application/json' } }),
    });
    const reply = await app.deliveries();
    expect(reply.ok && reply.value.items.map((item) => item.id)).toEqual([id]);
    expect(String(JSON.parse(text)[0].id)).not.toBe(id);
  });

  it('asks for an attempt past 2^53 by its exact digits', async () => {
    const { app, calls } = harness({ permission: () => json({}, 202) });
    await expect(app.redeliver('3857169343074795521')).resolves.toEqual({ ok: true, value: true });
    expect(calls[0].url).toBe(
      'https://api.github.com/app/hook/deliveries/3857169343074795521/attempts',
    );
  });

    ['an id written as text', [{ ...listed, id: '7001' }]],
    ['an id that is not an integer', [{ ...listed, id: 7001.5 }]],
    ['an id that is no
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
          { id: 7001, guid: listed.guid, at, status: 502, again: false },
          { id: 7002, guid: listed.guid, at, status: 202, again: true },
    ['an id that is not a positive integer', [{ ...listed, id: '7001' }]],
    await expect(app.redeliver(7001)).resolves.toEqual({ ok: true, value: true });
      await expect(app.redeliver(7001)).resolves.toEqual({ ok: true, value: false });
    for (const id of [0, -1, 1.5, Number.NaN]) {
    await expect(app.redeliver(7001)).resolves.toEqual({ ok: false, error: { code } });
    await expect(app.redeliver(7001)).resolves.toEqual(limited);
    await ou
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b2c8a9af` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
