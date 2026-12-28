# Every bug becomes one more test case

You won't think of every edge case. When someone finds the one you missed, **reproducing it should be as quick as
adding that exact input to a list.**

The fixtures, seed data, and pseudos already exist. Add the case, watch it fail, fix the code, and leave the case in
as a regression test, with a comment saying where it came from:

```
"alice+tag@example.com",            // reported in production, 2026-03: plus-addressing was rejected
"Robert'); DROP TABLE Students;--", // https://xkcd.com/327/
```

Once [little Bobby Tables](https://xkcd.com/327/) has visited, he gets a line too.

An outside-world case ("the payment provider returned a 200 with an empty body") is one more canned response for a
pseudo.

**Then look for its relatives.** Search for every other place that makes the same decision; a rule built in three places
is seldom wrong in one. Better than mending three is leaving one that the others call ([Package-Oriented
Programming](package-oriented.md)).

**A fix is new code.** It was written in a hurry, about one input. Review it for what else it changed, as you would any
other change, and more carefully where it touches data someone could lose.

If reproducing a reported bug takes a day of setup or a live environment, the test infrastructure isn't finished,
however good the coverage looks.
