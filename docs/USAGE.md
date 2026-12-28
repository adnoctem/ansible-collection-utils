# `ansible-collection-utils` Usage

The collection `adnoctem.utils` prepares a server's groundwork: `sysctl` sets kernel parameters, `upgrades` keeps the host patched with
unattended upgrades, and `users` manages the administrators' accounts, SSH keys and `sudo`. This guide covers installing the collection,
applying the roles, the everyday changes and what to do when a role stops.

See the [README][readme] for an overview. Review the [security policy][security] before sharing diagnostics.

- [Get started][get_started]
- [Configure the roles][configure_the_roles]
- [Common tasks][common_tasks]
- [Advanced use][advanced_use]
- [Troubleshooting and recovery][troubleshooting_and_recovery]

## Get started

**On the machine that runs Ansible** you need ansible-core 2.21 or 2.22, the releases the roles are tested on, and SSH access to the hosts.

**On each host** you need one of the supported systems with systemd, Python 3 and a user that may become root:

| System       | Codename   |
| ------------ | ---------- |
| Debian 13    | `trixie`   |
| Ubuntu 24.04 | `noble`    |
| Ubuntu 26.04 | `resolute` |

Install the collection from its repository. It is not published on Ansible Galaxy:

```shell
ansible-galaxy collection install git+ssh://git@github.com/adnoctem/ansible-collection-utils.git,main
```

In a project, list it in `collections/requirements.yml` instead, pinned to a release tag once one exists:

```yaml
collections:
  - name: git@github.com:adnoctem/ansible-collection-utils.git
    type: git
    version: main
```

A playbook that turns on unattended upgrades with the defaults:

```yaml
- name: Keep the servers patched
  hosts: servers
  become: true
  roles:
    - role: adnoctem.utils.upgrades
```

```shell
ansible-playbook --inventory inventory.yml upgrades.yml
```

The run ends without failed tasks. On the host, apt reports the daily upgrade as on and the reboot as off:

```shell
apt-config dump APT::Periodic::Unattended-Upgrade Unattended-Upgrade::Automatic-Reboot
```

It prints `APT::Periodic::Unattended-Upgrade "1";` and `Unattended-Upgrade::Automatic-Reboot "false";`. Running the playbook a second time
reports no changes.

## Configure the roles

Each role checks its variables against its argument specification before it changes anything, and stops with the name of a variable that has the
wrong type or value. The specification is the reference for every variable, its default and what it does:

```shell
ansible-doc --type role adnoctem.utils.sysctl
ansible-doc --type role adnoctem.utils.upgrades
ansible-doc --type role adnoctem.utils.users
```

Set the variables where Ansible's precedence puts them for your inventory, usually in `group_vars/` or in the play. The defaults are written in each
role's `defaults/main.yml`.

Only the `users` role takes a secret, the optional `password_hash` of an account. Keep it in Ansible Vault or in the credential store of AWX.

## Common tasks

### Set kernel parameters

List the parameters with their values. A parameter that takes several values takes them as one string:

```yaml
- name: Tune the kernel
  hosts: servers
  become: true
  roles:
    - role: adnoctem.utils.sysctl
      vars:
        sysctl_parameters:
          vm.swappiness: 10
          fs.inotify.max_user_watches: 524288
          net.ipv4.tcp_rmem: 4096 131072 6291456
```

The role writes them to `/etc/sysctl.d/99-zz-ansible.conf` and applies the ones whose running value differs. Check a value with
`sysctl vm.swappiness`. The role owns its file: give the complete set of parameters, because one removed from the dictionary is removed from the
file. It keeps its running value until the next boot, when the kernel's default applies again.

Several plays can each keep their own file by setting `sysctl_file`, such as `99-zz-database.conf`. Files are read in lexical order, and a later one
overrides an earlier one. Keep the `99-zz-` prefix: with a lower one, a value in `/etc/sysctl.conf` or another `99-` file can win at the next boot.

### Turn on unattended upgrades

Apply the `upgrades` role as in [Get started][get_started]. From then on apt refreshes the package lists and installs upgrades from the
distribution's security archive every day; on Debian also from the release's point updates. Keep packages from being upgraded automatically with
regular expressions:

```yaml
upgrades_package_blocklist:
  - ^postgresql-
```

To see what the next run would install, run `sudo unattended-upgrade --dry-run --debug`. Its log is `/var/log/unattended-upgrades/`.

To be told about each run, set `upgrades_mail` to an address; the host needs a working mail transfer agent for that.

### Reboot automatically after a kernel upgrade

> [!WARNING]
> An automatic reboot interrupts every service on the host. Turn it on only for hosts whose services come back on their own.

An upgrade of the kernel or of libraries a running service uses needs a reboot, which the role leaves to you by default. `/var/run/reboot-required`
exists while one is due. To let unattended-upgrades reboot at a fixed time instead:

```yaml
upgrades_reboot: true
upgrades_reboot_time: "04:30"
```

### Install the pending upgrades now

Set `upgrades_upgrade_now: true` for a run, for example on a new host. The role then upgrades every package with a newer version in the host's
apt sources, installs new dependencies, removes nothing and does not reboot.

### Add an administrator

Give the account its public key and `sudo`. With `users_sudo_passwordless`, it runs commands as root without a password, which suits accounts
that log in with keys only:

```yaml
users_sudo_passwordless: true
users_accounts:
  - name: alice
    comment: Alice Example
    sudo: true
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... alice@example.com
```

The account's password is locked, so it cannot log in with one. Check the result on the host with `sudo --list --other-user=alice`.

To have `sudo` ask for the account's password instead, leave `users_sudo_passwordless` off and give the account a `password_hash`. Create the hash
on your workstation and store it in Ansible Vault:

```shell
mkpasswd --method=yescrypt
```

### Replace or revoke SSH keys

The list in `ssh_authorized_keys` replaces the account's `~/.ssh/authorized_keys`, including keys added by hand. To revoke a key, remove it from
the list. An empty list removes every key. Leave the option out to leave the file alone.

### Remove an administrator

Mark the account absent. Its home directory stays unless `users_remove_home` is set:

```yaml
users_accounts:
  - name: alice
    state: absent
```

To keep the account but take its root access, set `sudo: false` instead.

## Advanced use

### Upgrade from other archives

`upgrades_origins_patterns` replaces the distribution's list of archives. Each entry is an `Origins-Pattern` of unattended-upgrades; list the
security archive too, because the list replaces the default entirely:

```yaml
upgrades_origins_patterns:
  - origin=Debian,codename=${distro_codename}-security,label=Debian-Security
  - origin=Debian,codename=${distro_codename},label=Debian
  - origin=Docker,label=Docker CE
```

`apt-cache policy` shows the origin and label of each of the host's sources.

### Keep accounts the role does not list

The `users` role changes only the accounts in `users_accounts`. Accounts created by hand or by packages stay as they are, and so do the groups the
listed accounts are in beyond `sudo`.

## Troubleshooting and recovery

### A role stops on the first task

`Stop unless the host runs a supported release with systemd` names the system it found. The roles support only the systems in
[Get started][get_started]; on any other they stop before changing anything.

### The sysctl role stops because the kernel lacks a parameter

The message names the parameter. It is misspelled, or it belongs to a kernel module that is not loaded, such as the `nf_conntrack` parameters
before the first connection is tracked. Load the module at boot through `/etc/modules-load.d/` first, or remove the parameter. Nothing was written.

### The users role stops to avoid a lockout

The role does not remove root or the account Ansible connects through, does not empty that account's keys and does not take its `sudo`, because
the next run could not log in. Run that change from another administrator account. It also stops when an account would get `sudo` it cannot use:
give the account a `password_hash` or set `users_sudo_passwordless`.

### A group does not exist

`users_accounts` names a group the host does not have. Create it first, for example by installing the package that brings it, or remove it from
the list. Nothing was changed.

### An upgrade did not happen

Check that the timers run with `systemctl list-timers 'apt-daily*'` and read `/var/log/unattended-upgrades/unattended-upgrades.log`. A package
held back because it would remove another is upgraded only by hand, with `apt-get dist-upgrade`.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[get_started]: #get-started
[configure_the_roles]: #configure-the-roles
[common_tasks]: #common-tasks
[advanced_use]: #advanced-use
[troubleshooting_and_recovery]: #troubleshooting-and-recovery
[readme]: ../README.md
[security]: SECURITY.md
