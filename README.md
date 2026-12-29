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

Install the required collections from Galaxy using the requirements file, or check an individual role's README for its specific requirements (if any):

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

Role tests run with **Molecule** from inside your active `.venv`.

Move into the target role directory from the repository root:

```shell
cd <role_name>
```

Run the test suite:

```shell
PLATFORM_IMAGE=ubuntu PLATFORM_TAG=resolute molecule test
```

> [!TIP]
> `MOLECULE_KEEP_IMAGE=true` keeps the container image between Molecule runs instead of removing it.

### Troubleshooting

#### Docker daemon socket errors

If Molecule fails with `Error while fetching server API version: ('Connection aborted.', FileNotFoundError(2, 'No such file or directory'))`, point `DOCKER_HOST` at the active Docker context socket:

```shell
export DOCKER_HOST="$(docker context inspect --format '{{.Endpoints.docker.Host}}')"
```
