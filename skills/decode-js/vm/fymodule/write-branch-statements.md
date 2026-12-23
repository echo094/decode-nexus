# Write the branch statements

Pipeline stage: `write-branch-statements` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

The fymodule source packs a branch into an operator whose value nothing reads: `c && (a, b)` for
`if (c) { a; b; }`, `c || x` for `if (!c) x`, `c ? x : y` for `if (c) x; else y;`, most of them as
items of a state's comma sequence. [`lower-region-model`](lower-region-model.md) splits a sequence
that holds a transfer into its items as statements and leaves each item as it was written, so the
operators reach the output as whole statements. This stage writes each such statement as the
statements and `if`s it stands for.

It runs per lowered loop on the statements the backend writes for the region
([`frontend-driver`](frontend-driver.md) step 5.4), after [`fold-loop-flags`](fold-loop-flags.md)
and the backend. Both read the operators: the flag fold finds the flattening's own `F && update`,
and the backend writes a loop's test from the run before it only while that run is expressions
(`run-walk.js`). A branch written as an `if` before them would hide the flag and turn
`while (run, test) { … }` into `while (true) { … break; }`. A loop's test and a `for` update are
expressions, so the operators the backend places there stay.

## 2. Algorithm

1. **Walk the region's statement lists.** In the list the backend returns, and in every statement
   list and every lone branch or body inside its statements (blocks, `if` branches, loop bodies,
   `try` blocks and handlers, `switch` cases, labeled bodies), never entering a function or an
   expression.
2. **Take each packed branch.** A whole expression statement that is a `&&`, `||` or `?:` is
   replaced by the statements that run its expression (`asStatements`), by the form:

   | Form | Statements |
   |---|---|
   | `a, b, …` (an arm's) | each item's statements, in turn |
   | `a && X` | `if (a) X'` |
   | `a \|\| X` | `if (a') X'`, `a'` the negated test (below) |
   | `c ? X : Y` | `if (c) X' else Y'`; an empty `X'` gives `if (c') Y'`; both empty, `c;` |
   | a literal (not a template), or `void` of one | none |
   | anything else | the expression statement as it is |

   `X'` is `X`'s statements by the same table: one statement stands alone, more are a block, and
   an `if` standing alone is braced, so no `else` reads as belonging to the other `if`; a lone
   branch or body is written the same way. The negated test `a'` is `!x`'s operand `x` (an `if`
   reads only its test's truth), the inverse of an equality (`===` and `!==`, `==` and `!=`), else
   `!a`. `??` is left as it is.
3. **Keep the rest.** A plain sequence statement stays as written: the island reads find a fill's
   named words in its own sequence ([`decode-islands`](decode-islands.md)), and other readers take
   a statement's items as its units.

The value of each form is discarded at a statement's top, so each runs the same code in the same
order as the statements written for it: `&&` and `||` run `X` exactly when the `if` does, `?:`
runs one arm, a sequence its items in turn, and a literal runs nothing. A value position (a
declarator, an operand, an argument, a loop test) is never reached: only a whole statement is
taken, and an arm is one only inside a form already taken. The walk ends at the leaves of the
statements; the recursion of step 2 at the leaves of the expression.

The split itself (`outerStatements`) writes a transfer-bearing statement's outer form alone by the
same table: its items and arms each one expression statement as written.

Worked example, synthetic (`decode.test.js`): state 0 of a loop runs

```js
a && (log.push("and"), log.push(a)), !b || log.push("not"), a === b || log.push("ne"),
b ? log.push("then") : void 0, a && (b ? log.push("both") : log.push("only a")),
y = a && b, log.push(a ? 1 : 2), S = 1;
```

and the decoder writes

```js
if (a) {
  log.push("and");
  log.push(a);
}
if (b) log.push("not");
if (a !== b) log.push("ne");
if (b) log.push("then");
if (a) {
  if (b) log.push("both");else log.push("only a");
}
log.push(a ? 1 : 2);
log.push(a && b);
```

`y = a && b` and `a ? 1 : 2` hold values and stay; `y` is later folded into its one read
([`fold-temporaries`](fold-temporaries.md)). A flag the fold keeps stays in the loop's test,
`while (F && i++, F = 1, i < list.length)`.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `writeBranchStatements(statements)` | The list with each packed branch written by `asStatements`, at every depth (steps 1 to 3); the lists inside are rewritten in place. | `loop-lowering.js` |
| `asStatements(expression)` | The statements that run `expression`, whose value is discarded, by step 2's table at every level; the nodes are `expression`'s own. | `statement-forms.js` |
| `outerStatements(expression)` | The statements of `expression`'s outer form alone, its items and arms each one expression statement. | `lower.js` |

Components (`statement-forms.js`): `packedBranch` (step 2's test), `writeInside` (step 1),
`written` (the table, each item and arm written by a given function), `ifOf`, `negated`,
`branchBody`. `LoopLowering.replacement` applies `writeBranchStatements` to
`emitVmSwitchRegion`'s statements.

It refuses nothing. The census's `packedBranches` axis counts the whole expression statements that
are a `&&`, `||` or `?:` ([`fymodule-census.mjs`](../../pipelines/fymodule.md#fixtures)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| A state's items `c && X`, `c \|\| X`, `c ? X : Y`, with sequences in their arms | the fymodule source, split by [`lower-region-model`](lower-region-model.md) | written as statements and `if`s |
| Such a statement anywhere in a lowered loop's statements | the fymodule source | the same |
| `F && update` the backend placed in a loop's test | the fymodule flattening of a `for` loop, a flag [`fold-loop-flags`](fold-loop-flags.md) kept | stays: a test is no statement |
| A plain sequence statement | the fymodule source | stays |

## 5. Known Gaps

- A packed branch outside any lowered loop (in the program's or a function's own statements, in a
  switched loop, in an island program) stays as written.
- `a ?? X` stays.

## 6. Source

[statement-forms.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/dispatcher/statement-forms.js); the call in
`LoopLowering.replacement`, [loop-lowering.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/loop-lowering.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A state's sequence of `&&` (a sequence arm), `\|\|` (on `!b` and on `===`), `?:` (a literal arm), a `?:` inside `&&`, values beside them; a plain sequence statement; a `&&` inside an `if` | Each branch an `if`, its arms' items statements, the nested `if` braced; the values and the plain sequence as written; the nested `&&` an `if`; no packed branch left | `decode.test.js`, "a state's packed branches are written as statements and ifs, its values and sequences kept" |
| A flag the fold kept | Stays in the loop's test as the backend wrote it | `loop-flags.test.js`, "a flag a nested function writes is kept as it is" |
| The real outer layer | `packedBranches` in the census | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
