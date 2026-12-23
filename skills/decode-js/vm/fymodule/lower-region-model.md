# Lower a flattened loop to a region model

Pipeline stage: `lower-region` ([map](../../pipelines/fymodule.md#frontend-order)); the fymodule
frontend's model boundary.

## 1. Target

A flattened loop of the fymodule outer layer runs, pass after pass, the statements its state
selects, and each pass sets the state for the next. Lowering writes that loop as a
[region model](../switch/vm-switch-boundary.md#region-models) (schema `v2`): each state's
statements as opaque `js-block`s, each transfer as the model's own control (`branch`, `jump`,
`return`, `throw`), and the loop's one exit as one `leave`. The shared backend then recovers the
statements the states form ([backend map](../../pipelines/vm-switch.md#region-driver-order)), and
the flattened loop disappears.

The lowering keeps every state, including one that only moves to another state or only exits: it
cannot tell which states the flattening added, and the backend structures them by behaviour
([ownership test](../switch/vm-switch-boundary.md#ownership-test)). It writes no label.

A loop whose transfers it cannot read in full is refused, and the caller keeps it as it is
([F1](../../../decoding-method/rules.md#f1)). A loop whose state other code may write is never
handed here ([`slot-state-loops`](slot-state-loops.md)).

## 2. Algorithm

**What a pass does.** A pass dispatches on the state, runs the statements that state selects, and
ends at a `break` of the dispatcher's switch or at the end of the cases; then the loop tests the
state again. A write `S = v` inside the pass does not move control: it sets where the next pass
goes. So the lowering walks each state's statements in order, carrying the **pending** value (what
the next pass will dispatch on, at first the state itself, since a pass that writes nothing repeats
it), and where the pass ends it jumps to the pending state's code, or to the `leave` when the
pending value is `undefined`. A conditional write branches where it is written, so its test runs
where the source runs it.

1. **Start** at the initial state. Each state is lowered once, when first reached: its statements
   are [specialized](dispatcher/specialize-state.md), and every occurrence of the state in them
   must be the left side of a plain `=` outside any nested function; that write set is what the
   walk treats as a transfer.
2. **Walk a list** of statements. A maximal run of statements that hold no transfer is one
   `js-block`. A statement **holds a transfer** when it is a `return` or `throw`, or, outside nested
   functions, contains a state write, a `break` of the dispatcher's switch (unlabeled, outside any
   inner loop or switch), or a `break` of a label the statement does not hold (a label around the
   loop). A `continue` of the dispatcher loop or of a loop around it refuses.
3. **Lower a statement that holds a transfer**, by its kind:

   | Statement | Lowered as |
   |---|---|
   | `S = v` | the pending value becomes `v` (below) |
   | another expression statement | its outer form alone, by [`write-branch-statements`](write-branch-statements.md)' table (`outerStatements`): a sequence becomes its items as statements, `c ? a : b` an `if`, `a && b` `if (a) b`, `a \|\| b` `if (a') b` with the negated test, each item and arm one expression statement as written; then walked; anything else holds the write inside an expression and refuses |
   | `if (c) A else B` | `c` as an `expression` value; a `branch` when false to B (or to what follows), then A, both continuing with what follows |
   | a block | its statements, walked; a block declaring a lexical name refuses |
   | `break` of the switch | the end of the pass: a jump to the pending state, or to `leave` |
   | `break L`, L around the loop | a jump to `leave` when L is an exit label (below), else refused |
   | `return e`, `throw e` | `e` (`void 0` when absent) as an `expression` value, then `return` or `throw`: the host's own |
   | any other (a loop, `try`, `switch` or labeled statement holding a transfer) | refused |

   What follows a `break`, `return` or `throw` in the same list never runs and is not laid out.
4. **A state value.** A constant `v` must be a number or `undefined`. `c ? a : b` branches on `c`
   to a write of `a` and a write of `b`. A sequence runs its items, then writes its last. An entry
   dispatch `[t0, …, tk][p - K] || d` (below) branches to each target. Anything else refuses.
5. **Join.** Where a list ends, the walk goes on with the list around it. A position is laid out
   once per pending value: reaching one already laid out with the same pending value is a `jump`
   to it, so code shared after an `if` is written once.

The walk terminates: positions are finite, pending values are the constants the statements write,
and each (position, pending) pair and each state is laid out once.

**The entry dispatch.** A merged function selects its entry by `S = [t0, …, tk][p - K] || d`.
`p - K` is a number, so the array's lookup is `===` against each position; a falsy target (`0`) and
a missing index both give `d`. The selector is one `expression` value; for each position `i` with a
truthy target, a literal `i`, a `===` test and a `branch` when true to the write of `t_i`; then the
write of `d`. A target that is not a numeric constant, or a hole, refuses. The function stays
merged here; [`split-merged-functions`](split-merged-functions.md) later reads these tests.

**Exit labels.** Some loops sit in `l: try { … }` and leave from a case by `break l` (then the dead
`S = void 0; break;`). Breaking `l` reaches the loop's own exit only when nothing lies between the
loop's end and `l`'s end; the driver proves which labels do from the loop's ancestors
([`frontend-driver`](frontend-driver.md#2-algorithm)) and hands them over. Such a `break` is a jump
to the `leave`; any other refuses `host-label-exit`, since its landing would skip host code the
region cannot see.

### Worked example

Synthetic, from `decode.test.js` ("an entry table selects its target"):

```js
for (var S = 0; void 0 !== S;) {
  var T = 3 & S;
  switch (T) {
    case 0: S = [1, 2][p - 1] || 3; break;
    case 1: r = "one", S = void 0; break;
    case 2: r = "two", S = void 0; break;
    case 3: r = "other", S = void 0; break;
  }
}
```

State 0's statements are `S = [1, 2][p - 1] || 3; break;`. The write is an entry dispatch: the
selector `p - 1` becomes register 0; position 0 (target 1) and position 1 (target 2) each get a
literal, a `===` test and a `branch` to the `break` with pending 1 or 2; the default then makes the
pending value 3, and the `break` jumps to state 3. State 1's `r = "one", S = void 0` is a sequence:
`r = "one";` is a `js-block`, the write makes the pending value `undefined`, and the `break` jumps
to the `leave`. The decode of the test's function writes the region as (the decoder's output for
this hand-written source):

```js
{
  let __recovered_r_0_0;
  __recovered_r_0_0 = p - 1;
  if (__recovered_r_0_0 === 0) {
    r = "one";
  } else {
    if (__recovered_r_0_0 === 1) {
      r = "two";
    } else {
      r = "other";
    }
  }
}
```

The selector stays a register because two tests read it; the block holds the register's `let`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `lowerRegion(dispatcher, exitLabels)` | The region model of a [dispatcher record](dispatcher/read-dispatcher.md#the-dispatcher-record), or a refusal. `exitLabels` is the set of label names whose `break` is the loop's exit. | `loop-lowering.js` |

**The model.** One function (id 0, `startPc` the initial state's first case, no parameters, no
captures); `regCount` the registers the walk allocated; cases `{ pc, nextPc: pc + 1, operation }`
in the order laid out. Operations: `js-block` (the specialized statements, as nodes),
`assign` of an `expression` value (a clone of the test, selector or completion value), of a
`literal` and of a `binary` `===` (the entry dispatch), `branch` (`when: 'false'` for a test,
`'true'` for an entry position), `jump`, `return`, `throw`, one `leave`. `instructionCount` is the
case count.

**The walk and its sink.** The walk (`StateWalk` in `state-walk.js`) owns the control: the
pending value, the transfers, the labels and the layout, the entry dispatch. It lays out its own
jumps and branches and the host's `return` and `throw`, and leaves four things to a **sink** it is
given, so a lowering that models the loop otherwise (a switched loop inside a program model, say)
walks it the same way ([`lower-slot-program`](lower-slot-program.md#switched-loops)'s slot sink):

| Sink member | The region's sink (`RegionSink` in `lower.js`) |
|---|---|
| `nextPc`, `emit(operation)` | the PC the next case takes; lays out one case, returns its PC |
| `run(statements)` | a `js-block` of the run |
| `value(node)` | an `assign` of an `expression` value, a clone of `node`, into a fresh register; returns it |
| `temporary()` | the next register |
| `exit()` | the one `leave` |

`lowerRegion` walks with the region's sink, then builds the model from its cases and register
count.

| Component | Does |
|---|---|
| `Cursor` | A position: a statement list, an index, and the position after the list (`next`); its key identifies it for joins. |
| `Label` | Where a chain starts; its PC is set when laid out, and every jump or branch to it is patched at the end of `build`. |
| job queue (`build`) | Breadth-first over three kinds of job: a state (`lowerState`), a chain from a position with a pending value (`chain`), the exit (`leave`). |
| `collectWrites`, `transfers` | Steps 1 and 2. |
| `statement`, `expressionStatement`, `stateValue`, `entryDispatch` | Steps 3 and 4. |
| `synthetic` | The statement lists a normalization makes, one per source node, so a join after it is shared. |

**Atomicity.** The lowering builds a new model from clones and changes no host node; a refusal
leaves nothing behind. The driver replaces the loop only when the backend has written the region.

### Refusals

`fymodule-frontend` refusals ([map](../../pipelines/fymodule.md#refusals)); the
[read-dispatcher](dispatcher/read-dispatcher.md#refusals) and
[specialize-state](dispatcher/specialize-state.md#refusals) codes pass through.

| Code | When |
|---|---|
| `state-captured` | the state is used inside a nested function of a state's statements |
| `state-read` | a case reads the state, or writes it other than by `=` |
| `continue-in-case` | a case continues the dispatcher loop or one around it |
| `lexical-in-transfer` | a block that holds a transfer declares a lexical name |
| `host-label-exit` | a `break` of a label around the loop that is not an exit label |
| `transfer-in-<NodeType>` | a transfer inside a statement kind of the table's last row, the code naming the kind (`transfer-in-TryStatement`, say) |
| `state-write-position` | a state write nested inside an expression the table does not split |
| `state-value` | a state set to a non-number, or to a value no dispatcher reads |
| `entry-table` | an entry table holding a hole or a non-number |

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| Case bodies as host statements, wrappers gone | [`inline-wrappers`](inline-wrappers.md) | walked; a wrapper left behind refuses (`state-captured`, or `header-captured` in specialization) |
| An inner flattened loop, already region statements | this stage, on the inner loop first ([driver](frontend-driver.md)) | a run of opaque statements; a `return` or `throw` inside it is no case-level transfer |
| `S = c ? a : b`, trees of them, `(x, S = v)`, `c ? (…, S = v) : (…, S = w)` | the fymodule flattening | steps 3 and 4 |
| `S = [t0, …][p - K] \|\| d` in a merged function | the same | the entry dispatch |
| `break l; S = void 0; break;` in a loop under `l: try` | the same | an exit label's `break`; the dead tail not laid out |
| Pass-through and exit-only states | the same | kept; jump steps and jumps to `leave` for the backend |

## 5. Known Gaps

- A transfer inside a loop, `try`, `switch` or labeled statement of a case refuses; none is known
  in the sample's lowered loops.
- In the sample every entry table sits in a slot-state loop
  ([`slot-state-loops`](slot-state-loops.md)), so the entry dispatch has only the hand-written test.

## 6. Source

[state-walk.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/dispatcher/state-walk.js): `StateWalk`, `Cursor`,
`Label`; [lower.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/lower.js): `lowerRegion`,
`RegionSink`. Called by `LoopLowering.region` in
[loop-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/loop-lowering.js), after the slot check and before
[`fold-loop-flags`](fold-loop-flags.md).

## 7. Fixtures

The fymodule tests run the decode and the original of each hand-written source and compare
([decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js)); the backend side of
these shapes is [region.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/switch/single-component/region.test.js).

| Scenario | Expected result | Committed fixture |
|---|---|---|
| States written by constants, a conditional and `void 0`; header branches | Structured code, no `switch`, no label; behaves as the original | `decode.test.js`, "a flattened loop with wrapped cases becomes structured code" |
| An entry table, a missing entry falling to the default | `===` tests, no table; behaves as the original | `decode.test.js`, "an entry table selects its target, a missing entry the default" |
| `break l` where `l` ends where the loop ends | The loop's exit, no new label | `decode.test.js`, "a break of a label ending where the loop ends is the loop exit, with no new label" |
| `break l` past code after the loop | Refused `host-label-exit`, the loop kept, behaviour unchanged | `decode.test.js`, "a break of a label past code after the loop is refused, the loop kept" |
| A `return` and a `throw` in a case | The host's own | |
| Each other refusal code | Refused, the loop kept | |
| The real outer layer | Every `var`-state loop lowered | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
