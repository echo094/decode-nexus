# Read the flow

Part of the [`islands`](../islands.md) module: an island's functions, the control flow between its
instructions, and what every stack and owner name holds at each PC.

## 2. Algorithm

The interpreter runs an instruction, then goes to the PC its effects set plus one. A call's
argument count is an owner name an earlier instruction sets, so the operand stack's depth at a
call is known only along the flow.

1. **Functions.** The root starts at its entry, the PC the owner starts the interpreter at
   ([`read-owner`](read-owner.md)); one function starts at every `closure` effect's entry. A
   closure entering at the root's entry refuses (`island-flow`): one PC would start two functions
   with different start constants.
2. **Paths through an instruction.** Its effects run in order over a state (each owner stack's
   depth, each owner name and register known to hold a constant): `push` adds one to its stack,
   `pop` takes one, `splice(stack, stack.length - n)` takes `n` (a constant, or an owner name
   holding one); `own-write` of a value that folds to a constant (the known constants put in)
   records it, of anything else forgets it. A `register` write that folds is recorded as `R<i>`
   too, but only for the next instruction: inside one, `reg i` is the register's value on entry.
   A reset name's `own-write` waits for the next instruction likewise. An `if` runs both arms, then
   the rest; a `try-finally` its body, its finalizer, then the rest; a `throw` or `unbound` ends the
   path. A `pc` effect sets where the path goes: `PC + k` to `pc + k`, a constant to itself,
   `PC + (c ? a : b)` both ways (each running the rest), the PC itself (a restore) nowhere new. A
   path ends at that PC plus one, or `pc + 1` when nothing set it.
3. **Fixpoint.** From each function's entry with every depth 0 and its start constants (the
   owner's constants and its reset names' start values, [`read-island`](read-island.md)), each PC's state is
   the first that reaches it; a later one must give every stack the same depth, and keeps only the
   constants both agree on (the PC is run again when that shrinks the constants).
4. **Refusals.** A splice of an unknown count, a pop or splice below zero, two depths at one PC
   (`island-stack`); a PC set to anything else, or a path leaving the bytecode (`island-flow`).

The flow does not follow exceptions: a PC only a thrown signal reaches (the bytecode `try`'s
handlers) has no state here.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readFlow(instructions, initial, { root, entries })` | `{ functions }`, the root's first, each `{ entry, states, successors }` (`states` a Map from PC to `{ depth, consts }`, `successors` from PC to PCs); or `{ refusal, detail }`. `initial` is `{ root, closure }`, the start constants; `root` the root's entry (0 when omitted); `entries`, when given, replaces the entries, each started as a closure. | `read-island.js`, `lower.js` |
| `flowFrom(instructions, pc, state)` | The flow from `pc` started in `state` (`{ depth, consts }`): `{ entry, states, successors }`, or `{ refusal, detail }`. For a try's catch body and join ([`try-protocol`](try-protocol.md)). | `lower.js` |
| `foldValue(value, consts)` | The constant a value folds to with the known constants put in, or null. | `lower-effects.js`, `lower-values.js` |

Components (`islands/flow.js`): `functionEntries` (step 1), `Paths` (`step`, `run`) with
`spliceCount` and `targets` (step 2), `functionFlow` (step 3).

### Refusals

| Code | When |
|---|---|
| `island-stack` | a splice of an unknown count, a stack below zero, two depths at one PC |
| `island-flow` | a PC set to an unread value, a path outside the bytecode, or a closure entering at the root's entry |

## 5. Known Gaps

- Exception edges are not followed; the PCs they reach (an island's bytecode `try` handlers)
  have no state until the lowering reads the try protocol.

## 6. Source

[islands/flow.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/flow.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template: a root and a closure, a jump over one instruction, a pushed argument | Two functions; the jump's successor; depth 1 before the call, 0 after | `read-island.test.js`: "the flow has one function per entry, …" |
| A reset name stepped twice in one instruction, then tested | Known 2, then 4, at the next instructions | [lower-island.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/lower-island.test.js): "a counter stepped twice is known two higher at the next instruction" |
| Pushes that are no helper | `island-stack` | `read-island.test.js`: "a helper the program writes again is no helper: …" |
| The real target | Every island read, none refused | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
