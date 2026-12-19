# PointWake CallOps

AI call operations platform for property management teams. A voice agent answers inbound calls, identifies the account and location, logs maintenance incidents, and hands the caller to on-duty staff over WebRTC when a person is needed. A React dashboard shows calls, incidents, and staff presence as they change. The repository also contains Wake Analyzer, an analytics service in which every number is produced by executed pandas code against a validated plan.

**Stack:** TypeScript, Express, React 18, Vite, PostgreSQL with Drizzle ORM, WebSockets, Twilio Voice and Twilio Client, Vapi, OpenAI Realtime API, Python (FastAPI, Flask, pandas, scikit-learn, statsmodels), Next.js, Docker.

## Contents

- [System overview](#system-overview)
- [Call lifecycle](#call-lifecycle)
- [Voice integration modes](#voice-integration-modes)
- [Tool contract](#tool-contract)
- [Rules engine and dispatch](#rules-engine-and-dispatch)
- [Data model](#data-model)
- [Tenancy, auth, and roles](#tenancy-auth-and-roles)
- [Real-time events](#real-time-events)
- [Wake Analyzer](#wake-analyzer)
- [Running it](#running-it)
- [API surface](#api-surface)
- [Known limitations](#known-limitations)

## System overview

```mermaid
flowchart LR
    caller([Caller]) -->|PSTN| twilio[Twilio Voice]
    twilio --> vapi[Vapi voice agent]
    vapi -->|server URL webhook| api[Express API]
    twilio -->|Media Streams| rt[OpenAI Realtime bridge]
    rt --> api
    api --> rules[Rules engine]
    api --> dispatch[Dispatch service]
    dispatch -->|SMS or voice| vendors([Vendors])
    api --> db[(PostgreSQL)]
    api -->|per-account WebSocket| ui[React dashboard and softphone]
    twilio -->|WebRTC| ui
    api -->|HTTP| wa[Wake Analyzer service]
```

| Layer | Location | Responsibility |
| --- | --- | --- |
| API and webhooks | `server/routes.ts`, `server/services/` | REST API, telephony webhooks, WebSocket fan-out |
| Voice orchestration | `VapiIntegration.ts`, `OpenAIRealtimeHandler.ts`, `ExternalAIOperator.ts` | Three interchangeable ways to put an AI agent on the call |
| Decision logic | `RulesEngine.ts`, `DispatchService.ts` | Trade and severity classification, vendor selection, acknowledgment tracking, escalation |
| Telephony | `TelephonyAdapter.ts`, `TwilioWebhooks.ts`, `VoIPService.ts` | Twilio calls, SMS, TwiML, signature validation, browser softphone tokens |
| Persistence | `shared/schema.ts`, `server/storage.ts` | Drizzle schema shared by server and client, account-scoped queries |
| Client | `client/src/` | Dashboard, incidents, calls, properties, vendors, reports, admin, softphone |
| Analytics | `wake-analyzer-service/`, `wake-analyzer-backend/`, `wake-analyzer-frontend/` | Plan validation and execution engine, standalone FastAPI and Next.js deployment |

## Call lifecycle

The primary path uses Vapi for speech and turn-taking, with this server as the source of truth for configuration, tools, and state.

```mermaid
sequenceDiagram
    participant C as Caller
    participant V as Vapi
    participant A as CallOps API
    participant S as Staff softphone
    C->>V: Inbound call
    V->>A: assistant-request
    A->>A: Resolve account by dialed number, create call session
    A-->>V: Assistant config with account prompt and tool schema
    A-->>S: incoming_call event
    C->>V: Describes the issue
    V->>A: tool-calls create_incident
    A-->>S: new_incident event
    A-->>V: Reference number, or requiresTransfer for emergencies
    V->>A: tool-calls transfer_to_human
    A-->>S: incoming_transfer event
    A-->>V: Twilio Client identities of available staff
    V->>S: Call bridged over WebRTC
    V->>A: end-of-call-report
    A->>A: Store transcript and duration, write usage record
    A-->>S: call_ended event
```

Design points:

- **The assistant is configured per call.** `assistant-request` returns the system prompt, tool schema, and voice settings built from the account and its locations, so one phone-agent definition serves every tenant.
- **Transfers never touch personal phones.** Staff answer in the browser through Twilio Client. The transfer tool returns client identities for staff who are online at the requested location.
- **Unknown numbers fail closed.** If the dialed number does not map to an account, the caller hears a short apology and no session is created.
- **Every call ends in a usage record.** Duration and AI minutes are written on `end-of-call-report` and roll up into the monthly billing estimate.

## Voice integration modes

| Mode | Entry point | When to use it |
| --- | --- | --- |
| Vapi | `POST /webhooks/vapi/server-url` | Default. Vapi owns speech-to-text, the LLM turn loop, and text-to-speech. This server supplies config and executes tools. |
| OpenAI Realtime bridge | Twilio Media Streams WebSocket | Direct speech-to-speech. Audio is relayed as G.711 u-law in both directions, with tool calls routed to the rules engine and dispatch service. |
| External operator | `/api/operator/*` | A third-party voice agent handles the conversation and calls back for location lookup, transfer, voicemail, and call logging. The webhook contract is documented at the top of `ExternalAIOperator.ts`. |

`AIOperator.ts` defines the call state machine (`INBOUND_RECEIVED` through `ENDED`, 13 states) and the tool-calling interface used by the Twilio-native path.

## Tool contract

Tools exposed to the voice agent in the Vapi path:

| Tool | Purpose | Side effects |
| --- | --- | --- |
| `check_availability` | Report unit availability by type | Read only. Currently returns placeholder inventory. |
| `schedule_viewing` | Book a property viewing | Stores the request as a viewing incident, notifies the dashboard |
| `create_incident` | Log a maintenance request | Creates an incident with an audit entry, links it to the call session |
| `transfer_to_human` | Route to on-duty staff | Marks the call transferred, pushes `incoming_transfer` to staff |
| `answer_faq` | Answer common questions | Read only. Currently a fixed answer set. Offers a transfer when no answer exists. |

A failed tool call returns a spoken fallback and a transfer offer, so the caller is never left with a silent line.

## Rules engine and dispatch

`RulesEngine.ts` contains the decisions that must be deterministic:

- **Classification.** Caller text is matched against keyword sets for eight trades (HVAC, plumbing, electrical, appliance, roofing, locksmith, pest control, general) and three urgency tiers. Emergency terms such as gas leak, flooding, or sparking override everything else.
- **Property and unit resolution.** Lookups return an explicit error when nothing matches. The engine never invents a property, unit, or vendor.
- **Vendor selection.** Property-level preferred vendors win, then account vendors for the trade, filtered by after-hours availability. The remaining vendors are returned as ordered backups.
- **Escalation decision.** Each property can reference an escalation policy with time windows, emergency definitions, a spend threshold, an escalation ladder, retry intervals, and conditions that require a human.

`DispatchService.ts` contacts the vendor by SMS or an outbound voice call, records the action in the incident audit log, and waits for acknowledgment with a timeout (five minutes by default). An unacknowledged dispatch escalates: the incident is marked escalated and on-call users are notified by SMS.

## Data model

Twelve tables. Every tenant-owned table is keyed to an account. Types are inferred from the Drizzle schema, with Zod insert schemas shared between server and client.

```mermaid
erDiagram
    ACCOUNTS ||--o{ LOCATIONS : has
    ACCOUNTS ||--o{ USERS : employs
    ACCOUNTS ||--o{ PROPERTIES : manages
    ACCOUNTS ||--o{ VENDORS : contracts
    ACCOUNTS ||--o{ ESCALATION_POLICIES : defines
    ACCOUNTS ||--o{ USAGE_RECORDS : accrues
    ACCOUNTS ||--o{ WAKE_ANALYZER_DATASETS : owns
    PROPERTIES ||--o{ UNITS : contains
    PROPERTIES }o--o| ESCALATION_POLICIES : follows
    ACCOUNTS ||--o{ INCIDENTS : tracks
    INCIDENTS }o--o| VENDORS : assigned_to
    ACCOUNTS ||--o{ CALL_SESSIONS : receives
    CALL_SESSIONS }o--o| INCIDENTS : produces
    WAKE_ANALYZER_DATASETS ||--o{ WAKE_ANALYZER_ANALYSES : records
```

## Tenancy, auth, and roles

- Every tenant-owned table carries `account_id`, and storage methods take the account as a parameter.
- Sessions use `passport-local` with bcrypt password hashes and a PostgreSQL session store.
- Five roles: `super_admin`, `account_admin`, `manager`, `staff`, `viewer`. Route guards live in `server/middleware/permissions.ts` (`isAuthenticated`, `requirePermission`, `requireAccountAdmin`, `requireSuperAdmin`).
- Twilio webhooks under `/api/twilio/*` are verified with `twilio.validateRequest` against the request signature.
- Softphone access tokens are short-lived Twilio access tokens (one hour) bound to a `user_<id>` client identity.

## Real-time events

The server keeps one WebSocket fan-out per account. Services publish through an injected `broadcastToAccount` function, so they have no dependency on the transport.

| Event | Emitted when |
| --- | --- |
| `incoming_call` | A call session is created |
| `new_incident` | An incident is logged by the agent or a user |
| `incoming_transfer` | The agent hands a caller to staff |
| `call_ended` | The end-of-call report is processed |

## Wake Analyzer

Wake Analyzer answers questions about uploaded CSV data. The design goal is that a language model can plan an analysis but can never supply a number.

```mermaid
flowchart LR
    q[Question] --> p[Planner]
    p -->|JSON plan| v[Plan validator]
    v -->|rejected with errors| p
    v -->|valid plan| e[Execution engine]
    e -->|pandas, scikit-learn, statsmodels| r[Result and chart]
    r --> h[(Analysis history)]
```

- **Plan schema.** A plan names one operation (`mean`, `sum`, `count`, `min`, `max`, `std`, `correlation`, `regression`, `forecast`), optional filters with a fixed operator set, optional grouping, and an optional chart type.
- **Validation before execution.** `plan_validator.py` rejects unknown operations, operators, and chart types and returns structured errors. Nothing outside the whitelist reaches the engine.
- **Execution.** `execution_engine.py` applies filters and the operation with pandas, fits regressions with scikit-learn, and forecasts with Holt-Winters exponential smoothing. Charts are rendered from the same filtered frame as the numbers.
- **Audit trail.** Each run stores the plan and the result against the dataset and account.
- **Two deployments.** A Flask sidecar (`wake-analyzer-service/`) is called by the main API, and a standalone FastAPI service with JWT auth plus a Next.js frontend (`wake-analyzer-backend/`, `wake-analyzer-frontend/`) runs from `docker-compose.yml`.
- **Verification.** `test_data/` holds fixture datasets and an independent ground-truth calculator. `VALIDATION_PLAN.md` is the acceptance checklist.

The planner is deliberately decoupled. The current UI accepts a JSON plan directly, and an LLM planner connects at that seam without changing the validator or the engine.

## Running it

Prerequisites: Node 20+, PostgreSQL, a Twilio account with a voice number, and a Vapi account.

```bash
npm install
cp .env.example .env        # then fill in the values below
npm run db:push             # create the schema
npm run bootstrap           # create the first account, location, and users
npm run dev
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `SESSION_SECRET` | Session signing key |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` | REST API and webhook signature validation |
| `TWILIO_API_KEY`, `TWILIO_API_SECRET` | Softphone access tokens |
| `TWILIO_PHONE_NUMBER` | Main inbound number, in E.164 format |
| `VAPI_API_KEY` | Vapi API access |
| `OPENAI_API_KEY` | Realtime bridge |
| `BASE_URL` | Public URL used in webhook and callback addresses |
| `DEFAULT_ACCOUNT_ID` | Printed by `npm run bootstrap` |
| `WAKE_ANALYZER_SERVICE_URL` | Flask sidecar address, defaults to `http://localhost:5000` |

Then point the Vapi phone number's Server URL at `https://<your-host>/webhooks/vapi/server-url`.

`npm run bootstrap` creates an admin and a staff user with default passwords printed to the console. Change both before exposing the server.

Wake Analyzer standalone:

```bash
docker compose up --build   # API on :8000, UI on :3000
```

See [QUICKSTART.md](QUICKSTART.md), [WAKE_ANALYZER.md](WAKE_ANALYZER.md), and [WAKE_ANALYZER_STANDALONE.md](WAKE_ANALYZER_STANDALONE.md) for details.

## API surface

97 routes. The main groups:

| Group | Prefix | Notes |
| --- | --- | --- |
| Auth | `/api/auth` | Login, logout, current user |
| Accounts, users, locations | `/api/accounts`, `/api/users`, `/api/locations` | Admin-gated provisioning |
| Properties, units, vendors, policies | `/api/properties`, `/api/units`, `/api/vendors`, `/api/policies` | Account-scoped CRUD |
| Calls and incidents | `/api/calls`, `/api/incidents` | Active calls, history, stats, CSV export |
| Rules and dispatch | `/api/rules`, `/api/dispatch` | Classify, resolve property, select vendor, dispatch, acknowledge, escalate |
| Staff and softphone | `/api/staff`, `/api/voip` | Shifts, presence, device registration, tokens |
| Telephony webhooks | `/webhooks/vapi`, `/webhooks/twilio`, `/api/twilio` | Voice, SMS, status callbacks, outbound dispatch calls |
| External operator | `/api/operator` | Contract for third-party voice agents |
| Billing and usage | `/api/billing`, `/api/usage` | Per-location base fee plus AI minutes |
| Wake Analyzer | `/api/wake-analyzer` | Upload, validate, execute, history |

## Known limitations

- Staff presence, active shifts, and in-flight Vapi call tracking are held in process memory. Running more than one instance requires moving them to Redis or PostgreSQL.
- `AIOperator.ts` is a state machine and tool interface with stubbed model calls. The Vapi and Realtime paths are the working integrations.
- `check_availability` and `answer_faq` return placeholder data until they are wired to property records and a knowledge base.
- Email dispatch is logged but not sent.
- There is no automated test suite for the TypeScript services yet. Wake Analyzer is verified against the fixtures in `test_data/`.
- The default session secret and bootstrap passwords are development values and must be replaced in any deployment.

## Author

Built by [Jonathan Guy](https://github.com/johnnyguy9), founder of [PointWake](https://pointwake.com).
