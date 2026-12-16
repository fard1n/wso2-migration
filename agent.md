# Agent Guide — WSO2 Migration

## Purpose

This repository documents the migration from the current PESB integration platform to the active Linux WSO2 architecture.

## Source systems

- **PESB** is the current architecture implemented by the team. It includes WSO2 API Manager 4.3, WSO2 MI 4.3, Caddy, the .NET control plane, `Pesb.SqlAdapter`, provider integrations, RabbitMQ, SQL Server, PSSO, and the Cross Orchestrator.
- **wso2-docs** is the target platform reference. Its active path is Linux with Ubuntu, NGINX, WSO2 API Manager 4.7, WSO2 MI 4.5, PostgreSQL, OpenSearch, and Fluent Bit.
- The Windows material in `wso2-docs/windows/` is deprecated archive material. Read it only to understand historical lessons. Do not use it as the target architecture.

## Active target architecture

```text
Consumers → NGINX → WSO2 API Manager HA → WSO2 MI cluster
                                      ↓
                              PESB services and adapters
                                      ↓
                              Provider systems
```

The target WSO2 platform should improve availability, certificates, observability, and deployment operations while preserving PESB API contracts and business behavior.

## Certificate rules

- `newkeystore.jks` is the internal WSO2 encryption keystore. Create it once and preserve it.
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

- Read the current transition plan before proposing implementation work.
- Treat repository records as evidence of status. Mark live behavior as unverified until tested.
- Preserve existing routes, versions, authentication behavior, query parameters, response shapes, and consumer access during migration.
- Record decisions and discovered gaps in the transition plan.
- Do not change PESB or WSO2 production systems from this repository without explicit task scope.

