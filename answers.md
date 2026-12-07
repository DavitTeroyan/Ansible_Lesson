# Answers — Lesson 3

## 5.1 Check the connection
```bash
ansible web -m ping
ansible web -a "uptime"
ansible web -m setup -a "filter=ansible_distribution*"
ansible-playbook playbooks/01-ping.yml
```
Result: both servers `"ping": "pong"`, playbook `ok=3 changed=0`.

## 5.2 Install Nginx
```bash
ansible web -m apt -a "name=nginx state=present update_cache=yes" -b   # 1st: CHANGED, 2nd: SUCCESS
ansible web -m service -a "name=nginx state=started enabled=yes" -b
ansible web -m copy -a "src=files/index.html dest=/var/www/html/index.html mode=0644" -b
ansible web -a "curl -s localhost"
ansible-playbook playbooks/02-nginx-install.yml --check --diff
ansible-playbook playbooks/02-nginx-install.yml
```
Result: 1st install run `CHANGED` (Nginx was installed), 2nd `SUCCESS` (already installed, nothing to do).
Playbook after ad hoc: `ok=4 changed=0`. After fixing the page encoding: `changed=1` (only index.html).

## 5.3 Update Nginx
```bash
ansible web -m apt -a "name=nginx state=latest update_cache=yes" -b
ansible web -m service -a "name=nginx state=restarted" -b
ansible-playbook playbooks/03-nginx-update.yml
```
Result: Nginx already latest → `changed=0`, handler did not run.

## 5.4 Remove Nginx
```bash
ansible web -m service -a "name=nginx state=stopped enabled=no" -b
ansible web -m apt -a "name=nginx,nginx-common state=absent purge=yes autoremove=yes" -b
ansible-playbook playbooks/04-nginx-remove.yml
```
Result: Nginx removed, page no longer opens in the browser.

## 5.5 My tools
```bash
ansible-playbook playbooks/05-my-tools.yml   # 1st: changed=1, 2nd: changed=0
```

## Questions

**1. Why changed=0 on the second run? What is idempotency?**
Everything is already in the desired state, so Ansible changes nothing. Idempotency: running the same task many times gives the same result; only the first run makes changes.

**2. What does handlers: do, and when does Restart Nginx run?**
A handler runs only when a task notifies it. Restart Nginx runs only if the upgrade task reports `changed`, once, at the end of the play.

**3. Why -b / become for packages but not for ping?**
Installing packages changes system files and needs root. Ping only checks SSH and Python.

**4. Ad hoc vs playbook?**
Ad hoc for quick one-time tasks (uptime, restart a service). Playbooks for repeatable, multi-step work that is saved in git and shared. A playbook describes the desired state of servers.

**5. Why does a stopped instance still cost money?**
Its EBS volume (disk) still exists and is billed; Elastic IPs and snapshots too. Only terminate deletes everything.
