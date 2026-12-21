# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: aws-aws-cdk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aws-aws-cdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T22:50:27.019Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-aws-cdk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-aws-cdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T22:50:27.019Z`  
> **Learning ID**: `LEARN-EVO-aws-aws-cdk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aws-aws-cdk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aws-aws-cdk-learnings.md`  
> **Source**: github ([https://github.com/aws/aws-cdk](https://github.com/aws/aws-cdk))  
> **Source Version**: `cb24fcbd`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T22:49:48.688Z  
> **Learning ID**: `learn-github-aws-aws-cdk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): aws/aws-cdk

> **Canonical Artifact**: `07_PROJECT_LEARNING/aws-aws-cdk-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/aws/aws-cdk](https://github.com/aws/aws-cdk))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T22:49:48.684Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aws/aws-cdk`
- **Description**: The AWS Cloud Development Kit is a framework for defining cloud infrastructure in code
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 13008 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/@aws-cdk/aws-amplify-alpha/lib/utils.ts`
```
import { Platform } from './app';

export function renderEnvironmentVariables(vars: { [name: string]: string }) {
  return Object.entries(vars).map(([name, value]) => ({ name, value }));
}

/**
 * Utility function to check if the platform is a server-side rendering platform
 */
export function isServerSideRendered(platform?: Platform): boolean {
  return platform === Platform.WEB_COMPUTE || platform === Platform.WEB_DYNAMIC;
}

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/eslint.config.mjs`
```
import { makeConfig } from '@aws-cdk/eslint-config';

export default makeConfig('tsconfig.json');

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/jest.config.js`
```
const baseConfig = require('@aws-cdk/cdk-build-tools/config/jest.config');
module.exports = baseConfig;

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/common/types.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

/**
 * Custom claim value type.
 * Shared by Runtime and Gateway custom claim implementations.
 * @internal
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export enum CustomClaimValueType {
  /** String value type */
  STRING = 'STRING',
  /** String array value type */
  STRING_ARRAY = 'STRING_ARRAY',
}

/**
 * Custom claim match operator.
 * Shared by Runtime and Gateway custom claim implementations.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export enum CustomClaimOperator {
  /** Equals operator - used for STRING type claims */
  EQUALS = 'EQUALS',
  /** Contains operator - used for STRING_ARRAY type claims. Checks if the claim array contains a specific string value. */
  CONTAINS = 'CONTAINS',
  /** ContainsAny operator - used for STRING_ARRAY type claims. Checks if the claim array contains any of the provided string values. */
  CONTAINS_ANY = 'CONTAINS_ANY',
}

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/custom-evaluator.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

import { Arn, ArnFormat, Stack } from 'aws-cdk-lib';
import * as bedrockagentcore from 'aws-cdk-lib/aws-bedrockagentcore';
import * as iam from 'aws-cdk-lib/aws-iam';
import { addConstructMetadata } from 'aws-cdk-lib/core/lib/metadata-resource';
import { propertyInjectable } from 'aws-cdk-lib/core/lib/prop-injectable';
import type { Construct } from 'constructs';
import { type IEvaluator, EvaluatorBase } from './evaluator-base';
import type { EvaluatorConfig } from './evaluator-config';
import type { EvaluationLevel, EvaluatorAttributes } from './types';
import {
  throwIfInvalid,
  validateDescription,
  validateEvaluatorName,
  validateEvaluatorTags,
} from './validation-helpers';

/**
 * Properties for creating an Evaluator.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export interface EvaluatorProps {
  /**
   * The name of the evaluator.
   *
   * Must be unique within your account. Valid characters are a-z, A-Z, 0-9, _ (underscore).
   * Must start with a letter and can be up to 48 characters long.
   */
  readonly evaluatorName: string;

  /**
   * The configuration that defines how the evaluator assesses agent performance.
   *
   * Use `EvaluatorConfig.llmAsAJudge()` for model-based evaluation or
   * `EvaluatorConfig.codeBased()` for Lambda-based evaluation.
   */
  readonly evaluatorConfig: EvaluatorConfig;

  /**
   * The level at which the evaluator assesses agent performance.
   *
   * Determines what granularity of data the evaluator operates on:
   * tool call, trace (single request-response), or session (full conversation).
   */
  readonly level: EvaluationLevel;

  /**
   * The description of the evaluator.
   *
   * Can be up to 200 characters long.
   *
   * @default - No description
   */
  readonly description?: string;

  /**
   * Tags for the evaluator.
   * A list of key:value pairs of tags to apply to this Evaluator resource.
   *
   * @default - No tags
   */
  readonly tags?: { [key: string]: string };
}

/**
 * A custom evaluator for Amazon Bedrock AgentCore.
 *
 * Custom evaluators enable you to define evaluation logic tailored to your specific
 * use cases. Supports two evaluation strategies:
 * - **LLM-as-a-Judge**: Uses a foundation model with custom instructions and a rating scale.
 * - **Code-based**: Uses a Lambda function for custom evaluation logic.
 *
 * Custom evaluators are used with `OnlineEvaluationConfig` via `EvaluatorReference.custom()`.
 *
 * @resource AWS::BedrockAgentCore::Evaluator
 *
 * @example
 * // Create a custom LLM-as-a-Judge evaluator
 * const evaluator = new agentcore.Evaluator(this, 'MyEvaluator', {
 *   evaluatorName: 'my_custom_evaluator',
 *   level: agentcore.EvaluationLevel.SESSION,
 *   evaluatorConfig: agentcore.EvaluatorConfig.llmAsAJudge({
 *     instructions: 'Evaluate whether the agent response is helpful and accurate.',
 *     modelId: 'us.anthropic.claude-sonnet-4-6',
 *     ratingScale: agentcore.EvaluatorRatingScale.categorical([
 *       { label: 'Good', definition: 'The response is helpful and accurate.' },
 *       { label: 'Bad', definition: 'The response is not helpful or contains errors.' },
 *     ]),
 *   }),
 * });
 *
 * // Use the custom evaluator in an online evaluation configuration
 * new agentcore.OnlineEvaluationConfig(this, 'MyEvaluation', {
 *   onlineEvaluationConfigName: 'my_evaluation',
 *   evaluators: [
 *     agentcore.EvaluatorReference.builtin(agentcore.BuiltinEvaluator.HELPFULNESS),
 *     agentcore.EvaluatorReference.custom(evaluator),
 *   ],
 *   dataSource: agentcore.DataSourceConfig.fromCloudWatchLogs({
 *     logGroupNames: ['/aws/bedrock-agentcore/my-agent'],
 *     serviceNames: ['my-agent.default'],
 *   }),
 * });
 */
@propertyInjectable
/**
 * This API has been graduated to stable.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export class Evaluator extends EvaluatorBase {
  /** Uniquely identifies this class. */
  public static readonly PROPERTY_INJECTION_ID: string =
    '@aws-cdk.aws-bedrock-agentcore-alpha.Evaluator';

  /**
   * Import an existing Evaluator by its ID.
   *
   * @param scope - The construct scope
   * @param id - Construct identifier
   * @param evaluatorId - The evaluator ID to import
   * @returns An IEvaluator reference
   */
  public static fromEvaluatorId(
    scope: Construct,
    id: string,
    evaluatorId: string,
  ): IEvaluator {
    const stack = Stack.of(scope);
    const evaluatorArn = Arn.format(
      {
        service: 'bedrock-agentcore',
        resource: 'evaluator',
        resourceName: evaluatorId,
      },
      stack,
    );

    return Evaluator.fromEvaluatorAttributes(scope, id, {
      evaluatorArn,
      evaluatorId,
    });
  }

  /**
   * Import an existing Evaluator by its ARN.
   *
   * @param scope - The construct scope
   * @param id - Construct identifier
   * @param evaluatorArn - The evaluator ARN to import
   * @returns An IEvaluator reference
   */
  public static fromEvaluatorArn(
    scope: Construct,
    id: string,
    evaluatorArn: string,
  ): IEvaluator {
    const arnParts = Arn.split(evaluatorArn, ArnFormat.SLASH_RESOURCE_NAME);
    const evaluatorId = arnParts.resourceName!;

    return Evaluator.fromEvaluatorAttributes(scope, id, {
      evaluatorArn,
      evaluatorId,
    });
  }

  /**
   * Import an existing Evaluator from its attributes.
   *
   * @param scope - The construct scope
   * @param id - Construct identifier
   * @param attrs - The evaluator attributes
   * @returns An IEvaluator reference
   */
  public static fromEvaluatorAttributes(
    scope: Construct,
    id: string,
    attrs: EvaluatorAttributes,
  ): IEvaluator {
    class Import extends EvaluatorBase {
      public readonly evaluatorArn = attrs.evaluatorArn;
      public readonly evaluatorId = attrs.evaluatorId;
      public readonly evaluatorName = attrs.evaluatorName ?? attrs.evaluatorId;
      public readonly status = undefined;
      public readonly createdAt = undefined;
      public readonly updatedAt = undefined;
    }

    return new Import(scope, id);
  }

  /**
   * The ARN of the evaluator.
   * @attribute
   */
  public readonly evaluatorArn: string;

  /**
   * The unique identifier of the evaluator.
   * @attribute
   */
  public readonly evaluatorId: string;

  /**
   * The name of the evaluator.
   * @attribute
   */
  public readonly evaluatorName: string;

  /**
   * The lifecycle status of the evaluator.
   * @attribute
   */
  public readonly status?: string;

  /**
   * The timestamp when the evaluator was created.
   * @attribute
   */
  public readonly createdAt?: string;

  /**
   * The timestamp when the evaluator was last updated.
   * @attribute
   */
  public readonly updatedAt?: string;

  constructor(scope: Construct, id: string, props: EvaluatorProps) {
    super(scope, id, {
      physicalName: props.evaluatorName,
    });

    addConstructMetadata(this, props);

    throwIfInvalid(validateEvaluatorName, props.evaluatorName, this);
    throwIfInvalid(validateDescription, props.description, this);

    if (props.tags) {
      throwIfInvalid(validateEvaluatorTags, props.tags, this);
    }

    this.evaluatorName = this.physicalName;

    const resource = new bedrockagentcore.CfnEvaluator(this, 'Resource', {
      evaluatorName: this.physicalName,
      evaluatorConfig: props.evaluatorConfig._bind(),
      level: props.level.value,
      description: props.description,
      tags: props.tags && Object.keys(props.tags).length > 0
        ? Object.entries(props.tags).map(([key, value]) => ({ key, value }))
        : undefined,
    });

    // If code-based, grant the bedrock-agentcore service permission to invoke
    // the Lambda function, scoped to this specific evaluator for confused deputy prevention.
    if (props.evaluatorConfig.lambdaFunction) {
      const stack = Stack.of(this);
      props.evaluatorConfig.lambdaFunction.addPermission('BedrockAgentCoreEvaluatorInvoke', {
        principal: new iam.ServicePrincipal('bedrock-agentcore.amazonaws.com'),
        sourceAccount: stack.account,
        sourceArn: resource.attrEvaluatorArn,
      });
    }

    this.evaluatorArn = resource.attrEvaluatorArn;
    this.evaluatorId = resource.attrEvaluatorId;
    this.status = resource.attrStatus;
    this.createdAt = resource.attrCreatedAt;
    this.updatedAt = resource.attrUpdatedAt;
  }
}

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/data-source.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

import type { CloudWatchLogsDataSourceConfig, DataSourceConfigBindResult } from './types';
import { throwIfInvalid, validateLogGroupNames, validateServiceNames } from './validation-helpers';
import type { IBedrockAgentRuntime } from '../runtime/runtime-base';
import type { IRuntimeEndpoint } from '../runtime/runtime-endpoint-base';

/**
 * Configuration for the data source used in online evaluation.
 *
 * Use the static factory methods to create data source configurations:
 * - `DataSourceConfig.fromAgentRuntimeEndpoint()` for AgentCore Runtime (recommended)
 * - `DataSourceConfig.fromAgentRuntimeEndpointName()` for AgentCore Runtime using endpoint name string
 * - `DataSourceConfig.fromCloudWatchLogs()` for external agents or custom log groups
 *
 * @example
 * // AgentCore Runtime with default endpoint
 * declare const runtime: agentcore.Runtime;
 * const dataSource = agentcore.DataSourceConfig.fromAgentRuntimeEndpoint(runtime);
 *
 * @example
 * // AgentCore Runtime with specific endpoint
 * declare const runtime: agentcore.Runtime;
 * const endpoint = runtime.addEndpoint('PROD');
 * const dataSource = agentcore.DataSourceConfig.fromAgentRuntimeEndpoint(runtime, endpoint);
 *
 * @example
 * // CloudWatch Logs data source (for external agents)
 * const dataSource = agentcore.DataSourceConfig.fromCloudWatchLogs({
 *   logGroupNames: ['/aws/my-external-agent/logs'],
 *   serviceNames: ['my-external-agent'],
 * });
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export class DataSourceConfig {
  /**
   * Creates a CloudWatch Logs data source configuration.
   *
   * Use this when your agent traces are stored in CloudWatch Logs,
   * such as for external agents or when you need to specify log groups directly.
   *
   * @param config - The CloudWatch Logs data source configuration
   * @returns A DataSourceConfig instance
   *
   * @example
   * const dataSource = agentcore.DataSourceConfig.fromCloudWatchLogs({
   *   logGroupNames: ['/aws/bedrock-agentcore/runtimes/myRuntime-abc123-DEFAULT'],
   *   serviceNames: ['myRuntime.DEFAULT'],
   * });
   */
  public static fromCloudWatchLogs(config: CloudWatchLogsDataSourceConfig): DataSourceConfig {
    throwIfInvalid(validateLogGroupNames, config.logGroupNames);
    throwIfInvalid(validateServiceNames, config.serviceNames);
    return new DataSourceConfig({
      logGroupNames: config.logGroupNames,
      serviceNames: config.serviceNames,
    });
  }

  /**
   * Creates a data source configuration from an AgentCore Runtime and optional endpoint.
   *
   * This is the recommended way to configure evaluation for AgentCore Runtime agents.
   * It automatically derives the CloudWatch log group and service name from the runtime and endpoint.
   *
   * @param runtime - The AgentCore Runtime construct
   * @param endpoint - The RuntimeEndpoint construct. Defaults to 'DEFAULT' endpoint if not provided.
   * @returns A DataSourceConfig instance
   *
   * @example
   * // Using default endpoint
   * declare const runtime: agentcore.Runtime;
   * const dataSource = agentcore.DataSourceConfig.fromAgentRuntimeEndpoint(runtime);
   *
   * @example
   * // Using a specific endpoint
   * declare const runtime: agentcore.Runtime;
   * const endpoint = runtime.addEndpoint('PROD');
   * const dataSource = agentcore.DataSourceConfig.fromAgentRuntimeEndpoint(runtime, endpoint);
   */
  public static fromAgentRuntimeEndpoint(
    runtime: IBedrockAgentRuntime,
    endpoint?: IRuntimeEndpoint,
  ): DataSourceConfig {
    const endpointName = endpoint?.endpointName ?? 'DEFAULT';

    return DataSourceConfig.buildFromRuntime(runtime, endpointName);
  }

  /**
   * Creates a data source configuration from an AgentCore Runtime and an endpoint name string.
   *
   * Use this method when you want to reference an endpoint by name without
   * having a construct reference. For construct references, prefer `fromAgentRuntimeEndpoint()`.
   *
   * @param runtime - The AgentCore Runtime construct
   * @param endpointName - The name of the runtime endpoint
   * @returns A DataSourceConfig instance
   *
   * @example
   * declare const runtime: agentcore.Runtime;
   * const dataSource = agentcore.DataSourceConfig.fromAgentRuntimeEndpointName(runtime, 'PROD');
   */
  public static fromAgentRuntimeEndpointName(
    runtime: IBedrockAgentRuntime,
    endpointName: string,
  ): DataSourceConfig {
    return DataSourceConfig.buildFromRuntime(runtime, endpointName);
  }

  private static buildFromRuntime(
    runtime: IBedrockAgentRuntime,
    endpointName: string,
  ): DataSourceConfig {
    const logGroupName = `/aws/bedrock-agentcore/runtimes/${runtime.agentRuntimeId}-${endpointName}`;
    const serviceName = `${runtime.agentRuntimeName}.${endpointName}`;

    return new DataSourceConfig({
      logGroupNames: [logGroupName],
      serviceNames: [serviceName],
    });
  }

  /**
   * The CloudWatch Logs configuration.
   */
  public readonly cloudWatchLogsConfig: CloudWatchLogsDataSourceConfig;

  private constructor(config: CloudWatchLogsDataSourceConfig) {
    this.cloudWatchLogsConfig = config;
  }

  /**
   * Binds the data source configuration to produce the L1 property.
   */
  public bind(): DataSourceConfigBindResult {
    return {
      cloudWatchLogs: {
        logGroupNames: this.cloudWatchLogsConfig.logGroupNames,
        serviceNames: this.cloudWatchLogsConfig.serviceNames,
      },
    };
  }
}

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/evaluator-base.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

import { Resource, type IResource, type ResourceProps } from 'aws-cdk-lib';
import type { IEvaluatorRef, EvaluatorReference as L1EvaluatorReference } from 'aws-cdk-lib/aws-bedrockagentcore';
import * as iam from 'aws-cdk-lib/aws-iam';
import type { Construct } from 'constructs';

/**
 * Interface for Evaluator resources.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export interface IEvaluator extends IResource, IEvaluatorRef {
  /**
   * The ARN of the evaluator.
   * @attribute
   */
  readonly evaluatorArn: string;

  /**
   * The unique identifier of the evaluator.
   * @attribute
   */
  readonly evaluatorId: string;

  /**
   * The name of the evaluator.
   * @attribute
   */
  readonly evaluatorName: string;

  /**
   * The lifecycle status of the evaluator (CREATING, ACTIVE, FAILED, DELETING).
   * @attribute
   */
  readonly status?: string;

  /**
   * The timestamp when the evaluator was created.
   * @attribute
   */
  readonly createdAt?: string;

  /**
   * The timestamp when the evaluator was last updated.
   * @attribute
   */
  readonly updatedAt?: string;

  /**
   * Grant the given principal identity permissions to perform actions on this evaluator.
   */
  grant(grantee: iam.IGrantable, ...actions: string[]): iam.Grant;
}

/**
 * Abstract base class for Evaluator.
 * Contains methods and attributes valid for evaluators either created with CDK or imported.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export abstract class EvaluatorBase extends Resource implements IEvaluator {
  public abstract readonly evaluatorArn: string;
  public abstract readonly evaluatorId: string;
  public abstract readonly evaluatorName: string;
  public abstract readonly status?: string;
  public abstract readonly createdAt?: string;
  public abstract readonly updatedAt?: string;

  constructor(scope: Construct, id: string, props: ResourceProps = {}) {
    super(scope, id, props);
  }

  /**
   * A reference to this Evaluator resource.
   */
  public get evaluatorRef(): L1EvaluatorReference {
    return {
      evaluatorArn: this.evaluatorArn,
    };
  }

  /**
   * Grants IAM actions to the IAM Principal.
   *
   * [disable-awslint:no-grants]
   *
   * @param grantee - The IAM principal to grant permissions to
   * @param actions - The actions to grant
   * @returns An IAM Grant object representing the granted permissions
   */
  public grant(grantee: iam.IGrantable, ...actions: string[]): iam.Grant {
    return iam.Grant.addToPrincipal({
      grantee,
      actions,
      resourceArns: [this.evaluatorArn],
      scope: this,
    });
  }
}

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/evaluator-config.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

import type { Duration } from 'aws-cdk-lib';
import type * as bedrockagentcore from 'aws-cdk-lib/aws-bedrockagentcore';
import type * as lambda from 'aws-cdk-lib/aws-lambda';
import type { CategoricalRatingOption, EvaluatorInferenceConfig, NumericalRatingOption } from './types';
import {
  throwIfInvalid,
  validateCategoricalRatingScale,
  validateInstructions,
  validateNumericalRatingScale,
} from './validation-helpers';

/**
 * Options for configuring an LLM-as-a-Judge custom evaluator.
 *
 * Uses a foundation model to assess agent performance based on
 * custom instructions and a rating scale.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export interface LlmAsAJudgeOptions {
  /**
   * The evaluation instructions that guide the language model in assessing agent performance.
   *
   * These instructions define the evaluation criteria, context, and expected behavior.
   * Instructions must contain placeholders appropriate for the evaluation level
   * (e.g., `{context}`, `{available_tools}` for SESSION level).
   *
   * Note: Evaluators using reference-input placeholders (e.g., `{expected_tool_trajectory}`,
   * `{assertions}`, `{expected_response}`) are only compatible with on-demand evaluation,
   * not online evaluation.
   *
   * @see https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/custom-evaluators.html
   */
  readonly instructions: string;

  /**
   * The identifier of the Amazon Bedrock model to use for evaluation.
   *
   * Accepts standard model IDs (e.g., `'anthropic.claude-sonnet-4-6'`)
   * and cross-region inference profile IDs with region prefixes
   * (e.g., `'us.anthropic.claude-sonnet-4-6'`, `'eu.anthropic.claude-sonnet-4-6'`).
   */
  readonly modelId: string;

  /**
   * The rating scale that defines how the evaluator should score agent performance.
   */
  readonly ratingScale: EvaluatorRatingScale;

  /**
   * Optional inference configuration parameters that control model behavior during evaluation.
   *
   * When not specified, the foundation model uses its own default values for
   * maxTokens, temperature, and topP.
   *
   * @default - The foundation model's default inference parameters are used
   * @see https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/custom-evaluators.html
   */
  readonly inferenceConfig?: EvaluatorInferenceConfig;

  /**
   * Additional model-specific request fields.
   *
   * @default - No additional fields
   */
  readonly additionalModelRequestFields?: { [key: string]: any };
}

/**
 * Options for configuring a code-based custom evaluator using a Lambda function.
 *
 * Uses a Lambda function to implement custom evaluation logic.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export interface CodeBasedOptions {
  /**
   * The Lambda function used for evaluation.
   *
   * The function will be granted invoke permissions for the
   * `bedrock-agentcore.amazonaws.com` service principal, scoped
   * to this specific evaluator resource.
   */
  readonly lambdaFunction: lambda.IFunction;

  /**
   * The timeout for the Lambda function invocation during evaluation.
   *
   * When not specified, the AgentCore evaluation service uses its default
   * timeout for Lambda-based evaluators.
   *
   * @default - The AgentCore evaluation service's default Lambda timeout is used
   * @see https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/custom-evaluators.html
   */
  readonly timeout?: Duration;
}

/**
 * Represents a rating scale for custom LLM-as-a-Judge evaluators.
 *
 * Rating scales define how the evaluator scores agent performance.
 * Use either categorical (discrete labels) or numerical (labeled numeric values) scales.
 *
 * @example
 * // Categorical rating scale
 * const categorical = agentcore.EvaluatorRatingScale.categorical([
 *   { label: 'Good', definition: 'The response fully addresses the query.' },
 *   { label: 'Bad', definition: 'The response fails to address the query.' },
 * ]);
 *
 * // Numerical rating scale
 * const numerical = agentcore.EvaluatorRatingScale.numerical([
 *   { label: 'Poor', definition: 'Inadequate response.', value: 1 },
 *   { label: 'Good', definition: 'Adequate response.', value: 3 },
 *   { label: 'Excellent', definition: 'Outstanding response.', value: 5 },
 * ]);
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export class EvaluatorRatingScale {
  /**
   * Creates a categorical rating scale.
   *
   * Categorical scales define discrete labels for scoring, such as "Good" / "Bad"
   * or "Pass" / "Fail".
   *
   * @param options - The categorical rating options (at least 1 required)
   */
  public static categorical(options: CategoricalRatingOption[]): EvaluatorRatingScale {
    throwIfInvalid(validateCategoricalRatingScale, options);
    return new EvaluatorRatingScale({ categorical: options });
  }

  /**
   * Creates a numerical rating scale.
   *
   * Numerical scales define labeled numeric values for scoring, such as
   * 1 (Poor) through 5 (Excellent).
   *
   * @param options - The numerical rating options (at least 1 required)
   */
  public static numerical(options: NumericalRatingOption[]): EvaluatorRatingScale {
    throwIfInvalid(validateNumericalRatingScale, options);
    return new EvaluatorRatingScale({ numerical: options });
  }

  private readonly config: bedrockagentcore.CfnEvaluator.RatingScaleProperty;

  private constructor(config: bedrockagentcore.CfnEvaluator.RatingScaleProperty) {
    this.config = config;
  }

  /**
   * Binds the rating scale to produce the L1 property.
   * @internal
   */
  public _bind(): bedrockagentcore.CfnEvaluator.RatingScaleProperty {
    return this.config;
  }
}

/**
 * Configuration for a custom evaluator.
 *
 * Defines how an evaluator assesses agent performance. Supports two strategies:
 * - **LLM-as-a-Judge**: Uses a foundation model with custom instructions and a rating scale.
 * - **Code-based**: Uses a Lambda function for custom evaluation logic.
 *
 * @example
 * // LLM-as-a-Judge evaluator
 * const llmConfig = agentcore.EvaluatorConfig.llmAsAJudge({
 *   instructions: 'Evaluate whether the agent response is helpful.',
 *   modelId: 'us.anthropic.claude-sonnet-4-6',
 *   ratingScale: agentcore.EvaluatorRatingScale.categorical([
 *     { label: 'Good', definition: 'The response is helpful.' },
 *     { label: 'Bad', definition: 'The response is not helpful.' },
 *   ]),
 * });
 *
 * // Code-based evaluator
 * declare const myEvalFunction: lambda.IFunction;
 * const codeConfig = agentcore.EvaluatorConfig.codeBased({
 *   lambdaFunction: myEvalFunction,
 * });
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export class EvaluatorConfig {
  /**
   * Creates an LLM-as-a-Judge evaluator configuration.
   *
   * Uses a foundation model to assess agent performance based on custom
   * instructions and a rating scale.
   *
   * @param options - The LLM-as-a-Judge configuration options
   */
  public static llmAsAJudge(options: LlmAsAJudgeOptions): EvaluatorConfig {
    throwIfInvalid(validateInstructions, options.instructions);

    const modelConfig: bedrockagentcore.CfnEvaluator.EvaluatorModelConfigProperty = {
      bedrockEvaluatorModelConfig: {
        modelId: options.modelId,
        ...(options.inferenceConfig !== undefined ? {
          inferenceConfig: {
            maxTokens: options.inferenceConfig.maxTokens,
            temperature: options.inferenceConfig.temperature,
            topP: options.inferenceConfig.topP,
          },
        } : {}),
        ...(options.additionalModelRequestFields !== undefined ? {
          additionalModelRequestFields: options.additionalModelRequestFields,
        } : {}),
      },
    };

    const cfnConfig: bedrockagentcore.CfnEvaluator.EvaluatorConfigProperty = {
      llmAsAJudge: {
        instructions: options.instructions,
        modelConfig,
        ratingScale: options.ratingScale._bind(),
      },
    };

    return new EvaluatorConfig(cfnConfig);
  }

  /**
   * Creates a code-based evaluator configuration using a Lambda function.
   *
   * The Lambda function implements custom evaluation logic. The function will
   * automatically be granted invoke permissions for the bedrock-agentcore service.
   *
   * @param options - The code-based configuration options
   */
  public static codeBased(options: CodeBasedOptions): EvaluatorConfig {
    const timeoutInSeconds = options.timeout?.toSeconds();

    const cfnConfig: bedrockagentcore.CfnEvaluator.EvaluatorConfigProperty = {
      codeBased: {
        lambdaConfig: {
          lambdaArn: options.lambdaFunction.functionArn,
          ...(timeoutInSeconds !== undefined ? {
            lambdaTimeoutInSeconds: timeoutInSeconds,
          } : {}),
        },
      },
    };

    return new EvaluatorConfig(cfnConfig, options.lambdaFunction);
  }

  /**
   * The Lambda function used for code-based evaluation, if applicable.
   */
  public readonly lambdaFunction?: lambda.IFunction;

  private readonly cfnConfig: bedrockagentcore.CfnEvaluator.EvaluatorConfigProperty;

  private constructor(
    cfnConfig: bedrockagentcore.CfnEvaluator.EvaluatorConfigProperty,
    lambdaFunction?: lambda.IFunction,
  ) {
    this.cfnConfig = cfnConfig;
    this.lambdaFunction = lambdaFuncti
```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/evaluator.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

import type { IEvaluator } from './evaluator-base';
import type { BuiltinEvaluator, EvaluatorReferenceBindResult } from './types';

/**
 * Represents a reference to an evaluator for online evaluation.
 *
 * Use the static factory methods to create evaluator references:
 * - `EvaluatorReference.builtin()` for built-in evaluators
 * - `EvaluatorReference.custom()` for custom evaluators
 *
 * @example
 * // Using built-in evaluators
 * const helpfulness = agentcore.EvaluatorReference.builtin(agentcore.BuiltinEvaluator.HELPFULNESS);
 *
 * // Using custom evaluators
 * declare const myCustomEvaluator: agentcore.IEvaluator;
 * const custom = agentcore.EvaluatorReference.custom(myCustomEvaluator);
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export class EvaluatorReference {
  /**
   * Creates a reference to a built-in evaluator.
   *
   * Built-in evaluators are provided by Amazon Bedrock AgentCore and assess
   * different aspects of agent performance at various levels (session, trace, or tool call).
   *
   * @param evaluator - The built-in evaluator to reference
   * @returns An EvaluatorReference instance
   *
   * @example
   * const helpfulness = agentcore.EvaluatorReference.builtin(agentcore.BuiltinEvaluator.HELPFULNESS);
   * const goalSuccess = agentcore.EvaluatorReference.builtin(agentcore.BuiltinEvaluator.GOAL_SUCCESS_RATE);
   */
  public static builtin(evaluator: BuiltinEvaluator): EvaluatorReference {
    return new EvaluatorReference(evaluator.value);
  }

  /**
   * Creates a reference to a custom evaluator.
   *
   * Custom evaluators are created using the `Evaluator` construct and can be
   * LLM-as-a-Judge or code-based (Lambda) evaluators.
   *
   * @param evaluator - The custom evaluator construct to reference
   * @returns An EvaluatorReference instance
   *
   * @example
   * declare const myCustomEvaluator: agentcore.IEvaluator;
   * const ref = agentcore.EvaluatorReference.custom(myCustomEvaluator);
   */
  public static custom(evaluator: IEvaluator): EvaluatorReference {
    return new EvaluatorReference(evaluator.evaluatorId);
  }

  /**
   * The evaluator identifier.
   */
  public readonly evaluatorId: string;

  private constructor(evaluatorId: string) {
    this.evaluatorId = evaluatorId;
  }

  /**
   * Binds the evaluator reference to produce the L1 property.
   */
  public bind(): EvaluatorReferenceBindResult {
    return {
      evaluatorId: this.evaluatorId,
    };
  }
}

```

### Core Architecture Module: `packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/online-evaluation-base.ts`
```
/**
 *  Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
 *
 *  Licensed under the Apache License, Version 2.0 (the "License"). You may not use this file except in compliance
 *  with the License. A copy of the License is located at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 *  or in the 'license' file accompanying this file. This file is distributed on an 'AS IS' BASIS, WITHOUT WARRANTIES
 *  OR CONDITIONS OF ANY KIND, express or implied. See the License for the specific language governing permissions
 *  and limitations under the License.
 */

import { Resource, type IResource, type ResourceProps } from 'aws-cdk-lib';
import type { IOnlineEvaluationConfigRef, OnlineEvaluationConfigReference } from 'aws-cdk-lib/aws-bedrockagentcore';
import * as iam from 'aws-cdk-lib/aws-iam';
import type { Construct } from 'constructs';

/**
 * Interface for OnlineEvaluationConfig resources.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export interface IOnlineEvaluationConfig extends IResource, iam.IGrantable, IOnlineEvaluationConfigRef {
  /**
   * The ARN of the online evaluation configuration.
   * @attribute
   */
  readonly onlineEvaluationConfigArn: string;

  /**
   * The unique identifier of the online evaluation configuration.
   * @attribute
   */
  readonly onlineEvaluationConfigId: string;

  /**
   * The name of the online evaluation configuration.
   * @attribute
   */
  readonly onlineEvaluationConfigName: string;

  /**
   * The IAM execution role for the evaluation.
   */
  readonly executionRole?: iam.IRole;

  /**
   * The lifecycle status of the configuration (CREATING, ACTIVE, FAILED, DELETING).
   * @attribute
   */
  readonly status?: string;

  /**
   * The execution status of the evaluation (ENABLED or DISABLED).
   */
  readonly executionStatus?: string;

  /**
   * The timestamp when the configuration was created.
   * @attribute
   */
  readonly createdAt?: string;

  /**
   * The timestamp when the configuration was last updated.
   * @attribute
   */
  readonly updatedAt?: string;

  /**
   * Grant the given principal identity permissions to perform actions on this configuration.
   */
  grant(grantee: iam.IGrantable, ...actions: string[]): iam.Grant;
}

/**
 * Abstract base class for OnlineEvaluationConfig.
 * Contains methods and attributes valid for configurations either created with CDK or imported.
 * @deprecated Use the equivalent construct from `aws-cdk-lib/aws-bedrockagentcore` instead.
 */
export abstract class OnlineEvaluationBase extends Resource implements IOnlineEvaluationConfig {
  public abstract readonly onlineEvaluationConfigArn: string;
  public abstract readonly onlineEvaluationConfigId: string;
  public abstract readonly onlineEvaluationConfigName: string;
  public abstract readonly executionRole?: iam.IRole;
  public abstract readonly status?: string;
  public abstract readonly executionStatus?: string;
  public abstract readonly createdAt?: string;
  public abstract readonly updatedAt?: string;

  /**
   * The principal to grant permissions to.
   */
  public abstract readonly grantPrincipal: iam.IPrincipal;

  constructor(scope: Construct, id: string, props: ResourceProps = {}) {
    super(scope, id, props);
  }

  /**
   * A reference to this OnlineEvaluationConfig resource.
   */
  public get onlineEvaluationConfigRef(): OnlineEvaluationConfigReference {
    return {
      onlineEvaluationConfigArn: this.onlineEvaluationConfigArn,
    };
  }

  /**
   * Grants IAM actions to the IAM Principal.
   *
   * [disable-awslint:no-grants]
   *
   * @param grantee - The IAM principal to grant permissions to
   * @param actions - The actions to grant
   * @returns An IAM Grant object representing the granted permissions
   */
  public grant(grantee: iam.IGrantable, ...actions: string[]): iam.Grant {
    return iam.Grant.addToPrincipal({
      grantee,
      actions,
      resourceArns: [this.onlineEvaluationConfigArn],
      scope: this,
    });
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #40224** (2026-12-20): **docs(ec2): point IVolume grant docs to methods that exist**
  *Symptoms*: ### Issue # (if applicable)  Closes #23028.  ### Reason for this change  The doc comments on `IVolume.grantAttachVolume` and `IVolume.grantDetachVolume` tell readers to use `IVolume.grantAttachVolumeToSelf` and `IVolume.grantDetachVolumeFromSelf`. Neither method exists on `IVolume` or anywhere in `packages/aws-cdk-lib/aws-ec2/lib`.  ### Description of changes  Doc comments only. The two references now name the existing methods that the next doc comments describe for this purpose: `IVolume.grantAttachVolumeByResourceTag` ("If you are looking to grant an Instance, AutoScalingGroup, EC2-Fleet, SpotFleet, ECS host, etc the ability to attach this volume to **itself** then this is the method you want to use") and `IVolume.grantDetachVolumeByResourceTag` ("implemented via the same mechanism as `IVolume.grantAttachVolumeByResourceTag`"). A maintainer confirmed this in the issue: https://github.com/aws/aws-cdk/issues/23028 (peterwoodworth: "try out this method `grant_attach_volume_by_resource_tag`").  Source read for this change: upstream code at `packages/aws-cdk-lib/aws-ec2/lib/volume.ts` on `main` (methods at the `IVolume` interface and `VolumeBase`).  ### Describe any new or updated permissions being added  None.  ### Description of how you validated changes  Comment-only change. Searched `packages/aws-cdk-lib/aws-ec2/lib` for `ToSelf` and `FromSelf`: the only hits were these two comments.  ### Checklist - [x] My code adheres to the [CONTRIBUTING GUIDE](https://github.com/aws/aws-
  **Post-Mortem & Fix Analysis**:
  > Queue requested — [the merge queue status](https://github.com/aws/aws-cdk/pull/40224#issuecomment-7888304081) continues in another comment.
  > **Automated review**  A maintainer will still review this — treat the notes below as a starting point.  📌 Commit [`6abf214`](https://github.com/aws/aws-cdk/pull/40224/commits/6abf21415079ba71cd623eee2200b09400e0d5ef)  This PR fixes two doc comments on `IVolume` in `aws-ec2/lib/volume.ts` (closes #23028). The CAUTION notes on `grantAttachVolume` and `grantDetachVolume` named `grantAttachVolumeToSelf` and `grantDetachVolumeFromSelf`, which don't exist. They now name `grantAttachVolumeByResourceTag` and `grantDetachVolumeByResourceTag`, which `IVolume` declares and `VolumeBase` implements. Those methods scope the grant with resource-tag conditions, so they avoid the instance-role/instance reference cycle that the CAUTION text warns about. The new references use backticks, like the existing reference in the same file. No API, synthesis or runtime behavior changes. I found no issues on this change.  Open findings: 🔴 0 blocking · 🟡 0 recommended · ⚪ 0 optional.  --- Generated automaticall

- **Issue #39989** (2026-12-13): **(aws-eks): kubectl provider fails to deploy with `KubectlV37Layer` since 2.278.0, because the AWS CLI layer grew to 137 MB**
  *Symptoms*: ### Describe the bug  Since `aws-cdk-lib` 2.278.0, a Lambda function that uses both the AWS CLI layer (`AwsCliLayer`) and `KubectlV37Layer` fails to deploy:  ``` Layers consume more than the available size of 262144000 bytes ```  The kubectl provider handler of `aws-eks` adds exactly these two layers (`aws-eks/lib/kubectl-provider.ts`), so a `Cluster` with `kubectlLayer: new KubectlV37Layer(...)` cannot be deployed. The kubectl provider of `aws-eks-v2` adds the same two layers (`aws-eks-v2/lib/kubectl-provider.ts`), so it should be affected too. I reproduced the failure with a minimal app, without an EKS cluster, and in the `aws-eks` integ test `integ.alb-controller` with Kubernetes 1.37 (#39870).  The cause is the AWS CLI layer, not the kubectl layer. 2.278.0 moved the pinned `@aws-cdk/asset-awscli-v1` from 2.2.292 to 2.2.297 (#38555). From 2.2.293 (AWS CLI 1.46), the layer ships the botocore service models uncompressed, and its unzipped size grew from 37 MB to 137 MB, while the zip stayed at 22 MB. This is reported in cdklabs/awscdk-asset-awscli#1550.  | package | version | zip (bytes) | unzipped (bytes) | |---|---|---|---| | `@aws-cdk/asset-awscli-v1` | 2.2.292 (aws-cdk-lib ≤ 2.277.0) | 22,004,168 | 36,891,567 | | `@aws-cdk/asset-awscli-v1` | 2.2.297 (aws-cdk-lib 2.278.0) | 22,010,865 | 136,694,876 | | `@aws-cdk/lambda-layer-kubectl-v36` | 2.0.1 | 37,563,196 | 123,826,500 | | `@aws-cdk/lambda-layer-kubectl-v37` | 2.0.0 | 38,667,155 | 128,201,026 |  With 2.278.0, AWS CLI + 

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

### Incident Patch 1: `cb24fcbd` (2026-12-21)
**Commit Message**: fix: remove the AWS::CDK L1 module that CDK metadata already covers (#40244)

### Issue # (if applicable)

None. This fixes the broken `main` build.

### Reason for this change

`AWS::CDK::Metadata` was recently made a fully registered CloudFormation resource, so it now shows up in the CloudFormation spec. The L1 update in #40239 bumped `@aws-cdk/aws-service-spec` to 0.1.244 and picked it up as a new `AWS::CDK` service. Codegen then created an `aws-cdk` submodule in `aws-cdk-lib` and `@aws-cdk/cfn-property-mixins`. We missed this in the review of #40239.

CDK already adds this resource to every stack through its own metadata code, so it does not need a separate L1 service module. Its Python module name would also be `aws_cdk.aws_cdk`.

We found this through the rosetta step of the `main` build. The generated example for `CfnMetadataPropsMixin` imports `aws_cdk as cdk` from `@aws-cdk/cfn-property-mixins` next to `* as cdk` from `aws-cdk-lib`. `jsii-rosetta extract` fails on it in strict mode, so `pack.sh` fails:

```
@aws-cdk.cfn-property-mixins.aws_cdk.CfnMetadataPropsMixin-example.ts:5:21 - error TS2300: Duplicate identifier 'cdk'.
@aws-cdk.cfn-property-mixins.aws_cdk.CfnMetadataP

**File**: `packages/@aws-cdk/cfn-property-mixins/package.json` (modified, +0/-1)
```diff
@@ -59,7 +59,6 @@
     "./aws-budgets": "./lib/services/aws-budgets/index.js",
     "./aws-cases": "./lib/services/aws-cases/index.js",
     "./aws-cassandra": "./lib/services/aws-cassandra/index.js",
-    "./aws-cdk": "./lib/services/aws-cdk/index.js",
     "./aws-ce": "./lib/services/aws-ce/index.js",
     "./aws-certificatemanager": "./lib/services/aws-certificatemanager/index.js",
     "./aws-chatbot": "./lib/services/aws-chatbot/index.js",
```

**File**: `packages/aws-cdk-lib/aws-cdk/.jsiirc.json` (removed, +0/-13)
```diff
@@ -1,13 +0,0 @@
-{
-  "targets": {
-    "java": {
-      "package": "software.amazon.awscdk.services.cdk"
-    },
-    "dotnet": {
-      "namespace": "Amazon.CDK.AWS.CDK"
-    },
-    "python": {
-      "module": "aws_cdk.aws_cdk"
-    }
-  }
-}
```

**File**: `packages/aws-cdk-lib/aws-cdk/README.md` (removed, +0/-39)
```diff
@@ -1,39 +0,0 @@
-# AWS::CDK Construct Library
-<!--BEGIN STABILITY BANNER-->
-
----
-
-![cfn-resources: Stable](https://img.shields.io/badge/cfn--resources-stable-success.svg?style=for-the-badge)
-
-> All classes with the `Cfn` prefix in this module ([CFN Resources]) are always stable and safe to use.
->
-> [CFN Resources]: https://docs.aws.amazon.com/cdk/latest/guide/constructs.html#constructs_lib
-
----
-
-<!--END STABILITY BANNER-->
-
-This module is part of the [AWS Cloud Development Kit](https://github.com/aws/aws-cdk) project.
-
-```ts nofixture
-import * as cdk from 'aws-cdk-lib/aws-cdk';
-```
-
-<!--BEGIN CFNONLY DISCLAIMER-->
-
-There are no official hand-written ([L2](https://docs.aws.amazon.com/cdk/latest/guide/constructs.html#constructs_lib)) constructs for this service yet. Here are some suggestions on how to proceed:
-
-- Search [Construct Hub for CDK construct libraries](https://constructs.dev/search?q=cdk)
-- Use the automatically generated [L1](https://docs.aws.amazon.com/cdk/latest/guide/constructs.html#constructs_l1_using) constructs, in the same way you would use [the CloudFormation AWS::CDK resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_CDK.html) directly.
-
-
-<!--BEGIN CFNONLY DISCLAIMER-->
-
-There are no hand-written ([L2](https://docs.aws.amazon.com/cdk/latest/guide/constructs.html#constructs_lib)) constructs for this service yet. 
-However, you can still use the automatically generated [L1](https://docs.aws.amazon.com/cdk/latest/guide/constructs.html#constructs_l1_using) constructs, and use this service exactly as you would using CloudFormation directly.
-
-For more information on the resources and properties available for this service, see the [CloudFormation documentation for AWS::CDK](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_CDK.html).
-
-(Read the [CDK Contributing Guide](https://github.com/aws/aws-cdk/blob/main/CONTRIBUTING.md) and submit an RFC if you are interested in contributing to this construct library.)
-
-<!--END CFNONLY DISCLAIMER-->
```

**File**: `packages/aws-cdk-lib/aws-cdk/index.ts` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-export * from './lib';
```

**File**: `packages/aws-cdk-lib/aws-cdk/lib/index.ts` (removed, +0/-2)
```diff
@@ -1,2 +0,0 @@
-// AWS::CDK Cloudformation Resources
-export * from './cdk.generated';
```

**File**: `packages/aws-cdk-lib/index.ts` (modified, +0/-1)
```diff
@@ -53,7 +53,6 @@ export * as aws_braket from './aws-braket';
 export * as aws_budgets from './aws-budgets';
 export * as aws_cases from './aws-cases';
 export * as aws_cassandra from './aws-cassandra';
-export * as aws_cdk from './aws-cdk';
 export * as aws_ce from './aws-ce';
 export * as aws_certificatemanager from './aws-certificatemanager';
 export * as aws_chatbot from './aws-chatbot';
```

**File**: `packages/aws-cdk-lib/package.json` (modified, +0/-1)
```diff
@@ -266,7 +266,6 @@
     "./aws-budgets": "./aws-budgets/index.js",
     "./aws-cases": "./aws-cases/index.js",
     "./aws-cassandra": "./aws-cassandra/index.js",
-    "./aws-cdk": "./aws-cdk/index.js",
     "./aws-ce": "./aws-ce/index.js",
     "./aws-certificatemanager": "./aws-certificatemanager/index.js",
     "./aws-chatbot": "./aws-chatbot/index.js",
```

**File**: `packages/aws-cdk-lib/scripts/scope-map.json` (modified, +0/-7)
```diff
@@ -374,13 +374,6 @@
       }
     ]
   },
-  "aws-cdk": {
-    "scopes": [
-      {
-        "namespace": "AWS::CDK"
-      }
-    ]
-  },
   "aws-ce": {
     "scopes": [
       {
```

---

### Incident Patch 2: `e3c4bdb8` (2026-12-21)
**Commit Message**: fix: external symlinks are not blocked during publishing (#40202)

This is a follow-up to https://github.com/aws/aws-cdk-cli/pull/2177 and an alternative solution to https://github.com/aws/aws-cdk/pull/40189.

The root problem is that symlinks are followed at publish time, which the CLI now allows switching off. Disallow external symlinks in publishing by default, with an option to turn it back on.

Also in this PR:

- Upgrades `cloud-assembly-schema` and `cloud-assembly-api`, update some code to match new API shapes.

----

*By submitting this pull request, I confirm that my contribution is made under the terms of the Apache-2.0 license*

**File**: `package.json` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@
     "synthetic-examples": "cdk-generate-synthetic-examples"
   },
   "devDependencies": {
-    "@aws-cdk/cloud-assembly-schema": "^55.7.0",
+    "@aws-cdk/cloud-assembly-schema": "^56",
     "@nx/workspace": "^24",
     "@types/node": "^20",
     "@types/prettier": "2.6.0",
```

**File**: `packages/@aws-cdk/app-staging-synthesizer-alpha/test/app-staging-synthesizer.test.ts` (modified, +1/-0)
```diff
@@ -246,6 +246,7 @@ describe(AppStagingSynthesizer, () => {
         source: {
           packaging: 'zip',
           path: `asset.${assetHash}`,
+          symlinks: 'FOLLOW_INTERNAL_REJECT_EXTERNAL' as cxschema.FileAssetSymlinks,
         },
         destinations: {
           '000000000000-us-east-1-daac07d9': {
```

**File**: `packages/@aws-cdk/aws-ec2-alpha/README.md` (modified, +3/-3)
```diff
@@ -251,7 +251,7 @@ const subnet = new SubnetV2(this, 'Subnet', {
   vpc: myVpc,
   availabilityZone: 'eu-west-2a',
   ipv4CidrBlock: new IpCidr('10.0.0.0/24'),
-  subnetType: SubnetType.PRIVATE });
+  subnetType: SubnetType.PRIVATE_WITH_EGRESS });
 
 const dynamoEndpoint = new ec2.GatewayVpcEndpoint(this, 'DynamoEndpoint', {
   service: ec2.GatewayVpcEndpointAwsService.DYNAMODB,
@@ -442,10 +442,10 @@ const subnet = new SubnetV2(this, 'Subnet', {
   availabilityZone: 'eu-west-2a',
   ipv4CidrBlock: new IpCidr('10.0.0.0/24'),
   ipv6CidrBlock: new IpCidr('2001:db8:1::/64'),
-  subnetType: SubnetType.PRIVATE });
+  subnetType: SubnetType.PRIVATE_WITH_EGRESS });
 
 myVpc.addEgressOnlyInternetGateway({
-  subnets: [{subnetType: SubnetType.PRIVATE}],
+  subnets: [{subnetType: SubnetType.PRIVATE_WITH_EGRESS}],
   destination: '::/60',
 })
 ```
```

**File**: `packages/@aws-cdk/aws-kinesisanalytics-flink-alpha/README.md` (modified, +13/-2)
```diff
@@ -24,12 +24,23 @@ guide](https://docs.aws.amazon.com/kinesisanalytics/latest/java/).
 
 To create a new Flink application, use the `Application` construct:
 
-[simple flink application](test/integ.application.lit.ts)
+```ts
+const flinkApp = new flink.Application(this, 'Application', {
+  code: flink.ApplicationCode.fromAsset(path.join(__dirname, 'code-asset')),
+  runtime: flink.Runtime.FLINK_2_2,
+});
+```
 
 The `code` property can use `fromAsset` as shown above to reference a local jar
 file in s3 or `fromBucket` to reference a file in s3.
 
-[flink application using code from bucket](test/integ.application-code-from-bucket.lit.ts)
+```ts
+declare const bucket: s3.Bucket;
+new flink.Application(this, 'App', {
+  code: flink.ApplicationCode.fromBucket(bucket, 'my-app.jar'),
+  runtime: flink.Runtime.FLINK_2_2,
+});
+```
 
 The `propertyGroups` property provides a way of passing arbitrary runtime
 properties to your Flink application. You can use the
```

**File**: `packages/@aws-cdk/aws-kinesisanalytics-flink-alpha/rosetta/default.ts-fixture` (modified, +1/-0)
```diff
@@ -1,4 +1,5 @@
 // Fixture with packages imported, but nothing else
+import * as path from 'path';
 import { Construct } from 'constructs';
 import { Duration, Stack } from 'aws-cdk-lib';  
 import * as ec2 from 'aws-cdk-lib/aws-ec2';
```

**File**: `packages/@aws-cdk/cx-api/package.json` (modified, +3/-3)
```diff
@@ -86,15 +86,15 @@
   },
   "dependencies": {
     "semver": "^7.8.6",
-    "@aws-cdk/cloud-assembly-api": "^2.5.0"
+    "@aws-cdk/cloud-assembly-api": "^3.1.1"
   },
   "peerDependencies": {
-    "@aws-cdk/cloud-assembly-schema": ">=54.24.0"
+    "@aws-cdk/cloud-assembly-schema": ">=56.0.0"
   },
   "license": "Apache-2.0",
   "devDependencies": {
     "@aws-cdk/cdk-build-tools": "0.0.0",
-    "@aws-cdk/cloud-assembly-schema": "^55.7.0",
+    "@aws-cdk/cloud-assembly-schema": "^56.0.0",
     "@aws-cdk/pkglint": "0.0.0",
     "@types/jest": "^29.5.14",
     "@types/mock-fs": "^4.13.4",
```

**File**: `packages/aws-cdk-lib/NOTICE` (modified, +0/-23)
```diff
@@ -264,29 +264,6 @@ SOFTWARE.
 
 ----------------
 
-** json-source-map - https://www.npmjs.com/package/json-source-map
-Copyright (c) 2017 Evgeny Poberezkin
-
-Permission is hereby granted, free of charge, to any person obtaining a copy
-of this software and associated documentation files (the "Software"), to deal
-in the Software without restriction, including without limitation the rights
-to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
-copies of the Software, and to permit persons to whom the Software is
-furnished to do so, subject to the following conditions:
-
-The above copyright notice and this permission notice shall be included in all
-copies or substantial portions of the Software.
-
-THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
-IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
-FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
-AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
-LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
-OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
-SOFTWARE.
-
-----------------
-
 ** punycode - https://www.npmjs.com/package/punycode
 Copyright Mathias Bynens <https://mathiasbynens.be/>
 
```

**File**: `packages/aws-cdk-lib/aws-elasticloadbalancingv2/README.md` (modified, +1/-1)
```diff
@@ -543,7 +543,7 @@ declare const vpc: ec2.Vpc;
 const lb = new elbv2.NetworkLoadBalancer(this, 'LB', {
   vpc,
   vpcSubnets: {
-    subnetType: ec2.SubnetType.PRIVATE,
+    subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS,
   },
 });
 ```
```

---

### Incident Patch 3: `fae9c733` (2026-12-21)
**Commit Message**: fix(s3-deployment): "unable to calculate hash" when copying cross-region (#40208)

### Issue # (if applicable)

None

### Reason for this change

The Node.js `BucketDeployment` handler (`@aws-cdk/aws-s3-deployment:modernResource`, introduced in #39435) fails whenever the destination bucket is in a different region than the handler's Lambda function:

```
Error: Unable to calculate hash for flowing readable stream
```

The handler addressed every bucket with one S3 client in its own region, created with `followRegionRedirects: true`. That option recovers from a request sent to the wrong region by sending it again to the region named in S3's 301 response. A streamed `PutObject` can't be sent again, because the first attempt has already consumed the body, so the SDK can't hash it for the retry.

Both upload paths stream: an object deployed whole (`extract: false`), and each entry of an extracted archive. So every deployment to a bucket in another region fails. One example is a StackSet that copies its assets to a bucket in each target region.

The existing integ tests didn't catch it, because they all deploy to a bucket in the same region as the handler.

### Description of changes

-

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/CdkPipelineCfnActionStack.assets.json` (modified, +7/-7)
```diff
@@ -16,16 +16,16 @@
         }
       }
     },
-    "5b173203f4cd67c083f590a614194b0cee64697e1208ea43f70519d0f3d2857a": {
+    "c2abf0b5d9c19d434fc72113acb694bdf0b56a575a95b4f6365ba3531019afe3": {
       "displayName": "Custom::CDKBucketDeployment8693BB64968944B69AAFB0CC9EB8756C/Code",
       "source": {
-        "path": "asset.5b173203f4cd67c083f590a614194b0cee64697e1208ea43f70519d0f3d2857a",
+        "path": "asset.c2abf0b5d9c19d434fc72113acb694bdf0b56a575a95b4f6365ba3531019afe3",
         "packaging": "zip"
       },
       "destinations": {
-        "12345678-test-region-f476d5cb": {
+        "12345678-test-region-220a0dfe": {
           "bucketName": "cdk-hnb659fds-assets-12345678-test-region",
-          "objectKey": "5b173203f4cd67c083f590a614194b0cee64697e1208ea43f70519d0f3d2857a.zip",
+          "objectKey": "c2abf0b5d9c19d434fc72113acb694bdf0b56a575a95b4f6365ba3531019afe3.zip",
           "region": "test-region",
           "assumeRoleArn": "arn:${AWS::Partition}:iam::12345678:role/cdk-hnb659fds-file-publishing-role-12345678-test-region"
         }
@@ -46,16 +46,16 @@
         }
       }
     },
-    "ea469433bf4344be7d2c38a5f10eb3d54a4ae07472a892eb26e3fb78a46d50fd": {
+    "24d4d9ba42fd9ba21b103ddf6be70c1d80ec10dc4c58ce8950e881aba194a709": {
       "displayName": "CdkPipelineCfnActionStack Template",
       "source": {
         "path": "CdkPipelineCfnActionStack.template.json",
         "packaging": "file"
       },
       "destinations": {
-        "12345678-test-region-98c782f0": {
+        "12345678-test-region-fb403441": {
           "bucketName": "cdk-hnb659fds-assets-12345678-test-region",
-          "objectKey": "ea469433bf4344be7d2c38a5f10eb3d54a4ae07472a892eb26e3fb78a46d50fd.json",
+          "objectKey": "24d4d9ba42fd9ba21b103ddf6be70c1d80ec10dc4c58ce8950e881aba194a709.json",
           "region": "test-region",
           "assumeRoleArn": "arn:${AWS::Partition}:iam::12345678:role/cdk-hnb659fds-file-publishing-role-12345678-test-region"
         }
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/CdkPipelineCfnActionStack.metadata.json` (modified, +0/-8)
```diff
@@ -836,14 +836,6 @@
         ]
       }
     },
-    {
-      "type": "aws:cdk:analytics:method",
-      "data": {
-        "addToPolicy": [
-          {}
-        ]
-      }
-    },
     {
       "type": "aws:cdk:analytics:method",
       "data": {
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/CdkPipelineCfnActionStack.template.json` (modified, +1/-1)
```diff
@@ -361,7 +361,7 @@
     ],
     "Code": {
      "S3Bucket": "cdk-hnb659fds-assets-12345678-test-region",
-     "S3Key": "5b173203f4cd67c083f590a614194b0cee64697e1208ea43f70519d0f3d2857a.zip"
+     "S3Key": "c2abf0b5d9c19d434fc72113acb694bdf0b56a575a95b4f6365ba3531019afe3.zip"
     },
     "Environment": {
      "Variables": {
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/asset.5b173203f4cd67c083f590a614194b0cee64697e1208ea43f70519d0f3d2857a/index.js` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-"use strict";var Rt=Object.create;var F=Object.defineProperty;var It=Object.getOwnPropertyDescriptor;var Lt=Object.getOwnPropertyNames;var Pt=Object.getPrototypeOf,At=Object.prototype.hasOwnProperty;var C=(t,e)=>()=>{try{return e||t((e={exports:{}}).exports,e),e.exports}catch(r){throw e=0,r}},kt=(t,e)=>{for(var r in e)F(t,r,{get:e[r],enumerable:!0})},le=(t,e,r,n)=>{if(e&&typeof e=="object"||typeof e=="function")for(let i of Lt(e))!At.call(t,i)&&i!==r&&F(t,i,{get:()=>e[i],enumerable:!(n=It(e,i))||n.enumerable});return t};var h=(t,e,r)=>(r=t!=null?Rt(Pt(t)):{},le(e||!t||!t.__esModule?F(r,"default",{value:t,enumerable:!0}):r,t)),Ot=t=>le(F({},"__esModule",{value:!0}),t);var ke=C(($r,Ae)=>{"use strict";var Z=class{constructor(e){this.value=e,this.next=void 0}},G=class{constructor(){this.clear()}enqueue(e){let r=new Z(e);this._head?(this._tail.next=r,this._tail=r):(this._head=r,this._tail=r),this._size++}dequeue(){let e=this._head;if(e)return this._head=this._head.next,this._size--,e.value}clear(){this._head=void 0,this._tail=void 0,this._size=0}get size(){return this._size}*[Symbol.iterator](){let e=this._head;for(;e;)yield e.value,e=e.next}};Ae.exports=G});var ze=C((jr,Oe)=>{"use strict";var Ht=ke(),Jt=t=>{if(!((Number.isInteger(t)||t===1/0)&&t>0))throw new TypeError("Expected `concurrency` to be a number from 1 and up");let e=new Ht,r=0,n=()=>{r--,e.size>0&&e.dequeue()()},i=async(s,c,...u)=>{r++;let d=(async()=>s(...u))();c(d);try{await d}catch{}n()},a=(s,c,...u)=>{e.enqueue(i.bind(null,s,c,...u)),(async()=>(await Promise.resolve(),r<t&&e.size>0&&e.dequeue()()))()},o=(s,...c)=>new Promise(u=>{a(s,u,...c)});return Object.defineProperties(o,{activeCount:{get:()=>r},pendingCount:{get:()=>e.size},clearQueue:{value:()=>{e.clear()}}}),o};Oe.exports=Jt});var Be=C((Wr,qe)=>{"use strict";qe.exports=N;function N(){this.pending=0,this.max=1/0,this.listeners=[],this.waiting=[],this.error=null}N.prototype.go=function(t){this.pending<this.max?_e(this,t):this.waiting.push(t)};N.prototype.wait=function(t){this.pending===0?t(this.error):this.listeners.push(t)};N.prototype.hold=function(){return je(this)};function je(t){t.pending+=1;var e=!1;return r;function r(i){if(e)throw new Error("callback called twice");if(e=!0,t.error=t.error||i,t.pending-=1,t.waiting.length>0&&t.pending<t.max)_e(t,t.waiting.shift());else if(t.pending===0){var a=t.listeners;t.listeners=[],a.forEach(n)}}function n(i){i(t.error)}}function _e(t,e){e(je(t))}});var He=C(ee=>{"use strict";var Q=require("fs"),X=require("util"),Ke=require("stream"),We=Ke.Readable,tr=Ke.PassThrough,rr=Be(),$=require("events").EventEmitter;ee.BufferSlicer=I;ee.FdSlicer=R;X.inherits(R,$);function R(t){$.call(this),this.fd=t,this.pend=new rr,this.pend.max=1,this.refCount=0}R.prototype.read=function(t,e,r,n,i){var a=this;a.pend.go(function(o){Q.read(a.fd,t,e,r,n,function(s,c,u){o(),i(s,c,u)})})};R.prototype.createReadStream=function(t){return new z(this,t)};R.prototype.ref=function(){this.refCount+=1};R.prototype.unref=function(){var t=this;if(t.refCount-=1,t.refCount<0)throw new Error("invalid unref");if(t.refCount>0)return;Q.close(t.fd,e);function e(r){r?t.emit("error",r):t.emit("close")}};X.inherits(z,We);function z(t,e){e=e||{},We.call(this,e),this.context=t,this.context.ref(),this.start=e.start||0,this.endOffset=e.end,this.pos=this.start}z.prototype._read=function(t){var e=this,r=Math.min(e._readableState.highWaterMark,t);if(e.endOffset!=null&&(r=Math.min(r,e.endOffset-e.pos)),r<=0){e.push(null),this._cleanup();return}e.context.pend.go(function(n){var i=Buffer.allocUnsafe(r);Q.read(e.context.fd,i,0,r,e.pos,function(a,o){a?e.destroy(a):o===0?(e.push(null),e._cleanup()):(e.pos+=o,e.push(i.slice(0,o))),n()})})};z.prototype._destroy=function(t,e){this._cleanup(),e(t)};z.prototype._cleanup=function(){this.context!=null&&(this.context.unref(),this.context=null)};X.inherits(I,$);function I(t){$.call(this),this.refCount=0,this.buffer=t}I.prototype.read=function(t,e,r,n,i){if(!(0<=e&&e<=t.length))throw new RangeError("offset outside buffer: 0 <= "+e+" <= "+t.length);if(n<0)throw new RangeError("position is negative: "+n);if(e+r>t.length&&(r=t.length-e),n+r>this.buffer.length&&(r=this.buffer.length-n),r<=0){setImmediate(function(){i(null,0)});return}this.buffer.copy(t,e,n,n+r),setImmediate(function(){i(null,r)})};I.prototype.createReadStream=function(t){t=t||{};var e=new tr(t);e.start=t.start||0,e.endOffset=t.end,e.pos=e.endOffset||this.buffer.length;for(var r=this.buffer.slice(e.start,e.pos),n=65536,i=0;;){var a=i+n;if(a>=r.length){i<r.length&&e.write(r.slice(i,r.length));break}e.write(r.slice(i,a)),i=a}return e.end(),e};I.prototype.ref=function(){this.refCount+=1};I.prototype.unref=function(){if(this.refCount-=1,this.refCount<0)throw new Error("invalid unref")}});var Ve=C((Jr,Je)=>{"use strict";var nr=new Int32Array([0,1996959894,3993919788,2567524794,124634137,1886057615,3915621685,2657392035,249268274,2044508324,3772115230,2547177864,162941995,2125561021,3887607047,242
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/asset.c2abf0b5d9c19d434fc72113acb694bdf0b56a575a95b4f6365ba3531019afe3/index.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+"use strict";var Rt=Object.create;var F=Object.defineProperty;var It=Object.getOwnPropertyDescriptor;var Lt=Object.getOwnPropertyNames;var Pt=Object.getPrototypeOf,At=Object.prototype.hasOwnProperty;var C=(t,e)=>()=>{try{return e||t((e={exports:{}}).exports,e),e.exports}catch(r){throw e=0,r}},kt=(t,e)=>{for(var r in e)F(t,r,{get:e[r],enumerable:!0})},pe=(t,e,r,n)=>{if(e&&typeof e=="object"||typeof e=="function")for(let i of Lt(e))!At.call(t,i)&&i!==r&&F(t,i,{get:()=>e[i],enumerable:!(n=It(e,i))||n.enumerable});return t};var x=(t,e,r)=>(r=t!=null?Rt(Pt(t)):{},pe(e||!t||!t.__esModule?F(r,"default",{value:t,enumerable:!0}):r,t)),Ot=t=>pe(F({},"__esModule",{value:!0}),t);var Oe=C((Nr,ke)=>{"use strict";var Z=class{constructor(e){this.value=e,this.next=void 0}},G=class{constructor(){this.clear()}enqueue(e){let r=new Z(e);this._head?(this._tail.next=r,this._tail=r):(this._head=r,this._tail=r),this._size++}dequeue(){let e=this._head;if(e)return this._head=this._head.next,this._size--,e.value}clear(){this._head=void 0,this._tail=void 0,this._size=0}get size(){return this._size}*[Symbol.iterator](){let e=this._head;for(;e;)yield e.value,e=e.next}};ke.exports=G});var De=C((jr,ze)=>{"use strict";var Ht=Oe(),Jt=t=>{if(!((Number.isInteger(t)||t===1/0)&&t>0))throw new TypeError("Expected `concurrency` to be a number from 1 and up");let e=new Ht,r=0,n=()=>{r--,e.size>0&&e.dequeue()()},i=async(s,c,...u)=>{r++;let d=(async()=>s(...u))();c(d);try{await d}catch{}n()},a=(s,c,...u)=>{e.enqueue(i.bind(null,s,c,...u)),(async()=>(await Promise.resolve(),r<t&&e.size>0&&e.dequeue()()))()},o=(s,...c)=>new Promise(u=>{a(s,u,...c)});return Object.defineProperties(o,{activeCount:{get:()=>r},pendingCount:{get:()=>e.size},clearQueue:{value:()=>{e.clear()}}}),o};ze.exports=Jt});var Ke=C((Wr,Be)=>{"use strict";Be.exports=$;function $(){this.pending=0,this.max=1/0,this.listeners=[],this.waiting=[],this.error=null}$.prototype.go=function(t){this.pending<this.max?qe(this,t):this.waiting.push(t)};$.prototype.wait=function(t){this.pending===0?t(this.error):this.listeners.push(t)};$.prototype.hold=function(){return _e(this)};function _e(t){t.pending+=1;var e=!1;return r;function r(i){if(e)throw new Error("callback called twice");if(e=!0,t.error=t.error||i,t.pending-=1,t.waiting.length>0&&t.pending<t.max)qe(t,t.waiting.shift());else if(t.pending===0){var a=t.listeners;t.listeners=[],a.forEach(n)}}function n(i){i(t.error)}}function qe(t,e){e(_e(t))}});var Je=C(ee=>{"use strict";var Q=require("fs"),X=require("util"),We=require("stream"),He=We.Readable,tr=We.PassThrough,rr=Ke(),N=require("events").EventEmitter;ee.BufferSlicer=I;ee.FdSlicer=R;X.inherits(R,N);function R(t){N.call(this),this.fd=t,this.pend=new rr,this.pend.max=1,this.refCount=0}R.prototype.read=function(t,e,r,n,i){var a=this;a.pend.go(function(o){Q.read(a.fd,t,e,r,n,function(s,c,u){o(),i(s,c,u)})})};R.prototype.createReadStream=function(t){return new z(this,t)};R.prototype.ref=function(){this.refCount+=1};R.prototype.unref=function(){var t=this;if(t.refCount-=1,t.refCount<0)throw new Error("invalid unref");if(t.refCount>0)return;Q.close(t.fd,e);function e(r){r?t.emit("error",r):t.emit("close")}};X.inherits(z,He);function z(t,e){e=e||{},He.call(this,e),this.context=t,this.context.ref(),this.start=e.start||0,this.endOffset=e.end,this.pos=this.start}z.prototype._read=function(t){var e=this,r=Math.min(e._readableState.highWaterMark,t);if(e.endOffset!=null&&(r=Math.min(r,e.endOffset-e.pos)),r<=0){e.push(null),this._cleanup();return}e.context.pend.go(function(n){var i=Buffer.allocUnsafe(r);Q.read(e.context.fd,i,0,r,e.pos,function(a,o){a?e.destroy(a):o===0?(e.push(null),e._cleanup()):(e.pos+=o,e.push(i.slice(0,o))),n()})})};z.prototype._destroy=function(t,e){this._cleanup(),e(t)};z.prototype._cleanup=function(){this.context!=null&&(this.context.unref(),this.context=null)};X.inherits(I,N);function I(t){N.call(this),this.refCount=0,this.buffer=t}I.prototype.read=function(t,e,r,n,i){if(!(0<=e&&e<=t.length))throw new RangeError("offset outside buffer: 0 <= "+e+" <= "+t.length);if(n<0)throw new RangeError("position is negative: "+n);if(e+r>t.length&&(r=t.length-e),n+r>this.buffer.length&&(r=this.buffer.length-n),r<=0){setImmediate(function(){i(null,0)});return}this.buffer.copy(t,e,n,n+r),setImmediate(function(){i(null,r)})};I.prototype.createReadStream=function(t){t=t||{};var e=new tr(t);e.start=t.start||0,e.endOffset=t.end,e.pos=e.endOffset||this.buffer.length;for(var r=this.buffer.slice(e.start,e.pos),n=65536,i=0;;){var a=i+n;if(a>=r.length){i<r.length&&e.write(r.slice(i,r.length));break}e.write(r.slice(i,a)),i=a}return e.end(),e};I.prototype.ref=function(){this.refCount+=1};I.prototype.unref=function(){if(this.refCount-=1,this.refCount<0)throw new Error("invalid unref")}});var Ye=C((Jr,Ve)=>{"use strict";var nr=new Int32Array([0,1996959894,3993919788,2567524794,124634137,1886057615,3915621685,2657392035,249268274,2044508324,3772115230,2547177864,162941995,2125561021,3887607047,242
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/cross-account-support-stack-234567890123.metadata.json` (modified, +0/-16)
```diff
@@ -24,14 +24,6 @@
         ]
       }
     },
-    {
-      "type": "aws:cdk:analytics:method",
-      "data": {
-        "addToPolicy": [
-          {}
-        ]
-      }
-    },
     {
       "type": "aws:cdk:analytics:method",
       "data": {
@@ -72,14 +64,6 @@
         ]
       }
     },
-    {
-      "type": "aws:cdk:analytics:method",
-      "data": {
-        "addToPolicy": [
-          {}
-        ]
-      }
-    },
     {
       "type": "aws:cdk:analytics:method",
       "data": {
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/manifest.json` (modified, +15/-1)
```diff
@@ -18,7 +18,7 @@
         "validateOnSynth": false,
         "assumeRoleArn": "arn:${AWS::Partition}:iam::12345678:role/cdk-hnb659fds-deploy-role-12345678-test-region",
         "cloudFormationExecutionRoleArn": "arn:${AWS::Partition}:iam::12345678:role/cdk-hnb659fds-cfn-exec-role-12345678-test-region",
-        "stackTemplateAssetObjectUrl": "s3://cdk-hnb659fds-assets-12345678-test-region/ea469433bf4344be7d2c38a5f10eb3d54a4ae07472a892eb26e3fb78a46d50fd.json",
+        "stackTemplateAssetObjectUrl": "s3://cdk-hnb659fds-assets-12345678-test-region/24d4d9ba42fd9ba21b103ddf6be70c1d80ec10dc4c58ce8950e881aba194a709.json",
         "requiresBootstrapStackVersion": 6,
         "bootstrapStackVersionSsmParameter": "/cdk-bootstrap/hnb659fds/version",
         "additionalDependencies": [
@@ -677,6 +677,20 @@
           "@aws-cdk/aws-iam:importedUserAndGroupStackSafeDefaultPolicyName": {
             "recommendedValue": true,
             "explanation": "When enabled, the default policy of an imported user or group gets a name that includes the stack name"
+          },
+          "@aws-cdk/aws-stepfunctions-tasks:callAwsServiceCrossRegionDedicatedFunction": {
+            "recommendedValue": true,
+            "explanation": "When enabled, each CallAwsServiceCrossRegion task gets its own Lambda function and execution role",
+            "unconfiguredBehavesLike": {
+              "v2": true
+            }
+          },
+          "@aws-cdk/aws-events-targets:awsApiDedicatedFunction": {
+            "recommendedValue": true,
+            "explanation": "When enabled, each AwsApi event rule target gets its own Lambda function and execution role",
+            "unconfiguredBehavesLike": {
+              "v2": true
+            }
           }
         }
       }
```

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-codepipeline-actions/test/integ.cross-account-pipeline-cfn-action.js.snapshot/tree.json` (modified, +1/-1)
```diff
@@ -1 +1 @@
-{"version":"tree-0.1","tree":{"id":"App","path":"","constructInfo":{"fqn":"aws-cdk-lib.App","version":"0.0.0"},"children":{"CdkPipelineCfnActionStack":{"id":"CdkPipelineCfnActionStack","path":"CdkPipelineCfnActionStack","constructInfo":{"fqn":"aws-cdk-lib.Stack","version":"0.0.0"},"children":{"SourceBucketKey":{"id":"SourceBucketKey","path":"CdkPipelineCfnActionStack/SourceBucketKey","constructInfo":{"fqn":"aws-cdk-lib.aws_kms.Key","version":"0.0.0"},"children":{"Resource":{"id":"Resource","path":"CdkPipelineCfnActionStack/SourceBucketKey/Resource","constructInfo":{"fqn":"aws-cdk-lib.aws_kms.CfnKey","version":"0.0.0"},"attributes":{"aws:cdk:cloudformation:type":"AWS::KMS::Key","aws:cdk:cloudformation:logicalId":"SourceBucketKey79929454","aws:cdk:cloudformation:props":{"keyPolicy":{"Statement":[{"Action":"kms:*","Effect":"Allow","Principal":{"AWS":{"Fn::Join":["",["arn:",{"Ref":"AWS::Partition"},":iam::12345678:root"]]}},"Resource":"*"}],"Version":"2012-10-17"}}}}}},"SourceBucket":{"id":"SourceBucket","path":"CdkPipelineCfnActionStack/SourceBucket","constructInfo":{"fqn":"aws-cdk-lib.aws_s3.Bucket","version":"0.0.0"},"children":{"Resource":{"id":"Resource","path":"CdkPipelineCfnActionStack/SourceBucket/Resource","constructInfo":{"fqn":"aws-cdk-lib.aws_s3.CfnBucket","version":"0.0.0"},"attributes":{"aws:cdk:cloudformation:type":"AWS::S3::Bucket","aws:cdk:cloudformation:logicalId":"SourceBucketDDD2130A","aws:cdk:cloudformation:props":{"bucketEncryption":{"serverSideEncryptionConfiguration":[{"serverSideEncryptionByDefault":{"sseAlgorithm":"aws:kms","kmsMasterKeyId":{"Fn::GetAtt":["SourceBucketKey79929454","Arn"]}}}]},"tags":[{"key":"aws-cdk:auto-delete-objects","value":"true"},{"key":"aws-cdk:cr-owned:fae52604","value":"true"}],"versioningConfiguration":{"status":"Enabled"}}}},"Policy":{"id":"Policy","path":"CdkPipelineCfnActionStack/SourceBucket/Policy","constructInfo":{"fqn":"aws-cdk-lib.aws_s3.BucketPolicy","version":"0.0.0"},"children":{"Resource":{"id":"Resource","path":"CdkPipelineCfnActionStack/SourceBucket/Policy/Resource","constructInfo":{"fqn":"aws-cdk-lib.aws_s3.CfnBucketPolicy","version":"0.0.0"},"attributes":{"aws:cdk:cloudformation:type":"AWS::S3::BucketPolicy","aws:cdk:cloudformation:logicalId":"SourceBucketPolicy703DFBF9","aws:cdk:cloudformation:props":{"bucket":{"Ref":"SourceBucketDDD2130A"},"policyDocument":{"Statement":[{"Action":["s3:DeleteObject*","s3:GetBucket*","s3:List*","s3:PutBucketPolicy"],"Effect":"Allow","Principal":{"AWS":{"Fn::GetAtt":["CustomS3AutoDeleteObjectsCustomResourceProviderRole3B1BD092","Arn"]}},"Resource":[{"Fn::GetAtt":["SourceBucketDDD2130A","Arn"]},{"Fn::Join":["",[{"Fn::GetAtt":["SourceBucketDDD2130A","Arn"]},"/*"]]}]}],"Version":"2012-10-17"}}}}}},"AutoDeleteObjectsCustomResource":{"id":"AutoDeleteObjectsCustomResource","path":"CdkPipelineCfnActionStack/SourceBucket/AutoDeleteObjectsCustomResource","constructInfo":{"fqn":"aws-cdk-lib.CustomResource","version":"0.0.0"},"children":{"Default":{"id":"Default","path":"CdkPipelineCfnActionStack/SourceBucket/AutoDeleteObjectsCustomResource/Default","constructInfo":{"fqn":"aws-cdk-lib.CfnResource","version":"0.0.0"}}}}}},"Custom::S3AutoDeleteObjectsCustomResourceProvider":{"id":"Custom::S3AutoDeleteObjectsCustomResourceProvider","path":"CdkPipelineCfnActionStack/Custom::S3AutoDeleteObjectsCustomResourceProvider","constructInfo":{"fqn":"aws-cdk-lib.CustomResourceProviderBase","version":"0.0.0"},"children":{"Staging":{"id":"Staging","path":"CdkPipelineCfnActionStack/Custom::S3AutoDeleteObjectsCustomResourceProvider/Staging","constructInfo":{"fqn":"aws-cdk-lib.AssetStaging","version":"0.0.0"}},"Role":{"id":"Role","path":"CdkPipelineCfnActionStack/Custom::S3AutoDeleteObjectsCustomResourceProvider/Role","constructInfo":{"fqn":"aws-cdk-lib.CfnResource","version":"0.0.0"}},"Handler":{"id":"Handler","path":"CdkPipelineCfnActionStack/Custom::S3AutoDeleteObjectsCustomResourceProvider/Handler","constructInfo":{"fqn":"aws-cdk-lib.CfnResource","version":"0.0.0"}}}},"BucketDeployment":{"id":"BucketDeployment","path":"CdkPipelineCfnActionStack/BucketDeployment","constructInfo":{"fqn":"aws-cdk-lib.aws_s3_deployment.BucketDeployment","version":"0.0.0"},"children":{"CustomResourceHandler":{"id":"CustomResourceHandler","path":"CdkPipelineCfnActionStack/BucketDeployment/CustomResourceHandler","constructInfo":{"fqn":"aws-cdk-lib.aws_lambda.SingletonFunction","version":"0.0.0"}},"Asset1":{"id":"Asset1","path":"CdkPipelineCfnActionStack/BucketDeployment/Asset1","constructInfo":{"fqn":"aws-cdk-lib.aws_s3_assets.Asset","version":"0.0.0"},"children":{"Stage":{"id":"Stage","path":"CdkPipelineCfnActionStack/BucketDeployment/Asset1/Stage","constructInfo":{"fqn":"aws-cdk-lib.AssetStaging","version":"0.0.0"}},"AssetBucket":{"id":"AssetBucket","path":"CdkPipelineCfnActionStack/BucketDeployment/Asset1/AssetBucket","constructInfo":{"fqn":"aws-cdk-lib.aws_s3.BucketBase","version":"0.0.0"}}}},"CustomResource":{"id":"CustomResource","path":"CdkP
```

#### Recent Merged Pull Requests:
- **PR #40244** (2026-12-21): fix: remove the AWS::CDK L1 module that CDK metadata already covers (@abidhasan-aws)
- **PR #40242** (2026-12-21): chore(ci): regenerate metrics facades in the spec update workflow (@abidhasan-aws)
- **PR #40241** (2026-12-21): chore(apigateway): warn when authorizationType is NONE from defaultMethodOptions or empty (@abidhasan-aws)
- **PR #40239** (2026-12-21): feat: update L1 CloudFormation resource definitions (@aws-cdk-automation)
- **PR #40238** (2026-12-21): feat(core): add `CustomResourceProviderRuntime.NODEJS_26_X` (@cdk-experimental-bot)
- **PR #40232** (2026-12-20): docs(cx-api): fix dead links to FEATURE_FLAGS.md in doc comments (@stacks-the-beaver)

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
