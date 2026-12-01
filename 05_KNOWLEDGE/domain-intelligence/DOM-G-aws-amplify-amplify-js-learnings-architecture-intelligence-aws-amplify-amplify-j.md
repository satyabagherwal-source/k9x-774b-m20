# Domain G — Architecture Intelligence: Architecture Intelligence: aws-amplify-amplify-js-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aws-amplify-amplify-js-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T18:32:50.438Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-amplify-amplify-js-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-amplify-amplify-js-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T18:32:50.438Z`  
> **Learning ID**: `LEARN-EVO-aws-amplify-amplify-js-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aws-amplify-amplify-js-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aws-amplify-amplify-js-learnings.md`  
> **Source**: github ([https://github.com/aws-amplify/amplify-js](https://github.com/aws-amplify/amplify-js))  
> **Source Version**: `86769432`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T18:32:36.345Z  
> **Learning ID**: `learn-github-aws-amplify-amplify-js`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): aws-amplify/amplify-js

> **Canonical Artifact**: `07_PROJECT_LEARNING/aws-amplify-amplify-js-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/aws-amplify/amplify-js](https://github.com/aws-amplify/amplify-js))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T18:32:36.340Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aws-amplify/amplify-js`
- **Description**: A declarative JavaScript library for application development using cloud services.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 9553 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/appendSetCookieHeaders.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0
import { CookieStorage } from 'aws-amplify/adapter-core';

import { serializeCookie } from '../../utils/cookie';

export const appendSetCookieHeaders = (
	headers: Headers,
	cookies: { name: string; value: string }[],
	setCookieOptions?: CookieStorage.SetCookieOptions,
): void => {
	for (const { name, value } of cookies) {
		headers.append(
			'Set-Cookie',
			serializeCookie(name, value, setCookieOptions),
		);
	}
};

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/appendSetCookieHeadersToNextApiResponse.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

import { NextApiResponse } from 'next';
import { CookieStorage } from 'aws-amplify/adapter-core';

import { serializeCookie } from '../../utils/cookie';

export const appendSetCookieHeadersToNextApiResponse = (
	response: NextApiResponse,
	cookies: { name: string; value: string }[],
	setCookieOptions?: CookieStorage.SetCookieOptions,
): void => {
	for (const { name, value } of cookies) {
		response.appendHeader(
			'Set-Cookie',
			serializeCookie(name, value, setCookieOptions),
		);
	}
};

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/authFlowProofCookies.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

import { CookieStorage } from 'aws-amplify/adapter-core';

import {
	AUTH_FLOW_PROOF_MAX_AGE,
	IS_SIGNING_OUT_COOKIE_NAME,
	IS_SIGNING_OUT_REDIRECTING_COOKIE_NAME,
	PKCE_COOKIE_NAME,
	REMOVE_COOKIE_MAX_AGE,
	STATE_COOKIE_NAME,
} from '../constant';

import { isSSLOrigin } from './origin';

export const createSignInFlowProofCookies = ({
	state,
	pkce,
}: {
	state: string;
	pkce: string;
}) => [
	{
		name: PKCE_COOKIE_NAME,
		value: pkce,
	},
	{
		name: STATE_COOKIE_NAME,
		value: state,
	},
];

export const createSignOutFlowProofCookies = () => [
	{
		name: IS_SIGNING_OUT_COOKIE_NAME,
		value: 'true',
	},
	{
		name: IS_SIGNING_OUT_REDIRECTING_COOKIE_NAME,
		value: 'true',
	},
];

export const createAuthFlowProofCookiesSetOptions = (
	setCookieOptions: CookieStorage.SetCookieOptions,
	origin: string,
) => ({
	domain: setCookieOptions?.domain,
	path: '/',
	httpOnly: true,
	secure: isSSLOrigin(origin),
	sameSite: 'lax' as const,
	maxAge: AUTH_FLOW_PROOF_MAX_AGE,
});

export const createAuthFlowProofCookiesRemoveOptions = (
	setCookieOptions: CookieStorage.SetCookieOptions,
) => ({
	domain: setCookieOptions?.domain,
	path: '/',
	maxAge: REMOVE_COOKIE_MAX_AGE,
});

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/authNTokens.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

import { OAuthConfig } from 'aws-amplify/adapter-core/internals';

import { OAUTH_GRANT_TYPE } from '../constant';
import { OAuthTokenExchangeResult, OAuthTokenRevocationResult } from '../types';

import {
	createUrlSearchParamsForTokenExchange,
	createUrlSearchParamsForTokenRevocation,
} from './createUrlSearchParams';
import {
	createRevokeEndpoint,
	createTokenEndpoint,
} from './cognitoHostedUIEndpoints';

export const exchangeAuthNTokens = async ({
	redirectUri,
	userPoolClientId,
	oAuthConfig,
	code,
	codeVerifier,
}: {
	redirectUri: string;
	userPoolClientId: string;
	oAuthConfig: OAuthConfig;
	code: string;
	codeVerifier: string;
}): Promise<OAuthTokenExchangeResult> => {
	const searchParams = createUrlSearchParamsForTokenExchange({
		client_id: userPoolClientId,
		code,
		redirect_uri: redirectUri,
		code_verifier: codeVerifier,
		grant_type: OAUTH_GRANT_TYPE,
	});

	const oAuthTokenEndpoint = createTokenEndpoint(oAuthConfig.domain);
	const tokenExchangeResponse = await fetch(oAuthTokenEndpoint, {
		method: 'POST',
		headers: {
			'Content-Type': 'application/x-www-form-urlencoded',
			'Cache-Control': 'no-cache',
		},
		body: searchParams.toString(),
	});

	// Exchanging an authorization code grant with PKCE for tokens with
	// `grant_type=authorization_code` produces a stable shape of payload.
	// Details see https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html
	// Possible errors: invalid_request|invalid_client|invalid_grant|unauthorized_client|unsupported_grant_type
	// Should not happen unless configuration is wrong;
	return (await tokenExchangeResponse.json()) as OAuthTokenExchangeResult;
};

export const revokeAuthNTokens = async ({
	userPoolClientId,
	refreshToken,
	endpointDomain,
}: {
	userPoolClientId: string;
	refreshToken: string;
	endpointDomain: string;
}): Promise<OAuthTokenRevocationResult> => {
	const searchParams = createUrlSearchParamsForTokenRevocation({
		client_id: userPoolClientId,
		token: refreshToken,
	});
	const oAuthTokenRevocationEndpoint = createRevokeEndpoint(endpointDomain);
	const response = await fetch(oAuthTokenRevocationEndpoint, {
		method: 'POST',
		headers: {
			'Content-Type': 'application/x-www-form-urlencoded',
			'Cache-Control': 'no-cache',
		},
		body: searchParams.toString(),
	});
	const contentLength = parseInt(
		response.headers.get('Content-Length') ?? '0',
		10,
	);

	return contentLength === 0
		? {}
		: ((await response.json()) as OAuthTokenRevocationResult);
};

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/cognitoHostedUIEndpoints.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

export const createAuthorizeEndpoint = (
	domain: string,
	urlSearchParams: URLSearchParams,
): string =>
	new URL(
		`https://${domain}/oauth2/authorize?${urlSearchParams.toString()}`,
	).toString();

export const createTokenEndpoint = (domain: string): string =>
	new URL(`https://${domain}/oauth2/token`).toString();

export const createRevokeEndpoint = (domain: string) =>
	new URL(`https://${domain}/oauth2/revoke`).toString();

export const createSignUpEndpoint = (
	domain: string,
	urlSearchParams: URLSearchParams,
): string =>
	new URL(`https://${domain}/signup?${urlSearchParams.toString()}`).toString();

export const createLogoutEndpoint = (
	domain: string,
	urlSearchParams: URLSearchParams,
): string =>
	new URL(`https://${domain}/logout?${urlSearchParams.toString()}`).toString();

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/createAuthFlowProofs.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

import { urlSafeEncode } from 'aws-amplify/adapter-core/internals';
import { generateCodeVerifier, generateState } from 'aws-amplify/adapter-core';

export const createAuthFlowProofs = ({
	customState,
}: {
	customState?: string;
}): {
	codeVerifier: ReturnType<typeof generateCodeVerifier>;
	state: string;
} => {
	const codeVerifier = generateCodeVerifier(128);
	const randomState = generateState();
	const state = customState
		? `${randomState}-${urlSafeEncode(customState)}`
		: randomState;

	return { codeVerifier, state };
};

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/createErrorSearchParamsString.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

export const createErrorSearchParamsString = ({
	error,
	errorDescription,
}: {
	error: string | null;
	errorDescription: string | null;
}): string => {
	const errorParams = new URLSearchParams();

	if (error) {
		errorParams.set('error', error);
	}

	if (errorDescription) {
		errorParams.set('error_description', errorDescription);
	}

	return errorParams.toString();
};

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/createRedirectionIntermediary.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

export const createRedirectionIntermediary = ({
	redirectTo: redirectOnSignInComplete,
}: {
	redirectTo: string;
}) => createHTML(redirectOnSignInComplete);

// This HTML does the following:
// 1. redirect to `redirectTarget` using JavaScript on page load
// 2. redirect to `redirectTarget` relying on the meta tag if JavaScript is disabled
// 3. display a link to `redirectTarget` if the redirect does not happen
const createHTML = (redirectTarget: string) => `
<!DOCTYPE html>
	<html>
	<head>
			<title>Redirecting...</title>
			<meta http-equiv="refresh" content="0; URL='${redirectTarget}'" />
			<script>window.location.replace("${redirectTarget}")</script>
	</head>
	<body>
			<p>If you are not redirected automatically, follow this <a href="${redirectTarget}">link to the new page</a>.</p>
	</body>
</html>`;

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/createUrlSearchParams.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

import { OAuthConfig } from 'aws-amplify/adapter-core/internals';
import { generateCodeVerifier } from 'aws-amplify/adapter-core';

import { resolveIdentityProviderFromUrl } from './resolveIdentityProviderFromUrl';
import { resolveRedirectSignInUrl } from './resolveRedirectUrl';
import { getSearchParamValueFromUrl } from './getSearchParamValueFromUrl';

export const createUrlSearchParamsForSignInSignUp = ({
	url,
	oAuthConfig,
	userPoolClientId,
	state,
	origin,
	codeVerifier,
}: {
	url: string;
	oAuthConfig: OAuthConfig;
	userPoolClientId: string;
	state: string;
	origin: string;
	codeVerifier: ReturnType<typeof generateCodeVerifier>;
}): URLSearchParams => {
	const resolvedProvider = resolveIdentityProviderFromUrl(url);
	const lang = getSearchParamValueFromUrl(url, 'lang');

	const redirectUrlSearchParams = new URLSearchParams({
		redirect_uri: resolveRedirectSignInUrl(origin, oAuthConfig),
		response_type: oAuthConfig.responseType,
		client_id: userPoolClientId,
		scope: oAuthConfig.scopes.join(' '),
		state,
		code_challenge: codeVerifier.toCodeChallenge(),
		code_challenge_method: codeVerifier.method,
	});

	if (resolvedProvider) {
		redirectUrlSearchParams.append('identity_provider', resolvedProvider);
	}

	if (lang) {
		redirectUrlSearchParams.append('lang', lang);
	}

	return redirectUrlSearchParams;
};

export const createUrlSearchParamsForTokenExchange = (input: {
	code: string;
	client_id: string;
	redirect_uri: string;
	code_verifier: string;
	grant_type: string;
}): URLSearchParams => new URLSearchParams(input);

export const createUrlSearchParamsForTokenRevocation = (input: {
	token: string;
	client_id: string;
}): URLSearchParams => new URLSearchParams(input);

```

### Core Architecture Module: `packages/adapter-nextjs/src/auth/utils/getAccessTokenUsername.ts`
```
// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
// SPDX-License-Identifier: Apache-2.0

import { decodeJWT } from 'aws-amplify/adapter-core/internals';

export const getAccessTokenUsername = (accessToken: string): string =>
	decodeJWT(accessToken).payload.username as string;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15026** (2026-11-26): **GraphQL subscriptions: after a retry that follows a connection ack timeout, the state stays ConnectedPendingDisconnect**
  *Symptoms*: ### Before opening, please confirm:  - [x] I have searched for duplicate or closed issues.  ### Category  GraphQL API (subscriptions)  ### Describe the bug  When the `connection_ack` of the real-time WebSocket does not come within `CONNECTION_INIT_TIMEOUT` (15 s), `_initiateHandshake` records `CONNECTION_CHANGE.CONNECTION_FAILED`. In `ConnectionStateMonitor`, that change sets `intendedConnectionState: 'disconnected'`.  `jitteredExponentialRetry` then calls `_establishConnection` again. The retry does not record `OPENING_CONNECTION`, which happens only once, in `_startSubscriptionWithAWSAppSyncRealTime`. When the retry socket gets its ack and the subscription starts, `CONNECTION_ESTABLISHED` sets `connectionState: 'connected'`, but the intended state stays `disconnected`.  So the Hub reports `ConnectedPendingDisconnect` for a subscription that works, and it never reports `Connected`. An app that waits for `Connected` (to refetch data after a reconnect, for example) never sees it.  Observed states: `Disconnected -> Connecting -> Disconnected -> ConnectedPendingDisconnect`  ### Expected behavior  After the retry socket is connected and the subscription starts, the state is `Connected`.  ### Reproduction steps  Run the script below with Node.js 24 (`node repro.ts`, aws-amplify 6.22.2). It uses a fake `WebSocket` and the real timers, and runs about 21 s. The first socket never gets an ack. The retry socket gets `connection_ack` and `start_ack`.  Output:  ``` states: Disconnected -

- **Issue #15025** (2026-11-30): **GraphQL subscriptions: a socket whose connection ack timed out is never closed, and its later close stops the keep-alive check of the new socket**
  *Symptoms*: ### Before opening, please confirm:  - [x] I have searched for duplicate or closed issues.  ### Category  GraphQL API (subscriptions)  ### Describe the bug  When the `connection_ack` of a real-time WebSocket does not arrive within `CONNECTION_INIT_TIMEOUT` (15 s), `_initiateHandshake` rejects and `_establishRetryableConnection` opens a new socket. Nothing closes the first socket, and it keeps its handshake handlers. The two handlers act on the provider, not on their own socket:  1. The first socket stays open for as long as the server or the network keeps it. 2. When the first socket closes later, its `onclose` calls `this._closeSocket()`. This clears `keepAliveHeartbeatIntervalId`, which now belongs to the new, working socket. It also records `CLOSED`, so the Hub reports `Disconnected` while the new socket still delivers data. 3. After that, the keep-alive check does not run for the new socket. If the new socket goes silent (a half-open connection), the provider never detects it, and the subscriptions hang with no error.  A late `connection_ack` on the first socket has a similar effect: `_registerWebsocketHandlers` starts a second interval and loses the id of the first one.  This is likely on a slow mobile network: the ack is late, and the close event of the old socket comes minutes later, when the TCP connection times out.  ### Expected behavior  The socket whose handshake timed out is closed, and its handlers have no effect on the socket that replaced it. The keep-alive ch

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

### Incident Patch 1: `25ceae18` (2026-11-30)
**Commit Message**: fix(api-graphql): close a real-time socket whose connection ack timed out (#15027)

* fix(api-graphql): close a real-time socket whose connection ack timed out

When the connection_ack does not come within CONNECTION_INIT_TIMEOUT,
the handshake rejects and the retry opens a new socket, but the first
socket stays open with its handlers. Its later close calls _closeSocket
on the provider, which clears the keep-alive interval of the new socket
and records CLOSED. Detach the handlers of the timed-out socket and
close it before the retry.

Fixes #15025

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(api-graphql): detach only the handshake's own handlers, and clean up on every rejection

The ack timeout no longer nulls handlers that close() put on the socket, so
close() during a pending handshake still resolves. A retryable connection_error
now abandons the socket too, and the ack timer is cleared when the handshake
settles, so a late timer cannot record a failure while the retry socket is
healthy. The tests now open a new socket for each attempt and check the
behaviour on the retry socket.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(api-graphql): clear the ack 

**File**: `.changeset/api-graphql-close-socket-on-ack-timeout.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'@aws-amplify/api-graphql': patch
+---
+
+fix(api-graphql): when a real-time handshake fails (an ack timeout or a connection_error), clear its ack timer and detach and close its socket, so a late event of that socket does not stop the keep-alive check of the retry socket
```

**File**: `packages/api-graphql/__tests__/AWSAppSyncRealTimeProvider.test.ts` (modified, +190/-0)
```diff
@@ -11,6 +11,7 @@ import {
 	replaceConstant,
 } from '../__tests__/helpers';
 import { ConnectionState as CS } from '../src/types/PubSub';
+import { CONNECTION_CHANGE } from '../src/utils/ConnectionStateMonitor';
 
 import { AWSAppSyncRealTimeProvider } from '../src/Providers/AWSAppSyncRealTimeProvider';
 import { isCustomDomain } from '../src/Providers/AWSWebSocketProvider/appsyncUrl';
@@ -1283,6 +1284,195 @@ describe('AWSAppSyncRealTimeProvider', () => {
 					});
 				});
 
+				describe('a handshake that fails before the retry', () => {
+					// Each call opens a new fake socket, so the test can tell socket A from socket B
+					const newSocketEachCall = () => {
+						let calls = 0;
+						jest
+							.spyOn(provider as any, '_getNewWebSocket')
+							.mockImplementation(() => {
+								if (calls++ > 0) {
+									fakeWebSocketInterface.resetWebsocket();
+								}
+								fakeWebSocketInterface.newWebSocket();
+
+								return fakeWebSocketInterface.webSocket as WebSocket;
+							});
+					};
+
+					const nextSocket = async (previous: WebSocket) => {
+						while (fakeWebSocketInterface.webSocket === previous) {
+							await delay(10);
+						}
+						await fakeWebSocketInterface.readyForUse;
+
+						return fakeWebSocketInterface.webSocket;
+					};
+
+					const openSocket = async () => {
+						await fakeWebSocketInterface.triggerOpen();
+						fakeWebSocketInterface.webSocket.readyState = WebSocket.OPEN;
+					};
+
+					const ack = () =>
+						new MessageEvent(MESSAGE_TYPES.GQL_CONNECTION_ACK, {
+							data: JSON.stringify({
+								type: MESSAGE_TYPES.GQL_CONNECTION_ACK,
+								payload: { connectionTimeoutMs: 100_000 },
+							}),
+						});
+
+					// Socket B acks and starts the subscription, then the test sends a late
+					// close and a late ack on socket A through the handlers that A has now
+					const connectBThenTouchA = async (socketA: WebSocket) => {
+						const socketB = await nextSocket(socketA);
+						await openSocket();
+						expect((provider as any).awsRealTimeSocket).toBe(socketB);
+
+						await fakeWebSocketInterface.handShakeMessage();
+						await fakeWebSocketInterface.startAckMessage();
+						// The test waits for the keep-alive of socket B, not for a hub state: after an
+						// ack timeout, the state of a retry that connects is ConnectedPendingDisconnect
+						while (!(provider as any).keepAliveHeartbeatIntervalId) {
+							await delay(5);
+						}
+
+						const keepAliveId = (provider as any).keepAliveHeartbeatIntervalId;
+						expect(keepAliveId).toBeDefined();
+						const states =
+							fakeWebSocketInterface.observedConnectionStates.length;
+						const registerSpy = jest.spyOn(
+							provider as any,
+							'_registerWebsocketHandlers',
+						);
+
+						socketA.onclose?.(new CloseEvent('close', {}));
+						socketA.onmessage?.(ack());
+						await delay(40);
+
+						expect((provider as any).keepAliveHeartbeatIntervalId).toBe(
+							keepAliveId,
+						);
+						expect(registerSpy).not.toHaveBeenCalled();
+						expect(fakeWebSocketInterface.observedConnectionStates.length).toBe(
+							states,
+						);
+						registerSpy.mockRestore();
+					};
+
+					test('a late close or ack of a socket whose ack timed out does not reach the retry socket', async () => {
+						newSocketEachCall();
+
+						await replaceConstant('CONNECTION_INIT_TIMEOUT', 20, async () => {
+							await replaceConstant('MAX_DELAY_MS', 5000, async () => {
+								const observer = provider.subscribe({
+									appSyncGraphqlEndpoint: 'ws://localhost:8080',
+								});
+								observer.subscribe({ error: () => {} });
+
+								await fakeWebSocketInterface.readyForUse;
+								const socketA = fakeWebSocketInterface.webSocket;
+								const closeA = jest.spyOn(socketA, 'close');
+								await openSocket();
+
+								// Wait past the ack timeout of socket A
+								await delay(40);
+
+								expect(closeA).toHaveBeenCalledTimes(1);
+								expect(closeA).toHaveBeenCalledWith(3001);
+								expect((provider as any).awsRealTimeSocket).toBeUndefined();
+
+								await connectBThenTouchA(socketA);
+							});
+						});
+					});
+
+					test('a late close of a socket that got a retryable connection_error does not reach the retry socket, and its ack timer does not fire', async () => {
+						newSocketEachCall();
+
+						// The ack timeout is longer than the retry delay, as in production, so the
+						// retry socket connects before the ack timer of the first socket is due
+						await replaceConstant('CONNECTION_INIT_TIMEOUT', 1000, async () => {
+							await replaceConstant('MAX_DELAY_MS', 5000, async () => {
+								const observer = provider.subscribe({
+									appSyncGraphqlEndpoint: 'ws://localhost:8080',
+								});
+								observer.subscribe({ error: () => {} });
+
+								await fakeWebSocketInterface.readyForUse;
+								const socketA = fakeWebSocketInterface.webSocket;
+								await openSocket();
+								const recordSpy = jest.spyOn(
+	
```

**File**: `packages/api-graphql/src/Providers/AWSWebSocketProvider/index.ts` (modified, +51/-23)
```diff
@@ -1043,19 +1043,58 @@ export abstract class AWSWebSocketProvider {
 				return;
 			}
 
-			let ackOk = false;
+			const socket = this.awsRealTimeSocket;
+			// The ack timer of this handshake starts before the handlers, so each way the
+			// handshake settles can clear it. Then a late timer cannot record a failure
+			// while the next socket is healthy.
+			const ackTimeoutId = setTimeout(() => {
+				abandonSocket();
+				this.connectionStateMonitor.record(CONNECTION_CHANGE.CONNECTION_FAILED);
+				reject(
+					new Error(
+						`Connection timeout: ack from AWSAppSyncRealTime was not received after ${CONNECTION_INIT_TIMEOUT} ms`,
+					),
+				);
+			}, CONNECTION_INIT_TIMEOUT);
 
-			this.awsRealTimeSocket.onerror = error => {
+			const onError = (error: Event) => {
 				this.logger.debug(`WebSocket error ${JSON.stringify(error)}`);
 			};
 
-			this.awsRealTimeSocket.onclose = event => {
+			const onClose = (event: CloseEvent) => {
 				this.logger.debug(`WebSocket closed ${event.reason}`);
+				clearTimeout(ackTimeoutId);
 				this._closeSocket();
 				reject(new Error(JSON.stringify(event)));
 			};
 
-			this.awsRealTimeSocket.onmessage = (message: MessageEvent) => {
+			// Abandon this socket before a retry opens a new one. Its handlers act on the
+			// provider, so a late close or ack of this socket must not reach the new one.
+			// Only the handlers of this handshake are removed: close() can replace them
+			// with its own, and those must still run.
+			const abandonSocket = () => {
+				if (socket.onmessage === onMessage) {
+					socket.onmessage = null;
+				}
+				if (socket.onerror === onError) {
+					socket.onerror = null;
+				}
+				if (socket.onclose === onClose) {
+					socket.onclose = null;
+				}
+				if (socket.readyState === WebSocket.OPEN) {
+					try {
+						socket.close(3001);
+					} catch (err) {
+						this.logger.debug(err);
+					}
+				}
+				if (this.awsRealTimeSocket === socket) {
+					this.awsRealTimeSocket = undefined;
+				}
+			};
+
+			const onMessage = (message: MessageEvent) => {
 				if (typeof message.data !== 'string') {
 					return;
 				}
@@ -1070,7 +1109,7 @@ export abstract class AWSWebSocketProvider {
 				const connectionTimeoutMs = this._extractConnectionTimeout(data);
 
 				if (type === MESSAGE_TYPES.GQL_CONNECTION_ACK) {
-					ackOk = true;
+					clearTimeout(ackTimeoutId);
 					this._registerWebsocketHandlers(connectionTimeoutMs);
 					resolve('Connected to AWS AppSyncRealTime');
 
@@ -1079,34 +1118,23 @@ export abstract class AWSWebSocketProvider {
 
 				if (type === MESSAGE_TYPES.GQL_CONNECTION_ERROR) {
 					const { errorType, errorCode } = this._extractErrorCodeAndType(data);
+					clearTimeout(ackTimeoutId);
+					abandonSocket();
 
 					// TODO(Eslint): refactor to reject an Error object instead of a plain object
 					// eslint-disable-next-line prefer-promise-reject-errors
 					reject({ errorType, errorCode });
 				}
 			};
 
+			socket.onerror = onError;
+			socket.onclose = onClose;
+			socket.onmessage = onMessage;
+
 			const gqlInit = {
 				type: MESSAGE_TYPES.GQL_CONNECTION_INIT,
 			};
-			this.awsRealTimeSocket.send(JSON.stringify(gqlInit));
-
-			const checkAckOk = (targetAckOk: boolean) => {
-				if (!targetAckOk) {
-					this.connectionStateMonitor.record(
-						CONNECTION_CHANGE.CONNECTION_FAILED,
-					);
-					reject(
-						new Error(
-							`Connection timeout: ack from AWSAppSyncRealTime was not received after ${CONNECTION_INIT_TIMEOUT} ms`,
-						),
-					);
-				}
-			};
-
-			setTimeout(() => {
-				checkAckOk(ackOk);
-			}, CONNECTION_INIT_TIMEOUT);
+			socket.send(JSON.stringify(gqlInit));
 		});
 	}
 
```

#### Recent Merged Pull Requests:
- **PR #15035** (2026-12-01): chore(deps): remediate open Dependabot alerts (minimatch) (@bobbor)
- **PR #15029** (2026-11-26): fix(api-graphql): record connecting state on each connection retry (@osama-rizk)
- **PR #15028** (2026-11-27): fix(adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in (@osama-rizk)
- **PR #15027** (2026-11-30): fix(api-graphql): close a real-time socket whose connection ack timed out (@mark1russell7)
- **PR #15024** (2026-11-26): chore(deps): remediate open Dependabot alerts (next, fast-xml-parser) (@osama-rizk)
- **PR #15020** (closed): chore(deps-dev): bump next from 16.4.1 to 16.4.5 (@dependabot[bot])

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

## X. api-graphql): close a real-time socket whose connection ack timed out

**RULE**:
When implementing operations in `.changeset/api-graphql-close-socket-on-ack-timeout.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aws-amplify/amplify-js. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `25ceae18`: api-graphql): close a real-time socket whose connection ack timed out. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/api-graphql-close-socket-on-ack-timeout.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
'@aws-amplify/api-graphql': patch
---

fix(api-graphql): when a real-time handshake fails (an ack timeout or a connection_error), clear its ack timer and detach and close its socket, so a late event of that socket does not stop the keep-alive check of the retry socket
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `25ceae18` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
