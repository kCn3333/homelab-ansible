# Homelab maintenance playbooks

This directory contains reusable audits for systems outside the K3s cluster.
It does not include real inventory or environment-specific host policy.

## Inventory groups

The private Semaphore `static-yaml` inventory may use these abstract groups:

- `homelab_managed`: required parent group containing every host selected for
  the general homelab audit playbooks;
- `update_standard`: explicit safety gate for systems eligible for the shared
  APT maintenance policy;
- `update_automatic`: explicit safety gate for systems eligible for automatic
  distribution upgrades and cleanup;
- `reboot_approved`: hosts approved for a pending reboot during automatic
  maintenance or through the manual reboot playbook;
- `controllers`: appliance-like service controllers;
- `edge`: DNS, proxy, load-balancer, or public-facing systems;
- `infrastructure`: supporting compute, backup, and monitoring systems;
- `lab`: experimental or special-purpose systems;
- `docker_hosts`: systems intended for Docker-specific automation;
- `ssh_bootstrap_required`: systems whose current SSH access is not ready or
  not yet verified.

Groups may overlap. Membership never grants permission to mutate a system by
itself. Host addresses, aliases, users, ports, credentials, and privilege
settings remain private in Semaphore.

The audit playbooks target `homelab_managed` within the explicitly selected
Homelab Maintenance inventory. The APT playbooks target only
`update_standard`; a host must be assigned to that group explicitly. Because
the repository has no default inventory, the playbooks cannot implicitly cross
into the separate cluster project.

## Playbooks

- `playbooks/audit/connectivity.yml`: checks Ansible connectivity.
- `playbooks/audit/preflight.yml`: reports operating system, kernel, root disk
  availability, memory, reboot-required state, available APT updates on Debian
  family systems, and Docker/Python-independent system facts without changing
  the host.
- `playbooks/audit/notification-test.yml`: sends a local test notification
  using secret environment variables without exposing their values.
- `playbooks/maintenance/apt-preview.yml`: reads held packages and reboot state,
  simulates `apt-get --no-remove upgrade`, and fails if the simulation fails or
  proposes a removal. It does not refresh the APT cache or change the host.
- `playbooks/maintenance/apt-upgrade.yml`: refreshes the APT cache, repeats the
  no-removal simulation as a safety gate, and installs a safe upgrade while
  preserving held packages and existing configuration files. After a successful
  run, a final table lists each selected host's result, package upgrade status,
  reboot requirement, and remaining safe-upgrade candidates. The table respects
  `--limit`; cache refreshes alone do not count as package upgrades. The playbook
  still stops immediately on an error before reaching the final summary.
- `playbooks/maintenance/apt-automatic.yml`: processes selected `update_automatic`
  hosts in batches of two, performs an APT distribution upgrade,
  removes obsolete packages with purge, runs autoclean and clean, and fails if
  maintenance introduces a new failed systemd unit. After reloading systemd,
  it clears only orphaned failed entries whose unit files are no longer present.
  Failed units that already existed before maintenance are reported but do not
  incorrectly mark the APT run as failed. A final table lists each selected host,
  maintenance result, whether APT upgraded packages (`UPDATED` or `UP TO DATE`),
  and the reboot outcome (`REBOOTED`, `PENDING`, or `NOT REQUIRED`). Unavailable results are
  marked `UNKNOWN`; cache refreshes and cleanup alone do not count as upgrades.
- `playbooks/maintenance/reboot-required.yml`: reboots exactly one manually
  approved host from `reboot_approved`, then validates the reboot-required
  marker and failed systemd units after SSH connectivity returns.

Run `apt-preview.yml` first and review its result before running
`apt-upgrade.yml`. Both playbooks process one `update_standard` host at a time.
Autoremove and automatic reboot are disabled. Package installation scripts may
nevertheless restart individual services associated with updated packages; the
playbook does not add any host or service restart handlers.

During automatic maintenance each host advances independently within its batch.
The next batch starts when both hosts finish. A host that is unreachable at
initial fact gathering is marked `SKIPPED`. After a successful upgrade and
systemd checks, a pending reboot triggers an automatic restart only for members
of `reboot_approved`. Membership grants approval on every run.

Both reboot workflows require healthy systemd before the restart. After SSH
returns they verify that the reboot marker has cleared and systemd is healthy.
Automatic maintenance sends one ntfy report after all batches, before marking
any maintenance failures. It counts hosts with package upgrades, initially
unreachable hosts and verified reboots across the selected inventory. The report
names hosts with pending reboots, failed or incomplete maintenance and
pre-existing failed systemd units. The standalone reboot playbook sends its
own final success or failure notification.
Notifications use `MAINTENANCE_NTFY_URL` and `MAINTENANCE_NTFY_TOKEN` from
the Semaphore secret environment.

The standalone reboot playbook additionally requires the operator to limit
execution to exactly one approved host and supply a matching `reboot_target`.

For an abstract host selected from private inventory, an invocation is:

```text
ansible-playbook homelab/playbooks/maintenance/reboot-required.yml --limit host1 -e reboot_target=host1
```

Do not initially place a relay host in `reboot_approved`: its return path may
depend on WireGuard and require the cloud operator console if connectivity does
not recover. Proxmox, PBS, and other infrastructure hosts also require a
separate approval decision before group membership. The group and all real host
identities exist only in private Semaphore inventory.

Real inventory, host data, connection settings, and credentials remain only in
Semaphore. Do not add an inventory file to this repository. General shutdown,
security policy, SSH changes, and unrelated cleanup are not included.

## Optional onboarding

Optional public scripts can audit and prepare a new Debian-family host and
manage a verified known-hosts entry without discovering host keys over the
network. The process remains deliberately two-channel: inventory and secrets
stay private in Semaphore, and host identity is verified through a trusted
console. Follow [`docs/host-onboarding.md`](../docs/host-onboarding.md).

For a Docker host running the automation controller itself, use
[local APT maintenance with systemd](../docs/local-apt-maintenance.md) outside
the controller container and exclude that host from Semaphore APT runs using
group membership or a template/run limit.
