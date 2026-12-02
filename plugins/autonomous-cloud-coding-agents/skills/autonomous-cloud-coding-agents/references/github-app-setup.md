# GitHub App Setup

## Why a GitHub App?

A GitHub App provides fine-grained, repository-scoped permissions with short-lived tokens — safer
than a Personal Access Token (PAT) and appropriate for automated systems.

## Create the GitHub App

1. Navigate to **GitHub.com → Settings → Developer settings → GitHub Apps**
   (or **Organization Settings → Developer settings** for org-level apps)
2. Click **New GitHub App**
3. Fill in the form:

   | Field          | Value                                                                  |
   | -------------- | ---------------------------------------------------------------------- |
   | App name       | `Autonomous Coding Agents` (or any unique name)                        |
   | Homepage URL   | `https://github.com/aws-samples/sample-autonomous-cloud-coding-agents` |
   | Webhook URL    | Leave as placeholder; update after CDK deploy                          |
   | Webhook secret | Generate a random string (save it — needed for Secrets Manager)        |

4. Set **Repository permissions**:

   | Permission      | Access level |
   | --------------- | ------------ |
   | Contents        | Read & write |
   | Pull requests   | Read & write |
   | Issues          | Read & write |
   | Metadata        | Read-only    |
   | Checks          | Read & write |
   | Commit statuses | Read & write |

5. Set **Subscribe to events**: `Push`, `Pull request`, `Issues`
6. Set **Where can this GitHub App be installed?** → `Only on this account`
7. Click **Create GitHub App**

After creation:

- Note the **App ID** shown at the top of the app settings page
- Scroll to **Private keys** → **Generate a private key** → download the `.pem` file

## Install the App on a Repository

1. From the app settings page, click **Install App**
2. Choose your account or organization
3. Select **Only select repositories** → choose the target repository
4. Click **Install**
5. After installation, the URL contains the **Installation ID**:
   `https://github.com/settings/installations/INSTALLATION_ID`

## Store Credentials in AWS Secrets Manager

```bash
REGION=us-east-1  # match your deployment region

# GitHub App private key
aws secretsmanager create-secret \
  --region $REGION \
  --name "/autonomous-agents/github/private-key" \
  --description "GitHub App private key for autonomous coding agents" \
  --secret-string file://your-app-name.YYYY-MM-DD.private-key.pem

# GitHub App ID
aws secretsmanager create-secret \
  --region $REGION \
  --name "/autonomous-agents/github/app-id" \
  --secret-string "YOUR_APP_ID"

# GitHub App installation ID
aws secretsmanager create-secret \
  --region $REGION \
  --name "/autonomous-agents/github/installation-id" \
  --secret-string "YOUR_INSTALLATION_ID"

# Webhook secret (if using webhook-triggered tasks)
aws secretsmanager create-secret \
  --region $REGION \
  --name "/autonomous-agents/github/webhook-secret" \
  --secret-string "YOUR_WEBHOOK_SECRET"
```

## Alternative: Personal Access Token (Simpler Dev Setup)

For local testing or development environments where GitHub App setup is too complex:

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens**
2. Click **Generate new token**
3. Set expiration (90 days max for security)
4. Set **Repository access** → **Only select repositories** → target repo
5. Set permissions: **Contents** (Read & write), **Pull requests** (Read & write)
6. Click **Generate token** and copy the value

```bash
aws secretsmanager create-secret \
  --region $REGION \
  --name "/autonomous-agents/github/pat" \
  --secret-string "github_pat_XXXX..."
```

**Note:** PATs don't support webhook-based task triggering. Use SQS direct submission only.

## Update the CDK Stack Configuration

After storing secrets, update the CDK context (or environment file) to point to the secret paths:

```typescript
// In cdk.json or your CDK app:
{
  "context": {
    "githubAppIdSecretPath": "/autonomous-agents/github/app-id",
    "githubAppKeySecretPath": "/autonomous-agents/github/private-key",
    "githubInstallationIdSecretPath": "/autonomous-agents/github/installation-id"
  }
}
```

## Update the Webhook URL After Deploy

After `cdk deploy`, CloudFormation outputs an API Gateway or Application Load Balancer URL.
Update the GitHub App webhook:

1. Go to your GitHub App settings → **Webhook URL**
2. Replace the placeholder with the CDK output URL
3. Click **Save changes**
4. Click **Redeliver** on any pending deliveries to test connectivity
