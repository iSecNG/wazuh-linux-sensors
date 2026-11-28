# Ansible role: wazuh_agent

Same result as `install.sh`: Wazuh agent, auditd ruleset, LAUREL and Falco. Linux only (Debian/Ubuntu, RHEL family, SUSE).

- Agent is installed **offline** from `roles/wazuh_agent/files/binaries/` ([naming](roles/wazuh_agent/files/binaries/README.md)).
- LAUREL and Falco are downloaded from upstream. On hosts without internet access, set `wazuh_install_laurel: false` / `wazuh_install_falco: false`.
- Sensor files are read from the repo root (`../auditd`, `../laurel`, `../falco`), not copied.

## Setup

```bash
ansible-galaxy collection install -r requirements.yml   # community.general, always needed
```

Needs Ansible ≥ 2.12 and SSH + sudo on targets.

## Run

Edit `inventory/group_vars/wazuh_agents.yml`, then:

```bash
ansible-playbook -i inventory/hosts.yml site.yml [--ask-vault-pass]
```

## Main variables

| Variable | Default | Notes |
|---|---|---|
| `wazuh_manager_address` | – | required |
| `wazuh_agent_version` | `4.14.9-1` | must match package filename |
| `wazuh_agent_group` | `default` | |
| `wazuh_registration_method` | `none` | `none`, `password`, `certificate` |
| `wazuh_registration_password` | – | password method, use vault |
| `wazuh_agent_cert_src` / `_key_src` / `wazuh_manager_ca_src` | – | certificate method |
| `wazuh_install_auditd` / `_laurel` / `_falco` | `true` | |
| `wazuh_sensor_localfiles` | `true` | `false` if the manager's `agent.conf` collects the sensor logs |
| `wazuh_custom_config_template` | – | your own `ossec.conf.j2` |
| `laurel_version` + `laurel_sha256` | – | override pin, set both |
| `laurel_build_from_source` | `false` | |

More defaults: `roles/wazuh_agent/defaults/main.yml`.

## Secrets

```bash
cp inventory/vault.yml.template inventory/vault.yml
ansible-vault encrypt inventory/vault.yml
```

## Good to know

- **Overwrites `ossec.conf`** with a minimal template (backup kept). Use `install.sh` to keep an existing config.
- No uninstall: run `sudo bash install.sh --uninstall` on the host.
- amd64/x86_64 packages only.
- Changing `wazuh_agent_version` upgrades the agent; registration is skipped if `client.keys` exists.

Testing: [TESTING.md](TESTING.md).
