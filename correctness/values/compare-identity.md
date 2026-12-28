# Compare the thing, not its name

Two names can lead to one thing, and one name to different things at different times. When being wrong would cost
something, compare identity: the record's ID, the open file's own identity, the canonical form its owner defines.
Comparing names is fine for display, and where one party hands out the names and never reuses them.

- **Paths.** A link, a mount, `..`, or another spelling reaches the same file. Ask the file system whether two paths are
  the same file; don't compare the text.
- **Folding.** Case and accents fold by the rules of whoever owns the names, and those differ between file systems, mail
  servers, and databases. Fold as the owner does or not at all: a folding of your own merges two things that were apart.
- **Names that get reused.** A process ID, a lock file, a temporary name: what has that name now may not be what you
  recorded. Keep something that can't recur beside it.

The expensive mistakes are the ones before a delete. "Is this copy a different one?" answered by name can remove the
only copy ([don't destroy](../errors/dont-destroy.md)).

Test it with a second name for the same thing.
