---
description: Review web performance, unused browser JavaScript/CSS, and
  page/block request ownership; verify authorized optimizations with measurements.
kind: active
name: review-for-performance
---

# Review for performance

## Trigger

Use for a requested performance review, browser code coverage or loading audit,
authorized performance optimization, or a material performance risk introduced
by a change. Scope a broad request to concrete routes and user journeys before
profiling; a review alone does not authorize implementation.

## Goal

Identify credible performance consequences, unnecessary loaded JS/CSS, and
requests without a justified page or block consumer. Distinguish measurements
from hypotheses; when optimization is authorized, reduce demonstrated costs
without breaking behavior or shifting a larger cost to another user path.

## Investigation / reasoning

1. Identify the changed user path, relevant metric or resource budget,
   execution environment, and before/after state. Use the product's
   device and network context rather than universal thresholds.

1. Trace changed work on the critical path: network, JavaScript,
   rendering, layout, assets, state/effects, cache behavior, and memory
   lifetime. Consider input frequency and data volume where relevant.

1. Inspect moved imports, client boundaries, route-specific resources,
   repeated work, unbounded lists, and synchronous blocking. For images
   and motion, use relevant guidance from
   `.agents/knowledge/source-derived-patterns.md`.

1. For browser coverage, route/block loading, or a broad frontend optimization
   request, follow [the browser code and request audit](references/browser-code-and-request-audit.md).
   Measure JS/CSS usage over the relevant interactions, and attribute requests
   to their actual consumer and trigger on both browser and server boundaries.

1. Compare available traces, request data, timings, bundle output, or
   memory observations under matching conditions. If measurements are
   absent, specify the smallest experiment that can falsify the risk.

## Decision rules

- Code shape and bundle size alone do not establish a user-visible
  regression. Connect the mechanism, frequency, and affected path.

- Do not optimize by adding caches or memoization without identifying
  cost, invalidation, and memory trade-offs.

- Browser code coverage means used/unused JS and CSS during recorded scenarios,
  not test coverage. Unexecuted code is a candidate for investigation, not proof
  that it can be removed. Do not optimize toward an arbitrary 100% target.

- Every request must have a justified route, block, shared capability, or
  explicit prefetch consumer. Check whether it starts at the appropriate time;
  a hidden optional block must not trigger unrelated work merely because a
  global layout or provider mounted. Preserve required SSR data and justified
  shared resources. Do not disable framework prefetching globally by default.

- A review may end with a hypothesis and measurement plan. Do not claim
  faster behavior from inspection alone or make unsolicited fixes.

## Actions

Report each finding as changed work, triggering scale or interaction,
affected outcome, evidence, confidence limits, and a proportionate next
step. Separate measured regressions from unmeasured risks and explicitly
retain changes whose costs are acceptable for the product.

When implementation is authorized, apply the smallest evidence-backed change
through `implement-minimal-change`. Examples include narrowing imports,
splitting optional code, moving data loading to its owner, or removing duplicate
fetching. Preserve public behavior and verify that deferred work still loads
when its consumer needs it. A review-only request receives findings and a plan.

## Verification

Check that comparisons use equivalent inputs, environments, and states.
For an authorized optimization, repeat the measurement and correctness
checks; account for noise and shifted costs. When measurement cannot
run, record the missing evidence instead of a performance verdict.

For a browser loading audit, include before/after JS/CSS coverage and byte
counts, a request ownership record, and positive and negative loading checks:
required resources arrive when needed, and unrelated or unopened consumers do
not initiate their resources without a documented reason. Distinguish browser
network observations from server-side fetch evidence and untested states.

## Completion criteria

Findings explain a credible cost mechanism and its user impact, measured
claims are reproducible within stated limits, and remaining hypotheses
have a bounded validation plan. Review completion is not optimization
completion.

## Graph

```yaml
may-trigger:
  - analyze-build-pipeline
  - design-test-strategy
  - implement-minimal-change
  - research-unknown-api
references: [source-derived-patterns, verify-before-claiming]
```
