# Ansible collection: Utilities

Ansible collection for system utilities, published as `adnoctem.utils`.

> [!WARNING]
> The roles date from 2023 and have not been tested since. Do not use them on a server yet.

## Roles

| Role       | What it does                                         |
| ---------- | ---------------------------------------------------- |
| `sysctl`   | Sets kernel parameters with `sysctl`                 |
| `upgrades` | Updates all packages and sets up unattended upgrades |
| `users`    | Creates users and gives them `sudo` rights           |

The repository still contains older roles that will be removed: `deps`.

## Installation

The collection is not on Ansible Galaxy yet. Install it from this repository:

```shell
ansible-galaxy collection install git+ssh://git@github.com/adnoctem/ansible-collection-utils.git,main
```

## Usage

```yaml
- hosts: all
  become: true
  roles:
    - role: adnoctem.utils.sysctl
```

The variables of a role and their default values are in its `defaults/main.yml`.

## Contributing

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) for the commit message format.

## License

[MIT](LICENSE)
