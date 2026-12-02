# Troubleshooting

## Diagnosis Workflow

```
Task submitted → check SQS → check ECS task started → check CloudWatch logs → check GitHub
```

## Frequently Seen Issues

### ECS Task Fails to Start

**Symptom:** Task is submitted but no ECS task appears.

**Check:**

```bash
aws ecs list-tasks --cluster $CLUSTER --desired-status STOPPED \
  --query 'taskArns[]' --output text | head -1 | xargs -I{} \
  aws ecs describe-tasks --cluster $CLUSTER --tasks {} \
  --query 'tasks[0].stoppedReason'
```

**Common causes:**

| Stopped reason                      | Fix                                                          |
| ----------------------------------- | ------------------------------------------------------------ |
| `CannotPullContainerError`          | Check ECR permissions on execution role; verify image exists |
| `ResourceInitializationError`       | Check ECS execution role has `secretsmanager:GetSecretValue` |
| `Essential container exited with 1` | Container crashed on startup — check CloudWatch logs         |
| `Fargate capacity unavailable`      | Add `ON_DEMAND` as fallback capacity provider                |

---

### AccessDeniedException in Logs

**Symptom:** CloudWatch logs show `AccessDeniedException` for Bedrock, S3, or Secrets Manager.

**Diagnosis:**

```bash
# Find the task role ARN
TASK_ROLE=$(aws ecs describe-task-definition \
  --task-definition autonomous-agents \
  --query 'taskDefinition.taskRoleArn' --output text)

# Simulate the agent's call
aws iam simulate-principal-policy \
  --policy-source-arn $TASK_ROLE \
  --action-names bedrock:InvokeModel \
  --resource-arns "arn:aws:bedrock:REGION::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0"
```

**Fix:** Add the missing permission to the task role inline policy or attach a managed policy.

---

### GitHub Authentication Failure

**Symptom:** Logs show `401 Unauthorized` or `Bad credentials` when cloning/pushing.

**Diagnosis:**

```bash
# Verify the secret exists and is readable
aws secretsmanager get-secret-value \
  --secret-id "/autonomous-agents/github/app-id" \
  --query 'SecretString' --output text

# Verify the private key format (should start with -----BEGIN RSA PRIVATE KEY-----)
aws secretsmanager get-secret-value \
  --secret-id "/autonomous-agents/github/private-key" \
  --query 'SecretString' --output text | head -1
```

**Common causes:**

- Private key was stored with extra whitespace or encoding issues → re-create the secret with
  `file://` flag: `aws secretsmanager put-secret-value --secret-id ... --secret-string file://key.pem`
- Wrong installation ID → re-check the URL after installing the app:
  `https://github.com/settings/installations/INSTALLATION_ID`
- GitHub App not installed on the target repository → re-install with correct repo scope

---

### Bedrock Model Not Found

**Symptom:** `ValidationException: The provided model identifier is invalid`.

**Fix:**

1. Confirm the model ID matches what CDK deploys: check the CDK config or CloudFormation parameters
2. Confirm model access is enabled in the Bedrock console for your region
3. Some Claude models require explicit access request approval — check the Bedrock console
   **Model access** page

```bash
aws bedrock get-foundation-model \
  --model-identifier anthropic.claude-3-5-sonnet-20241022-v2:0 \
  --query 'modelDetails.{ModelId:modelId,Status:modelLifecycle.status}'
```

---

### Tasks Stuck in Queue (Never Processed)

**Symptom:** Messages pile up in SQS but no ECS tasks start.

**Check ECS service events:**

```bash
SERVICE=$(aws cloudformation describe-stacks \
  --query 'Stacks[?contains(StackName,`AutonomousAgents`)].Outputs[?OutputKey==`ServiceName`].OutputValue' \
  --output text)

aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].events[:5]'
```

**Check ECS capacity:**

```bash
aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].{Desired:desiredCount,Running:runningCount,Pending:pendingCount}'
```

If `desiredCount: 0`, the service is scaled to zero — increase it manually or configure
auto-scaling based on SQS queue depth.

---

### Slow Task Startup (>5 Minutes)

**Likely cause:** Large container image being pulled from ECR on every task start.

**Fix:**

1. Reduce image size with multi-stage Docker builds
2. Enable ECR image caching at the ECS task level (supported in Fargate 1.4.0+)
3. Use `docker pull` with layer caching in the CI pipeline that builds the image

---

### CloudWatch Logs Missing

**Symptom:** ECS task ran but no logs appear in CloudWatch.

**Check the log driver configuration in the task definition:**

```bash
aws ecs describe-task-definition --task-definition autonomous-agents \
  --query 'taskDefinition.containerDefinitions[0].logConfiguration'
```

Expected:

```json
{
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/autonomous-agents",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "ecs"
  }
}
```

If the log group is missing:

```bash
aws logs create-log-group --log-group-name /ecs/autonomous-agents
```

---

## Getting Help

- **Sample repo issues:** https://github.com/aws-samples/sample-autonomous-cloud-coding-agents/issues
- **AWS Support:** open a case in the AWS Support console
- **CloudWatch Log Insights** for structured log queries:

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```
