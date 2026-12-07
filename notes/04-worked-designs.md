# 04 · Worked designs

## 1. Pastebin / URL shortener
**Assumptions (primer):** 10M users, 10M writes and 100M reads a month, 10:1 read to write, text only, following a link must be fast, analytics need not be real time.
**Estimates:** ~1.27 KB per paste, 4 writes/s and 40 reads/s on average, 12.7 GB a month, ~450 GB in 3 years.

**High level:** client → web server (reverse proxy) → write API / read API → SQL database for link metadata + object store for paste text.
AWS version: CloudFront → ALB → ECS or Lambda → Aurora + S3.

**Core components**
- Short link: MD5 of IP + timestamp, Base62-encode, take the first 7 characters. 62^7 ≈ 3.5 trillion possible links (my arithmetic).
- Table `pastes(shortlink PK, expiration_length_in_minutes, created_at, paste_path)`; index shortlink and created_at.
- Read: look up shortlink, fetch content from the object store.
- On collision: retry with new input.

**Scale:** cache hot pastes, read replicas, CDN for content, analytics from logs (for example with MapReduce), scheduled clean-up of expired pastes.

## 2. Scaling on AWS from one user to millions
Final constraints: 10M users, 1B writes and 100B reads a month (100:1), 1 KB per write, so 1 TB new content a month, 400 writes/s and 40,000 reads/s.

| Stage | Bottleneck | Fix |
|---|---|---|
| 1 box | Start simple | One EC2 with web server + MySQL, Elastic IP, Route 53 |
| Users+ | DB uses memory and CPU, files fill disk | Static content to S3, MySQL to RDS, VPC with public and private subnets |
| Users++ | Web server overloads at peak | ELB, many web servers across AZs, master-slave fail-over DB, split web and app tiers, CloudFront |
| Users+++ | Read-heavy (100:1) DB is slow | ElastiCache for hot data and sessions (stateless web servers), read replicas |
| Users++++ | Traffic follows US office hours | Autoscaling groups triggered by CloudWatch, automate DevOps, monitoring |
| Users+++++ | Growth toward final numbers | Redshift for old data, federation/sharding/denormalization, DynamoDB for suitable data, SQS + workers for async jobs |

The loop to say out loud: benchmark and profile, find the bottleneck, apply the smallest fix, repeat.

## 3. GenAI document assistant for a bank (my design, not in the primer)
**Two pipelines**
- *Ingest:* documents in S3 (KMS-encrypted) → Lambda or Glue → chunk and embed with Bedrock embeddings → vector index in OpenSearch or Bedrock Knowledge Bases, with document permissions stored as metadata.
- *Query:* user via SSO → API Gateway (auth, throttling) → orchestrator on Lambda or ECS → retrieve with a permission filter → Bedrock model with Guardrails → answer with citations.

**Hard parts to raise**
- Access control at retrieval time, not in the prompt.
- Evals: golden question set, retrieval recall, faithfulness; gate releases in CI.
- Ops: VPC endpoints, CloudWatch traces, answer caching, smallest model that passes evals, cost per query.
- Agent extension: tools that call internal APIs, human approval before any write, every step traced (Bedrock Agents or AgentCore, or Step Functions).

Reference: AWS Prescriptive Guidance, "Retrieval Augmented Generation options and architectures on AWS".
