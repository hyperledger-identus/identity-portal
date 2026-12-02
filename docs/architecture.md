# Architecture

This document describes how the Identity Portal is structured and why. It is the
entry point for anyone working on the codebase. For setup and day-to-day commands
see [local-development.md](./local-development.md); the live API reference is the
Swagger UI at `/docs` while running in development.

## Overview

Identity Portal is a single application that exposes a REST API and serves a React
UI from the same Express process. It is a reference interface for Hyperledger
Identus and runs in one of two modes:

- **local (edge)** — identity operations run in-process through the Identus
  TypeScript SDK, with encrypted storage in MongoDB.
- **cloud** — identity operations are delegated to a separate Cloud Agent over an
  HTTP client; the portal holds no keys or storage of its own.

The mode is selected at startup by the `AGENT_MODE` environment variable. The rest
of the application is written against a single `Agent` contract and is unaware of
which mode is active.

Access is gated by an authentication layer: the Express server acts as a
Backend-for-Frontend (BFF) in front of Keycloak, and the app is multi-tenant — one
tenant is one authenticated user (their Keycloak subject). Every request runs as
that user, and in local mode their data is isolated from other tenants in the
shared store.

## System context

```mermaid
flowchart LR
  user["Browser / Developer"]
  kc["Keycloak (OIDC)<br/>:9980"]

  subgraph portal["Identity Portal — single app (:3000)"]
    ui["React UI"]
    auth["Auth (BFF)<br/>session cookie"]
    api["Express API (/api)"]
  end

  mongo[("MongoDB<br/>mongo-identus :27019")]
  redis[("Redis<br/>:6379")]
  neoprism["neoprism node<br/>:8081"]
  mediator["DIDComm mediator<br/>:8080"]
  cloud["Cloud Agent<br/>:8085"]

  user --> ui
  ui --> auth
  auth <-->|login / tokens| kc
  ui --> api
  api -->|local mode| mongo
  api -->|local: per-tenant jobs| redis
  api -->|local: resolve prism DID| neoprism
  api -->|local: DIDComm| mediator
  api -->|cloud mode| cloud
```

## Application architecture

Everything lives under `src`. The server boots in `main.ts`: it runs
`startAgent()` (in local mode this opens the store and starts the task-queue
worker), then builds an `HttpServer`. The HTTP layer wraps the routers in the auth
middleware and mounts two routers — the API (assembled from the route registry) and
the UI.

```mermaid
flowchart TD
  main["main.ts<br/>startAgent() + HttpServer"] --> http["utils/http.ts<br/>HttpServer (express, cors, auth)"]
  http --> pub["utils/auth.ts<br/>public auth routes (login/callback/logout)"]
  http --> guard["utils/auth.ts<br/>requireApiAuth · guardUi"]
  http --> apirouter["api/index.ts<br/>build from registry + OpenAPI"]
  http --> uirouter["utils/ui.ts<br/>serves the React app"]
  apirouter --> registry["api/registry.ts<br/>route-group registry"]
  registry --> routes["api/&lt;name&gt;/index.ts<br/>endpoints"]
  routes --> rest["utils/rest.ts<br/>validation framework (Zod)"]
  routes --> ctx["api/context.ts<br/>per-request Context: tenant-scoped agent"]
  ctx --> agent["utils/agent<br/>getRequestAgent (Agent contract)"]
  agent --> local["agent/local<br/>SDK: Apollo / Castor / Pluto"]
  agent --> cloud["agent/cloud-agent<br/>HTTP client"]
  local --> db["agent/local/database<br/>MultiTenantPluto · RIDB · Mongo"]
  local --> queue["agent/local/queue<br/>BullMQ · Redis"]
```

## Key design decisions

### Single application

Express and React are served from one process instead of separate services. This
keeps the reference implementation easy to run (`npm run dev`) and to reason about.
Vite is used in middleware mode in development; in production the built assets are
served statically (`utils/ui.ts`). See [ADR-0001](./adr/0001-single-application.md).

### Authentication gateway (BFF)

The Express server is the only party that talks to Keycloak (`utils/auth.ts`).
Two login flows are supported, both ending in a single encrypted, `httpOnly`
session cookie — tokens never reach the browser:

- **Native username/password** via the OAuth 2.0 Resource Owner Password
  Credentials grant (Keycloak "Direct Access Grant"). The branded React form posts
  to `POST /api/auth/login`; the server exchanges the credentials for tokens. This
  endpoint is rate-limited on top of Keycloak's brute-force protection.
- **Social / interactive** via the authorization code flow with PKCE
  (`/auth/login`, `/auth/google`, `/auth/github` → `/auth/callback`).

Two guards protect the app: `requireApiAuth` returns a JSON `401` for
unauthenticated `/api` calls (refreshing the access token when it is about to
expire), and `guardUi` `302`-redirects unauthenticated top-level page loads to
`/login`. The session `sub` (Keycloak subject) is the tenant identifier used
everywhere downstream.

### Agent abstraction

`local` and `cloud` are two implementations of the same contract,
`utils/agent/types.ts`. Callers depend only on the contract, so switching modes
does not touch the API or UI layers. `getRequestAgent(session)` returns the right
implementation for the current request. See
[ADR-0002](./adr/0002-agent-abstraction.md).

```mermaid
flowchart LR
  caller["API handler"] --> iface{{"Agent contract<br/>utils/agent/types.ts"}}
  iface -. "AGENT_MODE=local" .-> local["createLocalAgent(session)<br/>SDK + MultiTenantPluto + Mongo"]
  iface -. "AGENT_MODE=cloud-agent" .-> cloud["createCloudAgentClient(session)<br/>authenticated HTTP client"]
```

The contract covers `start`/`stop`, a `dids` group (`resolveDID` plus a `prism`
group for the DID lifecycle: `list`, `create`, `publish`, `update`, `deactivate`),
a `schemas` group for credential schemas (`list`, `get`, `create`, `update`,
`delete`), `issuer` and `holder` groups for credential offers, and a `verifier`
group plus `holder.presentations` for verification — see
[Phase 2: DID management](#phase-2-did-management),
[Phase 3: Schema management](#phase-3-schema-management),
[Phase 4: Credential issuance](#phase-4-credential-issuance) and
[Phase 6: Verification](#phase-6-verification). Extending it is a
deliberate three-step change: update the contract, then both implementations, then
the endpoint that calls it. TypeScript enforces that neither mode is left behind.

### Multi-tenancy

The portal is multi-tenant: one tenant is one Keycloak subject. In local mode a
single Edge Agent process and one shared, encrypted store are partitioned per
tenant instead of running one agent per user. See
[ADR-0004](./adr/0004-multi-tenant-local-agent.md).

- **Tenant-scoped store.** `MultiTenantPluto` (`agent/local/database`) extends the
  SDK's `Pluto` and transparently stamps every write with the caller's `tenantId`
  and filters every read by it, so a tenant only ever sees its own DIDs, keys and
  DIDComm messages. The process opens the store once (`MultiTenantPluto.connect`)
  and constructs a per-tenant view (`new MultiTenantPluto(tenantId)`) per request.
- **Per-request binding.** `api/context.ts` resolves the agent for the current
  session (`getRequestAgent({ tenantId: session.sub, accessToken })`) and starts
  it before the handler runs, so a handler can never act outside its tenant.
- **Provisioning on first login.** `agent/local/provisioning.ts` runs once per new
  tenant: it registers the tenant, generates and stores its agent seed, creates a
  host peer DID with the mediator as its service endpoint
  (`agent/local/mediation.ts`), sends a DIDComm mediation request, and schedules
  its recurring message tasks. In cloud mode, `agent/cloud-agent/provisioning.ts`
  instead ensures the user owns a Cloud Agent wallet (probe → create → grant UMA
  permission). Both are best-effort: a provisioning failure is logged but never
  blocks login.
- **Per-tenant background work.** A BullMQ + Redis queue (`agent/local/queue`) runs
  recurring per-tenant jobs. Two tasks are wired: `fetch-messages` polls the
  mediator for new DIDComm messages and stores them, and `process-messages` handles
  the stored messages of the issuance flow (see
  [Phase 4](#phase-4-credential-issuance)). Schedulers are keyed `<jobName>:<tenantId>`
  and upserted, so repeated logins never create duplicate jobs and one tenant's
  work never blocks another's.

### Route registry and OpenAPI

Route groups are declared in a single registry, `api/registry.ts`
(`routeGroups`, keyed by mount path). `api/index.ts` iterates the registry to
mount the routers, and the same registry drives two things with no code-generation
step: the OpenAPI 3.1 spec (`utils/openapi.ts`) and the fully-typed client the UI
uses (its type surface is inferred from the Zod route definitions at compile time).
See [ADR-0005](./adr/0005-route-registry.md).

In development the spec is served as Swagger UI at `/docs` and as raw JSON at
`/openapi.json`. Generation is skipped in production.

### Validation at the edge

`utils/rest.ts` wraps each route with Zod validation: input is parsed and checked
before the handler runs, and output is checked before it is sent. Schemas live in
`schemas/` and are the single source of truth for both validation and the OpenAPI
spec. Handlers throw `HttpError` for expected failures, which maps to the right
status code — for example `409` when a DID that was never published is updated.

### Encrypted local storage

In local mode, storage is a `MultiTenantPluto` (`agent/local/database`) built on
RIDB with a MongoDB backend. The store is encrypted with `DB_ENCRYPTION_KEY`, so
the same key can restore the same data. Each tenant's agent seed is generated
during provisioning and persisted through the store's settings; it is supplied to
the agent from there, and a missing seed fails fast.

The claims of an issuance row are stored the SDK's way, as `{ name, value, type }`
with a text `value`. The portal writes the `type` `string`, `number` or `boolean`,
or `json` for objects, arrays and `null`, and `agent/local/claims.ts` turns each
row back into its JSON value. Rows written before the `json` type existed keep
objects and arrays as `string` rows, so they read back as JSON text.

## Request lifecycle

An authenticated API request flows through the auth guard and the per-request
context before the handler runs.

```mermaid
sequenceDiagram
  participant B as Browser
  participant E as Express (http.ts)
  participant G as requireApiAuth (auth.ts)
  participant C as context.ts
  participant V as rest.ts (validation)
  participant H as Handler (api/[name])
  participant A as Agent (local | cloud)

  B->>E: GET /api/dids/... (session cookie)
  E->>G: guard /api
  alt no valid session
    G-->>B: 401 Unauthorized
  else session valid (token refreshed if needed)
    G->>C: build per-request context
    C->>A: getRequestAgent({ tenantId: sub, accessToken }) then agent.start()
    C->>V: invoke route with { agent }
    V->>V: validate input (Zod)
    V->>H: handler({ input, ctx })
    H->>A: ctx.agent.dids.resolveDID(did)
    A-->>H: DID Document
    H-->>V: result
    V->>V: validate output (Zod)
    V-->>B: 200 JSON
  end
```

## Components

| Path                                            | Responsibility                                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------------------------- |
| `src/main.ts`                                   | Entry point: `startAgent()` (store + queue), start `HttpServer`.                      |
| `src/require-shim.ts`                           | Global `require` shim so the SDK's ESM build can load Node built-ins.                 |
| `src/utils/http.ts`                             | `HttpServer`: Express app, auth middleware, API + UI routers.                         |
| `src/utils/auth.ts`                             | Keycloak BFF: login (ROPC + OIDC/PKCE), session cookie, `requireApiAuth` / `guardUi`. |
| `src/api/index.ts`                              | Builds the API router from the registry; serves Swagger / OpenAPI in dev.             |
| `src/api/registry.ts`                           | Route-group registry (single source of truth) and typed `AppRouter`.                  |
| `src/api/context.ts`                            | Per-request `Context`: resolves the tenant-scoped, authenticated agent.               |
| `src/api/<name>/index.ts`                       | A route group (endpoints only), e.g. `api/dids`.                                      |
| `src/utils/rest.ts`                             | Route builder with Zod input/output validation, `HttpError`.                          |
| `src/utils/openapi.ts`                          | OpenAPI 3.1 generation from the route registry.                                       |
| `src/utils/ui.ts`                               | Serves the React app (Vite in dev, static in prod).                                   |
| `src/utils/agent/`                              | `Agent` contract and `getRequestAgent` mode switch.                                   |
| `src/utils/agent/local/`                        | Edge agent: SDK (Apollo/Castor/Pluto), provisioning, mediation, queue.                |
| `src/utils/agent/local/database/`               | `MultiTenantPluto` over RIDB + MongoDB (tenant-scoped rows).                          |
| `src/utils/agent/local/neoprism/`               | Generated, type-safe client for the neoprism node API.                                |
| `src/utils/agent/local/queue/`                  | BullMQ + Redis per-tenant recurring tasks.                                            |
| `src/utils/agent/local/issuer.ts`               | Issuer side of OOB credential offers: create, list and read offers.                   |
| `src/utils/agent/local/holder.ts`               | Holder side: preview, accept and reject invitations; list held credentials.           |
| `src/utils/agent/local/holder-presentations.ts` | Holder side of OOB presentation requests: preview, accept and reject.                 |
| `src/utils/agent/local/verifier.ts`             | Verifier side of OOB presentation requests: create, list and read requests.           |
| `src/utils/agent/local/presentation-request.ts` | Builds the DIF presentation request the verifier sends.                               |
| `src/utils/agent/local/inbox.ts`                | Handles stored DIDComm messages of issuance: issues and stores credentials.           |
| `src/utils/agent/local/claims.ts`               | Maps claims between the API's JSON object and the stored claim rows.                  |
| `src/utils/agent/local/jwt.ts`                  | Reads JWT fields, such as the DID that signed a credential request.                   |
| `src/utils/agent/cloud-agent/`                  | Cloud Agent HTTP client and wallet auto-provisioning.                                 |
| `src/config/index.ts`                           | Environment configuration.                                                            |
| `src/config/resolvers.ts`                       | `PRISM_DID_RESOLVERS` (neoprism-backed) used by Castor.                               |
| `src/schemas/`                                  | Zod schemas (request/response shapes).                                                |
| `src/ui/`                                       | React frontend and its typed API client.                                              |
| `src/ui/pages/<area>/`                          | Routed pages per area: DIDs, schemas, offers, invitations, credentials.               |

## Configuration

Configuration is read from the environment in `src/config/index.ts`, with the
DID resolvers in `src/config/resolvers.ts`. The variables fall into groups:

- **Core** — `PORT`, `AGENT_MODE`, `NODE_ENV`.
- **Local store** — `MONGODB_URI`, `DB_ENCRYPTION_KEY`.
- **DID resolution** — `NEOPRISM_BASE_URL`, `RESOLVER_URL`.
- **DIDComm / queue** — `MEDIATOR_DID`, `REDIS_URL`,
  `TENANT_MESSAGE_FETCH_INTERVAL_MS`.
- **Cloud Agent** — `CLOUD_AGENT_BASE_URL`, `CLOUD_AGENT_ADMIN_API_KEY`,
  `WALLET_AUTO_PROVISION_ENABLED`.
- **Auth (Keycloak / OIDC / session)** — `KEYCLOAK_ISSUER_URL`,
  `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI`, `SESSION_SECRET`,
  `SESSION_COOKIE_NAME`, `SESSION_TTL`, `AUTH_GOOGLE_ENABLED`,
  `AUTH_GITHUB_ENABLED`, `LOGIN_RATE_LIMIT_*`.

The defaults target the local Docker stack, so no `.env` file is required to run.
The full table with defaults is in
[local-development.md](./local-development.md#configuration).

## Phase 2: DID management

The `Agent` contract exposes `dids.resolveDID` plus a `dids.prism` group for the
`did:prism` lifecycle. Every method is implemented in both modes.

| Method                 | Purpose                                                    |
| ---------------------- | ---------------------------------------------------------- |
| `resolveDID(did)`      | Resolve a DID to its DID document.                         |
| `list(offset, limit)`  | List one page of the tenant's Prism DIDs.                  |
| `create(keys)`         | Create a Prism DID with the requested key curves.          |
| `publish(did)`         | Publish a DID; returns a `txId` (cloud: the operation id). |
| `update(did, actions)` | Add or remove keys; add, remove or update services.        |
| `deactivate(did)`      | Deactivate a published DID.                                |

`resolveDID` resolves through the SDK's `PrismDIDMethod`, pointed at the neoprism
node (`config/resolvers.ts`), in local mode, and through the Cloud Agent in cloud
mode.

`create` derives the requested keys from the tenant's seed and calls the SDK's
`agent.createDID` in local mode. It has to be the agent-level call rather than
`castor.createDID`, because only that path also stores the DID and its private keys
in Pluto. The stored keys carry the derivation index the next `create` builds on,
so each call yields a distinct DID. In cloud mode `create` posts to the Cloud
Agent's `/did-registrar/dids` and the agent manages the keys itself.

`list` takes `offset` and `limit` in both modes. Cloud mode reads that page from
the registrar's `offset`/`limit` pagination, and local mode passes them to RIDB
through the tenant-scoped store. Pluto pairs every stored key with its DID, so local
deduplicates the result by DID string.

`publish` signs the create operation with the DID's master key. In local mode the
operation is submitted to the neoprism node, and the store keeps the `txId` and the
operation hash. `update` and `deactivate` chain on that hash: each operation names
the one it follows, so the ledger applies it to the state the caller has seen. A
DID that was never published has nothing to chain on, so the local agent refuses
both, and the API answers `409`. In cloud mode the three calls go to the
registrar's `publications`, `updates` and `deactivations` endpoints. Cloud
publishing is asynchronous: the registrar answers with the id of the scheduled
operation, and `publish` returns that id as `txId`; there is no ledger transaction
yet.

Over REST:

| Route                            | Purpose                   |
| -------------------------------- | ------------------------- |
| `GET /api/dids`                  | List.                     |
| `POST /api/dids`                 | Create.                   |
| `GET /api/dids/resolve/:did`     | Resolve.                  |
| `POST /api/dids/:did/publish`    | Publish.                  |
| `POST /api/dids/:did/update`     | Update keys and services. |
| `POST /api/dids/:did/deactivate` | Deactivate.               |

Every list route of the API, here and below, requires `offset` and `limit` in the
query and answers `400` without them.

## Phase 3: Schema management

The contract also exposes a `schemas` group for credential schemas. The record type
is the store's `schemas` collection, which the local database module augments into
the SDK's `CollectionMap`; `utils/agent/types.ts` re-exports it as
`CredentialSchema`, with `CredentialSchemaInput` as the create payload (`uuid` is
generated on insert and `tenantId` is injected by the tenant-scoped store).

| Method                 | Purpose                             | Status                         |
| ---------------------- | ----------------------------------- | ------------------------------ |
| `list()`               | List the tenant's schemas.          | Implemented (local and cloud). |
| `get(uuid)`            | Fetch a single schema by uuid.      | Implemented (local and cloud). |
| `create(schema)`       | Store a schema and return its uuid. | Implemented (local and cloud). |
| `update(uuid, schema)` | Update a stored schema.             | Local only.                    |
| `delete(uuid)`         | Delete a stored schema.             | Local only.                    |

Local delegates each call to `MultiTenantPluto`, so every record stays scoped to
the caller's tenant. Cloud uses the Cloud Agent's schema registry
(`/schema-registry/schemas`), which is shaped differently: it is append-only, so it
exposes no `DELETE`, and `PUT` publishes a new version instead of editing in place.
A schema a credential was issued against cannot be removed without making that
credential impossible to interpret, so cloud `update` and `delete` refuse with an
error.

Over REST, `GET /api/schemas`, `GET /api/schemas/:uuid` and `POST /api/schemas`
are wired; update and delete have no endpoint. The pages are under
`/issuer/schemas` (see [Phase 5](#phase-5-routed-pages)).

## Phase 4: Credential issuance

Credentials are issued through connectionless out-of-band (OOB) offers: the issuer
creates an offer and gets an invitation URL, and the holder accepts the offer from
that URL. Only JWT credentials are supported. The contract has an `issuer` and a
`holder` group for it, implemented in both modes.

| Method                                         | Purpose                                                      |
| ---------------------------------------------- | ------------------------------------------------------------ |
| `issuer.credentials.createOobOffer(input)`     | Create an offer and its invitation URL.                      |
| `issuer.credentials.listOffers(offset, limit)` | List one page of the tenant's offers.                        |
| `issuer.credentials.getOffer(recordId)`        | One offer with its protocol state.                           |
| `holder.invitations.preview(oob)`              | Decode an invitation without accepting it.                   |
| `holder.invitations.accept(oob, opts)`         | Accept the offer and request the credential.                 |
| `holder.invitations.reject(oob)`               | Check the invitation and drop it; nothing is sent or stored. |
| `holder.credentials.list(offset, limit)`       | List one page of the holder's credentials.                   |

The flow in local mode, with both sides as tenants of the portal:

```mermaid
sequenceDiagram
  participant I as Issuer tenant
  participant M as Mediator
  participant H as Holder tenant

  I->>I: createOobOffer stores the offer (InvitationGenerated)
  I-->>H: invitation URL, shared out of band
  H->>H: preview decodes the offer
  H->>M: accept sends the credential request (RequestSent)
  M->>I: fetch-messages picks up the request
  I->>I: process-messages signs a JWT credential
  I->>M: the credential is sent (CredentialSent)
  M->>H: fetch-messages picks up the credential
  H->>H: process-messages stores it (CredentialReceived)
```

In local mode `createOobOffer` stores the offer as an issuance row in Pluto and
returns a relative invitation URL (`/oob?_oob=…`), which the holder pastes into the
Invitations page. `accept` sends the credential request through the mediator and
stores a holder row in state `RequestSent`. The rest runs in the background, in the
two per-tenant tasks: `fetch-messages` pulls new DIDComm messages from the mediator
into Pluto, and `process-messages` (`agent/local/inbox.ts`) handles them. A request
makes the issuer sign a JWT credential with the issuing Prism DID and send it back;
a credential makes the holder store it in its wallet. The credential's subject is the
Prism DID the holder's SDK signed the request with, so the holder has its keys and can
present the credential later.

The SDK keeps each claim of an issuance row as a text value plus a type (see
[Encrypted local storage](#encrypted-local-storage)).
`agent/local/claims.ts` maps the API's JSON object to these rows and back, and
builds the credential subject from the same rows, so the credential carries the
claims the offer shows.

In cloud mode the calls go to the Cloud Agent's `/issue-credentials` endpoints: an
offer is created with `credential-offers/invitation`, and `accept` calls
`credential-offers/accept-invitation`, then `records/{recordId}/accept-offer`.
Offers are listed with `records` and read with `records/{recordId}`. The Cloud
Agent runs the protocol itself.

Over REST:

| Route                           | Purpose                                    |
| ------------------------------- | ------------------------------------------ |
| `GET /api/offers`               | List the tenant's offers.                  |
| `POST /api/offers`              | Create an offer.                           |
| `GET /api/offers/:recordId`     | One offer with its state.                  |
| `POST /api/invitations/preview` | Decode an invitation.                      |
| `POST /api/invitations/accept`  | Accept it.                                 |
| `POST /api/invitations/reject`  | Reject it; nothing is sent or stored.      |
| `GET /api/credentials`          | List one page of the holder's credentials. |

To try the flow on the local agent, see
[Logging in](./local-development.md#logging-in).

## Phase 5: Routed pages

The React app has one page per task, and the menu groups them by role. Pages live
in `src/ui/pages/<area>/` and call the API through the typed client.

| Area   | Routes                                                                                                                                |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| DIDs   | `/dids`, `/dids/new`, `/dids/resolve`, `/dids/:did/update`                                                                            |
| Issuer | `/issuer/schemas`, `/issuer/schemas/new`, `/issuer/schemas/:uuid`, `/issuer/offers`, `/issuer/offers/new`, `/issuer/offers/:recordId` |
| Holder | `/holder/invitations`, `/holder/credentials`, `/holder/credentials/:key`                                                              |

`/login` and `/logged-out` are public; inside the app an unknown path redirects to
`/dids`. On the local agent a held credential's id is the whole JWT, too long for a
URL, so a credential page is keyed by the last 32 characters of an id longer than
64 characters (`pages/credentials/credentialKey.ts`); a shorter id is used whole.

## Phase 6: Verification

A verifier asks a holder to prove that they hold a credential, out of band like the
offers of phase 4: the verifier creates a presentation request and gets an
invitation URL, and the holder answers from that URL with one of its credentials
([#108](https://github.com/hyperledger-identus/identity-portal/issues/108)). Only
JWT credentials are supported. The contract has a `verifier` group and a
`presentations` part in the `holder` group.

| Method                                               | Purpose                                                   | Status     |
| ---------------------------------------------------- | --------------------------------------------------------- | ---------- |
| `verifier.presentations.createOobRequest(input)`     | Create a presentation request and its invitation URL.     | local mode |
| `verifier.presentations.listRequests(offset, limit)` | List one page of the tenant's requests.                   | local mode |
| `verifier.presentations.getRequest(presentationId)`  | One request with its state.                               | local mode |
| `holder.presentations.preview(oob)`                  | Decode a request without answering it.                    | local mode |
| `holder.presentations.accept(oob, credentialId)`     | Answer the request with one held credential.              | local mode |
| `holder.presentations.reject(oob)`                   | Check the request and drop it; nothing is sent or stored. | local mode |

In cloud mode every phase 6 method still throws "not implemented yet"
(`agent/not-implemented.ts`).

In local mode `createOobRequest` builds a DIF Presentation Exchange request
(`agent/local/presentation-request.ts`) with the same paths and format the SDK uses.
Every claim in `claims` must be in the credential, with any value, and when
`trustIssuers` is not empty the issuer must be one of them; a short Prism DID also
matches its long form, and any other DID must match exactly. The holder's preview
reads the trusted issuers from the field with the issuer paths (`$.vc.issuer`,
`$.iss`, …), so a claim named `issuer` stays a claim. A link made by an older
version of the portal has another issuer pattern: the verifier still checks the
proof with the request it stored, but the holder's preview of that link shows no
trusted issuers. The request does not compare values: for JWT the filters have no
"greater than", so the verifier reads the values from the proof. A claim's filter
is `pattern: ".*"`, because the SDK check accepts a field only when its filter has
a `pattern` or an `enum`.

The request goes into a Present Proof `RequestPresentation` from the tenant host
peer DID, and the SDK's `CreateOOBPresentationRequest` packs it into a relative
invitation URL (`/oob?_oob=…`). `to` stays empty: when the holder accepts the
invitation, the SDK sets it to the holder's new peer DID. The request is stored as a
`presentations` row in state `InvitationGenerated`, with the request JSON, to check
the proof against it later.

The flow in local mode:

```mermaid
sequenceDiagram
  participant V as Verifier tenant
  participant M as Mediator
  participant H as Holder tenant

  V->>V: createOobRequest stores the request (InvitationGenerated)
  V-->>H: invitation URL, shared out of band
  H->>H: preview reads the claims and the trusted issuers
  H->>M: accept sends a presentation of one credential (PresentationSent)
  M->>V: fetch-messages picks up the presentation
  V->>V: process-messages checks it (PresentationVerified or PresentationVerificationFailed)
```

`accept` (`agent/local/holder-presentations.ts`) lets the SDK accept the invitation,
which stores the request with `to` set to a new peer DID of the holder, and then
answers with the SDK's `createPresentationForRequestProof` and the chosen credential.
The SDK signs the presentation with a key of the credential's subject, which is the
Prism DID that signed the credential request (see
[Phase 4](#phase-4-credential-issuance)). The holder keeps a `presentations` row in
state `PresentationSent`.

On the verifier, `process-messages` (`agent/local/inbox.ts`) passes the presentation
and the stored request to the SDK's `presentation-verify` plugin. It checks the
signatures, the claims and the issuer. The row gets `PresentationVerified` with the
values of the requested claims in `presentedClaims`, or `PresentationVerificationFailed`;
the reason goes to the server log. When the verifier and the holder are the same
tenant, the sent presentation is handled as the inbox event, like a credential
request in phase 4.

Over REST:

| Route                                    | Purpose                                                              |
| ---------------------------------------- | -------------------------------------------------------------------- |
| `GET /api/presentations`                 | List one page of the tenant's presentation requests.                 |
| `POST /api/presentations`                | Create a request. It needs at least one claim or one trusted issuer. |
| `GET /api/presentations/:presentationId` | One request with its state.                                          |
| `POST /api/proof-requests/preview`       | Decode a request (holder).                                           |
| `POST /api/proof-requests/accept`        | Answer it with `credentialId`, the `id` from `GET /api/credentials`. |
| `POST /api/proof-requests/reject`        | Reject it; nothing is sent or stored.                                |

## Runtime environments

Two Docker Compose files provide the supporting services:

- `docker.local.compose.yml` — `mongo-identus` (:27019), `neoprism` (:8081),
  `mediator` (:8080) with its Mongo, `redis` (:6379), `keycloak` (:9980) with its
  init jobs, and `mongo-express` (:8888). Brought up with `npm run local:up`.
- `docker.cloud.compose.yml` — `postgres` (:5432), `neoprism` (:8081), the
  `cloud-agent` (:8085 HTTP, :8090 DIDComm), `mediator` with its Mongo, and
  `keycloak`. Brought up with `npm run cloud-agent:up`.

## Extending the API

Two common changes:

1. **New endpoint** — add `src/api/<name>/index.ts` exporting a route-group factory
   (built with `createRestRouter`) as its default export, then add one entry to `routeGroups` in
   `api/registry.ts`. The runtime router, OpenAPI spec, and typed client all pick
   it up from there.
2. **New agent capability** — add the method to `utils/agent/types.ts`, implement
   it in `agent/local` and `agent/cloud-agent`, then call it from the endpoint.

## References

- Live API reference: `/docs` (development).
- Setup and commands: [local-development.md](./local-development.md).
- Design decisions: [ADR index](./adr/README.md).
- Identus SDK building blocks: Apollo (crypto), Castor (DID operations), Pluto
  (storage).
