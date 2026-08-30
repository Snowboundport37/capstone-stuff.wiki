# Ansible + Semaphore Quickstart Documentation

## Server & Login Info

- Semaphore Web UI: `http://<semaphore-host>:3000/`
  - Login: `admin`
  - Password: set your own (do not publish it)
- VM login credentials:
  - Username: `awx`
  - Password: set your own (do not publish it)

## System Requirements

- Ubuntu 24.04 LTS (or similar)
- Ansible installed (`ansible --version` to verify)
- Semaphore installed and running as your Ansible web UI

## Directory Structure

~/ansible/
├── playbooks/
│   └── ping_test.yml
├── inventories/
│   └── hosts

## Step 1: Install Ansible

sudo apt update
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt update
sudo apt install ansible -y
ansible --version

## Step 2: Create Inventory File

mkdir -p ~/ansible/inventories
nano ~/ansible/inventories/hosts

(Add this line, then save:)
localhost ansible_connection=local

(Save and exit nano: Ctrl+O (enter), Ctrl+X)

## Step 3: Create a Test Playbook

mkdir -p ~/ansible/playbooks
nano ~/ansible/playbooks/ping_test.yml

(Paste the following, then save:)

---
- name: Test connectivity to all hosts
  hosts: all
  gather_facts: no
  tasks:
    - name: Ping each host
      ping:

(Save and exit nano: Ctrl+O (enter), Ctrl+X)

## Step 4: Initialize Git in Playbooks Directory

cd ~/ansible/playbooks
git init
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git add .
git commit -m "Initial commit"

## Step 5: Test Playbook Execution from CLI

ansible-playbook -i ~/ansible/inventories/hosts ~/ansible/playbooks/ping_test.yml

(You should see:)
ok: [localhost]

## Step 6: Add Playbooks to Semaphore

1. Log into the Semaphore web UI (`http://<semaphore-host>:3000/`)
   - Username/password: your Semaphore login (not published)
2. Create a Repository for `/home/awx/ansible/playbooks`
   - If using file path, make sure it's a git-initialized directory.
3. Add Inventory `/home/awx/ansible/inventories/hosts`
4. Create Task Template
   - Type: Ansible Playbook
   - Name: Test Ping
   - Playbook file: ping_test.yml
   - Inventory: select your hosts file

## Step 7: Run the Job in Semaphore

- Click **Run** on your Task Template
- Check output for `ok: [localhost]`

## Troubleshooting

| Issue                                            | Fix                                                                              |
|--------------------------------------------------|----------------------------------------------------------------------------------|
| Semaphore: "invalid gitfile format"              | Initialize repo with `git init`, commit playbooks                                 |
| Semaphore: Can't find playbook                   | Use correct path relative to repo root (`ping_test.yml` or `playbooks/ping_test.yml`) |
| Ansible can't find inventory                     | Ensure inventory file path is correct, file has permissions                       |

## References

- Ansible Documentation: https://docs.ansible.com/
- Semaphore Documentation: https://docs.semaphoreui.com/
