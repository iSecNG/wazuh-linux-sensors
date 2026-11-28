# Manager-side setup

These rules go on the **Wazuh manager**, not the agents.

## Deploy

```bash
install -o wazuh -g wazuh -m 0660 wazuh/rules/*.xml /var/ossec/etc/rules/
/var/ossec/bin/wazuh-analysisd -t    # must pass before restart
systemctl restart wazuh-manager
```

- Keep the filename prefixes: files load in order, and exclusions reference detection rules.
- Changes only apply after a restart (`wazuh-logtest` included).

| File | IDs | Contents |
|---|---|---|
| `223000-det-laurel-generic.xml` | 223100–223399 | auditd/LAUREL detections |
| `224000-excl-laurel-generic.xml` | 224000–224099 | auditd/LAUREL exclusions |
| `225000-det-falco-generic.xml` | 225100–225399 | Falco detections |
| `226000-excl-falco-generic.xml` | 226000–226099 | Falco exclusions |

## Gotchas

- Put your own noise in the `excl` files, not the `det` files.
- Falco rules are matched **by name**. Renaming one in `wazuh-falco-rules.yaml` drops it to a generic rule without its MITRE mapping.
- LAUREL rules expect `SYSCALL.key`, `SYSCALL.exe`, `SYSCALL.comm`. Falco rules use `rule`, `priority`, `output_fields.*`. Check with `wazuh-logtest` (see [../TESTING.md](../TESTING.md)).

## Central log collection

Add to `/var/ossec/etc/shared/<group>/agent.conf` and remove the installer's blocks from each agent's `ossec.conf`:

```xml
<agent_config>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/laurel/audit.log</location>
  </localfile>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/falco/events.json</location>
  </localfile>
</agent_config>
```
