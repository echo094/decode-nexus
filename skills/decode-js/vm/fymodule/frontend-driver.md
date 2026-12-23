# fymodule frontend driver

Pipeline stage: the frontend driver; it runs `fold-parse-int-literals` and `inline-wrappers`, then
per loop `switch-slot-loop` or `lower-region`, `fold-loop-flags` and the backend's region driver,
then `decode-islands`, `fold-temporaries` on the registers, `inline-island-programs` and
`rename-island-bindings`, then
`lower-slot-program` and the backend's program driver over the slot program, then
`split-temporary-webs`, then `fold-temporaries` on the host, `recover-builtin-captures`, `fold-bound-calls`,
`split-merged-functions`,
`decode-string-tables`, `decode-string-recipes` and `decode-inline-strings`, then
`fold-temporaries` on the host again, and `remove-unread-writes`, then those two in turn until a
host run changes nothing, then `restore-function-sources`, `write-member-names` and, last, the backend's
`write-for-clauses` over the whole output ([map](../../pipelines/fymodule.md#frontend-order)).

The map gives the order as pseudocode, a chart and a table. This doc owns what the map does not:
the walk that visits the loops, which loops go to which stage, the checks on the host around a loop,
how a loop's replacement is assembled, where the island decode runs, and the census.

## 1. Target

Given a fymodule source, return it with its outer flattening and its bytecode islands decoded:
every number written through a proved `parseInt` alias as its literal, every wrapper the frontend
can prove inlined, every flattened loop it can prove written as structured statements of its host,
every slot-state loop made one switch level, every island it can read whole written as the
program it runs, and, once no code observes a slot array but through a literal index, the program
that keeps its storage in them written as one program, each slot a variable and each switched
loop structured; every host variable no nested function reaches one variable per web, every built-in the program captures into a slot written as a variable where its reads are
proved, every call through the bound `call` of a function it can prove written as a direct call,
every merged function it can prove split into one function per selector, the strings it can
prove written where they are read, the writes nothing reads removed, and every loop whose counter
is written just before it and stepped at its body's end written as a `for`; everything else as
it was. A loop, wrapper or island that is refused stays as written,
alone: the rest of the program is decoded around it (each refusal is local,
[F1](../../../decoding-method/rules.md#f1) per loop and per island); the slot program is one
unit, written whole or refused whole. The result carries a census of
what was done and refused.

The driver never executes the input; the backend's drivers write JavaScript only from the models.

## 2. Algorithm

1. **Parse** the source as a script, and **record** each function node with its source text
   ([`restore-function-sources`](restore-function-sources.md)), before any stage changes one.
2. **Fold the literals** ([`fold-parse-int-literals`](fold-parse-int-literals.md)), before any
   other stage, so every later read sees a number literal where the program has a constant.
3. **Inline the wrappers**, all of them, before any loop is read
   ([`inline-wrappers`](inline-wrappers.md)): specialization and lowering read case bodies as host
   statements, and refuse a header or state read inside a function.
4. **Visit the loops innermost first.** A walk over every child of every node recurses into a
   child before deciding on it, so a loop's inner loops are replaced before it is read: an outer
   state then holds an inner region as plain host statements. The walk keeps the ancestors of the
   node it is in (each with the key and index leading down) and the functions around it.
5. **Per dispatcher loop** ([read-dispatcher](dispatcher/read-dispatcher.md)), the replacement;
   its checks and the lowering (5.1 to 5.4 up to the flags) are `region`, which reads the loop
   without changing the tree:
   1. **Slot reached?** For a slot state `a[N]`, the owner of `a` is the innermost function around
      the loop that declares `a` ([`host-names`](host-names.md)), else the program. If any of the
      owner's occurrences of `a` is neither `a[<numeric literal>]` nor `a`'s declarator with an
      array literal, other code may write the state: the loop goes to
      [`slot-state-loops`](slot-state-loops.md) and step 5.5, and is marked with its record.
   2. **Host checks.** The state must not occur in the host outside the loop
      (`state-escapes`), but in a declarator without initializer, which neither reads nor writes
      it; no header variable may occur outside it
      (`header-escapes`). A bare header name the host uses besides its declarator stays declared.
   3. **Exit labels.** Walking up from the loop: a label is collected; a block continues only if
      the loop's line is its last statement; a `try`'s block or handler and a `catch` clause
      continue; anything else stops. The labels collected end exactly where the loop ends, so
      their `break` is the loop's exit.
   4. **Lower** ([`lower-region-model`](lower-region-model.md)) with those labels, **fold the
      flags** ([`fold-loop-flags`](fold-loop-flags.md)) with the host and the loop, **emit**
      with `emitVmSwitchRegion` under a fresh label `region<n>`, a name no label of the program
      has ([backend map](../../pipelines/vm-switch.md#region-driver-order)), and **write the
      branches** of the emitted statements ([`write-branch-statements`](write-branch-statements.md)).
   5. **Assemble.** A lowered loop becomes: the init's other writes as expression statements, a
      `var` of the used bare declarators, then the region's statements. A switched loop becomes:
      a `var` of the used bare names and of the names the switch no longer declares, then the loop
      with its new body; such a declaration needs the loop to stand in a statement list
      (`slot-declaration-place`).
6. **Splice.** A loop in a statement list is replaced by its statements; a loop standing alone
   (an `if` branch, a label's body) by a block of them.
7. **Decode the islands** ([`decode-islands`](decode-islands.md)), once every loop is done: an
   island's interpreter is itself flattened, and its fetch is one expression the matcher finds only
   after the walk has undone that flattening.
8. **Fold the island programs' temporaries** (the register run of
   [`fold-temporaries`](fold-temporaries.md)) on the programs step 7 placed, read in their host with the prelude each read, and remove the
   island compiler's add-ons.
9. **Write the programs in place** ([`inline-island-programs`](inline-island-programs.md)) of
   their calls, once the fold has removed the returns no call receives. Then every binding a
   program declares leaves the backend's namespace
   ([`rename-island-bindings`](rename-island-bindings.md)), last of the island stages, once no
   island stage reads the program as the backend wrote it.
10. **Write the slot program** ([`lower-slot-program`](lower-slot-program.md), `writeSlotProgram`),
    once the programs stand in place: until then an island's interpreter indexes the slot arrays
    by computed values. Every slot array must be admitted ([`slot-arrays`](slot-arrays.md)), or
    the stage refuses whole and the tree stays as it was, the switched loops with it. Admitted,
    the program that keeps its storage in the slot arrays is lowered to one program model rooted
    at the outer function, each slot a register; each switched loop is read back by its record
    ([`slot-state-loops`](slot-state-loops.md)) and lowered by the shared state walk; each frame's
    flags are folded; the backend's program driver writes it, and its root's body stands in place
    of the outer function's, each frame's hoisted declarations written back, each variable marked
    and each frame function named as its input. It runs here, after stages that come after
    vm-switch, because only the decoded islands show the state writes as constants in the cases:
    the islands are younger than the slot-state flattening, so the loops are undone after them;
    and before steps 13 to 15, which read the slots' values
    ([map](../../pipelines/fymodule.md#inferred-steps)). The driver then gives each frame function
    the backend wrote the source text step 1 recorded for its input, so step 23 reads it, and
    keeps the names of the variables the backend wrote for step 11. A refusal is recorded with
    its code (`slotProgram.refusal`); a refusal of neither `fymodule-frontend` nor `vm-switch`
    becomes `unexpected-exception`.
11. **Split the host variables into their webs**
    ([`split-temporary-webs`](split-temporary-webs.md)), the names step 10's backend wrote apart
    (one variable per web already): each other variable no nested function reaches becomes one
    variable per web.
12. **Fold the host temporaries** (the host run of [`fold-temporaries`](fold-temporaries.md)),
    once every loop is lowered: a temporary and its use are adjacent statements only in the
    structured program, and each is a variable of its own only after steps 10 and 11.
13. **Recover the built-in captures** ([`recover-builtin-captures`](recover-builtin-captures.md)),
    once every loop is lowered: a capture and its reads are proved within one statement list, which
    only the structured program shows; the captured slots are step 10's variables.
14. **Fold the bound calls** ([`fold-bound-calls`](fold-bound-calls.md)): each call through the
    bound `call` of a function in place or one a name written once holds, as a direct call, so that
    steps 15 to 17 read one call form; the callees are the slot variables of step 10 and the
    functions step 12's fold wrote in place, and the captured bound `call` comes from step 13's
    record.
15. **Split the merged functions** ([`split-merged-functions`](split-merged-functions.md)):
    a merged function's selector tests exist only once its flattened loop is lowered (step 10), its
    holder is a slot variable (step 10), and its bind entries are proved through step 13's record.
16. **Decode the string tables** ([`decode-string-tables`](decode-string-tables.md)): the
    getters are cases of merged functions until step 15 splits them, and the binds the order proof
    reads are proved through step 13's record.
17. **Decode the string recipes** ([`decode-string-recipes`](decode-string-recipes.md)): the
    joiners are cases of merged functions until step 15 splits them, and their entries read the
    constants and order proof of step 16's stage.
18. **Decode the inline strings** ([`decode-inline-strings`](decode-inline-strings.md)): the
    decode loops read the literals the tables and recipes give (steps 16 and 17), with step 16's
    runs, decode, dead proof and order proof.
19. **Fold the host temporaries again** (the host run of [`fold-temporaries`](fold-temporaries.md),
    its rules as in step 12): steps 16 to 18 write their strings into host temporaries and
    `+` joins of literals, which only exist once they have run.
20. **Fold the string names** ([`fold-string-names`](fold-string-names.md)): each read of a name
    written once a string, where the name is proved to hold it, as the string: a member key as
    its string, another read when the string is a built-in name or the name is read once; the
    strings are literals only once steps 16 to 19 have run.
21. **Remove the unread writes** ([`remove-unread-writes`](remove-unread-writes.md)): the
    getters and joiners the string stages decoded keep only the dead binds' mentions, and the copies
    nothing reads are those step 19 left, and the names step 20 left unread; the binds are
    recognized through step 13's record. The parameters the split left unread go here, known by
    the split's mark.
22. **Settle** (`settleAfterUnread`): a host run then step 20, and when either changed something
    (a write folded, a `+` joined, a copy, a key or a read folded), step 21 again, in turn, until neither
    changes anything. Step 21
    reduces each unread write to its value, so a chain through unread names becomes a copy or a
    step of its own (`Jl_2 = ln_2 = B_5 = Bl_2;` becomes `Jl_2 = Bl_2;`), which only a host run after
    it folds, and a key the source writes through an unread name (`(Tn=Dl)[Dn=K]=on`) becomes
    `[K]`, which only step 20 after it folds; those folds in turn leave writes nothing reads. Each
    round that continues removed at least a unit, a `+`, the reads of a name or a key's name, so
    the rounds end.
23. **Restore the function sources** ([`restore-function-sources`](restore-function-sources.md)):
    each read of a name's function as text, written as the text step 1 recorded (declared once
    by the outer function's first statement), where the name is proved to hold that function; the
    reads are names only once steps 10 and 16 to 22 have run.
24. **Write the member names** (`writeMemberNames`, the shared visitor
    [`uncompute-member`](../../visitors/atomic/uncompute-member.md)): over the whole tree, each
    member key that is a string and an identifier as the property, `x["slice"]` as `x.slice`; a
    string with no dotted spelling (`"a-b"`) keeps the brackets. The input has no such key: steps
    12 and 16 to 22 write decoded strings into computed keys as literals, and this step alone
    decides the spelling, so it runs once they have all run.
25. **Write the for clauses** (the backend's `writeForClauses`,
    [`vm-switch-emit`](../switch/vm-switch-emit.md), For clauses), over the whole tree: each
    `while` whose counter is written just before it and stepped at its body's end, with no
    `continue` to it, as `for (init; test; update)`. Neither backend driver writes the clauses: the
    stages before read a counter's init and step as statements, and a source `for` loop reaches
    that shape only once steps 12 and 19 to 22 have removed the flag resets, temporaries and
    unread writes between its init, its test and its update. It runs last: no stage reads the tree
    after it.
26. **Print** the tree.

Every check of step 5 runs before the host changes, and the backend runs on a model built from
clones; the switch level writes the loop's body as the step's last act. So a refusal leaves the
loop untouched.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `decodeFymodule(source)` | `{ code, census }`, the census below; `islands` is [`decodeIslands`](decode-islands.md#3-implementation)'s result without its `programs`, `registers` [`foldIslandRegisters`](fold-temporaries.md#3-implementation)'s, `programs` [`inlineIslandPrograms`](inline-island-programs.md#3-implementation)'s, `islandNames` [`renameIslandBindings`](rename-island-bindings.md#3-implementation)'s, `slotProgram` step 10's record of [`writeSlotProgram`](lower-slot-program.md#3-implementation), `webs` [`splitTemporaryWebs`](split-temporary-webs.md#3-implementation)'s, `temporaries` and `afterStrings` [`foldHostTemporaries`](fold-temporaries.md#3-implementation)'s, `builtins` the census of [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation), `boundCalls` [`foldBoundCalls`](fold-bound-calls.md#3-implementation)'s, `merged` [`splitMergedFunctions`](split-merged-functions.md#3-implementation)'s, `strings` [`decodeStringTables`](decode-string-tables.md#3-implementation)'s, `recipes` [`decodeStringRecipes`](decode-string-recipes.md#3-implementation)'s, `inline` [`decodeInlineStrings`](decode-inline-strings.md#3-implementation)'s, `unread` [`removeUnreadWrites`](remove-unread-writes.md#3-implementation)'s, `afterUnread` the sums of step 22's rounds, `functionSources` [`restoreFunctionSources`](restore-function-sources.md#3-implementation)'s. Throws only on a parse error or an exception a stage does not turn into a refusal. | `src/plugin/fymodule.js`, `scripts/fymodule-census.mjs`, the fymodule tests |
| `LoopLowering` (`loop-lowering.js`) | The walk of steps 4 to 6 (`rewrite(program, functions)`); `lowered`, `switched`, `refusals` its census. `region(loop, functions, ancestors)` reads one loop by steps 5.1 to 5.4 up to the flags: `{ dispatcher, model, used }`, or `{ dispatcher, reached: true }` when other code may write its state; a refusal throws; the tree is not changed. | `decode.js` |

```js
census = {
  literals: { folded, kept, refusals },       // refusals: [{ code, name, line }]
  wrappers: { inlined, refusals },            // refusals: [{ code, message, line }]
  loops: {
    lowered:  [{ line, cases, flags }],       // cases: the region's case count after folding;
                                              // flags: { folded, kept }
    switched: [{ line, arms, mask }],
    refusals: [{ code, message, line }],      // line `line:column` of the loop
  },
  islands: { decoded, refusals },             // decoded: [{ line, functions }];
                                              // refusals: [{ code, message, line }]
  registers: { folded, addons },              // the island programs' writes folded, add-ons rewritten
  programs: { inlined, kept },                // the island programs written in place, left as calls
  islandNames: { renamed },                   // their bindings renamed out of `__recovered_`
  slotProgram: { written, folds, hoisted, marks, named },  // step 10: folds { tests, flags },
                                              // hoisted { written, kept }, marks { slots,
                                              // temporaries }, named the frame functions given
                                              // their input's name; refused:
                                              // { written: false, refusal: { code, message, … } }
  webs: { variables, webs, refusals },        // step 11: variables split, new names made;
                                              // refusals: [{ code, message, line }]
  temporaries: { folded, joined, copies },    // step 12: the host writes folded, the `+` joined,
                                              // the copies folded
  builtins: { captures, reads, dropped, kept },  // step 13: captures recovered, reads rewritten,
                                              // slot writes dropped and kept
  boundCalls: { folded, kept },               // step 14: calls made direct, calls through the
                                              // bound `call` left
  merged: { found, split, kept, refusals, written, mentions },  // step 15's record
  strings: { tables, getters, reads },        // step 16: tables { decoded, refused }, getter calls
                                              // and literal reads { folded, kept }
  recipes: { arrays, calls, reads, temporaries },  // step 17: arrays { read, refused }, joiner
                                              // calls { folded, kept }, element reads { folded },
                                              // temporaries { removed }
  inline: { decoded, refused },               // step 18: the encodings decoded in place
  afterStrings: { folded, joined, copies },   // step 19: as step 12's
  names: { names, folded, kept, reads },      // step 20: names with a read folded, keys folded
                                              // and kept, other reads folded
  unread: { writes, values, declarations, parameters },
                                              // step 21: writes removed, reduced to their
                                              // values; declarations and split functions'
                                              // parameters removed
  afterUnread: { rounds, folded, joined, copies, keys, reads, writes, values, declarations,
                 parameters },
                                              // step 22: the rounds that changed something,
                                              // their host, string-name (keys, reads) and
                                              // unread counts summed
  functionSources: { restored, kept },        // step 23: reads of a function as text written
                                              // as its input text, and kept
  memberNames,                                // step 24: member keys written as the property
  backendBindings,                            // last, on the output tree: the bindings named in
                                              // `__recovered_` that carry none of the slot
                                              // program's marks (`isSlotVariable`,
                                              // `isRegisterVariable`, `isCaughtError`)
  unreadParameters,                           // on the output tree too: the split functions'
                                              // unread parameters left (`isSplitFunction`)
}
```


Components (`loop-lowering.js`): `LoopLowering` (`rewrite`, the walk over dispatcher loops;
`lower`, one loop's record; `region`, the read; `replacement`, the read assembled; `switchLevel`,
`slotReached`, `usedBare`, `outside`, `exitLabels`, `freshLabel`), `labelNames`. `decode.js`:
`decodeFymodule`, `slotProgramStage` (step 10: the stage run under the `fymodule-frontend` owner, its
record, the texts carried to the written frame functions, the names step 11 leaves out),
`settleAfterUnread` (step 22) and `writeMemberNames` (step 24).

**Refusal records.** `lower` runs a loop's replacement under the `fymodule-frontend` owner and turns
the run into a record ([protocol](../../pipelines/vm-switch.md#refusals)): a refusal of the
frontend or of `vm-switch` keeps its code; any other exception becomes `unexpected-exception`. The
record goes into the census and the loop stays. The wrapper stage, the island decode and the
merged-function split keep their own records; the slot program's is step 10's.

### Refusals

| Code | When |
|---|---|
| `state-escapes` | the host uses the state outside its loop |
| `header-escapes` | the host uses a header variable outside its loop |
| `slot-declaration-place` | a switched loop needs a declaration and stands in no statement list |
| `unexpected-exception` | an exception that is no refusal, from any stage of the loop |

Every code of the stages it runs reaches the census as thrown.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| Flattened loops nested in each other, mostly inside a `try` around the inner loop | the fymodule flattening; a `var`-state loop in a `try` block of a slot-state loop's case, the slot-state flattening's own ([inferred steps](../../pipelines/fymodule.md#inferred-steps)) | innermost first; the `try` is host code; such a `var`-state loop is lowered in the first pass |
| A loop under `l: try { … }` left by `break l` | the same | an exit label when nothing lies between the two ends |
| Slot-state loops over arrays the islands index | the same over the bytecode islands | `switch-slot-loop`; after the islands, the slot program (step 10) |
| Island programs in the switched loops' cases, writing the state as constants | `decode-islands`, `inline-island-programs` | read by the slot program's state walk (step 10) |
| The census's `line` values | the parser's locations | absent when a node has none |

## 5. Known Gaps

- Exit labels are proved only through labels, blocks, `try` blocks and handlers, and `catch`
  clauses: a loop ending an `if` branch under a label is not proved, and its `break` of that label
  refuses `host-label-exit`.

## 6. Source

[decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) (`decodeFymodule`) and
[loop-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/loop-lowering.js) (the walks);
`decodeFymodule` is called by the `fymodule` entry,
[src/plugin/fymodule.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/plugin/fymodule.js)
([plugin](../../plugins/fymodule.md)).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The entry returns the frontend's decode | The plugin's output equals `decodeFymodule`'s code and behaves as the original | [entry.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/entry.test.js), "the fymodule entry is the frontend decode of its input" |
| A refused loop beside the rest | The loop kept, its code in the census, the program's behaviour unchanged | [decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js), "a break of a label past code after the loop is refused, the loop kept" |
| Exit labels from a label around a `try` | The label's `break` is the exit | `decode.test.js`, "a break of a label ending where the loop ends is the loop exit, with no new label" |
| Nested loops, innermost first | Both lowered | |
| The island decode in the driver | The template's island decoded by `decodeFymodule`, its census entry `islands.decoded` | [decode-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode-islands.test.js), "the decode writes each island as its program in place of its IIFE" |
| `state-escapes`, `header-escapes`, `slot-declaration-place`, `unexpected-exception` | Refused, the loop kept | |
| The slot program in the driver | A switched loop whose state only an island writes is lowered; one still reached keeps the switch, the slot program refused whole (`slotProgram.refusal`); a nested one is found through its copy | [`slot-state-loops`](slot-state-loops.md#7-fixtures)'s rows for a slot loop after the islands |
| A frame function the slot program writes anew, read as text | Reads the input's recorded text | [function-sources.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/function-sources.test.js), "a function the slot program writes anew, a frame, read as text reads the input's text" |
| The for clauses last | A host counter loop the flag fold leaves as `i = 0; while (i < n) { …; i++ }` is `for (i = 0; i < n; i++)`, its init the host's own write | [loop-flags.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/loop-flags.test.js), "a flag nothing else reads folds away, writes included"; [decided-tests.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decided-tests.test.js), [inline-strings.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/inline-strings.test.js) |
| The bindings left in the backend's namespace | The slot program's caught error and registers not counted, the input's own `__recovered_x` counted | [decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js), "the census counts the backend's bindings left that the slot program did not write" |
| The rounds after the unread writes | A chain the unread stage reduces to a copy folds; `afterUnread` reads one round | [`remove-unread-writes`](remove-unread-writes.md#7-fixtures)' row "a copy the unread writes leave folds in the rounds after them" |
| The real outer layer | The census axes the map names | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
