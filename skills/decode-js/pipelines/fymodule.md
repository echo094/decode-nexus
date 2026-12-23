# fymodule pipeline map

The architecture of the `fymodule` decoder, the transforms it infers in its target and the index of its
docs, laid out as the hub's [Pipeline Map Layout](../../doc-conventions.md#pipeline-map-layout)
requires. The target has no encoder available and is named for the `fyModule` its script registers
itself as: it is known only by a sample, so its encoder steps are **inferred steps**, placed by the order edges its decode proved
([P8](../../decoding-method/without-encoder.md#p8)). This map ends where the frontend hands a region
model or a program model to the shared backend; the backend has [its own map](vm-switch.md).

## Target

The fymodule script is ordinary JavaScript whose code is hidden under layers. The decoder takes that
source and undoes its outer layers without running anything: each number written through a
`parseInt` alias becomes its literal, each
flattened loop the frontend can prove becomes the structured statements it ran, each case wrapper
is inlined, each loop whose state other code writes keeps its loop but loses its two-level
dispatch, and each bytecode island the frontend can read whole becomes the program it runs, its
register temporaries folded and its compiler's add-ons written as the source expressions; then,
once no code observes a slot array but through a literal index, the program that keeps its
storage in them becomes one program model, each slot a variable and each loop whose state is a
slot structured as the others, each host variable no nested function reaches becomes one
variable per web, the built-ins the program captures into slots become
variables of their own where their reads are proved, each
merged function becomes one function per selector its callers pass, each string table the
outer function decodes becomes its array, its reads with a literal index the strings they read,
each recipe joiner call and entry read whose entries and order are proved the string it gives,
and each decode loop over a literal the string it decodes; the string temporaries those stages
leave are folded into their uses, and their literals joined; last, each store into a variable no
code reads goes, and each declaration nothing mentions any more, and each loop whose counter is
written just before it and stepped at its body's end is written as a `for`. Everything else stays as written. A refused loop, wrapper or island is kept alone, and the rest of
the program is decoded around it.

What the sample holds, read by Babel censuses of the sample, outermost layer first:

| Layer | What it is | Decoded |
|---|---|---|
| Number literals | `i("<digits>", radix)` through `var i = parseInt` in the outer function's first statement, in host code and as words of the bytecode fills | yes, where proved |
| Per-block flattening | `for (var S = N; void 0 !== S;) { var <fields> = mask & S >> shift…; switch (mask & S) { … } }`; the state a `var`, or an array slot; nested, mostly inside a `try` around the inner loop; a `var`-state loop in a `try` block of a slot-state loop's case is the slot-state flattening's own ([Inferred steps](#inferred-steps)) | yes, both kinds ([below](#frontend-target)) |
| Case wrappers | a case body as `n(function () { … }, this)`, `n` and `r` being `Function.prototype.call` bound to itself; every `return` and `arguments` stays in inline case bodies | yes |
| Calls through the bound `call` | `n(F, null, a…)` for a call of the program's own function `F`, `n` the case wrappers' `Function.prototype.call` bound to itself; the `this` always `null` | yes, where `F` is proved a function the program makes that the direct call gives the same `this` ([`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md)) |
| First-pass flags | a `for` loop's update behind `F && update, F = 1` in its test state, or dispatched as a state of its own, `S = F ? <update> : <test>` | yes, where proved: inline by [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md), dispatched by [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md) |
| Exits to a host label | `l: try { … }` left from a case by `break l; S = void 0; break;`, setting the outer loop's state | yes, where the label ends where the loop ends |
| Merged functions | `b` and the slots `l[3]`, `l[4]`, `l[6]`, `l[10]`, `l[11]` take an entry selector as their first parameter, read only by their flattened loop's entry dispatch `S = [t0, …][p - K] \|\| d`; called through the bound `call` `n(l[N], null, k, …)`, directly `(0, l[N])(k, …)` and `b(k, …)`, and bound once per selector through the captured `call` and `bind`, `n(l[72], null, l[71], l[N], null, k)`. `l[5]` (`Mn`) is no merged function: its first parameter is data, its `N === p` tests the program's own | yes: the loops lowered with the slot-state loops, the entry dispatch as `===` tests on the selector, the calls through `n` made direct, then each function split by selector ([`split-merged-functions`](../vm/fymodule/split-merged-functions.md)) |
| Built-in captures in slots | `l[70] = k["Function"]["prototype"]["call"]`, `l[71] = …["bind"]`, `l[72] = l[70]["bind"](l[70])`, scratch slots read by the bind entries | yes, where a read is proved the capture's ([`recover-builtin-captures`](../vm/fymodule/recover-builtin-captures.md)) |
| Bytecode islands | numeric `push` literals, each in an IIFE in one flattened case with its own interpreter (fetch `$ = m[I = 4 * h]`), found by [`islands`](../vm/fymodule/islands.md); an instruction is a flag word decoded by a decision tree and three operands; handlers read and write the island's `r[]`, the host's `v[]` and the global `l[]`, keep call stacks, and make closures that re-enter the interpreter | yes, where read whole ([`decode-islands`](../vm/fymodule/decode-islands.md)) |
| Slot temporaries | each function's `var v = []` and the outer function's `l = []`, reached only by literal index once the islands are decoded: the program's variables, its three-address temporaries (`v[70] = v[39][l[27]], v[71] = v[43] < v[70]`) and its loop states, one allocator reusing a slot for unrelated values | yes: each slot a register of the slot program where no code observes any array otherwise ([`lower-slot-program`](../vm/fymodule/lower-slot-program.md)), written by the backend one variable per web; then each host variable (a `var`, a parameter, a `let` of a function's body) no nested function reaches one variable per web, a write no read sees a web of its own ([`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md)), then each three-address step written once and read by the next unit folded into its use where the order proof holds ([`fold-temporaries`](../vm/fymodule/fold-temporaries.md)) |
| Slot states driven by the islands | every slot state lives in an array the island handlers index dynamically (`v[i = y] = V`); these loops hold the merged functions and every entry table | one switch level until the islands are decoded, then lowered in the slot program ([`lower-slot-program`](../vm/fymodule/lower-slot-program.md)) |
| String tables | top-level shifted-character literals, each decoded by a loop (`charCodeAt(…) - key`) into a variable or `l[1]`, read through getters (one case each of a merged function) and by literal index | yes, where the decode and the reads' order are proved ([`decode-string-tables`](../vm/fymodule/decode-string-tables.md)) |
| String recipes | `l[7][i]`, each entry a list of fragments and indices of other entries, written where it is needed and joined by joiners (one case each of a merged function), its argument through host temporaries | yes, where the entries and their order are proved ([`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md)) |
| Inline strings | decode loops over a literal's characters (`^` with a fixed or a chained key, or `- k`), each decoding a string the tables and recipes hold into a host temporary; literals split into `+` chains through temporaries | yes, where the input and the order are proved ([`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md)); the chains folded and joined where each step is read by the next unit ([`fold-temporaries`](../vm/fymodule/fold-temporaries.md)) |

The entry is `-t fymodule` ([plugin](../plugins/fymodule.md)): it returns the decoded source and writes the
census to the debug log.

### Frontend target

What the frontend hands the backend for each `var`-state loop, over the
[region model's terms](../vm/switch/vm-switch-boundary.md#region-models):

- **One switch dispatcher.** The two-level dispatch (header fields over the state, a switch over
  one field) is undone by specializing each state value
  ([specialize-state](../vm/fymodule/dispatcher/specialize-state.md)); the entry dispatch
  `[…][p - K] || d` becomes `===` tests on one selector; first-pass flags are folded; wrappers are
  inlined.
- **Every state kept.** Pass-through and exit-only states stay, for the backend to structure: with
  no encoder, which states the flattening added cannot be verified.
- **No label.** A dispatcher has one exit, its loop's end; every `void 0` write and every proved
  host-label `break` goes to one `leave`.

A slot-state loop is not handed over before the islands are decoded: its state may be written
where no case shows it, so the frontend makes its dispatch one switch level and keeps the rest
([`slot-state-loops`](../vm/fymodule/slot-state-loops.md)). Once the islands are written in place and
no code reaches a slot array but through a literal index, the program that keeps its storage in
the slot arrays is handed over as one program model ([`lower-slot-program`](../vm/fymodule/lower-slot-program.md)): each slot a
register, each switched loop read back and lowered by the same state walk, its control in the
model.

## Layers

```mermaid
flowchart TD
    E["fymodule entry (src/plugin/fymodule.js)"] --> D
    subgraph D["frontend driver: decodeFymodule"]
        direction TB
        RF["record-function-sources"]
        PI["before vm-switch: fold-parse-int-literals"]
        W["before vm-switch: inline-wrappers"]
        L["per loop, innermost first"]
        SL["before vm-switch: switch-slot-loop"]
        LR["before vm-switch: lower-region, fold-decided-tests, fold-loop-flags"]
        B["vm-switch: emitVmSwitchRegion"]
        WB["after vm-switch: write-branch-statements"]
        SP["splice the statements into the host"]
        IR["before vm-switch: read and lower each island"]
        BP["vm-switch: emitVmSwitchProgram"]
        RO["replace each owner call by its program"]
        FR["after vm-switch: fold-temporaries, the registers"]
        IP["after vm-switch: inline-island-programs"]
        RN["after vm-switch: rename-island-bindings"]
        LP["before vm-switch: lower-slot-program, fold-decided-tests, fold-loop-flags per frame"]
        BS["vm-switch: emitVmSwitchProgram"]
        WP["after vm-switch: the slot program in place, its declarations, its marks"]
        TW["after vm-switch: split-temporary-webs"]
        FH["after vm-switch: fold-temporaries, the host"]
        RB["after vm-switch: recover-builtin-captures"]
        BB["after vm-switch: fold-bound-calls"]
        SM["after vm-switch: split-merged-functions"]
        ST["after vm-switch: decode-string-tables"]
        SR["after vm-switch: decode-string-recipes"]
        IL["after vm-switch: decode-inline-strings"]
        FS["after vm-switch: fold-temporaries, the host again"]
        UW["after vm-switch: remove-unread-writes"]
        FN["after vm-switch: restore-function-sources"]
        MN["after vm-switch: write-member-names, the whole output"]
        FC["after vm-switch: write-for-clauses, the whole output"]
        RF --> PI --> W --> L
        L --> SL
        L --> LR --> B --> WB --> SP
        SP --> IR --> BP --> RO --> FR --> IP --> RN --> LP --> BS --> WP --> TW
        TW --> FH --> RB --> BB --> SM --> ST --> SR --> IL --> FS --> UW --> FN --> MN --> FC
    end
    D --> P["print; the census to the debug log"]
```

- **Frontend** (`src/vm/fymodule/`). It knows the fymodule flattening: the dispatcher, its header
  fields, the wrapper, the entry dispatch, the first-pass flag; the `parseInt` literal form; and
  the bytecode islands: the fetch, the frame, the handlers, the owner; the merged functions'
  selector and the built-ins captured into slots; the string tables' getters, the recipes'
  joiners and the decode loops' constants. It reads only the
  host program's syntax tree and evaluates only the dispatcher's own constant arithmetic, `parseInt`
  of two literals, the islands' handlers symbolically over constant operands, their blobs'
  strings, and the outer function's string decodes, its recipes' entries and their joiners, and
  its functions' statement lists over constants.
- **The model.** One [region model](../vm/switch/vm-switch-boundary.md#region-models) per
  `var`-state loop, one program model per island and one for the slot program, carrying
  [host code](../vm/switch/vm-switch-boundary.md#host-code): the only things the backend reads.
- **Backend** (`src/vm/switch/`), shared; its [map](vm-switch.md).
- **After vm-switch.** The island programs' register temporaries are folded in their host and the
  compiler's add-ons removed ([`fold-temporaries`](../vm/fymodule/fold-temporaries.md)), and
  each program is written in place of its call
  ([`inline-island-programs`](../vm/fymodule/inline-island-programs.md)); every binding a program
  declares then leaves the backend's `__recovered_` namespace
  ([`rename-island-bindings`](../vm/fymodule/rename-island-bindings.md)). Then a before-vm-switch
  stage runs again: once no code reaches a slot array but through a literal index, the program
  that keeps its storage in them is lowered to one program model, its switched slot-state loops
  structured by the state walk ([`lower-slot-program`](../vm/fymodule/lower-slot-program.md)), since only the programs in place
  show their state writes (the islands are younger than that flattening,
  [Inferred steps](#inferred-steps)); the backend writes it, and it stands in place of the outer
  function's body, its hoisted declarations written back and its variables marked. Each host
  variable no nested function reaches is then split into its webs
  ([`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md)), the backend's variables apart.
  The fold runs again on the host's temporaries, adjacent to their uses once the loops are
  structured. Then the built-ins captured into slots are recovered as
  variables ([`recover-builtin-captures`](../vm/fymodule/recover-builtin-captures.md)), each call
  through the bound `call` of a function the program makes is written as a direct call
  ([`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md)), so that the stages after it read one
  call form, and each merged
  function is split by selector ([`split-merged-functions`](../vm/fymodule/split-merged-functions.md)),
  the merging being older than the slot-state flattening. Then the string tables are decoded and
  their reads folded ([`decode-string-tables`](../vm/fymodule/decode-string-tables.md)): the getters
  exist only once the merged functions are split. Then the recipes' joiner calls and entry reads
  are folded ([`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md)), with the tables'
  evaluator, constants and order proof. Then the encodings decoded in place are written as their
  strings ([`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md)): every statement list
  by the tables' runs, decode and dead proof, the loops reading the literals the tables and
  recipes give. Last, the fold runs once more on the host: the string stages leave their strings
  in host temporaries and `+` joins of literals, which it folds into their uses and joins.
  Then each string read through a name written once, where the name is proved to hold it there, is
  written where it is read ([`fold-string-names`](../vm/fymodule/fold-string-names.md)): a member key
  `x[__recovered_r_0_27]` as `x["length"]`, another read when the string is a built-in name
  (`typeof x === __recovered_r_0_43` as `typeof x === "function"`) or the name is read once. The strings exist
  once the string stages have run.
  Then the stores into variables no code reads go, and the declarations nothing mentions any more
  ([`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md)): the program's dead binds of its
  functions, then the getters and joiners only those mentioned, then the tables only the getters
  read; the literals a reduced write leaves are joined there. A reduced chain can leave a copy or
  a step of its own (`Jl_2 = ln_2 = B_5 = Bl_2;` becomes `Jl_2 = Bl_2;`), so the host fold and that
  stage then run in turn, with the string-name fold after each host run (a key the source writes
  through an unread name, `[Dn = K]`, reads the name only once reduced), until neither fold
  changes anything. Last, each read of a function as text, `__recovered_r_0_5.toString()`, is written as the
  function's input text, recorded before the first stage
  ([`restore-function-sources`](../vm/fymodule/restore-function-sources.md)): every stage that
  rewrites a function changes its text, and the reads are names only once the string stages have
  run. Then each member key the stages wrote as a string is written as the property it names,
  `x.length`, by the shared visitor [`uncompute-member`](../visitors/atomic/uncompute-member.md):
  the one place that spells keys. Then the backend's for-clause rule runs once, over the whole output
  ([`vm-switch-emit`](../vm/switch/vm-switch-emit.md), For clauses): neither backend driver writes
  the clauses, and a source `for` loop the flattening wrote as states reaches the shape
  `x = a; while (…x…) { …; x step }` only once the folds after the lowering have removed the flag
  resets, temporaries and unread writes between its init, its test and its update. Other clean-ups that know the target
  (the islands' dead helpers, the split functions' unused parameters) are unscheduled.

## Code layout

### Modules

Paths are relative to `src/vm/fymodule/`.

| Module | Reads and provides | Sub-docs | Files | Called through |
|---|---|---|---|---|
| [`dispatcher`](../vm/fymodule/dispatcher.md) | A flattened loop read by its dispatcher; a state's decode and its specialized statements; the `fymodule-frontend` refusal | [`read-dispatcher`](../vm/fymodule/dispatcher/read-dispatcher.md) | `dispatcher/dispatcher.js`, `dispatcher/constant-value.js` | `isDispatcherLoop`, `readDispatcher`, `decodeState`, `dispatcherRoles`, `stateOccurrences`, `decline`; `evaluateConstant` |
| | | [`specialize-state`](../vm/fymodule/dispatcher/specialize-state.md) | `dispatcher/specialize.js` | `specializeState` |
| [`islands`](../vm/fymodule/islands.md) | The bytecode islands, found by their interpreters' fetch, each read without running it: frame roles, dispatch, every instruction's effects, strings, owner, flow; each lowered to a program model | [`find-islands`](../vm/fymodule/islands/find-islands.md) | `islands/find-islands.js` | `findIslands` |
| | | [`read-island`](../vm/fymodule/islands/read-island.md) | `islands/read-island.js`, `islands/names.js` | `readIsland`, `IslandNames` |
| | | [`read-prelude`](../vm/fymodule/islands/read-prelude.md) | `islands/prelude.js` | `readPrelude`, `builtinCaptures` |
| | | [`read-frame`](../vm/fymodule/islands/read-frame.md) | `islands/frame.js` | `readFrame` |
| | | [`read-dispatch`](../vm/fymodule/islands/read-dispatch.md) | `islands/dispatch.js` | `readDispatch`, `specializeHandler` |
| | | [`evaluate-handlers`](../vm/fymodule/islands/evaluate-handlers.md) | `islands/evaluate.js`, `islands/calls.js`, `islands/values.js` | `evaluateHandler` |
| | | [`fold-strings`](../vm/fymodule/islands/fold-strings.md) | `islands/strings.js` | `readBlobs`, `foldStringSites` |
| | | [`read-owner`](../vm/fymodule/islands/read-owner.md) | `islands/owner.js` | `readOwner` |
| | | [`read-flow`](../vm/fymodule/islands/read-flow.md) | `islands/flow.js` | `readFlow`, `foldValue` |
| | | [`lower`](../vm/fymodule/islands/lower.md) | `islands/lower.js`, `islands/lower-effects.js`, `islands/lower-calls.js`, `islands/lower-values.js`, `islands/lowering-refusal.js` | `lowerIsland` |
| | | [`try-protocol`](../vm/fymodule/islands/try-protocol.md) | `islands/try-protocol.js`, `islands/lower-try.js` | `readTryProtocol` |
| [`host-names`](../vm/fymodule/host-names.md) | The occurrences of a name that are a function's own binding, in the current tree; which of them write it; whether a list declares a name, and whether a subtree reaches names dynamically | none | `host-names/host-names.js`, `host-names/writes.js` | `hostOccurrences`, `declaresName`, `declaresLexically`, `dynamicScope`; `isWrite`, `isDeclaration`, `isWrittenPath` |
| `syntax` | The searches over a subtree by Babel's own walk; the program's path; the operators over primitives | none | `syntax/walks.js`, `syntax/program-path.js`, `syntax/operators.js` | `childNodes`, `nodesUnder`, `ownNodes`, `contextNodes`, `contains`, `identifierNames`, `ownDeclarations`, `ownsContext`; `programPath`; `BINARY`, `UNARY`, `KEEPS_LEFT`, `MODEL_BINARY`, `MODEL_UNARY`, `primitive` |
| [`slot-arrays`](../vm/fymodule/slot-arrays.md) | The slot arrays' admission; the predicates over the slot program's marks; a slot variable's removal | none | `slot-arrays/slot-arrays.js` | `slotArrayCandidates`, `SlotArray`, `dynamicScope`, `isSlotVariable`, `isRegisterVariable`, `isCaughtError`, `isFunctionVariable`, `dropUnusedSlotVariable` |

The refusal protocol `src/vm/decline.js` is the [backend map's](vm-switch.md#refusals).

### Transforms

| Pipeline stage | Transform | Files | Modules used | Called through |
|---|---|---|---|---|
| `fold-parse-int-literals` | [`fold-parse-int-literals`](../vm/fymodule/fold-parse-int-literals.md) | `parse-int-literals.js` | `host-names` | `foldParseIntLiterals`; `parseIntLiterals` |
| `inline-wrappers` | [`inline-wrappers`](../vm/fymodule/inline-wrappers.md) | `wrappers.js` | `dispatcher` (roles) | `inlineWrappers`; `wrapperStatements` |
| `switch-slot-loop`; the read-back | [`slot-state-loops`](../vm/fymodule/slot-state-loops.md) | `dispatcher/slot-switch.js` | `dispatcher` | `oneSwitchLevel`, `markSwitched`; `isSwitchedLoop`, `readSwitchedLoop` |
| `lower-region`; the model boundary | [`lower-region-model`](../vm/fymodule/lower-region-model.md) | `lower.js`, `dispatcher/state-walk.js` | `dispatcher`, `model` (the schema name) | `lowerRegion` |
| `fold-decided-tests` | [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md) | `flag-folds/decided-tests.js`, `flag-folds/region-edges.js` | `host-names` | `foldDecidedTests` |
| `fold-loop-flags` | [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md) | `flag-folds/loop-flags.js`; `flag-folds/region-edges.js` (`fold-decided-tests`') | `host-names` | `foldLoopFlags` |
| `write-branch-statements` | [`write-branch-statements`](../vm/fymodule/write-branch-statements.md) | `dispatcher/statement-forms.js` | none | `writeBranchStatements`, `outerStatements`; `asStatements` |
| `decode-islands` | [`decode-islands`](../vm/fymodule/decode-islands.md) | `islands/decode-islands.js` | `islands` | `decodeIslands` |
| `fold-temporaries` | [`fold-temporaries`](../vm/fymodule/fold-temporaries.md) | `fold-temporaries.js`, `fold-copies.js`, `fold-frame.js`, `fold-order.js`, `islands/fold-addons.js`, `islands/temporaries.js` | `host-names` (`dynamicScope`) | `foldIslandRegisters`, `foldHostTemporaries`; `countCopies` |
| `inline-island-programs` | [`inline-island-programs`](../vm/fymodule/inline-island-programs.md) | `islands/inline-programs.js` | none | `inlineIslandPrograms` |
| `rename-island-bindings` | [`rename-island-bindings`](../vm/fymodule/rename-island-bindings.md) | `islands/rename-bindings.js` | none | `renameIslandBindings` |
| `lower-slot-program` | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) | `slot-program/frames.js`, `program.js`, `program-state.js`, `frame-lowering.js`, `host-declarations.js`, `emitted-marks.js`, `statements.js`, `loops.js`, `expressions.js`, `writes.js`, `forms.js`, `cases.js` | `host-names` (`declaresName`, `hostOccurrences`), `slot-arrays` (`slotArrayCandidates`, `SlotArray`); `slot-state-loops` (`isSwitchedLoop`, `readSwitchedLoop`); `lower-region` (`StateWalk`); `fold-decided-tests`, `fold-loop-flags` (per frame); the backend's program driver and schema name | `writeSlotProgram`; `lowerSlotProgram`, `readSlotProgram` |
| `split-temporary-webs` | [`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md) | `temporary-webs.js`, `web-flow.js` | `host-names`; `slot-state-loops` (`isSwitchedLoop`) | `splitTemporaryWebs` |
| `recover-builtin-captures` | [`recover-builtin-captures`](../vm/fymodule/recover-builtin-captures.md) | `builtin-captures.js` | `host-names`, `islands` (the prelude), `slot-arrays` (`isSlotVariable`, `dropUnusedSlotVariable`) | `recoverBuiltinCaptures`; `freshNames` |
| `fold-bound-calls` | [`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md) | `bound-calls.js`, `held-functions.js` | `split-merged-functions` (`CallForms`) | `foldBoundCalls`; `holderOf`, `heldFunction` |
| `split-merged-functions` | [`split-merged-functions`](../vm/fymodule/split-merged-functions.md) | `merged-functions.js`, `selector-specialization.js`, `call-forms.js` | `host-names`; `inline-wrappers` (`isBoundCall`), `recover-builtin-captures` (`freshNames`); `slot-arrays` (`isSlotVariable`) | `splitMergedFunctions`; `countMergedFunctions`; `CallForms` |
| `decode-string-tables` | [`decode-string-tables`](../vm/fymodule/decode-string-tables.md) | `string-tables.js`, `string-evaluator.js`, `getter-order.js`, `table-reads.js` | `fold-temporaries` (`evaluatedBefore`), `host-names` (`dynamicScope`), `split-merged-functions` (`CallForms`), `fold-bound-calls` (`holderOf`) | `decodeStringTables`; the evaluator, `findDecodes`, `quietPrefix`, `elementWrite`, `constantsOf` and the helpers `decode-string-recipes` and `decode-inline-strings` use; `findTables` for the census |
| `decode-string-recipes` | [`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md) | `string-recipes.js`, `recipe-calls.js`, `recipe-entries.js` | `decode-string-tables` (the evaluator, `quietPrefix`, `constantsOf`, `memberRead`, `removeUnits`), `fold-temporaries` (`evaluatedBefore`), `host-names` (`dynamicScope`), `split-merged-functions` (`CallForms`), `fold-bound-calls` (`holderOf`) | `decodeStringRecipes` |
| `decode-inline-strings` | [`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md) | `inline-strings.js` | `decode-string-tables` (`findDecodes`, `quietPrefix`, `constantsOf`, `removeUnits`, `dropDeclarators`), `host-names` (`dynamicScope`) | `decodeInlineStrings` |
| `fold-string-names` | [`fold-string-names`](../vm/fymodule/fold-string-names.md) | `string-names.js`, `builtin-names.js` | `decode-string-tables` (`alwaysWrites`, `outerFunctions`, `quietPrefix`), `host-names` (`dynamicScope`) | `foldStringNames` |
| `remove-unread-writes` | [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md) | `unread-writes.js`, `unread-parameters.js`, `quiet-values.js`, `machinery-captures/machinery-captures.js` | `fold-temporaries` (`inert`), `host-names` (`dynamicScope`), `split-merged-functions` (`CallForms`, `isSplitFunction`), `fold-bound-calls` (`heldFunction`, `holderOf`), `decode-string-recipes` (`proved`) | `removeUnreadWrites`; `bareReads` |
| `record-function-sources`, `restore-function-sources` | [`restore-function-sources`](../vm/fymodule/restore-function-sources.md) | `function-sources.js` | `fold-string-names` (`WriteOrder`, `oneWrite`, `writingStatement`), `decode-string-tables` (`outerFunctions`), `host-names` (`dynamicScope`) | `recordFunctionSources`, `restoreFunctionSources` |

### Entries and drivers

| Doc | Files | Called through |
|---|---|---|
| [plugin](../plugins/fymodule.md) | `src/plugin/fymodule.js` | the default export |
| [`frontend-driver`](../vm/fymodule/frontend-driver.md) | `decode.js`, `loop-lowering.js` (the loop walks) | `decodeFymodule`; `LoopLowering` |
| [census](#fixtures) | `scripts/fymodule-census.mjs` | the command line |

### Imports

Every arrow points at what is imported. The frontend reaches the backend in four places only: the
loop walks call the region driver, the island decode and the slot program call the program driver,
the three lowerings read the schema name, and the driver calls the for-clause rule. Beside the
backend it imports one shared visitor, [`uncompute-member`](../visitors/atomic/uncompute-member.md).
Nothing of the backend imports the frontend. The lint rules are the [backend map's](vm-switch.md#imports).

```mermaid
flowchart TD
    PL["plugin/fymodule.js"] --> DC["decode.js (driver)"]
    DC --> PI["parse-int-literals.js"]
    DC --> WR["wrappers.js"]
    WR --> MC["machinery-captures/machinery-captures.js"]
    DC --> LL["loop-lowering.js (the loop walks)"]
    LL --> LW["lower.js"]
    LW --> SWK["dispatcher/state-walk.js"]
    LL --> DT["flag-folds/decided-tests.js"]
    LL --> LF["flag-folds/loop-flags.js"]
    DT --> RE["flag-folds/region-edges.js"]
    LF --> RE
    LL --> SS["dispatcher/slot-switch.js"]
    LL --> DS["dispatcher/dispatcher.js"]
    LL --> HN["host-names/host-names.js"]
    LL --> TS["switch/to-source.js (drivers, for clauses)"]
    LL --> SFM
    DC --> TS
    DC --> SPG["slot-program/ (the slot program)"]
    SPG --> TS
    SPG --> MD
    SPG --> DT
    SPG --> LF
    SPG --> HN
    SPG --> ST
    SPG --> SS
    SPG --> SWK
    DC --> DI["islands/decode-islands.js"]
    DC --> FRG["fold-temporaries.js"]
    FRG --> FCP["fold-copies.js"]
    FRG --> FFR["fold-frame.js"]
    FCP --> FFR
    FFR --> FO["fold-order.js"]
    FFR --> IS
    FCP --> ST
    FRG --> ST
    FRG --> IS
    DC --> IPG["islands/inline-programs.js"]
    DC --> RNB["islands/rename-bindings.js"]
    DC --> ST["slot-arrays/slot-arrays.js"]
    DC --> TW["temporary-webs.js"]
    DC --> BC["builtin-captures.js"]
    DC --> BCL["bound-calls.js"]
    DC --> UCM["visitor/atomic/uncompute-member.js (shared)"]
    BCL --> CF
    BCL --> HF["held-functions.js"]
    DC --> MF["merged-functions.js"]
    DC --> STB["string-tables.js"]
    STB --> SEV["string-evaluator.js"]
    STB --> TRD["table-reads.js"]
    STB --> FO
    STB --> ST
    TRD --> GO["getter-order.js"]
    TRD --> CF
    TRD --> HF
    TRD --> SEV
    GO --> CF
    GO --> FO
    DC --> SRC["string-recipes.js"]
    SRC --> RCA["recipe-calls.js"]
    SRC --> REN["recipe-entries.js"]
    SRC --> GO
    SRC --> STB
    SRC --> TRD
    SRC --> ST
    DC --> ISS["inline-strings.js"]
    ISS --> STB
    ISS --> GO
    ISS --> ST
    DC --> UW["unread-writes.js"]
    DC --> UP["unread-parameters.js"]
    UW --> UP
    UW --> MC
    UW --> QV["quiet-values.js"]
    UW --> CF
    UW --> ST
    UP --> QV
    UP --> HF
    UP --> SSP
    QV --> HF
    QV --> IS
    QV --> ST
    RCA --> REN
    RCA --> CF
    RCA --> HF
    RCA --> STB
    RCA --> SEV
    RCA --> TRD
    REN --> GO
    REN --> FO
    REN --> STB
    REN --> SEV
    REN --> TRD
    TW --> WF["web-flow.js"]
    TW --> HN
    TW --> SS
    TW --> ST
    WF --> SS
    ST --> HN
    BC --> HN
    BC --> IS
    BC --> ST
    SEV --> ST
    REN --> ST
    TRD --> ST
    FFR --> ST
    MF --> BC
    MF --> ST
    MF --> CF["call-forms.js"]
    CF --> WR
    MF --> SSP["selector-specialization.js"]
    SSP --> HN
    DI --> IS
    DI --> TS
    SWK --> SP["specialize.js"]
    SWK --> DS
    SWK --> CV["constant-value.js"]
    SWK --> SFM["statement-forms.js"]
    LW --> MD["switch/model/model.js (schema name)"]
    SS --> SP
    SS --> DS
    SP --> DS
    SP --> CV
    SP --> HN
    WR --> DS
    LF --> HN
    PI --> HN
    IS["islands/ (the reads and the lowering)"] --> HN
    IS --> MC
    IS --> MD
    DS --> CV
    DS --> HN
```

`decode.js`, `loop-lowering.js`, `dispatcher/dispatcher.js`, `wrappers.js`, `merged-functions.js`,
`slot-arrays/slot-arrays.js`, `slot-program/`, `temporary-webs.js`, `web-flow.js` and
`islands/decode-islands.js` also import `decline.js`; `syntax/`, which imports nothing of the
decoder, is left out of the graph, most files importing it;
those arrows are not drawn.

## Frontend order

The driver is `decodeFymodule` ([`frontend-driver`](../vm/fymodule/frontend-driver.md)); explanatory
pseudocode, the names are the code's:

```text
decodeFymodule(source)
  parse(source)
  recordFunctionSources(ast, source)       record-function-sources: each function's input text
  foldParseIntLiterals(ast)                fold-parse-int-literals: every proved alias's literal calls
  inlineWrappers(ast)                      inline-wrappers: every wrapper, innermost first
  LoopLowering.rewrite(program)            every node's children before the node itself
    per dispatcher loop:
      readDispatcher(loop)
      slot state reached by other code?
        yes: oneSwitchLevel(dispatcher)    switch-slot-loop: the loop keeps its state writes
        no:  host checks (state, header outside the loop)
             lowerRegion(dispatcher, exitLabels)            lower-region -> region model
             foldDecidedTests(model, host)                  fold-decided-tests, in place
             foldLoopFlags(model, host, loop)               fold-loop-flags, in place
             emitVmSwitchRegion(model, { label })           vm-switch -> host statements
             writeBranchStatements(statements)              write-branch-statements
      splice the replacement; or, refused, record it and keep the loop
  decodeIslands(ast)                       decode-islands, once every loop is done:
    findIslands(ast)                         the islands, by their interpreters' fetch
    per island:
      readIsland(island, top, helpers)       the reads, the owner's among them
      lowerIsland(read)                      -> program model
      emitVmSwitchProgram(model)             vm-switch -> the program's tree
    replace each owner call by its program call; a refused island stays
  foldIslandRegisters(ast, programs)       fold-temporaries, the registers, in the host
  inlineIslandPrograms(ast, programs)      inline-island-programs, each program in place of its call
  renameIslandBindings(ast, programs)      rename-island-bindings, the programs' bindings out of `__recovered_`
  writeSlotProgram(ast)                    the slot program, all or nothing:
    lowerSlotProgram(ast)                    lower-slot-program -> program model
      readSlotProgram(ast)                     every slot array admitted (slot-arrays), root, frames
      per frame: head, statements to control   a switched loop: readSwitchedLoop, StateWalk
    foldFrameFlags(model, record)            fold-decided-tests, fold-loop-flags, per frame
    emitVmSwitchProgram(model)               vm-switch -> the program's tree
    the root's body in place of the outer function's; hoisted declarations written back;
    each variable marked (fymoduleRegister, fymoduleSlot), each caught error it wrote (fymoduleCatch); each frame function named as its input
  each written frame function takes its input's recorded text
  splitTemporaryWebs(ast, excluded)        split-temporary-webs: each host variable one per web,
                                             the slot program's variables apart
  foldHostTemporaries(ast)                 fold-temporaries, the host's temporaries
  recoverBuiltinCaptures(ast)              recover-builtin-captures: captures in slot variables as their own
  foldBoundCalls(ast, captures)            fold-bound-calls: each call through the bound `call` of a proved function, direct
  splitMergedFunctions(ast, captures)      split-merged-functions, per merged function, on a fresh scope
  decodeStringTables(ast, captures)        decode-string-tables: each outer function's tables, then their reads
  decodeStringRecipes(ast, captures)       decode-string-recipes: each recipe array's joiner calls and entry reads; returns `proved`
  decodeInlineStrings(ast, captures)       decode-inline-strings: each statement list's encodings decoded in place
  foldHostTemporaries(ast)                 fold-temporaries again: the string temporaries, the literals joined
  foldStringNames(ast, captures)           fold-string-names: each key, built-in or once-read string read through a name
  removeUnreadWrites(ast, captures, proved) remove-unread-writes: bare reads, unread stores, unmentioned declarations, then split functions' unread parameters, to a fixpoint
  settleAfterUnread(ast, captures, proved)  until neither fold changes anything:
    foldHostTemporaries(ast)                 fold-temporaries: what the reductions left (copies, steps)
    foldStringNames(ast, captures)           fold-string-names: the keys and reads the reductions left
    removeUnreadWrites(ast, captures, proved) remove-unread-writes: the writes those folds leave unread
  restoreFunctionSources(ast, texts, captures)  restore-function-sources: each read of a function as text
  writeMemberNames(ast)                    write-member-names: each `x["slice"]` as `x.slice`
  writeForClauses(ast)                     write-for-clauses (vm-switch): each `x = a; while (…x…) { …; x step }` as a `for`
  generate(ast)
```

```mermaid
flowchart TD
    S["source"] --> RFS["record-function-sources"]
    RFS --> PIL["fold-parse-int-literals"]
    PIL --> IW["inline-wrappers"]
    IW --> RW["each loop, innermost first"]
    RW --> RD["read-dispatcher"]
    RD -. "slot state reached by other code" .-> SSL["switch-slot-loop"]
    RD --> LRG["lower-region"]
    LRG --> FDT["fold-decided-tests"]
    FDT --> FLF["fold-loop-flags"]
    FLF --> VS["vm-switch region driver"]
    VS --> WBS["write-branch-statements"]
    WBS --> SPL["splice into the host"]
    SSL --> SPL
    SPL --> RW
    RW --> DIS["decode-islands: read, lower, vm-switch program driver, replace"]
    DIS --> FIR["fold-temporaries: the registers"]
    FIR --> IIP["inline-island-programs"]
    IIP --> RIB["rename-island-bindings"]
    RIB --> LSP["lower-slot-program: every slot array admitted"]
    LSP --> FFF["fold-decided-tests, fold-loop-flags: per frame"]
    FFF --> VSP["vm-switch program driver"]
    VSP --> WSP["the slot program in place: declarations, marks, names"]
    LSP -. "an array refused: the tree as it was" .-> STW
    WSP --> STW["split-temporary-webs"]
    STW --> FHT["fold-temporaries: the host"]
    FHT --> RBC["recover-builtin-captures"]
    RBC --> FBC["fold-bound-calls"]
    FBC --> SMF["split-merged-functions"]
    SMF --> DST["decode-string-tables"]
    DST --> DSR["decode-string-recipes"]
    DSR --> DIL["decode-inline-strings"]
    DIL --> FHS["fold-temporaries: the host again"]
    FHS --> FSN["fold-string-names"]
    FSN --> RUW["remove-unread-writes"]
    RUW --> FHU["fold-temporaries: the host after the unread writes"]
    FHU --> FSU["fold-string-names: the keys and reads after the unread writes"]
    FSU -. "a fold changed something" .-> RUW
    FSU --> RES["restore-function-sources"]
    RES --> WMN["write-member-names"]
    WMN --> WFC["write-for-clauses"]
    WFC --> OUT["print"]
```

| Pipeline stage | Function | When it runs | What it does | When it cannot |
|---|---|---|---|---|
| `record-function-sources` | `recordFunctionSources` | once, right after the parse | Records each function node of the input with its source text | never fails |
| `fold-parse-int-literals` | `foldParseIntLiterals` | once, after the record | Writes each literal call through a proved `parseInt` alias as its number | that alias's calls stay; its code in the census |
| `inline-wrappers` | `inlineWrappers` | once, after the literals | Writes each wrapped case body in place, its variables renamed into the real host | that wrapper stays a call; its code in the census |
| (read) | `readDispatcher` | per loop | Reads the loop's state, init, header and switch | the loop stays |
| `switch-slot-loop` | `oneSwitchLevel` | per slot-state loop reached by other code | Replaces the two dispatch levels by `switch (mask & S)` | the loop stays |
| `lower-region` | `lowerRegion` | per other loop, after the host checks | Lowers the states to a region model | the loop stays |
| `fold-decided-tests` | `foldDecidedTests` | after `lower-region` | Sends each edge that carries a tested variable's value to the arm the test takes | a test some edge does not decide stays on that edge |
| `fold-loop-flags` | `foldLoopFlags` | after `fold-decided-tests` | Moves each proved flag's update into one block its back edges share | an unproved flag stays in the model |
| (backend) | `emitVmSwitchRegion` | after `fold-loop-flags` | Writes the region as host statements | the loop stays |
| `write-branch-statements` | `writeBranchStatements` | after the backend, per region | Writes each whole `&&`, `\|\|` and `?:` statement of the region as statements and `if`s | nothing refuses |
| `decode-islands` | `decodeIslands` | once, after every loop | Reads each island, lowers it to a program model, writes it with `emitVmSwitchProgram` and replaces the owner's call by the program's | that island stays; its code in the census |
| `fold-temporaries` | `foldIslandRegisters` | once, after `decode-islands` | Folds each program temporary into its one use where the host's scope shows nothing can tell, and removes the compiler's add-ons | that pair stays |
| `inline-island-programs` | `inlineIslandPrograms` | once, after the registers' fold | Writes each program's statements in place of its call, a discarded `&&`/`\|\|` arm holding it as an `if` | that program stays a call; counted in the census |
| `rename-island-bindings` | `renameIslandBindings` | once, after `inline-island-programs` | Renames each binding a program declares in the backend's namespace: the name without the prefix, a name used in the file suffixed `_2`, `_3`, … | never fails; counted in the census (`islandNames`) |
| `lower-slot-program` | `writeSlotProgram` (`lowerSlotProgram`, `foldFrameFlags`, `emitVmSwitchProgram`) | once, after `rename-island-bindings` | Lowers the program that keeps its storage in slot arrays to one program model, each slot a register and each switched loop lowered by the state walk; folds each frame's flags; has the backend write it and puts it in place of the outer function's body, its hoisted declarations written back, its variables marked and its frame functions named as their input | refused whole, the tree as it was; its code in the census (`slotProgram`) |
| `split-temporary-webs` | `splitTemporaryWebs` | once, after `lower-slot-program` | Splits each host variable no nested function reaches into one variable per web, the slot program's variables apart, a switched loop one node of the flow whose names stay | that function's variables stay; its code in the census |
| `fold-temporaries` | `foldHostTemporaries` | once, after `split-temporary-webs` | Folds each host temporary into its one use where its value and what the use evaluates first commute, then each copy into its reads where its source's value is fixed, and joins each `+` of two string literals | that pair or copy stays |
| `recover-builtin-captures` | `recoverBuiltinCaptures` | once, after the host's fold | Writes each capture of a built-in in a slot variable as a variable of its own and each read it determines as that variable | that read stays a read of the slot variable, that write kept |
| `fold-bound-calls` | `foldBoundCalls` | once, after `recover-builtin-captures` | Writes each call through the bound `call` whose callee is a function in place or one a name written once holds, its `this` absent, as a direct call, where the function is sloppy or reads no `this` | that call stays; counted in the census (`boundCalls`) |
| `split-merged-functions` | `splitMergedFunctions` | once, after `fold-bound-calls` | Writes each merged function as one function per selector its mentions pass and rewrites every mention | that function stays merged; its code in the census |
| `decode-string-tables` | `decodeStringTables` | once, after `split-merged-functions` | Writes each table an outer function decodes as its array, removing the decode, and each getter call and read with a literal index as the string it reads | that table or read stays; counted in the census |
| `decode-string-recipes` | `decodeStringRecipes` | once, after `decode-string-tables` | Writes each joiner call and entry read whose entries and order are proved as the string it gives, removing the temporaries nothing reads any more | that call or read stays; a recipe array refused whole; counted in the census |
| `decode-inline-strings` | `decodeInlineStrings` | once, after `decode-string-recipes` | Writes each string a statement list's run makes from character codes and code after it reads (a decode loop's, a copy of one) as one literal, removing the code that built it | that string's code stays; counted in the census |
| `fold-temporaries` | `foldHostTemporaries` | once more, after `decode-inline-strings` | The host run again, its rules unchanged: folds the string temporaries the string stages leave and joins their literals | that pair stays; counted in the census (`afterStrings`) |
| `fold-string-names` | `foldStringNames` | once, after the second host run | Writes each read of a name written once a string (or a copy of one) as the string, where the name is proved to hold it there: a member key always, another read when the string is a built-in name or the name is read once | that read stays; counted in the census (`names`) |
| `remove-unread-writes` | `removeUnreadWrites` | once, after `fold-string-names` | Removes each bare read of a function's `var`, then each write of a variable no code reads (its value kept where it could run code, a used value in its place) and each declaration nothing mentions, and each parameter of a split function nothing reads, with its arguments, round after round, then joins the `+` of string literals the reductions leave | that write, declaration or parameter stays; counted in the census (`unread`) |
| `fold-temporaries`, `fold-string-names`, `remove-unread-writes` | `settleAfterUnread` (`foldHostTemporaries`, `foldStringNames`, `removeUnreadWrites`) | in turn, after `remove-unread-writes`, until neither fold changes anything | Folds what the reductions left (a chain through unread names a copy or a step, a key through an unread name the bare name, a name left with one read) and removes the writes those folds leave unread | as each stage; counted in the census (`afterUnread`, its `keys` and `reads` the string-name fold's) |
| `restore-function-sources` | `restoreFunctionSources` | once, after `settleAfterUnread` | Writes each read of a name's function as text (`x.toString()`, `x + "s"`) as the function's recorded text, declared once by the outer function's first statement, where the name is proved to hold that function there | the read keeps the name; counted in the census (`functionSources`) |
| `write-member-names` | `writeMemberNames` (`uncompute-member`, `src/visitor/atomic/uncompute-member.js`) | once, after `restoreFunctionSources` | Writes each member key that is a string and an identifier as the property, `x["slice"]` as `x.slice` | a key with no dotted spelling keeps the brackets; those written are counted in the census (`memberNames`) |
| `write-for-clauses` | `writeForClauses` (vm-switch, `to-source.js`) | once, last, after `writeMemberNames` | Writes each `while` whose counter is written just before it and stepped at its body's end, with no `continue` to it, as `for (init; test; update)` ([`vm-switch-emit`](../vm/switch/vm-switch-emit.md), For clauses) | the loop stays a `while`; not counted |

## Records

| Record | Producer | Consumers |
|---|---|---|
| dispatcher record | [`read-dispatcher`](../vm/fymodule/dispatcher/read-dispatcher.md#the-dispatcher-record); read back from a switched loop by [`slot-state-loops`](../vm/fymodule/slot-state-loops.md) | `lower-region-model`, `slot-state-loops`, `specialize-state`, `lower-slot-program`, the driver |
| switched-loop record `{ state, initial, mask }`, in the loop's `extra` | [`slot-state-loops`](../vm/fymodule/slot-state-loops.md) | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) (the read-back), [`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md) |
| the slot program's marks: `extra.fymoduleRegister = { frame, register, web }` on each variable the backend wrote, `extra.fymoduleSlot` (the same) on a slot's, `extra.fymoduleCatch = { frame }` on each catch parameter its backend run wrote | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md); read through [`slot-arrays`](../vm/fymodule/slot-arrays.md)'s predicates | [`fold-temporaries`](../vm/fymodule/fold-temporaries.md), [`recover-builtin-captures`](../vm/fymodule/recover-builtin-captures.md), [`split-merged-functions`](../vm/fymodule/split-merged-functions.md), the string stages, [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md), the driver's census (`backendBindings`) |
| the slot program's variables (`excluded`) and written frame functions (`functions`) | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) (`writeSlotProgram`) | the driver: [`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md) leaves the variables out; each written function takes its input's text for [`restore-function-sources`](../vm/fymodule/restore-function-sources.md) |
| the `vmFunction` mark `{ functionId }` on each function node the program driver writes; the `vmCatch` mark `{ functionId, run }` on each catch parameter it writes, `run` the result's token | the backend ([`vm-switch-emit`](../vm/switch/vm-switch-emit.md)) | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) (`functions`; the caught errors of its own run) |
| specialized statements | [`specialize-state`](../vm/fymodule/dispatcher/specialize-state.md) | `lower-region-model`, `slot-state-loops` |
| region model (`decode-js-vm-switch.v2`) | [`lower-region-model`](../vm/fymodule/lower-region-model.md); rewritten by [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md), then [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md) | the backend ([its records](vm-switch.md#records)) |
| region result | the backend's region driver | the driver |
| island record | [`read-island`](../vm/fymodule/islands/read-island.md#3-implementation) (the owner's part: [`read-owner`](../vm/fymodule/islands/read-owner.md#3-implementation)) | [`lower`](../vm/fymodule/islands/lower.md), [`decode-islands`](../vm/fymodule/decode-islands.md), the census |
| program model (`decode-js-vm-switch.v2`), per island | [`lower`](../vm/fymodule/islands/lower.md) | the backend's program driver ([its records](vm-switch.md#records)) |
| program model, the slot program's | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md); each frame rewritten by [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md), then [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md) | the backend's program driver |
| program result's `tree` | the backend's program driver | [`decode-islands`](../vm/fymodule/decode-islands.md) |
| the program calls placed | [`decode-islands`](../vm/fymodule/decode-islands.md#3-implementation) | [`fold-temporaries`](../vm/fymodule/fold-temporaries.md), [`inline-island-programs`](../vm/fymodule/inline-island-programs.md), [`rename-island-bindings`](../vm/fymodule/rename-island-bindings.md) |
| built-in captures `[{ id, meaning }]` | [`recover-builtin-captures`](../vm/fymodule/recover-builtin-captures.md#3-implementation) | [`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md), [`split-merged-functions`](../vm/fymodule/split-merged-functions.md), [`decode-string-tables`](../vm/fymodule/decode-string-tables.md), [`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md), [`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md), [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md) |
| the machinery's captures: `extra.fymoduleMachinery` on each declared name (`isMachineryCapture`) | [`decode-islands`](../vm/fymodule/decode-islands.md#2-algorithm), [`inline-wrappers`](../vm/fymodule/inline-wrappers.md#3-implementation) | [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md), its declarations |
| the split's mark: `extra.fymoduleSplit` on each function it wrote (`isSplitFunction`) | [`split-merged-functions`](../vm/fymodule/split-merged-functions.md#3-implementation) | [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md), its parameters |
| recipe arrays proved (`proved`: `arrays`, `pushes`, `reads`) | [`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md#3-implementation) | [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md) |
| census | [`frontend-driver`](../vm/fymodule/frontend-driver.md#3-implementation) | the plugin (debug log), `scripts/fymodule-census.mjs`, tests |

## Refusals

The frontend refuses through `src/vm/decline.js` ([protocol](vm-switch.md#refusals)). A refusal
never stops the decode: it is recorded and its loop, wrapper or island kept.

- **The literal stage** records its own codes and throws nothing: it proves every alias before it
  changes the tree ([`fold-parse-int-literals`](../vm/fymodule/fold-parse-int-literals.md#refusals)).
- **Owners.** `fymodule-frontend` (the `dispatcher` module, the lowering, the slot switch, the driver,
  the island decode, the slot recovery, the slot program, the webs split, the merged-function split) and `fymodule-wrapper` (the wrapper inlining). The island reads and the island
  lowering return their refusals as records (`island-*` codes), which the island decode keeps. The backend's `vm-switch` refusals reach the loop's
  record with their own code.
- **Records.** The driver turns each loop's run, and the island decode each island's, into a record: a `fymodule-frontend` or `vm-switch`
  refusal keeps its code; any other exception becomes `unexpected-exception`. The wrapper stage
  records its own refusals; an exception that is no refusal there ends the decode.
- **The public result.** The entry returns the decoded source whatever was refused; the census's
  counts go to the debug log, and the codes are in the census (`scripts/fymodule-census.mjs` prints
  them by code). A source that does not parse throws to the caller.

## Inferred steps

The steps the sample's layers imply, oldest first where an edge orders them, each edge with the
evidence that proved it ([P8](../../decoding-method/without-encoder.md#p8)):

| Inferred step | Doc | Undoes | Reads |
|---|---|---|---|
| Number literals through `parseInt` | [`fold-parse-int-literals`](../vm/fymodule/fold-parse-int-literals.md) | the literal calls | `parseInt` of the two literals |
| Bytecode islands | [`decode-islands`](../vm/fymodule/decode-islands.md), with the [`islands`](../vm/fymodule/islands.md) module; [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md) (the exit flag) | the owners: bytecode, interpreter, frame, signals; an island's exit flag, `l[0]`, which its program writes last and the next state of its host tests | each interpreter's fetch, flag tree and handlers; the owner's start; the flag's value on the edge into the test |
| Per-block flattening of `var` states, with its first-pass flags and host-label exits | [`lower-region-model`](../vm/fymodule/lower-region-model.md), [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md), [`frontend-driver`](../vm/fymodule/frontend-driver.md) (exit labels) | the `var`-state loops, the islands' interpreters among them | the dispatcher's arithmetic |
| Inline string encodings | [`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md) | the decode loops (`^` with a fixed or a chained key, `- k`) | each statement list evaluated over the outer function's constants |
| String tables | [`decode-string-tables`](../vm/fymodule/decode-string-tables.md) | the tables, their decode loops and their getters' calls | the outer function's decodes evaluated over constants; the getters' bodies |
| String recipes | [`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md) | the joiners' calls and the entries' element reads | the entries' writes and the joiners' bodies, evaluated over constants |
| Merged functions | [`split-merged-functions`](../vm/fymodule/split-merged-functions.md) | the merging: one function per selector | the selector's tests, once the flattening is undone |
| Per-block flattening of slot states: the merged functions' and the program's own loops, and the loops it writes over a `try` body with a `var` state | [`slot-state-loops`](../vm/fymodule/slot-state-loops.md), then after the islands [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) with the state walk of [`lower-region-model`](../vm/fymodule/lower-region-model.md); the `var`-state loops by [`lower-region-model`](../vm/fymodule/lower-region-model.md) in the loop walk's first pass | the two dispatch levels, then the loops | the dispatcher's arithmetic |
| Slot temporaries | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md), [`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md), [`fold-temporaries`](../vm/fymodule/fold-temporaries.md) | the slot arrays: each slot a register, written one variable per web; the reuse of a named local: one variable per web; the three-address steps: each folded into its use | that no code reaches any slot array but by a literal index, once the islands are decoded; reaching definitions, the backend's per register, the webs split's per host variable; what the use evaluates before the read |
| Case wrappers | [`inline-wrappers`](../vm/fymodule/inline-wrappers.md) | the wrappers | the dispatcher's roles |
| Calls through the bound `call` | [`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md) | the call form `n(F, null, a…)` | the callee in place, or its one write |

| Edge | Evidence |
|---|---|
| The islands before the number literals | The islands' bytecode fills hold words written in the literal form, so the form ran over the compiled islands |
| The flattening before the wrappers | A wrapper only wraps a flattened case body, and wrapped cases cannot be specialized: a header read inside a wrapper refuses `header-captured`, so the wrappers are undone first |
| The islands before the flattening of `var` states | The islands' interpreters are themselves flattened: their handler dispatch is a flattened loop, decoded by the `var`-state lowering |
| The flattening of slot states before the islands | Most islands end in a constant write of the state of the slot-state loop around them, each value one of that loop's cases: the flattening's transfers were compiled into the bytecode. The others write none, and their case writes the state after the island |
| The `var`-state loops over a `try` body in slot-state functions made by the flattening of slot states | Each stands directly in a `try` block in a case of a slot-state loop, and its cases call the same wrapper as that loop; its first-pass flags are pooled with unrelated values, as the slot-state loops' flags are, while no flag of a `var`-state loop in a function with no slot state is: one allocator laid out these loops with the slot-state loops |
| The merging before the flattening of slot states | Each merged function's entry table holds states of the flattened loop around its body, and the selector picks that loop's first state: the flattening ran over the merged function's dispatch, so the split reads the selector's tests only after the loop is lowered |
| The islands' decode before the slot-state loops' decode | Until the islands are decoded, the slot states live in arrays their handlers index dynamically, so the loops' transfers are not all in their cases. Once decoded, no dynamic index reaches those arrays, and the transfers stand in the islands' programs as constant writes; written in place, they are read by the slot program's state walk ([`lower-slot-program`](../vm/fymodule/lower-slot-program.md)) |
| The strings before the temporaries | The string tables' decode loops share one template but not their storage: one keeps its key and its difference in `l[71]` and `l[72]`, another in named locals; the same slots also hold a loop test and the bound `call` and `bind` the bind entries read. One allocator laid out the strings' code and the program's together |
| The flattening of slot states before the temporaries | Every first-pass flag slot also holds unrelated values (`v[40]`: a flag, `4 * b`, `v[8] - 614`), so the flags existed when the allocator ran; the flattening makes them, every flag standing in a flattened loop. The state slots are never reused |
| The temporaries before the islands | The island programs read the host's slots (`l[k]`, `v[k]`) as host code: the slots existed when the islands were compiled |
| The strings before the merging | Each getter is one case of a merged function's slot-state loop, entered by its selector (`21 == d ? (Tl = bn[H], v[6] = 20)`, called `n(l[11], null, 14, 33)`): the getters were merged with the program's functions, so the split makes them and the tables' reads fold after it |
| The strings before the flattening of slot states | The decode loops' bodies are split across the states of the outer function's slot-state loop, and the recipe writes stand in the same cases: the flattening ran over the strings' code |
| The strings before the islands | The island programs hold recipe writes and read `l[7]` and `l[1]`: the recipes were compiled into the bytecode |
| The inline encodings before the strings | Each decode loop reads its encoded input from a table entry or a recipe (`__recovered_r_0_7[108] = [__recovered_r_6_42_16]`, the item holding `"ˏʪ˛ʮ…"`, then a loop over `__recovered_r_0_7[108][0]` giving `"requestMIDIAccess"`), and no table or recipe holds a loop's result: the loops' encoding ran first, and the concealment took its literal as any other |

"The strings" in these edges are the tables and the recipes together: the recipes' writes stand
with the tables' code in each. The literals split into `+` chains through temporaries, which
`fold-temporaries` folds and joins, have no edge: nothing in the sample orders their split against
the other steps; nor are the calls through the bound `call`, whose `n` is the case wrappers' own.

The slot-state flattening's `var`-state loops are undone ahead of their step, by the loop walk's
first pass, before the islands: no island handler reaches a `var` state, so all their transfers
stand in their cases, and what makes the slot-state loops wait for the islands' decode does not
hold for them.

## Reversibility by inferred step

| Inferred step | Reversal | How, or what is lost |
|---|---|---|
| Number literals | reversible where proved | [`fold-parse-int-literals`](../vm/fymodule/fold-parse-int-literals.md) |
| Case wrappers | reversible | [`inline-wrappers`](../vm/fymodule/inline-wrappers.md); a wrapper's own variables get fresh names |
| Per-block flattening, `var` states | reversible | [`lower-region-model`](../vm/fymodule/lower-region-model.md) and the backend; the flattening's added states cannot be told apart, so the backend structures them by behaviour |
| First-pass flags | reversible where proved | inline by [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md), dispatched by [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md), whose flag's writes then go as unread writes ([`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md)) |
| Calls through the bound `call` | reversible where the callee is proved | [`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md); a call reached before its callee's write throws with another message |
| Per-block flattening, slot states | reversible where the backend structures the loop | the dispatch levels by [`slot-state-loops`](../vm/fymodule/slot-state-loops.md), the loop after the islands by [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) and the backend; added states are structured by behaviour, as for `var` states |
| Bytecode islands | reversible where read whole; irreversible in part | [`decode-islands`](../vm/fymodule/decode-islands.md); the interpreter's own encoding (flag bits, handler trees) is discarded; local names, which the bytecode holds only as register numbers, are lost; an exit flag's test is decided where the edge into it carries the flag's value ([`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md)), and its writes then go as unread writes ([`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md)) |
| Merged functions | reversible where every mention is a literal-selector call or bind | [`split-merged-functions`](../vm/fymodule/split-merged-functions.md); the original functions' names are lost (each split function is named after the merged one and its selector), and so is any selector no caller passes |
| Slot temporaries | reversible where no nested function reaches the variable; irreversible in part | [`lower-slot-program`](../vm/fymodule/lower-slot-program.md), [`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md): a slot or a reused local becomes one variable per web; the source's names are lost (a slot's variable is named after its frame and register, a local's after the local), and a variable a nested function reaches keeps every value it was reused for. A three-address step stays where it is not read by the next unit, or its order is not proved ([`fold-temporaries`](../vm/fymodule/fold-temporaries.md)) |
| String tables | reversible where the decode and the reads' order are proved | [`decode-string-tables`](../vm/fymodule/decode-string-tables.md); the decode's names and the shifted encoding are discarded; the getters and tables only the dead binds mention go with them ([`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md)) |
| String recipes | reversible where the entries and the reads' order are proved | [`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md); the split into fragments is discarded; the joiners only the dead binds mention go with them, then the recipe array, its entries and their pushes ([`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md)); the array stays while anything reads it |
| Inline string encodings | reversible where the input and the order are proved | [`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md); the key form, the key and the loop's names are discarded; the string is folded into its use where that is the next unit ([`fold-temporaries`](../vm/fymodule/fold-temporaries.md)) |
| Strings behind names | reversible where the name's one write is proved to run before the read: every member key, and another read when the string is a built-in name or read once | [`fold-string-names`](../vm/fymodule/fold-string-names.md); the names' writes go once nothing reads them ([`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md)); a read the proof does not reach, and a string of the program's own read in several places, keep the name |

## Fixtures

Each fymodule doc pins its mechanism by hand-written sources in the fymodule template, decoded and run
against their originals ([tests.md](../tests.md)). Admission of the real target rests on one local
sample, which is not committed: the row below names it by its digest, the one identity an untracked
file has ([doc-conventions](../../doc-conventions.md#where-facts-live)), so the oracle cannot be
reproduced from the repository.

| Scenario | Expected result | Oracle |
|---|---|---|
| The fymodule sample, SHA-256 `7b011c7d48ea0a7ddc87a430c6b087471cd9bd5d7901a30b262f511354ff30f0` | After the decode the flattened-loop, wrapper, `parseInt`-literal and island axes read zero and no loop, wrapper, alias or island is refused; the slot program is written, not refused, and no switched loop is left; every island the loop lowering exposes is decoded, and no check of a name on the global object is left nested; every program is written in place and no binding is left in the backend's namespace that the slot program did not write (`backendBindings`, the decode's census); the merged functions axis reads zero, every merged function the split finds is split and none refused, and the slot captures the binds read are recovered; the literal slot mentions read zero; no function refuses the webs split; the `let` declarators (the island programs' temporaries left and the slot program's variables) are read, not bound; every string table the stage finds is decoded and none refused, and every getter call and literal-index read of one is folded; the recipe array is read, not refused, and every call of its joiners is folded, none kept; no literal-index read of a decoded table is left, and no string array an outer function writes is left that nothing mentions, nor an array only its element writes and dropped reads mention (`writtenOnlyArrays`); no copy the host fold takes is left, and no bare read of a function's `var`; a whole `&&`, `||` or `?:` statement is left only where the input wrote it: host code the slot program keeps as written, which `write-branch-statements` does not reach since it runs per region; no member key reads a name written once a string, no other read does where the string is a built-in name (`stringNameReads.builtin`), and the string-name fold keeps no key; no member key in brackets is a string with a dotted spelling (`bracketKeys`); the decode loops read zero, and no string built in place is refused; an unread parameter of a split function is left only where dropping it could change what runs (`unreadParameters`: `qr_2`'s first, `Gi_6`'s second); no list split from a literal is left read only by literal index (`splitLists`). The free names of the output (a Babel scope read, not in the census) are the input's but for `arguments`, which only the interpreters read; every read of the outer function's dispatcher `__recovered_r_0_5` as text is the input's text | `node scripts/fymodule-census.mjs <sample> [--out <decoded.js>]` in `decoder/decode-js`: per input and output, the flattened loops (`isDispatcherLoop`), the wrappers (`wrapperStatements`), the `parseInt` literal calls (`parseIntLiterals`), the islands and their bytecode words (`findIslands`, which reads islands only once their interpreters' flattening is undone, so the input reads none), the islands the island reads take whole and those refused by code (`readIsland`) and the compact size; the loops lowered, switched and refused by code, the wrappers inlined and refused by code, the literals folded and kept and the aliases refused by code, the islands decoded and refused by code; the checks of a name on the global object written flat or nested (an `if` testing `"<name>" in <object>`, in any statement list: its body the miss ending in the `ReferenceError` throw, or the throw after it); the `let` declarators, and the reads of a `let` that no write of it reaches (each in the function that declares it, before every write in that function's tree order, a write placed after its operands; a nested function's read is not counted, as tree order says nothing of when it runs), which read zero; the register writes folded and the add-ons rewritten; the programs written in place and kept, and their bindings renamed (`islandNames`); the merged functions (`countMergedFunctions`), and the merged functions the split found, split, kept and refused by code, the functions written and the mentions rewritten by form; the slot program written or its refusal, with its flag folds, hoisted declarations written and kept, variables marked as slots and left as temporaries, and frame functions named (`slotProgram`), and the literal slot mentions (`A[<number>]` of a name declared with an array literal); the variables split into webs, the names made and the refusals by code; the host temporaries' writes folded, copies folded and `+` joined, in each host run; the built-in captures recovered, their reads, and the slot variables' writes dropped and kept; the calls through the bound `call` made direct and kept; the string tables decoded and refused, their getter calls and literal-index reads folded and kept; the recipe arrays read and refused, their joiner calls folded and kept, their element reads folded, the temporaries removed; the strings built in place decoded and refused, and the decode loops (each innermost loop holding a `fromCharCode` call through the outer constants `String` and `"fromCharCode"` and `charCodeAt` reads through the constant `"charCodeAt"`, each read's input a string built from literals by the last write before the loop in its statement list, outside a table's decode), which read zero; the `+` of two string literals left (`literalJoins`, a string written split that no fold joined), which reads zero; the literal-index reads of a non-empty string array an outer function writes once, whole, and otherwise only reads by member (`tableReads`, read on the output since a later stage can make such a read after the tables' fold), which reads zero; such arrays that nothing mentions (`unreadTables`), which reads zero; the copies the host fold would take (`copies`, `countCopies`) and the bare reads of a function's `var` (`bareReads`), each reading zero; the whole expression statements that are a `&&`, `||` or `?:` (`packedBranches`); the member keys reading a name written once a string (`stringNameKeys`), which reads zero; the member keys written as a string that is an identifier (`bracketKeys`), which reads zero; the unread writes removed, reduced to their values, and the declarations and the split functions' parameters removed (`unread`); the member keys written as the string their name holds and kept (`names`); and the rounds after them, with their host, string-name and unread counts summed (`afterUnread`); and the reads of a function as text written as the input's text and kept (`functionSources`); the member keys written as the property (`memberNames`); and the bindings named in the backend's `__recovered_` namespace that carry none of the slot program's marks, read on the decode's tree since the printed output carries no mark (`backendBindings`), which reads zero; and the split functions' parameters nothing reads, read there too by the split's mark (`unreadParameters`). Static: the sample and its output are never run |
| The decoded sample behaves as the sample | Equal behaviour under one recorded environment | none yet |

## Doc index

**Entries, drivers and tests**

| Doc | Owns |
|---|---|
| [plugins/fymodule](../plugins/fymodule.md) | the entry: its result and log |
| [`frontend-driver`](../vm/fymodule/frontend-driver.md) | the walk, which loop goes where, the host checks, exit labels, the loop read `region`, assembly, the census |
| [tests.md](../tests.md) | the fymodule tests and the region tests |

**Modules**

| Doc | Owns |
|---|---|
| [`dispatcher`](../vm/fymodule/dispatcher.md) | the module head: what reading a dispatcher provides |
| [`dispatcher/read-dispatcher`](../vm/fymodule/dispatcher/read-dispatcher.md) | recognition, the dispatcher record, a state's decode, the constant evaluator |
| [`dispatcher/specialize-state`](../vm/fymodule/dispatcher/specialize-state.md) | a state's statements with its header placed and decided tests folded |
| [`host-names`](../vm/fymodule/host-names.md) | a function's own occurrences of a name, in the current tree |
| [`slot-arrays`](../vm/fymodule/slot-arrays.md) | when an array is only its slots; the dynamic-scope check; the predicates over the slot program's marks |
| [`islands`](../vm/fymodule/islands.md) | the module head: what reading an island provides, and its sub-docs' index |
| [`islands/find-islands`](../vm/fymodule/islands/find-islands.md) | every island, found by its interpreter's fetch |
| [`islands/read-prelude`](../vm/fymodule/islands/read-prelude.md) | what the program's helpers are, proved |
| [`islands/read-island`](../vm/fymodule/islands/read-island.md) | the whole read of one island, and what its names mean |
| [`islands/read-frame`](../vm/fymodule/islands/read-frame.md) | which owner name plays which part of the machine |
| [`islands/read-dispatch`](../vm/fymodule/islands/read-dispatch.md) | the flag names, the operand names, each flag word's handler |
| [`islands/evaluate-handlers`](../vm/fymodule/islands/evaluate-handlers.md) | each handler run symbolically into its ordered effects |
| [`islands/fold-strings`](../vm/fymodule/islands/fold-strings.md) | an island's blobs, its string sites written as the strings they give |
| [`islands/read-owner`](../vm/fymodule/islands/read-owner.md) | the owner read by what it runs: the root's start, the reset names, that replacing it loses nothing |
| [`islands/read-flow`](../vm/fymodule/islands/read-flow.md) | the island's functions, the flow between instructions, what each name holds at each PC |
| [`islands/lower`](../vm/fymodule/islands/lower.md) | a read island written as a program model |
| [`islands/try-protocol`](../vm/fymodule/islands/try-protocol.md) | an island's `try … catch`, lowered onto the model's `catch-setup` |

**Transforms**

| Doc | Owns |
|---|---|
| [`fold-parse-int-literals`](../vm/fymodule/fold-parse-int-literals.md) | the `parseInt` alias proved, each literal call through it written as its number |
| [`inline-wrappers`](../vm/fymodule/inline-wrappers.md) | the bound call, when a body behaves the same in place, renaming |
| [`lower-region-model`](../vm/fymodule/lower-region-model.md) | the pending-state walk, the transfers, the entry dispatch, exit labels; the region model |
| [`fold-decided-tests`](../vm/fymodule/fold-decided-tests.md) | a variable's value along the edges (shared with `fold-loop-flags`), the outer variable's rule, the tests decided per edge |
| [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md) | the flag's value along the edges, the fold, when its writes go |
| [`write-branch-statements`](../vm/fymodule/write-branch-statements.md) | the branch operators written as statements, the negated test, why after the backend |
| [`slot-state-loops`](../vm/fymodule/slot-state-loops.md) | the mask, the values under it, shared bodies |
| [`decode-islands`](../vm/fymodule/decode-islands.md) | each island read, lowered and written by the backend; the owner's call replaced |
| [`fold-temporaries`](../vm/fymodule/fold-temporaries.md) | which temporaries fold into their use, the units and the reads that count, the registers' and the host's order proofs, the registers' add-ons, the literal join, the host's two runs |
| [`inline-island-programs`](../vm/fymodule/inline-island-programs.md) | when a program runs the same in place of its call, the split host statement |
| [`rename-island-bindings`](../vm/fymodule/rename-island-bindings.md) | which bindings leave the backend's namespace, selected by program; their names |
| [`lower-slot-program`](../vm/fymodule/lower-slot-program.md) | the slot program's root, frames, registers and captures; a frame's head; statements to control, the try protocol, catch parameters; the switched loops by the walk, adoption, the state check; expressions to operations, the operand order, updates; writing it in place |
| [`split-temporary-webs`](../vm/fymodule/split-temporary-webs.md) | the candidates, the flow graph (a switched loop one node), the webs, their names and declarations |
| [`recover-builtin-captures`](../vm/fymodule/recover-builtin-captures.md) | a capture of a built-in in a slot variable, the reads it determines, when its write goes |
| [`fold-bound-calls`](../vm/fymodule/fold-bound-calls.md) | the bound `call`, when a direct call gives the callee the same `this`, the held functions |
| [`split-merged-functions`](../vm/fymodule/split-merged-functions.md) | the merged function's selector, the mentions it rewrites, the specialization per selector; the call forms |
| [`decode-string-tables`](../vm/fymodule/decode-string-tables.md) | the evaluator, the runs, a result and its decode, the dead proof, the reads' order proof, the getters |
| [`decode-string-recipes`](../vm/fymodule/decode-string-recipes.md) | a recipe array and its entries, the always-before relation, the chains, the joiners, the entry reads |
| [`decode-inline-strings`](../vm/fymodule/decode-inline-strings.md) | the statement lists, the constants known in each, the encodings decoded in place, the overlaps |
| [`fold-string-names`](../vm/fymodule/fold-string-names.md) | when a name holds its string at a read, which reads fold (keys, built-in names, a name read once), the built-in list, the copies, why again after the unread writes |
| [`remove-unread-writes`](../vm/fymodule/remove-unread-writes.md) | the candidates, quiet values (a bind through the captured `call` and `bind` among them), the writes, declarations and split functions' parameters removed, the rounds and what waits |
| [`restore-function-sources`](../vm/fymodule/restore-function-sources.md) | the input text of each function, the reads of a function as text, when one holds the recorded text, the boundary at a replaced `Function.prototype.toString` |

The backend's docs are in the [backend map's index](vm-switch.md#doc-index).
