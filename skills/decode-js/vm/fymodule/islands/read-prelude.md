# Read the prelude

Part of the [`islands`](../islands.md) module: proves what the program's helpers are.

## 2. Algorithm

The islands' handlers call short names the program's outer function sets once at its start:
`o`, `a` (a call and an apply), `e`, `u`, `t` (push, pop, splice), `g` (a property copy), `s`, `bl`
(record constructors), `O` (a `ReferenceError` throw), `q` (`String.fromCharCode`), `c`
(`Uint16Array`), `Jl` (`Number`), `hn` (`toFixed`), `k` (the global object). The
decoder reads a handler's call by what the helper
does, so each helper's meaning is proved from what sets it, and from nothing writing it again.

1. **The setters run first.** The outer function's statements are run in order, stopping at the
   first one that could run program code. Function declarations are hoisted, so they are values
   from the start and are skipped. A `var` declaration's initializers are evaluated in order; one
   that is neither a known value (step 2) nor inert (a literal, `void <literal>`, `[]`, `{}`)
   stops the run. An `if` statement stops it unless it is the global-object chain (step 3).
2. **Values.** A free name (one the outer function does not declare) is the built-in of that name;
   `x.p` of a built-in is the built-in `x.p`; a declared name is its last value so far; a call
   `B(m)`, where `B`'s whole body is `return p0.call.bind(p0)`, or `m.bind(m)` for
   `m = Function.prototype.call`, is `m` **bound**: a function that calls `m` with its first
   argument as the receiver. A later setter of the same name replaces the value; an inert one
   clears it.
3. **The global object.** An `if` chain `if ("undefined" != typeof G1) N = G1; else if (…) N = G2;
   … else { if (…) throw …; N = Gn; }`, each `Gi` a free name among `globalThis`, `global`,
   `self`, `window`, every branch assigning the one name `N` or throwing, sets `N` to the global
   object.
4. **Function declarations** are read by their whole body, parameters and own `var`s renamed in
   order (`p0`, `p1`, …): `for (var p2 in p1) p0[p2] = p1[p2]; return p0;` is the **copy**;
   `throw new ReferenceError(p0 + " is not defined");` is **unbound**;
   `return p0.call.bind(p0);` is the **binder** (step 2); a body of exactly
   `this.f0 = p0, this.f1 = p1, …`, every parameter stored in order, is a **record** constructor
   with fields `f0, f1, …`.
5. **Meanings.** A bound `Function.prototype.call`, `apply`, `Array.prototype.push`, `pop`,
   `splice` means `call`, `apply`, `push`, `pop`, `splice`; a bound `Number.prototype.toFixed`
   means `to-fixed`; a bound `DataView.prototype.get<T>`
   (`Int8` to `Float64`) means `view-get` of type `T`; a built-in means itself (its dotted
   name); the global object, the copy, unbound and a record mean themselves.
6. **Never written again.** A name keeps its meaning only if no occurrence of the outer function's
   binding ([`host-names`](../host-names.md), one walk for all names) writes it other than the
   prelude's own setters: an assignment, an update, a `for-in`/`for-of` head, another declarator
   with an initializer, another function declaration. A setter's value is captured when it runs,
   so the bases it read (`Al` in `o = Y(Al)`) may be written later.

Worked example, from the template of `read-island.test.js`:

```js
var Gl = Array, Al = Function.prototype.call, sl = Gl.prototype.push;
function Y(l) { return l.call.bind(l); }
var o = Y(Al), e = Y(sl);
```

`Gl` is the built-in `Array`, so `sl` is `Array.prototype.push`; `Y`'s body is the binder, so `o`
is `call` and `e` is `push`. A function anywhere in the program that assigns `e` again takes its
meaning away: its calls are then plain calls of a host value.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readPrelude(top)` | A Map from helper name to meaning: `{ kind }` one of `call`, `apply`, `push`, `pop`, `splice`, `to-fixed`, `copy`, `unbound`, `global-object`, `binder`; `{ kind: 'view-get', type }`; `{ kind: 'record', fields }`; `{ kind: 'builtin', name }`. `top` is the program's outer function. | `scripts/fymodule-census.mjs`, `read-island.test.js`, `builtin-captures.js` ([`recover-builtin-captures`](../recover-builtin-captures.md), its `global-object`) |
| `builtinCaptures(top)` | The prelude's declarators whose name holds a built-in or a bound one (step 2) and passes step 6, a meaning of step 5 or not. | [`decode-islands`](../decode-islands.md) (step 4) |

Components (`islands/prelude.js`): `Prelude` (`value`, `bound`, `globalChain`, `run`, `setBy`)
for steps 1 to 3, `shapeOf`, `constructorFields` and `functionMeaning` for step 4, `meaningOf`
for step 5, `settledNames` and `writtenBeside` for step 6.

## 5. Known Gaps

- The global names a free name stands for are assumed to be the host's built-ins (`Array`,
  `String`, `Function`, `Uint16Array`, `Number`): a program that replaces one before the
  prelude runs is not
  told apart. The same assumption is the [`parseInt` fold](../fold-parse-int-literals.md)'s.
- A helper set by anything but the forms of step 2 is no helper; its calls are host calls.

## 6. Source

[islands/prelude.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/prelude.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template's prelude | Every helper with its meaning | `read-island.test.js`: "the prelude's helpers are proved from what sets them" |
| A bound `Number.prototype.toFixed` | `to-fixed` | `read-island.test.js`: "a run-time number rounded by the same calls keeps them" |
| A helper assigned again in a function | Not a helper; the island's stack unproved | `read-island.test.js`: "a helper the program writes again is no helper: …" |
| The real target | Every island read, none refused (its helpers proved) | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
