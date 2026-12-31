# Certificate

An Ansible role that generates TLS/SSL certificates on target hosts using Ansible's cryptographic modules.

## 📦 Requirements

### Ansible collections

```text
community.crypto == 3.6.0
```

### Host requirements

```text
cryptography >= 3.3
```

> [!IMPORTANT]
> Algorithms `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` require cryptography 47.0.0 or later.

## 🚀 Usage

Minimal Ansible playbook:

```yaml
---
- hosts: all
  gather_facts: true
  vars:
    certificate_path: ~/certs
  roles:
    - role: certificate
```

### Configuration

Inspect the role's argument specifications with `ansible-doc`, or check [defaults/main.yaml](defaults/main.yaml) for default values:

```shell
ansible-doc -t role -r . certificate
```

### Tags

| Tag | Description |
| --- | ----------- |
| certificate | Runs all tasks. |
