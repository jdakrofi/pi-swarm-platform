# One-command Deploy

## 1) Create a site playbook

`ansible/playbooks/site.yml`
```yaml
- import_playbook: 01-baseline.yml
- import_playbook: 02-swarm.yml
- import_playbook: 03-platform.yml
- import_playbook: 04-monitoring.yml
```

## 2) Deploy everything

From repo root:

```bash
cd terraform && terraform apply -auto-approve && cd ..
cd ansible && ansible-playbook -i inventory/hosts.ini playbooks/site.yml && cd ..
```
