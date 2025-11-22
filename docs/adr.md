
# ADR 001: Context-Free Domain Boundary

*   **Status:** Accepted
*   **Date:** 2025-11-22
*   **Context:**
    Intelligence tools often suffer from "Logic Bleed," where business logic specific to one use case (e.g., Recruitment: "Is this pilot a newbie?") is baked into the persistence layer. This couples the database to a single application, making it brittle and difficult to use for other purposes (e.g., Spy Hunting, Fleet Analytics).
*   **Decision:**
    **Cynosure will function strictly as a Mirroring Engine.**
    *   It will store only "Hard Facts" derived directly from CCP's ESI (Entity Information, History, Statistics).
    *   It will **not** contain derived status flags, subjective labels, or application-specific enums (e.g., `is_recruit`, `is_spy`, `dropout_status`).
    *   All interpretation of data must occur in the Client Application (e.g., *Apostle*), not the Storage Service.
*   **Consequences:**
    *   **Positive:** The database remains pure and reusable for future tools (*Oracle*). Schema migrations are only required when ESI changes, not when business rules change.
    *   **Negative:** Client applications must perform more complex queries or local processing to derive insights (e.g., calculating "Dropout" status at runtime rather than reading a column).

# ADR 002: Postgres-Native Infrastructure

*   **Status:** Accepted
*   **Date:** 2025-11-22
*   **Context:**
    The system requires a durable job queue to manage ESI rate limits and ingestion backlogs. Standard industry practice often suggests Redis/Valkey. However, the target deployment environment is a constrained VPS (2vCPU/4GB RAM), and the expected throughput is moderate (<500 ops/sec). Introducing an external K/V store increases operational complexity and RAM overhead.
*   **Decision:**
    **Cynosure will use PostgreSQL for both Data Persistence and Job Queues.**
    *   Queues will be implemented as typed tables (`name_resolution_jobs`, `character_sync_jobs`).
    *   Concurrency will be managed using the `FOR UPDATE SKIP LOCKED` pattern to ensure atomic job claiming by workers.
    *   JSONB payloads in queues are prohibited; tables must be strictly typed to enforce schema validity at the ingress point.
*   **Consequences:**
    *   **Positive:** drasitcally simplified deployment (Single Container/Process). ACID transactional safety for job state. Zero network overhead between "Data" and "Queue".
    *   **Negative:** Increased write load on the Primary Database.
    *   **Mitigation:** Aggressive Autovacuum settings must be configured for queue tables to prevent bloat from high churn (Insert/Delete cycles).

# ADR 003: Recursive Inline Resolution (Data Integrity)

*   **Status:** Accepted
*   **Date:** 2025-11-22
*   **Context:**
    The schema mandates Strict Foreign Keys. A `Character` cannot be inserted if their `CorporationID` does not exist in the `corporations` table. ESI ingestion is non-deterministic; we may encounter a Corporation ID for the first time while processing a Character. A "Queue-and-Wait" approach (queuing the Corp fetch and pausing the Char fetch) introduces deadlock risks and complexity.
*   **Decision:**
    **Ingestion Workers will perform Synchronous Recursive Resolution.**
    *   When a dependency (Corp/Alliance) is missing, the Worker is authorized to pause the current transaction and fetch the dependency immediately from ESI.
    *   Insertion Order is strictly Bottom-Up: `Alliance` -> `Corporation` -> `Character`.
    *   "Stub" records (placeholder IDs with no data) are prohibited.
*   **Consequences:**
    *   **Positive:** Absolute Referential Integrity. No "Ghost Pointers." No complex "Pending" states.
    *   **Negative:** Higher latency for the *first* ingestion of a Character in a previously unknown Corporation (3 sequential API calls).
    *   **Mitigation:** This latency is negligible compared to the long-term value of data integrity. Caching ensures this only happens once per entity.

# ADR 004: Ledger-Based State (Observation Model)

*   **Status:** Accepted
*   **Date:** 2025-11-22
*   **Context:**
    ESI provides "State at Rest" (Current Corp, Current Sec Status), not an Event Stream. We need to track changes over time (e.g., "When did their Security Status drop?"). Overwriting rows destroys history.
*   **Decision:**
    **Mutable State will be stored as an Insert-Only Ledger.**
    *   The `character_observation_ledger` table will store the full state snapshot on every detected change.
    *   The `characters` table (Identity) will contain a `headUuid` pointer to the most recent Ledger entry for O(1) current-state lookups.
    *   `lastEtag` will be stored on the Identity table to allow short-circuiting (304 Not Modified) before querying the heavy Ledger.
*   **Consequences:**
    *   **Positive:** Perfect audit trail. Time-travel queries are possible.
    *   **Negative:** High Write Amplification. Every detected change requires an Insert (Ledger) AND an Update (Identity Pointer).
    *   **Mitigation:** Requires specific indexing strategies. The Identity table must be kept lean to ensure the Pointer Update is fast.

# ADR 005: Code-First OpenAPI Contract

*   **Status:** Accepted
*   **Date:** 2025-11-22
*   **Context:**
    The system involves distinct services (*Cynosure*, *Apostle*, *Oracle*) communicating over the network. We require strict contracts to prevent integration breakages. Hand-writing YAML (OpenAPI Spec) is error-prone. gRPC requires heavy tooling that friction with the Deno/TypeScript ecosystem.
*   **Decision:**
    **Service Contracts will be defined via Zod and exported as OpenAPI.**
    *   **Server:** Hono + `@hono/zod-openapi` to define routes and validation.
    *   **Client:** `@hey-api/openapi-ts` to generate strict TypeScript Fetch clients from the Server's definition.
    *   Direct Database access across service boundaries is strictly prohibited.
*   **Consequences:**
    *   **Positive:** End-to-end Type Safety. Zero boilerplate. Native JSON/HTTP debuggability.
    *   **Negative:** Client generation step is required in the build pipeline.

# ADR 006: The SDE Strategy

*   **Status:** Accepted
*   **Date:** 2025-11-22
*   **Context:**
    To perform meaningful queries (e.g., identifying ships, systems, or NPC corps), Cynosure requires Static Data Export (SDE) data. Querying external APIs for static data (Ship Types, Solar Systems) during complex joins is performance-prohibitive.
*   **Decision:**
    **SDE Data will be hosted natively within the Postgres Database.**
    *   A separate schema (`sde`) will house static tables (e.g., `invTypes`, `mapSolarSystems`).
    *   This data is considered "Read-Only" by the application and is updated via external maintenance scripts (e.g., `pg_restore` from Fuzzwork dumps), not by the application itself.
*   **Consequences:**
    *   **Positive:** Enables high-performance SQL Joins (e.g., `JOIN sde.invTypes`).
    *   **Negative:** Increases Database backup size. Requires a maintenance process for EVE Expansion updates.