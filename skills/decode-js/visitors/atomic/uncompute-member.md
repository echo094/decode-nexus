# uncompute-member.js

Drops the brackets from a member read whose key is a plain string: `o["foo"]` becomes `o.foo`.
Obfuscators rewrite every static property name into a computed string so that a string-concealing
pass can reach it; once the string is back, the brackets carry no information.

**Restoring the dotted form is a precondition, not a finish.** Every later matcher that navigates by
`o.foo` is blind to `o["foo"]`, so this is the single most consequential spelling in this class of
output as well as the most common.

**The identifier gate is the safety argument and is not cosmetic.** `o["foo bar"]` and `o["0"]` have
no dotted spelling, so they are declined and stay computed — rewriting them would emit code that
does not parse. The same gate doubles as a check on the layer beneath: a decoded string sitting in a
member key that is *not* a valid identifier is evidence the string was decoded wrongly, because the
encoder put a real property name there. That is
[M3](../../../decoding-method/rules.md#m3) check, obtained for free.

**No key needs excluding here, unlike a property *key*.** `o["__proto__"]` and `o.__proto__` are the
same accessor, and there is no member-read analogue of the object-literal `__proto__` special case
or of `class C { ["constructor"](){} }`. Those hazards belong to
[uncompute-property-key.js](uncompute-property-key.md), which is why the two are separate files
rather than one visitor over both shapes.

**Optional members are the same rewrite** and are handled alongside: `o?.["foo"]` becomes `o?.foo`.

**Where a decoder runs it.** Before its matchers, so that they read one spelling, or after its last
stage, where only the reader needs it. It touches no binding, so no scope is crawled after it.

**Declines, never stops.** A site failing the gate is skipped and traversal continues.

Exports one plain visitor as default; a caller that passes a traversal state (`traverse(ast, visitor, undefined, { changes: 0 })`) has each rewrite counted in `state.changes`, for a caller that needs to
know whether it fired — which [normalize-converting.js](../obfuscator/normalize-converting.md) does,
since its fixpoint has to decide whether to run another round.

## Source

- [`src/visitor/atomic/uncompute-member.js`](https://github.com/echo094/decode-js/blob/6cacb633ceedf0812fe31f951ba8f41ffb431ca1/src/visitor/atomic/uncompute-member.js)
- Wired second in [normalize-converting](../obfuscator/normalize-converting.md)'s round, after
  constant folding and before the key pass. Folding has to run first for the reason that doc's
  item 4 gives: with `splitStrings` on, the key arrives as a `+` chain and is not a string literal
  at all until it has been folded.

- Run by the fymodule driver as its `write-member-names` stage, after every stage that writes a decoded
  string into a key ([`frontend-driver`](../../vm/fymodule/frontend-driver.md)).

## Fixtures

[member-names.test.js](https://github.com/echo094/decode-js/blob/f2a144aaad296011fdf410be91e614b4b39c2e32/test/vm/fymodule/member-names.test.js) runs it
through the fymodule decoder on hand-written sources, each decoded and run against its original:

| Scenario | Expected result | Committed fixture |
|---|---|---|
| A key read, written, called and optional | The property in each | "a string key that is an identifier is the property, read, written, called or optional" |
| A reserved word | `o.catch` | "a reserved word is a property name" |
| `"a-b"`, `"0"`, a number, a name | Kept in brackets | "a string that is no identifier, a number and a name keep the brackets" |
| A key a fymodule stage folds into its use, and one its string-name fold writes | The property in each | "a key a stage folds into its use and one the string-name fold writes are both the property" |

In the `Converting` group no case names it; what checks it there is transitive:

| Claim | What checks it | Gap |
|---|---|---|
| the rewrite fires | `literals-and-members` under [normalize-converting](../obfuscator/normalize-converting.md), which asserts the member-read axis reads zero **on the tree** rather than in the text | it bundles five reversals, so a regression here is not distinguishable from one in a sibling |
| the identifier gate declines | the corpus-wide U4 census — a non-identifier key left computed is what keeps the axis honest | none in this group; the fymodule case above pins it |
| the [M3](../../../decoding-method/rules.md#m3) side-effect: a decoded string in key position that is not an identifier means the layer beneath decoded wrongly | `string-array`'s `guard-rotator-removed` case, which is where that check actually bites | it is pinned as a *string-array* claim, so nothing records that this pass is the instrument |

**A text-level assertion is not the way to close this**, and the first `literals-and-members`
proved it: `/0x[0-9a-f]/i` fails on a correct decode, because renaming leaves `_0x185301`
identifiers everywhere. Any case added here asserts the shape the census reads.
