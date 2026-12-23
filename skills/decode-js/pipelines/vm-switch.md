# vm-switch pipeline map

The architecture of the VM decoder's shared backend, `vm-switch`, laid out as the hub's
[Pipeline Map Layout](../../doc-conventions.md#pipeline-map-layout) requires for a layer several
targets share. Each VM target's map ends where its frontend hands over the model and links this
map for the rest: [jsconfuser-vm](jsconfuser-vm.md#model-boundary) and [fymodule](fymodule.md). This map
owns what holds across the backend's docs: its layers, code layout, the order its two drivers run,
the records that cross its docs and the refusal protocol every VM layer uses. The backend undoes no
encoder step, so it has no encoder-step or reversibility section.

## Target

The backend takes a [VM switch model](../vm/switch/vm-switch-boundary.md), schema
`decode-js-vm-switch.v2`, and writes the program it describes as JavaScript: statements and
expressions over the model's registers, with nothing of a dispatcher left. It needs no encoder
knowledge ([ownership test](../vm/switch/vm-switch-boundary.md#ownership-test)), never executes
its input or its output, and never changes a model object.

It has no entry of its own. Two drivers serve the frontends:

| Driver | Takes | Writes | Called by |
|---|---|---|---|
| `emitVmSwitchProgram(model, { dispatch })` | a whole program: the root function and every function a closure creates | one program, the root wrapped in an IIFE, as text and as a tree | the jsconfuser-vm [`standalone-decode`](../vm/jsconfuser-vm/standalone-decode.md), the fymodule [`decode-islands`](../vm/fymodule/decode-islands.md), `scripts/render-vm-switch.mjs`, the backend's unit tests |
| `emitVmSwitchRegion(model, { label })` | a region model: one function whose code is statements of a host, with one exit (`leave`) | statements to put in the host where the region's source stood | the fymodule [`frontend-driver`](../vm/fymodule/frontend-driver.md), `region.test.js` |

A driver either returns its whole result or throws a `vm-switch` refusal; a function it cannot
write structured is never written as dispatch instead. What the caller does with a refusal is the
caller's ([Refusals](#refusals)).

## Layers

```mermaid
flowchart TD
    JF["jsconfuser-vm frontend and lowering"] --> M
    AF["fymodule frontend: one region model per flattened loop, one program model per bytecode island"] --> M
    M["the VM switch model (vm-switch-boundary)"] --> B
    subgraph B["vm-switch backend"]
        direction TB
        SC["solve-control"] --> PS["plan-statements"] --> PV["plan-values"] --> ES["emit-source"]
    end
    B --> P["program driver: a program text"]
    B --> R["region driver: host statements"]
    P --> JA["after vm-switch: jsconfuser-vm's residue gate and post-stage"]
    P --> AI["after vm-switch: the fymodule frontend writes each island's program in place of its owner"]
    R --> AA["after vm-switch: the fymodule frontend splices them into the host"]
```

A VM decode runs in the three stages the
[ownership test](../vm/switch/vm-switch-boundary.md#ownership-test) defines. The backend is the
middle one: it reads only the model and imports nothing of any frontend. The model's operations are
canonical, so the same stages serve a model lowered from numeric code (jsconfuser-vm) and one
lowered from a flattened JavaScript loop or a bytecode island (fymodule). Either kind of model may
carry [host code](../vm/switch/vm-switch-boundary.md#host-code). A region model differs from a
program only where the [boundary doc](../vm/switch/vm-switch-boundary.md#region-models) says: its
root is written as host statements, and its `leave` is that block's exit.

## Code layout

Paths are relative to `src/vm/switch/`.

### Modules

| Module | Reads and provides | Sub-docs | Files | Called through |
|---|---|---|---|---|
| [`model`](../vm/switch/vm-switch-boundary.md) (`model/`) | The switch model: its schema and refusal, the operation helpers (reads, writes, constants as nodes), and the control solve every backend transform reads | [`vm-switch-boundary`](../vm/switch/vm-switch-boundary.md) (the head doc) | `model.js`, `operations.js` | `VM_SWITCH_SCHEMA`, the `vm-switch` refusal |
| | | [`vm-switch-control`](../vm/switch/vm-switch-control.md) (stage `solve-control`) | `control.js` | `solveControl` |

The refusal protocol `src/vm/decline.js` (`declines`, [Refusals](#refusals)) belongs to no module
and is used by every VM layer.

### Transforms

| Pipeline stage | Transform | Files | Modules used | Called through |
|---|---|---|---|---|
| `plan-statements` | [`vm-switch-statements`](../vm/switch/vm-switch-statements.md) | `statements/plan-statements.js`, `statement-regions.js`, `loop-ends.js`, `try-ends.js`, `switches.js`, `conditionals.js`, `graph.js` | `model` | `planStatements` |
| `plan-values` | [`vm-switch-values`](../vm/switch/vm-switch-values.md) | `values/value-planning.js`, `case-flow.js`, `object-literals.js`, `copy-simplification.js`, `single-use-folding.js`, `conditional-values.js` | `model` | `effectiveStructuredInstructions` |
| `emit-source` | [`vm-switch-emit`](../vm/switch/vm-switch-emit.md) | `emit/structured-emitter.js`, `emit-state.js`, `run-walk.js`, `tail-transfers.js`, `render.js`, `variables.js`, `conditional-region.js`, `switch-region.js`, `loop-region.js`, `try-region.js`; `scripts/render-vm-switch.mjs` | `model` | `emitStructuredFunction` |

### Drivers

| Driver | File | Doc of its code |
|---|---|---|
| `emitVmSwitchProgram`, `emitVmSwitchRegion` | `to-source.js` | [`vm-switch-emit`](../vm/switch/vm-switch-emit.md) |

This map owns the drivers' order ([program driver](#program-driver-order),
[region driver](#region-driver-order)); `vm-switch-emit` owns what their own code decides (the
program shell, `for` clauses, the region's labeled block, the fresh parse).

### Imports

Every arrow points at what is imported. `model/` imports nothing else of the backend; no backend
file imports a frontend file, and a frontend imports from the backend only a driver and the schema
name. The lint rules over all of `src` (no import cycle between files or folders, no function
handed to a file one imports) are decode-js's `CONTRIBUTING.md`, Dependencies, checked by
`npm run lint` and `scripts/check-folder-cycles.mjs`.

```mermaid
flowchart TD
    TS["to-source.js (drivers)"] --> EM["emit/"]
    TS --> ST["statements/"]
    TS --> MD["model/"]
    EM --> VL["values/"]
    EM --> MD
    ST --> MD
    VL --> MD
    MD --> DCL["decline.js"]
```

## Program driver order

`emitVmSwitchProgram` works at two levels: the program, and each function inside it
(explanatory pseudocode, the names are the code's):

```text
emitVmSwitchProgram(model)
  reachableFunctions(model)                  solve-control, for the whole program first:
    solveControl(function, cases)              the root, then each function a reachable closure
                                               creates; a function nothing reaches is not solved
  render(root, captures = [])                one function; recursive
    planStatements(function, cases, solved)    plan-statements                  -> regions
    render(child) per reachable closure site   the children, each completely    -> closures
    emitStructuredFunction(frame, cases, function, regions, solved)
      effectiveStructuredInstructions(...)     plan-values                      -> effective
      EmitState, StructuredFunctionEmitter     emit-source: the for-in heads are planned and the
                                               conditional values written before the walk
      emit(startPc)                            the walk; every reachable case written once, each
                                               register one variable per web (frame.variables)
      functionHead(...)                        the variables the walk named, and the arguments
  program shell                              an IIFE: the enumeration helper if a setup needs it,
                                             the root function, the root call
  generate(tree)                             the program text, printed once
  parseEmittedJavaScript(output)             a fresh parse as a check
  return { output, tree, … }                 the text, and the tree that was printed
```

Solid arrows are calls in order; dashed arrows are the records a stage reads from an earlier one.

```mermaid
flowchart TD
    M["switch model: vm-switch-boundary"] --> VSC
    subgraph SLV["solve-control (every reached function, before any is rendered)"]
        VSC["vm-switch-control"]
    end
    VSC --> VSS
    subgraph FN["one function, from the root"]
        subgraph PLN["plan-statements"]
            VSS["vm-switch-statements"]
        end
        CH["its closures: each child function, rendered completely"]
        subgraph PLV["plan-values"]
            VSV["vm-switch-values"]
        end
        subgraph EM["emit-source"]
            VSE["vm-switch-emit: frame and walk"]
        end
        VSS --> CH --> VSV --> VSE
        VSS -. "regions" .-> VSV
        VSS -. "regions" .-> VSE
        CH -. "closure nodes" .-> VSE
    end
    VSC -. "solved control" .-> VSV
    VSC -. "solved control" .-> VSE
    VSE --> ASM["emit-source, program: shell, print, fresh parse"]
    M -. "dispatch: true" .-> D["review rendering: every function as dispatch"]
    D -.-> ASM
```

| Pipeline stage | Function | Called by | Runs | What it does | When it cannot |
|---|---|---|---|---|---|
| `solve-control` | `solveControl` | the driver (`reachableFunctions`) | once per function reached from the root through a reachable closure, all before rendering | Decides from the typed cases which cases run, the handler stack each runs under, the edges, the indirect targets and the reaching definitions. | refuses; the decode fails |
| `plan-statements` | `planStatements` | the driver (`render`) | first step of a function's rendering | Finds where each statement opens and closes: loops, switches, conditionals, tries and labeled blocks, as region rows. | publishes what it found; the walk refuses what it cannot write |
| `plan-values` | `effectiveStructuredInstructions` | `emitStructuredFunction`, in `emit/` | after the function's closures are rendered, before its walk | Decides which values become expressions: literal reads, dead definitions, object literals, register copies, single-use folds, conditional values. | keeps the value as a register |
| `emit-source`, function | `emitStructuredFunction` | the driver (`render`) | last step of a function's rendering | Plans the for-in heads, writes the conditional values, sets up the frame, then walks the regions and writes each reachable case once, as Babel nodes. | refuses; the decode fails |
| `emit-source`, program | the rest of `emitVmSwitchProgram` | the driver | once, after the root is rendered | Wraps the root in the program shell, prints the tree and parses the printout as a check. | refuses `emitted-parse-failed` |

What the chart does not show:

1. **Reachable functions only.** A function only unreachable code creates is neither solved nor
   written.
2. **Children between the two plans.** A function is written where a closure creates it, so its
   renderer needs each closure site's function as a finished node. The driver renders them after
   the statements are planned and hands them over in the frame
   ([frames](../vm/switch/vm-switch-emit.md#frames-captures-and-setup-liveness)); value planning
   and the walk run only then.
3. **Values, then the frame.** The frame is set up from the reachable effective instructions, so a
   register only removed cases or folded producers wrote is not declared.
4. **Value planning is not a driver call.** `to-source.js` imports `model/`, `statements/` and
   `emit/`; `values/` is imported by `emit/` alone, and its result goes to the emitter directly.
5. **Assembly.** Every renderer builds `@babel/types` nodes, never text. The tree is printed once
   by `@babel/generator`, which parenthesizes a folded operand only where evaluation needs it. The
   fresh parse checks what the builders do not (early errors such as a transfer to a label no
   statement holds) and is discarded.
6. **The review rendering.** With `{ dispatch: true }` the driver solves and plans nothing: every
   function, reachable or not, is written as a PC dispatch loop over all its cases. Only
   `scripts/render-vm-switch.mjs` asks for it; it is never a decode result.
7. **No for clauses.** Each loop leaves the driver as the walk wrote it, a `while` with its
   counter's write before it. `writeForClauses`, exported beside the drivers, writes
   `init; while (test) { …; update }` as a `for`; each decoder calls it on its own output once no
   stage of its own reads the loops ([`vm-switch-emit`](../vm/switch/vm-switch-emit.md), For
   clauses).

## Region driver order

`emitVmSwitchRegion` runs the same stages on a region model's one function, then hands its
statements back instead of a program (explanatory pseudocode):

```text
emitVmSwitchRegion(model, { label })
  one function, or refuse invalid-region
  reachableFunctions(model)                  solve-control
  render(root, captures = [])                as above; the frame carries the region's label:
    planStatements, plan-values, the walk      a `leave` is written `break label`
                                               and dropped where it ends the root
    functionNode(...)                          the root as `label: { let registers; ...body }`
  the enumeration helper needed: refuse invalid-region (a region has no program shell to hold it)
  neededLabel(labeled block)                 drop the label, when no `break label` remains; then
                                             the block, when it declares nothing lexical
  parseEmittedJavaScript                     a fresh parse of the statements inside a function
                                             of their own, so a `return` is the host's
  return { statements, regions, simplification: { copies, deadDefinitions } }
```

```mermaid
flowchart TD
    M["region model (one function)"] --> SC["solve-control"] --> PS["plan-statements"] --> PV["plan-values"] --> ES["emit-source: walk, leave as break label"]
    ES --> LB["labeled block, registers declared with let"]
    LB --> UW["drop an unneeded label, block"]
    UW --> FP["fresh parse inside a function"]
    FP --> H["host statements"]
```

| Pipeline stage | Function | Runs | What it does | When it cannot |
|---|---|---|---|---|
| `solve-control` … `emit-source`, function | as in the program driver | once, on the root | The same stages; `renderLeave` writes the exit, and only a case whose one edge leaves the function may be a `leave`. | refuses; the caller keeps its source |
| `emit-source`, region | the rest of `emitVmSwitchRegion` | once | The labeled block, its unwrapping, the fresh parse. | refuses `invalid-region` or `emitted-parse-failed` |

The registers stay inside the region: they are declared with `let` at the block's head, so a
block that keeps a register keeps its braces. The region's `return` and `throw` are the host's own.

## Records

| Record | Producer | Consumers |
|---|---|---|
| VM switch model (`decode-js-vm-switch.v2`), program | jsconfuser-vm [`lower-switch-model`](../vm/jsconfuser-vm/lower-switch-model.md); fymodule [`lower`](../vm/fymodule/islands/lower.md), with host code | the program driver |
| VM switch model, region | fymodule [`lower-region-model`](../vm/fymodule/lower-region-model.md), then rewritten in place by [`fold-loop-flags`](../vm/fymodule/fold-loop-flags.md) | the region driver |
| solved control | `vm-switch-control` | `vm-switch-statements`, `vm-switch-values`, `vm-switch-emit` |
| statement regions | `vm-switch-statements` | `vm-switch-values`, `vm-switch-emit`; published in both drivers' results |
| effective instructions | `vm-switch-values` | `vm-switch-emit`; its proofs are published as the result's `simplification` |
| program result `{ output, tree, root, variables, statements, simplification }` | the program driver ([the result](../vm/switch/vm-switch-emit.md#the-result)) | [`standalone-decode`](../vm/jsconfuser-vm/standalone-decode.md), the fymodule [`decode-islands`](../vm/fymodule/decode-islands.md) (`tree`), the review script, tests |
| region result `{ statements, regions, simplification }` | the region driver | the fymodule [`frontend-driver`](../vm/fymodule/frontend-driver.md), tests |

## Refusals

All code of every VM layer, frontends and backend, refuses through `src/vm/decline.js`.

```text
declines(owner)  ->  decline(code, message)   throw a refusal tagged with this owner
                     requireValue(value, …)   decline unless the value is there
                     accepted(result)         a run's record   { ok: true,  result, diagnostic: null }
                     refused(error, …)        a run's record   { ok: false, result: null, diagnostic }
                     unwrap(record)           read another owner's record; its refusal becomes
                                              this owner's, code and message kept
```

- **A refusal is thrown, a record is returned.** Inside a module or transform a refusal is an
  exception tagged with its owner. A boundary function turns the run into a record: its own
  owners' refusals become the diagnostic; anything else becomes the boundary's fallback code if it
  has one, and otherwise passes to the caller. Records cross between them as data.
- **The backend's owner is `vm-switch`.** Each code is owned by the doc of the code that throws it
  (the Refusals of [`vm-switch-control`](../vm/switch/vm-switch-control.md),
  [`vm-switch-statements`](../vm/switch/vm-switch-statements.md#refusals) and
  [`vm-switch-emit`](../vm/switch/vm-switch-emit.md#refusals)). The drivers throw it unchanged
  and leave no partial output.
- **What a refusal does is the caller's.** The jsconfuser-vm standalone decode publishes the code
  as thrown and returns the input ([refusals](jsconfuser-vm.md#refusals)); the fymodule frontend
  driver records it against the one loop and keeps that loop's source ([refusals](fymodule.md#refusals)).

## Doc index

| Doc | Owns |
|---|---|
| [`vm-switch-boundary`](../vm/switch/vm-switch-boundary.md) | the model module's head: schema, storage, typed operations, region models, the ownership test |
| [`vm-switch-control`](../vm/switch/vm-switch-control.md) | the control solve every backend transform reads: reachability, handler stacks, edges, indirect targets, reaching definitions |
| [`vm-switch-statements`](../vm/switch/vm-switch-statements.md) | where each statement opens and closes: loops, switches, conditionals, tries, labeled blocks |
| [`vm-switch-values`](../vm/switch/vm-switch-values.md) | which values become expressions, and the proof each simplification carries |
| [`vm-switch-emit`](../vm/switch/vm-switch-emit.md) | the walk, the region renderers, native forms, the drivers' own code (program shell, region block), the review rendering |
| [tests.md](../tests.md) | the backend's unit tests and the cells that reach it |
