# Student Attendance App

A two-tier web application for tracking student attendance, built with **Flask** and **MySQL**, containerised with **Docker**, shipped by a **GitHub Actions** CI/CD pipeline, and deployable to **Amazon EKS** (Elastic Kubernetes Service).

![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonaws&logoColor=white)

---

## Table of contents

- [Features](#features)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Configuration](#configuration)
- [Run locally](#run-locally)
- [API endpoints](#api-endpoints)
- [CI/CD with GitHub Actions](#cicd-with-github-actions)
- [Deploy to Amazon EKS](#deploy-to-amazon-eks)
- [Troubleshooting](#troubleshooting)
- [Clean up](#clean-up)

---

## Features

- Register a student; they are marked **Present** for today automatically.
- Mark a student **Absent**.
- View all attendance records, newest first.
- Analytics page with Present vs Absent counts for a date range, overall or for a single student.
- Database and tables are created automatically on startup.

## Architecture

```
                 ┌──────────────────────────────┐
   Browser ───▶  │  Flask app  (port 5000)      │
                 │  app/routes.py, templates    │
                 └──────────────┬───────────────┘
                                │ mysql-connector
                 ┌──────────────▼───────────────┐
                 │  MySQL  (port 3306)          │
                 │  attendance_db               │
                 └──────────────────────────────┘
```

On EKS, the same two tiers run as Pods in the `two-tier-ns` namespace: MySQL behind a `ClusterIP` Service (reachable only inside the cluster) and the Flask app behind a `LoadBalancer` Service (reachable from the internet on port 80).

**Database schema**

| Table        | Columns                                                                  |
|--------------|--------------------------------------------------------------------------|
| `students`   | `id` (PK), `name`                                                        |
| `attendance` | `id` (PK), `student_id` (FK → students, cascade delete), `date`, `status` (`Present` / `Absent`) |

## Project structure

```
.
├── app/
│   ├── __init__.py          # Creates the Flask app and initialises the DB
│   ├── database.py          # Connection settings and table creation
│   ├── models.py            # SQL queries
│   ├── routes.py            # HTTP endpoints
│   ├── static/styles.css
│   └── templates/           # index, attendance, analytics pages
├── eks-manifest/            # Kubernetes manifests for EKS
│   ├── namespace.yaml
│   ├── mysql-secrets.yml
│   ├── mysql-configmap.yml
│   ├── mysql-deployment.yml
│   ├── mysql-svc.yml
│   ├── two-tier-app-deployment.yml
│   └── two-tier-app-svc.yml
├── run_containers/          # Plain `docker run` commands
├── .github/workflows/main.yml  # CI/CD pipeline
├── Dockerfile
├── compose.yml              # Docker Compose (with DB healthcheck)
├── docker-compose.yml       # Docker Compose (simpler variant)
├── multi-single-file        # Reference: single-stage vs multi-stage Dockerfile
├── requirements.txt
└── run.py                   # Entry point
```

## Configuration

The app reads its database settings from environment variables:

| Variable      | Default         | Description                                   |
|---------------|-----------------|-----------------------------------------------|
| `DB_HOST`     | `localhost`     | MySQL host (`db` in Compose, `mysql` on EKS)  |
| `DB_USER`     | `root`          | MySQL user                                    |
| `DB_PASSWORD` | `root`          | MySQL password                                |
| `DB_NAME`     | `attendance_db` | Database name                                 |
| `FLASK_DEBUG` | `0`             | Set to `1` to enable Flask debug mode         |

> **Note:** `root` / `root` is a lab default. Use a strong password for anything beyond local testing.

## Run locally

### Option 1: Docker Compose (recommended)

```bash
docker compose -f compose.yml up --build
```

Open <http://localhost:5000>. Stop with `docker compose -f compose.yml down` (add `-v` to delete the database volume).

### Option 2: Plain Docker

```bash
docker network create my_network

docker run -d --name mysql-db --network my_network \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=attendance_db \
  -p 3306:3306 mysql:latest

# wait ~10–30 s for MySQL to initialise, then:
docker build -t flask-app .
docker run -d --name flask-app --network my_network \
  -e DB_HOST=mysql-db -e DB_USER=root -e DB_PASSWORD=root -e DB_NAME=attendance_db \
  -p 5000:5000 flask-app
```

### Option 3: Python directly

Requires a running MySQL server.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DB_HOST=localhost DB_USER=root DB_PASSWORD=root DB_NAME=attendance_db
python run.py
```

## API endpoints

| Method | Path                | Description                                                        |
|--------|---------------------|--------------------------------------------------------------------|
| GET    | `/`                 | Home page                                                          |
| POST   | `/register_student` | Body `{"name": "..."}`. Adds a student and marks them Present today |
| POST   | `/mark_absent`      | Body `{"student_id": 1}`. Marks the student Absent today          |
| GET    | `/get_attendance`   | Attendance records (HTML table)                                    |
| GET    | `/analytics`        | Analytics page                                                     |
| GET    | `/attendance_stats` | Query: `start_date`, `end_date`, optional `student_name`. Returns JSON counts |

Example:

```bash
curl -X POST http://localhost:5000/register_student \
  -H "Content-Type: application/json" -d '{"name": "Alice"}'

curl "http://localhost:5000/attendance_stats?start_date=2025-01-01&end_date=2025-12-31"
# {"Absent": 0, "Present": 1}
```

## CI/CD with GitHub Actions

[`.github/workflows/main.yml`](.github/workflows/main.yml) runs on every push to `main`:

1. **build-and-push**: builds the Docker image and pushes it to Docker Hub as `<DOCKER_USERNAME>/flask-attendance-app`.
2. **deploy**: SSHes into an EC2 host, (re)starts a MySQL container and the freshly pulled app container on a shared Docker network.

Add these repository secrets (**Settings → Secrets and variables → Actions**):

| Secret            | Value                                  |
|-------------------|----------------------------------------|
| `DOCKER_USERNAME` | Docker Hub username                    |
| `DOCKER_PASSWORD` | Docker Hub password or access token    |
| `AWS_HOST`        | Public IP / DNS of the EC2 instance    |
| `AWS_USER`        | SSH user (e.g. `ubuntu`)               |
| `AWS_KEY`         | Contents of the EC2 private key (.pem) |

The EC2 instance needs Docker installed and port 5000 open in its security group.

---

## Deploy to Amazon EKS

Amazon EKS is a managed Kubernetes service: AWS runs, patches, scales and keeps the Kubernetes control plane highly available, so you only look after worker nodes and your applications.

There are three common ways to create a cluster: the **AWS Console**, **eksctl** (one command), or **Terraform** (Infrastructure as Code). This guide uses **eksctl**.

### Prerequisites

- Basic AWS knowledge and an AWS account.
- An **EC2 instance** to run `eksctl` and `kubectl` from (it is *not* part of the cluster; a `t2.micro` is enough).
- An **IAM user** with access keys, used by the AWS CLI on that machine.
- A region: this guide uses **Oregon (`us-west-2`)**. Busy regions such as `us-east-1` / `us-east-2` are best avoided for labs.
- The app image pushed to Docker Hub (the CI pipeline above does this). Set the `image:` in [`eks-manifest/two-tier-app-deployment.yml`](eks-manifest/two-tier-app-deployment.yml) to `<your-dockerhub-username>/flask-attendance-app:latest`.

### Step 1: Launch and connect to an EC2 instance

Launch an Ubuntu `t2.micro` instance and connect over SSH:

```bash
ssh -i <key>.pem ubuntu@<ec2-public-ip>
```

### Step 2: Create an IAM user

**IAM → Users → Create user → Set permissions → Attach policies directly → `AdministratorAccess`.**

> ⚠️ **Security:** `AdministratorAccess` is convenient for a lab only. In real projects grant least privilege, never share or commit access keys, and delete the key when you are done.

### Step 3: Install the AWS CLI v2

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install -y unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### Step 4: Configure the AWS CLI

Create an access key (**IAM → Users → your user → Security credentials**), then:

```bash
aws configure
# Access Key ID, Secret Access Key, region: us-west-2, output: json (or blank)
```

### Step 5: Install eksctl

```bash
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl
eksctl version
```

### Step 6: Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check    # kubectl: OK
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

<details>
<summary>What does <code>0755</code> mean?</summary>

The leading `0` marks an octal permission value.

| Digit | Applies to | Permissions           |
|-------|------------|-----------------------|
| 7     | Owner      | read + write + execute |
| 5     | Group      | read + execute         |
| 5     | Others     | read + execute         |
</details>

### Step 7: Create the EKS cluster

```bash
eksctl create cluster \
  --name full-stack-cluster \
  --region us-west-2 \
  --node-type t2.medium \
  --nodes-min 2 --nodes-max 3
```

This takes up to ~20 minutes. eksctl uses **AWS CloudFormation** to create a VPC, the EKS control plane (managed by AWS) and a managed node group of EC2 worker nodes.

- `--nodes-min 2`: the node group never drops below 2 nodes.
- `--nodes-max 3`: the node group never grows beyond 3 nodes.
- Automatic scaling between those limits additionally needs a node autoscaler such as **Cluster Autoscaler** or **Karpenter**.

> `t2.micro` worker nodes also work in theory, but only fit 4 Pods each, so you will hit scheduling errors (see [Troubleshooting](#troubleshooting)).

### Step 8: Explore the cluster

eksctl configures `kubectl` for the new cluster automatically:

```bash
eksctl get cluster
kubectl get nodes
kubectl get namespace
kubectl get pods -n kube-system
```

Working with several clusters? Point `kubectl` at the one you want:

```bash
aws eks update-kubeconfig --name full-stack-cluster --region us-west-2
```

### Step 9: Get the code

```bash
git clone https://github.com/<your-github-username>/<your-repo>.git
cd <your-repo>/eks-manifest
```

**Kubernetes objects in this project**

| Object     | Purpose                                                                           | File(s)                                               |
|------------|-----------------------------------------------------------------------------------|-------------------------------------------------------|
| Namespace  | Isolated space for this app (`two-tier-ns`)                                       | `namespace.yaml`                                      |
| Secret     | Sensitive values such as the MySQL root password (base64-encoded)                 | `mysql-secrets.yml`                                   |
| ConfigMap  | Non-secret configuration as key/value pairs (optional DB init script)             | `mysql-configmap.yml`                                 |
| Deployment | Runs the Pods and keeps the desired number running (self-healing, rolling updates) | `mysql-deployment.yml`, `two-tier-app-deployment.yml` |
| Service    | Stable address: `ClusterIP` for MySQL, `LoadBalancer` for the app                 | `mysql-svc.yml`, `two-tier-app-svc.yml`               |

To change the MySQL password, base64-encode it and update `mysql-secrets.yml` (and `DB_PASSWORD` in the app deployment):

```bash
echo -n 'root' | base64   # cm9vdA==
```

### Step 10: Deploy

Apply the manifests in order:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f mysql-secrets.yml -f mysql-deployment.yml -f mysql-svc.yml \
              -f two-tier-app-deployment.yml -f two-tier-app-svc.yml
```

Or, once the namespace exists, apply the whole directory:

```bash
kubectl apply -f .
```

### Step 11: Open the app

```bash
kubectl get svc -n two-tier-ns
```

Copy the `EXTERNAL-IP` of `two-tier-app-service` and open it in the browser using **`http://`** (not https). A new load balancer can take a few minutes to start answering.

---

## Troubleshooting

```bash
kubectl get all -n two-tier-ns
kubectl describe pod <pod-name> -n two-tier-ns
kubectl logs <pod-name> -n two-tier-ns
```

**`0/2 nodes are available: 2 Too many pods`**
The nodes have reached their Pod limit. On EKS each instance type allows a fixed number of Pods; a `t2.micro` fits only 4 and system Pods already use some. Use a larger node type (`t2.medium`) or add nodes.

**App Pod in `CrashLoopBackOff` / exit code 1**
The application crashed, usually because MySQL was not ready yet or the credentials do not match. Check `kubectl logs`, make sure `DB_PASSWORD` matches the Secret, and wait for the MySQL Pod to be `Running`. To start over:

```bash
kubectl delete -f .
kubectl apply -f namespace.yaml
# then apply each file in order, checking `kubectl get all -n two-tier-ns` after each
```

**Browser cannot reach the LoadBalancer**
Use `http://`, not `https://`, and give the load balancer a few minutes after creation.

## Clean up

Delete the cluster when you are finished so you stop paying for it:

```bash
eksctl get cluster
eksctl delete cluster --name full-stack-cluster --region us-west-2
```

eksctl does **not** delete resources you created by hand (RDS, S3 buckets, extra load balancers, IAM roles) or a custom VPC. To be sure everything is gone, check:

| # | Where                       | What to do                                                             |
|---|-----------------------------|------------------------------------------------------------------------|
| 1 | CloudFormation              | Delete any remaining stacks for the cluster                            |
| 2 | VPC dashboard               | Confirm the eksctl-created VPC is gone                                 |
| 3 | IAM                         | Optionally delete cluster-specific roles no longer used                |
| 4 | EC2 (EBS volumes, ELBs)     | Remove any leftover volumes or load balancers                          |

Also terminate the helper EC2 instance and delete the IAM access key you created.
