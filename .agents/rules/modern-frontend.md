# Modern frontend engineering

Apply this rule when writing, modifying, reviewing, or recommending TypeScript,
React, Next.js, and browser code. It governs new decisions and changed behavior;
it does not authorize unrelated migrations.

This rule owns compatibility and modernization decisions. Apply
`.agents/rules/frontend-contracts.md` for UI behavior,
`.agents/rules/code-style.md` for source style and module boundaries, and
`.agents/rules/data-and-failure-contracts.md` for data and failure handling.
It does not replace those contracts.

## Core constraint

Do not introduce or extend deprecated APIs, unsupported dependencies, obsolete
framework patterns, or practices with a demonstrated correctness, security,
accessibility, or maintainability problem. Use the supported, stable approach
appropriate to the project's actual versions, runtime, and browser targets.

Age alone does not make code legacy. A newer alternative alone does not make an
existing approach obsolete. Do not equate modern engineering with using the
latest release, experimental features, additional abstractions, or more tools.

## Establish the compatibility baseline

- Inspect package manifests, the lockfile, compiler and lint configuration,
  router, deployment runtime, and relevant browser support requirements before
  choosing version-sensitive APIs. Distinguish declared ranges from resolved
  versions; name uncertainty when the installed version is unavailable.

- Verify deprecation claims and version-sensitive recommendations against
  official documentation, release notes, or migration guides for that version.
  Distinguish deprecated, removed, discouraged for this use case, and merely
  unfamiliar. Do not classify code from memory or fashion alone.

- Prefer stable, maintained capabilities already available in the project.
  Do not upgrade dependencies, change routers, enable experimental features, or
  expand browser requirements solely to satisfy this rule.

- If compatibility information is missing, inspect available evidence first.
  Ask only when the unresolved constraint materially changes the implementation.

## TypeScript and JavaScript

- Preserve meaningful static guarantees. Use strict TypeScript for new projects;
  preserve existing strictness in established projects. Do not disable checks,
  add blanket suppressions, or use `any`, double assertions, or non-null
  assertions to conceal an unresolved contract. A necessary interop escape
  hatch must be narrow, justified, and isolated at its boundary.

- Treat external data as untrusted at runtime: TypeScript types and assertions
  do not validate network responses, storage, URLs, or user input. Validate or
  narrow data where the contract requires it using existing project facilities.

- Use standard language and Web APIs when they satisfy the supported targets.
  Do not add a dependency, polyfill, or utility wrapper for behavior already
  covered adequately. Retain compatibility code that the actual targets need.

- Follow the repository's module system and execution contracts. Prefer ESM
  for new ESM-compatible code; do not mechanically rewrite required CommonJS
  configuration, interop, or third-party integration.

## React

- Write new components with function components and supported Hooks. Do not
  introduce legacy lifecycle methods, legacy context, string refs, or deprecated
  rendering APIs. Preserve a bounded class component when an existing contract
  or supported capability, such as a class error boundary, requires it.

- Keep rendering pure. Derive values during rendering rather than synchronizing
  redundant state with Effects. Put interaction-specific work in event handlers.
  Use Effects for synchronization with external systems, with correct
  dependencies and cleanup; do not suppress dependency rules to hide a bug.

- Do not add `useMemo`, `useCallback`, `memo`, or a new state layer by habit.
  Require a concrete identity contract or demonstrated performance need.

- Check the supported React version and consumer contract before replacing
  APIs such as `forwardRef`; a recommendation for newer React does not establish
  compatibility with older consumers.

## Next.js

- For a new Next.js application, default to the stable App Router unless an
  explicit project requirement justifies another supported architecture.
  In an existing application, use the router that owns the affected route.
  Pages Router code is not automatically deprecated; do not migrate it
  implicitly.

- In App Router, use Server Components for work that belongs on the server.
  Add Client Component boundaries where interactivity or browser APIs require
  them. Do not add `'use client'` high in the tree merely to bypass a boundary
  problem, or introduce client-side Effect fetching when server loading better
  satisfies the route's requirements. Legitimate client fetching remains valid.

- Use APIs belonging to the active router. Do not introduce Pages Router data
  functions or routing imports into App Router code. Follow the installed
  version's contracts for asynchronous request APIs, caching, revalidation,
  and file conventions; do not assume defaults from a different release.

- Keep server-only dependencies and secrets out of client bundles. Treat every
  client-callable server operation as an entry point requiring appropriate
  validation and authorization; a framework boundary is not authorization.

- Prefer supported framework primitives for navigation, rendering, and data
  handling when they fit the requirement. Explain a material deviation rather
  than reproducing an outdated tutorial pattern.

## Browser and UI practices

- Use semantic HTML and native interaction behavior. Do not recreate buttons,
  links, or form controls with generic elements when native elements satisfy
  the contract. Preserve keyboard access, focus behavior, and accessible names.

- In React-owned UI, express state through React. Isolate imperative DOM work
  to integrations and capabilities that require it, using refs and cleanup.

- Choose CSS and Web APIs by actual target support. Keep necessary fallbacks;
  do not replace a supported layout system or styling tool merely due to age.

## Existing legacy code and exceptions

- Do not copy a deprecated pattern merely because nearby code uses it. Choose
  a supported implementation that fits the existing contract and task scope.

- Do not rewrite unrelated legacy code. If a necessary change cannot avoid
  extending it, identify the exact constraint and use the smallest supported
  adapter or bounded compatibility fix. Record the limitation and a concrete
  removal condition; do not present the exception as the preferred design.

- A material migration, dependency upgrade, or public-contract change requires
  task scope that authorizes it. Surface the decision when existing scope does
  not resolve it. Explicit user requirements and documented project exceptions
  take precedence; make the trade-off visible.

- When reviewing, separate verified deprecations, concrete defects, and optional
  modernization opportunities. Do not report stylistic preferences as defects.

## Verification and reporting

Run the relevant existing type, lint, test, build, or browser checks
in proportion to the change. Verify imports and runtime compatibility, not just
syntax. Do not install a new checking toolchain merely to enforce this rule.

For a material modernization decision, briefly state the selected approach,
the compatibility evidence, and any remaining exception or uncertainty. Report
only checks actually performed. A rule guides the agent; it does not replace
compiler, lint, CI, or runtime enforcement.

## Official references

Use the version-appropriate documentation at execution time; these are entry
points, not a frozen list of APIs to ban.

- TypeScript configuration: <https://www.typescriptlang.org/tsconfig/>
- React API reference: <https://react.dev/reference/react>
- React Effects: <https://react.dev/learn/you-might-not-need-an-effect>
- Next.js documentation and upgrades: <https://nextjs.org/docs>
- Web platform compatibility: <https://developer.mozilla.org/en-US/docs/Web>
