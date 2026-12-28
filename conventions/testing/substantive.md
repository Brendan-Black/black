# A test can fail for a reason you care about

Before keeping a test, name the bug that would turn it red. If you can't, it tests nothing, and it isn't
[hermetic](../../definitions/hermetic.md) however self-contained it is. A test that can't fail, or only repeats another,
gets deleted: it is cost with no return, and removing it is an improvement. A test that didn't run says so: a
[skip](#a-skip-is-not-a-pass) is never reported as a pass. In inherited code, whether you are sure enough of a test's
purpose to delete it is [judgement](../../philosophy/judgement.md).

Naming the bug is a claim; seeing it caught is proof. Where a miss would be expensive (security, money, lost data), put
the bug in, watch the test go red, and take it out again. A test that runs random inputs, or stops the program at random
moments, counts how often it reached the case it is there for, and fails if that is never.

The usual tests that check nothing:

- **Asserting a stand-in returned what the test told it to.** Script a lookup to return `42`, call through, assert
  `42`. It passes whatever the code in between does. A [pseudo](pseudos.md) earns its keep when the assertion is on
  what your code did with the answer.
- **A getter, or a constructor that assigns a field.** There is no logic to be wrong. A constructor that validates is
  different: test what it rejects.
- **What the type already proves.** A `Sku` can't be invalid once it exists ([make the type
  say it](../../philosophy/make-the-type-say-it.md)), so a test that callers reject a bad `Sku` re-proves the
  compiler. Test the `Sku` constructor once, and stop there.
- **A third-party library's behaviour.** That the JSON parser parses JSON is its authors' test. Test what your code
  does with the result, and the [failure path](../errors/test-the-failure-path.md) when it can't.

Coverage says which lines ran, not what was checked. A test with no assertions raises it as well as a good one, so it
is a map of what nothing touches, not a target.

A regression case from a reported bug stays, however simple it looks: it fails for the reason somebody once cared
about ([every bug becomes one more test case](../../philosophy/every-bug-a-test.md)).

## A skip is not a pass

A test that finds its tool missing and returns early is green, and has checked nothing. Nobody hears of it, and the
suite can stay that way for years.

- **A missing tool fails the test.** The failure names the tool. Skipping is for someone who knows the tool isn't there
  and says so beforehand, by a setting that names what may be skipped.
- **Something other than the code under test decides.** Ask the tool itself, before the test begins: is it installed, is
  it the version the test needs? A test that skips when the code it tests returns "not supported" skips on the day
  that answer becomes the bug.
- **Every skip is seen.** The run counts it as a skip and gives the reason, or prints it where a passing run shows it.

Better than any skip is a test that [brings what it needs](self-contained.md).
