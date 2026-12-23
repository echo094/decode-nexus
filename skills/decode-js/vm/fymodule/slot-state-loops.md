# Make a slot-state loop one switch level, and read it back after the islands

Pipeline stages: `switch-slot-loop`, and the read-back the slot program's switched loops start
from ([`lower-slot-program`](lower-slot-program.md#switched-loops); [map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

Some flattened loops keep their state in an array slot, `for (v[1] = 0; void 0 !== v[1];)`, in an
array that other code also indexes by a computed value (the bytecode islands' `v[i = y] = V`). That
code may write the state where no case shows it, so while it stands the loop cannot become a region
model: no reading of its cases sees every transfer. The islands are decoded later in the same run
([P8](../../../decoding-method/without-encoder.md#p8): the flattening of slot states is older than
the islands, so it is undone after them); their programs then write the state as constants in the
cases.

What can be undone before the islands is the dispatch's two levels. The header splits the state into fields and
the switch selects on one; both read the state only through bit masks, so one value, `mask & S`,
decides everything the dispatcher computes. The loop becomes `switch (mask & S)` with one case per
value under the mask, each running that value's specialized statements: the header and its fields
are gone, and the loop, its test and every write of the state stay exactly as they were. The result
is exact for any state value, whoever writes it.

The loop keeps the dispatcher's proved facts as its record: the state, its initial value and the
mask ([D5](../../../decoding-method/rules.md#d5)). Once the islands are decoded, the slot program
reads each switched loop back by that record as a dispatcher with no header, whose switch is
`switch (mask & S)`, and lowers it with the shared state walk, its state a slot register, once
every slot array is admitted: no dynamic index reaches its state any longer
([`lower-slot-program`](lower-slot-program.md)).

## 2. Algorithm

1. **The mask.** Every read of the state in the header's initializers and the discriminant must be
   a bit field: `C & S`, `C & S >> k` or `C & S >>> k`, in either operand order of `&`, with `C` a
   nonnegative integer literal and `k` at most 31; the field's bits are `C · 2^k`, below `2^31`.
   The mask is the union of the fields' bits. Any other read refuses: the dispatcher would then
   read bits the mask loses.
2. **Bound.** A mask of 12 bits or more refuses: every value under it is specialized.
3. **Each value under the mask** (every `v` with `v & ~mask` zero, ascending) is
   [specialized](dispatcher/specialize-state.md). A value that enters no case gets no case label,
   since no statement ran for it either. A value's statements become one case's body: they are cut
   after the first top-level `break`, `continue`, `return` or `throw`, since nothing after it runs,
   and a list that can run off its end gets the `break` the switch's end gave it.
4. **Share.** Values whose bodies print the same share one case: their labels stack, the body
   under the last. No `default` is written: every value under the mask that runs something has its label, and one
   that runs nothing needs none.
5. **Write** `{ switch (mask & S) { … } }` as the loop's body, the state expression cloned. A `var`
   the cases declared that no kept body declares any longer (it was in a cut tail or an unreached
   case) is returned, so the host still declares the name ([`frontend-driver`](frontend-driver.md)).

6. **Record.** The driver, having written the body, marks the loop with `{ state, initial, mask }`
   in its `extra`. Babel's `cloneNode` copies `extra` (shallowly, so the record object is shared),
   and an outer switch level cuts its cases by cloning: a switched loop inside an outer one's case
   keeps its record in each copy.

A case declaring a function refuses before anything else: a function declaration in several
specialized copies would hoist more than once.

**Reading back** (after the islands). A marked loop is read as a dispatcher record
([read-dispatcher](dispatcher/read-dispatcher.md#the-dispatcher-record)) with no header and no bare
declarators: the state and the initial value from the record, the init's other writes as its
prefix, and the loop's one statement, `switch (mask & S)`, as its dispatch. Decoding a value then
evaluates `mask & value` and enters the case with that label, as the switch would. The body must
still be exactly that one switch over the record's mask and state, and the init must still end by
writing the state with the record's initial value; otherwise the read refuses `switched-shape`
(a later stage rewrote the loop, so the record no longer describes it). The record's state is
still the slot member `v[37]`: the slot program reads it as that slot's register, and checks that
the slot is used nowhere outside its loop before it drops the state's writes
([`lower-slot-program`](lower-slot-program.md), Switched loops).

Worked example, synthetic (`decode.test.js`): the header reads `1 & v[1]` and `1 & v[1] >> 1`,
mask 3. Values 0 and 2 enter case 0 with `K` 0 and 1; values 1 and 3 enter case 1, which reads no
`K`, so they share one body. The decoder's output for this source:

```js
for (v[1] = 0; void 0 !== v[1];) {
  switch (3 & v[1]) {
    case 0:
      log.push("start"), v[1] = 1;
      break;
    case 1:
    case 3:
      log.push("one"), v[1] = 2;
      break;
    case 2:
      log.push("k"), v[1] = void 0;
      break;
  }
}
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `oneSwitchLevel(dispatcher)` | `{ body, lost, arms, mask }`: the loop's new body, the `var` names the host must still declare, the number of distinct bodies and the mask; or a refusal. The loop node is not changed here. | `loop-lowering.js` |
| `markSwitched(loop, dispatcher, mask)` | Sets `loop.extra.fymoduleSwitched` to `{ state, initial, mask }` (step 6) | `loop-lowering.js` |
| `isSwitchedLoop(node)` | Whether `node` is a `for` loop carrying that record | `temporary-webs.js`, `web-flow.js`, `slot-program/statements.js`, `slot-program/loops.js` |
| `readSwitchedLoop(loop)` | The dispatcher record read back (Reading back), or `switched-shape` | `slot-program/loops.js` |

Components (`slot-switch.js`): `fieldBits` and `dispatchMask` (step 1), `MAX_MASK_BITS` (step 2),
`maskValues` and `caseBody` (step 3), the arms keyed by their compact printed body (step 4),
`declarations` (the `var` names and function declarations of a list, outside nested functions).
`readSwitchedLoop` reads the init with `readInit` ([read-dispatcher](dispatcher/read-dispatcher.md))
and its initial value with `evaluateConstant`.

Which loops come here is the driver's decision: a slot state `a[N]` whose array is reached other
than by constant indexes and its own array-literal declaration
([`frontend-driver`](frontend-driver.md#2-algorithm)).

### Refusals

`fymodule-frontend` refusals ([map](../../pipelines/fymodule.md#refusals)); the
[read-dispatcher](dispatcher/read-dispatcher.md#refusals) and
[specialize-state](dispatcher/specialize-state.md#refusals) codes pass through.

| Code | When |
|---|---|
| `slot-arm-function` | a case declares a function |
| `slot-mask` | the dispatcher reads the state outside a bit field |
| `slot-mask-wide` | the mask has 12 bits or more |
| `switched-shape` | reading back: the body is no longer the one switch over the record's mask and state, or the init no longer writes the record's initial value |

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| A slot state in an array the islands index dynamically; the initial state's case runs an island and writes no state | the fymodule flattening over the bytecode islands (inferred steps, [map](../../pipelines/fymodule.md#inferred-steps)) | one switch level; every write kept |
| Header fields `mask & S >> shift` | the fymodule flattening | the mask |
| Merged functions' entry tables `S = [t0, …][p - K] \|\| d` inside these loops | the same | kept as written by the switch level; lowered with the loop by the slot program's state walk after the islands |
| A switched loop's cases after the islands: an island program in place, ending in a constant write of the state | [`decode-islands`](decode-islands.md), [`inline-island-programs`](inline-island-programs.md) | read back and lowered |
| A switched loop copied into an outer switched loop's case | `switch-slot-loop` itself, cloning the cases | the copy carries the record |

## 5. Known Gaps

- A loop whose state a dynamic index still reaches after the islands (an island refused, or code
  of the program's own) stays one switch level, and so does every other: the slot program refuses
  whole.
- The record rides in Babel's `extra`; a stage that rebuilds a switched loop without cloning it
  drops the record, and the loop then stays one switch level.
- The bound of 12 bits is a work bound, not a property of the input.

## 6. Source

[slot-switch.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/dispatcher/slot-switch.js). Called by
`LoopLowering.switchLevel` (switch, record) in
[loop-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/loop-lowering.js), and for the read
back by `lowerSwitchedLoop` in
[slot-program/loops.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/slot-program/loops.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A slot state whose array has a dynamic index; two cases, one reading a field | `switch (3 & v[1])`, `case 1: case 3:` shared, no `default`, no header, all four state writes kept; behaves as the original | [decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js), "a slot state other code may write becomes one switch level over its mask" |
| A cut tail declaring a `var` | The name declared before the loop | |
| Each refusal code | Refused, the loop kept | |
| A slot loop whose state only an island writes | Switched before the islands, lowered by the slot program after them; no switch left; behaves as the original | [decode-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode-islands.test.js), "a slot loop whose state only an island writes is lowered once the island is decoded" |
| A switched loop inside an outer switched loop's case | Both lowered by the slot program, the inner one found through its copy; behaves as the original | `decode-islands.test.js`, "a switched loop copied into an outer switched loop is lowered after the islands" |
| A slot loop a dynamic index still reaches after the islands | Kept as one switch level: the slot program refuses `slot-array-escapes` | `decode.test.js`, "a slot state other code may write becomes one switch level over its mask" |
| `switched-shape` | Refused, the switch kept | |
| The real outer layer | Every slot-state loop switched, then lowered by the slot program after the islands | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
