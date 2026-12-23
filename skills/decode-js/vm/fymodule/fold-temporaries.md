# Fold the temporaries into their uses

Pipeline stage: `fold-temporaries` ([map](../../pipelines/fymodule.md#frontend-order)), after vm-switch,
run three times: on the island programs right after [`decode-islands`](decode-islands.md); on the
host functions after the slot program ([`lower-slot-program`](lower-slot-program.md)) and the webs split, before
[`recover-builtin-captures`](recover-builtin-captures.md); and on the host again, last, after
[`decode-inline-strings`](decode-inline-strings.md).

## 1. Target

A **temporary** holds one step of one expression. It is written once and read by its **use**: the
first unit after the write that mentions it, a statement of the write's list or an item of its
sequence. The units between, if any, neither read nor write it. This stage writes that
step into its use, so the program reads as its source expressions. Two producers make temporaries,
and they differ in what proves that a fold keeps behaviour:

- **Registers.** The backend writes each island register as a `let` of its program function. It
  keeps a value in that temporary wherever writing the value into its use could change what the
  program does. The registers belong to the island compiler, never to the source: the source's
  variables live in the host's `v[]` and `l[]`, which the programs reach as host code. A register
  holds one step of one source expression, which the compiler evaluated in its own order. Its
  add-ons keep the source's behaviour, so its order and JavaScript's agree on the program, and a
  register folds into its use in JavaScript's order: `r = l[4](3, v[4], v[5]); v[6][171] = r`
  was `v[6][171] = l[4](3, v[4], v[5])`.
- **Host temporaries.** The fymodule program's own allocator split expressions three-address
  style into the slots and the named locals of one pool. Once
  [`lower-slot-program`](lower-slot-program.md) has written the slots as variables, and
  [`split-temporary-webs`](split-temporary-webs.md) has given each web a variable of its own, such
  a step is a variable written once and read once: `ul_6 = __recovered_r_39_62_3 >> 24; dl_7 = 255 & ul_6;`
  was `dl_7 = 255 & __recovered_r_39_62_3 >> 24`. No compiler vouches for this order. The use may evaluate code
  before its read of the temporary, and the fold moves the value past that code, so a host
  temporary folds only where the value and that code have the same effect in either order.

A **copy** is a host variable written once with another name of its function and read after that
on every path: `__recovered_r_60_18 = zn; … __recovered_r_60_16_30 = __recovered_r_60_18; if (1 === __recovered_r_60_16_30) …`,
or `__recovered_r_6_4 = Pe` at the head of
a function. The allocator laid each parameter and value out in a slot and copied it into the
slot a step reads, so one value runs through several names. Where the source's value cannot
change while the copy is read, every read of the copy is written as the source:
`if (1 === zn) …`. The copy's write is then unread, and
[`remove-unread-writes`](remove-unread-writes.md) removes it.

The host runs also join each `+` of two string literals into one literal. The program split some
strings into literals joined through temporaries, which the slot program's backend folds into the
join (`p_45 = "unb" + "="`), and the string stages write their strings into host temporaries: a
decode loop's result, a recipe's fragments joined by `+` (`__recovered_r_1_69_33 = "g";
__recovered_r_1_44_30 = __recovered_r_1_69_33 + "ro";`), a copy. The second host run, last, folds
those temporaries into their uses and joins the literals:
`__recovered_r_42_45_12 = "plugins"; xe = __recovered_r_42_48_11[__recovered_r_42_45_12][__recovered_r_0_27]`
becomes `xe = lr[__recovered_r_0_19]["plugins"][__recovered_r_0_27]`, and `C_13 = "web" + "gl"`,
read by the next statement alone, becomes `"webgl"` there: `__recovered_r_0_56[__recovered_r_0_46]("webgl")`.

The registers' add-ons reach only the compiler's own values, and are removed with them. Nothing
runs: the stage reads the tree, its scope and, for the registers, the prelude the island decode
read.

## 2. Algorithm

The register run works on the program call nodes the island decode placed. Each comes with the
outer function whose prelude it read and that prelude's helpers
([`read-prelude`](islands/read-prelude.md)), and the run covers every function of each program.
Each host run works on every function of the tree, with the same rules both times. In each
function a temporary is:

| Kind | A binding of the function that is | Not |
|---|---|---|
| register | a `let` declared in the function and used nowhere else: the backend declares only registers so, and the target declares no `let` of its own | |
| host | a variable of the function, declared in it, read and written only by the function itself, not in a nested one: `isFunctionVariable` ([`slot-arrays`](slot-arrays.md#3-implementation)): a `var`, or a `let` the slot program's backend wrote, a slot's or a temporary's (`fymoduleRegister`, [`lower-slot-program`](lower-slot-program.md#writing-it-in-place)), declared at the body's top before any code runs and so holding a value as a `var` does. The backend's value planning rates every host expression as throwing and reading state, so it keeps the operand copies the translator makes around one (`t1 = g; t2 = x; t1(t2)`); this run's order proof reads the host code as written (a parameter read is local and throws nothing) and folds them | another `let`;  a parameter (it holds the caller's value); any binding of a function holding a `with` or a direct `eval` call, at any depth, which can read or write its names by a string |

1. **A pair.** A write `r = X` and its **use**, the first unit after it that mentions `r` (reads or
   writes it). The write's place says which units follow it:
   - A write that is a whole expression statement of a statement list is followed by the
     statements after it.
   - A write that is an item of the sequence a statement of a list evaluates whole, in order,
     once it is reached (an expression statement's, a `return`'s or a `throw`'s argument:
     `r = X, y = r * 2;`, `return i = 32, e[a[i]](u);`, synthetic) is followed by the items after it. The
     last item of an expression statement's sequence is followed by the statements after that
     statement; that of a `return`'s or a `throw`'s is the statement's value, and no statement
     after it runs, so a write there pairs with nothing.
   - A write that is an item of a **loop's test** sequence (`while (c = i, n = a.length, t = c < n,
     t)`) is followed by the items after it. The test is evaluated whole, in order, at each test;
     its last item is the test's value, so a write there pairs with nothing.
   - A write that is an item of an **arm's** sequence, a logical's right side or a conditional's
     consequent or alternate, in such a statement (`c && (r = X, y = r * 2);`,
     `return c && (w = X, [w]);`), is followed by the arm's items after it. Once the arm runs, its
     items run in order, each but the last for its effect alone. The last item's value is the
     arm's, so a write there pairs with nothing.

   The units between the write and its use, the **between** units, must each be an expression
   statement where the units are statements; any item qualifies where they are items. Each is
   evaluated whole, in order, once reached. Another statement between (an `if`, a loop, a
   declaration) ends the pair: it may leave the list or declare a name. X moves past the between
   units, so it must commute with them (step 3). `t = 49; f = 0; y = a[t]` (synthetic) pairs the
   write with the third statement, `f = 0` between.

   The use's **head** is the part it always evaluates first:
   - for an item, the whole item;
   - for an expression statement, its expression;
   - for a `return` or `throw`, its argument;
   - for an `if`, its test, and for a `switch`, its discriminant;
   - for a `var` declaration, the declaration itself: its declarators' values, in order.

   The use's **own reads** of `r` are, for a use that is a statement, the reads whose nearest
   statement is that statement; for an item, the reads inside it, or the item itself where it is
   the read (`t = X, t`). There is one own read. A register is the
   exception: where its X reads a host slot (a member, with a literal key, of a name bound outside
   the program function), there may be any number, because the source read the slot at each
   place.
2. **No other read of this write.** Every read of `r` inside the use counts, not only its own
   reads.
   - **Writes that read first.** An update (`r++`) and a compound assignment (`r += 1`) read `r`
     before they write it, and no expression can take that read's place. One inside the use blocks
     the fold; one after it is a later read, never the plain write the next rule asks for.
   - **Nested reads.** A read inside a statement nested in a use that is a statement (an `if`'s
     body, a nested block) blocks the fold unless that read sees a later write. That holds where a whole
     write statement of `r` (`r = …;`) stands before the read in the read's own statement list, or
     before the statement holding the read in an enclosing list inside the use. An earlier
     statement of a list runs before the next one, so such a read sees that write or a later one.
     A nested read inside a use that is an item always blocks the fold.
   - **The next use after the use.** In the function's current tree order, the next use of `r`
     after the use must be a write that always runs once its statement is reached: a statement of
     the write's own list whose whole expression is the write, or an item of such a statement's
     own sequence. A write in an arm (`c && (r = 2)`, an `if`'s body) may not run, and the
     earlier value would reach past it to a later read. Nor may control pass that write: with a
     `break` in a statement of the list before it, or in a `try`'s block (or a `catch` with a
     `finally`), where a throw leaves the list, code past the list may still read the earlier
     value (`z: { t = p; f(t); if (c) break z; t = 2; } g(t);`). The condition holds when there is no next
     use, and when the use's own reads are all of `r`'s reads in the function: then no later read
     exists to see the earlier value, whatever writes follow (`t = 1; y = a[t]; (t = o)[1] = 0`,
     the later write one no read sees).
   - **Loops.** Where the write stands in a loop of the function, the use's reads must be `r`'s
     only ones, since a back edge could carry the write to an earlier read.

   A write takes effect after its operands are evaluated, so it is placed at the end of its
   subtree: in `r = f(r[1])` the read of `r` comes first, and is the next use.
3. **The order.** Evaluating the head must always evaluate each own read. A read is not always
   evaluated where it sits on a logical's right side, in a conditional's arm or inside a nested
   function, because X would then run only sometimes.

   The head evaluates its parts in this order:
   - a logical's left side;
   - a conditional's test;
   - a member's object, then its computed key;
   - an assignment's target object and computed key (and, for a compound assignment to a name,
     the name), then its value;
   - a declarator's value only, since its name is a binding, which runs nothing;
   - any other node's children, in source order.

   The subtrees the head evaluates whole before reaching the read are the use's part of **B**;
   the between units' expressions (step 1), evaluated before the use, are the rest. A register's X
   may always run after the use's part, because the compiler's order is JavaScript's, and after
   the between units only where X and they commute. A host X may run after B only where X and B
   **commute**, judged from what each does:

   | Effect | Read as |
   |---|---|
   | `reads`, `writes` | the names it reads and assigns (a compound assignment or update both) |
   | `outer` | it reads or assigns a name code elsewhere can reach: not a variable or parameter of this function used by it alone (a parameter counts as its own only where the function never mentions `arguments`, which aliases parameters) |
   | `runs` | it can run the program's code or throw: a call, `new`, a member read or write, a tagged template, an update, a compound assignment but `&&=` `\|\|=` `??=`, a unary operator but `!` `void` `typeof`, a binary operator but `===` `!==` (except on two primitive literals), a template with expressions, a spread, a class, `await`, `yield`, a computed key, an object method, a read of an unbound name |
   | `opaque` | it assigns a pattern, which the proof does not read |

   A function made is inert, since its body runs later. X and B commute when all four hold:
   - neither is opaque;
   - at most one of them runs code;
   - neither writes a name the other reads or writes;
   - while one runs code, the other is quiet: it is not `outer` and writes no name.
4. **Fold.** Each own read becomes X.
   - The write's unit goes. For a statement write, that is its statement. For an item write, it
     is the item, and a sequence left with one item becomes that item.
   - Where the read is called (a call's callee, a tag) and X is a member, X is written as
     `(0, X)`.
   - A pass decides every fold on the tree as it found it. It then makes together only the folds
     whose units no other fold of the pass touches:
     - a statement fold takes the write's statement, the between statements and the use whole;
     - an item fold takes its item and its statement in part (for an arm's item, the statement
       holding the arm), and also the between items and the use's item, or the between
       statements and the use's statement whole.

     The order proof read the between units as the pass found them, so no other fold of the pass
     may change them.
5. **Add-ons** (the register run alone). Each is written as the source expression, and a helper
   counts only where its name is the prelude's own binding:
   - **Push.** `r = [a]; e(r, x);` or `r = [a]; a(sl, r, [x]);` becomes `r = [a, x];`. This applies
     where the push is through the prelude's bound push (or its apply of `Array.prototype.push`),
     comes right after the write, and goes onto an array only the register holds. The captured
     push adds what the literal holds, in the same order. Its value, the length, is never read.
   - **Construct.** `new (a(dl, F, [this, ...args]))()` becomes `new F(...args)`. This is the
     interpreter's construction through the prelude's apply of `Function.prototype.bind`. `new`
     of a bound function constructs its target with the bound arguments and ignores `this`, and F
     and then the arguments are evaluated in the same order.
   - **Method call.** `a(r[k], r, [...args])` becomes `r[k](...args)`, `a` the prelude's apply, `r`
     one register and the list a plain literal. This is the interpreter's call of a method an
     earlier instruction read off `r`, which the lowering, one instruction at a time, cannot join
     ([`lower`, step 6](islands/lower.md#2-algorithm)). Both forms read `r`, the method, then the
     arguments, and pass `r` as `this`; neither names a built-in a page could replace. It runs
     between the fold's passes: the pass that brings the method into the call leaves `r` a register,
     so this comes before step 4 would copy a host slot held in `r` to both reads, and the slot is
     read once, as the island read it.
   - **Unread writes.** A write of a temporary nothing reads goes. Its value stays as a statement
     unless evaluating it runs nothing (`inert`): a literal (a template only without `${…}`),
     `void` of one, a function made, or a name initialized wherever it is read. A `var`,
     parameter or function name always is; a `let` or `const` (the registers are `let`s) only
     after its declaration's statement in the same list and function, outside a `switch` case,
     since a read before it throws; a catch parameter always; an import or a free name never.
   - **Unread return.** The final `return X;` of a function no call reads goes, with X kept as a
     statement on the same terms. A function qualifies when every call of it is a whole expression
     statement: a function expression called in place, or a declaration whose name is only so
     called and never assigned.
     - The backend writes this return for the program's root, which is called once as `F();`, and
       for the function the root makes and calls in place.
     - On the sample, X is a register first written `void 0`, and its writes then go by the rule
       above.
     - The backend's own `return void 0` is left to
       [`inline-island-programs`](inline-island-programs.md).
6. **Copies** (the host runs alone, in a round where step 4 made no fold). A copy is a whole
   expression statement `a = b;` of a statement list where:
   - `a` is a host temporary written only there, with no initializer, read at least once, and
     every read of `a` runs after the copy: it stands in a later statement of the copy's list,
     at any depth, with no function between (**runs before**). A list is entered only at its
     start and runs its statements in order, so reaching the read passed the copy in the same
     run of the list;
   - `b` is a parameter of the function never written, or a host variable of the function written
     nowhere, or written once by a whole statement (an expression statement whose expression is
     the write, or its declaration with an initializer) that runs before the copy;
   - every read of `a` resolves `b`'s name to the same binding, and the function never mentions
     `arguments`, which aliases a sloppy function's parameters.

   Each read of `a` becomes `b`. The write `a = b;` stays, unread, for
   [`remove-unread-writes`](remove-unread-writes.md). A pass decides its copies on the tree as it
   found it and makes none whose `a` or `b` is another taken copy's `a` or `b`; a chain
   `a = b; c = a;` folds over two rounds.

   Copies wait for the read-once folds. While step 4 still folds, a value may be on its way to
   a copy (`t = "ǞǱ…"; an = t;`, the literal folding into `an`'s write). Folding the copy first
   would write `an`'s reads as `t`, leave the dead `an = t;` between the literal and the loop
   reading it, and so hide the input of a string decoded in place from
   [`decode-inline-strings`](decode-inline-strings.md). Taking copies only once the read-once folds
   have settled leaves those folds, and the shapes the string stages read, as they were.
7. **Join** (the host runs alone). Each `+` whose operands are both string literals becomes one
   string literal, their concatenation. The pass works on exit, innermost first, so
   `"g" + "ro" + "up"`, which parses as `("g" + "ro") + "up"`, becomes `"group"`. Concatenating
   two strings runs no code. A `+` with another operand is kept (`o + "a" + "b"`, `1 + "a"`),
   because a number or a name converts by its own rules.
8. **Repeat.** Steps 1 to 7 repeat until none applies. A chain `r1 = a; r2 = f(r1); v[0] = r2`
   ends as `v[0] = f(a)`, a push merged in step 5 lets its array fold into its use, and a literal
   folded into a `+` can join. Each fold removes a unit, each join a `+`, and each copy all the
   reads of a name (a copy left unread is never taken again), so the repetition ends.
9. **Drop** the declarator of every temporary left unused, and its declaration when it was the
   last. A register's is always dropped. A host temporary's is dropped where it has no initializer
   and its declaration is a statement of a list, not a loop's head.

**Why it keeps behaviour.**
- **Same value, same path.** X runs exactly once in both forms (or as often as before, for a
  register's slot read twice), on the same path. The value read is X's, and no other read ever saw
  the write. A nested read the fold leaves sees a whole write that runs before it. The value ends
  only at a write that surely runs. Between the write and its use run only the between units,
  each whole and in order, as statements of one list, items of one sequence, or items of one arm
  whenever the arm runs, the write and its read standing in the same arm. None of them mentions
  the temporary, and X commutes with them as with the use's part, so moving X past them is
  unobservable.
- **Same value at every read of a copy.** At each read of `a`, the copy ran last among `a`'s
  writes, so `a` holds `b`'s value at the copy. `b` holds the same value at the read: it is
  never written, or its one write runs before the copy, and running that write again would
  re-enter its list and so pass the copy again before the read. Reading a name runs nothing, so
  writing the read as `b` moves no code, and a call of `b` passes no `this`, as a call of `a` did.
- **No `this`.** A call of a temporary passes no `this`. `l[6](17, 42)` would pass `l`, while
  `(0, l[6])(17, 42)` passes none, just as the backend's own folding keeps a property read out of
  a callee without a receiver.
- **The order of X and B.** This is the only thing that moves, past the between units and the
  use's part alike. For a register, the compiler's
  order and JavaScript's agree. For a host temporary, at most one of X and B runs code. That code
  cannot reach the other's names, which are the function's own and reached by no other code. It
  cannot reach the other's writes either, because the other writes none. So it sees the same state
  in both orders, and if it throws, the other side has changed nothing anyone can read. Two quiet
  sides touch disjoint names, so their order cannot be observed.
- **Add-ons and built-ins.** The add-ons remove only what reaches the compiler's own values, and
  a built-in they rely on is the one the prelude captured
  ([F9](../../../decoding-method/rules.md#f9)). A host fold moves a built-in's read only past
  quiet code, so no code can observe the moment it was read.

**Why the host runs repeat.** The first host run folds the allocator's temporaries once the
loops are structured. The string stages after it then write their strings into host temporaries
and joins of literals: a decode loop's result, a recipe's fragments, a copy. Those are shapes our
own stages produce, and folding them is this stage's job
([D4](../../../decoding-method/rules.md#d4)). So the host run runs again after them, with its rules
unchanged. A string temporary holds a literal, which runs nothing and so commutes with any B.
[`remove-unread-writes`](remove-unread-writes.md) then reduces each unread write to its value,
and a chain through unread names becomes a copy or a step of its own (`Jl_2 = ln_2 = B_5 = Bl_2;`
becomes `Jl_2 = Bl_2;`). So the driver runs a host run and that stage again, in turn, until a host
run changes nothing ([`frontend-driver`](frontend-driver.md)).

Worked example, registers (synthetic, `fold-registers.test.js`): the island instructions `R0 =
v[1]; R1 = 7; R2 = R0 + R1; v[0] = R2` are written by the backend as

```js
__recovered_r_0_1 = v[1];
__recovered_r_0_3 = __recovered_r_0_1 + 7;
v[0] = __recovered_r_0_3;
```

The first pair folds, giving `__recovered_r_0_3 = v[1] + 7;`. In the next pass the second pair
folds too, giving `v[0] = v[1] + 7;`, and both `let`s are dropped. On the sample, the
interpreter's `new RegExp("0+$")` reaches the register run as

```js
__recovered_r_1_5 = k["RegExp"];
__recovered_r_1_37 = [null];
a(sl, __recovered_r_1_37, ["0+$"]);
l[73] = new (a(dl, __recovered_r_1_5, __recovered_r_1_37))();
```

The push merges into `[null, "0+$"]`. The array folds into the `new`, which becomes
`new __recovered_r_1_5("0+$")`, and the constructor folds: `l[73] = new k["RegExp"]("0+$");`.

Worked example, host temporaries (explanatory; `g` is a variable of an outer function, which
another function can write):

```js
t1 = n + 1;            // use `t2 = t1 * 2` reads t1 first: B is empty, folds
t2 = t1 * 2;           // use the return, past `t3 = o.k`: both run code, kept
t3 = o.k;              // use reads g, then t2, before t3: B outer, and X runs: kept
return [g, t2, t3];
```

The result is `t2 = (n + 1) * 2; t3 = o.k; return [g, t2, t3];`. The `+` may run code (an
operand's `valueOf`), but nothing runs before the read. `o.k` may run a getter that writes `g`,
which the use reads first.

Worked example, nested reads, sequence items and joins (explanatory):

```js
r = o.k;  if (r === 1) { r = [2]; v[0] = r; }  // body reads r after a whole write: folds
s = o.j;  if (s === 1) { v[1] = s; }           // body reads this write: kept
a = "web", b = a + "gl";                        // an item into the next item, then joined
c && (q = 2, z = T[q]);                         // an arm's item into the arm's next item
p = 1;  g = 0;  y = a[p];                       // past a statement the literal commutes with
```

The result is `if (o.k === 1) { r = [2]; v[0] = r; }`, the second pair unchanged,
`b = "webgl";`, `c && (z = T[2]);` and `g = 0; y = a[1];`. `fold-temporaries.test.js` and `fold-registers.test.js` pin each case.

Worked example, copies (from the sample's dispatcher `Mn(p, zn, E, V, G, En)`, shortened):

```js
__recovered_r_60_18 = zn;           // a copy of a parameter never written
if (43 === p) {
  __recovered_r_60_16_30 = __recovered_r_60_18;   // copies; __recovered_r_60_18's one write
  __recovered_r_60_4_37 = E;                      // runs before them
  if (1 === __recovered_r_60_16_30) doc.cookie = __recovered_r_60_4_37 + "=";
}
```

Step 6 writes each read as its source, over two rounds for the chain through `__recovered_r_60_18`: `if (1 ===
zn) doc.cookie = E + "=";`. The three copies are then unread, and the unread stage removes them.

## 3. Implementation

| Export | Contract | Imported by |
|---|---|---|
| `foldIslandRegisters(ast, programs)` | The register run. It folds the temporaries of `programs` (each `{ call, top, helpers }`, [`decodeIslands`](decode-islands.md#3-implementation)'s) and rewrites their add-ons, in place. Returns `{ folded, addons }`: the writes folded and the add-ons rewritten. | `decode.js`; `fold-registers.test.js` calls it on a hand-built program call |
| `foldHostTemporaries(ast)` | A host run. It folds the host temporaries of every function of `ast`, folds the copies, joins the literals and drops the declarators left unused, in place. Returns `{ folded, joined, copies }`: the writes folded, the `+` joined and the copies folded. | `decode.js`, after the slot program and the webs split, after the strings, and in each round after the unread writes |
| `copyPass(root)` (`fold-copies.js`) | Step 6 alone: each copy under the path `root` read as its source, in place, the copies claimed so no fold's proof depends on another's. Returns how many were folded. | `fold-temporaries.js` |
| `countCopies(ast)` (`fold-copies.js`) | The copies step 6 would take in `ast` as it stands, each counted once, with no claims between them. | `scripts/fymodule-census.mjs` (the `copies` axis) |
| `Frame`, `preorder` (`fold-frame.js`) | One function of a run (its kind, pre-order and `arguments` mention; `holds`, the temporary test; `ordered`, step 3), and a subtree's nodes in pre-order. | `fold-temporaries.js`, `fold-copies.js` |
| `joinPass(root)` | Step 7 alone: joins each `+` of two string literals under the path `root`, innermost first, in place. Returns how many were joined. | `fold-temporaries.js`; `unread-writes.js` ([`remove-unread-writes`](remove-unread-writes.md), after its reductions) |
| `alwaysReaches`, `evaluatedBefore`, `reachOf`, `effects`, `commutes` (`fold-order.js`) | Step 3: whether a head always evaluates a read; B, or null when it does not; how a name is reached (`'local'`, `'outer'`, `'unbound'`); a side's effects `{ reads, writes, outer, runs, opaque }`; whether two sides commute. | `fold-temporaries.js`; `evaluatedBefore` also `string-tables.js` and `getter-order.js` ([`decode-string-tables`](decode-string-tables.md)), `recipe-entries.js` ([`decode-string-recipes`](decode-string-recipes.md)) |

| Module | Components |
|---|---|
| `fold-temporaries.js` | `headExpression`, `isArm`, `evaluatesInOrder`, `unitsAround` and `firstMention` (step 1: the head, an arm's sequence, a statement whose sequence pairs, the write's unit and the units after it, the use among them by the function's pre-order), `hostSlotRead`, `foldOf` (steps 1 to 3), its `useOf` (step 1), `readsFirst`, `readsIn` and `seenOnlyBy` (step 2), `writtenBefore` (step 2's nested reads), `alwaysWrites` and `passed` (step 2's next use), `Claims`, `foldsOf` and `foldPass` (step 4), `placed`, `joinPass` (step 7, exported), `dropUnused` (step 9) |
| `fold-copies.js` | `runsBefore`, `fixedSource`, `copyOf`, `copiesOf` and `copyPass` (step 6, exported; `countCopies`, exported, counts what `copiesOf` finds) |
| `fold-frame.js` | `Frame` and `preorder`, above (`preorder`, step 2: the program's nodes carry no source positions, so the order is the tree's pre-order, read again each pass) |
| `fold-order.js` | step 3's reads, above; `alwaysEvaluated` gives a declarator's value alone |
| `islands/fold-addons.js` | `addonPass` (step 5): `preludeMeaning`, `mergePushes`, `constructs`, `methodCalls`, `deadWrites`, `unreadReturn`; `inert(path)`, step 5's test of a value that runs nothing, also read by [`remove-unread-writes`](remove-unread-writes.md) |
| `islands/temporaries.js` | `isTemporary`, the register test, shared by the fold and the add-ons |

- **Atomicity.** A fold, join or rewrite is one pair, one `+` or one site, and one that fails any
  condition is left untouched ([F1](../../../decoding-method/rules.md#f1)). Each pass reads the
  scope (`scope.crawl()`) and the tree's order afresh, and decides its folds before making any
  ([F3](../../../decoding-method/rules.md#f3)). Its claims keep two folds from editing one unit,
  and two copies from sharing a name.
- **Selection.**
  - Temporaries are found by the program nodes the island decode returned and by the binding each
    name resolves to, never by a name (`__recovered_r_`, `v_N`), and helpers by the prelude read
    ([F4](../../../decoding-method/rules.md#f4), [D5](../../../decoding-method/rules.md#d5)).
  - A pair is found by the units a write stands in, never by the producer that made them: the
    second host run reads the string stages' output as it reads the allocator's.
  - A host function's dynamic scope is `dynamicScope` of
    [`host-names`](host-names.md#3-implementation).

## 4. Input Shapes

| Shape | Producer | Treatment |
|---|---|---|
| `let r; … r = X; use(r)` in an island program | the backend's program driver, through [`decode-islands`](decode-islands.md) | folded where steps 1 to 3 allow |
| `r = []; e(r, x); …` and `r = [null]; a(sl, r, [x]); new (a(dl, F, r))()` | the island lowering, one register per fresh array ([`lower`](islands/lower.md#2-algorithm)), from the compiler's string tables and the interpreter's `new` | written as `[x]` and `new F(x)` |
| `f = r[k]; a(f, r, [x])` | the island lowering, the interpreter's call of a method read by an earlier instruction | `r[k](x)` |
| `r = function () {…}`, `r = __recovered_error` never read | the backend, a closure or caught error the compiler kept | dropped |
| `r = void 0; …; return r;` closing a function whose calls are all statements | the backend, the program's value | the return and the writes dropped |
| `v[1];`, a register's read the backend writes as a statement when no one reads the register | the backend | kept |
| `r = o.k; if (r === 1) { r = [2]; … }`, a register an `if` tests and its body writes again | the backend, an island's branch on a register it reuses | folded (step 2's nested reads) |
| `ul_6 = __recovered_r_39_62_3 >> 24; dl_7 = 255 & ul_6;` in a host function | the program's allocator, its named locals made webs by [`split-temporary-webs`](split-temporary-webs.md); adjacent once the slot program has structured the switched loops | folded where steps 1 to 3 allow |
| `s = "random", w = s` and `s = "charCodeAt"; var W = s;`, a step as a sequence item or into a declaration; `return n = void 0, i = 32, n = e[a[i]](u, r);`, a step as an item of a `return`'s sequence (synthetic; none on the sample) | the program's allocator | folded (step 1) |
| `"g" + "ro" + "up"`, split literals once their temporaries fold | the program | joined (step 7) |
| `__recovered_r_60_18 = zn; … __recovered_r_60_16_30 = __recovered_r_60_18;`, `__recovered_r_6_4 = Pe; __recovered_r_6_5 = We;`, a parameter or a value copied into the slot a step reads | the program's allocator, made variables and webs as above | folded (step 6) |
| `Jl_2 = Bl_2;` left of `Jl_2 = ln_2 = B_5 = Bl_2;` | [`remove-unread-writes`](remove-unread-writes.md), reducing the unread `ln_2` and `B_5` | folded (step 6) in the rounds after it |
| A copy whose source is written again (`b = x; a = b; if (c) b = 9;`), read before it runs, read in a nested function, or in a function mentioning `arguments` | the program | kept |
| `__recovered_r_42_45_12 = "plugins"; xe = __recovered_r_42_48_11[__recovered_r_42_45_12][__recovered_r_0_27]`, `C_13 = "web" + "gl"`, copies of a string | [`decode-inline-strings`](decode-inline-strings.md), [`decode-string-recipes`](decode-string-recipes.md), [`decode-string-tables`](decode-string-tables.md) | folded and joined by the second host run |
| `var x = X; use(x)`, a host temporary written by its declarator | the program | kept |
| `while (P_6 = __recovered_r_1_39_53, T_5 = __recovered_r_1_68_15[__recovered_r_0_27], P_6 < T_5)`, `while (pn_3 = 1, H_12 = en < gn, H_12)`, steps as items of a loop's test, the last read as the whole last item | the program's allocator, the run of a loop's head the backend writes as one sequence ([`vm-switch-emit`](../switch/vm-switch-emit.md#structured-rendering)) | folded (step 1): `while (__recovered_r_1_39_53 < __recovered_r_1_68_15[__recovered_r_0_27])`, `while (pn_3 = 1, en < gn)` |
| `X && (t = 48, y = a[t], …)`, `c ? (u = X, y = [u]) : …`, steps as items of an arm's sequence (synthetic; none on the sample) | the program's allocator, in the backend's logical and conditional forms | folded (step 1) |
| `t = 48; y = a[t]` with a later `(t = w)[86] = 0` no read sees (synthetic; none on the sample) | the program; the later write keeps the kept web's name ([`split-temporary-webs`](split-temporary-webs.md#2-algorithm)), and in a merged function stays beside the pair until [`split-merged-functions`](split-merged-functions.md) moves it | folded (step 2: the use's read is `zi`'s only one) |
| `t = 49; f = 0; y = a[t]`, a host write and its use split by an island program's first instruction (synthetic; none on the sample, where the slot program's backend folds the step first) | [`inline-island-programs`](inline-island-programs.md), writing the program's statements after the host's sequence items before its call, in the original order | folded (step 1, `f = 0` between) |
| A host write inside an expression other than an arm's item (`b \|= H = (E = !!F)`), an arm's last item (`v \|\| (v = X)`), read past its use, or with a statement other than an expression statement before its use | the program, and the backend's logical forms | kept |
| A host `var` nothing reads, with writes | the program, the island programs' host writes | kept (step 5 is the registers'); removed by [`remove-unread-writes`](remove-unread-writes.md) |

## 5. Known Gaps

- No input reaches a register read in an expression's arm, because the backend writes a logical
  or conditional as an `if`. The step 3 condition is kept anyway, fail-closed.
- No input reaches a host step as an item of a `return`'s sequence or of an arm, a host write and
  its use with an island program's statement between, or a later write beside a pair no read
  sees: on the sample those steps were slot registers, which the slot program's backend folds or
  writes as statements of their own. Only hand-built fixtures reach these paths.
- No input shadows a prelude helper's name inside a program. The binding check is kept anyway,
  fail-closed.
- A register read twice whose value is not a host slot read stays. So does one written in two
  arms and read after them, and a register's read written as a bare statement (`v[1];`).
- A host temporary stays in these cases:
  - it is written by its declarator, written inside an expression other than as an item of a
    statement's sequence or an arm's (or as an arm's or a `return`'s last item), in a statement
    that is no list's (`if (c) return t = X, [t];`), in an arm inside a loop's test, read past its
    use, or with a statement other than an expression statement between it and its
    use (`t = 1; if (c) return 0; y = a[t]`), even where X commutes with it;
  - X and B both run code by an operator on the function's own values (`m = a - b;
    E = h[p](m)`), since nothing proves the operands primitives, whose conversion would run no
    code.
- A nested read keeps the write unless a whole write statement stands before it in its lists. So
  does a next write in an arm where another read of the temporary follows. This holds even where
  every path in fact writes again first. A next write in a `try` or after a `break` keeps it too,
  even where no code past the list reads the variable, as in a `break` of an inner loop.
- A copy written as a sequence or arm item (`34 === p && (x = p, y = w, …)`, synthetic) or by its
  declarator, and a copy of a function's own declared function or catch parameter, stays: step 6
  takes a whole statement of a list, a parameter or a host variable.
- The string temporaries the second run cannot fold stay as their stages wrote them. This covers
  a copy step 6 does not take, a string written again inside an expression, and a literal with a
  compound statement before its use (`a = "web"; if (c) n = 1; b = a + "gl"`), which stays a
  chain. No
  later stage decodes them ([`decode-inline-strings`](decode-inline-strings.md#5-known-gaps)
  decodes only an encoding).

## 6. Source

[fold-temporaries.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/fold-temporaries.js),
[fold-copies.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/fold-copies.js),
[fold-frame.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/fold-frame.js),
[fold-order.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/fold-order.js),
[islands/fold-addons.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/fold-addons.js) and
[islands/temporaries.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/islands/temporaries.js).

They are called by `decodeFymodule` in [decode.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/src/vm/fymodule/decode.js)
([`frontend-driver`](frontend-driver.md)):
- the register run right after `decodeIslands`, on the programs it returns;
- the host run after `writeSlotProgram` and `splitTemporaryWebs`;
- the host run again after `decodeInlineStrings`;
- the host run in each round after `removeUnreadWrites`, until one changes nothing.

## 7. Fixtures

[fold-registers.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/fold-registers.test.js),
[lower-calls.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/lower-calls.test.js) and
[fold-temporaries.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/fold-temporaries.test.js)
decode hand-built sources with `decodeFymodule` and run each one against its original.
`fold-registers.test.js` also calls `foldIslandRegisters` on a hand-built program call (its `let`
a register), which reaches register shapes no island template writes.

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A host value moved into a host slot | `v[0] = v[1];`, no `let` | "a host value moved into a host slot is written as one assignment" |
| A register chain | `v[0] = v[1] + 7;` | "a chain of temporaries folds into one expression" (`fold-registers`) |
| A register read twice in two statements | Kept (step 2) | `rename-bindings.test.js`, "the registers and root function of a program kept as a call are renamed" |
| A later write reading the register before replacing it | The write kept, and both reads see it | "a write a later write reads before replacing does not fold into its first read" |
| A call whose use reads its object first | `v[1][0] = (0, v[3])();`, JavaScript's order | "a call folds into its use in JavaScript's order, which reads the use's object first" |
| A host slot folded into a callee, the callee reading `this` | `v[0] = (0, v[3])();`, behaving as the original | "a host slot folded into a callee is called without its object as this" |
| A member read before the value | `v[1][0] = v[2];` | "a value folds past a member read before it" |
| A host slot read twice in one statement | `v[0] = v[1] + v[1];` | "a host slot held in a register read twice is read at each place" |
| A closure no one reads | Not written | "a closure made into a register nothing reads is not written" |
| A root's return no call receives | Dropped | inline-programs: "a program called as a statement is written in its place" and the four after it |
| A constant message | Folded into its `throw` and joined: `"nope is not defined"` | "a constant message folds into its throw, though the throw reads ReferenceError first" |
| A push onto a fresh array, then a `new` with it | `new v[3]("0+$")` | lower-calls: "an array the handler pushes onto, then constructs with, is one array" |
| A fresh array pushed onto and stored | `v[0] = ["mk"];` | lower-calls: "an array made into a register is the one later instructions push onto and store" |
| A method one instruction reads off a slot whose getter counts its reads, called by a later one | `v[0] = v[1].join(7);`, same receiver, arguments and count | lower-calls: "a method one instruction reads and a later one calls is a method call" |
| A call through the apply of a method read off its receiver, the key a constant or computed | `r.k(1,2)`, `r[v[3]]()` | "a call through the prelude apply of a method read off its receiver is a method call" |
| The same call with no plain list, a fourth argument, a callee that is no member of the receiver, an object that is no register, a shadowed name or another helper | Kept | "a call through a helper that is not a method call keeps the helper" |
| A method called on another object | `a(v[1].join, v[2], [7])`, same result | lower-calls: "a method called on another object keeps the helper" (no single control reaches it: it pins the behaviour) |
| A register an `if` tests, its body writing it again before reading | Folded into the test | "a register an if tests folds where its body writes it again before reading" |
| A register an `if` tests and its body reads | Kept | "a register an if tests and its body reads is kept" |
| A register an `if` tests, a write in the body before a nested `if` reading it | Folded | "a register an if tests folds where its body wrote it again before a nested read" |
| A host chain | `return [(a + 1) * 2];`, no `var` | "a chain of temporaries folds into one expression" (`fold-temporaries`) |
| A host value past a local read first | `return [n, o.k];` | "a value folds past a local the use reads first" |
| A host member folded into a callee | `return [(0, o.m)()];` | "a member folded into a callee is called without its object as this" |
| A getter before a name another function writes | Kept | "a value that can run code is kept before a name another function can write" |
| Two sides that both run code | Kept | "a value and a use part that both run code keep their order" |
| A value that can throw before a write the use makes | Kept | "a value that can throw is kept before a write the use makes first" |
| A direct `eval` | Kept | "a function holding a direct eval is left as it is" |
| A host temporary an `if` tests and its body reads | Kept | "a temporary an if tests and its body reads is kept" |
| A sequence item into the next item | `y = (a + 1) * 2;` | "a temporary written as a sequence item folds into the next item" |
| A sequence item read past the next item | Kept, and the last item folds into the next statement: `return [t * 2, t];` | "a sequence item read past the next unit is kept, the last item folding into the next statement" |
| A `+` of string literals, nested | `o["groupEnd"]`, `"ab"` | "a + of two string literals is one literal" |
| A `+` with an operand that is no string literal | Kept | "a + with an operand that is no string literal is kept" |
| A temporary into the `var` declaration after it | `var w = o.k;` | "a temporary folds into the var declaration after it" |
| A declarator after one whose value runs code | Kept | "a temporary is kept before a later declarator past a value that runs code" |
| A declaration of a name another function reads | `var w = o.k;` | "a temporary folds into a declaration of a name other functions read" |
| A step in an arm's sequence, of a `&&` and of a `?:` | `c && (y = [a + 1]);`, `c ? y_2 = [a * 2, y] : y_2 = [y];` | "a temporary written in an arm folds into the next item of the arm" |
| A write as an arm's last item | Kept | "a write that is an arm's last item is kept" (no control reaches it: it pins the boundary) |
| A step in a `return`'s sequence, in an arm of one, and in a `throw`'s | `return v = a * 2 + 1, c && [v * 3];` (the read of `v` in the arm kept, step 3), `throw [a + "!"];` | "a temporary written in a return's or a throw's sequence folds into the next item" |
| A sequence's last item that is the read itself | `return a + 1;` | "a temporary that is a sequence's last item, read as the whole item, folds" |
| Steps in a `while`'s and a `for`'s test | `while (i < a.length) {`, `for (j = 0; j < 2; j++)` | "a temporary written in a loop's test folds into the next item of the test" |
| A test's temporary read after the loop | Kept | "a temporary a loop's test writes and code after the loop reads is kept" (step 2's loop condition; no control reaches it: it pins the boundary) |
| A write as a `return`'s last item, an unreachable statement after it reading the name | Kept (`return 0, a + 1;` once the unread writes go) | "a write that is a return's last item pairs with no statement after it" (no control reaches it: it pins the boundary) |
| A temporary and its use apart by a statement, and by an item, writing a name other functions reach | `g = 2; … return [a[1], g];` and `h = 3; return [a[0], h];` | "a temporary folds past the units between it and its use where its value commutes with them" |
| A value that runs code, past a unit between that runs code | Kept | "a value that runs code is kept past a unit between that runs code" |
| A compound statement between a temporary and its use | Kept | "a compound statement between a temporary and its use keeps the write" (no control reaches it: it pins the boundary) |
| A temporary whose one read is the use, a later write no read sees | `y = a[1];` | "a temporary whose only read is the next unit folds past a later write no read sees" |
| A next write that may not run (`c && (t = 2)`) | Kept | "a temporary is kept where its next write may not run" |
| A temporary stepped in place, `t = p; u = t++` | Kept, `p` unchanged | "a temporary stepped in place is kept: the step writes it, not its source" |
| A compound assignment after the use, `t = p; u = [t]; t += 1` | Kept | "a temporary a compound assignment reads after its use is kept" |
| A next write a `break`, a throw, or a throw in a `catch` with a `finally` passes | Kept | "a temporary is kept where %s passes its next write" |
| 500 random host programs over the forms the host stages rewrite | Each runs as its original | [random-host-programs.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/random-host-programs.test.js) |
| A parameter's copy read several times | `return [p + q, p * q, p];`, no `a` | "a parameter's copy read several times is read as the parameter" |
| A copy of a `var` written once in an enclosing list before it | `return [s + c, s * c];` | "a copy of a var written once before it in an enclosing list is read as the var" |
| A slot's and a temporary's backend `let`, and another `let`, each read once | The backend's values fold, `y = [o.k + 1];`, `z = [o.k * 2];`; the other `let` kept | "the backend's lets, a slot's and a temporary's, fold as a var does; another let is kept" |
| A copy of a backend temporary's `let` written once before it | `return [s, s, s];` | "a copy of a backend temporary's let written once before it is read as the let" |
| The translator's operand copies of a call: a captured outer variable, a captured function, the function's own parameter | `return g(h === h, x);` | "the backend's operand copies fold into their call past a parameter read" |
| A copy whose source an `if` writes again | Kept | "a copy whose source is written again is kept" |
| A copy a loop reads before it runs | Kept | "a copy read before it runs is kept" |
| A copy in a function mentioning `arguments` | Kept | "a copy in a function mentioning arguments is kept" |
| A copy a nested function reads | Kept | "a copy a nested function reads is kept" |
| A value on its way to a copy | `a = p + 1;`, the read-once folds first | "a copy waits for the read-once folds: a value on its way reaches the copy first" |
| A copy the unread stage leaves of a chain | Folded in the rounds after it | [`remove-unread-writes`](remove-unread-writes.md#7-fixtures)' row |
| The second host run after the string stages | The strings folded into their uses | [`decode-inline-strings`](decode-inline-strings.md#7-fixtures)' rows |
| The real target | The census reads the `let` declarators, the add-ons, and the host writes folded, copies folded and `+` joined in each run; the reads of a `let` no write reaches read zero, and so do the copies step 6 would take (`copies`) | the fymodule map's [sample row](../../pipelines/fymodule.md#fixtures) |
