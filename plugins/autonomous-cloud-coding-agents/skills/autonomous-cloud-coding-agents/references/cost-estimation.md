# Cost Estimation

## Development Setup (Low Usage)

Assumes: 1 NAT Gateway, Fargate Spot, ~20 agent tasks/month averaging 15 minutes each.

| Service                | Assumptions                           | Approx. monthly cost |
| ---------------------- | ------------------------------------- | -------------------- |
| NAT Gateway            | 1 AZ, ~5 GB data processed            | $33–35               |
| ECS Fargate Spot       | 20 tasks × 15 min × 1 vCPU / 2 GB     | $1–3                 |
| Amazon Bedrock         | ~500K input + 100K output tokens/task | Variable (see below) |
| S3 (workspace)         | 10 GB storage + requests              | $1–2                 |
| ECR                    | 1 GB image storage                    | < $0.11              |
| SQS                    | < 1M requests                         | < $0.40              |
| Secrets Manager        | 4 secrets                             | $1.60                |
| CloudWatch Logs        | 1 GB ingested, 5 GB stored            | $1–3                 |
| **Total (ex-Bedrock)** |                                       | **~$38–45/month**    |

### Amazon Bedrock Pricing (Claude 3.5 Sonnet, us-east-1, as of 2024)

| Token type    | Price per 1M tokens |
| ------------- | ------------------- |
| Input tokens  | $3.00               |
| Output tokens | $15.00              |

Estimate per task: ~500K input + 50K output = $1.50 + $0.75 = **~$2.25/task**

20 dev tasks/month: **~~$45 in Bedrock costs** + ~$40 in infra = **~~$85/month total**.

> Bedrock pricing changes frequently — always check the
> [current pricing page](https://aws.amazon.com/bedrock/pricing/) before capacity planning.

## Production Setup

Assumes: 2 NAT Gateways (Multi-AZ), Fargate On-Demand, 200 tasks/month, 30 min avg.

| Service                  | Assumptions                        | Approx. monthly cost  |
| ------------------------ | ---------------------------------- | --------------------- |
| NAT Gateway              | 2 AZ, ~50 GB data processed        | $70–80                |
| ECS Fargate On-Demand    | 200 tasks × 30 min × 1 vCPU / 2 GB | $30–40                |
| Amazon Bedrock           | 200 tasks × $4–6/task              | $800–1,200            |
| S3 (workspace)           | 100 GB storage                     | $5–10                 |
| Application Auto Scaling | Included with ECS                  | $0                    |
| CloudWatch               | Enhanced monitoring, alarms        | $5–15                 |
| **Total**                |                                    | **~$910–1,350/month** |

## Cost Optimization Tips

1. **Use Fargate Spot** — saves ~70% on compute (suitable for interruptible agent tasks)
2. **Scale to zero when idle** — set ECS service desired count to 0 when no tasks queued
3. **VPC endpoints for S3** — eliminates NAT Gateway charges for S3 traffic
4. **Prompt caching** — if using Bedrock prompt caching, reduces input token costs by up to 90%
5. **Right-size containers** — start with 0.5 vCPU / 1 GB; increase only for large codebases
6. **CloudWatch log retention** — set to 7–14 days for dev (default 30 days costs more)

## NAT Gateway Dominates Fixed Costs

The NAT Gateway ($0.045/hour = ~$33/month per AZ) is the largest fixed cost. Options:

- **Dev/test**: 1 AZ, accept reduced availability
- **Production**: 2 AZ (Multi-AZ) for resilience
- **Cost-sensitive**: Use VPC endpoints for AWS services (Bedrock, S3, Secrets Manager)
  to route traffic privately and bypass NAT Gateway charges for those services
