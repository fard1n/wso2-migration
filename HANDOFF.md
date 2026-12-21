# WSO2 migration handoff

**Current phase — architecture review.** Fardin wants to understand both systems and decide which parts to combine. The team runs PESB. Fardin built the Linux WSO2 lab. The production design is still open. Keep [transition-plan.md](transition-plan.md) empty until Fardin explicitly asks to populate it.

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

For an existing checkout, run `git status -sb` there first. If clean, run `git pull --ff-only`. Both diagrams work offline. Open the migration folder in Codex and paste this prompt.

> Read HANDOFF.md and agent.md. Continue our architecture review from Linux storage into PostgreSQL. Use the sibling wso2-docs/linux and PESB repositories. Explain how the two APIM databases differ from PESB’s platform and provider databases, then review storage, backup and failover. Distinguish lab evidence from proposals. Keep the transition plan empty and stay in discussion mode.

## Where we stopped

We finished the [LVM walkthrough](lvm.html). The example grows an 80 GB virtual disk to 120 GB. The APIM lab uses one root LV and a separate WSO2 log disk. The guide sizes that disk at 30 GB and records about 50 GB in the lab. Keeping spare space in the volume group and using a stable bind mount were suggestions. The documented layout allocates all remaining space to root.

**Suggested next discussion — PostgreSQL.** Start with the [database guide](https://github.com/fard1n/wso2-docs/blob/d338d80/linux/docs/database.md), [storage layout](https://github.com/fard1n/wso2-docs/blob/d338d80/linux/docs/storage.md) and [lab disk issue](https://github.com/fard1n/wso2-docs/blob/d338d80/linux/docs/challenges-pg-disk.md). The lab lesson was to verify which filesystem backs the data directory before database initialization. A running PostgreSQL cluster alone cannot confirm that placement.

- APIM shares `WSO2AM_DB` and `WSO2SHARED_DB` between nodes. The Linux notes keep the Carbon database local to each node. PESB’s SQL Server platform database and provider data have separate owners and purposes.
- PostgreSQL failover, restore testing, transport security, WAL placement and retention are open. Ask what happens when the database or load balancer fails, even if both APIM nodes are healthy.

## Evidence and open questions

| Topic | What the reviewed repositories establish |
|---|---|
| Current platform | [PESB at 110a890](https://github.com/SeerFate/PESB/tree/110a890) documents daily use. Caddy fronts APIM and MI 4.3 on one Compose host. Check the [handoff](https://github.com/SeerFate/PESB/blob/110a890/docs/HANDOFF.md) and [API inventory](https://github.com/SeerFate/PESB/blob/110a890/docs/PRODUCT_SURFACE.md) for actual rollout claims. The older December 5 overview predates Cross P38/P39. |
| Linux lab | [wso2-docs at d338d80](https://github.com/fard1n/wso2-docs/blob/d338d80/linux/AGENTS.md) records NGINX, APIM 4.7 failover, one MI 4.5 node and APIM analytics through Fluent Bit to OpenSearch Dashboards. MI-2 is planned. The Windows WSO2 lab is archived. PESB’s Cross Orchestrator remains a separate operational dependency. |
| Integration | The lab exposes existing HTTP APIs directly through APIM and uses MI JDBC for Phonebook. PESB routes SQL reads through MI to the .NET adapter. Preserve consumer behavior when evaluating each route. Check the crosswalk filter `department_code` against the generic MI forwarding template. |
| Certificates | The [certificate diagram](certificates.html) covers the Linux lab. NGINX trusts the exported APIM certificate. The shared self-signed APIM TLS certificate covers short names through wso-apim-9 and localhost. The lab uses HTTP for the Phonebook runtime call and HTTPS for Service Catalog registration. Production issuance and naming remain open. |

**Before implementation**, follow the encryption checklist in [agent.md](agent.md). The active APIM encryption mode and key consistency remain unverified. Preserve existing keys. Never paste actual key values into this repository or chat.

The [conversation archive](chat) covers the original review through the December 19 push and shutdown request. It includes earlier assumptions and later corrections. Use the linked source revisions for reproducibility and check newer changes before relying on them. This review used repository evidence. The running VMs were not inspected.
