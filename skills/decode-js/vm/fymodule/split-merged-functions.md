# Split the merged functions

Pipeline stage: `split-merged-functions` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch, after [`fold-bound-calls`](fold-bound-calls.md) and before
[`decode-string-tables`](decode-string-tables.md), which reads the getters it makes.

## 1. Target

The fymodule encoder merged many functions into a few: a merged function takes an entry selector
among its parameters and runs the code of the function the selector names. Its flattened loop
starts at `S = [t0, …, tk][p - K] || d`; once [`lower-region-model`](lower-region-model.md) and the
backend have undone the flattening, that entry dispatch reads as a selector written once and tested
against literals:

```js
let S;
S = p - 0;
if (S === 0) { …function 0… } else { if (S === 1) { …function 1… } else … }
```

Every caller passes a literal selector: in a call, `__recovered_r_0_6(17, x)` (the program's
`n(l[6], null, 17, x)` through the bound `call`, made direct by
[`fold-bound-calls`](fold-bound-calls.md), or its `(0, l[6])(17, x)`), or bound once,
`n(bound_Function_prototype_call, null, Function_prototype_bind, __recovered_r_0_6, null, 17)`,
which is `__recovered_r_0_6.bind(null, 17)`. This stage writes, for each
selector some caller passes, the function it names, and makes each caller name that function
without the selector: `Be_17(x)`,
`n(bound_Function_prototype_call, null, Function_prototype_bind, Be_17, null)`. The merged function
goes.

It reads the tree only. A function any of whose callers or uses it cannot rewrite stays merged,
whole, as the earlier stages left it.

## 2. Algorithm

The merging is older than the slot-state flattening (the selector picks the flattened loop's first
state, [map](../../pipelines/fymodule.md#inferred-steps)), so it is undone after it
([P3](../../../decoding-method/rules.md#p3)), on the program the flattening's undo wrote.

1. **Recognize.** A function is merged when one of its parameters `p` is read
   exactly once and never written, that read being `p - K` (`K` a number) in a statement `S = p - K`;
   `S` is declared in the function without an initializer, written only there, and every read of
   `S` is in the function's own code and is a test `S op <number>` or `<number> op S`, `op` one of
   `===`, `!==`, `==`, `!=`. A parameter read anywhere else is data, not a selector: the function is
   not merged.
2. **Its own code allows a copy.** It is not async or a generator; every parameter is a plain
   name; its own code (an arrow's included) reads no `this`, `arguments` or `new.target`, and holds
   no direct `eval` and no `with`, which could read its names; its own name, as a function
   expression, is read nowhere. Removing the selector parameter and copying the function must not
   change what any of these would see.
3. **Its holder.** Either a function declaration whose binding is not the program's (a global is
   reachable from other scripts) and is never written again, its mentions every reference to that
   binding; or a statement `X = function …;` where `X` is a slot variable
   (its mark, `isSlotVariable`: the slot program's admission, [`slot-arrays`](slot-arrays.md), proves nothing
   reaches the slot but code naming `X`, [D5](../../../decoding-method/rules.md#d5)) and that
   statement is its only write; its mentions every read of `X`.
4. **Every mention is a call or bind with a literal selector.** With `i` the selector parameter's
   position:
   - a direct call, its callee the mention or `(0, mention)`: the selector is argument `i`; a call
     through the bound `call` is one by now ([`fold-bound-calls`](fold-bound-calls.md)), and one
     that stage keeps is a mention of no form here;
   - `n(X, t, B, mention, u, …)` with `n` and `X` the bound `call` (the prelude's
     `Function.prototype.call` bound to itself, as [`inline-wrappers`](inline-wrappers.md) proves
     it, or a recovered bound capture) and `B` the recovered capture of
     `Function.prototype.bind` ([`recover-builtin-captures`](recover-builtin-captures.md)): that is
     `mention.bind(u, …)`, the selector argument `5 + i`.

   The selector argument must be a number literal with no spread before it. Any other mention (the
   function passed as a value, stored, read) refuses the function.
5. **Specialize** (`specialize`), for each selector value `v` the mentions pass, a copy of the
   function in which `S` is the constant `v - K`:
   - every test of `S` becomes its value; an `if` or a conditional on a value keeps the branch it
     takes, an `if` with no branch left goes, `!` of a value is folded; a kept block joins the list
     around it when it declares nothing lexically;
   - the statement `S = p - K` and the declarator of `S` go; the block that declared `S`, unlabeled
     and declaring nothing else lexically, joins its list;
   - the parameter `p` goes;
   - every own `var` declarator without initializer and every nested function declaration that
     nothing in the copy reads or writes any longer goes, until none is left
     ([`host-names`](host-names.md) decides what a name refers to).

   Every other parameter stays, read by the copy or not: which end unread is decided once the later
   stages have removed what reads them ([`remove-unread-writes`](remove-unread-writes.md), step 5),
   by the copy's mark.

   The copy is named `<name>_<v>`: the merged function's name, or its slot variable's for an
   anonymous one, made new in the program.
6. **Rewrite.** Each mention's selector argument is removed and the mention (a direct call's whole
   callee) becomes the split function's name. Then the definition is replaced where it stood: a
   declaration by the split declarations; `X = function …;` by `var <name>_<v> = function
   <name>_<v>(…) {…}, …;`, so each split function becomes callable at the moment the merged one did,
   and the declarator of `X`, which nothing names any longer, goes.

The stage repeats from step 1 on a fresh scope until no unvisited merged function is left: a split
rewrites mentions inside other merged functions, which are then copied with those mentions already
rewritten.

Why it keeps behaviour: a call with selector `v` runs the merged function with `S = v - K`, so
every test the copy folded takes the branch the call would have taken, and the branches it dropped
never ran for `v`; nothing else in the function read `p` (step 1), and nothing could see the
parameter list or the function's identity change (step 2). Locals are per call, so a name several
branches use carries no value between them: each copy declares the names it uses. A bound
`mention.bind(u, v, …)` called later passes `v` to the merged function exactly as the split
function's `bind(u, …)` passes nothing in its place. Every mention is rewritten (step 4) before the
definition goes, so nothing reads the old variable or binding again. The bound `call` and `bind` stay
the program's own captures; only their arguments change
([F9](../../../decoding-method/rules.md#f9)).

Worked example (synthetic, `merged-functions.test.js`). The template's merged function, held in
`l[6]` and called `n(l[6], null, 0, "x")`, `(0, l[6])(1, "y")`, `(0, l[6])(5, "z")` and bound
`n(l[72], null, l[71], l[6], null, 1)`, decodes through the lowering, the slot program
(`__recovered_r_0_6`), the capture recovery (`Function_prototype_bind`,
`bound_Function_prototype_call`) and the bound-call fold (`__recovered_r_0_6(0, "x")`) to the
ladder on `__recovered_r_0_0 = p - 0` over positions 0 and 1 and the default. The split writes
three functions, the default's for the selector 5 no table position has:

```js
var M_0 = function M_0(a) {
    var r, s;
    s = a.length;
    r = "one:" + a + s + s;
    return r;
  },
  M_1 = function M_1(a) {
    var r, u;
    u = a.length;
    r = "two:" + a + u + u;
    return r;
  },
  M_5 = function M_5(a) {
    var r;
    r = "other:" + a;
    return r;
  };
g = n(bound_Function_prototype_call, null, Function_prototype_bind, M_1, null);
globalThis["RESULT"] = [M_0("x"), M_1("y"), M_5("z"), g("w")];
```

`s` and `u` were declared together in the merged function; each copy keeps the one it uses.

On the sample, step 1 takes every function holding an entry table (the outer function's `b`, and
functions held in slot variables), and each of their mentions is one of step 4's forms. A branch may
leave through its region label past the `return`, as one of `Be`'s does, and the copy keeps that.
`__recovered_r_0_5` (`Mn`) is no merged function: its first parameter is data (step 1).

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `splitMergedFunctions(ast, captures)` | Splits every merged function of `ast` in place; `captures` is [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s. Returns the census record below. | `decode.js` |
| `countMergedFunctions(ast)` | How many functions of `ast` step 1 recognizes, on a fresh scope. | `scripts/fymodule-census.mjs` |
| `specialize(fn, merged, value, name)` | The copy of step 5, marked (`extra.fymoduleSplit`). | `merged-functions.js` |
| `isSplitFunction(fn)` | Whether a function node carries that mark. | `unread-parameters.js` |
| `SELECTOR_TESTS` | The test operators of step 1. | `merged-functions.js` |
| `CallForms` (`call-forms.js`) | Step 4's forms, built from `captures`: `captured(node, scope, kind, name)`, `boundCall(node, scope)` and `formOf(path)`, the form `{ kind, call, value, first }` a mention of a function is in (`direct` or `bind`; `first` the index of the call's argument the function receives first, `value` the mention or `(0, F)` around it), or null. | `merged-functions.js`; `getter-order.js` and `table-reads.js` ([`decode-string-tables`](decode-string-tables.md)); `recipe-calls.js` ([`decode-string-recipes`](decode-string-recipes.md)) |

```js
merged = {
  found, split, kept,            // functions recognized; split; with no mention, kept
  refusals: [{ code, message, line }],
  written,                       // split functions made
  mentions: { direct, bind },    // mentions rewritten, by form
}
record = {                       // a merged function, read by step 1
  index,                         // the selector parameter's position
  offset,                        // K of S = p - K
  write, declarator, block,      // the statement writing S, its declarator, the block declaring it
  tests,                         // the test expressions reading S
}
```

Components: `merged-functions.js` holds `selectorWrite`, `selectorBinding` and
`readMergedFunction` (step 1), `Splitting.split` with `readsOwnContext` (step 2), `declaredHolder`
and `variableHolder` (step 3), `Splitting.mention` over `CallForms.formOf` (step 4; `Splitting`
extends `CallForms`),
and the rewrite (step 6); `selector-specialization.js` holds `specialize`, `Folding` and
`pruneUnused` (step 5).

### Refusals

| Code | When |
|---|---|
| `merged-function-kind` | async or a generator |
| `merged-function-params` | a parameter is a pattern, a default or a rest |
| `merged-function-context` | its own code reads `this`, `arguments` or `new.target` |
| `merged-function-dynamic-scope` | a direct `eval` or a `with` |
| `merged-function-own-name` | a function expression reads its own name |
| `merged-function-global` | its declaration is the program's |
| `merged-function-holder` | held other than by a declaration or `X = function …;` into a slot variable |
| `merged-function-written` | its binding or its slot variable is written again |
| `merged-function-mention` | a mention is no call or bind of step 4 |
| `merged-function-selector` | a mention passes no literal selector |
| `unexpected-exception` | any other exception |

- **Atomicity.** Steps 2 to 4 read every mention before anything changes; a refusal leaves the
  function and every mention as they were ([F1](../../../decoding-method/rules.md#f1)). A function
  with no mention is kept, not refused.
- **Selection.** A merged function is selected by what the program cannot run without: a
  parameter whose only use selects the code that runs ([F4](../../../decoding-method/rules.md#f4)),
  never by its name, its slot or the ladder's layout. The bind is proved through the capture
  recovery's record, never re-derived ([D5](../../../decoding-method/rules.md#d5)).
- **Derived state.** Each round clears Babel's path and scope cache and traverses afresh, so the
  bindings read match a fresh parse ([F3](../../../decoding-method/rules.md#f3)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `let S; S = p - K; if (S === i) {…} else {…}`, in a labeled or unlabeled block | [`lower-region-model`](lower-region-model.md#2-algorithm)'s entry dispatch, written by the backend; the backend's region label | recognized; the label kept |
| Code after the ladder, before `return` | the backend's join | in every copy |
| `l_N = function …;`, `var …, l_N, …;` | the program's slot write, the variable by [`lower-slot-program`](lower-slot-program.md) | the holder, by its mark |
| `l_N(k, …)`, `b(k, …)`, `(0, l_N)(k, …)` | the program; `l_N(k, …)` from its `n(l_N, null, k, …)` by [`fold-bound-calls`](fold-bound-calls.md), `(0, …)` from [`fold-temporaries`](fold-temporaries.md) and [`specialize-state`](dispatcher/specialize-state.md) | rewritten |
| `n(bound_Function_prototype_call, null, Function_prototype_bind, F, null, k)`, written by the capture recovery with its variables | the program's bind entries | rewritten when the record proves them |
| A holder's slot variable split into webs (`l_N`, `l_N_2`), each with the record | [`split-temporary-webs`](split-temporary-webs.md) | each web a slot variable of its own; a write in another web is no write of the holder |
| A function held in a slot of an array when the slot program refused (`l[N] = function …`) | [`lower-slot-program`](lower-slot-program.md), an admission code of [`slot-arrays`](slot-arrays.md#refusals) | `merged-function-holder` |
| A function whose selector-looking parameter is also data (`__recovered_r_0_5`) | the program | not merged |

## 5. Known Gaps

- The refusals `merged-function-kind`, `-params` and `-holder` are reached by no fixture; they are
  fail-closed.
- A selector tested other than by `===`, `!==`, `==`, `!=` against a literal is not recognized; no
  input has one.
- The split adds a header, a prologue and a declaration list per function; only the parameters and
  declarations nothing reads go.

## 6. Source

[merged-functions.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/merged-functions.js),
[selector-specialization.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/selector-specialization.js)
and [call-forms.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/call-forms.js); called by
`decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after
`foldBoundCalls` ([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[merged-functions.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/merged-functions.test.js)
decodes template outer functions with `decodeFymodule` and runs each against its original; the edge
cases are written in the lowered form the stage receives.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A merged function in a slot, called through `n` (direct by the bound-call fold), through `(0, …)` and bound, one selector the default | three split functions, each mention naming its own, each copy only its own variables | "a merged function in a slot splits by selector; calls, direct calls and binds name their own" |
| A merged function declaration | split declarations in its place | "a merged function declaration splits into declarations" |
| A `var` with no value in a nested list, used under one selector only (the split alone) | Gone from the other selector's function | "a declaration in a nested list goes from the functions whose selector leaves it unused" |
| A branch leaving through the region label | the copy keeps `break region0` and the code after the label | "a break of the region label leaves past the return in the split function too" |
| Code after the ladder | in every copy | "code after the selector ladder runs in every split function" |
| `this`, `arguments`, a direct `eval`, a non-literal selector, the function passed as a value | kept merged, the code in the census | "a function reading %s stays merged" |
| Its own name read | kept merged | "a function reading its own name stays merged" |
| Its slot variable written again, conditionally so the webs leave one variable | kept merged | "a function whose slot variable is written again stays merged" |
| At the program's top level | kept merged | "a merged function at the program top level stays merged" |
| The parameter also read as data | not recognized | "a selector parameter also read as data is no merged function" |
| The real target | the census's `merged` and the `mergedFunctions` axis | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
