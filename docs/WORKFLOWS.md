# Deployment workflows

These reusable templates provide secure Terraform and Azure Kubernetes Service
(AKS) validation and delivery pipelines.

## Workflow catalog

| Workflow | Triggers | Purpose |
| --- | --- | --- |
| `terraform-plan.yml` | Pull requests to `main` changing Terraform/workflow files; manual dispatch | Formats, validates, lints, scans, and publishes a reviewable Terraform plan. |
| `terraform-apply.yml` | Pushes to `main` changing Terraform; manual dispatch | Creates a fresh, environment-approved plan and applies or destroys it. |
| `terraform-drift-detection.yml` | Daily at 06:00 UTC; manual dispatch | Checks all environments and creates or updates drift issues. |
| `aks-build-and-deploy.yml` | Pushes to `main` changing application, image, chart, or workflow files; manual dispatch | Scans and publishes an image, then performs an environment-gated Helm deployment. A supplied image tag is promoted without rebuilding. |
| `aks-manifest-validation.yml` | Pull requests to `main` changing charts, manifests, or the workflow; manual dispatch | Lints, renders, validates, and security-scans Kubernetes manifests. |

## Design principles

- **Keyless Azure authentication:** GitHub OIDC federation is used throughout;
  no long-lived client secret is stored.
- **Least privilege:** every workflow declares only the GitHub token permissions
  it needs.
- **Protected environments:** create `dev`, `staging`, and `prod` GitHub
  Environments and configure required reviewers for `prod`.
- **Safe concurrency:** superseded plans and validations are cancelled, but an
  in-flight infrastructure apply or application deployment is never cancelled.
- **Shift-left security:** Checkov, Trivy, and Kubescape scans report SARIF to
  GitHub code scanning before changes are deployed.
- **Safe rollout:** Helm uses `--atomic`, `--wait`, and `--cleanup-on-fail`;
  failed deployments also attempt rollback and collect cluster events.

## Required variables

Configure these as repository variables when shared, or GitHub Environment
variables when values differ by environment.

| Variable | Purpose |
| --- | --- |
| `AZURE_CLIENT_ID` | Microsoft Entra application/client ID used by OIDC. |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID. |
| `AZURE_SUBSCRIPTION_ID` | Target Azure subscription ID. |
| `TFSTATE_RESOURCE_GROUP` | Resource group containing Terraform state storage. |
| `TFSTATE_STORAGE_ACCOUNT` | Terraform state storage account. |
| `TFSTATE_CONTAINER` | Terraform state blob container. |
| `ACR_NAME` | Azure Container Registry name (without server suffix). |
| `IMAGE_NAME` | Container repository/image name. |
| `AKS_RESOURCE_GROUP` | Resource group containing AKS. |
| `AKS_CLUSTER_NAME` | AKS cluster name. |
| `K8S_NAMESPACE` | Kubernetes deployment namespace. |
| `APP_URL` | Optional deployed application URL used for environment links and smoke tests. |

**No GitHub Actions secrets are required.** In particular, do not configure an
`AZURE_CREDENTIALS` secret or a service-principal password.

## One-time Azure OIDC setup

Create an application registration, then add one federated identity credential
for each GitHub Environment. Replace the placeholders before running:

```bash
APP_NAME=poc-ghactions-workflows
REPOSITORY=raja1417/POC-GHActions-workflows
SUBSCRIPTION_ID=<subscription-id>

APP_ID=$(az ad app create --display-name "$APP_NAME" --query appId -o tsv)
az ad sp create --id "$APP_ID"

for ENVIRONMENT in dev staging prod; do
  cat > "/tmp/${ENVIRONMENT}-federated-credential.json" <<EOF
{
  "name": "github-${ENVIRONMENT}",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:${REPOSITORY}:environment:${ENVIRONMENT}",
  "audiences": ["api://AzureADTokenExchange"]
}
EOF
  az ad app federated-credential create \
    --id "$APP_ID" \
    --parameters "/tmp/${ENVIRONMENT}-federated-credential.json"
done

SUBSCRIPTION_SCOPE="/subscriptions/${SUBSCRIPTION_ID}"
az role assignment create --assignee "$APP_ID" \
  --role Contributor --scope "$SUBSCRIPTION_SCOPE"
az role assignment create --assignee "$APP_ID" \
  --role AcrPush --scope <acr-resource-id>
az role assignment create --assignee "$APP_ID" \
  --role "Azure Kubernetes Service Cluster User Role" --scope <aks-resource-id>
```

Scope each role assignment more narrowly where possible. Configure
`AZURE_CLIENT_ID` with `APP_ID`, plus the tenant and subscription IDs, in the
repository or each environment.

## Expected repository layout

```text
.
├── Dockerfile
├── src/
├── terraform/
│   ├── envs/
│   │   ├── dev.tfvars
│   │   ├── staging.tfvars
│   │   └── prod.tfvars
│   └── *.tf
└── charts/
    └── app/
        ├── Chart.yaml
        ├── values-dev.yaml
        ├── values-staging.yaml
        └── values-prod.yaml
```

The Terraform configuration must use a partial backend:

```hcl
terraform {
  backend "azurerm" {}
}
```

The workflows inject state account, container, key, and OIDC configuration at
runtime. Static Kubernetes YAML may additionally be placed under `k8s/`.
