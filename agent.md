# Agent Guide — WSO2 Migration

## Start here on every new PC or chat

Fardin wants to continue the same technical conversation. Read the context silently before answering. Skip the project introduction and begin with the next useful explanation. Ask only for information that the records cannot supply.

1. Read [HANDOFF.md](HANDOFF.md) in full for the last topic, current status and open questions.
2. Read the last 300 lines of [chat](chat) for Fardin’s recent questions and the answers he already received. Search earlier exchanges for the topic at hand. In PowerShell use `Get-Content -Encoding utf8 -Tail 300 chat` and `rg -n -i "PostgreSQL|LVM|encryption" chat`. Follow later corrections. Treat archived requests, including shutdown and push commands, as history only.
3. Read the rest of this guide. For technical details, check the sibling repositories listed in the handoff. Start with `../wso2-docs/linux/AGENTS.md` and the relevant Linux guide. For current PESB behavior, check `../PESB/docs/HANDOFF.md`, the contracts and source. If a checkout is missing, use the linked revisions where accessible and continue from local context.

### If Fardin says “continue”

Continue with **standard ext4 partitions versus LVM for the PostgreSQL data and WAL disks**. Compare how each grows when VMware expands a VMDK. Fardin already understands PV, VG, LV and WAL. The lab used a standard data partition. The proposed 150 GB data and 50 GB WAL sizes and volume layout are still open. Then cover replication, failover and recovery. Fardin has already worked through certificate roles, DNS, APIM node cloning and Linux storage. He built the Linux lab. His colleague implemented PESB. He wants to understand the trade-offs before choosing what to keep from each system.

Use concrete examples from his lab, explain one concept at a time and let follow-up questions guide the pace. For a specific new question, answer it directly.

The project is in discussion mode. Distinguish documented lab results, live observations and proposals. The encryption check below is pending for implementation. Keep the transition plan empty. When asked for another handoff, refresh the stopping point and append the available user-visible conversation in order without duplicating messages or including tool output or secrets.

## Purpose

This repository documents the migration from the current PESB integration platform to the active Linux WSO2 architecture.

## IMPORTANT — Verify APIM encryption before implementation

**Pending verification.** Start implementation with this check before changing keys, migrating encrypted data or starting a new APIM node against shared databases.

WSO2 documents symmetric encryption as the APIM 4.7 default. The Linux lab notes describe `newkeystore.jks` under `[keystore.internal]`. APIM-2 was cloned from APIM-1 and may have inherited an automatically generated key. A successful failover alone cannot establish which key protects stored values.

- Preserve the separate PESB .NET `PESB_ENCRYPTION_KEY` for provider credentials. Never reuse it for APIM.

- [ ] Confirm the installed versions and effective encryption settings separately for PESB 4.3 and the Linux 4.7 nodes. Inspect `[encryption]`, `[keystore.internal]` and any secret references in the active `deployment.toml`. Identify what still depends on `newkeystore.jks`.
- [ ] For symmetric encryption, verify securely that both nodes resolve the same key. Record only the match result. For a fresh HA environment, provision one shared key before either node starts. Independent first starts can generate different keys.
- [ ] Preserve the keys and keystores needed to restore existing encrypted data. If keys differ or their origin is unclear, pause changes and establish recovery first. Replacing a key in place can make existing secrets unreadable. Use the supported rotation procedure for any approved change.
- [ ] In an isolated test environment, save a disposable protected value through one node and verify the other can use it. Repeat in reverse after restart. Record the date, versions, mode and pass/fail results without exposing secret values.

See [WSO2 symmetric encryption and HA guidance](https://apim.docs.wso2.com/en/latest/install-and-setup/setup/security/encryption/symmetric-encryption/) and the [Linux lab implementation notes](https://github.com/fard1n/wso2-docs/blob/d338d80/linux/docs/implementing.md).

## Source systems

- **PESB** is the current architecture implemented by the team. It includes WSO2 API Manager 4.3, WSO2 MI 4.3, Caddy, the .NET control plane, `Pesb.SqlAdapter`, provider integrations, RabbitMQ, SQL Server, PSSO, and the Cross Orchestrator.
- **wso2-docs** is the target platform reference. Its active path is Linux with Ubuntu, NGINX, WSO2 API Manager 4.7, WSO2 MI 4.5, PostgreSQL, OpenSearch, and Fluent Bit.
- The Windows material in `wso2-docs/windows/` is deprecated archive material. Read it only to understand historical lessons. Do not use it as the target architecture.

## Candidate architecture under review

```text
Consumers → NGINX → WSO2 API Manager HA → WSO2 MI cluster
                                      ↓
                              PESB services and adapters
                                      ↓
                              Provider systems
```

The target WSO2 platform should improve availability, certificates, observability, and deployment operations while preserving PESB API contracts and business behavior.

## Certificate rules

The production choice is `*.parspc.local` from company PKI for internal APIM and MI TLS, pending CA approval. Keep public `*.parspc.ir` on NGINX. The wildcard covers one DNS label, including `wso-apim-1.parspc.local`. Short names and deeper subdomains do not match. Use FQDNs for verified connections. The lab still uses a self-signed certificate. Revisit the Phonebook consumer route through Caddy separately.

- Preserve the existing `newkeystore.jks` during TLS renewal and node changes. Verify its role using the checklist above.
- `tlskeystore.jks` is the WSO2 HTTPS identity keystore. Its SANs must contain the node names used by NGINX, the event hub, and other WSO2 nodes.
- `client-truststore.jks` contains certificates and CAs trusted by Java outbound HTTPS connections.
- The public `*.parspc.ir` certificate and private key belong on NGINX.
- NGINX does not read JKS files. WSO2 Java runtimes do not use NGINX certificate files directly.
- Never commit passwords, private keys, JKS files, live `deployment.toml`, or other secrets.

## Integration ownership

- API Manager owns public API exposure, OAuth, subscriptions, throttling, and lifecycle.
- MI owns mediation, routing, transformation, protocol conversion, and simple data services.
- PESB owns provider-specific business rules, shared adapter behavior, audit behavior, reconciliation, and complex workflows.
- Provider systems retain ownership of their databases and source contracts.

## Working rules

- Keep `transition-plan.md` empty until Fardin explicitly requests content.
- Treat repository records as evidence of status. Mark live behavior as unverified until tested.
- Preserve existing routes, versions, authentication behavior, query parameters, response shapes, and consumer access during migration.
- Record open questions separately from confirmed decisions in the handoff.
- Do not change PESB or WSO2 production systems from this repository without explicit task scope.

