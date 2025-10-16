# Progress Report 2: Integrated ChatMock, n8n, and Ansible Automation System

**Edited by Andrei Gorlitsky · Oct 20, 2025**

---

## Project Overview

Building on last week's work, this phase focused on integrating **ChatMock**, **n8n**, and **Ansible** into a unified automation system hosted on a Proxmox virtual machine.

The goal is to create an intelligent automation platform capable of interpreting user input through ChatMock, routing commands via n8n, and executing them automatically through Ansible — all locally hosted and fully open source.

In this system:
- **ChatMock** interprets natural-language commands and forwards them as structured API calls.
- **n8n** acts as the workflow engine, connecting ChatMock's inputs to automation actions.
- **Ansible** handles infrastructure deployment, remediation, and configuration management.

---

## Objectives for the Week

1. Deploy and verify **Ansible** alongside ChatMock and n8n on the same VM.
2. Create a communication pipeline connecting all three tools.
3. Demonstrate an end-to-end workflow using ChatMock → n8n → Ansible.
4. Measure performance, resource usage, and execution reliability.

---

## Work Completed

### 1. Ansible Deployment

- Installed **Ansible v2.17.0** on the Ubuntu VM.
- Configured an **inventory file** with local and remote test hosts.
- Created base playbooks for:
  - Package installation
  - Service restarts
  - Log retrieval
- Verified **SSH key-based authentication** for agentless remote execution.

### 2. n8n Workflow Integration

- Added an **HTTP Trigger node** in n8n listening on `/chatmock/api`.
- Built **Function nodes** to parse incoming JSON from ChatMock and format it for Ansible.
- Used the **Execute Command node** to run ansible-playbook /etc/ansible/playbooks/<playbook>.yml
- Tested successful playbook execution using a "ping" playbook.

### 3. ChatMock API Enhancement

Added a new REST endpoint in ChatMock for Ansible request forwarding.

This endpoint enables ChatMock to forward automation requests directly to n8n for processing.

### 4. End-to-End Integration Test

**Test Command:**
"ChatMock, deploy Apache on the webserver."

**Workflow:**
1. ChatMock interprets the input and sends structured JSON to n8n.
2. n8n processes the data and triggers the correct Ansible playbook.
3. Ansible installs and configures Apache on the target host.
4. n8n returns the success response to ChatMock's output.

**Result:**  
The deployment completed successfully in under 7 seconds, demonstrating smooth communication and execution across all components.

---

## Technical Overview

| Component    | Version        | Role                          | Notes                                      |
|--------------|----------------|-------------------------------|--------------------------------------------|
| ChatMock     | Python 3.11    | AI conversational API         | Flask server on port 8000                  |
| n8n          | Node 18 LTS    | Workflow automation engine    | Runs via systemd on port 5678              |
| Ansible      | 2.17.0         | Configuration management      | Executes playbooks from `/etc/ansible/playbooks` |
| OS           | Ubuntu 22.04   | Host VM                       | 4 vCPUs, 6 GiB RAM                         |
| Hypervisor   | Proxmox VE 8.4 | Virtualization layer          | Hosted on Dell PowerEdge R340              |

---

## Challenges Encountered

- Flask (ChatMock) and n8n initially conflicted during parallel restarts.
  - Required custom systemd dependency order to ensure n8n launched before ChatMock.
- Large Ansible playbooks briefly spiked CPU usage; mitigated by setting `forks = 3` in `ansible.cfg`.
- Needed to validate JSON structure from ChatMock before passing to n8n to prevent malformed automation requests.

---

## Next Steps

- Implement API authentication between ChatMock and n8n using bearer tokens.
- Containerize each service for better resource isolation.
- Build an n8n dashboard to visualize playbook results and system health.
- Document the system architecture and finalize the workflow diagram for Capstone reporting.

---

## References

- [Ansible Documentation](https://docs.ansible.com/)
- [n8n Workflow Automation Docs](https://docs.n8n.io/)
- [ChatMock GitHub Repository](#)
- [Systemd Service Configuration](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
- [Flask REST API Reference](https://flask.palletsprojects.com/)

---

**End of Progress Report 2**