# College Management System

A Flask-based college administration application for managing students, faculty, departments, class sections, attendance, examinations, results, fees, assignments, materials, notifications, and audit records.

The project supports local development and several production-style deployments:

- Flask development server
- Docker container
- Native EC2 deployment with Gunicorn and Nginx
- Jenkins CI/CD deployment to Docker + Minikube on EC2
- Kubernetes manifests for a Minikube or Kubernetes cluster
- Terraform provisioning for AWS VPC, EC2, RDS MySQL, S3, and IAM

## Technology stack

| Area | Technology |
|---|---|
| Backend | Python 3.11, Flask 3.1 |
| Database | MySQL 8.0, SQLAlchemy, PyMySQL |
| Authentication | Flask-Login, Werkzeug password hashing |
| Forms/security | Flask-WTF, CSRF protection |
| Frontend | Jinja templates, Bootstrap 5, JavaScript |
| Application server | Gunicorn |
| Reverse proxy | Nginx |
| Storage | Amazon S3 through boto3 |
| Containerization | Docker |
| Orchestration | Kubernetes, Minikube |
| Infrastructure | Terraform |
| CI/CD | Jenkins |

## Features

- Role-based Admin, Faculty, and Student dashboards
- Granular permission checks for protected routes
- Student and faculty profiles
- Departments, academic years, semesters, subjects, and class sections
- Attendance sessions and attendance records
- Timed MCQ examinations with automated grading
- Internal/external marks, grades, and published results
- Fee records and payments
- Assignments, submissions, and study materials
- S3-backed document and media storage
- Notifications and audit logs
- Idempotent database bootstrap and initial-admin creation

## Repository layout

```text
backend/
  app.py                 Flask application factory
  config.py              Environment-based configuration
  database.py            Database create/seed/bootstrap utility
  models/                SQLAlchemy models
  routes/                Flask blueprints
  security/              RBAC permissions and decorators
  services/              Attendance, examination, result, and S3 services
  templates/             Jinja UI templates
  static/                CSS and JavaScript
infrastructure/          Jenkins-used AWS Terraform (VPC, EC2, RDS, S3)
terraform/               Alternate standalone AWS Terraform configuration
k8s/                     Kubernetes ConfigMap, Secret, Deployment, Service, and HPA
scripts/                 EC2 Docker and Minikube deployment scripts
config/                  Gunicorn systemd unit and Nginx configuration
database/schema.sql      SQL schema reference
Dockerfile               Container build
Jenkinsfile              Jenkins CI/CD pipeline
```

## Architecture

```text
Browser
   |
   | HTTP/HTTPS
   v
Nginx
   |
   | reverse proxy
   v
Gunicorn or Kubernetes Pod
   |
   | Flask application
   +----------------> Amazon RDS MySQL (private subnet)
   |
   +----------------> Amazon S3 (EC2 instance IAM role)
```

The application listens on port `5000` inside Docker. Native EC2 deployment uses Gunicorn on `127.0.0.1:8000` behind Nginx on port `80`. The Jenkins deployment exposes the Nginx/Minikube application on EC2 ports `80` and `8080`.

---

# Configuration

Copy the environment template before deployment:

```bash
cp .env.example backend/.env
```

Do not commit the populated `.env`, Terraform variable files, Kubernetes Secrets, private keys, RDS passwords, or generated Flask secrets.

## Environment variables

| Variable | Required | Purpose |
|---|---:|---|
| `FLASK_ENV` | Yes | `production` or `development` |
| `SECRET_KEY` | Production | Random Flask session and CSRF signing key |
| `DATABASE_URL` | Optional | Complete SQLAlchemy MySQL URL |
| `DATABASE_HOST` or `DB_HOST` | Yes if no `DATABASE_URL` | RDS or MySQL hostname |
| `DATABASE_PORT` or `DB_PORT` | No | Database port; default `3306` |
| `DATABASE_NAME` or `DB_NAME` | Yes if no `DATABASE_URL` | Database name |
| `DATABASE_USER` or `DB_USER` | Yes if no `DATABASE_URL` | Database username |
| `DATABASE_PASSWORD` or `DB_PASSWORD` | Yes if no `DATABASE_URL` | Database password |
| `DB_POOL_SIZE` | No | SQLAlchemy pool size; default `10` |
| `DB_MAX_OVERFLOW` | No | Pool overflow; default `20` |
| `DB_POOL_TIMEOUT` | No | Pool wait timeout; default `30` |
| `DB_POOL_RECYCLE` | No | Connection recycle time; default `1800` |
| `AWS_REGION` | Production | AWS region; default `ap-south-1` |
| `AWS_ACCESS_KEY_ID` | Optional | Static credentials only for non-AWS hosts |
| `AWS_SECRET_ACCESS_KEY` | Optional | Static credentials only for non-AWS hosts |
| `S3_BUCKET_NAME` | Yes | S3 bucket for uploaded files |
| `INITIAL_ADMIN_EMAIL` | Yes | Email used by database bootstrap |
| `INITIAL_ADMIN_PASSWORD` | Yes | Initial admin password; at least 12 characters |
| `SESSION_COOKIE_SECURE` | Recommended | Set `true` behind HTTPS |
| `MAIL_SERVER` | Optional | SMTP host |
| `MAIL_PORT` | Optional | SMTP port; default `587` |
| `MAIL_USE_TLS` | Optional | Enable SMTP TLS; default `true` |
| `MAIL_USERNAME` | Optional | SMTP username |
| `MAIL_PASSWORD` | Optional | SMTP password |
| `MAIL_DEFAULT_SENDER` | Optional | Notification sender address |
| `LOG_LEVEL` | No | Production default `WARNING` |

Generate a Flask secret key:

```bash
openssl rand -hex 32
```

On AWS EC2, prefer attaching an IAM instance role that allows `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, and `s3:ListBucket`. Do not put AWS access keys in `.env` when an instance role is available.

---

# Local development

Requirements:

- Python 3.11 or newer
- MySQL 8.0, or a compatible MySQL server

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt
cp .env.example backend/.env
```

Set at least these values in `backend/.env`:

```dotenv
FLASK_ENV=development
FLASK_DEBUG=1
DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
DATABASE_NAME=college_management
DATABASE_USER=root
DATABASE_PASSWORD=replace-me
SECRET_KEY=replace-me
S3_BUCKET_NAME=replace-me
INITIAL_ADMIN_EMAIL=admin@example.com
INITIAL_ADMIN_PASSWORD=replace-with-12-character-password
SESSION_COOKIE_SECURE=false
```

Create and seed the database:

```bash
cd backend
python database.py
```

Run the app:

```bash
python app.py
```

Open `http://127.0.0.1:5000`.

The health endpoint is `GET /health`. It verifies the database and returns `200` only when `SELECT 1` succeeds.

---

# Docker deployment

Build the image:

```bash
docker build -t college-management:latest .
```

Run with individual environment variables:

```bash
docker run -d \
  --name college-app \
  -p 8080:5000 \
  --restart unless-stopped \
  -e FLASK_ENV=production \
  -e SECRET_KEY="$(openssl rand -hex 32)" \
  -e DATABASE_HOST="<rds-hostname>" \
  -e DATABASE_PORT="3306" \
  -e DATABASE_NAME="college_management" \
  -e DATABASE_USER="<database-user>" \
  -e DATABASE_PASSWORD="<database-password>" \
  -e AWS_REGION="ap-south-1" \
  -e S3_BUCKET_NAME="<bucket-name>" \
  -e INITIAL_ADMIN_EMAIL="admin@example.com" \
  -e INITIAL_ADMIN_PASSWORD="<unique-12-character-password>" \
  -e SESSION_COOKIE_SECURE="true" \
  college-management:latest
```

Initialize the database once:

```bash
docker exec college-app python database.py
```

Verify:

```bash
curl --fail http://127.0.0.1:8080/health
docker logs --tail 100 college-app
```

The container runs as a non-root `appuser`, exposes port `5000`, starts three Gunicorn workers, and includes a Docker health check for `/health`.

---

# AWS infrastructure with Terraform

The repository contains two Terraform configurations:

- `infrastructure/` — used by `Jenkinsfile`; creates EC2 with Docker, Minikube, and Nginx bootstrapping
- `terraform/` — standalone AWS configuration

Use `infrastructure/` with the included Jenkins pipeline. Use `terraform/` for a standalone Terraform deployment.

## Prerequisites

- AWS account and credentials
- AWS CLI v2
- Terraform 1.6 or newer
- An existing EC2 key pair in `ap-south-1`
- A restricted SSH CIDR, ideally `YOUR_PUBLIC_IP/32`

Configure AWS credentials:

```bash
aws configure
aws sts get-caller-identity
```

## Provision with `infrastructure/`

```bash
cd infrastructure
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars`:

```hcl
aws_region         = "ap-south-1"
project_name       = "college-app"
ec2_instance_type  = "c7i-flex.large"
key_pair_name      = "your-existing-key-name"
allowed_ssh_cidr   = "YOUR_PUBLIC_IP/32"
db_name            = "college_management"
db_username        = "admin"
db_password        = "replace-with-a-strong-rds-password"
db_instance_class  = "db.t3.micro"
s3_bucket_prefix   = "college-app-media"
```

RDS passwords must be 8–41 printable ASCII characters and cannot contain `/`, `@`, double quotes, or spaces.

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Read outputs:

```bash
terraform output ec2_public_ip
terraform output rds_address
terraform output rds_port
terraform output rds_db_name
terraform output rds_username
terraform output s3_bucket_name
terraform output app_url
terraform output -raw rds_endpoint
```

The infrastructure creates:

- One public EC2 subnet and two private RDS subnets
- One EC2 Ubuntu host with an Elastic IP
- A private RDS MySQL 8.0 instance
- A private, encrypted, versioned S3 bucket
- EC2 IAM role permissions for S3
- Security groups that permit MySQL only from the EC2 security group

The EC2 instance is configured to bootstrap Docker, kubectl, Minikube, Nginx, MySQL client, and Trivy.

## Standalone `terraform/` configuration

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

Review `terraform/variables.tf` before deployment because this is an alternate configuration and may differ in naming or default values.

---

# Jenkins CI/CD deployment

`Jenkinsfile` is the repository's complete AWS deployment pipeline. It:

1. Optionally destroys or provisions infrastructure under `infrastructure/`
2. Builds the Docker image
3. Runs Trivy; HIGH and CRITICAL findings are reported, and CRITICAL findings fail the stage
4. Transfers the image and Kubernetes manifests to EC2
5. Loads the image into Minikube
6. Creates or updates the namespace, ConfigMap, and Secret
7. Rolls out the Kubernetes Deployment
8. Initializes and seeds RDS
9. Verifies S3 access
10. Configures Nginx and verifies `/health`

## Jenkins credentials

Create these Jenkins credentials:

| Credential ID | Type | Value |
|---|---|---|
| `aws-credentials` | AWS credentials | AWS access key and secret |
| `rds-password` | Secret text | RDS master password |
| `ec2-ssh-key` | SSH username with private key | Ubuntu username and the PEM private key |

Pipeline parameters:

| Parameter | Purpose |
|---|---|
| `PROVISION_INFRA` | Run Terraform apply |
| `DESTROY_INFRA` | Destroy Terraform-managed infrastructure instead of deploying |
| `KEY_PAIR_NAME` | Existing EC2 key-pair name |
| `EC2_HOST` | Optional EC2 IP; otherwise read from Terraform output |
| `RDS_HOST` | Optional RDS hostname; otherwise read from Terraform output |
| `S3_BUCKET` | Optional bucket name; otherwise read from Terraform output |

Run a normal deployment with `PROVISION_INFRA=true` and `DESTROY_INFRA=false`.

After deployment:

```text
http://<EC2_PUBLIC_IP>
http://<EC2_PUBLIC_IP>:8080
http://<EC2_PUBLIC_IP>/health
```

The current Jenkins flow generates a random Flask `SECRET_KEY` for each deployment and sets the sample initial administrator to `admin@college.edu` with an example password in the deployment script. For a real deployment, change the script to consume a Jenkins secret and a unique initial admin password rather than retaining a default password.

---

# Kubernetes deployment

The manifests run the app in namespace `college-management` with two replicas and a NodePort service on `30080`.

Before applying, replace placeholders in `k8s/secret.yaml` and review `k8s/configmap.yaml`.

Encode secrets:

```bash
echo -n '<database-password>' | base64
echo -n "$(openssl rand -hex 32)" | base64
echo -n '<initial-admin-password>' | base64
```

Apply:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
```

If using Minikube:

```bash
minikube start --driver=docker --cpus=2 --memory=2200mb
kubectl rollout status deployment/college-app -n college-management
kubectl get pods,svc,hpa -n college-management
minikube service college-app-service -n college-management --url
```

Initialize the database:

```bash
POD="$(kubectl get pod -n college-management -l app=college-app -o jsonpath='{.items[0].metadata.name}')"
kubectl exec -n college-management "$POD" -- python database.py
kubectl exec -n college-management "$POD" -- curl --fail http://127.0.0.1:5000/health
```

The Deployment requires these environment names:

- ConfigMap: `FLASK_ENV`, `SESSION_COOKIE_SECURE`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `AWS_REGION`, `S3_BUCKET_NAME`, `INITIAL_ADMIN_EMAIL`
- Secret: `DB_PASSWORD`, `SECRET_KEY`, `INITIAL_ADMIN_PASSWORD`

For the Jenkins-generated cluster, the pipeline creates these values dynamically instead of applying the placeholder files.

---

# Native EC2 deployment

This path uses `scripts/deploy.sh`, Nginx, and a systemd-managed Gunicorn service.

1. Provision infrastructure and obtain the RDS endpoint, S3 bucket, and EC2 public IP.
2. SSH to EC2:

   ```bash
   ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
   ```

3. Clone the repository and create the protected environment file:

   ```bash
   git clone https://github.com/bharatsairamkadali02/collage-management-project02.git
   cd collage-management-project02
   sudo install -d -m 0755 /opt/college-app
   sudo cp .env.example /opt/college-app/.env
   sudo chown root:root /opt/college-app/.env
   sudo chmod 600 /opt/college-app/.env
   sudo nano /opt/college-app/.env
   ```

4. Populate real RDS, S3, secret-key, and initial-admin values.
5. Run:

   ```bash
   sudo bash scripts/deploy.sh
   ```

The script:

- Installs Python, Nginx, build tools, and MySQL client libraries
- Synchronizes the repository to `/opt/college-app`
- Creates a virtual environment
- Installs `backend/requirements.txt`
- Creates missing tables and seeds roles, permissions, academic structure, and the initial admin
- Installs the systemd and Nginx configurations
- Restarts both services

Useful operations:

```bash
sudo systemctl status college-management
sudo systemctl restart college-management
sudo journalctl -u college-management -f
sudo systemctl status nginx
sudo nginx -t
curl --fail http://127.0.0.1/health
```

Database initialization is idempotent but does not reset an existing administrator password or alter existing table schemas. Use reviewed migrations for schema changes.

---

# HTTPS

The application is not secure for real data over plain HTTP. Set `SESSION_COOKIE_SECURE=true`, configure a domain, and terminate TLS.

For a DNS-managed EC2 server with Nginx:

```bash
sudo apt-get update
sudo apt-get install -y certbot python3-certbot-nginx
sudo certbot --nginx -d college.example.com
```

Create a DNS `A` record for the EC2 Elastic IP, update `/opt/college-app/.env`, set `SESSION_COOKIE_SECURE=true`, and restart:

```bash
sudo systemctl restart college-management
sudo nginx -t
sudo systemctl reload nginx
```

Certbot manages certificate renewal on supported Ubuntu installations.

---

# Database initialization

`backend/database.py` bootstraps:

- All SQLAlchemy tables
- Admin, Faculty, and Student roles
- Granular permissions and role mappings
- Departments, academic-year, semesters, sections, and subjects
- The initial administrator

Run it only after database connectivity and required environment variables are available:

```bash
cd backend
python database.py
```

The initial administrator is identified by `INITIAL_ADMIN_EMAIL`. A password shorter than 12 characters or one beginning with `REPLACE_WITH` is rejected.

Existing users are not reset, and existing schemas are not migrated. Preserve database backups and use explicit migration tooling before changing production models.

---

# Operations and troubleshooting

## Health check

```bash
curl -i http://<host>/health
```

Expected response:

```json
{"status":"ok"}
```

Database failure returns HTTP `503`.

## Docker

```bash
docker ps
docker logs --tail 200 college-app
docker exec college-app python database.py
docker restart college-app
```

## Native EC2

```bash
sudo systemctl status college-management nginx
sudo journalctl -u college-management -n 200 --no-pager
sudo tail -n 200 /var/log/nginx/college-management-error.log
sudo nginx -t
```

## Kubernetes

```bash
kubectl get pods -n college-management
kubectl describe pod -n college-management -l app=college-app
kubectl logs -n college-management -l app=college-app --tail=200
kubectl rollout status deployment/college-app -n college-management
```

## Common issues

- **Database connection refused:** Confirm RDS security-group access from EC2, private-DNS reachability, and database host/port.
- **Missing environment variable:** Production startup validates `SECRET_KEY`, database settings, and `S3_BUCKET_NAME`.
- **S3 access denied:** Confirm the EC2 or Pod IAM credential path and bucket policy/IAM permissions.
- **Session lost or login loops:** Set `SESSION_COOKIE_SECURE=true` only after HTTPS is active.
- **CSRF or upload failures:** Confirm HTTPS/host routing and remain under the `50 MB` upload limit.
- **Kubernetes pods crash:** Confirm ConfigMap keys, Secret keys, RDS reachability, and `/health`.
- **High or critical Trivy findings:** Review `trivy-report.txt` from Jenkins and rebuild with patched packages/base images.

## Security checklist

- Use HTTPS and set `SESSION_COOKIE_SECURE=true`
- Restrict SSH to a fixed administrative IP
- Keep RDS private and accessible only from the EC2 security group
- Use IAM roles instead of static AWS keys on AWS
- Keep `.env`, Terraform state, Kubernetes Secrets, and PEM keys out of Git
- Use a unique initial administrator password
- Enable or configure database backups and S3 lifecycle/recovery policies
- Patch OS packages and rebuild containers regularly
- Restrict direct access to EC2 port `5000` in production network rules
- Change the default Jenkins/admin credentials before a real deployment

## Maintenance

```bash
# Pull new application code
git pull

# Native EC2 redeployment
sudo bash scripts/deploy.sh

# Docker rebuild and restart
docker build -t college-management:latest .
docker rm -f college-app
# Re-run the docker run command with production environment variables

# Kubernetes rolling update after loading the new image
kubectl rollout restart deployment/college-app -n college-management
kubectl rollout status deployment/college-app -n college-management

# Terraform changes
terraform plan
terraform apply
```
