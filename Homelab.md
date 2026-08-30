# Homelab: Proxmox malware lab on a Dell rack

This is not a second project invented for the GitHub profile. The homelab **is** the Champlain capstone rack. Same hypervisor, same golden images, same isolated VLAN.

Long form with the how-I-built-it steps: [docs/homelab.md in the public repo](https://github.com/Snowboundport37/capstone-stuff/blob/main/docs/homelab.md).

Team: Snowboundport37 (me), seraphim, seraphimgerber, ConnorEast.

## What sits on the floor

Dell PowerEdge rack server running Proxmox VE. Golden templates 3000–3013. Isolated malware VLAN with no internet during detonation. WAN-side bridge role `vmbr3`. pfSense, VyOS, Zeek, FakeNet. Ansible / Semaphore. Velociraptor as the collector.

Not Splunk. Not Cuckoo. Not YARA. Not a three-node cluster I never documented.

## How Proxmox is the security control plane

- Guest work is QEMU guest agent (`qm guest exec`), not WinRM on the malware VLAN.
- Rebuild clones the matching golden image onto the **same VMID**.
- SHA-256 of templates and ASCII clones so a restore is a known-good disk.
- `replace_infected=false` is detect-and-report so a bad extra-var does not wipe a range.

## Families that actually have playbooks

WannaCry, LokiBot, thinner Agent Tesla skeleton. I am not adding LockBit / Raspberry Robin / njRAT here because those are not in the tree.

## Next on this rack (not done)

Vault from day one. Management VLAN + 2FA on the Proxmox UI. Sigma/YARA beside the detector. Finish or drop Agent Tesla. One deployment playbook. Redacted sample JSON.

See [Architecture](Architecture), [Lab roster](Lab-roster), [How it works](How-it-works).
