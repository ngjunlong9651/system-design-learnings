# Asynchronism and pre-computing, explained simply

**The core idea:** don't make someone wait for work they don't need to watch happen.

## A bubble tea shop

**Synchronous:** the cashier takes your order, makes the drink, serves you, and only then takes the next order. One 5-minute drink holds up the whole queue.

**Asynchronous:**
1. The cashier takes your order and gives you a **number** (10 seconds).
2. Your order goes on a **ticket rail**.
3. People in the back **make drinks from the rail**.
4. They **call your number** when it's ready.

The cashier is never stuck. If it gets busy, add another drink maker.

| Bubble tea shop | Software |
|---|---|
| Cashier | Web server answering the user |
| Ticket rail | **Message queue** (SQS, RabbitMQ, Kafka) |
| Drink makers | **Workers** |
| Your number | A job ID, or "we'll email you" |
| Calling your number | A notification or status update |

**Real example:** a YouTube upload says "processing" and lets you keep browsing while it converts the video in the background.

## The primer's two kinds

1. **Do it ahead of time (pre-computing):** brew a big pot at 8am because you know people will order it. A news site rebuilds its homepage once a minute instead of per visitor.
2. **Do it later (queues):** the ticket rail, for unpredictable work like emails, photo resizing, background payment processing.

## Trade-offs of queues

- **Not instant.** Fine for a video upload, not for a login.
- **More moving parts.** Queues and workers can break; handle failed or duplicate tickets.
- **The queue can overflow.** Use **back pressure**: when the queue is full, reply "busy, try again" (HTTP 503) instead of accepting work you can't do.

## Trade-offs of pre-computing

Pre-computing is a **bet on what people will want**:

1. **Stale answers.** Tea brewed at 8am is still served at 11am. A story breaking at 10:00:05 isn't on the homepage until the 10:01 rebuild. Rebuild more often for freshness, at the cost of more work.
2. **Wasted work.** Brew 50 mango teas, sell 10. Pre-building pages for 100 million users when 5 million log in wastes 95%. Pre-compute only what's popular or predictable.
3. **You must guess the question.** You can pre-brew the top 5 drinks, not "less sugar, oat milk, extra pearls, half ice". "Top 10 products" is easy; any user search is not.

| Pre-compute when... | Don't when... |
|---|---|
| Many people ask the same thing | Every request is different |
| Slightly old is fine | Must be exact now (balance, stock) |
| Building it is slow or expensive | It's cheap to build on the spot |

Good fits: home feeds, best-seller lists, daily reports, leaderboards.

**Pre-computing vs caching:** a cache makes the first person wait, then serves the saved answer. Pre-computing makes nobody wait, because it's built before anyone asks. Both risk staleness; pre-computing also risks wasted work.

## Say it in the interview

Queues:
> "This step is slow and the user doesn't need the result right away, so I'll put it on a queue and have workers process it. The user gets a fast reply. The cost is delay and extra parts, and I'd cap the queue size so a spike can't overwhelm us."

Pre-computing:
> "Reads far outnumber writes and everyone sees the same list, so I'd pre-compute it every few minutes. Users get it instantly. The cost is that it can be a few minutes stale and we do work even when nobody looks, which is fine for a best-sellers list but not for stock levels."

## Quick test

Sync or async? 1. Paying for an order. 2. Sending a receipt email. 3. Generating a monthly report. 4. Checking a password.

<details><summary>Answers</summary>

1. Sync. 2. Async. 3. Async. 4. Sync. (The user needs payment and password answers now.)
</details>
