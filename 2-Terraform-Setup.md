# Terraform Setup

Terraform is used here to define and generate:
- `ansible/inventory/hosts.ini`
- `ansible/group_vars/all.yml`

## 0) Prerequisites
```bash
sudo apt-get update
sudo apt-get install -y gnupg software-properties-common curl
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null
sudo apt-get update
sudo apt-get install -y terraform
terraform -version
```

## 1) Create variables

`terraform/variables.tf`
```hcl
variable "nodes" {
  type = map(object({
    host = string
    user = string
    role = string # manager|worker
  }))
}

variable "domain" {
  type    = string
  default = "pi.local"
}
```

## 2) Define your cluster config

`terraform/terraform.tfvars`
```hcl
nodes = {
  pi1 = { host = "192.168.1.100", user = "pi", role = "manager" }
  pi2 = { host = "192.168.1.102", user = "pi", role = "worker" }
  pi3 = { host = "192.168.1.103", user = "pi", role = "worker" }
  pi4 = { host = "192.168.1.104", user = "pi", role = "worker" }
}

domain = "pi.local"
```

## 3) Main terraform logic

`terraform/main.tf`
```hcl
terraform {
  required_version = ">= 1.5.0"
}

locals {
  manager = one([for k, v in var.nodes : k if v.role == "manager"])
  managers = { for k, v in var.nodes : k => v if v.role == "manager" }
  workers  = { for k, v in var.nodes : k => v if v.role == "worker" }
}

resource "local_file" "ansible_inventory" {
  filename = "${path.module}/../ansible/inventory/hosts.ini"
  content  = templatefile("${path.module}/inventory.tftpl", {
    managers = local.managers
    workers  = local.workers
  })
}

resource "local_file" "group_vars_all" {
  filename = "${path.module}/../ansible/group_vars/all.yml"
  content  = templatefile("${path.module}/group_vars_all.tftpl", {
    domain  = var.domain
    manager = local.manager
  })
}

output "manager" {
  value = local.manager
}
```

## 4) Inventory template

`terraform/inventory.tftpl`
```ini
[managers]
%{ for name, n in managers ~}
${name} ansible_connection=local ansible_host=${n.host} ansible_user=${n.user}
%{ endfor ~}


[workers]
%{ for name, n in workers ~}
${name} ansible_host=${n.host} ansible_user=${n.user}
%{ endfor ~}


[cluster:children]
managers
workers

[cluster:vars]
ansible_python_interpreter=/usr/bin/python3
```

## 5) Group vars template

`terraform/group_vars_all.tftpl`
```yaml
domain: "${domain}"
swarm_manager_hostname: "${manager}"

traefik_dashboard_host: "traefik.${domain}"
demo_app_host: "app.${domain}"

grafana_host: "grafana.${domain}"
prometheus_host: "prom.${domain}"
```

## 6) Run terraform

```bash
cd terraform
terraform init
terraform apply -auto-approve
cd ..
```

After this, Terraform generates:
- `ansible/inventory/hosts.ini`
- `ansible/group_vars/all.yml`
