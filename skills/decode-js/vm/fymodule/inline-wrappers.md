# Inline the case wrappers

Pipeline stage: `inline-wrappers` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

The fymodule flattening wraps a case body in a function and calls it in place:
`n(function () { … }, this)`, where `n` is `Function.prototype.call` bound to itself. Decoding
writes the function's statements where the call stood, its own variables renamed into the host, so
the case is plain statements of the function it runs in. Passthrough would leave every case behind
a call the later stages cannot see into: a header read inside it reads as a capture
([specialize-state](dispatcher/specialize-state.md)), and a state write inside it as a write from a
nested function ([`lower-region-model`](lower-region-model.md)).

A wrapper whose inlining could change what the program does is refused and stays a call. Nothing
else in the program is touched.

## 2. Algorithm

**What the call does.** `n = X.bind(X)` with `X = Function.prototype.call` makes `n(f, self)` the
call `X.call(f, self)`, which is `f.call(self)`: `f` runs once, with `this` the caller's `this`. A
statement `n(function () { … }, this)` therefore runs the function's body in place with the host's
`this`. The call is recognized by that binding chain, not by the name `n`
([F4](../../../decoding-method/rules.md#f4)): `n`'s only write is its declarator, initialized to
`X.bind(X)`; `X`'s only write is its declarator, initialized to `Function.prototype.call`; and
`Function` is not bound in the program.

**When the body's statements behave the same in place.** A call gives the body its own `this`,
`arguments`, return and fresh variables; written in place they are the host's. So the wrapper is
inlined only when none of these can tell the difference:

| The wrapper | In place it would | So |
|---|---|---|
| takes parameters, names itself, is async or a generator | lose them | refused |
| returns (outside nested functions) | return from the host | refused |
| reads `arguments` or a meta property | read the host's | refused |
| declares a function (outside nested functions) | hoist it into the host | refused |
| uses `this` in a host that is an arrow function | (not established) | refused |
| declares a `let`, `const` or class at its top | (not a `var`) | refused |
| declares a `var` that is not a dispatcher's `state` or `header`, nor an unused `bare` one | keep the variable's last value where each call started it `undefined` | refused |

The last row is the one that matters: a `var` of the wrapper is fresh on each call and becomes one
host variable inlined, alive across passes. It is safe only when every pass writes it before
reading it, which is what a dispatcher's state (the loop's init) and header (each pass) do
([`dispatcherRoles`](dispatcher/read-dispatcher.md#3-implementation)), or when it is never used.

**Inlining.** The wrapper's labels that a label around the call (up to the real host, through the
wrappers around it) already uses are renamed, with every `break` and `continue` naming them. Each
own binding is renamed to a name fresh in the **real host**, the function the statements run in
once every wrapper around them is inlined; then the call statement is replaced by the body's
statements.

**Order.** Wrappers are inlined innermost first (the statements are collected on exit of a
traversal), so an inner wrapper's statements are already in its outer wrapper when that one is
checked. Its variables already have names fresh in the real host, which need no second rename. A
refused wrapper stays a function; the wrappers around it are checked on their own.

Worked example, synthetic (`decode.test.js`):

```js
case 0:
  n(function () { 0 == K ? (out = x * 2, S = x > 0 ? 1 : 2) : (out = -x * 2, S = void 0); }, this);
  break;
```

`n` is `Yl.bind(Yl)`, `Yl` is `Function.prototype.call`; the function has no parameter, return,
`arguments` or own variable. The case becomes
`0 == K ? (out = x * 2, S = x > 0 ? 1 : 2) : (out = -x * 2, S = void 0); break;`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `inlineWrappers(ast)` | Inlines every wrapper of `ast` in place, innermost first, and marks the bound `call` it called through and the `call` that binds, both the flattening's ([`remove-unread-writes`](remove-unread-writes.md), machinery captures); returns `{ inlined, refusals }`, each refusal `{ code, message, line }`. | `decode.js` |
| `wrapperStatements(ast)` | The wrapper statements of `ast`, innermost first. | `scripts/fymodule-census.mjs` (its wrapper axis) |
| `isBoundCall(callee, scope)` | Whether the identifier `callee` is bound, by a declarator never written again, to `X.bind(X)` with `X` likewise bound to `Function.prototype.call`, `Function` free. | `call-forms.js` ([`split-merged-functions`](split-merged-functions.md)) |

Components (`wrappers.js`): `isBoundCall` and `isCallOfCall` (the binding chain), `wrappedFunction`
(a statement's wrapped function, or null), `realHost` and `isWrapped` (the host once the wrappers
around are inlined), `checkWrapper` (the table; `bodyUses` walks the body outside nested functions),
`enclosingLabels` and `renameLabels`, `markBoundCall`, `inlineWrapper`.

The stage works on Babel paths with their scopes, over the tree as parsed: it runs first, and the
renames go through `scope.rename` and `generateUid`, so the scope stays true while it runs. No later
stage reads Babel's scope; they read [`host-names`](host-names.md).

**Atomicity.** Every check runs before anything changes; a refused wrapper is untouched. An
exception other than a refusal is not caught here and ends the decode.

### Refusals

All are `fymodule-wrapper` refusals, recorded per wrapper in the census
([map](../../pipelines/fymodule.md#refusals)).

| Code | When |
|---|---|
| `wrapper-signature` | parameters, an own name, async or generator |
| `wrapper-return` | a `return` outside nested functions |
| `wrapper-arguments` | `arguments` or a meta property |
| `wrapper-function-declaration` | a function declaration outside nested functions |
| `wrapper-arrow-this` | `this` used where the real host is an arrow function |
| `wrapper-binding` | an own binding that is not a `var`, or a `var` with no dispatcher role that is used |

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `n(function () { … }, this)` as a case's statement, `n` and `r` both such bound calls | the fymodule flattening (inferred step, [map](../../pipelines/fymodule.md#inferred-steps)) | inlined |
| A flattened loop inside a wrapper, its `var` state and header declared in the wrapper | the same, nesting | their roles make them safe to inline |
| A case body written inline (every `return` and every `arguments` the sample has) | the same | not a wrapper; nothing to do |

## 5. Known Gaps

- The `this` of an arrow host is refused without a case that shows a difference; no fymodule
  wrapper is known to sit in an arrow function.
- A wrapper whose callee is the bound call reached another way (a member, a re-assigned alias) is
  not recognized.

## 6. Source

[wrappers.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/wrappers.js), called first by `decodeFymodule`
in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js)
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Two wrapped cases of one loop | Both inlined; no wrapper call left; behaves as the original | [decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js), "a flattened loop with wrapped cases becomes structured code" (`inlined` 2) |
| Each refusal code | The wrapper kept, its code in the census | |
| A wrapper nested in a wrapper | Both inlined, names fresh in the real host | |
| The real outer layer | The wrapper axis reads zero after the decode | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
