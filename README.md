# Hermes Agent Platform

[![CI](https://github.com/romanchernukha8-ctrl/hermes-agent-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/romanchernukha8-ctrl/hermes-agent-platform/actions/workflows/ci.yml)
[![CD](https://github.com/romanchernukha8-ctrl/hermes-agent-platform/actions/workflows/cd.yml/badge.svg)](https://github.com/romanchernukha8-ctrl/hermes-agent-platform/actions/workflows/cd.yml)

Self-hosted AI agent ([Hermes Agent](https://hermes-agent.nousresearch.com/) by Nous Research) with a Telegram interface, running in production on a cloud VPS. A fresh Ubuntu server is provisioned, the bot is deployed, and monitoring with Telegram alerts and daily backups are set up with one Ansible command. Every change is validated by CI before it can reach `main`, and every merge to `main` is deployed to production automatically by CD.

The goal of this project is the infrastructure around the agent: secure provisioning, secrets management, version pinning, monitoring and alerting, tested backups, CI/CD and automated dependency updates.

## Architecture

```
Workstation (git repo)
     │ pull request
     ▼
GitHub Actions CI ──► merge to main ──► GitHub Actions CD
(lint · promtool · Trivy)                (environment "production")
Dependabot (update PRs)                        │ ansible-playbook over SSH
                                               ▼
                                   Production: netcup VPS, Ubuntu 24.04
                                   ├── ufw · SSH hardening · fail2ban
                                   ├── cron: hermes-backup ──► /var/backups/hermes
                                   └── Docker
                                        ├── Hermes Agent ──► OpenRouter (LLM)
                                        │        ▲
Telegram  ◄──►  Telegram Bot API  ◄─────┤────────┘
                                        │
                                        └── Monitoring stack
                                             ├── Prometheus ◄── node-exporter, cAdvisor
                                             ├── Loki ◄── Grafana Alloy (container logs)
                                             ├── Grafana (dashboards, via SSH tunnel)
                                             └── Alertmanager ──► Telegram alerts

Staging: Multipass VM on the workstation, same playbook, deployed manually
```

- **Hermes Agent** runs in a container in gateway mode (Telegram polling).
- **LLM:** OpenRouter free models: `nvidia/nemotron-3.5-lightning` for chat, `nvidia/nemotron-3.5-super-vl` for images.
- **Access control:** the bot answers only allowed Telegram user IDs.

## Stack

Ubuntu 24.04 · netcup VPS · Multipass · Ansible · Ansible Vault · Docker · Docker Compose · ufw · fail2ban · Hermes Agent v0.23.6 · OpenRouter · Telegram Bot API · Prometheus · Grafana · Loki · Grafana Alloy · Alertmanager · cAdvisor · node-exporter · Bash · cron · GitHub Actions · GitHub Environments · yamllint · ansible-lint · Trivy · Dependabot

## Project structure

```
.
├── .github/
│   ├── workflows/ci.yml        # CI pipeline
│   ├── workflows/cd.yml        # CD: deploy to production after CI on main
│   └── dependabot.yml          # weekly update PRs for Actions and the Hermes image
├── .yamllint                   # YAML lint rules
├── docker-compose.yml          # Hermes service, pinned image, resource limits
└── ansible/
    ├── ansible.cfg             # default inventory: staging
    ├── .ansible-lint           # ansible-lint exclusions
    ├── requirements.yml        # Ansible collections
    ├── inventories/
    │   ├── staging.ini         # Multipass VM
    │   └── production.ini      # netcup VPS
    ├── playbook.yml
    ├── group_vars/hermes/
    │   └── vault.yml           # encrypted secrets (Ansible Vault)
    └── roles/
        ├── common/             # system update, base packages, timezone
        ├── security/           # ufw, SSH hardening, fail2ban
        ├── docker/             # Docker Engine + Compose from official repo
        ├── hermes/             # config, secrets (.env from Vault), compose up
        ├── monitoring/         # Prometheus, Grafana, Loki, Alloy, Alertmanager
        └── backup/             # backup/restore scripts, cron, backup metrics
```

## Environments

| | Staging | Production |
|---|---|---|
| Host | Multipass VM on the workstation (2 vCPU, 4 GB) | netcup VPS 500 G12.5 (2 vCPU KVM, 4 GB, 64 GB SSD) |
| Inventory | `inventories/staging.ini` (default) | `inventories/production.ini` (explicit `-i`) |
| Deploy | manual `ansible-playbook` | automatic CD after merge to `main` |
| Purpose | test updates before merge | runs the bot 24/7 |

Both inventories use the same `hermes` group, so roles, variables and Vault secrets are shared. Staging is the default inventory, so production is never deployed by accident.

## Deploy to a server

Requirements: Ansible on the workstation, an Ubuntu 24.04 server, and the Vault password in `~/.ansible/vault_pass`.

**1. Bootstrap (once per server).** The `security` role disables root login and password authentication, so a sudo user with an SSH key is created first:

```bash
ssh root@<server>
adduser --disabled-password --gecos "" deploy
usermod -aG sudo deploy
mkdir -p /home/deploy/.ssh && cp /root/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh && chmod 700 /home/deploy/.ssh && chmod 600 /home/deploy/.ssh/authorized_keys
echo "deploy ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/deploy && chmod 440 /etc/sudoers.d/deploy
visudo -cf /etc/sudoers.d/deploy
```

**2. Deploy:**

```bash
cd ansible
ansible -i inventories/production.ini hermes -m ping
ansible-playbook -i inventories/production.ini playbook.yml
```

The playbook is idempotent: a second run reports `changed=0` (tested on both environments).

## CI

GitHub Actions runs four parallel jobs on every pull request and every push to `main`:

| Job | What it checks |
|---|---|
| YAML and Ansible lint | `yamllint` for all YAML, `ansible-lint` for roles and playbook |
| Prometheus config and alert rules | `promtool check config` (also validates `alerts.yml`) |
| Docker Compose validation | `docker compose config` |
| Trivy security scan | misconfigurations in IaC and configs; CVE report for the Hermes image |

- `main` is protected by a ruleset: all four checks must pass before merging, force pushes and branch deletion are blocked. All changes go through pull requests.
- The workflow has read-only permissions (`contents: read`).
- Trivy runs from the official image pinned to an exact version instead of a third-party action (supply chain risk).
- The CVE scan reads the image from `docker-compose.yml` (single source of truth), so it always scans the version that is actually deployed. It is report-only: upstream vulnerabilities can't be fixed in this repo.

**Tested:** a pull request with an intentionally broken alert rule failed the lint and promtool jobs, and merging was blocked.

## CD

`.github/workflows/cd.yml` deploys to production automatically:

1. A pull request is merged into `main` → CI runs on `main`.
2. CD starts only if that CI run succeeded (`workflow_run`). It can also be started manually (`workflow_dispatch`).
3. The job installs Ansible, sets up SSH and the Vault password from secrets and runs the playbook against `inventories/production.ini`.
4. **Smoke test:** checks over SSH that the `hermes` container is running; otherwise the run fails.
5. Key files and the Vault password are removed from the runner, even on failure.

Safety measures:

- Secrets (`SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS`, `ANSIBLE_VAULT_PASSWORD`) live in the GitHub **environment `production`**, which only the `main` branch can deploy to, so a workflow from a pull request branch can't read them.
- CD uses a **dedicated SSH key** that can be revoked without touching personal access.
- The server's host key is pinned in `known_hosts`, so CD connects only to the real server.
- `concurrency` prevents two deployments from running at the same time.

## Dependency updates

Dependabot checks weekly for new versions of GitHub Actions and of the Hermes image in `docker-compose.yml` and opens a pull request that updates both the tag and the digest. Since a merge now goes straight to production, updates are tested on staging **before** merging:

1. Dependabot opens a PR → CI runs all four checks.
2. Read the release notes, check out the PR branch and deploy it to staging with `ansible-playbook playbook.yml`; check the version and that the bot answers.
3. Merge → CD deploys to production.
4. If something breaks, revert the PR on GitHub: CD deploys the previous version.

**Done once already:** Hermes `v0.23.5 → v0.23.6` went through this flow end to end.

Limitation: monitoring image versions live in an Ansible template (`docker-compose.yml.j2`), which Dependabot can't parse, so they are updated manually.

## Monitoring

A separate Docker Compose stack in `/opt/monitoring`, deployed by the `monitoring` role:

- **Prometheus** scrapes host metrics (node-exporter) and container metrics (cAdvisor).
- **Grafana** with provisioned datasources and the Node Exporter Full dashboard (no manual clicks).
- **Loki + Grafana Alloy** collect logs from all containers; searchable in Grafana with LogQL, e.g. `{container="hermes"} |~ "ERROR"`.
- **Alertmanager** sends alerts to Telegram: `HermesDown`, `TargetDown`, `HostHighMemory`, `HostDiskSpaceLow`, `BackupTooOld`, with resolved notifications.
- No ports are exposed: Grafana, Prometheus and Alertmanager listen on `127.0.0.1` and are reached through an SSH tunnel:

```bash
ssh -L 3000:localhost:3000 deploy@<server>   # then open http://localhost:3000
```

Tested end to end: stopping the bot container triggers a `HermesDown` alert in Telegram within ~3 minutes, and a resolved message after it is back.

## Backups

The `backup` role installs two scripts and a daily cron job:

- `hermes-backup` stops the bot for a few seconds, archives `/opt/hermes/data` (memory, skills, sessions, config), verifies the archive, keeps 7 days of backups in `/var/backups/hermes` (`0600`, root only) and starts the bot again, even on failure (`trap`).
- `hermes-restore <archive>` stops the bot, keeps the current data as `data.before-restore-<time>`, restores the archive, fixes ownership and starts the bot.
- Cron runs the backup daily at 03:15 UTC.
- The script exports `hermes_backup_last_success_timestamp_seconds` through the node-exporter textfile collector; the `BackupTooOld` alert fires in Telegram if there is no successful backup for 26 hours.

```bash
sudo hermes-backup
sudo sh -c 'hermes-restore $(ls -t /var/backups/hermes/hermes-data-*.tar.gz | head -1)'
```

**Restore drill (tested):** the bot was asked to remember a code word → backup → `data/` deleted → server rebuilt with Ansible (bot had no memory, `HermesDown` alert fired) → `hermes-restore` → the bot remembered the code word again, and a following playbook run reported `changed=0`.

**Migration staging → production (done):** backup on the VM → bot stopped on the VM (one bot token can't poll from two places) → playbook on the VPS → `hermes-restore` with the VM archive. The bot kept its memory and settings after the move.

## Security

- **Secrets** (bot token, API keys, Telegram IDs, Grafana admin password) are stored encrypted with **Ansible Vault**; the Vault password is kept outside the repo. On the server they are rendered into files with `0600` permissions, and `no_log` keeps them out of Ansible output.
- **Firewall:** ufw denies all incoming traffic except SSH.
- **SSH:** key-only authentication, root login disabled, `MaxAuthTries 3`; deployments run as a dedicated `deploy` user.
- **fail2ban** bans IPs after repeated failed SSH logins.
- **CD secrets** are scoped to the `production` environment and the `main` branch; CD has its own SSH key and a pinned host key.
- **Containers:** images pinned to exact versions; CPU and memory limits; data directories owned by the container users only.
- **Backups** contain secrets, so archives and the backup directory are readable by root only.
- **Supply chain:** pinned image digests, pinned Trivy version, read-only CI permissions, Dependabot update PRs reviewed before merge.
- **Trade-off:** Grafana Alloy mounts the Docker socket read-only to read container logs. This is root-equivalent access, so Alloy is not exposed to the network.

## Problems and solutions

**Secrets exposed in a screenshot.** A bot token and API key were visible in a screenshot.
→ Revoked both, created a new OpenRouter key with a credit limit and expiry, moved secrets to Ansible Vault.

**Noisy warnings in gateway logs.** Auxiliary tasks (compression, vision, session titles) defaulted to Nous Portal, which was not configured.
→ Routed auxiliary tasks to OpenRouter models; `config.yaml` is now versioned in the repo.

**Deprecated Ansible callback.** `stdout_callback = yaml` was removed from `community.general` 12.0.
→ Replaced with the built-in `callback_result_format = yaml`.

**fail2ban looked active but detected nothing.** Its filter watched `sshd.service`, while Ubuntu 24.04 names the unit `ssh.service`.
→ Set `journalmatch` explicitly and verified detection with test login attempts (`Total failed: 2`).

**Bot hung after moving to the server.** Diagnosed step by step: MTU was fine, a simple request to OpenRouter took 0.15s, but chat completions to the large free model timed out with 0 bytes, while the smaller model answered in 2.8s.
→ Switched the main model in `config.yaml` and redeployed with Ansible.

**Locked out of Grafana with the correct password.** The browser kept auto-submitting an old saved password and triggered Grafana's brute-force protection (`login temporarily blocked`, found in container logs).
→ Removed the saved password, waited out the lock, reset the admin password to the Vault value.

**Alert messages were unreadable.** The default Telegram template listed every Docker label.
→ Custom Alertmanager message template; wrapped it in `{% raw %}` because Ansible (Jinja2) and Alertmanager (Go templates) both use `{{ }}`.

**Broken alert rules took Prometheus down.** A YAML error in `alerts.yml` put Prometheus into a restart loop (`did not find expected ','`, found in container logs).
→ Fixed the file and added `yamllint` and `promtool` to CI, so the same mistake is now caught before merge.

**Restore command found no archives.** `sudo hermes-restore $(ls /var/backups/hermes/*.tar.gz)` failed: the glob was expanded by the unprivileged user before `sudo`, and the backup directory is root-only (`0700`).
→ Run the whole command as root: `sudo sh -c 'hermes-restore $(ls -t ... | head -1)'`.

**ansible-lint flagged variable names.** Role variables like `grafana_version` could collide across roles.
→ Prefixed them with the role name (`monitoring_grafana_version`) and confirmed the refactoring with a playbook run: no template on the server changed.

**CI scanned an outdated image.** After Dependabot bumped Hermes to v0.23.6, the Trivy step still scanned v0.23.5, because the image was hardcoded in the workflow.
→ The workflow now reads the image from `docker-compose.yml` with `docker compose config --images`.

**The bot couldn't read images.** Sending a photo returned `404 No endpoints found that support image input`: the vision task used a text-only model.
→ Listed the free OpenRouter models with image input via the API (`curl | jq`), switched vision to `nemotron-3.5-super-vl:free` and verified it with a photo.

**Disk usage alert risk on the VM.** Disk usage reached 79% because of old image layers left after updates.
→ `docker image prune -af` brought it down to 62%; `HostDiskSpaceLow` watches it from now on.

**`BackupTooOld` fired after the VM was off overnight.** cron does not run jobs that were missed while the machine was down, so the 03:15 backup was skipped.
→ The alert worked as designed; ran a manual backup. On the 24/7 VPS this doesn't happen. Alternative for machines that sleep: a systemd timer with `Persistent=true`.

**Choosing and paying for a VPS.** The first provider's payment page kept reloading, in any browser and without VPN.
→ Compared providers on the needed specs (KVM, 4 GB RAM, ≥ 40 GB disk, IPv4, Ubuntu 24.04, monthly billing, ≤ 10 €): picked netcup VPS 500 G12.5 (9.50 €/month incl. IPv4). Kept IPv4 because GitHub-hosted runners have no IPv6.

**Wrong OS on the new VPS.** The server came with Debian, while the roles target Ubuntu (Docker apt repository).
→ Reinstalled Ubuntu 24.04 from the provider panel and added the SSH key with an install script, so no root password was needed.

**First CD run failed with `Invalid vault password`.** The secret pasted into GitHub by hand didn't match the local Vault password file.
→ Set all CD secrets directly from files with GitHub CLI (`gh secret set ... < file`), re-ran the job: deploy and smoke test passed.

## Roadmap

- [x] Stage 1: Hermes in Docker Compose, Telegram bot, pinned image
- [x] Stage 2: Ansible provisioning (common, security, docker, hermes roles) with Vault secrets
- [x] Stage 3: Monitoring: Prometheus, Grafana, Loki, Alloy, Alertmanager with Telegram alerts
- [x] Stage 4: Backups with rotation, restore script, backup alert and a tested restore drill
- [x] Stage 5a: CI with GitHub Actions, protected `main`, Dependabot update PRs
- [x] Stage 5b: CD: automatic deploy with Ansible after merge, smoke test
- [x] Stage 6: Production on a cloud VPS, staging/production environments, data migration
- [ ] Upgrade Hermes to v1.0 through staging (Dependabot PR is open)
- [ ] systemd timer with `Persistent=true` instead of cron for backups

Not planned: **Terraform** (a single VPS from a provider without a Terraform-first workflow; the server is created once and Ansible covers configuration) and a **local LLM via Ollama** (a 4 GB VPS can't run a useful model alongside the stack; free OpenRouter models are enough).
