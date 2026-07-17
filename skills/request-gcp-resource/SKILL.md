---
name: request-gcp-resource
description: Creates an application-style Terraform pull request for requesting a GCP resource, IAM access, or configuration change. Use when a non-maintainer wants a GCP change reviewed through a direct PR, including Cloud Build triggers, buckets, service accounts, project or resource IAM, networking, compute, and managed services.
---

# Request a GCP Resource

Turn a user's GCP request into a reviewable Terraform pull request that reads like an application form. The PR is the request record.

## Scope

Use this skill for requester-driven changes such as:

- Creating or changing a GCP resource.
- Requesting user, group, workload, or service-account access.
- Adding a Cloud Build trigger or another repository-specific integration.
- Removing a resource or permission when the requester explicitly asks for it.

Do **not** use the direct-PR workflow for Terraform maintenance such as provider or state migration, pipeline redesign, large-scale backfill, module refactoring, or repository policy changes. Those are maintainer work and require both a tracked issue and a linked implementation PR.

## Required request information

Identify these fields before implementation. Ask only for fields that cannot be established safely from the request or repository:

- **Requester**: the person or team asking for the change. Do not assume that the authenticated GitHub user is the requester.
- **Purpose**: the business or operational reason, not merely the resource name.
- **Requested change**: the concrete resource, permission, or configuration.
- **Target**: GCP project and, when relevant, environment, region, zone, or existing resource.
- **Change category**: `Add`, `Change`, `Destroy`, or `None`.
- **Urgency or deadline**, if relevant.

For IAM, also identify the principal, exact scope, required capability, and why a narrower role is insufficient. For destructive or permission-reducing work, require explicit confirmation.

## Workflow

### 1. Classify the work

Choose exactly one lane:

- **Resource request**: requester asks for a specific resource, permission, or configuration. Open a PR directly; do not create a separate issue merely to duplicate the request.
- **Terraform maintenance**: the purpose is to maintain the IaC system itself. Stop this workflow and follow the repository's issue-first maintainer process, producing both an issue and a linked implementation PR. If no maintainer process is documented, ask the repository maintainer how to classify and track the work rather than silently using the request lane.

If repository-level instructions conflict with this workflow, report the conflict before proceeding; higher-priority repository policy wins.

### 2. Inspect before changing

- Read the target repository's `AGENTS.md` and related local instructions.
- Resolve the repository's default or designated infrastructure base branch, update it from its remote, and create a dedicated branch or worktree from that fresh ref. Do not assume the branch is named `main`.
- Inspect related Terraform resources and application configuration.
- Use read-only `gcloud` commands to verify names, locations, IAM, and production reality.
- Check whether an equivalent resource already exists outside Terraform. Backfill/import work is maintainer work unless the repository explicitly treats it as a request.
- Never mutate production resources, Terraform state, credentials, or repository integrations during inspection.

### 3. Find manual prerequisites

Identify steps Terraform cannot perform safely or that require an administrator's interactive authorization. Examples include OAuth consent, GitHub App installation or repository selection, domain verification, organization policy approval, and secret material supplied by a human.

For every manual prerequisite:

1. Name the administrator or role that must act.
2. State exactly what must be selected or approved.
3. Include a direct, project-specific action URL when one exists.
4. Add an unchecked PR checkbox.
5. Treat it as a merge blocker unless it is explicitly safe to complete after merge.

For Cloud Build GitHub repositories, follow [references/cloud-build.md](references/cloud-build.md).

### 4. Implement the smallest declarative change

- Follow the repository's resource naming and stack layout.
- Prefer additive IAM resources such as `*_iam_member`; do not introduce authoritative IAM policies or bindings unless explicitly approved.
- Preserve existing access during backfill or migration.
- Do not mix unrelated cleanup into the request.
- Never commit plans, state, credentials, tokens, or generated secrets.
- Never run `terraform apply` against production. Supported stacks deploy only through the repository's reviewed CD path.

### 5. Verify

Run the repository-required checks. For Terraform repositories, normally run:

```sh
terraform fmt -recursive
terraform validate
terraform plan -lock=false
git diff --check
```

Run `validate` and `plan` in every affected stack. Do not save a plan file unless repository policy explicitly requires one; never commit it.

Compare the plan with the request. Unexpected add, change, replacement, or destroy actions are blockers. Record the exact summary, such as `2 to add, 0 to change, 0 to destroy`.

### 6. Open an application-style PR

Use [assets/pull-request-body.md](assets/pull-request-body.md). The first section must let a reviewer answer, without reading the Terraform diff:

- Who requested this?
- What are they requesting?
- Why is it needed?
- Where will it be created or granted?
- What will Terraform change?
- Is administrator action required?

Requirements:

- Put the request table before implementation details.
- Use specific resource names, principals, projects, and scopes.
- Link source tickets or conversations when available, but do not require a duplicate GitHub Issue for a resource request.
- Include direct action URLs rather than telling an administrator to navigate through the console.
- Keep prerequisite checkboxes unchecked until verified.
- State safety exclusions and the exact Terraform plan summary.
- Do not recommend merge while a merge-blocking prerequisite remains unchecked.

### 7. Monitor delivery

After approval and merge:

- Monitor the affected CD check.
- Confirm it applies the reviewed scope only.
- Verify the resource with read-only provider commands.
- Run a final Terraform plan; expected steady state is `No changes`.
- Report build/check links and any remaining application-side dependency.

## Final response

Return concise links and status:

- PR URL.
- Requester, requested change, and purpose.
- Exact plan summary.
- Manual prerequisite status with direct action URL.
- CI/CD status, when available.
- Residual blockers or follow-up dependencies.
