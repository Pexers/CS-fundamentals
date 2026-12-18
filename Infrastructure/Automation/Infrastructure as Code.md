<h1 align='center'>Infrastructure as Code</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

**Infrastructure as Code (IaC)** is the practice of provisioning and managing infrastructure (servers, networks, databases, load balancers, DNS records, etc.) through machine-readable definition files, instead of clicking through web consoles or running manual commands. These files are stored in [version control](../../Development/Version%20Control.md) and applied through [CI/CD pipelines](./Continuous%20Integration%20%26%20Deployment.md), just like application code.

Benefits:
- **Reproducibility**: the same definition always produces the same environment, which keeps development, staging and production consistent.
- **Speed**: entire environments can be created or destroyed in minutes.
- **Traceability**: every change goes through version control, code review and history.
- **Disaster recovery**: infrastructure can be recreated from its definition if it is lost.

## Declarative Vs Imperative

- **Declarative**: we describe the desired end state (_"there should be 3 VMs of this size"_) and the tool figures out the steps to get there. Terraform, CloudFormation and Kubernetes manifests follow this approach.
- **Imperative**: we describe the exact steps to execute (_"create a VM, then another one, then..."_), for example in a shell script that calls the cloud provider's CLI. Running the same script twice may produce a different result unless it's carefully written to be idempotent.

## Mutable Vs Immutable Infrastructure

- **Mutable**: servers are updated in place after they are created (e.g., upgrading packages on a running VM). Over time, manual changes cause servers to drift apart, which is known as _configuration drift_.
- **Immutable**: servers are never modified after being deployed. To make a change, a new version is built (e.g., a new VM or container image) and replaces the old one. This makes deployments predictable, and rolling back means redeploying the previous version.

## State and Drift

Declarative IaC tools keep track of the resources they manage in a **state** file, which maps the definitions to the real resources. Before applying changes, the tool compares the definitions, the state and the real infrastructure to compute a plan. **Drift** happens when someone changes the infrastructure outside of IaC, making reality differ from the definitions. Resources created outside IaC can be brought under its management by _importing_ them into the state.

The state usually contains sensitive data, so it should be stored remotely in an encrypted backend (e.g., an S3 bucket or HCP Terraform, formerly Terraform Cloud), never committed to Git. The backend should also support **state locking**: while one person or pipeline is applying changes, others can't modify the state, which would otherwise corrupt it.

### _Terraform S3 backend with state locking_

```hcl
terraform {
  backend "s3" {
    bucket       = "BUCKET_NAME"
    key          = "prod/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true  # Lock the state with a .tflock file in the bucket (replaces the deprecated DynamoDB locking)
  }
}
```

## IaC Vs Configuration Management

The two are complementary:
- **IaC** tools _provision_ the infrastructure itself: networks, VMs, managed databases, etc.
- **[Configuration Management](./Configuration%20Management.md)** tools (e.g., Ansible) _configure_ what runs on top of it: packages, files, users, services, etc.

A common workflow is to provision servers with Terraform and then configure them with Ansible. With immutable infrastructure and containers, the configuration step is often baked into the image instead.

## GitOps

GitOps uses a Git repository as the single source of truth for the desired state of the infrastructure and applications (common agents for [Kubernetes](../Containerization/Container%20Orchestration.md) include Argo CD and Flux). Changes are made through pull requests, and rolling back means reverting a commit.

Instead of a pipeline pushing changes to the environment, an agent running inside it pulls the definitions from Git and continuously reconciles the real state with them, which also reverts drift (see [Push Vs Pull](./Configuration%20Management.md#push-vs-pull)).

## Tools

- **Terraform** / **OpenTofu**: cloud-agnostic declarative tools that use the HCL language. OpenTofu is an open-source fork of Terraform, created after Terraform's license changed to the non-open-source Business Source License (BSL) in 2023.
- **Pulumi**, **AWS CDK**: define infrastructure using general-purpose languages, such as TypeScript, Python or Go. AWS CDK generates CloudFormation templates.
- **AWS CloudFormation**, **Azure Bicep**: declarative tools specific to a single cloud provider.

### Terraform

#### _Terraform example_

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> VERSION"  # Allow only updates within the same major version
    }
  }
}

provider "aws" {
  region = "eu-west-1"
}

resource "aws_instance" "web_server" {
  ami           = "AMI_ID"  # The VM image, which differs per region
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

#### Modules

A **module** is a reusable group of resources with input variables and outputs, similar to a function in code. Every Terraform directory is a module, and it can call other modules from a local path, a Git repository or the [Terraform Registry](https://registry.terraform.io). Modules avoid copying the same definitions across projects and environments.

##### _Using a VPC module from the Terraform Registry_

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> VERSION"

  name            = "main"
  cidr            = "10.0.0.0/16"
  azs             = ["eu-west-1a", "eu-west-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.101.0/24", "10.0.102.0/24"]

  enable_nat_gateway = true
}
```

Other resources use the module's outputs, such as `module.vpc.private_subnets`, the list of private subnet IDs (see [Cloud Networking](../Cloud%20Computing/Cloud%20Networking.md)).

#### Terraform CLI cheatsheet

```sh
# Initialize the working directory, configure the backend and download providers and modules
$ terraform init

# Format the configuration files
$ terraform fmt

# Validate the configuration files
$ terraform validate

# Preview the changes that will be made to the infrastructure
$ terraform plan

# Apply the changes
$ terraform apply

# List the resources tracked in the state
$ terraform state list

# Import an existing resource into the state ('import' blocks in the configuration are the preferred alternative)
$ terraform import RESOURCE_ADDRESS RESOURCE_ID

# Destroy all resources managed by the configuration
$ terraform destroy
```
