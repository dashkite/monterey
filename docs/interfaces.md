# Monterey Interfaces

This document defines the architectural boundaries for `@dashkite/monterey`, a browser-focused URL-template routing registry built on RFC 6570 URL templates and the native browser Navigation API.
For complete signatures, parameter descriptions, and examples, read [Reference](reference.md) and the package [README](../README.md).

## Public Interface

The public interface exposes the `Registry` class as the default export of `@dashkite/monterey` (`src/index.coffee`).
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions upon invocation and fail fast on contract violations (such as throwing when expanding a link for an unregistered route query).

- **[`Registry`](reference.md#registry)** (default export): Prioritized URL-template routing registry coordinating route registration, polymorphic lookups, URL expansion, and browser navigation:
  - [`Registry.make`](reference.md#make): Static factory instantiating a `Registry` initialized with its own `@dashkite/url-router` `Router` table.
  - [`append`](reference.md#append): Registers a `{ template, data }` route entry at the tail of the routing table for lower-precedence or fallback matching.
  - [`prepend`](reference.md#prepend): Registers a `{ template, data }` route entry at the head of the routing table so specific patterns take highest priority.
  - [`add`](reference.md#add): Convenience alias for `prepend` that registers a `{ template, data }` route at highest priority.
  - [`query`](reference.md#query): Polymorphic lookup method dispatched via `@dashkite/generic` across constraint `Object` payloads (including `name` and `aliases` resolution via `@dashkite/joy/object`), `URL` instances, `Location` instances, and relative or absolute URL `String` targets, returning the matched route entry.
  - [`link`](reference.md#link): Resolves a `{ ...query, bindings }` route description against registered templates, encodes non-empty `bindings` via `@dashkite/url-codex`, and returns a resolved `URL` anchored to `window.location.href` (throwing an `Error` when no route matches).
  - [`navigate`](reference.md#navigate): Expands a route `target` description via `link` and triggers client-side navigation through the browser's native `navigation.navigate` API.

## Internal Interfaces

Internal interfaces separate URL normalization and parameter compaction helpers in `src/helpers.coffee` from the `Registry` coordinator in `src/index.coffee`.
Callers at these boundaries are trusted.
Internal helpers operate on contract trust and MUST NOT duplicate defensive boundary checks.

- **Routing Helpers Module (`src/helpers.coffee`)**:
  - `compact`: Filters an optional bindings map by omitting `null`, `undefined`, and empty-string (`""`) values prior to URL-template expansion.
  - `error`: Constructs `Error` instances prefixed with `"monterey: "` for consistent diagnostic reporting.
  - `XRL`: Internal URL normalization namespace exposing `XRL.make` (resolving relative strings or URL-like values against `window.location`) and `XRL.target` (extracting the combined `pathname + search` target string for `@dashkite/url-router` matching).

## Boundary Evolution

Boundaries remain fluid during active development.
Developers and agents MAY shift symbols between `src/helpers.coffee` and the public `@dashkite/monterey` surface provided they update the Contract Triad in lockstep:

1. **Update Code**: Add strict boundary precondition checks when promoting an internal helper to a public export, or remove duplicate guards when moving logic behind an internal boundary.
2. **Update Tests**: Update boundary precondition rejection tests and postcondition assertions in the corresponding test module while keeping `test/index.coffee` as a concise coordinator.
3. **Update Documentation**: Update both `docs/interfaces.md` and `docs/reference.md` to reflect the revised contract.
