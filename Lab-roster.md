# Lab roster

Roles and template VMIDs only. Live addresses, teammate hostnames, and the IP plan stay off this wiki.

The private tree has two inventory files. I am documenting **roles**, not contents.

- `inventories/hosts` — remediator and group membership. Had passwords and teammate hostnames. Not published.
- `inventories/base-vms.ini` — golden templates by role. Had the live address plan. Not published.

If I ever check in an example inventory, it will be `hosts.example` with documentation addresses, vault placeholders, and no human names. That file is not in the public repo yet.

Repo copy: [docs/inventories.md](https://github.com/Snowboundport37/capstone-stuff/blob/main/docs/inventories.md)

## Remediator

Ansible talks to the Proxmox node. That node is the remediator. Guest work is `qm` plus QEMU guest agent, not SSH into Windows. The inventory alias for that host is not written here. Neither is the management address.

Semaphore uses the same inventory. I am not publishing the Semaphore URL.

Hardware I will name: Dell PowerEdge rack server running Proxmox VE. Isolated malware VLAN. WAN-side bridge role: `vmbr3`.

## Golden templates

These are the clean disks we cloned from. VMID is the Proxmox template id. Role is the name we used in lab notes.

| Role | Template VMID | Why it exists |
| --- | ---: | --- |
| `fakenet` | 3000 | Fake network services on the detonation segment so malware has something to talk to that is not the internet. |
| `win10` | 3001 | Default Windows 10 golden image. Fallback rebuild target. |
| `win11` | 3002 | Windows 11 golden image. Rebuild map: win11 guests → 3002. |
| `winsrv` | 3003 | Windows Server golden image. Rebuild map: server guests → 3003. |
| `ubusrv` | 3004 | Ubuntu server. Linux services, Velociraptor server candidate. |
| `ubu` | 3005 | Ubuntu workstation-style guest. |
| `rocky` | 3006 | Rocky Linux. Second Linux baseline. |
| `kali` | 3007 | Offensive tooling guest, still on the isolated side. |
| `vyos` | 3008 | Routing / lab WAN edge. |
| `pfsense` | 3009 | Firewall on the isolated segment. |
| `vyos-gw` | 3010 | Gateway role, separate from the generic VyOS template. |
| `vyos-dhcp` | 3011 | DHCP for the lab segment. |
| `zeek` | 3012 | Network monitoring on the malware VLAN. |
| `malware` | 3013 | Dedicated detonation profile. Rebuild map: malware guests → 3013. |

## ASCII clones

Example user VMs were cloned from mixed templates. We called them ASCII clones. They are not golden images. They get hashed by `asciiVMs-sha256Collection.yaml` so a drift on a student clone does not look like a drift on template 3002. Domain join is mentioned in the private README. There is no standalone Active Directory project in the public story. If someone asks "did you build AD," the honest answer is: join was in the notes, not a published automation repo.

## Groups, conceptually

I will not paste group names that encode people. Conceptually the inventory had:

- a remediator / Proxmox host
- a set of golden templates (the table above)
- a set of running clones (Windows detonation targets, Linux utilities, network appliances)
- a collector (Velociraptor server) and the guests that should get agents

Windows clones are what `windows-behavioral-redeploy.yaml` iterates. Network appliances are what you do not detonate on.

## What will never be on this page

- Lab RFC1918 addresses
- VPN endpoints
- Teammate hostnames
- `ansible_password` / API tokens
- Semaphore and Proxmox UI locations

Those are the reason the private repo stays private.
