<!-- Copyright IBM Corp. 2014, 2026 -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

<!-- markdownlint-disable first-line-h1 no-inline-html -->
> [!WARNING]
> **Unofficial, temporary fork. Not affiliated with or supported by HashiCorp.**
>
> This branch is v6.75.0 plus [hashicorp/terraform-provider-aws#51215](https://github.com/hashicorp/terraform-provider-aws/pull/51215)
> (WAFv2 request body inspection limit for ALB) and the SDK update it requires.
> Please do not report problems with this build to HashiCorp.
> Use the official provider once the change is released upstream.

## Usage

### Set up (once per repository)

1. In the directory where you run Terraform, download the zips:

   ```sh
   VERSION=6.75.0-alb.1
   for PLATFORM in linux_amd64 linux_arm64 darwin_arm64; do
     curl -fsSL --create-dirs \
       -o "terraform.d/plugins/registry.terraform.io/hashicorp/aws/terraform-provider-aws_${VERSION}_${PLATFORM}.zip" \
       "https://github.com/yokomotod/terraform-provider-aws/releases/download/v${VERSION}/terraform-provider-aws_${VERSION}_${PLATFORM}.zip"
   done
   ```

2. Add `terraform.d/` to `.gitignore`, and pin the exact version:

   ```hcl
   terraform {
     required_providers {
       aws = {
         source  = "hashicorp/aws"
         version = "= 6.75.0-alb.1"
       }
     }
   }
   ```

3. Update the lock file and commit it:

   ```sh
   terraform providers lock -fs-mirror=terraform.d/plugins \
     -platform=linux_amd64 -platform=linux_arm64 -platform=darwin_arm64
   ```

4. Set the limit:

   ```hcl
   resource "aws_wafv2_web_acl" "example" {
     # ...
     association_config {
       request_body {
         application_load_balancer {
           default_size_inspection_limit = "KB_64"
         }
       }
     }
   }
   ```

### Every machine, including CI

Download the zip for that machine before `terraform init`:

```sh
VERSION=6.75.0-alb.1
PLATFORM=linux_amd64 # or linux_arm64, darwin_arm64
curl -fsSL --create-dirs \
  -o "terraform.d/plugins/registry.terraform.io/hashicorp/aws/terraform-provider-aws_${VERSION}_${PLATFORM}.zip" \
  "https://github.com/yokomotod/terraform-provider-aws/releases/download/v${VERSION}/terraform-provider-aws_${VERSION}_${PLATFORM}.zip"
```

### Go back to the official provider

Delete `terraform.d/`, change the version and update the lock file.

---

<a href="https://terraform.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/terraform_logo_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/terraform_logo_light.svg">
    <img src=".github/terraform_logo_light.svg" alt="Terraform logo" title="Terraform" align="right" height="50">
  </picture>
</a>

# Terraform AWS Provider

[![Forums][discuss-badge]][discuss]

[discuss-badge]: https://img.shields.io/badge/discuss-terraform--aws-623CE4.svg?style=flat
[discuss]: https://discuss.hashicorp.com/c/terraform-providers/tf-aws/

The [AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) enables [Terraform](https://terraform.io) to manage [AWS](https://aws.amazon.com) resources.

- [Contributing guide](https://hashicorp.github.io/terraform-provider-aws/)
- [Quarterly development roadmap](ROADMAP.md)
- [FAQ](https://hashicorp.github.io/terraform-provider-aws/faq/)
- [Tutorials](https://learn.hashicorp.com/collections/terraform/aws-get-started)
- [discuss.hashicorp.com](https://discuss.hashicorp.com/c/terraform-providers/tf-aws/)

_**Please note:** We take Terraform's security and our users' trust very seriously. If you believe you have found a security issue in the Terraform AWS Provider, please responsibly disclose it by contacting us at security@hashicorp.com._
