---
name: dotnet-api-development
description: Design, implement, modify, and review ASP.NET Core Minimal APIs with vertical slices, secure configuration, and production-ready API standards.
---

# .NET API development and review

## Trigger and scope

**MUST use this skill before and during the creation or modification of any .NET API, and when reviewing an existing API.** It is not only a post-implementation review. Use it to establish the API architecture and security decisions before coding, guide endpoint and feature implementation while coding, and run the final review checklist after implementation.

The skill applies to new ASP.NET Core APIs, changes to routes or contracts, new or modified features, authentication and authorization, external integrations, configuration, deployment, observability, and API tooling. Identify the target .NET and ASP.NET Core versions, package versions, hosting platform, and database/provider dependencies before applying version-specific advice. Use current Microsoft Learn and compatible package documentation at review time rather than assuming older framework behavior.

## Required workflow

### Before implementation

1. Establish the target framework, ASP.NET Core version, API clients, data sensitivity, public/private exposure, tenancy needs, and expected traffic.
2. Ask which authentication and authorization model is wanted before implementing protected endpoints. Suggest suitable options for the project, such as OpenID Connect/OAuth 2.0 with an identity provider for user-facing applications, JWT bearer validation for resource APIs, or managed identities for Azure service-to-service calls.
3. Ask where the API will run: local only, Azure, or another cloud. Explain that deployment changes identity, secret storage, networking, ingress, certificates, CORS, observability, and scaling choices. For Azure, consider managed identity with Key Vault or App Configuration instead of connection secrets.
4. If the authentication model or deployment target is unanswered, pause the security-sensitive implementation and ask rather than guessing. Record the decision and its assumptions in the design.
5. Plan the vertical-slice boundaries, route groups, endpoint files, application/service flows, repositories, DTOs, validation, error contract, tests, and deployment configuration before adding code.

### During implementation

- Keep this skill active while creating or modifying route mappings, endpoint contracts, application services, repositories, authentication, authorization policies, external clients, configuration, middleware, health checks, or API documentation.
- Apply the architecture and security requirements below as implementation rules, not merely as findings to report later.
- Re-check route behavior, generated OpenAPI, authorization metadata, configuration binding, cancellation flow, and integration tests as each related change is made.

### After implementation

- Run the final review checklist against the complete change.
- Report confirmed defects and unresolved risks with file/line evidence, and distinguish them from suggestions.

## API architecture

- Use ASP.NET Core Minimal APIs for new endpoints. Do not introduce controllers or a second endpoint style unless the project has a documented compatibility requirement.
- Keep each logical endpoint mapping in its own file. A mapping file should expose a small `Map...` method or route-group extension and compose the endpoint into the application; do not collect unrelated endpoints in one large `Program.cs` or mapping file.
- Use route groups when they clarify a feature prefix, shared tags, authorization policy, version, endpoint filter, or common metadata. Keep group-level behavior explicit and avoid hiding important security rules in a distant convention.
- Keep map methods thin. They may perform request binding, validation orchestration, cancellation propagation, application-service invocation, and response conversion, but they must not contain business workflows, database queries, or complex external-call logic.
- Follow vertical slices: organize mapping files, request/response DTOs, validators, application/service flows, and tests by feature. A typical feature can have its own folder containing an endpoint mapping, application service/handler, contract types, and tests.
- Keep the main use-case flow in an application/service class. It should coordinate domain behavior and dependencies without depending on `HttpContext`, `HttpRequest`, `IResult`, route metadata, or other HTTP-only types where practical.
- Put database and external-system access behind injected repositories or focused gateway clients. Repositories should not know about HTTP status codes or endpoint binding, and application services should not construct ad-hoc network requests.
- Keep endpoint mapping code responsible for request validation/binding and response conversion only. Do not leak persistence entities, EF Core tracking objects, or provider-specific response shapes through the API.
- Use explicit request and response DTOs at the boundary. Map entities to response contracts and accept only the fields that the operation is allowed to change.

## Authentication and authorization

- Treat authentication as a mandatory design decision before implementation, even for an API initially intended for local use. Revisit it before exposing the API outside a trusted local boundary.
- Distinguish authentication, authorization, and tenant/data-scope checks. Require the appropriate policy, role, scope, claim, or resource ownership check on every protected endpoint.
- Prefer standards-based identity flows supported by the deployment platform. Validate issuer, audience, signature, lifetime, scopes, and token configuration; never accept an unsigned or self-decoded token.
- For Azure deployments, evaluate Microsoft Entra ID and managed identities for service-to-service access, with Key Vault or App Configuration for secrets and settings. For other clouds, use the platform identity and secret-management equivalent.
- Do not put credentials, signing keys, client secrets, or production connection strings in source code, committed configuration, logs, OpenAPI examples, or test fixtures.
- Test unauthorized, forbidden, expired-token, wrong-tenant, and insufficient-scope cases. Ensure authorization is enforced server-side and is not only represented in Swagger metadata.

## Configuration and secrets

- Use .NET User Secrets for local development secrets (`dotnet user-secrets`); never commit local secret values or treat `appsettings.Development.json` as a secret store.
- Use environment variables, workload/managed identity, Key Vault, App Configuration, or the approved secret mechanism for deployed environments. Keep configuration binding typed, validated at startup, and environment-specific without silently falling back to unsafe defaults.
- Separate public settings from secrets and distinguish local, test, staging, and production configuration. Fail clearly when required configuration is missing or invalid.
- Avoid logging connection strings, tokens, cookies, authorization headers, secret values, or sensitive request bodies. Redact structured logs and exception details appropriately.
- Keep network endpoints, allowed origins, certificate settings, proxy behavior, and outbound credentials configurable without recompiling the API.

## Validation and error contracts

- Validate route, query, header, and body inputs at the API boundary. Reject invalid, oversized, contradictory, or out-of-range input before invoking the application service.
- Use a consistent RFC 7807 ProblemDetails contract for expected errors and unhandled failures. Configure the framework's problem-details and exception-handling pipeline for the target version.
- Do not expose stack traces, SQL, provider errors, internal hostnames, or secrets in production responses. Correlate a safe error identifier with server-side logs.
- Use consistent and semantically correct status codes: `200`/`201`/`202`/`204` for successful operations as appropriate, `400` for malformed input, `401` for missing/invalid authentication, `403` for insufficient permission, `404` without leaking protected existence, `409` for conflicts, `422` where the API contract uses semantic validation errors, and `429` for rate limits.
- Define response contracts for success, validation, authorization, not-found, conflict, and dependency failures. Keep error shapes stable across endpoints and versions.
- Make create/update operations idempotent where clients may retry. Use idempotency keys and a durable uniqueness/response strategy for operations such as payments or provisioning rather than relying on an in-memory flag.

## OpenAPI, versioning, and contracts

- Generate and maintain OpenAPI documentation for every endpoint. Include operation IDs, tags, summaries, request/response schemas, auth requirements, validation errors, pagination, and examples that contain no secrets.
- Use a deliberate API versioning strategy for public or independently deployed contracts, such as URL, header, or media-type versioning. Document compatibility, deprecation, sunset, and migration behavior; do not add version numbers without a compatibility plan.
- Keep DTOs and OpenAPI contracts separate from database entities and domain internals. Do not expose EF navigation graphs, provider-specific types, internal IDs, or writable fields accidentally.
- Treat breaking changes as migration work: version or transition contracts, preserve backward compatibility during rollout, and test old and new clients where needed.
- Check API documentation tooling for keyboard navigation, labels, color contrast, and other accessibility concerns when the generated UI is part of the deliverable. Accessibility is primarily a concern for the API's documentation/testing tools, not for the HTTP protocol itself.

## Async, cancellation, DI, and resilience

- Use asynchronous APIs end-to-end for I/O and pass `CancellationToken` from the endpoint through application services, repositories, database calls, and external clients. Do not use `.Result`, `.Wait()`, or fire-and-forget work for request-critical operations.
- Register dependencies with the narrowest correct lifetime. Avoid singleton services that capture scoped dependencies, mutable shared state, or request data.
- Use `IHttpClientFactory` or the current typed/named client approach for outbound HTTP. Configure explicit connect/request timeouts, cancellation, bounded retries, circuit breaking, and backoff only for operations that are safe to retry.
- Handle dependency failures with a stable ProblemDetails response and observable telemetry. Do not retry validation errors, authorization failures, non-idempotent operations, or an already timed-out request without a clear policy.
- Keep transaction and ownership boundaries explicit. Application services should not hide long-running work inside a request; use a durable job/outbox pattern when work must continue after the response.

## API protection and operations

- Enable rate limiting for public or expensive endpoints and configure policies per identity, route group, tenant, or resource cost. Return standard `429` behavior and make limits observable.
- Configure CORS with an explicit allowlist for browser clients. Do not use wildcard origins with credentials. Consider CSRF protections whenever browser credentials such as cookies are used; bearer-token APIs still need correct origin and token-handling design.
- Use HTTPS in deployed environments and configure secure headers, forwarded headers, certificate handling, request-size limits, and host filtering for the actual proxy/platform topology.
- Add health checks with separate liveness/readiness intent. Do not expose detailed dependency status or credentials on an unauthenticated public health endpoint.
- Use structured logs, traces, metrics, correlation/trace IDs, and dependency timing. Record useful operation context without logging secrets or unnecessary personal data.
- Review pagination, filtering, sorting, and maximum page sizes for collection endpoints. Require deterministic ordering and avoid unbounded queries or response bodies.

## Testing

Check for focused tests that:

- Exercise application services independently from HTTP and verify business rules, authorization decisions, idempotency, and dependency failure handling.
- Use endpoint integration tests such as `WebApplicationFactory` or the current supported host-testing approach to verify route binding, validation, ProblemDetails, status codes, OpenAPI metadata, auth policies, CORS, rate limiting, health checks, and cancellation.
- Test with the real relational provider or a disposable integration environment when persistence behavior matters; do not rely only on mocks or an in-memory database.
- Verify external-call timeouts, retries, circuit breaking, malformed responses, and safe logging with a test server or fake handler.
- Test contract compatibility and versioning, including old clients where a version transition is supported.
- Run static analysis, formatting, build, unit tests, integration tests, and security/dependency checks appropriate to the repository.

## Final review checklist and output

Before declaring an API change complete, verify:

- The endpoint style is Minimal APIs, each logical mapping has its own file, route groups are used where helpful, and map methods are thin.
- The feature follows vertical slices, application/services own the main flow, repositories/gateways are injected for data and external access, and services remain independent from HTTP concerns.
- Authentication was explicitly decided before implementation, authorization policies are enforced, and the deployment target's identity, secrets, and networking choices are represented safely.
- Validation, ProblemDetails, OpenAPI, versioning, cancellation, DI lifetimes, logging, health checks, rate limiting, CORS/CSRF, secure headers, pagination, idempotency, status codes, DTO boundaries, and resilience are covered or consciously marked not applicable.
- Tests cover the endpoint contract, security decisions, failure paths, dependencies, and deployment-sensitive behavior.

Report findings in priority order:

1. **High** - authentication/authorization, secret exposure, data loss, contract breakage, unsafe external calls, or severe availability/security risk.
2. **Medium** - a clear architecture, validation, observability, performance, or test gap that should be fixed.
3. **Low** - a worthwhile consistency, documentation, or maintainability improvement.

For every finding include the file and line, the observed pattern, the applicable rule, why it matters, and a concrete recommendation. Distinguish confirmed defects from suggestions. End with the target .NET/ASP.NET Core version, hosting/authentication decisions, checks run, and any checks that could not be performed.
