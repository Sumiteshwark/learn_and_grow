**Last Updated:** December 2026
**Author:** SUMITESHWAR KUMAR

---

# 🔢 System Design Numbers — Estimation Cheat Sheet

The numbers for back-of-the-envelope estimation in system design: what to assume about the users, what one machine can do, how to turn both into a design, and three complete examples at the end.

> **How to use this:** learn the ten numbers in section 2 by heart. Use the rest as reference, and work through the examples with pen and paper before reading the answers.

## Table of Contents

1. [Two kinds of numbers](#1-two-kinds-of-numbers)
2. [The ten numbers to remember](#2-the-ten-numbers-to-remember)
3. [Units: time, size and count](#3-units-time-size-and-count)
4. [Assumptions about the users](#4-assumptions-about-the-users)
5. [Reads and writes by type of app](#5-reads-and-writes-by-type-of-app)
6. [Sizes of common things](#6-sizes-of-common-things)
7. [What one machine can do](#7-what-one-machine-can-do)
8. [Speed](#8-speed)
9. [Availability](#9-availability)
10. [Product limits and prices](#10-product-limits-and-prices)
11. [Maths shortcuts and formulas](#11-maths-shortcuts-and-formulas)
12. [From a number to a decision](#12-from-a-number-to-a-decision)
13. [How to do it in an interview](#13-how-to-do-it-in-an-interview)
14. [Common mistakes](#14-common-mistakes)
15. [Real systems as a check](#15-real-systems-as-a-check)
16. [Example 1: URL shortener](#16-example-1-url-shortener)
17. [Example 2: Chat app](#17-example-2-chat-app)
18. [Example 3: Video streaming](#18-example-3-video-streaming)
19. [Sources](#19-sources)

---

## 1. Two kinds of numbers

| | Assumptions | Machine numbers |
|---|---|---|
| **What** | How people use the product | What one server, database or cache can handle |
| **Example** | "10% of users are active each day" | "One database takes about 10,000 writes a second" |
| **Where from** | You choose them and say them aloud | You learn them once |
| **Can they be wrong?** | Yes, and the interviewer will correct you | They are safe planning values, not exact limits |

**The whole idea in one line:** assumptions give the load, machine numbers give the limit, and comparing the two gives the design.

```text
 users x actions  -->  LOAD  --\
                                >-- compare -->  cache? shards? CDN? or nothing
 one machine      -->  LIMIT --/
```

Being right within a factor of two or three is enough. 3,000 or 5,000 requests a second leads to the same design; 3,000 or 300,000 does not.

---

## 2. The ten numbers to remember

1. Active each day: **50%** for chat and social, **10–20%** for the rest
2. Peak = **3 ×** the average
3. 1 million a day = **12 a second**
4. Row **1 KB**, photo **200 KB**, video **40 MB** a minute
5. Database: **10,000** simple writes a second
6. Database: **2–3 TB**
7. Redis: **100,000** operations a second
8. App server: **1,000** requests a second
9. WebSocket server: **100,000** connections
10. Memory **100 ns**, SSD **100 µs**, same data centre **0.5 ms**, between continents **150 ms**

---

## 3. Units: time, size and count

Each unit is **1,000 times** the next smaller one. That one rule covers ns to seconds, KB to EB, and thousand to trillion. The exception: **8 bits = 1 byte**.

**Time, from large to small**

| Unit | Name | In one second | Typical example |
|---|---|---|---|
| s | second | 1 | A slow page |
| ms | millisecond, a thousandth | 1,000 | A database query: 1 ms |
| µs (typed "us") | microsecond, a millionth | 1,000,000 | An SSD read: 100 µs |
| ns | nanosecond, a billionth | 1,000,000,000 | A memory read: 100 ns |

```text
1 s = 1,000 ms = 1,000,000 µs = 1,000,000,000 ns
```

- **Going smaller, multiply by 1,000:** 0.5 ms = 500 µs = 500,000 ns.
- **Going larger, divide by 1,000:** 250,000 ns = 250 µs = 0.25 ms.
- **Do not mix up ns and nm.** ns is time; nm is a nanometre, a length used for computer chips.

**Longer times, in seconds**

| Time | Exact | Use |
|---|---|---|
| 1 minute | 60 | 60 |
| 1 hour | 3,600 | 4,000 |
| 1 day | 86,400 | 100,000 |
| 1 month (30 days) | 2,592,000 | 2.5 million |
| 1 year | 31,536,000 | 30 million |

**Counts**

| Short | Name | Zeros | In lakh and crore |
|---|---|---|---|
| K | thousand | 3 | |
| M | million | 6 | 10 lakh |
| B | billion | 9 | 100 crore |
| T | trillion | 12 | 1 lakh crore |

1 lakh = 100,000 and 1 crore = 10 million.

**Sizes**

| Unit | Bytes | Typical example |
|---|---|---|
| bit | 1/8 | One yes or no |
| byte (B) | 1 | One English letter |
| KB | 1 thousand | A database row |
| MB | 1 million | A photo: 0.2 to 2 MB |
| GB | 1 billion | Half an hour of 1080p video |
| TB | 1 trillion | One database: 2–3 TB |
| PB | 1,000 TB | The videos of a large site |
| EB | 1,000 PB | The largest companies |

- **KB or KiB:** 1 KB is 1,000 bytes and 1 KiB is 1,024 bytes. In an estimate, treat them as the same: even at TB and TiB the difference is only 10%.

**Network speed: bits, not bytes**

A small **b** means bits and a large **B** means bytes. Networks are sold in bits, files are measured in bytes, so **divide by 8**.

| Speed | In bytes | Time to send 1 GB |
|---|---|---|
| 10 Mbit/s | 1.25 MB/s | 13 minutes |
| 100 Mbit/s | 12.5 MB/s | 80 seconds |
| 1 Gbit/s | 125 MB/s | 8 seconds |
| 10 Gbit/s | 1.25 GB/s | 0.8 seconds |

**From time to speed**

If one worker does things one after another: **per second = 1 second ÷ time for one.**

| One takes | In one second |
|---|---|
| 100 ms | 10 |
| 10 ms | 100 |
| 1 ms | 1,000 |
| 100 µs | 10,000 |
| 1 µs | 1 million |
| 100 ns | 10 million |

**Powers of two**

| Power | About | Where you meet it |
|---|---|---|
| 2^10 | 1 thousand | KiB |
| 2^20 | 1 million | MiB |
| 2^30 | 1 billion | GiB |
| 2^31 | 2.1 billion | Largest signed 32-bit id, so use 64-bit ids for big tables |
| 2^32 | 4.3 billion | All IPv4 addresses |
| 2^40 | 1 trillion | TiB |
| 2^63 | 9 billion billion | Largest signed 64-bit id |

**Short forms**

| Short | Means |
|---|---|
| QPS, RPS | Queries or requests per second |
| TPS | Transactions per second |
| IOPS | Disk reads and writes per second |
| DAU, MAU | Daily and monthly active users |
| RTT | Round-trip time: there and back over the network |
| p50 | Half of the requests are faster than this |
| p99 | 99% of the requests are faster than this; 1 in 100 is slower |

---

## 4. Assumptions about the users

| What | Start with | Why |
|---|---|---|
| Active each day | 10–20%; chat and social 50% | Most apps are not opened daily; chat is |
| Requests per active user | visits × actions, about 10–50 a day | 2 visits × (20 page views + 5 saves) = 50 |
| Users who create something | 10% | Most people only read |
| Peak | 3 × average | People sleep, so the traffic falls into part of the day |
| Peak for a sale or live event | 10 × or more | Everybody comes in the same minute |
| Online at the same moment | 10% of daily users, more for chat | A visit is short; a chat app stays connected longer |
| Cache hits | 90%; CDN 95% | A few items get most of the reads |
| Data kept for | 5 years | Unless the product says otherwise |
| Copies of the data | 3 | One machine may fail while another is being repaired |
| Indexes and free space | + 50% | A database is larger than its rows |

- **Monthly, registered, daily:** the shares above are shares of *monthly* users. *Registered* users are more, because many never come back. Ask which one the interviewer means.
- **Do not search for the perfect share.** 10% or 20% is only a factor of two.
- **Peak depends on geography.** A worldwide product is flatter, because it is always daytime somewhere. A one-country product or an office tool is steeper: 3 to 5 times.

---

## 5. Reads and writes by type of app

Estimate reads and writes separately, because they need opposite solutions.

| Type of app | Reads : writes | What it points to |
|---|---|---|
| Shopping, news | 100 : 1 | Indexes, cache, replicas, CDN |
| URL shortener | 10 : 1 to 100 : 1 | Cache |
| Social feed | 50 : 1 | Cache, prepared feeds |
| Study app, business tool | about 5 : 1 | One database is usually enough |
| Chat | 1 : 1 | Many writes and open connections; a cache helps little |
| Metrics, location updates | 1 : 100 | Batches, a queue, shards; a cache does not help |

**Remember:** too many reads → cache and replicas. Too many writes → batch, queue, then shards.

---

## 6. Sizes of common things

| Item | Size | 1 million of them |
|---|---|---|
| Number, timestamp, id | 8 bytes (UUID 16) | 8 MB |
| URL | 100 bytes | 100 MB |
| Chat message | 200 bytes | 200 MB |
| Database row, text post | 1 KB | 1 GB |
| Photo, resized | 200 KB | 200 GB |
| Photo, original | 2 MB | 2 TB |
| Web page with everything on it | 2–3 MB | 2–3 TB |
| Minute of 1080p video | 40 MB | 40 TB |

**Video speed needed:** 720p = 3 Mbit/s, 1080p = 5 Mbit/s, 4K = 15 Mbit/s. One hour of 1080p is about 2.25 GB.

**Text is small, media is large.** Media files belong in object storage (S3), and only their address goes into the database.

---

## 7. What one machine can do

| Machine | Plan with | When it is not enough |
|---|---|---|
| SQL or MongoDB: simple writes | 10,000 a second | Batch, queue, then shard |
| SQL or MongoDB: indexed reads from memory | 30,000 a second | Cache, then replicas |
| SQL or MongoDB: size | 2–3 TB | Move files and old rows out, then shard |
| Cassandra node: size | 1 TB (up to 4 TB if rarely read) | Add nodes |
| Redis | 100,000 operations a second, tens of GB | Redis Cluster |
| Kafka broker | 100 MB a second, 100,000+ small messages | More partitions and brokers |
| App server | 1,000 requests a second | More stateless servers behind a load balancer |
| WebSocket server | 100,000 connections | More servers and a pub/sub between them |
| Network card | 10 Gbit/s = 1.25 GB a second | CDN |
| Elasticsearch shard | 10–50 GB | More shards |

- **Load a machine only to 60–70%.** The rest is for a spike, or for the work of a machine that has failed.
- **Bigger machines exist.** Amazon RDS allows up to 64 TB on one PostgreSQL or MySQL database. The practical limit comes earlier, because backups, restores and index builds take too long.
- **An app server depends on the work.** 1,000 a second is for ordinary requests that mostly wait for the database. Image processing can be 10 a second, a tiny cached answer 20,000.
- **Replicas are not shards.** A replica is a full copy: it helps reads and safety. A shard is a part of the data: it helps writes and size.

---

## 8. Speed

| Step | Time | If a memory read took 1 second |
|---|---|---|
| Memory read | 100 ns | 1 second |
| SSD read | 100 µs | 17 minutes |
| Round trip in one data centre | 0.5 ms | 1.4 hours |
| Round trip between zones | 1 ms | 3 hours |
| Redis call or simple query by key | about 1 ms | 3 hours |
| Hard disk seek | 10 ms | 1 day |
| Object storage, first byte | 100 ms | 12 days |
| Round trip between continents | 150 ms | 17 days |

**Reading 1 MB in one piece:** from memory under 0.1 ms, from an SSD 0.2 to 1 ms, over a 10 Gbit/s network about 1 ms.

**SSD:** 100 µs is the round number to remember. A cloud SSD measured in 2026 took about 200 µs for a random 8 KB read; the conclusions stay the same.

**What to learn from it**
- Memory is 1,000 times faster than an SSD, so the busy part of a database should fit in memory.
- 100 small queries one after another cost at least 50 ms in the network alone. Fetch them in one query.
- No faster server fixes the 150 ms between continents. Only being nearer does: a CDN or a second region.

**What users feel:** under 100 ms is instant, under 300 ms is good for a page, over 1 second is slow.

### Average and percentiles (p50, p95, p99)

**p99 = 200 ms** means that 99% of the requests finished within 200 ms and 1% were slower.

Example with 100 requests: 90 take 50 ms, 8 take 200 ms, 2 take 3,000 ms.

| Measure | Value | Tells you | Use it for |
|---|---|---|---|
| Average | 121 ms | Total time ÷ 100 | Load and capacity |
| p50 (median) | 50 ms | A typical user | The normal experience |
| p95 | 200 ms | 5% are slower | Speed targets and alerts |
| p99 | 3,000 ms | The slowest 1% | Speed targets and alerts |

- **The average hides slow users.** 121 ms looks fine, but two users waited 3 seconds.
- **1% is a lot.** 1 million requests a day means 10,000 slow ones. If a page makes 20 calls, 18% of the pages hit at least one slow call (1 − 0.99^20).
- **p50 and p99 both high:** everything is slow, for example a missing index or an overloaded server.
- **Only p99 high:** some requests are slow, for example cache misses, locks or a cold start.
- **Never average the p99 of several servers.** Calculate it from all the requests together.

**What is p99 calculated on?** On any group of requests you choose, usually **one endpoint over a few minutes**. Always say three things:

| Say | Usual choice | Why |
|---|---|---|
| Which requests | One endpoint, such as `GET /feed` | Mixing endpoints hides the slow ones |
| Which time window | 1–5 minutes for alerts, 30 days for the target | A whole day hides a bad 10 minutes |
| Measured where | At the load balancer | The app server misses the waiting time; the phone also adds the user's network |

- **Why not all endpoints together:** 1,000 health checks of 5 ms and 10 reports of 2,000 ms give a combined p99 of 5 ms. The slow reports are invisible.
- **How:** take the times from all servers, sort them from fast to slow; of 1,000 requests, the 990th is p99. Monitoring tools do this for you.
- **Few requests:** with only 50 in the window, p99 is just the slowest one.
- **Say it like this:** "For the feed endpoint, my target is p99 under 300 ms, measured at the load balancer, because an average hides the slowest users."

---

## 9. Availability

| Target | Down per year | Down per month | What it needs |
|---|---|---|---|
| 99% | 3.7 days | 7.2 hours | One server and a person who restarts it |
| 99.9% | 8.8 hours | 43 minutes | A second copy and monitoring |
| 99.99% | 53 minutes | 4.3 minutes | Automatic failover, several zones |
| 99.999% | 5.3 minutes | 26 seconds | Several regions, no human in the path |

- **In a chain, multiply.** Load balancer 99.99% × app 99.9% × database 99.9% = **99.79%**, about 18 hours a year. The whole is worse than its weakest part.
- **Side by side, multiply the failures.** Two copies at 99% each: 1 − 0.01 × 0.01 = **99.99%**, but only if they do not fail together.

---

## 10. Product limits and prices

Good to know, not essential. Checked in December 2026.

| Product | Limit |
|---|---|
| PostgreSQL | 100 connections by default; 32 TB per table |
| MongoDB | 16 MB per document |
| DynamoDB | 400 KB per item; 1,000 writes and 3,000 reads a second per partition |
| Redis | 512 MB per value |
| Kafka | 1 MB per message and 7 days of storage by default |
| SQS | 1 MB per message; 4 days of storage by default, 14 at most |
| S3 | 50 TB per object; 3,500 writes and 11,000 reads a second per prefix |

**Rough cloud prices**

| What | Price |
|---|---|
| Memory | 2.50 dollars per GB a month |
| SSD | 0.15 dollars per GB a month |
| Object storage | 0.02 dollars per GB a month |
| Data sent to the internet | 0.10 dollars per GB |

Memory costs more than 100 times as much as object storage. That is why only the busy part of the data goes into a cache.

---

## 11. Maths shortcuts and formulas

**Shortcuts**

| Exact | Use |
|---|---|
| 86,400 seconds in a day | 100,000 |
| 1 million a day | 12 a second |
| 1 billion a day | 12,000 a second |
| 5 years = 1,825 days | 2,000 |
| million × KB | GB |
| million × MB | TB |
| billion × KB | TB |
| bytes to bits | × 8 |

**Six formulas**

```text
1. peak requests/s = daily users x actions / 100,000 x 3
2. storage         = items a day x size x 365 x years x copies
3. bits/s          = requests/s x size in bytes x 8
4. app servers     = peak requests/s / 1,000, plus spare
5. shards          = the larger of  size / 2 TB  and  peak writes/s / 5,000
6. busy at once    = requests/s x seconds per request
```

- **Formula 2:** do not multiply object storage by 3; it already keeps copies.
- **Formula 4, spare:** with three zones, two must carry the whole peak when one fails. So take 1.5 times the servers.
- **Formula 5:** 5,000 is half of the limit of 10,000, to leave room.
- **Formula 6** is Little's law. 1,000 requests a second that take 0.2 seconds each means 200 are running at any moment. 2,000 queries a second of 5 ms need only 10 database connections.

---

## 12. From a number to a decision

| Compare | Below the limit | Above the limit |
|---|---|---|
| Peak reads with 30,000 a second | One database with good indexes | Cache first, then replicas |
| Peak writes with 10,000 a second | One primary | Batch, queue, then shard |
| Total size with 2–3 TB | One primary | Files to object storage, old rows to an archive, then shard |
| Bytes out with 10 Gbit/s | Your servers send them | CDN |
| Requests with 1,000 a second | One server and a spare | More servers behind a load balancer |
| Open connections with 100,000 | One connection server and a spare | Several, with pub/sub between them |
| Slow work with your target time | Do it inside the request | Queue and workers |

**How one app grows,** if every user stores about 100 KB:

| Users | Main change |
|---|---|
| 10 thousand | One app, one database |
| 1 million | Cache and CDN, several app servers |
| 10 million | Read replicas; choose the shard key |
| 30 million | Shards, because the data passes 3 TB |
| 1 billion | Many regions, each with its own copy of the system |

---

## 13. How to do it in an interview

1. **Ask first:** "How many daily users? What is the main action? Text or media?"
2. **Say each assumption aloud:** "I'll assume 10% are active daily. Is that fine?"
3. **Load:** average a second, then × 3 for the peak. Reads and writes separately.
4. **Storage:** a day, then a year, then all years with copies.
5. **Bandwidth,** only if there are photos or videos.
6. **Compare with one machine and say the decision:** "360 writes a second, so one primary is enough."

**Stop after about five minutes.** Calculate only what changes the design. If the answer is "one database" either way, say so and go on.

---

## 14. Common mistakes

- Mixing bits and bytes: the result is wrong by a factor of 8.
- Planning for the average instead of the peak.
- Taking registered users as daily users.
- Sharding because "it is big" when the numbers say 40 writes a second.
- Using a cache to fix too many *writes*.
- Multiplying object storage by three copies.
- Spending minutes on exact arithmetic. One digit and the right number of zeros are enough.
- Giving a number without a decision. "3,600 a second" says nothing until you add "so one database copes".

---

## 15. Real systems as a check

| System | Measured | What it tells you |
|---|---|---|
| Twitter, 2013 | 5,000 tweets a second on average, 7,000 at the daily peak, over 12,000 in big events; 50 reads for each write | A worldwide product has a flat day; 3 × is safe |
| Facebook TAO, 2013 | 99.8% reads; 96.4% of them answered by the cache | 90% cache hits is a careful guess |
| Fastly | Static sites reach 95–99% CDN hits, dynamic sites less | 95% is right for files, not for personal pages |
| Stack Overflow, 2016 | 209 million requests a day; one web server was enough | 1,000 a second per server is careful |
| WhatsApp, 2012 | Over 2 million connections on one server | 100,000 is careful |
| WhatsApp, 2020 | 100 billion messages a day, over 2 billion users | About 50 messages per user |
| Discord, 2017 | 120 million messages a day on 12 nodes; reads and writes 50 : 50 | Chat really is 1 : 1 |
| Discord, 2022 | 177 Cassandra nodes with 4 TB each on average | Old, rarely read data can be packed tighter |
| Netflix, 2016 | 125 million hours a day; over 90 Gbit/s from one server | Special servers do far more than 10 Gbit/s |

---

## 16. Example 1: URL shortener

**Question:** design a service like Bitly.

**Assumptions:** 10 million new links a day, 100 clicks for each link, one row is 500 bytes (long URL, short code, owner, dates), kept for 5 years.

| Number | Arithmetic | Result |
|---|---|---|
| New links | 10 million a day × 12 | 120 a second, **peak 360** |
| Clicks | 120 × 100 | 12,000 a second, **peak 36,000** |
| Storage | 10 million × 500 bytes = 5 GB a day × 1,825 days | 9 TB, **14 TB with indexes** |
| With copies | 14 TB × 3 | about 40 TB |
| Bandwidth | 36,000 × 500 bytes × 8 | 0.14 Gbit/s |

**Compare and decide**

| Compare | Decision |
|---|---|
| 360 writes with 10,000 | Writes are no problem. No queue |
| 36,000 reads with 30,000 | Slightly too many for one database, so **a cache** |
| 14 TB with 2 TB per shard | **7 shards**; take 8, with the short code as the shard key |
| 0.14 Gbit/s with 10 Gbit/s | Bandwidth is no problem |

- **Cache:** at 90% hits, the database gets only 3,600 reads a second. The 10 million most used links need 10 million × 500 bytes = **5 GB**, so one Redis node, plus a replica.
- **App servers:** 36,000 ÷ 1,000 = 36, and × 1.5 for a failed zone = **54**.
- **Length of the code:** 10 million × 1,825 days = 18 billion links. With 62 characters (a–z, A–Z, 0–9), 6 places give 57 billion and 7 places give 3.5 trillion. Take **7**, so that codes stay hard to guess.

**Say it like this:** "Writes are tiny. Reads just pass one database, so I add a cache. The data grows to 14 TB, so I shard by short code."

---

## 17. Example 2: Chat app

**Question:** design a chat service like WhatsApp.

**Assumptions:** 50 million daily users, 40 messages each a day, 200 bytes per message, kept forever, 10% online at the same moment.

| Number | Arithmetic | Result |
|---|---|---|
| Messages | 50 million × 40 = 2 billion a day | 24,000 a second, **peak 72,000** |
| Storage a year | 2 billion × 200 bytes = 400 GB a day × 365 | **146 TB** |
| With copies | 146 TB × 3 | about 440 TB a year |
| Open connections | 50 million × 10% | **5 million** |
| Bandwidth | 72,000 × 200 bytes × 8 | 0.12 Gbit/s |

**Compare and decide**

| Compare | Decision |
|---|---|
| 72,000 writes with 5,000 per shard | 15 shards for the writes |
| 146 TB with 2 TB per shard | 73 shards for the size, **after one year only** |
| 5 million connections with 100,000 | **50 connection servers**, plus spare |
| 0.12 Gbit/s with 10 Gbit/s | Text needs almost no bandwidth |

- **Size decides, and it never stops growing.** So choose a database made for adding nodes, such as Cassandra or ScyllaDB, instead of 73 SQL shards. 440 TB is about 440 nodes at a careful 1 TB each, or 110 at the 4 TB that Discord used.
- **Shard key:** the conversation id. All messages of one chat are then together, and opening a chat asks one node.
- **If 20% are online,** which is possible for chat, it is 100 connection servers instead of 50. The design stays the same.
- **A cache helps little:** a message is written once and read about once.
- **Photos change everything:** if 1 message in 20 has a 200 KB photo, that is 100 million × 200 KB = 20 TB a day, 50 times the text. Photos go to object storage and a CDN.

**Say it like this:** "The hard parts are 72,000 writes a second, 146 TB a year and 5 million open connections. So a database that grows by adding nodes, split by conversation, and a separate group of connection servers."

---

## 18. Example 3: Video streaming

**Question:** design a service like YouTube.

**Assumptions:** 10 million daily users, 1 hour of 1080p each a day at 5 Mbit/s, 20 API requests each, 1% upload one 10-minute video a day.

| Number | Arithmetic | Result |
|---|---|---|
| Watching at once | 10 million hours ÷ 24 | 420,000, **peak 1.25 million** |
| Bandwidth | 1.25 million × 5 Mbit/s | **about 6 Tbit/s** |
| New videos | 1% of 10 million | 100,000 a day |
| Upload storage | 100,000 × 10 minutes × 40 MB | 40 TB a day |
| With other qualities | × 2 (assumption) | 80 TB a day, **29 PB a year** |
| API requests | 10 million × 20 = 200 million a day | 2,400 a second, peak 7,200 |
| Video details | 100,000 × 1 KB | 100 MB a day |

**Compare and decide**

| Compare | Decision |
|---|---|
| 6,000 Gbit/s with 10 Gbit/s | **A CDN**, no question |
| 29 PB a year with 2 TB | **Object storage**, never the database |
| 7,200 requests with 1,000 per server | 8 app servers, 12 with spare |
| 100 MB a day with 2 TB | **One database**, for many years |

- **The CDN saves the origin:** at 95% hits, your own side sends 300 Gbit/s instead of 6,000.
- **Edge servers:** 6,250 Gbit/s ÷ 10 = 625 ordinary servers. With 90 Gbit/s each, as Netflix reached in 2016, 70 are enough.
- **Converting the videos:** 100,000 × 10 minutes = 1 million minutes of video a day. If a worker converts one minute in one minute, that is 1 million ÷ 1,440 minutes in a day = **700 workers**. Put a queue in front, so that they work through the night and you do not have to build for the peak.
- **Money:** 10 million hours × 2.25 GB = 22.5 PB a day. CloudFront's list price is 0.085 dollars per GB for the first paid terabytes and 0.02 above 5 PB a month. At 0.02 that is still **450,000 dollars a day**, so very large companies negotiate or build their own CDN, as Netflix did.
- **Check with reality:** Netflix, 125 million hours a day ÷ 24 × 5 Mbit/s = 26 Tbit/s on average. Netflix itself reported "tens of terabits per second" at peak in 2016. The method works.

**Say it like this:** "Requests and the database are small. The problem is 6 terabits a second and 29 petabytes a year, so object storage, a CDN and a queue for converting."

---

### The three examples side by side

| | URL shortener | Chat app | Video streaming |
|---|---|---|---|
| **Daily load** | 1 billion clicks | 2 billion messages | 10 million hours |
| **The hard part** | Reads | Writes, size, connections | Bandwidth and storage |
| **What solves it** | Cache, a few shards | A database that grows by nodes, connection servers | CDN, object storage, queue |
| **What does not matter** | Bandwidth | Bandwidth | The database |

**The lesson:** the same method gives three different designs. Find the one or two numbers that pass the limit of a machine, and design for those.

---

## 19. Sources

**How sure these numbers are:** product limits, availability, video speeds, prices and the real systems come from official pages, papers or published measurements. The machine numbers in section 7 are careful planning values: only a load test gives the real one. The assumptions in section 4 are common rules of thumb; "10% online" in particular varies a lot between sources.

- **Machines:** [Hello Interview: modern hardware numbers](https://hellointerview.substack.com/p/modern-hardware-numbers-for-system), [MongoDB: when to shard](https://www.mongodb.com/resources/products/capabilities/sharding), [Amazon RDS storage](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Storage.html), [Redis benchmarks](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/), [LinkedIn: Kafka benchmark](https://engineering.linkedin.com/kafka/benchmarking-apache-kafka-2-million-writes-second-three-cheap-machines), [Elasticsearch shard size](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards), [Cassandra hardware notes](https://wikitech.wikimedia.org/wiki/Cassandra/Hardware)
- **Speed and prices:** [Napkin math, measured in 2026](https://github.com/sirupsen/napkin-math), [Latency numbers](https://gist.github.com/jboner/2841832), [CloudFront prices](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/)
- **Availability:** [Google SRE availability table](https://sre.google/sre-book/availability-table/)
- **Limits:** [PostgreSQL](https://www.postgresql.org/docs/current/limits.html), [MongoDB](https://www.mongodb.com/docs/manual/reference/limits/), [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html), [Redis strings](https://redis.io/docs/latest/develop/data-types/strings/), [Kafka broker settings](https://docs.confluent.io/platform/current/installation/configuration/broker-configs.html), [SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- **Sizes:** [Netflix internet speeds](https://help.netflix.com/en/node/306), [Web page weight 2025](https://almanac.httparchive.org/en/2025/page-weight)
- **Real systems:** [Twitter](https://highscalability.com/the-architecture-twitter-uses-to-deal-with-150m-active-users/), [Facebook TAO](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf), [Fastly on cache hits](https://www.fastly.com/blog/truth-about-cache-hit-ratios), [Stack Overflow](https://nickcraver.com/blog/2016/02/17/stack-overflow-the-architecture-2016-edition/), [WhatsApp connections](https://blog.whatsapp.com/1-million-is-so-2011), [WhatsApp messages](https://techcrunch.com/2020/10/29/whatsapp-is-now-delivering-roughly-100-billion-messages-a-day/), [Discord 2017](https://discord.com/blog/how-discord-stores-billions-of-messages), [Discord 2022](https://discord.com/blog/how-discord-stores-trillions-of-messages), [Netflix](https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience)
- **Worked examples elsewhere:** [ByteByteGo: estimation](https://bytebytego.com/courses/system-design-interview/back-of-the-envelope-estimation), [ByteByteGo: URL shortener](https://bytebytego.com/courses/system-design-interview/design-a-url-shortener)
