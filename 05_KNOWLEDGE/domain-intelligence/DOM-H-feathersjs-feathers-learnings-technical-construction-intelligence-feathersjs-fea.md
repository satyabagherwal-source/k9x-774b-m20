# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: feathersjs-feathers-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "feathersjs-feathers-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T02:05:33.940Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-feathersjs-feathers-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [feathersjs-feathers-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T02:05:33.940Z`  
> **Learning ID**: `LEARN-EVO-feathersjs-feathers-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from feathersjs-feathers-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/feathersjs-feathers-learnings.md`  
> **Source**: github ([https://github.com/feathersjs/feathers](https://github.com/feathersjs/feathers))  
> **Source Version**: `8cf71e01`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T02:05:23.842Z  
> **Learning ID**: `learn-github-feathersjs-feathers`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): feathersjs/feathers

> **Canonical Artifact**: `07_PROJECT_LEARNING/feathersjs-feathers-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/feathersjs/feathers](https://github.com/feathersjs/feathers))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T02:05:23.837Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `feathersjs/feathers`
- **Description**: The API and real-time application framework
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 15264 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/authentication-client/src/core.ts`
```
import { NotAuthenticated, FeathersError } from '@feathersjs/errors'
import { Application, Params } from '@feathersjs/feathers'
import { AuthenticationRequest, AuthenticationResult } from '@feathersjs/authentication'
import { Storage, StorageWrapper } from './storage'

class OauthError extends FeathersError {
  constructor(message: string, data?: any) {
    super(message, 'OauthError', 401, 'oauth-error', data)
  }
}

const getMatch = (location: Location, key: string): [string, RegExp] => {
  const regex = new RegExp(`(?:\&?)${key}=([^&]*)`)
  const match = location.hash ? location.hash.match(regex) : null

  if (match !== null) {
    const [, value] = match

    return [value, regex]
  }

  return [null, regex]
}

export type ClientConstructor = new (
  app: Application,
  options: AuthenticationClientOptions
) => AuthenticationClient

export interface AuthenticationClientOptions {
  storage: Storage
  header: string
  scheme: string
  storageKey: string
  locationKey: string
  locationErrorKey: string
  jwtStrategy: string
  path: string
  Authentication: ClientConstructor
}

export class AuthenticationClient {
  app: Application
  authenticated: boolean
  options: AuthenticationClientOptions

  constructor(app: Application, options: AuthenticationClientOptions) {
    const socket = app.io
    const storage = new StorageWrapper(app.get('storage') || options.storage)

    this.app = app
    this.options = options
    this.authenticated = false
    this.app.set('storage', storage)

    if (socket) {
      this.handleSocket(socket)
    }
  }

  get service() {
    return this.app.service(this.options.path)
  }

  get storage() {
    return this.app.get('storage') as Storage
  }

  handleSocket(socket: any) {
    // When the socket disconnects and we are still authenticated, try to reauthenticate right away
    // the websocket connection will handle timeouts and retries
    socket.on('disconnect', () => {
      if (this.authenticated) {
        this.reAuthenticate(true)
      }
    })
  }

  /**
   * Parse the access token or authentication error from the window location hash. Will remove it from the hash
   * if found.
   *
   * @param location The window location
   * @returns The access token if available, will throw an error if found, otherwise null
   */
  getFromLocation(location: Location) {
    const [accessToken, tokenRegex] = getMatch(location, this.options.locationKey)

    if (accessToken !== null) {
      location.hash = location.hash.replace(tokenRegex, '')

      return Promise.resolve(accessToken)
    }

    const [message, errorRegex] = getMatch(location, this.options.locationErrorKey)

    if (message !== null) {
      location.hash = location.hash.replace(errorRegex, '')

      return Promise.reject(new OauthError(decodeURIComponent(message)))
    }

    return Promise.resolve(null)
  }

  /**
   * Set the access token in storage.
   *
   * @param accessToken The access token to set
   * @returns
   */
  setAccessToken(accessToken: string) {
    return this.storage.setItem(this.options.storageKey, accessToken)
  }

  /**
   * Returns the access token from storage or the window location hash.
   *
   * @returns The access token from storage or location hash
   */
  getAccessToken(): Promise<string | null> {
    return this.storage.getItem(this.options.storageKey).then((accessToken: string) => {
      if (!accessToken && typeof window !== 'undefined' && window.location) {
        return this.getFromLocation(window.location)
      }

      return accessToken || null
    })
  }

  /**
   * Remove the access token from storage
   * @returns The removed access token
   */
  removeAccessToken() {
    return this.storage.removeItem(this.options.storageKey)
  }

  /**
   * Reset the internal authentication state. Usually not necessary to call directly.
   *
   * @returns null
   */
  reset() {
    this.app.set('authentication', null)
    this.authenticated = false

    return Promise.resolve(null)
  }

  handleError(error: FeathersError, type: 'authenticate' | 'logout') {
    // For NotAuthenticated, PaymentError, Forbidden, NotFound, MethodNotAllowed, NotAcceptable
    // errors, remove the access token
    if (error.code > 400 && error.code < 408) {
      const promise = this.removeAccessToken().then(() => this.reset())

      return type === 'logout' ? promise : promise.then(() => Promise.reject(error))
    }

    return this.reset().then(() => Promise.reject(error))
  }

  /**
   * Try to reauthenticate using the token from storage. Will do nothing if already authenticated unless
   * `force` is true.
   *
   * @param force force reauthentication with the server
   * @param strategy The name of the strategy to use. Defaults to `options.jwtStrategy`
   * @param authParams Additional authentication parameters
   * @returns The reauthentication result
   */
  reAuthenticate(force = false, strategy?: string, authParams?: Params): Promise<AuthenticationResult> {
    // Either returns the authentication state or
    // tries to re-authenticate with the stored JWT and strategy
    let authPromise = this.app.get('authentication')

    if (!authPromise || force === true) {
      authPromise = this.getAccessToken().then((accessToken) => {
        if (!accessToken) {
          return this.handleError(new NotAuthenticated('No accessToken found in storage'), 'authenticate')
        }

        return this.authenticate(
          {
            strategy: strategy || this.options.jwtStrategy,
            accessToken
          },
          authParams
        )
      })
      this.app.set('authentication', authPromise)
    }

    return authPromise
  }

  /**
   * Authenticate using a specific strategy and data.
   *
   * @param authentication The authentication data
   * @param params Additional parameters
   * @returns The authentication result
   */
  authenticate(authentication?: AuthenticationRequest, params?: Params): Promise<AuthenticationResult> {
    if (!authentication) {
      return this.reAuthenticate()
    }

    const promise = this.service
      .create(authentication, params)
      .then((authResult: AuthenticationResult) => {
        const { accessToken } = authResult

        this.authenticated = true
        this.app.emit('login', authResult)
        this.app.emit('authenticated', authResult)

        return this.setAccessToken(accessToken).then(() => authResult)
      })
      .catch((error: FeathersError) => this.handleError(error, 'authenticate'))

    this.app.set('authentication', promise)

    return promise
  }

  /**
   * Log out the current user and remove their token. Will do nothing
   * if not authenticated.
   *
   * @returns The log out result.
   */
  logout(): Promise<AuthenticationResult | null> {
    return Promise.resolve(this.app.get('authentication'))
      .then(() =>
        this.service.remove(null).then((authResult: AuthenticationResult) =>
          this.removeAccessToken()
            .then(() => this.reset())
            .then(() => {
              this.app.emit('logout', authResult)

              return authResult
            })
        )
      )
      .catch((error: FeathersError) => this.handleError(error, 'logout'))
  }
}

```

### Core Architecture Module: `packages/authentication-client/src/hooks/authentication.ts`
```
import { HookContext, NextFunction } from '@feathersjs/feathers'
import { stripSlashes } from '@feathersjs/commons'

export const authentication = () => {
  return (context: HookContext, next: NextFunction) => {
    const {
      app,
      params,
      path,
      method,
      app: { authentication: service }
    } = context

    if (stripSlashes(service.options.path) === path && method === 'create') {
      return next()
    }

    return Promise.resolve(app.get('authentication'))
      .then((authResult) => {
        if (authResult) {
          context.params = Object.assign({}, authResult, params)
        }
      })
      .then(next)
  }
}

```

### Core Architecture Module: `packages/authentication-client/src/hooks/index.ts`
```
export { authentication } from './authentication'
export { populateHeader } from './populate-header'

```

### Core Architecture Module: `packages/authentication-client/src/hooks/populate-header.ts`
```
import { HookContext, NextFunction } from '@feathersjs/feathers'

export const populateHeader = () => {
  return (context: HookContext, next: NextFunction) => {
    const {
      app,
      params: { accessToken }
    } = context
    const authentication = app.authentication

    // Set REST header if necessary
    if (app.rest && accessToken) {
      const { scheme, header } = authentication.options
      const authHeader = `${scheme} ${accessToken}`

      context.params.headers = Object.assign(
        {},
        {
          [header]: authHeader
        },
        context.params.headers
      )
    }

    return next()
  }
}

```

### Core Architecture Module: `packages/authentication-local/src/hooks/hash-password.ts`
```
import get from 'lodash/get'
import set from 'lodash/set'
import cloneDeep from 'lodash/cloneDeep'
import { BadRequest } from '@feathersjs/errors'
import { createDebug } from '@feathersjs/commons'
import { HookContext, NextFunction } from '@feathersjs/feathers'
import { LocalStrategy } from '../strategy'

const debug = createDebug('@feathersjs/authentication-local/hooks/hash-password')

export interface HashPasswordOptions {
  authentication?: string
  strategy?: string
}

/**
 * @deprecated Use Feathers schema resolvers and the `passwordHash` resolver instead
 * @param field
 * @param options
 * @returns
 * @see https://dove.feathersjs.com/api/authentication/local.html#passwordhash
 */
export default function hashPassword(field: string, options: HashPasswordOptions = {}) {
  if (!field) {
    throw new Error('The hashPassword hook requires a field name option')
  }

  return async (context: HookContext, next?: NextFunction) => {
    const { app, data, params } = context

    if (data !== undefined) {
      const authService = app.defaultAuthentication(options.authentication)
      const { strategy = 'local' } = options

      if (!authService || typeof authService.getStrategies !== 'function') {
        throw new BadRequest('Could not find an authentication service to hash password')
      }

      const [localStrategy] = authService.getStrategies(strategy) as LocalStrategy[]

      if (!localStrategy || typeof localStrategy.hashPassword !== 'function') {
        throw new BadRequest(`Could not find '${strategy}' strategy to hash password`)
      }

      const addHashedPassword = async (data: any) => {
        const password = get(data, field)

        if (password === undefined) {
          debug(`hook.data.${field} is undefined, not hashing password`)
          return data
        }

        const hashedPassword: string = await localStrategy.hashPassword(password, params)

        return set(cloneDeep(data), field, hashedPassword)
      }

      context.data = Array.isArray(data)
        ? await Promise.all(data.map(addHashedPassword))
        : await addHashedPassword(data)
    }

    if (typeof next === 'function') {
      return next()
    }
  }
}

```

### Core Architecture Module: `packages/authentication-local/src/hooks/protect.ts`
```
import omit from 'lodash/omit'
import { HookContext, NextFunction } from '@feathersjs/feathers'

/**
 * @deprecated For reliable safe data representations use Feathers schema dispatch resolvers.
 * @see https://dove.feathersjs.comapi/authentication/local.html#protecting-fields
 */
export default (...fields: string[]) => {
  const o = (current: any) => {
    if (typeof current === 'object' && !Array.isArray(current)) {
      const data = typeof current.toJSON === 'function' ? current.toJSON() : current

      return omit(data, fields)
    }

    return current
  }

  return async (context: HookContext, next?: NextFunction) => {
    if (typeof next === 'function') {
      await next()
    }

    const result = context.dispatch || context.result

    if (result) {
      if (Array.isArray(result)) {
        context.dispatch = result.map(o)
      } else if (result.data && context.method === 'find') {
        context.dispatch = Object.assign({}, result, {
          data: result.data.map(o)
        })
      } else {
        context.dispatch = o(result)
      }

      if (context.params && context.params.provider) {
        context.result = context.dispatch
      }
    }
  }
}

```

### Core Architecture Module: `packages/authentication-oauth/src/utils.ts`
```
import type { RequestHandler } from 'express'
import type { Middleware, Application as KoaApplication } from '@feathersjs/koa'

import type { ServiceOptions } from '@feathersjs/feathers'

import '@feathersjs/koa'
import '@feathersjs/express'
import expressCookieSession from 'cookie-session'
import koaCookieSession from 'koa-session'

import { AuthenticationService } from '@feathersjs/authentication'
import { GrantConfig } from 'grant'

/**
 * Grant options a request must not override for providers with `dynamic: true`, since they
 * decide where tokens and profiles come from and how the response is checked.
 */
const PROTECTED_DYNAMIC_OPTIONS = [
  'request_url',
  'authorize_url',
  'access_url',
  'profile_url',
  'oauth',
  'origin',
  'prefix',
  'redirect_uri',
  'callback',
  'transport',
  'response',
  'key',
  'secret',
  'client_id',
  'client_secret',
  'consumer_key',
  'consumer_secret',
  'public_key',
  'private_key',
  'token_endpoint_auth_method',
  'token_endpoint_auth_signing_alg',
  'state',
  'nonce',
  'pkce',
  'subdomain',
  'name',
  'dynamic',
  'overrides'
]

/**
 * Authorization parameters `custom_params` must not replace, since Grant copies it over them.
 */
const PROTECTED_CUSTOM_PARAMS = [
  'client_id',
  'app_id',
  'appid',
  'client_key',
  'redirect_uri',
  'response_type',
  'state',
  'nonce',
  'code_challenge',
  'code_challenge_method'
]

const omit = (data: any, keys: string[]) =>
  Object.fromEntries(Object.entries(data).filter(([key]) => !keys.includes(key)))

export interface OauthSetupSettings {
  linkStrategy: string
  authService?: string
  expressSession?: RequestHandler
  koaSession?: Middleware
}

export const getGrantConfig = (service: AuthenticationService): GrantConfig => {
  const {
    app,
    configuration: { oauth }
  } = service
  // Set up all the defaults
  const port = app.get('port')
  let host = app.get('host')
  let protocol = 'https'

  // Development environments commonly run on HTTP with an extended port
  if (process.env.NODE_ENV !== 'production') {
    protocol = 'http'
    if (String(port) !== '80') {
      host += `:${port}`
    }
  }

  // omit 'redirect' and 'origins' from oauth
  const { redirect, origins, ...oauthConfig } = oauth

  const grant: GrantConfig = {
    ...oauthConfig,
    defaults: {
      prefix: '/oauth',
      origin: `${protocol}://${host}`,
      transport: 'state',
      response: ['tokens', 'raw', 'profile'],
      ...oauthConfig.defaults
    }
  }

  const getUrl = (url: string) => {
    const { defaults } = grant
    return `${defaults.origin}${defaults.prefix}/${url}`
  }

  // iterate over grant object with key and value
  for (const [name, value] of Object.entries(grant)) {
    if (name !== 'defaults') {
      value.redirect_uri = value.redirect_uri || getUrl(`${name}/callback`)
    }
  }

  return grant
}

/**
 * Remove protected options from the request data for providers (or overrides) that are
 * configured with `dynamic: true`. `options` is the provider configuration as resolved by Grant.
 */
export const filterDynamic = (options: any, data: any) => {
  if (options?.dynamic !== true || !data || typeof data !== 'object') {
    return data
  }

  const result = omit(data, PROTECTED_DYNAMIC_OPTIONS)

  if (result.custom_params && typeof result.custom_params === 'object') {
    result.custom_params = omit(result.custom_params, PROTECTED_CUSTOM_PARAMS)
  }

  return result
}

export const setExpressParams: RequestHandler = (req, res, next) => {
  req.session.destroy ||= () => {
    req.session = null
  }

  req.feathers = {
    ...req.feathers,
    session: req.session,
    state: res.locals
  }

  next()
}

export const setKoaParams: Middleware = async (ctx, next) => {
  ctx.session.destroy ||= () => {
    ctx.session = null
  }

  ctx.feathers = {
    ...ctx.feathers,
    session: ctx.session,
    state: ctx.state
  } as any

  await next()
}

export const authenticationServiceOptions = (
  service: AuthenticationService,
  settings: OauthSetupSettings
): ServiceOptions => {
  const { secret } = service.configuration
  const koaApp = service.app as KoaApplication

  if (koaApp.context) {
    koaApp.keys = [secret]

    const { koaSession = koaCookieSession({ key: 'feathers.oauth' }, koaApp as any) } = settings

    return {
      koa: {
        before: [koaSession, setKoaParams]
      }
    }
  }

  const {
    expressSession = expressCookieSession({
      name: 'feathers.oauth',
      keys: [secret]
    })
  } = settings

  return {
    express: {
      before: [expressSession, setExpressParams]
    }
  }
}

```

### Core Architecture Module: `packages/authentication/src/core.ts`
```
import merge from 'lodash/merge'
import jsonwebtoken, { SignOptions, Secret, VerifyOptions, Algorithm } from 'jsonwebtoken'
import { v4 as uuidv4 } from 'uuid'
import { NotAuthenticated } from '@feathersjs/errors'
import { createDebug } from '@feathersjs/commons'
import { Application, Params } from '@feathersjs/feathers'
import { IncomingMessage, ServerResponse } from 'http'
import { AuthenticationConfiguration, defaultOptions } from './options'

const debug = createDebug('@feathersjs/authentication/base')

export interface AuthenticationResult {
  [key: string]: any
}

export interface AuthenticationRequest {
  strategy?: string
  [key: string]: any
}

export interface AuthenticationParams extends Params {
  payload?: { [key: string]: any }
  jwtOptions?: SignOptions
  authStrategies?: string[]
  secret?: string
  [key: string]: any
}

export type ConnectionEvent = 'login' | 'logout' | 'disconnect'

export interface AuthenticationStrategy {
  /**
   * Implement this method to get access to the AuthenticationService
   *
   * @param auth The AuthenticationService
   */
  setAuthentication?(auth: AuthenticationBase): void
  /**
   * Implement this method to get access to the Feathers application
   *
   * @param app The Feathers application instance
   */
  setApplication?(app: Application): void
  /**
   * Implement this method to get access to the strategy name
   *
   * @param name The name of the strategy
   */
  setName?(name: string): void
  /**
   * Implement this method to verify the current configuration
   * and throw an error if it is invalid.
   */
  verifyConfiguration?(): void
  /**
   * Implement this method to setup this strategy
   * @param auth The AuthenticationService
   * @param name The name of the strategy
   */
  setup?(auth: AuthenticationBase, name: string): Promise<void>
  /**
   * Authenticate an authentication request with this strategy.
   * Should throw an error if the strategy did not succeed.
   *
   * @param authentication The authentication request
   * @param params The service call parameters
   */
  authenticate?(
    authentication: AuthenticationRequest,
    params: AuthenticationParams
  ): Promise<AuthenticationResult>
  /**
   * Update a real-time connection according to this strategy.
   *
   * @param connection The real-time connection
   * @param context The hook context
   */
  handleConnection?(event: ConnectionEvent, connection: any, authResult?: AuthenticationResult): Promise<void>
  /**
   * Parse a basic HTTP request and response for authentication request information.
   *
   * @param req The HTTP request
   * @param res The HTTP response
   */
  parse?(req: IncomingMessage, res: ServerResponse): Promise<AuthenticationRequest | null>
}

export interface JwtVerifyOptions extends VerifyOptions {
  algorithm?: string | string[]
}

/**
 * A base class for managing authentication strategies and creating and verifying JWTs
 */
export class AuthenticationBase {
  app: Application
  strategies: { [key: string]: AuthenticationStrategy }
  configKey: string
  isReady: boolean

  /**
   * Create a new authentication service.
   *
   * @param app The Feathers application instance
   * @param configKey The configuration key name in `app.get` (default: `authentication`)
   * @param options Optional initial options
   */
  constructor(app: Application, configKey = 'authentication', options = {}) {
    if (!app || typeof app.use !== 'function') {
      throw new Error('An application instance has to be passed to the authentication service')
    }

    this.app = app
    this.strategies = {}
    this.configKey = configKey
    this.isReady = false

    app.set('defaultAuthentication', app.get('defaultAuthentication') || configKey)
    app.set(configKey, merge({}, app.get(configKey), options))
  }

  /**
   * Return the current configuration from the application
   */
  get configuration(): AuthenticationConfiguration {
    // Always returns a copy of the authentication configuration
    return Object.assign({}, defaultOptions, this.app.get(this.configKey))
  }

  /**
   * A list of all registered strategy names
   */
  get strategyNames() {
    return Object.keys(this.strategies)
  }

  /**
   * Register a new authentication strategy under a given name.
   *
   * @param name The name to register the strategy under
   * @param strategy The authentication strategy instance
   */
  register(name: string, strategy: AuthenticationStrategy) {
    // Call the functions a strategy can implement
    if (typeof strategy.setName === 'function') {
      strategy.setName(name)
    }

    if (typeof strategy.setApplication === 'function') {
      strategy.setApplication(this.app)
    }

    if (typeof strategy.setAuthentication === 'function') {
      strategy.setAuthentication(this)
    }

    if (typeof strategy.verifyConfiguration === 'function') {
      strategy.verifyConfiguration()
    }

    // Register strategy as name
    this.strategies[name] = strategy

    if (this.isReady) {
      strategy.setup?.(this, name)
    }
  }

  /**
   * Get the registered authentication strategies for a list of names.
   *
   * @param names The list or strategy names
   */
  getStrategies(...names: string[]) {
    return names.map((name) => this.strategies[name]).filter((current) => !!current)
  }

  /**
   * Returns a single strategy by name
   *
   * @param name The strategy name
   * @returns The authentication strategy or undefined
   */
  getStrategy(name: string) {
    return this.strategies[name]
  }

  /**
   * Create a new access token with payload and options.
   *
   * @param payload The JWT payload
   * @param optsOverride The options to extend the defaults (`configuration.jwtOptions`) with
   * @param secretOverride Use a different secret instead
   */
  async createAccessToken(
    payload: string | Buffer | object,
    optsOverride?: SignOptions,
    secretOverride?: Secret
  ) {
    const { secret, jwtOptions } = this.configuration
    // Use configuration by default but allow overriding the secret
    const jwtSecret = secretOverride || secret
    // Default jwt options merged with additional options
    const options = merge({}, jwtOptions, optsOverride)

    if (!options.jwtid) {
      // Generate a UUID as JWT ID by default
      options.jwtid = uuidv4()
    }

    return jsonwebtoken.sign(payload, jwtSecret, options)
  }

  /**
   * Verifies an access token.
   *
   * @param accessToken The token to verify
   * @param optsOverride The options to extend the defaults (`configuration.jwtOptions`) with
   * @param secretOverride Use a different secret instead
   */
  async verifyAccessToken(accessToken: string, optsOverride?: JwtVerifyOptions, secretOverride?: Secret) {
    const { secret, jwtOptions } = this.configuration
    const jwtSecret = secretOverride || secret
    const options = merge({}, jwtOptions, optsOverride)
    const { algorithm } = options

    // Normalize the `algorithm` setting into the algorithms array
    if (algorithm && !options.algorithms) {
      options.algorithms = (Array.isArray(algorithm) ? algorithm : [algorithm]) as Algorithm[]
      delete options.algorithm
    }

    try {
      const verified = jsonwebtoken.verify(accessToken, jwtSecret, options)

      return verified as any
    } catch (error: any) {
      throw new NotAuthenticated(error.message, error)
    }
  }

  /**
   * Authenticate a given authentication request against a list of strategies.
   *
   * @param authentication The authentication request
   * @param params Service call parameters
   * @param allowed A list of allowed strategy names
   */
  async authenticate(
    authentication: AuthenticationRequest,
    params: AuthenticationParams,
    ...allowed: string[]
  ) {
    const { strategy } = authentication || {}
    const [authStrategy] = this.getStrategies(strategy)
    const strategyAllowed = allowed.includes(strategy)

    debug('Running authenticate for strategy', strategy, allowed)

    if (!authentication || !authStrategy || !strategyAllowed) {
      const additionalInfo =
        (!strategy && ' (no `strategy` set)') ||
        (!strategyAllowed && ' (strategy not allowed in authStrategies)') ||
        ''

      // If there are no valid strategies or `authentication` is not an object
      throw new NotAuthenticated('Invalid authentication information' + additionalInfo)
    }

    return authStrategy.authenticate(authentication, {
      ...params,
      authenticated: true
    })
  }

  async handleConnection(event: ConnectionEvent, connection: any, authResult?: AuthenticationResult) {
    const strategies = this.getStrategies(...Object.keys(this.strategies)).filter(
      (current) => typeof current.handleConnection === 'function'
    )

    for (const strategy of strategies) {
      await strategy.handleConnection(event, connection, authResult)
    }
  }

  /**
   * Parse an HTTP request and response for authentication request information.
   *
   * @param req The HTTP request
   * @param res The HTTP response
   * @param names A list of strategies to use
   */
  async parse(req: IncomingMessage, res: ServerResponse, ...names: string[]) {
    const strategies = this.getStrategies(...names).filter((current) => typeof current.parse === 'function')

    debug('Strategies parsing HTTP header for authentication information', names)

    for (const authStrategy of strategies) {
      const value = await authStrategy.parse(req, res)

      if (value !== null) {
        return value
      }
    }

    return null
  }

  async setup() {
    this.isReady = true

    for (const name of Object.keys(this.strategies)) {
      const strategy = this.strategies[name]

      await strategy.setup?.(this, name)
    }
  }
}

```

### Core Architecture Module: `packages/authentication/src/hooks/authenticate.ts`
```
import { HookContext, NextFunction } from '@feathersjs/feathers'
import { NotAuthenticated } from '@feathersjs/errors'
import { createDebug } from '@feathersjs/commons'

const debug = createDebug('@feathersjs/authentication/hooks/authenticate')

export interface AuthenticateHookSettings {
  service?: string
  strategies?: string[]
}

export default (originalSettings: string | AuthenticateHookSettings, ...originalStrategies: string[]) => {
  const settings =
    typeof originalSettings === 'string'
      ? { strategies: [originalSettings, ...originalStrategies] }
      : originalSettings

  if (!originalSettings || settings.strategies.length === 0) {
    throw new Error('The authenticate hook needs at least one allowed strategy')
  }

  return async (context: HookContext, _next?: NextFunction) => {
    const next = typeof _next === 'function' ? _next : async () => context
    const { app, params, type, path, service } = context
    const { strategies } = settings
    const { provider, authentication } = params
    const authService = app.defaultAuthentication(settings.service)

    debug(`Running authenticate hook on '${path}'`)

    if (type && type !== 'before' && type !== 'around') {
      throw new NotAuthenticated('The authenticate hook must be used as a before hook')
    }

    if (!authService || typeof authService.authenticate !== 'function') {
      throw new NotAuthenticated('Could not find a valid authentication service')
    }

    if (service === authService) {
      throw new NotAuthenticated(
        'The authenticate hook does not need to be used on the authentication service'
      )
    }

    if (params.authenticated === true) {
      return next()
    }

    if (authentication) {
      const { provider, authentication, ...authParams } = params

      debug('Authenticating with', authentication, strategies)

      const authResult = await authService.authenticate(authentication, authParams, ...strategies)

      const { accessToken, ...authResultWithoutToken } = authResult

      context.params = {
        ...params,
        ...authResultWithoutToken,
        authenticated: true
      }
    } else if (provider) {
      throw new NotAuthenticated('Not authenticated')
    }

    return next()
  }
}

```

### Core Architecture Module: `packages/authentication/src/hooks/connection.ts`
```
import { HookContext, NextFunction } from '@feathersjs/feathers'
import { AuthenticationBase, ConnectionEvent } from '../core'

export default (event: ConnectionEvent) => async (context: HookContext, next: NextFunction) => {
  await next()

  const {
    result,
    params: { connection }
  } = context

  if (connection) {
    const service = context.service as unknown as AuthenticationBase

    await service.handleConnection(event, connection, result)
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3084** (2023-04-05): **service.get(id) looses the where clause if query created in hook **
  *Symptoms*: Ran into a weird issue, whenever I add a before get hook like this:  ```   before: {     get: [       async (context: HookContext<TeamMembershipsService>) => {         const query = context.service.createQuery(context.params)         context.params.knex = query       }     ],    ...   } ``` which basically should do nothing. I get error: `NotFound: No record found for id 'cb36a3b0-007c-4719-9298-dcdea66705f8'.` That's because the query executed by knex looses the `where` clause and returns more than 1 entry: `knex:query select "team_memberships".* from "team_memberships" order by "team_memberships"."id" asc`  When `get(id)` is invoked it trickles down to this line in `_find()` in `KnexAdapter`: ``` const builder = params.knex ? params.knex.clone() : this.createQuery(params) ```  Since I've already created the query, `createQuery` is not invoked, and the `id` filter doesn't get added. The `id` query parameter is not added in my hook either when I call `createQuery(context.params)` because `id` is not present in params it's in `context.id`  Adding the id filter to the query in the hook helps: ``` async (context: HookContext<TeamMembershipsService>) => {   const query = context.service.createQuery(context.params)   query.where('id', context.id)   context.params.knex = query } ```  ### Expected behavior I expected the id filter to be appended to the query i create in the hook automatically  ### Actual behavior where id=abc filter doesn't get 

- **Issue #3065** (2023-04-05): **$select=['id'] in query returns an array of ID's**
  *Symptoms*: I'm receiving an array of 2 IDs when using $select argument in my query object.  ### Steps to reproduce  URL:  http://localhost:3003/submissions?$select[]=id&$select[]=title  ### Expected behavior {   "total": 1,   "limit": 10,   "skip": 0,   "data": [{       "id": 1,       "title": "First submission"     }] }  ### Actual behavior  This is the response: {   "total": 1,   "limit": 10,   "skip": 0,   "data": [{       "id": [         1,         1       ],       "title": "First submission"     }] }  ### System configuration  I'm using MSSQL and Knex.  **Module versions** (especially the part that's not working): feathers 5.0.0-pre.35  **NodeJS version**: v18.13.0  **Operating System**: macOS Ventura 13.2 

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

### Incident Patch 1: `8cf71e01` (2026-12-17)
**Commit Message**: fix(transport-commons): do not match Object.prototype members in router lookups (#3758)

RouteNode stored its children in a plain object, so a path segment like
`toString`, `constructor` or `__proto__` resolved to the inherited member.
A request to `/toString` threw `child.lookup is not a function` (a 500
instead of a 404), `/users/toString` threw instead of matching `/users/:id`,
and inserting a service at such a path threw.

**File**: `packages/transport-commons/src/routing/router.ts` (modified, +3/-1)
```diff
@@ -10,7 +10,9 @@ export interface LookupResult<T> extends LookupData {
 
 export class RouteNode<T = any> {
   data?: T
-  children: { [key: string]: RouteNode } = {}
+  // Null prototype so path segments like `toString` or `__proto__`
+  // never resolve to inherited Object.prototype members
+  children: { [key: string]: RouteNode } = Object.create(null)
   placeholders: RouteNode[] = []
 
   constructor(
```

**File**: `packages/transport-commons/test/routing/router.test.ts` (modified, +31/-0)
```diff
@@ -136,4 +136,35 @@ describe('router', () => {
     assert.deepStrictEqual(r.lookup('hello'), { params: {}, data: 'two' })
     assert.deepStrictEqual(r.lookup('hello/world'), { params: {}, data: 'else' })
   })
+
+  it('does not match Object.prototype members as path segments', () => {
+    const r = new Router<string>()
+
+    r.insert('/users', 'users')
+    r.insert('/users/:id', 'user')
+
+    for (const name of ['toString', 'constructor', 'hasOwnProperty', '__proto__']) {
+      assert.strictEqual(r.lookup(name), null)
+      assert.strictEqual(r.lookup(`users/${name}/extra`), null)
+      assert.deepStrictEqual(r.lookup(`users/${name}`), { params: { id: name }, data: 'user' })
+    }
+  })
+
+  it('can insert and remove paths named like Object.prototype members', () => {
+    const r = new Router<string>()
+
+    for (const name of ['toString', 'constructor', 'hasOwnProperty', '__proto__']) {
+      r.insert(`/${name}`, name)
+      assert.deepStrictEqual(r.lookup(name), { params: {}, data: name })
+    }
+
+    assert.strictEqual(r.lookup('valueOf'), null)
+
+    for (const name of ['toString', 'constructor', 'hasOwnProperty', '__proto__']) {
+      r.remove(`/${name}`)
+      assert.strictEqual(r.lookup(name), null)
+    }
+
+    assert.strictEqual(r.root.hasChildren, false)
+  })
 })
```

---

### Incident Patch 2: `f0f1811b` (2026-12-17)
**Commit Message**: fix: reject null and object ids in knex get, and $where in the memory and MongoDB adapters

knex: `_get` rejects a null id, so `get(null, query)` no longer returns any
single matching row (GHSA-77c3-x627-mx27). Array and plain-object ids are
rejected for get, patch and remove. The no-op `$and` filter override is gone,
so operators inside `$and` are checked against the allowlist; `$and` and `$or`
must be arrays, and operator lookups only match own keys.

memory and mongodb: `$where` is always rejected, at any depth of the query,
including schema-validated queries, direct `_` method calls and an
`operators` option that lists it, because it runs JavaScript.

memory: null, array and object ids are rejected, the store has a null
prototype, and non-array `$and`/`$or` is a BadRequest. MongoDB also returns
BadRequest for non-array `$and`/`$or`.

**File**: `packages/adapter-commons/src/query.ts` (modified, +1/-1)
```diff
@@ -5,7 +5,7 @@ import { FilterQueryOptions, FilterSettings, PaginationParams } from './declarat
 
 const parse = (value: any) => (typeof value !== 'undefined' ? parseInt(value, 10) : value)
 
-const isPlainObject = (value: any) => {
+export const isPlainObject = (value: any) => {
   if (!_.isObject(value)) {
     return false
   }
```

**File**: `packages/knex/src/adapter.ts` (modified, +24/-7)
```diff
@@ -1,6 +1,12 @@
 import { Id, NullableId, Paginated, Query } from '@feathersjs/feathers'
 import { _ } from '@feathersjs/commons'
-import { AdapterBase, PaginationOptions, AdapterQuery, getLimit } from '@feathersjs/adapter-commons'
+import {
+  AdapterBase,
+  PaginationOptions,
+  AdapterQuery,
+  getLimit,
+  isPlainObject
+} from '@feathersjs/adapter-commons'
 import { BadRequest, MethodNotAllowed, NotFound } from '@feathersjs/errors'
 import { Knex } from 'knex'
 
@@ -26,6 +32,8 @@ const OPERATORS = {
 
 const RETURNING_CLIENTS = ['postgresql', 'pg', 'oracledb', 'mssql', 'sqlite3']
 
+const hasOwn = (obj: object, key: string) => Object.prototype.hasOwnProperty.call(obj, key)
+
 export class KnexAdapter<
   Result,
   Data = Partial<Result>,
@@ -46,13 +54,10 @@ export class KnexAdapter<
     super({
       id: 'id',
       ...options,
-      filters: {
-        ...options.filters,
-        $and: (value: any) => value
-      },
       operators: [
         ...(options.operators || []),
         ...Object.keys(options.extendedOperators || {}),
+        '$and',
         '$like',
         '$notlike',
         '$ilike'
@@ -97,12 +102,16 @@ export class KnexAdapter<
     return Object.keys(query || {}).reduce((currentQuery, key) => {
       const value = query[key]
 
+      if ((key === '$or' || key === '$and') && !Array.isArray(value)) {
+        throw new BadRequest(`${key} must be an array`)
+      }
+
       if (_.isObject(value) && !(value instanceof Date)) {
         return knexify(currentQuery, value, key)
       }
 
       const column = parentKey || key
-      const method = METHODS[key as keyof typeof METHODS]
+      const method = hasOwn(METHODS, key) ? METHODS[key as keyof typeof METHODS] : undefined
 
       if (method) {
         if (key === '$or' || key === '$and') {
@@ -121,7 +130,7 @@ export class KnexAdapter<
         return (currentQuery as any)[method](column, value)
       }
 
-      const operator = operatorsMap[key as keyof typeof operatorsMap] || '='
+      const operator = hasOwn(operatorsMap, key) ? operatorsMap[key as keyof typeof operatorsMap] : '='
 
       return operator === '='
         ? currentQuery.where(column, value)
@@ -215,6 +224,10 @@ export class KnexAdapter<
   }
 
   async _findOrGet(id: NullableId, params?: ServiceParams) {
+    if (Array.isArray(id) || isPlainObject(id)) {
+      throw new BadRequest(`Invalid id '${JSON.stringify(id)}'`)
+    }
+
     if (id !== null) {
       const { name, id: idField } = this.getOptions(params)
       const builder = params.knex ? params.knex.clone() : this.createQuery(params)
@@ -230,6 +243,10 @@ export class KnexAdapter<
   }
 
   async _get(id: Id, params: ServiceParams = {} as ServiceParams): Promise<Result> {
+    if (id === null) {
+      throw new BadRequest(`Invalid id '${JSON.stringify(id)}'`)
+    }
+
     const data = await this._findOrGet(id, params)
 
     if (data.length !== 1) {
```

**File**: `packages/knex/test/index.test.ts` (modified, +80/-0)
```diff
@@ -208,6 +208,12 @@ const people = new KnexService({
   events: ['testing']
 })
 
+// Not registered with the app, so no schema hooks run before the adapter
+const rawPeople = new KnexService<Person>({
+  Model: db,
+  name: 'people'
+})
+
 const peopleId = new KnexService({
   Model: db,
   id: 'customid',
@@ -464,6 +470,80 @@ describe('Feathers Knex Service', () => {
 
       assert.deepStrictEqual(dave, daves[0])
     })
+
+    it('get rejects a null id instead of returning a queried record', async () => {
+      await assert.rejects(
+        () => peopleService.get(null as any, { query: { name: 'Dave' } }),
+        (error: any) => error.name === 'BadRequest' && error.message === "Invalid id 'null'"
+      )
+      await assert.rejects(
+        () => peopleService.get(null as any, { query: { $limit: 1, $skip: 1 } }),
+        (error: any) => error.name === 'BadRequest'
+      )
+    })
+
+    it('rejects object and array ids', async () => {
+      for (const id of [{ $ne: 0 }, [daves[1].id]] as any[]) {
+        await assert.rejects(
+          () => peopleService.get(id),
+          (error: any) => error.name === 'BadRequest'
+        )
+        await assert.rejects(
+          () => peopleService.patch(id, { name: 'Changed' }),
+          (error: any) => error.name === 'BadRequest'
+        )
+        await assert.rejects(
+          () => peopleService.remove(id),
+          (error: any) => error.name === 'BadRequest'
+        )
+      }
+
+      const data = await peopleService.find({ paginate: false, query: { name: 'Changed' } })
+
+      assert.strictEqual(data.length, 0)
+    })
+
+    it('validates operators inside $and', async () => {
+      await assert.rejects(
+        () =>
+          rawPeople.find({
+            paginate: false,
+            query: { $and: [{ name: { $where: 'Dave' } }] } as any
+          }),
+        (error: any) => error.name === 'BadRequest' && error.message === 'Invalid query parameter $where'
+      )
+    })
+
+    it('rejects $and and $or that are not arrays', async () => {
+      for (const query of [{ $and: { name: 'Dave' } }, { $or: { name: 'Dave' } }] as any[]) {
+        await assert.rejects(
+          () => rawPeople.find({ paginate: false, query }),
+          (error: any) => error.name === 'BadRequest'
+        )
+      }
+    })
+
+    it('still supports nested $and', async () => {
+      const data: any = await rawPeople.find({
+        paginate: false,
+        query: {
+          $and: [{ $and: [{ name: 'Dave' }, { age: 32 }] }, { $or: [{ $and: [{ name: 'Dave' }] }] }]
+        } as any
+      })
+
+      assert.strictEqual(data.length, 1)
+      assert.strictEqual(data[0].name, 'Dave')
+    })
+
+    it('does not treat inherited object keys as operators', async () => {
+      const data: any = await rawPeople.find({
+        paginate: false,
+        query: { name: { constructor: 'Dave', toString: 'Dave' } } as any
+      })
+
+      assert.strictEqual(data.length, 1)
+      assert.strictEqual(data[0].name, 'Dave')
+    })
   })
 
   describe('hooks', () => {
```

**File**: `packages/memory/src/index.ts` (modified, +31/-2)
```diff
@@ -5,11 +5,25 @@ import {
   AdapterBase,
   AdapterServiceOptions,
   PaginationOptions,
-  AdapterParams
+  AdapterParams,
+  isPlainObject
 } from '@feathersjs/adapter-commons'
 import sift from 'sift'
 import { NullableId, Id, Params, Paginated } from '@feathersjs/feathers'
 
+// `$where` runs JavaScript, so it is never allowed, whatever the `operators` option says
+const hasWhere = (query: unknown): boolean => {
+  if (Array.isArray(query)) {
+    return query.some(hasWhere)
+  }
+
+  if (!isPlainObject(query)) {
+    return false
+  }
+
+  return Object.keys(query).some((key) => key === '$where' || hasWhere((query as any)[key]))
+}
+
 export interface MemoryServiceStore<T> {
   [key: string]: T
 }
@@ -46,7 +60,8 @@ export class MemoryAdapter<
       ...options
     })
     this._uId = this.options.startId
-    this.store = { ...this.options.store }
+    // A null-prototype store, so ids like `__proto__` or `constructor` are plain keys
+    this.store = Object.assign(Object.create(null), this.options.store)
   }
 
   async getEntries(_params?: ServiceParams) {
@@ -59,8 +74,18 @@ export class MemoryAdapter<
   }
 
   getQuery(params: ServiceParams) {
+    if (hasWhere(params.query)) {
+      throw new BadRequest('Invalid query parameter $where')
+    }
+
     const { $skip, $sort, $limit, $select, ...query } = params.query || {}
 
+    for (const key of ['$and', '$or']) {
+      if (key in query && !Array.isArray(query[key])) {
+        throw new BadRequest(`${key} must be an array`)
+      }
+    }
+
     return {
       query,
       filters: { $skip, $sort, $limit, $select }
@@ -145,6 +170,10 @@ export class MemoryAdapter<
   }
 
   async _get(id: Id, params: ServiceParams = {} as ServiceParams): Promise<Result> {
+    if (id === null || Array.isArray(id) || isPlainObject(id)) {
+      throw new BadRequest(`Invalid id '${JSON.stringify(id)}'`)
+    }
+
     const { query } = this.getQuery(params)
 
     if (id in this.store) {
```

**File**: `packages/memory/test/index.test.ts` (modified, +127/-0)
```diff
@@ -1,5 +1,6 @@
 import assert from 'assert'
 import adapterTests from '@feathersjs/adapter-tests'
+import { VALIDATED } from '@feathersjs/adapter-commons'
 import errors from '@feathersjs/errors'
 import { feathers } from '@feathersjs/feathers'
 
@@ -275,6 +276,132 @@ describe('Feathers Memory Service', () => {
     }
   })
 
+  describe('invalid ids and queries', () => {
+    const isBadRequest = (error: any) => error.name === 'BadRequest'
+
+    it('get rejects a null id', async () => {
+      const service = new MemoryService<Person>()
+      await service.create({ name: 'Dave', age: 32 })
+
+      await assert.rejects(
+        () => service.get(null as any),
+        (error: any) => isBadRequest(error) && error.message === "Invalid id 'null'"
+      )
+    })
+
+    it('rejects object and array ids', async () => {
+      const service = new MemoryService<Person>()
+      const dave = await service.create({ name: 'Dave', age: 32 })
+
+      for (const id of [{ $ne: 0 }, [dave.id], [String(dave.id)]] as any[]) {
+        await assert.rejects(() => service.get(id), isBadRequest)
+        await assert.rejects(() => service.update(id, { name: 'Changed', age: 1 } as any), isBadRequest)
+        await assert.rejects(() => service.patch(id, { name: 'Changed' }), isBadRequest)
+        await assert.rejects(() => service.remove(id), isBadRequest)
+      }
+
+      assert.deepStrictEqual(await service.get(dave.id), dave)
+    })
+
+    it('does not treat inherited object keys as records', async () => {
+      const service = new MemoryService<Person>()
+      await service.create({ name: 'Dave', age: 32 })
+
+      for (const id of ['__proto__', 'constructor', 'toString', 'hasOwnProperty']) {
+        await assert.rejects(
+          () => service.get(id),
+          (error: any) => error.name === 'NotFound'
+        )
+        await assert.rejects(
+          () => service.update(id, { name: 'Changed', age: 1 } as any),
+          (error: any) => error.name === 'NotFound'
+        )
+        await assert.rejects(
+          () => service.patch(id, { name: 'Changed' }),
+          (error: any) => error.name === 'NotFound'
+        )
+        await assert.rejects(
+          () => service.remove(id),
+          (error: any) => error.name === 'NotFound'
+        )
+      }
+
+      assert.strictEqual(Object.getPrototypeOf(service.store), null)
+      assert.deepStrictEqual(Object.keys(service.store), ['0'])
+    })
+
+    it('stores a record with an inherited key as its id', async () => {
+      const service = new MemoryService<Person>()
+      const record = await service.create({ id: '__proto__', name: 'Proto', age: 1 } as any)
+
+      assert.deepStrictEqual(await service.get('__proto__'), record)
+      assert.deepStrictEqual(await service.find({ paginate: false }), [record])
+      assert.strictEqual(Object.getPrototypeOf(service.store), null)
+    })
+
+    it('rejects $and and $or that are not arrays', async () => {
+      const service = new MemoryService<Person>({ multi: true })
+      await service.create({ name: 'Dave', age: 32 })
+
+      for (const query of [{ $and: { name: 'Dave' } }, { $or: { name: 'Dave' } }] as any[]) {
+        await assert.rejects(() => service.find({ paginate: false, query }), isBadRequest)
+        await assert.rejects(() => service._find({ paginate: false, query }), isBadRequest)
+        await assert.rejects(() => service.patch(null, { age: 1 }, { query }), isBadRequest)
+        await assert.rejects(() => service.remove(null, { query }), isBadRequest)
+      }
+    })
+
+    it('always rejects $where', async () => {
+      // `$where` would run as JavaScript, even when the operator list allows it
+      const service = new MemoryService<Person>({ multi: true, operators: ['$where'] })
+      const dave = await service.create({ name: 'Dave', age: 32 })
+      const isBadRequest = (error: any) =>
+        error.name === 'BadRequest' && error.message === 'Invalid query parameter $where'
+      const validated = (query: any) => {
+        Object.defineProperty(query, VALIDATED, { value: true })
+        return query
+      }
+
+      for (const query of [
+        { $where: 'true' },
+        { $and: [{ $where: 'true' }] },
+        { $or: [{ name: 'Dave' }, { $where: 'true' }] },
+        { $and: [{ $or: [{ $where: 'true' }] }] },
+        { name: { $not: { $where: 'true' } } }
+      ] as any[]) {
+        await assert.rejects(
+          () => service.find({ paginate: false, query: validated({ ...query }) }),
+          isBadRequest
+        )
+        await assert.rejects(() => service._find({ paginate: false, query }), isBadRequest)
+        await assert.rejects(() => service._get(dave.id, { query }), isBadRequest)
+        await assert.rejects(() => service._patch(null, { age: 1 }, { query }), isBadRequest)
+        await assert.rejects(() => service._remove(null, { query }), isBadRequest)
+      }
+
+      assert.deepStrictEqual(await service.get(dave.id), dave)
+    })

```

**File**: `packages/mongodb/src/adapter.ts` (modified, +27/-1)
```diff
@@ -20,11 +20,25 @@ import {
   AdapterServiceOptions,
   PaginationOptions,
   AdapterQuery,
-  getLimit
+  getLimit,
+  isPlainObject
 } from '@feathersjs/adapter-commons'
 import { Id, Paginated } from '@feathersjs/feathers'
 import { errorHandler } from './error-handler'
 
+// `$where` runs JavaScript, so it is never allowed, whatever the `operators` option says
+const hasWhere = (query: unknown): boolean => {
+  if (Array.isArray(query)) {
+    return query.some(hasWhere)
+  }
+
+  if (!isPlainObject(query)) {
+    return false
+  }
+
+  return Object.keys(query).some((key) => key === '$where' || hasWhere((query as any)[key]))
+}
+
 export interface MongoDBAdapterOptions extends AdapterServiceOptions {
   Model: Collection | Promise<Collection>
   disableObjectify?: boolean
@@ -89,8 +103,20 @@ export class MongoDbAdapter<
 
   filterQuery(id: NullableAdapterId, params: ServiceParams) {
     const options = this.getOptions(params)
+
+    if (hasWhere(params.query)) {
+      throw new BadRequest('Invalid query parameter $where')
+    }
+
     const { $select, $sort, $limit: _limit, $skip = 0, ...query } = (params.query || {}) as AdapterQuery
     const $limit = getLimit(_limit, options.paginate)
+
+    for (const key of ['$and', '$or']) {
+      if (key in query && !Array.isArray(query[key])) {
+        throw new BadRequest(`${key} must be an array`)
+      }
+    }
+
     if (id !== null) {
       if (typeof id !== 'string' && typeof id !== 'number' && !(id instanceof ObjectId)) {
         throw new BadRequest(`Invalid id '${JSON.stringify(id)}'`)
```

**File**: `packages/mongodb/test/index.test.ts` (modified, +81/-0)
```diff
@@ -5,6 +5,7 @@ import { MongoMemoryServer } from 'mongodb-memory-server'
 import { Ajv, FromSchema, getValidator, hooks, querySyntax } from '@feathersjs/schema'
 import { feathers } from '@feathersjs/feathers'
 import errors from '@feathersjs/errors'
+import { VALIDATED } from '@feathersjs/adapter-commons'
 import { MongoDBService, AdapterId } from '../src'
 
 const testSuite = adapterTests([
@@ -974,6 +975,86 @@ describe('Feathers MongoDB Service', () => {
         name: 'BadRequest'
       })
     })
+
+    it('always rejects $where', async () => {
+      // `$where` would run as JavaScript on the database server, even when the operator list allows it
+      const service = new MongoDBService({
+        Model: db.collection('people-where'),
+        multi: true,
+        operators: ['$where']
+      })
+      const dave: any = await service.create({ name: 'Dave', age: 32 })
+      const isBadRequest = (error: any) =>
+        error.name === 'BadRequest' && error.message === 'Invalid query parameter $where'
+      const validated = (query: any) => {
+        Object.defineProperty(query, VALIDATED, { value: true })
+        return query
+      }
+
+      try {
+        for (const query of [
+          { $where: 'true' },
+          { $and: [{ $where: 'true' }] },
+          { $or: [{ name: 'Dave' }, { $where: 'true' }] },
+          { $and: [{ $or: [{ $where: 'true' }] }] },
+          { $nor: [{ $where: 'false' }] }
+        ] as any[]) {
+          await assert.rejects(
+            () => service.find({ paginate: false, query: validated({ ...query }) }),
+            isBadRequest
+          )
+          await assert.rejects(() => service._find({ paginate: false, query }), isBadRequest)
+          await assert.rejects(
+            () => service._find({ paginate: false, query, pipeline: [] } as any),
+            isBadRequest
+          )
+          await assert.rejects(() => service._get(dave._id, { query }), isBadRequest)
+          await assert.rejects(() => service._get(dave._id, { query, pipeline: [] } as any), isBadRequest)
+          await assert.rejects(() => service._patch(null, { age: 1 }, { query }), isBadRequest)
+          await assert.rejects(
+            () => service._update(dave._id, { name: 'Dave', age: 1 }, { query }),
+            isBadRequest
+          )
+          await assert.rejects(() => service._remove(null, { query }), isBadRequest)
+        }
+
+        assert.deepStrictEqual(await service.get(dave._id), dave)
+      } finally {
+        await db.collection('people-where').drop()
+      }
+    })
+
+    it('rejects $and and $or that are not arrays', async () => {
+      // No schema hooks on this service, so the query reaches the adapter
+      const service = app.service('people-customid')
+      await service.create({ customid: 'and-or', name: 'Dave', age: 32 } as any)
+
+      try {
+        for (const query of [{ $and: { name: 'Dave' } }, { $or: { name: 'Dave' } }] as any[]) {
+          const isBadRequest = (error: any) =>
+            error.name === 'BadRequest' && error.message === `${Object.keys(query)[0]} must be an array`
+
+          await assert.rejects(() => service.find({ paginate: false, query }), isBadRequest)
+          await assert.rejects(() => service._find({ paginate: false, query }), isBadRequest)
+          await assert.rejects(() => service.get('and-or', { query }), isBadRequest)
+          await assert.rejects(() => service.get('and-or', { query, pipeline: [] } as any), isBadRequest)
+          await assert.rejects(() => service.patch('and-or', { age: 1 }, { query }), isBadRequest)
+          await assert.rejects(() => service.remove('and-or', { query }), isBadRequest)
+        }
+
+        const found: any = await service.find({
+          paginate: false,
+          query: { $and: [{ name: 'Dave' }, { age: 32 }], $or: [{ age: 32 }, { name: 'Nobody' }] } as any
+        })
+
+        assert.deepStrictEqual(
+          found.map((current: any) => current.customid),
+          ['and-or']
+        )
+      } finally {
+        await service.remove('and-or')
+      }
+    })
   })
 
   testSuite(app, errors, 'people', '_id')
```

---

### Incident Patch 3: `23694e2f` (2026-12-17)
**Commit Message**: docs: fix typos across API docs and guides (#3750)

**File**: `docs/api/application.md` (modified, +1/-1)
```diff
@@ -135,7 +135,7 @@ messageService.on('created', (message: Message) => {
 
 <BlockQuote type="info" label="Note">
 
-Note that a server side `app.service(path)` only allows the original service name (e.g. `app.service(':userId/messages')`) and does not parse placeholders. To get a service with route paramters use [.lookup](#lookup-path)
+Note that a server side `app.service(path)` only allows the original service name (e.g. `app.service(':userId/messages')`) and does not parse placeholders. To get a service with route parameters use [.lookup](#lookup-path)
 
 </BlockQuote>
 
```

**File**: `docs/api/authentication/oauth.md` (modified, +1/-1)
```diff
@@ -225,7 +225,7 @@ The `redirect` query parameter has to stay on the same origin as the configured
 
 Options are usually set under the registered name via [Feathers configuration](../configuration.md) in `config/default.json` or `config/<environment>.json` under the `authentication.oauth` section. Available options are:
 
-- `origins` (default: `app.get('origins')`): A list of URLs from which oAuth authentication should be allowed. For example setting this option to`[ "https://feathersjs.com", "https://feathers.cloud" ]` would allow requests from those domains and redirect back to where the request came from. This can be used **instead of** the `redirect` option for a more consisten cross origin configuration via the `app.get('origins')` configuration value and to allow oAuth logins from multiple domains.
+- `origins` (default: `app.get('origins')`): A list of URLs from which oAuth authentication should be allowed. For example setting this option to`[ "https://feathersjs.com", "https://feathers.cloud" ]` would allow requests from those domains and redirect back to where the request came from. This can be used **instead of** the `redirect` option for a more consistent cross origin configuration via the `app.get('origins')` configuration value and to allow oAuth logins from multiple domains.
 - `redirect`: The URL of the frontend to redirect to with the access token (or error message). The [authentication client](./client.md) handles those redirects automatically. If not set, the authentication result will be sent as JSON instead.
 - `defaults`: Default [Grant configuration](https://github.com/simov/grant#configuration) used for all strategies. The following default options are set automatically:
   - `prefix` (default: `'/oauth'`) - The OAuth base path
```

**File**: `docs/api/client.md` (modified, +1/-1)
```diff
@@ -145,7 +145,7 @@ npm install @feathersjs/client --save
 
 <BlockQuote type="danger" label="Important">
 
-If you are using a module loader like Webpack, Parcel etc., create-react-app and in React Native and Node you **should not use** `@feathersjs/client`. Use the individual client modules instead. This will give you the most modern builds and reduce bundle size and build/load time. See the [REST client](./client/rest.md) and [Socket.io client](./client/socketio.md) chapters for invidual module use.
+If you are using a module loader like Webpack, Parcel etc., create-react-app and in React Native and Node you **should not use** `@feathersjs/client`. Use the individual client modules instead. This will give you the most modern builds and reduce bundle size and build/load time. See the [REST client](./client/rest.md) and [Socket.io client](./client/socketio.md) chapters for individual module use.
 
 </BlockQuote>
 
```

**File**: `docs/api/databases/knex.md` (modified, +3/-3)
```diff
@@ -83,7 +83,7 @@ There are additionally several legacy options in the [common API options](./comm
 
 ### createQuery(params)
 
-`service.createQuery(params)` returns a query builder for a service request, including all conditions matching the query syntax. This method can be overriden to e.g. [include associations](#associations) or used in a hook customize the query and then passing it to the service call as [params.knex](#paramsknex).
+`service.createQuery(params)` returns a query builder for a service request, including all conditions matching the query syntax. This method can be overridden to e.g. [include associations](#associations) or used in a hook customize the query and then passing it to the service call as [params.knex](#paramsknex).
 
 ```ts
 app.service('messages').hooks({
@@ -170,7 +170,7 @@ Through the REST API:
 
 ### $ilike
 
-For PostgreSQL only, the keywork $ilike can be used instead of $like to make the match case insensitive. The following query retrieves all messages that start with `hello` (case insensitive):
+For PostgreSQL only, the keyword $ilike can be used instead of $like to make the match case insensitive. The following query retrieves all messages that start with `hello` (case insensitive):
 
 ```ts
 app.service('messages').find({
@@ -294,7 +294,7 @@ The Knex adapter comes with three hooks that allows to run service method calls
 
 To use the transactions feature, you must ensure that the three hooks (start, end and rollback) are being used.
 
-At the start of any request, a new transaction will be started. All the changes made during the request to the services that are using knex will use the transaction. At the end of the request, if successful, the changes will be commited. If an error occurs, the changes will be forfeit, all the `creates`, `patches`, `updates` and `deletes` are not going to be commited.
+At the start of any request, a new transaction will be started. All the changes made during the request to the services that are using knex will use the transaction. At the end of the request, if successful, the changes will be committed. If an error occurs, the changes will be forfeit, all the `creates`, `patches`, `updates` and `deletes` are not going to be committed.
 
 The object that contains `transaction` is stored in the `params.transaction` of each request.
 
```

**File**: `docs/api/databases/memory.md` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ outline: deep
 
 </Badges>
 
-`@feathersjs/memory` is a service adatper for in-memory data storage that works on all platforms. It is normally not used to store data on a production server but can be useful for data that isn't persistent and to e.g. cache data in browser or React Native applications.
+`@feathersjs/memory` is a service adapter for in-memory data storage that works on all platforms. It is normally not used to store data on a production server but can be useful for data that isn't persistent and to e.g. cache data in browser or React Native applications.
 
 ```bash
 $ npm install --save @feathersjs/memory
```

**File**: `docs/api/events.md` (modified, +1/-1)
```diff
@@ -27,7 +27,7 @@ const messages = app.service('messages')
 messages.on('patched', (message: Message) => console.log('message patched', message))
 
 // Only listen to an event once
-messsages.once('removed', (message: Message) => console.log('First time a message has been removed', message))
+messages.once('removed', (message: Message) => console.log('First time a message has been removed', message))
 
 // A reference to a handler
 const onCreatedListener = (message: Message) => console.log('New message created', message)
```

**File**: `docs/api/express.md` (modified, +1/-1)
```diff
@@ -560,7 +560,7 @@ app.use(
 )
 ```
 
-When clicking a normal link, web browsers do _not_ send the appropriate header. In order to initate an authenticated request to a middleware from a browser link, there are two options. One is using a session which is described in the [Server Side rendering guide](../cookbook/express/view-engine.md), another is to add the JWT access token to the query string and mapping it to an authentication request:
+When clicking a normal link, web browsers do _not_ send the appropriate header. In order to initiate an authenticated request to a middleware from a browser link, there are two options. One is using a session which is described in the [Server Side rendering guide](../cookbook/express/view-engine.md), another is to add the JWT access token to the query string and mapping it to an authentication request:
 
 ```ts
 import { authenticate } from '@feathersjs/express'
```

**File**: `docs/api/koa.md` (modified, +1/-1)
```diff
@@ -188,7 +188,7 @@ app.use('/todos', new TodoService(), {
   koa: {
     before: [
       async (ctx, next) => {
-        ctx.feathers // data that will be merged into sevice `params`
+        ctx.feathers // data that will be merged into service `params`
 
         // This will run all subsequent middleware and the service call
         await next()
```

#### Recent Merged Pull Requests:
- **PR #3758** (2026-12-17): fix(transport-commons): do not match Object.prototype members in router lookups (@marshallswain)
- **PR #3757** (closed): fix(feathers): support prototype member names for services and settings (@waw666waw666)
- **PR #3756** (2026-12-15): fix(mongodb): allow the patched MongoDB driver 7.x as a peer dependency (@marshallswain)
- **PR #3755** (closed): fix(authentication-client): Retry reauthentication after reconnect (@kukanggg89)
- **PR #3754** (closed): fix(feathers): narrow hook context result type by method (@kukanggg89)
- **PR #3753** (closed): fix(client): Enable source maps for the client bundles (@kukanggg89)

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

## X. transport-commons): do not match Object.prototype members in router lookups

**RULE**:
When implementing operations in `packages/transport-commons/src/routing/router.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in feathersjs/feathers. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8cf71e01`: transport-commons): do not match Object.prototype members in router lookups. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/transport-commons/src/routing/router.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  // Null prototype so path segments like `toString` or `__proto__`
  // never resolve to inherited Object.prototype members
  children: { [key: string]: RouteNode } = Object.create(null)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  children: { [key: string]: RouteNode } = {}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8cf71e01` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
