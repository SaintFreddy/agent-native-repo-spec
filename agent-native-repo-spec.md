# Agent-Native Repository Specification

Version: 0.1
Status: Draft
Audience: Engineering teams building codebases optimized for AI-assisted development

## 1. Purpose

This specification defines a repository design optimized for safe, smooth, high-quality AI-assisted software development at scale.

The repository is treated as an operating environment for bounded autonomous work. The architecture must make the correct change path obvious, the unsafe path difficult, and the verification path local and fast.

The target outcome is not merely "modular code." The target outcome is predictable edit locality:

- Most tasks map to one bounded capability.
- Most changes are completed inside one capability unit.
- Cross-boundary work is explicit, typed, and reviewable.
- The repository continuously generates compressed context for both humans and agents.

This document is opinionated by design. It favors explicitness over cleverness, local reasoning over global reasoning, and enforceable rules over tribal knowledge.

## 2. Design Goals

An implementation conforming to this specification should provide the following:

1. Bounded reasoning
   - A feature change should usually require understanding one capsule, one contract surface, and one verification path.
2. Low ambiguity
   - For any behavior, there should be an obvious owner and an obvious place to edit it.
3. Mechanical safety
   - Architectural rules should be enforced with tooling, not only conventions.
4. Context compression
   - The repository should generate machine-readable summaries so agents do not start from raw source alone.
5. Local verification
   - Each capsule should expose fast, targeted tests and fixtures.
6. Durable agent compatibility
   - The system should work with multiple coding agents without relying on fragile prompt-only workflows.
7. Human maintainability
   - The repository must remain understandable and productive for human engineers.

## 3. Non-Goals

This specification does not require:

- microservices
- multiple repositories
- framework-specific patterns
- total elimination of shared code
- total elimination of cross-capsule communication
- full code generation

This specification explicitly rejects architecture decisions made only to "look modular" when they increase tracing cost, operational burden, or dependency ambiguity.

## 4. Core Concepts

### 4.1 Capsule

A capsule is the primary unit of change, ownership, reasoning, and verification.

A capsule owns one business capability end to end. It may include:

- domain rules
- application use cases
- contracts
- adapters
- background jobs
- UI state and presentation logic specific to that capability
- tests
- machine-readable metadata

A capsule is not merely a folder. It is a bounded capability with declared rules.

### 4.2 App Shell

An app shell is a thin runtime-specific assembly layer, such as:

- web frontend
- public API
- admin API
- worker process
- CLI

App shells compose capsules and platform services. They must not become alternate homes for business logic.

### 4.3 Platform Module

A platform module provides reusable infrastructure or cross-cutting services, such as:

- auth
- database driver configuration
- queues
- telemetry
- storage
- feature flag clients

Platform modules may be depended on by capsules and app shells. Platform modules must not depend on capsules.

### 4.4 Contract

A contract is any explicit interface between bounded units, including:

- HTTP request/response schemas
- events
- RPC interfaces
- view models
- database query interfaces when intentionally exposed
- generated clients derived from source schemas

Contracts are first-class artifacts. They must be versioned, discoverable, and lintable.

### 4.5 Context Pack

A context pack is generated machine-readable metadata used by humans and agents to quickly understand a repository or capsule without scanning raw source.

Examples:

- capsule summary
- dependency graph
- owned resources map
- canonical entrypoints
- invariants
- impacted-by map
- recommended test commands

### 4.6 Change Budget

A change budget is a policy that limits the scope of routine changes.

Examples:

- no more than 2 capsules touched for a routine feature
- no direct edits to more than 1 app shell for a standard business change
- changes affecting 3 or more contracts require architecture review

The goal is not bureaucracy. The goal is early detection of poor boundaries.

## 5. Architectural Principles

### 5.1 Design for Local Comprehension

Local comprehension is the primary optimization target. The architecture should make it possible to reason about a change from the smallest relevant bounded unit outward.

### 5.2 Prefer Capability Boundaries Over Technical Layers

Do not organize the whole repository only by technical layer such as `controllers`, `services`, `repositories`, and `components` at the top level. That pattern makes many tasks span large regions of the codebase.

Prefer capability-first organization:

- checkout
- billing
- catalog
- identity

Layering should exist within a capsule, not replace it.

### 5.3 Explicit Ownership

Every table, queue, event, cache namespace, and external integration must have a clear owner. Shared ownership is allowed only when explicitly documented and technically justified.

### 5.4 Explicit Public Surfaces

Capsules must expose small, obvious public entrypoints. Importing internal files across capsule boundaries is forbidden.

### 5.5 Side Effects at the Edge

Business rules should be pure or close to pure where possible. Side effects such as HTTP, database access, queue publication, and file storage should be contained in adapters or application orchestration layers.

### 5.6 Contracts Over Reach-Through

Cross-capsule interactions should happen through contracts, not direct data access or private imports.

### 5.7 Machine-Readable First

If a rule matters to correctness or autonomy, it should be represented in a machine-readable form whenever feasible.

### 5.8 Boring Is Good

Avoid patterns that are hard for tooling and agents to follow:

- heavy reflection
- implicit runtime wiring
- convention-only dispatch
- deep inheritance chains
- hidden global state
- magic imports
- excessive metaprogramming

## 6. Recommended Repository Topology

The repository should follow a shape close to the following:

```text
/apps
  /web
  /api
  /worker

/capsules
  /checkout
  /billing
  /catalog

/platform
  /auth
  /db
  /queue
  /telemetry

/contracts
  /http
  /events
  /generated

/maps
  repo-map.json
  dependency-graph.json
  context-packs/

/tooling
  /context-compiler
  /lint-rules
  /codegen

/docs
  agent-repo-spec.md
  architecture/

/AGENTS.md
```

Equivalent names are acceptable if the semantics remain consistent.

## 7. Capsule Layout

Each capsule should follow a standardized internal layout.

Recommended form:

```text
/capsules/<capsule-name>
  manifest.yaml
  README.md
  AGENTS.md
  /domain
  /use_cases
  /contracts
  /adapters
  /ui
  /tests
  /fixtures
```

### 7.1 Required Capsule Files

Each capsule must contain:

- `manifest.yaml`
  - Source of truth for machine-readable capsule metadata.
- `README.md`
  - Human-oriented overview of purpose, boundaries, and workflows.
- `AGENTS.md`
  - Concise instructions for coding agents operating inside the capsule.
- `tests/`
  - Fast local verification entrypoints.

The exact implementation language and subfolders may vary, but the contract, ownership, and verification requirements remain mandatory.

### 7.2 Capsule Responsibilities

A capsule is responsible for:

- owning a business capability
- declaring its public entrypoints
- declaring what it depends on
- declaring what resources it owns
- defining invariants
- exposing how to test its behavior
- documenting allowed side effects

### 7.3 Capsule Size Guidance

Capsules should be small enough that a feature change usually stays local, but large enough to preserve coherent business ownership.

Suggested heuristics:

- a capsule should represent one meaningful business capability
- a capsule should not exist solely for code reuse
- if a capsule is routinely changed together with another capsule, the boundary may be wrong
- if a capsule requires more than a few entrypoints for common tasks, its public surface may be too large

There is no fixed line-count rule. Split by concept and change pattern, not by file length alone.

## 8. Capsule Manifest Specification

Each capsule must provide a `manifest.yaml` with machine-readable metadata.

### 8.1 Required Fields

The following fields are required:

- `name`
- `purpose`
- `owners`
- `risk_tier`
- `public_entrypoints`
- `depends_on`
- `owned_resources`
- `contracts`
- `invariants`
- `allowed_side_effects`
- `test_commands`
- `change_budget`

### 8.2 Recommended Fields

The following fields are recommended:

- `upstream_consumers`
- `downstream_dependencies`
- `runtime_entrypoints`
- `generated_artifacts`
- `common_change_patterns`
- `related_capsules`
- `open_risks`
- `service_level_expectations`
- `data_retention_notes`

### 8.3 Example Manifest

```yaml
name: checkout
purpose: Convert a validated cart into a submitted order.
owners:
  - commerce-team
risk_tier: high
public_entrypoints:
  - path: use_cases/submit_order.ts
    kind: command
  - path: contracts/http/submit-order.yaml
    kind: http
depends_on:
  capsules:
    - pricing
    - inventory
  platform:
    - db
    - queue
owned_resources:
  tables:
    - orders
    - order_items
  queues:
    - order-submissions
  cache_keys:
    - checkout:cart-summary
contracts:
  exports:
    - contracts/http/submit-order.yaml
    - contracts/events/order-submitted.yaml
  consumes:
    - ../pricing/contracts/http/quote-price.yaml
invariants:
  - Orders must be idempotent by client submission key.
  - Submitted totals must be represented as Money.
  - Inventory must be reserved before payment capture is requested.
allowed_side_effects:
  - postgres
  - queue:order-submissions
  - telemetry
test_commands:
  - npm run test -- checkout.unit
  - npm run test -- checkout.contract
change_budget:
  max_capsules_touched: 2
  max_contracts_changed: 1
```

### 8.4 Manifest Semantics

The manifest is the capsule constitution. It must be:

- validated in CI
- consumable by tooling
- reviewed when boundaries change
- updated with any meaningful architectural change

The manifest must be treated as a maintained artifact, not stale documentation.

## 9. Allowed Dependency Directions

The default allowed dependency graph is:

- app shells may depend on capsules, platform modules, and shared contracts
- capsules may depend on:
  - their own internals
  - platform modules
  - shared contracts
  - other capsules only through declared public entrypoints or contracts
- platform modules may depend on other platform modules and shared contracts
- contracts may depend on neutral primitives only

The following are forbidden by default:

- capsule A importing capsule B internals
- platform depending on capsule code
- app shell business logic depending on multiple capsule internals
- direct cross-capsule table access
- shared utility packages becoming alternate business logic homes

These rules should be enforced through import linting, build checks, or package boundaries.

## 10. Public Surface Rules

Each capsule must expose a minimal public API.

Allowed public surfaces:

- command handlers
- query handlers
- typed interfaces
- contract files
- generated clients derived from source contracts

Forbidden public surface patterns:

- direct import of internal helpers
- wildcard exports of entire capsule internals
- exposing persistence internals as the default integration surface
- exposing framework-specific internals as the capsule interface

The public surface should be stable, typed, and small.

## 11. Ownership Rules

### 11.1 Resource Ownership

Every resource must have exactly one primary owner capsule:

- database tables
- queues and topics
- caches and key prefixes
- scheduled jobs
- external API integrations
- feature flags

### 11.2 Cross-Capsule Access

Cross-capsule access must happen through one of the following:

- synchronous contract call
- asynchronous event contract
- replicated read model explicitly designated for shared consumption
- generated client bound to a declared public contract

Direct write access to another capsule's storage is forbidden.

Direct read access is also forbidden by default. It may be allowed only if:

- it is declared in both capsule manifests
- it is linted and reviewable
- the data is intentionally published as a read model

### 11.3 Shared Resources

If a resource is truly shared, the repository must declare:

- the owning authority
- the allowed consumers
- mutation rules
- migration rules
- audit expectations

Truly shared resources should be rare.

## 12. App Shell Rules

App shells exist to compose runtime behavior, not to own domain logic.

App shells may contain:

- route registration
- dependency wiring
- authentication and request context setup
- serialization and response formatting
- page composition
- startup configuration

App shells must not contain:

- business rules
- pricing logic
- workflow orchestration beyond capsule handoff
- policy decisions that belong to a capsule
- query logic that bypasses capsule ownership

If app shell logic grows materially, it should migrate into a capsule or platform module.

## 13. Frontend and Backend Design

### 13.1 Recommended Topology

Use separate deployable applications in the same repository when practical:

- frontend app shell
- backend API shell
- worker shell

Keep them in one monorepo unless organizational reality requires otherwise.

### 13.2 Shared Elements

Share:

- contracts
- neutral domain primitives
- generated clients
- schema-derived types when stable and reviewable

Do not blindly share:

- business logic with hidden runtime assumptions
- UI-specific state handling
- persistence logic
- framework-coupled code

### 13.3 Frontend Rules

Frontend components should remain thin.

Push the following into capsule-local state or use-case layers:

- async workflow orchestration
- validation rules
- state transitions
- derived business behavior
- action eligibility rules

Avoid burying critical domain logic inside component trees, hook chains, or page files.

### 13.4 Backend Rules

Backend capsules should own:

- persistence behavior
- privileged workflow orchestration
- policy enforcement
- durable state changes
- emitted events

Backends should expose explicit contracts to frontends and other consumers.

## 14. Contracts

Contracts are first-class and must be managed explicitly.

### 14.1 Contract Types

Supported contract classes include:

- HTTP schemas
- event schemas
- RPC definitions
- typed command/query interfaces
- read model definitions

### 14.2 Contract Source of Truth

Each contract must have one canonical source artifact.

Generated clients or types must reference the canonical contract source and be stored in a dedicated generated area that tools can de-prioritize for search and retrieval.

### 14.3 Versioning

Contracts must follow explicit compatibility rules:

- additive changes are preferred
- breaking changes require version bump and migration notes
- deprecation windows should be documented
- consumers must be discoverable through generated maps

### 14.4 Contract Discovery

The repository must provide a generated index of:

- all contracts
- owners
- consumers
- versions
- compatibility notes

## 15. Business Logic Placement

Business logic belongs in capsules, usually under `domain/` or `use_cases/`.

Business logic must not be primarily implemented in:

- routes
- controllers
- page files
- React components
- ORM model classes
- migration scripts
- test utilities

If business logic is split between framework files and utility helpers, agents and humans will both make worse edits.

## 16. Testing Model

Testing must mirror the reasoning model of the repository.

### 16.1 Required Test Layers

Each capsule should expose:

- unit tests for domain logic
- contract tests for public surfaces
- workflow tests for important end-to-end use cases inside the capsule
- fixture-backed regression tests for critical paths

### 16.2 Local Verification

Each capsule must define fast local test commands in its manifest.

Target qualities:

- runs in seconds, not minutes
- does not require the whole repository unless truly necessary
- can be invoked automatically based on changed files

### 16.3 Fixture Packs

Each capsule should maintain realistic fixtures that represent:

- standard paths
- edge cases
- failure cases
- historical regressions

Fixture packs should be replayable and deterministic.

### 16.4 End-to-End Tests

Repository-wide end-to-end tests remain useful, but they are not a substitute for capsule-local verification.

The architecture should not force routine verification to depend on the heaviest test layer.

## 17. Context Compiler

An agent-native repository should include a context compiler.

The context compiler is a toolchain that scans the repository and emits compressed context artifacts.

### 17.1 Required Outputs

The compiler should generate:

- `maps/repo-map.json`
- `maps/dependency-graph.json`
- `maps/context-packs/<capsule>.json`
- `maps/contracts-index.json`
- `maps/ownership-index.json`
- `maps/change-impact-rules.json`

### 17.2 Capsule Context Pack Contents

Each capsule context pack should include:

- purpose
- owners
- risk tier
- public entrypoints
- direct dependencies
- owned resources
- invariants
- typical change patterns
- recommended tests
- known pitfalls
- contract surfaces
- historical hotspots

### 17.3 Refresh Rules

Context packs must be refreshed when:

- a manifest changes
- a contract changes
- a public surface changes
- ownership changes
- significant dependency changes occur

Stale context should fail CI or trigger a regeneration step.

## 18. Root AGENTS.md

The repository must include a root `AGENTS.md`.

The root `AGENTS.md` should be short and operational. It should not restate the entire specification. It should tell agents how to navigate and comply with the spec.

Recommended contents:

- read the relevant capsule `manifest.yaml` first
- do not import capsule internals across boundaries
- run capsule-local tests before broad tests
- update context packs when public surfaces change
- respect ownership and change budgets
- escalate to architecture review when scope exceeds allowed limits

Per-capsule `AGENTS.md` files should contain local instructions only.

## 19. Enforcement

Architectural intent must be mechanically enforced.

### 19.1 Required Enforcement Layers

Implement enforcement using some combination of:

- import boundary linting
- manifest schema validation
- contract validation
- ownership conflict checks
- generated context freshness checks
- test selection rules
- forbidden path checks
- build graph validation

### 19.2 Change Budget Enforcement

Routine CI should detect when a change exceeds normal edit locality.

Examples:

- touches more than 2 capsules
- changes more than 1 public contract
- modifies both app shell and platform internals without an owning capsule change
- edits another capsule's owned resource definitions

The response may be:

- soft warning
- architecture review required
- merge blocked until boundary decision is made

### 19.3 Documentation Freshness

Changes to the following should require matching metadata updates:

- public entrypoints
- owned resources
- invariants
- contract exports
- test commands

If metadata is stale, the repository is lying to the agent.

## 20. Change Workflow

The standard change workflow should be:

1. Identify the owning capsule.
2. Read that capsule's `manifest.yaml`.
3. Read the capsule `AGENTS.md` and relevant context pack.
4. Confirm whether the request fits within the local change budget.
5. Edit within capsule boundaries.
6. Update contracts and metadata if public behavior changed.
7. Run capsule-local verification first.
8. Regenerate context artifacts if required.
9. Run broader tests only if the change crosses declared boundaries.

This workflow should be reflected in both human docs and automation.

## 21. Architecture Review Triggers

The following conditions should trigger architecture review:

- routine tasks repeatedly touch the same pair or trio of capsules
- a capsule becomes the owner of unrelated concepts
- a capsule requires frequent app shell-specific logic forks
- cross-capsule direct data access is repeatedly requested
- a shared utility package accumulates business logic
- common changes exceed the normal change budget
- a public surface becomes too large to reason about locally

The architecture review should ask:

- Is the boundary wrong?
- Is the ownership model wrong?
- Is a missing contract causing reach-through?
- Is a platform concern leaking into the capability layer?

## 22. Generated Code Rules

Generated artifacts are allowed, but they must be isolated and controlled.

Rules:

- generated code must live in dedicated generated paths
- generated artifacts must reference their source contracts
- editing generated files manually is forbidden
- search and retrieval tooling should deprioritize generated artifacts by default
- the canonical source must remain small and reviewable

Generated code should reduce drift, not create more noise.

## 23. Observability and Runtime Mapping

Production behavior should be traceable by capsule.

Recommended practices:

- tag logs, traces, and metrics with capsule identity
- map queues, jobs, and endpoints back to capsule ownership
- connect runtime alerts to capsule owners
- publish dashboards by capability rather than only by infrastructure

This helps agents and humans connect production evidence to the correct code boundary.

## 24. Security and Compliance Boundaries

Capsules that handle sensitive workflows should declare:

- data classification
- privileged operations
- audit requirements
- retention expectations
- approval-sensitive code paths

High-risk capsules may require:

- stricter review rules
- narrower public surfaces
- additional contract validation
- stronger fixture coverage

Risk should be visible in the manifest and context pack.

## 25. Naming Rules

Naming must aid navigation.

Recommended conventions:

- capsule names are business nouns or verb-noun capabilities
- public entrypoints use action-oriented names
- contract names describe business intent, not transport trivia
- platform modules use infrastructure-oriented names
- avoid ambiguous names like `utils`, `core`, `shared`, and `common` unless the scope is tightly defined

The repository should read like a map of business capabilities, not a list of framework habits.

## 26. Anti-Patterns

The following are common failure modes and should be treated as violations or warning signs:

- giant `shared` packages that accumulate business logic
- app shells with hidden policy and orchestration
- cross-capsule imports into internal files
- direct database reads across ownership boundaries
- domain logic embedded in UI components or route handlers
- architecture docs that are not enforced or are consistently stale
- microservices introduced to reduce local file count while increasing distributed complexity
- splitting capsules only by code size, not by capability
- generated artifacts mixed with hand-authored source
- changes that routinely require broad global search to locate behavior

## 27. Success Metrics

Teams adopting this specification should measure whether it is actually improving change quality.

Suggested metrics:

- median number of capsules touched per feature
- median number of files touched per routine change
- percentage of changes completed within one capsule
- test runtime for capsule-local verification
- frequency of architecture review trigger conditions
- frequency of stale metadata failures
- defect rate from cross-boundary regressions
- time-to-orient for a new engineer or coding agent

The goal is not perfect scores. The goal is trend visibility.

## 28. Adoption Strategy

This specification can be adopted incrementally.

### Phase 1: Visibility

- identify candidate capsules
- add ownership maps
- add root `AGENTS.md`
- create initial manifests for high-change areas

### Phase 2: Boundary Definition

- move business logic out of shells and framework files
- create explicit public entrypoints
- establish contract sources of truth
- isolate generated code

### Phase 3: Enforcement

- add import boundary linting
- validate manifests in CI
- add context compilation
- enforce change budget warnings

### Phase 4: Optimization

- add hotspot detection
- improve fixture packs
- add automated impact analysis
- refine capsule splits based on change history

Do not attempt a full rewrite to reach compliance. Improve the highest-churn and highest-risk areas first.

## 29. Minimum Compliance Checklist

A repository may be considered minimally compliant when all of the following are true:

- business capabilities are organized into explicit capsules or equivalent bounded units
- each capsule has a validated manifest
- cross-capsule internals imports are blocked
- app shells are thin and do not own business logic
- public contracts are explicit and discoverable
- ownership of tables, queues, and integrations is declared
- each capsule has fast local tests
- a root `AGENTS.md` exists
- context artifacts are generated and refreshed
- generated code is isolated

## 30. Strong Compliance Checklist

A repository may be considered strongly compliant when all of the following are true:

- routine work usually touches one capsule
- cross-capsule work flows through explicit contracts
- direct cross-capsule data access is absent or rare and declared
- context packs are trusted and current
- CI enforces metadata freshness
- production observability maps back to capsule ownership
- recurring cross-boundary changes trigger architecture review
- shared packages remain small and stable
- fixture packs cover the dominant failure modes of critical capsules

## 31. Appendix A: Example Root AGENTS.md

```md
# Agent Instructions

Read the owning capsule `manifest.yaml` before editing code.
Stay inside the owning capsule unless the manifest and contract surfaces require otherwise.
Do not import another capsule's internals.
Run capsule-local tests before broad test suites.
Update manifests and context packs when public behavior, ownership, or invariants change.
If a routine change touches more than 2 capsules, stop and treat it as an architecture problem.
```

## 32. Appendix B: Example Capsule README Template

```md
# <capsule-name>

## Purpose
<one paragraph>

## Owns
- tables:
- events:
- integrations:

## Public Entrypoints
- commands:
- queries:
- contracts:

## Invariants
- ...

## Common Tasks
- ...

## Test Commands
- ...
```

## 33. Appendix C: Decision Rule Summary

When making an architectural decision, prefer the option that:

- reduces the number of plausible files for a routine change
- preserves single ownership of business behavior
- keeps business rules out of framework glue
- exposes a smaller public surface
- improves local verification
- produces better machine-readable context

Reject the option that:

- increases hidden coupling
- shifts complexity into tracing and coordination
- requires agents to infer too much from conventions
- makes the repository lie about ownership or invariants

## 34. Final Doctrine

Design the repository so that a coding agent can usually:

- identify one owning capsule
- read one manifest
- consult one contract surface
- edit within one bounded context
- run one local verification path
- prove what changed

When that is true, AI-assisted development becomes less improvisational and more operationally reliable.
