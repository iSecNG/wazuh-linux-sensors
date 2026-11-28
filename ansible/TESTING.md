# Testing the Ansible role

Both options need a reachable Wazuh manager.

## Docker (agent tasks only)

Containers can't run the sensors (kernel access), so they are switched off here.

```bash
cp test/authorized_keys_template test/authorized_keys
cat ~/.ssh/<key>.pub >> test/authorized_keys
(cd test && docker compose up -d --build)          # SSH on 2221 (deb), 2222 (rpm)
cp inventory/hosts-test.yml.template inventory/hosts-test.yml

ansible-playbook -i inventory/hosts-test.yml site.yml --extra-vars \
  "wazuh_manager_address=host.docker.internal wazuh_install_auditd=false wazuh_install_laurel=false wazuh_install_falco=false"

docker exec agent-deb systemctl status wazuh-agent
(cd test && docker compose down)
```

Containers run `privileged: true`; test use only.

## VMs (full run)

Point `inventory/hosts-test.yml` at your VMs, then:

```bash
ansible-playbook -i inventory/hosts-test.yml site.yml --extra-vars "wazuh_manager_address=<manager-ip>"
```

Check on the host:

```bash
sudo systemctl status wazuh-agent; sudo auditctl -l | wc -l; pgrep -a laurel
sudo systemctl is-active falco-modern-bpf
```

On the manager: `/var/ossec/bin/agent_control -l`. End-to-end rule tests: [../TESTING.md](../TESTING.md).

## Dry run

```bash
ansible-playbook -i inventory/hosts-test.yml site.yml --check --extra-vars "wazuh_manager_address=<manager-ip>"
```

Stops after the agent install step if the package would change. The LAUREL step is always skipped.
