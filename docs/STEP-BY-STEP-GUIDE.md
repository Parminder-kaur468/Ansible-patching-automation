# Step-by-Step Guide: Ansible Linux Patching Automation

This guide builds and runs a controlled patching workflow for RHEL-compatible and Debian/Ubuntu Linux servers. Commands are examples for a disposable lab. Adapt package names, access methods and maintenance procedures to your distribution.

> **Important:** Do not run patching against production until the playbooks have been reviewed, tested in DEV, backed up, approved through change management and validated by application owners. This repository is automation code, not evidence that any server was patched.

## Table of contents

1. Architecture and workflow
2. Prerequisites
3. Prepare the Ansible control node
4. Clone the repository
5. Configure managed Linux hosts
6. Configure inventory and variables
7. Validate connectivity
8. Run pre-patch checks
9. Preview package changes
10. Execute patching in DEV
11. Reboot approval and handling
12. Post-patch validation
13. Promote through QA and PROD
14. Schedule recurring patching
15. Troubleshooting
16. Security best practices
17. Rollback and recovery
18. Cleanup

## 1. Architecture and workflow

The Ansible control node connects to Linux servers over SSH. Ansible gathers facts, checks OS family and root filesystem capacity, then uses DNF or APT to apply updates. Hosts are processed one at a time by default. Reboots are disabled unless explicitly approved.

```text
Control Node -> SSH -> DEV -> QA -> PROD
                         |
                    Pre-checks
                         |
                  Change approval
                         |
                  DNF / APT updates
                         |
                Approved reboot (optional)
                         |
                 Post-patch checks
                         |
                 Owner sign-off
```

## 2. Prerequisites

- One Linux control node (RHEL, Rocky Linux, AlmaLinux, Ubuntu or another supported Ansible platform).
- Python 3 and Ansible Core on the control node.
- One or more disposable Linux test VMs/servers reachable over SSH.
- A dedicated automation account on managed hosts.
- SSH public-key authentication and approved sudo access.
- A maintenance window and verified backup/snapshot before patching.

Check the control node:
    
    cat /etc/os-release
    python3 --version
    ssh -V
    git --version

Managed nodes must have Python 3 available for most Ansible modules. Verify:
    
    ssh ansible@dev-rhel-01.example.invalid 'python3 --version'

Replace example.invalid hostnames with your own lab hostnames.

## 3. Prepare the Ansible control node

### RHEL / Rocky / AlmaLinux

    sudo dnf install -y python3 python3-pip git openssh-clients
    python3 -m pip --version

Install Ansible Core using your organization's supported package source. On systems where the distribution package is available:
    
    sudo dnf install -y ansible-core
    ansible --version

### Ubuntu / Debian

    sudo apt update
    sudo apt install -y python3 python3-pip git openssh-client
    sudo apt install -y ansible
    ansible --version

If the distribution package is too old, use the official Ansible installation documentation and a Python virtual environment rather than mixing system Python packages.

Optional isolated Python environment:
    
    python3 -m venv ~/ansible-venv
    source ~/ansible-venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install ansible
    ansible --version

## 4. Clone and inspect the repository

    git clone https://github.com/Parminder-kaur468/Ansible-patching-automation.git
    cd Ansible-patching-automation
    find . -maxdepth 4 -type f -print | sort

Check the configuration and playbooks:
    
    cat ansible.cfg
    cat inventory/hosts.ini
    cat group_vars/all.yml
    sed -n '1,260p' playbooks/patch.yml

## 5. Configure managed Linux hosts

Create a dedicated automation account on each lab host using your approved server build process. Example commands run locally on a disposable RHEL-family managed host:
    
    sudo useradd --create-home --shell /bin/bash ansible
    sudo install -d -m 700 -o ansible -g ansible /home/ansible/.ssh

On the control node, create a dedicated SSH key:
    
    ssh-keygen -t ed25519 -f ~/.ssh/ansible_patching -C "ansible-patching-lab"

Copy the public key to the managed host using your approved method. If ssh-copy-id is available:
    
    ssh-copy-id -i ~/.ssh/ansible_patching.pub ansible@dev-rhel-01.example.invalid

Test access:
    
    ssh -i ~/.ssh/ansible_patching ansible@dev-rhel-01.example.invalid

Configure sudo access according to organizational policy. For a lab only, a sudoers drop-in can be created with visudo:
    
    sudo visudo -f /etc/sudoers.d/ansible

Example lab entry:
    
    ansible ALL=(ALL) NOPASSWD: ALL

This grants broad privilege and is not a recommended production policy. Production should use an approved least-privilege privilege-escalation design. Validate syntax:
    
    sudo visudo -c

Never copy private keys or sudo passwords into this repository.

## 6. Configure inventory and variables

Edit inventory:
    
    nano inventory/hosts.ini

Example:
    
    [dev]
    dev-rhel-01.lab.example ansible_user=ansible ansible_ssh_private_key_file=~/.ssh/ansible_patching
    dev-ubuntu-01.lab.example ansible_user=ansible ansible_ssh_private_key_file=~/.ssh/ansible_patching

    [qa]
    qa-rhel-01.lab.example ansible_user=ansible ansible_ssh_private_key_file=~/.ssh/ansible_patching

    [prod]
    prod-rhel-01.lab.example ansible_user=ansible ansible_ssh_private_key_file=~/.ssh/ansible_patching

    [linux:children]
    dev
    qa
    prod

Use real lab DNS names/IP addresses only in your private working copy. Do not commit internal production inventory.

Review group_vars/all.yml:
    
    cat group_vars/all.yml

Defaults:
- `patching_enabled: false` — prevents accidental package changes.
- `patch_security_only: true` — asks DNF to limit RHEL updates to security errata.
- `patch_reboot_approved: false` — no automated reboot by default.
- `min_root_free_mb: 1024` — minimum free space required on root.
- `patch_serial: 1` — one host per batch.

## 7. Validate Ansible and connectivity

Check inventory parsing:
    
    ansible-inventory --graph
    ansible-inventory --list

Check syntax:
    
    ansible-playbook playbooks/precheck.yml --syntax-check
    ansible-playbook playbooks/patch.yml --syntax-check
    ansible-playbook playbooks/postcheck.yml --syntax-check

Ping DEV hosts:
    
    ansible dev -m ping
    ansible dev -m command -a 'hostnamectl'
    ansible dev -b -m command -a 'id'

If SSH key is not loaded or configured in inventory, specify it:
    
    ansible dev --private-key ~/.ssh/ansible_patching -m ping

Do not disable SSH host-key checking as a routine workaround. Correctly validate and populate known_hosts.

## 8. Run pre-patch checks

Start with one disposable DEV host:
    
    ansible-playbook playbooks/precheck.yml --limit dev-rhel-01.lab.example

Expected checks:
- OS family is RedHat or Debian.
- Root filesystem free space meets the configured minimum.
- DNF or APT is available.
- Ansible can gather facts and execute privileged read-only checks.

If a check fails, stop and resolve the issue before patching.

## 9. Preview package changes

Use Ansible check mode for a preview:
    
    ansible-playbook playbooks/patch.yml --limit dev-rhel-01.lab.example --check -e patching_enabled=true

Check mode is a simulation, not a guarantee that every package transaction will complete successfully. Review the package changes and maintenance impact with the system owner.

For a direct read-only package review on RHEL:
    
    sudo dnf check-update
    sudo dnf updateinfo list security

For Debian/Ubuntu:
    
    sudo apt update
    apt list --upgradable

## 10. Execute patching in DEV

Before execution:
1. Confirm change ticket and maintenance window.
2. Verify a recent backup/snapshot and recovery path.
3. Confirm application owner and monitoring coverage.
4. Review package list, kernel changes and known application dependencies.
5. Start with one DEV host.

Run:
    
    ansible-playbook playbooks/patch.yml --limit dev-rhel-01.lab.example -e patching_enabled=true

If the sudo account requires a password, add:
    
    --ask-become-pass

For all DEV hosts after the first host is successful:
    
    ansible-playbook playbooks/patch.yml --limit dev -e patching_enabled=true

The play uses `serial: 1`, so only one host is patched at a time. Do not run QA or PROD until DEV validation is complete.

### Apply all available updates instead of security-only updates

For RHEL-family hosts, set:
    
    ansible-playbook playbooks/patch.yml --limit dev -e patching_enabled=true -e patch_security_only=false

The Debian/Ubuntu task uses APT safe-upgrade behavior. Review distribution-specific update semantics before using this in a managed fleet.

## 11. Reboot approval and handling

The playbook does not reboot by default. Determine reboot requirements using your distribution's supported method and application runbook. After explicit change approval, run:
    
    ansible-playbook playbooks/patch.yml --limit dev-rhel-01.lab.example -e patching_enabled=true -e patch_reboot_approved=true

The automation reboots only when it detects a reboot marker/condition and the approval variable is true. RHEL reboot detection depends on the `needs-restarting` utility being installed and available. Verify the result manually if that utility is absent.

Never reboot a production database, cluster member or application node without checking quorum, failover, service dependencies and the approved sequence.

## 12. Run post-patch validation

    ansible-playbook playbooks/postcheck.yml --limit dev-rhel-01.lab.example
    ansible dev -m command -a 'uname -r'
    ansible dev -m command -a 'df -h /'
    ansible dev -m command -a 'uptime'
    ansible dev -b -m command -a 'systemctl --failed --no-legend'

Review:
- Running kernel and whether a reboot is still pending.
- Failed systemd services.
- Root filesystem capacity.
- Application health checks, endpoints, database connections and scheduled jobs.
- Monitoring/alert status and application-owner sign-off.

The playbook flags failed systemd services; it cannot replace workload-specific application validation.

## 13. Promote through QA and PROD

After DEV is accepted:
    
    ansible-playbook playbooks/precheck.yml --limit qa
    ansible-playbook playbooks/patch.yml --limit qa -e patching_enabled=true
    ansible-playbook playbooks/postcheck.yml --limit qa

Obtain QA sign-off and a separate production change approval. For PROD, start with one host:
    
    ansible-playbook playbooks/precheck.yml --limit prod
    ansible-playbook playbooks/patch.yml --limit prod --limit prod-rhel-01.lab.example -e patching_enabled=true
    ansible-playbook playbooks/postcheck.yml --limit prod

Use the actual host/group names in your inventory. Confirm cluster and application failover procedures before changing production nodes.

## 14. Schedule recurring patching

Use an enterprise scheduler or Ansible Automation Platform/AWX with:
- A protected project and inventory.
- Credentials stored in the platform credential store.
- RBAC and approval gates.
- Job templates scoped by environment.
- Notifications and retained job output.
- Separate DEV, QA and PROD schedules.
- Change-ticket integration.

Do not schedule unattended production patching until approvals, exclusions, reboot windows and recovery procedures are defined.

## 15. Troubleshooting

### SSH unreachable
    
    ssh -vvv -i ~/.ssh/ansible_patching ansible@HOST
    ansible HOST -m ping -vvvv

Check DNS, route, firewall, port 22, key permissions and authorized_keys.

### Sudo failure
    
    ssh ansible@HOST 'sudo -v'
    sudo visudo -c

Use `--ask-become-pass` if password-based sudo is approved.

### Python interpreter missing
    
    ssh ansible@HOST 'command -v python3'
    
Install Python 3 using the approved host bootstrap method. Some minimal systems require a one-time raw bootstrap task.

### DNF repository or metadata errors
    
    sudo dnf repolist
    sudo dnf clean metadata
    sudo dnf makecache
    sudo dnf history

Check Satellite/content access, subscription state, proxy and repository availability.

### APT lock or repository errors
    
    sudo apt update
    sudo dpkg --audit
    sudo apt-get -f install

Do not delete lock files while package-management processes are running.

### Playbook syntax or variable errors
    
    ansible --version
    ansible-inventory --graph
    ansible-playbook playbooks/patch.yml --syntax-check
    ansible-playbook playbooks/patch.yml -vvv

Review the first failing task and correct the underlying issue; do not suppress failures to make a run appear successful.

## 16. Security best practices

- Use a dedicated automation identity and SSH keys.
- Keep SSH host-key checking enabled.
- Use Ansible Vault for secrets:
    
      ansible-vault create group_vars/vault.yml
      ansible-vault edit group_vars/vault.yml
      ansible-playbook playbooks/patch.yml --ask-vault-pass

- Never commit Vault passwords, private keys or unencrypted secrets.
- Restrict sudo and network access.
- Protect inventories and logs containing hostnames or internal details.
- Use change approval, backups, maintenance windows and serial execution.
- Pin and review Ansible collections/roles if third-party dependencies are introduced.

## 17. Rollback and recovery

Operating-system package rollback is not universally safe. Before patching, ensure tested backups/snapshots and a documented restore process. Record installed package versions and change evidence. If an update causes an issue:
1. Stop further rollout.
2. Notify the incident/change owner.
3. Preserve logs and package transaction history.
4. Follow the vendor-supported restore or package downgrade procedure for that OS/application.
5. Validate service and data integrity.
6. Resume rollout only after approval.

Useful commands:
    
    # RHEL-family
    sudo dnf history
    sudo dnf history info last

    # Debian-family
    sudo less /var/log/apt/history.log
    sudo less /var/log/dpkg.log

Do not assume a package downgrade reverses configuration or database changes.

## 18. Cleanup

This project does not create cloud infrastructure. Remove only lab inventory entries and lab credentials that are no longer required. Deactivate a virtual environment if used:
    
    deactivate

Check repository changes before committing:
    
    git status --short
    git diff --check
    git diff

Never commit private inventory, SSH keys, passwords, Vault password files, generated logs or production reports.

## Completion checklist

- [ ] Ansible installed and version recorded.
- [ ] Lab inventory configured privately.
- [ ] SSH and sudo connectivity verified.
- [ ] All playbooks pass syntax check.
- [ ] Prechecks pass on one DEV host.
- [ ] Package preview reviewed.
- [ ] Backup and change approval confirmed.
- [ ] DEV patch run completed and evidence retained.
- [ ] Post-patch and application checks passed.
- [ ] QA/PROD rollout separately approved.
