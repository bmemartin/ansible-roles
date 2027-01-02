# Ansible Roles

A collection of Ansible roles for automating host configuration and application deployment.

> [!NOTE]
> Roles are being updated to include argument specifications and Molecule tests. A check mark in the **Updated** column means both are in place.

| Name | Requires | Updated |
| --- | --- | --- |
| [certificate](certificate/) | community.crypto | ✅ |
| [docker](docker/) | - | ✅ |
| [docker_compose](docker_compose/) | ansible.utils, community.docker | ✅ |
| [hostname](hostname/) | - | ✅ |
| [iptables](iptables/) | [iptables-save](iptables-save/) | ✅ |
| [iptables-save](iptables-save/) | | |
| [keepalived](keepalived/) | | |
| [kubectl](kubectl/) | | |
| [netplan](netplan/) | | |
| [packages](packages/) | | |
| [pihole](pihole/) | | |
| [pipx](pipx/) | | |
| [postgresql](postgresql/) | | |
| [reboot](reboot/) | | |
| [ssh](ssh/) | | |
| [time](time/) | | |
| [unbound](unbound/) | | |

## 📦 Requirements

The project's development and test environment targets **Python 3.13+**, as required by the Ansible version pinned in [requirements.txt](requirements.txt). Individual roles may work with earlier Python or Ansible versions, but those combinations are not tested by this project.

Install the required collections from Galaxy using the requirements file:

```shell
ansible-galaxy collection install -r requirements.yaml
```

> [!IMPORTANT]
> Any target host requirements of a given role are listed within the role-specific documentation; see [Documentation](#-documentation).

## 📝 Documentation

View role-specific documentation with:

```shell
ansible-doc -t role -r . <role_name>
```

### Tags

All tasks in a role use the role name as a tag. Some roles also provide an `update` tag for update-related tasks.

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
