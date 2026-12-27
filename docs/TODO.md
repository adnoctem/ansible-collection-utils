# ✅ TODOs - `ansible-collection-utils`

## ➕ Additions

## ✏️ Planned Changes

- [ ] In a later update or review after first publication, retire the Release workflow's `bootstrap` input and narrow the Checkov `CKV_GHA_7`
      suppression in `.github/linters/.checkov.yaml` to the remaining `sha` input.
- [ ] Confirm on the first GitHub Actions run that the test systems boot on GitHub's runners as they do on Docker Desktop with WSL 2, and record the
      duration of a Molecule job.
- [ ] Apply the collection from AWX once it runs, with the collection listed in the project's `collections/requirements.yml`.
- [ ] Remove the `meta-runtime[unsupported-version]` skip in `.github/linters/.ansible-lint.yml` once ansible-lint knows ansible-core 2.21.
- [ ] Support the Red Hat family once it is needed and tested: its codenames, a repository task file for dnf and a test system.
- [ ] Confirm on the first GitHub Actions run that the `runner` job applies `tests/runner/sysctl.yml` to the runner and that its second run reports
      no change.
- [ ] Test on a virtual machine that the parameters of the `sysctl` role are applied after a reboot, which the runner test approximates by
      restarting `systemd-sysctl.service`.
- [ ] Test on a virtual machine that `apt-daily-upgrade.timer` installs an upgrade and that `upgrades_reboot` reboots the host when one is due;
      containers neither wait for a timer nor reboot.

## 💡 Ideas

- [ ] Let the `users` role create the groups its accounts need, instead of stopping when one does not exist.
- [ ] Remove accounts that the `users` role created and that are no longer listed, which needs a record of what it created.

## 🔗 Links
