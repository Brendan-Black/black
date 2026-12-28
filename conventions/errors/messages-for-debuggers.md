# Write error messages for the person debugging

Say what was being attempted, with which input, and what was expected instead.

`"Invalid state"` tells them nothing; `"cannot ship order 4471: status is CANCELLED, expected PAID"` tells them where
to look.

- **Say only what you checked.** "No other copy exists" needs a search that finished. "Found no other copy in the
  archive" is what you know.
- **Run the command you suggest.** People paste what an error tells them to, on the day something is already wrong. A
  test runs it in the state the message is about, and checks that it helps and that nothing is lost. The same goes for
  the examples in a manual.

Keep secrets and personal data out ([secrets](../../correctness/values/secrets-in-logs.md)).
