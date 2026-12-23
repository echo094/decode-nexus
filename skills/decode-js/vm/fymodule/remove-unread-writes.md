# Remove the unread writes

Pipeline stage: `remove-unread-writes` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

After the string stages and the second host fold, the program still stores into variables no code
reads: the allocator's resets (`x = void 0;`), copies nothing reads (`x = y;`, the copies
[`fold-temporaries`](fold-temporaries.md) folded among them), bare reads that do nothing (`x;`,
which keep a reset alive), and the binds through which the program once bound each of its
functions into one slot it never reads. The slot program's backend drops each store into that
unread register and keeps its value, so a bind stands as a discarded statement,
`n(bound_Function_prototype_call, null, Function_prototype_bind, G, null);`. The binds are the
only mention of the string tables' getters, and the getters the only readers of some tables, so
those tables stay in the output although nothing uses them.

The string recipes leave the same kind of store: once their joiners go, nothing reads the recipe
array (`__recovered_r_0_7`), but its element writes (`__recovered_r_0_7[220] = __recovered_r_0_53`)
and its entries' fresh arrays and pushes (`__recovered_r_0_53 = []; __recovered_r_0_53.push(301, "t");`) stay, each a mention of the array or the entry.

This stage removes, in place, each bare read of a function's host variable, then each discarded
statement that runs nothing, each write of a variable no code reads, then each declaration no
code mentions, and repeats until nothing applies. For the recipe arrays
[`decode-string-recipes`](decode-string-recipes.md) proved, an element write counts as a write of
the array, a proved push as a write of its entry's array, and an element read a recipe fold read
as a proved entry runs nothing: its copies' stores go whole, and then the array has no reader. A write whose value could run code keeps the
value; a write whose value is used (`(X_23 = Ui)[18] = 0`) becomes that value
(`Ui[18] = 0`). So the binds go, then the functions only they mentioned, then what only those
functions read. Passthrough would leave every such store and declaration in place.

A merged function has every parameter any of the functions merged into it had, and
[`split-merged-functions`](split-merged-functions.md) leaves each copy that list: `b_1(ta, oa, va)`
passes three values `b_1` never reads. Some are unread at the split, others only once this stage
has removed what read them, and an argument dropped can be the last read of its caller's own
parameter. So this stage drops them, in its rounds, from the functions the split wrote and only
those: another function's unread parameter is the program's.

It works on the whole program's tree after [`fold-temporaries`](fold-temporaries.md)' second host
run, and again in each round the driver runs after it with a host run before it
([`frontend-driver`](frontend-driver.md)); it refuses nothing: a write or
declaration it cannot prove harmless stays as written.

## 2. Algorithm

First, the **bare reads** go: each expression statement of a statement list that is only the name
of a host variable of a function (a `var`, or a `let` the slot program's backend wrote, a slot's
or a temporary's: `isFunctionVariable`, [`slot-arrays`](slot-arrays.md#3-implementation);
never of the program), in a function holding no `with` and no direct `eval`. Reading a declared
`var` runs nothing and throws nothing (a `var` has no temporal dead zone, and the backend's `let`s
are declared before any code of their function runs), and the statement's value is discarded, so removing it changes nothing the program
observes. The allocator's result holders leave them: `F_30 = void 0; … F_30;`, the read the only
one of `F_30`, which once removed leaves the reset unread for step 2.

Then each **round** reads the tree afresh (a scope crawl). It first removes the **discarded
statements**: each expression statement of a statement list, inside a function whose outermost
function holds no `with` and no direct `eval`, whose expression is quiet (below). Its value is
discarded and evaluating it runs nothing, so removing it changes nothing the program observes. The
backend leaves them where it dropped a store into a register nothing reads and kept the value: the
binds into the unread slot. Then the round visits every binding of every function scope and of the
program scope:

1. **Candidates.** A binding is a candidate when it is a host variable or a function declaration of a
   function (never of the program, whose names any script can read as globals), every mention is
   a write, its function holds no `with` and no direct `eval` (which could read it by name), and
   every write is a plain `=` to the bare name. A compound write (`t += 1`, `b |= x`) reads the old
   value although Babel counts it as no reference, so a binding with one keeps every write. Its
   **writes** are its `=` writes and, of the mentions Babel counts as references, only:
   - an **element write** `R[N] = V`, `N` a number literal, of a recipe array `R` the recipes
     stage proved (`proved.arrays`): `R` holds an array its outer function made, so the store runs
     nothing ([step 2 there](decode-string-recipes.md#2-algorithm));
   - a **proved push** `t[P](…)` (`proved.pushes`) whose arguments are quiet and whose value is
     discarded: the recipes stage evaluated it changing nothing but `t`'s array (step 5 there).
     In `(t = [])[P](…)` the push stands for `t`'s write.

   Any other reference makes the binding no candidate.
2. **Each write.** A proved push goes whole. A write whose value is **discarded** (a whole expression statement, a `for`
   init or update, a sequence item but the last, the last item of a discarded sequence, the right
   side of a discarded logical) and **quiet** goes whole: a statement is removed, a sequence item
   dropped (a sequence left with one item becomes that item), a logical's right side dropped (the
   logical becomes its left side, evaluated and tested as before). Any other write becomes its
   value, `x = V` written `V`: the value's evaluation and its result stay where they were.
3. **Each declaration.** When no write of the candidate is left, its declaration goes if
   declaring it runs nothing (a function declaration, or a declarator with no initializer or a
   quiet one) or it captures a built-in for machinery already decoded (`isMachineryCapture`, below), in a declaration standing in a statement list (a `for` head's stays). A declarator
   with siblings is removed alone.
4. **Repeat** while a round changed anything. Removing a bind (a discarded statement or a write)
   removes the last mention of the function it bound; the next round's crawl sees the function unread, and so on.
5. **Parameters.** When a round changes nothing, each parameter of a split function (its mark,
   `isSplitFunction`) that nothing reads or writes goes, from the last to the first, with the
   argument at its place in every mention. The mentions are those of the name holding the function
   and, for a function expression, of its own name inside it: a copy that calls itself is written
   with that one. Each must be a direct call or a bind ([`CallForms`](split-merged-functions.md#3-implementation)),
   with no spread at or before the place, and allow it:
   - the argument is **quiet**: `Gi_6("fydur", window, …)` keeps its second parameter, since
     reading a missing global throws;
   - a direct call that passes none allows it;
   - a bind that passes none leaves the parameter to the bound function's callers, who pass by
     position: it goes only when it ends the list. `qr_2` is bound with no argument and reads its
     second parameter, so its first stays.

   The split proved that the code reads neither `arguments` nor its own list. A drop starts the
   rounds again.
6. **Join.** A write reduced to its value can leave two string literals joined by `+`, which the
   host runs, before this stage, never saw: `(a = "as") + (b = "yn")` becomes `"as" + "yn"`. The
   stage ends with the host runs' own join ([`fold-temporaries`](fold-temporaries.md) step 7), so
   the program ends with no `+` of two string literals.

**Quiet** means evaluating the value runs no code and throws nothing:

- the values [`fold-temporaries`](fold-temporaries.md)' add-ons take as inert (`inert`): a
  literal (a template only without `${…}`, whose conversion could run code), `void` of one, a
  function expression, and a name whose binding is initialized wherever it is read. A `var`,
  parameter or function name always is. A `let` or `const` (a class declaration is a `let`) is
  only where the read stands after its declaration's statement in the same statement list, in the
  same function, outside a `switch` case (a jump can enter a case past the declaration); a read
  before its declaration throws a `ReferenceError`. A catch parameter always is. An import never
  is. A free name never is: a missing global throws, and a global can be a getter;
- `!` of a literal, and a host variable (`isFunctionVariable`), initialized wherever it is read;
- an array literal of quiet elements;
- an element read `R[N]` the recipes stage recorded (`proved.reads`, [step 10
  there](decode-string-recipes.md#2-algorithm)): `R` is an array its outer function made and `N`
  an element written before the read, an own data element, so reading it runs nothing;
- a bind through the captured `call` and `bind`, `n(X, t, B, F, u, …)`, which
  [`CallForms`](split-merged-functions.md#3-implementation) reads as `F.bind(…)`, when `F` holds
  a function the program makes (a declaration or a function expression written once) and every
  other operand is inert. `Function.prototype.bind` reads `F`'s own `length` and `name`, which such
  a function has as data, and runs none of `F`.

**Machinery captures.** A built-in the obfuscation captured for its own machinery was not in the
source, so its declaration goes unread, although making it could throw where the built-in is
missing ([F9](../../../decoding-method/rules.md#f9)). The stage that decodes the machinery marks
each: [`decode-islands`](decode-islands.md) the built-ins the prelude of a decoded island's outer
function captures, themselves or bound, and [`inline-wrappers`](inline-wrappers.md) the bound `call`
of an inlined wrapper with the `call` it binds. One the program still reads stays, and what only a
dropped one read goes in the next round: `Li = Y(en)`, then `en = w.prototype.getInt8`, then
`w = DataView`.

The stage keeps behaviour: a store into a variable no read sees, in a function nothing can read
by name, changes nothing the program observes; what evaluating the store's value did, it still
does, unless that value is quiet. A declaration with nothing left mentioning it binds a name
nothing uses.

**Waiting.** Each change can stale the paths of nearby writes: collapsing a logical into its left
side or a sequence into its item replaces a node a later write's path still holds. So a round
records each changed node, each node now standing in a changed place, and the nodes around them;
a write or declaration at, inside or around one waits for the next round.

Worked example, synthetic (the bind test in `unread-writes.test.js`), in the fymodule template:

```js
var T = ["alpha", "beta"];
function G(i) {
  return T[i];
}
l[73] = n(l[72], null, l[71], G, null);   // register 73 read nowhere
RESULT = ["kept"];
```

After [`lower-slot-program`](lower-slot-program.md) and
[`recover-builtin-captures`](recover-builtin-captures.md), register 73 has no variable: the
backend dropped its unread store and kept the value as a statement,
`n(bound_Function_prototype_call, null, Function_prototype_bind, G, null);`. Round 1 removes that
statement (quiet: `G` is a declared function, the other operands bound names and `null`). Round
2's crawl sees `G` unmentioned and removes its declaration; round 3 sees `T` unmentioned and
removes it, its initializer an array of literals. The program's captured built-ins stay: their initializers read properties, which could run a
getter. The output keeps `RESULT = ["kept"];` and the captures; the census reads
`{ writes: 1, values: 0, declarations: 3, parameters: 0 }`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `removeUnreadWrites(ast, captures, proved)` | Removes, in place, the bare reads, then the writes and declarations of section 2, round after round, then joins the literals (step 6). `captures` are [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)' records, naming the captured `call` and `bind`; `proved` is [`decodeStringRecipes`](decode-string-recipes.md#3-implementation)' (none when omitted). Returns `{ writes, values, declarations, parameters }`: the writes removed whole (the discarded statements among them, each a store the backend reduced to its value), the writes reduced to their values, the declarations and the parameters removed. | `decode.js` |
| `dropUnreadParameters(program, forms, proved)` (`unread-parameters.js`) | Step 5 once, on scopes equal to the tree's; returns how many parameters went. | `unread-writes.js` |
| `countUnreadParameters(program)` (`unread-parameters.js`) | The unread parameters of split functions left, scopes read afresh. | `decode.js` (the census's `unreadParameters`) |
| `markMachineryCapture(declarator)`, `isMachineryCapture(id)` (`machinery-captures.js`) | The mark (`extra.fymoduleMachinery`) on a declarator's name, set and read. | `islands/decode-islands.js`, `wrappers.js`; `unread-writes.js` |
| `quiet(path, forms, proved)` (`quiet-values.js`) | Whether evaluating the value at `path` is quiet (section 2). | `unread-writes.js`, `unread-parameters.js` |
| `bareReads(program)` | The bare reads under the program path, read afresh (a scope crawl): the statements section 2 removes first. | `unread-writes.js`; `scripts/fymodule-census.mjs` (the `bareReads` axis) |
| `joinPass(root)` (`fold-temporaries.js`) | Step 6: the host runs' join over the program; owned by [`fold-temporaries`](fold-temporaries.md#3-implementation) | `unread-writes.js` |
| `inert(path)` (`islands/fold-addons.js`) | Whether evaluating the expression at `path` runs nothing (section 2's first bullet); owned by [`fold-temporaries`](fold-temporaries.md#3-implementation), shared here | `quiet-values.js`, the add-ons |

Components (`unread-writes.js`):

| Component | Role |
|---|---|
| `Round#removeQuietStatements`, `outermostFunction` | Each round's discarded statements, the outermost function's `dynamicScope` read once per round |
| `functionBindings` | Each round's bindings: a crawl of the program scope, then every function scope |
| `writesOf`, `pushOn` | Step 1's writes: the `=` writes, the proved arrays' element writes and the proved pushes, or null when a mention is none |
| `candidate` | Step 1; `dynamicScope` ([`host-names`](host-names.md)) read once per function per round |
| `discarded`, `removeQuiet` | Step 2's discarded positions and the whole removal; `removeQuiet` returns the node standing in its parent's place |
| `quiet`, `boundQuietly` (`quiet-values.js`) | Quiet values, `proved.reads` among them; the bound function through `heldFunction` ([`fold-bound-calls`](fold-bound-calls.md#3-implementation)), the bind's form through `CallForms#formOf` |
| `splitFunctions`, `mentionForms`, `lets` (`unread-parameters.js`) | Step 5: the marked functions with an unread parameter, every mention's form, and whether one lets a parameter go |
| `Changes` | Waiting: `add` records a changed node and its ancestors, `stand` the node standing in its place, `clear` whether a path is at, inside or around none |
| `Round` | `run`: the discarded statements, then steps 1 to 3 over one crawl (`removeWrite`, `removeDeclaration`); returns what it removed and whether another round may remove more |

A candidate with a write that waits keeps its declaration for that round. Every round crawls the
program afresh, so the scope state each round reads equals a fresh parse's
([F3](../../../decoding-method/rules.md#f3)). The loop ends: each round that changes something
removes a statement, a write, a declaration or a parameter, or reduces a write to its value, and none is ever
added.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `n(bound_Function_prototype_call, null, Function_prototype_bind, G, null);`, the binds into a slot nothing reads | the program; the store dropped and the value kept by [`lower-slot-program`](lower-slot-program.md)'s backend, the captures by [`recover-builtin-captures`](recover-builtin-captures.md), the bound function named by [`split-merged-functions`](split-merged-functions.md) | removed; then each function only a bind mentioned, then what only it read: the string tables' getters and their tables ([`decode-string-tables`](decode-string-tables.md)), the recipes' joiners ([`decode-string-recipes`](decode-string-recipes.md)) |
| `__recovered_r_0_7 = []; __recovered_r_0_53 = []; __recovered_r_0_53.push(301, "t"); __recovered_r_0_7[220] = __recovered_r_0_53; __recovered_r_0_7[365] = ["Re"];`, the recipe array and its entries | the program; the array and its pushes proved by [`decode-string-recipes`](decode-string-recipes.md), its joiners left for this stage | removed once nothing else mentions them: the element writes, then the fresh arrays' writes and pushes, then the declarations |
| `T = __recovered_r_0_7[32]; i_6 = T;` after the folds of `T[0]`, `T[1]`, `T[2]`, `i_6` written elsewhere too (`yl`) | the program; the copy kept by [`decode-string-recipes`](decode-string-recipes.md) step 11, folded to `i_6 = __recovered_r_0_7[32]` by the host run after the strings, the read recorded in `proved.reads` | the store goes whole once nothing reads `i_6`, its value quiet; then the array goes |
| `F_30;`, a bare read of a host `var` | the program's allocator, its result holders | removed first |
| `x = void 0;`, `x = y;`, a host `var` nothing reads | the program's allocator, written as variables by [`lower-slot-program`](lower-slot-program.md) and webs by [`split-temporary-webs`](split-temporary-webs.md); left by [`fold-temporaries`](fold-temporaries.md) | removed |
| `(X_23 = Ui)[18] = 0`, `x = 0 & (y = z >> 1)`, an unread write used as a value | the program's allocator | the value |
| `var Ji = Object`, `var o = Y(Al)`, `var r = Rl.bind(Rl)`, unread captures marked as machinery's | the prelude, for the island interpreters and the wrappers | removed, with what only they read |
| An unread declarator with no mark whose initializer reads a global or calls | the program | kept |
| `b_29 |= …`, a compound write | the program | kept |
| A `let` the island programs declare | the backend, for [`decode-islands`](decode-islands.md) | not a candidate; its reads are quiet after its declaration |

## 5. Known Gaps

- A `let` or `const` nothing reads keeps its writes and declaration; so does a variable of the
  program scope, a function declared in a block, and every variable of a function holding `with`
  or a direct `eval`.
- An unread declarator whose initializer runs code, no machinery capture, stays whole, although its value could stand as
  a statement: a declaration list cannot be split there without reordering what it evaluates.
- A `let` read in a `for` head's declaration, or anywhere but after its statement in the same
  list, is not quiet, although it may be initialized.
- A proved array's element write is taken to run nothing, as the recipes stage takes it: an index
  setter on `Array.prototype` is not told apart
  ([its Known Gaps](decode-string-recipes.md#5-known-gaps)).
- The bind is taken as quiet for any function the program makes; a program that redefines that
  function's `length` or `name` as an accessor before the bind is not told apart.

- A split function's parameter read only to pass it to that same parameter in its own recursion
  counts as read.
- Where reading a captured global throws (an accessor on `Object`), the original stops at the
  machinery's capture (`var Ji = Object`) and the decode, which no longer makes it, runs on until
  the program's own first read of that global
  ([F9](../../../decoding-method/rules.md#f9) takes this on purpose).

## 6. Source

[unread-writes.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/unread-writes.js),
[unread-parameters.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/unread-parameters.js) and
[quiet-values.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/quiet-values.js), with `inert` from
[islands/fold-addons.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/fold-addons.js). Called
by `decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after the
second host run of `foldHostTemporaries`: the string stages leave the getters' and joiners' last
mentions and the second fold leaves the copies nothing reads. `settleAfterUnread` there calls it
again after each host run that changed something
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[unread-writes.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-writes.test.js) decodes
hand-written sources, some in the fymodule template, with `decodeFymodule` and runs each against its
original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A bind into a slot nothing reads, a discarded statement after the slot program | The bind, the bound function and its table gone | "a function bound only into a slot no code reads goes, with what only it read" |
| A slot's and a temporary's backend `let`, and another `let`, each written and never read (the stage alone) | the backend's two gone with their declarations, the other kept | "the backend's lets no code reads go as a var does, another let stays" |
| An unread write whose value can run a getter | The value kept as a statement | "an unread write whose value can run code keeps the value" |
| An unread write used as a value | The value in its place | "an unread write used as a value is that value" |
| Two unread writes used as values joined by `+` | One literal (step 6) | "string literals the reduced writes leave joined by + are one literal" |
| A direct `eval` in the function | Every write kept | "a function holding a direct eval keeps its unread writes" |
| A variable of the program scope | Kept | "a variable of the program scope keeps its unread writes" |
| A compound write | Every write kept | "a variable written by a compound assignment keeps its writes" |
| A logical whose quiet right side goes before the write in its left | The left's write waits a round, then becomes its value | "a write in a logical whose quiet right side went first waits for the next round" |
| A `let` read before its declaration | The read kept, the `ReferenceError` still caught | "an unread write of a lexical name read before its declaration keeps the read" |
| A catch parameter | The write gone | "an unread write of a catch clause's parameter goes" |
| A `let` read after its declaration | The write gone | "an unread write of a lexical name read after its declaration goes" |
| A proved recipe array whose joiner calls all fold; one whose call stays | The joiner, the array, its element writes and its entries' arrays and pushes (both forms) gone; all kept with the call | "a recipe array nothing reads goes with its entries" |
| A recipe entry read into a temporary that a name written twice copies, its element folded; the same read by a parameter index | The read, the array, its joiner and entries gone; with the index a parameter (no fold decides the read) the array stays | "a recipe array whose decided entry read alone is left goes with it" |
| A bare read after a compound statement keeps a reset alive | The read and the reset gone | "a bare read of a var goes, and the holder it read with it" |
| A chain through an unread name, reduced to a copy | `return [c * 2, c * 3, c];`, no `a` or `b`, one round after this stage folding one copy | "a copy the unread writes leave folds in the rounds after them" |
| A split function's middle and last parameters only a sibling reads; arguments a variable, a literal, `!0` or absent | Gone with their arguments | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "a parameter only a sibling reads goes, a middle and a last one, with its arguments" |
| A parameter read only as the argument of a dropped one | Gone in the next round | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "a parameter read only to pass a dropped one goes after it" |
| An argument that is a call, or a missing global's read | The parameter kept, the effects and the `ReferenceError` with it | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "an argument that could run code or throw keeps its parameter" |
| A spread argument | Every parameter at or after it kept | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "a parameter at or after a spread stays, one before it goes" |
| A bound function, its bind passing the argument or not | Only a parameter the bind passes, or one ending the list, gone | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "a bound function loses only the parameters after its last read one, or those the bind fixes" |
| A function expression calling itself, a backend `let` passed in a nested function (the stages alone) | Every call in step with the list | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "a function expression calling itself keeps its calls and list in step" |
| A function no split wrote | Its unread parameter kept | [unread-parameters.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/unread-parameters.test.js), "the program's own function keeps its unread parameter" |
| A decoded island's prelude, some helpers never used | Every helper gone, and what only they read | [machinery-captures.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/machinery-captures.test.js), "a decoded island's helpers go, the never used ones and what only they read with them" |
| A prelude helper the program reads; an unread capture made after program code | Both kept | [machinery-captures.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/machinery-captures.test.js), "a helper the program reads, and a capture made after program code, stay" |
| An island refused | Its helpers kept | [machinery-captures.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/machinery-captures.test.js), "the helpers of an island left as it is stay" |
| A wrapper's bound `call`, its wrapper inlined; the same bind with no wrapper | Gone with the `call` it binds; kept | [machinery-captures.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/machinery-captures.test.js), "the wrappers' bound call goes once they are inlined, with the call it binds" |
| The real program | The tables' getters, the tables, the recipe array and the binds gone; `unreadTables`, `writtenOnlyArrays`, `literalJoins` and `bareReads` read zero; `unreadParameters` counts only the two parameters step 5 names | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
