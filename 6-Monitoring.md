# Monitoring (Prometheus + Grafana)

Deploys:
- node-exporter (global mode across all nodes)
- Prometheus + Grafana (on manager)
- Routed through Traefik

## Prometheus config template

`ansible/templates/prometheus.yml.j2`
```yaml
global:
  scrape_intervals: 15s

scrape_configs:
  - job_name: "node"
    dns_sd_configs:
      - names:
          - "tasks.node-exporter"
        type: A
        port: 9100
```

## Monitoring stack template

`ansible/templates/monitoring-stack.yml.j2`
```yaml
version: "3.8"

services:
  node-exporter:
    image: prom/node-exporter
    deploy:
      mode: global
    command:
      - "--path.rootfs=/host"
    volumes:
      - "/:/host:ro,rslave"
    networks:
      - monitor

  prometheus:
    image: prom/prometheus
    deploy:
      placement:
        constraints:
          - node.role == manager
      labels:
        - 'traefik.enable=true'
        - 'traefik.http.routers.prom.rule=Host(`{{ prometheus_host | default('prometheus.lan')  }}`)'
        - 'traefik.http.routers.prom.entrypoints=web'
    volumes:
      - "prom-data:/prometheus"
      - "/tmp/prometheus.yml:/etc/prometheus/prometheus.yml:ro"
    networks:
      - monitor
      - traefik-public

  grafana:
    image: grafana/grafana
    deploy:
      placement:
        constraints:
          - node.role == manager
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.grafana.rule=Host(`{{ grafana_host | default('grafana.lan')  }}`)"
        - "traefik.http.routers.grafana.entrypoints=web"
    volumes:
      - "grafana-data:/var/lib/grafana"
    networks:
      - monitor
      - traefik-public


volumes:
  prom-data:
  grafana-data:

networks:
  monitor:
  traefik-public:
    external: true
```

## Playbook

`ansible/playbooks/04-monitoring.yml`
```yaml
- name: Deploy monitoring stack
  hosts: managers
  become: true
  tasks:
    - name: Ensure monitor overlay network exists
      community.docker.docker_network:
        name: monitor
        driver: overlay
        scope: swarm
        attachable: true

    - name: Render Prometheuse config
      ansible.builtin.template:
        src: ../templates/prometheus.yml.j2
        dest: /tmp/prometheus.yml

    - name: Render monitoring stack
      ansible.builtin.template:
        src: ../templates/monitoring-stack.yml.j2
        dest: /tmp/monitoring-stack.yml

    - name: Deploy monitoring stack
      community.docker.docker_stack:
        name: monitoring
        state: present
        compose:
          - /tmp/monitoring-stack.yml
```

Run:

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/04-monitoring.yml
cd ..
```

DNS/hosts entries:
- `grafana.pi.local`
- `prom.pi.local`

Open:
- `http://grafana.pi.local`
- `http://prom.pi.local`
