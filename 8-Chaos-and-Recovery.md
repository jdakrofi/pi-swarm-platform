# Chaos and Recovery Drills

These exercises validate that your automation can recover production-like failures.

---

## Drill A — Kill a service and recover

On manager node:

```bash
docker service rm demo_whoami
```

Recover by redeploying the stack:

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/03-platform.yml
```

---

## Drill B — Power off a worker node

1. Shutdown one worker (example pi3):
```bash
sudo shutdown now
```

2. Observe node state from manager:
```bash
docker node ls
```

3. Confirm app still works:
- `http://app.pi.local`

4. Power the node back on and ensure it rejoins.

Optional recovery run:
```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/02-swarm.yml --limit pi3
```

