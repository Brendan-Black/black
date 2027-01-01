# Memory safety doesn't rest on people

Don't write code whose memory safety the language can't check: raw pointers, unchecked casts, calls into native code.
It stops at the hardware. Where such code is the way to use what the processor or a device offers directly, it is
allowed, if its reason is written down and its gain is measured.

A mistake in unchecked code doesn't fail where it is made. It overwrites something else, and shows up later, in
another place, or as somebody's way in. A compiler that checks every line is worth more than the speed that is usually
offered in exchange, and most of that speed can be had by writing the safe code better.

The hardware is different: no safe code reaches an instruction that the language doesn't offer safely. Hashing with the
processor's own instructions can be several times as fast as the best safe code. So use them, and make the exception
one that a reader can check:

- **Say why it is there, and why it is sound.** What the hardware gives, and what has to hold for the code to be
  correct.
- **Measure.** The gain over the safe code is a number, written where the next reader finds it. Without one, the safe
  code stays.
- **Keep it small.** Only the lines that need it, in one place, behind a function that is safe to call with any input.
- **Put it behind a seam.** The safe code is one implementation, the hardware another, and one place picks between them
  ([interfaces at seams](../../conventions/design/seams.md)). The callers know neither, and the next processor is one more
  implementation, not one more branch in every caller.
- **Ask the processor when the program runs.** Not what the machine that built it could do.
- **Keep the safe way, and test both.** It is what runs on every other machine, and the two must agree: the same
  tests, run for each implementation
  ([where the expected answer comes from](../../conventions/testing/independent-answers.md)). On a machine with
  the hardware nothing calls the safe way any more, so a test has to.

"It is faster" alone is no reason: skipping a bounds check uses no hardware that safe code doesn't.
