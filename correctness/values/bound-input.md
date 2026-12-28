# Everything from outside has a limit

Whatever someone else controls, they can make enormous. Each read, collection, loop, and recursion fed from outside
[the edge](../../definitions/boundary.md) has a limit with a name, and going past it is an ordinary error. Input its own
user made on their own machine, for their own use, may only need the limit that keeps the program from falling over.

- **Every dimension.** Bytes, count, nesting depth, and time. A small request can ask for a large answer: compressed
  data, a range of dates, one ID repeated a million times.
- **Check before allocating.** A length field is a claim. Reserve for what has arrived, not for what was announced.
- **Bound the total too.** Fifty requests, each inside its own limit, can still take all the memory. Limit each one,
  and all of them together.
- **Mind the shape of the work.** A loop inside a loop over the same input is fine at a hundred items, and an outage at
  a million.
- **Waiting is a dimension.** A read from a network, a pipe, or another program has a deadline, and can be stopped.
- **Say the limit in the error:** what it is, what arrived, and how to raise it if that is allowed.

Test at the limit and one past it. For memory, run the largest input you allow under a memory cap; reading the code for
it misses the copy nobody thought of.
