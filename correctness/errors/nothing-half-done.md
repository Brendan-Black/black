# Leave nothing half-done

A failure partway through an operation should leave the system as it was, not somewhere in between. Being killed and
running out of disk are failures too. Where that can't be had, as across services, leave it in a state a retry
completes.

Use transactions where you have them. Where you don't, build the complete result first and commit it in one step
(write a temporary file, then rename it over the original). Operations that cross service boundaries can't be undone
as one, so make them safe to retry.

The rename is one step, but it has effects of its own:

- **It replaces whatever is there now**, which may have changed while you were writing. [Look
  again](look-again.md) right before it, or use a step that refuses to replace where nothing should be there.
- **It brings a new file.** The old one's permissions, owner, and links aren't carried over. Set what matters on the
  temporary file first.
- **It is for ordinary files.** A pipe or a device is written to directly; a rename would put a file in its place.
- **It vouches for nothing before it.** Check every write and the flush. One that failed is final: throw the temporary
  file away and start over, because a second flush can report success for data that is already lost.

And for the operation around it:

- **Arrange the clean-up before you make the thing**, or a stop between the two leaves it behind.
- **Assume a kill can skip your clean-up.** A leftover must be harmless and recognisable, so that the next run can
  remove it, or say what it is and how to go on.
- **Don't drop a step quietly.** An operation that stops for help and is resumed does what is left, or says what it left
  out.

Test it by stopping it: at each step, with an error, with a kill, and with a full disk.
