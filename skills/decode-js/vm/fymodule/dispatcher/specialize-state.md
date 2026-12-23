# Specialize a state

Part of the [`dispatcher` module](../dispatcher.md). Used by
[`lower-region-model`](../lower-region-model.md) for every state a region reaches and by
[`slot-state-loops`](../slot-state-loops.md) for every value under a mask
([map](../../../pipelines/fymodule.md#frontend-order)).

## 2. Algorithm

A case runs several states, each picking its own branches by the header fields. Once the state
value is fixed, the header values are fixed too, and every test that reads only them has one
outcome. Specializing a state writes the statements that value runs, with those tests gone, so the
readers see each state's own code and never a field.

1. **Decode** the value ([read-dispatcher](read-dispatcher.md#2-algorithm)): its header values and
   the case it enters. No case entered gives no statements.
2. **Take the case's statements and every later case's**, cloned: the cases after it run on until a
   transfer, as a `switch` falls through. A `break` among them stays; its reader treats it as the
   end of the pass.
3. **Place the header.** Each read of a header variable that is the host's binding
   ([`host-names`](../host-names.md)) becomes its value as a literal. A read inside a nested
   function refuses: the function may run in a later pass, when the header holds another value. A
   write refuses: the value is then no longer the dispatcher's.
4. **Fold what the header decides.** A test is *decided* when it reads a placed literal and
   evaluates to a constant ([evaluator](read-dispatcher.md#2-algorithm)). A decided `if` becomes the
   statements of the branch it takes (a block's own statements, unless the block declares a lexical
   name); a decided `?:` becomes the arm it takes; a `&&`, `||` or `??` whose left side is decided
   becomes the side it evaluates to. After the folds, an expression statement that is only a
   literal is dropped, and so is a literal that is not the last item of a sequence, except where
   that sequence is called (a call's callee, a tag) and what is left is a member: it stays
   `(0, X)`. Nested functions are not entered. A test the header does not decide stays as written.

The folds preserve behaviour because a decided test is a constant computation: evaluating it ahead
runs nothing, and a header value cannot change within a pass (no case writes it, step 3). A
dropped literal runs nothing either; the one thing a sequence's position decides is `this`: a call
of `(0, h.f)` passes none, a call of `h.f` passes `h`, so a called member keeps its sequence.

Worked example, synthetic (`decode.test.js`, wrappers already inlined): state 2 of

```js
case 0: 0 == K ? (out = x * 2, S = x > 0 ? 1 : 2) : (out = -x * 2, S = void 0); break;
```

decodes to case 0 with `K = 1`. Placing gives `0 == 1 ? (…) : (…)`; the test reads the placed `1`
and evaluates to false, so the statement becomes `out = -x * 2, S = void 0;`, followed by `break;`.
State 0 gives `out = x * 2, S = x > 0 ? 1 : 2; break;`: `x > 0` reads no header value and stays.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `specializeState(dispatcher, value)` | The statements state `value` runs, specialized (fresh nodes); an empty list when it enters no case; or a refusal. | `lower.js`, `slot-switch.js` |

Components (`specialize.js`):

| Component | Does |
|---|---|
| `placeHeader(root, header)` | Step 3 over a block of the cloned statements; returns the set of placed literal nodes (each literal and its sub-nodes, since a negative number is a unary minus over a literal). |
| `StateFolding` | Step 4: `statement` folds an `if` and drops a literal statement, `expression` folds `?:`, logical expressions and sequences, `children` recurses through any other node, never into a function. A test counts as decided only if it holds a placed literal, so a test that was constant in the source is left as the source wrote it. |

The result is a list of fresh nodes; the dispatcher's own nodes are never changed, so the same
case can be specialized for every state that enters it.

### Refusals

| Code | When |
|---|---|
| `header-captured` | a header variable is read inside a nested function of the state's statements |
| `header-written` | a header variable is written in a case |

The `read-dispatcher` refusals of step 1 pass through.

## 5. Known Gaps

- A test that reads a header value beside an operand that is not constant (`x && 0 == K`, where
  the decided part is not the left side) stays as written, with the literal placed.
- Wrappers must be inlined first: a wrapped case reads its header inside a function and refuses
  `header-captured` ([`inline-wrappers`](../inline-wrappers.md) runs before any loop is lowered).

## 6. Source

| File | Holds |
|---|---|
| [specialize.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/dispatcher/specialize.js) | `specializeState`, `placeHeader`, `StateFolding` (`decided`, `statement`, `expression`, `children`) |

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| One case running two states by a header field, each folded to its own branch | No header variable left; behaves as the original | `decode.test.js`, "a flattened loop with wrapped cases becomes structured code" (its output has no `switch` and no header) |
| A case reading no header field, entered by two mask values | One arm for both values | `decode.test.js`, "a slot state other code may write becomes one switch level over its mask" (`case 1: case 3:`) |
| A member called through a sequence, `(0, h.f)()`, the callee reading `this` | `(0, h.f)()` kept; behaves as the original | `decode.test.js`, "a member called through a sequence keeps the sequence when its state is specialized" |
| A header written in a case, through a pattern (`[K] = [1]`) | Refused `header-written`, the loop kept | `decode.test.js`, "a loop whose case writes a header variable through a pattern is refused, the loop kept" |
| A header read in a nested function | Refused, the loop kept | |
