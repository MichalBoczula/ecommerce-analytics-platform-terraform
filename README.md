# E-commerce Analytics Platform | Terraform

This repository owns infrastructure for the [platform](https://github.com/MichalBoczula/ecommerce-analytics-platform) and [web](https://github.com/MichalBoczula/ecommerce-analytics-platform-web). EA-0 establishes the Azure root module. It has no resources, backend or deployment workflow. A future GCP root will have independent state.

## Validate locally

Use Terraform 1.13.1 from the version file. Initialization downloads the locked AzureRM provider. Validation needs no cloud credentials.

```sh
terraform fmt -check -recursive -diff
terraform init -backend=false -input=false -lockfile=readonly
terraform validate
```

Pull requests and pushes to main run the same checks. Commit the provider lock when changing versions. Keep state, credentials and local variable files outside source control. The ADLS task will introduce resources and environment configuration for France Central.

## Azure DEV design

Review [TF-01](docs/sdd/features/azure-dev-foundation/feature.md) for the proposed first apply, storage access matrix, hosting contract, cost assumptions and acceptance tests. The current root remains validation only. Implementation and live provisioning are separate steps.
