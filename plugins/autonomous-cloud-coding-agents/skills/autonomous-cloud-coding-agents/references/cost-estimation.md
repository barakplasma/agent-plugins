# Cost Estimation

> **Region**: estimates use `eu-west-1` pricing. Adjust if using a different region.

## Development Setup (Low Usage)

Assumes: AgentCore Runtime, ~20 agent tasks/month averaging 15 minutes each.
No NAT Gateway or VPC networking required — AgentCore manages outbound connectivity.

| Service                | Assumptions                           | Approx. monthly cost |
| ---------------------- | ------------------------------------- | -------------------- |
| AgentCore Runtime      | 20 tasks × 15 min × managed compute   | $2–5                 |
| Amazon Bedrock         | ~500K input + 100K output tokens/task | Variable (see below) |
| S3 (workspace)         | 10 GB storage + requests              | $1–2                 |
| SQS                    | < 1M requests                         | < $0.40              |
| Secrets Manager        | 4 secrets                             | $1.60                |
| CloudWatch Logs        | 1 GB ingested, 5 GB stored            | $1–3                 |
| **Total (ex-Bedrock)** |                                       | **~$6–11/month**     |

> **Existing NAT Gateway**: if your AWS account already has a NAT Gateway in `eu-west-1`,
> the skill will detect and reuse it rather than provisioning a new one — saving ~$33/month.
> AgentCore's managed networking means a NAT Gateway is typically not needed at all for
> agent compute, but other VPC-resident resources (e.g. a VPC-bound SQS endpoint) may still
> benefit from one.

### Amazon Bedrock Pricing (Claude 3.5 Sonnet, eu-west-1, as of 2024)

| Token type    | Price per 1M tokens |
| ------------- | ------------------- |
| Input tokens  | $3.00               |
| Output tokens | $15.00              |

Estimate per task: ~500K input + 50K output = $1.50 + $0.75 = **~$2.25/task**

20 dev tasks/month: **~~$45 in Bedrock costs** + ~$8 in infra = **~~$53/month total**.

> Bedrock pricing changes frequently — always check the
> [current pricing page](https://aws.amazon.com/bedrock/pricing/) before capacity planning.

## Production Setup

Assumes: AgentCore Runtime, 200 tasks/month, 30 min avg.

| Service           | Assumptions                 | Approx. monthly cost  |
| ----------------- | --------------------------- | --------------------- |
| AgentCore Runtime | 200 tasks × 30 min          | $20–40                |
| Amazon Bedrock    | 200 tasks × $4–6/task       | $800–1,200            |
| S3 (workspace)    | 100 GB storage              | $5–10                 |
| CloudWatch        | Enhanced monitoring, alarms | $5–15                 |
| **Total**         |                             | **~$830–1,265/month** |

## Cost Optimization Tips

1. **AgentCore over Fargate** — no VPC, NAT Gateway, ECR, or cluster overhead to pay for
2. **Reuse existing NAT Gateways** — if your account has one in the target region, the CDK
   stack detects and reuses it, avoiding the ~$33/month fixed charge
3. **Scale to zero when idle** — AgentCore stops billing when no sessions are active
4. **VPC endpoints for S3** — if you do have VPC-resident resources, add an S3 Gateway
   endpoint to eliminate NAT Gateway charges for S3 traffic (free)
5. **Prompt caching** — Bedrock prompt caching can reduce input token costs by up to 90%
6. **Concurrency cap** — set `maxConcurrentSessions` during development to prevent runaway spend
7. **CloudWatch log retention** — set to 7–14 days for dev (default 30 days costs more)

## Why AgentCore Is Cheaper Than ECS Fargate

| Cost driver          | ECS Fargate approach | AgentCore approach |
| -------------------- | -------------------- | ------------------ |
| NAT Gateway          | ~$33/month fixed     | Not required       |
| Container registry   | ECR image storage    | Not required       |
| VPC / networking     | Setup + data charges | Managed by AWS     |
| Cluster management   | ECS cluster overhead | Not required       |
| Compute (per task)   | Fargate vCPU/memory  | AgentCore sessions |
| **Fixed infra cost** | **~$35+/month**      | **~$0**            |
