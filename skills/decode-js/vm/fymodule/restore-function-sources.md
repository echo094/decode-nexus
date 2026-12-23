# Restore the function sources

Pipeline stages: `record-function-sources`, `restore-function-sources`
([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

The fymodule source reads one of its own functions as text. The outer function writes
`__recovered_r_0_5 = function Mn(p, zn, E, V, G, En) {…}`, the dispatcher every entry point calls, and other
functions read it three ways: the number of lines of `__recovered_r_0_5.toString()`, a hash of `__recovered_r_0_5 + ""`, and
a random 69-character slice of `"" + __recovered_r_0_5`. Each result goes into the token. In the input that text
is the function's one-line source. Every stage that rewrites the function changes it, and so does
printing the tree. Decoded and unrestored, the line count reads the decoded function's many lines
where the input's one, and the hash and the slices read the decoded code.

This transform keeps those reads as the input's. Before the first stage it records each function
of the input with its source text. After the last stage it writes each read of a name's function
as text as that recorded text, where the name is proved to hold that function when the read runs.
Each text is written once, as a string literal declared by the outer function's first statement,
`var _recovered_r_0_5_source = "function Mn(p,zn,E,V,G,En){…}";`, and the reads read that name:
`__recovered_r_0_5.toString().split("\n").length` becomes `_recovered_r_0_5_source.split("\n").length`, and the program
computes 1 again.

A read is restored only where its result is certain. A read that may run before the write, a name
written more than once, a function whose own members are written, a function a stage made, and an
outer function whose parameters run code keep the name.

## 2. Algorithm

1. **Record.** Right after the parse, before any stage, each function node of the tree (a
   declaration, an expression, an arrow, a method) is mapped to `source.slice(start, end)`. This
   is the text a fresh engine's `Function.prototype.toString` returns for it. The map is keyed on
   the node itself, so only nodes the input holds have a text. A node a stage creates or copies
   has none, even where it carries the input's offsets, with one exception: each function the
   slot program writes anew for a frame takes the text recorded for the input function that frame
   lowered (`decodeFymodule`, from [`writeSlotProgram`](lower-slot-program.md#3-implementation)'s
   `functions`), since the program reads that function as the input's text.
2. **The reads.** After every other stage, each referenced name `x` in each outer function with a
   block body, no `with` or direct `eval` (`dynamicScope`) and only plain names as parameters is a
   text read in one of two forms:
   `x.toString()` (`x["toString"]()` too) with no arguments, or `x + "s"` / `"s" + x` with a string
   literal `"s"`. Only names a write gives a function count: a function declaration, or a
   declarator or assignment whose value is a function.
3. **The text it holds.** The read takes the recorded text when every condition holds:
   - no reference of `x` is the object of a member that is assigned, updated or deleted, since
     the function could then carry its own `toString` or `valueOf`;
   - for a declaration: no other write of the name, and the declaration has a text. A declaration
     is made before any code of its scope runs, so every read sees it;
   - otherwise: exactly one write, a declarator with a value or `x = …` (`oneWrite`); the value is
     a node with a text; the write stands in a statement of a statement list that always runs it
     (`writingStatement`); and the string-name fold's order proof passes the read
     (`WriteOrder.before`, step 2 of [`fold-string-names`](fold-string-names.md#2-algorithm)):
     a later statement of the list, a later item of the write's sequence, or the outer function's
     own name written before its quiet prefix with the name hot ends.

   Any other read of such a name, and every read in an outer function with a parameter default
   or pattern, is counted as kept: those run before the body's first statement, where step 4
   declares the text.
4. **Write.** Each distinct text gets one name, unique in the program (Babel's `generateUid` on
   the first name read as it, plus `_source`: `_recovered_r_0_5_source`). The outer function's body gains a
   first statement, one `var` declaring each name with its text as a string literal. A
   `toString()` call is replaced whole by the name. In a `+` with `""`, the whole sum is replaced.
   With another string, only `x` is replaced, so the sum still joins the text. Then the program's
   scope is crawled again.

   The declaration runs before anything else in the outer function, so it holds the text at every
   restored read: each runs after the function's write, which stands later in the same body, or,
   for a declaration, in code the body runs.

Each restore keeps what the program computes: with `Function.prototype.toString`, `valueOf` and
`Symbol.toPrimitive` as the language defines them, `x.toString()` and `x + "s"` give the
function's source text, and that is the recorded text. The read no longer calls
`Function.prototype.toString`, so a page that replaced it is no longer observed at these reads
([F9](../../../decoding-method/rules.md#f9)). That is the boundary this stage accepts. Code
outside the script reaches it only through names: the globals it writes, the keys of the object
it registers, and the own names of the functions it hands out (`Mn`, `bound Mn`). The decode
changes none of those, so what outside code can call or replace stays the same. The boundary
holds only while no stage changes such a name.

Worked example, synthetic (`function-sources.test.js`), input written on one line:

```js
(function(){var g;
  function take(){return [g.toString().split("\n").length,g+"",""+g,(g+"x").length]}
  g=function Mn(a){return a+1};   // the one write, before take() runs
  RESULT=take()})();
```

The output prints `g`'s function on three lines and starts the outer function with
`var _g_source = "function Mn(a){return a+1}";`. The four reads become
`_g_source.split("\n").length`, `_g_source` twice, and `(_g_source + "x").length`. The decoded
program returns the input's `[1, …, …, 27]`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `recordFunctionSources(ast, source)` | Step 1. Returns a WeakMap from each function node of `ast` to its slice of `source`. Called right after the parse, before any stage changes the tree. | `decode.js` |
| `restoreFunctionSources(ast, texts, captures)` | Steps 2 to 4 in each outer function of `ast` with a block body and no `with` or direct `eval`, in place: the reads replaced by the texts' names, one `var` of them the outer function's first statement; crawls the program's scope after a restore. `texts` is `recordFunctionSources`'s map; `captures` are [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s, for the quiet prefix. Returns `{ restored, kept }`: the reads written as text, and the reads of a name given a function that were not. | `decode.js` |

Components (`function-sources.js`): `textRead` (step 2's forms, with the node to replace),
`holdsAFunction` (which names count), `memberWritten` and `textAt` (step 3), `restoreIn` (steps 2
to 4 per outer function: the parameter check, the names, the declaration). The order proof is `WriteOrder`, with `oneWrite` and
`writingStatement`, exported by `string-names.js` ([`fold-string-names`](fold-string-names.md#3-implementation)).

The two stages bracket the decode in `decodeFymodule`: the record runs on the freshly parsed tree, the
restore after `settleAfterUnread`, when the reads are names. Earlier, the reads lie behind slot
arrays and string tables (`l[5]`, `x[__recovered_r_0_44]()`), and the order proof needs those names. The node
must stay the same object from the parse to the restore: a stage that replaced it would leave its
reads kept, and the census would count them.

It refuses nothing. The census reads `functionSources`
([`fymodule-census.mjs`](../../pipelines/fymodule.md#fixtures)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `__recovered_r_0_5 = function Mn(…) {…}` in the outer function's body; `__recovered_r_0_5.toString()`, `__recovered_r_0_5 + ""`, `"" + __recovered_r_0_5` in its functions | the fymodule source, the name written by [`lower-slot-program`](lower-slot-program.md) and the reads' member names by the string stages | restored where the quiet prefix passes the write |
| `v + ""` on a function a nested function writes, read to see whether `Function.prototype.toString` calls a hooked `call` | the fymodule source, its function out of a lowered loop | kept: its node carries no text, or the order proof fails. The read's value is unused; its call is the probe. |
| A function node copied or created by a stage | ours (loop lowering, island programs, merged-function splits) | no text: its reads are kept |

## 5. Known Gaps

- A text read in another form (`String(x)`, a template literal, `Function.prototype.toString.call(x)`)
  is neither restored nor counted.
- A read through a value that is not a name (`a.caller + ""`, `n.f + ""`) is neither restored nor
  counted: which function it holds is decided at run time.
- A function a stage copied has no text, so its reads keep the decoded text.
- An outer function with a parameter default or pattern keeps every read.

## 6. Source

[function-sources.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/function-sources.js); the order
proof in [string-names.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/string-names.js); the calls in
`decodeFymodule`, [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| An outer function's name written a function, read as `toString()`, `x + ""`, `"" + x` and `x + "x"` by a function run after the write | The text declared once, first in the outer function; each read its name; the decode runs as the input | `function-sources.test.js`, "an outer function's name read as text by a function run after its write reads the input's text" |
| The same, a function reading it called before the write | Kept | `function-sources.test.js`, "a read a function called before the write runs keeps the name" |
| The name written two functions, read after each write | Kept | `function-sources.test.js`, "a name written two functions keeps its reads" |
| The function's own `toString` written | Kept | `function-sources.test.js`, "a function whose member is written keeps its reads" |
| A slot-held function the slot program lowers as a frame and writes anew, read as `toString()` | The input's text | `function-sources.test.js`, "a function the slot program writes anew, a frame, read as text reads the input's text" |
| A declared function read as text | Each read the input's text | `function-sources.test.js`, "a declared function read as text reads the input's text" |
| An outer function with a parameter default | Kept | `function-sources.test.js`, "an outer function whose parameter has a default keeps its reads" |
| The real outer layer | `functionSources` in the census | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
