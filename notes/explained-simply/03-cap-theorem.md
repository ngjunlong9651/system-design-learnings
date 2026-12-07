# The CAP theorem, explained simply

**The primer's version:** when your data is spread across several computers, you can only have **two out of three**:
- **C, Consistency:** everyone sees the **latest** data, or gets an error.
- **A, Availability:** everyone **always gets an answer**, even if it might be old.
- **P, Partition tolerance:** the system keeps working **when the network between the computers breaks**.

## Two cinema counters

A cinema has two ticket counters, **North** and **South**, each with its own computer, syncing bookings over a cable. You book seat **F7** at North; North tells South; South marks F7 taken.

Then **someone trips over the cable**. That broken connection is a **partition**. A customer asks South for F7. South doesn't know North sold it 30 seconds ago:

| Choice | What South does | Result |
|---|---|---|
| **Consistency (CP)** | "Sorry, I can't confirm seats right now." | No double-booking, but **no ticket** (not available) |
| **Availability (AP)** | "Sure, here's F7!" | Customer happy, but **two people hold F7** (not consistent) |

South can't answer right now **and** be sure it's correct, because it can't reach North. That's the whole theorem.

## Why "pick two" is really "pick one"

Networks **always** break eventually, so you can't skip P. The real choice is:

> **When the network breaks, do I want to be correct (CP) or always answer (AP)?**

| | **CP: correct or nothing** | **AP: always answer, maybe old** |
|---|---|---|
| When the network breaks | Error or timeout | Returns the data it has |
| Good for | Money, stock, seat booking, passwords | Likes, view counts, feeds, reviews, shopping carts |
| Why | A wrong answer costs money or trust | Slightly old is harmless; being down is worse |
| Examples | Traditional SQL setups, HBase, ZooKeeper | DynamoDB (default), Cassandra, CouchDB |

- **Bank ATM** that can't reach the bank shows "service unavailable": **CP**.
- **Instagram likes** differing by a few for a few seconds: **AP**.
- **Amazon's shopping cart**: famously **AP**; let you add to cart during an outage and fix mix-ups later.

## Three levels of consistency

| Level | Meaning | Example |
|---|---|---|
| **Strong** | After a write, every read sees it immediately | Bank transfers, file systems |
| **Eventual** | Reads **will** see it, usually within milliseconds or seconds | Email, DNS, social posts, DynamoDB default |
| **Weak** | Reads **might** see it | Video calls, live games |

Eventual consistency is like a group chat when your phone is offline: the messages arrive when you reconnect.

## Availability: the "nines"

| Availability | Downtime per year |
|---|---|
| 99.9% | about 8 h 45 min |
| 99.99% | about 52 min |
| 99.999% | about 5 min |

You raise availability with **fail-over** (a backup takes over) and **replication** (copies on several machines). Replication is exactly what creates the CAP problem: copies can disagree when the network breaks.

## A common mistake

CAP **only matters during a partition**. When the network is healthy, a good system can be both consistent and available. CAP is about what you sacrifice when things go wrong.

## Say it in the interview

> "Networks fail, so I have to tolerate partitions. The real question is what happens when they do. For the payment and inventory service I'd choose consistency: better to reject an order than oversell stock. For product reviews and recommendations I'd choose availability with eventual consistency: a review showing up a few seconds late is fine, but the page being down loses sales."

Key move: **different parts of the same system can make different CAP choices.**

## Quick test

CP or AP? 1. Booking the last seat on a flight. 2. A TikTok view count. 3. Your Grab wallet balance. 4. A friend's new profile picture.

<details><summary>Answers</summary>

1. CP. 2. AP. 3. CP. 4. AP.
</details>
