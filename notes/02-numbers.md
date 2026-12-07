# 02 · Numbers to estimate with

## Conversion guide
| Per second | Per month |
|---|---|
| 1 second | ~2.5 million seconds |
| 1 request/s | 2.5 million requests |
| 40 requests/s | 100 million requests |
| 400 requests/s | 1 billion requests |

Worked (Pastebin): 10M writes and 100M reads a month at ~1.27 KB per paste gives about 4 writes/s, 40 reads/s, 12.7 GB of new data a month, ~450 GB and 360M short links in 3 years. Plan for peaks a few times the average.

## Latency numbers
| Operation | Time | Rule of thumb |
|---|---|---|
| L1 cache reference | 0.5 ns | |
| Main memory reference | 100 ns | 200× L1 |
| Read 1 MB sequentially from memory | 250 µs | ~4 GB/s |
| Round trip in the same data centre | 500 µs | ~2,000 per second |
| Read 1 MB sequentially from SSD | 1 ms | ~1 GB/s, 4× memory |
| Disk seek | 10 ms | 20× a DC round trip |
| Read 1 MB sequentially from disk | 30 ms | 120× memory |
| Packet California → Netherlands → California | 150 ms | 6 to 7 world round trips a second |

The absolute numbers are old; the ratios are what to remember.

## Availability in nines
| Availability | Downtime per year | Per month | Per day |
|---|---|---|---|
| 99.9% (three nines) | 8h 45m 57s | 43m 49.7s | 1m 26.4s |
| 99.99% (four nines) | 52m 35.7s | 4m 23s | 8.6s |

- **In sequence:** `A_total = A1 × A2`. Two 99.9% parts give 99.8%.
- **In parallel:** `A_total = 1 − (1 − A1)(1 − A2)`. Two 99.9% parts give 99.9999%.

Every component you chain lowers availability; every redundant copy raises it.
