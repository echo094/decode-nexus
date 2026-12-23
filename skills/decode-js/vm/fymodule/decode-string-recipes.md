# Decode the string recipes

Pipeline stage: `decode-string-recipes` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch: after [`decode-string-tables`](decode-string-tables.md), whose evaluator, constants
and order proof it shares, and before [`decode-inline-strings`](decode-inline-strings.md), which
decodes the strings some of its folds give.

## 1. Target

Besides its tables, the fymodule program builds strings from **recipes**: entries of one array
(`__recovered_r_0_7`, the **recipe array**), each a list of fragments and indices of other entries,
written where the program needs them (`__recovered_r_39_88_14 = [];
__recovered_r_39_88_14[__recovered_r_0_15](90, "gl"); __recovered_r_0_7[285] = __recovered_r_39_88_14`,
`__recovered_r_0_15` holding `"push"`). A
**joiner** function joins an entry: a fragment as it is, an index as the join of that entry
(`qr_15(i)`, `Gi_17(entry)`; ten of them, each joining a whole entry or its first one or two items).
Its argument reaches it through host temporaries (`__recovered_r_39_83_46 = __recovered_r_0_7[285];
__recovered_r_39_85_33 = __recovered_r_0_7[__recovered_r_39_83_46[0]];`, then
`Gi_17(__recovered_r_39_85_33) + __recovered_r_39_83_46[1]`, the program's
`n(Gi_17, null, __recovered_r_39_85_33)` made direct by [`fold-bound-calls`](fold-bound-calls.md)). This
stage writes each joiner call whose arguments and entries it proves as the string it returns, and
each read of an entry's element that gives a fragment as that fragment:
`C_13 = Gi_17(__recovered_r_39_85_33) + __recovered_r_39_83_46[1]` becomes `C_13 = "web" + "gl"`.
The temporaries the folded code read go. The second host run of
[`fold-temporaries`](fold-temporaries.md) then joins the literals and folds the string temporaries
left into their uses: `__recovered_r_0_56[__recovered_r_0_46]("webgl")`.

Nothing runs. The stage evaluates expressions and the joiners' bodies with the
[evaluator](decode-string-tables.md#the-evaluator) over constants and the entries it proved written
before the read; a call or read it cannot prove stays. It assumes what the tables' decode assumes,
and that `slice` is a method of strings and of no number ([Known Gaps](#5-known-gaps)).

Not here: the decode loops in place (`^` and `- k` over a literal's characters), which decode
strings the tables and recipes hold (`__recovered_r_0_7[108] = [__recovered_r_6_42_16]`, the item holding `"ˏʪ˛ʮ…"`, then a loop over
`__recovered_r_0_7[108][0]`), in
[`decode-inline-strings`](decode-inline-strings.md), after this one; and the removal of the recipe
array and the joiners, which still read it here. The stage hands on what it proved of each array it
read (`proved`, [Implementation](#3-implementation)), and
[`remove-unread-writes`](remove-unread-writes.md) removes the joiners once nothing reaches them,
then the element reads a fold read as a proved entry once nothing reads their value, then the
array, its element writes, and its entries' fresh arrays and pushes.

## 2. Algorithm

The stage works on each outer function with no `with` and no direct `eval` call, as the tables'
stage does, and on each of its recipe arrays in turn.

1. **Recipe arrays.** A host variable of the outer function (a `var`, or a `let` the slot program's backend wrote, a slot's or a temporary's: `isFunctionVariable`, [`slot-arrays`](slot-arrays.md#3-implementation)) written whole once, `[]`, every other mention
   either an **element write** `R[N] = e` (`N` a number literal) or a member read (not written,
   updated, deleted, called or a `for` head), with at least one element write.
2. **The quiet prefix.** The tables' [order proof](decode-string-tables.md#2-algorithm) (step 7),
   with `R` hot and one more inert mention: an element write of `R` by a literal index runs nothing
   (`R` is an array the outer function made). The **prefix** is the outer function's statements
   before the first that is not quiet: before it, no code that can read `R` runs. `R`'s whole write
   must lie in the prefix, else the array is **refused**.
3. **Constants.** The tables' constants (step 1 there). One is known at a node of the outer
   function from the statement after its write, and at a node of another function when the
   prefix writes it: code that reads `R`, or calls a joiner, is hot and runs after the prefix.
4. **Always before.** A write (a declarator, an assignment, or a push call) always runs before a
   node of the same function when, at the node holding both, the child holding the write runs
   before the child holding the node whenever that one runs, and runs the write whole:
   - an earlier item of one list (a block's statements, a sequence's items, a `var`'s
     declarators, a call's arguments; a `switch`'s cases are no such list);
   - a logical's left side, a conditional's or an `if`'s test, a `while`'s test before its body,
     a `for`'s init (and its test before its body and update);
   - an operand another expression evaluates whole before it reaches the node
     (`evaluatedBefore`).

   The child holding the write runs it whole when it is a statement that always runs it (a `var`
   declarator, an expression it always evaluates) or an expression that always evaluates it. On the
   sample the write is a statement before the node's (`T_2 = __recovered_r_0_7[293]; En_2 = T_2[0];`);
   the write and the node in one sequence inside a conditional's arm
   (`c ? (v = R[293], …, Ht_9(w)) : …`, synthetic) qualify too.
5. **Entries.** An element write's value is an array literal, or a name `t` written `[]` once and
   pushed onto (`t[P](…)`, `(t = [])[P](…)`, `P` a constant `"push"`): its whole write, its pushes
   in source order each always before the next and the last always before the element write, and
   no other mention of `t`. The items are literals, constants, or names followed as in step 8 with
   no entry yet known (an item's chain may not read `R`). The evaluator builds the array; it is an
   entry value when every item is a string or a number. An index's entry is **known** when every
   element write of it gives one value; a write the stage cannot read leaves its index unknown.
6. **Confinement.** An entry's array must not change after its write. Each read `R[x]` must give
   the entry only to member reads: directly, through the names it is written to (every mention of
   such a name, whatever else the name holds, and an assignment's own value where it is used), or
   as an argument of a joiner candidate (step 9) whose parameter is followed the same way. A read
   `R[N]` that does not sets entry `N` aside (unknown); any other read that does not refuses the
   array.
7. **Proved entries.** At a node, the entries **proved** are the known ones written in the prefix
   (by a statement before it, after the whole write) and those written always before one of the
   node's **places**: the node itself, in its own function, and, while the function holding a
   place is a function expression or an arrow, that expression, in the function around it, out to
   the outer function. A function expression's body runs only once the expression has run, so a
   write always before it runs before any read inside (`__recovered_r_0_7[53] = __recovered_r_45_8, new Promise(function (a)
   { … __recovered_r_0_7[53] … })`); a function declaration is made before its function's code runs and proves
   nothing. The node reads `R` as a **view**: an array holding the proved entries, the other
   indices holes; reading a hole, or its length, refuses.
8. **Chains.** An expression's value at a node: each name it reads is `R` (its view), a constant
   known there, or a variable written once (a declarator or `name = …`, not a parameter) whose
   write always runs before the read, its value that write's value's chain. The evaluator then
   evaluates the expression; a value that is an array must be a proved entry (a fresh local array
   may have been pushed onto since). The expression's **chain writes** are the names it writes, when
   each is a `name = e` that always runs, on a member's object or key or an operator's operand, and
   whose `e` writes nothing (`(i = R[320])[0]` writes `i`, synthetic); none when the evaluation wrote no
   name. An expression writing a name any other way (`+=`, `++`, in a logical's right side or an
   arm) has none and is **unkept**. A name followed is a temporary of the chain, and so is each
   name its value's chain writes.
9. **Joiners.** A **candidate** is a function the evaluator may run (identifier parameters, neither
   async nor a generator, holding no function, reading neither `this` nor `arguments`), held by a
   name of the outer function written once, hot (it can read `R`), named, when it has its own name,
   as its holder, and whose every name is its own or the outer function's. Each direct call
   `J(a…)` of a candidate (`CallForms.formOf`; a call through the bound `call` is one by now,
   [`fold-bound-calls`](fold-bound-calls.md)) is evaluated: its arguments by their chains (step 8),
   then `J`'s body in a fresh frame, the names it reads given by the candidates (as functions the
   evaluator may call), `R` as its view at the call and the constants known at the call. A call
   returning a string **folds**, unless an argument is unkept (step 8); the chain writes of its
   arguments stay, in the order they ran, before the string
   (`qr((o = R[1])[0]) + o.length` becomes `(o = R[1], "al") + o.length`), and go in
   step 11 once nothing reads their names. A candidate with a folded call is a **joiner**; its
   calls that do not fold are **kept**. Joiners are recognized by what their bodies return, never by
   their shape: `x[K]` with `K = "slice"` tells a fragment from an index in the program's, and a
   joiner testing `x === +x` folds the same.
10. **Element reads.** A computed member read (not written, called, updated or deleted) outside the
    joiners whose chain reads `R`, is not unkept and gives a string folds to that string: `__recovered_r_6_76[2]`
    with `__recovered_r_6_76 = __recovered_r_0_7[86]` (`"="`), `__recovered_r_0_7[318][0]` (`";"`). Its chain writes stay, in the order they ran, before the
    string: `u[(e = R[121])[0]]` becomes `u[(e = R[121], "g")]` (synthetic: on the sample the slot
    program writes `e` as a statement of its own), and the write goes in step 11 once nothing
    reads `e`. A read giving a number (an index) stays; its use folds where it is a
    joiner's argument. Each fold, a call's (step 9) or a read's, records the element reads
    `R[N]` (`N` a number literal) its chains read where the view holds entry `N`: there `R` is the
    array its outer function made and `N` an element written before, so the read runs nothing. A
    chain can stay behind its fold: on the sample, `T = R[32]; i_6 = T; e_7 = T[0];` folds `T[0]`
    to `"sym"` but keeps `T`, which `i_6` copies, a name the program writes elsewhere too
    (`return i_6 = yl(c)`), so step 11 does not take it.
11. **Write.** Calls and reads are all decided on the tree as found, then written; a fold inside
    another goes with it. Then the **temporaries** of the folded chains, round after round: each
    that nothing reads any more and whose one write is a unit, its value going nowhere (a
    declarator, a statement's expression, a statement's sequence item, or an item but the last of
    any other sequence: on a logical's right side, in a conditional's arm, in a `return`), goes.
    A unit whose value has no chain writes is removed; an assignment whose value has some becomes
    them (`r = (e = R[147])[0]` becomes `e = R[147]`, synthetic, a sequence of them for several), each a
    unit for the next round; a declarator whose value has some stays. So no write a name still
    reads is lost. A name left with no mention loses its declarator without value. A sequence keeps
    its last item, so none is emptied. The rounds end: each removes or shortens a write.

Worked example (synthetic: `string-recipes.test.js`'s first source; the joiners `qr` and `Gi` join
an entry by index and an entry handed over, `K`, `y`, `P` the constants `"slice"`, `"length"`,
`"push"`; the source's calls through the bound `call` are direct once
[`fold-bound-calls`](fold-bound-calls.md) has run):

```js
// before: the outer function's body after the joiners
R = [];                                       // the whole write, in the prefix (step 2)
R[0] = ["al"];
t0 = []; t0[P](0, "pha"); R[1] = t0;          // entry 1: [0, "pha"], "alpha" (step 5)
R[2] = ["be", "ta"];
t1 = []; t1[P](2, 1, "!"); R[3] = t1;         // entry 3: [2, 1, "!"], "betaalpha!"
function use() {
  var v, a, s;
  v = R[3];                                   // the prefix's entry 3 (step 7)
  a = R[v[0]];                                // entry 2, through v (step 8)
  s = Gi(a) + qr(1);                          // two joiner calls (step 9)
  return s;
}
RESULT = [use(), qr(3)];
```

The prefix holds every statement up to `RESULT = …`: the joiners and `use` are declared functions,
and the element writes are inert. In `use`, `a`'s chain reads `v[0]`, `2`, then entry 2; `Gi`'s
body joins `["be", "ta"]` to `"beta"`, `qr`'s joins entry 1 to `"alpha"`. `use` itself returns a
string with no arguments: it is a joiner too, and `use()` folds. `v` and `a` are read by no one
after the folds and go:

```js
// after this stage
function use() {
  return "beta" + "alpha";
}
RESULT = ["betaalpha", "betaalpha!"];
```

The second host run of `fold-temporaries` joins the two literals: `return "betaalpha";`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `decodeStringRecipes(ast, captures)` (`string-recipes.js`) | Steps 1 to 11 on each outer function of `ast`, in place. `captures` are [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s. Returns `{ census, proved }`: the census record below, and `proved` (`arrays`, the declared names, identifier nodes, of the arrays read: each an array its outer function made, whose element writes by a number literal run nothing, step 2; `pushes`, the call nodes `entryPushes` gives for them; `reads`, the member nodes of the element reads the applied folds recorded, step 10). | `decode.js`, which hands `proved` to [`removeUnreadWrites`](remove-unread-writes.md#3-implementation) |
| `Recipe` (`recipe-calls.js`) | One recipe array: `new Recipe(fn, recipe, { clear, hot }, captures, constants)` (the array from `recipeArrays`, the prefix's length and hot bindings from `quietPrefix`, the constants from `constantsOf`) reads its entries (step 5); `confineEntries()` (step 6) is false when it refuses the array; `sites()` gives each candidate call `{ form, joiner, within }` (`within` the candidates holding it); `entryPushes()` gives the calls pushing the known entries' items onto the fresh arrays their element writes write (step 5), each evaluated with nothing changed but its array; `decide(site)` and `decideRead(path)` give `{ value, used, writes, reads }` (the string, the bindings its chains followed and wrote, the chain writes its fold keeps, the element reads of a proved entry its chains read: steps 9, 10) or null; `nameValue` records those reads where it reads `R` as its view. | `string-recipes.js` |
| `recipeArrays(fn)` (`recipe-entries.js`) | Step 1: each `{ binding, whole, writes, reads }`, the whole write, the element writes and the member reads (paths). | `string-recipes.js` |
| `alwaysBefore(write, node)` | Step 4. | `recipe-calls.js`, `inline-strings.js` |
| `entryValue(write, names)`, `entryParts(write)`, `knownEntries(writes)` | Step 5: an element write's value over `names` (constants and item names), or null; the paths holding its items; the known entries, a Map from index to value. | `recipe-calls.js` |
| `writesOf(binding)`, `writtenValue(write)`, `valueUnused(path)` | A binding's whole writes; the value a declarator or `=` writes; whether an expression's value goes nowhere. | `recipe-calls.js`, `string-recipes.js`; `writesOf` and `writtenValue` also `inline-strings.js` |
| `chainWrites(node)` | Step 8's chain writes: the assignments in the order they run, `[]` for none, null when unkept. | `recipe-calls.js`, `string-recipes.js` |

From [`decode-string-tables`](decode-string-tables.md#3-implementation) it uses the evaluator
(`Evaluation` with its `globals`, `fixed` and `partial` options, `attempt`, `attemptCall`,
`functionValue`), `quietPrefix` and `elementWrite` (step 2), `constantsOf`,
`bodyStatement`, `alwaysWrites`, `outerFunctions`, `removeUnits` and `dropDeclarators`, and
`memberRead` and `plainFunction`; `holderOf` from [`fold-bound-calls`](fold-bound-calls.md#3-implementation); [`CallForms`](split-merged-functions.md#3-implementation) for the
call forms, `evaluatedBefore` from [`fold-temporaries`](fold-temporaries.md#3-implementation) and
`dynamicScope` from [`host-names`](host-names.md#3-implementation).

| Module | Components |
|---|---|
| `recipe-entries.js` | `recipeArrays` (step 1), `ordered`, `runsWhole` and `alwaysBefore` (step 4), `freshArray`, `pushedValue`, `entryValue`, `entryParts`, `knownEntries` (step 5), `chainWrites` (step 8) |
| `recipe-calls.js` | `Recipe`: `constantsAt` (step 3), `itemNames` (step 5's items), `confined` and `confineEntries` (step 6), `placesBefore` and `viewAt` (step 7), `resolve` and `nameValue` (step 8), `joinersOf`, `freeNamesOuter`, `globalsOf`, `parameterOf`, `sites`, `decide` (step 9), `decideRead` (step 10) |
| `string-recipes.js` | `recipesInTurn`, `decodeRecipe`: `readRecipe` (steps 2 to 6), `callFolds` and `readFolds` (the decisions), `writeFolds` (step 11), `removeTemporaries`, `isUnit` |

```js
recipes = {
  arrays: { read, refused },     // step 2's refusals and step 6's
  calls: { folded, kept },       // calls of joiners outside the joiners (step 9)
  reads: { folded },             // element reads (step 10)
  temporaries: { removed },      // step 11
}
```

- **Atomicity.** Each call and read folds alone, decided before any is written
  ([F1](../../../decoding-method/rules.md#f1)); a refused array is left whole. A fold and a
  temporary's removal keep the chain writes they would drop (steps 9, 10, 11); each goes only as a
  temporary nothing reads. A chain's other writes refuse the fold and keep the temporary.
- **Selection.** The recipe array by its writes and reads, the joiners by what their bodies return,
  the order by the prefix and the always-before relation, the binds by the capture recovery's
  records, never by names or a loop's shape ([F4](../../../decoding-method/rules.md#f4),
  [D5](../../../decoding-method/rules.md#d5)).
- **Derived state.** The writes go through the path API; the unit removals edit the nodes and then
  crawl the program's scope, and the stage crawls it before each recipe array
  ([F3](../../../decoding-method/rules.md#f3)). A traversal never marks a path it does not visit:
  a chain holding a function is refused by a node scan, not by stopping a traversal.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `__recovered_r_0_7 = [];`, then in the outer function's body `__recovered_r_0_53 = []; __recovered_r_0_53[__recovered_r_0_15](301, "t"); __recovered_r_0_7[220] = __recovered_r_0_53; __recovered_r_0_7[365] = ["Re"]; …` | the program; the slot written as a variable by [`lower-slot-program`](lower-slot-program.md) | the prefix's entries (steps 2, 5) |
| `__recovered_r_39_88_14 = []; __recovered_r_39_88_14[__recovered_r_0_15](90, "gl"); __recovered_r_0_7[285] = __recovered_r_39_88_14;` and `(C_41 = [])[__recovered_r_0_15](30, "g"); __recovered_r_0_7[329] = C_41;` before a use in a function | the program; the fresh array's web made by [`split-temporary-webs`](split-temporary-webs.md) | the function's entries (step 5) |
| `__recovered_r_6_42_16 = "ˏʪ˛ʮ…"; __recovered_r_0_7[108] = [__recovered_r_6_42_16];` | the program; a temporary [`fold-temporaries`](fold-temporaries.md#5-known-gaps) leaves | an item through a name (step 5) |
| `(i = [])[__recovered_r_0_15]("sym", 176, "l"); __recovered_r_0_7[32] = i` with `i` written elsewhere too | the program, the name reused | unknown (Known Gaps) |
| `__recovered_r_6_76 = __recovered_r_0_7[86]; B = __recovered_r_6_76[0]; X = __recovered_r_6_76[1];`, then `Ht_9(X)`, as statements | the program's three-address code, left by `fold-temporaries` (a value read twice, or past its use) | chains (steps 4, 8); calls and reads folded |
| `r = (e = R[147])[0], t = qr_15(r)`, `u[(e = R[121])[0]]` (synthetic; none on the sample, where the slot program writes the input's `r=(e=l[7][147])[0]` as `__recovered_r_3_2_7 = __recovered_r_0_7[147]; r = __recovered_r_3_2_7[0];`) | the program | chain writes (step 8): the reads folded keeping them (step 10), the temporaries reduced to them (step 11) |
| A joiner `qr_15 = function qr_15(…) { … __recovered_r_42_18_29 = __recovered_r_0_7[__recovered_r_42_47]; while (…) { … __recovered_r_42_48_4[K] ? … : qr_15(…) } }`, held by a name the slot-state loop wrote | one case of a merged function, split by [`split-merged-functions`](split-merged-functions.md) | a candidate (step 9) |
| `n(bound_Function_prototype_call, null, Function_prototype_bind, qr_15, null);` before the recipes | the program's binds into a slot nothing reads, left as statements by [`lower-slot-program`](lower-slot-program.md)'s backend, the captures named by [`recover-builtin-captures`](recover-builtin-captures.md) | quiet (step 2); kept, then removed with the joiners only they mention by [`remove-unread-writes`](remove-unread-writes.md) |
| `Gi_18("fybd")`, a hot function that returns no string | the program | not a joiner; its calls not counted |
| The calls above, written `n(J, null, a…)` through the bound `call` in the program | [`fold-bound-calls`](fold-bound-calls.md) | direct calls by this stage's input |

## 5. Known Gaps

- The joiners' evaluation assumes `slice` is a method of every string and of no number, besides
  the built-ins the tables' decode assumes: an environment adding `slice` to `Number.prototype`, or
  an index setter to `Array.prototype` (which would run on an element write), is not told apart
  (the [prelude read](islands/read-prelude.md#5-known-gaps)'s assumption).
- An entry written only in a function that neither is nor makes the read's function (a sibling,
  or one placed by a declaration), or by an array held in a name written several times, or by an
  item the chains cannot follow, is unknown or unproved there: the calls and reads needing it stay.
- An argument through a parameter or a name written several times stays a call. A call whose
  argument is another joiner call is decided on the tree as found, before that call folds, and
  stays.
- Steps 5, 6 and 8 read a name as one value, its one write and every mention. They rely on
  [`split-temporary-webs`](split-temporary-webs.md) having named each web apart, a write no read
  sees and a function body's `let` registers among them; a name it leaves whole (a variable a
  nested function reaches, a `let` of an inner block) keeps the calls through it.
- No input reaches the chain writes (steps 8, 10, 11): the sample's `r = (e = l[7][147])[0]` is
  written by the slot program as `e`'s own statement before the read. Only hand-built fixtures
  reach them.
- The recipe array, its entries and its joiners stay while anything reads them: a kept joiner
  call, a read this stage could not fold.

## 6. Source

[string-recipes.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/string-recipes.js),
[recipe-calls.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/recipe-calls.js),
[recipe-entries.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/recipe-entries.js); called by
`decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after
`decodeStringTables`, with the captures `recoverBuiltinCaptures` returned
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[string-recipes.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/string-recipes.test.js)
decodes hand-built sources with `decodeFymodule` and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The prefix's entries, joiner calls through temporaries; an argument writing a name by `o = …` and one writing it in a sequence | the strings, joined by the second host run (`return "betaalpha";`); the temporaries gone; `(o = R[1], "al") + o.length`; the sequence's call kept (step 9) | "a joiner call reading the outer function’s entries through temporaries is its string" |
| An entry written before the function expression holding the read, at depth two; one made before the write; a declaration placed after the write and called before it | the string; the other two kept (step 7) | "an entry written before the function expression holding the read is read" |
| An entry written only in another function | the call kept (step 7) | "an entry written only in another function keeps its calls" |
| An argument through a name written twice | the call kept (step 8) | "an argument through a name written twice is kept" |
| An entry whose array is pushed onto after its write | the calls reading it kept (step 6) | "an entry whose array is changed after its write keeps the calls reading it" |
| A joiner of another shape (from the end, `x === +x`) | folded | "a joiner of another shape is recognized by what its body returns" |
| A joiner call run before the entries' writes | the array refused | "a joiner call that can run before the entries are written keeps the array’s calls" |
| Element reads of entries, one writing a name (`(w = R[2])[0]`); a constant's character; a temporary whose value writes a name (`r = (u = R[3])[0]`) | the fragments, `w`'s write gone once unread; `K[0]` kept; `r` and `u` gone, no `R[3][0]` left (steps 10 and 11) | "an entry element read giving a string is the string" |
| An entry the reading function writes before the call, an item of it through a name written once | the string (step 5) | "an entry item through a name written once before the entry is read" |
| Temporaries in a sequence on a logical's right side, in a conditional's arm and in a `return` | removed, each sequence left with its last item (`c && (s = "beta");`, `return "beta" + f;`) (step 11) | "a temporary in a sequence below a statement goes" |
| The fymodule sample | the axes of the [map's census](../../pipelines/fymodule.md#doc-index) | — (the sample stays local) |
