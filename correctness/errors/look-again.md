# Look again at the moment you act

What you read may have changed by the time you act on it. Take the lock before the read the decision rests on, or make
the check and the change one step. Where neither can be had, look again right before acting, and stop if it isn't what
you judged. A value nobody else can change needs none of this.

```
if (stock.count(sku) > 0) { stock.take(sku) }   // two callers both see 1
if (!stock.takeOne(sku)) { return SoldOut }     // one step: the store decides
```

- **Lock, then read.** A lock taken after the read protects a decision that is already out of date.
- **Prefer a step that can't replace.** Create the file as new, insert under a unique key, update where the version is
  still 7. The loser gets an error instead of the winner's data.
- **Compare with what you judged, not only that something is there.** The file at that path may be a different one.
- **Read each fact once.** Open the file and ask the open handle for its size; don't ask the path twice. Two reads can
  give two answers, and an item that moves between two lists while you read them is in neither.
- **Say what is left.** Looking again narrows the gap and doesn't close it. Where a loss would matter and the gap can't
  be closed, keep a copy of what you replace, and say so in a comment.

Test it by making the change in between: a hook, or a [pseudo](../../conventions/testing/pseudos.md) that alters the
data at that point. Two threads and luck prove little.
