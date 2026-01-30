# Deploy Traefik + Demo App

This deploys:
- Traefik reverse proxy + dashboard
- Demo app (whoami) routed through Traefik

## Traefik Stack Template

`ansible/templates/traefik-stack.yml.j2`
```yaml
version: "3.8"
services:
  traefik:
    image: traefik:v3.0
    command:
      - "--api.dashboard=true"
      - "--providers.docker.swarmMode=true"
      - "--providers.docker.endpoint=unix:///var/run/docker.sock"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
    ports:
      - "80:80"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
    deploy:
      placement:
        constraints:
          - node.role == manager
      labels:
        - 'traefik.enable=true'
        - 'traefik.http.routers.traefik.rule=Host(`{{ traefik_dashboard_host | default('traefik.lan') }}`)'
        - 'traefik.http.routers.traefik.service=api@internal'


networks:
  default:
    name: traefik-public
    external: true
```

## Demo App Stack Template

`ansible/templates/app-stack.yml.j2`
```yaml
version: "3.8"
services:
  whoami:
    image: traefik/whoami
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.whoami.rule=Host(`{{ demo_app_host | default('demo.lan') }}`)"
        - "traefik.http.routers.whomai.entrypoints=web"
    networks:
      - traefik-public

networks:
  traefik-public:
    external: true
```

## Platform playbook

`ansible/playbooks/03-platform.yml`
```yaml
- name: Deploy platform stacks on manager
  hosts: managers
  become: true
  vars:
    traefik_dashboard_host: "traefik.pi.lan"
  tasks:
    - name: Ensure traefik-public network exists
      community.docker.docker_network:
        name: traefik-public
        driver: overlay
        scope: swarm
        attachable: true

    - name: Render Traefik stack file
      ansible.builtin.template:
        src: ../templates/traefik-stack.yml.j2
        dest: /tmp/traefik-stack.yml

    - name: Deploy Traefik stack
      community.docker.docker_stack:
        name: traefik
        state: present
        compose:
          - /tmp/traefik-stack.yml

    - name: Render demo app stack file
      ansible.builtin.template:
        src: ../templates/app-stack.yml.j2
        dest: /tmp/app-stack.yml

    - name: Deploy demo app stack
      community.docker.docker_stack:
        name: demo
        state: present
        compose:
          - /tmp/app-stack.yml
```

Run:

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/03-platform.yml
cd ..
```

## DNS / Hosts entries

Point these names at your manager node IP:

- `traefik.pi.local`
- `app.pi.local`

Then open:
- `http://app.pi.local`
- `http://traefik.pi.local`

```bash
sudo nano /etc/hosts
192.168.1.101  traefik.pi.local app.pi.local grafana.pi.local prom.pi.local
ping -c 1 app.pi.local
```

