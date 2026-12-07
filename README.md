# Lesson 3 — AWS + Ansible

Launch 2 EC2 servers (Ubuntu 24.04, t3.micro) and manage Nginx on them with Ansible:
first with ad hoc commands, then with playbooks.

## Structure
- `ansible.cfg` — Ansible settings
- `inventory.ini` — servers (`web` group); put your own public IPs
- `files/index.html` — page deployed to Nginx
- `playbooks/` — 5 playbooks
- `answers.md` — commands, results and answers to questions

## Playbooks
| File | What it does |
|---|---|
| `01-ping.yml` | Checks connection and prints uptime |
| `02-nginx-install.yml` | Installs, starts Nginx and deploys the page |
| `03-nginx-update.yml` | Upgrades Nginx, restarts via handler only if changed |
| `04-nginx-remove.yml` | Stops and removes Nginx |
| `05-my-tools.yml` | Installs git, curl, htop and creates user `deploy` |

## Run
```bash
ansible web -m ping
ansible-playbook playbooks/02-nginx-install.yml
```

> The `.pem` key is not in the repo. Servers were terminated after the lesson.
