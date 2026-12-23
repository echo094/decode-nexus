# Decode the islands

Pipeline stage: `decode-islands` ([map](../../pipelines/fymodule.md#frontend-order)).

## 1. Target

Each bytecode island the frontend can read whole is written as the program it runs: the island's
owner IIFE, which holds the bytecode, the interpreter and its machinery, is replaced by a program of
structured functions over the host's arrays (`v[]`, `l[]`) and globals. An island refused anywhere
stays as it was, alone; the rest are decoded around it. The stage never runs the program.

Its input is the host tree after the outer flattening is undone ([`frontend-driver`](frontend-driver.md)):
only then is each interpreter's fetch one expression the matcher finds. Its output is that tree with
each decoded owner's call replaced.

## 2. Algorithm

1. **Find** the islands ([`find-islands`](islands/find-islands.md)); a matcher refusal is recorded.
2. **Per island**, in the matcher's order:
   1. **Read** it ([`read-island`](islands/read-island.md)) with its program's helpers
      ([`read-prelude`](islands/read-prelude.md), read once per outer function). The read
      includes the owner ([`read-owner`](islands/read-owner.md)): where the root starts, and the
      proof that the owner acts only on its own names.
   2. **Lower** it to a program model ([`lower`](islands/lower.md)), one model function per island
      function, the host's arrays and globals as host code
      ([boundary](../switch/vm-switch-boundary.md#host-code)).
   3. **Write** the model with the backend's program driver, `emitVmSwitchProgram`, and take the
      program's call from its tree: `(function () { … })()`.
   4. Record the owner's call and that program call as a pair; or, on any refusal, the refusal.
3. **Replace** every recorded owner call by its program call in one walk over the tree, after
   every island is read: no island's read sees another's program.
4. **Mark** the helpers: in each outer function a decoded island sits in, every declarator of the
   [prelude](islands/read-prelude.md) that captures a built-in, itself (`c = Uint16Array`) or bound
   (`e = Y(sl)`), for a name nothing writes again (`builtinCaptures`). The interpreters were given the
   set whole, the readers they never call among them, and the source held none of it.

Why the replacement keeps behaviour: the owner's call and the program's are both expressions whose
value is `undefined` ([`read-owner`](islands/read-owner.md): the owner returns nothing); both are
called with no receiver; the owner's own names are read by nothing outside it, so dropping them
loses nothing; and an error the interpreter gives up on, which the owner rethrows, the program
throws natively.

Worked example (synthetic, the [template](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/island-template.js),
shortened):

```js
// before: the owner, its interpreter F, the fill, the start and the rethrow
!function () {
  function F(param) { /* fetch z[U = 4 * h], the flag tree, the handlers */ }
  var y, y0, f;
  (y0 = []).push(104, 105, 33);          // a blob: "hi!"
  var W = new c(y0);
  f = -1, (y = []).push(/* words */);
  var z = y, r = [], /* … */ m = 0, h = void 0;
  var res = o(F, this, 0);               // the start: the root at PC 0
  if (m) throw m = 0, res;               // the rethrow
}();
// after: the program; the host statement's `!` stays
!function () {
  function __recovered_function_0() {
    let __recovered_r_0_3;
    __recovered_r_0_3 = function (...__recovered_r_1_0) {   // the island's closure
      let __recovered_r_1_1;
      __recovered_r_1_1 = __recovered_r_1_0[0];
      return __recovered_r_1_1 + 10;
    }(5);
    v[0] = __recovered_r_0_3;
    v[1] = "hi";                          // a blob string, folded
    return __recovered_r_0_3;
  }
  __recovered_function_0();
}();
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `decodeIslands(ast)` | Decodes the islands of `ast` in place. Returns `{ decoded, refusals, programs }`: `decoded` each `{ line, functions }` (the island's line, its program's function count); `refusals` each `{ code, message, line }`; `programs` one `{ call, top, helpers }` per decoded island (its program call node now in `ast`, the outer function whose prelude it read, that prelude's helpers), for [`fold-temporaries`](fold-temporaries.md) and [`inline-island-programs`](inline-island-programs.md). | `decode.js` |

Components (`islands/decode-islands.js`): `programCall` (steps 2.1 to 2.3), `replaceNodes` (step 3).

- **Refusal records.** Each island's run goes through `declines('fymodule-frontend')`: a refusal the
  read or the lowering returns keeps its code and detail; a `fymodule-frontend` or `vm-switch` refusal
  thrown keeps its code; any other exception becomes `unexpected-exception`
  ([protocol](../../pipelines/vm-switch.md#refusals)). The matcher's refusals keep their codes.
- **Atomicity.** Nothing changes the tree before step 3, and step 3 replaces only proved pairs: a
  refused island is untouched ([F1](../../../decoding-method/rules.md#f1)). The reads fold string
  sites in their own records, not in the tree.
- **Output.** The program's nodes are the backend's tree, the same nodes it printed and checked by
  a fresh parse. The stage is the driver's last: no derived state (scope, cached paths) is read
  after it, and the driver prints the tree ([F3](../../../decoding-method/rules.md#f3)).

### Refusals

Every code of [`find-islands`](islands/find-islands.md#refusals), [`read-island`](islands/read-island.md#refusals)
and its parts, [`lower`](islands/lower.md) and the backend reaches the census as given, with the
island's line; `unexpected-exception` for an exception that is no refusal.

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| The interpreter's handler dispatch as structured code, its fetch one expression | the fymodule flattening over the interpreter, undone by the loop lowering | read; before it, no island is found |
| Bytecode words as number literals | the `parseInt` literal form, undone by [`fold-parse-int-literals`](fold-parse-int-literals.md) | read as words |
| The owner's call as an expression statement's operand (`!function () { … }()`) | the encoder | the call replaced, its operator kept |
| Helpers (`o`, `a`, `e`, `u`, `t`, `g`, `q`, `O`, `bl`) at the outer function's top | the encoder | read; the built-ins among them marked as the machinery's ([step 4](#2-algorithm)), so [`remove-unread-writes`](remove-unread-writes.md) drops each nothing reads |

## 5. Known Gaps

- An alias of a built-in the program made for itself in the prelude, and never read, is not told
  apart from the interpreters' helpers: it goes with them.
- A program keeps the backend's register temporaries (`__recovered_r_*`) where moving a value
  could matter to the backend, and its wrappers; [`fold-temporaries`](fold-temporaries.md)
  folds the temporaries and [`inline-island-programs`](inline-island-programs.md) writes the
  program in place of its call.

## 6. Source

[islands/decode-islands.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/decode-islands.js);
called last by `decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js)
([`frontend-driver`](frontend-driver.md)).

## 7. Fixtures

[decode-islands.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode-islands.test.js) decodes
the template with `decodeFymodule` and runs the original and the decoded program.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| The template island | Decoded, none refused; no island left; the same result | "the decode writes each island as its program in place of its IIFE" |
| The root started after PC 0 | The same result | "the root starts at the PC the owner starts its interpreter at" |
| An error the interpreter gives up on | The same error thrown | "an error the interpreter gives up on is thrown by the program as by the owner" |
| An owner that writes outside itself | `island-owner`, the island kept | "an owner statement that acts outside the owner keeps the island as it is" |
| The real target | Every island decoded, none left or refused | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
