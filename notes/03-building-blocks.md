# 03 · Building blocks

Each block: what it is, the trade-off, and the AWS service to name. AWS mappings are mine; check service docs for exact guarantees.

## Performance vs scalability, latency vs throughput
- **Performance problem:** slow for a single user. **Scalability problem:** fast for one user, slow under load. A scalable service adds throughput in proportion to resources added.
- **Latency:** time for one action. **Throughput:** actions per unit time. Aim for maximal throughput with acceptable latency (quote p50 and p99).

## CAP and consistency
In a distributed system you get two of consistency, availability and partition tolerance. Partitions happen, so choose:
- **CP:** wait or error until consistent. Payments, balances.
- **AP:** answer with possibly stale data. Feeds, counts.

| Pattern | Meaning | Fits | AWS |
|---|---|---|---|
| Weak | Reads may not see a write | Video calls, games, memcached | ElastiCache (Memcached) |
| Eventual | Reads see it within ms; async replication | DNS, email, AP systems | DynamoDB default reads, S3 replication |
| Strong | Reads see it at once; sync replication | File systems, RDBMS, transactions | Aurora/RDS, DynamoDB strongly consistent reads |

## Availability patterns
- **Active-passive fail-over:** standby takes over on missed heartbeats; hot or cold standby sets downtime. AWS: RDS Multi-AZ.
- **Active-active:** both serve traffic. AWS: ALB across AZs, Route 53 multi-region.
- **Replication:** master-slave or master-master. Watch replication lag and lost writes on fail-over. AWS: Aurora replicas, DynamoDB global tables.

## DNS and CDN
- **DNS:** name to IP, cached by TTL; managed DNS routes by weight, latency or geography and skips unhealthy endpoints. AWS: Route 53.
- **Push CDN:** you upload on change; good for low traffic or rarely changing content.
- **Pull CDN:** fetched on first request, cached by TTL; good for heavy traffic. AWS: CloudFront (S3 or ALB origin).
- Downsides: cost, stale content until TTL, URL changes.

## Load balancer and reverse proxy
- **Layer 4:** routes on IP and port. AWS: NLB.
- **Layer 7:** routes on headers, path, cookies; terminates TLS. AWS: ALB, API Gateway.
- **Reverse proxy:** one public face; security, TLS, compression, caching. AWS: CloudFront, ALB, NGINX on EC2.
- Horizontal scaling needs stateless servers: move sessions to a shared store.
- Risk: the LB is a bottleneck or single point of failure, so run more than one.

## Application layer
- Separate web and app tiers to scale them independently (read API vs write API servers).
- **Microservices:** small, independently deployed services. AWS: ECS on Fargate, EKS, Lambda.
- **Service discovery:** find services by name and health. AWS: Cloud Map, ECS Service Connect.
- Cost: more moving parts. Split only when scaling or ownership forces it.

## Relational databases
ACID: atomicity, consistency, isolation, durability. Scale in roughly this order:

| Technique | What it does | Cost |
|---|---|---|
| SQL tuning | Indexes, smaller columns, fix slow queries | Benchmark and profile first |
| Replication | Read replicas take reads off the primary | Lag, fail-over logic |
| Federation | Split by function (users, products) | Cross-database joins |
| Sharding | Split one table by key | Hot shards, rebalancing, joins |
| Denormalization | Redundant copies to avoid joins | Slower, riskier writes |

AWS: RDS, Aurora (read replicas), app-level sharding or Aurora Limitless.

## NoSQL
BASE: basically available, soft state, eventually consistent.

| Type | Strength | AWS |
|---|---|---|
| Key-value | O(1) by key | DynamoDB, ElastiCache |
| Document | Query inside JSON documents | DynamoDB, DocumentDB |
| Wide column | Huge write volume | Keyspaces (Cassandra) |
| Graph | Many-to-many relationships | Neptune |

**SQL for:** structured data, strict schema, relations, joins, transactions. **NoSQL for:** semi-structured data, dynamic schema, no complex joins, very high IOPS, TB to PB of data. Primer examples for NoSQL: clickstream and logs, leaderboards, shopping carts, hot tables, metadata and lookup tables.

## Caching
**Where:** client, CDN, web server, application (Redis/Memcached; AWS ElastiCache), database.
**What:** prefer object-level caching (sessions, rendered pages, activity streams, user graph data) over query-level caching, which is hard to invalidate.

| Update strategy | How | Watch out for |
|---|---|---|
| Cache-aside | App checks cache; on miss, reads DB and fills cache | 3 trips per miss; staleness |
| Write-through | Write to cache, cache writes DB at once | Slow writes; cold data cached |
| Write-behind | Write to cache, DB updated async | Data loss if cache dies |
| Refresh-ahead | Refresh hot keys before expiry | Wasted work on wrong guesses |

Default: cache-aside with a TTL and delete-on-write.

## Asynchronism
- **Message queues:** publish a job, consume later; fast reply to the user. AWS: SQS, SNS fan-out, EventBridge.
- **Task queues:** workers run heavy jobs. AWS: SQS + Lambda or ECS workers, Step Functions.
- **Back pressure:** when full, reject with 503 and have clients back off exponentially. AWS: API Gateway throttling, SQS depth alarms.
- Streams with ordering and replay: Kinesis or MSK.
- Cost: more parts; not worth it for cheap real-time calls.

## Communication
- **TCP:** ordered, guaranteed delivery; web, databases, SSH. **UDP:** low latency, no guarantee; live video, VoIP, games, DNS.
- **REST:** resources and HTTP verbs, stateless, cacheable; public APIs. **RPC:** remote calls like local ones; internal, high-performance calls.
- AWS: API Gateway (REST, HTTP, WebSocket), ALB with gRPC, VPC Lattice for service-to-service.

## Security
- Encrypt in transit and at rest (TLS on ALB/CloudFront, KMS).
- Sanitize input against XSS and SQL injection; parameterised queries (AWS WAF).
- Least privilege (IAM roles, scoped policies).
- Network isolation: public subnet only for internet-facing parts, private subnets for the rest, only needed ports open. For regulated customers, add VPC endpoints or PrivateLink and CloudTrail for audit.
