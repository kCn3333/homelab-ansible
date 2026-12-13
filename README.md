# Homelab Ansible

Public Ansible playbooks for K3s lifecycle and Debian host maintenance. Real
inventory, addresses, credentials and environment-specific policy stay in
private Semaphore inventory and Key Store.

## Layout

- [`cluster/`](cluster/README.md): K3s health, UFW, Wake-on-LAN and shutdown;
- [`homelab/`](homelab/README.md): host audits, APT updates and approved reboot;
- [`scripts/`](scripts/): host onboarding and public-tree validation;
- [`docs/`](docs/): operational requirements.

## Safety rules

- `ansible.cfg` has no default inventory; select the private inventory explicitly.
- SSH host-key checking is enabled.
- Standard APT maintenance runs serially. Automatic maintenance processes
  `update_automatic` hosts in batches of two. Each host advances independently.
- Automatic reboot requires membership in `reboot_approved`, a pending reboot
  marker and healthy systemd. Manual reboot also requires one explicitly
  selected host and a matching target variable.
- K3s power playbooks require the complete cluster without `--limit`.
- K3s shutdown requires two confirmations and checks Node and Longhorn state.
- UFW rules use private inventory values and preserve unrelated rules and
  default policies.

## Validation

```sh
ansible-galaxy collection install -r collections/requirements.yml
bash -n scripts/*.sh tests/*.sh
python3 tests/test-cluster-scripts.py
python3 tests/test-k3s-lifecycle.py
scripts/scan-public-tree.py scripts tests cluster docs .github README.md homelab/README.md
git diff --check
```

Use a temporary inventory with fictional hosts for `ansible-playbook
--syntax-check`. Do not commit inventory files.
