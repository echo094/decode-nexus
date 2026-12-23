# fymodule.js

Target: **fymodule**, a target with no encoder available, known by a sample and named for the
`fyModule` its script registers itself as. Its architecture, the layers it decodes and leaves, and
its docs are in the [fymodule pipeline map](../pipelines/fymodule.md).

`-t fymodule` runs the fymodule frontend, `decodeFymodule`
([`frontend-driver`](../vm/fymodule/frontend-driver.md)), over the input and returns the decoded
source: the numbers written through a `parseInt` alias folded, the case wrappers inlined, each
flattened loop the frontend can prove written as structured statements by the shared backend, each
slot-state loop made one switch level, each bytecode island it can read whole written as the program it runs, and
the stages after them ([order](../pipelines/fymodule.md#frontend-order)), the string tables' decode
among them. It never runs the input.

- **Result.** The decoded source as a string, whatever was refused: a refused loop, wrapper or
  island stays as written. A source that does not parse throws.
- **Log.** One debug line with the census's counts: `parseInt` literals folded and kept and aliases
  refused, wrappers inlined and refused, loops lowered, switched and refused, islands decoded and
  refused. The codes are in the census `decodeFymodule` returns; `scripts/fymodule-census.mjs`
  prints them ([map](../pipelines/fymodule.md#fixtures)).

Source: [src/plugin/fymodule.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/plugin/fymodule.js). Test:
[entry.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/entry.test.js).
