# Agent instructions

Infrastructure-as-code for deploying Rancher Kubernetes clusters on Proxmox.

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

# Rancher Deploy

Terraform IaC for Rancher + RKE2 clusters on Proxmox (manager + apps environments).

## Key paths

- `terraform/environments/manager/` and `terraform/environments/nprd-apps/` — separate applies/state
- Module scripts under `terraform/modules/`

## Conventions

- Always `cd` into the environment dir before `terraform apply`; never apply from repo root
- Copy `.tfvars.example` → `.tfvars` before init; never commit secrets or live tokens
- Prefer pinned RKE2 / provider versions already used in-tree over floating `latest`
