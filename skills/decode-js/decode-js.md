# decode-js — Deobfuscator Reference

Reference for the deobfuscator vendored at `decoder/decode-js` (submodule, upstream
echo094/decode-js). Source permalinks name the commit that verified the passage: the jsconfuser
work targets [`6c974fb`](https://github.com/echo094/decode-js/commit/6c974fb5720518fac9c6b3d4cf558ba90ef9f8e7),
which merged that target, while the obfuscatorx work and its touched shared visitors target
[`6cacb63`](https://github.com/echo094/decode-js/commit/6cacb633ceedf0812fe31f951ba8f41ffb431ca1),
which merged obfuscatorx to `main`, and the VM decoder's docs target
[`f2a144a`](https://github.com/echo094/decode-js/commit/f2a144aaad296011fdf410be91e614b4b39c2e32),
the last commit of its second frontend. This is a **decoder**: it takes obfuscated JavaScript and
reverses it back toward readable source, one obfuscator family at a time.

When a pass needs more detail than this reference provides, the [test suite](tests.md)
(`decoder/decode-js/test/`) pins down exact before/after behavior with concrete
`*.js` → `*.fix.js` fixture pairs, and each plugin's own source header comments cite the
upstream obfuscator versions and issue numbers the pass was written against.

## Babel + isolated-vm Foundation

decode-js uses [Babel](https://babeljs.io/) for AST work and
[isolated-vm](https://github.com/laverdet/isolated-vm) for safe evaluation. Its ordinary
source-rewrite passes are Babel visitor objects applied with `traverse`. The
[VM decoder](#the-vm-decoder-srcvm) is built differently: its stages take source or records
and return records, and it writes its output as a fresh program instead of rewriting the input
tree. It uses Babel to read the input and to build the output, and never the isolate.

- **`@babel/parser`** (`parse`) parses obfuscated source into a standard Babel AST.
  Ordinary AST plugin entry points commonly use `{ errorRecovery: true }` to retain imperfect
  input. The VM decoder parses with `errorRecovery: false` everywhere (its input, the program it
  emits and the residue check on that program), so a syntax error is a refusal, never a partial
  tree; each parse's other options are in its owner doc.
- **`@babel/traverse`** (`traverse`) walks the AST and applies each pass's visitor.
  `NodePath`, `Scope`, and `Binding` — used throughout for reference tracking and
  dead-code removal — are Babel's own abstractions. Passes lean heavily on
  `scope.getBinding(name)`, `binding.referencePaths`, and `scope.crawl()` to rewire and
  prune the tree after edits.
- **`@babel/types`** (imported as `t` everywhere) constructs and type-checks nodes:
  `t.stringLiteral(...)`, `t.isCallExpression(...)`, etc.
- **`@babel/generator`** (`generator`) prints the AST back to source text — both for the
  final output and, crucially, to serialize AST fragments back into **strings** that get
  fed to the sandbox (see below).

All four `@babel/*` packages are pinned `^8.0.0` runtime `dependencies`; `isolated-vm`
is pinned `^7.0.0`. Node **26.x** is required (`engines` in `package.json`, per README) —
the exact version tracks `isolated-vm`'s native-build compatibility table.

**Import style:** Babel 8 ships native ESM, so `import generator from '@babel/generator'`
and `import traverse from '@babel/traverse'` resolve to the callable function directly.
Don't use the older CJS-interop shim (`import _generate from '@babel/generator'; const
generator = _generate.default`) — under Babel 8 that leaves `generator`/`traverse`
`undefined`, failing at call time (`TypeError: ... is not a function`) rather than at
import time, so a copy-pasted file using the old shim can look fine until actually
invoked. `c8a97a6` (`refactor(decode-js): use direct ESM default imports for Babel 8`)
converted the whole codebase to the direct-import form; if a file using the old shim
turns up, that's a sign it was added or last touched before that migration and is worth
double-checking, not a pattern to extend.

### Sandbox-assisted partial evaluation (the core decode technique)

The signature move shared by the heavier plugins (`obfuscator`, `sojson`, `sojsonv7`)
is not pure AST rewriting — it is **running the obfuscator's own helper code inside a
sandbox and substituting the results back into the AST**:

```js
const isolate = new ivm.Isolate()
const globalContext = isolate.createContextSync()
function virtualGlobalEval(jsStr) {
  return globalContext.evalSync(String(jsStr))
}
```

The pattern: locate the obfuscator's string-array + decoder-wrapper functions, serialize
them with `generator(...).code`, `virtualGlobalEval` them into the isolate to define the
real decoder, then walk every call site (`binding.referencePaths`), re-evaluate each call
string in the isolate, and `replaceWith(t.stringLiteral(result))`. Chained/nested decoder
functions are handled by a depth-first walk (`dfs` in `obfuscator.js`) that accumulates
parent definitions before evaluating a child. `isolated-vm` is what makes this safe —
the untrusted decoder logic runs with no access to the host. The lighter plugins
(`jjencode`, `common`) use the host `eval`/pure-AST work instead of the isolate; see each
plugin doc for which.

**When to reach for the isolate, and when not to.** Sandbox it whenever decoding a value
means *running* an algorithm rather than matching a fixed AST shape — a parameterized encode
function, a hash, a checksum, anything whose implementation the obfuscator gets to choose.
Re-implementing such an algorithm in the decoder only ever covers the version you read, and
refusing to decode it is worse. Don't reach for it otherwise: a pass whose inputs are already
literal AST nodes (`duplicate-literal.js` is the clean example) needs no evaluation at all,
and the isolate would only add a failure mode.

## Skill Layout

This package is built incrementally (per
[Studying a new encoder/decoder pair](../decoding-method/with-encoder.md)).
The root file below is complete; supporting files are added one plugin, visitor, or VM decoder doc
at a time as each is studied against source.

```
skills/decode-js/
├── decode-js.md      this file — Babel+isolated-vm foundation, source layout, the
│                     plugin roster, and the shared execution flow: the core decode
│                     workflow and algorithm
├── babel.md          Babel's Scope/Binding/NodePath semantics that several passes
│                     depend on — parent-scope lookup, the three definition spellings,
│                     name-is-not-identity, duplicate referencePaths, dead positions
├── pipelines/        one map per target built from modules and transforms: its
│   └── <target>.md   architecture (layers, code layout, stage order, records, refusals),
│                     the encoder steps each doc reverses, and the index of its docs
│                     (jsconfuser-vm, fymodule); and the map of the layer they share
│                     (vm-switch, the VM backend)
├── plugins/          one file per dispatch target (obfuscator family) — the pass
│                     pipeline it runs and the AST patterns it matches/reverses;
│   └── <type>.md     common, obfuscator, obfuscatorx, sojson, sojsonv7, jjencode, fymodule,
│                     jsconfuser, jsconfuser-vm, jsconfuser-vm-sequential, plus eval
│                     (shared pack/unpack helper). See the roster below
├── visitors/         one file per reusable src/visitor/*.js pass — see the
│   ├── <name>.md     Reusable Visitor Passes index below
│   ├── atomic/       one file per src/visitor/atomic/*.js pass — single-rewrite,
│   │   └── <name>.md plugin-agnostic visitors composed by a pipeline rather than
│   │                 run alone. Same kind as the flat files above; the folder is a
│   │                 grouping for new ones, not a different category
│   ├── jsconfuser/   one file per src/visitor/jsconfuser/*.js pass (plugin-specific,
│   │   └── <name>.md not reusable across obfuscator families) — added incrementally
│   │                 alongside decode-nexus's per-transform worklist
│   └── obfuscator/   same, for src/visitor/obfuscator/*.js (the obfuscatorx entry)
│       └── <name>.md
├── vm/               the VM decoder's docs, one folder per layer as in src/vm/. A module
│   │                 (code several transforms use) has a head doc and sub-docs; a
│   │                 transform (one pipeline stage item) has one doc. Each is named for
│   │                 its responsibility, not a source file. The pipeline map indexes
│   │                 every doc here
│   ├── jsconfuser-vm/ frontend
│   │   ├── source.md, source/        module: the input and the interpreter's source text
│   │   │                             (normalize-source, container)
│   │   ├── handlers.md, handlers/    module: each opcode's handler, found and named
│   │   │                             (locate-handlers, identify-handlers)
│   │   ├── wordcode.md, wordcode/    module: the word stream and its records (read-wordcode,
│   │   │                             validate-references, partition-functions,
│   │   │                             origin-addresses)
│   │   ├── observe.md                module: added-opcode handlers read as definitions
│   │   ├── standalone-decode.md, frontend-driver.md   the entry and the frontend driver
│   │   ├── normalize-*.md, timing-checks.md           transforms: one per recovery
│   │   └── lower-switch-model.md     transform: the lowering onto the model
│   ├── fymodule/      frontend: the target's outer flattening to region models
│   │   ├── dispatcher.md, dispatcher/ module: a flattened loop read by its dispatcher
│   │   │                             (read-dispatcher, specialize-state)
│   │   ├── host-names.md             module: a function's own occurrences of a name
│   │   ├── frontend-driver.md        the frontend driver
│   │   └── inline-wrappers.md, lower-region-model.md, fold-loop-flags.md,
│   │       slot-state-loops.md       transforms
│   └── switch/       backend
│       ├── vm-switch-boundary.md    module head: the model, the frontend/backend contract
│       ├── vm-switch-control.md     module sub-doc: the control solve every transform reads
│       ├── vm-switch-statements.md  transform: where each statement opens and closes
│       ├── vm-switch-values.md      transform: which values become expressions
│       └── vm-switch-emit.md        transform: the walk, the renderers, the drivers' code
├── tests.md          summary of test/ — Vitest config, harness, fixture layout, and the
│                     VM tests: cells, suites, proofs and the cell machinery
└── probes.md         how to build a throwaway probe against this decoder — the two
                      datasets and their regeneration recipe, plumbing skeletons, the
                      fail-closed-matcher instrument, and the ways a probe lies
```

## Source Layout (`decoder/decode-js/src/`)

```
src/
├── main.js                   CLI entry — parses -t/-i/-o argv, dispatches to one plugin
├── plugin/                   one file per obfuscator family; each exports (code)=>code
│   ├── common.js             default "common" — light local deobfuscation
│   ├── obfuscator.js         javascript-obfuscator (obfuscator.io) — the largest plugin
│   ├── obfuscatorx.js        the same obfuscator, era-aware
│   ├── sojson.js             sojson (jsjiami) — older versions
│   ├── sojsonv7.js           jsjiami.com.v7
│   ├── jjencode.js           jjencode (utf-8.jp) — string-extraction + eval, not AST
│   ├── fymodule.js           the `fyModule` script — the fymodule frontend's entry
│   ├── jsconfuser.js         js-confuser — flat sequence of shape-based passes
│   ├── jsconfuser-vm.js      js-confuser-vm — the VM decoder's entry; returns a record
│   ├── jsconfuser-vm-sequential.js  jsconfuser, then jsconfuser-vm, then a post-stage
│   └── eval.js               pack/unpack helper for eval-wrapped payloads (not a -t type)
├── visitor/                  Babel visitor passes applied by plugin traversals
│   ├── calculate-constant-exp.js     constant folding
│   ├── calculate-rstring.js          resolve r-string / .repeat-style constructions
│   ├── delete-extra.js               strip node .extra (raw literal formatting)
│   ├── delete-illegal-return.js      remove top-level IllegalReturn
│   ├── delete-nested-blocks.js       flatten redundant nested BlockStatements
│   ├── delete-unreachable-code.js    drop code after return/throw/break/continue
│   ├── delete-unused-var.js          prune unreferenced bindings
│   ├── lint-if-statement.js          normalize if bodies to BlockStatements
│   ├── merge-object.js               re-merge split object definitions
│   ├── parse-control-flow-storage.js decode control-flow "storage" object dispatch
│   ├── prune-if-branch.js            fold if() on constant tests
│   ├── remove-control-flow-ob.js     unflatten switch-based control flow
│   ├── split-assignment.js           hoist an assignment out of an expression
│   ├── split-sequence.js             split SequenceExpressions into statements
│   ├── split-variable-declaration.js split multi-declarator `var a,b,c`
│   ├── split-variable-declarator.js  split a single declarator's chained init
│   ├── atomic/                       single-rewrite visitors a pipeline composes
│   ├── jsconfuser/                   the jsconfuser plugin's own passes
│   └── obfuscator/                   the obfuscatorx plugin's own passes
├── vm/                       the VM decoder (below)
│   ├── decline.js            the refusal protocol every layer shares
│   ├── jsconfuser-vm/        frontend: encoded source to the model; knows the encoder
│   ├── fymodule/             frontend: its target's flattened loops to region models
│   └── switch/               backend: the model to JavaScript; knows only the model
└── utility/                  small shared helpers, imported by visitors and plugins alike
    ├── binding-def.js        resolve a binding to what it actually *defines*
    ├── check-func.js         `checkPattern` — subsequence "fingerprint" matching
    ├── logger.js             gated per-pass progress logging (off by default)
    └── safe-func.js          reference-count-gated deletion, literal/name reads, replace
```

Beside `src/`, `scripts/` holds the tools the tests and reviews run
(`jsconfuser-vm-cells/`, which generates the VM tests' encoded inputs; `render-vm-switch.mjs`,
a review rendering of the model; `check-folder-cycles.mjs`, part of lint; `proof-census.mjs`, which applies each recorded proof's
break to the cells it protects), and `test/` mirrors
`src/` ([tests.md](tests.md)).

`src/utility/` holds the four helpers every plugin family may draw on. `safe-func.js` is
the one to reach for by default: `safeDeleteNode` is the reference-count-gated deletion
idiom used for every "remove this helper once nothing calls it" cleanup, and it removes a
declarator plus its separate write as readily as a declaration; beside it are `safeGetLiteral`,
`safeGetName`, `safeReplace` and `uncomputeStringKey`. `binding-def.js` (`resolveBindingValue`,
`resolveBindingFunction`) answers
the complementary question — given a binding, what does it actually *define*? — for the
three spellings a definition arrives in (a declaration, a `var X;` + `X = …` split, and a
name hoisted onto a parameter list), which a matcher reading `binding.path` alone sees only
the first of. `check-func.js`'s `checkPattern` does subsequence "fingerprint" matching.

**`logger.js` carries the split between the two things a pass reports, and the split is the
point.** `debugLog` is *progress* (switched by `setDebugLogging`; `log` and `error` print
unconditionally) — which function a pass resolved as the string-compression
helper, which name Pack unwrapped — and it is off unless `-v`/`--verbose` or
`DECODE_JS_DEBUG=1` (the env var is what lets a probe importing a plugin directly turn it on
without a code change). It is kept rather than deleted because a fail-closed pass leaves no
other record that it ran at all. **`console.warn` is deliberately *not* routed through it:**
abnormal states stay unconditional on stderr, because they report caught-exception failures
that no bail-point breadcrumb can observe, and at least one instrument tallies them as its
entire signal. Gating those by default would delete the only visibility into that failure
class — so a new log line has to be classified before it is written, not afterwards.

No `docs/` folder ships in the pinned submodule, so there are no upstream docs to
cross-reference here.

## Dispatch & Plugin Roster (`src/main.js`)

`main.js` parses argv via Node's `util.parseArgs` — `-t`/`--type` (default `common`),
`-i`/`--input` (default `input.js`), `-o`/`--output` (default `output.js`),
`-v`/`--verbose` (default off, enables `utility/logger.js`'s per-pass progress trace). An
unrecognized `type` now errors out (`process.exitCode = 1`) instead of silently falling
back to `common`; missing input files and write failures are also caught and reported
rather than throwing or failing silently. It then reads the input file, calls the one
matching plugin as `plugin(sourceCode)`, and writes the returned string
([Pipelines](#pipelines)). The two `jsconfuser-vm` types return a record instead of a string:
`main.js` writes its `output` to the output file and the whole record as JSON to `--result`
(default `<output>.result.json`), and `--no-post-stage` reaches the sequential type
([The VM decoder](#the-vm-decoder-srcvm)).

| `-t` type            | plugin | target obfuscator |
|----------------------|--------|-------------------|
| `common` *(default)* | [common](plugins/common.md) | high-frequency local obfuscation (no specific vendor) |
| `obfuscator`         | [obfuscator](plugins/obfuscator.md) | javascript-obfuscator / obfuscator.io — **frozen**, see below |
| `obfuscatorx`        | [obfuscatorx](plugins/obfuscatorx.md) | the same obfuscator, era-aware — the additive second entry, and where fixes for this target now go |
| `sojson`             | [sojson](plugins/sojson.md) | sojson (jsjiami), older |
| `sojsonv7`           | [sojsonv7](plugins/sojsonv7.md) | jsjiami.com.v7 |
| `jjencode`           | [jjencode](plugins/jjencode.md) | jjencode (utf-8.jp) |
| `fymodule`           | [fymodule](plugins/fymodule.md) | the script registered as `fyModule`, no encoder available — the fymodule frontend and the shared VM backend undo its outer flattening ([map](pipelines/fymodule.md)); not listed in README |
| `jsconfuser`         | [jsconfuser](plugins/jsconfuser.md) | [js-confuser](../js-confuser/js-confuser.md) — flat sequence of shape-based passes, not the sandbox-assisted technique below; built incrementally, see the plugin doc for per-visitor status |
| `jsconfuser-vm`       | [jsconfuser-vm](plugins/jsconfuser-vm.md) | [js-confuser-vm](../js-confuser-vm/js-confuser-vm.md) — the VM decoder: the program compiled into the VM is written back as JavaScript, or the input is returned with a diagnostic |
| `jsconfuser-vm-sequential` | [jsconfuser-vm-sequential](plugins/jsconfuser-vm-sequential.md) | a js-confuser-vm program under a js-confuser outer layer — `jsconfuser`, then `jsconfuser-vm`, then a post-stage of two shared visitors; either decline returns the original input |

[eval](plugins/eval.md) (`plugin/eval.js`) is not a dispatch target: it exports
`unpack`/`pack` used by `obfuscator`, `sojson`, and `sojsonv7` to peel an
`eval(function(){...}())` wrapper before decoding and re-wrap it afterward.

### `obfuscator` is frozen; `obfuscatorx` is where its target is worked on

**A decision, not a description of current activity** (user). The `obfuscator` entry is left
exactly as it stands: no bug fixes, no new coverage, no refactors. Every further change for the
javascript-obfuscator target lands in `obfuscatorx` instead. Three consequences that are easy to
get wrong in the other direction:

- **Its documented defects stay documented and stay open.** [plugins/obfuscator.md](plugins/obfuscator.md)
  records several — a hang under any non-`none` string-array encoding, an era-wide detector hole,
  an unguarded key un-computing — and each is now a **permanent description of that entry**, not a
  worklist. Do not "fix them while you are in there."
- **It needs no regression baseline, because nothing will regress it.** `test/obfuscator/` was
  opened to build one and has been removed; its single certified cell moved to `test/obfuscatorx/`,
  where it covers something that suite lacked ([tests.md](tests.md)).
- **The two entries are expected to disagree**, and that is the point of the split rather than a
  problem to reconcile. `obfuscator` stays available for anyone depending on its behaviour;
  `obfuscatorx` is free to refuse where the old one silently half-decodes.

## Pipelines

`main.js` has no shared pass order like an encoder's `order.ts`. Each plugin is its own
pipeline, hand-tuned to one obfuscator family, and its plugin doc carries its exact pass order,
fingerprints and era branches.

### Plugin pipelines

Ordinary plugins parse once, run ordered `traverse` passes and generate; some also drive the
`isolated-vm` isolate for global and string decoding
([sandbox-assisted partial evaluation](#sandbox-assisted-partial-evaluation-the-core-decode-technique)).
`plugin/obfuscator.js` is the fullest:

```mermaid
flowchart TD
    A["main.js: read argv (-t/-i/-o), read input file"] --> B["dispatch to plugin(sourceCode)"]

    subgraph Plugin["one plugin (e.g. obfuscator.js) — (code) => code"]
        B --> C["PluginEval.unpack(code)?\npeel eval(function(){}()) wrapper"]
        C --> D["parse(code, { errorRecovery: true })\n(@babel/parser)"]
        D --> E["normalize: deleteIllegalReturn,\nlintIfStatement, splitVarDeclaration,\nstrip node.extra"]
        E --> F["decodeObject / decodeGlobal:\nlocate string-array + wrapper fns"]
        F --> G["virtualGlobalEval(fnSource)\n(isolated-vm isolate)"]
        G --> H["walk referencePaths, eval each call,\nreplaceWith(t.stringLiteral(result))"]
        H --> I["purifyCode / decodeCodeBlock /\ncleanDeadCode: shared visitor passes"]
        I --> R["generator(ast, minified) and re-parse,\nthen purifyCode again"]
        R --> J["unlockEnv: strip self-defending /\ndebug-protection / console traps"]
        J --> K["generator(ast).code\n(@babel/generator)"]
        K --> L["PluginEval.pack(code)? re-wrap"]
    end

    L --> M["main.js writes output file"]
```

Lighter plugins collapse this: `common.js` is four `traverse` passes and a generate;
`jjencode.js` skips Babel entirely, extracting the payload string and `eval`-ing it.

**Decode cost is volume, not a loop — don't go looking for one.** Timed across a whole corpus of
real `high`-preset output, decode time tracked input size almost linearly with no throws and no
outlier; a sample once recorded as non-terminating clears in seconds. What looked like a hang was
input size plus a sequential runner. The two constructs that would otherwise be the suspects are
both bounded: `visitor/jsconfuser/control-flow-graph.js`'s `for (;;)` terminates on its `failed`
set, and `visitor/jsconfuser/variable-masking.js`'s `while (changed)` re-parses the function on
each invalidation — the latter is the first place to instrument if a real hang ever does appear.

### Pipeline maps

A target whose decoder is built from modules and transforms has a pipeline map,
`pipelines/<target>.md`: the decoder's architecture, how it maps to the encoder steps it reverses,
and the index of its docs: [`jsconfuser-vm`](pipelines/jsconfuser-vm.md) and
[`fymodule`](pipelines/fymodule.md). The VM backend they share has its own map,
[`vm-switch`](pipelines/vm-switch.md). The map's
terms and sections are the hub's
[Pipeline Map Layout](../doc-conventions.md#pipeline-map-layout). Which populations have been
shown to recover is evidence, kept in the suites ([tests.md](tests.md#suites)).

## The VM decoder (`src/vm/`)

The `jsconfuser-vm` target is not another pass in the `jsconfuser` pipeline, and not a rewrite of
the input tree. The encoder compiles a program to numeric code and ships it with an interpreter;
the decoder reads that code out of the source, never runs it, and writes the program again as
JavaScript. Its [pipeline map](pipelines/jsconfuser-vm.md) is the place to start: it owns the
architecture and indexes every module and transform doc.

```text
plugin/jsconfuser-vm-sequential.js   jsconfuser, then the entry below, then a post-stage
plugin/jsconfuser-vm.js              input normalization, then the standalone decode
vm/jsconfuser-vm/                    frontend: encoded source -> the model
plugin/fymodule.js                   the fymodule frontend's decode
vm/fymodule/                         frontend: its target's flattened loops -> region models
vm/switch/                           backend:  the model -> JavaScript
```

A second frontend, [fymodule](pipelines/fymodule.md), hands the same backend one region model per
flattened loop of its target's source and splices the statements back into its host; a refused
loop stays as written and the rest is decoded. The points below describe the jsconfuser-vm target;
the backend's are in its [map](pipelines/vm-switch.md).

- **Two layers, one model between them.** The frontend knows the encoder: it finds the payload
  and the interpreter, names each opcode by what its handler does, undoes the encoder's options
  one by one, and lowers the result onto a model of typed operations. Its shared code is four
  modules ([`source`](vm/jsconfuser-vm/source.md), [`handlers`](vm/jsconfuser-vm/handlers.md),
  [`wordcode`](vm/jsconfuser-vm/wordcode.md), [`observe`](vm/jsconfuser-vm/observe.md)); each
  recovery is a transform that uses them. The backend knows only that
  model ([VM switch boundary](vm/switch/vm-switch-boundary.md)): it solves each function's
  control, plans its statements and values, and emits the program. `switch/` imports nothing from
  `jsconfuser-vm/`.
- **All or nothing.** A stage that cannot recover its input refuses, and the refusal stops
  the decode: the entry returns the input unchanged with a diagnostic, never a partly decoded
  program ([F1](../decoding-method/rules.md#f1)). Every
  file refuses through one protocol, `vm/decline.js`.
- **Records, not strings.** Both entries return a frozen record (status, `output`, the decode's
  result or its diagnostic), which `main.js` writes beside the output file. The
  [`jsconfuser-vm` plugin](plugins/jsconfuser-vm.md) owns the single decode's record; the
  [sequential plugin](plugins/jsconfuser-vm-sequential.md) owns the three-step chain, in which
  only the outer `jsconfuser` step may execute input code.

The evidence for each module and transform is in its doc's Fixtures section, which names its suites
([VM tests](tests.md#where-a-claims-evidence-lives)).

## Reusable Visitor Passes (`src/visitor/`)

The passes plugins compose. Each has its own doc under `visitors/`; the table notes which
plugins import it (verified against source at this pin).

**A Babel transform reads only the code it is handed.** A transform is one visitor, or a suite of
visitors that together solve one kind of pattern. It takes nothing a former stage passes outside the
code (a model, a solver's facts, a record): work that needs such a fact belongs to the stage that
holds it, which does it before handing the code over. So the VM backend, which holds the control
solver's reaching definitions, folds its own register temporaries; a Babel transform after it
would have to re-derive them from text ([D5](../decoding-method/rules.md#d5)).

**Normalization / cleanup**

| pass | does | used by |
|------|------|---------|
| [delete-illegal-return](visitors/delete-illegal-return.md) | drop `return` at Program scope | obfuscator, sojsonv7 |
| [lint-if-statement](visitors/lint-if-statement.md) | wrap `if` branches in blocks | obfuscator |
| [delete-nested-blocks](visitors/delete-nested-blocks.md) | flatten redundant nested blocks | common |
| [delete-unreachable-code](visitors/delete-unreachable-code.md) | drop code after an unconditional return | common |
| [delete-unused-var](visitors/delete-unused-var.md) | prune unreferenced literal/empty declarators | sojson, obfuscator, sojsonv7 |
| [delete-extra](visitors/delete-extra.md) | strip `node.extra` (canonicalize literals) | jsconfuser, obfuscatorx |

**Literal folding**

| pass | does | used by |
|------|------|---------|
| [calculate-constant-exp](visitors/calculate-constant-exp.md) | fold binary/unary/logical-short-circuit literal expressions | common, sojson, obfuscator, sojsonv7, jsconfuser, jsconfuser-vm-sequential |
| [calculate-rstring](visitors/calculate-rstring.md) | fold `"…".split("").reverse().join("")` | common |
| [prune-if-branch](visitors/prune-if-branch.md) | fold `if`/`?:` on a constant test | obfuscator, sojson, sojsonv7, jsconfuser, jsconfuser-vm-sequential |

**Statement splitting**

| pass | does | used by |
|------|------|---------|
| [split-assignment](visitors/split-assignment.md) | hoist assignment out of an expression position | obfuscator |
| [split-sequence](visitors/split-sequence.md) | split `a, b, c` into statements | sojson, obfuscator, sojsonv7 |
| [split-variable-declaration](visitors/split-variable-declaration.md) | split `var a, b, c` | obfuscator |
| [split-variable-declarator](visitors/split-variable-declarator.md) | split `var a = (b, c)` | *(test-only — not wired in)* |
| [atomic/split-if-test-sequence](visitors/atomic/split-if-test-sequence.md) | split `if ((a, b))` — the position `split-sequence` does not cover | obfuscatorx |

**Operator-to-statement reversal** — putting control flow that was packed into an operator back
into a statement. Each gates on the node being the *whole* statement, so a value-position operator
is declined; the gate is the safety argument and each doc states its own.

| pass | does | used by |
|------|------|---------|
| [atomic/lint-logical-if](visitors/atomic/lint-logical-if.md) | `c && f();` → `if (c) f();` | obfuscatorx |
| [atomic/lint-conditional-if](visitors/atomic/lint-conditional-if.md) | `c ? a : b;` / `return c ? a : b;` → `if`/`else` | obfuscatorx |
| [atomic/convert-conditional-assign](visitors/atomic/convert-conditional-assign.md) | `r = c ? a : b` → `c ? r = a : r = b`, moving a conditional into statement position | obfuscatorx |

**Control-flow / object reversal**

| pass | does | used by |
|------|------|---------|
| [merge-object](visitors/merge-object.md) | fold Identifier-bound `obj.k = v` sequences back into a literal; safely refuse non-Identifier declarators | obfuscator, obfuscatorx |
| [parse-control-flow-storage](visitors/parse-control-flow-storage.md) | inline controlFlowStorage wrapper calls | obfuscator, sojson, sojsonv7 |
| [obfuscator/inline-control-flow-storage](visitors/obfuscator/inline-control-flow-storage.md) | the obfuscatorx-local fork, including numeric string-array indexes | obfuscatorx |
| [remove-control-flow-ob](visitors/remove-control-flow-ob.md) | unflatten `while(true){switch(order[i++])}` | sojson, sojsonv7, obfuscator |

### Reuse means importing unchanged — fork rather than modify

**A shared visitor's behaviour change reaches every plugin that imports it**, so the moment one
plugin needs a shared pass to behave differently, it gets **forked into that plugin's own folder**,
never modified in place. The fork is documented against the shared original, so a reader meeting
two similar passes can see which behaviours diverged and why.

**Extracting logic *out of* an existing plugin into a shared file is the same hazard wearing
different clothes** and is likewise avoided: it modifies a widely-depended-on plugin in order to
help a new one. Encoder-specific logic is rewritten in the new plugin, not lifted from the old.

The corollary is that a shared visitor cannot be judged by one encoder's corpus — see
[F6](../decoding-method/rules.md#f6) — so a fork decided on
field evidence is a legitimate outcome even when the corpus is green for both.

**There is exactly one fork in this package**:
[obfuscator/inline-control-flow-storage](visitors/obfuscator/inline-control-flow-storage.md), off
[parse-control-flow-storage](visitors/parse-control-flow-storage.md). What it owes is recorded here
rather than as a general rule, because no second fork is expected — repeat these only if one
appears:

- **A distinct basename, never the original's.** A shared basename makes the name stop identifying
  one thing: a filename search returns two implementations, a *relative* cross-reference resolves
  from either folder — so a link can name the wrong one with nothing able to detect it — and commit
  scopes cannot separate the two histories (Commit Scope Convention, below).
- **Its own copies of the original's fixtures.** A fork claims to accept everything the original
  accepts, and that claim is not pinned by fixtures the other implementation is run against.
- **The divergence enumerated on both sides.** A fork is almost never "the original plus one
  branch" — the reason for forking arrives with repairs and narrowings attached, and this one
  *declines more* than the original as the price of what it fixes. A comment claiming the two
  matchers are identical invites a merge back, re-widening every consumer the fork protected.
- **Defects the fork repairs stay on the original as descriptions, not a worklist** — the evidence
  that would license fixing them there is precisely what this section says you do not have.

## Working on this codebase

**Progress logging is gated, warnings are not.** Per-pass tracing — which function turned out
to be the string-compression helper, which name Pack unwrapped — runs through
`utility/logger.js` and is **off** unless `-v`/`--verbose` or `DECODE_JS_DEBUG=1`. It is kept
rather than deleted because a fail-closed pass leaves no other record that it ran at all. The
`console.warn` calls are deliberately *not* routed through that gate: they report
caught-exception failures that no bail-point breadcrumb can observe, and at least one instrument
tallies them as its entire signal, so silencing them by default would remove the only visibility
into that failure class.

**New per-transform visitor files are kebab-case, matching the transform's skill-doc slug**, one
file per transform. Reuse across plugins is the exception and is decided case by case.

**`npm run lint` only reports; CI runs it.** It is `eslint src` followed by
`scripts/check-folder-cycles.mjs`, and it changes no file. Beyond the recommended rules it
checks the module dependencies over all of `src` (no import cycle between modules or between
folders, no function handed to an imported module) and, on the VM decoder's files, the size and
complexity limits; decode-js's `CONTRIBUTING.md` states both and how to read a violation.
Formatting is separate (`npm run format`, Prettier's check, also in CI). **`npm run lint:fix`
rewrites files** (`eslint --fix src`): run it on purpose, never as a check, and confirm with
`git diff --stat` that it touched only what you meant.

**Cross-check new or touched code against prior Claude-co-authored fixes**
(`git log --all --grep='Co-Authored-By: Claude' -i`). The signal is the *fix pattern* those
commits establish, not a lint step — e.g. `insertPath.scope.crawl()` →
`.getProgramParent().crawl()`, and ESM default-import style for Babel 8
(`_traverse.default || _traverse`).

## Commit Scope Convention

Per the hub's [commit conventions](../git-workflow.md#commit-conventions), commits touching
this submodule use a scope more specific than the bare `decode-js` name whenever the
change is localized to one unit:

- One `src/plugin/*` file: `plugin/<plugin>` — e.g. `plugin/obfuscator`,
  `plugin/sojsonv7` (names match the `-t` roster above).
- One `src/visitor/*` file: `visitor/<basename>` — e.g. `visitor/split-assignment`, and
  `visitor/unflatten-switch-dispatch` for a file that lives in `src/visitor/obfuscator/`.
  **The scope is the file's basename, never its folder path**, even though the Reusable
  Visitor Passes tables above key subfolder entries as `obfuscator/<name>`: the table's
  prefix separates two *docs*, the scope separates two *commits*, and a basename does that
  alone. **So a forked pass must not reuse the basename it forked from**, or its commits are
  indistinguishable from the original's under `git log --grep`.
- One `src/vm/<part>/…/<name>.js` module or its matching focused test:
  `vm/<part>/<name>`, the module's basename without its folder inside the part — for
  example, `vm/jsconfuser-vm/read-wordcode` (`wordcode/read-wordcode.js`) or
  `vm/switch/try-region` (`emit/try-region.js`). The part distinguishes the
  encoder-specific frontend from the switch backend. A change spanning several modules
  within one part uses `vm/jsconfuser-vm` or `vm/switch`; a test change confined to that
  part follows the same scope. Use a behavior name for the subject, not a task identifier.
- Bare `decode-js` is reserved for genuinely package-wide changes: `main.js`/CLI,
  manually-edited tooling/dependency files (`package.json`, `README.md`, lint/CI
  config), or anything spanning plugins, visitors, the VM frontend, and the shared backend.
- `build`-type commits from automated dependency bumps (e.g. Dependabot) keep their
  own generated scope (`deps`, `deps-dev`) rather than being remapped to `decode-js`.
