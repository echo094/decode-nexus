# Lower an island

Part of the [`islands`](../islands.md) module: a read island ([`read-island`](read-island.md))
written as a program model of the shared backend
([boundary](../../switch/vm-switch-boundary.md)), one model function per island function.

## 2. Algorithm

The read gives, per instruction, its effects and, per function, the state on entry to each PC it
reaches (each owner stack's depth, the constants). The lowering writes each instruction's effects
as model cases; nothing of the interpreter enters the model: its registers, stacks, call frames
and signals become registers, calls and returns.

1. **Functions.** One model function per flow function, in the flow's order (the root first).
   Each takes one rest parameter, register 0, holding the frame's arguments (the root's are the
   owner's empty array, a call with none). Its registers: then the island's registers (island
   register `i` is model register `i + 1`), the **return slot**, one per reset name, the operand
   stacks' slots by depth, temporaries. No function captures anything: owner storage holds only
   constants (step 4), and the scope is unused ([`read-frame`](read-frame.md)).
2. **Entry.** A function's first cases set the return slot to `undefined` and each reset name to its
   start value (the root: the literal it holds at the owner's start call,
   [`read-owner`](read-owner.md); a closure: its frame's literal), then jump to its entry
   instruction (the root's: the owner's start PC).
3. **Instructions.** Each PC a function reaches is lowered once, from its flow state; every path
   through its effects ends in a jump to the next instruction (the PC it set plus one, or `pc + 1`),
   a return or a throw. A run-time test (an `if` effect, a two-way PC, a choice value) branches,
   and each side continues with the rest of the instruction on its own, knowing the test's value.
   Which side falls through decides how the backend writes the test: the fallthrough side is the
   `if`'s body ([conditional, rule 4](../../switch/vm-switch-statements.md)). So an `if` effect
   whose else-arm can only throw (straight effects ending in `unbound`; a `throw` effect may be a
   return) branches when true to its then-arm and lets the else-arm fall through: the check is a
   guard and the rest of the program stays at its level. Any other `if` effect branches when false
   to its else-arm.
4. **Values.** A value is resolved against the path: an effect's result is the register its effect
   wrote; `reg i` is island register `i` on entry to the instruction, through the copy step 5 made
   once the register is written; the arguments are register 0, or what the call protocol set; an
   owner storage name must hold a constant (`island-storage` otherwise); a reset name is its
   register on entry, through step 5's copy once written; a stack's length is its depth. A choice
   whose test the path already decided takes that side. Then it is written into a register: a constant as a literal (`undefined` as itself),
   a host name, helper or the global object as an `expression` of its own name (the prelude proves
   it is never written again), `this`, a binary or unary operation, `typeof`, an array or `{}`.
   An array or `{}` is one object however often the handler uses it (a push onto it, then a
   `new` with it): it is written once, into a register of its own, which every later use on the
   path reads.
5. **Register writes.** A write of island register `i` while the rest of the instruction still
   reads `reg i` first copies the register; the copy stands for `reg i` to the instruction's end.
   A write of a reset name copies its register the same way, and writes the constant its value
   folds to where the flow knows the name's value on entry: a counter's step nothing reads again is
   then a literal, which [`remove-unread-writes`](../remove-unread-writes.md) drops.
6. **Effects.**
   - `own-write` of owner storage records its constant; of a reset name writes its register
     (step 5); of the arguments sets what the arguments are (the call protocol); of the scope or registers to
     themselves is a frame restore, nothing; anything else refuses (`island-frame-write`).
   - `read`/`write` of the top of frame stack 0 (`stack[stack.length - 1]`) are the return slot;
     of the arguments a property read on register 0; of other owner storage refuse; any other is
     `property-read` / `property-write`; `delete` is `property-delete`.
   - `push`/`pop` on an owner stack move a slot: a machine object (an owner role, a scope copy, a
     record) is kept as itself, any other value written into the slot register; `splice` from a
     constant index takes the slots above it (a machine object among them refuses `island-stack`).
     On any other value they are a call of the helper the handler called, the prelude's bound
     method, with the value first: `e(r, x)`. The prelude captured the method when the program
     started; naming it live (`Array.prototype.push`) would reach a method a page put there later.
   - `call` is a `call`: receiver `none` for a `null` or `undefined` receiver; arguments `fixed`
     for listed ones and for spliced slots, else `array-register`. With a receiver:
     - **A method call.** The handler reads `o[k]` for the method, then `o` again for the
       receiver (`i = (i = v[y])[l[U]]; r = v[y]; a(i, r, args)`). Where both reads are of one host
       name or the global object at one constant key, with only reads between, the receiver is
       the first read and the second is not written; the backend writes `o[k](args)`. This rests
       on the decode's assumption that reading a host slot runs no code: the host's arrays (`v`,
       `l`) are only ever indexed, so no code reaches them to set an accessor.
     - **Any other call through a helper**, the prelude's bound `apply` or `call`, is a call of
       that helper as the handler made it: `a(f, o, args)`, `o(f, r, x)`. Neither form names a
       built-in a page could replace after the program started. Where an earlier instruction read
       `f` off `o`, the register fold then writes the method call
       ([`fold-temporaries`, step 5](../fold-temporaries.md#2-algorithm)).
     - Otherwise the receiver is its register.
     `construct` is a `call` in construct mode. A `record` is kept as itself.
   - `throw` of a signal record whose tag is the frame's return tag is a `return` of its carried
     value; of a completion record, the bytecode try's ([`try-protocol`](try-protocol.md)); of
     anything else a `throw`. `unbound` throws
     `new ReferenceError(name + " is not defined")`.
   - The interpreter's global read, `name in <global object> ? <global object>[name] :
     unbound(name)`, is lowered as the `if` effect it is (step 3), never as the model's
     `global-read`: the check through the program's own global object and the interpreter's
     message are kept, since the target is a browser script whose environment checks take the miss
     path where a global is absent. It reads as `if (!(name in k)) throw new ReferenceError(…)`,
     then the read. A bare name would throw the engine's own message, and the backend's checked
     form reads `globalThis`, which an engine without it lacks where the program's own chain falls
     back to `self` or `window`. One name is the exception: the global object's `undefined` is
     neither writable nor configurable, so it is there and holds `undefined` in every
     environment. A test `"undefined" in <global object>` (the name a constant on the path) is
     decided true, and a read `<global object>["undefined"]` is the constant `undefined`: no check,
     no read.
   - `closure` is a `closure` of the function whose entry it names, with no captures.
   - `try-finally` (the call protocol) lowers its body, then its finalizer.
7. **Unreached instructions.** The model keeps code no path runs (the boundary's
   [reachability](../../switch/vm-switch-boundary.md#reachability-and-layout)): each instruction no
   function reaches is lowered into the root from a flow started at it, as is everything that flow
   reaches, skipping the try protocol's own PCs; the backend drops what no edge reaches. There a
   thrown completion record is made by its own constructor and thrown, as the handler would.

Worked example, the template of `island-template.js`, as the backend writes the model:

```js
(function () {
  function __recovered_function_0() {
    let __recovered_r_0_3;
    __recovered_r_0_3 = function (...__recovered_r_1_0) {
      let __recovered_r_1_1;
      __recovered_r_1_1 = __recovered_r_1_0[0];
      return __recovered_r_1_1 + 10;
    }(5);
    v[0] = __recovered_r_0_3;
    v[1] = "hi";
    return __recovered_r_0_3;
  }
  __recovered_function_0();
})();
```

The closure (made by instruction 0, entry 10) is called with the pushed 5; its return signal is a
`return`; the blob string is a literal; instruction 8, jumped over, is in the model and not written.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `lowerIsland(read)` | `{ model }`, a `decode-js-vm-switch.v2` model with one rest parameter per function and no captures; or `{ refusal, detail }`. | `decode-islands.js`, `lower-island.test.js` |

Components: `FunctionBuilder` (registers, labels, jumps, branches, closures; one PC counter for the
whole model), `registerCount`, `unreachedRegions`, `entryCases`, `lowerStates`, `assemble` in
`lower.js`; `InstructionLowering` (`run`, `step`, `keepEntryValue` for step 5 and one
method per effect) in `lower-effects.js`;
`CallLowering` (`call`, `methodObject`, `repeatedRead`, `helperCall`, `arrayMethod`) in
`lower-calls.js`;
`TryLowering` in `lower-try.js` ([`try-protocol`](try-protocol.md)); `ValueLowering` (`resolve`, `resolveOwn`, `resolveConstants`, `reg`, `into`, `choose`) and `Path`
(what a path knows: depths, constants, the register copies, effect results, slots kept as
themselves, decided tests, the arguments, the next PC) in `lower-values.js`; `LoweringRefusal` in
`lowering-refusal.js`.

### Refusals

| Code | When |
|---|---|
| `island-storage` | owner storage read where it holds no constant, or written with a non-constant |
| `island-stack` | a splice from a non-constant index, or of a machine object |
| `island-frame-write` | a frame role written with something other than itself |
| `island-try` | the bytecode try protocol's ([`try-protocol`](try-protocol.md#refusals)) |
| `island-lower-value`, `island-lower-read`, `island-lower-write`, `island-lower-pc`, `island-lower-effect`, `island-lower-register`, `island-lower-reset`, `island-lower-label`, `island-lower-closure` | a value, place, PC or effect outside the steps above |
| `island-unreached` | the flow from an unreached instruction refuses |

## 5. Known Gaps

- A call with a `null` or `undefined` receiver is written as a call with none: a strict-mode
  callee sees `undefined` where the handler passed `null`. The sample's callees are sloppy host
  functions and built-ins that do not read `this` for these calls; no case tells the two apart.
- A call of what is no function throws a `TypeError` in both, but its message differs: the engine
  quotes the callee's source, whose names the decode changes, and an island's call through the
  bound `apply` ("Function.prototype.apply was called on undefined") is written as the method call
  ("o.k is not a function"). A program that reports its errors sends the other text.

## 6. Source

[islands/lower.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lower.js),
[islands/lower-effects.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lower-effects.js),
[islands/lower-calls.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lower-calls.js),
[islands/lower-values.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lower-values.js),
[islands/lowering-refusal.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lowering-refusal.js).

## 7. Fixtures

[lower-island.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/lower-island.test.js) lowers
the template island, writes it with `emitVmSwitchProgram`, puts it where the island's IIFE was and
runs it against the original.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template: a closure called with a pushed argument, a blob string, a jump | Same result; no interpreter left | "the lowered island behaves as the island: …" |
| An instruction only a jump passes | In the model, not written | "an instruction no path reaches is in the model, and the backend drops it" |
| A conditional jump over two instructions, taken and not | An `if` on the host value, same results | [decode-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode-islands.test.js), "a conditional jump is an if" |
| A conditional jump back | A `do` loop, same result | the same file, "a conditional jump back is a loop" |
| A closure called twice | Same result | "a closure called twice runs twice" |
| A register swap through a temporary | The old value kept | "a register written while its old value is still read keeps the old value: a swap" |
| The sample's counter, one argument, decoded whole | `return r[0] + 10;` alone in the closure, same result | [lower-calls.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/lower-calls.test.js), "an argument counter leaves nothing of its step" |
| An argument counter (a reset name) stepped twice, its old and last values read; two arguments | Same result (step 5) | "a counter stepped twice in one instruction, both values read" |
| A counter stepped on one side of a run-time test | Same result | "a counter stepped on one side of a run-time test only" |
| A global read through the global object (the sample's handler, the name a blob string) | Same result; the check kept through the global object, written as a guard whose body is the throw, the write after it under no `if` | [decode-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode-islands.test.js), "a global read keeps its check through the global object, written as a guard" |
| A global the environment lacks | The interpreter's `ReferenceError` and message, as the original | the same file, "a global the environment lacks throws the interpreter's ReferenceError" |
| A read of the global named `undefined` | Same result; neither the check nor the read written | the same file, "a read of the global named undefined is the constant: its check can never miss" |
| A method call whose handler reads its object twice | `v[1]["push"](…)`, no `Reflect`; same result | [lower-calls.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/lower-calls.test.js), "a method call whose handler reads its object twice is one method call" |
| A push through the bound helper, `Array.prototype.push` hooked after the prelude | `e(v[1], "mk")`; the hook never receives the value, as in the original | the same file, "a push through the bound helper calls the helper, which a later hook does not reach" |
| A call with a receiver through the bound `apply` | `a(v[3], v[1], [...])`, same result | the same file, "a call with a receiver through the bound apply calls the helper" |
| An array pushed onto, then constructed with (the interpreter's `new F(...args)`) | One array, `new v[3]("0+$")`, same result | the same file, "an array the handler pushes onto, then constructs with, is one array" |
| An array made into a register, pushed onto and stored by later instructions | `v[0] = ["mk"];`, same result | the same file, "an array made into a register is the one later instructions push onto and store" |
| The real target | No check of a name on the global object left nested | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
| Owner storage written with a register value | `island-storage` | "owner storage written with a run-time value is refused" |
| The real target | Every island lowered | |
