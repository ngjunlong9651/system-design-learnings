# Primer concept → AWS service

My mapping; check AWS docs for current limits and guarantees.

| Primer concept | AWS service(s) |
|---|---|
| DNS, latency or geo routing, fail-over routing | Route 53 |
| CDN (push or pull) | CloudFront (S3 or ALB origin) |
| Layer 4 load balancer | Network Load Balancer |
| Layer 7 load balancer, TLS termination | Application Load Balancer, API Gateway |
| Reverse proxy | CloudFront, ALB, NGINX on EC2 |
| Web and app servers | EC2, ECS, EKS, Lambda |
| Autoscaling | EC2 Auto Scaling, ECS service autoscaling, CloudWatch alarms |
| Service discovery | Cloud Map, ECS Service Connect |
| Object store | S3 |
| RDBMS, replicas, Multi-AZ fail-over | RDS, Aurora |
| Key-value / document store | DynamoDB, DocumentDB |
| Wide column store | Keyspaces |
| Graph database | Neptune |
| Memory cache | ElastiCache (Redis, Memcached) |
| Data warehouse | Redshift |
| Message queue, pub/sub, events | SQS, SNS, EventBridge |
| Streams | Kinesis, MSK |
| Task orchestration | Step Functions |
| RPC between services | ALB with gRPC, VPC Lattice |
| Encryption | KMS, ACM for TLS certificates |
| Input filtering | AWS WAF |
| Least privilege | IAM roles and policies |
| Network isolation | VPC, subnets, security groups, VPC endpoints, PrivateLink |
| Monitoring and audit | CloudWatch, X-Ray, CloudTrail |
| LLMs, embeddings, guardrails (beyond the primer) | Bedrock, Bedrock Knowledge Bases, Bedrock Guardrails |
| Vector search (beyond the primer) | OpenSearch Service, Aurora pgvector |
