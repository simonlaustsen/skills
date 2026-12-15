# Clean code baseline

A fixed set of clean-code checks the Standards axis carries even when a repo documents nothing. Distilled from [labs42io/clean-code-typescript](https://github.com/labs42io/clean-code-typescript) (MIT), itself an adaptation of Robert C. Martin's *Clean Code*. Read the guide for the long examples.

Rules that bind every item:

- **The repo overrides.** A documented repo standard always wins. Where it endorses something below, drop the finding.
- **Judgement calls, never verdicts.** Each item is a heuristic. Phrase it as a suggestion. Baseline findings are **Optional** by default, **Should fix** only when the code is hard to follow or likely to break on the next change, and never **Blocking**.
- **Only what this PR touched.** Do not flag old code the diff did not change.
- **Skip what tooling enforces** (lint, formatter, type checker).
- The TypeScript-only items (`type` vs `interface`, enums, `Object.assign`) apply to TypeScript. The rest hold in any language.

Each item reads *what to look for* → *what to suggest*.

## Names

- A name that does not say what the thing is or does (`d`, `data`, `handle`, `temp`) → a name that does.
- The same idea called different things in one change (`user`, `account`, `customer`) → pick one word.
- Magic numbers and strings → a named constant or an enum that says why the value matters.
- Names that repeat their context (`user.userName`) → drop the repeat.
- Negative booleans and conditions (`isNotValid`, `if (!isNotReady)`) → state it positively.
- A long condition inline → a well-named variable or function.

## Functions

- Doing more than one thing, or mixing levels of detail → split, so each reads as one idea.
- More than two or three parameters, or the same few travelling together → an options object or a small type.
- A boolean flag parameter that switches behaviour → two functions.
- Default values done with `||` or `if` → a default parameter or destructuring default.
- Hidden side effects: mutating arguments, globals, or shared state, or doing something the name does not say → return a new value, or make the effect visible in the name.
- Type checks (`typeof`, `instanceof`) steering behaviour → a common interface or polymorphism.
- Long `if`/`switch` chains on a type, repeated in several places → one lookup or polymorphism.
- Copy-pasted logic in more than one place in the change → extract it, once it is clearly the same thing.
- Dead code, commented-out code, unused parameters → delete it. Version control remembers.
- Optimising by guesswork without a measurement → keep it simple until a profile says otherwise.

## Objects and classes

- Public mutable state that outsiders reach into → private or readonly members, and methods that keep it valid.
- Data changed in place when a new copy would do → prefer immutability (`readonly`, spread, `map`).
- A large class, or one that changes for several unrelated reasons → split by reason to change.
- A method using another object's data more than its own → move it to that object.
- Inheritance used only to reuse code, or a subclass that ignores most of what it inherits → composition.
- Depending on a concrete class where a small interface would do, which makes testing hard → depend on the interface and pass it in.
- A wide interface that forces implementers to stub methods → smaller interfaces.
- New behaviour added by editing a long conditional, when an extension point would do → open for extension.

## Errors and async

- Throwing or rejecting with a string or plain object → throw an `Error` (or a subclass).
- An empty `catch`, or one that only logs and carries on → handle it, rethrow it, or say why ignoring is safe.
- A promise nobody awaits or catches → await it or handle the rejection.
- Callback pyramids and long `.then` chains → `async`/`await`.
- Sequential `await` calls that do not depend on each other → `Promise.all`, when order does not matter.

## Tests

- One test checking several unrelated things → one concept per test.
- A test name that does not say what it proves → name it for the behaviour.
- Tests that depend on order, on a clock, the network, or shared state → make them fast, independent and repeatable.
- A bug fix with no test that fails without the fix.

## Comments and layout

- A comment explaining what unclear code does → make the code clear, keep comments for why.
- Journal comments, banners and position markers, stale or wrong comments → remove or fix.
- A `TODO` with no owner or issue → link an issue, or do it.
- Helpers far from their callers, or imports in no consistent order → only if the repo has a convention, otherwise skip.
