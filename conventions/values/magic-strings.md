# Name magic strings

If a [magic string](../../definitions/magic-string.md) appears more than once, name it: an enum, or a constant.
A string used once needs no name, and neither does a wire value handled in one place. Prose and test data aren't magic
strings.

`status == "SHIPPED"` in one place and `status = "SHIPED"` in another compiles, runs, and is wrong forever. A typo in
a literal isn't a compile error, isn't a test failure unless that exact path was tested, and isn't a search hit. With
a name, typos fail to compile, "find usages" finds every use, and a rename changes them all.

## Enum or constant?

- **Closed set that travels: an enum.** Statuses, roles, event types, error codes: anything whose legal values you
  could list today, and which is stored, passed around, or switched on in more than one place. Illegal values can't
  be written, and matching is exhaustive ([expected failures](../errors/expected-failures.md)).
- **Open set: constants.** Header names, config keys, metric names, query parameter names: fixed strings, but not a
  set you would switch on. Group them by concept, near the code that owns the concept (`Headers`, `ConfigKeys`,
  `MetricNames`). A project-wide `Constants` becomes a junk drawer every module depends on.

## What doesn't count

- **Strings used once.** Already as findable as it gets. Name it at the second use, or earlier if that reads better.
- **Wire values handled in one place.** A protocol's action names, dispatched by one match whose default arm rejects
  the rest, can stay literals. Outside input needs that default arm anyway, so an enum adds a lookup and buys no
  exhaustiveness. `"GET /description.xml" =>` also says what it matches, which a concatenation of constants doesn't.
  Written a second time, even in the same place, it is a repeat to the build: name it, or widen the proximity there.
- **Prose.** Log messages, error messages, and UI copy are text for people. A value embedded in them, such as an error
  code, still counts.
- **Test data.** `"John Smith"` in a fixture is data. Expected values that mirror a production constant should
  reference it, or the test keeps passing after the production value changes. A value that is stored or crosses the
  wire is the other way round: it is a contract with data and systems that already exist, so one test spells it out,
  and changing the constant breaks that test.

## One concept, one constant

A private `HOME` in each of sixteen files is the same string written sixteen times, with a name on each copy. A typo in
one still compiles, and a rename still misses the rest. Define it once, in the module that owns the concept, visible
to those who use it.

Across the projects of one build it is less plain. If one of them already owns the concept and the others depend on it,
use its constant. If none does, weigh a new dependency against a second copy; a fact many projects rely on earns an
owner.

## Two concepts, one spelling

Name each concept, even when the values match: `SAY_TEXT_FILE` and `ESPEAK_TEXT_FILE` are both `"-f"`. Don't merge
them to save a line or quiet the build: one constant for two concepts is a worse bug than the literal was. When
the build reports a literal beside a constant of the same value, check what that constant names before using it: the
build sees the spelling, not the concept.

## What the build checks

The build fails on a string value written twice in a project's non-test code, and on a constant defined twice with the
same name and value; between the projects of one build, that is a warning. It can't read prose or tell two concepts
apart, so it leaves out messages and text with whitespace, and it reports two concepts that share a spelling as one.
What it counts is defined once, in
[magic-strings-check](../../reference/magic-strings-check.md), and not repeated here.

The settings (levels, whitespace, proximity) can change for a project or any part of it, down to a single module or
package: code that predates the rule [comes first](../../philosophy/consistency.md). How is in each language's
README.
