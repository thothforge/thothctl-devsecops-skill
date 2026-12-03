# Project Type Routing

## Detection Logic

Check files in the project root to determine type:

| File Present | Project Type | Detection Priority |
|-------------|--------------|-------------------|
| `terragrunt.hcl` or `root.hcl` | `terraform-terragrunt` | 1 (highest) |
| `cdk.json` | `cdkv2` | 2 |
| `template.yaml` + `AWSTemplateFormatVersion` | `cloudformation` | 3 |
| `main.tf` | `terraform` | 4 (default) |
| `Chart.yaml`, `kustomization.yaml`, Kubernetes manifests | `helm`, `kustomize`, `kubernetes`, `crossplane`, `kro`, `gitops` (0.35.0) | Detected from file contents, so no priority applies. Scanning only |

---

## Command Variations by Project Type

### Plan Generation

| Type | Command |
|------|---------|
| terraform-terragrunt | `terragrunt run --all plan --out-dir tfplan --json-out-dir tfplan` |
| terraform | `terraform plan -out=tfplan.binary && terraform show -json tfplan.binary > tfplan.json` |
| cdkv2 | `cdk synth --output cdk.out` (no plan needed — scan synth output) |
| cloudformation | N/A (scan templates directly) |

### Scan Tools

| Type | Default Tools | Policy Path |
|------|--------------|-------------|
| kubernetes, helm, kustomize, crossplane, kro, gitops | checkov, kubeconform, kube-linter, kyverno, opa | `shared/policy/kubernetes/` (Kyverno in `kyverno/`) |
| terraform-terragrunt | checkov, trivy, opa | `shared/policy/hcl/` |
| terraform | checkov, trivy, opa | `shared/policy/hcl/` |
| cdkv2 | checkov, trivy | `shared/policy/cloudformation/` |
| cloudformation | checkov, trivy | `shared/policy/cloudformation/` |

### Inventory Flags

| Type | Extra Flags |
|------|-------------|
| terraform-terragrunt | `--framework-type terragrunt` |
| terraform | (default) |
| cdkv2 | `--framework-type cdkv2` (dependency tracking) |
| cloudformation | Not supported |

### Drift Detection

| Type | Supported | Notes |
|------|-----------|-------|
| terraform-terragrunt | ✅ | Plans each stack and compares with live state |
| terraform | ✅ | Plans and compares with live state |
| cdkv2 | ✅ | Compares synthesized stacks with deployed stacks (AWS credentials required) |
| cloudformation | ✅ | Compares templates with deployed stacks (AWS credentials required) |
| kubernetes, helm, kustomize | ❌ | Not supported yet |

### Cost Analysis

| Type | Supported | Input |
|------|-----------|-------|
| terraform-terragrunt | ✅ | `tfplan/` directory (recursive) |
| terraform | ✅ | `tfplan.json` file |
| cdkv2 | ✅ | `cdk.out/*.template.json` |
| cloudformation | ✅ | Template YAML/JSON file |
| kubernetes, helm, kustomize | ❌ | Not supported yet |

---

## Policy Directory Structure

When using `--policy-dir` with a Git URL (org-iac-policies repo):

```
org-iac-policies/
├── shared/policy/
│   ├── hcl/              ← Terraform/OpenTofu/Terragrunt
│   │   ├── tagging.rego
│   │   ├── naming.rego
│   │   ├── regions.rego
│   │   └── config.yaml   ← required tags, allowed regions, naming pattern
│   └── cloudformation/   ← CloudFormation/SAM/CDK
│       ├── tagging.rego
│       ├── naming.rego
│       └── regions.rego
├── layers/
│   ├── security/policy/{hcl,cloudformation}/
│   └── networking/policy/{hcl,cloudformation}/
└── workloads/
    ├── containers/policy/{hcl,cloudformation}/
    └── databases/policy/{hcl,cloudformation}/
```

### Policy Selection Logic

```
IF project_type IN (terraform, terraform-terragrunt):
    policy_path = "<org-repo>/shared/policy/hcl"
ELSE IF project_type IN (cdkv2, cloudformation):
    policy_path = "<org-repo>/shared/policy/cloudformation"
```

For CDK and CloudFormation projects ThothCTL selects the `cloudformation/` subdirectory automatically
when `THOTH_ORG_POLICY` is set. For Terraform, pass the `hcl/` subdirectory explicitly:
`thothctl_scan_iac(policy_dir="<org-repo>/shared/policy/hcl")` or
`thothctl_workflow_devsecops(phase="secure", policy_dir=...)`.

Do not point `--policy-dir` at the parent `shared/policy` directory. It contains both formats and
loads both sets of rules.
