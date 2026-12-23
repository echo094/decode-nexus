# Fold the decided tests

Pipeline stage: `fold-decided-tests` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

Some islands leave the choice of their case's next state to a flag: the island program writes a
variable of the host's outer function (`l[0]`, the register `__recovered_r_0_0` once
[`lower-slot-program`](lower-slot-program.md) has run) as its last statement, and the
one state its case jumps to tests that flag against a number: `v[37] = 27 === l[0] ? 642 : 593`. Once
[`inline-island-programs`](inline-island-programs.md) has written the program in place, the write
and the test stand in the same flattened loop, and the test always takes the same arm. Left in the
model, the backend writes the test as it is: a bare `27 === __recovered_r_0_0;` where both arms meet, or
`if (!(9 === __recovered_r_0_0)) break region;` where the arm never taken leaves the region.

The fymodule flattening also dispatches some `for` loops' first-pass flag as a state of its own: the
loop's test state writes `F = 1`, the init `F = 0`, and the state every pass enters tests the flag
alone, `S = F ? <update state> : <test state>`, the update state running the update and going on to
the test state. The state may first reset variables of the loop's body,
`N = void 0, M = void 0, S = F ? <update state> : <test state>`. The flag is 0 on the edge from the
init and 1 on every back edge, so this test too always takes one arm per edge. Left in the model, the backend writes it as
`while (!F ? void 0 : update, F = 1, test)`. (The other spelling of the flag, `F && update` inline
in the test state, is [`fold-loop-flags`](fold-loop-flags.md)'.)

The fold decides such a test on each edge whose value of the variable is known: the edge goes
straight to the arm the test takes. The backend then never sees the test on that edge, and drops
the test and the dead arm as unreachable code once no edge reaches them
([`vm-switch-emit`](../switch/vm-switch-emit.md#unreachable-code)). The flag's writes are left as they are;
once no test reads them, [`remove-unread-writes`](remove-unread-writes.md) removes them as unread
writes. For a dispatched loop flag, the update then runs on the back edges only and the loop's
test is entered from the init directly: the backend writes an ordinary loop ending in its update.
Passthrough would keep the test, the dead arm and the flag.

It works on the [region model](../switch/vm-switch-boundary.md#region-models) of one loop, after
[`lower-region-model`](lower-region-model.md) and before [`fold-loop-flags`](fold-loop-flags.md),
and changes the model in place. A test it cannot decide on an edge stays on that edge.

## 2. Algorithm

1. **The model.** One function's cases: a loop's region model, or a frame of the slot program
   ([`lower-slot-program`](lower-slot-program.md)). Each definition's uses are the control solver's
   reaching definitions, so a register the lowering reuses for unrelated temporaries is read per
   definition.
2. **The tests.** A test ends in a `branch` and tests one variable `V`, either compared with a
   number by `===` or `!==`, either side (`K === V`, `V !== K`), true when `V` holds `K` (`===`) or
   does not (`!==`); or `V` alone, true when the number `V` holds is neither 0 nor NaN. Two
   lowerings of `S = test ? a : b` give one:
   - **Host:** a case assigning to a register an `expression` making that test of a name `V`, then
     the branch on that register, entered (through jump steps) only from the assign, and the
     assign's definition read by the branch alone. `lower-region-model` lowers `S = test ? a : b`
     to exactly this pair; it cuts a state at its transfers, so code written before the test in the
     same state is a case of its own on the edge into the test. The comparison may also be loose,
     `K == V` or `V != K`, with the same truth: a test is decided only on an edge carrying a number
     (step 3), and a number compares with a number loosely as strictly. Where an edge carries none,
     the test stays and runs as written.
   - **Register** (a slot program's frame): the longest straight run into the branch of cases that
     run nothing and throw nothing (a number, a copy, `===` or `!==`, an `upvalue-read`), each
     entered only from the one before and each definition read only inside the run; the branch's
     condition then holds `V`, a copy of it, or `V` compared with a number. `V` is a register read
     from before the run, or a capture the run reads. The inline `F && update` and the dispatched
     `S = F ? a : b` both lower to such a run. A loose comparison is no run case: a decided edge
     skips the whole run, and a loose comparison of two registers neither of which is `V` could
     run a `valueOf` there.

   The edges into the test's first case are the test's. A test is read only when some case writes
   `V` a number (a part `V = <number>`; an `assign` of a number to the register; an `upvalue-write`
   of the capture from a register holding a number there, by the solver's literal reads): otherwise
   no edge can carry a value (step 3.2), and the test is neither decided nor counted. A branch on a
   temporary some other case assigns a number is such a test too; its edges carry no value, so it
   is counted kept and nothing changes.
   A test's **resets** are the straight run of cases before it, each entered only from the one
   before, that write only constants to other variables: a `js-block` whose parts all write a
   constant to a name other than `V` (`x = <literal>` or `x = void <number>`), or an `assign` of a
   literal or `undefined` to a register other than `V`. A dispatched loop flag's state resets the
   body's variables this way, so entry and back edges meet at the resets, ahead of the test.
3. **Per variable**, the tests of `V` are decided together:
   1. `V` is the **host's own** when the function holding the loop declares it (a parameter, a
      `var`, a function name). A host variable that a nested function writes may change between any
      two cases: every test of it is kept. A name that a scope inside a case's code declares again
      is not one binding: every test of it is kept. Each case's code (a block's statements, the
      nodes its operation holds) is read in a block of its own, so a lexical declaration at a
      case's top hides the name too. A nested frame's code is no case (its function is a `closure`
      operation): a name it declares again is its own, and the frame's tests are still read; a
      nested function written as host code inside a case is case code. A register is the frame's own; one a closure captures
      may change between any two cases, so every test of it is kept. A capture (an enclosing
      frame's register) is an outer variable.
   2. **`V` along the edges.** A forward pass to a fixpoint gives `V`'s value before each case,
      shared with [`fold-loop-flags`](fold-loop-flags.md#2-algorithm) (step 2.2 there), over the
      backend's control edges ([`solveControl`](../switch/vm-switch-control.md), solved again
      after a retarget): unknown at the region's entry; after a case, the last `V = <number>` among
      its parts; where two edges join with different values, unknown. A handler route (a throw in a
      `try` body, and the catch's edge from its setup) carries the value its case was entered
      with where that case writes `V` nowhere, and unknown otherwise, since a throw leaves the case
      part-way. Between that write and the case's end:
      - for the host's own `V`, the value is lost only at another write of `V`, since only the host
        and nested functions can write it, and none of these does;
      - for an outer `V`, any function may write it, so the value is lost at any part that could
        run code: only another number written to `V` or a number written to a name the host
        declares may follow the write; an operation that may throw (and so run code) loses it.
      - `V` may also be a register (a frame of the slot program): an `assign` of a number gives
        that number, any other write of the register (a case's `destination`, a route's write)
        loses it. A `host-write` of a name is a write of that name.
   3. **Each edge into a test**, read through jump steps as in `fold-loop-flags` (a jump runs
      nothing), carries the value after its source case. For a test with resets, the edges are
      those into the resets instead, each carrying the value after its source and then after the
      resets (step 3.2's rule applied to them), and a decided edge goes to a **copy of the resets**
      followed by a jump to the arm: one copy per arm, shared by every edge decided to that arm. An edge with a known value goes to the
      arm the test picks for that value: for a branch taken `when: 'false'`, the branch's target
      when the test is false, its `nextPc` when true; the reverse for `when: 'true'`. The region's
      entry and an edge with an unknown value keep the test. An edge that falls through from its
      source (its `nextPc`) goes to the arm through a new `jump` case
      ([retarget](#3-implementation)): the arm may lie below the source, and the jump keeps the
      edge a transfer, which the backend writes as `continue` where the arm is a loop's update.
   4. A test is **decided** when every edge into it carries a value, and then every edge is
      retargeted; otherwise it is **kept** and no edge into it changes
      ([F1](../../../decoding-method/rules.md#f1)): an edge decided beside one kept would enter the
      arms beside the test, so a loop would get a second entry or a conditional's arms would stop
      meeting, which the backend refuses (`unemittable-structured-control`).

The fold preserves behaviour: on a retargeted edge the comparison would have read the value the
edge carries, since nothing between the write and the test could change it (step 3.2), and it runs
nothing and throws nothing. Past resets, the edge still runs them, in their copy, before the arm:
they write constants and run no code, and the test, which reads only `V`, would have run after
them and changed nothing they wrote. The comparison itself: the edge carries a number, and a comparison of two numbers, strict or
loose, coerces nothing, the truthiness of a number reads nothing, and the variable it reads was just written on that edge, so it exists. Skipping it
reaches the arm it would have taken. The writes of `V` are untouched, so any other read sees what
the source gave it.

Worked example, synthetic (the first test in `decided-tests.test.js`, state `N << 1 | case`):

```js
var pick = (function () {
  var V;
  function pick(x) {
    var out = [];
    // state 0: out.push(x), V = 27, S = 1
    // state 1: S = 27 === V ? 2 : 3
    // state 2: out.push("yes"), S = void 0
    // state 3: out.push("no"),  S = void 0
  }
  return pick;
})();
```

`V` is the outer function's, so its value lasts only to the end of the case that writes it, with
nothing after the write: state 0 ends with `V = 27`, and its edge into state 1 carries 27. The test
holds, so the edge goes to state 2; state 1 and state 3 are no longer reached. The backend writes
`out.push(x); out.push("yes");`, and `remove-unread-writes` removes `V = 27` and `var V` once nothing
reads `V`.

On the sample, such an island writes the value as its last statement: `__recovered_r_0_0 = 27` in
`b_8_2`'s case, `__recovered_r_0_0 = 9` in `Be_8`'s.

A dispatched loop flag, synthetic (the fixture "a first-pass flag tested alone is decided on each
edge, and its writes go"):

```js
// state 0: i = 0, F = 0, S = 1          the init
// state 1: S = F ? 3 : 4                 the flag, tested alone
// state 3: i++, S = 4                    the update
// state 4: F = 1, S = i < list.length ? 2 : void 0
// state 2: out.push(list[i] * 2), S = 1  the body
```

`F` is the host's own. The edge from state 0 carries 0 and goes to state 4; the edge from state 2
carries 1 (state 4 wrote it, and nothing after) and goes to state 3. State 1 is no longer reached.
The body falls through into its jump to state 1, so its retargeted edge is a new jump to state 3.
The backend writes `i = 0; while (i < list.length) { out.push(list[i] * 2); i++; }`,
`remove-unread-writes` removes `F`'s writes, and the driver's for clauses, last, write the loop
`for (i = 0; i < list.length; i++)`.

With resets in state 1 (the fixture "a flag tested behind constant resets is decided on the edges
into them"), `a = void 0, b = "", S = F ? 3 : 4` is cut into the resets case and the test. Both
edges enter the resets, carrying 0 and 1, and the resets keep those values. The edge carrying 0 goes
to a copy of the resets, then to state 4; the one carrying 1 to another copy, then to state 3. The
loop again ends in `i++`; the copies are unread writes for `remove-unread-writes`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `foldDecidedTests(model, host, functionId)` | Decides the tests of one function of a model in place (`functionId`, the first by default), resets the model's `instructionCount` to its total, and returns `{ decided, kept }`, counts of tests decided on every edge and of tests some edge still runs. `host` is the function whose code the model holds, the loop's or the frame's own, read for step 3.1. | `loop-lowering.js`, `slot-program/program.js` |

Components (`decided-tests.js`): `variableTest` and `DecidedTests#hostTest` (step 2, host),
`runOperation`, `runTerms`, `termTest` and `DecidedTests#registerTest` (step 2, register),
`numbersWritten` (step 2's written variables), `DecidedTests#scope`, `caseCode`, `onlyCaseBinding` and
`DecidedTests#decideVariable` (step 3), `DecidedTests#armEntry` and `copyOperation` (step 3.3's
copy of the resets per arm). The edge
pass is the shared module `region-edges.js`, also read by `fold-loop-flags`: `partsOf`,
`constantWrite`, `after` (step 3.2; the variable `{ name }` or `{ register }`, `outerHost`
selecting the outer variable's rule), `isReset` (step 2's reset case, given the names and the
register it leaves alone), `CaseEdges` (one function's cases: `valuesBefore`, step 3.2,
`edgesInto`, step 3.3, and `resetsBefore`, step 2's resets, the straight run a predicate accepts)
and `freshPc`. Host occurrences
and declarations come from [`host-names`](host-names.md).

- **Retarget.** `CaseEdges#edgesInto(pc)` returns each edge into `pc` as
  `{ from, retarget }`, `retarget(to)` sending that edge to `to`. A `jump` or `branch` source gets
  `to` as its target, and `retarget` returns null. A source falls through when the first solve
  gives it an edge to its `nextPc` (a call's continuation is one); a handler route is no edge here,
  so a test it enters stays. A source that falls through gets a new case,
  `{ pc: freshPc(cases), nextPc: pc + 1, operation: { kind: 'jump', target: to } }`, pushed onto
  `cases`, and its `nextPc` set to that pc; `retarget` returns the new case. `freshPc(cases)` is one
  above every case's pc. Setting the `nextPc` to `to` itself would break the
  [model contract](../switch/vm-switch-boundary.md#model-fields) (`nextPc` above `pc`) where the
  arm lies below the source, and would make the edge a fall-through, which the backend never
  writes as `continue` or `break`.
- **Copy of the resets.** `armEntry` adds, from `freshPc(cases)`, a copy of each reset case (a
  `js-block`'s statements cloned, an `assign` as it is), each `nextPc` the next pc, a `jump` to the
  arm last; the decided edges to that
  arm are retargeted to the block. The resets case itself stays for the edges not decided.
- **Derived state.** Each case a retarget returns or `armEntry` adds goes into the fold's own pc
  index before the next variable's pass reads it. A copy's value of `V` before it is recorded in
  the pass's map: the value its edges carry when they agree, unknown otherwise, so a later test of
  `V` that a copy reaches reads it as any other case. `foldDecidedTests` resets the model's
  `instructionCount` ([F3](../../../decoding-method/rules.md#f3)).

- **Atomicity.** A retarget changes one edge's target and nothing else; a test kept on some edge
  is left whole for those edges. The model's cases are not removed: the backend drops the ones no
  edge reaches.
- **Selection.** A test is selected by the value its incoming edges carry, never by the flag's name
  or by the write standing next to the test ([F4](../../../decoding-method/rules.md#f4)).
- **Order.** The stage runs before `fold-loop-flags` and the backend, both of which read the
  edges ([P3](../../../decoding-method/rules.md#p3)).

It refuses nothing: a test not decided is counted as kept and left as it is.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `l[0] = 0` as an island program's first statement, `l[0] = K` as its last, the next state `S = K === l[0] ? a : b` | the islands (inferred step, [map](../../pipelines/fymodule.md#inferred-steps)), written in place by [`inline-island-programs`](inline-island-programs.md), the slot a register of [`lower-slot-program`](lower-slot-program.md) | decided where the write is the case's last part |
| The test lowered to an `assign` of its comparison and a `branch`; code before it in its state a case of its own | [`lower-region-model`](lower-region-model.md) | read as one test; the code before it is on the edge |
| `S = F ? <update state> : <test state>`, `F = 1` in the test state, `F = 0` with the init | the fymodule flattening of a `for` loop (inferred step, [map](../../pipelines/fymodule.md#inferred-steps)) | decided where every edge carries 0 or 1 |
| The same state resetting the body's variables first, `N = void 0, M = void 0, S = F ? … : …` | the fymodule flattening of a `for` loop | read through the resets (step 2), each arm behind a copy of them |
| `R = K` on every way out of a `try` (the body's end and the catch), the next state `S = K == R ? a : b` | the fymodule flattening of a `try` (the input's host code) | decided where every edge carries `K`; the writes of `R` then go with the unread writes |
| `return` and `throw` reading a register | [`lower-region-model`](lower-region-model.md) | counted among the register's reads |

## 5. Known Gaps

- A test compared with an ordering operator or a non-number, or whose value is a write of
  something other than a number literal, is not read; nor is a register run holding a loose
  comparison (step 2).
- A value step 3.2 loses before a `try` body's exit keeps the test there: on the sample, a body
  ending in an `if` whose arms, and a `while (true)`'s `break`s, each write the register last is
  entered at its exit with the value unknown; where the model loses it is not traced. Reading a
  value through a case's statements does not reach it, and would decide other `try` exits whose
  arms both stay reached, which the backend writes as labeled blocks.
- The single-read guard on the register (step 2) is kept with no input that reaches it:
  `lower-region-model` gives each comparison a fresh register.

## 6. Source

[decided-tests.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/flag-folds/decided-tests.js) and
[region-edges.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/flag-folds/region-edges.js). Called by
`LoopLowering.replacement` in
[loop-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/loop-lowering.js), between
`lowerRegion` and `foldLoopFlags`; the census reads `tests` on each lowered loop.

## 7. Fixtures

[decided-tests.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decided-tests.test.js) decodes
hand-written flattened functions in the fymodule template and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| An outer flag written last before the jump | Decided; the test, the dead arm and the flag's writes go | "a flag of the outer function written last decides the test, and its writes go" |
| `V !== 27`, `27 == V` and `V != 9`, two edges carrying 27 and 9 | Each edge to its own arm, a loose comparison as its strict form; no comparison left | "two edges with different values each go to their own arm, whichever comparison tests them" |
| A call after an outer flag's write | Kept | "a call after the write of an outer flag keeps the test" |
| A known value, then a write of the variable through a pattern (`[V] = [6]`, `({ a: V } = …)`, a default) | Kept; behaves as the original | "a write through a destructuring pattern ends the known value" |
| A call after the host's own variable's write | Decided | "a call after the write of the host own variable still decides the test" |
| A value no edge carries as a constant, the variable written a number elsewhere in the region | Kept | "a value the edge does not carry as a constant keeps the test" |
| A dispatched first-pass flag, 0 from the init, 1 on the back edge | Decided; the loop ends in its update, the flag's writes go | "a first-pass flag tested alone is decided on each edge, and its writes go" |
| A dispatched flag behind constant resets in its state | Decided on the edges into the resets; the loop ends in its update, the flag's writes go | "a flag tested behind constant resets is decided on the edges into them" |
| A member write (`o.k = void 0`) or a call ahead of the flag in its state | Not resets: kept | "a head that runs code ahead of the flag keeps the test" |
| A variable tested alone on an edge carrying no constant | Kept | "a variable tested alone keeps its test where an edge carries no constant" |
| A variable no case writes a number to | Not read: neither decided nor counted | "a name no case writes a number to is not read as a test" |
| A loop with a `continue` two `if`s deep, its dispatched flag compared (`S = 1 === F ? 3 : 4`): both back edges fall through, from above, into the update below them | Each through a jump of its own; `for (; test; update)` with a native `continue` | "a decided flag whose back edges meet at the update writes a for loop with continue" |
| Code before the test in its state | Kept for an outer flag, decided for the host's own variable | "code before the test in its state keeps an outer flag and decides the host own variable" |
| A host variable a nested function writes | Kept | "a host variable a nested function writes keeps the test" |
| A region holding a `return` | Decided | "a region whose arm returns is decided too" |
| The real outer layer | Tests decided and kept per loop, in the census | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |

[region-edges.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/region-edges.test.js) reads the
edge pass on a hand-built frame with a `try`.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A register set before a `try`; one written in its body; `F = 1, h(), F = 0` in the body; the caught value's register | Known in the catch body; unknown; unknown, and 0 after the block; unknown | "a handler route carries a value only where the throwing case leaves it as it was" |
| From a known value: a number assigned, a value read, a call's result, another register's write | The number; unknown; unknown; kept | "a register is known after an assign of a number, unknown after any other write" |
| A call's continuation; a `catch-setup`'s handler target | One edge, retargeted through a new jump; none | "a call's continuation is an edge a fold can retarget through a jump" |

[slot-program-flags.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/slot-program-flags.test.js)
lowers hand-written programs as a slot program, folds one frame and writes it with the backend
(the harness's `decodedFolded`), each run against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| `l[1] && l[0]++` (a copy); `1 === l[2]` behind a register reset `l[5] = void 0` | Both decided, no flag test left | "a register flag tested through a copy, and compared behind a reset, is decided on each edge" |
| `S = l[2] ? 3 : 4`, the region doc's dispatched flag | Decided; a `for` loop ending in its update | "a flag tested alone is decided: each loop entry goes past the update" |
| An enclosing frame's `l[0] = 27` written just before `27 === l[0]` in a nested frame | Decided, the dead arm gone | "an enclosing frame's register written just before its test is decided" |
| The same with a call between the write and the test | Kept | "an enclosing frame's register is kept past a call, which may write it" |
| A flag register a closure writes | Kept; with captured registers not kept, the decode differs | "a register a closure captures keeps its test" |
| A frame's host flag `F && i++, F = 1` through the stage (`writeSlotProgram`) | `while (i < n)` ending in `i++`, F's writes gone | "the stage folds a frame's host first-pass flag, its head one block, and drops the flag's writes" |
| Register flags in the root and in a nested frame, through the stage | No flag test left | "the stage decides register flags in every frame" |
| A frame's dispatched host flag `S = F ? 2 : 3`, a nested frame (a function holding a slot array) declaring its own `F` | Decided | "a frame's host flag is decided though a nested frame declares the name again" |
| The same, the inner `F` a helper's that holds no slot, host code inside a case | Kept | "a frame's host flag is kept where its own case code declares the name again" |
| A register flag carrying 0 from the loop's entry and a slot's value on the back edge | Kept on both edges; deciding the entry edge alone, the backend refuses | "a test one edge decides and another keeps is kept on every edge" |
| A search loop `for (…; i++) { if (m) { if (f) …; break } }` whose first-pass flag the stage folds | Written, the flag gone; before the backend's `closeAtLoopTransfers`, the stage refused | "a search loop whose flag fold moves its update writes the leaving arm's break" |
