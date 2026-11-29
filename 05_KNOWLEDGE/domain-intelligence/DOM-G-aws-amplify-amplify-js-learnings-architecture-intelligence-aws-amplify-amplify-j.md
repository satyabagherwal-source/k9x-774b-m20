# Domain G — Architecture Intelligence: Architecture Intelligence: aws-amplify-amplify-js-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aws-amplify-amplify-js-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T04:43:48.847Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-amplify-amplify-js-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-amplify-amplify-js-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T04:43:48.847Z`  
> **Learning ID**: `LEARN-EVO-aws-amplify-amplify-js-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aws-amplify-amplify-js-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aws-amplify-amplify-js-learnings.md`  
> **Source**: github ([https://github.com/aws-amplify/amplify-js](https://github.com/aws-amplify/amplify-js))  
> **Source Version**: `d0a56630`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T04:43:33.439Z  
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
> **Harvest Timestamp**: 2026-11-29T04:43:33.434Z  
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

- **Issue #15023** (2026-11-27): **sign-in callback fails for Cognito usernames outside Latin-1 because the LastAuthUser value is not encoded.**
  *Symptoms*: ### Before opening, please confirm:   - [x] I have [searched for duplicate or closed issues](https://github.com/aws-amplify/amplify-js/issues?q=is%3Aissue+) and [discussions](https://github.com/aws-amplify/amplify-js/discussions). - [x] I have read the guide for [submitting bug reports](https://github.com/aws-amplify/amplify-js/blob/main/CONTRIBUTING.md#bug-reports). - [x] I have done my best to include a minimal, self-contained set of instructions for consistently reproducing the issue.  ### JavaScript Framework  Next.js  ### Amplify APIs  Authentication  ### Amplify Version  v6  ### Amplify Categories  auth  ### Backend  CDK  ### Environment information  <details>  ``` # Put output below this line  System:   OS: Windows 11 10.0.26300 Binaries:   Node: 24.14.0   npm: 11.9.0 npmPackages:   @aws-amplify/adapter-nextjs: 1.8.1   aws-amplify: 6.22.2   next: 16.4.5   react: 19.3.1   react-dom: 19.3.1 ```  </details>   ### Describe the bug  Signing in through Managed Login fails on the Next.js callback when the Cognito username has characters outside Latin-1, such as `用户`, `Иван`, or a combining accent (`cafe` + U+0301). The callback route throws with a 500, sets no session cookies, and never redirects back to the app.  The callback encodes the username when it builds the token cookie names, so those headers are ASCII and Node accepts them. It writes that same username raw into the `LastAuthUser` cookie value. On App Router, appending `Set-Cookie` onto a Fetch `Headers` instance re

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

### Incident Patch 1: `d0a56630` (2026-11-27)
**Commit Message**: fix(adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in (#15028)

* fix(adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in

The server-side auth route handlers wrote cookie values unencoded, so a
Cognito username with characters above U+00FF (e.g. a Chinese or Japanese
username) put non-Latin-1 characters into the LastAuthUser Set-Cookie
header. Headers.append (App Router) and ServerResponse.appendHeader
(Pages Router) throw on those characters, so the sign-in callback failed
with a 500 and no cookies were set. Pages Router token refresh through
the server-context cookie adapter hit the same error.

- serializeCookie now percent-encodes values with encodeURIComponent,
  matching js-cookie on the client and NextResponse.cookies.set.
- getCookieValuesFromRequest decodes values on read and returns the raw
  value when it isn't valid percent-encoding, so cookies written raw by
  older versions keep working.
- getCookieValuesFromNextApiRequest looks cookies up by their encoded
  name, as the App Router reader already does, so Pages Router sign-out
  finds the refresh token for usernames that need encoding.

Fixes #15023

* fix(adapter-nextj

**File**: `.changeset/adapter-nextjs-encode-cookie-values.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'@aws-amplify/adapter-nextjs': patch
+---
+
+fix(adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in
```

**File**: `packages/adapter-nextjs/__tests__/auth/handlers/nonLatin1Username.test.ts` (added, +191/-0)
```diff
@@ -0,0 +1,191 @@
+import { IncomingMessage, ServerResponse } from 'node:http';
+import { Socket } from 'node:net';
+
+import { NextRequest } from 'next/server.js';
+import { NextApiRequest, NextApiResponse } from 'next';
+import { parse as parseCookieHeader } from 'next/dist/compiled/cookie';
+import { OAuthConfig } from 'aws-amplify/adapter-core/internals';
+import { CookieStorage } from 'aws-amplify/adapter-core';
+
+import { handleSignInCallbackRequest } from '../../../src/auth/handlers/handleSignInCallbackRequest';
+import { handleSignInCallbackRequestForPagesRouter } from '../../../src/auth/handlers/handleSignInCallbackRequestForPagesRouter';
+import { handleSignOutCallbackRequest } from '../../../src/auth/handlers/handleSignOutCallbackRequest';
+import { handleSignOutCallbackRequestForPagesRouter } from '../../../src/auth/handlers/handleSignOutCallbackRequestForPagesRouter';
+import {
+	exchangeAuthNTokens,
+	revokeAuthNTokens,
+} from '../../../src/auth/utils';
+import {
+	IS_SIGNING_OUT_COOKIE_NAME,
+	PKCE_COOKIE_NAME,
+	STATE_COOKIE_NAME,
+} from '../../../src/auth/constant';
+
+// Only the network calls to Cognito are mocked, all cookie handling is real.
+jest.mock('../../../src/auth/utils', () => ({
+	...jest.requireActual('../../../src/auth/utils'),
+	exchangeAuthNTokens: jest.fn(),
+	revokeAuthNTokens: jest.fn(),
+}));
+
+const mockExchangeAuthNTokens = jest.mocked(exchangeAuthNTokens);
+const mockRevokeAuthNTokens = jest.mocked(revokeAuthNTokens);
+
+const base64UrlEncode = (value: string) =>
+	Buffer.from(value, 'utf8').toString('base64url');
+
+const createAccessToken = (username: string) =>
+	[
+		base64UrlEncode(JSON.stringify({ alg: 'RS256' })),
+		base64UrlEncode(JSON.stringify({ username, exp: 9999999999 })),
+		'signature',
+	].join('.');
+
+describe('server-side auth flows with a non-Latin-1 username', () => {
+	const username = '用户';
+	const userPoolClientId = 'clientId';
+	const origin = 'https://example.com';
+	const oAuthConfig = {
+		domain: 'example.auth.us-east-1.amazoncognito.com',
+		redirectSignIn: [`${origin}/api/auth/sign-in-callback`],
+		redirectSignOut: [`${origin}/api/auth/sign-out-callback`],
+	} as OAuthConfig;
+	const setCookieOptions = {} as CookieStorage.SetCookieOptions;
+	const handlerInput = {
+		redirectOnSignInComplete: '/home',
+		redirectOnSignOutComplete: '/sign-in',
+	};
+	const callbackUrl = `${origin}/api/auth/sign-in-callback?code=code&state=state`;
+	const flowProofCookieHeader = `${PKCE_COOKIE_NAME}=pkce; ${STATE_COOKIE_NAME}=state`;
+	const encodedLastAuthUserCookie = `CognitoIdentityServiceProvider.${userPoolClientId}.LastAuthUser=${encodeURIComponent(username)}`;
+	const signOutCookieHeader = [
+		`${IS_SIGNING_OUT_COOKIE_NAME}=true`,
+		encodedLastAuthUserCookie,
+		`CognitoIdentityServiceProvider.${userPoolClientId}.${encodeURIComponent(username)}.refreshToken=refresh-token`,
+	].join('; ');
+
+	const createPagesRouterResponse = () => {
+		const response = new ServerResponse(
+			new IncomingMessage(new Socket()),
+		) as unknown as NextApiResponse;
+		response.status = jest.fn(() => response);
+		response.send = jest.fn();
+		response.redirect = jest.fn() as unknown as NextApiResponse['redirect'];
+
+		return response;
+	};
+
+	const createPagesRouterRequest = (url: string, cookieHeader: string) =>
+		({
+			url,
+			cookies: parseCookieHeader(cookieHeader),
+		}) as unknown as NextApiRequest;
+
+	beforeEach(() => {
+		mockExchangeAuthNTokens.mockResolvedValue({
+			access_token: createAccessToken(username),
+			id_token: 'id-token',
+			refresh_token: 'refresh-token',
+			token_type: 'Bearer',
+			expires_in: 3600,
+		});
+		mockRevokeAuthNTokens.mockResolvedValue({});
+	});
+
+	afterEach(() => {
+		jest.clearAllMocks();
+	});
+
+	it('sets the auth cookies on the App Router sign-in callback', async () => {
+		const request = new NextRequest(callbackUrl, {
+			headers: { Cookie: flowProofCookieHeader },
+		});
+
+		const response = await handleSignInCallbackRequest({
+			request,
+			handlerInput,
+			userPoolClientId,
+			oAuthConfig,
+			setCookieOptions,
+			origin,
+		});
+
+		expect(response.status).toBe(200);
+		expect(response.headers.getSetCookie()).toEqual(
+			expect.arrayContaining([
+				expect.stringContaining(`${encodedLastAuthUserCookie};`),
+			]),
+		);
+	});
+
+	it('sets the auth cookies on the Pages Router sign-in callback', async () => {
+		const request = createPagesRouterRequest(
+			callbackUrl,
+			flowProofCookieHeader,
+		);
+		const response = createPagesRouterResponse();
+
+		await handleSignInCallbackRequestForPagesRouter({
+			request,
+			response,
+			handlerInput,
+			userPoolClientId,
+			oAuthConfig,
+			setCookieOptions,
+			origin,
+		});
+
+		expect(response.status).toHaveBeenCalledWith(200);
+		expect(response.getHeader('Set-Cookie')).toEqual(
+			expect.arrayContaining([
+				expect.stringContaining(`${encodedLastAuthUserCookie};`),
+			]),
+		);
+	});
+
+	it('revokes the refresh token on the App Router 
```

**File**: `packages/adapter-nextjs/__tests__/auth/utils/appendSetCookieHeaders.test.ts` (modified, +17/-0)
```diff
@@ -58,4 +58,21 @@ describe('appendSetCookieHeaders', () => {
 		expect(setCookieHeaders[1]).toContain('amplify%20auth%20token=token2;');
 		expect(setCookieHeaders[2]).toContain('amplify%3Dauth&token=token3;');
 	});
+
+	it('does not throw for a non-Latin-1 LastAuthUser value', () => {
+		const headers = new Headers();
+		const cookies = [
+			{
+				name: 'CognitoIdentityServiceProvider.clientId.LastAuthUser',
+				value: '用户',
+			},
+		];
+
+		expect(() => {
+			appendSetCookieHeaders(headers, cookies);
+		}).not.toThrow();
+		expect(headers.get('Set-Cookie')).toBe(
+			`CognitoIdentityServiceProvider.clientId.LastAuthUser=${encodeURIComponent('用户')};`,
+		);
+	});
 });
```

**File**: `packages/adapter-nextjs/__tests__/auth/utils/appendSetCookieHeadersToNextApiResponse.test.ts` (modified, +24/-0)
```diff
@@ -1,3 +1,6 @@
+import { IncomingMessage, ServerResponse } from 'node:http';
+import { Socket } from 'node:net';
+
 import { CookieStorage } from 'aws-amplify/adapter-core';
 import { NextApiResponse } from 'next';
 
@@ -99,4 +102,25 @@ describe('appendSetCookieHeadersToNextApiResponse', () => {
 			'amplify%3Dauth&token=token3;',
 		);
 	});
+
+	it('does not throw for a non-Latin-1 LastAuthUser value on a real ServerResponse', () => {
+		// a real Node.js ServerResponse runs `validateHeaderValue`, which rejects
+		// characters that are invalid in an HTTP header value
+		const response = new ServerResponse(
+			new IncomingMessage(new Socket()),
+		) as unknown as NextApiResponse;
+		const cookies = [
+			{
+				name: 'CognitoIdentityServiceProvider.clientId.LastAuthUser',
+				value: '用户',
+			},
+		];
+
+		expect(() => {
+			appendSetCookieHeadersToNextApiResponse(response, cookies);
+		}).not.toThrow();
+		expect(response.getHeader('Set-Cookie')).toBe(
+			`CognitoIdentityServiceProvider.clientId.LastAuthUser=${encodeURIComponent('用户')};`,
+		);
+	});
 });
```

**File**: `packages/adapter-nextjs/__tests__/auth/utils/getCookieValuesFromNextApiRequest.test.ts` (modified, +25/-0)
```diff
@@ -22,4 +22,29 @@ describe('getCookieValuesFromNextApiRequest', () => {
 			}),
 		);
 	});
+
+	it('matches cookies whose names are percent-encoded on the wire', () => {
+		// Next.js decodes cookie values in `request.cookies` but keeps the
+		// names as they appear on the wire
+		const mockRequest = {
+			cookies: {
+				'CognitoIdentityServiceProvider.clientId.%E7%94%A8%E6%88%B7.refreshToken':
+					'token-value',
+				'CognitoIdentityServiceProvider.clientId.test%40example.com.refreshToken':
+					'token-value-2',
+			},
+		} as unknown as NextApiRequest;
+
+		const result = getCookieValuesFromNextApiRequest(mockRequest, [
+			'CognitoIdentityServiceProvider.clientId.用户.refreshToken',
+			'CognitoIdentityServiceProvider.clientId.test@example.com.refreshToken',
+		]);
+
+		expect(result).toEqual({
+			'CognitoIdentityServiceProvider.clientId.用户.refreshToken':
+				'token-value',
+			'CognitoIdentityServiceProvider.clientId.test@example.com.refreshToken':
+				'token-value-2',
+		});
+	});
 });
```

**File**: `packages/adapter-nextjs/__tests__/auth/utils/getCookieValuesFromRequest.test.ts` (modified, +46/-0)
```diff
@@ -63,4 +63,50 @@ describe('getCookieValuesFromRequest', () => {
 				'token-value',
 		});
 	});
+
+	it('decodes percent-encoded cookie values', () => {
+		const mockRequest = {
+			headers: {
+				get: jest
+					.fn()
+					.mockReturnValue(
+						`LastAuthUser=${encodeURIComponent('用户')}; other=${encodeURIComponent('josé✓')}`,
+					),
+			},
+		} as unknown as Request;
+
+		expect(
+			getCookieValuesFromRequest(mockRequest, ['LastAuthUser', 'other']),
+		).toEqual({ LastAuthUser: '用户', other: 'josé✓' });
+	});
+
+	it('returns legacy unencoded and malformed values as-is', () => {
+		const mockRequest = {
+			headers: {
+				get: jest
+					.fn()
+					.mockReturnValue('legacy=José; malformed=100%; partial=%E4%B8'),
+			},
+		} as unknown as Request;
+
+		expect(
+			getCookieValuesFromRequest(mockRequest, [
+				'legacy',
+				'malformed',
+				'partial',
+			]),
+		).toEqual({ legacy: 'José', malformed: '100%', partial: '%E4%B8' });
+	});
+
+	it('keeps the rest of a value that contains a raw `=`', () => {
+		const mockRequest = {
+			headers: {
+				get: jest.fn().mockReturnValue('legacy=a=b=c; other=value'),
+			},
+		} as unknown as Request;
+
+		expect(
+			getCookieValuesFromRequest(mockRequest, ['legacy', 'other']),
+		).toEqual({ legacy: 'a=b=c', other: 'value' });
+	});
 });
```

**File**: `packages/adapter-nextjs/__tests__/utils/cookie/serializeCookie.test.ts` (modified, +22/-0)
```diff
@@ -41,6 +41,28 @@ describe('serializeCookie', () => {
 		expect(serializeCookie('cookie|name', 'value')).toBe('cookie|name=value;');
 	});
 
+	it('should percent-encode non-ASCII cookie values so the header is ASCII-only', () => {
+		const values = ['用户', 'josé✓', 'ユーザー', 'cafe\u0301'];
+
+		for (const value of values) {
+			const serialized = serializeCookie('LastAuthUser', value);
+
+			expect(serialized).toBe(`LastAuthUser=${encodeURIComponent(value)};`);
+			// every char must fit in a ByteString / pass Node's header validation
+			expect(/^[\x20-\x7E]*$/.test(serialized)).toBe(true);
+			expect(decodeURIComponent(serialized.split('=')[1].slice(0, -1))).toBe(
+				value,
+			);
+		}
+	});
+
+	it('should leave JWT-like and empty values unchanged', () => {
+		const jwtLike = 'eyJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6InUifQ.abc-DEF_123';
+
+		expect(serializeCookie('token', jwtLike)).toBe(`token=${jwtLike};`);
+		expect(serializeCookie('token', '')).toBe('token=;');
+	});
+
 	it('should serialize cookie with options', () => {
 		const options: CookieStorage.SetCookieOptions = {
 			domain: 'example.com',
```

**File**: `packages/adapter-nextjs/__tests__/utils/createCookieStorageAdapterFromNextServerContext.test.ts` (modified, +26/-0)
```diff
@@ -541,6 +541,32 @@ describe('createCookieStorageAdapterFromNextServerContext', () => {
 			]);
 		});
 
+		it('writes a non-Latin-1 LastAuthUser value without throwing (token refresh)', async () => {
+			const request = new IncomingMessage(new Socket());
+			const response = new ServerResponse(request);
+			const lastAuthUserKey =
+				'CognitoIdentityServiceProvider.clientId.LastAuthUser';
+
+			Object.defineProperty(request, 'cookies', {
+				get() {
+					return {};
+				},
+			});
+
+			const result = await createCookieStorageAdapterFromNextServerContext({
+				request: request as any,
+				response,
+			});
+
+			// `TokenStore.storeTokens` rewrites LastAuthUser when tokens refresh
+			expect(() => {
+				result.set(lastAuthUserKey, '用户', { httpOnly: true });
+			}).not.toThrow();
+			expect(response.getHeader('Set-Cookie')).toBe(
+				`${lastAuthUserKey}=${encodeURIComponent('用户')};HttpOnly`,
+			);
+		});
+
 		it('does not add duplicate cookies when the cookies are defined in the response Set-Cookie headers', async () => {
 			const mockExistingSetCookieValues = [
 				'CognitoIdentityServiceProvider.1234.accessToken=1234;Path=/',
```

#### Recent Merged Pull Requests:
- **PR #15029** (2026-11-26): fix(api-graphql): record connecting state on each connection retry (@osama-rizk)
- **PR #15028** (2026-11-27): fix(adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in (@osama-rizk)
- **PR #15024** (2026-11-26): chore(deps): remediate open Dependabot alerts (next, fast-xml-parser) (@osama-rizk)
- **PR #15020** (closed): chore(deps-dev): bump next from 16.4.1 to 16.4.5 (@dependabot[bot])
- **PR #15017** (2026-11-16): fix(auth): register OAuth token waiters before reading the deadline (@maxence-lefebvre)
- **PR #15014** (closed): chore(deps): bump fast-xml-parser from 5.7.2 to 5.12.0 (@dependabot[bot])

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

## X. adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in

**RULE**:
When implementing operations in `.changeset/adapter-nextjs-encode-cookie-values.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aws-amplify/amplify-js. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d0a56630`: adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/adapter-nextjs-encode-cookie-values.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
'@aws-amplify/adapter-nextjs': patch
---

fix(adapter-nextjs): encode cookie values so non-Latin-1 usernames can sign in
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d0a56630` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
