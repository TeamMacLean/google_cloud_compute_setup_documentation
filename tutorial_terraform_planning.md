# Tutorial: Terraform Planning (No Deployment)
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Project ID**: `af3-cluster-dryrun`

---

## Prerequisites

- gcluster built (see `tutorial_application_credentials.md`)
- Application Default Credentials configured
- Configuration file edited (`af3-slurm-deployment.yaml`)

---

## Generate Terraform Configuration

Navigate to cluster-toolkit directory:
```bash
cd ~/Desktop/google_cloud_compute_setup_documentation/cluster-toolkit
```

Create terraform configs from YAML:
```bash
./gcluster create examples/science/af3-slurm/af3-slurm.yaml -d examples/science/af3-slurm/af3-slurm-deployment.yaml
```

Output:
```
Creating deployment folder "af3-slurm" ...
To deploy your infrastructure please run:

./gcluster deploy af3-slurm
```

---

## Understand Directory Structure

Navigate to generated directory:
```bash
cd af3-slurm
ls
```

Shows three deployment groups:
- **environment/** - Network infrastructure (VPC, subnets, firewall)
- **image/** - Packer configuration for custom Slurm image
- **cluster/** - Cluster resources (VMs, Slurm configuration)

---

## Review Instructions

```bash
cat instructions.txt
```

Shows deployment order:
1. environment (terraform)
2. image (packer)
3. cluster (terraform)

**Do not run these commands** - they would deploy resources.

---

## Initialize Terraform (Environment)

```bash
terraform -chdir=environment init
```

Downloads required terraform modules and providers.

Output shows:
- Initializing modules
- Downloading provider plugins (google, google-beta, local, random)
- "Terraform has been successfully initialized!"

---

## Plan Network Infrastructure

```bash
terraform -chdir=environment plan
```

Shows what would be created without creating it.

### Plan Output Summary

```
Plan: 22 to add, 0 to change, 0 to destroy.
```

### Resources Planned

**Network**:
- VPC network: af3-slurm-net
- Subnet: 10.0.0.0/24 in us-central1
- Cloud Router and NAT
- 2 external NAT IP addresses

**Firewall Rules**:
- IAP ingress (SSH access via Identity-Aware Proxy)
- Internal traffic (allow all traffic between VMs)

**Supporting**:
- Storage bucket for startup scripts
- API enablement for required services

**No VMs created** - environment group is networking only.

---

## What This Means

Terraform plan successful = configuration is valid and ready for deployment.

**When quotas approved**, running `terraform apply` would create these 22 resources.

**We stop here** - do not run apply without quota approval.

---

## Next Steps (After Quota Approval)

1. Deploy environment: `terraform -chdir=environment apply`
2. Build image: packer commands
3. Deploy cluster: `terraform -chdir=cluster apply`

Or use automated: `./gcluster deploy af3-slurm`

---

## Key Learnings

- gcluster generates terraform configs from YAML
- Three deployment groups: environment, image, cluster
- Terraform plan shows what would be created
- Plan successful = ready to deploy (when quotas approved)
- No cloud resources created during planning

---

**Document Version**: 1.0
**Last Updated**: 2025-10-28