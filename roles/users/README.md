# Ansible Role: `adnoctem.utils.users`

Creates, changes and removes the accounts it is given, writes their SSH keys and grants or revokes `sudo`, on Debian 13 and Ubuntu 24.04 and
26.04. Accounts it is not given are left alone, and it refuses to lock out root or the account Ansible connects through.

```yaml
- name: Manage the administrators
  hosts: servers
  become: true
  roles:
    - role: adnoctem.utils.users
      vars:
        users_sudo_passwordless: true
        users_accounts:
          - name: deploy
            sudo: true
            ssh_authorized_keys:
              - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... deploy@example.com
```

The [usage guide][usage] describes the everyday tasks and the messages the role stops with. Every variable is described in the role's argument
specification, which `ansible-doc` prints:

```shell
ansible-doc --type role adnoctem.utils.users
```

> [!WARNING]
> `sudo` is root access. With `users_sudo_passwordless`, whoever holds an account's SSH key is root on the host.

<!-- File references -->

[usage]: ../../docs/USAGE.md#add-an-administrator
