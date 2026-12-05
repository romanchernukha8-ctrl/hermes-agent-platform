# Hermes Agent Platform

[![CI](https://github.com/romanchernukha8-ctrl/hermes-agent-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/romanchernukha8-ctrl/hermes-agent-platform/actions/workflows/ci.yml)

Self-hosted AI agent ([Hermes Agent](https://hermes-agent.nousresearch.com/) by Nous Research) with a Telegram interface. A fresh Ubuntu server is provisioned, the bot is deployed, and monitoring with Telegram alerts and daily backups are set up with one Ansible command. Every change is validated by a CI pipeline before it can reach `main`, and dependency updates arrive as pull requests from Dependabot.

The goal of this project is the infrastructure around the agent: secure provisioning, secrets management, version pinning, monitoring and alerting, tested backups, CI and automated dependency updates.

## Architecture

```
                 ansible-playbook
Workstation  ─────────────────────►  Ubuntu server
(git repo)                            ├── ufw · SSH hardening · fail2ban
     │                                ├── cron: hermes-backup ──► /var/backups/hermes
     │ pull request                   └── Docker
     ▼                                     ├── Hermes Agent ──► OpenRouter (LLM)
GitHub Actions CI                          │        ▲
(lint · promtool · Trivy)                  │        │
Dependabot (update PRs)                    │        │
                                           │        │
Telegram  ◄──►  Telegram Bot API  ◄────────┤────────┘
                                           │
                                           └── Monitoring stack
                                                ├── Prometheus ◄── node-exporter, cAdvisor
                                                ├── Loki ◄── Grafana Alloy (container logs)
                                                ├── Grafana (dashboards, via SSH tunnel)
                                                └── Alertmanager ──► Telegram alerts
```

- **Hermes Agent** runs in a container in gateway mode (Telegram polling).
- **LLM:** OpenRouter free model `nvidia/nemotron-3.5-lightning`.
- **Access control:** the bot answers only allowed Telegram user IDs.

## Stack

Ubuntu 24.04 · Ansible · Ansible Vault · Docker · Docker Compose · ufw · fail2ban · Hermes Agent v0.23.6 · OpenRouter · Telegram Bot API · Prometheus · Grafana · Loki · Grafana Alloy · Alertmanager · cAdvisor · node-exporter · Bash · cron · GitHub Actions · yamllint · ansible-lint · Trivy · Dependabot

## Project structure

```
.
├── .github/
│   ├── workflows/ci.yml        # CI pipeline
│   └── dependabot.yml          # weekly update PRs for Actions and the Hermes image
├── .yamllint                   # YAML lint rules
├── docker-compose.yml          # Hermes service, pinned image, resource limits
└── ansible/
    ├── ansible.cfg
    ├── .ansible-lint           # ansible-lint exclusions
    ├── requirements.yml        # Ansible collections
    ├── inventory.ini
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

## Deploy to a server

Requirements: Ansible on the workstation, SSH key access to an Ubuntu 24.04 server, and the Vault password in `~/.ansible/vault_pass`.

```bash
cd ansible
# set the server IP in inventory.ini, then:
ansible hermes -m ping
ansible-playbook playbook.yml
```

The playbook is idempotent: a second run reports `changed=0`.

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

## Dependency updates

Dependabot checks weekly for new versions of GitHub Actions and of the Hermes image in `docker-compose.yml` and opens a pull request that updates both the tag and the digest. The update flow:

1. Dependabot opens a PR → CI runs all four checks.
2. Review the diff and the release notes, merge.
3. Deploy to the staging VM with `ansible-playbook playbook.yml`, check the version and that the bot answers.
4. If something breaks, revert the PR on GitHub and redeploy.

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
ssh -L 3000:localhost:3000 user@server   # then open http://localhost:3000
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

## Security

- **Secrets** (bot token, API keys, Telegram IDs, Grafana admin password) are stored encrypted with **Ansible Vault**; the Vault password is kept outside the repo. On the server they are rendered into files with `0600` permissions, and `no_log` keeps them out of Ansible output.
- **Firewall:** ufw denies all incoming traffic except SSH.
- **SSH:** key-only authentication, root login disabled, `MaxAuthTries 3`.
- **fail2ban** bans IPs after repeated failed SSH logins.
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

## Roadmap

- [x] Stage 1: Hermes in Docker Compose, Telegram bot, pinned image
- [x] Stage 2: Ansible provisioning (common, security, docker, hermes roles) with Vault secrets
- [x] Stage 3: Monitoring: Prometheus, Grafana, Loki, Alloy, Alertmanager with Telegram alerts
- [x] Stage 4: Backups with rotation, restore script, backup alert and a tested restore drill
- [x] Stage 5a: CI with GitHub Actions, protected `main`, Dependabot update PRs
- [ ] Stage 5b: CD: automatic deploy with Ansible after merge (needs a server reachable from GitHub)
- [ ] Stage 6: Cloud VPS and optional local LLM via Ollama
