# Ansible Roles

A collection of Ansible roles for automating host configuration and application deployment.

## 📦 Roles

- [Certificate](certificate/README.md)
- [Docker](docker/README.md)
- [Docker Compose](docker_compose/README.md)
- [Hostname](hostname/README.md)
- [iptables](iptables/README.md)
- [iptables-save](iptables-save/README.md)
- [Keepalived](keepalived/README.md)
- [kubectl](kubectl/README.md)
- [Netplan](netplan/README.md)
- [Packages](packages/README.md)
- [Pi-hole](pihole/README.md)
- [pipx](pipx/README.md)
- [PostgreSQL](postgresql/README.md)
- [Reboot](reboot/README.md)
- [SSH](ssh/README.md)
- [Time](time/README.md)
- [Unbound](unbound/README.md)

## 🔧 Requirements

Consuming these roles requires **Python 3.13+** and **Ansible Galaxy** collections.

Install the required Ansible collections from Galaxy:

```shell
ansible-galaxy collection install -r requirements.yaml
```

## 🛠️ Development

Use a virtual environment (`venv`) to isolate Python and tooling dependencies.

Create the virtual environment:

```shell
python3 -m venv .venv
```

Activate the virtual environment:

```shell
source .venv/bin/activate
```

Install Python development and testing dependencies:

```shell
pip install -r requirements.txt
```

Install the required Galaxy collections:

```shell
ansible-galaxy collection install -r requirements.yaml
```

## ✅ Testing

Role testing uses **Molecule** (run from inside your active `.venv`).

Before running tests, create a local `hosts.yaml` inventory file at the repository root:

```yaml
all:
  children:
    molecule:
      hosts:
        molecule01:
          ansible_host: <ip_or_hostname>
```

Change directory into the target role from the repository root:

```shell
cd <role_name>
```

Run the full test suite for the role:

```shell
molecule test
```
