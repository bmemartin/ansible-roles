# Docker Compose

An Ansible role that deploys and manages [Docker Compose](https://docs.docker.com/compose) projects on target hosts.

## 📦 Requirements

### Ansible collections

```text
community.docker == 5.4.1
ansible.utils == 6.1.1
```

### Host requirements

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
> Override these variables at runtime with `--extra-vars` when needed:
> - `docker_compose_pull=always` — refresh images during upgrades (especially when using mutable tags like `latest`).
> - `docker_compose_recreate=always` — force project containers to be recreated.

### Configuration

Inspect the role's argument specifications with `ansible-doc`, or check [defaults/main.yaml](defaults/main.yaml) for default values:

```shell
ansible-doc -t role -r . docker_compose
```

### Tags

| Tag | Description |
| --- | ----------- |
| docker_compose | Runs all tasks. |
