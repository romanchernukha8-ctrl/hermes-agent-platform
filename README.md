# Hermes Agent Platform

Self-hosted AI agent ([Hermes Agent](https://hermes-agent.nousresearch.com/) by Nous Research) with a Telegram interface, deployed with Docker Compose.

The goal of this project is the infrastructure around the agent: deploying it securely, keeping secrets out of git, pinning versions, and (next stages) automating provisioning, monitoring and CI/CD.

## Architecture

```
Telegram  ──►  Telegram Bot API  ──►  Hermes Agent (Docker)  ──►  OpenRouter (LLM)
                                            │
                                            └── ./data  (config, memory, skills, secrets)
```

- **Hermes Agent** runs in a container in gateway mode (Telegram polling).
- **LLM:** OpenRouter free models (`nvidia/nemotron-3-ultra` for main tasks, `nemotron-3.5-lightning` for auxiliary tasks).
- **Access control:** the bot answers only allowed Telegram user IDs.

## Stack

Ubuntu · Docker · Docker Compose · Hermes Agent v0.23.5 · OpenRouter · Telegram Bot API

## Quick start

```bash
git clone git@github.com:romanchernukha8-ctrl/hermes-agent-platform.git
cd hermes-agent-platform
mkdir -p data

# one-time setup: model provider, API key, Telegram bot token and allowed user ID
docker run -it --rm -v ./data:/opt/data nousresearch/hermes-agent:v0.23.5 setup
docker run -it --rm -v ./data:/opt/data nousresearch/hermes-agent:v0.23.5 gateway setup

docker compose up -d
docker compose logs -f
```

## Security

- Secrets (bot token, API keys) live only in `data/.env` (`chmod 600`); `data/` is in `.gitignore`.
- Telegram access is restricted to allowed user IDs.
- The image is pinned by tag **and** digest, so updates are deliberate.
- CPU and memory limits on the container.

## Problems and solutions

**Secrets exposed in a screenshot.** A bot token and API key were visible in a screenshot.
→ Revoked both (BotFather `/revoke`, new OpenRouter key with a credit limit), updated `data/.env`, restricted file permissions.

**Noisy warnings in gateway logs.** Logs were full of `Nous Portal not configured`. Auxiliary tasks (compression, vision, session titles) defaulted to Nous Portal, which was not configured.
→ Routed auxiliary tasks to OpenRouter free models via `hermes model` → auxiliary models. Logs are clean.

**Unpinned image.** `latest` could change behaviour on any pull.
→ Pinned to `v0.23.5@sha256:...`.

## Roadmap

- [x] Stage 1: Hermes in Docker Compose, Telegram bot, pinned image
- [ ] Stage 2: Ansible provisioning (user, SSH hardening, ufw, Docker, deploy)
- [ ] Stage 3: Monitoring: Prometheus, Grafana, Loki, Telegram alerts
- [ ] Stage 4: Backups of agent data with restore script
- [ ] Stage 5: CI/CD with GitHub Actions (lint, Trivy, deploy)
- [ ] Stage 6: Terraform (Hetzner VPS) and optional local LLM via Ollama
