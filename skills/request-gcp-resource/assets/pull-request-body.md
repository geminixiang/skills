## GCP Resource Request

| Field | Request |
|---|---|
| Requester | `@REQUESTER` |
| Purpose | BUSINESS_OR_OPERATIONAL_PURPOSE |
| Requested change | CONCRETE_RESOURCE_PERMISSION_OR_CONFIGURATION |
| GCP project | `PROJECT_ID` |
| Environment / location | ENVIRONMENT_REGION_OR_ZONE |
| Resource change | **Add / Change / Destroy / None** |
| Urgency | URGENCY_OR_NOT_SPECIFIED |
| Admin action | **Required / Not required** |

## Admin prerequisites

<!-- Delete this section only when no manual prerequisite exists. Use direct action links. -->

- [ ] **ADMIN_ROLE:** REQUIRED_ACTION
  - Target: `RESOURCE_OR_REPOSITORY`
  - [Open the administration page](DIRECT_ACTION_URL)

## Terraform changes

- CHANGE_ONE
- CHANGE_TWO

## Terraform plan

```text
N to add, N to change, N to destroy.
```

## Safety and exclusions

- No production `terraform apply` was run locally.
- Unrelated resources remain unchanged.
- Existing access impact: PRESERVED_OR_EXPLICITLY_APPROVED_REDUCTION
- Destructive action confirmation: NOT_APPLICABLE_OR_CONFIRMATION_SOURCE
- Request-specific exclusions: EXPLICIT_EXCLUSIONS

## Verification

- [ ] `terraform fmt -recursive`
- [ ] `terraform validate` in every affected stack
- [ ] `terraform plan -lock=false` in every affected stack
- [ ] Plan matches the request exactly
- [ ] `git diff --check`

## Delivery

- Deployment path: REVIEWED_CD_PATH
- Post-merge verification: READ_ONLY_VERIFICATION_AND_STEADY_STATE_PLAN

## References

- Request source: LINK_OR_DESCRIPTION
- Related application change: LINK_OR_NOT_APPLICABLE
