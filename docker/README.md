# Docker

An Ansible role that installs and configures [Docker Engine](https://www.docker.com) on target hosts.

## 📦 Requirements

Target host requirements:

```text
python3-debian
```

## 🚀 Usage

Minimal Ansible playbook:

```yaml
---
- hosts: all
  gather_facts: true
  roles:
    - role: docker
```

### Configuration

Available configuration options, along with default values, are documented in [defaults/main.yaml](defaults/main.yaml).

### Tags

| Tag | Description |
| --- | ----------- |
| docker | Runs all tasks. |
| update | Updates Docker packages. |
