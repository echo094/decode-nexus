# fymodule islands

The module that reads fymodule's bytecode islands ([map](../../pipelines/fymodule.md#target)): it
finds them, reads each one without running it, and lowers it to a program model for the shared
backend; [`decode-islands`](decode-islands.md) writes the programs into the host. This is the head
doc; each part has a sub-doc (index below).

## 1. Target

A bytecode island is a small program of number words with its own interpreter, placed in one case
of a host loop. An IIFE (the **owner**) fills an array with the words, binds it to a name, and runs
a function (the **interpreter**) that reads the array four words at a time, a flag word and three
operands, and runs the handler a tree of tests on the flag word's bits selects. Handlers read and
write the owner's registers and stacks, the host's arrays (`v[]`, `l[]`) and globals; a **closure
maker** handler makes functions that re-enter the interpreter at a later PC with a fresh frame.
Each island's interpreter is its own: the flag bits, their spelling and the handlers differ. A
program may write a host slot that the host reads after it: most islands end by writing the host
loop's next state, and some write an exit flag, `l[0]`, that the next host state tests; the
module reads such a write as any other host write, and
[`fold-decided-tests`](fold-decided-tests.md) decides the test once the program stands in place.

The module provides, per island:

- where it is: the interpreter, the owner, the bytecode and its fill, the host case
  ([`find-islands`](islands/find-islands.md));
- what its names mean ([`read-prelude`](islands/read-prelude.md), the program's helpers; the
  resolver in [`read-island`](islands/read-island.md));
- its frame: which owner name is the PC, the registers, the arguments, the scope, the frame stacks
  and the signal flags and tags ([`read-frame`](islands/read-frame.md));
- its dispatch: the flag names, the operand names, each flag word's handler
  ([`read-dispatch`](islands/read-dispatch.md));
- each instruction's **effects**: its handler run symbolically with its operands constant
  ([`evaluate-handlers`](islands/evaluate-handlers.md));
- its strings, decoded from its blobs and their cache proved transparent
  ([`fold-strings`](islands/fold-strings.md));
- its owner: where the root starts, what the reset names hold there, and the proof that the
  owner acts only on its own names ([`read-owner`](islands/read-owner.md));
- its functions and control flow, with the depth of every stack and the owner names holding a
  constant at every PC ([`read-flow`](islands/read-flow.md));
- its program model for the shared backend ([`lower`](islands/lower.md)).

It never runs the program, and never changes the syntax tree: every result is a record beside it.
It reads by what the code does, never by how it is written
([F4](../../../decoding-method/rules.md#f4)): a flag is a name whose value is the word's bit
however the fetch computes it, a helper is what its prelude setter makes it, a frame role is what a
call frame does with the name. What it cannot read refuses the island whole
([F1](../../../decoding-method/rules.md#f1)), with a code. It reads the tree after
[`fold-parse-int-literals`](fold-parse-int-literals.md) and after round 1 has undone the
interpreters' own flattening, which splits a fetch over case wrappers.

## 4. Dependencies

[`host-names`](host-names.md) (`declaresName`, `hostOccurrences`, in a folder of its own so that
`islands/` and its parent do not import each other) and Babel. The island decode
([`decode-islands`](decode-islands.md)) imports the module, as do the census
(`scripts/fymodule-census.mjs`) and the tests.

The lowering imports the backend's schema name (`switch/model/model.js`), as the region lowering
does. Inside the module the imports run one way: `read-island.js` imports the reads (`owner.js`
among them, which imports only Babel); `evaluate.js`
imports `calls.js`; every part imports `values.js`; `names.js`, `frame.js`, `strings.js` and
`prelude.js` import `host-names`.

## Index

| Part | Sub-doc | Files | Exports |
|---|---|---|---|
| Find the islands | [`find-islands`](islands/find-islands.md) | `islands/find-islands.js` | `findIslands` |
| The program's helpers | [`read-prelude`](islands/read-prelude.md) | `islands/prelude.js` | `readPrelude` |
| The whole read, names | [`read-island`](islands/read-island.md) | `islands/read-island.js`, `islands/names.js` | `readIsland`, `IslandNames` |
| The frame | [`read-frame`](islands/read-frame.md) | `islands/frame.js` | `readFrame` |
| The dispatch | [`read-dispatch`](islands/read-dispatch.md) | `islands/dispatch.js` | `readDispatch`, `specializeHandler` |
| Each handler's effects | [`evaluate-handlers`](islands/evaluate-handlers.md) | `islands/evaluate.js`, `islands/calls.js`, `islands/values.js` | `evaluateHandler`, `evaluateWithLocals`, `evaluateCall`, `evaluateConstruct`, the value constructors, `HandlerRefusal`, `NESTED` |
| The strings | [`fold-strings`](islands/fold-strings.md) | `islands/strings.js` | `readBlobs`, `foldStringSites` |
| The owner | [`read-owner`](islands/read-owner.md) | `islands/owner.js` | `readOwner` |
| The flow | [`read-flow`](islands/read-flow.md) | `islands/flow.js` | `readFlow`, `foldValue` |
| The program model | [`lower`](islands/lower.md) | `islands/lower.js`, `islands/lower-effects.js`, `islands/lower-values.js`, `islands/lowering-refusal.js` | `lowerIsland` |
| The try protocol | [`try-protocol`](islands/try-protocol.md) | `islands/try-protocol.js`, `islands/lower-try.js` | `readTryProtocol` |
