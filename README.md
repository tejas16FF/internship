# FastAPI AWS CI/CD

A FastAPI Python app with Docker and Terraform for AWS CI/CD: EC2, RDS, S3, Route 53, ALB, ECR, and GitHub Actions.

## Project structure

```
fastapi-aws-cicd/
├── app/
│   ├── main.py           # FastAPI app
│   ├── api/              # Routes (health, items)
│   └── core/             # Config
├── terraform/            # AWS infra (VPC, EC2, RDS, S3, Route 53, ALB, ECR)
├── .github/workflows/    # CI/CD (test, build+push ECR, deploy via SSM)
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Local development

```bash
# Python
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload

# Or with Docker Compose (app + Postgres)
docker compose up --build
# API: http://localhost:8000  Docs: http://localhost:8000/docs
```

## Docker

```bash
docker build -t fastapi-cicd .
docker run -p 8000:8000 -e AWS_REGION=us-east-1 fastapi-cicd
```

## Terraform (AWS)

### Prerequisites

- [Terraform](https://www.terraform.io/downloads) >= 1.0
- AWS CLI configured (`aws configure`) or env vars `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`

### Deploy infrastructure

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars: set db_username, db_password (and optionally domain_name)

terraform init
terraform plan
terraform apply
```

### Outputs

- `ecr_repository_url` – use this in CI to push images
- `ec2_public_ip` / `ec2_public_dns` – instance access
- `alb_dns_name` – ALB URL (e.g. `http://<alb_dns_name>`)
- `rds_endpoint` – RDS host (for migrations or DB clients)
- `s3_bucket_name` – S3 bucket for app assets

### Optional: remote state

In `main.tf`, uncomment the `backend "s3"` block and set:

- `bucket` – S3 bucket for state
- `key` – e.g. `fastapi-cicd/terraform.tfstate`
- `dynamodb_table` – for locking (create a table with LockID)

## CI/CD (GitHub Actions)

1. **Secrets** (repo Settings → Secrets and variables → Actions):
   - **OIDC (recommended):** `AWS_ROLE_ARN` (IAM role with ECR push, SSM SendCommand, EC2 describe).
   - **Or:** `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` (with same permissions).

2. **Workflow:**
   - **Push to `main`/`master`:** run tests → build Docker image → push to ECR (`latest` + git SHA) → deploy to EC2 via SSM (pull new image, restart container).

3. **ECR repository name:** must match Terraform (default `fastapi-cicd`). Set `ECR_REPOSITORY` in the workflow if you use another name.

4. **First deploy:** run `terraform apply` once so EC2, RDS, S3, ALB, and ECR exist. Push an image to ECR (e.g. from your machine or a one-off workflow run), then either set `ecr_image_tag` and re-apply or run the GitHub Actions deploy job after the first push from CI.

## AWS resources created

| Resource   | Purpose                    |
|-----------|----------------------------|
| VPC       | Network, public/private subnets, NAT |
| ALB       | HTTP (80) → EC2:8000       |
| EC2       | Runs Docker container (FastAPI) |
| RDS       | PostgreSQL 16 (private subnets) |
| S3        | App bucket (versioned, encrypted) |
| ECR       | Docker image registry      |
| Route 53  | Optional A record for domain → ALB |
| SSM       | Parameters for DB URL and S3 bucket |
| IAM       | EC2 role (ECR, S3, SSM, SSM Run Command) |

## Environment variables (app)

- `DATABASE_URL` – Postgres URL (set via SSM in production).
- `AWS_REGION` – e.g. `us-east-1`.
- `S3_BUCKET` – bucket name (set via SSM in production).

See `app/core/config.py` and `terraform/ssm.tf`.
