# Teardown, and Coming Back

**Status:** 2026-12-16. Written before the first teardown. The `teardown.yml` workflow has not destroyed anything yet, and section 5 (coming back) is a plan, not a tested procedure. Both clusters are powered off (`active_cluster = "none"`, PR #113).

**Audience:** whoever shuts this project down, and whoever wants to run it again later.

**Related:** [terraform.md](terraform.md) (roots, state, pipeline), [aws.md](aws.md) §3 (credentials), [security.md](security.md) (where secrets live).

---

## 1. The order

| # | Step | Undo |
|---|---|---|
| 1 | Save what the code can't recreate (§2) | |
| 2 | Close every open pull request that touches `terraform/`, Dependabot's included. Merging one runs `apply` | |
| 3 | `active_cluster = "none"`: both clusters off. **Done 2026-12-16** | set it back |
| 4 | Destroy `aws` (§3) | apply again |
| 5 | Destroy `proxmox` (§3). **This deletes `obs-01` and the raw metrics on it, for good** | apply again, without the old metrics |
| 6 | Remove what was made by hand (§4) | make it again |
| 7 | A few days later: check AWS Billing | |

**Stopping after step 4 is a valid end state.** Nothing costs money on AWS any more, and the VMs that are off only use disk space. Step 5 is needed only to free the host.

## 2. Save first

Everything else is in Git, including the results: every figure in [loadtest.md](loadtest.md), the k6 summaries in `loadtest/results/` and the dashboards. These three are not:

| What | Where it is | How |
|---|---|---|
| **The 7 test images** (image set v2, about 25 MB) | S3 and RustFS, `src/` | `aws s3 sync s3://hybrid-burst-data/src ./hba-source-set-v2`, then compare with the SHA-256 values in `loadtest/source-set/credits-v2.csv` |
| **Local files** | the laptop's clone, untracked | `CLAUDE.md`, `analysis/calibration.ipynb`, `analysis/data/`: commit them or copy them |
| **The measured version** | Git and GHCR | `git tag -a v1.0 -m "As measured for the report" && git push origin v1.0`. Keep the GHCR images: the worker `sha-5de4c05` is the one that was measured |

**The raw metrics on `obs-01` are not kept** (decided 2026-12-16). Without them, the runs can't be opened in Grafana or recomputed with `analysis/run_metrics.py` any more. Anything still wanted from them, such as a graph for the slides, has to be exported before step 5.

## 3. Destroy with the pipeline

Actions → **Teardown** → Run workflow. Once per root, `aws` first:

1. `action: plan`. Read what it would delete.
2. `action: destroy`, tick `saved`, type `destroy-aws` (or `destroy-proxmox`).

The workflow then:

- plans the destroy and applies exactly that plan;
- **disables the pipelines that would recreate everything:** `terraform-aws.yml`, or `terraform-proxmox.yml` and `ansible.yml`;
- fails if anything is left in the state.

**Why Terraform and not a clean-up of the account:** the AWS account also holds other coursework. Terraform deletes only what is in its own state.

**What would have blocked it:** a bucket with objects in it, and an IAM user with a hand-made access key. Both resources have `force_destroy = true`, which must be applied (merged) before the destroy.

**If it fails halfway,** run it again: what is already gone is no longer in the state.

## 4. Remove by hand

Terraform didn't create these, so it doesn't delete them.

| Where | What |
|---|---|
| **AWS, SSM** | `/hba/burst/k3s-token`, `/hba/burst/swarm-join-token`, `/hba/gateway/tailscale-oauth-secret` |
| **AWS, IAM** | the users `tf-aws`, `tf-state-proxmox` and `terraform-ci` with their access keys. **Last:** the pipeline needs the first two. No workflow uses `terraform-ci` any more |
| **AWS, keep** | the bucket `hybrid-burst-tfstate` (under 1 MB, versioned), and everything that isn't this project's: `hw4-tfstate-…`, `cf-templates-…`, the `image-resizer` log group, the default VPC |
| **Tailscale** | devices `hba-aws-gateway` and `ts-gateway`, the auth key, the OAuth client, the grants and auto-approvers for `10.0.20.8/29` and `10.100.0.0/16`, the split DNS entry for `hba.internal` |
| **OPNsense** | the Unbound override `*.hba.internal`, the outbound NAT rule for `10.0.20.2` |
| **Proxmox** | Terraform's API token |
| **GitHub** | the Pi's runner (a public repo with an idle self-hosted runner is a risk for no benefit), then the repository and environment secrets |

Check that nothing is left in AWS:

```sh
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output text
aws ec2 describe-volumes --query 'Volumes[].VolumeId' --output text
aws autoscaling describe-auto-scaling-groups --query 'AutoScalingGroups[].AutoScalingGroupName' --output text
aws ec2 describe-vpcs --filters Name=cidr,Values=10.100.0.0/16 --query 'Vpcs[].VpcId' --output text
```

A terminated instance stays listed for about an hour.

## 5. Coming back

The order matters, because some steps read what an earlier one created.

1. **Credentials.** New access keys for `tf-aws` and `tf-state-proxmox`, a new Proxmox API token, Tailscale auth key, SSH key and `K3S_TOKEN`, all as GitHub secrets (GitHub never shows old values). Register the Pi's runner again.
2. **SSM:** `/hba/gateway/tailscale-oauth-secret` before the gateway's first boot, and `/hba/burst/k3s-token` with the same value as `K3S_TOKEN`.
3. **Re-enable** `terraform-aws.yml`, `terraform-proxmox.yml` and `ansible.yml` in the Actions tab.
4. **AWS:** merge a change under `terraform/aws/`, which runs `apply`. Then create an access key for the new `hba-burst-controller` user and store it in the `proxmox` environment.
5. **Proxmox:** set `active_cluster` to the cluster you want and merge. That creates every VM and runs Ansible.
6. **Data:** upload the 7 images to `src/` in both buckets. Prometheus starts empty.
7. **Tailscale and OPNsense:** approve the routes, switch key expiry off on both gateways, put the DNS override and the NAT rule back.
8. **Swarm only:** a new swarm has a new join token. Put it in `/hba/burst/swarm-join-token`.

**What may no longer work by then:**

- **The Proxmox cloud image** (`20260921`) is downloaded by date, and old builds may be removed from Ubuntu's server. If so, take a newer date in `template.tf`.
- **The AWS AMI** (`20261016`) is marked to be deprecated in October 2028. If it's gone, take a newer one in `burst.tf`.
- **The bucket name `hybrid-burst-data`** is free for anyone once the bucket is deleted. If someone has taken it, change it in `s3.tf`, the `rustfs` role and both `hba.yml` stack files.
- **New software versions mean new measurements.** Don't compare a later run with the figures in the report without repeating the baseline.
