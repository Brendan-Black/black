# The expected answer comes from somewhere other than the code

A test compares two answers, and is worth as much as their independence. Take the expected one from something that
doesn't share the code's mistakes: a published standard, a reference program, an example worked by hand, a property
that must hold whatever the answer is.

When one reading of the requirements produces both the code and its tests, their agreement says only that the reading
was consistent. If it was wrong, the tests now defend the mistake. This is likeliest when one author, person or
assistant, writes both in one sitting.

- **Don't paste the output in.** Running the code and recording what it said as the expected value tests that it hasn't
  changed, not that it was right. Work out the answer first, or check the recorded one against something else.
- **Compare with the real thing where there is one.** An older implementation, another library, the program you are
  replacing. Feed both the same inputs, random ones included, and look at every difference.
- **The real thing has bugs too.** Where you copied its mistake, the two agree, and the comparison is silent. Assert a
  property beside it, first of all that nothing of the user's is lost.
- **Where there is nothing to compare with, assert a property.** What was encoded decodes to itself; sorting keeps every
  element; after a crash at any step, each file is either the old one or the new one.
- **Say where a surprising value came from**, in a comment: the section of the standard, the version of the reference
  program.

Most tests need no ceremony for this. `total([2, 3]) == 5` was worked by hand. The rule earns its keep where the right
answer isn't obvious, and where being wrong is expensive.

A comparison with something outside your code may be slow, or need a program a test can't bring along. Then it runs
beside the [smoke tests](self-contained.md), and what it finds becomes [one more test
case](../../philosophy/every-bug-a-test.md) inside [the gate](fast-gate.md).
