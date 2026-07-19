# js-HTF v0.1 Design

js-HTF is the JavaScript reference implementation of HTMT (HyperText Markup Templating): a templating engine that binds JSON data into HTML using `ht-*` attributes with JSONPath expressions, as documented in the [HTMT repository](https://github.com/ViewDescriptorProtocol/HTMT).

## Goals

- Implement the full documented HTMT attribute set: `ht-bind`, `ht-loop`, `ht-template`, `ht-attr-[name]`, `ht-show`, `ht-hide`, `ht-switch`, `ht-case`, `ht-class-[name]`, and every `ht-root-*` variant with the documented precedence rule (the local attribute wins over its `ht-root-*` twin).
- Browser-first: render live DOM in the browser; tests run in Node against happy-dom. The core never touches browser-only APIs beyond the DOM itself, so server-side rendering can be added later without redesign.
- Serve as the spec's conformance suite: every example in the HTMT docs becomes a test fixture.

## Non-goals (v0.1)

- No reactivity, state management, or event handling. Rendering is one-shot: `render(element, data)` produces the final DOM; re-rendering re-runs from a pristine copy.
- No arbitrary JavaScript in attribute expressions — only JSONPath plus the small comparison grammar below.
- No auto-initialization or DOM watching; that is htmx-HTF's role.
- No server-side (string) rendering target yet.

## Relationship to HTMX and Alpine.js

**HTMX** is complementary, not overlapping. HTMX transports HTML fragments and swaps them into the DOM; it has no built-in answer for JSON responses and delegates that to client-side templating. HTMT is that missing piece: HTMX moves the data, HTMT binds it. The htmx-HTF repository will provide the integration.

**Alpine.js** overlaps on rendering directives (`x-text`/`x-for`/`x-show` map closely onto `ht-bind`/`ht-loop`/`ht-show`) but differs in intent:

1. Alpine attributes contain arbitrary JavaScript evaluated at runtime; HTMT expressions are JSONPath plus a tiny comparison grammar — declarative, CSP-safe, and implementable in any language.
2. Alpine is a reactive mini-framework with component state and events; HTMT is a one-shot binding of server-provided JSON into markup.
3. HTMT is a language-neutral spec with js-HTF as its reference implementation — the same templates and data could be rendered by a JVM or Android implementation, which is the VDP cross-platform premise.

Guarding this boundary is a design constraint: features that push js-HTF toward Alpine's territory (state, events, reactivity) are out of scope for the spec, not just deferred.

## Technology choices

- **Plain ESM JavaScript with JSDoc types.** No build step; the source is the artifact. Types are checked with `tsc --checkJs` (no emit).
- **json-p3** is the sole runtime dependency: an RFC 9535-compliant JSONPath engine, CSP-safe (no `eval`/`new Function`), usable in browser and Node.
- **Vitest + happy-dom** for tests; **typescript** as a dev-only type checker.

## Public API

```js
import { render } from 'js-htf';

render(element, data, options?);
```

- `element`: the DOM element whose subtree contains `ht-*` attributes.
- `data`: the JSON data object; it is the root context (`$`) at the top of the walk and the permanent target of `ht-root-*` expressions.
- `options.templates`: where `ht-template` definitions are collected from (default: the element's owner document).
- `options.debug`: when true, warnings (e.g. unmatched paths) are logged with the element and expression concerned.

On first render, a pristine clone of the element's subtree is stored in a `WeakMap` keyed by the element. Subsequent `render` calls restore from the clone before rendering, making re-rendering with new data idempotent.

`render` never half-commits: the walk runs on the pristine clone and the result is swapped in only if the whole walk succeeds. A thrown error leaves the previously rendered DOM intact.

## Module layout

```
src/
  index.js       public API (render), pristine-clone bookkeeping
  walker.js      depth-first DOM walk, runs the handler pipeline per element
  context.js     context stack: { root, current } — what "$" resolves against
  path.js        JSONPath resolution via json-p3 (single-value and array modes)
  expr.js        expression layer: <path>, <path> == <literal>, <path> != <literal>
  handlers/
    template.js    ht-template registration; <template> elements are inert
    switchcase.js  ht-switch / ht-case branch pruning
    visibility.js  ht-show / ht-hide via the hidden attribute
    loop.js        ht-loop cloning and per-item recursion
    bind.js        ht-bind text binding
    attr.js        ht-attr-[name] attribute binding
    classes.js     ht-class-[name] conditional classes
```

Each handler is a focused module: it receives the element, the context stack, and helpers, and can be tested in isolation. The walker composes them in a fixed pipeline order per element:

1. `ht-template` — skip `<template>` elements in output (definitions were already collected in a pre-pass over `options.templates` before the walk starts).
2. `ht-switch` / `ht-case` — resolve the switch expression once; prune non-matching case branches.
3. `ht-show` / `ht-hide` — set or clear the `hidden` attribute.
4. `ht-loop` — clone the per-item template (children, or a referenced `ht-template`) once per array item, recursing with the item as the new current context.
5. `ht-bind` — bind text content.
6. `ht-attr-[name]` — bind attributes.
7. `ht-class-[name]` — toggle classes.

Every handler checks its `ht-root-*` twin: the root variant resolves against the root context, and when both the local and root variants are present the local one wins (per the HTMT rooting documentation).

## Semantics

- **Context and `$`.** `$` resolves against the current context: the whole data object at the top of the walk, the loop item inside `ht-loop`. `ht-root-*` always resolves against the original root data. In nested loops `$` is the innermost item; `ht-root-*` is the only escape hatch (no parent-context syntax).
- **`ht-bind`** sets `textContent` to the first JSONPath match, replacing placeholder children. No match renders the empty string (plus a debug warning). Values are always inserted as text, never parsed as HTML.
- **`ht-attr-[name]`** sets the attribute to the resolved value coerced to a string (`true` becomes an empty-string boolean attribute); `null`, `undefined`, or `false` removes the attribute (so boolean attributes like `disabled` behave naturally).
- **`ht-show` / `ht-hide`** toggle the standard `hidden` attribute. `ht-show` hides on a falsy result; `ht-hide` hides on a truthy result. The element remains in the DOM.
- **`ht-class-[name]`** adds the class when the expression is truthy, removes it otherwise.
- **`ht-switch` / `ht-case`.** The switch expression is resolved once. Child elements with `ht-case` are kept only when their literal strictly equals the resolved value; the rest are removed from the DOM. There is no default-case syntax.
- **`ht-loop`.** The expression must yield an array (e.g. `$.users[*]` or a filter). The element's original children are the per-item template: cloned, rendered with the item as context, appended in document order. Zero items leaves an empty container. When `ht-template="id"` accompanies `ht-loop`, the registered template's content is instantiated per item instead of the children.
- **`ht-template`** on a `<template>` element registers its content under the id; the element itself never renders. Referencing an unregistered id is a render error.
- **Expression grammar** (`expr.js`): a bare JSONPath (truthiness = JavaScript truthiness; missing path = false), or `<path> == <literal>` / `<path> != <literal>`. Literals are single-quoted strings, numbers, `true`, `false`, and `null`. `ht-case` values use the same literal syntax. Anything beyond this grammar belongs in data preprocessing, as the HTMT docs advise.

## Error handling

Errors split by whose fault they are:

- **Template errors throw.** Malformed JSONPath or expression syntax, `ht-case` outside an `ht-switch`, `ht-loop` over a non-array result, and unregistered template ids throw an `HtfError` naming the element and attribute. A reference implementation fails loud so incompatible templates cannot spread silently.
- **Data absences do not throw.** A path matching nothing renders empty (`ht-bind`), evaluates false (conditions), or iterates zero times (`ht-loop`). With `options.debug`, each absence logs a warning naming the element and path.

## Testing

- **Conformance fixtures**: every example in the HTMT docs becomes an integration fixture — template HTML, JSON payload, expected output HTML. The suite doubles as the spec's conformance suite and is reusable by future implementations in other languages.
- **Unit tests** per handler and for `expr.js`/`path.js` cover the edge rules in the Semantics section.
- **Type checking**: `tsc --checkJs` over the JSDoc annotations.
- **CI**: a GitHub Actions workflow runs the test suite and type check on push and pull request (node LTS), following the VDP repo's workflow pattern.

## Repo conventions

- Branches: work lands on `develop`, fast-forwarded to `main` (same as VDP and HTMT).
- `CHANGELOG.md` in Keep a Changelog format; `CONTRIBUTING.md` mirroring HTMT's.
- README: quick-start example, API reference, and the "Relationship to HTMX and Alpine.js" positioning section.
- MIT license (already in place).
