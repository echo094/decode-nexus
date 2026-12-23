# The `host-names` module

Module of the fymodule decoder ([map](../../pipelines/fymodule.md#modules)); code in
[`host-names/`](https://github.com/echo094/decode-js/tree/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/host-names).

## 1. Target

`host-names` answers which occurrences of a name are one function's own binding, in the tree as it
is now. The frontend rewrites the host tree loop by loop, innermost first, so a binding read once
and cached would describe a tree that no longer exists; this module caches nothing, and every
answer is read from the current nodes ([F3](../../../decoding-method/rules.md#f3)).

It reads a root node (a function or the program) and a set of names.

It provides:

- every occurrence of those names that binds to the root's scope, with where it sits;
- whether a scope node, or a statement list, declares a name;
- whether a subtree can reach a name dynamically;
- whether an occurrence, or a member, is written where it stands.

It never:

- uses Babel's scope tracker, whose bindings go stale as soon as a rewrite runs;
- asks the root itself what it declares, nor a function root's body block: the caller has chosen
  the root as the binding's owner, and a body's `let`, `const` and function declarations are the
  function's own, as its `var`s are;
- changes a node.

## 2. Algorithm

A name occurrence belongs to the root unless a scope between it and the root declares the name
again. The walk goes down from the root and carries the set of names hidden so far:

1. At each node other than the root, and other than a function root's body block, that opens a
   scope, the names it declares are hidden below it.
   What a scope declares:

   | Scope | Declares |
   |---|---|
   | function (declaration, expression, arrow, object or class method) | its parameters, its own name when it is an expression, and every `var` and function declaration in its body outside nested functions |
   | `catch` clause | its parameter |
   | block, `switch` (its cases' statements together) | its `let`, `const`, class and function declarations |
   | `for`, `for-in`, `for-of` | a `let` or `const` in its head |

2. A function declaration's own name belongs to the scope around it, so it is visited before the
   function hides anything.
3. An identifier with one of the names, not hidden, that names a binding is an occurrence. A
   binding is read or written; not a non-computed property key or member property, not a label of a
   statement, `break` or `continue`, and not a meta property.
4. Each occurrence records whether a function lies between it and the root (`inFunction`): a write
   there can run at any later time, which the callers refuse or account for.

5. An occurrence is **written** where the program gives the name a value: an assignment's left, an
   update's operand, a `for-in` or `for-of` head (`for (x of o)`, `for (var x in o)`), a name a
   pattern binds (an element, a rest, a property's value, the name before a default), a declarator
   with a value, and a function's or class's own name. A property's value is written in a pattern
   and read in an object, so the answer needs the parent's own place, which each occurrence
   carries. `var x;` outside a loop head only declares: it neither reads nor writes. A member is
   written in the same places.

6. A `with` or a direct `eval` (a call whose callee is the identifier `eval`) can reach a name at
   run time. `dynamicScope` finds one; a stage that removes or folds a variable's writes refuses
   such a function.

Worked example, synthetic:

```js
function host() {
  var K = 1;
  f(K);                        // K: the host's
  (function () { g(K); })();   // K: the host's, inFunction
  { let K = 2; h(K); }         // hidden: the block declares K
  o.K = 3;                     // not a binding: a property name
}
function island() {
  let R;                       // R: the host's, though the body block declares it
  R = 4;
}
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `hostOccurrences(root, names)` | Every occurrence of `names` in `root` that is the root's binding, in tree order, as `{ node, parent, key, index, outer, inFunction }`: `parent[key]` (or `parent[key][index]`) is the identifier; `outer` is the parent's own `{ parent, key, index, outer }`, and so on up to the root, so a caller can reach the expression holding a member. | `loop-lowering.js`, `dispatcher.js`, `specialize.js`, `selector-specialization.js`, `loop-flags.js`, `slot-arrays.js`, `temporary-webs.js`, `builtin-captures.js`, `parse-int-literals.js`, `islands/read-island.js`, `islands/strings.js`, `islands/prelude.js`, `slot-program/program-state.js` |
| `declaresName(node, name)` | Whether `node` is a scope that declares `name` (step 1's table). | `loop-lowering.js` (the function that owns a slot array), `slot-program/program-state.js` (a host binding or a global), `builtin-captures.js`, `parse-int-literals.js`, `islands/find-islands.js`, `islands/frame.js`, `islands/names.js` |
| `declaresLexically(statements)` | Whether a statement list declares a name in its own block (step 1). | `specialize.js`, `state-walk.js`, `selector-specialization.js` |
| `dynamicScope(node)` | Whether the subtree holds a `with` or a direct `eval`. | `slot-arrays.js`, `merged-functions.js`, `parse-int-literals.js`, `temporary-webs.js`, `fold-temporaries.js`, `fold-copies.js`, `string-tables.js`, `string-recipes.js`, `inline-strings.js`, `string-names.js`, `unread-writes.js`, `function-sources.js` |
| `isWrite(place)` (`writes.js`) | Whether an occurrence is written (step 5). | `specialize.js`, `region-edges.js`, `loop-flags.js`, `decided-tests.js`, `builtin-captures.js`, `parse-int-literals.js`, `islands/read-island.js`, `islands/prelude.js` |
| `isDeclaration(place)` (`writes.js`) | Whether an occurrence only declares its name (step 5). | `specialize.js`, `loop-flags.js`, `parse-int-literals.js` |
| `isWrittenPath(path)` (`writes.js`) | `isWrite` of the node at a Babel path, a member's among them. | `table-reads.js`, `function-sources.js` |

## 4. Dependencies

| Imports | For |
|---|---|
| `@babel/types` | Visitor keys, binding identifiers of a declaration or pattern |
| `syntax/walks.js` | The nodes under a subtree |

It imports nothing else of the frontend, nor the backend; the rest of the frontend imports it. It has a
folder of its own, `host-names/`: the driver in `src/vm/fymodule/` imports the island decoder in
`islands/`, which imports `host-names`, so a file of `src/vm/fymodule/` itself would make the two
folders import each other, which the folder-cycle check refuses.

## 5. Known Gaps

- A direct `eval` or a `with` statement can bind a name at run time; neither is considered by
  `hostOccurrences`: its caller asks `dynamicScope`. No fymodule loop is known to hold one.
- A class expression's own name, and the separate scope of default parameter values, are not
  modelled.
- A function declaration inside a block hides its name both in that block and, as a `var` would,
  in the whole function: the sloppy-mode hoisting of such declarations is approximated, not
  followed.

## 6. Source

[host-names.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/host-names/host-names.js):
`hostOccurrences`, `declaresName`, `declaresLexically`, `dynamicScope`, `namesBinding`, `isRootScope` (the root and a function root's
body block); the scope table `SCOPE_DECLARES` (`functionDeclares`, `blockDeclares`).
[writes.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/host-names/writes.js): `isWrite` (the table
`WRITTEN_KEYS`, `isLoopHead`), `isDeclaration`, `isWrittenPath`.

## 7. Fixtures

The write check has its own test
([writes.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/writes.test.js)); every fymodule test
reaches the rest through the decode
([decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js),
[loop-flags.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/loop-flags.test.js)).

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A flag a closure reads; a flag a nested function writes | `inFunction` occurrences seen, the flag's writes kept | `loop-flags.test.js`, "a flag a closure reads keeps its writes", "a flag a nested function writes is kept as it is" |
| A slot array indexed dynamically | The array's non-constant use found | `decode.test.js`, "a slot state other code may write becomes one switch level over its mask" |
| A name a block, catch or inner function declares again | Not the host's | |
| A `let` of a function root's body | The host's | `temporary-webs.test.js`, "a let of the function body reused for two values becomes two variables" |
| Each form that writes a name, each that reads one, a bare declarator; a member in the same places | Written, read, declared | `writes.test.js` |
