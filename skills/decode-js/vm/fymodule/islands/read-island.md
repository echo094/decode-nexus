# Read an island

Part of the [`islands`](../islands.md) module: the whole read of one island, and what its names
mean.

## 2. Algorithm

1. **Names.** A name read inside the interpreter means what the innermost function around the
   interpreter that declares it makes it (`IslandNames`, [`host-names`](../host-names.md)'s
   `declaresName`, kept per name): the interpreter's own names are **locals**; the owner's are the
   machine's **own** storage; the program's outer function's are **helpers** where
   [`read-prelude`](read-prelude.md) proves them, else **host** names, as are every other
   function's and the free names. The owner's own code (its data, [`fold-strings`](fold-strings.md))
   resolves from the owner outward, so a name the interpreter declares does not hide the owner's.
2. **Frame, dispatch, blobs.** [`read-frame`](read-frame.md), then
   [`read-dispatch`](read-dispatch.md), then the blobs and views ([`fold-strings`](fold-strings.md));
   the roles map each owner name to its frame role, `blob`, `view`, or `storage`. The owner's
   **constants** are the names its declarator sets to a literal, playing no role, that no
   occurrence in the owner (its interpreter included) writes again; every function starts with
   them, a closure also with its frame's reset literals, the root with the literals the reset
   names hold at the owner's start call (step 5).
3. **Words.** Each bytecode word is a number literal, `-<literal>`, or a name the fill's own
   sequence (the expression holding the push) sets to one of those before the push. A word that is
   none refuses the island (`island-word`).
4. **Instructions.** For each PC `p` (words `4p` to `4p + 3`), the handler specialized for the flag
   word is evaluated with the three operands ([`evaluate-handlers`](evaluate-handlers.md)); a
   `HandlerRefusal` refuses the island (`island-handler`, with the PC).
5. **Strings, owner, flow.** The string sites are folded; [`read-owner`](read-owner.md) reads
   the owner: the root's entry PC and its reset names' values there; then
   [`read-flow`](read-flow.md) reads the functions and their flow from the root's entry. Either
   refusal is the island's.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readIsland(island, top, helpers)` | `{ frame, owner, dispatch, blobs, views, instructions, strings, flow, initial, context }`, `owner` the [`readOwner`](read-owner.md) record, `instructions` a Map from PC to `{ flag, operands, effects }`, `strings` the count folded, `initial` the start constants `{ root, closure }`; or `{ refusal, detail }`. `island` a `findIslands` record, `top` the program's outer function, `helpers` `readPrelude(top)`. | `decode-islands.js`, `scripts/fymodule-census.mjs`, `read-island.test.js` |
| `IslandNames` | `new IslandNames(island, top, helpers)`; `resolve(name)` gives `{ kind: 'local' \| 'own' \| 'host' }` or `{ kind: 'helper', meaning }`; `resolveInOwner(name)` the same from the owner outward. | `read-island.js`, the parts it calls |

Components (`islands/read-island.js`): `wordValues` and `literal` (step 3), `rolesOf`,
`ownerConstants` and `initialConstants` (step 2),
`evaluateAll` (step 4).

### Refusals

| Code | When |
|---|---|
| `island-word` | a word no literal or fill-sequence constant gives |
| `island-handler` | a handler outside the evaluator's vocabulary, with its PC and construct |
| the parts' codes | [`read-frame`](read-frame.md#refusals), [`read-dispatch`](read-dispatch.md#refusals), [`read-owner`](read-owner.md#refusals), [`read-flow`](read-flow.md#refusals) |

## 5. Known Gaps

- The read stops at its first refusal; an island's other defects show once that one is fixed.

## 6. Source

[islands/read-island.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/read-island.js),
[islands/names.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/names.js).

## 7. Fixtures

[read-island.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/read-island.test.js) reads a
hand-written island in the fymodule template; the template is also run, to show it is the program
the expectations describe.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template runs | `v` is `[15, "hi"]` | `decode-islands.test.js`, "the decode writes each island as its program in place of its IIFE" |
| A named word no constant sets | `island-word` | "a word no constant sets refuses its island" |
| The real target | Every island read, none refused | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
