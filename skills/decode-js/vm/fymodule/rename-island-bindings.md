# Rename the island programs' bindings

Pipeline stage: `rename-island-bindings` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch, right after [`inline-island-programs`](inline-island-programs.md), the island stages'
last.

## 1. Target

The backend names everything it makes in its own `__recovered_` namespace: registers
(`__recovered_r_<function>_<register>`), functions (`__recovered_function_<id>`), labels, its
`try`'s caught error (`__recovered_error`), the reads of a global through `globalThis`. It reserves
that namespace: it treats a name in it as its own, never as a program's (a global named so is read
through the global object, `bareGlobal` in `model/operations.js`). Once the island programs are
written in place, their bindings are the host's variables, and a later program model of the host
(the slot model's) would meet host bindings in the backend's namespace. This stage takes every
binding an island program declares out of it: the name drops the prefix, `__recovered_r_2_6`
becoming `r_2_6`.

What it does not do: it renames no binding that no island program declared (a region's register
stays, [`lower-region-model`](lower-region-model.md)'s output), no label (a label is no binding;
[`inline-island-programs`](inline-island-programs.md#2-algorithm) writes no program holding one in
place) and no global read. The decode reads the tree only: nothing runs.

## 2. Algorithm

1. **The declarations.** Each program call node the island decode recorded
   ([`decode-islands`](decode-islands.md#3-implementation)) still holds the program's statements,
   whether `inline-island-programs` moved them into the host (the call node then leaves the tree,
   its statements the same nodes) or kept the call. Under each, every declaring identifier is
   collected: a declarator's binding identifiers, a function's name and parameters, a catch
   parameter, a class's name. The program decides, never the name
   ([F4](../../../decoding-method/rules.md#f4)): what the backend made is a fact the island decode
   proved, not a reading of how the names are written
   ([D5](../../../decoding-method/rules.md#d5)).
2. **The bindings.** A fresh scope walk of the whole tree gives each binding whose declaring
   identifier was collected, in walk order.
3. **The names.** A binding whose name starts with `__recovered_` takes the name without it, unless
   that name is used anywhere in the file (any identifier, a property key included) or is no valid
   identifier; then the first of `<name>_2`, `<name>_3`, … free, the suffix
   [`split-temporary-webs`](split-temporary-webs.md) uses. Each name given is used from then on. A
   binding outside the namespace keeps its name: it has nothing to drop.
4. **The rename.** Babel's scope rename writes the new name at the declaration and every reference
   the binding's scope resolves to it, a nested function's own binding of the same name untouched.

Why it keeps behaviour: a name used nowhere in the file can neither capture another binding's
reference nor be captured, so every reference resolves to the same binding as before; the rename
changes names only.

Worked example (synthetic, `rename-bindings.test.js`): two programs written in place, and a host
that already uses `r_2_6`:

```js
var r_2_6 = 1, error = 2;
{ let __recovered_r_2_6 = r_2_6; o.a = __recovered_r_2_6; }        // program 1
{ let __recovered_r_2_6 = error;                                   // program 2
  try { o.b = __recovered_r_2_6; } catch (__recovered_error) {} }
```

Program 1's register takes `r_2_6_2` (`r_2_6` is the host's), program 2's `r_2_6_3`, the catch
parameter `error_2` (`error` is the host's):

```js
{ let r_2_6_2 = r_2_6; o.a = r_2_6_2; }
{ let r_2_6_3 = error; try { o.b = r_2_6_3; } catch (error_2) {} }
```

On the sample, two programs each make a function 2 with the parameter `__recovered_r_2_0`: the
first, an event listener, becomes `function (...r_2_0)`, the second `function (...r_2_0_2)`, its
registers `r_2_6_2`, `r_2_7_2`, … (`split-temporary-webs` then suffixes their webs again).

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `renameIslandBindings(ast, programs)` | Renames, in place, each binding of `ast` in the backend's namespace that a program of `programs` (each `{ call }`, [`decodeIslands`](decode-islands.md#3-implementation)'s, after `inlineIslandPrograms`) declares. Returns `{ renamed }`, the bindings renamed. | `decode.js` |

Components (`islands/rename-bindings.js`): `declaringIdentifiers` (step 1), then the walk, the
names and the rename (steps 2 to 4).

- **Selection.** By node identity: the declaring identifiers under the recorded call nodes, matched
  against each binding's `identifier`. A detached call node still reaches the statements it held.
- **Names.** `taken` holds every identifier name of the file before the stage, and each name it
  gives; a name is free when not in it and `t.isValidIdentifier` holds.
- **Atomicity.** No refusal: every selected binding is renamed, each rename on its own scope
  ([F1](../../../decoding-method/rules.md#f1) holds per binding).
- **Derived state.** The scope cache is cleared before the walk and after the renames, so a later
  stage's walk builds its scopes from the renamed tree ([F3](../../../decoding-method/rules.md#f3)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| A program's statements in the host, their call node detached | [`inline-island-programs`](inline-island-programs.md) | its declarations renamed in the host |
| A program kept as its call: `(function () { function __recovered_function_0() { let … } … })()` | [`inline-island-programs`](inline-island-programs.md), a program not proved equal in place | the root function's name and its declarations renamed |
| A register parameter, `function (...__recovered_r_2_0)`; a catch parameter, `catch (__recovered_error)` | the backend's program driver | renamed |
| A region's register, `let __recovered_r_0_0` | the backend's region driver, through [`lower-region-model`](lower-region-model.md) | kept: no program declares it |
| A label, `__recovered_block_0_0:` | the backend's region driver | kept: no binding |

## 5. Known Gaps

- The region driver's labels (`__recovered_block_0_0:`) stay in the backend's namespace in the
  host: they are no bindings. A later program model of the host reads them as host code.

## 6. Source

[islands/rename-bindings.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/rename-bindings.js);
called by `decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) right after
`inlineIslandPrograms`, on the programs `decodeIslands` returned
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[rename-bindings.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/rename-bindings.test.js)
renames hand-built trees, each `// program` statement recorded as one program's node, and decodes
one template island with `decodeFymodule`, run against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| Registers, parameters, a function name, a catch parameter | each loses the prefix, every reference with it | "a program's registers, parameters, function names and catch parameters lose the prefix" |
| A name taken in the file, and the same name in two programs | `_2`, `_3` suffixes, the host's names unchanged | "a name used anywhere in the file takes the first free suffix" |
| A nested function's binding of the register's name | each binding renamed by its own scope | "a renamed register keeps every reference, the shadowed outer name untouched" |
| A backend-named binding no recorded program declares; a program's binding outside the namespace | both keep their names | "a binding no recorded program declares keeps its name, whatever its prefix" |
| A program written in place, its call node detached | its register renamed in the host | "a program written in place is selected by its recorded node, now detached" |
| A program kept as a call (`decodeFymodule`) | `function_0`, `r_0_1`; the output runs as the input | "the registers and root function of a program kept as a call are renamed" |
| The real target | the census's `islandNames`, and `backendBindings` on the output | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
