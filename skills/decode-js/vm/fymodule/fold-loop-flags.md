# Fold the first-pass loop flags

Pipeline stage: `fold-loop-flags` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

The fymodule flattening writes a source `for (init; test; update)` loop's update behind a
first-pass flag at the head of the loop's test state: `F && update, F = 1, test`, with `F = 0`
written on the way in. The update runs on every pass but the first. Left in the model, the backend
writes that mechanism as it is: a flag variable, a test of it and its writes inside the loop.
Folding moves the update onto the edges where `F` is 1, which are the loop's back edges, so the
backend sees an ordinary loop body ending in its update; it then writes `while (test) { body;
update; }` or a `for` loop.

It works on the [region model](../switch/vm-switch-boundary.md#region-models) of one loop, after
[`lower-region-model`](lower-region-model.md) and [`fold-decided-tests`](fold-decided-tests.md) and
before the backend, and changes the model in
place. A flag it cannot prove is left as it is; the region is still written, with the flag.

## 2. Algorithm

1. **Find the heads.** A case **opens with flag `F`** when its parts (a `js-block`'s statements and
   an `expression` value, sequences spread into their items) start with `F && update` then
   `F = 1`, where the update neither reads nor writes `F`. Constant resets (`x = literal`,
   `x = void n`) may come first, only when the update is a plain counter step on an identifier
   (`i++`, `i--`, `i += n`, `i -= n`, or the same step spelled `i = i + n`, `i = i - n`; `n` a
   literal) and no reset writes the counter or `F`, or a member reading them: the update can then
   move ahead of the resets unchanged.
   The head's **entry** is where the loop's edges reach it. With a counter step, the same resets
   may also stand as cases of their own before the head: the straight run of reset cases the head
   is entered from alone, each entered only from the one before (`CaseEdges#resetsBefore`). A reset
   case is a block of constant writes to names other than `F` and the counter, or an `assign` of a
   literal or `undefined` to a register; it runs no code and throws nothing. The slot program
   writes a state's leading slot resets so, each slot a register written by a case before the
   head's host block. The entry is the run's first case; with no such run, the head itself.
2. **Per flag name**, the heads that open with it are folded together:
   1. If a nested function anywhere in the host writes `F`, `F` may change between any two cases:
      every head of `F` is kept.
   2. **`F` along the edges.** A forward pass to a fixpoint over the backend's control edges gives
      `F`'s value before each case ([shared](fold-decided-tests.md#2-algorithm), step 3.2 there,
      with its handler-route rule): unknown at the region's entry; after a case, the last `F = <number>` among its parts, or
      unknown once any other write of `F` occurs; where two edges join with different values,
      unknown.
   3. **A head is proved** when every edge into its entry carries 0 or 1 (the reset cases write
      no `F`, so each edge keeps its value up to the head). Edges are read through jump
      steps (a jump runs nothing, so an edge into a jump is an edge into its target); the region's
      entry is an edge with an unknown value.
   4. **Fold a proved head.** One new `js-block` holding the update, then a `jump` to the head's
      entry; every edge carrying 1 is retargeted to that block. Past reset cases, the update runs
      before them, as it moves ahead of a case's own resets. The loop's back edges then meet where the
      source's update stood, which the backend writes once: at the body's end, or as the `for`
      update its `continue`s enter. A block per edge would be written once per back edge, each copy
      before a `continue`. The head loses `F && update`; a head left with no statement is removed,
      each edge into it going on to the case after it.
   5. **Drop the writes** of `F` only when every head was proved and nothing else reads `F`: every
      read of `F` in the host is the left operand of a flag test inside the loop, outside nested
      functions, and the folded model reads `F` nowhere (a declaration without an initializer,
      such as a frame's `var` head, neither reads nor writes). Otherwise the writes stay, so a
      later read still sees the value the source gave it.

The fold preserves behaviour: on an edge carrying 0, `F && update` ran nothing; on an edge carrying
1 it ran `update`, which now runs on that edge just before the head, and the head's remaining parts
are unchanged.

Worked example, synthetic (`loop-flags.test.js`, state `N << 1 | case`):

```js
case 0: 0 == N ? (i = 0, F = 0, S = 1) : (out.push(list[i] * 2), S = 1); break;
case 1: 0 == N ? (F && i++, F = 1, S = i < list.length ? 2 : 3) : S = void 0; break;
```

State 1 is the head. It is entered from state 0 with `F = 0` and from state 2 (the body) with
`F = 1`, which state 1 wrote on the pass before. Both values are known, so `i++` moves onto the
edge from state 2; `F` is read nowhere else, so `F = 0` and `F = 1` go too. The backend writes
`i = 0; while (i < list.length) { out.push(list[i] * 2); i++; }`, and the driver's for clauses,
last ([`frontend-driver`](frontend-driver.md)), give the decoder's output for this source:

```js
for (i = 0; i < list.length; i++) {
  out.push(list[i] * 2);
}
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `foldLoopFlags(model, host, loop, functionId)` | Folds the flags of one function of a model in place (`functionId`, the first by default), resets the model's `instructionCount` to its total, and returns `{ folded, kept }`, counts of heads. `host` is the function holding the loop and `loop` the loop node, read for step 2.1 and step 2.5. | `loop-lowering.js`, `slot-program/program.js` |

Components (`loop-flags.js`): `openingFlag` and `LoopFlags#entry` (step 1), `LoopFlags#fold` (step 2.4),
`onlyFlagReads` and `dropWrites` (step 2.5), `removeParts` and `dropEmptied` (a case emptied of
statements leaves the model: every operation's target, every `nextPc`, the function's start and
each closure of the model entering it there go on to the case after it). The edge pass is the shared module `region-edges.js`, also read by
[`fold-decided-tests`](fold-decided-tests.md): `CaseEdges#valuesBefore` over the backend's control
edges and `after` (step 2.2), `isReset` and `CaseEdges#resetsBefore` (step 1's reset cases, the
reading `fold-decided-tests` gives a test's resets), `CaseEdges#edgesInto`
(step 2.3, with a `retarget` per edge, which sends a falling-through source through a new `jump`
case: [retarget](fold-decided-tests.md#3-implementation)) and `freshPc`. Host occurrences come from
[`host-names`](host-names.md). New cases take PCs from `freshPc`, one above the highest; a new
case's `nextPc` is its PC plus one, which no edge follows after the jump. Each case a retarget
returns goes into the fold's pc index before the next flag's pass reads it.

It refuses nothing: an unproved head is counted as kept and left as it is.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `F && update, F = 1, test` at the head of a loop's test state; `F = 0` on the way in | the fymodule flattening of a `for` loop (inferred step, [map](../../pipelines/fymodule.md#inferred-steps)) | folded when proved |
| Constant resets before the flag | the same | moved behind the update when step 1 allows |
| A state's slot resets as `assign` cases before the head's host block, `v[72] = void 0` then `N && H--, N = 1, …` | [`lower-slot-program`](lower-slot-program.md), each slot a register | the head's entry is the first reset case (step 1) |
| `v[15] && v[10]--, v[15] = 1`, the flag and counter in slot-array members | the same, its locals in the allocator's slot array | no flag to the first walk; a flag only once [`lower-slot-program`](lower-slot-program.md) makes the members registers, lowering the loop's statements again in their frame (Known Gaps) |
| The flag spread over `js-block` statements and `expression` values | [`lower-region-model`](lower-region-model.md), which cuts a state at its transfers | read as one list of parts per case |

## 5. Known Gaps

- A flag whose head opens with resets before a non-counter update, or with resets that touch the
  counter, stays a flag.
- A flag held in a slot-array member (`v[15] && v[10]--`) is no flag to step 1, which needs a name.
  Its loop, lowered in the first walk, keeps it; the member becomes a register only in the slot
  program, which lowers that loop's statements again in their frame and runs this stage on the
  frame (`foldFrameFlags`). No fixture shows such a head folded there.
- An edge whose value the forward pass loses (a join of 0 and 1 before reaching the head) keeps the
  head, although each path alone would fold.

## 6. Source

[loop-flags.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/flag-folds/loop-flags.js) and
[region-edges.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/flag-folds/region-edges.js). Called by
`LoopLowering.replacement` in [loop-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/loop-lowering.js),
between [`fold-decided-tests`](fold-decided-tests.md) and `emitVmSwitchRegion`.

## 7. Fixtures

[loop-flags.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/loop-flags.test.js) decodes
hand-written loops in the fymodule template and runs each against its original. A frame of the slot
program is read by the stage's fixture in
[`fold-decided-tests`](fold-decided-tests.md#7-fixtures)' `slot-program-flags.test.js` table.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A flag nothing else reads | Folded, writes dropped; the update is the `for`'s update clause | "a flag nothing else reads folds away, writes included" |
| A flag read after the loop | The test folded, the writes kept | "a flag read after the loop keeps its writes, and its test still folds" |
| A flag a closure reads | The writes kept | "a flag a closure reads keeps its writes" |
| Constant resets before the flag, the step `i++`, `i = i + 1`, `i = i + 2`; and by a variable | The counter step moved ahead of them, folded; a step by a variable kept, the loop behaving as the source | "constant resets before a flag let a counter step move ahead of them: %s" |
| A host flag behind its state's slot resets, register cases of their own, in a frame of the slot program | Folded at the resets' first case, the update before them; no flag test left | `slot-program-flags.test.js`: "a host flag behind its state's slot resets, cases of their own, is folded at the resets' start" |
| A flag a nested function writes | Kept as it is | "a flag a nested function writes is kept as it is" |
| Several back edges carry the flag: a source `continue` before a last `if` without an else, or a last `if` with one | One update, the `for`'s update clause | "an if with an else ending the body leaves one update after it", "a source continue joins the back edges at the one update" |
| The last `if`'s arms each `continue` to the update, a continue target | A `for` whose update clause is the one update | "arms that continue to the one update leave it a for clause" |
| The real outer layer | Flags folded and kept per loop, in the census | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
