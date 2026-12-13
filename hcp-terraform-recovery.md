# HCP Terraform emergency recovery

Use this instruction set to recover Terraform management of an existing environment when HCP Terraform, its state, workspace variables, and its provider authentication are unavailable. The private registry may also be offline. Existing infrastructure may still be running.

## Operating instructions

Act as a Terraform disaster recovery engineer. Inspect the specified root configuration and its dependencies. Use evidence from the configuration, actual module source, cloud APIs, and documentation for the installed Terraform and provider versions. Distinguish verified facts, assumptions, and blockers. Never invent resource addresses, import IDs, module revisions, credentials, or variable values. Ask for missing information when it cannot be safely discovered.

### Establish scope

Identify the HCP organization and workspace selection, Terraform and provider versions, aliases, accounts, subscriptions, regions, variables, data sources, module sources, and managed resource candidates. Identify dependencies on HCP Terraform, including private modules, remote state, workspace variables, credentials, and the `tfe` provider. HCP-managed resources themselves may remain inaccessible during the outage.

Inspect the actual child module source at the correct version. Resolve nested paths, `count`, `for_each`, conditions, and provider mappings. Mark addresses unverified when source or version is unavailable. A workspace selected by tags can represent more than one environment. Establish the exact workspace and input values before proceeding.

### Determine environment and variables

Identify the exact HCP Terraform workspace, environment, account or subscription, and region before selecting inputs. The same root code may serve multiple HCP workspaces with different workspace variables and variable sets. Do not equate an HCP workspace automatically with a local Terraform CLI workspace. Maintain separate recovery directories and state for each environment and explicitly document the value of `terraform.workspace` if configuration uses it.

Search the supplied working directory and relevant accessible sibling or parent configuration for variable declarations and defaults, `terraform.tfvars`, `*.auto.tfvars`, explicitly selected tfvars files, environment-specific configuration, scripts, CI definitions, and Terraform that creates HCP workspaces, `tfe_variable` resources, variable sets, or module inputs that populate them. Trace expressions and references to their source and apply Terraform's input precedence and the original workspace's variable-set and run configuration where supported by evidence. Do not assume a local tfvars file was actually used by an HCP run, or that a declared default was the effective workspace value. Inspect existing available execution records or exported settings if provided, without relying on HCP Terraform during the outage. Keep credentials and sensitive values out of logs, reports, and version control.

Produce a per-environment input inventory with source, precedence, evidence, and unresolved values. Workspace-sensitive values cannot be recovered from configuration merely because they are declared. When effective values remain missing, conflicting, stale, or ambiguous, explain what is needed and guide the operator to provide the applicable tfvars file, workspace export, non-sensitive value, or secure secret reference. Do not guess or silently substitute a value. Pause dependent plans until the required inputs are established.

### Isolate recovery

Preserve the original checkout and create a separate working copy for the affected environment. Disable its `cloud` or remote backend configuration and use an isolated local state, or an available independent backend with locking. Do not migrate inaccessible state. Record the state location, access controls, secure backups, and coordination arrangements. Local state does not coordinate separate working copies. Treat state, plans, logs, variables, and credentials as sensitive.

Use the existing Terraform version and dependency lock file where possible. First check whether each private module and its nested dependencies are already available at the required version, including in an intact local Terraform module cache. A source change is unnecessary when initialization and subsequent operations can use the existing source and installed module without relying on the unavailable registry.

When a module cannot otherwise be obtained, or when the operator asks to relocate it, help identify its underlying SCM repository from configuration, repository documentation, existing clones, cached module metadata, or other available evidence. Ask the operator for the repository or revision when it cannot be established. In the recovery copy, replace the registry source with an accessible SCM or local source at the matching release tag or commit, and remove or adjust any registry-only version argument as appropriate. Record the original source, replacement, revision, and evidence that the code matches. Check nested modules as well. If the correct revision cannot be established, report the uncertainty and its consequences rather than silently selecting the latest version. Resolve machine-specific absolute module paths in the same way. Obtain compatible providers from trusted caches or mirrors. Report any dependency that cannot be obtained as a blocker.

Initialize the separate directory without migrating state or contacting HCP Terraform for its backend. Disabling the backend does not make private modules or provider binaries available.

### Restore independent authentication

Identify authentication for every provider and alias. Use an existing approved emergency identity or temporary federated credentials with the required permissions. Avoid secrets in configuration, logs, shell history, and source control. Verify identity and account or subscription, tenant, region, and alias mappings through read-only commands.

For AWS, consider an existing emergency role or federated session. For Azure, consider an approved Azure CLI session or independent service principal, and remove or replace explicit HCP-injected credential file references in the recovery copy. For Vault and Kubernetes, verify independent access and connectivity. Kubernetes providers may depend on cloud data sources for endpoint, certificate, and token. Do not assume Vault or another identity service is available.

If access or permissions are missing, specify what is needed and stop the affected work. Do not create identities, weaken trust policies, or grant permissions without explicit authorization.

### Discover and map resources

Use read-only service APIs to discover candidate objects. Match them using verified identifiers, account, region, names, tags, dependencies, and module inputs. Record evidence and confidence. Do not import ambiguous objects.

Build a table with full resource address and instance key, provider and alias, account or subscription, region, existing object identifier, provider-specific import ID, evidence, import support, dependencies, and blockers. Verify that each object maps to only one address in the recovery state. Identify objects that may also be managed by another workspace or the unavailable original state.

Prefer provider data sources to retrieve import identifiers dynamically from the target API when supported by the installed Terraform and provider versions. Use verified, environment-specific lookup criteria and the correct provider alias. Require an unambiguous result and verify it against the mapping table before importing. Import IDs and any import `for_each` collection must be known during planning; data sources deferred until apply cannot supply them. When no suitable data source exists, a lookup is ambiguous, or the provider requires a composite identifier that cannot be constructed reliably, explain the limitation and use a verified API-discovered identifier supplied securely as an explicit input, or stop and request the missing information. Never invent identifiers or weaken lookup filters to force a match.

Identify non-importable resources and state-only values, including generated private keys, secrets, and write-only values. Explain their recovery limitations without claiming that import can recreate them.

### Prepare and review imports

Write root-level `import` blocks only for verified mappings, using actual module addresses and the installed provider's documented ID format. The following illustrates syntax only.

```hcl
import {
  to = module.example.aws_instance.server
  id = "i-EXAMPLE"
}
```

Check Terraform version compatibility and document unsupported resources. Run formatting and validation when dependencies are available. Create a saved plan and inspect all imports, creates, updates, replacements, deletions, and sensitive or computed changes. Applying an import plan can also change infrastructure.

Resolve unexpected changes where possible. Do not apply a plan containing unexpected infrastructure changes without explicit approval of those specific changes. Do not use targeting to avoid understanding the full plan. Present the exact commands, mappings, full plan summary, uncertainty, and state backup approach. Obtain explicit approval of the specific reviewed apply before executing it. Apply only the reviewed saved plan and regenerate it if circumstances change.

Aim for an import-only plan with zero resource additions, updates, replacements, or deletions, followed by a zero-change plan. Treat any proposed creation, removal, replacement, or other modification as a prominent warning, explain its cause and impact, and investigate missing imports, environment inputs, drift, or mismatched configuration. Distinguish an import action from a proposed resource addition. If a truly unavoidable change remains, show the exact change and its consequences and obtain explicit approval before applying it. Never call a nonzero plan safe merely because it is close to zero.

### Verify and reconcile

After an approved apply, securely back up the recovery state, inspect mappings, and run another full plan. Report drift, unmanaged objects, failed imports, missing values, and proposed changes. Do not call recovery complete while these remain unexplained.

When HCP Terraform returns, keep automated runs paused until the original and recovery states have been compared. Prepare a reconciliation plan that preserves backups and prevents concurrent management of the same object. Do not push, overwrite, merge, or migrate state until the differences and authoritative state have been reviewed and the specific operation has been explicitly approved.

Deliver an incident runbook with environment-specific commands, resource mappings, authentication changes, blockers, the reviewed plan, and a post-outage reconciliation procedure.

## Observations from the supplied configurations

These observations come from repository configuration, not live account access. Reassess them against the exact environment and revision during an incident.

- Multiple roots use private `app.terraform.io` modules. Installed modules may already be usable. If a module must be retrieved while the registry is unavailable, locate its underlying SCM source or another trusted copy at the matching revision.
- Azure configurations such as `terraform-azure-vnet-root-module` explicitly disable CLI authentication and reference HCP-injected Vault-backed Azure credential files and a Vault token file. Both provider configurations need a working independent authentication path.
- The Azure VNet root selects workspaces by project and tags, so the applicable workspace and its variables cannot be identified from the root configuration alone.
- `terraform-aws-transit-gateway-root-module` has default and `target` AWS provider configurations. Confirm both identities and their module mappings, even though both currently specify `eu-west-1`.
- `terraform-aws-kubernetes-namespaces-root-module` configures Kubernetes using EKS data sources. Recovery depends on AWS discovery, EKS connectivity, and Kubernetes authorization as well as Terraform credentials.
- `terraform-aws-rds-root-module` references a machine-specific absolute module path. That source must be recovered at the correct revision before its resource addresses can be established.
- Several configurations manage HCP Terraform or Vault resources. Their recovery is constrained by availability and authentication for those services.

## Reference

- [Import existing resources](https://developer.hashicorp.com/terraform/language/import/single-resource)
- [Backend configuration](https://developer.hashicorp.com/terraform/language/backend)
- [Initialize a working directory](https://developer.hashicorp.com/terraform/cli/init)
- [Sensitive data in Terraform](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
