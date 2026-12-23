# Fold the strings

Part of the [`islands`](../islands.md) module: an island's blobs, and its string sites written as
the strings they give.

## 2. Algorithm

An island keeps its strings in a **blob**, a `Uint16Array` of literal words its owner builds, and
decodes a slice of it at a **string site**: `String.fromCharCode` applied to
`new Uint16Array(blob.buffer, offset, length)`, cached in an owner table by offset. The evaluator
folds the decode itself ([`evaluate-handlers`](evaluate-handlers.md), steps 6 and 8). What is left
is the cache: the site reads the table, and on a hit sets its register from the table; on a miss
it sets the register to the string and stores it. The cache can be dropped only where every hit
gives the site's own string.

1. **Blobs and views.** The owner's expressions run in statement order (sequence items spread,
   declarators as assignments) over its data: `(tmp = []).push(<number literals>)` or an array
   literal of numbers is a word array; `new <Uint16Array>(<word array>)` a **blob**;
   `<blob>.buffer` its buffer; `new <DataView>(<buffer>)` a **view** of the blob. A name holds what
   it was last set to; any other write forgets it. `Uint16Array` and `DataView` are the built-ins
   the prelude proves ([`read-prelude`](read-prelude.md)), their names resolved in the owner's own
   scope. A view's reads fold in the evaluator
   ([`evaluate-handlers`](evaluate-handlers.md), step 6).
2. **Sites.** In an effect list, a `read` of an owner table at a constant key (the probe) followed
   by an `if` whose miss arm is exactly a `register` set to a constant string and a `write` of that
   string to the same table and key, and whose hit arm is exactly a `read` of the same table and key
   and a `register` set, the same register, to that read.
3. **The table is the cache's only.** Its owner references are all inside the interpreter, but for
   its declarator initialized `{}`; and the effects touching it are exactly its sites' (three
   each: the probe, the hit's read, the miss's write). So a table entry is `undefined` until a site
   stores a string at its key.
4. **Every hit gives the site's string.** For each content the table can hold at the site's key
   (`undefined`, and every string any site stores there), the site's test is evaluated with the
   probe giving that content: it must fold to a constant, and when it is true the content must be
   the site's string. The sample's sites test `(T[A]) && (B)` with `B` the length, so a site of
   length 0 never hits and a key shared by a zero and a real length stays exact.
5. **Fold.** Each proved site's probe and `if` become one `register` effect set to its string;
   the others stay.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readBlobs(island, names)` | `{ blobs, views }`, each a Map from owner name to the blob's words (step 1). | `read-island.js` |
| `foldStringSites(island, instructions)` | Folds the proved sites in place (`instructions` a Map from PC to `{ effects }`); returns the count folded. | `read-island.js` |

Components (`islands/strings.js`): `ownerExpressions` and `OwnerData` (step 1), `touches`, `missArm`, `hitArm`, `siteAt`
(step 2), `confined` (step 3), `testWith` (step 4), `foldProved` (steps 3 to 5; sites folded last
first, so earlier indexes in a list stay valid).

## 5. Known Gaps

- A cache keyed by anything but a constant, or a table another handler also touches, keeps its
  sites as they are, with the table's reads and writes.

## 6. Source

[islands/strings.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/strings.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| One site of the template's blob | Folded to `"hi"` | `read-island.test.js`: "each instruction evaluates to its effects, the blob string folded" |
| Two sites on one offset with two lengths | Neither folded | `read-island.test.js`: "a cached offset with two lengths is not folded" |
| The real target | Every island read, none refused (the census does not count the sites) | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
