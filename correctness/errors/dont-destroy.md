# Don't destroy what you can't recreate

Before deleting or overwriting something, know that it is yours to lose: your code made it, it is kept somewhere else,
or whoever owns it asked for exactly this. When you can't tell, stop and say what is in the way.

[Leave nothing half-done](nothing-half-done.md) is about an operation that fails partway. This is about one that
succeeds, and takes something with it that nobody meant to give up. Nothing errors, so the first report comes from the
person whose work is gone.

- **Look at what is there, not at what should be.** A path your code is about to write may hold a file it never made.
  Create it as new, so that a file already there is an error, or compare it with what you last knew before replacing
  it.
- **Read the request narrowly.** "Discard my changes" gives up edits to the files you track. It says nothing about the
  untracked file that happens to be in the way.
- **Save first, then remove.** Where the content might be wanted, the copy is complete and flushed to disk before the
  original goes.
- **Clean up only what you can prove is yours.** A name you generated and recorded is proof. A name that matches a
  pattern is a guess.

A cache, a build directory, a temporary file your own run made: these can be recreated, and need none of this care.

Test it by what is left. Put something in the way that the operation has no business touching, run it, and check that
it is still there ([where the expected answer comes from](../../conventions/testing/independent-answers.md)).
