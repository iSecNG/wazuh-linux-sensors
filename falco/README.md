# Falco

Ruleset, config drop-in and logrotate rule, deployed by `install.sh` and the Ansible role.

## Driver

| Driver | When | Needs |
|---|---|---|
| `modern_ebpf` | kernel ≥ 5.8 and `/sys/kernel/btf/vmlinux` exists | nothing |
| `kmod` | otherwise | compiler + kernel headers; rebuilds on every kernel update |

The installer warns on `kmod` fallback. Use `--skip-falco` if that's not acceptable.

## Upstream rules

- Upstream `falco_rules.yaml` stays loaded and takes precedence over this ruleset.
- `falcoctl-artifact-follow` is masked, so upstream rules only change when you deploy. To re-enable:

```bash
sudo systemctl unmask --now falcoctl-artifact-follow.service
```

## Local exclusions

Redefine `wz_user_known_activity` in `/etc/falco/rules.d/zz-local-tuning.yaml`, matching on `proc.exepath`:

```yaml
- macro: wz_user_known_activity
  condition: (proc.exepath = /opt/backup/bin/agent)
```
