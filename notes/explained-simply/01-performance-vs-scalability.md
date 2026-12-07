# Performance vs scalability, explained simply

**The primer's one-line test:**
- **Performance problem:** the system is **slow even for one user**.
- **Scalability problem:** the system is **fast for one user, but slow when lots of people use it**.

## A school canteen

**Performance problem:** the chicken rice uncle takes 10 minutes per plate even when you're the only person there. He's just slow.

**Scalability problem:** he makes a plate in 1 minute. Great at 10am. At lunch, 300 students show up and the queue is 45 minutes long. He's fast, but **one stall can't handle the crowd**.

| Problem | Canteen fix | Software fix |
|---|---|---|
| Performance (slow for one) | Better recipe, prep ingredients beforehand | Faster code, better algorithm, database index, caching a slow query |
| Scalability (slow for many) | Open more stalls, add a second queue | More servers, load balancer, splitting the database, queues |

## What "scalable" really means

The primer's definition: a system is scalable if **adding resources gives you a proportional increase in performance**.

- Open a 2nd stall and serve twice as many students: **scalable**.
- Open a 2nd stall but both share one rice cooker, so you serve only 10% more: **not scalable**. The rice cooker is the **bottleneck**.

In software, the shared rice cooker is usually **the database**.

## Two ways to scale

| | Scale up (vertical) | Scale out (horizontal) |
|---|---|---|
| Canteen | Hire a faster chef with a bigger wok | Open more stalls |
| Software | Buy a bigger server (more CPU, RAM) | Add more normal servers behind a load balancer |
| Good | Simple, no code changes | Almost no ceiling; one server dying doesn't take everything down |
| Bad | There's a maximum size; expensive; single point of failure | More complex; servers must be **stateless** |

## How this affects design choices

1. **Diagnose first.** Slow for everyone all the time, or only at peak? That tells you which toolbox to use.
2. **Performance fixes:** indexes, caching, better queries or algorithms, a CDN.
3. **Scalability fixes:** stateless servers + load balancer, read replicas, sharding, queues.

## The trade-off

Scaling out isn't free, and it can make each request a bit **slower**:
- Every extra hop (load balancer, cache, another service) adds milliseconds.
- More machines means more things to break, monitor and keep in sync.
- Splitting data makes some queries harder.

For a small app, one well-tuned server is often the right answer. Scale **when the numbers say so**.

## Say it in the interview

> "First I'd check whether it's slow for a single user or only under load. If it's single-user, that's performance, so I'd look at indexes, query plans and caching. If it's fast alone but degrades at peak, that's scalability, so I'd make the app servers stateless behind a load balancer, add read replicas, and move slow work to a queue. Scaling out adds latency per hop and operational complexity, so I'd only add each piece when the numbers show a bottleneck."

## Quick test

Performance or scalability problem?
1. The search page takes 8 seconds even at 3am.
2. Checkout works fine all year, then crashes on 11.11.
3. Adding a 2nd server didn't help because both wait on the same database.

<details><summary>Answers</summary>

1. Performance. 2. Scalability. 3. Scalability, and the database is the bottleneck.
</details>
