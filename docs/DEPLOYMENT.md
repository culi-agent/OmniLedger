# OmniLedger - Deployment Guide

## Infrastructure Overview

OmniLedger is deployed on Kubernetes (EKS/GKE) with Infrastructure as Code (Terraform) and GitOps (ArgoCD).

## Environment Strategy

| Environment | Purpose | Cluster | Data |
|-------------|---------|---------|------|
| Development | Feature development | Shared dev cluster | Synthetic data |
| Staging | Integration testing | Dedicated cluster | Anonymized prod data |
| UAT | User acceptance testing | Dedicated cluster | Anonymized prod data |
| Production | Live system | Multi-region HA | Real data |

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Container Runtime | Docker | Application packaging |
| Orchestration | Kubernetes (EKS) | Container orchestration |
| Service Mesh | Istio | Traffic management, mTLS |
| Ingress | Kong | API Gateway, rate limiting |
| IaC | Terraform | Infrastructure provisioning |
| GitOps | ArgoCD | Continuous deployment |
| CI | GitHub Actions | Build and test pipeline |
| Registry | AWS ECR | Container image registry |
| Secrets | AWS Secrets Manager + Vault | Secret management |
| DNS | Route53 + CloudFlare | DNS management, CDN |
| Monitoring | Prometheus + Grafana | Metrics and alerting |
| Logging | ELK Stack | Centralized logging |
| Tracing | Jaeger | Distributed tracing |

## Kubernetes Architecture

### Cluster Topology
```
Production Region: ap-southeast-1 (Singapore)
├── Node Group: core-services (m5.2xlarge x 6)
│   ├── customer-service (3 replicas)
│   ├── account-service (5 replicas)
│   ├── payment-service (8 replicas)
│   └── card-service (3 replicas)
├── Node Group: support-services (m5.xlarge x 4)
│   ├── notification-service (3 replicas)
│   ├── audit-service (3 replicas)
│   ├── report-service (2 replicas)
│   └── kyc-service (2 replicas)
├── Node Group: data-layer (r5.2xlarge x 6)
│   ├── PostgreSQL (Primary + 2 replicas)
│   ├── MongoDB (3-node replica set)
│   ├── Redis Cluster (6 nodes)
│   └── Kafka (5 brokers)
└── Node Group: observability (m5.xlarge x 3)
    ├── Prometheus
    ├── Grafana
    ├── Elasticsearch (3 nodes)
    └── Jaeger
```

### Namespace Strategy
```yaml
namespaces:
  - omniledger-core        # Core banking services
  - omniledger-support     # Supporting services
  - omniledger-data        # Data layer (managed)
  - omniledger-observability # Monitoring stack
  - omniledger-ingress     # API Gateway, load balancers
  - istio-system           # Service mesh control plane
```

## Deployment Manifests

### Service Deployment Example
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: omniledger-core
  labels:
    app: payment-service
    version: v1
spec:
  replicas: 8
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
        version: v1
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9090"
    spec:
      serviceAccountName: payment-service
      containers:
        - name: payment-service
          image: ECR_REGISTRY/omniledger/payment-service:v1.2.3
          ports:
            - containerPort: 8080
              name: http
            - containerPort: 9090
              name: metrics
            - containerPort: 50051
              name: grpc
          env:
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: payment-db-credentials
                  key: host
            - name: KAFKA_BROKERS
              valueFrom:
                configMapKeyRef:
                  name: kafka-config
                  key: brokers
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "2000m"
              memory: "2Gi"
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
          volumeMounts:
            - name: config
              mountPath: /app/config
      volumes:
        - name: config
          configMap:
            name: payment-service-config
```

### Horizontal Pod Autoscaler
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-service-hpa
  namespace: omniledger-core
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-service
  minReplicas: 5
  maxReplicas: 30
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
```

## CI/CD Pipeline

### GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy Service
on:
  push:
    branches: [main]
    paths:
      - 'services/**'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Tests
        run: make test
      
      - name: Security Scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          
      - name: Build Docker Image
        run: docker build -t $SERVICE_NAME:$SHA .
      
      - name: Push to ECR
        run: docker push $ECR_REGISTRY/$SERVICE_NAME:$SHA
      
      - name: Update ArgoCD Application
        run: |
          yq e ".spec.source.helm.parameters[0].value = \"$SHA\"" \
            -i argocd/apps/$SERVICE_NAME.yaml
          git commit -am "deploy: $SERVICE_NAME:$SHA"
          git push
```

### Deployment Strategy

| Strategy | Use Case |
|----------|----------|
| Rolling Update | Standard deployments (non-breaking changes) |
| Blue/Green | Major version upgrades, database migrations |
| Canary | High-risk changes, new features |

### Canary Deployment (Istio)
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: payment-service
spec:
  hosts:
    - payment-service
  http:
    - match:
        - headers:
            x-canary:
              exact: "true"
      route:
        - destination:
            host: payment-service
            subset: canary
    - route:
        - destination:
            host: payment-service
            subset: stable
          weight: 95
        - destination:
            host: payment-service
            subset: canary
          weight: 5
```

## Terraform Infrastructure

### Main Infrastructure
```hcl
# main.tf
module "vpc" {
  source  = "./modules/vpc"
  
  cidr_block = "10.0.0.0/16"
  azs        = ["ap-southeast-1a", "ap-southeast-1b", "ap-southeast-1c"]
  
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
}

module "eks" {
  source  = "./modules/eks"
  
  cluster_name    = "omniledger-prod"
  cluster_version = "1.28"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnet_ids
  
  node_groups = {
    core = {
      instance_types = ["m5.2xlarge"]
      min_size       = 4
      max_size       = 10
      desired_size   = 6
    }
    data = {
      instance_types = ["r5.2xlarge"]
      min_size       = 4
      max_size       = 8
      desired_size   = 6
    }
  }
}

module "rds" {
  source  = "./modules/rds"
  
  engine         = "aurora-postgresql"
  engine_version = "15.4"
  instance_class = "db.r5.2xlarge"
  
  cluster_size   = 3
  database_name  = "omniledger"
  
  backup_retention_period = 35
  preferred_backup_window = "02:00-03:00"
}
```

## Monitoring & Alerting

### Key Alerts
```yaml
groups:
  - name: omniledger.critical
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on {{ $labels.service }}"
          
      - alert: PaymentProcessingDelay
        expr: histogram_quantile(0.99, rate(payment_processing_duration_seconds_bucket[5m])) > 5
        for: 1m
        labels:
          severity: critical
          
      - alert: DatabaseConnectionPoolExhausted
        expr: pg_stat_activity_count / pg_settings_max_connections > 0.9
        for: 1m
        labels:
          severity: warning
```

## Disaster Recovery

### Backup Strategy
| Component | Method | Frequency | Retention |
|-----------|--------|-----------|-----------|
| PostgreSQL | Automated snapshots | Every 5min | 35 days |
| MongoDB | Continuous backup | Real-time | 30 days |
| Kafka | Topic replication | Real-time | 7 days |
| Redis | RDB + AOF | Every 1min | 7 days |
| S3/Documents | Cross-region replication | Real-time | Indefinite |

### Recovery Procedures
1. **Database failover**: Automated via Aurora/Atlas (< 30s)
2. **Service recovery**: K8s self-healing with pod restart
3. **Region failover**: DNS-based failover (< 5min)
4. **Full disaster recovery**: Terraform rebuild + data restore (< 1hr)
