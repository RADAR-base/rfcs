---
RFC: 0010
Title: Relationship-based authorization with Ory Keto and Oathkeeper
Author(s): Yatharth Ranjan (@yatharthranjan)
Status: Draft
Created: 2026-12-17
Updated: 2026-12-23
Discussion: See the pull request for this RFC
---

Summary
-------

Move the authorization decision of RADAR-base out of access tokens and into [Ory Keto](https://www.ory.sh/docs/keto), and put [Ory Oathkeeper](https://www.ory.sh/docs/oathkeeper) in front of the APIs as a thin gateway. The eight roles and forty permissions of `radar-auth` keep their meaning. Every deployment stays on today's behaviour until its operator switches, and can switch back with one setting.

Motivation
----------

RADAR-base already uses Ory Kratos for identities and Ory Hydra for OAuth 2.0. Authorization is still done by `radar-auth`: ManagementPortal writes a user's roles into the access token, and every service evaluates them with a permission matrix compiled into the library. This has four costs.

1. **Changes to roles are slow to take effect.** A role that is removed stays valid until the token expires.
2. **Tokens grow with the number of roles.** A user with roles in many projects carries all of them in every request.
3. **Permissions cannot express new relationships.** Anything beyond "role in organization or project" needs a new role, a new library release and an upgrade of every service.
4. **Every service repeats token verification.** Each one needs the issuer, the keys and the library, in a version that matches the others.

Keto stores relationships and answers "may this subject do this to this object" from one model. Oathkeeper authenticates once at the edge. Both belong to the stack that RADAR-base already runs.

Non-Goals
---------

- Changing what any of the existing roles may do.
- Replacing Kratos or Hydra, or changing how users sign in.
- Removing roles from access tokens. The `token` and `shadow` backends use them, and they make switching back possible.
- Evaluating every permission at the gateway. Many ManagementPortal routes name the project only in the request body. [RFC 0011](0011-gateway-decided-authorization.md) proposes moving the project-scoped checks of `radar-platform-backend` to the gateway.
- Protecting Kafka, the databases or other non-HTTP interfaces.

Guide-level explanation
-----------------------

### For users

Nothing changes. The same people can do the same things in the same screens.

### For developers

Code that asks `radar-auth` for a decision does not change. `AuthorizationOracle` gets a second implementation that asks Keto, and configuration selects which one is used:

| Backend | Who decides | Use |
|---|---|---|
| `token` (default) | Roles in the token, as today | Existing deployments |
| `shadow` | Roles in the token; Keto is asked as well and differences are logged | Checking a deployment before switching |
| `keto` | Keto | After shadow mode shows no differences |

New services should not depend on `radar-auth`. They verify the short-lived identity token issued by Oathkeeper and ask Keto directly, as `radar-platform-backend` does in this proposal. `radar-commons-keto` (radar-commons 1.3.0) provides the Keto clients for this: `KetoReadClient` for checks, batch checks and listing relationships, and `KetoWriteClient` for writing them. `radar-commons-kotlin` adds `ClientCredentialsTokenSource`, a cached client credentials token for calls between services. `radar-auth` and `radar-platform-backend` will move to these shared clients once radar-commons 1.3.0 is released.

### For operators

Two optional Helm charts, `radar-keto` and `radar-oathkeeper`, are added and are disabled by default. An upgrade that ignores them behaves as before. To adopt the change: install Keto, let ManagementPortal fill it, run in shadow mode, then switch.

Reference-level design
----------------------

### Architecture

```mermaid
flowchart LR
  C[UIs and apps] -->|Hydra access token| O[Oathkeeper]
  O -->|same token| MP[ManagementPortal]
  O -->|signed id_token| PB[platform-backend]
  O --> K[Kratos public API]
  MP -->|check| KR[(Keto read)]
  PB -->|check| KR
  MP -->|write relationships| KW[(Keto write)]
  PB -->|client credentials, through Oathkeeper| PB
```

Oathkeeper is deliberately thin in this RFC. It decides which routes exist and who is calling. Services decide whether the caller may do what they ask. RFC 0011 builds on this and moves the project-scoped decisions of `radar-platform-backend` to the gateway; ManagementPortal is unchanged by it.

- Routes that match no rule return 404. The Kratos admin and registration APIs and the ManagementPortal webhooks have no rule and are reachable only inside the cluster.
- Requests to ManagementPortal pass through with their token. ManagementPortal keeps validating it, so calls that do not pass the gateway remain protected.
- Requests to `radar-platform-backend` must carry a valid Hydra token. Oathkeeper replaces it with a short-lived, signed `id_token`. Services verify its signature, issuer and audience, so a request that bypasses the gateway is rejected.
- Rules are stored in one file per area, so a deployment can add its own without editing the shipped ones.

### Data model

Object names are those already used in `EntityDetails`, so no new identifiers are introduced. There is one `Platform` object, named `radar`.

| Namespace | Relations |
|---|---|
| `Platform` | `sys_admins` |
| `Organization` | `admins`, `projects` |
| `Project` | `platform`, `organization`, `admins`, `owners`, `affiliates`, `analysts` |
| `User` | `organizations`, `projects` |
| `Subject` | `project`, `former_projects`, `self` |
| `Source` | `subject`, `project` |

Each permission is a Keto permit with the same name, for example `SUBJECT_READ`. The Keto model is written in the Ory Permission Language and generated from the `radar-auth` permission matrix with `./gradlew :radar-auth:generateKetoOpl`. A test fails when the generated file and the matrix differ, so there is one source of truth.

The subject of a check is the `user_name` claim of the token, or `sub` if that claim is absent.

### Decision flow

The Keto-backed oracle takes these steps:

1. The OAuth scope check is unchanged.
2. Client-credentials tokens are allowed on the basis of their scope, as today.
3. `Platform:radar` is checked, which covers system administrators.
4. The entity itself is checked.
5. Anything else, including an error or timeout from Keto, is denied.

Decisions are not cached, so a removed role takes effect once its relationship has been deleted from Keto.

Filtered lists, such as the projects a user may see, are answered from Keto too. One platform check settles system administrators. For anyone else, every organization and project of the installation is checked, with bounded concurrency. Scope checks (does the caller hold a permission anywhere) use the same lookup, and ManagementPortal makes one before many of its requests, including requests for a single entity. For callers who are not system administrators, the cost of these requests therefore grows with the size of the installation (see Performance and Open questions).

Two decisions do not use the oracle and stay on token roles in every mode: administrative endpoints guarded by a fixed role, and client credentials tokens, which are allowed on the basis of their scope (step 2).

In shadow mode the token decides. The Keto answer is awaited for at most 200 ms. Differences are logged as `authz_shadow_mismatch` and failures as `authz_shadow_error`.

### Writing relationships

Each namespace has exactly one writer. ManagementPortal owns all namespaces above, because it owns the underlying data.

When an organization, project, role, subject or source changes, ManagementPortal records a marker in the table `keto_sync_queue` in the same database transaction. A relay reads the markers with `FOR UPDATE SKIP LOCKED`, compares the wanted relationships of that object with those in Keto, and applies the difference through `PATCH /admin/relation-tuples`. A rolled-back transaction therefore never reaches Keto, and a Keto outage delays updates instead of losing them.

A full comparison runs every night. A system administrator can start one with `POST /api/admin/keto/resync`.

### Configuration

| Component | Setting | Default |
|---|---|---|
| ManagementPortal | `managementportal.authorization.backend` | `token` |
| ManagementPortal | `managementportal.authorization.keto.readUrl` | unset |
| ManagementPortal | `managementportal.authorization.keto.writeUrl` | unset; nothing is written |
| radar-jersey services | `AUTH_AUTHORIZATION_BACKEND` | `token` |
| radar-jersey services | `AUTH_KETO_READ_URL` | unset |

A service that is set to `shadow` or `keto` without a read URL does not start.

### Project status

Projects get an explicit life cycle: `PLANNING`, `ONGOING`, `FOLLOW_UP`, `ENDED` and `ARCHIVED`. New participants can enrol only while a project is `ONGOING`. The migration sets existing projects that have no status, or are in planning, to `ONGOING`, so enrolment in running studies continues.

### radar-platform-backend

`radar-platform-backend` is new, so it uses the target design only. It requires Oathkeeper and Keto and has no token mode. Calls between its services use Hydra client credentials. If Keto cannot be reached it answers 503 instead of 403, so clients can tell an outage from a refusal.

### Performance

The change adds one hop through Oathkeeper and one or two Keto checks per request for a single entity. In ManagementPortal, lists and scope checks of callers who are not system administrators make one check per organization and project (see Decision flow). It was measured against the current design; all services ran in containers on one workstation with 6 CPUs. The figures compare the two designs with each other. They do not predict the latency of a cluster.

Each figure is the median of three runs of 8 seconds; no run returned an error. "Old" is the current design, where each service checks roles carried in the token. "New" is the design in this RFC. Throughput is requests per second; latencies are in milliseconds.

**ManagementPortal**, with authorization in token mode (old) and Keto mode (new):

| Endpoint | Callers | Old req/s | New req/s | Old p50 / p95 | New p50 / p95 |
|---|---|---|---|---|---|
| Get one project | 1 | 242 | 167 | 3.8 / 5.7 | 5.5 / 8.0 |
| Get one project | 5 | 1077 | 558 | 4.3 / 7.0 | 8.5 / 12.7 |
| List projects | 5 | 1011 | 820 | 4.5 / 6.9 | 5.1 / 9.9 |
| List projects (system administrator) | 5 | 285 | 265 | 17.1 / 22.3 | 16.0 / 24.7 |
| Get one subject | 1 | 162 | 113 | 6.0 / 7.5 | 8.3 / 11.4 |
| Get one subject | 5 | 677 | 336 | 6.8 / 9.3 | 12.9 / 26.5 |
| List subjects | 5 | 157 | 156 | 29.7 / 36.2 | 31.0 / 37.4 |

At a steady 20 requests per second, the medians of the two designs were within 2 ms of each other. The ManagementPortal figures will be measured again with a caller who is not a system administrator, in an installation with many projects, since lists and scope checks now ask Keto. During one run the p99 of the administrator's project list rose to 288 ms, against 24 ms in token mode.

**radar-platform-backend**, listing projects through the delegate API. Under the old design the delegate verifies the token itself. Under the new design the request passes through Oathkeeper and the delegate asks Keto. The installation has 50 projects. Caller A has a role in 1 project, and caller B has a role in all 50. Each was measured with a downstream service answering at once ("0 ms") and after 20 ms ("20 ms"), which is closer to a real database:

| Downstream | Callers | Old (all 50 projects) | New, caller A (1 project) | New, caller B (50 projects) |
|---|---|---|---|---|
| 0 ms | 1 | 223 req/s, p50 4.2 | 81 req/s, p50 10.2 | 44 req/s, p50 22.3 |
| 0 ms | 20 | 1044 req/s, p50 18.9 | 405 req/s, p50 46.4 | 180 req/s, p50 106 |
| 0 ms | 150 req/s offered | p50 5.6, p95 177 | p50 10.4, p95 13.0 | p50 65, p95 119 |
| 20 ms | 1 | 33 req/s, p50 28.9 | 29 req/s, p50 34.0 | 21 req/s, p50 46.5 |
| 20 ms | 20 | 138 req/s, p50 146 | 296 req/s, p50 62.2 | 134 req/s, p50 146 |
| 20 ms | 150 req/s offered | p50 24.5, p95 101 | p50 35.2, p95 183 | 118 req/s reached, p50 1218 |

What this shows:

- A single check adds roughly 2 to 6 ms to the median at low load. When nothing downstream takes time, the peak throughput of a single read falls by about half. ManagementPortal itself is the bottleneck of its list endpoints, so those barely change.
- With a realistic downstream service, the new delegate handles more traffic than the old one. The gain comes from its rewrite, not from Keto.
- A caller with a role in many projects pays one Keto check per project. With 50 roles, the batched list keeps up with the old design at 20 concurrent callers, but saturated at about 120 requests per second when 150 were offered. Deployments where many users hold roles in many projects should measure this case before switching. System administrators are not affected: they are settled by the single platform check.

Memory use during the runs was 51 MiB for Keto and 89 MiB for Oathkeeper.

One rule follows from these measurements: **never check a list item by item in sequence.** The first version of the project list did, and was about ten times slower than the current design with 50 projects. It now makes one platform check. If that does not settle the answer, it reads the caller's own relationships, and checks only the projects they point to, using Keto's batch check API (ten checks per request, Keto's default `limit.max_batch_size`). An error reported for any item in a batch fails the whole request with 503 rather than denying that item. The cost therefore grows with the number of projects a caller has a role in, not with the number of projects in the installation.

### Failure modes

| Failure | Effect |
|---|---|
| Keto read API unavailable, `keto` backend | Requests are denied. Set the backend to `token` to recover |
| Keto read API unavailable, `shadow` backend | No change in decisions; errors are logged |
| Keto write API unavailable | Markers wait in the queue and are applied later |
| Relationships differ from the database | Repaired by the nightly or on-demand comparison |
| Oathkeeper unavailable | APIs behind the gateway are unreachable; run at least two replicas |

Compatibility and migration
---------------------------

The change is opt-in and backwards compatible for existing deployments. The API of `radar-auth` is extended and not broken.

Releases have to be published in this order: radar-commons 1.3.0, then `radar-auth`, then `radar-jersey`, ManagementPortal and `radar-platform-backend`, then container images and Helm charts, then RADAR-Kubernetes.

A deployment migrates as follows:

1. Install Keto with the generated model.
2. Set the Keto write URL in ManagementPortal.
3. Run a resync until it reports no differences.
4. Set the backend to `shadow` and watch for `authz_shadow_mismatch`.
5. Set the backend to `keto`.
6. Optionally, route external traffic through Oathkeeper. This step does not depend on the others.

To go back, set the backend to `token`. Roles remain in the tokens, so no data has to be restored.

Any intentional difference between the decisions of the two backends is listed in the parity test and in the release notes.

Alternatives considered
-----------------------

- **Do nothing.** This keeps the delay after role changes and the growth of tokens, and each new kind of relationship continues to need a library release.
- **Authorize at the gateway only.** This would need rules for hundreds of ManagementPortal routes, many of which name the project only in the body. Calls inside the cluster would be unprotected. RFC 0011 takes this up again for `radar-platform-backend` only, together with a gateway for calls inside the cluster.
- **Use Keto only for new relationships.** This is less work now, but leaves two permission systems to operate and reason about.
- **Replace `radar-auth` in all services at once.** This has the cleanest end state, but no gradual adoption and no simple way back.
- **Other engines, such as OpenFGA, SpiceDB or OPA.** They could express the same model. Keto was preferred because RADAR-base already runs two Ory components with the same configuration style and charts.

Operational considerations
--------------------------

- **Rollout:** per deployment, through the steps above. Both charts are installed only when enabled.
- **Feature flag:** the backend setting, per service.
- **Monitoring:** Keto and Oathkeeper can expose Prometheus metrics; the charts do not set up scraping yet. Watch Keto check latency and errors, Oathkeeper 5xx responses, the age of the oldest marker in `keto_sync_queue`, and the two shadow log messages.
- **Capacity:** every authorized request for a single entity becomes one or two Keto reads; lists and scope checks in ManagementPortal can make one per organization and project. Keto is stateless and scales horizontally on top of PostgreSQL.
- **Backup:** relationships are derived from the ManagementPortal database and can be rebuilt by a resync.
- **Rollback:** set the backend to `token`.

Security and privacy
--------------------

- **Fail closed.** Errors and timeouts deny access in `keto` mode.
- **Write access to Keto equals administrator access.** The write API has no authentication of its own. It must never be exposed outside the cluster, and network policies limit it to its writer.
- **Defence in depth.** Passing the gateway is never sufficient. ManagementPortal validates the original token, and the other services validate the token issued by the gateway.
- **Signing keys.** The private key of Oathkeeper can mint identities for `radar-platform-backend`. It is stored as a Kubernetes secret and has to be rotated like the other signing keys.
- **Personal data.** Keto stores usernames, subject identifiers, project names and source identifiers. It stores no health data, names or email addresses, unless a deployment uses an email address as a username. Its database needs the same access control, retention and deletion policy as the ManagementPortal database. Deleting a subject also deletes its relationships.
- **Logs.** Shadow messages contain identifiers and permissions, and no tokens.

Testing strategy
----------------

- **Parity test:** every role, permission, kind of entity and scope is evaluated by the token backend and by a real Keto instance, and the answers are compared. Accepted differences are listed explicitly.
- **Model test:** fails when the generated Keto model is out of date.
- **Synchronization tests:** create, change, delete, rollback, Keto outage and resync.
- **End-to-end test:** sign-in through Kratos and Hydra, then requests through Oathkeeper to ManagementPortal, in each of the three modes.
- **Chart tests:** lint, unit tests and checks of the gateway rules, including routes that must not be reachable.
- **Load test:** the comparison described under Performance.

Not yet tested: a complete installation on a multi-node cluster, including network policies and ingress. This should be done before the status of this RFC changes to Implemented.

Open questions
--------------

1. Filtered lists check every organization and project of the installation. Should they read the caller's own relationships first, as `radar-platform-backend` does, so the cost grows with the caller's roles instead?
2. Should relationships owned by `radar-platform-backend` move there once it owns the data?
3. Keto stops after 100 direct members of one relation on an object when it evaluates certain paths. Is this enough for the largest existing projects, or should the limit be raised by default?
4. Is a circuit breaker for Keto needed, or is the fail-closed behaviour with several replicas sufficient?
5. When can `token` mode be deprecated?
6. Should external traffic to ManagementPortal go through Oathkeeper by default in a later release?
7. Should administrative endpoints and client credentials tokens be decided by Keto as well, so that a removed role or a narrowed client takes effect without waiting for the token to expire?

References
----------

- [Ory Keto documentation](https://www.ory.sh/docs/keto) and the [Ory Permission Language](https://www.ory.sh/docs/keto/reference/ory-permission-language)
- [Ory Oathkeeper documentation](https://www.ory.sh/docs/oathkeeper)
- [Zanzibar: Google's Consistent, Global Authorization System](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)
- Implementation: [radar-commons#216](https://github.com/RADAR-base/radar-commons/pull/216) (Keto clients and token source), [ManagementPortal#1093](https://github.com/RADAR-base/ManagementPortal/pull/1093), [radar-jersey#124](https://github.com/RADAR-base/radar-jersey/pull/124), [radar-platform-backend#13](https://github.com/RADAR-base/radar-platform-backend/pull/13), [radar-self-enrolment-ui#121](https://github.com/RADAR-base/radar-self-enrolment-ui/pull/121), [radar-helm-charts#24690](https://github.com/RADAR-base/radar-helm-charts/pull/24690), [RADAR-Kubernetes#398](https://github.com/RADAR-base/RADAR-Kubernetes/pull/398).
- Follow-up: [RFC 0011: Gateway-decided authorization](0011-gateway-decided-authorization.md).
