# PESB to Linux WSO2 Transition Plan

## Goal

Move the current PESB gateway and mediation workload onto the active Linux WSO2 architecture while preserving consumer-visible behavior and PESB business integrations.

## Current state

- Caddy is the public edge for `pesb.parspc.ir`.
- WSO2 API Manager 4.3 and WSO2 MI 4.3 run as Compose containers on one lab VM.
- MI routes requests to `Pesb.SqlAdapter` and specialized PESB services.
- PESB uses provider-owned SQL Server and external REST systems.
- RabbitMQ carries presence events.
- PESB imports a PARS CA for outbound trust. Some internal TLS validation is relaxed in the lab.

## Target state

- NGINX is the public load balancer.
- Two WSO2 API Manager 4.7 nodes use shared PostgreSQL state.
- Two WSO2 MI 4.5 nodes serve integrations behind a load balancer.
- OpenSearch and Fluent Bit provide centralized observability.
- PESB services remain available behind MI where their business logic is required.
- Public routes, API versions, subscriptions, authentication, and response contracts remain compatible.

## Phases

### 1. Inventory and contract baseline

- Inventory every PESB public API, MI API, provider endpoint, subscription, query parameter, and response contract.
- Separate standard SQL reads, REST integrations, Cross operations, event flows, and self-service APIs.
- Record which behavior is implemented in MI and which behavior is implemented in PESB code.
- Capture baseline requests and responses for representative consumers.

### 2. Certificate and hostname design

- Define public NGINX names and internal APIM and MI node names.
- Create the production TLS identity keystore with SANs for the actual node names.
- Preserve the internal WSO2 keystore and distribute it securely to every APIM node.
- Build the Java truststore for NGINX, PSSO, MI, OpenSearch, AD or LDAPS, and provider certificates as required.
- Validate every TLS hop with hostname verification.
- Document certificate renewal, backup, expiry alerts, and rollback.

### 3. Build the Linux WSO2 platform

- Build the PostgreSQL host and shared APIM databases.
- Build APIM-1 and APIM-2 on Ubuntu.
- Configure NGINX with the public certificate and APIM upstreams.
- Configure event hub communication using SAN names.
- Build MI-1 and MI-2 on Ubuntu.
- Configure the MI cluster and deployment synchronization according to the WSO2 4.5 documentation.
- Build OpenSearch, Fluent Bit, and dashboards.

### 4. Migrate API Manager and MI configuration

- Recreate API Manager environments, key managers, applications, subscriptions, throttling, and lifecycle states.
- Port PESB Synapse APIs and local entries to MI 4.5.
- Preserve all forwarded query parameters and path templates.
- Configure Service Catalog only for integrations intended to be managed through API Manager.
- Deploy identical CAR and Synapse artifacts to both MI nodes.

### 5. Integrate PESB services

- Decide per integration whether MI calls a direct provider API, a MI data service, or a PESB adapter.
- Keep `Pesb.SqlAdapter` for shared provider logic, auditing, reconciliation, and complex domain behavior.
- Add HTTPS and certificate validation for MI-to-PESB services where required.
- Keep provider database ownership and least-privilege accounts unchanged.
- Validate RabbitMQ TLS and event delivery independently from synchronous API tests.

### 6. Validation and cutover

- Test every public API through NGINX and API Manager.
- Test authentication, subscription enforcement, throttling, audit records, error mapping, and query parameter forwarding.
- Stop one APIM node and one MI node separately and verify service continuity.
- Verify OpenSearch logs and API analytics.
- Run consumer acceptance tests against the target hostname.
- Cut over through DNS or load-balancer routing with a rollback path to the current PESB deployment.

## Acceptance criteria

- Existing consumers receive compatible responses through the target gateway.
- Both APIM nodes can serve traffic.
- Both MI nodes can serve stateless integrations.
- Certificate validation succeeds on every production TLS hop.
- No private keys, keystores, passwords, or live configuration secrets enter Git.
- Provider databases remain protected by dedicated least-privilege accounts.
- Logs, metrics, and integration failures are searchable in OpenSearch.
- A tested rollback path exists before production cutover.

## Open decisions

- Which PESB routes should become MI data services?
- Which routes must continue using `Pesb.SqlAdapter` or Cross Orchestrator?
- What are the final production hostnames and SANs?
- Which internal hops require mutual TLS?
- What is the approved migration window and rollback trigger?
- Which WSO2 and PESB databases require backup and restore rehearsals?

