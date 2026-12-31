# Docker

An Ansible role that installs and configures [Docker Engine](https://www.docker.com) on target hosts.

## 📦 Requirements

### Host requirements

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

Inspect the role's argument specifications with `ansible-doc`, or check [defaults/main.yaml](defaults/main.yaml) for default values:

```shell
ansible-doc -t role -r . docker
```

### Tags

| Tag | Description |
| --- | ----------- |
| docker | Runs all tasks. |
| update | Updates Docker packages. |
