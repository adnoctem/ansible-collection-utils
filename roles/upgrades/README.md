# Ansible Role: `adnoctem.utils.upgrades`

Installs unattended-upgrades on Debian 13 and Ubuntu 24.04 and 26.04 and lets apt's daily timers install security updates. It never reboots
the host unless `upgrades_reboot` is set.

```yaml
- name: Keep the servers patched
  hosts: servers
  become: true
  roles:
    - role: adnoctem.utils.upgrades
```

The [usage guide][usage] describes the everyday tasks and the messages the role stops with. Every variable is described in the role's argument
specification, which `ansible-doc` prints:

```shell
ansible-doc --type role adnoctem.utils.upgrades
```

<!-- File references -->

[usage]: ../../docs/USAGE.md#turn-on-unattended-upgrades
