# Python DevOps CI/CD: GitHub Actions + Docker + AWS EKS

A portfolio project that tests a Python API, builds a Docker image, pushes it to Amazon ECR, and deploys it to Amazon EKS.

> **Cost warning:** EKS clusters, EC2 worker nodes, load balancers, and ECR storage can incur AWS charges. Delete the resources when finished. Never commit AWS credentials, kubeconfig files, or secrets.

## Architecture

```text
Git push / pull request
        |
        v
GitHub Actions ----> Install dependencies ----> pytest
        |
        +-- main branch only --> GitHub OIDC --> AWS IAM role
                                               |
                                               v
                                         Docker build
                                               |
                                               v
                                         Amazon ECR
                                               |
                                               v
                                         Amazon EKS
                                               |
                                               v
                                      Kubernetes rollout
                                               |
                                               v
                                      LoadBalancer Service
```

## Files

```text
app/main.py
tests/test_main.py
requirements.txt
requirements-dev.txt
Dockerfile
.github/workflows/ci-cd.yml
k8s/namespace.yaml
k8s/deployment.yaml
k8s/service.yaml
Jenkinsfile
README.md
```

## 1. Run locally

Install Python 3.12+, then:

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1

pip install -r requirements-dev.txt
pytest -v
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/` and `http://127.0.0.1:8000/health`.

## 2. Build with Docker

```bash
docker build -t devops-api:local .
docker run --rm -p 8000:8000 devops-api:local
```

## 3. Provision AWS

You need an AWS account and AWS CLI, eksctl, kubectl, and Docker installed. Configure the AWS CLI with an identity allowed to create IAM, ECR, EKS, EC2, and networking resources. Choose a region and use it consistently.

```bash
export AWS_REGION=ap-south-1
export EKS_CLUSTER_NAME=devops-demo-eks
export ECR_REPOSITORY=devops-api
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

Create the ECR repository:

```bash
aws ecr create-repository \
  --repository-name "$ECR_REPOSITORY" \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION"
```

Create a small learning EKS cluster (this can take several minutes and incurs charges):

```bash
eksctl create cluster \
  --name "$EKS_CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --nodes 2 \
  --node-type t3.medium \
  --managed
```

Configure and verify kubectl:

```bash
aws eks update-kubeconfig --name "$EKS_CLUSTER_NAME" --region "$AWS_REGION"
kubectl get nodes
```

Ensure the EKS managed node group's instance role can pull from ECR (normally attach the AWS-managed `AmazonEC2ContainerRegistryReadOnly` policy).

## 4. Configure GitHub OIDC access to AWS

This project uses short-lived GitHub OIDC credentials, not long-lived AWS access keys.

### 4.1 Add the OIDC provider

In AWS Console: IAM → Identity providers → Add provider → OpenID Connect.

- URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

Reuse the provider if it already exists in your AWS account.

### 4.2 Create the GitHub Actions IAM role

Create an IAM role using Web identity with that provider. Restrict its trust policy to your GitHub repository and the `main` branch. Replace all placeholders:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_OWNER/YOUR_REPOSITORY:ref:refs/heads/main"
      }
    }
  }]
}
```

### 4.3 Attach an IAM permissions policy

Replace the account ID, region, and cluster name as needed:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart",
        "ecr:DescribeImages"
      ],
      "Resource": "arn:aws:ecr:YOUR_AWS_REGION:YOUR_AWS_ACCOUNT_ID:repository/devops-api"
    },
    {
      "Effect": "Allow",
      "Action": ["eks:DescribeCluster"],
      "Resource": "arn:aws:eks:YOUR_AWS_REGION:YOUR_AWS_ACCOUNT_ID:cluster/devops-demo-eks"
    }
  ]
}
```

### 4.4 Grant the role access to Kubernetes

EKS IAM authentication does not automatically grant Kubernetes permissions. Create an EKS access entry for the GitHub role:

```bash
export GITHUB_ROLE_ARN=arn:aws:iam::<ACCOUNT_ID>:role/<GITHUB_ACTIONS_ROLE_NAME>

aws eks create-access-entry \
  --cluster-name "$EKS_CLUSTER_NAME" \
  --principal-arn "$GITHUB_ROLE_ARN" \
  --region "$AWS_REGION"
```

For a disposable learning cluster only, associate cluster-admin:

```bash
aws eks associate-access-policy \
  --cluster-name "$EKS_CLUSTER_NAME" \
  --principal-arn "$GITHUB_ROLE_ARN" \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster \
  --region "$AWS_REGION"
```

**Production warning:** Cluster-admin is broad. Replace it with a least-privilege access policy or Kubernetes RBAC role limited to the `demo` namespace and required resources/actions.

## 5. Configure GitHub repository variables and secret

GitHub repository → Settings → Secrets and variables → Actions.

Add these **Variables**:

| Name | Example |
|---|---|
| `AWS_REGION` | `ap-south-1` |
| `ECR_REPOSITORY` | `devops-api` |
| `EKS_CLUSTER_NAME` | `devops-demo-eks` |

Add this **Secret**:

| Name | Value |
|---|---|
| `AWS_ROLE_TO_ASSUME` | Full ARN of the GitHub Actions IAM role |

Do not create AWS access-key secrets for this workflow. OIDC is used instead.

## 6. Push the project to GitHub

Create an empty GitHub repository, e.g. `devops-cicd-aws-eks`, then run from this folder:

```bash
git init
git add .
git commit -m "Add Python AWS EKS CI/CD project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/devops-cicd-aws-eks.git
git push -u origin main
```

Pull requests run tests. Pushes to `main` run tests, build and push the image to ECR, then deploy to EKS.

## 7. Verify deployment

GitHub → Actions → open the latest `CI-CD to Amazon EKS` workflow run.

From a terminal with cluster access:

```bash
kubectl get deployments,pods,services -n demo
kubectl rollout status deployment/devops-api -n demo
kubectl get service devops-api -n demo
```

Get the AWS load balancer hostname:

```bash
kubectl get service devops-api -n demo \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Open `http://<LOAD_BALANCER_HOSTNAME>/` and `http://<LOAD_BALANCER_HOSTNAME>/health`.

Wait a few minutes for the load balancer to provision. This demo uses a basic HTTP LoadBalancer Service. For production, configure TLS, ingress or AWS Load Balancer Controller, DNS, and appropriate network/security controls.

## 8. End-to-end test

1. Change the message in `app/main.py`.
2. Commit and push to `main`.
3. Open GitHub → Actions.
4. Confirm tests pass, the image is pushed, and the EKS rollout succeeds.
5. Refresh the API endpoint to see the updated response.

Create a feature branch and pull request to confirm tests run without deployment.

## 9. Jenkins alternative

The included `Jenkinsfile` demonstrates checkout, Python dependency installation, unit tests, and Docker image build. The Jenkins agent needs Python 3, Docker, and Docker daemon access. This Jenkinsfile is an optional CI example; GitHub Actions performs the configured EKS deployment.

## 10. Cleanup AWS resources

Delete the Kubernetes namespace first so the cloud load balancer can be removed, then delete EKS and ECR:

```bash
kubectl delete namespace demo

eksctl delete cluster \
  --name "$EKS_CLUSTER_NAME" \
  --region "$AWS_REGION"

aws ecr delete-repository \
  --repository-name "$ECR_REPOSITORY" \
  --force \
  --region "$AWS_REGION"
```

Also remove the dedicated IAM role/policy and OIDC provider if no other workflow uses them. Check AWS Billing for remaining resources.

## Troubleshooting

- **OIDC role assumption denied:** Check provider URL/audience, role trust policy, owner/repository spelling, branch claim, and workflow `id-token: write`.
- **ECR push denied:** Check ECR permissions, repository ARN, and AWS region.
- **kubectl unauthorized:** Check EKS access entry and the role's Kubernetes access policy/RBAC permissions.
- **Image pull backoff:** Check EKS node role ECR read permissions and inspect `kubectl describe pod`.
- **No load balancer hostname:** Wait, then inspect `kubectl describe service devops-api -n demo`.
- **Empty workflow variables:** Check repository Actions variables and exact spelling.

## Resume project description

Built an automated CI/CD pipeline for a Python REST API using GitHub Actions, Docker, Amazon ECR, and Amazon EKS. Implemented automated unit testing, GitHub OIDC-based AWS authentication, container image publishing, and Kubernetes rolling deployments.

**Learning project, not a hardened production platform.** Consider adding dependency and image scanning, release approvals, TLS, observability, autoscaling, backup/recovery, and least-privilege Kubernetes RBAC before production use.
