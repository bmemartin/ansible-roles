# Docker Compose

An Ansible role that defines, configures, and runs a [Docker Compose](https://docs.docker.com/compose) project on target host(s).

## 📦 Requirements

Ansible collections:

```text
community.docker == 5.4.1
```

Target host requirements:

```text
Docker API >= 1.25
Docker CLI
Docker Compose plugin >= 2.18.0
requests
```

## 🚀 Usage

Minimal Ansible playbook:

```yaml
---
- hosts: all
  gather_facts: true
  vars:
    docker_compose_path: /compose
  roles:
    - role: docker_compose
```

> [!TIP]
> Use `--extra-vars docker_compose_pull=always` at runtime to ensure images are refreshed during upgrades, especially when relying on tags like `latest`.
>
> Use `--extra-vars docker_compose_recreate=always` at runtime to ensure project containers are always recreated.

### Configuration

Available configuration options, along with default values, are documented in [defaults/main.yaml](defaults/main.yaml).

### Tags

| Tag | Description |
| --- | ----------- |
| docker_compose | Runs all tasks. |
