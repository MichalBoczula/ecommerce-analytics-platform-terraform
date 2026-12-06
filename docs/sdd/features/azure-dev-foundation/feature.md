# TF-01 | Prepare an Azure DEV environment for the analytics portal and its published datasets

Status **Draft for review** · Owner **Analytics infrastructure** · [KAN-53](https://majk-in-clouds.atlassian.net/browse/KAN-53) · [Product master](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/docs/sdd/master.md) · [Template](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/docs/sdd/templates/feature.md) · Revision 2026-12-06

## 1. Feature description and scope

As the platform operator, I want a reproducible DEV environment in France Central where the batch can prepare data and the API can read published Gold. I need to review the resource list, permissions and expected recurring charges before creating it. This document proposes the first of four deployment steps. The following steps cover browser sign-in, application delivery and synthetic publication with an authenticated end-to-end check.

**Example after the first apply.** Given an empty workload state, a separately provisioned state backend and a unique storage name, the operator gets one dedicated workload resource group, one ADLS Gen2 account with two empty containers, three managed identities, four container role assignments and one empty Container Apps environment. This is 12 managed resources. The output is a deployment contract. There is no portal address, running application, dataset or model. A repeat plan has zero changes. A temporary access test with synthetic blobs can establish the permissions before the API exists.

The current repository has Terraform validation only. This PR adds a specification. It changes no HCL, workflow, Azure resource or identity. No production sources, GCP resources, Databricks workspace, persistent Airflow service, container registry, model deployment, VNet or private endpoint enter the initial inventory. The 100 MB learning workload is an input assumption. Actual retained data depends on snapshots and intermediate files.

| Master rule | Feature rule | Product criterion | Contribution |
|---|---|---|---|
| MR-02 | BR-02–04 | MAC-02, MAC-06 | Preserve the publication paths and separate staging from Gold. Atomic publication and rollback belong to F-01. |
| MR-03 | BR-03, BR-05 | MAC-04 | Isolate infrastructure identities. API authorization for a signed-in analyst is a separate application check. |
| MR-04 | BR-04, BR-06 | MAC-01, MAC-06 | An empty Gold container is expected. Later API tests distinguish an unavailable snapshot from a valid empty result. |
| Azure phase 1 | BR-01–08 | MAC-07 (proposed) | Prove provisioning, repeatability and effective storage permissions before application deployment. |

## 2. Business rules and decisions

| Rule | Meaning | Source or decision owner |
|---|---|---|
| BR-01 | Target only the explicitly selected tenant, subscription, environment dev and region francecentral. Use deterministic names with a stable operator-supplied suffix. Reject collisions with unmanaged resources. Tag supported resources with project, environment, owner and managed_by. | Product master and operator |
| BR-02 | State uses a dedicated pre-existing Azure Blob container outside the workload group with Entra authentication, lease locking and a unique key. Keep state, saved plans, tokens and raw plan JSON out of git, public artifacts and logs. | Infrastructure owner |
| BR-03 | Use three user-assigned identities with container-scoped data roles. Only the publisher writes Gold among workload identities. Check inherited grants and HNS ACLs during live verification. The future web container has no data identity. | [F-01 BR-06 and TS-08](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/docs/sdd/features/publish-order-items/feature.md) |
| BR-04 | Standard StorageV2, HNS enabled, LRS, Hot, HTTPS and TLS 1.2 minimum. Disable anonymous blob access and Shared Key. Keep the public network endpoint reachable for synthetic DEV. Keep staging and published objects in separate containers. No automatic deletion of pointers or snapshots. | Proposed DEV network and retention policy |
| BR-05 | PR CI runs offline with respect to Azure. Plan from reviewed main using an explicitly selected backend and Entra principal. The operator inspects and applies the exact saved plan. Abort on unexpected scope, stale state, replacement or deletion. Merge never triggers apply. | Proposed operator workflow |
| BR-06 | Create one empty Consumption environment for later hosting. Propose React served by nginx with external HTTPS and an internal FastAPI app in the same environment. The web proxy forwards /api and the delegated bearer token to the API, which validates it. Desired app replicas 0–1 each at first release. | Proposed hosting pattern for review |
| BR-07 | Review monthly cost drivers before apply. No dedicated workload profile, minimum running app, paid logging destination or extra registry in TF-01. Track actual group charges separately from shared state and later compute. | Low-cost learning objective |
| BR-08 | Keep state and data independent of image releases. Preserve the data account and containers on normal changes. Require a separate reviewed retirement operation for destruction. | Infrastructure owner |

**Decisions for review.** The proposed public HTTPS endpoint still requires Entra data authorization. This provides access isolation without network isolation. Limit this profile to synthetic data. Before live exports, the data owner reviews network requirements and the operator prices private endpoints, DNS and runner connectivity if needed. Hosting both apps in ACA reuses one environment and supports same-origin calls. Scale from zero can add latency to the first request. The proposal disables persistent console log collection at foundation time. Revisit retention and diagnostics before a live release.

The operator supplies the target subscription, backend coordinates, available suffix, owner tag and a monthly spending target before the first live plan. These values are unknown today. If a suitable backend does not exist, bootstrap it separately under the operator's ownership. No assumed access to the e-commerce project's resources. An existing registry or image source will be selected during application delivery.

## 3. Architecture and technology

Extend the existing Terraform root, pinned to Terraform 1.13.1 in CI and AzureRM 5.9.0 in the lock file. Keep one DEV state. Proposed files are backend.tf, variables.tf, locals.tf, storage.tf, identities.tf, hosting.tf, outputs.tf and tests/foundation.tftest.hcl. Prefer a small root until a second consumer needs a reusable module. Use ARM resource IDs for container creation and role scopes. Confirm the locked provider can provision and refresh with Shared Key disabled in the first integration plan. Keep the provider and backend authentication settings separate.

| Principal | staging | published | State container |
|---|---|---|---|
| Batch identity | Storage Blob Data Contributor | No grant | No grant |
| Publisher identity | Storage Blob Data Reader | Storage Blob Data Contributor | No grant |
| Query identity | No grant | Storage Blob Data Reader | No grant |
| Web runtime | No grant | No grant | No grant |
| Infrastructure operator | Management rights for provisioning and scoped role assignment | Same management rights | Storage Blob Data Contributor for the backend |

The publisher's Contributor role includes delete. Immutable names and conditional pointer writes are enforced by the publication process. Infrastructure administrators with role assignment authority are trusted. A future deployment principal that can attach a managed identity must also be trusted for its permissions. Do not attach the publisher identity to the API or web app.

**Cost worksheet for the operator.** Record review date, currency, France Central rates, retained GiB across staging and published snapshots, read/write operations and transfer. For a learning example with ten retained publications of 100 MB each, published payload alone is 1 GB decimal before staging, metadata and recovery copies. Price the separate state account and temporary probes as well. The initial environment has zero apps. Later include active vCPU/GiB seconds, requests, image storage, logs and model tokens as applicable. Record an estimate and spending target in the deployment evidence. Compare with Cost Management after usage data arrives. A spending target is a review threshold, with no automatic shutdown.

**References.** [AzureRM backend and locking](https://developer.hashicorp.com/terraform/language/backend/azurerm), [container role scopes](https://learn.microsoft.com/en-us/azure/storage/common/storage-auth-aad-rbac-portal), [Shared Key policy](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent), [Container Apps billing](https://learn.microsoft.com/en-us/azure/container-apps/billing), [logging destinations](https://learn.microsoft.com/en-us/azure/container-apps/log-options), [app communication](https://learn.microsoft.com/en-us/azure/container-apps/connect-apps) and [pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/).

## 4. Contracts

| Boundary | Producer → consumer | Version and source | Inputs and outputs | Failure or compatibility behavior |
|---|---|---|---|---|
| Bootstrap → backend | Operator → terraform init | azurerm partial backend | Explicit account, container and key commerce-analytics/dev/foundation.tfstate. use_azuread_auth enabled. Operator signs in with Azure CLI. A future trusted GitHub workflow can use federated OIDC. | Missing backend or lock conflict stops the operation. Never fall back to local state for a live plan. |
| Inputs → root | Operator → provider and locals | DEV v1 | tenant_id and subscription_id as UUIDs, owner as nonempty string, suffix as 6–10 lowercase alphanumerics. Environment and location fixed. Workload group rg-ea-dev-<suffix>, account steadev<suffix>. | Validate selected tenant and subscription against operator context before planning. Name collision requires a new suffix before first apply. |
| Outputs → release | Terraform → application and batch owners | foundation_v1 object | Strings resource_group_name, location, container_app_environment_id, storage_account_name, staging_container_url, gold_container_url. identities maps batch, publisher and query to resource_id, client_id and principal_id strings. | Use an allowlisted output export. No connection strings, keys, SAS, app URL or raw state. Consumers validate version and required fields. |
| Gold → API | Publisher → existing readers | [F-02 reader](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/src/ecommerce_analytics_platform/infrastructure/gold.py) and [F-04 reader](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/src/ecommerce_analytics_platform/infrastructure/settlement.py) | gold_container_url is the HTTPS **blob** URL ending in /published. Map it to ANALYTICS_GOLD_CONTAINER_URL. Existing paths below are relative to its root. | Keep both pointers independent. An absent pointer yields 503 for its report after app deployment. |
| Identity → API | Release → [FastAPI composition root](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/src/ecommerce_analytics_platform/api/app.py) | Application delivery prerequisite | Attach query.resource_id. Pass query.client_id as AZURE_CLIENT_ID and explicitly select it with ManagedIdentityCredential(client_id=...). ANALYTICS_API_CLIENT_ID is the separate Entra API audience. | Current code constructs ManagedIdentityCredential() with no selector. Add a wiring test before release. The foundation alone cannot prove application authentication. |

| Container | Object paths | Owner |
|---|---|---|
| staging | bronze/, silver/, candidates/ | Batch prepares complete exports. Publisher validates candidates. |
| published | current.json and snapshots/<id>/items.parquet | F-02 reader and F-01 publisher |
| published | order-settlement/v1/current.json and order-settlement/v1/snapshots/<id>/{manifest.json,orders.parquet} | [F-04](https://github.com/MichalBoczula/ecommerce-analytics-platform/blob/0174b612b4e9f4cf3fecbd4390e832bc2f82aefd/docs/sdd/features/order-cohort-settlement/feature.md) |

Terraform creates empty containers. Publication owns all objects. F-01 must preserve the deployed reader contract or migrate the reader and publisher together. Browser configuration contains only public sign-in settings. The output object is an operator handoff and stays outside the browser bundle.

## 5. Feature flow through layers and objects

| Step | Layer and object.method | Input → output | Rule, state change or side effect | Failure path |
|---|---|---|---|---|
| 1 | PR workflow → Terraform CLI | HCL → fmt, init -backend=false, validate and mocked tests | BR-05, no cloud login or state | Fail PR on contract or inventory mismatch |
| 2 | Operator → backend preflight | Reviewed commit, CLI context, backend coordinates → initialized remote state | BR-01–02, check resource providers, backend access, lock and existing ownership | Stop on incorrect target, missing rights or backend |
| 3 | Operator → terraform plan -out | DEV inputs → restricted local plan and sanitized inventory | BR-05, inspect resource types, exact role scopes, cost and actions | Reject unexpected resources, broad grants or destructive actions |
| 4 | Operator → terraform apply saved plan | Reviewed file → group, storage, identities, roles and environment | BR-03–08, record commit and actions, delete local plan after use | Partial apply may leave resources in state. Inspect state, refresh and review a fresh plan. Never replay a stale plan. |
| 5 | Verifier → temporary identity probes | Synthetic canaries → status matrix and clean containers | BR-03, one identity per short-lived probe, bounded retry for RBAC propagation | Missing object or network failure is inconclusive. Clean up probes and record failed assertions. |
| 6 | Operator → outputs and repeat plan | Verified inventory → foundation_v1 and zero diff | BR-06–08, hand off to auth and release tasks | Drift blocks acceptance pending investigation |

**Recovery.** Restore configuration through a reviewed commit and a fresh plan. Protect the workload group, account and both containers with lifecycle guards and reject destructive plan actions, including removed configuration. On a state incident, stop writers and use the backend owner's recovery procedure. Never force-unlock an active run. For retirement, inventory retained data, confirm backup or disposal, remove dependent apps and review a dedicated teardown plan. Keep the separate backend intact. F-01 handles dataset rollback independently.

## 6. Acceptance criteria

| ID | Observable outcome | Rule |
|---|---|---|
| AC-01 | Empty DEV plan has exactly the 12 listed creates in France Central and zero updates or deletes. Invalid input or wrong subscription blocks apply. | BR-01, BR-06 |
| AC-02 | Remote state is isolated and locked. No credential or plan is published by CI. A missing backend stops the operator workflow. | BR-02, BR-05 |
| AC-03 | Storage matches the approved HNS, replication, transport and access settings. Anonymous reads fail against a known existing object. | BR-04 |
| AC-04 | Effective grants match the identity matrix. The query identity can read published Gold, cannot read staging and cannot change a published pointer. | BR-03 |
| AC-05 | foundation_v1 contains exactly the specified fields, usable blob URLs and distinct identity identifiers. No application URL or secret is exported. | BR-03, BR-06 |
| AC-06 | PR validation uses no Azure identity. Live apply uses an inspected saved plan. A repeat plan reports zero changes, and destructive or stale plans are rejected. | BR-02, BR-05, BR-08 |
| AC-07 | The environment has no deployed apps, jobs or dedicated compute after verification. Cost evidence includes retained data assumptions, estimated charges and a spending target. | BR-06, BR-07 |
| AC-08 | Recovery after an interrupted run uses a newly reviewed plan. Temporary verification resources are removed on success and failure. Existing published objects survive ordinary changes. | BR-05, BR-08 |

## 7. Test scenarios

| ID | Criterion | Given | When | Then | Test level and fixture |
|---|---|---|---|---|---|
| TS-01 | AC-01 | Empty state and suffix demo123 | Plan | One group, one account, two containers, three identities, four grants and one environment. Expected group rg-ea-dev-demo123 and account steadevdemo123. | Mock plan and live inventory |
| TS-02 | AC-01 | Invalid suffix, blank owner, malformed ID, mismatched context or unavailable name | Validate and preflight each case | Reject before apply. Do not adopt existing resources. | Parameterized tests and operator preflight |
| TS-03 | AC-02 | Dedicated backend and valid Entra operator | Init, then contend for a lease on a disposable test state key | Correct backend selected. Second operation times out without writing. Missing backend fails closed. | Isolated Azure backend test |
| TS-04 | AC-03 | Storage and a known synthetic blob | Inspect settings and issue an anonymous GET | HNS, LRS, Hot, HTTPS, TLS and both access prohibitions match. Authenticated control succeeds and anonymous request cannot retrieve bytes. | Mock assertions and live check |
| TS-05 | AC-04 | Batch, publisher and query identities | Inspect all grant scopes and principals | Exactly four workload grants at container scope, with no role on state. Inspect inherited roles and ACLs for broader access. | Mock tests and effective access review |
| TS-06 | AC-04 | Unique canary prefix in both containers | Run each identity in isolation | Batch writes staging and is denied published read/write. Publisher reads staging, is denied staging write and writes published. Query reads published, is denied staging read and published write. All are denied reading a state-container canary. | Live synthetic test, F-01 TS-08 |
| TS-07 | AC-05 | Resulting outputs | Validate field names, types, identity mapping and URL suffixes | Only the approved contract is handed off, Gold URL ends in /published and query client ID matches its identity. | Mock output test and live comparison |
| TS-08 | AC-06 | Fork PR and a main push | Inspect permissions and run CI | fmt, validate and mocked tests run without login, id-token permission, saved plans or deployment. | Workflow review and CI |
| TS-09 | AC-06 | Applied foundation | Run plan -detailed-exitcode, then test destructive and stale plan cases separately | Repeat exits 0. Policy rejects deletes and replacements. A stale saved plan cannot be applied. | Live repeat plan, policy fixtures and disposable state |
| TS-10 | AC-07 | Approved DEV plan and cost worksheet | Count resources and inspect environment after probe cleanup | Zero apps, jobs and dedicated profiles. Estimate includes storage, operations and probes with dated rates and currency. | Plan policy and operator review |
| TS-11 | AC-08 | Partial state in a disposable environment | Simulate interruption between resource creation steps, refresh and plan again | Review only outstanding changes. Preserve existing synthetic data and backend. No automatic destroy. | Recovery rehearsal |
| TS-12 | AC-08 | Probe succeeds or fails midway | Execute cleanup and inspect resources | Remove temporary jobs and canaries, retain workload identities and both publication paths unchanged. | Live cleanup check |

**Probe procedure.** Use one short-lived Container Apps Job per identity with a reviewed image digest, a single explicit identity selector, one replica, no schedule and a bounded execution timeout. The operator records job IDs for cleanup. Batch seeds staging, publisher seeds published and the backend owner seeds a harmless object in the state container. Use a unique probe prefix and a pointer-shaped canary under that prefix. Never touch real current.json or read state content. Verify positive controls and compare canary bytes after denied writes. For authenticated negative cases require authorization denial from storage. A timeout, missing blob, wrong identity or failed token acquisition cannot pass the test. Retry positive controls for up to ten minutes for role propagation. If backend network policy prevents the canary check, record that test as unverified and arrange a reachable isolated probe. The respective writers clean up their canaries. The operator deletes jobs in a finally step and checks for leftovers.

## 8. Implementation tasks and dependencies

| Task | Repository and scope | Depends on | Criteria and scenarios | Verification |
|---|---|---|---|---|
| T-01 | Terraform root inputs, naming, partial backend and operator preflight | Reviewed design, backend coordinates for live use | AC-01–02 / TS-02–03 | Mock validations and disposable backend test |
| T-02 | ADLS, three identities, four role assignments and lifecycle guards | T-01 input contract | AC-03–04 / TS-04–06 | Mock storage and scope assertions |
| T-03 | Consumption environment, foundation_v1 outputs and cost worksheet | T-01–02 | AC-01, AC-05, AC-07 / TS-01, TS-07, TS-10 | Inventory and output tests |
| T-04 | CI, plan policy, operator runbook, probe and cleanup scripts | T-01–03 | AC-06, AC-08 / TS-08–09, TS-11–12 | terraform test with mocked provider, policy fixtures and script tests |
| T-05 | Operator plan review, apply, access checks and recovery evidence | T-01–04 merged, selected subscription, backend, cost review and authorization to provision | AC-01–08 / TS-01–12 | Record sanitized live results and repeat plan |

These five tasks decompose the infrastructure step of the deployment roadmap. T-01 through T-04 can be implemented and reviewed without creating cloud resources. T-05 is a separate operator action. Subsequent delivery covers Entra browser sign-in, container builds and deployment, then publication of S1 and C2 with authenticated portal checks for 330.00 PLN and 400.00 PLN respectively. Live ingestion and Foundry evaluation have their own acceptance.

## 9. Evidence and completion

| Criterion | Executable test or manual procedure | PR, commit and run | Result |
|---|---|---|---|
| AC-01 | TS-01–02, inventory and target validation | T-01, T-03, T-05 pending | Planned |
| AC-02 | TS-03, backend and lease test | T-01, T-05 pending | Planned |
| AC-03 | TS-04, account settings and access control | T-02, T-05 pending | Planned |
| AC-04 | TS-05–06, role matrix and effective permissions | T-02, T-05 pending | Planned |
| AC-05 | TS-07, output contract | T-03, T-05 pending | Planned |
| AC-06 | TS-08–09, CI and plan safety | T-04–05 pending | Planned |
| AC-07 | TS-10, inventory and cost review | T-03, T-05 pending | Planned |
| AC-08 | TS-11–12, recovery and cleanup | T-04–05 pending | Planned |

Record the reviewed commit, sanitized action counts, region, cost assumptions, probe outcomes, cleanup confirmation and repeat plan exit code in the implementation ticket. Keep sensitive evidence in an operator-controlled location. Mark the design accepted after review, implementation verified offline after mocked tests and Azure verified only after the live checks. Current CI validates the existing empty root.
