# Smart Home Water Management System
## Production Deployment Guide

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Infrastructure Overview](#2-infrastructure-overview)
3. [Prerequisites](#3-prerequisites)
4. [Cloud Infrastructure Setup](#4-cloud-infrastructure-setup)
5. [Database Deployment](#5-database-deployment)
6. [Backend API Deployment](#6-backend-api-deployment)
7. [MQTT Broker Setup](#7-mqtt-broker-setup)
8. [Mobile App Deployment](#8-mobile-app-deployment)
9. [Firmware Deployment](#9-firmware-deployment)
10. [CI/CD Pipeline](#10-cicd-pipeline)
11. [Monitoring & Logging](#11-monitoring--logging)
12. [Security & Compliance](#12-security--compliance)
13. [Scaling Strategy](#13-scaling-strategy)
14. [Disaster Recovery](#14-disaster-recovery)
15. [Operations Runbook](#15-operations-runbook)

---

## 1. Introduction

### 1.1 Purpose
This guide provides step-by-step instructions for deploying the Water Management System to production, including infrastructure setup, application deployment, and operational procedures.

### 1.2 Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      USERS                                  │
│              (Mobile Apps, Web Browsers)                    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   CDN / LOAD BALANCER                       │
│              (CloudFront / CloudFlare)                      │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ API Server 1 │  │ API Server 2 │  │ API Server N │
│ (Auto-Scale) │  │ (Auto-Scale) │  │ (Auto-Scale) │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ PostgreSQL   │  │  InfluxDB    │  │    Redis     │
│ (RDS)        │  │ (Time-Series)│  │   (Cache)    │
└──────────────┘  └──────────────┘  └──────────────┘
                         │
                         ▼
                 ┌───────────────┐
                 │  MQTT Broker  │
                 │  (AWS IoT)    │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │   IoT Devices │
                 │   (ESP32)     │
                 └───────────────┘
```

### 1.3 Environments

| Environment | Purpose | URL | Database |
|-------------|---------|-----|----------|
| **Development** | Local development | localhost:3000 | Local DB |
| **Staging** | Pre-production testing | staging.watercontrol.com | Staging DB |
| **Production** | Live system | api.watercontrol.com | Production DB |

---

## 2. Infrastructure Overview

### 2.1 Cloud Provider: AWS (Primary)

**Services Used**:
- **EC2**: Application servers
- **RDS**: PostgreSQL database
- **ElastiCache**: Redis cache
- **IoT Core**: MQTT broker
- **S3**: File storage (firmware, backups)
- **CloudFront**: CDN
- **Route 53**: DNS
- **ALB**: Application Load Balancer
- **CloudWatch**: Monitoring & logs
- **Secrets Manager**: Credential storage

**Alternative**: Google Cloud Platform (GCP)
- Compute Engine → EC2
- Cloud SQL → RDS
- Memorystore → ElastiCache
- Cloud IoT Core → AWS IoT Core

### 2.2 Infrastructure as Code

**Tool**: Terraform

**Repository Structure**:
```
infrastructure/
├── terraform/
│   ├── modules/
│   │   ├── vpc/
│   │   ├── database/
│   │   ├── ecs/
│   │   └── iot/
│   ├── environments/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── production/
│   └── main.tf
└── ansible/
    └── playbooks/
```

### 2.3 Cost Estimation (Monthly)

**Production (100-1000 users)**:
```
Service                     Cost/Month
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EC2 (2x t3.medium)          $60
RDS PostgreSQL (db.t3.small) $30
ElastiCache (cache.t3.micro) $15
AWS IoT Core (1000 devices)  $50
S3 Storage                   $5
CloudFront                   $20
Data Transfer                $50
CloudWatch                   $20
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL                        $250/month
```

**Scaling (10,000 users)**:
- EC2: $300 (auto-scaling)
- RDS: $150 (larger instance)
- IoT Core: $500
- **Total: ~$1,200/month**

---

## 3. Prerequisites

### 3.1 Required Accounts

- [ ] AWS account (root + IAM admin user)
- [ ] GitHub account (for CI/CD)
- [ ] Domain registrar account
- [ ] Apple Developer account ($99/year)
- [ ] Google Play Console account ($25 one-time)
- [ ] SendGrid/Twilio account (notifications)

### 3.2 Required Tools

**Local Development**:
```bash
# Install AWS CLI
brew install awscli  # macOS
# OR
sudo apt install awscli  # Linux

# Install Terraform
brew install terraform

# Install Docker
# Download from docker.com

# Install kubectl (Kubernetes CLI)
brew install kubectl

# Install Node.js & npm
brew install node

# Install PostgreSQL client
brew install postgresql
```

**Verify Installations**:
```bash
aws --version        # AWS CLI 2.x
terraform --version  # Terraform v1.x
docker --version     # Docker 20.x
node --version       # Node.js 18.x
psql --version       # PostgreSQL 14.x
```

### 3.3 AWS IAM Setup

**Create IAM User** (for deployment):
```bash
# Create user with programmatic access
aws iam create-user --user-name watercontrol-deploy

# Attach policies
aws iam attach-user-policy \
  --user-name watercontrol-deploy \
  --policy-arn arn:aws:iam::aws:policy/PowerUserAccess

# Create access keys
aws iam create-access-key --user-name watercontrol-deploy
```

**Configure AWS CLI**:
```bash
aws configure
# AWS Access Key ID: [Your Key]
# AWS Secret Access Key: [Your Secret]
# Default region: us-east-1
# Default output format: json
```

---

## 4. Cloud Infrastructure Setup

### 4.1 Terraform Infrastructure

**Step 1: Initialize Terraform**

```bash
cd infrastructure/terraform/environments/production
terraform init
```

**Step 2: Create VPC** (`modules/vpc/main.tf`)

```hcl
# VPC Configuration
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "watercontrol-vpc"
    Environment = var.environment
  }
}

# Public Subnets (for ALB)
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet-${count.index + 1}"
  }
}

# Private Subnets (for EC2, RDS)
resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "private-subnet-${count.index + 1}"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "watercontrol-igw"
  }
}

# NAT Gateway
resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id

  tags = {
    Name = "watercontrol-nat"
  }
}

resource "aws_eip" "nat" {
  domain = "vpc"
}
```

**Step 3: Create Security Groups**

```hcl
# ALB Security Group
resource "aws_security_group" "alb" {
  name        = "watercontrol-alb-sg"
  description = "Security group for ALB"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Application Security Group
resource "aws_security_group" "app" {
  name        = "watercontrol-app-sg"
  description = "Security group for application servers"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 3000
    to_port         = 3000
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Database Security Group
resource "aws_security_group" "db" {
  name        = "watercontrol-db-sg"
  description = "Security group for RDS"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
}
```

**Step 4: Deploy Infrastructure**

```bash
# Review plan
terraform plan -out=tfplan

# Apply changes
terraform apply tfplan

# Output important values
terraform output
```

### 4.2 Load Balancer Setup

```hcl
# Application Load Balancer
resource "aws_lb" "main" {
  name               = "watercontrol-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = true

  tags = {
    Name = "watercontrol-alb"
  }
}

# Target Group
resource "aws_lb_target_group" "app" {
  name     = "watercontrol-tg"
  port     = 3000
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 2
    timeout             = 5
    interval            = 30
    path                = "/api/v1/system/health"
    matcher             = "200"
  }
}

# HTTPS Listener
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-2016-08"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

# HTTP -> HTTPS Redirect
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "redirect"

    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}
```

---

## 5. Database Deployment

### 5.1 PostgreSQL (RDS)

**Terraform Configuration**:

```hcl
resource "aws_db_instance" "postgres" {
  identifier           = "watercontrol-db"
  engine              = "postgres"
  engine_version      = "14.7"
  instance_class      = "db.t3.small"
  allocated_storage   = 100
  storage_encrypted   = true
  
  db_name  = "watercontrol"
  username = "dbadmin"
  password = random_password.db_password.result
  
  vpc_security_group_ids = [aws_security_group.db.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "sun:04:00-sun:05:00"
  
  skip_final_snapshot = false
  final_snapshot_identifier = "watercontrol-final-snapshot"
  
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  
  tags = {
    Name = "watercontrol-db"
  }
}

# Store password in Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name = "watercontrol/db/password"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = random_password.db_password.result
}
```

**Initial Database Setup**:

```bash
# Connect to RDS instance
psql -h watercontrol-db.xxxxxx.us-east-1.rds.amazonaws.com \
     -U dbadmin \
     -d watercontrol

# Run migrations
psql -h <RDS_ENDPOINT> -U dbadmin -d watercontrol -f migrations/001_initial_schema.sql
psql -h <RDS_ENDPOINT> -U dbadmin -d watercontrol -f migrations/002_indexes.sql
psql -h <RDS_ENDPOINT> -U dbadmin -d watercontrol -f migrations/003_triggers.sql

# Verify
\dt  # List tables
\di  # List indexes
```

**Database Migrations Script** (`migrations/001_initial_schema.sql`):

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create tables (from Database Schema Design document)
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    -- ... rest of schema
);

-- Create all other tables
-- ... (from Database Schema Design)

-- Create indexes
CREATE INDEX idx_users_email ON users(email);
-- ... (all other indexes)

-- Grant permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO watercontrol_app;
```

### 5.2 InfluxDB (Time-Series)

**Option A: Self-Hosted on EC2**

```bash
# Launch EC2 instance
aws ec2 run-instances \
  --image-id ami-xxxxxx \
  --instance-type t3.medium \
  --key-name watercontrol-key \
  --security-group-ids sg-xxxxxx \
  --subnet-id subnet-xxxxxx

# SSH into instance
ssh -i watercontrol-key.pem ec2-user@<INSTANCE_IP>

# Install InfluxDB
wget https://dl.influxdata.com/influxdb/releases/influxdb2-2.7.1-amd64.deb
sudo dpkg -i influxdb2-2.7.1-amd64.deb
sudo systemctl start influxdb
sudo systemctl enable influxdb

# Initial setup
influx setup \
  --username admin \
  --password StrongPassword123! \
  --org watercontrol \
  --bucket telemetry \
  --retention 7d \
  --force
```

**Create Retention Policies**:

```bash
# Create buckets with different retention
influx bucket create \
  --name telemetry_raw \
  --retention 7d \
  --org watercontrol

influx bucket create \
  --name telemetry_1h \
  --retention 365d \
  --org watercontrol

influx bucket create \
  --name telemetry_1d \
  --retention 0 \
  --org watercontrol
```

**Option B: InfluxDB Cloud** (Managed)

```bash
# Sign up at cloud2.influxdata.com
# Create organization: watercontrol
# Create bucket: telemetry
# Generate API token
# Use in application config
```

### 5.3 Redis (ElastiCache)

```hcl
resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "watercontrol-cache"
  engine              = "redis"
  node_type           = "cache.t3.micro"
  num_cache_nodes     = 1
  parameter_group_name = "default.redis7"
  engine_version      = "7.0"
  port                = 6379
  subnet_group_name   = aws_elasticache_subnet_group.main.name
  security_group_ids  = [aws_security_group.redis.id]

  tags = {
    Name = "watercontrol-cache"
  }
}

# Security Group for Redis
resource "aws_security_group" "redis" {
  name        = "watercontrol-redis-sg"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 6379
    to_port         = 6379
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
}
```

---

## 6. Backend API Deployment

### 6.1 Docker Container

**Dockerfile**:

```dockerfile
# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Production stage
FROM node:18-alpine

WORKDIR /app

# Copy from builder
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app .

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

USER nodejs

EXPOSE 3000

ENV NODE_ENV=production

CMD ["node", "server.js"]
```

**Build & Push to ECR**:

```bash
# Create ECR repository
aws ecr create-repository --repository-name watercontrol-api

# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

# Build image
docker build -t watercontrol-api:latest .

# Tag image
docker tag watercontrol-api:latest \
  <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/watercontrol-api:latest

# Push to ECR
docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/watercontrol-api:latest
```

### 6.2 ECS Deployment

**Task Definition** (`ecs-task-definition.json`):

```json
{
  "family": "watercontrol-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/watercontrol-task-role",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/watercontrol-api:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        },
        {
          "name": "PORT",
          "value": "3000"
        }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:watercontrol/db/password"
        },
        {
          "name": "JWT_SECRET",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:watercontrol/jwt/secret"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/watercontrol-api",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:3000/api/v1/system/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 60
      }
    }
  ]
}
```

**ECS Service**:

```hcl
resource "aws_ecs_cluster" "main" {
  name = "watercontrol-cluster"
}

resource "aws_ecs_service" "api" {
  name            = "watercontrol-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = aws_subnet.private[*].id
    security_groups  = [aws_security_group.app.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "api"
    container_port   = 3000
  }

  depends_on = [aws_lb_listener.https]
}
```

**Deploy**:

```bash
# Register task definition
aws ecs register-task-definition --cli-input-json file://ecs-task-definition.json

# Create/update service
aws ecs create-service \
  --cluster watercontrol-cluster \
  --service-name watercontrol-api \
  --task-definition watercontrol-api \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx,subnet-yyy],securityGroups=[sg-xxx],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:...,containerName=api,containerPort=3000"
```

### 6.3 Environment Variables

**AWS Secrets Manager**:

```bash
# Store secrets
aws secretsmanager create-secret \
  --name watercontrol/production/env \
  --secret-string file://production.env.json
```

**production.env.json**:
```json
{
  "DB_HOST": "watercontrol-db.xxxxxx.us-east-1.rds.amazonaws.com",
  "DB_PORT": "5432",
  "DB_NAME": "watercontrol",
  "DB_USER": "dbadmin",
  "DB_PASSWORD": "xxxxx",
  "REDIS_HOST": "watercontrol-cache.xxxxxx.cache.amazonaws.com",
  "REDIS_PORT": "6379",
  "INFLUX_URL": "http://influx.internal:8086",
  "INFLUX_TOKEN": "xxxxx",
  "MQTT_BROKER": "xxxxxx.iot.us-east-1.amazonaws.com",
  "JWT_SECRET": "xxxxx",
  "SENDGRID_API_KEY": "xxxxx",
  "AWS_REGION": "us-east-1"
}
```

---

## 7. MQTT Broker Setup

### 7.1 AWS IoT Core

**Create IoT Thing Type**:

```bash
aws iot create-thing-type \
  --thing-type-name WaterController \
  --thing-type-properties thingTypeDescription="ESP32 Water Controller"
```

**Create Policy**:

```bash
# policy.json
cat > policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iot:Connect"
      ],
      "Resource": "arn:aws:iot:us-east-1:*:client/\${iot:Connection.Thing.ThingName}"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Publish"
      ],
      "Resource": "arn:aws:iot:us-east-1:*:topic/home/*/devices/*/telemetry"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Subscribe"
      ],
      "Resource": "arn:aws:iot:us-east-1:*:topicfilter/home/*/devices/*/commands"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Receive"
      ],
      "Resource": "arn:aws:iot:us-east-1:*:topic/home/*/devices/*/commands"
    }
  ]
}
EOF

aws iot create-policy \
  --policy-name WaterControllerPolicy \
  --policy-document file://policy.json
```

**Device Registration Script**:

```python
# register_device.py
import boto3
import json

iot = boto3.client('iot')

def register_device(device_id):
    # Create thing
    thing = iot.create_thing(
        thingName=device_id,
        thingTypeName='WaterController'
    )
    
    # Create certificate
    cert = iot.create_keys_and_certificate(setAsActive=True)
    
    # Attach policy to certificate
    iot.attach_policy(
        policyName='WaterControllerPolicy',
        target=cert['certificateArn']
    )
    
    # Attach certificate to thing
    iot.attach_thing_principal(
        thingName=device_id,
        principal=cert['certificateArn']
    )
    
    # Save certificates
    with open(f'{device_id}-certificate.pem.crt', 'w') as f:
        f.write(cert['certificatePem'])
    
    with open(f'{device_id}-private.pem.key', 'w') as f:
        f.write(cert['keyPair']['PrivateKey'])
    
    print(f"Device {device_id} registered successfully")
    print(f"Certificate ARN: {cert['certificateArn']}")
    
    return cert

# Usage
register_device('device_abc123')
```

**IoT Rules** (Forward to Backend):

```bash
# Create rule to forward telemetry to Lambda/API
aws iot create-topic-rule \
  --rule-name ProcessTelemetry \
  --topic-rule-payload file://rule.json
```

**rule.json**:
```json
{
  "sql": "SELECT * FROM 'home/+/devices/+/telemetry'",
  "description": "Forward telemetry to processing Lambda",
  "actions": [
    {
      "lambda": {
        "functionArn": "arn:aws:lambda:us-east-1:xxxxx:function:ProcessTelemetry"
      }
    }
  ],
  "ruleDisabled": false
}
```

---

## 8. Mobile App Deployment

### 8.1 iOS App Store

**Prerequisites**:
- [ ] Apple Developer Account ($99/year)
- [ ] Xcode 15+
- [ ] App Store Connect account

**Build Steps**:

```bash
cd mobile-app

# Install dependencies
npm install

# iOS specific
cd ios
pod install
cd ..

# Build release
npx react-native run-ios --configuration Release

# Or use Xcode
open ios/WaterControl.xcworkspace
# Product -> Archive
# Distribute App -> App Store Connect
```

**App Store Connect Setup**:

1. **Create App**:
   - Go to appstoreconnect.apple.com
   - My Apps → + → New App
   - Platform: iOS
   - Name: Water Control
   - Bundle ID: com.watercontrol.app
   - SKU: WC001

2. **App Information**:
   - Category: Utilities
   - Subcategory: Home
   - Age Rating: 4+

3. **Pricing**:
   - Price: Free

4. **Screenshots** (Required sizes):
   - 6.5" Display (iPhone 14 Pro Max): 1290 x 2796
   - 5.5" Display (iPhone 8 Plus): 1242 x 2208
   - iPad Pro 12.9": 2048 x 2732

5. **App Privacy**:
   - Data collection: Email, Device ID, Usage data
   - Data use: Analytics, App functionality
   - Privacy policy URL: https://watercontrol.com/privacy

6. **Submit for Review**:
   - Upload build from Xcode
   - Answer questions
   - Submit

**Expected Review Time**: 1-2 days

### 8.2 Android Play Store

**Prerequisites**:
- [ ] Google Play Console account ($25 one-time)
- [ ] Android Studio
- [ ] Signing keystore

**Generate Keystore**:

```bash
keytool -genkeypair -v \
  -storetype PKCS12 \
  -keystore watercontrol-release.keystore \
  -alias watercontrol \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

**Build Release APK/Bundle**:

```bash
cd android

# Build release bundle (recommended)
./gradlew bundleRelease

# Output: app/build/outputs/bundle/release/app-release.aab

# Or build APK
./gradlew assembleRelease

# Output: app/build/outputs/apk/release/app-release.apk
```

**Play Console Setup**:

1. **Create App**:
   - Go to play.google.com/console
   - Create app
   - App name: Water Control
   - Default language: English (US)
   - App or game: App
   - Free or paid: Free

2. **Store Listing**:
   - Short description (80 chars)
   - Full description (4000 chars)
   - App icon: 512 x 512 PNG
   - Feature graphic: 1024 x 500
   - Screenshots: At least 2 (min 320px on shortest side)
   - Category: House & Home
   - Contact email

3. **Content Rating**:
   - Complete questionnaire
   - Most likely: ESRB Everyone

4. **App Content**:
   - Privacy policy URL
   - Ads: No
   - Target audience: 18+

5. **Release**:
   - Upload AAB file
   - Release to production/internal testing/closed testing

**Expected Review Time**: 1-3 days

### 8.3 OTA Updates (React Native)

**Using CodePush** (Microsoft App Center):

```bash
# Install CLI
npm install -g appcenter-cli

# Login
appcenter login

# Create apps
appcenter apps create -d WaterControl-iOS -o iOS -p React-Native
appcenter apps create -d WaterControl-Android -o Android -p React-Native

# Deploy update
appcenter codepush release-react -a YourOrg/WaterControl-iOS
appcenter codepush release-react -a YourOrg/WaterControl-Android
```

**In app** (`App.js`):
```javascript
import codePush from "react-native-code-push";

const App = () => {
  // ... app code
};

export default codePush({
  checkFrequency: codePush.CheckFrequency.ON_APP_RESUME,
  installMode: codePush.InstallMode.ON_NEXT_RESUME
})(App);
```

---

## 9. Firmware Deployment

### 9.1 OTA Update Server

**S3 Bucket for Firmware**:

```hcl
resource "aws_s3_bucket" "firmware" {
  bucket = "watercontrol-firmware"
  
  versioning {
    enabled = true
  }
  
  lifecycle_rule {
    enabled = true
    
    noncurrent_version_expiration {
      days = 90
    }
  }
}

# Bucket policy - signed URLs only
resource "aws_s3_bucket_policy" "firmware" {
  bucket = aws_s3_bucket.firmware.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowSignedURLs"
        Effect = "Allow"
        Principal = "*"
        Action = "s3:GetObject"
        Resource = "${aws_s3_bucket.firmware.arn}/*"
        Condition = {
          StringEquals = {
            "s3:ExistingObjectTag/public" = "yes"
          }
        }
      }
    ]
  })
}
```

**Upload Firmware**:

```bash
# Build firmware
pio run --target buildfs

# Upload to S3
aws s3 cp .pio/build/esp32dev/firmware.bin \
  s3://watercontrol-firmware/releases/v1.0.0/firmware.bin \
  --metadata version=1.0.0,min_version=1.0.0

# Create version manifest
cat > manifest.json << EOF
{
  "version": "1.0.0",
  "url": "https://watercontrol-firmware.s3.amazonaws.com/releases/v1.0.0/firmware.bin",
  "size": 1048576,
  "checksum": "sha256:xxxxx",
  "min_version": "0.9.0",
  "release_notes": "Initial production release",
  "mandatory": false
}
EOF

aws s3 cp manifest.json s3://watercontrol-firmware/manifest.json
```

**OTA Update API Endpoint**:

```javascript
// backend/routes/firmware.js
router.get('/firmware/check', async (req, res) => {
  const { device_id, current_version } = req.query;
  
  // Get latest firmware version
  const manifest = await s3.getObject({
    Bucket: 'watercontrol-firmware',
    Key: 'manifest.json'
  }).promise();
  
  const latest = JSON.parse(manifest.Body.toString());
  
  // Check if update available
  if (semver.gt(latest.version, current_version)) {
    // Generate signed URL
    const url = s3.getSignedUrl('getObject', {
      Bucket: 'watercontrol-firmware',
      Key: `releases/v${latest.version}/firmware.bin`,
      Expires: 3600
    });
    
    res.json({
      update_available: true,
      version: latest.version,
      url: url,
      size: latest.size,
      checksum: latest.checksum,
      mandatory: latest.mandatory
    });
  } else {
    res.json({ update_available: false });
  }
});
```

**Firmware OTA Code** (ESP32):

```cpp
#include <HTTPUpdate.h>

void checkForUpdate() {
  HTTPClient http;
  String url = "https://api.watercontrol.com/api/v1/firmware/check";
  url += "?device_id=" + deviceId;
  url += "&current_version=" + FIRMWARE_VERSION;
  
  http.begin(url);
  int httpCode = http.GET();
  
  if (httpCode == 200) {
    String payload = http.getString();
    DynamicJsonDocument doc(1024);
    deserializeJson(doc, payload);
    
    if (doc["update_available"]) {
      String updateUrl = doc["url"];
      Serial.println("Update available: " + doc["version"].as<String>());
      
      // Perform update
      t_httpUpdate_return ret = httpUpdate.update(updateUrl);
      
      if (ret == HTTP_UPDATE_OK) {
        Serial.println("Update successful, rebooting...");
        ESP.restart();
      }
    }
  }
  
  http.end();
}
```

---

## 10. CI/CD Pipeline

### 10.1 GitHub Actions Workflow

**.github/workflows/deploy-production.yml**:

```yaml
name: Deploy to Production

on:
  push:
    branches:
      - main
    tags:
      - 'v*'

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: watercontrol-api
  ECS_CLUSTER: watercontrol-cluster
  ECS_SERVICE: watercontrol-api

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Run linter
        run: npm run lint
      
      - name: Check test coverage
        run: npm run coverage

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build, tag, and push image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
      
      - name: Update ECS task definition
        id: task-def
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: ecs-task-definition.json
          container-name: api
          image: ${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}
      
      - name: Deploy to ECS
        uses: aws-actions/amazon-ecs-deploy-task-definition@v1
        with:
          task-definition: ${{ steps.task-def.outputs.task-definition }}
          service: ${{ env.ECS_SERVICE }}
          cluster: ${{ env.ECS_CLUSTER }}
          wait-for-service-stability: true
      
      - name: Run database migrations
        run: |
          # Run migrations on RDS
          npm run migrate:production

  deploy-mobile:
    needs: test
    runs-on: macos-latest
    if: startsWith(github.ref, 'refs/tags/v')
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build iOS
        run: |
          cd ios
          pod install
          xcodebuild -workspace WaterControl.xcworkspace \
            -scheme WaterControl \
            -configuration Release \
            -archivePath build/WaterControl.xcarchive \
            archive
      
      - name: Upload to App Store
        uses: apple-actions/upload-testflight-build@v1
        with:
          app-path: ios/build/WaterControl.ipa
          issuer-id: ${{ secrets.APPSTORE_ISSUER_ID }}
          api-key-id: ${{ secrets.APPSTORE_API_KEY_ID }}
          api-private-key: ${{ secrets.APPSTORE_API_PRIVATE_KEY }}
```

### 10.2 Deployment Checklist

**Pre-Deployment**:
- [ ] All tests passing
- [ ] Code review approved
- [ ] Security scan passed
- [ ] Database migrations tested
- [ ] Staging environment tested
- [ ] Rollback plan documented

**Deployment**:
- [ ] Tag release in git
- [ ] Trigger deployment pipeline
- [ ] Monitor deployment progress
- [ ] Verify health checks passing
- [ ] Smoke test critical paths

**Post-Deployment**:
- [ ] Monitor error rates
- [ ] Check performance metrics
- [ ] Verify user traffic
- [ ] Update documentation
- [ ] Notify team of completion

---

## 11. Monitoring & Logging

### 11.1 CloudWatch Dashboards

**Create Dashboard**:

```bash
aws cloudwatch put-dashboard \
  --dashboard-name WaterControl-Production \
  --dashboard-body file://dashboard.json
```

**dashboard.json**:
```json
{
  "widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ECS", "CPUUtilization", {"stat": "Average"}],
          [".", "MemoryUtilization", {"stat": "Average"}]
        ],
        "period": 300,
        "stat": "Average",
        "region": "us-east-1",
        "title": "ECS Resource Utilization"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ApplicationELB", "TargetResponseTime", {"stat": "Average"}],
          [".", "RequestCount", {"stat": "Sum"}]
        ],
        "period": 60,
        "stat": "Average",
        "region": "us-east-1",
        "title": "API Performance"
      }
    }
  ]
}
```

### 11.2 Logging Strategy

**CloudWatch Logs**:

```javascript
// backend/logger.js
const winston = require('winston');
const CloudWatchTransport = require('winston-cloudwatch');

const logger = winston.createLogger({
  format: winston.format.json(),
  transports: [
    new CloudWatchTransport({
      logGroupName: '/ecs/watercontrol-api',
      logStreamName: () => {
        const date = new Date().toISOString().split('T')[0];
        return `api-${date}`;
      },
      awsRegion: process.env.AWS_REGION,
      messageFormatter: ({ level, message, ...meta }) => {
        return JSON.stringify({
          level,
          message,
          ...meta,
          timestamp: new Date().toISOString()
        });
      }
    })
  ]
});

module.exports = logger;
```

**Usage**:
```javascript
logger.info('User logged in', { userId: 'user_123', ip: req.ip });
logger.error('Database connection failed', { error: err.message });
logger.warn('High memory usage', { usage: '85%' });
```

### 11.3 Alerting

**CloudWatch Alarms**:

```hcl
# High error rate alarm
resource "aws_cloudwatch_metric_alarm" "high_error_rate" {
  alarm_name          = "watercontrol-high-error-rate"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "5XXError"
  namespace           = "AWS/ApplicationELB"
  period              = "60"
  statistic           = "Sum"
  threshold           = "10"
  alarm_description   = "This metric monitors API error rate"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

# High CPU alarm
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "watercontrol-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/ECS"
  period              = "300"
  statistic           = "Average"
  threshold           = "80"
  alarm_description   = "This metric monitors ECS CPU utilization"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

# Database connections alarm
resource "aws_cloudwatch_metric_alarm" "db_connections" {
  alarm_name          = "watercontrol-db-connections"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "DatabaseConnections"
  namespace           = "AWS/RDS"
  period              = "60"
  statistic           = "Average"
  threshold           = "80"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

**SNS Topic for Alerts**:

```hcl
resource "aws_sns_topic" "alerts" {
  name = "watercontrol-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = "ops@watercontrol.com"
}

resource "aws_sns_topic_subscription" "slack" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "https"
  endpoint  = "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
}
```

### 11.4 Application Performance Monitoring

**Using Datadog**:

```javascript
// backend/server.js
const tracer = require('dd-trace').init({
  hostname: process.env.DD_AGENT_HOST,
  port: 8126,
  env: 'production',
  service: 'watercontrol-api',
  version: process.env.APP_VERSION
});

// Automatic instrumentation
const express = require('express');
const app = express();

// Custom metrics
const StatsD = require('node-dogstatsd').StatsD;
const dogstatsd = new StatsD();

app.post('/api/v1/zones/:id/valve/close', (req, res) => {
  const start = Date.now();
  
  // ... valve control logic
  
  const duration = Date.now() - start;
  dogstatsd.timing('valve.close.duration', duration);
  dogstatsd.increment('valve.close.count');
  
  res.json({ success: true });
});
```

---

## 12. Security & Compliance

### 12.1 SSL/TLS Certificate

**AWS Certificate Manager**:

```hcl
resource "aws_acm_certificate" "main" {
  domain_name       = "watercontrol.com"
  validation_method = "DNS"

  subject_alternative_names = [
    "*.watercontrol.com",
    "api.watercontrol.com"
  ]

  lifecycle {
    create_before_destroy = true
  }
}

# DNS validation
resource "aws_route53_record" "cert_validation" {
  for_each = {
    for dvo in aws_acm_certificate.main.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  allow_overwrite = true
  name            = each.value.name
  records         = [each.value.record]
  ttl             = 60
  type            = each.value.type
  zone_id         = aws_route53_zone.main.zone_id
}
```

### 12.2 WAF Rules

```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "watercontrol-waf"
  scope = "REGIONAL"

  default_action {
    allow {}
  }

  rule {
    name     = "RateLimitRule"
    priority = 1

    action {
      block {}
    }

    statement {
      rate_based_statement {
        limit              = 2000
        aggregate_key_type = "IP"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "RateLimitRule"
      sampled_requests_enabled   = true
    }
  }

  rule {
    name     = "AWSManagedRulesCommonRuleSet"
    priority = 2

    override_action {
      none {}
    }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesCommonRuleSet"
        vendor_name = "AWS"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "AWSManagedRulesCommonRuleSetMetric"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "watercontrol-waf"
    sampled_requests_enabled   = true
  }
}
```

### 12.3 Security Scanning

**Container Scanning**:

```bash
# Scan Docker image
docker scan watercontrol-api:latest

# Or use Trivy
trivy image watercontrol-api:latest
```

**Dependency Scanning**:

```bash
# NPM audit
npm audit

# Snyk
npx snyk test
npx snyk monitor
```

**SAST (Static Application Security Testing)**:

```yaml
# .github/workflows/security.yml
name: Security Scan

on:
  push:
    branches: [main, develop]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      
      - name: Run SonarCloud
        uses: SonarSource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

---

## 13. Scaling Strategy

### 13.1 Auto-Scaling Configuration

**ECS Auto-Scaling**:

```hcl
resource "aws_appautoscaling_target" "ecs" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

# Scale based on CPU
resource "aws_appautoscaling_policy" "ecs_cpu" {
  name               = "cpu-autoscaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 70.0
  }
}

# Scale based on request count
resource "aws_appautoscaling_policy" "ecs_requests" {
  name               = "requests-autoscaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${aws_lb.main.arn_suffix}/${aws_lb_target_group.app.arn_suffix}"
    }
    target_value = 1000.0
  }
}
```

**Database Scaling**:

```hcl
# RDS Read Replica
resource "aws_db_instance" "read_replica" {
  identifier          = "watercontrol-db-replica"
  replicate_source_db = aws_db_instance.postgres.identifier
  instance_class      = "db.t3.small"
  
  tags = {
    Name = "watercontrol-db-replica"
  }
}
```

### 13.2 Caching Strategy

**API Response Caching**:

```javascript
// backend/middleware/cache.js
const redis = require('redis');
const client = redis.createClient({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT
});

const cache = (duration) => {
  return async (req, res, next) => {
    const key = `cache:${req.originalUrl}`;
    
    try {
      const cached = await client.get(key);
      if (cached) {
        return res.json(JSON.parse(cached));
      }
      
      // Store original res.json
      const originalJson = res.json.bind(res);
      
      res.json = (data) => {
        client.setex(key, duration, JSON.stringify(data));
        originalJson(data);
      };
      
      next();
    } catch (err) {
      next();
    }
  };
};

// Usage
app.get('/api/v1/telemetry/current', cache(30), getCurrentTelemetry);
```

---

## 14. Disaster Recovery

### 14.1 Backup Strategy

**Database Backups**:

```hcl
resource "aws_db_instance" "postgres" {
  # ... other config
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  
  # Enable automated snapshots
  skip_final_snapshot = false
  final_snapshot_identifier = "watercontrol-final-snapshot-${timestamp()}"
}

# Manual snapshot
resource "aws_db_snapshot" "manual" {
  db_instance_identifier = aws_db_instance.postgres.id
  db_snapshot_identifier = "watercontrol-manual-${formatdate("YYYY-MM-DD", timestamp())}"
}
```

**Application Data Backup**:

```bash
# S3 lifecycle policy for backups
aws s3api put-bucket-lifecycle-configuration \
  --bucket watercontrol-backups \
  --lifecycle-configuration file://lifecycle.json
```

**lifecycle.json**:
```json
{
  "Rules": [
    {
      "Id": "archive-old-backups",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
```

### 14.2 Disaster Recovery Plan

**RTO (Recovery Time Objective)**: 4 hours  
**RPO (Recovery Point Objective)**: 1 hour

**Recovery Procedures**:

1. **Complete Region Failure**:
   ```bash
   # Failover to backup region
   terraform workspace select us-west-2
   terraform apply
   
   # Restore latest RDS snapshot
   aws rds restore-db-instance-from-db-snapshot \
     --db-instance-identifier watercontrol-db-dr \
     --db-snapshot-identifier latest-snapshot
   
   # Update DNS to point to new region
   aws route53 change-resource-record-sets \
     --hosted-zone-id ZXXXXX \
     --change-batch file://dns-change.json
   ```

2. **Database Corruption**:
   ```bash
   # Stop application
   aws ecs update-service \
     --cluster watercontrol-cluster \
     --service watercontrol-api \
     --desired-count 0
   
   # Restore from snapshot
   aws rds restore-db-instance-from-db-snapshot \
     --db-instance-identifier watercontrol-db-restored \
     --db-snapshot-identifier snapshot-before-corruption
   
   # Update connection string
   # Restart application
   ```

3. **Application Rollback**:
   ```bash
   # Rollback to previous task definition
   aws ecs update-service \
     --cluster watercontrol-cluster \
     --service watercontrol-api \
     --task-definition watercontrol-api:PREVIOUS_VERSION \
     --force-new-deployment
   ```

---

## 15. Operations Runbook

### 15.1 Common Operations

**Scaling Up Manually**:
```bash
# Increase desired count
aws ecs update-service \
  --cluster watercontrol-cluster \
  --service watercontrol-api \
  --desired-count 5
```

**Viewing Logs**:
```bash
# CloudWatch logs
aws logs tail /ecs/watercontrol-api --follow

# Specific task
aws ecs execute-command \
  --cluster watercontrol-cluster \
  --task TASK_ID \
  --container api \
  --interactive \
  --command "/bin/sh"
```

**Database Maintenance**:
```bash
# Connect to RDS
psql -h watercontrol-db.xxxxxx.us-east-1.rds.amazonaws.com \
     -U dbadmin -d watercontrol

# Run vacuum
VACUUM ANALYZE;

# Check table sizes
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 10;
```

**Clear Redis Cache**:
```bash
# Connect to Redis
redis-cli -h watercontrol-cache.xxxxxx.cache.amazonaws.com

# Flush all
FLUSHALL

# Flush specific pattern
KEYS cache:*
# Then delete matching keys
```

### 15.2 Troubleshooting Guide

**Issue: High API Latency**

```
Symptoms: API response time >1s

Diagnosis:
1. Check CloudWatch metrics
   - ECS CPU/Memory usage
   - RDS connections
   - Cache hit rate

2. Check application logs
   aws logs tail /ecs/watercontrol-api --since 10m

3. Check slow queries
   SELECT * FROM pg_stat_statements
   ORDER BY mean_exec_time DESC
   LIMIT 10;

Resolution:
- If CPU high → Scale up ECS tasks
- If DB slow → Add indexes, optimize queries
- If cache miss high → Increase cache TTL
```

**Issue: Database Connection Pool Exhausted**

```
Symptoms: "Too many connections" errors

Diagnosis:
1. Check current connections
   SELECT count(*) FROM pg_stat_activity;

2. Check connection pool config
   # In application config
   pool: {
     min: 2,
     max: 10  // Increase if needed
   }

Resolution:
- Increase max_connections in RDS
- Optimize connection pool settings
- Check for connection leaks in code
```

**Issue: Device Offline**

```
Symptoms: Device shows offline in app

Diagnosis:
1. Check AWS IoT logs
   aws iot-data get-thing-shadow --thing-name device_xxx

2. Check MQTT connection
   - Certificate validity
   - Policy permissions
   - Network connectivity

Resolution:
- Verify device has internet connection
- Check certificate expiry
- Restart device
- Re-provision if needed
```

### 15.3 Maintenance Windows

**Scheduled Maintenance**:
- **When**: Every Sunday 03:00-05:00 UTC
- **Duration**: 2 hours
- **Impact**: Minimal (rolling updates)

**Procedure**:
```bash
#!/bin/bash
# weekly-maintenance.sh

echo "Starting weekly maintenance..."

# 1. Database backup
echo "Creating database snapshot..."
aws rds create-db-snapshot \
  --db-instance-identifier watercontrol-db \
  --db-snapshot-identifier weekly-$(date +%Y%m%d)

# 2. Update OS packages (if needed)
# Done via ECS task definition update

# 3. Clear old logs
echo "Archiving old logs..."
aws logs delete-log-group --log-group-name /ecs/watercontrol-api-old

# 4. Vacuum database
echo "Running database maintenance..."
psql -h $DB_HOST -U dbadmin -d watercontrol -c "VACUUM ANALYZE;"

# 5. Clear old firmware versions
echo "Cleaning up old firmware..."
aws s3 ls s3://watercontrol-firmware/releases/ | \
  awk '{print $2}' | \
  sort -V | \
  head -n -5 | \
  xargs -I {} aws s3 rm s3://watercontrol-firmware/releases/{} --recursive

echo "Maintenance complete!"
```

---

## Summary

**Deployment Complete! ✅**

You now have:
- ✅ Complete infrastructure as code (Terraform)
- ✅ Automated CI/CD pipelines (GitHub Actions)
- ✅ Production-grade monitoring (CloudWatch, Datadog)
- ✅ Auto-scaling configuration
- ✅ Disaster recovery plan
- ✅ Operations runbook

**Next Steps**:
1. Review and customize configurations for your needs
2. Set up development environment
3. Deploy to staging for testing
4. Conduct load testing
5. Deploy to production
6. Monitor and iterate

**Key Commands Reference**:
```bash
# Deploy infrastructure
terraform apply

# Deploy application
git push origin main  # Triggers CI/CD

# Check deployment status
aws ecs describe-services \
  --cluster watercontrol-cluster \
  --services watercontrol-api

# View logs
aws logs tail /ecs/watercontrol-api --follow

# Scale manually
aws ecs update-service \
  --cluster watercontrol-cluster \
  --service watercontrol-api \
  --desired-count 5
```

---

*Production Deployment Guide Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System*
