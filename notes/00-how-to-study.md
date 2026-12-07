# 00 · How to study (the primer's own path)

## You don't need to know everything
What you get asked depends on your experience, background, role, company and luck. Start broad, then go deeper in a few areas.

| What to do | Short timeline | Medium | Long |
|---|---|---|---|
| Read the system design topics for a broad picture | Yes | Yes | Yes |
| Review how to approach a design question | Yes | Yes | Yes |
| Read a few engineering blogs of your target company | Yes | Yes | Yes |
| Read a few real-world architectures | Yes | Yes | Yes |
| Work through design questions with solutions | Some | Many | Most |

## The five steps, in order
1. **Watch** the Harvard scalability lecture (David Malan): vertical and horizontal scaling, caching, load balancing, database replication, database partitioning.
2. **Read** "Scalability for Dummies" (linked from the primer): clones, databases, caches, asynchronism.
3. **Learn the three trade-offs:** performance vs scalability, latency vs throughput, availability vs consistency (CAP).
4. **Learn the topics** in the primer's order: DNS, CDN, load balancer, reverse proxy, application layer, database, cache, asynchronism, communication, security.
5. **Practise:** the four-step approach, then the solved questions (Pastebin, scaling on AWS, Twitter timeline, web crawler, Amazon sales rank...).

## Foundations in one paragraph each
- **One server:** every system starts as one box running web, app and database. It runs out of capacity, it is a single point of failure, and everything competes for resources.
- **Scale up vs out:** a bigger box is simple but has a ceiling and is still one point of failure. More boxes behind a load balancer is cheaper and survives failures, but servers must be stateless.
- **Clones:** every server runs the same code and keeps no user data locally. Sessions go to a shared store (Redis or a database).
- **Databases:** once the web tier scales, the database is the bottleneck. Replicate for reads, partition by function or key, denormalize or move suitable data to NoSQL.
- **Caches:** keep hot data in memory (about 100× faster than disk). Cache whole objects, not raw queries.
- **Asynchronism:** pre-compute predictable work ahead of time, or put slow work on a queue and let workers finish it.

## A five-session plan (about 70 minutes each)
| Session | Study | You can explain... |
|---|---|---|
| 1 | Lecture + article | How one server grows into many |
| 2 | Trade-offs, CAP, availability | Why you can't have everything |
| 3 | DNS, CDN, load balancer, proxy, app layer | How a request reaches your code |
| 4 | Databases, caches, async, communication, security | Where data lives and how it moves |
| 5 | Approach + practice | A full design in 45 minutes |

Test after each session: explain each topic out loud in two sentences plus one trade-off.
