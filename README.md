# GitHub → AWX → vCenter → Linux LVM/XFS Storage Automation

## Lab target

- AWX: `awx.alclabs.in` / `192.168.1.60`
- vCenter: `vcenter.alclabs.in` / `192.168.1.25`
- Datacenter: `blr01`
- Datastore: `fnx-ds01`
- vCenter VM: `Santosh`
- Linux guest: `santosh` / `192.168.1.31`
- Added virtual disk: 10 GiB thick
- Linux VG: `monitor_vg`
- Linux LV: `monitor_lv`, 8 GiB
- Filesystem: XFS
- Mount: `/log_monitor`

> This project is an initial lab implementation. Test against a snapshot/clone first. The VMware role deliberately checks the selected SCSI slot before creating a disk. Confirm the chosen controller/unit is free before the first run. Linux disk selection defaults to `/dev/sdb` only as a starting value; verify it on the target and override it in AWX if the guest uses another device name. The play refuses to proceed when the target disk size is unexpected or has unrecognized signatures.

## Repository structure

```text
.github/workflows/ansible-ci.yml
inventories/production/hosts.yml
playbooks/provision_storage.yml
roles/vcenter_disk/{defaults,tasks}/main.yml
roles/linux_storage/{defaults,tasks}/main.yml
requirements.yml
execution-environment/
```

## 1. Prepare the GitHub repository

1. Create a **public** repository, for example `awx-vcenter-storage-cicd`.
2. Upload/commit this project to the repository's `main` branch.
3. Enable GitHub Actions and require the `Ansible CI Validation` check before merging pull requests.
4. Protect `main` so deployment code is reviewed and CI passes before merge.

CI currently validates YAML, installs pinned Ansible collections, syntax-checks the playbook, and runs ansible-lint. It does not connect to vCenter or Linux.

## 2. Prepare AWX Project and credentials

Create an AWX Project pointed at the repository HTTPS clone URL. Set SCM branch to `main` and enable **Update Revision on Launch** / SCM update on launch if available in your AWX version.

Create credentials in AWX rather than committing passwords:

- **Machine credential**: Linux SSH user `ansible`, SSH private key, and privilege escalation (sudo) settings.
- **vCenter credential**: store username/password in AWX custom credential or encrypted Ansible Vault variables. The play expects `vcenter_username` and `vcenter_password` at runtime.

Use a dedicated least-privilege vCenter account. Do not use the lab `devops` account/password in a public repository or workflow logs. Rotate any credentials that have been shared in chat or committed.

## 3. Linux target device discovery

Before running the job, SSH to `192.168.1.31` and check:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
findmnt /
```

After vCenter attaches the new disk, verify which device it appears as. Set `linux_storage_device` in AWX Job Template extra variables to the correct dedicated disk, e.g. `/dev/sdb` only if confirmed. Never guess this path on a production server.

## 4. Validate from AWX

Create an Inventory using `inventories/production/hosts.yml`, or create a matching AWX inventory/host. Create a Job Template:

- Name: `Provision Santosh Log Monitor Storage`
- Project: your GitHub project
- Playbook: `playbooks/provision_storage.yml`
- Inventory: Linux target inventory
- Machine credential: SSH key for `ansible` with sudo
- Extra variables: `linux_storage_device: /dev/sdb` (set to the confirmed device)
- vCenter username/password: inject from AWX credential or Vault; never plaintext in repo
- Enable **Prompt on Launch** for the vCenter secret only if you prefer manual input; for unattended runs use a protected AWX credential/Vault setup.

First run should be supervised. Confirm the VM disk appears in vCenter and the guest disk maps to the selected Linux device before allowing the Linux role to initialize it.

## 5. AWX GitHub webhook trigger

After a successful manual AWX test, enable the Job Template's webhook service as GitHub. AWX generates a Webhook URL and Webhook Key. In GitHub repository Settings → Webhooks → Add webhook:

- Payload URL: AWX-generated webhook URL
- Content type: `application/json`
- Secret: AWX-generated webhook key
- SSL verification: enabled
- Event: Push (restrict deployments to pushes/merges on `main`)

AWX webhook URL is template-specific; copy the exact URL from AWX UI/API rather than inventing the endpoint. GitHub must reach AWX over HTTPS from the public internet. Your local hosts-file mappings do not exist on GitHub's cloud servers.

## 6. No-DNS networking options

You said you do not have DNS and resolve `awx.alclabs.in` and `vcenter.alclabs.in` through hosts files.

For a direct GitHub webhook, a public static WAN IP and router NAT can route TCP/443 to AWX (`192.168.1.60`), but ensure:

- HTTPS is terminated by a reverse proxy or correctly configured AWX ingress.
- The certificate matches the public URL used by GitHub. A private/self-signed certificate will fail GitHub's default SSL verification.
- The router/firewall exposes only required HTTPS service; do not expose AWX's internal services or vCenter.
- Keep AWX patched, use strong authentication, limit accounts/permissions, and use the webhook key as a secret.

A more secure alternative is a **lab-hosted GitHub Actions runner** that makes outbound connections to GitHub and calls AWX/vCenter on the LAN, avoiding inbound AWX exposure. For a public repository, configure the runner/workflow so untrusted fork pull requests never execute deployment steps or access secrets; deploy only from protected `main` after CI passes.

## 7. Custom Execution Environment

The VMware API modules run inside AWX's execution environment and need `community.vmware` plus Python dependencies such as `pyvmomi`. Use the files under `execution-environment/` as the build definition.

On a Linux build host with Podman or Docker and `ansible-builder` installed:

```bash
cd execution-environment
ansible-builder build --container-runtime podman --tag localhost/awx-vcenter-ee:1.0
```

Push the image to a registry AWX can pull from, then add it under AWX → Execution Environments. Select it on the Job Template. See AWX EE docs: https://docs.ansible.com/projects/awx/en/24.6.1/userguide/execution_environments.html

## 8. Hosts-file resolution

On AWX host, ensure its resolver has entries for the lab services if the job EE uses those names:

```text
192.168.1.25 vcenter.alclabs.in
192.168.1.60 awx.alclabs.in
```

If EE container DNS does not inherit host `/etc/hosts`, configure the EE/runner networking or use a trusted CA and correct hostname mapping in the container. Do not permanently disable certificate validation to work around name/certificate problems.

## 9. Test and verification

After job completion on Linux:

```bash
lsblk -f
pvs
vgs
lvs
findmnt /log_monitor
df -hT /log_monitor
```

Expected: a dedicated ~10 GiB disk PV in `monitor_vg`, an 8 GiB `monitor_lv`, XFS, mounted persistently at `/log_monitor`.

## Safety and limitations

- Never add disk removal (`state: absent`) to this workflow.
- Do not hardcode passwords, webhook keys, private keys, or Vault passwords in Git.
- VMware disk changes are infrastructure mutations. Use review, protected main, and a supervised first run.
- The Linux role intentionally fails when it detects unknown existing disk signatures. If reruns or migration expose an existing PV outside the expected VG, inspect it manually before changing the guard.
- Pin GitHub Actions to full commit SHAs for hardened production workflows; the starter workflow uses major-version tags for readability.
