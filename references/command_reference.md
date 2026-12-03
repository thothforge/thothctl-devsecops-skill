# ThothCTL Command Reference for AI Agents

## Quick Reference

| Action | MCP Tool | Key Parameters |
|--------|----------|----------------|
| Check environment | `thothctl_check_environment` | — |
| Check project structure | `thothctl_check_project` | — |
| Check IaC (plan/blast/cost/drift) | `thothctl_check_iac` | check_type, recursive, plan_file, tftool |
| Security scan | `thothctl_scan_iac` | tools, enforcement, policy_dir |
| SDLC phase or full pipeline | `thothctl_workflow_devsecops` | phase, enforcement, policy_dir, tools |
| Custom YAML workflow | `thothctl_workflow_run` | file, dry_run |
| AI review | `thothctl_ai_review` | mode, provider, severity, agents |
| Inventory | `thothctl_inventory_iac` | check_versions, project_name |
| Generate docs | `thothctl_document_iac` | — |
| Cost analysis | `thothctl_cost_analysis` | recursive |
| Drift detection | `thothctl_drift_detection` | tftool, recursive |
| Generate IaC from intent | `thothctl_generate_iac` | intent, project_type |

---

## Detailed Tool Parameters

### thothctl_scan_iac

Runs security scanning tools against IaC code.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `tools` | list[string] | ["checkov"], or the Kubernetes set for Kubernetes projects | Tools: checkov, trivy, kics, opa, terraform-compliance, kubeconform, kube-linter, kyverno |
| `enforcement` | string | "soft" | "soft" (report) or "hard" (exit 1 on violations or when a tool did not run) |
| `policy_dir` | string | — | OPA policy directory or Git URL, for example `<org-repo>/shared/policy/hcl`. For Kubernetes use the directory that contains `kubernetes/` |
| `project_type` | string | auto | auto, terraform, cloudformation, cdk, kubernetes, helm, kustomize, crossplane, kro, gitops |
| `values` | list[string] | — | Helm values files, inside the project |

Checkov and terraform-compliance need `pip install "thothctl[scan]"`. If they are missing the
result is `Scan incomplete`, which is a failure, not a pass.

**Example call:**
```json
{
  "tools": ["checkov", "trivy", "opa"],
  "enforcement": "soft",
  "policy_dir": "org-iac-policies/shared/policy/hcl"
}
```

---

### thothctl_check_iac

Analyzes plans and templates. Needs 0.34.0 or newer for the parameters.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `check_type` | string | "tfplan" | tfplan, deps, blast-radius, cost-analysis, drift, stack-optimizer, rules |
| `recursive` | boolean | false | Search subdirectories for plan files |
| `plan_file` | string | — | Plan JSON path, for `blast-radius` |
| `tftool` | string | — | terraform or tofu |

Other values for `check_type` or `tftool` are rejected.

**Example call:**
```json
{ "check_type": "blast-radius", "plan_file": "tfplan.json" }
```

---

### thothctl_check_project

Checks project structure against the organization rules (`thothctl check project iac`).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enforcement` | string | — | "soft" or "hard" |

---

### thothctl_workflow_devsecops

Runs one SDLC phase or the whole pipeline.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `phase` | string | "all" | plan, develop, build, test, secure, deploy, monitor, pre-deploy, all |
| `enforcement` | string | — | "soft" or "hard" |
| `policy_dir` | string | — | OPA policy directory or Git URL (secure phase) |
| `tools` | list[string] | — | Override scan tools (secure phase) |

---

### thothctl_inventory_iac

Creates infrastructure inventory with version analysis.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `check_versions` | boolean | false | Check for latest module versions |
| `project_name` | string | auto | Project name for report |

**Example call:**
```json
{
  "check_versions": true
}
```

---

### thothctl_cost_analysis

Estimates AWS costs from Terraform plans.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `recursive` | boolean | false | Search recursively for plan files |

**Example call:**
```json
{
  "recursive": true
}
```

---

### thothctl_drift_detection

Detects infrastructure drift between IaC and live resources.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `tftool` | string | — | terraform or tofu |
| `recursive` | boolean | false | Search recursively |
| `filter_tags` | string | — | Filter by tags (e.g., "env=prod") |
| `ai_provider` | string | — | openai, bedrock, azure or ollama, for drift analysis |
| `ai_model` | string | — | Model override |

**Example call:**
```json
{
  "tftool": "tofu",
  "recursive": true
}
```

---

### thothctl_generate_iac

Generates IaC code from natural language intent.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `intent` | string | required | Natural language description |
| `project_type` | string | "auto" | terraform, terraform-terragrunt, cloudformation, cdkv2 |
| `composition` | string | "single" | single, full (multi-stack project), incremental |
| `mode` | string | "project" | blueprint (placeholders) or project (resolved values) |
| `space` | string | — | Space to load deployment parameters from |
| `self_correct` | boolean | true | Auto-fix validation violations |
| `max_iterations` | integer | 5 | Self-correction attempts (1-10) |
| `plan_validation` | string | "disabled" | disabled, per-stack, full-project, terraform |

MCP calls are always **dry-run**. There is no `apply` parameter. To write files the user runs
`thothctl generate iac ... --apply` themselves.

**Example call:**
```json
{
  "intent": "Create a VPC with public and private subnets in us-east-1",
  "project_type": "terraform-terragrunt"
}
```

---

## CLI Equivalents

When explaining commands to the user, use these CLI forms:

| MCP Tool Call | Equivalent CLI |
|---------------|----------------|
| `thothctl_check_environment` | `thothctl check environment` |
| `thothctl_check_project` | `thothctl check project iac` |
| `thothctl_scan_iac(tools=["checkov","trivy","opa"])` | `thothctl scan iac -t checkov -t trivy -t opa` |
| `thothctl_scan_iac(enforcement="hard")` | `thothctl scan iac --enforcement hard` |
| `thothctl_check_iac(check_type="blast-radius", plan_file="tfplan.json")` | `thothctl check iac -type blast-radius --plan-file tfplan.json` |
| `thothctl_workflow_devsecops(phase="secure", policy_dir=...)` | `thothctl workflow devsecops --phase secure --policy-dir ...` |
| `thothctl_inventory_iac(check_versions=true)` | `thothctl inventory iac --check-versions` |
| `thothctl_cost_analysis(recursive=true)` | `thothctl check iac -type cost-analysis --recursive` |
| `thothctl_drift_detection(recursive=true)` | `thothctl check iac -type drift --recursive` |
| `thothctl_document_iac` | `thothctl document iac` |

Global option: `thothctl -d <project-dir> <command>` sets the project directory. MCP tools use the
directory the server was started in.

## HTTP server tool names

`thothctl mcp server` (HTTP) names some tools differently from the stdio server used above:
`thothctl_scan`, `thothctl_check`, `thothctl_inventory`, `thothctl_document`, `thothctl_generate`,
`thothctl_project`, `thothctl_project_bootstrap`, `thothctl_project_upgrade`,
`thothctl_get_projects_in_space`. List the tools before calling when the transport is unknown.

## Workflow CLI (for user reference)

```bash
# The user can also run phases directly:
thothctl workflow devsecops --phase plan
thothctl workflow devsecops --phase develop
thothctl workflow devsecops --phase build
thothctl workflow devsecops --phase test
thothctl workflow devsecops --phase secure
thothctl workflow devsecops --phase deploy --enforcement hard
thothctl workflow devsecops --phase monitor
thothctl workflow devsecops --phase pre-deploy --enforcement hard
thothctl workflow devsecops --phase all
```

---

## Writing READMEs that survive `thothctl_document_iac`

`thothctl_document_iac` runs `terraform-docs`, which manages a generated block
delimited by HTML comment markers:

```
<!-- BEGIN_TF_DOCS -->
... terraform-docs generated tables (requirements, providers, inputs, outputs, graph) ...
<!-- END_TF_DOCS -->
```

terraform-docs is configured in **inject** mode: it only replaces the content
**between** these two markers and leaves everything else in the file untouched.

To avoid losing AI-authored content, follow these rules whenever you create or
edit a `README.md` in a Terraform/Terragrunt directory:

1. **Always include the markers** where the generated reference tables should
   appear (typically at the bottom, under a `## Reference` heading). Place an
   empty line between the two markers:

   ```markdown
   # <Module/Project Title>

   <AI-authored overview, architecture, usage examples, design decisions>

   ## Reference

   <!-- BEGIN_TF_DOCS -->

   <!-- END_TF_DOCS -->
   ```

2. **Never put hand-written prose between the markers.** Anything there is
   overwritten on the next `thothctl_document_iac` run. Keep prose above
   `<!-- BEGIN_TF_DOCS -->` or below `<!-- END_TF_DOCS -->`.

3. **Order of operations:** write the README first (with markers), then run
   `thothctl_document_iac`. If the README has no markers, terraform-docs appends
   the generated block to the end of the file instead of injecting in place.

4. Re-running `thothctl_document_iac` is safe and idempotent: it updates only
   the block between the markers, so AI prose persists across regenerations.
