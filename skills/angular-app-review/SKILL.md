---
name: angular-app-review
description: Review Angular applications against the current Angular guidance, maintainable component architecture, accessibility, performance, and reliable API integration.
---

# Angular application review

Review the application as a maintainability and standards audit. Find concrete issues, cite the file and line, explain the impact, and recommend the smallest clear fix. Do not assume that a pattern is current merely because it was common in an older Angular release.

## Establish the baseline

1. Identify the Angular version from `package.json` and the workspace layout from `angular.json`.
2. If the Angular MCP server is available, use `list_projects` to locate the Angular workspace and call `get_best_practices` with its workspace path before reviewing code.
3. Treat the returned version-specific Angular guidance as the primary framework baseline. If the MCP server is unavailable, use the current official Angular documentation and state that limitation.
4. Separate version-specific findings from rules that apply to every supported version. Do not recommend a newer API when the project's version does not support it.

Inspect the application entry point, route configuration, representative feature pages, shared components, forms, services, API models, tests, and build/lint configuration before drawing conclusions.

## Required component architecture

- Every meaningful new UI region must be a focused component: application shell, menu, page, overview, grid, summary section, button bar, detail screen, edit screen, dialog, and similar regions should not be collapsed into one large component.
- Provide a dedicated menu component. Its menu items must use Angular routing to reach distinct pages or feature routes, not only invoke ad-hoc click handlers. Check active-link state, keyboard operation, responsive behavior, and mobile navigation.
- Keep each component focused on one responsibility. Move data access, state transitions, and complex presentation logic out of oversized components.
- Reuse existing components before creating new ones. When components are substantially similar, consolidate them into a shared component with typed inputs, outputs, models, or configuration rather than maintaining divergent copies.
- Prefer composition and explicit variants over inheritance or a proliferation of nearly empty wrapper components.
- Check that component APIs use the current Angular style for the project version: `input()`, `output()`, and `model()` where supported, with clear types and predictable data flow.

## Modern Angular checks

Use the framework version discovered during the baseline step:

- Prefer standalone components and direct imports over NgModules. In Angular v20 and later, do not add `standalone: true`; it is already the default.
- In Angular v22 and later, do not add explicit `ChangeDetectionStrategy.OnPush`; it is already the default. Do not recommend a decorator solely to restate a default.
- Prefer signals for local mutable state, `computed()` for derived state, and `linkedSignal()` when state derived from multiple reactive sources must stay synchronized. Update signals with `set()` or `update()`, not `mutate()`.
- Prefer lazy-loaded feature routes and route-level providers where appropriate. Check route boundaries, fallback routes, guards, resolvers, and loading/error states.
- Prefer native control flow (`@if`, `@for`, and `@switch`) over legacy structural directives when the project version supports it. Ensure repeated content has a stable tracking expression.
- Avoid `CommonModule`, `ngClass`, and `ngStyle` when direct imports, `class` bindings, and `style` bindings are sufficient.
- Prefer `inject()` and the current service convention for the detected Angular version. For Angular v22 and later, consider the newer `@Service` convention for new singleton services instead of assuming `@Injectable({ providedIn: 'root' })`.
- Put host bindings and listeners in the `host` metadata object instead of using `@HostBinding` or `@HostListener`.
- Prefer Signal Forms (`@angular/forms/signals`) when they are stable and suitable for the project's version. Otherwise use strictly typed Reactive Forms rather than template-driven forms for non-trivial forms.
- Keep templates simple, avoid hidden side effects, and use the async pipe or signal bindings for observable data.
- Do not use `any` to bypass type checking. Preserve strict TypeScript settings and use an explicit type, a discriminated union, or `unknown` with a narrowing guard.
- Use `NgOptimizedImage` for static images where applicable; do not apply it to inline base64 images.

## API and .NET backend integration

- Keep HTTP and API protocol concerns in focused, injectable services. Components should consume service APIs, not construct requests or call `HttpClient` directly.
- Give each service a single responsibility and inject only the dependencies it needs.
- Use typed request/response models at the API boundary. Check nullability, error payloads, pagination, cancellation, loading, empty, retry, and failure states.
- For ASP.NET Core/.NET APIs, check that route and DTO assumptions are explicit, environment configuration is used for endpoints, authentication is handled through the established client/interceptor pattern, and secrets are never placed in the Angular bundle.
- Keep mapping and normalization at a boundary so presentation components do not depend on transport-specific response shapes.

## Libraries and reuse

When a feature adds complex UI behavior, first check whether a maintained, compatible library already provides it. This includes charts, animation, drag-and-drop, rich text, data grids, dialogs, date/time controls, and virtualization.

Evaluate compatibility with the Angular version, accessibility support, bundle cost, maintenance health, licensing, and customization needs. Do not replace a small, clear native solution with a dependency, but do not approve bespoke complex behavior when an established library is a better fit.

## Accessibility and performance

- The application must pass AXE checks and meet WCAG 2.2 AA minimums applicable to the feature.
- Check semantic HTML, accessible names and labels, keyboard navigation, visible focus, focus management for menus/dialogs, screen-reader announcements, color contrast, error messages, reduced motion, and touch target sizing.
- Check that route changes, async content, validation errors, and destructive actions are understandable without relying on color or hover.
- Review image sizing and loading, unnecessary change detection or subscriptions, expensive template expressions, list tracking, lazy routes, and `@defer` opportunities where supported.
- Verify that loading, empty, error, and success states are represented in the UI rather than silently failing.

## Review output

Report findings in priority order:

1. **High** - correctness, security, accessibility, data-loss, or severe maintainability risk.
2. **Medium** - a clear standards or architectural issue that should be fixed.
3. **Low** - a worthwhile consistency, performance, or cleanup improvement.

For every finding include the file and line, the observed pattern, why it matters, and a concrete recommendation. Distinguish confirmed defects from suggestions. End with a short summary of strengths, test/build/lint checks run, Angular version and guidance source used, and any checks that could not be performed.
