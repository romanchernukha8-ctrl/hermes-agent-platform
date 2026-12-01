# Hermes Agent Platform

Self-hosted AI agent ([Hermes Agent](https://hermes-agent.nousresearch.com/) by Nous Research) with a Telegram interface. A fresh Ubuntu server is provisioned and the bot is deployed with one Ansible command.

The goal of this project is the infrastructure around the agent: secure provisioning, secrets management, version pinning, and (next stages) monitoring, backups and CI/CD.

## Architecture

```
                 ansible-playbook
Workstation  ─────────────────────►  Ubuntu server
(git repo)                            ├── ufw · SSH hardening · fail2ban
                                      └── Docker
                                           └── Hermes Agent ──► OpenRouter (LLM)
                                                   ▲
Telegram  ──►  Telegram Bot API  ──────────────────┘
```

- **Hermes Agent** runs in a container in gateway mode (Telegram polling).
- **LLM:** OpenRouter free model `nvidia/nemotron-3.5-lightning`.
- **Access control:** the bot answers only allowed Telegram user IDs.

## Stack

Ubuntu 24.04 · Ansible · Ansible Vault · Docker · Docker Compose · ufw · fail2ban · Hermes Agent v0.23.5 · OpenRouter · Telegram Bot API

## Project structure

```
.
├── docker-compose.yml          # Hermes service, pinned image, resource limits
└── ansible/
    ├── ansible.cfg
    ├── inventory.ini
    ├── playbook.yml
    ├── group_vars/hermes/
    │   └── vault.yml           # encrypted secrets (Ansible Vault)
    └── roles/
        ├── common/             # system update, base packages, timezone
        ├── security/           # ufw, SSH hardening, fail2ban
        ├── docker/             # Docker Engine + Compose from official repo
        └── hermes/             # config, secrets (.env from Vault), compose up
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

## Security

- **Secrets** (bot token, API keys, Telegram IDs) are stored encrypted with **Ansible Vault**; the Vault password is kept outside the repo. On the server they are rendered into `.env` with `0600` permissions, and `no_log` keeps them out of Ansible output.
- **Firewall:** ufw denies all incoming traffic except SSH.
- **SSH:** key-only authentication, root login disabled, `MaxAuthTries 3`.
- **fail2ban** bans IPs after repeated failed SSH logins.
- **Container:** image pinned by tag and digest; CPU and memory limits; data directory owned by the container user only.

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

## Roadmap

- [x] Stage 1: Hermes in Docker Compose, Telegram bot, pinned image
- [x] Stage 2: Ansible provisioning (common, security, docker, hermes roles) with Vault secrets
- [ ] Stage 3: Monitoring: Prometheus, Grafana, Loki, Telegram alerts
- [ ] Stage 4: Backups of agent data with restore script
- [ ] Stage 5: CI/CD with GitHub Actions (lint, Trivy, deploy)
- [ ] Stage 6: Cloud VPS (Terraform where supported) and optional local LLM via Ollama
