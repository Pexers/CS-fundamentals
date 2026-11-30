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
- **Imperative**: we describe the exact steps to execute (_"create a VM, then another one, then..."_). Running the same script twice may produce a different result unless it's carefully written to be idempotent.

## Mutable Vs Immutable Infrastructure

- **Mutable**: servers are updated in place after they are created (e.g., upgrading packages on a running VM). Over time, manual changes cause servers to drift apart, which is known as _configuration drift_.
- **Immutable**: servers are never modified after being deployed. To make a change, a new version is built (e.g., a new VM or container image) and replaces the old one. This makes deployments predictable and rollbacks trivial.

## State and Drift

Declarative IaC tools keep track of the resources they manage in a **state** file, which maps the definitions to the real resources. Before applying changes, the tool compares the definitions, the state and the real infrastructure to compute a plan. **Drift** happens when someone changes the infrastructure outside of IaC, making reality differ from the definitions.

The state usually contains sensitive data, so it should be stored remotely in an encrypted backend with locking (e.g., an S3 bucket or Terraform Cloud), never committed to Git.

## IaC Vs Configuration Management

The two are complementary:
- **IaC** tools _provision_ the infrastructure itself: networks, VMs, managed databases, etc.
- **[Configuration Management](./Configuration%20Management.md)** tools (e.g., Ansible) _configure_ what runs on top of it: packages, files, users, services, etc.

A common workflow is to provision servers with Terraform and then configure them with Ansible. With immutable infrastructure and containers, the configuration step is often baked into the image instead.

## Tools

- **Terraform** / **OpenTofu**: cloud-agnostic declarative tools that use the HCL language. OpenTofu is an open-source fork of Terraform.
- **Pulumi**: defines infrastructure using general-purpose languages, such as TypeScript, Python or Go.
- **AWS CloudFormation**, **Azure Bicep**: declarative tools specific to a single cloud provider.

### _Terraform example_

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "eu-west-1"
}

resource "aws_instance" "web_server" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

### Terraform CLI cheatsheet

```sh
# Initialize the working directory and download providers
$ terraform init

# Format and validate the configuration files
$ terraform fmt
$ terraform validate

# Preview the changes that will be made to the infrastructure
$ terraform plan

# Apply the changes
$ terraform apply

# Destroy all resources managed by the configuration
$ terraform destroy
```
