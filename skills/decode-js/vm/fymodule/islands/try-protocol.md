# The bytecode try protocol

Part of the [`islands`](../islands.md) module: an island's `try … catch`, read from what its
interpreter does with it and lowered onto the model's `catch-setup`.

## 2. Algorithm

An island compiles a `try` into a protocol its interpreter's catch clause runs: the catch wraps
what it caught in a **completion record** (`{ type, value, target }`) of the throw type, gives up
(the island throws) when the **marker stack**'s top is the no-handler marker, keeps a record not of
the normal type on the **record stack**'s top, and resumes at the PC it pops from the
**handler-PC stack**, plus one. A try body leaves normally by throwing a record of the normal type.

1. **The catch's roles.** The catch clause's last statement and its uncaught test (the `if`
   before it) are evaluated ([`evaluate-handlers`](evaluate-handlers.md), `evaluateWithLocals`)
   with the clause's parameter a symbolic caught value. The last statement writes the caught value
   to the top of an owner stack (the record stack) when a test `caught.type != N` holds (`N`,
   folded with the owner's constants, the **normal** type), and sets the PC to what it pops from
   another owner stack (the handler-PC stack). The uncaught test makes a record of the caught
   value (its constructor's fields; its first argument, folded, the **throw** type) and reads an
   owner stack's top (the marker stack), compared with `==` to a name (folded, the **no-handler**
   marker). Without all of these the island has no protocol.
2. **Each try**, read from the instructions in PC order:
   - the **entry**: exactly a push onto the marker stack of a constant other than the no-handler
     marker and a push onto the record stack;
   - the next instruction: exactly a push of the PC onto the handler-PC stack and a jump; the
     **body** starts after the jump's target, the **handler** two after the entry;
   - the first later instruction of that form is the **catch entry**; the **catch body** starts
     after its jump's target, the **protocol finally** is the next instruction (it must start by
     popping the marker and record stacks), and the **join** follows it.
   A try entry without those refuses the island (`island-try`).
3. **Lowering** ([`lower`](lower.md)). The entry is a `catch-setup` whose target case jumps to the
   catch body, the caught value in a register of the try's own, then a jump to the body. The
   handler push, the handler, the catch entry and the finally are the protocol's alone: never
   lowered. The catch body and the join are lowered into the entry's function from flows started
   in the entry's state ([`read-flow`](read-flow.md), `flowFrom`); every PC is marked as the
   try's body, catch body or join (one PC in two regions refuses).
4. **Normal completion.** A thrown record of the normal type (the protocol's fields) leaves the
   try: from the body, a `handler-pop` then a jump to the join; from the catch body, a jump to the
   join. Thrown anywhere else in reachable code it refuses (`island-try`).
5. **The caught value.** In a catch body, a read of the record stack's top is the caught record;
   its `value` is the try's register, its `type` the throw type; marking it handled (writing its
   `type`) is the protocol's and writes nothing.

The lowering keeps the source's behaviour for an exception the body throws (the catch body runs
with the value) and for a normal completion (the join runs); a break record (type `1`) is never
built in a try the reader accepts: every record a lowered try throws is of the normal type.

Worked example, the sample's second try island, as the backend writes it:

```js
try {
  delete v[26][v[27]];
} catch (__recovered_error) {
  __recovered_r_2_123 = __recovered_error;
  __recovered_r_2_5 = v[26];
  __recovered_r_2_6 = v[27];
  __recovered_r_2_5[__recovered_r_2_6] = null;
}
```

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `readTryProtocol(read, context)` | `{ roles, tries }` (`roles` `{ markers, none, records, normal, throws, handlers, fields }` or null; `tries` each `{ entry, body, handler, catchEntry, catchBody, finallyPc, join }`); or `{ refusal, detail }`. `read` a `readIsland` result, `context` its evaluation context. | `lower.js` |

Components: `catchRoles`, `noneMarker` (step 1), `handlerPush`, `jumpOf`, `readTries` (step 2) in
`islands/try-protocol.js`; `protocolOf` and `lowerTryEntry` (step 3) in `islands/lower.js`;
`TryLowering` (`completion`, step 4; `caughtRead`, step 5; `throwRecord`, a record thrown in code
no path reaches) in `islands/lower-try.js`.

### Refusals

| Code | When |
|---|---|
| `island-try` | a try entry without its handler push, catch entry or protocol finally; a PC in two regions; a record thrown outside a try's body or catch body in reachable code, or not of the normal type |

## 5. Known Gaps

- `finally` blocks and breaks out of a try (break records, type `1`) are not lowered: no island of
  the sample has one, and a try whose protocol would need them is not accepted.
- The no-handler marker is read off the uncaught test's source (the name compared with `==`); its
  value is folded.

## 6. Source

[islands/try-protocol.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/try-protocol.js),
[islands/lower-try.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lower-try.js),
[islands/lower.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/lower.js).

## 7. Fixtures

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A try whose body throws, and one whose body completes (the template's `withTry`) | The catch body runs with the value, or not; a `try` statement written | `lower-island.test.js`: "a bytecode try that throws runs its catch body; one that completes does not" |
| The real target | Its tries read and lowered | |
