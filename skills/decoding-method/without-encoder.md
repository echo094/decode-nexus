# Decoding Without an Encoder

Rules for decoding a target with no encoder available: it is known only through real-world
samples, with no encoder source to read and no way to encode new input. The general rules in
[rules.md](rules.md) apply throughout.

**Each rule opens with one bold line: the rule itself, stating the scenario it applies to clearly
enough to stand alone.** The paragraphs beneath it explain how to apply it. The real bug or wrong
plan behind each rule is in [incidents.md](incidents.md) under the same label.

## The rules

| Label | Rule |
|---|---|
| [P8](#p8) | When you decode a target known only by samples, work in a peel–decode–troubleshoot loop: peel the current version to find its most significant transform, decode it, and trace each issue to the transform that causes it: when that is another transform, undo it first; when it is the transform being decoded, fix it in this round. The decoded version is the next round's input, and the order the troubleshooting proves is the target's pipeline, followed latest transform first. |
| [F10](#f10) | When a value lives where no source variable can (the source's variables are proved to live elsewhere), it is the encoder's: write the source expression in the language's order, and drop the encoder's effects that reach only its own values. |

## P — Plan the order

### P8

**When you decode a target known only by samples, work in a peel–decode–troubleshoot loop: peel
the current version to find its most significant transform, decode it, and trace each issue to
the transform that causes it: when that is another transform, undo it first; when it is the
transform being decoded, fix it in this round. The decoded version is the next round's input,
and the order the troubleshooting proves is the target's pipeline, followed latest transform
first.**

Nothing can be found in full before decoding. A sample is every transform combined, and what lies
under a transform shows only once that transform is undone, so a plan that settles every
mechanism first is settled on a guess. Each round:

1. **Peel.** Read the current version (the sample, then each round's output) and pick the
   transform that most shapes it. A census of that transform's instances bounds what its matcher
   accepts; it does not settle what comes after.
2. **Decode** that transform alone, to a measure named before the round starts
   ([P1](rules.md#p1)).
3. **Troubleshoot.** Trace each issue to the transform that causes it before fixing anything.
   - **Another transform:** one the current decode cannot see through, such as code that writes
     the current transform's state where no case shows it. The current decode refuses what it
     cannot prove ([F1](rules.md#f1)), and that transform becomes the next round's peel; the
     refused instances return once it is undone. Fixing them in the current decode would mean
     guessing what the other transform does. Undoing it may move the current transform's
     footprint instead of removing it (its writes now inside the other's decoded code): read
     where it went before refusing again.
   - **The transform being decoded:** a defect of this round's decode, fixed in this round where
     its decision is made ([F5](rules.md#f5)).

**The proved order is the target's pipeline.** Each "undo first" a round proves places one
transform after another. Record each such edge in the target's pipeline map with the evidence that
proved it. Later rounds follow the edges by [P3](rules.md#p3). Transforms that no edge relates
stay unordered; the next peel among them is the one that most shapes the current version.

The round's decoded output is the next round's sample. The loop stops where its owner stops it,
not where a plan drawn before decoding said it would.

## F — Fix

### F10

**When a value lives where no source variable can (the source's variables are proved to live
elsewhere), it is the encoder's: write the source expression in the language's order, and drop the
encoder's effects that reach only its own values.**

With no encoder, no reproducer can show where it changed a program's behaviour
([F8](with-encoder.md#f8)'s proof), so what the decode writes is reconstructed from facts of the
sample. Ask what source the shape was compiled from.

- **The proof is where the source's variables live.** When every source variable is proved to live
  in storage of its own (fymodule: the host arrays `v[]` and `l[]`, which the bytecode reaches only
  as host code), a compiler's registers can hold no source variable: each holds one step of one
  source expression. A shape of the encoder alone, such as a temporary's name, proves nothing
  ([D5](rules.md#d5)).
- **The encoder is taken to keep the source's behaviour.** Where its order for its own temporaries
  differs from the language's (a call evaluated before the object its result is stored into), the
  two agree on the program, so the source form is the one written: `r = f(); o[k] = r` is
  `o[k] = f()`, read in the language's order.
- **Its add-ons may add effects; drop only those that reach its own values:** a register nothing
  reads, a push onto a fresh array only a register holds (the array literal), a construction
  through a bound function (the `new`). An effect that reaches anything the source can see (its
  variables, a global, a built-in it captured) stays, under [F9](rules.md#f9).
