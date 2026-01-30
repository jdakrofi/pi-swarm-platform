# Ansible Baseline + Docker Install

## Install Ansible & collections

On your control machine:

```bash
sudo apt update
sudo apt install -y ansible
ansible-galaxy collection install community.general
ansible-galaxy collection install community.docker
```

## Connectivity test

```bash
cd ansible
ansible -i inventory/hosts.ini cluster -m ping
```

Expected: `pong` from each host.

## Baseline playbook

`ansible/playbooks/01-baseline.yml`
```yaml
- name: Baseline config on all nodes
  hosts: cluster
  become: true
  tasks:
    - name: Ensure python3 exists
      ansible.builtin.apt:
        name: python3
        state: present
        update_cache: yes

    - name: Install useful packages
      ansible.builtin.apt:
        name:
          - git
          - curl
          - vim
          - htop
        state: present
        
- name: Install Docker on all nodes
  hosts: cluster
  become: true
  tasks:

    - name: Install Docker from distro packages (simple path)
      ansible.builtin.apt:
        name:
          - docker.io
        state: present
        update_cache: yes

    - name: Install Docker SDK for Python (Debian package)
      ansible.builtin.apt:
        name: python3-docker
        state: present

    - name: Ensure docker is enabled and running
      ansible.builtin.service:
        name: docker
        enabled: true
        state: started

    - name: Add user to docker group
      ansible.builtin.user:
        name: "{{ ansible_user }}"
        groups: docker
        append: yes
```

Run it:

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/01-baseline.yml
cd ..
```

