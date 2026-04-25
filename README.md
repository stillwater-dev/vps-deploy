# vps-deploy

Lightweight VPS deployment tool — SSH-based, no agent required.

## Install

```bash
pip install -e .
# or
pip install paramiko scp pyyaml rich
```

## Config

Create `~/.vps_deploy.yaml`:

```yaml
servers:
  - name: my-vps
    host: 192.0.2.1
    user: root
    port: 22
    key: ~/.ssh/id_rsa
```

## Usage

```bash
# List configured servers
vps-deploy list

# Run a command
vps-deploy run my-vps "uptime"

# Upload a file
vps-deploy upload my-vps ./local.txt /tmp/remote.txt

# Execute a local script
vps-deploy exec my-vps ./setup.sh

# Run a playbook
vps-deploy deploy my-vps docker
vps-deploy deploy my-vps nginx
vps-deploy deploy my-vps basic
```

## Playbooks

Playbooks live in `~/.config/vps-deploy/playbooks/` or the bundled `playbooks/` directory.

```yaml
# example-playbook.yaml
vars:
  app_dir: /opt/myapp

steps:
  - name: "Update system"
    command: "apt-get update"

  - name: "Install dependencies"
    command: "apt-get install -y curl git"

  - name: "Clone app"
    command: "git clone https://github.com/user/repo.git {{ app_dir }}"
```
