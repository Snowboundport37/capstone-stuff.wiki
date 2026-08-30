# How a run actually works

This is the path we used. Same facts as the [README](https://github.com/Snowboundport37/capstone-stuff/blob/main/README.md). Architecture picture is on [Architecture](Architecture). Scoring is on [Detection](Detection). Every filename is in the [Playbook catalog](Playbook-catalog).

![loop](https://raw.githubusercontent.com/Snowboundport37/capstone-stuff/main/docs/images/remediation-loop.gif)

## How a run actually works

This is the path we used. It is not magic.

1. **Deploy.** A deployment playbook clones golden templates, sets CPU / RAM / NIC, and starts the guests. Several generations exist (`deployment1-benchmark`, `deployment1-remastered`, `deployment2`, a backup of `deployment2`, plus `singularVM-Deployment-MN.yaml`). They grew in the usual student-project way: first version that worked, then a rewrite, then another. I am not going to pretend they are one elegant module.
2. **Recon.** `QemuAgent_Online.yaml` asks whether the guest agent answers. `IP_collect.yaml` records guest addressing for the run. If QGA is down, remediation does not start. That check exists because we burned time talking to dead agents.
3. **Detonate.** Sample goes into an isolated Windows guest. No internet. FakeNet answers the obvious callbacks. Zeek watches the segment. Snapshots exist so a bad run is not the end of the afternoon.
4. **Detect.** `windows-behavioral-redeploy.yaml` pushes `windows-behavioral-detect.ps1` into the guest via QGA, scores the signals below, and writes a JSON report with a per-VM timeline.
5. **Either cleanup or rebuild.**
   - Known family, we want artifacts gone but the disk kept: `wannacry-remediation.yaml` or `lokibot-remediation.yaml` stages a PowerShell script and runs it as SYSTEM. Agent Tesla has the same shape and is thinner.
   - Unknown or we just want a clean box: if `replace_infected=true` and (`likely_infected` or `score >= detection_score_threshold`), the playbook stops the VM, destroys it, clones the matching golden template onto the **same VMID**, reapplies name / CPU / RAM / NIC, and starts it.
6. **Prove the template.** SHA-256 collection playbooks hash the base VMs and the ASCII clones. Results land in `vm-hashes/*.json`. That is how we argue the golden image did not drift between runs.
7. **Tear down when we are done.** Removal scripts destroy lab VMs by pool or VMID range. Do not point those at anything that is not this lab.

Typical timing, once QGA is up:

| Step | Honest number |
| --- | --- |
| WannaCry in-guest cleanup | 20–90 seconds. Heavier guests: a few minutes. |
| Detect + rebuild one VM | Minutes. Stop, destroy, clone, start. Not five minutes for the whole lab. |
| Proposal target | Under 24–48 hours automated vs 3–5 days of manual artifact chasing. |

Private README metric: sub-48-hour automated versus multi-day manual. That is the claim I will defend.

---

