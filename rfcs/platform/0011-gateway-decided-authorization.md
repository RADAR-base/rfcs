---
RFC: 0011
Title: Gateway-decided authorization for radar-platform-backend
Author(s): Yatharth Ranjan (@yatharthranjan)
Status: Draft
Created: 2026-12-23
Updated: 2026-12-23
Discussion: See the pull request for this RFC
---

Summary
-------

[RFC 0010](0010-keto-oathkeeper-authorization.md) puts Ory Oathkeeper in front of the APIs and Ory Keto behind the authorization decisions, but keeps the gateway thin: it authenticates, and the services decide.

This RFC moves the project-scoped decisions of `radar-platform-backend`, those that need only the caller, the method and a project or subject named in the path, into Oathkeeper rules, each with one Keto check. It also adds a second, internal Oathkeeper for calls between services.

The services keep:
- verifying the gateway's signed identity token;
- filtering lists;
- organization- and user-scoped checks;
- checks that need several objects or the request body;
- the old route forms, until they are removed.

ManagementPortal is unchanged.

Motivation
----------

Under RFC 0010 every `radar-platform-backend` rule uses Oathkeeper's `allow` authorizer, and the services ask Keto on each project-scoped route. This has three costs.

1. **The same check is written many times.** About forty routes repeat a project check in service code. Each new route can forget it, and the rule files do not show who may call what.
2. **Calls between services are authorized in each service.** Receivers keep their own lists of allowed callers, and callers fetch and cache tokens themselves.
3. **The gateway's view and the services' view can drift.** A route that exists at the gateway may be checked differently, or not at all, in the service.

**Why RFC 0010's objection does not apply here.** RFC 0010 rejected authorizing at the gateway only for two reasons:
- ManagementPortal has hundreds of routes, many of which name the project only in the request body;
- calls inside the cluster would be unprotected.

The first does not apply to `radar-platform-backend`: its project-scoped routes can name the project in the path. It is also why ManagementPortal is excluded here. The second is answered by the internal gateway.

**Objections found while implementing RFC 0010.** Three more came up while building `radar-platform-backend`:
- **Calls would double.** True only while the service keeps checking. Here it stops.
- **A project check would deny system administrators.** Not true any more for projects, subjects and sources: the Keto model reaches them through `Project#platform`. It is still true for organizations and users, whose checks stay in the services.
- **The gateway cannot tell an unknown project from a forbidden one.** Still true, and accepted (see For users).

Non-Goals
---------

- Changing ManagementPortal. It must keep working without a gateway, and its routes stay as in RFC 0010.
- Filtering lists at the gateway. Oathkeeper decides per request and cannot change a response.
- Moving checks that need several objects or the request body to the gateway, or to a separate decision service behind Oathkeeper's `remote` authorizer. That would move the same code and add a hop.
- Moving Keto writes. ManagementPortal stays the writer of the namespaces in RFC 0010.
- A service mesh. See Alternatives.

Guide-level explanation
-----------------------

### For users

Two things change:
- **A system administrator gets 403 rather than 404 for a project that Keto does not know:** one that does not exist, or one that ManagementPortal has not yet synchronized to Keto. Today the services fall back to a platform check, which admits system administrators to such projects.
- **While Keto is unreachable, moved routes answer with the gateway's error, not the service's 503** (see Failure modes).

### For developers

- **A new project-scoped route in `radar-platform-backend` gets a gateway rule with its Keto check, not a check in code.** The route names its project or subject in the path.
- **Code reads the caller from the gateway's identity token and trusts the decision.** The checks that stay in code are listed under "What stays in the services".
- **A service that calls another as itself** sends a client credentials token to the internal gateway. It does not keep a list of allowed callers. A call made on behalf of a user still forwards the user's token through the public gateway.

### For operators

- **A second Oathkeeper release,** `radar-oathkeeper-internal`, from the same chart, reachable only inside the cluster.
- **A Helm chart for `radar-platform-backend`** in `radar-helm-charts`, deploying all its services. Its network policies admit only the two gateways and explicitly listed in-cluster callers.
- **One Hydra client per service,** holding only the scopes that service calls.
- **Upgrade order matters:** rules first, then the service images that drop their checks (see Compatibility and migration).

Reference-level design
----------------------

### What the gateway decides

| Route shape | Gateway check | Service still checks |
|---|---|---|
| `/projects/{name}` and below, project as a whole | `Project:{name}` with the route's permit (`PROJECT_READ`, `PROJECT_UPDATE`, ...) | Nothing beyond the token |
| `/projects/{name}/users[...]` | `Project:{name}` with `USER_READ`, `USER_CREATE` or `USER_UPDATE` | The user belongs to the project; role grants and account moves (below) |
| `/projects/{name}/participants[/{login}]` | `Project:{name}` with `SUBJECT_READ`, `SUBJECT_CREATE` or `SUBJECT_UPDATE` | The participant belongs to the project, including former projects |
| `/participants/me` (new; a participant's own record) | `Subject:{caller's login}` with `SUBJECT_READ` or `SUBJECT_UPDATE`; the object is the caller, not a path value | A participant may change only their own email |
| Organization- and user-scoped routes | none (`allow`, as today) | The full check. Neither namespace links to `Platform`, so one check cannot admit system administrators |

No route is checked on a source alone today, so no source rule is proposed.

Example rule:

```yaml
match:
  url: <https?>://<[^/;]+>/api/v2/delegate/projects/<NAME>/participants<(?:/[^/;]+)?>
  methods: [GET]
authorizer:
  handler: remote_json
  config:
    payload: >-
      {"namespace":"Project","object":{{ printIndex .MatchContext.RegexpCaptureGroups 2 | toJson }},
       "relation":"SUBJECT_READ","subject_id":SUBJECT}
```

**`NAME`** matches ManagementPortal's project names: letters, digits, space and `_ ' . @ -`. The name must contain at least one character that is not a digit (see Rules for writing rules). Oathkeeper v26.2.0 matches and captures the decoded path (a space, not `%20`), while the service receives the path as sent, so the pattern is written for the decoded form: `[A-Za-z0-9 _'.@-]*[A-Za-z _'.@-][A-Za-z0-9 _'.@-]*`.

**`SUBJECT`** is the Keto subject the services use today:
- `user_name` when the token has one; a `user_name` that is not a non-blank string gives an empty subject, which Keto must refuse (the decision test checks this);
- else `client:<sub>` for a client credentials token;
- else `sub`.

```
{{ if .Extra.user_name }}{{ if and (kindIs "string" .Extra.user_name) (ne (trim (print .Extra.user_name)) "") }}{{ .Extra.user_name | toJson }}{{ else }}""{{ end }}{{ else if and .Extra.client_id (eq (print .Extra.client_id) .Subject) }}{{ printf "client:%s" .Subject | toJson }}{{ else }}{{ .Subject | toJson }}{{ end }}
```

An Oathkeeper payload is one template per rule, so this expression is repeated verbatim in every payload, and the lint test fails if any copy differs. It was tested on Oathkeeper v26.2.0. Two details matter there: `print` takes a single argument, so `print "client:" .Subject` fails every client credentials request with 500 and the prefix needs `printf`; and an empty, `null`, `0` or `false` `user_name` falls back to `sub`, as the current identity-token claims do.

### Rules for writing rules

These were found by testing Oathkeeper v26.2.0. A lint test on the rule files will enforce each one.

| Rule | Why |
|---|---|
| Pipe every template value through `toJson` | Values are inserted into the JSON as they are. A quote in a path or query value can add fields and change the subject or relation that Keto checks. |
| Read capture groups from 2 upward, and count nested groups | In `<https?>://<[^/;]+>/...`, group 0 is the scheme and group 1 is the `Host` header, which the caller controls. Every `(...)` inside a `<...>` adds a group and shifts the ones after it; an index past the end gives an empty string without an error. Use `(?:...)` inside captures. |
| Limit every capture that reaches a payload to the identifier's character set; project names must contain a non-digit | `[^/]+` admits anything. An all-digit value is read by the services as ManagementPortal's numeric project ID, so the gateway and the service would decide about different projects. |
| No path segment admits `;` | Matches the rules shipped today and avoids path-parameter tricks. |
| Take object IDs from path captures only, never the query string or headers | Rule matching ignores the query string, so it cannot be constrained. A repeated parameter is checked on its first value and forwarded whole. |
| Separate rules for reads and writes; writes list their methods | No write can fall through to a read rule. |
| Any rule with the `oauth2_client_credentials` authenticator uses the `id_token` mutator | With `noop` or `header`, Oathkeeper forwards the caller's client ID and secret to the service. |

### API changes in radar-platform-backend

**Delegate API (`/api/v2/delegate`):**

| Today | New |
|---|---|
| `GET, POST /users?projectId=` | `GET, POST /projects/{name}/users` |
| `GET, PUT /users/{userId}?projectId=` | `GET, PUT /projects/{name}/users/{userId}` |
| `GET, POST /participants?projectId=` | `GET, POST /projects/{name}/participants` |
| `GET, PUT /participants/{participantId}?projectId=` | `GET, PUT /projects/{name}/participants/{login}` |
| `/projects/{projectId}[...]` and `/sources/projects/{projectId}/...` with a name or a numeric ID | Same paths, name only |

**User service (`/user-service`):**

| Today | New |
|---|---|
| `/project/{projectId}/...` with a name or a numeric ID | Same paths, name only |
| `/project/{projectId}/participants/{participantId}` with the Kratos identity ID | `/project/{name}/participants/{login}`, since Keto knows subjects by login |
| A participant editing their own record through the project route | `GET, PUT /participants/me` |

**Paths that keep their shape** (`/projects/{x}`) cannot be split into an old and a new form. Until the numeric form is removed:
- a second rule matches all-digit values with the `allow` authorizer;
- the service checks the request only when the segment is numeric.

Query-string forms keep their check in the service until they are removed. Old forms are marked deprecated in the release that adds the new ones, and removed in the next minor release.

### What stays in the services

| Check | Why |
|---|---|
| Verifying the gateway's identity token | Proves the request came through the gateway |
| Filtering the project list | Lists cannot be filtered at the gateway |
| A participant or user belongs to the project in the path, including former projects | Two objects. A subject permit would pass through any project the subject shares. |
| Granting roles: the right to update each role's scope, which roles may be granted, and that services grant none | Roles are in the body |
| Changing a user's email or state: rights on every project of the user | Depends on the user's current roles |
| A participant may change only their own email | Depends on which fields change |
| Account recovery: rights on every project of the account | The account is found from the email in the body |
| Organization- and user-scoped checks | One check cannot admit system administrators |
| Old route forms, until removed | Their IDs are not in the path, or may be numeric |

The checks removed are the project checks on routes that name the project in the path. Each goes only after:
- its gateway rule has shipped;
- a decision test (below) shows the gateway decides as the service did.

### Internal gateway

**Which calls go through it:**
- **Service acting as itself:** the delegate API calling the project, configuration and data-sources services, and the provisioning routes. These go through `radar-oathkeeper-internal`.
- **On behalf of a user:** for example the delegate API calling the user service. These keep forwarding the user's token through the public gateway, at its in-cluster address.

**The internal gateway:**
- Signs its identity tokens with its own issuer and key.
- Checks the caller's Hydra client credentials token with the `jwt` authenticator: `scope_strategy: exact`, `target_audience: [internal]`, and the `required_scope` of each rule. These options were tested on Oathkeeper v26.2.0: `required_scope` without `scope_strategy: exact` refuses every request, and a token without the required scope gets 401.
- Each service has its own Hydra client with only the scopes it calls.
- Oathkeeper's `oauth2_client_credentials` authenticator also works, but it puts the client secret on every request in clear HTTP inside the cluster, so it is not used.

**Receivers:**
- Internal routes accept only the internal issuer and a client identity.
- Public routes reject the internal issuer.

**Routes used by both users and services** (some user-service routes) keep their public rule. There, client identities are refused, or checked against Keto like users.

**Removing the old caller lists happens in this order:**
1. Internal rules deployed.
2. Callers switched.
3. The public rules for routes used only by services removed, and tested to return 404.
4. Network policies deployed.
5. Only then are the caller checks in the services removed.

### Network policies

- `radar-platform-backend` gets one Helm chart in `radar-helm-charts` that deploys all its services.
- Its network policy admits each service's traffic only from the two gateways, and from in-cluster callers listed in its values.
- Ingresses are off by default.
- Services keep verifying the identity token even where a policy exists, because not every cluster enforces policies.

### Failure modes

| Failure | Effect |
|---|---|
| Keto read API unreachable | Moved routes are denied by the gateway with an error (500 in v26.2.0 when the check call fails), not the services' 503 from RFC 0010. Routes still checked in the services keep 503. |
| Internal gateway unavailable | Calls between services fail; user requests that need them fail. Run at least two replicas. |
| Hydra unavailable | No new service tokens. Cached tokens work until they expire. |
| Rules older than the service images | Fails open: see Compatibility and migration |

Compatibility and migration
---------------------------

This RFC depends on RFC 0010 and applies to `radar-platform-backend`, which already requires Oathkeeper and Keto. ManagementPortal, `radar-auth`, `radar-jersey` and their deployments are not affected.

**Rules and images ship separately,** and an image that has dropped a check is safe only behind the rules that replace it. Therefore:
- Rules ship at least one release before the images that drop the matching checks.
- Each image's release notes state the minimum chart and rules version, as a breaking change.
- A smoke test in the chart sends one request the rules must refuse and fails the install if it gets through.
- Rolling back the rules requires rolling back the service images first.

**Clients of routes that move off the public gateway.** Services that call the provisioning routes from outside `radar-platform-backend` must:
- run in the cluster;
- be admitted by the network policy;
- switch to the internal gateway's URL and token audience.

The public rules stay for one release of overlap.

**Order of work,** each step deployable on its own:
1. Rule lint, verification of the Oathkeeper template and matching behaviour this RFC relies on, the `radar-platform-backend` chart and network policies. No change in decisions.
2. Internal gateway and per-service clients. Then the caller lists are removed, in the order above.
3. New path-based routes and gateway rules. Then, one release later, the service checks they replace are removed.
4. One minor release after the new routes, the old route forms are removed.

Alternatives considered
-----------------------

- **Keep RFC 0010's split.** The gateway authenticates and the services decide. This keeps repeated checks and ad hoc caller lists.
- **A decision service behind Oathkeeper's `remote` authorizer** for checks that read the body or several objects. This moves the same logic to a new service that needs each service's data, and adds a hop.
- **A service mesh (Linkerd or Istio) with mutual TLS** for calls between services. No tokens between services at all, but every installation would have to run a mesh. It remains an option after this RFC.
- **Plain identity headers instead of a signed token.** Oathkeeper does not remove headers sent by the client, so a header is only trustworthy behind a signature.

Operational considerations
--------------------------

- **Latency:** one in-cluster hop (under 1 ms) and one Keto check per decided route, which is the check the service used to make. Calls through the internal gateway add a hop and a local token check.
- **Capacity:** a second Oathkeeper deployment, about 90 MiB of memory per replica in the RFC 0010 measurements. Run at least two replicas of each gateway.
- **Monitoring:** Oathkeeper 4xx and 5xx responses per rule, and Keto check latency.
- **Rollout and rollback:** see Compatibility and migration.

Security and privacy
--------------------

- **This narrows RFC 0010's defence in depth.** For moved routes, the gateway rule is the only authorization check. The services still reject any request without a gateway-signed token, and keep every check listed under "What stays in the services".
- **Rule mistakes become authorization bugs.** The lint test and the decision test are required before any service check is removed.
- **Two issuers.** A public user token is never accepted on an internal route, and an internal token never on a public one.
- **Least privilege between services:** one client per service, with only the scopes it calls.
- **Signing keys.** The internal gateway's key can mint service identities. It is stored and rotated like the public gateway's key.
- **No new personal data.** Keto stores nothing beyond RFC 0010.

Testing strategy
----------------

- **Rule lint**, in the charts and in `radar-platform-backend`:
  - `toJson` everywhere;
  - no capture group 0 or 1 in payloads;
  - identifier character sets, and project names that cannot be all digits;
  - no `;` in any segment;
  - payloads read nothing but path captures;
  - identical subject expressions;
  - `id_token` with `oauth2_client_credentials`;
  - no internal route in the public rules;
  - write rules list their methods.
- **Decision test:** every moved route × system administrator, organization administrator, project administrator, administrator of another project, participant, another participant, client credentials token and anonymous caller × each method, against a real Oathkeeper and Keto.
  - It records the services' answers before the change and requires the gateway to give the same. The only allowed difference is 403 for a project that Keto does not know.
  - Extra cases:
    - a `Host` header naming another project;
    - an all-digit project name;
    - project names with a space, apostrophe, dot and `@`;
    - a client whose ID equals a user's login;
    - a user whose `sub` differs from their login;
    - a participant reading and updating their own record.
- **Injection test:** quotes and JSON in each captured value are refused.
- **Internal gateway:**
  - a public request to an internal route gets 404;
  - each issuer is refused on the other's routes;
  - a missing scope gets 401;
  - a direct call between services is refused where policies are enforced.
- **Upgrade test:** new images behind old rules fail the chart's smoke test.

Open questions
--------------

1. Should `Organization` and `User` gain a link to `Platform` in the Keto model, so their routes can also be decided at the gateway? This changes the model generated by `radar-auth`.
2. Should the internal gateway be a second release of the same chart, or one Oathkeeper with two listeners if a later version supports that?
3. Is one minor release enough notice for removing the old route forms, given clients outside the RADAR-base repositories?
4. Can Oathkeeper's error handlers map a Keto outage to 503, to keep RFC 0010's distinction between an outage and a refusal?

References
----------

- [RFC 0010: Relationship-based authorization with Ory Keto and Oathkeeper](0010-keto-oathkeeper-authorization.md). RFC 0010 is merged first, so this link works once both are.
- [Ory Oathkeeper access rules](https://www.ory.sh/docs/oathkeeper/api-access-rules), [authenticators](https://www.ory.sh/docs/oathkeeper/pipeline/authn), [authorizers](https://www.ory.sh/docs/oathkeeper/pipeline/authz) and [mutators](https://www.ory.sh/docs/oathkeeper/pipeline/mutator)
- [radar-commons#216](https://github.com/RADAR-base/radar-commons/pull/216): Keto clients and the client credentials token source
- [radar-platform-backend#13](https://github.com/RADAR-base/radar-platform-backend/pull/13): the services as of RFC 0010
