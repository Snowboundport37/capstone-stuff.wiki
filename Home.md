# Proxmox malware remediation lab

This is the public capstone hub on my personal GitHub, not the Champlain class wiki.

**Repo:** [github.com/Snowboundport37/capstone-stuff](https://github.com/Snowboundport37/capstone-stuff)

I am Andrei Gorlitsky. This is a **team** senior capstone for Champlain College (B.S. Computer Networking & Cybersecurity, May 2026). Private git history includes Snowboundport37 (me), seraphim, seraphimgerber, and ConnorEast. I wrote a lot of the detection and remediation loop. I did not write every playbook. Ask me which files are mine.

The private source stays in the class org until credentials are stripped from git history. This wiki is the writeup. It will not deploy a lab.

![banner](https://raw.githubusercontent.com/Snowboundport37/capstone-stuff/main/docs/images/banner.gif)

I built this, with teammates, because manual malware cleanup in a teaching lab is slow and inconsistent. Hidden persistence (Run keys, services, tasks, leftover files) survives a casual AV pass. We wanted a repeatable path: infect an isolated VM, observe it, clean it or rebuild it from a golden image, and write down what happened.

The loop:

![loop](https://raw.githubusercontent.com/Snowboundport37/capstone-stuff/main/docs/images/remediation-loop.gif)

---

## What shipped

Ansible + Semaphore + Proxmox VE + QEMU guest agent + PowerShell behavioral detection + WannaCry / LokiBot family playbooks + Velociraptor. Isolated malware VLAN. No internet during detonation. SHA-256 on golden images and ASCII clones.

**Not Splunk. Not Cuckoo. Not YARA.** Live lab IPs, VPN endpoints, teammate hostnames, Semaphore URLs, and passwords are not published here.

If you open [Complete tools documentation](Complete-Tools-Documentation), it lists Terraform, Pulumi, and other logos we researched. Treat that page as research notes. **The stack that shipped is Ansible, Proxmox, QGA, PowerShell, and Velociraptor.**

Timing, without the resume inflation:

- WannaCry in-guest cleanup: typically **20–90 seconds** once the guest agent is up.
- Detect + rebuild one VM: **minutes** (stop, destroy, clone, start).
- Proposal target: **under 24–48 hours** automated versus **3–5 days** manual. Private README: sub-48-hour automated versus multi-day manual.
- Not "detect to full lab rebuild under five minutes." That number is not what the code does.

---

## Start here

- [How it works](How-it-works) — deploy, detonate, detect, clean or rebuild
- [Architecture](Architecture)
- [Homelab](Homelab) — the Dell/Proxmox rack and how we stood it up
- [Detection and golden-image rebuild](Detection)
- [Playbook catalog](Playbook-catalog)
- [Lab roster](Lab-roster) — roles and template VMIDs only
- [Integrity hashes](Integrity-hashes)
- [Velociraptor](Velociraptor) — the collector, not Splunk
- [WannaCry](WannaCry)
- [LokiBot](LokiBot)
- [Agent Tesla](Agent-Tesla) — sketched, thinner, said plainly
- [Original proposal](Proposal) — as submitted. This Home page is what we actually built.

Repo mirrors of the same facts: [README](https://github.com/Snowboundport37/capstone-stuff/blob/main/README.md) and the files under `docs/`.


## Demo videos

Public team recordings, on [Connor East's playlist](https://www.youtube.com/playlist?list=PLPkOvo_i1rSDxZFL3YeICP31tdbLC-tmu):

- [Deploy student VMs script](https://www.youtube.com/watch?v=VHfKWpawOFY) (9:20)
- [Student VM removal script](https://www.youtube.com/watch?v=MjnJpV9ePZ0) (5:41)
- [Video evidence of usability](https://www.youtube.com/watch?v=q4kTlXVMoHI) (13:36)

The fourth clip was school-login only on YouTube. The 1080p copy lives in the public repo:

**[capstone demo, 1080p](https://github.com/Snowboundport37/capstone-stuff/blob/main/docs/videos/capstone-demo-1080p.mp4)** (10:58, 1920x1080)


---

## Architecture in one picture

![architecture](https://raw.githubusercontent.com/Snowboundport37/capstone-stuff/main/docs/images/architecture.gif)

```mermaid
flowchart TD
    A[Ansible / Semaphore] --> B[Proxmox host]
    B --> C["qm + QEMU guest agent"]
    C --> D[Windows guests]
    C --> E[Linux guests]
    C --> F[Velociraptor server VM]
    C --> G[Isolated segment]
    D --> H["windows-behavioral-detect.ps1"]
    H --> I{Score vs threshold}
    I -->|known family| J["WannaCry / LokiBot in-guest cleanup"]
    I -->|high score / replace_infected| K["stop, destroy, clone golden image, start"]
    I -->|report only| L[JSON report]
    J --> L
    K --> L
    G --> G1[pfSense]
    G --> G2[Zeek]
    G --> G3[FakeNet]
    F --> M[Guest agents on the chosen bridge]
```

Hardware I will name: a Dell PowerEdge rack server running Proxmox VE. The proposal said R340; later notes said R430. I am not picking a fight with the asset tag on a wiki. Isolated malware VLAN. WAN-side bridge role: `vmbr3`. pfSense, Zeek, FakeNet on the segment.

---

## How a run actually works

1. **Deploy** from golden templates (`deployment1-benchmark`, `deployment1-remastered`, `deployment2`, `deployment2_backup`, `singularVM-Deployment-MN.yaml`). Several generations. Team work.
2. **Recon.** `QemuAgent_Online.yaml` confirms the guest agent. `IP_collect.yaml` records addressing for the run. If QGA is down, we do not remediate.
3. **Detonate** on the isolated VLAN. No internet. Snapshots on.
4. **Detect** with `windows-behavioral-redeploy.yaml` / `windows-behavioral-detect.ps1`. Score file, persistence, process, and PowerShell 4104 signals. Example we observed: `hashFiles.Count >= 3` → +30.
5. **Either** family cleanup (`wannacry-remediation.yaml`, `lokibot-remediation.yaml`, sketched `agenttesla-remediation.yaml`) **or** rebuild the same VMID from the golden map (win11 → 3002, server → 3003, malware → 3013, default 3001).
6. **Hash** templates and ASCII clones (`baseVMs-Sha256Collection.yaml`, `asciiVMs-sha256Collection.yaml` → `vm-hashes/*.json`).
7. **Tear down** with `removal_scripts` when the session is over.

Details: [How it works](How-it-works), [Playbook catalog](Playbook-catalog).

---

## Lab notes already on this wiki

These pages were here before this rewrite. I am leaving them alone on purpose.

- [Ansible and Semaphore](Ansible---Semaphore) — early quickstart. Treat hostnames and URLs on that page as placeholders. Do not use them as a lab map.
- [Complete tools documentation](Complete-Tools-Documentation) — **research notes**, including tools we did not ship (Terraform, Pulumi, others).
- [Malware research](Malware-Research) — early family research. What we actually detonated and cleaned is WannaCry, LokiBot, and a sketched Agent Tesla path.
- [Progress report 1: ChatMock and n8n](Progress-Report‐1:-ChatMock-and-n8n-Automation-Integration) — integration experiments, not the remediation loop.
- [Progress report 2: ChatMock, n8n, and Ansible](Progress-Report-2:-Integrated-ChatMock,-n8n,-and-Ansible-Automation-System) — same era.

If a research page disagrees with this Home page, this Home page wins for "what shipped."

---

## What is public vs still private

Public: architecture, scoring, family writeups, playbook filenames, roles, template VMIDs, honest tool names, the original proposal.

Private: Ansible source, live inventories, passwords, `credentials.yaml`, teammate hostnames, the IP plan, Semaphore, malware binaries, live report host rows.

Secrets went into git. That is why you are reading a wiki instead of cloning the class repo.

---

## Team

- Snowboundport37 — Andrei Gorlitsky
- seraphim
- seraphimgerber
- ConnorEast

I was one of the two people who committed the most. That is not solo authorship.

## Profile

[github.com/Snowboundport37](https://github.com/Snowboundport37)
