# wazuh-linux-sensors

Installs a [Wazuh](https://wazuh.com/) agent with two sensors:

- **auditd + [LAUREL](https://github.com/threathunters-io/laurel)**: audit trail and compliance record
- **[Falco](https://falco.org/)**: behavioural detection

Supports Ubuntu/Debian, RHEL/AlmaLinux/Rocky, Fedora, Amazon Linux, openSUSE/SLES.

## Install

```bash
sudo bash install.sh --manager <manager-ip-or-fqdn>
```

- Installs the agent, auditd with `99-wazuh.rules`, LAUREL and Falco (`modern_ebpf`).
- Adds `<localfile>` entries for `/var/log/laurel/audit.log` and `/var/log/falco/events.json`.
- Exits `0` only if all services run **and** the agent is enrolled.

For fleets, use the [Ansible role](ansible/README.md).

## Options

| Flag | Purpose |
|---|---|
| `--manager <addr>` | Manager IP/FQDN (required) |
| `--agent-group <groups>` | Comma-separated groups |
| `--wazuh-version <ver>` | Pin agent version |
| `--package-path <path>` | Local `.deb`/`.rpm` (air-gapped) |
| `--skip-auditd`, `--skip-laurel`, `--skip-falco` | Leave a sensor out |
| `--dry-run`, `--verbose` | Preview / echo commands |
| `--uninstall` | Remove everything |

- `install.sh --help` lists all flags.
- Every flag also works as an env var (`WAZUH_MANAGER=...`); flags win.
- Pass the enrollment password via env, not CLI (visible in `ps`):

```bash
sudo WAZUH_REGISTRATION_PASSWORD="$(cat /root/.wazuh-pass)" bash install.sh --manager 10.0.0.1
```

> If the agent is already installed, `--manager` and `--agent-group` have no effect. Edit `ossec.conf` or purge the agent first.

## Who detects what

| | auditd + LAUREL | Falco |
|---|---|---|
| Covers | logins, accounts, sudoers/PAM, persistence files, time, self-integrity | reverse shells, world-writable exec, credential reads, priv-esc, setuid backdoors, anti-forensics, tampering |
| Wazuh rules | `223000-det-laurel-generic.xml` | `225000-det-falco-generic.xml` |

- One action, one alert: where both see it, auditd's rule is level 3 and Falco alerts.
- Each sensor watches the other's config, so disabling one gets recorded.
- MITRE ATT&CK IDs are mapped in both rulesets.

## More

- [wazuh/README.md](wazuh/README.md): deploy rules on the manager
- [laurel/README.md](laurel/README.md): LAUREL pinning, SELinux
- [falco/README.md](falco/README.md): driver choice
- [TESTING.md](TESTING.md): test scripts and container harness

## Uninstall

```bash
sudo bash install.sh --uninstall
```

Keeps `/var/log/laurel` and `/var/log/falco` (forensic data) and any distribution-provided `audit.rules`.

## Built on

| Project | License |
|---|---|
| [Wazuh](https://github.com/wazuh/wazuh) | GPL-2.0 |
| [Linux Audit](https://github.com/linux-audit/audit-userspace) | GPL-2.0+ |
| [LAUREL](https://github.com/threathunters-io/laurel) | GPL-3.0+ |
| [Falco](https://github.com/falcosecurity/falco) + [rules](https://github.com/falcosecurity/rules) | Apache-2.0 |
| [Ansible](https://github.com/ansible/ansible) + [community.general](https://github.com/ansible-collections/community.general) | GPL-3.0+ |
| [MITRE ATT&CK®](https://attack.mitre.org/) | [Terms of use](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/) |

Fetched from upstream at install time, not vendored. Versions and pins: [`sbom.cdx.json`](sbom.cdx.json).

## License

Business Source License 1.1, see [LICENSE](LICENSE). Free for personal non-commercial use, non-profits/NGOs and customers with a service agreement; other production use needs a commercial license. Becomes Apache 2.0 on 2030-05-05. Contact sales@isecng.de.
