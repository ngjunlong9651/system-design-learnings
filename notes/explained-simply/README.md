# Explained simply

Plain-language explanations of the primer's core ideas, written as if for a 16-year-old. Each one has an everyday analogy, the software version, the design choices it affects, the trade-off, a line to say in the interview, and a quick self-test.

Read them in this order (the same order as the primer's trade-offs, then foundations):

| # | Topic | The one-line idea | Deck slides |
|---|---|---|---|
| 1 | [Performance vs scalability](01-performance-vs-scalability.md) | Slow for one user, or slow only when lots of users arrive? | 6, 11 |
| 2 | [Latency vs throughput](02-latency-vs-throughput.md) | How long one thing takes vs how many things per second | 11, 32 |
| 3 | [CAP theorem](03-cap-theorem.md) | When the network breaks, be correct or always answer | 12 to 15 |
| 4 | [Caching](04-caching.md) | Keep a copy of popular data somewhere close and fast | 9, 24, 25 |
| 5 | [Asynchronism and pre-computing](05-asynchronism.md) | Don't make people wait for work they don't need to watch | 10, 26 |

How to use them: read one, close it, then explain it out loud in two sentences plus one trade-off. If you can't, read it again.
