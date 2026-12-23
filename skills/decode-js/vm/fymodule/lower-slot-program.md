# Lower the slot program to a program model

Pipeline stage: `lower-slot-program` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch, after [`rename-island-bindings`](rename-island-bindings.md).

## 1. Target

The fymodule program keeps its storage in slot arrays: each function declares `var v = [];` and
works in `v[k]`, the outer function in `l[k]`, which every nested function reads
([`slot-arrays`](slot-arrays.md#1-target)). Once the islands are decoded,
these arrays are the encoder's storage, the registers of a VM the encoder compiled the program to.
This stage writes the program that uses them as one
[program model](../switch/vm-switch-boundary.md#host-code), rooted at the outer function: each slot a
register, the parameters, named locals and enclosing variables host code.

The stage is all or nothing: every slot array must be admitted, or the stage refuses whole and its
input stays as it is.

## 2. Algorithm

### The record

`readSlotProgram` reads the frames and registers every later step uses:

1. **Admission.** Every slot array candidate (a `var A = [ … ]` its function indexes by a literal)
   is admitted by the [`slot-arrays`](slot-arrays.md#the-admission) module's read
   (step 2): an empty array, a `var` of its function's
   body, every other occurrence of its binding a literal-index member, none called as a method,
   tagged or deleted, none reached before the array is made, and no `with` or direct `eval`. The
   occurrences are the binding's, by scope: a catch parameter `l` shadowing the outer array is no
   slot. One refusal refuses the stage, with that array's code.
2. **The root.** The slot owner whose function holds every other slot owner. The driver writes the
   root as a function taking nothing, so the root must be a function expression called once with
   no argument, with no parameter, and its own code (nested non-arrow functions apart) reading
   neither `this` nor `arguments`.
3. **Frames.** The root, every slot owner, every function whose own code holds a slot member, and
   every function between one of them and the root. A function under the root that is none of
   these names no register and stays host code. Frames are numbered in tree order, the root 0.
4. **Registers.** A frame's slot arrays in declaration order, each from the frame's next free
   register: slot `k` of an array with base `b` is register `b + k`. Then each `try` of the
   frame's own code, in tree order, takes the next register as its catch register, so no
   temporary is ever a handler register (the backend keeps every write to a handler register,
   [Dead definitions](../switch/vm-switch-values.md#dead-definitions)). A frame's slots and catch
   registers take its registers below `registerCount`; temporaries come above.
5. **Captures.** A member of an enclosing frame's array, in a frame's own code, is captured by that
   frame and by every frame between it and the owner, so each closure site can pass it on. A
   frame's captures are ordered by owning frame, then register.

```js
!function () {               // frame 0, l: registers 0 to 2
  var l = [];
  l[2] = 3;
  var helper = function (x) { return x + 1; };   // no frame: host code
  var between = function () {                    // frame 1, captures (0, 2)
    return function f(a) {                       // frame 2, v: registers 0 and 1; captures (0, 2)
      var v = [];
      v[1] = l[2] + a;
      return helper(v[1]);
    };
  };
}();
```

### A frame's function

Each frame is one function of the model, its cases in one PC space for the whole program (labels
patched once every frame is laid out):

1. **Head.** A `js-block` `var a, b, …;` of every name the frame's own code declares by `var`, the
   slot arrays apart: `var` hoists to the function's top and never resets a parameter, so the
   rendered function binds them as the source did. A frame below the root takes its parameters as
   `hostParams` (identifiers, the last one may be a rest, `hasRest`); the root takes none.
   Then the body's top-level function declarations, hoisted as the language hoists them: one
   naming no register as written (a `js-block` at the function's top level, so still a
   declaration); a frame's a `closure` written by `host-write` to its name, which joins the `var`s,
   the head's `var` block tagged as the head with these names (`extra.fymoduleHead`). Value planning folds the
   closure into the write, `f = function (…) {…}`, and once the backend has written the program
   each such write becomes the declaration again ([Writing it in place](#writing-it-in-place));
   its text is the backend's, as for every frame (`Function.prototype.toString` reads are
   [`restore-function-sources`](restore-function-sources.md)'s).
2. **Statements** (below). The body's end returns `undefined`.
3. **Expressions** (below).

### Statements

A statement naming no register is a `js-block` as written, unless control leaves it: a `return`,
or a `break` or `continue` whose target lies outside it (as a host block, a `continue` would skip
an update the model writes, a `break` would leave a `try` body without its `handler-pop`). A
`throw` is always the model's. A straight run of such statements is one `js-block`, as a loop's
region model holds a state's host code: the state walk writes a transfer-bearing sequence as one
statement per item, and a first-pass flag's `F && update; F = 1;` is then one head for
[`fold-loop-flags`](fold-loop-flags.md) to read. The rest is lowered to control:

| Statement | Lowered as |
|---|---|
| `e;` | `e` for its effects |
| `var x = e` | `e` naming a register: a write of `x` where it stood; any other `e`: a `js-block` `var x = e;` where it stood, the source's shape, which the outer function's prelude is read by ([`recover-builtin-captures`](recover-builtin-captures.md)); the slot array's own declarator nothing |
| `return e`, `throw e` | `e`, then `return` or `throw` (`void 0` when absent) |
| `if (c) A else B` | `c`, a `branch` when false to B, A, a jump past B |
| `while`, `for (init; c; u)`, `do … while` | the head, the test's `branch` out, the body, the continue point (the update), the jump back; a do-while's test branching back when true |
| a block, a labeled statement | its statements; a `break` of a label goes past the statement |
| `break`, `continue` | a `handler-pop` per `try` body it leaves, then a jump to the target's exit or continue point |
| `try { B } catch (e) { C }` | the island lowering's protocol: `catch-setup` to C with the caught value in a register, B, `handler-pop`, a jump past C; a throw in B enters C with the handler gone |

- **Catch parameters.** The parameter is the try's catch register (step 4), the `catch-setup`'s
  exception register; a try carries it as a tag (`extra.fymoduleCatch`) the state walk's clones keep,
  so each lowering of a copied try uses it; each read of its binding (by scope: `catch (l)` under the root's
  `l` reads the error) is that register. A nested function reading one refuses.
- **Refused:** `finally`, a `return` inside a `try` body, a `switch` that is no switched loop, a
  block declaring a lexical name that names a register, a function declaration below a function
  body's top level.

### Switched loops

A switched loop (the switch level's record, [`slot-state-loops`](slot-state-loops.md)) is lowered
by the shared state walk ([`lower-region-model`](lower-region-model.md#3-implementation),
`StateWalk`) with a slot sink: the walk owns the control (the pending state, the transfers, the
joins, the entry dispatch, exit labels) and hands the sink each run of statements, each value it
tests and the loop's exit.

| Sink member | The slot sink |
|---|---|
| `nextPc`, `emit(operation)` | the program's PC space; a `return` inside a `try` body refuses |
| `run(statements)` | the run, adopted, through the frame's statement lowering |
| `value(node)` | the node, adopted, through the frame's expression lowering |
| `temporary()` | a temporary of the frame, held until the loop is laid out |
| `exit()` | a jump past the loop |

The init's other writes run first, then a jump to the walk's start. The exit labels are the labels
around the loop that end where it ends, read from the tree as the region driver reads them.

- **Adoption.** The walk specializes a clone of each state's statements (a case several states
  enter is laid out once per state), so the sink adopts each node it is handed: parents set, each
  `A[K]` whose `A` is by scope an admitted slot array that frame's register, catch reads read again,
  and a clone of a frame's function that frame's closure site (each frame's function carries its id
  in `extra.fymoduleFrame` while the stage runs, which a clone keeps).
- **The state.** The walk drops every write of the state, so each switched loop's state must be a
  slot used nowhere outside its loop. This is checked once on the program as written, before any
  clone exists: a clone's slot members are not the original's, so a check on an inner loop cloned
  into an outer loop's case would see its own occurrences as outside it.

### Expressions

A subexpression naming no register (no slot member, no frame's function) is host code: one
`expression` value as written; a literal (a string, number, Boolean, null, `void 0`, a negated
number) a `literal` or `undefined`; `this` the model's `this`. The rest is lowered in the source's
evaluation order:

| Form | Operations |
|---|---|
| `v[k]` of the frame; of an enclosing frame | register k, no case; an `upvalue-read` of its capture |
| `a op b`, `op a`, `typeof a`, `void a`, `delete o[k]` | `binary`, `unary`, `typeof`; the operand's effects then `undefined`; `property-delete` |
| `o[k]`, `o.p` | `property-read`, a property name as its string literal |
| `f(args)`, `new F(args)`; `o[k](args)` | `call` without receiver, or `construct`; the object and key, the method's `property-read`, the arguments, a `call` with the object as receiver |
| `[a, b]`, `{ k: a }` (plain keys) | `array`; `object` with each key a literal register |
| `a, b` | `a` for its effects, then `b` |
| `c ? x : y`, `a && b`, `a \|\| b` | the compiler shape value planning rebuilds ([conditional](../switch/vm-switch-values.md#conditional-values) and [logical](../switch/vm-switch-values.md#logical-values) values): a test and arms writing one register; the left value, a branch past the right side |
| `v[k] = e`, `v[k] op= e` | `e` into register k; the old value and `e` into a `binary` into k |
| `l[k] = e` (enclosing) | `e`, then `upvalue-write` |
| `x = e` | `e`, then `host-write` for a binding of the program, `global-write` for a name no scope declares |
| `o[k] = e`, `o[k] op= e` | `property-write`; the old value read, `e`, the `binary`, the write |
| `x++`, `--x` | the old value read, `-(-old)` (ToNumeric), that `+` or `-` 1 stored; the value the number or the new value |
| a function that is a frame | `closure` of its entry: a capture of this frame's register `local`, one this frame inherits `upvalue` |

- **A slot is written once.** `A[k] = X` is lowered straight into the slot's register, unless X ends
  in a form that writes its destination before its last step (`writesEarly`: a logical, an update, an
  assignment to anything but a slot of the frame or a plain member, also as a sequence's last item
  or a conditional's arm). That X is lowered into a temporary, then copied: its later steps, a
  function they call or a handler a throw enters may read the slot.
- **Operand order.** An operation reads its register operands when it runs, after every operand
  evaluated later, so a register operand is copied into a temporary where a later operand may
  write it: one assigning or updating that slot, or, for a register some frame captures, one that
  may run code (a call, `new`, a property access, a coercing operator, a global read). Value
  planning folds the copies it proves; its [earlier slots](../switch/vm-switch-values.md#single-use-folding)
  rule keeps a folded call after a captured read the model orders before it.
- **Updates.** `-(-old)` is ToNumeric for every value; the stored `number ± 1` differs from the
  source only for a BigInt, which throws where the source adds `1n`.
- **Temporaries** are a stack above the frame's slots: an expression frees what it allocated once
  its value is in its destination.

### Writing it in place

`writeSlotProgram` lowers the program, folds each frame's first-pass flags (`foldFrameFlags`:
[`fold-decided-tests`](fold-decided-tests.md) then [`fold-loop-flags`](fold-loop-flags.md) on the
frame's function, the frame's own function node the host and the loop), has the backend write it
([`emitVmSwitchProgram`](../../pipelines/vm-switch.md#program-driver-order)), writes each frame's hoisted
declarations back, and puts the body of the root function it wrote in place of the outer
function's body. A shell holding more than the root (the for-in enumeration helper) refuses.

The host declarations come back by the head's tag, never by a name's spelling, for each `var`
block tagged `fymoduleHead` (the backend writes a `js-block`'s statements as clones, `extra` kept)
standing at the top level of a function body. First the hoisted declarations: the statements after
the head, until every hoisted name is found, must be one write `f = function (…) {…};` of an
anonymous function expression for each hoisted name, in any order, and the hoisted declarations
naming no register written as they stand (the frame emits both in source order; a declaration
runs nothing). Each becomes `function f(…) {…}` where it
stood, the same parameters and body, and its name leaves the head. None of the source's code runs
before those writes (the frame's head comes first), so the closure the write made is the one the
declaration makes, its `.name` and `.length` the same. A head not so followed keeps its writes and
names (`hoisted.kept`); one not at a function body's top level stays whole. Then the head keeps
only the names no other `var` of the function's own code declares (an initializer left in place,
`var x = e;`), and goes when it keeps none: each name is declared as often as the source declared
it, so a binding's first declarator is the one holding its value, as readers of a definition
([`fold-bound-calls`](fold-bound-calls.md)' bound `call`) take it. [`split-merged-functions`](split-merged-functions.md)
reads a merged function held by a declaration, and the outer function's prelude skips
declarations.

Last, each variable the backend wrote is marked, by the program driver's `variables` record (each
emitted variable's function, register and web), never by its name's spelling: a declarator whose
name the record holds carries `extra.fymoduleRegister = { frame, register, web }`, and, with a
register below its frame's record count that is no try's catch register, `extra.fymoduleSlot`, the
same record. Those registers are the encoder's storage; the registers above are the stage's
temporaries and the catch registers, marked by their register only. The host folds and the stages that
decode or remove what a function's variables hold take every marked variable
(`isFunctionVariable`). The later stages that read the slots as variables ([`recover-builtin-captures`](recover-builtin-captures.md),
[`split-merged-functions`](split-merged-functions.md)) select by this mark (`isSlotVariable`).
Each catch parameter whose `vmCatch` mark names this run of the program driver (its result's
`run`; [`vm-switch-emit`](../switch/vm-switch-emit.md)) carries `extra.fymoduleCatch = { frame }`, the
frame its function lowered; a copied island program's caught error keeps its own run and stays
unmarked. The driver's census reads the three marks (`isCaughtError`) to count the bindings the
slot program did not write ([`frontend-driver`](frontend-driver.md)).

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `writeSlotProgram(ast)` | Lowers and writes the slot program in place, each frame's flags folded and its hoisted declarations written back; returns the backend's result with `folds`, `{ tests: { decided, kept }, flags: { folded, kept } }` summed over the frames, `hoisted`, `{ written, kept }`, and `marks`, `{ slots, temporaries }`, the backend's variables marked as slots and those marked by their register only, and `functions`, `[{ input, written }]`: each function the backend wrote for a frame other than the root (by its `extra.vmFunction` mark, which the write-back's declarations keep) with the input function the frame lowered; and `named`, how many of those written functions took their input's own name: a frame lowered from a named function expression is written with that name, since inside it the name reads the function itself and outside the program reads it as the function's `name` (a declaration's name is a binding, written back by the hoisted write-back). A refusal (`fymodule-frontend` or `vm-switch`) leaves `ast` as it was. | `decode.js`, the unit tests |
| `foldFrameFlags(model, record)` | The two flag folds on each frame of the model, in place; returns the `folds` counts. | `writeSlotProgram` |
| `lowerSlotProgram(ast)` | `{ model, record }`: the program model (each frame a function, the root id 0 with no parameter, any other with `hostParams`), or a refusal. | the unit tests |
| `readSlotProgram(ast)` | The record, or a `fymodule-frontend` refusal: `{ root, frames, members, catches, parents }` (`parents` each node's parent). `frames` are `[{ id, node, parent, arrays, registerCount, captures }]`, the root first: `parent` the enclosing frame's id (null for the root), `arrays` `[{ name, base }]`, `captures` `[{ frame, register }]` (capture i is `captures[i]`). `members` maps each slot member node `A[K]` to `{ frame, register }`, the array's frame and the slot's register; `catches` each `try` of a frame's own code to `{ frame, register }`, its catch register. | the unit tests |

Components (`slot-program/frames.js`): `slotArrayCandidates` and `SlotArray.read`
(`slot-arrays.js`, step 1); `checkRoot` (step 2); `innermostFunctions`, `functionParents`,
`chain` (step 3); the register loop of `readSlotProgram` and `catchRegisters` (step 4); the
capture loop (step 5).
`slot-program/program.js`: `lowerSlotProgram`, `foldFrameFlags`, `writeSlotProgram`.
`slot-program/program-state.js`: `SlotProgram` (the shared state: which nodes name a register,
globals, captured registers, entry labels), its `bindCatch`, `catchRegister`, `slotByScope`,
`adopt`, the frame and catch tags (`untag`). `slot-program/frame-lowering.js`: `FrameLowering`
(`head`, `hoistedFunction`, the statements, the end). `slot-program/host-declarations.js`:
`writeHostDeclarations` (the write-back). `slot-program/emitted-marks.js`: `markVariables` (the
marks), `frameFunctions`, `nameFrameFunctions`. `slot-program/statements.js`: `StatementLowering` (the forms,
the targets and their try depth, the try protocol), `leaves`. `slot-program/expressions.js`: `ExpressionLowering` (registers and
temporaries, `operands` with the copy rule, `mayWrite`, `mayRunCode`, one method per form through
`FORMS`); `writes.js` the assignments and updates, each target but a frame's own slot read and written through `placeOf`, and `writesEarly`; `forms.js` the operator sets, `memberKey`,
`literalValue`; `cases.js` the PC space and labels (`CaseBuilder`, `Label`).

### Refusals

`fymodule-frontend` refusals ([map](../../pipelines/fymodule.md#refusals)); the
[`slot-arrays`](slot-arrays.md#refusals) admission codes pass through.

| Code | When |
|---|---|
| `slot-program-none` | no slot array candidate |
| `slot-program-root` | no slot owner holds every other one; or the root is not a function expression called once with no argument and no parameter, or its own code reads `this` or `arguments` |
| `slot-program-key` | a slot key that is no array index |
| `slot-program-expression` | an expression form the table does not lower (a spread, `??`, a hole, a computed or method key, a compound `&&=`) |
| `slot-program-statement` | a statement form not lowered (`switch`, `finally`, a `return` inside a `try` body), a `break` or `continue` with no target, a function declaration, a lexical or destructuring declaration naming a register |
| `slot-program-catch` | a nested function reads a catch parameter; a `try` lowered with no catch register tag |
| `switched-state` | a switched loop's state is no slot of the program |
| `state-escapes` | a switched loop's state slot is used outside its loop |

The walk's codes ([`lower-region-model`](lower-region-model.md#refusals)) and `switched-shape`
([`slot-state-loops`](slot-state-loops.md)) pass through.
| `slot-program-parameter` | a frame parameter that is neither an identifier nor a last rest of one |
| `slot-program-shell` | the backend's program shell holds more than the root |

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `var v = [];` in a function, `v[k]` | the program | a frame's array, its slots registers |
| The outer function's `l = []`, `l[k]` in nested functions | the program | the root's array; its slots captured by the frames reading them |
| `l: try { … } catch (l) { … break l; }` | the program | the catch parameter is its own binding, no slot |
| A function reaching no slot | the program | host code |

## 5. Known Gaps

- The driver does not run the stage.
- An inner switched loop in an outer one's case is lowered once per outer state that reaches it,
  as the walk lays out a shared case once per state; the copies are cases the backend reads.
- Updates are inexact for a BigInt (above), and the output writes a slot's `x++` as
  `x = - -x + 1`, never as the source's operator. The [switch model](../switch/vm-switch-boundary.md)
  has no update value, and js-confuser-vm's compiler lowers an update to a move, a constant and an
  add, so an update form there would be one producer's
  ([F6](../../../decoding-method/rules.md#f6)); the backend carries no data of an operation to the
  statement it writes, so no stage after it can tell these statements from the program's own
  without reading their shape or names ([F4](../../../decoding-method/rules.md#f4)).
- The output can hold a block directly inside a block (`if (t) { { … } }`), which the input does
  not write; it first appears after this stage. Its cause is not diagnosed.

## 6. Source

| File | Holds |
|---|---|
| [frames.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/frames.js) | `readSlotProgram` and its components |
| [program.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/program.js) | `lowerSlotProgram`, `foldFrameFlags`, `writeSlotProgram` |
| [program-state.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/program-state.js) | `SlotProgram` |
| [frame-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/frame-lowering.js) | `FrameLowering` |
| [host-declarations.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/host-declarations.js) | `writeHostDeclarations` |
| [emitted-marks.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/emitted-marks.js) | `markVariables`, `frameFunctions`, `nameFrameFunctions` |
| [expressions.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/expressions.js) | `ExpressionLowering` |
| [statements.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/statements.js) | `StatementLowering`, `leaves` |
| [loops.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/loops.js) | `lowerSwitchedLoop`, `SlotSink`, `exitLabels`, `checkSwitchedStates` |
| [writes.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/writes.js) | `assignment`, `assignSlot`, `update` |
| [forms.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/forms.js) | the operator sets, `memberKey`, `literalValue`, `unsupported` |
| [cases.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/cases.js) | `CaseBuilder`, `Label` |
| [slot-arrays.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-arrays/slot-arrays.js) | `slotArrayCandidates`, `SlotArray` (admission, shared) |

## 7. Fixtures

[slot-program.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program.test.js) reads the
record on hand-written sources in the fymodule template's shape.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A root, a function between, a slot owner reading the root's slot, a helper reaching none | Frames root, between, owner; the helper none | "the frames are the root, the slot owners and every function between them" |
| A function reading only an enclosing slot, inside a function reading none | Both frames | "a function reaching only an enclosing slot is a frame, and so is every function around it" |
| Slots of the root and of a nested owner; two arrays in one function | Registers by base and key; consecutive bases | "each slot is a register of its array's frame", "two arrays of one function take consecutive registers" |
| A root slot read two frames down | Captured by both | "a slot of an enclosing frame is captured by every frame between" |
| A nested array indexed by a value | The stage refuses `slot-array-escapes` | "the stage refuses whole when an array is read other than by a literal index" |
| A root with a parameter, an argument, a read of `this` or `arguments`; two unrelated owners | `slot-program-root` | "the root refuses %s" |
| `this` and `arguments` in a nested function | Admitted | "a nested function's this or arguments is not the root's" |

[slot-program-expressions.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program-expressions.test.js)
writes hand-written programs in place and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Slots, literals, a host `var` with and without initializer | Behaves as the source; host writes | "slots, literals and host variables become registers and host writes" |
| `l[1] + (l[1] = 5)`; an array reading a slot it then writes | The old value read first | "a register operand is read before a later operand writes it" |
| `l[3] + f()`, f writing `l[3]` through a capture | The old value | "a captured register is read before a later call writes it" |
| `G = …` undeclared, `local = …` declared | `globalThis["G"] =` and `local =` | "an assignment to an undeclared name writes the global; a declared one its variable" |
| Postfix and prefix updates of slots, host variables and members, of strings | ToNumeric values | "updates write the old value as a number, then store it plus or minus one" |
| `l[0] += (l[0] = 10, 1)`, `h \|= …`, `o.k *= …` | The target read before the right side | "compound assignments read their target before the right side" |
| `l[0].x += (l[0] = …, 2)`, `l[2][l[3]] += (l[3] = "b", 5)`; a call on the right side replacing the object | The object and key read first are written | "a compound member write goes to the object and key read before its right side writes their slots", "a compound member write goes to the object read before a call on its right side replaces it" |
| `l[0] = l[0]--`, `l[1] = l[2] && l[1]`, `l[3] = l[3].a += 1`; `l[0] = l[1] && f()` with f reading the slot or throwing | The slot keeps its old value until X is finished | "a slot is written once its value is finished: the value still reads the slot", "a slot is written once its value is finished: a function it calls reads the slot, a throw keeps it" |
| `o.m(a)`, `o["m"](a)` | `this` is `o` | "a method call passes its object as this" |
| `a ? x : y`, `a && b`, `a \|\| b` into slots | Written as the operators | "conditional and logical values are written as their operators" |
| A frame two levels down reading and writing a root slot | Behaves as the source | "a nested frame reads and writes the root slots it captures, through a frame between" |
| A nested frame's own slots, parameters, `this` | Behaves as the source | "a nested frame's own slots, parameters and this" |
| Arrays, objects, `new`, `typeof`, `delete`, `void`, sequences, a RegExp | Behaves as the source | "arrays, objects, new, typeof, delete, void, sequences and a regular expression" |
| A nested frame `function (a, ...rest)` | Its parameters as written | "a nested frame's rest parameter stays its host name" |
| A spread argument | `slot-program-expression`; the program unchanged | "a form not lowered refuses the stage and leaves the program as it was" |

[slot-program-statements.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program-statements.test.js)
(through the shared [harness](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program-harness.js)).

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Nested `if`/`else` on slots and a host value | Behaves as the source | "if and else on slots and host values" |
| `while`, `do-while`, `for` with `break` and `continue` | Behaves as the source | "while, do-while and for loops with break and continue" |
| `continue outer`, `break outer` from an inner loop | Behaves as the source | "a labeled continue and break reach the outer loop" |
| `if (l[0] === skip) continue;` in a `for` whose update is a slot | Lowered | "a host statement control leaves is lowered, its test host code" |
| A catch reading its parameter; one not reading it | The caught `TypeError` | "try and catch: the caught value is the catch parameter, unread or read" |
| `l: try { … } catch (l) { …; break l; }`, under the root's `l` | Admitted, the catch's reads no slot; behaves as the source | "a labeled try left from its catch by break, the catch parameter shadowing the root's array" |
| A `break` out of a `try` body in a loop, then a throw in a later `try` | The later catch's | "a break out of a try body pops its handler: a later throw is not that catch's" |
| `finally`; a `return` inside a `try` body | `slot-program-statement` | "a finally and a return inside a try body refuse" |
| A method call after a `try` | Its temporaries fold or go | "a try's catch register is its own: a temporary after the try is no handler register" |

[slot-program-loops.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program-loops.test.js);
the harness marks each hand-written one-level loop with its record, as the switch level leaves it.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A switched loop over root slots: sequences, a conditional state write, an exit | No `switch`; behaves as the source | "a switched loop over slots becomes the code its states run" |
| A nested frame's switched loop reading and writing a root slot | Behaves as the source | "a nested frame's switched loop reads the root's slots through its captures" |
| A case holding a `try` and a `for`; `l: try { loop }` left by `break l` from a case | Behaves as the source | "a case holding a try and a loop, and a labeled try left by break from a case" |
| A frame's function written in a case | That frame's closure | "a frame's function in a case is that frame's closure site" |
| An inner switched loop in an outer loop's case | Behaves as the source | "a switched loop in an outer one's case, lowered with each state that reaches it" |
| The state read after its loop | `state-escapes` | "a switched loop whose state is used outside it refuses" |

[slot-program-declarations.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program-declarations.test.js).

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A declaration naming no register, called before it | As written; `.name` kept | "a declaration naming no register stays as written, hoisted at its frame entry" |
| A frame's declaration, called before it, reading a slot written after | `function twice(x)` again, its name out of the `var`s; `.name`, `.length`, `typeof` the source's | "a declaration that is a frame is written back as a declaration of its closure" |
| A prelude: `var k = null, s = "a"` before a slot read and the global chain | `var k = null; var s = "a";` where they stood, each declared once (the head keeps `n`), the slot read's initializer a write | "an initializer naming no register stays its declarator where it stands" |
| Slots 1 and 2, a catch register, an update's temporary read twice | Every variable carries its register; slots also `fymoduleSlot`, the catch register and the temporary not; `marks` counts both kinds; the caught error `fymoduleCatch` `{ frame: 0 }` | "the variables the backend writes for slots are marked, its temporaries and catch registers not; its caught error marked as its own" |
| A caught error another run of the program driver wrote, in a host function the slot program copies | Copied with its `vmCatch`, no `fymoduleCatch` | "a caught error another backend run wrote, in host code, is not marked as the slot program's" |
| A slot-held named function expression, a frame, calling itself by its name; its `.name` read | `= function Mn(`; the recursion and `.name` the source's; `named` 1 | "a frame written from a named function expression keeps its name: its own reads and its name" |
