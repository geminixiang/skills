# Cloud Build GitHub repository prerequisites

## Legacy GitHub App triggers

A Terraform resource using the legacy configuration below does not create the GitHub repository mapping:

```hcl
resource "google_cloudbuild_trigger" "example" {
  location = "global"

  github {
    owner = "livingbio"
    name  = "example"
    push {
      branch = ".*"
    }
  }

  filename = "cloudbuild.yaml"
}
```

`google_cloudbuild_trigger.github` assumes an administrator has already installed/authorized the Cloud Build GitHub App and selected the repository in the target GCP project. A valid Terraform plan does not prove that this mapping exists. If it is missing, apply fails with:

```text
Error 400: Repository mapping does not exist.
```

## Preflight rule

Query existing triggers for the repository with a read-only command:

```sh
gcloud builds triggers list \
  --project=PROJECT_ID \
  --region=global \
  --format=json
```

- If an existing, working legacy GitHub trigger references the same owner/repository in the same project and region, record it as evidence that the mapping is already connected.
- If none does, mapping status is **unverified**, not proven absent. Tell the requester that an administrator must connect or explicitly confirm the mapping before merge, and include the direct action URL.
- Do not infer mapping readiness from a successful Terraform plan.
- Do not attempt to create or authorize the legacy mapping through Terraform.

Obtain the project number:

```sh
gcloud projects describe PROJECT_ID --format='value(projectNumber)'
```

Construct the direct action URL:

```text
https://console.cloud.google.com/cloud-build/triggers;region=global/connect?project=PROJECT_NUMBER
```

For regional triggers, replace `global` with the actual trigger region.

## PR section when mapping is unverified

```md
## Admin prerequisites

- [ ] **Cloud Build Admin:** connect or confirm the GitHub App repository mapping
  - Repository: `OWNER/REPOSITORY`
  - GCP project: `PROJECT_ID`
  - Region: `global`
  - [Open Cloud Build repository connection](DIRECT_URL)
```

Leave the checkbox unchecked until an administrator confirms completion. Treat it as a merge blocker. If an existing working trigger proves the mapping is connected, omit the action checkbox and cite that trigger as preflight evidence instead.

## Build configuration checks

Verify the requested revision contains every file referenced by the trigger, for example:

- Branch CI: `cloudbuild.yaml`
- Release CD: `cloudbuild-release.yaml`

A missing build configuration file is a separate blocker from repository mapping. State both independently in the PR.

## Cloud Build v2

Cloud Build v2 exposes Terraform-manageable connection and repository resources, but adopting them is a migration of the integration and credential model. Do not silently replace a legacy GitHub App trigger with v2 resources as part of an ordinary resource request. Handle migration through the Terraform maintenance workflow.
