# ansible-server-hardening

An Ansible role that brings Ubuntu servers to a secure baseline in one run: locked-down SSH, a deny-by-default firewall, brute-force protection, kernel hardening, audit logging and automatic security updates. CI applies it to real Ubuntu 22.04 and 24.04 machines, proves a second run changes nothing, and then checks that every setting is actually in effect.

**Stack:** Ansible · Ubuntu 22.04 / 24.04 · ufw · fail2ban · auditd · unattended-upgrades · ansible-lint · yamllint · GitHub Actions

## What the role does

| Area | Settings |
|---|---|
| **SSH** | Root login off, password and keyboard-interactive login off (keys only), 3 auth tries, no X11/agent/TCP forwarding, idle timeout, verbose logging, optional `AllowGroups`. Every change is validated with `sshd -t` before sshd restarts, so a typo can't lock you out |
| **Accounts** | Admin users with SSH keys only (no passwords), password ageing defaults in `login.defs` |
| **Firewall** | ufw denies all inbound traffic except rate-limited SSH and any ports you list |
| **fail2ban** | SSH jail on the systemd journal: 5 failures in 10 minutes means a 1-hour ban |
| **Kernel** | No ICMP redirects or source routing, reverse-path filtering, SYN cookies, kernel pointer and dmesg restrictions, no core dumps from setuid programs, protected links |
| **Filesystems** | Blocks kernel modules for filesystems servers never use (cramfs, hfs and others) |
| **Audit** | auditd records changes to users, groups, sudoers and SSH config, every use of sudo and su, and kernel module loading |
| **Updates** | Daily automatic security updates, with optional scheduled reboots |

Every value is a role variable with a safe default; see [`defaults/main.yml`](roles/baseline_hardening/defaults/main.yml).

## Use it

```bash
pip install ansible
ansible-galaxy collection install -r requirements.yml
cp inventory/hosts.example.yml inventory/hosts.yml    # add your servers and SSH keys
ansible-playbook site.yml --check --diff              # preview the changes
ansible-playbook site.yml                             # apply
ansible-playbook verify.yml                           # confirm everything is in effect
```

> **Before you apply:** password login is turned off. Make sure your SSH key is in `baseline_hardening_admin_users` (or already in `authorized_keys`) and test from a second session.

## CI

| Job | What it proves |
|---|---|
| `lint` | yamllint, ansible-lint on its strictest (`production`) profile, and a playbook syntax check |
| `apply` (Ubuntu 22.04 and 24.04) | Hardens the GitHub runner VM itself, runs the role a second time and fails if anything changes (idempotence), then runs `verify.yml` |

`verify.yml` checks live state, not files: the effective sshd config from `sshd -T`, live kernel values from `sysctl`, `ufw status`, the fail2ban jail, and the audit rules loaded in the kernel.

## Layout

```
site.yml                         apply the role to all hosts
verify.yml                       assert the hardening is live
roles/baseline_hardening/
  defaults/main.yml              every setting, documented
  tasks/                         packages, accounts, ssh, sysctl, firewall, fail2ban, auditd, updates
  templates/                     sshd drop-in, fail2ban jail, audit rules, apt periodic config
  handlers/main.yml              restart ssh / fail2ban, reload audit rules
inventory/hosts.example.yml      example web + bastion inventory
ci/inventory.yml                 local-connection inventory used by CI
```
