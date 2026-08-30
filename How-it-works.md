# How a run actually works

Plain sequence. No marketing. This is the path we used on the isolated Proxmox lab.

![loop](https://raw.githubusercontent.com/Snowboundport37/capstone-stuff/main/docs/images/remediation-loop.gif)

```mermaid
flowchart LR
    A[Deploy] --> B[Recon QGA]
    B --> C[Detonate]
    C --> D[Detect]
    D --> E{Known family?}
    E -->|yes, keep disk| F[In-guest cleanup]
    E -->|no / want clean| G[Rebuild same VMID]
    F --> H[Hash templates]
    G --> H
    H --> I[Report]
    I --> J[Tear down]
```

Filenames below live under `playbooks/proxHost/` in the private tree. Catalog with one paragraph each: [Playbook catalog](Playbook-catalog). Architecture: [Architecture](Architecture).

## 1. Deploy

Clone golden templates, set CPU / RAM / NIC, start. Several generations exist because we learned Proxmox clones the hard way:

- `deployment1-benchmark`
- `deployment1-remastered`
- `deployment2`
- `deployment2_backup`
- `nonProd-Scripts` (includes a credentials file that is **not** published)
- `singularVM-Deployment-MN.yaml` when we wanted one box, not the whole roster

I did not author every generation. Deployment is team work.

Templates and why each role exists: [Lab roster](Lab-roster).

## 2. Recon

- `QemuAgent_Online.yaml` — does the guest agent answer. If no, stop. Remediation through QGA with a dead agent is theater.
- `IP_collect.yaml` — record guest addressing for the run. Output is live lab data. Not published.

## 3. Detonate

Sample goes into an isolated Windows guest. No internet. FakeNet (template 3000) answers obvious callbacks. Zeek (template 3012) watches. pfSense (template 3009) sits on the segment. WAN-side bridge role is `vmbr3`. Snapshots before and after. Malware binaries are not on this wiki.

This is not Cuckoo. It is a Proxmox VM on a dead-end VLAN.

## 4. Detect

`windows-behavioral-redeploy.yaml` runs `windows-behavioral-detect.ps1` inside the guest via `qm guest exec`.

Signals, lookback in hours:

- hash-like / random filenames in Public, Downloads, ProgramData, Temp
- keyword files: `update`, `invoice`, `payload`, `wallet`, etc.
- HKLM / HKCU Run and RunOnce, especially AppData / Temp / powershell / bitsadmin paths
- high CPU-seconds or memory vs allowlisted processes
- PowerShell Operational 4104 burst: `iwr`, `DownloadString`, `FromBase64String`, `reg add`, `bitsadmin`

Scoring example we observed: `hashFiles.Count >= 3` → **+30**. `likely_infected` if the internal threshold is hit.

Knobs: `replace_infected`, `detection_score_threshold`. JSON report with a timeline.

Full scoring: [Detection](Detection).

## 5a. Family cleanup (keep the disk)

When we know the family and we want artifacts gone without recloning:

- WannaCry — `wannacry-remediation.yaml` + `wannacry-remediate.ps1`. Typical **20–90 seconds** once QGA is up. Processes `tasksche`, `mssecsvc`, `taskdl`, `taskse`, `WanaDecryptor`. Service `mssecsvc2.0`. Files `@WanaDecryptor@`, `@Please_Read_Me@.txt`, `*.wnry`, `*.wncry`. Modes Audit / Contain / Remediate / ReportOnly. [WannaCry](WannaCry).
- LokiBot — `lokibot-remediation.yaml` + `lokibot-remediate.ps1`. Indicators `loki`, `Downloads\Loki`, `AppData\Roaming\Loki`, `fre.php`. Keep `.pcap`. Scheduled-task cleanup. Optional C2 firewall blocks. Exit 0 only on `VERIFICATION RESULT: PASSED`. [LokiBot](LokiBot).
- Agent Tesla — same skeleton, thinner. [Agent Tesla](Agent-Tesla).

Staging helper for all three: `guest_stage_and_remediate.py`. IOC names: `iocs.json` (hashes discussable, binaries not published).

## 5b. Rebuild (want a clean disk)

If `replace_infected=true` and (`likely_infected` or `score >= detection_score_threshold`):

1. stop the VM
2. destroy it
3. clone the matching golden template onto the **same VMID**
4. reapply name / CPU / RAM / NIC
5. start

Map: win11 → 3002, server → 3003, malware → 3013, default 3001.

This takes **minutes per VM**, not five minutes for the lab, not 20–90 seconds. 20–90 seconds is WannaCry cleanup. Five minutes was a resume draft. The proposal comparison is under 24–48 hours automated versus 3–5 days manual.

## 6. Prove the template

- `baseVMs-Sha256Collection.yaml` hashes golden images
- `asciiVMs-sha256Collection.yaml` hashes ASCII clones (mixed-template user VMs)
- output: `vm-hashes/*.json`

[Integrity hashes](Integrity-hashes).

## 7. Collector, on the side

Velociraptor server (`siem/server.yaml`) and agents (`siem/agents.yaml`). Pulls more telemetry. Does **not** flip `likely_infected`. Not Splunk. [Velociraptor](Velociraptor).

## 8. Tear down

`removal_scripts` destroy lab VMs by pool or VMID range. Never point them at anything that is not this lab.

## Sanity first

`ping_test.yml` is how we proved Ansible and Semaphore could run anything at all. If ping fails, the rest of this page is irrelevant.

## Timing table

| Step | Honest number |
| --- | --- |
| WannaCry in-guest cleanup | 20–90 seconds. Heavier guests: a few minutes. |
| Detect + rebuild one VM | Minutes. Stop, destroy, clone, start. |
| Proposal target | Under 24–48 hours automated vs 3–5 days manual. |
| "Under five minutes" | Not a claim I will defend for detect-to-full-rebuild. |

## What this page is not

A runbook for a production SOC. A deploy guide for our lab. A substitute for the private playbooks. Those stay private because secrets went into git.
