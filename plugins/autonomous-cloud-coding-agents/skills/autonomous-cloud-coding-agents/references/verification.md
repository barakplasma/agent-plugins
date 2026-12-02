# Post-Deploy Verification Checklist

Run these checks after `cdk deploy --all` completes.

## 1. CloudFormation Stack Status

```bash
aws cloudformation describe-stacks \
  --query 'Stacks[?contains(StackName, `AutonomousAgents`)].{Name:StackName,Status:StackStatus}' \
  --output table
```

Expected: all stacks show `CREATE_COMPLETE` or `UPDATE_COMPLETE`.

## 2. ECS Cluster

```bash
CLUSTER=$(aws cloudformation describe-stacks \
  --query 'Stacks[?contains(StackName,`AutonomousAgents`)].Outputs[?OutputKey==`ClusterName`].OutputValue' \
  --output text)

aws ecs describe-clusters --clusters $CLUSTER \
  --query 'clusters[0].{Status:status,ActiveServices:activeServicesCount,RunningTasks:runningTasksCount}'
```

Expected: `Status: ACTIVE`, `ActiveServices: 1`.

## 3. ECR Repository and Image

```bash
ECR_REPO=$(aws cloudformation describe-stacks \
  --query 'Stacks[?contains(StackName,`AutonomousAgents`)].Outputs[?OutputKey==`EcrRepositoryUri`].OutputValue' \
  --output text)

aws ecr describe-images --repository-name ${ECR_REPO##*/} \
  --query 'imageDetails[0].{Tag:imageTags[0],Pushed:imagePushedAt,Size:imageSizeInBytes}' \
  --output table
```

Expected: at least one image with a recent push date.

## 4. SQS Queue

```bash
QUEUE_URL=$(aws cloudformation describe-stacks \
  --query 'Stacks[?contains(StackName,`AutonomousAgents`)].Outputs[?OutputKey==`TaskQueueUrl`].OutputValue' \
  --output text)

aws sqs get-queue-attributes \
  --queue-url $QUEUE_URL \
  --attribute-names All \
  --query 'Attributes.{Messages:ApproximateNumberOfMessages,InFlight:ApproximateNumberOfMessagesNotVisible,DLQ:RedrivePolicy}'
```

Expected: `Messages: 0`, `DLQ` policy present.

## 5. Secrets Manager

```bash
aws secretsmanager list-secrets \
  --filter Key=name,Values=/autonomous-agents/ \
  --query 'SecretList[].{Name:Name,LastAccessed:LastAccessedDate}' \
  --output table
```

Expected: GitHub App secrets are listed (private-key, app-id, installation-id).

## 6. Amazon Bedrock Model Access

```bash
aws bedrock list-foundation-models \
  --by-provider Anthropic \
  --query 'modelSummaries[?contains(modelId,`claude`)].{Model:modelId,Status:modelLifecycle.status}' \
  --output table
```

Verify the target Claude model shows `ACTIVE` status.

Optionally, test a minimal invocation:

```bash
aws bedrock-runtime invoke-model \
  --model-id anthropic.claude-3-5-sonnet-20241022-v2:0 \
  --body '{"anthropic_version":"bedrock-2023-05-31","max_tokens":10,"messages":[{"role":"user","content":"Hi"}]}' \
  --cli-binary-format raw-in-base64-out \
  /tmp/bedrock-test.json && cat /tmp/bedrock-test.json
```

## 7. VPC Networking

```bash
VPC_ID=$(aws cloudformation describe-stacks \
  --query 'Stacks[?contains(StackName,`AutonomousAgents`)].Outputs[?OutputKey==`VpcId`].OutputValue' \
  --output text)

# Verify NAT Gateway is active
aws ec2 describe-nat-gateways \
  --filter Name=vpc-id,Values=$VPC_ID \
  --query 'NatGateways[].{Id:NatGatewayId,State:State}' \
  --output table
```

Expected: NAT Gateway in `available` state.

## 8. End-to-End Test Task

```bash
# Submit a minimal test task
aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body '{
    "task": "Create a file called verification-test.txt with the text Autonomous agent verified successfully!",
    "repo": "OWNER/REPO",
    "branch": "main"
  }'

echo "Task submitted. Watching CloudWatch logs..."

# Tail logs (Ctrl+C after the agent completes)
aws logs tail /ecs/autonomous-agents --follow
```

Expected within 3–5 minutes:

- ECS task starts (visible in `aws ecs list-tasks --cluster $CLUSTER`)
- CloudWatch logs show agent initializing, cloning repo, and running the task
- A pull request appears in the target GitHub repository

## Common Failure Modes

| Symptom                         | Likely cause                                      | Fix                                        |
| ------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| ECS task stops immediately      | Missing Bedrock model access                      | Enable model access in Bedrock console     |
| Task moves to DLQ               | GitHub credentials missing/incorrect              | Verify Secrets Manager paths and values    |
| No logs in CloudWatch           | ECS execution role missing ECR/CloudWatch perms   | Check task execution role policies         |
| `AccessDeniedException` in logs | IAM task role too restrictive                     | Add required Bedrock/S3/SQS permissions    |
| Slow task startup (>5 min)      | Large container image; consider multi-stage build | Optimize Dockerfile; use ECR image caching |

See [troubleshooting.md](troubleshooting.md) for detailed diagnosis steps.
