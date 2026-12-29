# Terraform AWS Storage

[![Security](https://github.com/jineshptl/terraform-aws-storage/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/jineshptl/terraform-aws-storage/actions/workflows/security.yml)

Checked by [security-platform](https://github.com/jineshptl/security-platform).

One private S3 bucket for testing my security-platform.
For scanning only. Never run `terraform apply`.

```bash
terraform init
terraform validate
```

## How it works

    main.tf -> one S3 bucket, public access blocked
    pull request -> scan -> merge

The scan checks the provider version, not the bucket settings.

## Files

- `main.tf`: the bucket
- `.terraform.lock.hcl`: exact provider version, the scan reads this
- `.github/workflows/security.yml`: runs the security scan
