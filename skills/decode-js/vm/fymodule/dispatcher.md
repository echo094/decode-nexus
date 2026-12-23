# The `dispatcher` module

Module of the fymodule decoder ([map](../../pipelines/fymodule.md#modules)); code in
[`src/vm/fymodule/`](https://github.com/echo094/decode-js/tree/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule) (`dispatcher.js`, `constant-value.js`,
`specialize.js`).

## 1. Target

`dispatcher` reads a flattened loop of the fymodule outer layer by its dispatcher: the loop test
against `undefined`, the header that splits the state into fields, and the switch over one of them.
It is what tells the frontend which statements one state value runs.

It reads:

- a `for` statement of the host program, as Babel nodes;
- a state value, a number the loop's state may hold.

It provides:

- the recognition of a dispatcher loop, and its parts: the state (a variable or an array slot), the
  init's other writes, the initial state, the header's declarators, the switch (the dispatcher
  record, [read-dispatcher](dispatcher/read-dispatcher.md));
- for one state value, what the dispatcher's own arithmetic computes: each header variable's value
  and the case the switch enters;
- for one state value, the statements it runs, the header read as constants and every test those
  constants decide folded ([specialize-state](dispatcher/specialize-state.md));
- the role of each declarator a dispatcher loop owns, and the state's occurrences in a scope;
- the `fymodule-frontend` refusal, which every fymodule transform but the wrapper inlining throws.

It never:

- executes the target. A value is computed only by the module's own evaluator, over literals and
  the values it was given, with JavaScript's operators on primitives;
- changes the loop it reads. Specialization works on clones;
- decides where control goes after a state: a state write, a `break`, a label are the readers'
  ([`lower-region-model`](lower-region-model.md), [`slot-state-loops`](slot-state-loops.md)).

## 4. Dependencies

| Imports | For |
|---|---|
| `@babel/types` | Node tests, clones, literals |
| [`host-names`](host-names.md) | The host binding of a state, header or array name |
| `src/vm/decline.js` (`declines`) | The `fymodule-frontend` refusal ([protocol](../../pipelines/vm-switch.md#refusals)) |

The rule is one-way: the module imports nothing else of the frontend and nothing of the backend.
The transforms and the driver import it ([imports](../../pipelines/fymodule.md#imports)).

## Index

| Sub-doc | Responsibility | Files | Entry points |
|---|---|---|---|
| [`read-dispatcher`](dispatcher/read-dispatcher.md) | Recognizing a dispatcher loop, reading its parts, decoding a state value; the constant evaluator | `dispatcher.js`, `constant-value.js` | `isDispatcherLoop`, `readDispatcher`, `decodeState`, `dispatcherRoles`, `stateOccurrences`, `decline`; `evaluateConstant` |
| [`specialize-state`](dispatcher/specialize-state.md) | The statements one state value runs, specialized | `specialize.js` | `specializeState` |
