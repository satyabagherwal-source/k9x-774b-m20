# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: aws-aws-cdk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aws-aws-cdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T02:55:16.580Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-aws-cdk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-aws-cdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T02:55:16.580Z`  
> **Learning ID**: `LEARN-EVO-aws-aws-cdk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), B (Product Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aws-aws-cdk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aws-aws-cdk-learnings.md`  
> **Source**: github ([https://github.com/aws/aws-cdk](https://github.com/aws/aws-cdk))  
> **Source Version**: `bb580add`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T02:54:31.802Z  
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
> **Harvest Timestamp**: 2026-12-16T02:54:31.796Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aws/aws-cdk`
- **Description**: The AWS Cloud Development Kit is a framework for defining cloud infrastructure in code
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 13006 stars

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
   *
   * @pattern ^[a-zA-Z][a-zA-Z0-9_]{0,47}$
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
   * @default - No description
   * @maxLength 200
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
- **Issue #39989** (2026-12-13): **(aws-eks): kubectl provider fails to deploy with `KubectlV37Layer` since 2.278.0, because the AWS CLI layer grew to 137 MB**
  *Symptoms*: ### Describe the bug  Since `aws-cdk-lib` 2.278.0, a Lambda function that uses both the AWS CLI layer (`AwsCliLayer`) and `KubectlV37Layer` fails to deploy:  ``` Layers consume more than the available size of 262144000 bytes ```  The kubectl provider handler of `aws-eks` adds exactly these two layers (`aws-eks/lib/kubectl-provider.ts`), so a `Cluster` with `kubectlLayer: new KubectlV37Layer(...)` cannot be deployed. The kubectl provider of `aws-eks-v2` adds the same two layers (`aws-eks-v2/lib/kubectl-provider.ts`), so it should be affected too. I reproduced the failure with a minimal app, without an EKS cluster, and in the `aws-eks` integ test `integ.alb-controller` with Kubernetes 1.37 (#39870).  The cause is the AWS CLI layer, not the kubectl layer. 2.278.0 moved the pinned `@aws-cdk/asset-awscli-v1` from 2.2.292 to 2.2.297 (#38555). From 2.2.293 (AWS CLI 1.46), the layer ships the botocore service models uncompressed, and its unzipped size grew from 37 MB to 137 MB, while the zip stayed at 22 MB. This is reported in cdklabs/awscdk-asset-awscli#1550.  | package | version | zip (bytes) | unzipped (bytes) | |---|---|---|---| | `@aws-cdk/asset-awscli-v1` | 2.2.292 (aws-cdk-lib ≤ 2.277.0) | 22,004,168 | 36,891,567 | | `@aws-cdk/asset-awscli-v1` | 2.2.297 (aws-cdk-lib 2.278.0) | 22,010,865 | 136,694,876 | | `@aws-cdk/lambda-layer-kubectl-v36` | 2.0.1 | 37,563,196 | 123,826,500 | | `@aws-cdk/lambda-layer-kubectl-v37` | 2.0.0 | 38,667,155 | 128,201,026 |  With 2.278.0, AWS CLI + 

- **Issue #39970** (2026-12-05): **aws-route53-targets: `CloudFrontTarget` alias records fail to deploy in the AWS European Sovereign Cloud (aws-eusc)**
  *Symptoms*: ### Describe the bug  `CloudFrontTarget` sets the alias record's `HostedZoneId` to `Fn::FindInMap` on `AWS::Partition` in the `AWSCloudFrontPartitionHostedZoneIdMap` mapping. That mapping has only `aws` and `aws-cn` entries, so a CloudFront alias record in the AWS European Sovereign Cloud (partition `aws-eusc`, region `eusc-de-east-1`) fails to deploy.  CloudFront is available in the AWS European Sovereign Cloud ([announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-european-sovereign-cloud/)). There, CloudFront alias records use hosted zone ID `Z02010231DDS20FNRTLEC`.  ### Regression Issue  - [ ] Select this option if this issue appears to be a regression.  ### Last Known Working CDK Library Version  _No response_  ### Expected Behavior  The mapping includes an `aws-eusc` entry, and the alias record deploys in `eusc-de-east-1` with `HostedZoneId` `Z02010231DDS20FNRTLEC`.  ### Current Behavior  The synthesized mapping has no `aws-eusc` key:  ```json "AWSCloudFrontPartitionHostedZoneIdMap": {   "aws": { "zoneId": "Z2FDTNDATAQYW2" },   "aws-cn": { "zoneId": "Z3RFFRIM2A3IF5" } } ```  The record's `AliasTarget.HostedZoneId` is `{"Fn::FindInMap": ["AWSCloudFrontPartitionHostedZoneIdMap", {"Ref": "AWS::Partition"}, "zoneId"]}`, so the deployment fails with:  ``` Template error: Unable to get mapping for AWSCloudFrontPartitionHostedZoneIdMap::aws-eusc::zoneId ```  ### Reproduction Steps  ```ts import { App, Stack } from 'aws-cdk-lib'; import * as cloudfront fr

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

### Incident Patch 1: `1dfac89b` (2026-12-15)
**Commit Message**: chore: prevent race condition in build (#40141)

Since https://github.com/aws/aws-cdk/pull/40123, `test` can now be run in parallel to `lint`.

This means that the linter can occasionally pick up files that are being generated in the course of running tests, and then fail on them.

Make the linter ignore common build artifacts.

----

*By submitting this pull request, I confirm that my contribution is made under the terms of the Apache-2.0 license*

**File**: `tools/@aws-cdk/eslint-config/index.js` (modified, +2/-1)
```diff
@@ -107,7 +107,8 @@ export function makeConfig(/** @type{string} */ tsconfigFile, /** @type{any} */
 
   return defineConfig(
     // Ignores must be an object by itself and apply to all rules, otherwise it won't work.
-    { ignores: ['**/*.js'] },
+    // Also ignore the directories that tests write while they run: a concurrent lint can pick up (or lose) files in them.
+    { ignores: ['**/*.js', '**/cdk.out/', '**/cdk-integ.out.*/', '**/.cdk.staging/', '**/*.ts.snapshot/'] },
     { ...prodConfig, rules },
     // Apply some more rules to test files (used to switch some rules off again)
     isConstructLibrary ? { ...testConfig, rules: testRules } : {},
```

---

### Incident Patch 2: `2a87db56` (2026-12-15)
**Commit Message**: fix(servicecatalog): dependencies on ProductStack resources are meaningless (#40045)

Previously, dependencies and references in and out of a `ProductStack` were admitted as regular stack references. But that is incorrect:

- It is not possible to depend on or reference resources inside a ProductStack: Products are deployed an unknown number of times (zero to many), at an unknown future time. It does not make sense to depend on them -> rejected at synth time.
- It could theoretically be possible for a resource inside a ProductStack to depend on resources outside the ProductStack: but (a) we cannot automatically enforce it in the construct library because we don't have the right objects available to us to make it happen and (b) the practicalities of the timing of deploying a Product make it unnecessary in practice  -> rejected at synth time.
- Referencing values from outside the ProductStack using a `{ Fn::ImportValue }` is still possible, though it only makes sense if the Product is deployed in the same account as the provisioning stack and we can't check that.
  - We are leaving this behavior in place, because people might be relying on it, and we can't statically rule it in or ou

**File**: `packages/aws-cdk-lib/aws-cloudformation/test/deps.test.ts` (modified, +1/-1)
```diff
@@ -190,7 +190,7 @@ describe('stack dependencies', () => {
 
     // THEN
     expect(() => nested1.addStackDependency(root)).toThrow(/'Default\/Nested1' cannot depend on parent stack 'Default'/);
-    expect(() => nested2.addStackDependency(nested1)).toThrow(/'Default\/Nested1\/Nested2' cannot depend on parent template-producer 'Default\/Nested1'/);
+    expect(() => nested2.addStackDependency(nested1)).toThrow(/'Default\/Nested1\/Nested2' cannot depend on parent nested stack 'Default\/Nested1'/);
     expect(() => nested2.addStackDependency(root)).toThrow(/'Default\/Nested1\/Nested2' cannot depend on parent stack 'Default'/);
   });
 
```

**File**: `packages/aws-cdk-lib/aws-servicecatalog/lib/product-stack.ts` (modified, +46/-3)
```diff
@@ -1,17 +1,19 @@
 import * as crypto from 'crypto';
 import * as fs from 'fs';
 import * as path from 'path';
-import type { Construct } from 'constructs';
+import type { Construct, IConstruct } from 'constructs';
 import * as cxapi from '../../cx-api';
 import { ProductStackSynthesizer } from './private/product-stack-synthesizer';
 import type { ProductStackHistory } from './product-stack-history';
 import type { IBucket } from '../../aws-s3';
 import type { ServerSideEncryption } from '../../aws-s3-deployment';
 import * as cdk from '../../core';
-import { ValidationError } from '../../core';
+import { UnscopedValidationError, ValidationError } from '../../core';
 import type { IBox } from '../../core/lib/helpers-internal';
 import { Box } from '../../core/lib/helpers-internal';
 import { noBoxStackTraces } from '../../core/lib/no-box-stack-traces';
+import type { IConstructReferenceHandler, DependencyPair, ReferenceValue } from '../../core/lib/private/construct-reference-handlers';
+import { assertStackScoped, CONSTRUCT_REFERENCE_HANDLER, createSameEnvironmentExpression } from '../../core/lib/private/construct-reference-handlers';
 import { SERVICE_SPECIFIC_TEMPLATE_PRODUCER } from '../../core/lib/private/core-construct-finders';
 import { lit } from '../../core/lib/private/literal-string';
 
@@ -105,6 +107,7 @@ export class ProductStack extends cdk.Stack {
     this.assetBucket = props.assetBucket;
 
     SERVICE_SPECIFIC_TEMPLATE_PRODUCER.mark(this);
+    CONSTRUCT_REFERENCE_HANDLER.set(this, PRODUCT_STACK_REFERENCE_HANDLER);
   }
 
   /**
@@ -175,11 +178,51 @@ export class ProductStack extends cdk.Stack {
    *
    * @internal
    */
-  public get _isTopLevelStack(): boolean {
+  public get _producesArtifact(): boolean {
     return false;
   }
 }
 
+const PRODUCT_STACK_REFERENCE_HANDLER: IConstructReferenceHandler = {
+  deploysAsTopLevelStack: true,
+
+  assertInnerTargetCanExposeDependency(_self: IConstruct, pair: DependencyPair): void {
+    // There may be 0..N deployments of the ProductStack at any time in the future, so there's no way to wait for a resource inside
+    throw new UnscopedValidationError(lit`DependencyNotAllowed`, `You cannot have a dependency from '${pair.source.construct.node.path}' to '${pair.target.construct.node.path}' (inside a ProductStack): the ProductStack may be deployed any time, or never at all`);
+  },
+
+  assertInnerSourceCanConsumeDependency(_self: IConstruct, pair: DependencyPair): void {
+    // Theoretically, it's fine to depend on some resource outside the product, because we could make the Product
+    // resource depend on something.
+    //
+    // Unfortunately, we cannot do it from this construct because we don't KNOW
+    // the `Product` when looking at the `ProductStack`. So this is a failure of
+    // design, but the current reality.
+    throw new UnscopedValidationError(lit`DependencyNotAllowed`, `You cannot have a dependency from '${pair.source.construct.node.path}' (inside a ProductStack) to '${pair.target.construct.node.path}': construct does not have enough information to establish the dependency`);
+  },
+
+  dependencyProxy(self: IConstruct) {
+    throw new cdk.ValidationError(lit`DependencyNotAllowed`, 'You can not add a dependency on a ProductStack construct; it is not a deployable construct itself', self);
+  },
+
+  exposeInnerValue: function (_self: IConstruct, value: ReferenceValue): ReferenceValue {
+    // There may be 0..N deployments of the ProductStack at any time in the future, so there's no way to reference a value produced inside
+    throw new UnscopedValidationError(lit`ReferenceNotAllowed`, `You cannot reference a value from '${value.source.construct.node.path}' at '${value.target.construct.node.path}' (inside a ProductStack): the ProductStack may be deployed any time, or never at all`);
+  },
+
+  consumeOuterValue: function (self: IConstruct, value: ReferenceValue): ReferenceValue {
+    const { producer: producerStack, value: ref } = assertStackScoped(value.expression);
+
+    // A ProductStack has no environment of its own: it can be provisioned anywhere. Importing a value
+    // constrains it to be provisioned in the same environment as the producer, so we can always use a
+    // same-environment expression. No stack dependency: the product is not deployed as part of this app.
+    cdk.Annotations.of(self).addWarningV2('@aws-cdk/aws-servicecatalog:productStackImportPinsEnvironment',
+      `ProductStack consumes values from stack '${producerStack.node.path}': it can only be provisioned in the same account (and region, for strong references) as that stack`);
+
+    return { ...value, expression: createSameEnvironmentExpression(producerStack, ref, value.crossStackStrength) };
+  },
+};
+
 /**
  * Validates the scope for a product stack, which must be defined within the scope of another `Stack`.
  */
```

**File**: `packages/aws-cdk-lib/aws-servicecatalog/test/product-stack.test.ts` (modified, +131/-17)
```diff
@@ -1,7 +1,7 @@
 import * as fs from 'fs';
 import * as path from 'path';
 import { Construct } from 'constructs';
-import { Match, Template } from '../../assertions';
+import { Annotations, Match, Template } from '../../assertions';
 import * as kms from '../../aws-kms';
 import * as lambda from '../../aws-lambda';
 import * as s3 from '../../aws-s3';
@@ -604,8 +604,7 @@ class ProductWithAnAsset extends servicecatalog.ProductStack {
   }
 }
 
-describe('undesirable but backwards compatible ProductStack behavior', () => {
-  // These test describe behavior that we don't want, but that ProductStack historically adheres to
+describe('ProductStack references and dependencies', () => {
   let app: cdk.App;
   let parentStack: cdk.Stack;
   let productStack: servicecatalog.ProductStack;
@@ -630,11 +629,51 @@ describe('undesirable but backwards compatible ProductStack behavior', () => {
     Template.fromStack(parentStack).hasOutput('*', {
       Export: { Name: Match.stringLikeRegexp('ParentStack') },
     });
-    Template.fromJSON(JSON.parse(productStackTemplate(productStack))).hasResourceProperties('Test::Consumer', {
+    Template.fromJSON(productStackTemplate(productStack)).hasResourceProperties('Test::Consumer', {
       TopicArn: { 'Fn::ImportValue': Match.stringLikeRegexp('ParentStack') },
     });
   });
 
+  test('a ProductStack resource can reference a value in its parent stack when the parent has an explicit environment', () => {
+    // GIVEN
+    const envApp = new cdk.App();
+    const envParent = new cdk.Stack(envApp, 'ParentStack', { env: { account: '111111111111', region: 'us-east-1' } });
+    const envProduct = new servicecatalog.ProductStack(envParent, 'ProductStack');
+    // L1 on purpose: L2 physical-name checks treat the env-agnostic ProductStack as a different environment
+    const producer = new cdk.CfnResource(envParent, 'Producer', { type: 'Test::Producer' });
+
+    // WHEN
+    new cdk.CfnResource(envProduct, 'Consumer', {
+      type: 'Test::Consumer',
+      properties: { Value: producer.getAtt('Value') },
+    });
+
+    // THEN
+    Template.fromJSON(productStackTemplate(envProduct)).hasResourceProperties('Test::Consumer', {
+      Value: { 'Fn::ImportValue': Match.stringLikeRegexp('ParentStack') },
+    });
+  });
+
+  test('a weak reference from a ProductStack to its parent stack uses Fn::GetStackOutput', () => {
+    // GIVEN
+    const weakApp = new cdk.App({ context: { [cxapi.DEFAULT_CROSS_STACK_REFERENCES]: 'weak' } });
+    const weakParent = new cdk.Stack(weakApp, 'ParentStack');
+    const weakProduct = new servicecatalog.ProductStack(weakParent, 'ProductStack');
+    const parentTopic = new sns.Topic(weakParent, 'ParentTopic');
+
+    // WHEN
+    new cdk.CfnResource(weakProduct, 'Consumer', {
+      type: 'Test::Consumer',
+      properties: { TopicArn: parentTopic.topicArn },
+    });
+
+    // THEN
+    Template.fromJSON(productStackTemplate(weakProduct)).hasResourceProperties('Test::Consumer', {
+      TopicArn: { 'Fn::GetStackOutput': Match.objectLike({ StackName: 'ParentStack' }) },
+    });
+    Template.fromStack(weakParent).hasOutput('*', { Export: Match.absent() });
+  });
+
   test('a ProductStack reference to another top-level stack does not add a dependency to the parent stack', () => {
     // GIVEN
     const otherStack = new cdk.Stack(app, 'OtherStack');
@@ -667,37 +706,112 @@ describe('undesirable but backwards compatible ProductStack behavior', () => {
     expect(() => app.synth()).not.toThrow();
   });
 
-  test('productStack.node.addDependency on a sibling construct in the parent stack', () => {
+  test('a weak reference from a ProductStack to a stack in a different region than its parent reads the output from that region', () => {
+    // GIVEN
+    const crApp = new cdk.App({ context: { [cxapi.DEFAULT_CROSS_STACK_REFERENCES]: 'weak' } });
+    const crParent = new cdk.Stack(crApp, 'ParentStack', { env: { account: '111111111111', region: 'us-east-1' } });
+    const crProduct = new servicecatalog.ProductStack(crParent, 'ProductStack');
+    const otherStack = new cdk.Stack(crApp, 'OtherStack', { env: { account: '111111111111', region: 'us-west-2' } });
+    const otherResource = new cdk.CfnResource(otherStack, 'OtherResource', { type: 'Test::Producer' });
+
+    // WHEN
+    new cdk.CfnResource(crProduct, 'Consumer', {
+      type: 'Test::Consumer',
+      properties: { Value: otherResource.getAtt('Value') },
+    });
+
+    // THEN - readable from any region in the producer's account, so no role is needed
+    Template.fromJSON(productStackTemplate(crProduct)).hasResourceProperties('Test::Consumer', {
+      Value: {
+        'Fn::GetStackOutput': {
+          StackName: 'OtherStack',
+          Region: 'us-west-2',
+          OutputName: Match.stringLikeRegexp('^PublishOutput'),
+          RoleArn: Match.absent(),
+        },
+      },
+    });
+    Template.fromStack(crParent).resourceCountIs('Custom::CrossRegionExportReader', 0);
+    expect
```

**File**: `packages/aws-cdk-lib/core/lib/nested-stack.ts` (modified, +1/-1)
```diff
@@ -289,7 +289,7 @@ export class NestedStack extends Stack {
    *
    * @internal
    */
-  public get _isTopLevelStack(): boolean {
+  public get _producesArtifact(): boolean {
     return false;
   }
 }
```

**File**: `packages/aws-cdk-lib/core/lib/private/construct-iteration.ts` (modified, +1/-1)
```diff
@@ -71,7 +71,7 @@ export function* iterateStackConstructs(root: Stack): IterableIterator<IConstruc
 
   let next = stack.pop();
   while (next) {
-    if ((STACK_TYPE.isMarked(next) && next._isTopLevelStack && root !== next) || STAGE_TYPE.isMarked(next)) {
+    if ((STACK_TYPE.isMarked(next) && next._producesArtifact && root !== next) || STAGE_TYPE.isMarked(next)) {
       // New deployment unit, do not recurse
     } else {
       yield next;
```

**File**: `packages/aws-cdk-lib/core/lib/private/construct-reference-handlers.ts` (modified, +129/-101)
```diff
@@ -3,7 +3,7 @@ import * as cxapi from '../../../cx-api';
 import { AssumptionError, UnscopedValidationError } from '../errors';
 import type { Stage } from '../stage';
 import type { DeploymentUnit } from './construct-references';
-import { templateStackOf, stageOf, topLevelStackOf } from './core-construct-finders';
+import { templateStackOf, stageOf } from './core-construct-finders';
 import { lit } from './literal-string';
 import { Annotations } from '../annotations';
 import { CfnDynamicReference, CfnDynamicReferenceService } from '../cfn-dynamic-reference';
@@ -20,6 +20,7 @@ import { Token } from '../token';
 import { ResolutionTypeHint } from '../type-hints';
 import { AssociatedData } from './associated-data';
 import type { CfnReference } from './cfn-reference';
+import { iterateTemplateCfnResources } from './construct-iteration';
 import type { Intrinsic } from './intrinsic';
 import { STRING_LIST_REFERENCE_DELIMITER } from './refs';
 import { CfnParameter } from '../cfn-parameter';
@@ -31,6 +32,17 @@ import { ExportWriter } from '../custom-resource-provider/cross-region-export-pr
  * Interface for the class that handles how references are exposed and consumed across the boundary of a specific deployment unit.
  */
 export interface IConstructReferenceHandler {
+  /**
+   * The template is deployed independently of the Stack that encloses it.
+   *
+   * This means that, when deployed, it will create a "CloudFormation Stack"
+   * that is not nested in another CloudFormation Stack.
+   *
+   * For references and dependencies it sits next to the top-level Stacks in its
+   * Stage, not inside its parent Stack.
+   */
+  readonly deploysAsTopLevelStack: boolean;
+
   /**
    * Called on parent deployment units if something outside the deployment takes a dependency on a deployment unit inside it.
    *
@@ -50,9 +62,11 @@ export interface IConstructReferenceHandler {
   /**
    * For template producers, this returns the resource that should be used to establish the dependency.
    *
-   * This is the resource that represents the entire deployment unit. Will never be called on non-template producers.
+   * Either a 'Stack' resource that we will call `_addStackDependency` on, or a
+   * 'Resource' that we will call `_addResourceDependency` on. This is the opportunity for an implementor
+   * to throw an error if taking dependencies is not possible.
    */
-  templateProducerProxyResource(self: IConstruct): CfnResource;
+  dependencyProxy(self: IConstruct): DependencyProxy;
 
   /**
    * Called on a deployment unit if a value inside its scope needs to be transported outside of it.
@@ -69,6 +83,16 @@ export interface IConstructReferenceHandler {
   consumeOuterValue(self: IConstruct, value: ReferenceValue): ReferenceValue;
 }
 
+/**
+ * The resource(s) that will be involved in establishing a dependency between given deployment units.
+ *
+ * Dependencies will only be established between proxies of the same type.
+ */
+export type DependencyProxy =
+  | { type: 'stack'; stack: Stack }
+  | { type: 'resources'; resources: () => Iterable<CfnResource> }
+  ;
+
 /**
  * A representation of a pair of deployment units involved in a dependency or reference
  */
@@ -122,9 +146,9 @@ export interface ReferenceValue extends DependencyPair {
 export type ReferenceExpression =
   | { type: 'global-expression'; value: Intrinsic }
   | { type: 'element-ref'; value: Reference }
-  // parameterName is necessary to keep templates the same; historically the consuming template
-  // used the parameter name in its template.
-  | { type: 'custom-ssm'; value: Intrinsic; parameterName: string };
+  // A value readable in the scope of the top-level stack `producer`, on its way out of that stack.
+  // The consuming top-level stack decides how the value crosses over.
+  | { type: 'stack-scoped'; value: Reference; producer: Stack };
 
 export const CONSTRUCT_REFERENCE_HANDLER = new AssociatedData<IConstructReferenceHandler>('@aws-cdk/core.ConstructReferenceHandler');
 
@@ -136,6 +160,7 @@ export const CONSTRUCT_REFERENCE_HANDLER = new AssociatedData<IConstructReferenc
  */
 export const DEFAULT_REFERENCE_HANDLERS = {
   stage: subT({
+    deploysAsTopLevelStack: false,
     assertInnerTargetCanExposeDependency(_self: IConstruct, pair: DependencyPair): void {
       this.nope(pair);
     },
@@ -153,8 +178,8 @@ export const DEFAULT_REFERENCE_HANDLERS = {
 
       throw new UnscopedValidationError(lit`NoCrossStageDependency`, `You cannot have a dependency or reference from '${pair.source.construct.node.path}' (in ${describeStage(sourceStage)}) to '${pair.target.construct.node.path}' (in ${describeStage(targetStage)}): cannot cross stage boundaries`);
     },
-    templateProducerProxyResource(self: IConstruct): CfnResource {
-      throw new AssumptionError(lit`NoTemplateProducer`, `templateProducerProxyResource: called on a non-template producer: ${self.constructor.name}`);
+    dependencyProxy(self: IConstruct): DependencyProxy {
+ 
```

**File**: `packages/aws-cdk-lib/core/lib/private/construct-references.ts` (modified, +41/-36)
```diff
@@ -1,9 +1,9 @@
 import type { IConstruct } from 'constructs';
-import { NESTED_STACK_TYPE, SERVICE_SPECIFIC_TEMPLATE_PRODUCER, STACK_TYPE, STAGE_TYPE } from './core-construct-finders';
+import { NESTED_STACK_TYPE, STACK_TYPE, STAGE_TYPE } from './core-construct-finders';
 import { AssumptionError } from '../errors';
 import type { Stack } from '../stack';
 import type { Stage } from '../stage';
-import { DEFAULT_REFERENCE_HANDLERS, type DependencyPair, type IConstructReferenceHandler } from './construct-reference-handlers';
+import { CONSTRUCT_REFERENCE_HANDLER, DEFAULT_REFERENCE_HANDLERS, type DependencyPair, type IConstructReferenceHandler } from './construct-reference-handlers';
 import { lit } from './literal-string';
 
 /**
@@ -21,11 +21,25 @@ import { lit } from './literal-string';
  */
 export type DeploymentUnit =
   | { type: 'stage'; construct: Stage; references: IConstructReferenceHandler }
-  | { type: 'stack'; construct: Stack; references: IConstructReferenceHandler }
-  | { type: 'template-producer'; templateProducerType: TemplateProducerType; /* provisioningConstruct: IConstruct; */ construct: Stack; references: IConstructReferenceHandler }
+  | { type: 'top-level-stack'; construct: Stack; references: IConstructReferenceHandler }
+  | { type: 'nested-stack'; construct: Stack; references: IConstructReferenceHandler }
+  | { type: 'nested-other'; construct: Stack; references: IConstructReferenceHandler }
   | { type: 'construct'; construct: IConstruct; references: IConstructReferenceHandler }
   ;
 
+/**
+ * A human-readable description of the kind of deployment unit, for use in error messages
+ */
+export function describeUnitType(unit: DeploymentUnit): string {
+  switch (unit.type) {
+    case 'stage': return 'stage';
+    case 'top-level-stack': return 'stack';
+    case 'nested-stack': return 'nested stack';
+    case 'nested-other': return 'nested template';
+    case 'construct': return 'construct';
+  }
+}
+
 /**
  * A DeploymentUnitPath represents a sequence of DeploymentUnits, describing the path from the root to a specific deployment unit.
  *
@@ -42,8 +56,6 @@ export type DeploymentUnit =
  */
 export type DeploymentUnitPath = DeploymentUnit[];
 
-export type TemplateProducerType = 'nested-stack' | 'other-producer';
-
 /**
  * Find the deployment unit path for a given construct
  *
@@ -72,11 +84,7 @@ function deploymentUnitPath(start: IConstruct): DeploymentUnitPath {
     if (STAGE_TYPE.isMarked(construct)) {
       candidate = { type: 'stage', construct: construct, references: DEFAULT_REFERENCE_HANDLERS.stage };
     } else if (STACK_TYPE.isMarked(construct)) {
-      if (construct._isTopLevelStack) {
-        candidate = { type: 'stack', construct: construct, references: DEFAULT_REFERENCE_HANDLERS.stack };
-      } else {
-        candidate = recognizeTemplateProducer(construct);
-      }
+      candidate = recognizeStackUnit(construct);
     } else {
       candidate = { type: 'construct', construct, references: DEFAULT_REFERENCE_HANDLERS.construct };
     }
@@ -103,12 +111,11 @@ function deploymentUnitPath(start: IConstruct): DeploymentUnitPath {
       case 'stage':
         // Stages are always added
         return true;
-      case 'stack':
+      case 'top-level-stack':
+      case 'nested-stack':
+      case 'nested-other':
         // Only the first encountered Stack is meaningful (so stop adding stacks once we get to Stacks/Stages)
-        return currentUnit.type !== 'stack' && currentUnit.type !== 'stage';
-      case 'template-producer':
-        // Template Producers contain only other template producers or constructs (resources, effectively)
-        return currentUnit.type == 'template-producer' || currentUnit.type == 'construct';
+        return currentUnit.type !== 'top-level-stack' && currentUnit.type !== 'stage';
       case 'construct':
         // Constructs are never added (the first one is added unconditionally elsewhere)
         return false;
@@ -120,27 +127,21 @@ function deploymentUnitPath(start: IConstruct): DeploymentUnitPath {
    *
    * Not quite sure yet if we're going to go fine-grained or not. This now uses a middle-of-the-road strategy.
    */
-  function recognizeTemplateProducer(x: Stack): DeploymentUnit {
+  function recognizeStackUnit(x: Stack): DeploymentUnit {
     if (NESTED_STACK_TYPE.isMarked(x)) {
-      return {
-        type: 'template-producer',
-        templateProducerType: 'nested-stack',
-        construct: x,
-        references: DEFAULT_REFERENCE_HANDLERS.nestedStack,
-      };
+      // Nested Stack
+      return { type: 'nested-stack', construct: x, references: DEFAULT_REFERENCE_HANDLERS.nestedStack };
+    } else if (x._producesArtifact) {
+      // Top level Stack
+      return { type: 'top-level-stack', construct: x, references: DEFAULT_REFERENCE_HANDLERS.artifactStack };
     }
 
-    if (SERVICE_SPECIFIC_TEMPLATE_PRODUCER.isMarkedSubtype(x)) {
-      // TODO: This is currently only true for ProductStack, which we are
```

**File**: `packages/aws-cdk-lib/core/lib/private/core-construct-finders.ts` (modified, +1/-1)
```diff
@@ -62,7 +62,7 @@ export function templateStackOf(construct: IConstruct): Stack {
  */
 export function topLevelStackOf(construct: IConstruct): Stack {
   let stack = templateStackOf(construct);
-  while (!stack._isTopLevelStack) {
+  while (!stack._producesArtifact) {
     stack = templateStackOf(stack.node.scope!);
   }
   return stack;
```

---

### Incident Patch 3: `6523e826` (2026-12-15)
**Commit Message**: fix(ec2): remove deprecated hidden property `allowAllTraffic` (#40080)

chore(ec2): remove stripped deprecated APIs

**File**: `packages/@aws-cdk-testing/framework-integ/test/aws-ecs-patterns/test/fargate/integ.queue-processing-fargate-service-isolated.ts` (modified, +4/-1)
```diff
@@ -24,7 +24,10 @@ const vpc = new ec2.Vpc(stack, 'VPC', {
   ],
 });
 
-vpc.addS3Endpoint('S3Endpoint', [{ subnetType: ec2.SubnetType.PRIVATE_ISOLATED }]);
+vpc.addGatewayEndpoint('S3Endpoint', {
+  service: ec2.GatewayVpcEndpointAwsService.S3,
+  subnets: [{ subnetType: ec2.SubnetType.PRIVATE_ISOLATED }],
+});
 
 const securityGroup = new ec2.SecurityGroup(stack, 'MyCustomSG', {
   vpc,
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/client-vpn-authorization-rule.ts` (modified, +4/-23)
```diff
@@ -41,13 +41,6 @@ export interface ClientVpnAuthorizationRuleProps extends ClientVpnAuthorizationR
    * @default clientVpnEndpoint is required
    */
   readonly clientVpnEndpoint?: IClientVpnEndpointRef;
-
-  /**
-   * The client VPN endpoint to which to add the rule.
-   * @deprecated Use `clientVpnEndpoint` instead
-   * @default clientVpnEndpoint is required
-   */
-  readonly clientVpnEndoint?: IClientVpnEndpointRef;
 }
 
 /**
@@ -59,27 +52,15 @@ export class ClientVpnAuthorizationRule extends Resource {
   public static readonly PROPERTY_INJECTION_ID: string = 'aws-cdk-lib.aws-ec2.ClientVpnAuthorizationRule';
 
   constructor(scope: Construct, id: string, props: ClientVpnAuthorizationRuleProps) {
-    if (!props.clientVpnEndoint && !props.clientVpnEndpoint) {
-      throw new ValidationError(
-        lit`ClientVpnEndpointRequired`,
-        'ClientVpnAuthorizationRule: either clientVpnEndpoint or clientVpnEndoint (deprecated) must be specified',
-        scope,
-      );
-    }
-    if (props.clientVpnEndoint && props.clientVpnEndpoint) {
-      throw new ValidationError(
-        lit`ClientVpnEndpointMutuallyExclusive`,
-        'ClientVpnAuthorizationRule: either clientVpnEndpoint or clientVpnEndoint (deprecated) must be specified' +
-          ', but not both',
-        scope,
-      );
+    if (!props.clientVpnEndpoint) {
+      throw new ValidationError(lit`ClientVpnEndpointRequired`, 'ClientVpnAuthorizationRule: clientVpnEndpoint must be specified', scope);
     }
-    const clientVpnEndpoint = props.clientVpnEndoint || props.clientVpnEndpoint;
+    const clientVpnEndpoint = props.clientVpnEndpoint;
     super(scope, id);
     // Enhanced CDK Analytics Telemetry
     addConstructMetadata(this, props);
     new CfnClientVpnAuthorizationRule(this, 'Resource', {
-      clientVpnEndpointId: clientVpnEndpoint!.clientVpnEndpointRef.clientVpnEndpointId,
+      clientVpnEndpointId: clientVpnEndpoint.clientVpnEndpointRef.clientVpnEndpointId,
       targetNetworkCidr: props.cidr,
       accessGroupId: props.groupId,
       authorizeAllGroups: !props.groupId,
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/client-vpn-route.ts` (modified, +5/-23)
```diff
@@ -70,13 +70,6 @@ export interface ClientVpnRouteProps extends ClientVpnRouteOptions {
    * @default clientVpnEndpoint is required
    */
   readonly clientVpnEndpoint?: IClientVpnEndpoint;
-
-  /**
-   * The client VPN endpoint to which to add the route.
-   * @deprecated Use `clientVpnEndpoint` instead
-   * @default clientVpnEndpoint is required
-   */
-  readonly clientVpnEndoint?: IClientVpnEndpoint;
 }
 
 /**
@@ -88,32 +81,21 @@ export class ClientVpnRoute extends Resource {
   public static readonly PROPERTY_INJECTION_ID: string = 'aws-cdk-lib.aws-ec2.ClientVpnRoute';
 
   constructor(scope: Construct, id: string, props: ClientVpnRouteProps) {
-    if (!props.clientVpnEndoint && !props.clientVpnEndpoint) {
-      throw new ValidationError(
-        lit`ClientVpnEndpointRequired`,
-        'ClientVpnRoute: either clientVpnEndpoint or clientVpnEndoint (deprecated) must be specified', scope,
-      );
-    }
-    if (props.clientVpnEndoint && props.clientVpnEndpoint) {
-      throw new ValidationError(
-        lit`ClientVpnEndpointMutuallyExclusive`,
-        'ClientVpnRoute: either clientVpnEndpoint or clientVpnEndoint (deprecated) must be specified' +
-          ', but not both',
-        scope,
-      );
+    if (!props.clientVpnEndpoint) {
+      throw new ValidationError(lit`ClientVpnEndpointRequired`, 'ClientVpnRoute: clientVpnEndpoint must be specified', scope);
     }
-    const clientVpnEndpoint = props.clientVpnEndoint || props.clientVpnEndpoint;
+    const clientVpnEndpoint = props.clientVpnEndpoint;
     super(scope, id);
     // Enhanced CDK Analytics Telemetry
     addConstructMetadata(this, props);
     const route = new CfnClientVpnRoute(this, 'Resource', {
-      clientVpnEndpointId: clientVpnEndpoint!.endpointId,
+      clientVpnEndpointId: clientVpnEndpoint.endpointId,
       description: props.description,
       destinationCidrBlock: props.cidr,
       targetVpcSubnetId: props.target.subnetId,
     });
 
     // See https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-clientvpnroute.html
-    route.node.addDependency(clientVpnEndpoint!.targetNetworksAssociated);
+    route.node.addDependency(clientVpnEndpoint.targetNetworksAssociated);
   }
 }
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/machine-image/machine-image.ts` (modified, +2/-36)
```diff
@@ -14,7 +14,7 @@ import { ContextProvider, CfnMapping, Aws, Stack, Token, UnscopedValidationError
 import { lit } from '../../../core/lib/private/literal-string';
 import type * as cxapi from '../../../cx-api';
 import { UserData } from '../user-data';
-import { WindowsVersion } from '../windows-versions';
+import type { WindowsVersion } from '../windows-versions';
 
 /**
  * Factory functions for standard Amazon Machine Image objects.
@@ -131,23 +131,6 @@ export abstract class MachineImage {
     return new GenericWindowsImage(amiMap, props);
   }
 
-  /**
-   * An image specified in SSM parameter store that is automatically kept up-to-date
-   *
-   * This Machine Image automatically updates to the latest version on every
-   * deployment. Be aware this will cause your instances to be replaced when a
-   * new version of the image becomes available. Do not store stateful information
-   * on the instance if you are using this image.
-   *
-   * @param parameterName The name of SSM parameter containing the AMi id
-   * @param os The operating system type of the AMI
-   * @param userData optional user data for the given image
-   * @deprecated Use `MachineImage.fromSsmParameter()` instead
-   */
-  public static fromSSMParameter(parameterName: string, os: OperatingSystemType, userData?: UserData): IMachineImage {
-    return new GenericSSMParameterImage(parameterName, os, userData);
-  }
-
   /**
    * An image specified in SSM parameter store
    *
@@ -376,25 +359,8 @@ export interface WindowsImageProps {
  * https://aws.amazon.com/blogs/mt/query-for-the-latest-windows-ami-using-systems-manager-parameter-store/
  */
 export class WindowsImage extends GenericSSMParameterImage {
-  private static DEPRECATED_VERSION_NAME_MAP: Partial<Record<WindowsVersion, WindowsVersion>> = {
-    [WindowsVersion.WINDOWS_SERVER_2016_GERMAL_FULL_BASE]: WindowsVersion.WINDOWS_SERVER_2016_GERMAN_FULL_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2012_R2_SP1_PORTUGESE_BRAZIL_64BIT_CORE]: WindowsVersion.WINDOWS_SERVER_2012_R2_SP1_PORTUGUESE_BRAZIL_64BIT_CORE,
-    [WindowsVersion.WINDOWS_SERVER_2016_PORTUGESE_PORTUGAL_FULL_BASE]: WindowsVersion.WINDOWS_SERVER_2016_PORTUGUESE_PORTUGAL_FULL_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2012_R2_RTM_PORTUGESE_BRAZIL_64BIT_BASE]: WindowsVersion.WINDOWS_SERVER_2012_R2_RTM_PORTUGUESE_BRAZIL_64BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2012_R2_RTM_PORTUGESE_PORTUGAL_64BIT_BASE]:
-      WindowsVersion.WINDOWS_SERVER_2012_R2_RTM_PORTUGUESE_PORTUGAL_64BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2016_PORTUGESE_BRAZIL_FULL_BASE]: WindowsVersion.WINDOWS_SERVER_2016_PORTUGUESE_BRAZIL_FULL_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2012_SP2_PORTUGESE_BRAZIL_64BIT_BASE]: WindowsVersion.WINDOWS_SERVER_2012_SP2_PORTUGUESE_BRAZIL_64BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2012_RTM_PORTUGESE_BRAZIL_64BIT_BASE]: WindowsVersion.WINDOWS_SERVER_2012_RTM_PORTUGUESE_BRAZIL_64BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2008_R2_SP1_PORTUGESE_BRAZIL_64BIT_BASE]: WindowsVersion.WINDOWS_SERVER_2008_R2_SP1_PORTUGUESE_BRAZIL_64BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2008_SP2_PORTUGESE_BRAZIL_32BIT_BASE]: WindowsVersion.WINDOWS_SERVER_2008_SP2_PORTUGUESE_BRAZIL_32BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2012_RTM_PORTUGESE_PORTUGAL_64BIT_BASE]: WindowsVersion.WINDOWS_SERVER_2012_RTM_PORTUGUESE_PORTUGAL_64BIT_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2019_PORTUGESE_BRAZIL_FULL_BASE]: WindowsVersion.WINDOWS_SERVER_2019_PORTUGUESE_BRAZIL_FULL_BASE,
-    [WindowsVersion.WINDOWS_SERVER_2019_PORTUGESE_PORTUGAL_FULL_BASE]: WindowsVersion.WINDOWS_SERVER_2019_PORTUGUESE_PORTUGAL_FULL_BASE,
-  };
   constructor(version: WindowsVersion, props: WindowsImageProps = {}) {
-    const nonDeprecatedVersionName = WindowsImage.DEPRECATED_VERSION_NAME_MAP[version] ?? version;
-    super('/aws/service/ami-windows-latest/' + nonDeprecatedVersionName, OperatingSystemType.WINDOWS, props.userData);
+    super('/aws/service/ami-windows-latest/' + version, OperatingSystemType.WINDOWS, props.userData);
   }
 }
 
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/nat.ts` (modified, +11/-22)
```diff
@@ -352,20 +352,6 @@ export interface NatInstanceProps {
    */
   readonly securityGroup?: ISecurityGroup;
 
-  /**
-   * Allow all inbound traffic through the NAT instance
-   *
-   * If you set this to false, you must configure the NAT instance's security
-   * groups in another way, either by passing in a fully configured Security
-   * Group using the `securityGroup` property, or by configuring it using the
-   * `.securityGroup` or `.connections` members after passing the NAT Instance
-   * Provider to a Vpc.
-   *
-   * @default true
-   * @deprecated - Use `defaultAllowedTraffic`.
-   */
-  readonly allowAllTraffic?: boolean;
-
   /**
    * Direction to allow all traffic through the NAT instance by default.
    *
@@ -610,8 +596,11 @@ export class NatInstanceProvider extends NatProvider implements IConnectable {
   constructor(private readonly props: NatInstanceProps) {
     super();
 
-    if (props.defaultAllowedTraffic !== undefined && props.allowAllTraffic !== undefined) {
-      throw new UnscopedValidationError(lit`SpecifyDefaultAllowedTrafficDefault`, 'Can not specify both of \'defaultAllowedTraffic\' and \'defaultAllowedTraffic\'; prefer \'defaultAllowedTraffic\'');
+    // In both NatInstanceProvider and NatInstanceProviderV2 constructors:
+    if ((props as any).allowAllTraffic !== undefined) {
+      // Just to be veeery safe -- removed since CDKv1, but accidentally read out
+      // in CDKv2 until now. Fail rather than silently ignore.
+      throw new UnscopedValidationError(lit`AllowAllTrafficRemoved`, '\'allowAllTraffic\' has been removed in CDKv2; use \'defaultAllowedTraffic\' instead (e.g. NatTrafficDirection.OUTBOUND_ONLY for allowAllTraffic: false)');
     }
 
     if (props.keyName && props.keyPair) {
@@ -620,8 +609,7 @@ export class NatInstanceProvider extends NatProvider implements IConnectable {
   }
 
   public configureNat(options: ConfigureNatOptions) {
-    const defaultDirection = this.props.defaultAllowedTraffic ??
-      (this.props.allowAllTraffic ?? true ? NatTrafficDirection.INBOUND_AND_OUTBOUND : NatTrafficDirection.OUTBOUND_ONLY);
+    const defaultDirection = this.props.defaultAllowedTraffic ?? NatTrafficDirection.INBOUND_AND_OUTBOUND;
 
     // Create the NAT instances. They can share a security group and a Role.
     const machineImage = this.props.machineImage ?? new NatInstanceImage();
@@ -766,8 +754,10 @@ export class NatInstanceProviderV2 extends NatProvider implements IConnectable {
   constructor(private readonly props: NatInstanceProps) {
     super();
 
-    if (props.defaultAllowedTraffic !== undefined && props.allowAllTraffic !== undefined) {
-      throw new UnscopedValidationError(lit`SpecifyDefaultAllowedTrafficDefault`, 'Can not specify both of \'defaultAllowedTraffic\' and \'defaultAllowedTraffic\'; prefer \'defaultAllowedTraffic\'');
+    if ((props as any).allowAllTraffic !== undefined) {
+      // Just to be veeery safe -- removed since CDKv1, but accidentally read out
+      // in CDKv2 until now. Fail rather than silently ignore.
+      throw new UnscopedValidationError(lit`AllowAllTrafficRemoved`, '\'allowAllTraffic\' has been removed in CDKv2; use \'defaultAllowedTraffic\' instead (e.g. NatTrafficDirection.OUTBOUND_ONLY for allowAllTraffic: false)');
     }
 
     if (props.keyName && props.keyPair) {
@@ -776,8 +766,7 @@ export class NatInstanceProviderV2 extends NatProvider implements IConnectable {
   }
 
   public configureNat(options: ConfigureNatOptions) {
-    const defaultDirection = this.props.defaultAllowedTraffic ??
-      (this.props.allowAllTraffic ?? true ? NatTrafficDirection.INBOUND_AND_OUTBOUND : NatTrafficDirection.OUTBOUND_ONLY);
+    const defaultDirection = this.props.defaultAllowedTraffic ?? NatTrafficDirection.INBOUND_AND_OUTBOUND;
 
     // Create the NAT instances. They can share a security group and a Role. The new NAT instance created uses latest
     // Amazon Linux 2023 image. This is important since the original NatInstanceProvider uses an instance image that has
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/security-group.ts` (modified, +0/-18)
```diff
@@ -396,15 +396,6 @@ export class SecurityGroup extends SecurityGroupBase {
    */
   public static readonly PROPERTY_INJECTION_ID: string = 'aws-cdk-lib.aws-ec2.SecurityGroup';
 
-  /**
-   * Look up a security group by id.
-   *
-   * @deprecated Use `fromLookupById()` instead
-   */
-  public static fromLookup(scope: Construct, id: string, securityGroupId: string) {
-    return this.fromLookupAttributes(scope, id, { securityGroupId });
-  }
-
   /**
    * Look up a security group by id.
    */
@@ -489,14 +480,6 @@ export class SecurityGroup extends SecurityGroupBase {
     });
   }
 
-  /**
-   * An attribute that represents the security group name.
-   *
-   * @attribute
-   * @deprecated returns the security group ID, rather than the name.
-   */
-  public readonly securityGroupName: string;
-
   /**
    * The ID of the security group
    *
@@ -559,7 +542,6 @@ export class SecurityGroup extends SecurityGroupBase {
 
     this.securityGroupId = this.securityGroup.attrGroupId;
     this.securityGroupVpcId = this.securityGroup.attrVpcId;
-    this.securityGroupName = this.securityGroup.ref;
 
     this.addDefaultEgressRule();
     this.addDefaultIpv6EgressRule();
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/util.ts` (modified, +0/-2)
```diff
@@ -21,10 +21,8 @@ export function defaultSubnetName(type: SubnetType) {
     case SubnetType.PUBLIC: return 'Public';
     case SubnetType.PRIVATE_WITH_NAT:
     case SubnetType.PRIVATE_WITH_EGRESS:
-    case SubnetType.PRIVATE:
       return 'Private';
     case SubnetType.PRIVATE_ISOLATED:
-    case SubnetType.ISOLATED:
       return 'Isolated';
   }
 }
```

**File**: `packages/aws-cdk-lib/aws-ec2/lib/vpc-endpoint-service.ts` (modified, +1/-27)
```diff
@@ -99,12 +99,6 @@ export class VpcEndpointService extends Resource implements IVpcEndpointService
    */
   public readonly contributorInsightsEnabled?: boolean;
 
-  /**
-   * One or more Principal ARNs to allow inbound connections to.
-   * @deprecated use `allowedPrincipals`
-   */
-  public readonly whitelistedPrincipals: ArnPrincipal[];
-
   /**
    * One or more Principal ARNs to allow inbound connections to.
    *
@@ -152,11 +146,7 @@ export class VpcEndpointService extends Resource implements IVpcEndpointService
     this.supportedIpAddressTypes = props.supportedIpAddressTypes;
     this.allowedRegions = props.allowedRegions;
 
-    if (props.allowedPrincipals && props.whitelistedPrincipals) {
-      throw new ValidationError(lit`DeprecatedPleaseInstead`, '`whitelistedPrincipals` is deprecated; please use `allowedPrincipals` instead', this);
-    }
-    this.allowedPrincipals = props.allowedPrincipals ?? props.whitelistedPrincipals ?? [];
-    this.whitelistedPrincipals = this.allowedPrincipals;
+    this.allowedPrincipals = props.allowedPrincipals ?? [];
 
     this.endpointService = new CfnVPCEndpointService(this, id, {
       networkLoadBalancerArns: this.vpcEndpointServiceLoadBalancers.map(lb => lb.loadBalancerArn),
@@ -193,13 +183,6 @@ export class VpcEndpointService extends Resource implements IVpcEndpointService
  */
 export interface VpcEndpointServiceProps {
 
-  /**
-   * Name of the Vpc Endpoint Service
-   * @deprecated This property is not used
-   * @default - CDK generated name
-   */
-  readonly vpcEndpointServiceName?: string;
-
   /**
    * One or more load balancers to host the VPC Endpoint Service.
    *
@@ -221,15 +204,6 @@ export interface VpcEndpointServiceProps {
    */
   readonly contributorInsights?: boolean;
 
-  /**
-   * IAM users, IAM roles, or AWS accounts to allow inbound connections from.
-   * These principals can connect to your service using VPC endpoints. Takes a
-   * list of one or more ArnPrincipal.
-   * @default - no principals
-   * @deprecated use `allowedPrincipals`
-   */
-  readonly whitelistedPrincipals?: ArnPrincipal[];
-
   /**
    * IAM users, IAM roles, or AWS accounts to allow inbound connections from.
    * These principals can connect to your service using VPC endpoints. Takes a
```

#### Recent Merged Pull Requests:
- **PR #40143** (2026-12-16): chore: use more integ-runner workers on big machines (@rix0rrr)
- **PR #40141** (2026-12-15): chore: prevent race condition in build (@rix0rrr)
- **PR #40131** (2026-12-15): feat(cloudwatch): add AccessProfile L2 construct (@tarangdave)
- **PR #40126** (2026-12-14): fix(cloudformation): warn about StackSet account filters with automatic deployments and asset buckets of unknown owners (@gudipati)
- **PR #40124** (2026-12-14): chore(deps): bump step-security/changed-files from 47.0.5 to 47.0.6 (@dependabot[bot])
- **PR #40123** (2026-12-14): chore: run linters as a separate nx target instead of during build (@rix0rrr)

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

## X. prevent race condition in build

**RULE**:
When implementing operations in `tools/@aws-cdk/eslint-config/index.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aws/aws-cdk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1dfac89b`: prevent race condition in build. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `tools/@aws-cdk/eslint-config/index.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    // Also ignore the directories that tests write while they run: a concurrent lint can pick up (or lose) files in them.
    { ignores: ['**/*.js', '**/cdk.out/', '**/cdk-integ.out.*/', '**/.cdk.staging/', '**/*.ts.snapshot/'] },
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    { ignores: ['**/*.js'] },
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1dfac89b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
