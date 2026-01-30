# Create the Swarm Cluster

This creates Docker Swarm with:
- 1 manager
- N workers

`ansible/playbooks/02-swarm.yml`
```yaml
- name: Initialize swarm on manager
  hosts: managers
  become: true
  tasks:
    - name: Init swarm (if not already)
      community.docker.docker_swarm:
        state: present
        advertise_addr: "{{ ansible_host }}"

    - name: Get worker join token
      ansible.builtin.command: docker swarm join-token -q worker
      register: worker_token
      changed_when: false
      run_once: true

    - name: Set fact for worker token
      ansible.builtin.set_fact:
        worker_join_token: "{{ worker_token.stdout }}"
      run_once: true

- name: Join workers to swarm
  hosts: workers
  become: true
  tasks:
    - name: Join swarm
      community.docker.docker_swarm:
        state: join
        join_token: "{{ hostvars[groups['managers'][0]].worker_join_token }}"
        remote_addrs:
          - "{{ hostvars[groups['managers'][0]].ansible_host }}:2377"
        advertise_addr: "{{ ansible_host }}"
```

Run it:

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/02-swarm.yml
cd ..
```

Verify:

```bash
ssh pi@MANAGER_IP docker node ls
```
