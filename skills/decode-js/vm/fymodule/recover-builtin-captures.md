# Recover the built-in captures

Pipeline stage: `recover-builtin-captures` ([map](../../pipelines/fymodule.md#frontend-order)), after
vm-switch, after the host run of [`fold-temporaries`](fold-temporaries.md) and before
[`split-merged-functions`](split-merged-functions.md).

## 1. Target

The fymodule program captures some built-ins once, at its start, into scratch slots of its
top-level array and reads them from there; [`lower-slot-program`](lower-slot-program.md)
has written those slots as variables: `__recovered_r_0_71 = k["Function"]["prototype"]["bind"]`,
then `n(__recovered_r_0_72, null, __recovered_r_0_71, F, null, 9)`. The same slots hold other
values before and after (`__recovered_r_0_71_3 = 1`, another web), and a web joins every value
that reaches one of its reads, so a read of `__recovered_r_0_71` says nothing by itself. This stage writes each capture as a variable of its own
where it stood and each read the capture determines as that variable:

```js
var Function_prototype_bind = k["Function"]["prototype"]["bind"];
…
n(bound_Function_prototype_call, null, Function_prototype_bind, F, null, 9);
```

It reads the tree only. A read the stage cannot prove is the capture's stays a read of the slot
variable; the capture's write of it stays wherever anything else may read it. The variables and what they hold
are its record, which [`split-merged-functions`](split-merged-functions.md) reads to prove a bind,
and [`decode-string-tables`](decode-string-tables.md),
[`decode-string-recipes`](decode-string-recipes.md) and
[`decode-inline-strings`](decode-inline-strings.md) to prove a bind runs none of its function
([D5](../../../decoding-method/rules.md#d5)).

## 2. Algorithm

The stage runs once per outer function (a function no other function encloses) whose prelude
proves a global object ([`read-prelude`](islands/read-prelude.md): `k`, set by its `typeof`
chain).

1. **Slot variables.** The variables the outer function declares that
   [`lower-slot-program`](lower-slot-program.md) wrote for its slot array (its mark,
   `isSlotVariable`, [`slot-arrays`](slot-arrays.md#the-marks-predicates)). The outer function declares a name its own scope declares (a parameter, a
   `var`) or its body block does (a `let` at the body's top, as the slot program's backend
   declares its registers). The slot program's admission proved nothing reaches a slot but code naming it, so only the
   occurrences of `X` that are the outer function's binding ([`host-names`](host-names.md)) read or
   write `X` ([D5](../../../decoding-method/rules.md#d5)).
2. **Captures.** In the outer function's own code (outside nested functions), a capture is an item
   `X = V`, an expression statement or one element of an expression statement's sequence, `X` a
   slot variable, where `V` is:
   - a member chain with literal keys (`o["key"]` or `o.key`) off a read of the proved global
     object: the built-in of that dotted path (`Function.prototype.bind`);
   - `C["bind"](C)`, both `C` reads the capture of `Function.prototype.call` determines (step 3):
     `call` bound to itself.

   A variable that any nested function writes has no capture: a call could run that write anywhere.
3. **Determined reads.** Each statement list of the outer function's own code is walked in order,
   items in evaluation order, keeping per variable the capture that holds it, if any:
   - a read of `X` in a later item is the capture's (determined) when the item writes `X` nowhere
     but as its own top `X = …` (a read on its right runs before that write);
   - any other write of `X` ends the capture; so does `X = …` at an item's top, which starts the
     next capture when its value is one;
   - a read inside a nested function, or in an item that also writes `X` elsewhere, is not
     determined.

   No call can write `X` between (step 2), so the order of the list is the order its values take.
4. **Where the write of `X` may go.** The capture's write of `X` is dropped only when nothing but
   its determined reads can see the value. It is kept (written `X = <name>`) when any of these
   holds: a read of `X` while the capture holds it is not determined; a nested function reads `X`;
   the list lies in a `try`'s block, handler or finalizer (a throw reaches code that may read it);
   an item while it holds jumps out of the list (`break`, `continue` to a target outside the
   item); the list ends while it holds and is not the outer function's body (code after the block
   may read it).
5. **Write.** For each capture with a determined read: the item becomes `var <name> = V;` where it
   stood (a sequence is split around it into statements, in order), followed by `X = <name>;` when
   the write of `X` is kept; each determined read becomes `<name>`. The name is the built-in's path
   with `.` written `_` (`Function_prototype_bind`), `bound_` before it for a bound call, suffixed
   `_2`, `_3`, … if the program already uses it. A slot variable with no occurrence left loses its
   declarator (`dropUnusedSlotVariable`).

Why it keeps behaviour: `V` is evaluated at the same point, once, as before, so the moment each
built-in is captured, and the global check before it, stay
([F9](../../../decoding-method/rules.md#f9)); the stage folds nothing to a built-in, it only names
the program's own capture. A determined read sees `X` holding exactly that value (step 3), so the
new variable holds what `X` held; a dropped write had no other reader (step 4).

Worked example (synthetic, `builtin-captures.test.js`, "a capture and the reads after it become
one variable, its slot write dropped"), in the outer function after the prelude. The source
captures `l[1] = k["Array"]["prototype"]["push"]`, calls it twice, then writes `l[1] = 0` and reads
it; the slot program writes that last write and read as the literal `0`, so the stage receives:

```js
let __recovered_r_0_1;
…
__recovered_r_0_1 = k["Array"]["prototype"]["push"];
var a = [];
__recovered_r_0_1["call"](a, 1);
__recovered_r_0_1["call"](a, 2);
globalThis["RESULT"] = [a, 0];
```

`__recovered_r_0_1 = k["Array"]["prototype"]["push"]` is a capture; both reads after it are
determined; nothing else reads `__recovered_r_0_1`, so the capture's write goes and the slot
variable loses its declarator:

```js
var Array_prototype_push = k["Array"]["prototype"]["push"];
var a = [];
Array_prototype_push["call"](a, 1);
Array_prototype_push["call"](a, 2);
globalThis["RESULT"] = [a, 0];
```

A read the capture does not determine stays a read of the slot variable, its write kept: the
fixture "a read after another write of the slot is not the capture".

On the sample, the three captures `call`, `bind` and `call.bind(call)` stand together at the top
level before the run of bind statements; every read of them is one of those binds.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `recoverBuiltinCaptures(ast)` | Recovers the captures of every outer function, in place, reading the slot variables by their mark (`isSlotVariable`, [`slot-arrays`](slot-arrays.md#3-implementation)). Returns `{ captures, census }`: `captures` one `{ id, meaning }` per variable made, `id` its declarator's identifier node and `meaning` `{ kind: 'builtin', name }` (the dotted path) or `{ kind: 'bound', name: 'Function.prototype.call' }`; `census` `{ captures, reads, dropped, kept }`, `dropped` and `kept` counting the captures' writes of their slot variable. | `decode.js` |
| `freshNames(ast)` | A maker of names new in `ast`: given a base, a name no identifier of the program has, recorded so the next differs. | `merged-functions.js` |

Components (`builtin-captures.js`): `outerFunctions`; `OuterFunction` with `slotVariables` and
`slotVariable` (step 1),
`captured`, `builtinPath`, `boundCapture` (step 2), `walk`, `list`, `item` and `jumpsOut` (steps 3
and 4), `recover` (step 5: `nameReads`, `statementsAround`).

- **Atomicity.** Every capture is read before anything is written; a capture is written with all
  its determined reads, or not at all ([F1](../../../decoding-method/rules.md#f1)).
- **Selection.** A capture is selected by what the program wrote into the slot variable, read off
  the global object the prelude proves, never by the slot's number or a name
  ([F4](../../../decoding-method/rules.md#f4)). The keys are the language's own property names.
- **Derived state.** The stage reads the tree with its own walks and no cached scope; the record's
  `id` nodes are the declarators now in the tree, which the next stage resolves with a fresh scope
  ([F3](../../../decoding-method/rules.md#f3)).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `let …, __recovered_r_0_70, __recovered_r_0_71, __recovered_r_0_72, …;` and their occurrences in place of `l[70]`, … | [`lower-slot-program`](lower-slot-program.md) | the slot variables, by their mark |
| `__recovered_r_0_70 = k["Function"]["prototype"]["call"];` after the global check `if (!("Function" in k)) throw …` | the program; the check is the island's global read, lowered by [`lower`](islands/lower.md#2-algorithm) | captured; the check kept before it |
| `__recovered_r_0_72 = __recovered_r_0_70["bind"](__recovered_r_0_70);` | the program | a bound capture |
| `n(__recovered_r_0_72, null, __recovered_r_0_71, F, null, k);` as statements | the program's bind entries, `l[70] = n(l[72], …), …` in the input, the unread writes dropped by the backend ([dead definitions](../switch/vm-switch-values.md#dead-definitions)) | determined reads |
| The same slots as scratch later, other webs (`__recovered_r_0_71_3 = 1`, `__recovered_r_0_71_3 = __recovered_r_0_91 + 1` in loops) | the program | not captures; their reads stay |
| A slot written one variable per web (`__recovered_r_0_71`, `__recovered_r_0_71_3`), each declarator with the mark | [`lower-slot-program`](lower-slot-program.md), the backend's webs ([variables](../switch/vm-switch-emit.md#variables-one-per-web)) | each web a slot variable of its own; a write the webs separate never reaches this one's reads |
| A capture read once by its use, written into that read (`m = (0, k["Math"]["max"])(1, 2)`) | the slot program's backend ([`lower-slot-program`](lower-slot-program.md)) | no slot variable holds it: nothing recovered, the read is the built-in's expression |
| A slot program refused (`l[70]` still a member) | [`lower-slot-program`](lower-slot-program.md), an admission code of [`slot-arrays`](slot-arrays.md#refusals) | no slot variable: nothing recovered |

## 5. Known Gaps

- A capture whose every read is in a nested function, or in a later statement list, is not
  recovered: the walk proves reads only within the list.
- Only `C["bind"](C)` of a captured `call` is read as a derived capture; any other value computed
  from a capture is not one.
- The template reaches the refusals of steps 2 to 4 that the sample does not (a nested write, a
  nested read, an intervening write); a capture in a `try` or before a jump out of its list is
  kept by the rule, with no fixture.

## 6. Source

[builtin-captures.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/builtin-captures.js); called by
`decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js) after the slot
program, the webs split and the host fold ([`frontend-driver`](frontend-driver.md)), on the slot
variables [`lower-slot-program`](lower-slot-program.md) wrote.

## 7. Fixtures

[builtin-captures.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/builtin-captures.test.js)
decodes template outer functions with `decodeFymodule` and runs each against its original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A capture read twice, then overwritten | one variable, both reads, the capture's write of `__recovered_r_0_1` dropped | "a capture and the reads after it become one variable, its slot write dropped" |
| A bound call of a captured call | `var bound_Function_prototype_call = Function_prototype_call["bind"](Function_prototype_call);` | "a bound call of a captured call is a capture of its own" |
| A read after another write, conditional so the webs leave one variable | that read stays a read of `__recovered_r_0_1`; the capture's write kept | "a read after another write of the slot is not the capture" |
| A read in a nested function | the write kept as `__recovered_r_0_1 = Math_max;` | "a read in a nested function keeps the slot write" |
| A variable a nested function writes | nothing recovered | "a slot a nested function writes is left as it is" |
| A slot variable declared by `let` at the body's top, read by the stage alone | recovered as a `var` slot variable is | "a slot variable the body declares by let belongs to the outer function" |
| The binds' captures, used by the split | proved through the record | `merged-functions.test.js`, "a merged function in a slot splits by selector; calls, direct calls and binds name their own" |
| The real target | the census's `builtins` | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
