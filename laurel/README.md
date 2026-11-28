# LAUREL

Turns auditd records into JSON for the agent. `install-laurel.sh` is called by `install.sh` and the Ansible role.

## Install path

- **x86_64:** static musl release, verified against the sha256 pinned in `install-laurel.sh`. No build tools needed.
- **Other architectures:** built from source (installs Rust via `rustup` if needed).
- Hash mismatch aborts; failed download falls back to a source build.

## Change version

Version and hash must change together:

```bash
sudo LAUREL_VERSION=v0.8.3 LAUREL_SHA256=<sha256> bash install.sh --manager 10.0.0.1
```

`LAUREL_VERSION` alone builds that tag from source.

## LDAP/SSSD hosts

The static binary can't use `nsswitch`, so group enrichment misses directory users ([#84](https://github.com/threathunters-io/laurel/issues/84)). The installer warns. Fix:

```bash
sudo LAUREL_BUILD_FROM_SOURCE=1 bash install.sh --manager 10.0.0.1
```

## SELinux

Without a policy, LAUREL crash-loops on SELinux hosts (`chown: /var/log/laurel: EACCES`). When SELinux is enabled, the installer:

1. installs `selinux-policy-devel`
2. downloads upstream's `contrib/selinux` policy (sha256-pinned)
3. builds and loads it (`semodule -i`)
4. relabels files with `restorecon`

LAUREL runs in a permissive `laurel_t` domain. Re-running the installer fixes older hosts; `--uninstall` removes the module.
