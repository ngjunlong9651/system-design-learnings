# 05 · Trade-offs and practice

## Name both sides
| Choice | You gain | You pay |
|---|---|---|
| Cache | Latency, less DB load | Staleness, invalidation |
| Read replicas | Read throughput | Replication lag |
| Sharding | Write throughput, size | Joins, hot keys, rebalancing |
| NoSQL | Scale, flexible schema | Joins, ad hoc queries |
| Queue | Smooth spikes, fast replies | Delay, more parts |
| Microservices | Independent deploys and scaling | Ops and network cost |
| Eventual consistency | Availability | Stale reads |

Template: "I'd use X because of Y in our numbers. The cost is Z, which is fine here because W."

## Practice routine
- Four problems: Pastebin / Bit.ly, scaling on AWS, Twitter timeline (fan-out on write vs read), a GenAI assistant on AWS.
- 45 minutes each, out loud: 8 requirements, 10 high level, 15 deep dive, 12 scale and trade-offs.
- Draw on a blank page first; compare with the primer's solution afterwards.
- After each run, write down the one trade-off you forgot to mention.
- Use the primer's Anki flashcards for numbers and terms.
