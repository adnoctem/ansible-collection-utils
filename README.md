<p align="center">
    <!-- ansible-collection-utils -->
    <img src="https://raw.githubusercontent.com/ansible/logos/eabcf6c60b7fac6d3fbe1b3db7307fbd39142e6b/community-marks/Ansible-Community-Mark-Pool.svg" alt="Ansible Community Mark" width="256">
    <h1 align="center">ansible-collection-utils</h1>
</p>

[![License](https://img.shields.io/github/license/adnoctem/ansible-collection-utils?label=License)][license]
[![Testing](https://github.com/adnoctem/ansible-collection-utils/actions/workflows/testing.yaml/badge.svg)][ci_testing_workflow]
[![GitHub Release](https://img.shields.io/github/v/release/adnoctem/ansible-collection-utils?label=Release)][github_releases]
[![GitHub Activity](https://img.shields.io/github/commit-activity/m/adnoctem/ansible-collection-utils?label=Commits)][github_commits]
[![Renovate](https://img.shields.io/badge/Renovate-enabled-brightgreen?logo=renovate&logoColor=1A1F6C)][renovate]
[![PreCommit](https://img.shields.io/badge/PreCommit-enabled-brightgreen?logo=precommit&logoColor=FAB040)][precommit]

`ansible-collection-utils` is an open-source [MIT][license]-licensed Ansible collection, `adnoctem.utils`, with roles that set kernel parameters, keep packages upgraded and manage administrator accounts on Debian and Ubuntu servers.

## 📖 Overview

The collection covers the groundwork every server needs before it runs anything: the kernel parameters it is tuned with, the updates that keep
it patched, and the accounts its administrators log in with. Its roles run from an operator's workstation or from AWX, and stop with a message
on a system they do not support, or on input they would have to guess about, instead of half-configuring the host.

Every role is tested with [Molecule][molecule] in Docker containers that boot systemd, on Debian 13, Ubuntu 24.04 and Ubuntu 26.04, with
ansible-core 2.21 and 2.22. A test applies the role, applies it a second time and fails if anything changed, and then checks the result on the
system: services running, files as configured, the software working. The same tests run locally with `make test` and on every pull request.

## ✨ TL;DR

```shell
ansible-galaxy collection install git+ssh://git@github.com/adnoctem/ansible-collection-utils.git,main
```

```yaml
- name: Prepare a server
  hosts: servers
  become: true
  roles:
    - role: adnoctem.utils.upgrades
    - role: adnoctem.utils.users
      vars:
        users_sudo_passwordless: true
        users_accounts:
          - name: deploy
            sudo: true
            ssh_authorized_keys:
              - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... deploy@example.com
```

Read the [user guide][usage] for setup, configuration, everyday tasks and troubleshooting, and the [upgrade guide][upgrading] before moving to
a newer version.

## 🛠️ Roles

| Role                        | Does                                                                                    | Tested on                             |
| --------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------- |
| [`sysctl`][sysctl_role]     | Writes kernel parameters to a file under `/etc/sysctl.d` and applies those that differ  | Debian 13, Ubuntu 24.04, Ubuntu 26.04 |
| [`upgrades`][upgrades_role] | Installs security updates every day with unattended-upgrades; reboots only when told to | Debian 13, Ubuntu 24.04, Ubuntu 26.04 |
| [`users`][users_role]       | Creates and removes accounts, writes their SSH keys and grants or revokes `sudo`        | Debian 13, Ubuntu 24.04, Ubuntu 26.04 |

### 🔃 Contributing

Refer to the [Contributing Guidelines][contributing] and the [Code of Conduct][conduct]; report vulnerabilities privately as described in the
[Security Policy][security].

### 📥 Maintainers

This project is owned and maintained by [Ad Noctem Collective][org]; refer to the [`AUTHORS`][authors] or [`CODEOWNERS`][owners] for more information. You may
also use the linked contact details to reach out directly.

### ©️ Copyright

- _Sources provided by:_ **[Ad Noctem Collective][org]** under the **[MIT License][license]**

Ansible is a trademark of Red Hat, Inc. This project is not affiliated with or endorsed by Red Hat. The logo comes from
[ansible/logos][ansible_logos], licensed under CC BY-SA 4.0.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[license]: LICENSE
[usage]: docs/USAGE.md
[upgrading]: docs/UPGRADING.md
[contributing]: docs/CONTRIBUTING.md
[conduct]: docs/CODE_OF_CONDUCT.md
[security]: docs/SECURITY.md
[authors]: .github/AUTHORS
[owners]: .github/CODEOWNERS
[sysctl_role]: roles/sysctl/README.md
[upgrades_role]: roles/upgrades/README.md
[users_role]: roles/users/README.md
[ci_testing_workflow]: https://github.com/adnoctem/ansible-collection-utils/actions/workflows/testing.yaml

<!-- General links -->

[org]: https://github.com/adnoctem
[github_releases]: https://github.com/adnoctem/ansible-collection-utils/releases
[github_commits]: https://github.com/adnoctem/ansible-collection-utils/commits/main/

<!-- Third-party -->

[renovate]: https://renovatebot.com/
[precommit]: https://pre-commit.com/
[molecule]: https://docs.ansible.com/projects/molecule/
[ansible_logos]: https://github.com/ansible/logos
