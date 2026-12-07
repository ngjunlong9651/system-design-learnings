# Caching, explained simply

**The core idea:** keep a copy of something you need often somewhere close and fast, so you don't fetch it from far away every time.

## Your school locker

Your textbooks live at home. Walking home for one every time would be slow, so you keep the daily ones **in your locker**.
- **Locker = cache:** small, close, fast.
- **Home shelf = database:** holds everything, but far and slow.
- Book in the locker? **Cache hit.** Not there, so you go home? **Cache miss**, then you put it in the locker for next time.

## In software

The database reads from disk (slow). A cache like **Redis** or **Memcached** keeps data in memory, about **100× faster**.

**Example:** a celebrity's Instagram profile gets millions of views. Without a cache, the database answers the same question millions of times. With one, it answers once and the cache serves everyone else.

## Where caches live (closest to the user first)

| Where | Example | Like... |
|---|---|---|
| Browser | Images from a site you visited yesterday | Notes in your pocket |
| CDN | Videos on servers near you | A neighbourhood library branch |
| Web server / app | Saved results in Redis | Your locker |
| Database | Its own memory of recent queries | The librarian remembering where things are |

Closer is faster, but harder to update.

## The big problem: stale data

The school changes the timetable, but the copy in your locker is now wrong. **When the real data changes, how does the cache find out?**

| Strategy | How it works | Catch |
|---|---|---|
| **Cache-aside** (most common) | Check cache; on a miss, read the DB and save to cache | First request slow; can go stale |
| **Write-through** | Every update goes to cache and DB together | Slower writes; caches things nobody reads |
| **Write-behind** | Update cache now, save to DB later | Data **lost** if the cache crashes first |
| **Refresh-ahead** | Refresh popular items before they expire | Wasted work if you guess wrong |

Safety net: a **TTL (time to live)**. Every item expires after, say, 5 minutes, so stale data is at most 5 minutes old.

## The other problem: the locker is small

Memory is expensive, so when the cache is full it evicts something. Usually **LRU (least recently used)**: the book you haven't opened all term goes first.

## When caching helps

| Good for | Bad for |
|---|---|
| Read far more than changed (profiles, product pages) | Data that changes constantly |
| Same thing requested by many | Must be exactly right (bank balance, seats left) |
| Expensive to build (slow queries) | Things asked for only once |

## Say it in the interview

> "Reads outnumber writes about 100 to 1, so I'd put a Redis cache in front of the database using cache-aside with a TTL of a few minutes. That takes most of the load off the database and cuts response time. The cost is that data can be a few minutes stale, which is fine for product pages, but I wouldn't cache stock levels or payments."

## Quick test

Cache it or not? 1. A YouTube video's title. 2. Your bank balance. 3. A celebrity's profile picture. 4. A one-time login code.

<details><summary>Answers</summary>

1. Cache. 2. Don't (must be exact). 3. Cache. 4. Don't (used once).
</details>
