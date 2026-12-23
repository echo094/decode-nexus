# Fold the parseInt literals

Pipeline stage: `fold-parse-int-literals` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

fymodule writes many of its numbers as a call through an alias of the global `parseInt`: the outer
function's first `var` declares `i = parseInt`, and a number such as 100 is written
`i("1100100", 2)`, in radix 2, 8, 10 or 16 or with no radix. The calls stand in host code and as
words of the bytecode islands' fills. This stage writes each such call as the number it returns,
so later stages read a literal where the program has a constant: the islands' bytecode words,
their fetch arithmetic, the host's operands.

It runs on the source's syntax tree before every other stage and changes it in place. A call is
folded only when its alias is proved to hold `parseInt` whenever the call runs and both arguments
are literals; a call on data (`i(v[4], 16)`) stays as it is, and so does every call of an alias
that is not proved. Nothing of the program runs: the decoder computes `parseInt` on the two
literals itself.

## 2. Algorithm

1. **The global.** The program's occurrences of the free name `parseInt` (those no scope of the
   program redeclares, read by [`host-names`](host-names.md)) are the global's. If any of them is
   written or declared (a top-level `var parseInt`, `function parseInt`, an assignment), the name
   is not the global's and there is no alias.
2. **The aliases.** An alias is a `var` declarator `name = parseInt` whose initializer is one of
   the global's occurrences. Its owner is the function around it, or the program.
3. **Prove the alias** holds `parseInt` at every call; the first failure refuses it:
   1. **Set before anything runs** (`parse-int-alias-late`). The declaration is the owner's first
      statement, every declarator before it initializes with nothing that runs code (none, a
      literal, a name, `void <literal>`), and the owner's parameters are plain names (a default
      runs before the body). A call through the name can then only run after the alias is set:
      function declarations are hoisted, but nothing calls them before the first statement.
   2. **No hidden write** (`parse-int-hidden-write`). The program holds no `with` statement and no
      direct `eval` call: either can write the name where no occurrence shows it.
   3. **Never written again** (`parse-int-alias-written`). No occurrence of the owner's binding
      other than the alias's own declarator is a write: an assignment's target, an update, another
      declarator, a `for-in`/`for-of` head, a pattern, a function or class declaration's name.
      Occurrences under a scope that redeclares the name are another binding and are not read.
4. **Fold the calls.** For each occurrence of a proved alias that is a call's callee: when the
   call has one string-literal argument, or a string literal and a number literal, its value is
   `parseInt(string, radix)` computed by the decoder; a finite value replaces the call (a negative
   one, or `-0`, as `-<n>`). Any other call is kept: a non-literal argument, a third argument, or a
   `NaN` result.

The fold preserves behaviour: at every folded call the callee is proved to be `parseInt`, and
`parseInt` of two literals has no effect and one result, which the literal now gives. The alias's
declaration and its other calls stay.

Worked example, synthetic (`parse-int-literals.test.js`):

```js
!function () {
  var zn = void 0, i = parseInt, k = null;
  var words = [];
  words.push(1, i("1100100", 2), i("13", 8), i("ff", 16), i("42", 10), i("7"), i("-12", 10));
  function read(j) { return words[j * i("100", 2) % words.length]; }
}();
```

The alias `i` is set by the IIFE's first statement after two inert declarators, and nothing
writes `i` again; `read`'s call is the same binding. The output:

```js
words.push(1, 100, 11, 255, 42, 7, -12);
function read(j) { return words[j * 4 % words.length]; }
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `parseIntLiterals(ast)` | Reads without changing: `{ sites, kept, refusals }` (below). | `foldParseIntLiterals`, `scripts/fymodule-census.mjs` |
| `foldParseIntLiterals(ast)` | Replaces every site's call by its number, in place; returns `{ folded, kept, refusals }`. | `decode.js` |

```js
{
  sites: [{ call, parent, key, index, value }], // parent[key] (at index when a list) is the call
  kept,                                         // calls of proved aliases left as they are
  refusals: [{ code, name, line }],             // one per unproved alias
}
```

Components (`parse-int-literals.js`): `aliases` (steps 1 and 2), `unproved` (step 3, with
`inert`, `redefines` and `dynamicScope`), `literalValue` and `numberNode` (step 4). Occurrences and
which of them write come from [`host-names`](host-names.md), read from the tree as it is.

**Atomicity.** Every alias is proved before any call is replaced, and a refused alias is left
whole. The stage throws nothing: a refusal is a record, not the protocol of
[`decline.js`](../../pipelines/vm-switch.md#refusals). It caches no binding, so the stages after it
read the folded tree afresh ([F3](../../../decoding-method/rules.md#f3)).

### Refusals

| Code | When |
|---|---|
| `parse-int-alias-late` | the alias is not set by the owner's first statement, code may run before it, or a parameter has a default |
| `parse-int-hidden-write` | the program holds a `with` statement or a direct `eval` call |
| `parse-int-alias-written` | another occurrence of the alias's binding writes it |

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `i("<digits>", radix)`, radix 2, 8, 10 or 16, or `i("<digits>")`, through `var i = parseInt` in the outer function's first statement | the fymodule literal form (inferred step, [map](../../pipelines/fymodule.md#inferred-steps)) | folded |
| The same calls as words of the islands' bytecode fills | the literal form, applied after the islands were compiled | folded; the fill is then all number literals |
| `i(<data>, 16)`, `i(<data>)` | the program's own parsing | kept |
| Inner functions that declare their own `i` | the same program | another binding, not read |

## 5. Known Gaps

- Only an alias set by its owner's first statement is proved; one set later, even with nothing
  that could call it before, is refused.
- A `with` or direct `eval` anywhere refuses every alias, though most of the program cannot reach
  the name through it.

## 6. Source

[parse-int-literals.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/parse-int-literals.js). Called by
`decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) right after the
parse, before `inline-wrappers`.

## 7. Fixtures

[parse-int-literals.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/parse-int-literals.test.js)
decodes hand-written sources in the fymodule template and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Literal calls in every radix, in host code and a nested function | Folded to their numbers, negative included | "literal calls through the alias fold to their numbers, in every radix" |
| A call on data; a nested function redeclaring the name | The data call kept; the inner binding untouched | "a call on data stays, and a nested function that redeclares the name is not the alias" |
| The alias written again | Refused, `parse-int-alias-written`; nothing folded | "an alias written again is refused and left as it is" |
| The alias set after code that runs | Refused, `parse-int-alias-late` | "an alias set after code that runs first is refused" |
| A parameter default | Refused, `parse-int-alias-late` | "a parameter default runs before the body, so the alias is refused" |
| `with`, direct `eval` | Refused, `parse-int-hidden-write` | "with or a direct eval anywhere refuses the alias" |
| A program declaring `parseInt` | No alias; nothing folded | "a program that declares parseInt itself has no alias of the global" |
| A third argument | Kept | "a call with an extra argument stays" |
| The real target | Every literal call folded, the data calls kept, no alias refused | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
