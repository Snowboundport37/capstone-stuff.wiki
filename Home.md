# Proxmox malware remediation lab

This is the public capstone hub on my personal GitHub, not the Champlain class wiki.

**Repo:** https://github.com/Snowboundport37/capstone-stuff

Team project. I am one of the authors. Private source stays in the class org until credentials are stripped from git history.

## Start here

- [Architecture](Architecture)
- [Detection and golden-image rebuild](Detection)
- [WannaCry remediation](WannaCry)
- [LokiBot remediation](LokiBot)
- [Original proposal](Proposal)

## Lab notes already on this wiki

- [Ansible and Semaphore](Ansible---Semaphore)
- [Complete tools documentation](Complete-Tools-Documentation)
- [Malware research](Malware-Research)
- [Progress report 1: ChatMock and n8n](Progress-Report‐1:-ChatMock-and-n8n-Automation-Integration)
- [Progress report 2: ChatMock, n8n, and Ansible](Progress-Report-2:-Integrated-ChatMock,-n8n,-and-Ansible-Automation-System)

## What shipped

Ansible + Proxmox + QEMU guest agent + PowerShell behavioral detection + WannaCry/LokiBot family playbooks + Velociraptor. Isolated malware VLAN, no internet during detonation.

Not Splunk. Not Cuckoo. Not YARA. Live lab IPs, VPN endpoints, and passwords are not published here.

## Profile

https://github.com/Snowboundport37
