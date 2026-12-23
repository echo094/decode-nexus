# Read the frame

Part of the [`islands`](../islands.md) module: which owner name plays which part of the machine.

## 2. Algorithm

An island's machine state lives in names its owner declares, and nothing about a name says what it
is. A call frame does: the closure body, the function the closure maker makes, saves the owner's
names, gives them fresh values, re-enters the interpreter, restores them and tests two flags. The
roles are read from that code, and from the interpreter's prologue and catch.

1. **The PC.** The interpreter's prologue (its statements before its `while` loop) assigns its
   parameter to one name: the PC.
2. **The closure bodies.** Every parameterless function inside the interpreter one of whose own
   statements calls the `call` helper ([`read-prelude`](read-prelude.md)) as
   `call(<interpreter>, this, …)`, possibly as an assignment's right side, with the helper's name
   not redeclared by the functions in between. The function directly around it is its maker. With
   none, the island is refused.
3. **The roles** a closure body shows, from its statements before the run, sequences spread and
   declarators read as assignments:
   - a call of the `push` helper on a name: that name is a **frame stack**;
   - an assignment to an owner name (resolved by [`read-island`](read-island.md)'s names, not a
     local of the closure body) of `[]`: the **registers**; of the closure's local initialized to
     `arguments`: the **arguments**; of a maker local initialized by the `copy` helper: the
     **scope**; of a literal: a **reset** name.
   - after the run, `if (F) return …` makes `F` the **return flag**, `if (F) throw …` the
     **exception flag**.
4. **Every closure body agrees.** An island with two makers is read once per closure body; the
   roles must be the same (`island-frame-closures`).
5. **The signal tags.** In the interpreter's first catch clause that compares its parameter's `t`
   with a name (`l.t == D`, possibly inside assignments), the first such name is the **return tag**,
   the others are kept as other tags.
6. A role missing (`pc`, registers, arguments, scope, either flag, the return tag) refuses the
   island (`island-frame`).

Worked example, the closure body of the sample's first island:

```js
f = r; h = k; w = d;              // save
k = v; r = []; d = g; T = 0;      // v = g({}, k) in the maker, g = arguments here
e(E, void 0); e(H, G);            // frame stacks E, H
i = o(t = F, this, c = s + 1);    // the run
u(H); u(E); r = f; k = h; d = w;  // restore
if (V) return V = 0, i;           // return flag V
if (m) throw m = 0, i;            // exception flag m
```

Registers `r`, arguments `d`, scope `k`, reset `T`; the catch's `l.t == D` makes `D` the return
tag.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readFrame(island, names)` | `{ pc, registers, arguments, scope, reset, frameStacks, returnFlag, exceptionFlag, returnTag, otherTags, closures }`, `closures` each `{ closure, maker }`; or `{ refusal, missing }`. `names` is the island's `IslandNames`. | `read-island.js` |

Components (`islands/frame.js`): `runsInterpreter` and `findClosure` (step 2), `scopeCopies`,
`frameRole` and `frameNames` (step 3), `frameFlags` (step 3, after the run), `signalTags` (step 5).

### Refusals

| Code | When |
|---|---|
| `island-frame` | no closure body, or a role missing |
| `island-frame-closures` | two closure bodies show different roles |

## 5. Known Gaps

- An island whose machine makes no closure shows no frame and is refused, though its frame might be
  read from its owner's prologue; the sample has none.

## 6. Source

[islands/frame.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/frame.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template's frame | Every role | `read-island.test.js`: "the frame roles are read from the closure body, the prologue and the catch" |
| The real target | Every island read, none refused (islands with two closure bodies among them) | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
