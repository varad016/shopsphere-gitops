# ShopSphere GitOps

Authoritative GitOps repository for deploying ShopSphere, platform add-ons, and monitoring onto AWS EKS (`ap-south-1`) via ArgoCD.

## Helm Chart Ownership

`helm/shopsphere/` in **this repository** (`shopsphere-gitops`) is the **authoritative production application Helm chart**.

The chart copy in the application repository (`shopsphere/helm/shopsphere/`) is retained only for reference and is **intentionally not mirrored** with production monitoring configuration (`ServiceMonitor`, named `http` Service ports, and `monitoring:` values). Make all production chart changes here.

## Repository Layout

- `argocd/application.yaml` — ArgoCD `Application` pointing at `helm/shopsphere` with `values-production.yaml`
- `helm/shopsphere/` — Authoritative production Helm chart (`values.yaml` + `values-production.yaml`)
- `addons/external-secrets/` — External Secrets Operator (`2.15.0`)
- `addons/aws-load-balancer-controller/` — AWS Load Balancer Controller (`3.8.0`)
- `addons/monitoring/` — `kube-prometheus-stack` (`97.3.1`)
- `addons/argocd/` — ArgoCD (`10.20.14`) with Lua health checks for `SecretStore` and `ExternalSecret`

## Deployment Requirements

1. **Bootstrap & Terraform outputs**
   - Keep the Terraform bootstrap S3 state bucket preserved (do not destroy it during routine environment teardowns).
   - Supply all deployment-time placeholders in `helm/shopsphere/values-production.yaml` from real Terraform outputs before syncing:
     - `global.imageRegistry` (`<ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com`)
     - `global.imageTag` (set by Jenkins CI on push)
     - `order.config.SQS_QUEUE_URL` (`sqs_queue_url` output)
     - `notificationWorker.config.SQS_QUEUE_URL` (`sqs_queue_url` output)
2. **AWS Secrets Manager**
   - Before running `terraform apply`, check AWS Secrets Manager for any `shopsphere/*` secrets scheduled for pending deletion (7-day recovery window); restore or handle them before recreating.
   - Populate all required JSON secret values out-of-band (never in Git or Terraform state), using `?ssl=require` for `DATABASE_URL` (`asyncpg`) and `rediss://` for `REDIS_URL`.
3. **Database setup & verification**
   - Create dedicated non-master PostgreSQL application database user(s) and schemas (`catalog`, `orders`, `inventory`, `notifications`) rather than using the RDS master account in workloads.
   - Verify PostgreSQL `max_connections` at runtime (`SHOW max_connections;`) against configured pool limits (steady-state max across 2 replicas each: `(5+3)*2*3 + (3+2)*2 = 58` connections, excluding deployment surges and migration/seed Jobs).
4. **AWS Load Balancer Controller**
   - Dynamically pass the Terraform `vpc_id` output when installing the controller Helm chart (`--set vpcId=$(terraform -chdir=terraform output -raw vpc_id)`), because EKS worker nodes enforce IMDSv2 with `http_put_response_hop_limit = 1` and cannot auto-discover `vpcId` from EC2 IMDS.
5. **Monitoring (`kube-prometheus-stack`)**
   - Install `kube-prometheus-stack` with Helm release name **`monitoring`** so Prometheus matches the `ServiceMonitor` label `release: "monitoring"` (`serviceMonitorSelectorNilUsesHelmValues: true`).
   - Review actual EKS node memory consumption before enabling the full monitoring stack on the `2 × c7i-flex.large` node group.
   - Set `monitoring.enabled: true` in `helm/shopsphere/values-production.yaml` **only after** the `monitoring.coreos.com/v1` `ServiceMonitor` CRD is installed by `kube-prometheus-stack`.

## Teardown Requirements

1. Ensure **cascading ArgoCD Application deletion** (or explicitly delete `Ingress/shopsphere-ingress`) and **verify in AWS EC2 that the ALB, target groups, and ENIs are fully cleaned up** *before* uninstalling AWS Load Balancer Controller or running `terraform destroy`.
2. Empty ECR repositories (`force_delete = false`) before destroying Terraform infrastructure.
3. Supply a **unique `rds_final_snapshot_identifier`** on each teardown cycle so RDS teardown does not collide with a prior snapshot.
4. Preserve the Terraform bootstrap S3 state bucket (`terraform/bootstrap/`) across normal environment teardowns.
