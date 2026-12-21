# WSO2 migration handoff

**Current phase — architecture review.** Fardin wants to understand both systems and decide which parts to combine. The team runs PESB. Fardin built the Linux WSO2 lab. The production design is still open. Keep [transition-plan.md](transition-plan.md) empty until Fardin explicitly asks to populate it.

## Resume here — 2026-12-21

Continue with **standard ext4 partitions versus LVM for the PostgreSQL data and WAL disks**. Compare how each grows when VMware expands a VMDK. Fardin already understands PV, VG, LV and WAL. The lab used a standard data partition. The proposed 150 GB data and 50 GB WAL sizes and volume layout are still open. Then cover replication, failover and recovery.

The production choice is `*.parspc.local` from company PKI for internal APIM and MI TLS, pending CA approval. Keep public `*.parspc.ir` on NGINX. The wildcard covers one DNS label, including `wso-apim-1.parspc.local`. Short names and deeper subdomains do not match. Use FQDNs for verified connections. The lab still uses a self-signed certificate. Confirm renewal ownership and CA policy. Revisit Phonebook as a Caddy consumer later.

PESB uses a separate AES-256-GCM key for provider passwords in [SecretProtector.cs](https://github.com/SeerFate/PESB/blob/110a890/src/Pesb.Core/Security/SecretProtector.cs). Preserve it independently of APIM. The APIM 4.3 startup script imports the plant CA. Effective APIM keys and recovery remain unverified.

## Resume on another PC

From a fresh parent folder in PowerShell, clone the migration workspace first. The other two repositories are independent references and require their own GitHub access.

```powershell
git clone https://github.com/fard1n/wso2-migration.git
git clone https://github.com/fard1n/wso2-docs.git
git clone https://github.com/SeerFate/PESB.git
Set-Location wso2-migration
Start-Process .\lvm.html
Start-Process .\certificates.html
```

For an existing checkout, run `git status -sb` there first. If clean, run `git pull --ff-only`. Both diagrams work offline. Open the migration repository itself in Codex. [AGENTS.md](AGENTS.md) points to the reading order in [agent.md](agent.md). The only prompt needed is

> Continue.

## Earlier storage decisions

We finished the [LVM walkthrough](lvm.html). The example grows an 80 GB virtual disk to 120 GB. The original APIM lab allocates all remaining VG space to root and uses a separate WSO2 log disk. The guide sizes that disk at 30 GB and records about 50 GB in the lab. A stable bind mount for logs remains a suggestion.

**Fresh APIM installs.** The updated Linux storage guide places 4 GB of swap in `vg0/lv-swap` alongside a roughly 65 GB `lv-root`. Keep boot partitions outside LVM and leave about 8–9 GB free inside `vg0` on an 80 GB disk. The simulator documents the original lab with swap on `sda3` and the PV on `sda4`. New installations use `sda3` for the PV. Verify device names before copying commands.

**PostgreSQL references.** See the [database guide](https://github.com/fard1n/wso2-docs/blob/main/linux/docs/database.md), [storage layout](https://github.com/fard1n/wso2-docs/blob/main/linux/docs/storage.md) and [lab disk issue](https://github.com/fard1n/wso2-docs/blob/main/linux/docs/challenges-pg-disk.md). The lab lesson was to verify which filesystem backs the data directory before database initialization. A running PostgreSQL cluster alone cannot confirm that placement.

- APIM shares `WSO2AM_DB` and `WSO2SHARED_DB` between nodes. The Linux notes keep the Carbon database local to each node. PESB’s SQL Server platform database and provider data have separate owners and purposes.
- PostgreSQL failover, restore testing, transport security, WAL placement and retention are open. Ask what happens when the database or load balancer fails, even if both APIM nodes are healthy.

## Evidence and open questions

| Topic | What the reviewed repositories establish |
|---|---|
| Current platform | [PESB at 110a890](https://github.com/SeerFate/PESB/tree/110a890) documents daily use. Caddy fronts APIM and MI 4.3 on one Compose host. Check the [handoff](https://github.com/SeerFate/PESB/blob/110a890/docs/HANDOFF.md) and [API inventory](https://github.com/SeerFate/PESB/blob/110a890/docs/PRODUCT_SURFACE.md) for actual rollout claims. The older December 5 overview predates Cross P38/P39. |
| Linux lab | [wso2-docs at main](https://github.com/fard1n/wso2-docs/blob/main/linux/AGENTS.md) records NGINX, APIM 4.7 failover, one MI 4.5 node and APIM analytics through Fluent Bit to OpenSearch Dashboards. MI-2 is planned. The Windows WSO2 lab is archived. PESB’s Cross Orchestrator remains a separate operational dependency. |
| Integration | The lab exposes existing HTTP APIs directly through APIM and uses MI JDBC for Phonebook. PESB routes SQL reads through MI to the .NET adapter. Preserve consumer behavior when evaluating each route. Check the crosswalk filter `department_code` against the generic MI forwarding template. |
| Certificates | The [certificate diagram](certificates.html) covers the Linux lab. NGINX trusts the exported APIM certificate. The shared self-signed APIM TLS certificate covers short names through wso-apim-9 and localhost. The lab uses HTTP for the Phonebook runtime call and HTTPS for Service Catalog registration. Production uses company PKI by design. Wildcard issuance awaits PKI approval. |

**Before implementation**, follow the encryption checklist in [agent.md](agent.md). The active APIM encryption mode and key consistency remain unverified. Preserve existing keys. Never paste actual key values into this repository or chat.

The [conversation archive](chat) includes the original review and the request for continuity across PCs. It includes earlier assumptions and later corrections. Use the linked source revisions for reproducibility and check newer changes before relying on them. This review used repository evidence. The running VMs were not inspected.
