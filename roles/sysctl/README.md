# Ansible Role: `adnoctem.utils.sysctl`

Writes kernel parameters to a file of their own under `/etc/sysctl.d` and applies the ones whose running value differs, on Debian 13 and
Ubuntu 24.04 and 26.04. It stops before writing anything when the running kernel lacks a parameter.

```yaml
- name: Tune the kernel
  hosts: servers
  become: true
  roles:
    - role: adnoctem.utils.sysctl
      vars:
        sysctl_parameters:
          vm.swappiness: 10
```

The [usage guide][usage] describes the everyday tasks and the messages the role stops with. Every variable is described in the role's argument
specification, which `ansible-doc` prints:

```shell
ansible-doc --type role adnoctem.utils.sysctl
```

<!-- File references -->

[usage]: ../../docs/USAGE.md#set-kernel-parameters
