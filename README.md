# Ansible Patching Automation

Automate controlled Linux operating-system patching with Ansible for RHEL-family and Debian/Ubuntu hosts.

> **Project status:** This repository contains playbooks, role templates and a lab runbook. It does not mean any server has been patched. Validate in a disposable lab before using it elsewhere.

## What this project demonstrates

- Inventory-driven Linux fleet management.
- Pre-patch readiness checks and disk-space validation.
- RHEL-family patching with DNF (optionally security updates only).
- Debian/Ubuntu patching with APT.
- Rolling execution with `serial: 1`.
- Explicit approval before an automated reboot.
- Post-patch service, filesystem and kernel checks.
- Ansible Vault guidance and safe change-control practices.

## Architecture

```text
Administrator / Ansible Control Node
        |
        | SSH (key-based; least privilege + sudo)
        v
  Inventory: DEV -> QA -> PROD
        |
        v
  Pre-check playbook
        |
        v
  Approved patch playbook (one host at a time)
        |
        +--> RHEL: DNF
        +--> Debian/Ubuntu: APT
        |
        v
  Optional approved reboot
        |
        v
  Post-patch validation + change evidence
```

## Repository layout

```text
.
├── ansible.cfg
├── inventory/hosts.ini
├── group_vars/all.yml
├── playbooks/
│   ├── precheck.yml
│   ├── patch.yml
│   └── postcheck.yml
├── roles/os_patching/tasks/main.yml
├── docs/STEP-BY-STEP-GUIDE.md
├── requirements.yml
└── .gitignore
```

## Quick start

1. Install Ansible on a supported Linux control node.
2. Clone this repository and update `inventory/hosts.ini` with lab hosts.
3. Configure SSH key access and sudo privileges.
4. Run syntax and connectivity checks.
5. Run prechecks against one DEV host.
6. Review the proposed package changes in check mode.
7. Obtain change approval, then run the patch playbook against DEV only.
8. Run postchecks and obtain application-owner sign-off before promoting to QA/PROD.

Detailed commands, examples and troubleshooting are in [docs/STEP-BY-STEP-GUIDE.md](docs/STEP-BY-STEP-GUIDE.md).

## Safety defaults

- Inventory examples use reserved `.invalid` hostnames; replace them with your own lab hosts.
- Patch playbook defaults to `patching_enabled: false`; explicitly enable it for an approved run.
- Reboot defaults to disabled and requires `patch_reboot_approved: true`.
- Rolling execution uses one host at a time.
- Do not commit private keys, passwords, Vault passwords, production inventories or generated reports.
- Test first on non-production systems and take verified backups/snapshots.

## Supported scope

The role is intended for RHEL-compatible distributions using DNF and Debian/Ubuntu using APT. Validate package-manager behavior against your distribution and Ansible version. Windows patching is out of scope.

## License

Add a license file if you choose to distribute this project under a specific open-source license.
