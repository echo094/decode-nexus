# Split the temporaries into their webs

Pipeline stage: `split-temporary-webs` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch, after [`lower-slot-program`](lower-slot-program.md) and before the host run of
[`fold-temporaries`](fold-temporaries.md).

## 1. Target

The fymodule program's variables and its three-address temporaries were laid out by one allocator:
an expression is split into steps, each step's value written to a slot or to a named local of the
same pool (`v[70] = v[39][l[27]], v[71] = v[43] < v[70]`), and a slot or a local free again holds an
unrelated value further on. The slot program writes each slot as a register, one variable per
web; a named local of the pool is host code there, and one variable still holds its values in
turn.

This stage splits each variable no nested function reaches into one variable per **web**: the
writes and reads that reaching definitions join. A read and every write that can reach it are one
web; two webs share no read, so each can have a name of its own, and a write no read sees is a web
of its own too. Later stages then read a name as one value: the string recipes follow a name to its
one write and through every mention of it ([`decode-string-recipes`](decode-string-recipes.md)),
and a write no read sees, alone under its name, is removed by
[`remove-unread-writes`](remove-unread-writes.md):

```js
function f(a) {             function f(a) {
  var x;                      var x, x_2;
  x = a + 1;                  x = a + 1;
  g(x);                       g(x);
  x = "s" + a;                x_2 = "s" + a;
  return x;                   return x_2;
}                           }
```

A value carried around a loop, or one a branch may overwrite before a join reads it, is one web and
stays one variable. A variable a nested function reads or writes is never split: its writes and
reads are not ordered by the function's flow. The webs are the input of the first host run of
[`fold-temporaries`](fold-temporaries.md) (a temporary written once and read by its use, the first unit after
it that mentions it, folds into its read); this stage folds nothing.

The backend's variables, those the program driver's record names (`excluded`), are one variable
per web already ([variables](../switch/vm-switch-emit.md#variables-one-per-web)) and are left out
([D5](../../../decoding-method/rules.md#d5)). A switched loop the stage meets (one the slot program
did not lower) is one node of the flow: its control runs through the state its cases write, which
the plain statements do not show, so every candidate it names keeps its name.

## 2. Algorithm

The stage walks the program; at each function with a body it takes the candidates, then builds the
function's flow graph and splits.

1. **Candidates.** A function's candidates are its `var` names, its body's `let` names and, when
   every parameter is a plain identifier and the function's own code reads no `arguments` (which
   aliases them), its parameters; minus the names in `excluded` and the state of each switched loop
   in it. A `let` counts when its declaration is a statement of the function's body itself, every
   declarator a plain identifier, and neither an earlier statement of the body nor an initializer of
   the declaration mentions its names: nothing can then read the name before the declaration runs
   (the read that throws), and its scope is the function's, as a `var`'s is. It holds `undefined`
   from its declaration on, as a `var` does from the start, and no event comes before it, so the
   graph reads it as a `var`. A `let` of an inner block, and every `const`, stay out. Occurrences
   are the function's binding of each name, read with [`host-names`](host-names.md). A name stays
   out when an occurrence lies in a nested function, or when it takes a position the flow graph does
   not follow: in a pattern, as the target of a logical assignment (`&&=`, `||=`, `??=`), as a
   `for…of` target, or as a function declaration's name. A function holding a `with` or a direct
   `eval` anywhere is refused (`webs-dynamic-scope`).
2. **Tag.** Each candidate occurrence gets the tag `extra.fymoduleWebOrigin`, pointing at itself: the
   flow graph counts an identifier as an event by it. Every candidate a switched loop of the
   function names leaves the split.
3. **Flow graph.** One node per event (a read or a write of a candidate), in evaluation order,
   from the function's entry; edges follow every path control may take. The graph may hold a path
   the program never takes, never miss one: an extra path only joins webs, a missing one could
   split a web.
   - Expressions: operands in evaluation order; `x = e` reads `e`, then writes `x`; `x op= e` and
     `x++` read, then write; `&&`, `||`, `??`, `?:` and optional chains branch where they
     short-circuit; a nested function holds no event.
   - Statements: `if`, blocks, `while`, `do…while`, `for`, `for…in` (its target written each
     iteration), `switch` (the tests in order, `default` after the last, fallthrough), labels,
     `break` and `continue` to their targets, `return` and `throw` ending their path.
   - `try … catch`: every node of the `try` block, and its entry, has an edge to the `catch`
     entry, since any of them may throw. A `finally` refuses (`webs-construct`), as does any
     other statement form or a class.
   - A switched loop: one node, holding no event, with edges to what follows and to every
     enclosing jump target.
4. **Webs.** Every read walks back through the graph until it meets writes of its name, or the
   function's entry (the name's initial value: the argument for a parameter, `undefined` for a
   `var`); each one met joins its web. A node an earlier walk for the same name passed joins that
   walk's web and stops the walk: everything behind it is already joined. The events of one tree
   identifier (both halves of `x += e`) are one web.
5. **Names.** The web the entry reaches keeps the name (a parameter's own identifier is in it);
   when no read sees the initial value, the first web a read sees, in tree order, keeps it. Every
   other web, a web of writes no read sees among them, gets `name_2`, `name_3`, …, the first such
   name no identifier under the function holds. A variable no read sees at all stays as it is. An
   occurrence in no event (code no path reaches) keeps the name.
6. **Declare.** Each new name, and an original name whose declarator a renamed write took, is
   declared without initializer right after the variable's first declarator, in its declaration
   (a `let`'s new names are `let`s), in the order made; a variable declared only in a `for…in`
   head or as a parameter gets them in one `var` at the function's start. A variable marked
   `extra.fymoduleSlot` passes the mark to its webs.

Why it keeps behaviour: a read sees only the writes of its own web, since every write that can
reach it was joined to it; a write of another web never reaches it, so renaming that web changes no
value it reads. A write no read sees, under a name of its own, is read by nothing either way. The
new names capture nothing: no identifier under the function holds them, and no nested function
reaches the variable. A switched loop's names keep theirs: a read after the loop then sees its
writes as before, since every occurrence of the name, in the loop and out, stays one variable. The
function's `var`s hoist, so where a declarator stands does not change what
any read sees; a `let`'s new names stand in its declaration, before every occurrence.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `splitTemporaryWebs(ast, excluded)` | Splits, in place, every function's candidates into their webs (steps 1 to 6), the names of the set `excluded` apart (empty when absent). Returns the census `{ variables, webs, refusals }`: the variables split, the new names made, and one `{ code, message, line }` per function refused. | `decode.js`, the unit tests |
| `FlowBuilder`, `joinWebs`, `originOf`, `tag`, `untag` | The flow graph of step 3, the walk of step 4, the tag of step 2 (`web-flow.js`). | `temporary-webs.js` |

Components (`temporary-webs.js`): `candidatesOf` with `letDeclarators` (step 1); `WebSplit` (the
walk: `prepare` for steps 1 and 2); `FunctionWebs` (`split` for step 2's loop names and steps 3
and 4, `rename` for step 5, `declare` for step 6). `web-flow.js`: `FlowGraph`, `FlowBuilder`
(step 3), `joinWebs` (step 4).

### Refusals

| Code | When |
|---|---|
| `webs-dynamic-scope` | a `with` or a direct `eval` in the function |
| `webs-construct` | a statement or expression the flow graph does not follow (`finally`, a class) |
| `unexpected-exception` | any other exception |

- **Atomicity.** A function's graph and webs are built before any name changes; a refusal leaves the
  function as it was ([F1](../../../decoding-method/rules.md#f1)). A switched loop narrows the
  function's candidates; the rest still split.
- **Selection.** A candidate is selected by what the program can observe (whether a nested function
  or `arguments` reaches it), never by its name or by being a slot variable
  ([F4](../../../decoding-method/rules.md#f4)); the backend's variables leave by the driver's
  record, never by their declaration kind or prefix.
- **Derived state.** The tags are removed from every tree node before the stage returns
  ([F3](../../../decoding-method/rules.md#f3)). Names are read with [`host-names`](host-names.md),
  with no cached scope.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| The slot program's variables, `let __recovered_r_0_70, …;` at a function body's top | [`lower-slot-program`](lower-slot-program.md), the driver's `variables` record | no candidates (`excluded`): one variable per web already |
| Named locals of the pool (`m`, `E`, `F`, `N`, `X`), written per case | the program's allocation | candidates |
| A switched loop with its record, its cases the states, left when the slot program refused | [`slot-state-loops`](slot-state-loops.md) | one node of the flow; its state and every name it holds no candidate |
| `try { … } catch (e) { … }` around a loop, or within a case | the program | the `catch` edges |
| Island programs' `let` registers, one declaration without initializer as the first statement of the island function's body (`let r_2_6, r_2_6_2, r_2_8, …;`), already one variable per web but for a register a closure captures | the backend ([variables](../switch/vm-switch-emit.md#variables-one-per-web)), inlined by [`inline-island-programs`](inline-island-programs.md), named by [`rename-island-bindings`](rename-island-bindings.md) | candidates (step 1); a `let` of an inner block stays |
| The slot program's variables (`__recovered_r_0_3 = function …`, the built-in captures), already one variable per web | [`lower-slot-program`](lower-slot-program.md), the backend's webs | no candidates (`excluded`) |

## 5. Known Gaps

- `webs-dynamic-scope` and `webs-construct` are reached only by hand-built
  fixtures; the `do…while`, `for…in`, `switch`, label and optional-chain paths have no fixture.
- The new names number webs across the whole function, before
  [`split-merged-functions`](split-merged-functions.md) divides a merged one, so a split function
  holds a sparse subset (`var j_60, j_61, j_64, …` in `b_17`).

## 6. Source

[temporary-webs.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/temporary-webs.js) and
[web-flow.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/web-flow.js); called by
`decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after
`writeSlotProgram`, with the names of the variables it wrote as `excluded`, and before the host
run of `fold-temporaries` ([`frontend-driver`](frontend-driver.md)). It runs once the slot
program has structured the switched loops, so a named local's reads and writes stand in plain
statements, and before the host fold, which folds a variable written once and read once.

## 7. Fixtures

[temporary-webs.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/temporary-webs.test.js)
decodes hand-written functions with `decodeFymodule`, or splits them alone (`splitTemporaryWebs`),
and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A host variable reused for two values | two variables | "a host variable reused for two values becomes two variables" |
| A value carried around a loop | one variable | "a value carried around a loop stays one variable" |
| A branch's write the join reads | one web with the value before; a later value split | "a value one branch writes and the join reads stays with the value before" |
| A write in a `try` its `catch` reads | one web | "a write in a try that its catch reads joins the value the catch may see" |
| A write no read sees | a name of its own (then removed as unread) | "a write no use reads gets a name of its own" |
| A parameter written again | the parameter keeps the passed value's web | "a parameter keeps its name for the value passed in" |
| `arguments` read | the parameters not split | "a parameter of a function reading arguments is not split" |
| A variable a nested function reads | not split | "a variable a nested function reads is not split" |
| A `let` of the function body reused for two values | two variables in one `let` | "a let of the function body reused for two values becomes two variables" |
| A `let` of an inner block | not split | "a let of an inner block is not split" |
| A `let` a nested function reads | not split | "a let a nested function reads is not split" |
| Each function refusal | the function kept, the code in the census | "a function holding %s is left as it is" |
| A switched loop writing a variable twice, a read after it, another web before it | not split | "the variables a switched loop names are kept" |
| The backend's `let` and a host `var`, each holding two values | the `var` split, the `let` not | "the backend's variables are left out, a host variable split" |
| A capture or a merged holder written again conditionally | one web, so the captures' and the split's own checks are reached | `builtin-captures.test.js` "a read after another write of the slot is not the capture", `merged-functions.test.js` "a function whose slot variable is written again stays merged" |
| The real target | the census's `webs`; the free names the input's | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
