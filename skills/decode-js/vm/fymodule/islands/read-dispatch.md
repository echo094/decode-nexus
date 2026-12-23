# Read the dispatch

Part of the [`islands`](../islands.md) module: the flag names, the operand names, and each flag
word's handler.

## 2. Algorithm

The interpreter's loop body fetches an instruction, splits its flag word into bits, and runs a
labeled `try` whose block is a tree of tests on those bits. Each island spells the split its own
way: `x = (i = Q) & (f = 1)`, `i = Q; x = i & (f = 32)`, `w = 1 << 4; x = f & w`,
`x = ~(~((i = Q) & (f = 16)) & ~(i & f))`. A flag is therefore found by its value, not its form.

1. **The dispatch statement** is the first statement of the loop body that is a labeled `try`.
   Without one, or without a loop, the island is refused (`island-dispatch`).
2. **Evaluate the fetch.** The statements before it run over a small value domain: the first read
   of the bytecode array is the **word** `W`, each later read an **operand**, in order; numbers
   compute through `<< >> | + - *`; `W & n` is `W&n`; `a & a` is `a`; `~` toggles a complement
   (`~W&n`, and `~~W&n` is `W&n`); names hold the last value assigned. A name ending as `W&n` is a
   **flag** with bit `n`. Exactly three operands and at least one flag are required.
3. **Specialize a handler.** For a flag word `w`, a copy of the dispatch block is simplified
   bottom up with each flag `x` known as `(w & bit) !== 0`: an `if`, a conditional or a logical
   operator whose test is a flag or its negation takes its decided side (`&&` with a false left
   gives `false`, `||` with a true one `true`); an expression statement left as a Boolean literal
   and empty statements are dropped. What remains is the handler for `w`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readDispatch(island)` | `{ word, operands, flags, block, handler, label, tail }`: `flags` a Map from name to bit, `operands` the three names, `block` the try's block, `handler` its catch, `tail` the loop statements after it; or `{ refusal }`. | `read-island.js` |
| `specializeHandler(dispatch, word)` | The specialized copy of `dispatch.block` for flag word `word`. | `read-island.js` |

Components (`islands/dispatch.js`): `Fetch` (step 2), `decided`, `decideNode`, `decide` (step 3).

### Refusals

| Code | When |
|---|---|
| `island-dispatch` | no loop, no labeled try, not three operands, or no flag |

## 5. Known Gaps

- A flag computed through another operator than those of step 2 is not found, and its tests stay
  in every handler; the evaluator then refuses the island when it reads the flag.

## 6. Source

[islands/dispatch.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/dispatch.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Four flags in three spellings (plain, an alias with `1 << 2`, the complement) | All four, with their bits | `read-island.test.js`: "the frame roles are read from …" (the dispatch assertions) |
| The real target | Every island read, none refused | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
