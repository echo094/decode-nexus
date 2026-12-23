# Fold the bound calls

Pipeline stage: `fold-bound-calls` ([map](../../pipelines/fymodule.md#frontend-order)), after vm-switch:
after [`recover-builtin-captures`](recover-builtin-captures.md), whose record names the captured
bound `call`, and before [`split-merged-functions`](split-merged-functions.md),
[`decode-string-tables`](decode-string-tables.md) and
[`decode-string-recipes`](decode-string-recipes.md), which read only the direct calls it leaves.

## 1. Target

The fymodule program calls its own functions through `n`, the prelude's `Function.prototype.call`
bound to itself (`var Yl = Function.prototype.call, n = Yl.bind(Yl);`, the `n` the case wrappers
use, [`inline-wrappers`](inline-wrappers.md)): `n(__recovered_r_0_6, null, 17, x)` is
`__recovered_r_0_6.call(null, 17, x)`. Beside them stand direct calls of the same functions
(`__recovered_r_0_6(17, x)`, the input's `(0, l[6])(17, x)`). This stage writes each
call through `n` as the direct call `__recovered_r_0_6(17, x)` where the two run the same function with the same
`this`. Passthrough leaves `n(F, null, …)` beside `F(…)`, and every later stage that reads a call
of a function would have to read both forms.

It reads and rewrites calls only; the function called, the bound `call` and its declaration stay
(the case wrappers and the binds still read it). A call it cannot prove stays as it is.

## 2. Algorithm

1. **The calls.** A call `n(F, T, a…)` is a candidate when `n` is the bound `call`: the
   prelude's, as [`inline-wrappers`](inline-wrappers.md#3-implementation) proves it (`isBoundCall`,
   by the binding chain, not the name), or the capture
   [`recover-builtin-captures`](recover-builtin-captures.md#3-implementation) recorded as
   `Function.prototype.call` bound, never written again.
2. **The callee is one function.** `F` is a function expression written in place, which is the
   function called, or a name whose binding is written once, by a function the program makes: a
   function declaration, a declarator or an assignment of a function
   expression (`heldFunction`), or a function expression's own name read inside it, which always
   holds that function. Every call of `F` then reads that function, whether `n` reads `F` or the
   direct call does; a value `F` gets another way (a parameter, a copy, a member read) is not
   proved a function, and the call is kept.
3. **The `this` is absent.** `T` is `null`, the global `undefined` (no binding of that name) or
   `void` of a literal. A function called through `n(F, T, …)` runs with `this` `T`; called
   directly it runs with `this` `undefined`. A sloppy function takes either as the global object;
   a strict function sees the value it is given. So:
4. **The function sees the same `this`.** `F`'s function is sloppy (no `"use strict"` directive in
   it or a function around it, outside any class), or it reads no `this` (in its body or an arrow
   function's in it; a nested non-arrow function has a `this` of its own). Otherwise the call is
   kept.
5. **Rewrite.** The call becomes `F(a…)`: the callee `F`, the arguments after `T`, spread
   arguments as they were.

Why it keeps behaviour: `n(F, T, a…)` evaluates `n`, `F`, `T`, then `a…`, and calls `F`'s value
with `this` `T`; `F(a…)` evaluates `F`, then `a…`, and calls it with `this` `undefined`. `n` and
`T` are a name never written again and a constant: reading them runs nothing. Steps 3 and 4 make
the `this` the function sees equal. The one difference is a call reached
before the write of a name `F`, when `F` holds `undefined`: both throw a `TypeError`, with different messages (in V8, `n`'s reads
"Function.prototype.call was called on undefined…", the direct call's "F is not a function"). No call the program makes
after its functions are written differs.

Worked example (synthetic, the first test in `bound-calls.test.js`):

```js
var Yl = Function.prototype.call, n = Yl.bind(Yl);
(function () {
  var F = function (a, b) { return a + b; };   // F: one write, a function (step 2)
  function G(a) { return a * 2; }
  RESULT = [n(F, null, 1, 2), n(G, void 0, 3), n(F, undefined, 4, 5)];
})();
```

`F` and `G` are each written once, by a function; the `this` of each call is absent; both
functions are sloppy. The three calls become `F(1, 2)`, `G(3)` and `F(4, 5)`; `n` and its
declaration stay.

On the sample, every call through `n` passes `null` as its `this`; the stage runs before the
split, where the callees are the slot variables holding the program's functions (`__recovered_r_0_6`, `__recovered_r_0_11`,
`__recovered_r_0_5`, written once each, slots the slot program writes as variables, [`lower-slot-program`](lower-slot-program.md)).
What it keeps: the binds through the captured `call` and `bind` (`n(X, null, B, F, u)`, the callee
`X` the bound `call` itself), and calls of a parameter or of a name written several times.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `foldBoundCalls(ast, captures)` (`bound-calls.js`) | Steps 1 to 5 over `ast`, in place; `captures` is [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s. Returns `{ folded, kept }`, the calls written and the candidates of step 1 left (binds included). | `decode.js` |
| `holderOf(fn)` (`held-functions.js`) | The binding the function `fn` (a path) is held by, written once: its declaration's name, or the name a declarator or an `=` assignment writes it to; or null. | `table-reads.js`, `recipe-calls.js` |
| `heldFunction(binding)` (`held-functions.js`) | Step 2: the function `binding` holds (a path), its one write a function the program makes whose holder is `binding`, or a function expression's own name; or null. | `bound-calls.js`, `quiet-values.js`, `unread-parameters.js` |

Components (`bound-calls.js`): `CallForms#boundCall` ([`split-merged-functions`](split-merged-functions.md#3-implementation), step 1), `calledFunction` (step 2, a name by `heldFunction`), `absentThis` (step 3), `strict` and `readsThis` (step 4).

- **Atomicity.** Each call is decided and written alone; a call kept is left whole.
- **Selection.** The bound `call` by its binding chain or the capture record, the callee by the
  function itself or its binding's one write ([F4](../../../decoding-method/rules.md#f4),
  [D5](../../../decoding-method/rules.md#d5)), never by a name.
- **Derived state.** The rewrite reuses the callee and argument nodes; the stage clears Babel's
  path cache before it traverses and crawls the program scope at the end, so later stages read
  bindings as a fresh parse gives them ([F3](../../../decoding-method/rules.md#f3)).
- **Order.** It runs before every stage that reads calls of the program's functions, so those
  read the direct form only: `CallForms#formOf` reads a mention as a direct call or a bind, and
  the string evaluator calls a function value directly
  ([P3](../../../decoding-method/rules.md#p3)).

It refuses nothing: a call not proved is counted as kept.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `n(l_N, null, k, …)`, `l_N` a slot variable `l_N = function …;` | the program; the variable by [`lower-slot-program`](lower-slot-program.md), split by [`split-temporary-webs`](split-temporary-webs.md) | written `l_N(k, …)` |
| `n(F, null, …)` inside `F = function F(…)`, through its own name | the program | written `F(…)` |
| `n(function z(q) {…}, null, x)` | the program's function in a slot read once, folded into the call by [`fold-temporaries`](fold-temporaries.md) | written `function z(q) {…}(x)` |
| `n(bound_Function_prototype_call, null, Function_prototype_bind, F, null, k)` | the program's binds, the captures named by [`recover-builtin-captures`](recover-builtin-captures.md) | kept: the callee is the bound `call` |
| `n(zn, null, 54)`, `n(v, null, …)` with `v` a parameter, a copy or written several times | the program | kept |
| `n(function () { … }, this)` | the case wrappers | inlined earlier by [`inline-wrappers`](inline-wrappers.md); one refused there is kept (its `this` given) |

## 5. Known Gaps

- A callee a name holds through a copy or a member read (`v = nr["parseInt"]`) is kept, the
  function behind it unknown.

## 6. Source

[bound-calls.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/bound-calls.js) and
[held-functions.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/held-functions.js); called by
`decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after
`recoverBuiltinCaptures` ([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[bound-calls.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/bound-calls.test.js) decodes
hand-written calls with `decodeFymodule` and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A function written once by a declarator and a declaration; `null`, `void 0` and `undefined` as `this` | all direct | "a call of a function written once is a direct call" |
| A callee written twice, a parameter | kept (step 2) | "a callee no single write proves a function keeps the call" |
| A `this` given | kept (step 3) | "a this given keeps the call" |
| A sloppy function reading `this`, a strict one not reading it, a strict one reading it | the first two direct, the third kept (step 4) | "a sloppy function reading this, or a strict one not reading it, is called directly; a strict one reading it is kept" |
| A function calling itself through its own name | direct | "a function calling itself through its own name is called directly" |
| A function in place: sloppy reading `this`, strict not reading it, strict reading it, a `this` given | the first two direct, the others kept | "a function in place is called directly under the same this conditions" |
| A function a temporary holds, folded into the call by the host fold | direct | "a function the host fold writes into the call is called directly" |
| Calls through `n` read by the later stages | the split, the tables and the recipes read them as direct calls | `merged-functions.test.js`, `string-tables.test.js`, `string-recipes.test.js` |
| The real outer layer | calls made direct and kept, in the census | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
