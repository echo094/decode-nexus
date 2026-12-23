# Decode the inline strings

Pipeline stage: `decode-inline-strings` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch: after [`decode-string-recipes`](decode-string-recipes.md), which writes the literals
some of its loops read, and before the second host run of
[`fold-temporaries`](fold-temporaries.md), which folds the strings it writes into their uses. It
uses the run, decode closure and dead proof of
[`decode-string-tables`](decode-string-tables.md#2-algorithm) and that stage's order proof.

## 1. Target

Besides its tables and recipes, the fymodule program decodes strings where it uses them: a
**decode loop** turns a literal into a string by its characters' codes, into a host temporary read
once after it. Three key forms share one template:

| Form | The code of character `i` |
|---|---|
| fixed key | `c = K ^ s[d](i)` |
| chained key | `i \|\| (e = K); c = s[d](i); x = c ^ e; e = c`: the first code `^ K`, each next one `^` the code before it |
| shifted | `c = s[d](i) - K` |

with `d`, `y`, `p` and `h` the outer function's constants `"charCodeAt"`, `"length"`,
`"fromCharCode"` and `String`, and the result built by `o = o + h[p](c)`. This stage writes each
such string as one literal, written to the name that code after the loop reads, and removes the
code that built it:
`__recovered_r_42_45_12 = ""; …; while (…) { __recovered_r_42_5_11 = __recovered_r_42_18_7[d](__recovered_r_42_49_5) - 96; … }`
becomes `__recovered_r_42_45_12 = "plugins"`. The second host run of `fold-temporaries` then folds that
temporary into its use.

The program also hides names behind a **split list**: a string it splits by a literal separator,
held by a name read only by literal index, each part then copied into a name used as a key. The
canvas probe, as this stage receives it:

```js
__recovered_r_60_22_31 = "canvas/2d/getContext/createElement/…/toDataURL";   // a table's entry
__recovered_r_60_23_24 = "/";
__recovered_r_60_4_29 = __recovered_r_60_22_31[__recovered_r_0_37](__recovered_r_60_23_24);
__recovered_r_60_22_32 = __recovered_r_60_4_29[0];   // "canvas"
// …
__recovered_r_60_24_25 = __recovered_r_60_4_29[3];   // "createElement"
```

`__recovered_r_0_37` is the outer constant `"split"`; the joined string is a table's entry, the
split the program's. This stage writes
each such read as its part (`"createElement"`) and removes the split; then
[`fold-string-names`](fold-string-names.md) writes the key as the property
(`r20.document.createElement(…)`). A list the program iterates, or reads by a computed index,
is data and stays.

Strings that are only split into literals joined by `+` through temporaries
(`__recovered_r_1_69_33 = "g"; __recovered_r_1_44_30 = __recovered_r_1_69_33 + "ro"`), or that
reach their name through copies (`__recovered_r_3_3 = "clearColor"; i_2 = __recovered_r_3_3;`), encode nothing. They are temporaries, and
`fold-temporaries` folds and joins them.

Nothing runs. Each statement list is evaluated with the tables'
[evaluator](decode-string-tables.md#the-evaluator), by their runs, decode and dead proof
([steps 2 to 5](decode-string-tables.md#2-algorithm)), over the outer function's constants known
there; a string it cannot prove, or whose code something else reads, stays as it is. It assumes
what the tables' decode assumes ([Known Gaps](#5-known-gaps)).

The stage is selected by what a run computes, not by a loop's form. A result is decoded where
the run made its string from character codes (`String.fromCharCode`), so the three key forms are
one population and need no case of their own. A copy of such a string is part of that population.
A chain of literals is not.

## 2. Algorithm

The stage works on each outer function whose body is a block and holds no `with` and no direct
`eval` call, as the tables' stage does.

1. **Statement lists.** Every block inside the outer function (a function's body, an `if`'s arm,
   a loop's body) and the outer function's body, each list after the lists it holds: the outer
   body last.
2. **Constants known.** The tables' constants (step 1 there), known in a list by where it stands:
   - in the outer function's body, from the statement after the constant's write;
   - in a block of the outer function's own code, from its start, when the body statement holding
     the block comes after the write;
   - in a function inside, a constant the function mentions itself, from its start, when the
     tables' [quiet prefix](decode-string-tables.md#2-algorithm) (step 7 there) with that
     constant's binding hot passes its write: the function mentions a hot name, so it is hot, and
     cannot run before the prefix ends.

   A name the list resolves to another binding (a local of the same name) is not the constant.
3. **Runs.** The list's statements are evaluated as the tables' body is (step 2 there): units,
   runs ended by the first unit the evaluator refuses or a `return`, the reads and their writers
   recorded. A run starts with the constants known and nothing else: a value an earlier run wrote
   is unknown to it, since the refused statement between may have changed it.
4. **Results.** The tables' step 3 with the result kind `strings`: a unit that ran is a candidate
   for each name whose last write in the run it made with a string, and a **result** where the
   name is a `var` of the list's function, not a known constant, its last value is this unit's,
   and code outside the run's units reads it. The loop's result is the unit of the `while` (the
   loop writes `o` last); a copy `__recovered_r_0_44 = __recovered_r_0_53_63` is a result in its own right, and the loop's
   accumulator, read only by the copy, is then none.
5. **The decode.** The tables' step 4 is the closure of writers back from the result's unit,
   never that unit itself: the loop reads the `o = ""` it starts from and the `o` it wrote itself.
   - **Encoding.** A `strings` result is kept only where the result's unit or a unit of that
     closure called `String.fromCharCode` in the run, which the evaluator records (`fromCodes`).
     A string the run built from literals, `+` and copies alone is no result here, and neither is
     a result with an empty closure (`b = "web" + "gl"`, all literals).
   - **Unread writes.** The closure then takes the unread writes, such as the chained key's start
     value `e = 0`, which the loop overwrites with `K` before any read.
6. **The decode is dead.** The tables' step 5, the result's unit taken with the decode and the
   result's own name exempt. A result whose decode fails is **refused** and stays.
7. **Overlaps.** A list is decided after the lists it holds; a decode one of whose units lies in,
   or holds, a unit an earlier decode took is refused.
8. **Write.** Each result's unit becomes its one write: a declarator takes the literal as its
   value, any other unit becomes `name = "…"` (an expression statement where the unit is a
   statement). The decode units go (a statement, a declarator, a sequence item; a statement left
   empty goes whole), and each name the decode or the result's unit mentioned that nothing uses
   any longer loses its declarator without value.
9. **Split lists.** Then, over the outer function and every function inside it, with the
   constants read afresh (step 2): a call `o[k](s)`, one argument, whose key `k` is `"split"` and
   whose object `o` and separator `s` are strings, each operand a string literal, a constant of
   the outer function known at the statement holding the call (step 2's known names, for a
   function inside through the quiet prefix), or a name written once by a string literal whose
   write always runs before the operand; a non-computed key is its name. Its value is the one write of a
   name (a declarator, or `name = …` as a whole statement; not a parameter), every mention of the
   name a member read (not written, updated, deleted or called) by a non-negative integer literal
   below the parts' count, in the write's function, the write always before it (the recipes'
   [order proof](decode-string-recipes.md#2-algorithm), step 4 there). Each read becomes its part
   as a literal, and the write goes (a declarator keeps no value; a statement is removed); then
   the program's scope is crawled. A list with every mention a member read but one unproved (a
   computed index, a read in a function inside, a read the write may not run before) is **kept**
   whole. The split's result is a fresh array of the parts, and an element read of an index
   below its length reads an own data element, so the reads run nothing and the call nothing
   but `split` ([Known Gaps](#5-known-gaps)).

Worked example (synthetic: a chained-key loop, the input `chained("plugins", 311)`, as
`inline-strings.test.js` builds its sources):

```js
// before, inside the outer function after `var d = "charCodeAt", y = "length",
// p = "fromCharCode"; var h = String;`
function two() {
  var s, o, i, c, e, x;
  s = "ŇīŞĹŐľō";            // each code the next character's code ^ this one's; the first ^ 311
  o = "";
  e = 0;                    // the key's start value: overwritten before any read
  i = 0;
  while (i < s[y]) {
    i || (e = 311);
    c = s[d](i);
    x = c ^ e;
    e = c;
    o = o + h[p](x);
    i++;
  }
  return o;
}
```

`two` mentions `d`, `y`, `p` and `h`, and the quiet prefix with each hot passes its write (the
body before it only declares functions): the four are known in `two`'s body (step 2). One run
evaluates the units from `var s, …` through the `while`; `return o` ends it. `s`'s write is a
string, but only the loop reads `s`, inside the run; the `while` last wrote `o` a string, read by
`return o`, outside: a result, `"plugins"`. Its decode, back from the `while`: `s = …`, `o = ""`
and `i = 0`; `e = 0` is no writer of a value the loop read, but `e` is read only inside the loop:
an unread write, it joins. Nothing outside the decode reads what it wrote, and `s`, `i`, `c`,
`e`, `x` are read nowhere after the run: the decode is dead. The output:

```js
// after this stage
function two() {
  var o;
  o = "plugins";
  return o;
}
```

The loop's `fromCharCode` call ran in the `while`, the result's own unit, so the result decodes
an encoding. The second host run of `fold-temporaries` folds `o` into its use, giving
`return "plugins";`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `decodeInlineStrings(ast, captures)` (`inline-strings.js`) | Steps 1 to 8 on each outer function of `ast`, in place. `captures` are [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s, naming the bound `call` and `bind` the quiet prefix reads. Then step 9. Returns the census `{ decoded, refused, lists: { decoded, kept } }`: the results written, those step 6 or step 7 refused, and the split lists written and kept (step 9). | `decode.js` |

From [`decode-string-tables`](decode-string-tables.md#3-implementation) it uses `findDecodes`
(steps 3 to 6, with `results: 'strings'`, whose decode applies step 5's encoding test), `constantsOf`, `outerFunctions`, `bodyStatement`,
`removeUnits` and `dropDeclarators` (step 8), and `quietPrefix` (step 2);
`dynamicScope` from [`host-names`](host-names.md#3-implementation).

| Component (`inline-strings.js`) | Step |
|---|---|
| `statementLists` | 1: the blocks on exit (inner first), the outer body last |
| `mentionsByFunction`, `knownIn` | 2: each function's own mentions of the constants; a list's known names as `findDecodes`' `known` entries (`{ name, value, from }`, `from` the statement index they are known from) |
| `decodeIn` | 3 to 7 per list through `findDecodes`, `overlaps` (7), then the writing (8); the quiet prefix computed once per constant (`clearOf`) |
| `writeResult` | 8: the result's unit as its one write |
| `knowledge` | 2: the constants, each function's mentions and `clearOf`, for `decodeIn` and again, afresh, for step 9 |
| `decodeSplitLists`, `splitParts`, `stringAt`, `unitWrite` | 9: the lists, the parts a call makes, an operand's string where the call runs, the unit write; `alwaysBefore`, `writesOf` and `writtenValue` from [`decode-string-recipes`](decode-string-recipes.md#3-implementation), `memberRead` from [`decode-string-tables`](decode-string-tables.md#3-implementation) |

- **Atomicity.** A result and its decode are written together or not at all
  ([F1](../../../decoding-method/rules.md#f1)); every list is decided on the tree as the stage found
  it, and the writing runs after all are decided. A refused result changes nothing.
- **Selection.** A result is selected by what its run computes and what code after the run reads,
  never by its loop's form, key or names ([F4](../../../decoding-method/rules.md#f4)); the order by
  the quiet prefix and the bound `call` and `bind` by the capture recovery's records
  ([D5](../../../decoding-method/rules.md#d5)).
- **Derived state.** The results are written through the path API; the unit removals edit the
  nodes and then crawl the program's scope once, so the declarators are dropped over fresh
  bindings ([F3](../../../decoding-method/rules.md#f3)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| A decode loop in any key form, its test holding the loop's flag and index writes (`while (!f ? void 0 : i++, f = 1, n = i, m = s[y], t = n < m, t)`), in a function or an outer block | the program; the loop structured by the slot program ([`lower-slot-program`](lower-slot-program.md)), its registers each their own web as the slot program writes them ([one per web](../switch/vm-switch-emit.md#variables-one-per-web)), the program's own names (the loop's flag) by [`split-temporary-webs`](split-temporary-webs.md) | decoded (steps 3 to 8) |
| The input a literal, or a chain of literals through temporaries (`v = "ȗȜȐȆ"; x = v + "ȞȖȝȇ" + …`) written in the loop's list before it | the program; the chain's temporaries those [`fold-temporaries`](fold-temporaries.md#5-known-gaps) leaves (a value read twice, or read past its use), its literals joined where they fold | in the decode |
| The input's name written elsewhere in its function too (`s = void 0`, `s = t`; synthetic, none on the sample) | the program; a variable the webs split leaves whole | the run reads the write before the loop; decoded where the earlier write cannot reach it (step 3) |
| A loop's result copied on (`__recovered_r_0_44 = __recovered_r_0_53_63; __recovered_r_0_9 = "Math";`) | the program; a copy `fold-temporaries` leaves | the copy is the result |
| Split literals with no loop (`__recovered_r_1_69_33 = "g"; __recovered_r_1_44_30 = __recovered_r_1_69_33 + "ro"`), copies of literals (`__recovered_r_3_3 = "clearColor"; i_2 = __recovered_r_3_3;`) | the program, its literals or the strings an earlier string stage wrote | no result (step 5); left to `fold-temporaries` |
| The constants `var d = "charCodeAt"; var p = "fromCharCode"; var y = "length";`, `h = String` in the outer body | the program | known (step 2) |
| `__recovered_r_60_22_31 = "canvas/2d/…/toDataURL"; __recovered_r_60_23_24 = "/"; __recovered_r_60_4_29 = __recovered_r_60_22_31[__recovered_r_0_37](__recovered_r_60_23_24);`, then `__recovered_r_60_22_32 = __recovered_r_60_4_29[0];` and the like, each part copied into a name used as a key or a value | the program, the joined string an entry [`decode-string-tables`](decode-string-tables.md) wrote, the operands' temporaries [`fold-temporaries`](fold-temporaries.md) leaves | the reads written as the parts, the split gone (step 9); the operands' writes left to `remove-unread-writes` |
| `Vl = "MT Extra$ZWAdobeF$…".split("$")`, iterated | the program | not a split list (step 9): kept |

## 5. Known Gaps

- The decode assumes that the global `String` and its `fromCharCode`, and a string's
  `charCodeAt` and `length`, are the built-ins. It also relies on the order proof that the
  captured `call` and `bind` are the built-ins, as the
  [tables'](decode-string-tables.md#5-known-gaps) decode does.
- A function that mentions a constant but can run before the quiet prefix passes its write knows
  no constant there, and keeps its loops. So does a loop whose input an earlier run may write (a
  refused statement in between), and a loop whose temporaries code after it reads.
- A string built from literals alone that `fold-temporaries` cannot take (a compound statement
  between a literal's write and its use, `a = "web"; if (c) n = 1; b = a + "gl"`) stays as its
  chain. This stage
  decodes only an encoding. This is a boundary pinned by a test, not coverage.
- A result whose decode overlaps one an inner list took (a copy of a block's result, written
  after the block) is refused, and the block's own result is written.
- Step 9 takes a string's `split` to be the built-in: an environment replacing
  `String.prototype.split` is not told apart (the tables' assumption of their built-ins). A list
  read inside a function the write's function makes is kept, although a read there may run only
  after the write: the step reads order in one function.

## 6. Source

[inline-strings.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/inline-strings.js), on
[string-tables.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/string-tables.js) (`findDecodes`,
the `strings` result kind, the unread writes in `decodeOf`) and
[getter-order.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/getter-order.js) (`quietPrefix`); called
by `decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after
`decodeStringRecipes`, with the captures `recoverBuiltinCaptures` returned
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[inline-strings.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/inline-strings.test.js)
decodes hand-built sources with `decodeFymodule` and runs each one against its original. Each
decoded string reaches the output folded into its use by the second host run. One test calls
`decodeInlineStrings` alone, so that the stage's own clean-up is read without the fold after it.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A fixed-key, a chained-key and a shifted loop in functions, and a fixed-key loop in an outer block | The four strings in their uses (`return "webdriver";`, `o = "toString";`), no loop, the chained start value gone, an unread write nothing read before kept, the loops' temporaries undeclared (steps 5 and 6) | "a loop over a literal is the string it decodes, in each key form" |
| A loop in the outer function's body | Decoded once, nothing refused | "a loop in the outer function's own body is decoded once" |
| An input built by a chain of concatenations | The string, the chain gone | "an input through a chain of concatenations is read" |
| A loop temporary read after the loop | Kept (step 6) | "a loop whose own temporary code after it reads stays" |
| A function run before the constants' write | Kept | "a function that can run before the constants are written keeps its loop" |
| An input an earlier write can reach (`if (f) s = …`) | Kept | "an input an earlier write can reach keeps its loop" |
| A chain of literals as sequence items, read twice | No result here; `fold-temporaries` folds it to `b = "webgl";` | "a string a chain of literals builds, with no loop, is left to the temporaries fold" |
| A chain of literals the fold cannot take (a compound statement between) | No result, the chain kept (a boundary) | "a chain of literals the temporaries fold cannot take is no string the inline stage decodes" |
| The stage alone: step 8's declarators | `var o, unread;`, `o = "webdriver";` (the loop's temporaries undeclared, the result's name and an unread write kept) | "the stage alone drops the declarators of the names its decode and result unit mentioned" |
| A split list read only by literal index; the same read by a name; the same read in a function inside | The parts in their uses and no `split`, census `lists` 1 decoded; the read by a name kept (counted kept); the read inside a function kept (counted kept) (step 9) | "a split list read only by literal index is its parts, and its write goes" |
| The sample's form: the string and separator through names, the key an outer constant written after the function; the same with the call that runs it before the constant's write | The parts, no split, the stage alone; the early call's list kept as written (no constant known), counted neither; through the whole decode no `split` (step 9) | "a split list through names and an outer constant key is its parts" |
| The fymodule sample | The axes of the [map's census](../../pipelines/fymodule.md#fixtures) | — (the sample stays local) |
