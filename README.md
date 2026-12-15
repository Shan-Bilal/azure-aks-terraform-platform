# Azure network foundation for AKS

A small Terraform project that defines the Azure network an AKS cluster could use. It does not create an AKS cluster or deploy an application.

## What it defines

- Resource group and virtual network (`10.0.0.0/16`).
- Dedicated subnet for a future AKS cluster (`10.0.1.0/24`).
- A network security group attached to the subnet. It uses Azure’s default NSG rules; application-specific ingress and egress policies are out of scope.
- Configurable project, environment and Azure region. Defaults: `aks-platform`, `dev` and `germanywestcentral`.

Terraform references keep the resources linked without repeating names. The network ranges are fixed for a single development environment. Check for address overlaps and size the subnet before reusing this configuration in another environment or connecting it to other networks.

## Verify the configuration

Run these commands from the repository root with Terraform 1.14.6 to match CI:

```sh
terraform fmt -check -recursive -diff
terraform init -backend=false -input=false -lockfile=readonly
terraform validate -no-color
```

GitHub Actions runs the same checks on pull requests and pushes to `main`. Initialization downloads the pinned provider; these checks require no Azure credentials, do not run a plan or apply, and do not verify deployment in Azure.

A next step would be to add remote state and define the cluster, including its identity and networking configuration.
