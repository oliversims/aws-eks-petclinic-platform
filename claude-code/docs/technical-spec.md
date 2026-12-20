# Technical Specification — Petclinic Platform

> **Purpose:** Single source of truth for all infrastructure values for the **oliversims/petclinic-platform** project. Jira stories reference sections of this document via anchor links. Read the relevant section before implementing any story.
>
> **Convention:** Both **dev** and **prod** are defined and implemented in this repository. Runtime values live in `terraform/environments/{env}/terraform.tfvars` (gitignored — never committed) and in `helm-values/`. Do not invent values; update this document when those sources change.

---

## Table of Contents

1. [General Project Parameters](#general-project-parameters)
2. [Terraform State Backend](#terraform-state-backend)
3. [VPC Network Design](#vpc-network-design)
4. [Security Groups](#security-groups)
5. [EKS Cluster](#eks-cluster)
6. [ECR Container Registry](#ecr-container-registry)
7. [RDS Database](#rds-database)
8. [Secrets Management](#secrets-management)
9. [DNS and Ingress](#dns-and-ingress)
10. [Application Services](#application-services)
11. [Kubernetes Manifests](#kubernetes-manifests)
12. [Kubernetes Overlays](#kubernetes-overlays)
13. [CI/CD Pipeline](#cicd-pipeline)
14. [Observability](#observability)
15. [IRSA Roles](#irsa-roles)
16. [Security Controls](#security-controls)
17. [Scaling and Cost](#scaling-and-cost)
18. [Docker Build](#docker-build)
19. [Terraform Modules](#terraform-modules)
20. [Helm Charts](#helm-charts)
21. [GitOps with ArgoCD](#gitops-with-argocd)
22. [Karpenter (Node Autoscaling)](#karpenter-node-autoscaling)
23. [ADR Index](#adr-index)

---

## General Project Parameters

| Parameter | Value |
|-----------|-------|
| AWS Account | `<ACCOUNT_ID>` |
| AWS Region | `us-east-1` |
| Domain | `simsoliver.com` |
| Project Name | `petclinic` |
| Naming Convention | `petclinic-{env}-{resource}` (e.g., `petclinic-dev-vpc`, `petclinic-prod-eks`) |
| Environments | `dev`, `prod` (both implemented) |
| GitHub org | `oliversims` |
| Platform repo | `petclinic-platform` |
| Application repo | `spring-petclinic-microservices` |
| Terraform Version | `>= 1.6.0` |
| AWS Provider Version | `~> 5.0` |
| Spring Boot Version | `4.0.1` (parent POM: `org.springframework.boot:spring-boot-starter-parent`) |
| Spring Cloud Version | `2025.1.0` (Oakwood) |
| Java Version | `17` |
| EKS API public access CIDR | `<ADMIN_IP>/32` |
| Monthly budget | `$200` → `<ALERT_EMAIL>` (50% / 80% / 100% alerts) |

### Required Tags (All AWS Resources)

| Tag Key | Value | Purpose |
|---------|-------|---------|
| `Project` | `petclinic` | Cost allocation, resource grouping |
| `Environment` | `dev` or `prod` | Environment identification |
| `ManagedBy` | `terraform` | Drift detection, ownership |

These tags are applied via `default_tags` in the AWS provider configuration. Modules accept an additional `tags` variable to merge service-specific tags.

### Optional Tags

| Tag Key | Example | When Used |
|---------|---------|-----------|
| `Service` | `customers-service` | Per-service resources (ECR repos, log groups) |
| `Component` | `networking`, `compute` | Module-level classification |

---

## Terraform State Backend

| Parameter | Value |
|-----------|-------|
| Backend Type | S3 with DynamoDB locking |
| S3 Bucket | `petclinic-terraform-state-<ACCOUNT_ID>` |
| S3 Encryption | AES256 (SSE-S3) |
| S3 Versioning | Enabled |
| S3 Public Access | All blocked (4 settings) |
| DynamoDB Table | `petclinic-terraform-locks` |
| DynamoDB Partition Key | `LockID` (String) |
| Region | `us-east-1` |

### Per-Environment State Keys

| Environment | State Key | Purpose |
|-------------|-----------|---------|
| Dev | `petclinic/dev/terraform.tfstate` | Dev infrastructure state |
| Prod | `petclinic/prod/terraform.tfstate` | Prod infrastructure state |

### Bootstrap Script

`scripts/bootstrap/bootstrap-state.sh` provisions the S3 bucket and DynamoDB table. It is:

- Idempotent (safe to run multiple times)
- Accepts `--region` (default: `us-east-1`)
- Run once per AWS account before `terraform init`

### Operational scripts

| Script | Purpose |
|--------|---------|
| `scripts/bootstrap/bootstrap-state.sh` | Create S3 state bucket + DynamoDB lock table (once per account) |
| `scripts/helm/validate-helm.sh` | Dry-run / template-validate Helm chart + values (no cluster changes) |
| `scripts/k8s/apply-k8s.sh` | Apply live kubectl resources after Terraform (namespaces, ESO CRs, Karpenter YAML, Argo CD, ApplicationSets, K8sGPT) |
| `scripts/k8s/delete-k8s.sh` | Tear down kubectl-applied resources |
| `scripts/k8s/clean-leftovers.sh` | Clean orphaned AWS leftovers after destroy |
| `scripts/env/env-status.sh` | Show environment status (nodes, RDS, key workloads) |
| `scripts/env/stop-env.sh` | Scale nodes down / stop RDS to save cost between sessions |
| `scripts/env/start-env.sh` | Resume a stopped environment |
| `scripts/checks/check-az-spread.sh` | Verify pod AZ spread (especially prod topology constraints) |

See `scripts/README.txt` for usage. Prefer WSL when running from Windows.

---

## VPC Network Design

### Architecture Decision

Public edge, private compute and data. Public subnets hold ALB and NAT Gateways only. Private subnets hold EKS nodes and RDS (`map_public_ip_on_launch = false`). There is **no separate DB subnet tier** — RDS uses the same private subnets as EKS. An S3 Gateway endpoint keeps S3/ECR layer traffic off NAT. See [ADR-0001](#adr-index).

### CIDR Allocation

| Parameter | Dev | Prod |
|-----------|-----|------|
| VPC CIDR | `10.0.0.0/16` | `10.1.0.0/16` |
| Availability Zones | `us-east-1a`, `us-east-1b` | `us-east-1a`, `us-east-1b`, `us-east-1c` |
| Public Subnet 1 (AZ a) | `10.0.1.0/24` | `10.1.1.0/24` |
| Public Subnet 2 (AZ b) | `10.0.2.0/24` | `10.1.2.0/24` |
| Public Subnet 3 (AZ c) | — | `10.1.3.0/24` |
| Private Subnet 1 (AZ a) | `10.0.11.0/24` | `10.1.11.0/24` |
| Private Subnet 2 (AZ b) | `10.0.12.0/24` | `10.1.12.0/24` |
| Private Subnet 3 (AZ c) | — | `10.1.13.0/24` |
| NAT Gateways | 1 (`single_nat_gateway = true`) | 3 (one per AZ; `single_nat_gateway = false`) |

CIDRs are non-overlapping to allow future VPC peering if needed.

### VPC Settings

| Setting | Value |
|---------|-------|
| DNS Support | `true` |
| DNS Hostnames | `true` |
| Internet Gateway | 1 per VPC, attached |
| Public route | `0.0.0.0/0` → IGW |
| Private route | `0.0.0.0/0` → NAT (dev: shared NAT; prod: per-AZ NAT) |
| VPC Endpoints | S3 Gateway endpoint (free; ECR layers / state traffic) |

### Subnet Settings

| Setting | Public | Private |
|---------|--------|---------|
| `map_public_ip_on_launch` | `true` | `false` |
| Workloads | ALB, NAT | EKS nodes, RDS |

### EKS Subnet Tags (Required)

| Tag Key | Value | Purpose |
|---------|-------|---------|
| `kubernetes.io/cluster/petclinic-{env}` | `shared` | EKS / Karpenter / LB discovery |
| `kubernetes.io/role/elb` | `1` | Public subnets — ALB discovery |
| `kubernetes.io/role/internal-elb` | `1` | Private subnets — internal LB discovery (where applied) |

---

## Security Groups

Four security groups per environment. Security groups remain least-privilege; the only `0.0.0.0/0` ingress is the ALB on 80/443.

### EKS Cluster Security Group

| Rule | Type | Protocol | Port | Source/Destination |
|------|------|----------|------|--------------------|
| API Server access from nodes | Ingress | TCP | 443 | EKS Node SG |
| Control plane outbound | Egress | All | All | `0.0.0.0/0` |

### EKS Node Security Group

| Rule | Type | Protocol | Port | Source/Destination |
|------|------|----------|------|--------------------|
| All from cluster SG | Ingress | All | All | EKS Cluster SG |
| Inter-node communication | Ingress | All | All | Self (EKS Node SG) |
| API Gateway / Argo CD from ALB | Ingress | TCP | 8080 | ALB SG (and ops ALB SG in prod) |
| Grafana from ALB | Ingress | TCP | 3000 | ALB SG (and ops ALB SG in prod) |
| Zipkin from ALB | Ingress | TCP | 9411 | ALB SG (and ops ALB SG in prod) |
| All outbound via NAT | Egress | All | All | `0.0.0.0/0` |

ALB uses `target-type: ip`, so NodePort ranges are not used for app ingress.

### RDS Security Group

| Rule | Type | Protocol | Port | Source/Destination |
|------|------|----------|------|--------------------|
| MySQL from nodes | Ingress | TCP | 3306 | EKS Node SG |
| No other ingress | — | — | — | — |
| No egress rules | — | — | — | — |

**Critical:** RDS SG allows `3306` from EKS Node SG **only**. Never `0.0.0.0/0`.

### ALB Security Group

| Rule | Type | Protocol | Port | Source/Destination |
|------|------|----------|------|--------------------|
| HTTP from internet | Ingress | TCP | 80 | `0.0.0.0/0` |
| HTTPS from internet | Ingress | TCP | 443 | `0.0.0.0/0` |
| To gateway / Argo CD pods | Egress | TCP | 8080 | EKS Node SG |
| To Grafana pods | Egress | TCP | 3000 | EKS Node SG |
| To Zipkin pods | Egress | TCP | 9411 | EKS Node SG |

Prod with `shared_alb = false` also creates an **ops ALB** security group with the same 80/443 ingress pattern for Grafana / Zipkin / Argo CD.

---

## EKS Cluster

### Cluster Configuration

| Parameter | Dev | Prod |
|-----------|-----|------|
| Cluster Name | `petclinic-dev` | `petclinic-prod` |
| Kubernetes Version | `1.34` | `1.34` |
| API Server Endpoint | Public (restricted CIDR) | Public (restricted CIDR) |
| Public access CIDRs | `<ADMIN_IP>/32` | `<ADMIN_IP>/32` |
| Authentication Mode | `API_AND_CONFIG_MAP` | `API_AND_CONFIG_MAP` |
| Cluster Logging | `api`, `audit`, `authenticator` | `api`, `audit`, `authenticator` |
| Subnets | Private (AZ a + b) | Private (AZ a + b + c) |

### Cluster IAM Role

| Policy | Type |
|--------|------|
| `AmazonEKSClusterPolicy` | AWS Managed |

### OIDC Provider

Created from EKS cluster identity issuer URL. Required for IRSA (IAM Roles for Service Accounts). Distinct from the GitHub Actions OIDC provider (see [CI/CD Pipeline](#cicd-pipeline)).

### Managed Node Group

| Parameter | Dev | Prod |
|-----------|-----|------|
| Node Group Name | `petclinic-dev-nodes` | `petclinic-prod-nodes` |
| Instance Types | `["t4g.medium"]` | `["t4g.medium"]` |
| Architecture | ARM64 (Graviton) | ARM64 (Graviton) |
| AMI Type | `AL2023_ARM_64_STANDARD` | `AL2023_ARM_64_STANDARD` |
| Capacity Type | `ON_DEMAND` | `ON_DEMAND` |
| Min Size | 2 | 3 |
| Max Size | 4 | 6 |
| Desired Size | 3 | 3 |
| Disk Size | 20 GB | 20 GB |

Managed node group is the baseline capacity. Karpenter may launch additional on-demand nodes for pending pods (see [Karpenter](#karpenter-node-autoscaling)). Do not shrink the managed node group below these floors without updating Karpenter limits and quotas.

### Node IAM Role Policies

| Policy | Type |
|--------|------|
| `AmazonEKSWorkerNodePolicy` | AWS Managed |
| `AmazonEKS_CNI_Policy` | AWS Managed |
| `AmazonEC2ContainerRegistryReadOnly` | AWS Managed |

### EKS Managed Add-ons

| Add-on | Purpose | IRSA Required |
|--------|---------|---------------|
| `coredns` | Cluster DNS | No |
| `kube-proxy` | Network proxy | No |
| `vpc-cni` | Pod networking (`enableNetworkPolicy = "true"`) | No |
| `aws-ebs-csi-driver` | EBS PersistentVolumes (Prometheus, Grafana, Loki) | Yes (`AmazonEBSCSIDriverPolicy`) |
| `metrics-server` | Metrics for HPA | No |

Add-on versions come from `data.aws_eks_addon_version` (`most_recent` for the cluster version), never the string `latest`. Resolve conflicts strategy: `OVERWRITE` for initial setup. Gated by `install_ebs_csi = true` once the cluster exists. Default StorageClass: `gp3`.

---

## ECR Container Registry

### Repository Configuration

| Parameter | Dev | Prod |
|-----------|-----|------|
| Registry Type | ECR Private | ECR Private |
| Terraform Resource | `aws_ecr_repository` | `aws_ecr_repository` |
| Region | `us-east-1` | `us-east-1` |
| Tag Mutability | `MUTABLE` | `IMMUTABLE` |
| Image Scanning | Scan-on-push enabled | Scan-on-push enabled |
| Encryption | AES256 (default) | AES256 (default) |

### Repositories (8 per environment)

| Repository Name | Service | Image URI Pattern |
|-----------------|---------|-------------------|
| `petclinic-{env}/config-server` | Config Server | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/config-server:{tag}` |
| `petclinic-{env}/discovery-server` | Discovery Server | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/discovery-server:{tag}` |
| `petclinic-{env}/api-gateway` | API Gateway | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/api-gateway:{tag}` |
| `petclinic-{env}/customers-service` | Customers Service | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/customers-service:{tag}` |
| `petclinic-{env}/visits-service` | Visits Service | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/visits-service:{tag}` |
| `petclinic-{env}/vets-service` | Vets Service | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/vets-service:{tag}` |
| `petclinic-{env}/genai-service` | GenAI Service | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/genai-service:{tag}` |
| `petclinic-{env}/admin-server` | Admin Server | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/admin-server:{tag}` |

### ECR Authentication

```bash
# Login (same region as infra)
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

# Push
docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-{env}/{service}:{tag}
```

### Image Tag Strategy

| Context | Tag Format | Example |
|---------|------------|---------|
| CI/CD builds | Short commit SHA (7 chars) | `a1b2c3d` |
| Placeholder until CI | `TAG` (chart default) | — |
| Never used in live | `latest` | — |

The same short SHA is pushed under both `petclinic-dev/*` and `petclinic-prod/*` so one `image.tag` in `helm-values/{service}.yaml` works for both environments; only `image.registry` differs per env file.

### Lifecycle Policies

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }
  ]
}
```

---

## RDS Database

### Instance Configuration

| Parameter | Dev | Prod |
|-----------|-----|------|
| DB Identifier | `petclinic-dev-mysql` | `petclinic-prod-mysql` |
| Engine | MySQL `8.0.46` | MySQL `8.0.46` |
| Instance Class | `db.t4g.micro` | `db.t4g.small` |
| Multi-AZ | `false` | `false` |
| Subnets | Private app subnets (same tier as EKS) | Private app subnets (same tier as EKS) |
| Allocated Storage | 20 GB | 20 GB |
| Max Allocated Storage | 20 GB | 20 GB |
| Storage Type | `gp3` | `gp3` |
| Storage Encrypted | `true` (AWS default KMS key) | `true` (AWS default KMS key) |
| Backup Retention | 7 days | 7 days |
| Skip Final Snapshot | `true` | `true` |
| Deletion Protection | `false` | `false` |
| Master Username | `petclinic` | `petclinic` |
| Master Password | Generated via `random_password` | Generated via `random_password` |

### Parameter Group

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `character_set_server` | `utf8mb4` | Full Unicode support |
| `collation_server` | `utf8mb4_unicode_ci` | Unicode collation |

### Database Schema

All three database services use a shared `petclinic` database. Each service's schema.sql begins with `CREATE DATABASE IF NOT EXISTS petclinic; USE petclinic;`. See [ADR-0003](#adr-index).

#### Tables (7 total across 3 services)

**Customers Service** — 3 tables:

| Table | Columns | Foreign Keys |
|-------|---------|-------------|
| `types` | `id` (PK, AUTO_INCREMENT), `name` | None |
| `owners` | `id` (PK), `first_name`, `last_name`, `address`, `city`, `telephone` | None |
| `pets` | `id` (PK), `name`, `birth_date`, `type_id`, `owner_id` | `owner_id` → `owners(id)`, `type_id` → `types(id)` |

**Vets Service** — 3 tables:

| Table | Columns | Foreign Keys |
|-------|---------|-------------|
| `vets` | `id` (PK, AUTO_INCREMENT), `first_name`, `last_name` | None |
| `specialties` | `id` (PK), `name` | None |
| `vet_specialties` | `vet_id`, `specialty_id` | `vet_id` → `vets(id)`, `specialty_id` → `specialties(id)` |

**Visits Service** — 1 table:

| Table | Columns | Foreign Keys |
|-------|---------|-------------|
| `visits` | `id` (PK, AUTO_INCREMENT), `pet_id`, `visit_date`, `description` | `pet_id` → `pets(id)` |

#### Schema Initialization Order

**Critical:** The `visits` table has `FOREIGN KEY (pet_id) REFERENCES pets(id)`, which is in the customers service schema. Initialization order:

1. **Customers Service** schema — creates `types`, `owners`, `pets`
2. **Vets Service** schema — creates `vets`, `specialties`, `vet_specialties` (independent)
3. **Visits Service** schema — creates `visits` (depends on `pets` from step 1)

**Strategy:** Let Spring Boot auto-initialize schemas on first startup with `spring.sql.init.mode=always` and `mysql` profile. The init order is enforced by deploying customers-service before visits-service.

### Connection String Format

```
jdbc:mysql://{rds-endpoint}:3306/petclinic
```

Example: `jdbc:mysql://petclinic-dev-mysql.xxxxx.us-east-1.rds.amazonaws.com:3306/petclinic`

---

## Secrets Management

### Why AWS Secrets Manager

AWS Secrets Manager stores database credentials and API keys with fine-grained IAM and optional rotation. External Secrets Operator syncs them into Kubernetes Secrets. See [ADR-0011](#adr-index).

### Secrets

| Secret Name | Type | Content | Created By |
|-------------|------|---------|------------|
| `petclinic/{env}/rds-credentials` | JSON (`{"username":"...","password":"..."}`) | RDS master credentials | RDS module |
| `petclinic/{env}/openai-api-key` | Plaintext | OpenAI API key value | Secrets module |

> **Note:** Secret names use forward-slash convention (`petclinic/{env}/...`). Encrypted with the default AWS KMS key (`aws/secretsmanager`). Supply `openai_api_key` via tfvars or `TF_VAR_openai_api_key` at apply time — **never commit real keys**. Document placeholders only: `sk-proj-...` / `REPLACE_ME`.

RDS credentials are created by the RDS module with `random_password` and stored as JSON. The secrets module handles non-RDS secrets only.

### External Secrets Operator (ESO)

| Parameter | Value |
|-----------|-------|
| Installation | Terraform `helm_release` in secrets module (`install_eso = true`) |
| Chart version | `2.10.0` |
| Namespace | `external-secrets` |
| Store Type | `ClusterSecretStore` |
| Provider | AWS Secrets Manager |
| Auth | IRSA (see [IRSA Roles](#irsa-roles)) |

ClusterSecretStore and ExternalSecret CRs are Git YAML under `k8s/base/external-secrets/` (applied by `scripts/k8s/apply-k8s.sh`), not the Terraform Kubernetes provider.

### ClusterSecretStore Configuration

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
            namespace: external-secrets
```

### ExternalSecret Manifests

**RDS Credentials** (`k8s/base/external-secrets/rds-credentials.yaml`):

| Field | Value |
|-------|-------|
| `secretStoreRef.name` | `aws-secrets-manager` |
| `secretStoreRef.kind` | `ClusterSecretStore` |
| `refreshInterval` | `1h` |
| `target.name` | `rds-credentials` |
| `data[0].secretKey` | `username` |
| `data[0].remoteRef.key` | `petclinic/{env}/rds-credentials` |
| `data[0].remoteRef.property` | `username` |
| `data[1].secretKey` | `password` |
| `data[1].remoteRef.key` | `petclinic/{env}/rds-credentials` |
| `data[1].remoteRef.property` | `password` |

**OpenAI API Key** (`k8s/base/external-secrets/openai-api-key.yaml`):

| Field | Value |
|-------|-------|
| `refreshInterval` | `1h` |
| `target.name` | `openai-api-key` |
| `data[0].secretKey` | `OPENAI_API_KEY` |
| `data[0].remoteRef.key` | `petclinic/{env}/openai-api-key` |

---

## DNS and Ingress

### Domain and Hosts

| Host | Dev | Prod |
|------|-----|------|
| App (api-gateway) | `petclinic-dev.simsoliver.com` | `petclinic.simsoliver.com` |
| Grafana | `grafana-dev.simsoliver.com` | `grafana.simsoliver.com` |
| Zipkin | `zipkin-dev.simsoliver.com` | `zipkin.simsoliver.com` |
| Argo CD | `argocd-dev.simsoliver.com` | `argocd.simsoliver.com` |

### ACM Certificate

| Parameter | Dev | Prod |
|-----------|-----|------|
| Domain | `*.simsoliver.com` (wildcard) | `*.simsoliver.com` (wildcard) |
| Validation | DNS (Route 53) | DNS (Route 53) |
| Region | `us-east-1` (same as ALB) | `us-east-1` |
| `create_hosted_zone` | `false` (lookup existing) | `false` (lookup existing) |
| `create_acm_certificate` | `true` | `true` |

### Route 53

| Parameter | Value |
|-----------|-------|
| Hosted Zone | `simsoliver.com` (looked up; not created by Terraform) |
| Record writer | ExternalDNS (watches Ingress; writes ALB alias A records) |

See [ADR-0012](#adr-index).

### AWS Load Balancer Controller

| Parameter | Value |
|-----------|-------|
| Installation | Helm (`aws-load-balancer-controller`) via dns module |
| Chart version | `3.5.0` |
| Namespace | `kube-system` |
| Auth | IRSA |
| IngressClass | `alb` |
| Gate | `install_lb_controller = true` |

### ExternalDNS

| Parameter | Value |
|-----------|-------|
| Installation | Helm via dns module |
| Chart version | `1.21.1` |
| Namespace | `kube-system` |
| Auth | IRSA |
| Policy | `sync` (delete owned records when Ingresses go away) |
| Gate | `install_external_dns = true` |

### Shared vs split ALBs

| Parameter | Dev | Prod |
|-----------|-----|------|
| `shared_alb` | `true` | `false` |
| App ALB name | `petclinic-dev` (IngressGroup) | `petclinic-prod` |
| Ops ALB name | Same as app | `petclinic-prod-ops` (Grafana / Zipkin / Argo CD) |
| WAF on app ingress | No | Yes (`wafv2AclArn` on api-gateway Ingress) |

### Ingress Resource Annotations (api-gateway)

Typical annotations (values filled from `helm-values/{env}.yaml`):

```yaml
kubernetes.io/ingress.class: alb
alb.ingress.kubernetes.io/scheme: internet-facing
alb.ingress.kubernetes.io/target-type: ip
alb.ingress.kubernetes.io/certificate-arn: "{acm-certificate-arn}"
alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
alb.ingress.kubernetes.io/ssl-redirect: "443"
alb.ingress.kubernetes.io/security-groups: "{alb-sg-id}"
alb.ingress.kubernetes.io/load-balancer-name: "petclinic-{env}"
alb.ingress.kubernetes.io/healthcheck-path: /actuator/health
alb.ingress.kubernetes.io/healthcheck-port: "8080"
```

Prod additionally attaches the regional WAFv2 Web ACL ARN on the app Ingress. Dev uses `alb.ingress.kubernetes.io/group.name: petclinic-dev` so app + ops share one ALB.

### Ingress Routing

| Path | Backend Service | Port |
|------|-----------------|------|
| `/` | `api-gateway` | 8080 |

All routing to backend services is handled by Spring Cloud Gateway, not by the ALB Ingress.

---

## Application Services

### Service Inventory

| Service | Spring Name | Port | MySQL | Config Server | Discovery | Startup Order |
|---------|-------------|------|-------|---------------|-----------|---------------|
| Config Server | `config-server` | 8888 | No | Self (Git backend) | No | 1st (must be healthy first) |
| Discovery Server | `discovery-server` | 8761 | No | Yes | Self (Eureka) | 2nd (depends on Config) |
| API Gateway | `api-gateway` | 8080 | No | Yes | Yes | 3rd+ |
| Customers Service | `customers-service` | 8081 | Yes | Yes | Yes | 3rd+ (before Visits) |
| Visits Service | `visits-service` | 8082 | Yes | Yes | Yes | After Customers (FK dependency) |
| Vets Service | `vets-service` | 8083 | Yes | Yes | Yes | 3rd+ |
| GenAI Service | `genai-service` | 8084 | Optional | Yes | Yes | 3rd+ |
| Admin Server | `admin-server` | 9090 | No | Yes | Yes | 3rd+ |

### Spring Profiles

| Profile | Purpose | When Active |
|---------|---------|-------------|
| `docker` | Config Server URL uses Docker/K8s DNS (`config-server`) | Set in container / chart (`springProfiles`) |
| `mysql` | Switches from HSQLDB to MySQL | DB services: `docker,mysql` |
| `production` | Required for vets-service Caffeine cache (`@Profile("production")`) | Set via app config where needed |
| `chaos-monkey` | Chaos engineering | Optional, testing only |
| `native` | Config Server local filesystem instead of Git | Config Server only |

### Config Server Details

| Parameter | Value |
|-----------|-------|
| Git URI | `https://github.com/spring-petclinic/spring-petclinic-microservices-config` |
| Default Label (branch) | `main` |
| Config Import | `optional:configserver:${CONFIG_SERVER_URL:http://localhost:8888/}` |
| Docker / K8s Override | `configserver:http://config-server:8888` |

### API Gateway Routes

| Route ID | Path | Target | Filters |
|----------|------|--------|---------|
| `vets-service` | `/api/vet/**` | `lb://vets-service` | `StripPrefix=2` |
| `visits-service` | `/api/visit/**` | `lb://visits-service` | `StripPrefix=2` |
| `customers-service` | `/api/customer/**` | `lb://customers-service` | `StripPrefix=2` |
| `genai-service` | `/api/genai/**` | `lb://genai-service` | `StripPrefix=2`, CircuitBreaker |

Default filters on all routes: `CircuitBreaker` (with `/fallback` URI), `Retry` (1 retry on `SERVICE_UNAVAILABLE`). Resilience4j `TimeLimiter` timeout: 10 seconds.

The API Gateway also serves the AngularJS frontend (static assets). All backend API calls go through the gateway routes above.

### GenAI Service Configuration

| Parameter | Value |
|-----------|-------|
| AI Provider | OpenAI (default) |
| Model | `gpt-4o-mini` (app default) |
| API Key Env Var | `OPENAI_API_KEY` (from ESO secret) |
| Application Type | Reactive (WebFlux) |

---

## Kubernetes Manifests

### Namespaces

| Namespace | Purpose | PSA Labels |
|-----------|---------|------------|
| `petclinic-dev` / `petclinic-prod` | Application services | `enforce: baseline`, `warn: restricted` |
| `monitoring` | Prometheus, Grafana, Loki, Fluent Bit | Terraform Helm only |
| `tracing` | Zipkin | Terraform Helm only |
| `external-secrets` | ESO | Terraform Helm |
| `argocd` | Argo CD | Operator `kubectl apply -k` |
| `karpenter` | Karpenter controller | Terraform Helm |
| `k8sgpt-operator-system` | K8sGPT operator | `scripts/k8s/apply-k8s.sh` |

Do **not** add `monitoring` / `tracing` / `karpenter` to Argo CD AppProjects.

### Standard Labels (All Resources)

```yaml
app.kubernetes.io/name: "{service-name}"
app.kubernetes.io/part-of: petclinic
app.kubernetes.io/managed-by: Helm
app.kubernetes.io/component: "{server|service|gateway|admin}"
```

### Health Probes (All Services)

| Probe | Path | Port | Period | Timeout | Failure Threshold |
|-------|------|------|--------|---------|-------------------|
| Startup | `/actuator/health` | Service port | 10s | 5s | 30 (up to ~5 min) |
| Readiness | `/actuator/health/readiness` | Service port | 10s | 5s | 3 |
| Liveness | `/actuator/health/liveness` | Service port | 15s | 5s | 3 |

StartupProbe runs first and disables readiness/liveness until Spring Boot is up. Config Server may use `/actuator/health` for all three probes.

### Resource Requests and Limits

| Service | CPU Request | CPU Limit | Memory Request | Memory Limit |
|---------|-------------|-----------|----------------|--------------|
| config-server | 100m | 500m | 128Mi | 512Mi |
| discovery-server | 100m | 500m | 128Mi | 512Mi |
| api-gateway | 200m | 1000m | 128Mi | 512Mi |
| customers-service | 100m | 500m | 128Mi | 512Mi |
| visits-service | 100m | 500m | 128Mi | 512Mi |
| vets-service | 100m | 500m | 128Mi | 512Mi |
| genai-service | 100m | 500m | 128Mi | 512Mi |
| admin-server | 100m | 500m | 128Mi | 512Mi |

### Environment Variables per Service

**All services:**

| Variable | Value | Source |
|----------|-------|--------|
| `SPRING_PROFILES_ACTIVE` | `docker` (non-DB) or `docker,mysql` (DB services) | Helm values |
| `CONFIG_SERVER_URL` | `http://config-server:8888` | ConfigMap |

**DB services (customers, visits, vets) — additional:**

| Variable | Value | Source |
|----------|-------|--------|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://{rds-endpoint}:3306/petclinic` | ConfigMap |
| `SPRING_DATASOURCE_USERNAME` | From secret | K8s Secret (ESO) |
| `SPRING_DATASOURCE_PASSWORD` | From secret | K8s Secret (ESO) |

**GenAI service — additional:**

| Variable | Value | Source |
|----------|-------|--------|
| `OPENAI_API_KEY` | From secret | K8s Secret (ESO) |

**Tracing (api-gateway, customers, visits, vets, genai only):**

| Variable | Value |
|----------|-------|
| `MANAGEMENT_TRACING_EXPORT_ZIPKIN_ENDPOINT` | Zipkin collector URL in-cluster |
| `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` | Sampling rate from values |

Not set on config-server, discovery-server, or admin-server.

### Init Containers (Startup Order Enforcement)

Services that depend on Config Server wait until it is healthy; services that depend on Discovery add a second wait. Implemented as Helm `initContainers` in per-service values (busybox `wget` loops against `/actuator/health`).

### SecurityContext (All Deployments)

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
containers:
  - securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
      readOnlyRootFilesystem: false  # Spring Boot needs /tmp
```

### Live vs reference manifests

| Path | Role |
|------|------|
| `helm/petclinic-service/` + `helm-values/` | Live application packaging (Argo CD) |
| `k8s/base/` | Namespaces, ExternalSecrets (live) |
| `k8s/security/{dev,prod}/` | NetworkPolicies, ResourceQuota, LimitRange |
| `k8s/argocd/` | Argo CD install + ApplicationSets |
| `k8s/karpenter/{dev,prod}/` | NodePool + EC2NodeClass |
| `k8s/k8sgpt/` | K8sGPT operator + CR |
| `k8s-reference/` | Pre-Helm plain YAML + overlays — **do not apply** for the live path |

---

## Kubernetes Overlays

Environment-specific behavior is expressed via Helm values (not Kustomize overlays for the eight services). Section name retained for existing anchors.

### Dev (`helm-values/dev.yaml`)

| Parameter | Value |
|-----------|-------|
| Namespace | `petclinic-dev` |
| `replicaCount` | `1` (all services) |
| HPA / PDB | Forced off |
| Topology spread | `maxSkew: 1`, `topology.kubernetes.io/zone`, `whenUnsatisfiable: ScheduleAnyway` |
| Image registry | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-dev` |
| Ingress host | `petclinic-dev.simsoliver.com` |
| ALB | Shared group `petclinic-dev` |

### Prod (`helm-values/prod.yaml`)

| Parameter | Value |
|-----------|-------|
| Namespace | `petclinic-prod` |
| Default `replicaCount` | `3` |
| `replicaOverrides` | `discovery-server: 1`, `admin-server: 1` |
| GenAI replicas | `3` (default; no override) |
| Topology spread | `maxSkew: 1`, zone key, `whenUnsatisfiable: DoNotSchedule` |
| Image registry | `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/petclinic-prod` |
| Ingress host | `petclinic.simsoliver.com` |
| ALB | App-only (`groupName: ""`); WAF ACL ARN set |

Effective prod replicas (before HPA scale-up):

| Service | Replicas |
|---------|----------|
| config-server | 3 |
| discovery-server | 1 |
| api-gateway | 3 |
| customers-service | 3 |
| visits-service | 3 |
| vets-service | 3 |
| genai-service | 3 |
| admin-server | 1 |

### Horizontal Pod Autoscaler (Prod — request-path services)

| Service | Min | Max | CPU Target | Enabled in service values |
|---------|-----|-----|------------|---------------------------|
| api-gateway | 3 | 6 | 70% | Yes |
| customers-service | 3 | 6 | 70% | Yes |
| visits-service | 3 | 6 | 70% | Yes |
| vets-service | 3 | 6 | 70% | Yes |
| genai-service | 3 | 6 | 70% | Yes (PDB off) |
| config / discovery / admin | — | — | — | HPA disabled |

Dev forces `autoscaling.enabled: false` for every service.

### Pod Disruption Budgets

Enabled per service values for prod request-path / config where flagged (`minAvailable: 1` pattern). Dev forces PDB off. Discovery and admin keep PDB disabled.

### Resource Quotas (`k8s/security/{env}/`)

| Parameter | Dev | Prod |
|-----------|-----|------|
| Max CPU requests | `4` | `12` |
| Max Memory requests | `4Gi` | `12Gi` |
| Max Pods | `40` | `80` |

LimitRange defaults (both envs): request `100m` / `128Mi`, limit `500m` / `512Mi`.

### Helm Values Structure

```
helm-values/
├── {service}.yaml     # ports, env, init containers, HPA/PDB flags
├── dev.yaml           # env overrides (merged last)
└── prod.yaml          # env overrides (merged last)
```

Argo CD merges **service file, then env file** (env wins). Image tags are updated by CI in `{service}.yaml` only.

---

## CI/CD Pipeline

### Architecture: CI + GitOps

GitHub Actions handles **CI only** (build, test, push images, commit tags). **Argo CD handles CD**. GitHub Actions never runs `kubectl` or `helm upgrade`.

| Concern | Tool | How |
|---------|------|-----|
| Build & Push images | App fork GitHub Actions | `build-push.yml` — ARM64 images → ECR |
| Update image tags | Platform GitHub Actions | `update-image-tags.yml` — commits tag to `helm-values/` |
| Deploy to Kubernetes | Argo CD | ApplicationSets watch Git and sync Helm releases |
| Terraform security scan | Platform GitHub Actions | `checkov.yml` |

### Workflows

| Workflow | Repo | File | Trigger | What it does |
|----------|------|------|---------|--------------|
| Build & Push | `spring-petclinic-microservices` (fork) | `.github/workflows/build-push.yml` | Push to `main` | Build ARM64, Trivy, push to ECR, `repository_dispatch` |
| Update Image Tags | `petclinic-platform` | `.github/workflows/update-image-tags.yml` | `repository_dispatch` (`app-image-built`) | `yq` image.tag → commit |
| Checkov | `petclinic-platform` | `.github/workflows/checkov.yml` | PR / push (Terraform) | Static IaC scan |

Cross-repo trigger is **`repository_dispatch`**, not `workflow_run`.

### OIDC Federation (No Long-Lived Credentials)

| Parameter | Value |
|-----------|-------|
| Module | `terraform/modules/github-oidc/` — called from **dev root only** |
| OIDC Provider | `token.actions.githubusercontent.com` |
| Audience | `sts.amazonaws.com` |
| Subject Filter | `repo:oliversims/spring-petclinic-microservices:ref:refs/heads/main` |
| IAM Role | `petclinic-github-actions-role` |
| Permissions | ECR push only (no S3/DynamoDB; CI does not run Terraform) |

### GitHub Secrets / Variables (operator-managed)

| Name | Purpose |
|------|---------|
| `AWS_REGION` | `us-east-1` |
| `AWS_ROLE_ARN` | OIDC role ARN for `aws-actions/configure-aws-credentials` |
| `AWS_ACCOUNT_ID` | `<ACCOUNT_ID>` |

### Build Steps (build-push.yml)

1. Checkout application repo
2. Set up JDK 17
3. Set up Docker Buildx + QEMU (ARM64 on x86 runners)
4. Configure AWS credentials (OIDC → `petclinic-github-actions-role`)
5. Login to ECR in `us-east-1`
6. Maven build: `./mvnw clean install -P buildDocker -Dcontainer.platform="linux/arm64"`
7. Trivy scan: fail on CRITICAL
8. Tag images with short SHA: `${GITHUB_SHA::7}`
9. Push all 8 images to both `petclinic-dev/*` and `petclinic-prod/*`
10. Dispatch `app-image-built` to the platform repo

### Update Image Tags Steps (update-image-tags.yml)

1. Checkout platform repo
2. For each service in the dispatch payload: `yq -i '.image.tag = "{SHA}"' helm-values/{service}.yaml`
3. Commit + push: `ci: update image tags to ${SHA} (...)`

Argo CD detects the Git change and syncs (both environments currently use automated sync — see [GitOps](#gitops-with-argocd)).

---

## Observability

Stack: **Prometheus + Grafana**, **Loki**, **Fluent Bit**, **Zipkin**. **No Tempo.** Installed by `terraform/modules/observability/` when `install_observability = true`. See [ADR-0013](#adr-index).

### Chart versions

| Component | Chart | Version |
|-----------|-------|---------|
| kube-prometheus-stack | prometheus-community | `88.6.2` |
| Loki | grafana | `18.7.6` |
| Fluent Bit | fluent | `0.53.0` |
| Zipkin | in-repo `helm/zipkin/` | Terraform `helm_release` |

### Prometheus

| Parameter | Dev | Prod |
|-----------|-----|------|
| Namespace | `monitoring` | `monitoring` |
| Retention | 7 days | 15 days |
| Storage | PVC (EBS, 10Gi) | PVC (EBS, 50Gi) |

#### Scrape Targets

| Job Name | Target | Metrics Path | Port |
|----------|--------|-------------|------|
| `config-server` | `config-server.petclinic-{env}:8888` | `/actuator/prometheus` | 8888 |
| `discovery-server` | `discovery-server.petclinic-{env}:8761` | `/actuator/prometheus` | 8761 |
| `api-gateway` | `api-gateway.petclinic-{env}:8080` | `/actuator/prometheus` | 8080 |
| `customers-service` | `customers-service.petclinic-{env}:8081` | `/actuator/prometheus` | 8081 |
| `visits-service` | `visits-service.petclinic-{env}:8082` | `/actuator/prometheus` | 8082 |
| `vets-service` | `vets-service.petclinic-{env}:8083` | `/actuator/prometheus` | 8083 |
| `genai-service` | `genai-service.petclinic-{env}:8084` | `/actuator/prometheus` | 8084 |
| `admin-server` | `admin-server.petclinic-{env}:9090` | `/actuator/prometheus` | 9090 |

### Grafana

| Parameter | Value |
|-----------|-------|
| Namespace | `monitoring` |
| Datasources | Prometheus, Loki (auto-configured) |
| Admin password | `random_password` + sensitive Terraform output |
| Public host | `grafana-dev.simsoliver.com` / `grafana.simsoliver.com` |
| Dashboards | Provisioned from `k8s/observability/` |

### Alertmanager

| Parameter | Value |
|-----------|-------|
| Namespace | `monitoring` |
| Slack channel | `#alertmanager` |
| Slack webhook | Supplied in tfvars / `TF_VAR_slack_webhook_url` — **never commit or paste the URL** |
| Empty webhook | Alertmanager blackhole (no notifications) |

### Fluent Bit (Logging)

| Parameter | Value |
|-----------|-------|
| Deployment | DaemonSet on all nodes |
| Output | Loki (`http://loki.monitoring:3100`) |
| Log Labels | `namespace`, `pod`, `container` |
| Auth | None — in-cluster; no IRSA |

### Loki (Log Aggregation)

| Parameter | Dev | Prod |
|-----------|-----|------|
| Namespace | `monitoring` | `monitoring` |
| Port | 3100 | 3100 |
| Mode | SingleBinary on EBS PVC | SingleBinary on EBS PVC |
| Storage | 10Gi | 50Gi |
| Retention | 7 days (`168h`) | 30 days (`720h`) |

### Zipkin (Tracing)

| Parameter | Value |
|-----------|-------|
| Namespace | `tracing` |
| Port | 9411 |
| Chart | In-repo `helm/zipkin/` |
| Public host | `zipkin-dev.simsoliver.com` / `zipkin.simsoliver.com` |
| Services | OpenTelemetry / Micrometer Zipkin export from selected services |

**Tempo is not installed.**

---

## IRSA Roles

IAM Roles for Service Accounts, each with an OIDC trust policy scoped to a specific Kubernetes ServiceAccount. Fluent Bit does not use IRSA (logs stay in-cluster). Argo CD does not use IRSA.

| Role Name Pattern | K8s ServiceAccount | Namespace | IAM Policy | Used By |
|-------------------|--------------------|-----------|------------|---------|
| `petclinic-{env}-eso-role` | `external-secrets-sa` | `external-secrets` | `secretsmanager:GetSecretValue`, `DescribeSecret` on `petclinic/*` | ESO |
| `petclinic-{env}-lb-controller-role` | `aws-load-balancer-controller` | `kube-system` | Vendored LB controller policy | ALB Controller |
| `petclinic-{env}-external-dns-role` | ExternalDNS SA | `kube-system` | Route 53 change/list on the hosted zone | ExternalDNS |
| `petclinic-{env}-ebs-csi-role` | `ebs-csi-controller-sa` | `kube-system` | `AmazonEBSCSIDriverPolicy` | EBS CSI |
| `petclinic-{env}-karpenter-role` | `karpenter` | `karpenter` | Karpenter controller policy (EC2, IAM PassRole, SQS, pricing, SSM, EKS describe) | Karpenter |

### IRSA Trust Policy Template

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/{oidc-provider}"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "{oidc-provider}:sub": "system:serviceaccount:{namespace}:{sa-name}",
        "{oidc-provider}:aud": "sts.amazonaws.com"
      }
    }
  }]
}
```

---

## Security Controls

### Encryption Matrix

| Resource | Encryption at Rest | Encryption in Transit | Key |
|----------|-------------------|----------------------|-----|
| RDS MySQL | KMS (AWS default key) | SSL available | AWS managed |
| S3 (state bucket) | SSE-S3 (AES256) | HTTPS enforced | AWS managed |
| EBS Volumes | Default encryption / gp3 CSI | N/A | AWS managed |
| ECR Images | AES256 | HTTPS | AWS managed |
| Secrets Manager | KMS (`aws/secretsmanager`) | HTTPS | AWS managed |
| ALB | N/A | TLS termination (ACM wildcard) | ACM |
| Prod app ALB | N/A | TLS + WAFv2 Web ACL | ACM + WAF |

### Kubernetes Network Policies

Defined in `k8s/security/{dev,prod}/network-policies.yaml`:

| Policy | Namespace | Effect |
|--------|-----------|--------|
| Default deny ingress | `petclinic-{env}` | Deny all ingress by default |
| Config / Discovery allow | `petclinic-{env}` | Allow in-namespace traffic to 8888 / 8761 |
| API Gateway allow | `petclinic-{env}` | Allow ingress to 8080 from **VPC CIDR** (ALB `target-type: ip`) |
| Domain services allow | `petclinic-{env}` | Allow from api-gateway pods |
| Admin allow | `petclinic-{env}` | Internal / restricted |
| Prometheus scrape | `petclinic-{env}` | Allow from `monitoring` namespace |

VPC CNI network policy support is enabled on the cluster.

### Pod Security Admission

| Namespace | Enforce | Warn | Audit |
|-----------|---------|------|-------|
| `petclinic-dev` | `baseline` | `restricted` | `restricted` |
| `petclinic-prod` | `baseline` | `restricted` | `restricted` |

### K8sGPT

Present under `k8s/k8sgpt/` and wired into `scripts/k8s/apply-k8s.sh` (operator install → OpenAI ExternalSecret → K8sGPT CR → IngressClass RBAC). Targets the app namespace for AI-assisted diagnosis; Slack notifications use a dedicated webhook (separate from Alertmanager). Never commit API keys or webhook URLs.

---

## Scaling and Cost

### Capacity summary

| Resource | Dev | Prod |
|----------|-----|------|
| EKS nodes (managed) | 2–4 × `t4g.medium` (desired 3) | 3–6 × `t4g.medium` (desired 3) |
| Karpenter | On-demand ARM `t4g.small`/`t4g.medium`, limits CPU 8 / mem 16Gi | Same pattern (env YAML) |
| RDS | `db.t4g.micro` single-AZ | `db.t4g.small` single-AZ |
| NAT | 1 | 3 |
| App replicas | 1 each | 3 default (discovery/admin = 1); HPA 3–6 on gateway + domain + genai |

### Monthly cost drivers

Dominant line items: **EKS control plane** (~$73/env), **NAT Gateways**, and **EC2** (`t4g.medium` nodes). Observability PVCs, ALB(s), ECR, Secrets Manager, and Route 53 are smaller. Account budget alert: **$200**/month to `<ALERT_EMAIL>`.

Use `scripts/env/stop-env.sh` / `start-env.sh` between sessions to stop RDS and scale nodes; control plane and NAT continue to bill while the environment exists.

### Budget Alerts

| Parameter | Value |
|-----------|-------|
| Monthly budget | `$200` |
| Alert thresholds | 50%, 80%, 100% |
| Notification email | `<ALERT_EMAIL>` |

---

## Docker Build

### Build Command

```bash
# Build all 8 Docker images for ARM64 (required for t4g Graviton nodes)
./mvnw clean install -P buildDocker -Dcontainer.platform="linux/arm64"
```

> **Important:** EKS nodes are ARM64 (Graviton / AL2023). All images MUST be `linux/arm64`. CI uses Buildx + QEMU on x86 GitHub runners. Application Dockerfiles live in the **app repo** (read-only from the platform repo except `build-push.yml`).

### Dockerfile Details

| Parameter | Value |
|-----------|-------|
| Dockerfile Location | App repo `docker/Dockerfile` (shared by services) |
| Base Image | `eclipse-temurin:17` |
| Build Strategy | Multi-stage / layertools |
| Default Profile | `SPRING_PROFILES_ACTIVE=docker` |
| Target Platform | `linux/arm64` |
| Local Image Prefix | `springcommunity/` (Maven); CI retags to ECR `petclinic-{env}/{service}` |

### Artifact-to-Image Mapping

| Maven Module | ECR Repository |
|--------------|----------------|
| `spring-petclinic-config-server` | `petclinic-{env}/config-server` |
| `spring-petclinic-discovery-server` | `petclinic-{env}/discovery-server` |
| `spring-petclinic-api-gateway` | `petclinic-{env}/api-gateway` |
| `spring-petclinic-customers-service` | `petclinic-{env}/customers-service` |
| `spring-petclinic-visits-service` | `petclinic-{env}/visits-service` |
| `spring-petclinic-vets-service` | `petclinic-{env}/vets-service` |
| `spring-petclinic-genai-service` | `petclinic-{env}/genai-service` |
| `spring-petclinic-admin-server` | `petclinic-{env}/admin-server` |

---

## Terraform Modules

Root modules: `terraform/environments/{dev,prod}/`. Values: gitignored `terraform.tfvars`.

### Module inventory

| Module | Path | Notes |
|--------|------|-------|
| `vpc` | `terraform/modules/vpc/` | Public/private subnets, NAT, S3 GW endpoint, SGs |
| `eks` | `terraform/modules/eks/` | Cluster, node group, OIDC, add-ons, EBS CSI IRSA, gp3 SC |
| `ecr` | `terraform/modules/ecr/` | 8 repos, lifecycle, mutability |
| `rds` | `terraform/modules/rds/` | MySQL + Secrets Manager credentials |
| `secrets` | `terraform/modules/secrets/` | OpenAI secret + ESO Helm + ESO IRSA |
| `dns` | `terraform/modules/dns/` | Zone lookup, ACM, LB controller, ExternalDNS, optional ops ALB |
| `observability` | `terraform/modules/observability/` | kube-prom-stack, Loki, Fluent Bit, Zipkin |
| `karpenter` | `terraform/modules/karpenter/` | IRSA, SQS, EventBridge, instance profile, Helm 1.14.0 |
| `github-oidc` | `terraform/modules/github-oidc/` | **Dev environment only** |

### Install gates (both envs currently `true` once cluster exists)

| Flag | Component |
|------|-----------|
| `install_ebs_csi` | EBS CSI + metrics-server related add-ons |
| `install_eso` | External Secrets Operator |
| `install_lb_controller` | AWS Load Balancer Controller |
| `install_external_dns` | ExternalDNS |
| `install_observability` | Prometheus/Grafana/Loki/Fluent Bit/Zipkin |
| `install_karpenter` | Karpenter controller charts |

### Module: `vpc`

| Input | Description |
|-------|-------------|
| `project`, `environment`, `vpc_cidr` | Identity + CIDR |
| `public_subnet_cidrs`, `private_subnet_cidrs`, `availability_zones` | Subnet layout |
| `single_nat_gateway` | `true` → one NAT; `false` → one NAT per public subnet |
| `tags` | Extra tags |

| Output | Description |
|--------|-------------|
| `vpc_id`, `public_subnet_ids`, `private_subnet_ids` | Network IDs |
| `eks_cluster_sg_id`, `eks_node_sg_id`, `rds_sg_id`, `alb_sg_id` | Security groups |

### Module: `eks`

| Input | Description |
|-------|-------------|
| `cluster_version` | Kubernetes version (`1.34`) |
| `subnet_ids` | Private subnet IDs |
| `public_access_cidrs` | API allowlist |
| `node_instance_types`, `node_ami_type` | `t4g.medium`, `AL2023_ARM_64_STANDARD` |
| `node_min_size`, `node_max_size`, `node_desired_size`, `node_disk_size` | Node group sizing |
| `install_ebs_csi` | Gate add-ons / CSI IRSA |

| Output | Description |
|--------|-------------|
| `cluster_name`, `cluster_endpoint`, `cluster_ca_certificate` | Cluster identity |
| `oidc_provider_arn`, `oidc_provider_url` | IRSA |
| `node_group_name`, `node_role_arn` | Managed nodes |

### Module: `ecr`

Creates per-environment repositories for `service_names` with scan-on-push, AES256 encryption, lifecycle policy, and `image_tag_mutability` (`MUTABLE` / `IMMUTABLE`).

### Module: `rds`

| Notable inputs | Dev default usage | Prod default usage |
|----------------|-------------------|--------------------|
| `instance_class` | `db.t4g.micro` | `db.t4g.small` |
| `engine_version` | `8.0.46` | `8.0.46` |
| `subnet_ids` | Private subnets | Private subnets |
| `multi_az` | `false` | `false` |
| `skip_final_snapshot` / `deletion_protection` | `true` / `false` | `true` / `false` |

Outputs: endpoint, port, instance id, credentials secret ARN.

### Module: `dns`

Looks up hosted zone; optionally creates wildcard ACM (`*.{domain}`); installs LB controller + ExternalDNS; prod ops ALB path when `shared_alb = false`.

### Module: `secrets`

OpenAI Secrets Manager secret + ESO Helm (`2.10.0`) + ESO IRSA. RDS credentials remain in the RDS module.

### Module: `observability`

kube-prometheus-stack, Loki, Fluent Bit, Zipkin; Slack webhook sensitive input; Grafana password output sensitive.

### Module: `karpenter`

Controller IRSA, interruption SQS + EventBridge, node instance profile on the existing node role, Helm charts **1.14.0** in namespace `karpenter`.

### Module: `github-oidc` (dev only)

Account-scoped role `petclinic-github-actions-role` for the app repo. Not created from the prod root module.

---

## Helm Charts

### Architecture Decision

A **single generic chart** (`helm/petclinic-service/`) is shared by all 8 services. Per-service and per-environment configuration lives in `helm-values/`. See [ADR-0007](#adr-index). Zipkin uses a separate in-repo chart (`helm/zipkin/`) installed by Terraform, not Argo CD.

### Chart Structure

```
helm/
├── petclinic-service/
│   ├── Chart.yaml              # name: petclinic-service, version: 0.1.0, appVersion: 4.0.1
│   ├── values.yaml             # Defaults (common to all services)
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── configmap.yaml
│       ├── serviceaccount.yaml
│       ├── hpa.yaml
│       ├── pdb.yaml
│       ├── ingress.yaml        # enabled for api-gateway only
│       └── _helpers.tpl
└── zipkin/                     # Terraform helm_release only
```

### values.yaml Defaults (high level)

| Key | Default |
|-----|---------|
| `replicaCount` | `1` |
| `image.tag` | `TAG` |
| `resources` | `100m`/`128Mi` request, `500m`/`512Mi` limit |
| `autoscaling.enabled` | `false` |
| `podDisruptionBudget.enabled` | `false` |
| `autoscaling.targetCPUUtilizationPercentage` | `70` |

Image reference pattern: `{{ .Values.image.registry }}/{{ .Values.image.name }}:{{ .Values.image.tag }}`.

### Helm template validation

```bash
helm template my-release helm/petclinic-service/ \
  -f helm-values/{service}.yaml \
  -f helm-values/{env}.yaml

# Or use the script
bash ./scripts/helm/validate-helm.sh
```

No live `helm upgrade --install` for app services — Argo CD owns deployment.

---

## GitOps with ArgoCD

### Architecture Decision

Argo CD reconciles from Git. GitHub Actions is CI-only. See [ADR-0008](#adr-index). **Current sync policy:** ApplicationSets use **automated prune + selfHeal for both dev and prod**.

### Argo CD Installation

| Parameter | Value |
|-----------|-------|
| Namespace | `argocd` |
| Installation | `kubectl apply -k k8s/argocd/install/` (pinned manifests) |
| Version | **v3.5.2** |
| Public host | `argocd-dev.simsoliver.com` / `argocd.simsoliver.com` |
| Admin password | Initial secret `argocd-initial-admin-secret` (operator-managed) |

### ApplicationSets

One ApplicationSet per environment:

```
k8s/argocd/applications/
├── dev/applicationset.yaml    # petclinic-dev
└── prod/applicationset.yaml   # petclinic-prod
```

Each generates 8 Applications (`{service}-{env}`) from a list generator.

### Multi-source Helm

| Field | Value |
|-------|-------|
| Chart path | `helm/petclinic-service` |
| Repo | `https://github.com/oliversims/petclinic-platform.git` |
| Revision | `main` |
| Value files | `$values/helm-values/{service}.yaml` then `$values/helm-values/{env}.yaml` |
| Destination | In-cluster `https://kubernetes.default.svc` → `petclinic-{env}` |
| Project | `petclinic-dev` / `petclinic-prod` AppProjects |

### Sync Policies (current)

| Environment | Auto-Sync | Prune | Self-Heal |
|-------------|-----------|-------|-----------|
| Dev | Yes | Yes | Yes |
| Prod | Yes | Yes | Yes |

### GitOps Flow

```
Developer pushes app code → GitHub Actions builds + pushes ARM64 images to ECR
  → repository_dispatch → platform update-image-tags.yml
    → commits image.tag in helm-values/{service}.yaml
      → Argo CD ApplicationSet detects Git change
        → Dev and prod auto-sync (prune + selfHeal)
```

---

## Karpenter (Node Autoscaling)

### Architecture Decision

Karpenter provisions nodes via the EC2 Fleet API (faster than Cluster Autoscaler). See [ADR-0009](#adr-index). **Implemented** in this repo: Terraform module + Helm chart **1.14.0** + `k8s/karpenter/{env}/` NodePool and EC2NodeClass applied by the operator scripts.

### Prerequisites (Terraform)

| Resource | Purpose |
|----------|---------|
| Karpenter Controller IRSA Role | EC2 / IAM / SQS / pricing permissions |
| SQS Queue | Spot interruption / rebalance / state change notices |
| EventBridge Rules | Route events to SQS |
| Instance Profile | Attached to Karpenter-launched nodes (on existing node role) |

### Karpenter Installation

| Parameter | Value |
|-----------|-------|
| Namespace | `karpenter` |
| Charts | `karpenter` + CRDs, version `1.14.0` |
| Gate | `install_karpenter = true` |
| Capacity | On-demand only (no Spot in current NodePools) |

### NodePool (summary)

| Setting | Value |
|---------|-------|
| Arch / OS | `arm64` / `linux` |
| Capacity type | `on-demand` |
| Instance types | `t4g.small`, `t4g.medium` |
| Limits | CPU `8`, memory `16Gi` |
| Disruption | `WhenEmptyOrUnderutilized`, `consolidateAfter: 5m` |

### EC2NodeClass (summary)

| Setting | Value |
|---------|-------|
| AMI | AL2023 alias |
| Subnets | Tagged `kubernetes.io/cluster/petclinic-{env}=shared` |
| Security groups | Node SG name tags |
| Instance profile | `petclinic-{env}-karpenter-node-profile` |
| Root volume | 20Gi gp3 |

Managed node group remains the floor; Karpenter adds capacity for pending pods (including hard topology spread in prod).

---

## ADR Index

Architecture Decision Records are stored in `docs/adr/`.

| ADR | Title | Status | Summary |
|-----|-------|--------|---------|
| ADR-0001 | Public/private subnets + NAT | Accepted | Public edge (ALB/NAT); private EKS + RDS; 1 NAT in dev, one per AZ in prod; S3 Gateway endpoint. Supersedes earlier all-public design. |
| ADR-0002 | EKS over ECS | Accepted | EKS for industry-standard Kubernetes skills and ecosystem. |
| ADR-0003 | Shared RDS instance for all services | Accepted | Single `petclinic` database shared by customers/visits/vets (cross-service FKs). |
| ADR-0004 | Plain Kubernetes YAML over Helm | Superseded by ADR-0007 | Original Kustomize/raw YAML preference; kept for history. |
| ADR-0005 | GitHub Actions with OIDC federation | Accepted | No long-lived AWS keys; role `petclinic-github-actions-role`; CI-only to ECR. |
| ADR-0006 | Single-AZ RDS for both environments | Accepted | Cost control; Multi-AZ not enabled. |
| ADR-0007 | Helm over plain Kubernetes YAML | Accepted | Generic `petclinic-service` chart + `helm-values/`; enables Argo CD. |
| ADR-0008 | ArgoCD for continuous delivery | Accepted | GitOps CD; ApplicationSets; CI never talks to the cluster. (Spec: both envs currently auto-sync.) |
| ADR-0009 | Karpenter over Cluster Autoscaler | Accepted | Direct EC2 Fleet provisioning; charts 1.14.0; NodePool YAML in-repo. |
| ADR-0010 | ECR Private for container images | Accepted | Private repos, lifecycle, scan-on-push, mutability per env. |
| ADR-0011 | AWS Secrets Manager for secret storage | Accepted | SM + ESO; paths `petclinic/{env}/rds-credentials` and `openai-api-key`. |
| ADR-0012 | ExternalDNS for ALB hostnames | Accepted | Terraform owns zone lookup + ACM; ExternalDNS writes aliases after Ingress exists; `policy: sync` + `txtOwnerId` so destroy cleans env records. |
| ADR-0013 | Loki over CloudWatch Logs | Accepted | Fluent Bit → Loki in-cluster; no CloudWatch app log groups; no Tempo. |
