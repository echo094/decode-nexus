# Read a dispatcher loop

Part of the [`dispatcher` module](../dispatcher.md). Used by every fymodule stage that reads a
flattened loop ([map](../../../pipelines/fymodule.md#frontend-order)).

## 2. Algorithm

The fymodule outer layer writes each flattened block as a loop whose state selects, every pass, a
case and a set of header values:

```js
for (var S = 2; void 0 !== S;) {          // the loop runs until a case writes `S = void 0`
  var T = 1 & S,                          // header: fields of the state
    K = 1 & S >> 1;
  switch (T) {                            // the switch over one field
    case 0: 0 == K ? (out = x * 2, S = x > 0 ? 1 : 2) : (out = -x * 2, S = void 0); break;
    case 1: ...
  }
}
```

A case runs several states: its body selects among them by the other header fields (`K` above).
Nothing in the loop says which state values exist or what a header holds; the dispatcher's own
arithmetic does. So the reader recognizes the loop by what it runs (the test against `undefined`,
the header, the switch) and computes, for a given state value, what that arithmetic gives
([F4](../../../../decoding-method/rules.md#f4)): it never guesses a state's case from a name, a
layout or a case's position.

1. **Recognize.** A `for` with no update, whose test is `void 0 !== S`, where `S` is an identifier
   or a slot `a[N]` (an identifier indexed by a numeric literal), and whose body is a block of
   exactly two statements: a `var` declaration (the header) and a `switch`. Any other loop is not a
   dispatcher and is left alone.
2. **Read the parts.** The init writes the state last: either `var S = v` (one declarator, the
   state's own) or an expression whose last item is `S = v`, the items before it being the init's
   other writes (its *prefix*, kept and run before the region). The initial value `v` must
   evaluate to a constant. The header's declarators split into those with an initializer (the
   header proper) and bare ones, which declare a name the cases use.
3. **Decode a state value.** Each header initializer is evaluated in order, with the state's value
   and the values of the header variables before it known; then the discriminant; then the case
   tests in order, each a constant, until one is strictly equal to the discriminant. With no match
   the `default` case is entered, and with no `default` none. This is the order and the comparison
   a JavaScript `switch` uses, and every operand is a constant, so evaluating ahead runs nothing.

Worked example (the loop above, synthetic, from `decode.test.js`): state 2 gives `T = 1 & 2 = 0`,
`K = 1 & (2 >> 1) = 1`; the discriminant `T` is 0, so case 0 is entered with `K = 1`. State 1 gives
`T = 1`, `K = 0`, case 1. State 3 would give case 1 with `K = 1`.

**The evaluator.** `evaluateConstant(node, known)` is the dispatcher's arithmetic read statically.
A node is first looked up in `known` (the state node, compared by node equivalence, so `v[1]`
matches every `v[1]`; then a known name); otherwise numeric, string, Boolean and null literals,
the unary operators `- + ! ~ void`, the binary arithmetic, bitwise, shift, relational and equality
operators, `&&`, `||` and `??` with their short circuit, and `?:` evaluate by JavaScript's own
operators. Every operand and result must be a primitive, since an object operand would run its
conversions. Anything else (an unknown name, a call, `typeof`, `in`, a template) is no constant.

## 3. Implementation

### Exports another file imports

| Export | File | Contract | Imported by |
|---|---|---|---|
| `isDispatcherLoop(node)` | `dispatcher.js` | Step 1. | `loop-lowering.js`; `scripts/fymodule-census.mjs` (its loop axis) |
| `readDispatcher(node)` | `dispatcher.js` | The dispatcher record below, or a refusal. | `loop-lowering.js` |
| `readInit(node, state)` | `dispatcher.js` | `{ prefix, value }`: the init's expressions before its write of the state, and the node it writes; `loop-init` when the init does not end by writing the state. | `slot-switch.js` (reading a switched loop back) |
| `decodeState(dispatcher, value)` | `dispatcher.js` | `{ header, caseIndex }`: the header values (a `Map` by name) and the index of the case entered, -1 for none. | `specialize.js` |
| `dispatcherRoles(ast)` | `dispatcher.js` | A `Map` from each declarator a dispatcher loop of `ast` owns to its role: `state` (a declarator of the init's `var`), `header` (initialized), `bare`. | `wrappers.js` |
| `stateOccurrences(root, state)` | `dispatcher.js` | The state's occurrences in `root`, as [`hostOccurrences`](../host-names.md) gives them: for a variable, its name's; for a slot `a[N]`, each member expression on the host's `a` equivalent to the slot, reported as that member node with its own parent and key. | `loop-lowering.js`, `lower.js` |
| `decline(code, message)` | `dispatcher.js` | The `fymodule-frontend` refusal. | `specialize.js`, `lower.js`, `slot-switch.js`, `loop-lowering.js` |
| `evaluateConstant(node, known)` | `constant-value.js` | `{ value }` or null; `known` is `{ state, value, names }`, defaulting to nothing known. | `dispatcher.js`, `specialize.js`, `lower.js`, `slot-switch.js` |

### The dispatcher record

```js
{
  loop,       // the for statement
  state,      // the state node: an Identifier, or a MemberExpression a[N]
  prefix,     // the init's expressions before the state's write, in order
  initial,    // the initial state value
  header,     // the header's declarators with an initializer, in order
  bare,       // the header's declarators without one
  dispatch,   // the SwitchStatement
}
```

### Refusals

All are `fymodule-frontend` refusals ([map](../../../pipelines/fymodule.md#refusals)).

| Code | When |
|---|---|
| `not-a-dispatcher` | `readDispatcher` on a loop step 1 does not recognize |
| `loop-init` | the init declares more than the state, does not end by writing it, or writes a value that is no constant |
| `header-not-constant` | a header declarator is a pattern, or its initializer is not arithmetic over the state and the earlier header values |
| `discriminant-not-constant` | the discriminant is not such arithmetic |
| `case-test-not-constant` | a case test met before the match is not a constant |

## 5. Known Gaps

- Case tests after the matching one are not evaluated, so a non-constant test there does not
  refuse; it is never reached for this value, as in the source.
- A header that reads anything but the state and the earlier header variables refuses the loop;
  no such header is known in the sample.

## 6. Source

| File | Holds |
|---|---|
| [dispatcher.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/dispatcher/dispatcher.js) | `isDispatcherLoop` (`loopState`, `loopParts`), `readDispatcher` (`readInit`), `decodeState`, `dispatcherRoles`, `stateOccurrences`, `decline` |
| [constant-value.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/dispatcher/constant-value.js) | `evaluateConstant` (`knownValue`, the node evaluators, the operators of `syntax/operators.js`) |

## 7. Fixtures

No test calls the reader directly; the fymodule tests run `decodeFymodule` over hand-written loops in the
fymodule template and run each against its original
([decode.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/decode.test.js)).

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A `var S` loop whose header has two fields, the switch over one | Every state decoded to its case and fields; the decode behaves as the original | `decode.test.js`, "a flattened loop with wrapped cases becomes structured code" |
| A slot state `v[1]`, its init an assignment | Read as a dispatcher; its occurrences are the slot's | `decode.test.js`, "a slot state other code may write becomes one switch level over its mask" |
| No `default`, no matching case | None entered | |
| Each refusal code above | Refused, the loop kept | |
| The real outer layer | Every flattened loop of the sample read | the fymodule map's [sample row](../../../pipelines/fymodule.md#fixtures) |
