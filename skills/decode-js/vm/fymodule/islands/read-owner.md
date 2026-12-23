# Read the owner

Part of the [`islands`](../islands.md) module: an island's owner read by what it runs, which gives
where the root starts and what its reset names hold there, and proves that writing the island's
program in place of the owner loses nothing ([`decode-islands`](../decode-islands.md)).

## 2. Algorithm

The owner is the IIFE that holds the island's data and its interpreter
([`find-islands`](find-islands.md)). Once the decode writes the program where the owner's call
stood, nothing can read the owner's names again; so the owner may hold only what acts on its own
names, and its call must have the value the program's call has, `undefined`.

1. **The call.** The owner is a function expression with no parameters, neither async nor a
   generator, called with no arguments by a call in the function around it. Anything else refuses.
2. **Before the start**, in order, each statement is one of:
   - the interpreter's own declaration (any other function declaration refuses);
   - a `var` of plain names, each initializer a value below;
   - an expression statement whose items (a sequence's, or the one expression) are each an
     assignment `own = <value>` or a fill `(own = []).push(<values>)`.

   A **value** acts on nothing: a literal (`-<number>` and `void <literal>` included), an owner
   name, an array of values with no hole or spread, `{}`, an assignment of a value to an owner
   name, `new Uint16Array(<array>)` (a **blob**), `<blob>.buffer`, `new DataView(<buffer>)`; the
   built-ins are the ones [`read-prelude`](read-prelude.md) and the names resolver prove, and none
   of them can throw on those arguments. Each owner name records the literal it holds, or that it
   holds something else, as the statements run.
3. **The start** is the first statement `R = call(<interpreter>, this, K)` (or `var R = …` with one
   declarator), `call` the prelude's bound `Function.prototype.call`, `R` an owner name, `K` a
   number literal. The interpreter started with the owner's own `this`, the root runs at PC `K`. A
   call of the `call` helper with other arguments refuses; no start refuses.
4. **The rethrow** must follow at once: `if (<exception flag>) throw <exception flag> = <literal>,
   …, R;` with no `else` ([`read-frame`](read-frame.md)'s exception flag). The interpreter returns
   what it gave up with and sets the flag; the owner throws it. The program throws the same value
   natively.
5. **After it**, only expression statements of literal writes to owner names: nothing reads them.
6. **The root's reset values.** Each reset name holds at the start what step 2 recorded: a literal
   is the root's start value for it; a name holding anything else refuses; a name nothing set
   before the start has no start value.

The owner returns nothing, as every statement form above ends normally or throws; its call's value
is `undefined`. The owner is called with no receiver, as the program's root is.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readOwner(island, names, frame)` | `{ call, start, resets }`: `call` the owner's IIFE call node, `start` the root's entry PC, `resets` a Map from reset name to its literal at the start; or `{ refusal: 'island-owner', detail }`. `names` the island's `IslandNames`, `frame` its `readFrame`. | `read-island.js` |

Components (`islands/owner.js`): `ownerCall` (step 1); `OwnerReader`: `statement`, `item`, `push`,
`value`, `construct`, `assign` (step 2), `startCall` (step 3), `rethrow` (step 4), `after`
(step 5), `read` (step 6).

### Refusals

| Code | When |
|---|---|
| `island-owner` | the owner is no function expression called with nothing; a statement or value that may act outside the owner; a function beside the interpreter; no start call, or one not starting the interpreter with `this` and a number; no rethrow right after it; a statement after it other than literal writes; a reset name holding no literal at the start |

## 5. Known Gaps

- A reset name no statement sets before the start is read as having no start value, though a
  declared name holds `undefined`; the root then reads it as unknown, never as a wrong constant.

## 6. Source

[islands/owner.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/owner.js).

## 7. Fixtures

The template ([island-template.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/island-template.js))
takes the start PC and extra owner statements.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The root started at PC 1, an instruction before it | Decoded output and original both give the template's result | [decode-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode-islands.test.js), "the root starts at the PC the owner starts its interpreter at" |
| An owner statement writing the host's `v[9]` | `island-owner`, the island kept, behaviour unchanged | `decode-islands.test.js`, "an owner statement that acts outside the owner keeps the island as it is" |
| The interpreter gives up on a `TypeError` | The program throws it as the owner does | `decode-islands.test.js`, "an error the interpreter gives up on is thrown by the program as by the owner" |
| The real target | Every owner read, none refused | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
