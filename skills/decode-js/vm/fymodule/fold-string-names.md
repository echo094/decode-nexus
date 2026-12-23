# Fold the string names

Pipeline stage: `fold-string-names` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

The fymodule source reads most of its strings through a name written once: the outer function
writes `__recovered_r_0_27 = "length"`, `__recovered_r_0_43 = "function"` near its end, before
its first call that runs the program, and every function reads `x[__recovered_r_0_27]`,
`typeof x === __recovered_r_0_43`; a function writes its own
`K = "slice"` in a block and reads `x[K]` after it. Once the string stages have written those
values as literals, this stage writes each such read as the string, where the reader of the
decoded program sees it ([M2](../../../decoding-method/rules.md#m2): a hidden value is residue where
it is used):

- a **member key** always, as its string: `x["length"]`, which the driver's `write-member-names`
  ([`frontend-driver`](frontend-driver.md)) then writes as `x.length`. A source names the property
  where it reads it.
- **any other read** (an operand, an argument, a copy's source) when the string is a **built-in
  name**, a global, a member or an event of the environment or a `typeof` result, which a source
  writes as a literal: `typeof x === "function"`; or when the name is **read once**.

A string of the program's own read in several places (an error-report URL, a base64 alphabet, a
callback's name) keeps its name: the variable its source most likely had. The writes stay for
[`remove-unread-writes`](remove-unread-writes.md), which drops each once nothing reads its name.

A read folds only where the name is proved to hold its string when the read runs: a read before
the write would read `undefined`, a different property or value.

## 2. Algorithm

1. **The names that hold a string.** Each `var`, `let` or `const` binding with exactly one write,
   a declarator with a value or `name = …`, whose value is a string literal, or a name that holds
   a string at that write (a copy, `P = l` with `l = "push"`; step 2 decides "holds" for the
   copy's read of `l`). Its statement `S` is the statement of a statement list, in the function
   that declares the name, which always runs the write (`alwaysWrites` of
   [`decode-string-tables`](decode-string-tables.md): a declarator of a `var` statement, or an
   assignment its expression always evaluates), or none: a write in an arm of `?:`, `&&` or `||`
   has none. Babel records `delete name` as a write, so a name deleted anywhere has no one write
   and is never folded.
2. **Where a name holds it.** A read of the name, from the write's statement `S` in list `L`:

   | Read | Holds when |
   |---|---|
   | in a later item of the sequence or declaration whose item is the write | always, wherever the write stands (`K = "x", y[K]`, `var K = "x", y = o[K]`, `c ? 0 : (K = "x", y[K])`): the items run in order |
   | under a later statement of `L` | `S` exists and no function declaration lies between the read and `L` |
   | anywhere else, the name the outer function's own and `S` a statement of its body | `S` comes before the outer function's quiet prefix with the name hot ends (`quietPrefix`, step 7 of [`decode-string-tables`](decode-string-tables.md)) |
   | anywhere else | never |

   A declared function is made where its block or function starts, before `S` runs, so a read
   inside one can run before the write; a function expression in a later statement is made after
   it. The quiet prefix covers the reads in the outer function's functions: before `S`, no
   statement runs a function that mentions the name, hands one to code that could, or reads the
   name itself (a bind through the captured `call` and `bind` runs nothing), so no read runs
   before the write.
3. **Which reads fold.** A computed member key (`x[K]`, `x?.[K]`, read or written) reading such a
   name folds wherever the name holds its string. Any other read of the name (Babel's referenced
   identifier) folds where the name holds its string and either the string is in the built-in
   list (step 5) or the name is read in one place. A callee (`K()`, `new K()`, `K?.()`) or a tag
   (``K`…` ``) never folds: a string is no function, and the call would throw another message.
4. **The places a name is read** are its reads in the tree as it stands, plus the member keys an
   earlier run of the stage wrote as strings, each recorded on the name's write: a key folded
   is still a place the string is read, so a string read as a key and as an argument keeps its
   name at the argument once the key is the string. A read a later stage removed (a copy nothing
   read) is no longer a place.
5. **The built-in list** is the decoder's `builtin-names.js`, kept by hand in four groups: the
   eight `typeof` results, and the globals, members and events of the environment that a decoded
   sample showed read in several places through a name. A name enters on demand, when a decode
   shows it and it names something of the environment; a string the program makes up stays out
   though it matches some member's name (the sample's `"unknown"`, a default value, and `"test"`,
   an event type it dispatches to itself).
6. **Write the reads.** A key is written as the string literal, `x["name"]`: this stage does not
   choose the spelling, which `write-member-names` owns for every stage. Another read is replaced by the string literal; a shorthand object property
   (`{ K }`) becomes `{ K: "…" }`.
7. **Settle.** The stage runs once after the fold after the strings, and again in each round of
   the driver's settle loop, after its host fold: the source writes some keys through a name
   (`(Tn=Dl)[Dn=K]=on`), and the unread stage reduces such a key, its name read by nothing, to the
   bare read (`__recovered_r_60_20[en]`), which only a run after it can fold; and the unread stage removes copies
   nothing reads, which leaves a name read once. The rounds end when no fold changes anything.

Each fold keeps behaviour: where the name holds the string, the read and the literal give the same
value, and neither evaluates code. A callee keeps the name, so a call throws as before. Nothing
else changes until the unread stage drops the writes nothing reads.

Worked example, synthetic (two cases of `string-names.test.js` joined):

```js
(function () {
  var l, P, F;
  function take(list) {
    var out = list[K]();        // run after the writes: K, N, P hold their strings
    out[P](list[N]);
    return out[J](d);           // d is read twice, here and as the key below
  }
  function kind(x) {
    return typeof x === F;      // F holds "function", a built-in name
  }
  var K = "slice", N = "length", J = "join", d = "a-b";
  l = "push";
  P = l;                        // a copy: l holds "push" in this later statement
  F = "function";
  RESULT = [take([1, 2, 3]), { "a-b": 4 }[d], kind(kind)];
})();
```

The decoder's output reads `list.slice()`, `out.push(list.length)`, `{…}["a-b"]` and
`typeof x === "function"`; `out.join(d)` keeps `d`, a string of the program's own read in two
places. The writes of `K`, `N`, `J`, `l`, `P` and `F` go with the unread writes, `d`'s stays.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `foldStringNames(ast, captures)` | Steps 1 to 6 in each outer function of `ast` with a block body and no `with` or direct `eval` (`dynamicScope`), in place; crawls the program's scope after a fold. `captures` are [`recoverBuiltinCaptures`](recover-builtin-captures.md#3-implementation)'s, for the quiet prefix. Returns `{ names, folded, kept, reads }`: the names with a read folded, the keys folded, the keys reading a name that holds a string where it was not proved to, and the other reads folded. | `decode.js` |
| `builtinName(value)` (`builtin-names.js`) | Whether `value` is in the built-in list (step 5). | `string-names.js`, `scripts/fymodule-census.mjs` |
| `oneWrite(binding)`, `writingStatement(write, binding)` | Step 1's write: the path of the binding's one write (a declarator with a value or `name = …`), and the statement of a statement list in the declaring function that always runs it; each null where there is none. | `function-sources.js` |
| `WriteOrder` (`new WriteOrder(outer, captures)`, `before(binding, { statement, write }, at)`) | Step 2's table for any one write, whatever its value: whether the write runs before the read `at`; `statement` null where none always runs the write, which leaves the first row. `clearOf(binding)` is the quiet prefix per name, computed once. | `function-sources.js` ([`restore-function-sources`](restore-function-sources.md)) |

Components (`string-names.js`): `oneWrite` and `writingStatement` (step 1), `WriteOrder` (step 2's
table, with `laterInList` and `laterItem` for its first two rows), `StringNames` (per outer
function: `valueOf`, a name's string and writing statement, memoized and guarded against a copy
cycle; `holds`, `WriteOrder.before` on that write; `readsOf`, step 4's count), `memberKey` and
`valueRead` (step 3's two kinds of read), `foldIn` (steps 3 and 6). `settleAfterUnread` in
`decode.js` runs `foldStringNames` in each round (step 7), sums its keys and reads as `keys` and
`reads`, and goes on while either moved.

- **The recorded keys.** Each key written as a string adds one to `extra.fymoduleFoldedKeys` on the
  name's write node, the record step 4 reads in later runs. It lives as long as the write; once
  the unread stage removes the write, nothing reads the name.
- **The list.** `builtin-names.js` holds four arrays, `TYPEOF_RESULTS`, `GLOBALS`, `MEMBERS` and
  `EVENTS`, joined into one set. A name is added to its group by hand, with the decode that showed
  it; the census axis `stringNameReads` and its `shared` reads are where a missing one shows.
- **Derived state.** After a fold the program's scope is crawled again, so the bindings'
  references are what a fresh parse gives ([F3](../../../decoding-method/rules.md#f3)).

It refuses nothing. The census reads `names` (the stage's first run) and `afterUnread.keys` and
`afterUnread.reads`; the output axes `stringNameKeys` (the member keys still reading a name written
once a string literal) and `stringNameReads` (the other reads of such a name, `{ builtin, once,
shared }` by its string: the first two still hidden, `shared` the program's own names)
([`fymodule-census.mjs`](../../pipelines/fymodule.md#fixtures)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `__recovered_r_0_N = "…"` in the outer function's body, read as `x[__recovered_r_0_N]` and as `typeof x === __recovered_r_0_N` by its functions | the fymodule source, its values written by [`decode-string-tables`](decode-string-tables.md) and the string stages after it | folded where the quiet prefix passes the write: every key; another read by step 3 |
| `__recovered_r_0_26 = __recovered_r_0_15`, a copy of such a name | the fymodule source | a name holding the same string |
| `K = "…"` in a function's block, read after it in the block | the fymodule source, a state's sequence written as one statement per item by the state walk (`outerStatements`): [`lower-slot-program`](lower-slot-program.md#statements) in the slot program's loops, [`lower-region-model`](lower-region-model.md) in a loop the loop lowering writes; or an island program's register, as [`decode-islands`](decode-islands.md) writes it | folded in the block's later statements |
| `x[t = K]`, `t` read by nothing | the fymodule source (`(Tn=Dl)[Dn=K]=on`) | folded in the settle rounds, once the unread stage leaves `x[K]` |
| `D = K`, `D` read by nothing, beside one other read of `K` | the fymodule source | the copy goes with the unread writes; `K`'s one read folds in the next round |
| `v = c ? [255] : (K = "platform", … K in o …)`, the write in an arm, read in the arm's later items | the backend's [conditional values](../switch/vm-switch-values.md#conditional-values), from the slot program | the arm's later reads folded; a read after the `?:` keeps the name |
| `x["slice"]`, a temporary read once folded by [`fold-temporaries`](fold-temporaries.md) before this stage | ours | not this stage's: a literal key, spelled by `write-member-names` as this stage's own are |

## 5. Known Gaps

- A read of a name with more than one write keeps the name, and so does one with its write in a
  branch the statement may skip, but in a later item of the write's own sequence.
- A name the outer function's functions read whose write the quiet prefix does not pass keeps the
  name.
- A literal this stage writes after an earlier stage that reads literals has run stays as written:
  `i(hex, 16)`, `hex` read once, becomes `i("1f", 16)` after `fold-parse-int-literals` has passed,
  and a folded built-in read as a member (`"slice"[0]`) is not evaluated.
- A built-in name not yet in the list keeps its name where it is read in several places, among
  the census's `shared` reads, until a decode shows it and it is added.

## 6. Source

[string-names.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/string-names.js) and its list
[builtin-names.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/builtin-names.js); the calls in
`decodeFymodule` and `settleAfterUnread`,
[decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The outer function's names and a copy, read as keys by a function run after their writes; a key whose string is no identifier; a name read as a key and as an argument | Each key the property, `x["a-b"]` for the non-identifier; the argument keeps the name though the key is folded first; the writes nothing reads gone | `string-names.test.js`, "an outer function's names read as keys by its functions are the names, the writes gone" |
| The same, a function reading them called before the writes | The keys keep their names | `string-names.test.js`, "a key whose name a function called before the write reads keeps the name" |
| A function's names written in a block, read in its later statements and in a function declared in it | Folded in the later statements; the declared function keeps the name | `string-names.test.js`, "a function's own name written in a block is the name in that block's later statements" |
| Reads in a later item of the write's sequence and declaration | Folded | `string-names.test.js`, "a name written by an item of a sequence is the name in the sequence's later items" |
| A name written in an arm of `?:`, read in the arm's later items and after the `?:` | Folded in the arm; the read after it kept | `string-names.test.js`, "a name written in a conditional's arm is the name in the arm's later items only" |
| A name written twice | Kept | `string-names.test.js`, "a name written twice keeps its keys" |
| `o[t = K]`, `t` unread; `K` a string of the program's own also read twice | The key folded in the settle rounds; the other reads keep `K` | `string-names.test.js`, "a key the unread writes leave reading the name is the name" |
| A built-in name read in three places (`typeof x === F`, `!==`, an array element) | The string in each; the name gone | `string-names.test.js`, "a built-in name read in several places is the string in each" |
| The same reads of a string of the program's own | Kept | `string-names.test.js`, "a string of the program's own read in several places keeps its name" |
| A built-in name read by a function called before its write | Kept | `string-names.test.js`, "a read a function called before the write makes keeps the name" |
| A built-in name called | Kept; the call throws a `TypeError` as before | `string-names.test.js`, "a built-in name read as a callee keeps the name" |
| A string of the program's own read once, beside a copy nothing reads | The copy goes, then the read is the string | `string-names.test.js`, "a copy nothing reads is no place a string of the program's own is read" |
| The real outer layer | `stringNameKeys` 0 and `stringNameReads.builtin` 0 in the census | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
