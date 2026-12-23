# The `slot-arrays` module

Module of the fymodule decoder ([map](../../pipelines/fymodule.md#modules)); code in
[`slot-arrays.js`](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-arrays/slot-arrays.js).

## 1. Target

The fymodule program keeps its variables and its expression temporaries in slots of arrays: each
function declares `var v = [];` and works in `v[0]`, `v[37]`, …; the outer function does the same
in `l[k]`, and every nested function reads its program variables there (`l[10]`, `l[1]`). One
allocator laid the slots out: a slot holds a program variable in one place, a three-address
temporary (`v[70] = v[39][l[27]], v[71] = v[43] < v[70]`) or a loop's state in another. Once the
islands are decoded, [`lower-slot-program`](lower-slot-program.md) reads each slot as a register
and the backend writes it as a variable.

`slot-arrays` answers two questions about that storage, in the tree as it is now:

- before the slot program: which arrays are slot arrays, and whether anything observes one but
  through a literal index (the admission);
- after it: which variables the slot program's backend wrote, a slot's or a temporary's (the
  marks' predicates).

It reads a syntax tree, a node or a Babel binding. It provides:

- every slot array candidate, outermost function first, each with a read that admits it or
  refuses with a code;
- the predicates over the marks the slot program writes (`isSlotVariable`, `isRegisterVariable`,
  `isFunctionVariable`), which the later stages select by
  ([D5](../../../decoding-method/rules.md#d5));
- the removal of a slot variable's declarator once nothing else names it.

It never:

- rewrites an array or a member: the slot program writes the storage;
- writes a mark: [`lower-slot-program`](lower-slot-program.md#writing-it-in-place) owns the
  marks' shape (`extra.fymoduleRegister`, `extra.fymoduleSlot`, `extra.fymoduleCatch`);
- selects by a name's spelling, an array's size or the keys it uses
  ([F4](../../../decoding-method/rules.md#f4)).

## 2. Algorithm

### The admission

1. **Candidates.** Every function of the program, outermost first, and in each the declarators
   `A = [ … ]` of its own code (outside nested functions). A declarator is a candidate when the
   function indexes its binding of `A` by a number literal somewhere (`A[<number>]`,
   [`host-names`](host-names.md) deciding which occurrences are its binding). Any other array is
   no slot array. The program's own arrays are never candidates: a global is reachable from other
   scripts.
2. **Nothing observes the array but its slots.** A candidate's read refuses, with its code,
   unless:
   - its literal holds no elements (`slot-array-elements`), and it is a `var` declarator standing
     in the function's own body, so it is made once per call, before anything nested can capture
     it (`slot-array-place`);
   - the function, nested functions included, holds no `with` and no direct `eval`, which could
     reach `A` by a name computed at run time (`slot-array-dynamic-scope`);
   - every other occurrence of the binding is `A[<number>]` (`slot-array-escapes`); a second
     declaration of the name, a parameter or a function so named, refuses `slot-array-declaration`;
   - no slot is a call's callee, an optional call's or a tagged template's tag: that call passes
     the array as `this` (`slot-array-this`); no slot is deleted (`slot-array-delete`);
   - no slot is reached by the function's own code before the declaration: in a statement before
     it, or in a declarator before `A`'s in the same statement (`slot-array-before-declaration`).
     The original throws there, reading a member of `undefined`.

   Then the array is reached only through the members the read returns: no code can read or write
   a slot but by naming `A[K]`, so slot `K` is storage a register can stand for. The read returns
   each member `{ member, key, parent, field, inFunction }`.

Why a slot can become a variable once admitted: a fresh array has no element, so each slot reads
`undefined` until written, as a variable without initializer does; the array is made at the start
of each call, as the function's variables are; a nested function that names `A[K]` captures `A`,
and captures the slot's variable of the same call instead. Every way the array could be observed
other than through `A[K]` refuses, so reads and writes of the slot happen in the order those of
`A[K]` did. The array's identity, its `length` and its other properties are no longer made; the
read proves nothing reads them.

### The marks' predicates

The slot program's backend writes each register of a frame as `let` declarations at its
function body's top, and [`lower-slot-program`](lower-slot-program.md#writing-it-in-place) marks
each declarator by the driver's `variables` record: `extra.fymoduleRegister` on every one, and
`extra.fymoduleSlot` on a slot's, and `extra.fymoduleCatch` on each catch parameter its backend run wrote.
The later stages read the marks, never the names:

| Predicate | True for | Why the readers need it |
|---|---|---|
| `isSlotVariable(id)` | a declarator's identifier marked `fymoduleSlot` | the encoder's storage: the slots a capture or a merged function's holder was written to |
| `isRegisterVariable(id)` | a declarator's identifier marked `fymoduleRegister`, a slot's or a temporary's | the string evaluator runs the backend's `let`s as it runs `var`s |
| `isCaughtError(id)` | a catch parameter's identifier marked `fymoduleCatch` | the driver's census: a caught error the slot program wrote is no binding left in the backend's namespace |
| `isFunctionVariable(binding)` | a Babel binding that is a `var`, or a `let` whose identifier is marked `fymoduleRegister` | a variable of its function: the backend declares its `let`s at the body's top, before any code of the function runs, so each holds a value as a `var` of the function would; any other `let` is in its temporal dead zone until its declaration runs |

### Removing a slot variable

`dropUnusedSlotVariable(owner, name)` removes, from `owner`'s own body, the declarator of the
slot variable `name` (its identifier marked `fymoduleSlot`) when that declarator is the only
occurrence of the name that is the owner's binding; a declaration left empty goes from its
statement list. A stage that empties a slot ([`recover-builtin-captures`](recover-builtin-captures.md),
a capture's dropped write) calls it.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `slotArrayCandidates(ast)`, `SlotArray` | The candidates of step 1, outermost function first, each a `SlotArray` whose `read()` returns its members (step 2) or throws a `fymodule-frontend` refusal. | `slot-program/frames.js` |
| `isSlotVariable(id)` | Whether a declarator's identifier carries `extra.fymoduleSlot`. | `builtin-captures.js`, `merged-functions.js`, `decode.js` |
| `isRegisterVariable(id)` | Whether a declarator's identifier carries `extra.fymoduleRegister`. | `slot-arrays.js` (`isFunctionVariable`), `string-evaluator.js`, `decode.js` |
| `isCaughtError(id)` | Whether a catch parameter's identifier carries `extra.fymoduleCatch`. | `decode.js` |
| `isFunctionVariable(binding)` | Whether a Babel binding is a `var`, or a `let` whose identifier `isRegisterVariable`. | `fold-frame.js`, `fold-copies.js`, `string-tables.js`, `recipe-entries.js`, `table-reads.js`, `unread-writes.js`, `quiet-values.js` |
| `dropUnusedSlotVariable(owner, name)` | Removes from `owner` the declarator of the slot variable `name` once no other occurrence of the name is the owner's binding; a declaration left empty goes from its statement list. Returns whether it removed it. | `builtin-captures.js` |

Components: `slotArrayCandidates` with `functionsOf`, `arrayDeclarators`, `slotIndexed`
(step 1); `SlotArray.read` with `dynamicScope` ([`host-names`](host-names.md#3-implementation)) and `beforeDeclaration` (step 2).

### Refusals

`fymodule-frontend` refusals ([map](../../pipelines/fymodule.md#refusals)), thrown by `SlotArray.read`;
[`lower-slot-program`](lower-slot-program.md#refusals) refuses whole with the code.

| Code | When |
|---|---|
| `slot-array-elements` | the array literal holds elements |
| `slot-array-place` | not a `var` declarator in the function's own body |
| `slot-array-dynamic-scope` | a `with` or a direct `eval` in the function |
| `slot-array-escapes` | an occurrence of the binding other than `A[<number>]` |
| `slot-array-declaration` | the name declared again (a declarator, a parameter, a function) |
| `slot-array-this` | a slot is a call's callee or a tagged template's tag |
| `slot-array-delete` | a slot is deleted |
| `slot-array-before-declaration` | the function's own code reaches a slot before the declaration |

- **Atomicity.** A read changes nothing; its caller acts only once every candidate is admitted.
- **Derived state.** The module reads names with [`host-names`](host-names.md) on the current tree
  and keeps no cached scope ([F3](../../../decoding-method/rules.md#f3)). The marks live in
  `extra`, which `cloneNode` carries, so a declaration a later stage copies keeps them.

## 4. Dependencies

[`host-names`](host-names.md) (`hostOccurrences`), for the binding's occurrences; the refusal
protocol (`decline.js`). Nothing of this module imports a stage.

## 5. Known Gaps

- A nested function that reaches a slot and is called before the array is made would throw in the
  original and reads `undefined` after the slot program; the read checks only the function's own
  code. No input has such a call.
- `slot-array-this`, `slot-array-delete`, `slot-array-dynamic-scope`, `slot-array-declaration` and
  `slot-array-before-declaration` are reached only by hand-built fixtures.

## 6. Source

[slot-arrays.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-arrays/slot-arrays.js): the
admission, the predicates and `dropUnusedSlotVariable`.

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Each refusal of step 2 | The slot program refuses whole with the array's code | [slot-program.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program.test.js), "the stage refuses whole when an array is %s" |
| An array at the program top level | No candidate: `slot-program-none` | `slot-program.test.js`, "an array at the program top level is a global and no slot array" |
| A slot a nested function reads through the driver (`v[x]` reaching the array) | `slot-array-escapes`; the switch level stays | [decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js), "a slot state other code may write becomes one switch level over its mask" |
| The backend's `let`s, a slot's and a temporary's, taken as function variables; another `let` not | Folded as a `var`; the other kept | [fold-temporaries.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/fold-temporaries.test.js), "the backend's lets, a slot's and a temporary's, fold as a var does; another let is kept" |
| The evaluator over the backend's `let`s | Evaluated as `var`s; another `let` refuses | [string-tables.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/string-tables.test.js), "a getter declaring the backend's lets evaluates them as vars; another let refuses" |
| The captures and the merged holders read through `isSlotVariable` | Recovered and split | `builtin-captures.test.js`, `merged-functions.test.js` |
