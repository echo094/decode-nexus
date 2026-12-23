# Evaluate the handlers

Part of the [`islands`](../islands.md) module: each instruction's handler run symbolically into the
ordered effects it has.

## 2. Algorithm

The interpreters spell their handlers differently (temporaries, commas or semicolons, nesting),
so a handler is read by running it: its operands are constants, and every name means what
[`read-island`](read-island.md)'s resolver and [`read-frame`](read-frame.md)'s roles make it.

1. **Values.** A value is a constant; `a o b` or `o a` (folded when its operands are primitive
   constants and the operator arithmetic, comparison, bitwise or `!`, never `in`, `instanceof`,
   `typeof`), and `~(~y & ~y)` with `y` an `&` written as `y`;
   a register's value on entry (`R<i>`); an owner name (`own`, with its role); a helper;
   a host name; the global object; `own.length` of an owner name; a blob's buffer; a blob's words;
   the result of an effect (`#<id>`); a choice `test ? a : b`; a fresh array or `{}`; a local
   function; `this`.
   The complement pair is an interpreter's spelling of AND (`i[f] = ~(~(U & Q) & ~(U & Q))`): kept,
   every AND of the island would be written so. `y`, an int32 or a BigInt, is its own double
   complement; the handler converts `a` and `b` twice and `y` once, a difference only an operand
   with a side-effecting `valueOf` observes. The complement of any other value stays: there it is
   `ToInt32(y)`, not `y`.
2. **Names.** A name a running maker declares is its local; else an interpreter local (resolved
   `local`) is a temporary, and reading one before it is set refuses (a flag read as a value is
   named so); an owner name is the machine's storage with its role (`registers`, `pc`,
   `arguments`, `scope`, `frame-stack`, `reset`, the flags, `blob`, else `storage`); a helper is its
   meaning (the global object as its own value); any other name is a host name, `undefined` the
   constant. Assigning a temporary sets it; assigning the PC is a `pc` effect; any other owner name
   an `own-write`; a host name a `host-write`.
   **A reset name** reads as an island register does (step 5): the value this instruction wrote
   there last, else `own`, its value on entry; a run-time branch merges it with the locals (step
   4). So a handler that reads its next argument by a counter, `Y = U; U += 1; r[x] = f[Y]`, reads
   `f[own:U]`, the count before the step, and `U += 1; f[U]` reads `f[own:U + 1]`.
3. **Statements.** Expression statements, blocks, `var` declarations with plain names, `if` (a
   constant test picks a side), `try … finally` without a catch (the block's effects, then the
   finalizer's, as one `try-finally` effect), `throw` (a `throw` effect, which ends the block). Any
   other statement refuses.
4. **Run-time tests.** An `if`, a conditional or a logical operator whose test is not constant runs
   both sides on copies of the temporaries; the sides' effects become one `if` effect (none when
   both are empty), and a temporary the sides leave different holds the choice. A conditional or
   logical expression's value is the choice of its sides' values.
5. **Members.** A register read or write needs a constant index: the read gives the value this
   instruction wrote there last, else `R<i>`; the write records a `register` effect. `own.length`
   and a blob's `.buffer` are values; any other read is a `read` effect giving its result; any
   other write a `write` effect. `delete o[k]` is a `delete` effect.
6. **Calls** (`calls.js`). A method call `o.m(…)` is a `read` of the method then a `call` with
   receiver `o`. A helper call does what the helper is: `push`, `pop`, `splice` effects on their
   first argument; `copy`; `unbound` (a `ReferenceError` throw, which ends the block); `call(f,
   this, …)` of a local function runs the closure maker (step 7), of anything else is a `call`
   effect with that receiver; `apply(f, r, a)` is a `call` with `a` spread, except
   `String.fromCharCode` applied to blob words, which folds to the string; a `view-get` of a view
   with constant offset and endianness folds to the number the decoder reads from the blob's words
   (`DataView.prototype.get<T>` on a buffer of them; an offset outside refuses), else is a `call`
   of the helper. `Number(x)` of a primitive constant, and the bound `toFixed` of a number
   constant with a constant integer digit count from 0 to 100, fold to what the language defines;
   any other operand (a run-time value, a digit count that throws) leaves the call. An interpreter
   loads a decimal of the source as a Float32 rounded to the digits its instruction names
   (`V = getFloat32(…); V = Number(V); V = toFixed(V, T); i[w] = Number(V)`), so the folds
   together give the decimal the source wrote, `0.001`, where the view read alone gives
   `0.0010000000474974513`. Any other call is a `call` effect without receiver; calling a local
   function
   directly refuses. The effects of a helper call (`push`, `pop`, `splice`, `call`) carry the
   helper's own name (`helper`), the binding the prelude captured.
7. **The closure maker** runs in place: a frame of its parameters (bound to the call's arguments)
   and its own `var`s; a statement storing a function expression is the closure: it must store
   into the registers at a constant index, and its body must call the interpreter through the
   call helper with `this` and a PC argument that evaluates, in the maker's frame and with no
   effect, to a constant: the closure's **entry**. It records a `closure` effect.
8. **Constructions.** A record helper gives a `record` effect with its fields and arguments;
   `new Uint16Array(<blob>.buffer, offset, length)` with constant offset and length gives the
   blob's words from `offset / 2` (an odd offset or a slice past the blob refuses); any other `new`
   is a `construct` effect.

Worked example, the template's instruction 3 (`[6, 1, 0, 2]`, a call of `R0` with one argument):

```text
try-finally {
  push own:p own:k ; push own:j own:d            frame saved
  #0 = splice own:b (own:b.length - 1)           the argument
  own-write d = #0
  #1 = call R0 receiver null (spread own:d)
} finally {
  #2 = pop own:p ; own-write k = #2 ; #3 = pop own:j ; own-write d = #3
  own-write r = <registers> ; pc = PC            frame restored
}
register 2 = #1
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `evaluateHandler(context, handler, operands)` | The effects of one instruction; `handler` a specialized block, `operands` three numbers, `context` `{ dispatch, names, roles, blobs, views, interpreterName }` (`roles` a Map from owner name to role, `blobs` and `views` from owner name to the blob's words). Throws `HandlerRefusal`. | `read-island.js` |
| `evaluateWithLocals(context, statements, locals)` | The effects of statements run with one more frame of locals (a Map from name to value), for the interpreter's catch clause ([`try-protocol`](try-protocol.md)). | `try-protocol.js` |
| `evaluateCall(evaluator, node)`, `evaluateConstruct(evaluator, node)` | Step 6 and steps 7 and 8, for the evaluator's `call` and `new` expressions. | `evaluate.js` |
| `HandlerRefusal`, `refuse(why)` | The refusal a construct outside the vocabulary throws. | `evaluate.js`, `calls.js`, `read-island.js` |
| `constant`, `binary`, `unary`, `result`, `choice`, `sameValue`, `show`, `NESTED` | The values of step 1, folded by the operators of `syntax/operators.js`; `NESTED` the effect fields holding effect lists (`then`, `else`, `body`, `finally`). | the module's parts |

The effects, each `{ op, … }`:

| `op` | Fields |
|---|---|
| `register` | `index`, `value` |
| `pc` | `value` |
| `own-write`, `host-write` | `name`, `role` (owner only), `value` |
| `read`, `write`, `delete` | `object`, `key`, `value` (write) or `result` |
| `push`, `pop`, `splice` | `stack`, `value` (push), `from` (splice), `helper`, `result` |
| `call` | `callee`, `receiver` (a value or null), `args` or `spread`, `helper` (through a helper), `result` |
| `construct`, `record` | `callee`, or `fields` and the constructor's `name`; `args`, `result` |
| `copy` | `target`, `source`, `result` |
| `closure` | `register`, `entry` |
| `if` | `test`, `then`, `else` |
| `try-finally` | `body`, `finally` |
| `throw`, `unbound` | `value`, or `name` |

Components: `Evaluator` (`lookup`, `assign`, `block`, `statement`, `branch`, `choose`,
`expression`, `member`, `assignment`, `update`) in `evaluate.js`; `helperCall`, `runMaker`,
`makeClosure`, `closureEntry`, `blobWords`, `numberOf`, `viewGet`, `viewRead` in
`calls.js`; the value constructors in `values.js`.
A postfix update's value is `+old` (its number).

## 5. Known Gaps

- Any other owner name (storage, the arguments, the scope) reads as `own` before and after a write
  of it: a handler using its old value after writing it would read the new one. In the sample the
  call protocol's arguments alone are read after their write, and there the new value is meant.
- An object literal with properties, a sparse or spread array, a spread argument, `??`, a pattern,
  a loop or a nested `try … catch` in a handler refuses the island; none occurs in the sample.
- A run-time test's sides are run once each: a test inside a side that depends on the other side's
  writes is not merged path by path.

## 6. Source

[islands/evaluate.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/evaluate.js),
[islands/calls.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/calls.js),
[islands/values.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/values.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template's handlers: load, add, host write, jump, return, push, call, closure, string, argument | Their effects | `read-island.test.js`: "each instruction evaluates to its effects, the blob string folded" |
| An AND handler written `~(~(U & Q) & ~(U & Q))` | The instruction's value is `R0 & R1`; the template runs to `5 & 10` | `read-island.test.js`: "an AND handler spelled through its complement gives the AND's own value" |
| A handler computing `U ** Q` | The instruction's value is `R0 ** R1` | `read-island.test.js`, "a handler raising to a power is read as every other operator is" |
| The same pair around a `+` | Kept, a `~` value | `read-island.test.js`: "the complement of a sum is kept: there it is the sum made an int32" |
| A decimal load: a Float32 of the blob through `Number`, `toFixed` and `Number` | One register write of the constant `0.1`; the template runs to `0.1` | `read-island.test.js`: "a decimal loaded as a rounded Float32 is its number" |
| The same calls on a register | Three `call` effects kept | `read-island.test.js`: "a run-time number rounded by the same calls keeps them" |
| A loop in a handler | `island-handler` | `read-island.test.js`: "a handler outside the vocabulary refuses its island" |
| The real target | Every island read, none refused | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
