# Find the islands

Part of the [`islands`](../islands.md) module: finds every island by its interpreter's fetch.

## 2. Algorithm

1. **Straight-line assignments.** In a statement list, a statement's unconditional assignments
   are its expression's (or its top-level sequence items') simple assignments `name = value`, the
   ones nested in member indexes, and its declarators with an initializer. A conditional, logical
   or function part is not entered: an assignment there may not run.
2. **Resolve an index.** For a computed read `a[e]`, the assignments that have run before it are
   the list's earlier statements', its own statement's that end before the read, and those in
   `e` itself. `e` resolves to a base and an offset: `name = v` is `v`; a name is the value of its
   latest assignment among those (itself resolved, up to eight steps); `x + n` adds `n` to `x`'s
   offset. Every statement list (a block, a case) starts with no assignments.
3. **The fetch.** In each function, outside its nested functions: group the reads of a name the
   function does not declare ([`host-names`](../host-names.md)) by name and base. A group whose base
   is `4 * p` or `p * 4` and whose offsets include 0, 1, 2 and 3 is a fetch of that name: the
   interpreter reads instruction `p`'s four words.
4. **The bytecode.** The array's owner is the innermost function around the interpreter that
   declares the name, else the program. Its fill is in the owner's own statement list: a
   declarator `name = tmp` right after a statement whose expression, or its sequence's last item,
   is `(tmp = []).push(word, …)`. The words are the call's arguments, unread here.
5. **Refuse** an array fetched by two functions of one owner (`island-shared-bytecode`, both
   refused) and a fetch whose array has no such fill (`island-no-fill`): either breaks the one
   program, one interpreter shape the island decoder assumes.
6. **The host case** is the nearest switch case around the owner that does not lie inside it.

Worked example, synthetic (`find-islands.test.js`, "operands through index names"):

```js
case 3:
  !function () {
    function F(h) {
      var U, Q, x, O, N, f, r = [];
      while (h < z.length / 4) {
        Q = z[U = 4 * h]; f = U + 1; x = z[f]; O = z[f = U + 2]; N = z[f = U + 3];
        r[x] = Q + O + N;
        h += 1;
      }
      return r;
    }
    var y;
    (y = []).push(1, 2, 0, 0, 0, 0, 0, 0);
    var z = y;
    F(0);
  }();
```

`F` does not declare `z`. Its reads of `z` resolve to base `4 * h` at offsets 0 (`U = 4 * h`
in place), 1 (`f` was last set to `U + 1`), 2 and 3 (set in the index itself): a fetch. `z`'s
owner is the IIFE, whose `var z = y` follows the fill of `y`, eight words. The host case is
`case 3`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `findIslands(ast)` | `{ islands, refusals }` (below); reads only. | `scripts/fymodule-census.mjs`, `find-islands.test.js`, `read-island.test.js` |

```js
island = {
  interpreter,   // the function holding the fetch
  functions,     // the program and the functions around the interpreter, outermost first
  bytecode,      // the fetched array's name
  owner,         // the function or program declaring it
  fill: {
    statement,   // the statement holding the push
    call,        // `(tmp = []).push(…)`
    words,       // the call's arguments, as written
  },
  hostCase,      // the nearest switch case around the owner, or null
  line,          // the interpreter's line, or null
}
refusal = { code, line }
```

Components (`islands/find-islands.js`): `unconditionalAssignments` (step 1), `resolveIndex` and
`latestAssignment` (step 2), `computedReads` and `fetchesOf` (step 3), `fillOf` (step 4),
`findIslands` (steps 4 to 6). Declarations come from [`host-names`](../host-names.md)'s
`declaresName`, kept once per function and name for a run. The walk is linear: each function's
own statements are read once, nested functions by their own visit.

### Refusals

| Code | When |
|---|---|
| `island-shared-bytecode` | two functions of one owner fetch from the same array |
| `island-no-fill` | the fetched array has no fill right before its declarator |

## 5. Known Gaps

- Index names resolve only through straight-line assignments of one statement list; a fetch whose
  operands are set on a branch, or in an enclosing list, is not found.
- The words are returned as written; the names among them are resolved by
  [`read-island`](read-island.md).

## 6. Source

[islands/find-islands.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/find-islands.js).
Read by [scripts/fymodule-census.mjs](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/scripts/fymodule-census.mjs) for the
islands and bytecode-words axes.

## 7. Fixtures

[find-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/find-islands.test.js) reads
hand-written islands in the fymodule template.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The fetch with its index assigned in place, through index names, scaled `p * 4` | One island, its array, eight words, case 3 | "an island is found by its fetch: …" (three forms) |
| A fill ending a sequence of other writes | Found | "the fill may end a sequence of other writes" |
| Three words per base | No island, no refusal | "reads of fewer than four words per base are no fetch" |
| An operand index set on a branch | No island | "an index set only on one branch does not resolve" |
| A base scaled by three | No island | "a base not scaled by four is no fetch" |
| An array the function declares | No island | "an array the function declares itself is no bytecode" |
| No fill | `island-no-fill` | "a fetch whose array has no fill is refused" |
| Two interpreters on one array | `island-shared-bytecode`, both | "two functions fetching from one array are refused" |
| The real target | Every island found, none refused | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
