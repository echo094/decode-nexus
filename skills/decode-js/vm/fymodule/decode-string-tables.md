# Decode the string tables

Pipeline stage: `decode-string-tables` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch: after [`split-merged-functions`](split-merged-functions.md), which makes the getters it
reads, and before [`decode-string-recipes`](decode-string-recipes.md) and
[`decode-inline-strings`](decode-inline-strings.md), which share its evaluator, constants and
order proof, the second also its runs, decode and dead proof (steps 2 to 6).

## 1. Target

The fymodule program conceals most of its strings in **tables**: arrays of strings its outer
function decodes at run time from one literal each, by a loop over the literal's characters, then
reads by index, directly (`__recovered_r_0_1[55]`) or through a **getter**, a function whose body returns
`T[index]` (`Gi_13(52)`, the program's `n(Gi_13, null, 52)` made direct by
[`fold-bound-calls`](fold-bound-calls.md)). This stage writes each table as the array its loop
produces, and each read of it with a literal index as the string it reads, so the program reads as
its strings: `vl_4 = Be_17(12)` becomes `vl_4 = "method"`. The second host run of
[`fold-temporaries`](fold-temporaries.md) folds such a temporary into its use
(`hl["method"] = "POST"`), and [`remove-unread-writes`](remove-unread-writes.md) removes the
getters and tables nothing but the program's dead binds mentions any more.

Nothing runs. The stage evaluates the outer function's own statements over constants, with a fixed
vocabulary of operations on primitives and on arrays it made itself; it reads which statement
wrote each value read. A table, decode or read it cannot prove stays as it is. The decode assumes
the global `String` and the methods it calls on strings and its own arrays are the built-ins, as
the prelude read assumes its globals ([Known Gaps](#5-known-gaps)).

Not here: the fragment recipes (`__recovered_r_0_7[i]`, joined by their joiners), in
[`decode-string-recipes`](decode-string-recipes.md), and the decode loops in place (`^` and `- k`
over a literal's characters), which decode strings the tables and recipes hold, in
[`decode-inline-strings`](decode-inline-strings.md): their own stages, after this one.

## 2. Algorithm

The stage works on each **outer function** (a function no other function encloses) whose body
holds no `with` and no direct `eval` call. The fymodule program has one.

1. **Constants.** A host variable of the outer function (a `var`, or a `let` the slot program's backend wrote, a slot's or a temporary's: `isFunctionVariable`, [`slot-arrays`](slot-arrays.md#3-implementation)) written once, by a statement of its body that
   always runs the write (a declarator of a `var` statement, or an assignment its expression always
   evaluates, `evaluatedBefore`), with a string, number or boolean literal, or the unbound name
   `String`, is a constant from the statement after that one: `var K = "slice"; var d =
   "charCodeAt"; var p = "fromCharCode"; var y = "length";`, `__recovered_r_0_15 = "push"`, `h = String`.
2. **Runs.** The body's statements are evaluated in order. A statement is one **unit**, except a
   `var` statement, whose units are its declarators, and an expression statement, whose units are
   its sequence's items, or its one expression (`T = o;` writes `T` whole as `T = o, 0;` does). Each unit is evaluated with the [evaluator](#the-evaluator)
   over the values the run has written and the constants; the first unit it refuses (or a
   `return`) ends the **run**, and the next run starts with the next statement. While it runs, the
   evaluator records, for each read of a written value, the unit that read it and the unit that
   wrote it; a unit that pushes onto an array counts as a writer of every later read of a name
   holding that array.
3. **Candidates and tables.** A unit that ran is a candidate for the names its **result kind**
   names: here (`tables`) a name it writes whole (`T = …` or a declarator) a value that is an
   array of strings; for [`decode-inline-strings`](decode-inline-strings.md) (`strings`), each
   name whose last write in the run it made with a string. When the run ends, a candidate is a
   **table** (a result) where the name is a host variable of the function and not a constant, its last
   value in the run is the one this unit wrote, and some reference of it lies outside the units
   the run completed (other code reads it). An intermediate copy the fold left (`c = T; …;
   var gn = c`) is read only in the run, so it is no table.
4. **The decode.** The table's **decode** is the closure of writers back from the table's write:
   the units that wrote a value it read, the units that wrote a value those read, and so on; the
   table's own unit is never drawn in (a loop that is a result reads what it wrote itself). A
   constant that code outside the run also uses is known there and draws no writer in (`d` is
   read by many functions; a literal `s = "!(0@…"` read only by its loop, synthetic, has its unit
   in the decode; on the sample the slot program's backend writes such a literal into its reads). A table with an empty decode was written as a literal and is no concern here. A `strings`
   result is also none unless its unit or a unit of this closure called `String.fromCharCode` in
   the run (the evaluator's `fromCodes`): the inline strings' stage decodes only an encoding.
   Then the **unread writes**: a unit of the run that writes only host variables of the function, none a
   constant or the table's name, each read somewhere and only inside the decode or the unit
   itself, joins the decode, round after round until none joins. Removing the decode would leave
   such a write read by no one (a loop's start value the loop overwrites before any read); a write
   nothing read before the decode is not the decode's and stays.
5. **The decode is dead.** Removing the decode and writing the table's unit as its one write
   changes nothing anything else reads when:
   - every value a decode unit or the table's unit wrote was read only inside the decode or by the
     table's unit, except a read of the table's name by a unit that ran after the table's write,
     of what a unit up to that write wrote: that reader sees the table's value, which the write
     keeps whoever filled the array (`RESULT = [T[2]]` reads what the loop pushed). The body runs
     each unit once, in order. A decode unit after the write (an unread write the decode took)
     keeps its readers, since what it does to the array is not in the value the write keeps; so
     does a reader before the write, which read an earlier value;
   - each name they write is a host variable of the function;
   - a name other than the table's whose last value in the run they wrote is read nowhere outside
     the run (no later code can see that value; the table's last value is the one its write
     keeps).

   A write no read saw is no obstacle, even where another decode's loop reuses the name: the
   [webs split](split-temporary-webs.md#2-algorithm) joins such a write to a kept web, so a name
   shared between decodes proves nothing either way, and the recorded flow decides. A table whose
   decode fails is **refused** and stays whole.
6. **Write.** The table's write takes its array as a literal of string literals; the decode units
   go (a statement, a declarator, a sequence item; a statement left empty goes whole), and each
   name the decode mentioned that nothing uses any longer loses its declarator without value.
7. **Order.** A read of a table before its write reads `undefined` and throws, so a read folds
   only where none can run before the write. The outer function runs its body once, in order;
   before a table's write, only the statements before it run, and what they call. A function is
   **hot** when it mentions a table, a hot name or a hot function (a function holding one is hot
   too); a name is hot when it is written (declarator, `name = …`, a declared function) a value
   that mentions a hot name or makes a hot function. The statements before the write are
   **quiet** when they mention a hot name or make a hot function only where that runs nothing:
   - a declared function, or a function written whole to a name;
   - the name written (`name = …`, a declarator's name, a declared function's name);
   - the function bound by a bind through the captured `call` and `bind`,
     `n(X, t, B, F, u, …)` ([`CallForms`](#3-implementation)), the bound function written whole to a
     name or discarded (a whole expression statement: the slot program's backend keeps a store's
     value so when its register is read nowhere): `bind` runs none of `F`;
   - for an array the caller names **writable** (an array the outer function made, written whole
     once), a write of one of its elements by a number literal, `R[N] = …`. This stage names none;
     the [recipes'](decode-string-recipes.md#2-algorithm) does.

   Then a hot function cannot run before the write: code running before it got a hot function
   only by naming it, the function code that runs names no hot name (else it would be hot and
   named), and the environment is handed none. The proof walks the body's statements once, in
   order, for the tables by their write's position, and stops at the first statement that is not
   quiet: no table after it is proved. Within the write's own statement, what it evaluates before
   the write (earlier declarators, `evaluatedBefore`) must be quiet too.
8. **Reads.** A proved table whose every reference is a member read (not written, updated,
   deleted, called or a `for` head) folds:
   - **Getters.** A function holding a read of the table, with identifier parameters, neither async
     nor a generator, holding no function and no `this` or `arguments`, held by a name written
     once, is a getter candidate. Each of its direct calls `G(a…)` (`CallForms.formOf`; a call
     through the bound `call` is one by now, [`fold-bound-calls`](fold-bound-calls.md)), whose
     arguments are literals or bound names, is evaluated: the body runs with the parameters bound to the literals (a name is opaque, which
     the evaluator may only copy) and each proved table the getter's scope resolves to that table by
     its name. A call returning a string, with every name the evaluation wrote a host variable or parameter
     of the getter, is written as that string. A candidate none of whose calls folds is no getter;
     a getter's call that does not fold is **kept**. All calls are decided on the tree as found,
     then written.
   - **Literal reads.** A read `T[K]`, `K` a numeric literal with an entry at `K`, is written as the
     entry; one without an entry is kept.

Worked example (synthetic: `string-tables.test.js`'s first source, its getter `G` declared above
it, the loop on fewer lines; the source's `n(G, null, 0)` is `G(0)` once
[`fold-bound-calls`](fold-bound-calls.md) has run). The input:

```js
// before: the outer function's body, from the constants on
var d = "charCodeAt", p = "fromCharCode", y = "length";        // constants (step 1)
s = "%%fqumf$gjyf%lfrrf";                                       // key 5; "alpha", "beta", "gamma"
o = []; k = s[d](0) - 32; j = 1;
while (j < s[y]) { c = s[d](j++) - 32; w = []; e = 0;
  while (e < c) { x = s[d](j++) - k; w.push(h[p](x)); e++; }
  o.push(w.join("")); }
var T = o;                                                      // a candidate, then a table (step 3)
RESULT = [G(0), G(1), T[2], "a"[d](0)];
```

One run evaluates the units from `d = …` through `T = o` (`h = String` is a constant from the
statement before); `RESULT = …` refuses, at the call of `G`, and ends it. `T` is read by `G` and
by `RESULT`, outside the run's units, and its last value is the one `T = o` wrote: a table,
`["alpha", "beta", "gamma"]`. Its decode, back from `T = o`: `o = []` and the `while` (which
pushed onto `o`); then what the `while` read: `s = …`, `k = …`, `j = 1`, `p = …`, `y = …`; `d` is
read by `RESULT` too, outside the run, so `d = …` stays out. No value the decode wrote was read by
another unit, and its names are read nowhere outside the run: the decode is dead. Before `T`'s
write, the body defines `G` (hot: it reads `T`) by a declaration: quiet. The output:

```js
// after
var d = "charCodeAt";
var T = ["alpha", "beta", "gamma"];
RESULT = ["alpha", "beta", "gamma", "a"[d](0)];
```

### The evaluator

`Evaluation` (`string-evaluator.js`) is a bounded evaluator (five million steps, shared with the
calls it makes, nested at most 64 deep) of one function's statements. Its values are primitives,
arrays it made or was given, the built-in `String` (`STRING`), a string's `slice` (read and tested,
never called), functions it may call (`functionValue(node)`: a
function of identifier parameters holding no function and reading neither `this` nor `arguments`)
and opaque values (`OPAQUE`, a parameter it does not know). Its caller may name arrays it must not
change (`fixed`) and arrays whose length it does not know (`partial`), and give the names a called
function's free names read (`globals`). What it evaluates; anything else refuses:

| Form | Evaluated as |
|---|---|
| literals (string, number, boolean, `null`), array literals without holes or spread | the value; a new array |
| a name | the value the evaluation wrote, else the one it was given, else refused |
| `name = X`, `name op= X` (not a logical assignment), `name++`, `name--` | the write; operators on primitives |
| sequences, binary and unary operators (not `in`, `instanceof`, `typeof`, `delete`), `&&`, `||`, `??`, `?:` | JavaScript's, on primitives only: an array or `String` operand refuses (its conversion would run code) |
| a test (`if`, `while`, `?:`, `&&`, `||`, `!`) of an array or built-in | true: the conversion to a boolean runs nothing; an opaque value refuses |
| `x[k]`, `x.length` for a string or one of its arrays, `k` a non-negative integer | the element, the length; a hole of an array refuses, and so does the length of a `partial` array |
| `s.slice` of a string; `n.slice` of a number | the method, as a value; `undefined` |
| `F(a…)`, `(0, F)(a…)`, `F` a function value | `F`'s body run in a fresh frame (its parameters the arguments, its other names the `globals`), its return; a write of a name not its own refuses |
| `s.charCodeAt(i)` on a string; `String.fromCharCode(…)` on numbers; `a.push(…)` on its array; `a.join(sep)` on its array of primitives | the built-in's result; `push` changes the array, and refuses on a `fixed` one |
| `var` declarations, the slot program's backend `let`s (every declarator marked `fymoduleRegister`: declared at the body's top before any code runs, so each holds a value as a `var` would), blocks, labeled blocks, `if`, `while`, `return`, empty statements | run; `break`, `continue`, other loops and other lexical declarations refuse |
| any operation on an opaque value but copying it | refused |

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `decodeStringTables(ast, captures)` | Steps 1 to 8 on each outer function of `ast`, in place. `captures` are [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s. Returns `{ tables: { decoded, refused }, getters: { folded, kept }, reads: { folded, kept } }`. | `decode.js` |
| `foldTableReads(fn, written, captures)` (`table-reads.js`) | Steps 7 and 8 for the tables `written` of `fn` (each `{ name, value }`); returns `{ getters, reads }`, each `{ folded, kept }`. | `string-tables.js` |
| `provedOrder(fn, tables, captures)` (`getter-order.js`) | Step 7: the Set of the bindings of `tables` (each `{ binding, statement, write }`, the statement path of `fn`'s body holding the write and the write's node) no read of which can run before the write. | `table-reads.js` |
| `quietPrefix(fn, hot, captures, writable)`, `elementWrite(path)` (`getter-order.js`) | Step 7's walk alone: `{ clear, hot }`, how many of `fn`'s statements from its start are quiet with the bindings `hot` hot and `writable`'s element writes inert, and the bindings hot by flow; whether a mention is the object of `name[N] = …`. | `string-recipes.js`, `inline-strings.js`, `string-names.js`; `recipe-entries.js` |
| `Evaluation`, `attempt`, `attemptCall`, `functionValue`, `STRING`, `OPAQUE` (`string-evaluator.js`) | The evaluator: `new Evaluation(names, { globals, fixed, partial })` (a Map of known values), its `run`, `block`, `value` and `declare` methods run through `attempt(evaluation, method, node)`, and a function value called through `attemptCall(evaluation, fn, args)`, each `{ result }` or null on a refusal; it records `writer` (by name), `seen` and `deps` per `unit`, and `fromCodes`, the units that called `String.fromCharCode`. | `string-tables.js`, `table-reads.js`, `recipe-entries.js`, `recipe-calls.js` |
| `findDecodes(fn, statements, { known, results })` | Steps 2 to 5 over the statement list `statements` of `fn`: `known` the names known without a write of the run, each `{ name, value, from }` (known from the statement at index `from` on), `results` the result kind (`tables` or `strings`). Returns `{ found, refused }`, each found `{ name, node, value, closure }` (the result's name, its unit, its value, the units to remove). | `inline-strings.js` |
| `findTables(fn)` | Steps 1 to 5 on `fn`'s body: `{ tables, refused }`, the tables as `findDecodes` finds them. | `scripts/fymodule-census.mjs` |
| `outerFunctions(ast)`, `bodyStatement(fn, path)`, `constantsOf(fn)`, `alwaysWrites(statement, write)` | The outer functions; the statement of `fn`'s body holding a path; step 1's constants, a Map from name to `{ value, at }` (`at` the writing statement's index); whether a statement always runs a write. | `string-recipes.js`, `recipe-calls.js`, `recipe-entries.js`, `inline-strings.js`, `string-names.js`, `scripts/fymodule-census.mjs` |
| `removeUnits(fn, gone)`, `dropDeclarators(fn, names, { crawl })` | Step 6: removes the units `gone` anywhere in `fn` (a statement, a declarator, a statement's expression or sequence item, an item but the last of any other sequence; a statement left empty goes whole, a sequence left with one item becomes it), then crawls the program's scope; drops the declarators without value of `names` nothing uses any longer, first crawling unless `crawl` is false. | `string-recipes.js`, `inline-strings.js` |
| `memberRead(path)`, `plainFunction(fn)` (`table-reads.js`) | Whether a mention reads a member and nothing else; whether the evaluator may run a function. | `recipe-calls.js`, `recipe-entries.js`, `string-recipes.js`; `memberRead` also `inline-strings.js`, `scripts/fymodule-census.mjs` |
| `CallForms` (`call-forms.js`) | Built from the captures: `captured`, `boundCall`, and `formOf(path)`, the form `{ kind, call, value, first }` (`direct` or `bind`; the argument index the function receives first) a mention of a function is in. | `merged-functions.js`, `getter-order.js`, `table-reads.js`, `recipe-calls.js` |

| Module | Components |
|---|---|
| `string-tables.js` | `constantsOf` (step 1), `unitsOf` and `Run` (step 2), `resultsOf` (step 3's result kinds), `decodeOf` (steps 3 and 4), `provedDead` (step 5), `findDecodes` and `findTables` (steps 2 to 5), `writeTable`, `removeUnits` and `dropDeclarators` (step 6) |
| `getter-order.js` | `Heat` (hot functions and names), `quiet`, `inertMention`, `elementWrite`, `writtenQuietly`, `quietPrefix` (step 7) |
| `table-reads.js` | `memberRead`, `onlyRead`, `plainFunction`, `getterOf` (its holder by `holderOf`, [`fold-bound-calls`](fold-bound-calls.md#3-implementation)), `callValue`, `foldGetters`, `foldReads` (step 8) |

- **Atomicity.** A table and its decode are written together or not at all; a read folds alone,
  and is decided before any is written ([F1](../../../decoding-method/rules.md#f1)). The decode
  is decided on the tree as the stage found it, the reads on the tree after the tables are
  written.
- **Selection.** A table is selected by what the program computes and reads, never by its loop's
  shape or names ([F4](../../../decoding-method/rules.md#f4)); the getters by what their bodies
  return; the bound `call` and `bind` by the capture recovery's records
  ([D5](../../../decoding-method/rules.md#d5)).
- **Derived state.** Every removal and replacement goes through the path API, and the stage then
  crawls the program's scope, which collects every reference afresh
  ([F3](../../../decoding-method/rules.md#f3)); a traversal never marks a path it does not visit
  (a `skip` outside a traversal stays on the cached path and hides its subtree from the next
  crawl).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| A top-level literal decoded by a nested `while` into an array (`o.push(w.join(""))`), the loop's names each the loop's own web, with dead flag writes (`zl = 0; while (zl = 1, …)`) | the program; webs by [`split-temporary-webs`](split-temporary-webs.md), the loops structured by the slot program ([`lower-slot-program`](lower-slot-program.md)) | decoded (steps 2 to 6) |
| The table reaching its name through a copy (`__recovered_r_0_1 = __recovered_r_0_65;`) | the program; a copy [`fold-temporaries`](fold-temporaries.md#5-known-gaps) leaves (one its copy step refuses: the source written again, a copy as a sequence item or a declarator); a step through another slot (`l[53] = l[65], l[1] = l[53]` in the input) the slot program's backend folds before this stage | in the decode |
| The decode's constants `var K = "slice"; var d = "charCodeAt"; …`, `h = String`, `__recovered_r_0_15 = "push"` | the program; `__recovered_r_0_15` a slot written as a variable by [`lower-slot-program`](lower-slot-program.md) | constants (step 1) |
| A getter `var Tl; Tl = void 0; Tl = gn[H]; return Tl;`, some in a `region2: { … }` block | one case of a merged function's slot-state loop, split by [`split-merged-functions`](split-merged-functions.md) | evaluated (step 8) |
| `G(52)` | the program's calls, the selector dropped by `split-merged-functions`; its calls through the bound `call` made direct by [`fold-bound-calls`](fold-bound-calls.md) | folded |
| `wn = n(bound_Function_prototype_call, null, Function_prototype_bind, qr_2, null)`, `n(bound_Function_prototype_call, null, Function_prototype_bind, ni_9, null);` before the tables | the program's binds, the captures named by [`recover-builtin-captures`](recover-builtin-captures.md) | quiet (step 7); kept, then removed with the getters only they mention by [`remove-unread-writes`](remove-unread-writes.md) |
| `__recovered_r_0_1[55]` read in the outer function and its functions | the program, the slot written as a variable by `lower-slot-program` | folded |
| `__recovered_r_0_1[zi]` with `zi = 48` the step before it, as a statement or an arm's item | the program's allocator; the index folded by the first host run of [`fold-temporaries`](fold-temporaries.md#2-algorithm) before this stage | folded as `__recovered_r_0_1[48]` |

## 5. Known Gaps

- The decode assumes the global `String` and the `charCodeAt`, `fromCharCode`, `push` and `join`
  it calls are the built-ins, and the order proof that the captured `call` and `bind` are: a
  program that replaces one before the outer function runs is not told apart (the
  [prelude read](islands/read-prelude.md#5-known-gaps)'s assumption).
- The order proof stops at the outer function's first statement that is not quiet: a table after
  it keeps its reads. A name written a value that mentions a table (a string read from it, say) is
  hot like a function holding one.
- A table in a function that is not outer, or written by a form other than a whole write, stays.

## 6. Source

[string-tables.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/string-tables.js),
[string-evaluator.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/string-evaluator.js),
[getter-order.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/getter-order.js),
[table-reads.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/table-reads.js),
[call-forms.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/call-forms.js); called by `decodeFymodule` in
[decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after `splitMergedFunctions`,
with the captures `recoverBuiltinCaptures` returned ([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[string-tables.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/string-tables.test.js) decodes
hand-built sources with `decodeFymodule` and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A table, a getter called directly and through the bound `call` (direct by the bound-call fold), a literal read, a constant read after the decode | the array literal, the strings, no loop, `d` kept (step 4) | "a table is written as its array and its reads as the strings they read" |
| A table written by an expression statement of its own (`var T; T = o;`) | decoded, its reads folded | "a table written by an expression statement of its own is decoded" |
| A read through an index temporary in an arm (`c && (q = 2, z = T[q], …)`) | `"gamma"`, the index folded by the first host run | "a read through an index temporary in an arm folds" |
| A getter call with a name for its index | kept, the literal one folded | "a getter call with an index no literal gives is kept" |
| A table written again (`T[0] = …`) | decoded, its reads kept (step 8) | "a table written again keeps its reads" |
| A decode name read by code after the run | refused, the loop kept (step 5) | "a decode whose names code after it reads stays" |
| A decode value read by a statement the run evaluates after the table | refused (step 5) | "a decode whose value a statement evaluated after it reads stays" |
| A table read by a statement the run evaluates after its write (`RESULT = [T[2]]`) | decoded, `"gamma"` (step 5) | "a table read by a statement the run evaluates after its write is decoded" |
| The table's name read before its write (the table `T = (T, o)`, a read of the first write before it) | refused (step 5) | "a table read before its write of the decode value stays" |
| A decode unit after the table's write filling its array (the stage alone, without the webs split: `o.push(x = "z")`, `x` the loop's) | refused (step 5) | "the stage alone keeps a table whose array a decode unit after its write fills" |
| The decode's names the backend's `let`s at the body's top, slots and temporaries (the stage alone) | decoded, the loop gone | "a decode writing the backend's lets, slots or temporaries, is a table's decode, as with a var" |
| A getter opening with a backend `let` (the stage alone), and the same `let` unmarked | the marked one's calls folded; the unmarked one's kept, the evaluator refusing a lexical declaration | "a getter declaring the backend's lets evaluates them as vars; another let refuses" |
| A getter run (and its throw caught) before the table's write | decoded, its calls kept (step 7) | "a getter that can run before the table is written keeps its calls" |
| A getter bound before the table through the captured `call` and `bind`, into a slot nothing reads, the bind left a statement by the slot program | folded, the discarded bind gone | "a getter bound before the table into a slot no code reads still folds" |
| The fymodule sample | the axes of the [map's census](../../pipelines/fymodule.md#doc-index) | — (the sample stays local) |
