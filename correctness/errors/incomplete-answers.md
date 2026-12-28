# An incomplete answer says so

When part of the work was skipped, failed, or never looked at, the result says that, in its type. "Nothing found" after
half a search is a wrong answer, and so is "done" when one item of ten was left out. Where the caller asked for a
sample or a first page, the part is the whole answer.

[Don't swallow errors](dont-swallow.md) is about the error you caught. This is about what you say afterwards.

- **Return what is missing beside what was found:** `Report(orders, unreadable: [4471])`, not a shorter list.
- **"Couldn't tell" is a third answer.** A yes-or-no check that can fail has three outcomes. Folding the third into "no"
  lets an outage look like an absence.
- **One bad item doesn't end the batch in silence.** Carry on or stop, but the final status counts it, and a program's
  exit code does too.
- **Ask whether it is complete before you act on what is absent.** Deleting whatever a list doesn't mention needs a
  whole list ([don't destroy](dont-destroy.md)).

Test it with one item in the middle that can't be read, and check what the caller is told.
