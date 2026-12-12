# Browser code and request audit

Use for DevTools Coverage, unnecessary loaded JS/CSS, page/block request
ownership, and scoped frontend optimization. This is browser runtime coverage,
not line or branch coverage from tests.

## Establish comparable scenarios

- Record the source/build revision, production build mode, route, browser,
  viewport, authentication/consent state, device/network settings, and relevant
  browser and server cache state. Development tooling and React development
  behavior must not be used as evidence of production request duplication.

- Cover direct entry and client navigation; initial render and post-hydration;
  scrolling and visible blocks; tabs, accordions, dialogs, and other optional
  interactions. Include representative responsive and error states when they
  affect code or resource loading. State which journeys were not exercised.

- Record cold and warm runs separately. A cached response is still a dependency;
  a browser cache hit does not establish that the server avoided upstream work.

## Measure JavaScript and CSS usage

1. Start DevTools Coverage or an equivalent supported browser profiler before
   navigation. Capture the initial view, then the scoped interaction sequence.
   Keep their observations distinguishable; a late capture misses early work.

1. Record each relevant script/stylesheet's loaded and unused byte counts,
   coverage scope, source owner, and transfer size when available. Coverage
   byte counts and compressed network transfer sizes are different quantities;
   do not combine them into one savings claim.

1. Trace heavy or poorly used resources to imports, shared layouts/providers,
   client boundaries, CSS entry points, third-party tags, and route chunks.
   Use build output and source maps where available. Mark framework/runtime
   overhead separately from code the application can safely change.

1. Before removing code, check other routes, interactions, breakpoints, dynamic
   classes, error handling, and third-party contracts. JavaScript not executed
   and CSS not matched during one recording are not necessarily dead code.

1. Prefer a narrow import, a correctly placed module, or an optional feature
   split when evidence supports it. Remove genuinely unreachable code only
   after checking consumers. Do not blindly purge styles or add a new build
   tool, dependency, or abstraction just to improve the coverage percentage.

## Attribute requests to consumers and triggers

For each suspicious request or request family, record:

- URL or operation, resource type, request count, initiator/call site, and bytes
  or timings relevant to the hypothesis; redact secrets from saved evidence.

- Owning route/block or justified shared capability, intended trigger, actual
  trigger, and whether the consumer exists or is needed in the current state.

- Classification: required now, required on interaction/visibility, shared,
  justified prefetch, or unnecessary/duplicate. Explain exceptions such as
  authentication, consented telemetry, shared fonts, or framework resources.

Trace fetch/XHR, document and RSC requests, route chunks, scripts, stylesheets,
images, fonts, and third-party resources when relevant. Inspect parent loaders,
global providers, mount Effects, query enablement/keys, subscriptions, and
prefetch configuration. Associate shared requests with all legitimate consumers
rather than demanding one physical request per component.

For Next.js Server Components and other server loaders, browser Network alone
cannot reveal outbound database or service calls. Use available server traces,
logs, instrumentation, or controlled upstream counters to establish ownership
and duplication; report missing access rather than claiming their absence.
Check installed-version prefetch, caching, deduplication, and revalidation
semantics before changing them.

## Optimize within the authorized scope

- Keep page-specific code/data out of shared entry points unless there is a
  demonstrated shared consumer. Place loading at the narrowest owner that can
  satisfy rendering, freshness, failure, accessibility, and SEO requirements.

- Defer optional heavy features and their requests until the intended trigger
  when the latency trade-off is acceptable. A dynamic import alone does not
  defer an independently mounted data query. Hiding markup with CSS does not
  prevent its component, imports, or Effects from running.

- Remove confirmed duplicate or unrelated loads. Preserve parallel fetching of
  essential independent data; do not create request waterfalls to reduce a
  request count. Use existing cache/deduplication mechanisms with correct keys,
  ownership, invalidation, and authorization boundaries.

- Treat prefetch as a deliberate latency/bandwidth/server-load trade-off.
  Scope a change to the affected link/route or feature when measurements justify
  it; preserve beneficial navigation behavior elsewhere.

## Verify the result

Repeat equivalent production scenarios after each coherent optimization.
Compare loaded/unused JS and CSS bytes, transfer bytes, request ownership and
counts, relevant timings, and user-visible behavior. Use repeated observations
when timing noise could change the conclusion.

Check that an unrelated route does not initiate the target feature's resources;
an optional unopened block does not start them without an explicit reason;
opening the block loads the required code/data and remains usable; and closing,
reopening, or navigating does not introduce duplicates or obsolete updates.
Account for preserved prefetch, shared code, cached results, and requests that
already started before a consumer disappeared. Do not substitute hidden UI for
evidence of absent network work.

Report baseline, change, result, artifact/trace references, retained exceptions,
and untested scenarios. If profiling or server observability is unavailable,
deliver the bounded investigation and missing evidence; do not claim measured
savings, complete request isolation, or optimization completion.

## Official documentation

- [Chrome DevTools Coverage](https://developer.chrome.com/docs/devtools/coverage)
- [Next.js prefetching](https://nextjs.org/docs/app/guides/prefetching)
