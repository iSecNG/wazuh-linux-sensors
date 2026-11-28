# Testing

Ansible role: see [ansible/TESTING.md](ansible/TESTING.md).

## Rules on an installed host

```bash
sudo bash auditd/test/audit-test.sh --verbose
sudo bash falco/test/falco-test.sh --verbose
```

- Run from a real terminal; TTY-based checks skip over non-interactive SSH.
- Leaves no changes behind. Missing paths/binaries report `SKIP`.
- Expected on Ubuntu/Debian: all Falco checks pass; auditd skips `exec`, `exec_root_unattributed` (disabled), `remote_shell` (needs a listener), `interpreter` (`python3` is a symlink).

## Rule mapping on the manager

```bash
tail -1 /var/log/falco/events.json | /var/ossec/bin/wazuh-logtest -l /var/log/falco/events.json
tail -1 /var/log/laurel/audit.log  | /var/ossec/bin/wazuh-logtest -l /var/log/laurel/audit.log
```

- `-l` is required; without it nothing matches.
- Output goes to stderr; add `2>&1` to parse it.

## Installer across distributions

```bash
bash test/container-test.sh                              # debian:12 debian:13 ubuntu:24.04 almalinux:9
bash test/container-test.sh --target debian:13 --verbose
bash test/laurel-prebuilt-test.sh [--online]             # --online: re-check LAUREL sha256 pin
```

- Needs docker and cgroup v2, no root.
- Manager defaults to `192.0.2.1` (unroutable), so no stray agents get enrolled.
- Does **not** test anything kernel-side (auditd rules, Falco driver, events). Use a VM for that.

> **Never add `--privileged`.** The audit subsystem isn't namespaced: a privileged container would replace your host's audit rules, and `-e 2` would lock them until reboot.
