# Latency vs throughput, explained simply

**The primer's definitions:**
- **Latency:** how long it takes to do **one** thing.
- **Throughput:** how many things you can do **per second**.

The primer's rule: **aim for maximal throughput with acceptable latency.**

## A highway

Cars driving from Jurong to Changi.
- **Latency** = how long **one car** takes. Say, 40 minutes.
- **Throughput** = how many cars **arrive per hour**. Say, 6,000.

**Adding lanes** raises throughput, but each car still takes 40 minutes. **Raising the speed limit** lowers latency, but a one-lane road still fits only so many cars.

## A bus vs a sports car

| | Sports car | Bus |
|---|---|---|
| Trip time for one person | 30 min (**low latency**) | 50 min, with stops (**higher latency**) |
| People moved per trip | 2 | 80 (**high throughput**) |

## In software

| | Latency | Throughput |
|---|---|---|
| Question | "How long did my click take?" | "How many requests can we handle per second?" |
| Measured in | Milliseconds | Requests per second (QPS) |
| Who feels it | Each user | The business at peak |

## Design choices

**Lower latency:** cache (memory is about 100× faster than disk), CDN (Singapore to the US round trip is about 150 ms; a nearby CDN server is a few ms), indexes, fewer hops.

**Higher throughput:** more servers + load balancer, read replicas and sharding, queues and workers, batching.

## The trade-off: batching

Batching gives up latency to gain throughput. A school bus that leaves only when full is efficient, but the first student waits 15 minutes. In software, writing 1,000 log lines at once is far more efficient than one at a time, but each line waits a bit before it's saved.

| Situation | Care most about | Why |
|---|---|---|
| Search, login, checkout | **Latency** | A person is waiting |
| Nightly reports, logs, 1 million emails | **Throughput** | Total volume matters |
| Video streaming | **Both** | Must start fast and keep flowing |

## When they fight

As a system nears its throughput limit, **latency shoots up** because requests queue (the canteen at noon). That's why servers are kept around **60 to 70% busy**, not 100%.

## Bonus: p99

Averages hide pain. **p99 latency** means "99% of requests finish within X ms". The slowest 1% are often the customers with the biggest carts.

## Say it in the interview

> "For the checkout path, latency matters, so I'd keep it synchronous, cache the product data and target p99 under 200 ms. For order confirmation emails and analytics, throughput matters more, so I'd push them onto a queue and process them in batches. Batching adds some delay per item, but nobody is waiting on it."

## Quick test

1. "Our page takes 3 seconds to load." Latency or throughput?
2. "We can only process 500 orders a second, but 11.11 needs 5,000."
3. "We switched to sending emails in batches of 1,000." What did it improve, and what did it cost?

<details><summary>Answers</summary>

1. Latency. 2. Throughput. 3. Improved throughput, cost a little latency.
</details>
