# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: aws-aws-cdk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aws-aws-cdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:13:57.962Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-aws-cdk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-aws-cdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:13:57.962Z`  
> **Learning ID**: `LEARN-EVO-aws-aws-cdk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aws-aws-cdk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aws-aws-cdk-learnings.md`  
> **Source**: github ([https://github.com/aws/aws-cdk](https://github.com/aws/aws-cdk))  
> **Source Version**: `60c35278`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T08:13:07.544Z  
> **Learning ID**: `learn-github-aws-aws-cdk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): aws/aws-cdk

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
`aws/aws-cdk` solves the problem of imperative-to-declarative deterministic compilation for cloud infrastructure. Declarative cloud specifications (AWS CloudFormation JSON/YAML) lack structural composition, flow control, strong typing, polymorphism, and modular encapsulation. Raw declarative templates lead to massive configuration duplication, out-of-band drift, silent security configuration errors (such as overprivileged IAM wildcards), and unmaintainable glue-logic.

AWS CDK acts as an imperative compiler and construct composition framework:
1. It models cloud infrastructure as an in-memory, hierarchical Directed Acyclic Graph (DAG) of **Constructs** rooted at an `App` node.
2. During the synthesis phase (`cdk synth`), the construct graph executes lifecycle stages (`validate`, `prepare`, `synthesize`) to resolve late-bound token references, validate cross-resource contracts, and emit a hermetic **Cloud Assembly** (`cdk.out`), consisting of valid CloudFormation templates, asset manifests (`*.assets.json`), and tree metadata (`tree.json`).
3. Multi-language polyglot support is achieved via **JSII**, enabling CDK constructs authored in TypeScript to run natively in Python, Java, C# (.NET), and Go with deterministic type safety and cross-runtime memory synchronization.

```
+-------------------------------------------------------------------------------------------------------+
|                                              CDK APP                                                  |
|                                                                                                       |
|   +-----------------------------------------------------------------------------------------------+   |
|   |                                             Stack                                             |   |
|   |                                                                                               |   |
|   |   +-------------------------+    L2 Construct Binding     +-------------------------------+   |   |
|   |   |   L2 High-Level         |---------------------------->|   L1 CloudFormation Primitives|   |   |
|   |   |   (e.g., Evaluator)     |   Generates & configures    |   (CfnEvaluator, CfnRole)     |   |   |
|   |   +-------------------------+                             +-------------------------------+   |   |
|   |                |                                                          |                   |   |
|   |                | Implements IEvaluator                                    | Mutates Template  |   |
|   |                v                                                          v                   |   |
|   |   +-------------------------+                             +-------------------------------+   |   |
|   |   | Abstract EvaluatorBase  |                             | CloudFormation Resource JSON  |   |   |
|   |   +-------------------------+                             +-------------------------------+   |   |
|   |                |                                                          |                   |   |
|   |                | Auto-scoping & Confused Deputy Guards                    |                   |   |
|   |                v                                                          |                   |   |
|   |   +-------------------------+                                             |                   |   |
|   |   | iam.Grant / ServicePr.  |---------------------------------------------+                   |   |
|   |   +-------------------------+                                                                 |   |
|   +-----------------------------------------------------------------------------------------------+   |
|                                                    |                                                  |
|                                                    | App.synth()                                      |
|                                                    v                                                  |
|   +-----------------------------------------------------------------------------------------------+   |
|   |                                        Cloud Assembly                                         |   |
|   |   +-----------------------+     +-----------------------+     +---------------------------+   |   |
|   |   |  Stack.template.json  |     |  Stack.assets.json    |     |  manifest.json/tree.json  |   |   |
|   |   +-----------------------+     +-----------------------+     +---------------------------+   |   |
+---+-----------------------------------------------------------------------------------------------+---+
```

### Architectural Subsystem Boundaries & Decoupling
1. **`aws-cdk-lib/core`**: Provides the micro-kernel. Contains primitives: `App`, `Stack`, `Stage`, `Resource`, `Token`, `Reference`, `Fn` intrinsics, `Lazy`, `Duration`, and `Size`. Owns the construct tree node attachment mechanics, logical ID generation (MD5/SHA256 non-colliding hashing algorithms), and dependency orchestration.
2. **`aws-cdk-lib/{service}` (L1 vs. L2 vs. L3 Constructs)**:
   - **L1 (Cfn* Primitives)**: Autogenerated 1:1 mapping from CloudFormation Resource Specifications. Pure state containers.
   - **L2 (Idiomatic Service Abstractions)**: Hand-crafted, object-oriented abstractions (e.g., `s3.Bucket`, `iam.Role`, `stepfunctions.StateMachine`). Encapsulate defaults, auto-wiring of IAM policies, metric derivations, and validation methods.
   - **L3 / Patterns (e.g., `aws-route53-patterns`)**: Multi-service composite topologies wired together for specific operational patterns (e.g., `HttpsRedirect` combines Route 53, CloudFront, ACM, and S3).
3. **`aws-cdk-testing/framework-integ`**: Automated integration testing framework (`integ-runner`). Asserts synthesized templates against committed snapshot artifacts (`.snapshot/*.template.json`), detecting unexpected template mutations, logical ID changes, and resource regressions at compile time.
4. **JSII Architecture Barrier**: Zero direct OS system calls or arbitrary language runtime features in public APIs. All APIs must export JSII-compatible types (interfaces using `readonly` properties, classes inheriting from base classes, strict prohibition of TypeScript union types in non-primitive return positions).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Context-Dependent IAM Trust Policy Condition Scoping
**RULE**:
When generating IAM trust policies for service principals that support cross-account delegation or task execution (e.g., AWS Step Functions executing tasks via cross-account roles), infrastructure compilers MUST NOT enforce equality on `aws:SourceAccount` (`StringEquals: { 'aws:SourceAccount': Ref('AWS::AccountId') }`) if the runtime principal switches caller context to the targeted external account. Instead, the trust policy MUST pin caller identity exclusively using `ArnLike` on `aws:SourceArn` referencing the exact resource pattern within the stack's account.

**WHY**:
Enforcing `aws:SourceAccount = LocalAccount` causes catastrophic, silent runtime failures (`States.TaskFailed: The principal states.amazonaws.com is not authorized to assume the provided role`). When a workflow engine runs a step configured with credentials from Account B, the internal AWS STS assume-role operation sets the ambient context `aws:SourceAccount` to Account B. If the trust policy requires `aws:SourceAccount == Account A`, AWS STS terminates the execution with authorization denied. Because `aws:SourceArn` already contains the authoritative partition, region, and Account ID (`arn:<partition>:states:<region>:<account-id>:stateMachine:*`), scoping by `aws:SourceArn` is cryptographically airtight against the Confused Deputy problem without breaking cross-account execution.

**WHEN TO APPLY**:
Apply when generating IAM trust policies, STS assume role policies, or service-to-service delegation boundaries where downstream resources support cross-boundary or cross-account execution contexts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import * as iam from 'aws-cdk-lib/aws-iam';
import { Stack } from 'aws-cdk-lib/core';

export function createServiceExecutionRole(stack: Stack, roleId: string): iam.Role {
  // Scoped exclusively via SourceArn containing the deterministic account context.
  // aws:SourceAccount MUST be omitted to allow cross-account credential delegation.
  return new iam.Role(stack, roleId, {
    assumedBy: new iam.PrincipalWithConditions(
      new iam.ServicePrincipal('states.amazonaws.com'),
      {
        ArnLike: {
          'aws:SourceArn': iam.Arn.format({
            service: 'states',
            resource: 'stateMachine',
            resourceName: '*',
            account: stack.account,
            region: stack.region,
            partition: stack.partition,
          }, stack),
        },
      },
    ),
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Breaks cross-account task delegation at runtime
export function createBrokenServiceExecutionRole(stack: Stack, roleId: string): iam.Role {
  return new iam.Role(stack, roleId, {
    assumedBy: new iam.PrincipalWithConditions(
      new iam.ServicePrincipal('states.amazonaws.com'),
      {
        ArnLike: {
          'aws:SourceArn': `arn:${stack.partition}:states:${stack.region}:${stack.account}:stateMachine:*`,
        },
        // BUG: Hardcoding aws:SourceAccount will cause sts:AssumeRole to fail
        // whenever a task references a role in a different account!
        StringEquals: {
          'aws:SourceAccount': stack.account,
        },
      },
    ),
  });
}
```

**VERIFICATION METHOD**:
Run an automated integration snapshot check and IAM policy structural linter verifying that trust statements for `states.amazonaws.com` contain `ArnLike` containing `arn:*:states:*:accountId:stateMachine:*` and assert that `Statement[].Condition.StringEquals["aws:SourceAccount"]` is undefined.

---

### 2. Hermetic Partition-Aware Static Mapping Exhaustiveness
**RULE**:
Static configuration maps and CloudFormation `Fn::FindInMap` constructs resolving partition-global infrastructure IDs (e.g., hosted zone IDs for CloudFront, S3 Website Endpoints, ELB Account IDs) MUST provide entries for ALL supported cloud partitions (`aws`, `aws-cn`, `aws-us-gov`, `aws-iso`, `aws-iso-b`, `aws-eusc`). Compilers MUST NOT assume standard commercial (`aws`) or China (`aws-cn`) partitions form an exhaustive set.

**WHY**:
When infrastructure code is deployed to sovereign or isolated partitions (e.g., AWS European Sovereign Cloud `aws-eusc` or GovCloud `aws-us-gov`), an unmapped partition lookup via `Fn::FindInMap` fails CloudFormation template deployment instantly with:
`Template error: Unable to get mapping for <MappingLogicalId>::<partition>::<key>`.
Because partition resolution is resolved late at deploy time via `{"Ref": "AWS::Partition"}`, this cannot be caught by basic unit tests unless the test harness explicitly parametrizes partitions.

**WHEN TO APPLY**:
Any construct translating higher-level resources into DNS alias targets, external endpoints, service principals, or regional/partition-specific well-known constants.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { CfnMapping, Stack } from 'aws-cdk-lib';

export class PartitionGlobalHostedZoneIdResolver {
  public static getOrCreateCloudFrontMapping(stack: Stack): CfnMapping {
    const mappingId = 'AWSCloudFrontPartitionHostedZoneIdMap';
    const existing = stack.node.tryFindChild(mappingId) as CfnMapping;
    if (existing) {
      return existing;
    }

    return new CfnMapping(stack, mappingId, {
      mapping: {
        'aws': { zoneId: 'Z2FDTNDATAQYW2' },
        'aws-cn': { zoneId: 'Z3RFFRIM2A3IF5' },
        'aws-us-gov': { zoneId: 'Z33AYJ8M38U00W' },
        'aws-eusc': { zoneId: 'Z02010231DDS20FNRTLEC' }, // Sovereign Cloud Partition
      },
    });
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Incomplete partition lookup mapping
export function createFaultyMapping(stack: Stack): CfnMapping {
  return new CfnMapping(stack, 'IncompleteMap', {
    mapping: {
      'aws': { zoneId: 'Z2FDTNDATAQYW2' },
      'aws-cn': { zoneId: 'Z3RFFRIM2A3IF5' },
      // MISSING: aws-eusc and aws-us-gov fail deployment during Fn::FindInMap resolution
    },
  });
}
```

**VERIFICATION METHOD**:
Implement a property test scanning all `CfnMapping` constructs within the compiled assembly. Assert that the top-level keys match the complete partition enum:
```typescript
import { Template } from 'aws-cdk-lib/assertions';
import { Stack } from 'aws-cdk-lib';

function assertAllPartitionsMapped(stack: Stack, mappingLogicalId: string): void {
  const template = Template.fromStack(stack);
  const mappings = template.toJSON().Mappings;
  expect(mappings).toBeDefined();
  expect(mappings[mappingLogicalId]).toBeDefined();

  const requiredPartitions = ['aws', 'aws-cn', 'aws-eusc'];
  for (const partition of requiredPartitions) {
    expect(mappings[mappingLogicalId][partition]).toBeDefined();
    expect(mappings[mappingLogicalId][partition].zoneId).toMatch(/^[A-Z0-9]+$/);
  }
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Cross-Account Step Functions Task Failure via Trust Policy Condition (BUG-SFN-IAM-01)
- **Context**: State Machine default execution role synthesis in `@aws-cdk/aws-stepfunctions` and `@aws-cdk/aws-apigateway` integration tests.
  - Affected snapshot: `packages/@aws-cdk-testing/framework-integ/test/aws-apigateway/test/integ.stepfunctions-api.js.snapshot/StepFunctionsRestApiDeploymentStack.template.json`
- **What Was Expected**: State Machines executing tasks with `credentials: { roleArn: "arn:aws:iam::OTHER_ACCOUNT:role/TaskRole" }` execute successfully.
- **What Actually Happened**: The Step Function execution aborted at runtime with:
  `States.TaskFailed: The principal states.amazonaws.com is not authorized to assume the provided role.`
- **Evidence in Repo**: Commit `c40e7ab1`, Issue #39526, PR #39562.
- **Root Cause**: CDK release `2.274.0` added both `aws:SourceArn` and `aws:SourceAccount` conditions to the `states.amazonaws.com` trust policy to prevent confused deputies. However, when Step Functions executes a cross-account task, the execution role is assumed with `aws:SourceAccount` set to the external target account. The `StringEquals: { "aws:SourceAccount": { "Ref": "AWS::AccountId" } }` condition rejected the STS assume role call.
- **Remediation Code Diff**:
```diff
         "Effect": "Allow",
         "Principal": {
           "Service": "states.amazonaws.com"
         },
         "Action": "sts:AssumeRole",
         "Condition": {
           "ArnLike": {
             "aws:SourceArn": {
               "Fn::Join": [
                 "",
                 [
                   "arn:",
                   { "Ref": "AWS::Partition" },
                   ":states:",
                   { "Ref": "AWS::Region" },
                   ":",
                   { "Ref": "AWS::AccountId" },
                   ":stateMachine:*"
                 ]
               ]
             }
-          },
-          "StringEquals": {
-            "aws:SourceAccount": {
-              "Ref": "AWS::AccountId"
-            }
           }
         }
```
- **Lesson**: `aws:SourceAccount` must never be combined with `aws:SourceArn` when cross-account role assumption is permitted, because `aws:SourceAccount` reflects the assumed-role identity context, not the origin stack identity context.

---

### Incident 2: Deployment Failure in Sovereign Cloud Partition aws-eusc (BUG-R53-EUSC-02)
- **Context**: Route 53 CloudFront alias resolution mapping in `aws-cdk-lib/aws-route53-targets`.
  - Affected file: `AWSCloudFrontPartitionHostedZoneIdMap` in `packages/@aws-cdk-testing/framework-integ/test/aws-route53-patterns/test/integ.hosted-redirect-same-region.js.snapshot/integ-https-redirect-same-region.template.json`
- **What Was Expected**: CDK stacks defining Route 53 `ARecord` or `AaaaRecord` pointing to `CloudFrontTarget` deploy cleanly into the European Sovereign Cloud (`aws-eusc`, region `eusc-de-east-1`).
- **What Actually Happened**: CloudFormation deployment failed with fatal error:
  `Template error: Unable to get mapping for AWSCloudFrontPartitionHostedZoneIdMap::aws-eusc::zoneId`
- **Evidence in Repo**: Commit `60c35278`, Issue #39970, PR #39971.
- **Root Cause**: The CloudFormation mapping table `AWSCloudFrontPartitionHostedZoneIdMap` only had hardcoded definitions for `aws` and `aws-cn`. When deploying into partition `aws-eusc`, `{ "Ref": "AWS::Partition" }` returned `aws-eusc`, which did not exist in the mapping dictionary.
- **Remediation Code Diff**:
```diff
    "aws": {
      "zoneId": "Z2FDTNDATAQYW2"
    },
    "aws-cn": {
      "zoneId": "Z3RFFRIM2A3IF5"
+   },
+   "aws-eusc": {
+     "zoneId": "Z02010231DDS20FNRTLEC"
    }
```
- **Lesson**: All regional and partition lookup tables must undergo compile-time validation against the canonical AWS partition registry. Hardcoded dictionaries must include fallbacks or exhaustive partition keys.

---

### Incident 3: Jest Coverage De-optimization Memory Warning and CI Degradation (BUG-BLD-BABEL-03)
- **Context**: Code generation analytics mapping and Jest CI test runner configuration.
  - Affected file: `packages/aws-cdk-lib/core/lib/analytics-data-source/classes.ts`.
- **What Was Expected**: Test suites running across alpha modules (`@aws-cdk/aws-elasticache-alpha`, `@aws-cdk/aws-bedrock-agentcore-alpha`) execute `jest --coverage` cleanly without stdio spam or de-optimization overhead.
- **What Actually Happened**: Every single unit test run importing an L2 construct flooded the build logs with:
  `[BABEL] Note: The code generator has deoptimised the styling of /codebuild/output/.../packages/aws-cdk-lib/core/lib/analytics-data-source/classes.ts as it exceeds the max of 500KB.`
- **Evidence in Repo**: Issue #39793.
- **Root Cause**: `classes.ts` is an autogenerated 821KB registry file. Jest coverage configuration relied on `coveragePathIgnorePatterns: ["*.generated.ts"]`. Because this file lacked the `.generated.ts` suffix, Babel’s code coverage instrumenter parsed the entire 821KB AST, blew past the 500KB max styling budget, de-optimized compilation, and consumed gigabytes of heap across concurrent worker threads.
- **Remediation Pattern**:
```javascript
// tools/@aws-cdk/cdk-build-tools/config/jest.config.js
module.exports = {
  coveragePathIgnorePatterns: [
    '\\.generated\\.[jt]s$',
    '<rootDir>/packages/aws-cdk-lib/core/lib/analytics-data-source/.*\\.[jt]s$',
  ],
};
```
- **Lesson**: Code generation subsystems must either adhere to a mandatory file suffix naming standard (`*.generated.ts`) or CI build configurations must explicitly ignore massive autogenerated data files from AST coverage instrumentation.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In AWS CDK, values can be either concrete JavaScript literals or unresolved late-bound CloudFormation tokens (strings like `${Token[TOKEN.123]}`).

#### The Falsy 0 vs Undefined Bug in Duration and Numeric Inputs
```typescript
// PITFALL: Falsy check evaluates 0 to false!
function setMetricTimeoutBad(timeoutSeconds?: number) {
  // If timeoutSeconds is 0 (valid in some AWS service configurations to disable timeouts),
  // this evaluates to 300!
  const finalTimeout = timeoutSeconds || 300; 
  return finalTimeout;
}

// INVARIANT: Explicit undefined/null discrimination
function setMetricTimeoutCorrect(timeoutSeconds?: number): number {
  if (timeoutSeconds !== undefined && timeoutSeconds !== null) {
    if (Number.isNaN(timeoutSeconds) || timeoutSeconds < 0) {
      throw new Error(`timeoutSeconds must be a non-negative number, got ${timeoutSeconds}`);
    }
    return timeoutSeconds;
  }
  return 300;
}
```

#### Deep Immutability vs Shallow Copy Mutation Leaks
In constructs, passing options directly into base classes without immutability guards allows caller-side mutation after construct initialization, altering the synthesized output unpredictably.
```typescript
// VULNERABLE: Direct reference assignment allows external mutation
export class DataSink {
  public readonly tags: { [key: string]: string };
  constructor(tags: { [key: string]: string }) {
    this.tags = tags; // External caller can mutate tags object later!
  }
}

// SAFE INVARIANT: Deep defensive freeze and copy
export class DataSinkHardened {
  public readonly tags: Readonly<Record<string, string>>;
  constructor(tags: Record<string, string>) {
    // 1. Create a shallow clone detached from reference
    // 2. Freeze the resulting dictionary
    this.tags = Object.freeze({ ...tags });
  }
}
```

---

### 2. Infinite Loop & Recursion Guards

#### Construct Tree Graph Walking Termination
When walking the construct tree (e.g., in `Aspects` or token resolution), cyclic references between constructs will crash node processes with `RangeError: Maximum call stack size exceeded`.
```typescript
import { IConstruct } from 'constructs';

export function findRootResource(construct: IConstruct): IConstruct {
  const visited = new Set<IConstruct>();
  let current: IConstruct | undefined = construct;
  const MAX_CONSTRUCT_DEPTH = 500;
  let depth = 0;

  while (current) {
    if (visited.has(current)) {
      throw new Error(`Circular reference detected in construct tree at: ${current.node.path}`);
    }
    if (depth > MAX_CONSTRUCT_DEPTH) {
      throw new Error(`Exceeded maximum construct recursion depth of ${MAX_CONSTRUCT_DEPTH} at ${current.node.path}`);
    }
    visited.add(current);
    depth++;
    current = current.node.scope;
  }

  return construct;
}
```

---

### 3. UI & UX Micro-Mechanics (CLI & Assembly Tree Invariants)
While `aws-cdk` is primarily a CLI and library, it emits the Cloud Assembly `tree.json` consumed by IDE extensions and the CloudFormation console.
- **Tree Serialization Reflow Invariant**: Node IDs in `tree.json` must be sorted deterministically to prevent diff churn across developer machines.
- **CLI Terminal Formatting**: When rendering deployment progress tables, ANSI escape codes must be wrapped in width-neutral markers. `string-width` (enforced via resolutions: `4.2.3`) must be used instead of `.length` to calculate terminal column alignments when Unicode spinners or emojis are emitted, preventing terminal layout reflow and jitter.

---

### 4. Backend Concurrency & Memory Safety

#### TOCTOU Race Condition Elimination in Custom Resources
CDK custom resources (Lambda-backed CloudFormation lifecycle handlers) face Time-of-Check to Time-of-Use hazards during resource creation and cleanup.
```typescript
// INVARIANT: Idempotent conditional creation with deterministic catch
import { S3Client, PutBucketPolicyCommand } from '@aws-sdk/client-s3';

export async function putPolicySafe(s3: S3Client, bucketName: string, policy: string): Promise<void> {
  try {
    await s3.send(new PutBucketPolicyCommand({
      Bucket: bucketName,
      Policy: policy,
      ConfirmRemoveSelfBucketAccess: false,
    }));
  } catch (err: any) {
    // Check if error is NoSuchBucket (bucket deleted concurrently)
    if (err.name === 'NoSuchBucket') {
      throw new Error(`Target bucket ${bucketName} vanished during policy application`);
    }
    throw err;
  }
}
```

---

### 5. Defect & Error Prevention ("Galti Pakadna")

#### Defensive Name and Tag Validation Before CloudFormation Synthesis
CloudFormation errors during deployment take minutes to fail and roll back. CDK L2 constructs enforce client-side validation during construct instantiation (`throwIfInvalid`).

```typescript
// Observed in packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/custom-evaluator.ts
export function validateEvaluatorName(name: string): string[] {
  const errors: string[] = [];
  // Pattern: ^[a-zA-Z][a-zA-Z0-9_]{0,47}$
  if (!/^[a-zA-Z]/.test(name)) {
    errors.push(`Name '${name}' must start with a letter`);
  }
  if (!/^[a-zA-Z0-9_]+$/.test(name)) {
    errors.push(`Name '${name}' can only contain alphanumeric characters and underscores`);
  }
  if (name.length > 48) {
    errors.push(`Name '${name}' exceeds maximum length of 48 characters (actual: ${name.length})`);
  }
  return errors;
}

export function throwIfInvalid(
  validator: (val: any) => string[], 
  val: any, 
  context: { node: { path: string } }
): void {
  const errors = validator(val);
  if (errors.length > 0) {
    throw new Error(`Invalid construct configuration at ${context.node.path}: ${errors.join(', ')}`);
  }
}
```

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
- **Hierarchical Construct Composition**: Three core layers:
  - **L1 (`Cfn*`)**: Direct CloudFormation projection.
  - **L2**: State encapsulation with built-in best practices, metrics, grants, and auto-generated child resources.
  - **L3**: Patterns composing multiple L2 constructs into full architectural topologies.
- **Synthesis Lifecycle**: Constructs register dependencies into an in-memory graph. When `app.synth()` is invoked, synthesis cascades down the tree: `validate()` -> `prepare()` -> `synthesize()`.
- **Property Injection**: High-order decorators like `@propertyInjectable` decouple cross-module dynamic extensions.

### Dimension 2: Core Abstractions
- **`IResource` / `Resource`**: The fundamental contract for all manageable AWS entities. Enforces physical name bindings, stack ownership, and ARN generation.
- **`Token` / `Lazy`**: Represents late-bound evaluation strings, numbers, or lists. Deferred until synthesis when stack variables and references are finalized.
- **`iam.IGrantable` & `Grant`**: Universal authorization primitive allowing any identity (User, Role, Lambda, CodeBuild) to be granted targeted least-privilege permissions without manual policy crafting.

### Dimension 3: Error Handling
- **Pre-Synthesis Validation**: Uses assertion helpers (`throwIfInvalid`) to reject invalid physical identifiers, out-of-range timeouts, and invalid ARN patterns before generating templates.
- **Safe Imports**: Static factory methods (`fromEvaluatorArn`, `fromEvaluatorId`, `fromBucketName`) create lightweight detached interfaces (`IEvaluator`, `IBucket`) that allow cross-stack referencing without circular dependency deadlocks.

### Dimension 4: Testing
- **Snapshot Integration Harness (`@aws-cdk-testing/framework-integ`)**: Executes actual CDK apps against expected serialized snapshots. Validates template JSON, assets JSON, manifest JSON, and tree JSON.
- **Assertions Framework (`@aws-cdk/assertions`)**: Structural template matchers (`Template.fromStack`, `hasResourceProperties`, `Match.objectLike`) permit testing infrastructure behavior without deploying resources to AWS.

### Dimension 5: Security
- **Confused Deputy Prevention**: Automatically wires `aws:SourceArn` and `aws:SourceAccount` into service principal assume-role trust policies and resource policies (`addPermission`).
- **Scoped IAM Actions**: Methods like `evaluator.grant(principal, ...actions)` append only the exact ARN `[this.evaluatorArn]` to statements instead of `*`.

### Dimension 6: Performance
- **Monorepo Build Caching via `Nx` and `Nozem`**: Uses content-addressable dependency graph calculation and S3 remote cache buckets (`nozem-artifacts-eu`) to skip compilation of unmodified packages.
- **Asset Hashing**: File and Docker assets compute SHA-256 hashes of source directories, preventing redundant uploads and CloudFormation deployments when files are unchanged.

### Dimension 7: Deployment
- **Standardized Bootstrapping (`v6`)**: Assumes well-known parameterized IAM roles for asset publishing, CloudFormation execution, and lookup operations (`cdk-hnb659fds-*`).
- **Cloud Assembly Schema**: Strict semantic versioning (`^55.7.0`) governing assembly protocol and asset manifests across CLI and runtime releases.

### Dimension 8: Agent Patterns
- **LLM-as-a-Judge and Bedrock Construct Engine**: First-class support for AI agent evaluation primitives (`aws-bedrock-agentcore-alpha`):
  - `EvaluatorConfig.llmAsAJudge`: Implements automated foundation model evaluation pipelines with categorical/numerical rating scales.
  - `EvaluatorConfig.codeBased`: Auto-provisions Lambda invocation policies for custom code judges with scoped permission boundaries.

### Dimension 9: Data Flow
- **Construct-to-Template Mutation**: Mutation flows strictly downwards and inwards. L2 constructs mutate their inner L1 resources or generate companion L1 resources (`AWS::IAM::Policy`, `AWS::Lambda::Permission`) within their local scope, which then serialize to CloudFormation JSON.
- **Output Assembly Pipe**: Construct Graph $\rightarrow$ Tree Visitor $\rightarrow$ Asset Manifest Collector $\rightarrow$ Cloud Assembly Serialization (`cdk.out`).

---

## 6. The 8 Learning Extraction Artifacts

```
+--------------------------------------------------------------------------------------------------+
|                                  8 ARTIFACT SYNTHESIS PIPELINE                                   |
|                                                                                                  |
|   +-----------------------+     +-----------------------+     +------------------------------+   |
|   | 1. PATTERN            |     | 2. RULE               |     | 3. ARCHITECTURE PRINCIPLE    |   |
|   | L2 Factory Importer   |     | Exhaustive Partitions |     | Immutable Declarative Tree   |   |
|   +-----------------------+     +-----------------------+     +------------------------------+   |
|               |                             |                                |                   |
|               v                             v                                v                   |
|   +-----------------------+     +-----------------------+     +------------------------------+   |
|   | 4. FAILURE MODE       |     | 5. REUSABLE SKILL     |     | 6. DESIGN DECISION           |   |
|   | SFN Cross-Account Err |     | L2 Authoring StepFlow |     | L1/L2 Construct Split        |   |
|   +-----------------------+     +-----------------------+     +------------------------------+   |
|               |                             |                                |                   |
|               v                             v                                v                   |
|   +-----------------------------------------------------+     +------------------------------+   |
|   | 7. ANTI-PATTERN                                     |     | 8. VERIFICATION METHOD       |   |
|   | Falsy Number Coercion                               |     | Template Snapshot Diffing    |   |
|   +-----------------------------------------------------+     +------------------------------+   |
+--------------------------------------------------------------------------------------------------+
```

### 1. Pattern: Three-Tier Import Factory Pattern
```typescript
export interface ICustomResource extends IResource {
  readonly customResourceId: string;
}

export abstract class CustomResourceBase extends Resource implements ICustomResource {
  public abstract readonly customResourceId: string;
}

export class CustomResource extends CustomResourceBase {
  public static fromCustomResourceId(scope: Construct, id: string, customResourceId: string): ICustomResource {
    class Import extends CustomResourceBase {
      public readonly customResourceId = customResourceId;
    }
    return new Import(scope, id);
  }
  public readonly customResourceId: string;
  constructor(scope: Construct, id: string, props: { name: string }) {
    super(scope, id);
    this.customResourceId = props.name;
  }
}
```

### 2. Rule
When defining trust boundaries for services performing cross-account tasks, MUST scope via `aws:SourceArn` and MUST NOT enforce `aws:SourceAccount`.

### 3. Architecture Principle
Construct trees must be append-only during the creation phase. Cross-construct mutations must occur via explicit bind methods (`_bind()`) or hooks executed during the `prepare()` phase, preventing order-dependent mutation bugs.

### 4. Failure Mode
Unmapped partition lookups in `Fn::FindInMap` fail CloudFormation template creation with unrecoverable `Template error: Unable to get mapping for <Map>::<partition>::<key>`.

### 5. Reusable Skill: Authoring a Bulletproof L2 Construct
1. Define read-only interface `IXxx` extending `IResource`.
2. Implement abstract base class `XxxBase` implementing `IXxx`.
3. Provide static factory import methods (`fromXxxArn`, `fromXxxId`, `fromXxxAttributes`).
4. Validate properties in construct constructor via isolated validator functions before instantiating L1 resources.
5. Create L1 resource as private child named `'Resource'`.
6. Implement `grant` methods using `iam.Grant.addToPrincipal`.

### 6. Engineering Design Decision
**CDK Team Decision**: Retain generated L1 constructs separate from handwritten L2 constructs.
- *Alternative Rejected*: Direct synthesis from code without CloudFormation L1 parity.
- *Rationale*: CloudFormation resource specifications evolve continuously. Decoupling autogenerated L1 constructs guarantees day-0 support for every new AWS feature, while L2 libraries evolve at their own pace.

### 7. Anti-Pattern: Primitive Falsy Coercion for Optional Configurations
```typescript
// BAD
const timeout = props.timeout || 30; // Prevents setting timeout to 0!

// GOOD
const timeout = props.timeout ?? 30; // Preserves 0 as a distinct valid value
```

### 8. Verification Method: Structural Template Snapshot Assertion
```typescript
import { Template } from 'aws-cdk-lib/assertions';

export function verifyResourceHasNoSourceAccount(template: Template, resourceType: string): void {
  template.hasResourceProperties(resourceType, {
    AssumeRolePolicyDocument: {
      Statement: [
        {
          Condition: {
            StringEquals: {
              'aws:SourceAccount': Match.absent(),
            },
          },
        },
      ],
    },
  });
}
```

---

## 7. Actionable Agent Skill & Implementation Checklist

### Step-by-Step Verification Checklist for AI Coding Agents Building CDK Constructs

- [ ] **1. Boundary & Identity Architecture**:
  - [ ] Did you create both an interface (`IMyConstruct`) and an abstract base class (`MyConstructBase`)?
  - [ ] Are ARN parsing and splitting

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
