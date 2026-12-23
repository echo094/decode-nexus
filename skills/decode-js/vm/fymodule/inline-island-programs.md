# Write the island programs in place

Pipeline stage: `inline-island-programs` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch, after the register run of [`fold-temporaries`](fold-temporaries.md).

## 1. Target

The island decode writes each island as the backend's program: an IIFE holding the program's root
function and the root's one call, where the owner's IIFE call stood. Neither wrapper is the
source's: the owner's call was the interpreter's entry, and the program's functions are the
backend's frame for the island's root. This stage writes the program's statements in place of the
call, so the island's code reads as part of the host case it runs in.

The decode reads the tree only: nothing runs. A program the stage cannot prove equal in place stays
the call it was.

## 2. Algorithm

The stage works on the program call nodes the island decode placed
([`decode-islands`](decode-islands.md#3-implementation)), after the register fold, whose add-ons
remove the return a program's root makes and no call receives
([`fold-temporaries`](fold-temporaries.md#2-algorithm), step 5).

1. **The wrappers.** The call is `(function () { function F() { S } F(); })()`: no argument, no
   parameter, not async or a generator, no directive, the IIFE's body exactly the declaration of `F`
   and the statement `F();`, and `F` named nowhere else in that body. A final `return void 0;` of a
   body is dropped. Where the body left is exactly one statement calling a function expression in
   place (the same conditions, no name), that function's body replaces it, and again. On the sample
   the root only calls a function the island makes: `function F() { (function () { S'; return void
   0; })(); return void 0; }`, giving `S'`.
2. **Nothing of the function left.** No statement of the body may need the function it leaves: no
   `var` or function declaration anywhere outside a nested function (sloppy code hoists both into
   the host function), no `let`, `const` at the body's top (it would join the host's block) or
   class, no `return` outside an arrow, no `this`, `arguments` or `new.target` (an arrow shares the
   function's), no label (one could clash with a host label). A nested function other than an
   arrow owns what is inside it.
3. **The call's place.** Climbing from the call, each level must discard the value it gets: the
   operand of `!` or `void`, an element of a sequence, the right side of `&&` or `||`, up to an
   expression statement in a statement list. The replacement is built on the way up:
   - a sequence: its elements before the call as one statement, the replacement, its elements after
     as one statement;
   - `x && (…)`: `if (x) { … }`; `x || (…)`: `if (!x) { … }`, `x` evaluated once, first, as before;
   - `!` and `void` of `undefined` run nothing and go.
   Any other level (an assignment, an argument, the left of a logical, `??`) reads the value: the
   program stays a call.
4. **Write.** The expression statement is replaced by the statements built.

Why it keeps behaviour: each call takes no argument and passes no `this` the body reads, each
returns `undefined` (the root's value no one received went in the fold), and every level climbed
discards it; the body reads no binding of the functions it leaves (step 2) and the root's name
only its call reads, so every name in it resolves to the same binding in the host. Statements run
once, in the same order, on the same path: a sequence's elements are evaluated left to right as the
statements are, and `x && y` runs `y` exactly when `if (x)` does. A throw leaves the same way.

Worked example (synthetic, `inline-programs.test.js`): the template's island, its root `v[0] =
v[1]; return 7`, placed as `v[5] = 1, v[1] && (v[6] = 2, !function () {…}()), v[7] = 3;`. The fold
writes the program as

```js
(function () {
  function __recovered_function_0() {
    v[0] = v[1];
  }
  __recovered_function_0();
})()
```

(`return 7` gone: the root's one call is a statement). This stage writes the host statement as

```js
v[5] = 1;
if (v[1]) {
  v[6] = 2;
  v[0] = v[1];
}
v[7] = 3;
```

On the sample, `new RegExp("0+$")`'s program becomes its case's statements: the global check's
guard, then `l[73] = new k["RegExp"]("0+$");` and the host writes after it.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `inlineIslandPrograms(ast, programs)` | Writes each program of `programs` (each `{ call }`, [`decodeIslands`](decode-islands.md#3-implementation)'s) in place of its call, in place. Returns `{ inlined, kept }`, the programs written in place and those left as calls. | `decode.js` |

Components (`islands/inline-programs.js`): `programBody` and `ownBody` (step 1), `ownsNothing` and
`ownedByFunction` (step 2), `placed` (step 3).

- **Atomicity.** A program is written in place whole or stays a call; every check runs before the
  host statement is replaced ([F1](../../../decoding-method/rules.md#f1)).
- **Selection.** Programs are the call nodes the island decode returned, never found by the
  `__recovered_function_` name ([F4](../../../decoding-method/rules.md#f4)).
- **Derived state.** One traversal replaces each host statement through Babel, which requeues the
  new statements, so a program inside another program's host statement is reached in the same
  walk ([F3](../../../decoding-method/rules.md#f3)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `(function () { function F() { S } F(); })()`, S without `return` | the backend's program driver, through [`decode-islands`](decode-islands.md) and the fold | S written in place |
| S one statement `(function () { S'; return void 0; })();` | the island: its root makes a function and calls it | S' written in place |
| `!program()` as a statement; `…, program(), …`; `x && (…, program(), …)`, `x \|\| (…)` | the encoder's owner call, kept by the island decode | split, or an `if` |
| The call's value read (`v = program()`) | none on the sample | kept as a call |

## 5. Known Gaps

- No program on the sample is kept; the refusal conditions of step 2 and a value-reading place are
  kept, fail-closed, and reached only by the template.
- A conditional's arm (`x ? … : …`) holding a program is not climbed; no input has one.

## 6. Source

[islands/inline-programs.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/inline-programs.js);
called by `decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) right after
`foldIslandRegisters`, on the programs `decodeIslands` returned
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[inline-programs.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/inline-programs.test.js)
decodes template islands, placed by the template's `around` option, with `decodeFymodule` and runs each
against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A program as a statement | `v[0] = v[1];` in place, no `return 7`, no recovered function | "a program called as a statement is written in its place" |
| In a sequence | `v[5] = 1, v[6] = 2;`, the body, `v[7] = 3;` | "a program in a sequence splits its statement around it" |
| In a discarded `&&` arm | `if (v[1]) { v[6] = 2; v[0] = v[1]; }` | "a program in the arm of a discarded && is an if" |
| In a discarded `\|\|` arm | `if (!v[9]) { … }` | "a program in the arm of a discarded \|\| is an if on the negated test" |
| The root only calls a closure it makes | the closure's body in place | "a program whose root only calls a closure it makes runs the closure body in place" |
| The value read | kept as a call | "a program whose value is read stays a call" |
| The real target | the census's `programs` | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
