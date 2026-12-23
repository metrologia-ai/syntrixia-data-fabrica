# Syntrixia® DataFabrica™ AI

**Document:** README.md

**Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.**

**Created:** 2026-11-28

## 0. Solution Overview

Syntrixia® DataFabrica™ AI is the agentic data-processing layer of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own plant. It takes the equipment and device telemetry that TelemetryConnect™ AI collects (equipment connects to DataFabrica™ AI through TelemetryConnect™ AI, which is optional to purchase but required for correct operation, as the path that collects telemetry and returns approved commands to the equipment), validates, cleanses, normalizes and enriches it, detects failure patterns as they form with seven Complex Event Processing (CEP) patterns, all enabled, plus fault-detection models, and turns what it finds into alerts, maintenance recommendations and process-control adjustments, coordinated by fifteen specialized AI agents (thirteen running by default; the text and voice notification agents stay off until you enable them) over a governed data foundation of data catalog, metadata management, quality rules and lineage. It is bundled as nine functional domains, each a group of services on a Kubernetes cluster addressed by a domain-style name such as `ingest.<domain>`; the observe domain is served by Syntrixia® ObserveSpace™, the shared observability product of the suite. The architecture is multitenant and multi-region: each tenant is isolated by namespace, storage prefix and quota, and a multi-site deployment runs one cluster per region under the same configuration model.

| Capability           | What it does                                                                   |
|:---------------------|:-------------------------------------------------------------------------------|
| Ingest               | Three stages that scale separately: collection gateway, ingest, event backbone |
| Detect               | Matches seven CEP patterns and scores faults on the live stream                |
| Transform            | Agents add equipment context, enrich the data and record lineage               |
| Act                  | Alerts, maintenance recommendations and approved process-control adjustments   |
| Govern               | Data catalog, metadata management, quality rules and lineage                   |
| Keep data private    | Local LLM inference; by default no data path to any outside service            |
| Serve many tenants   | Isolation by namespace, storage prefix and quota; one cluster per region       |

## 1. DataFabrica™ AI Architecture

```
   Equipment    Sensors     Servers and   Network     Power
   and tools    and IoT     storage       devices     assets
       |           |            |            |          |
       v           v            v            v          v
 +-----------------------------------------------------------------+
 | TelemetryConnect™ AI data collection and command return path: |
 |            optional to purchase, required for correct operation |
 +--------------------------------+--------------------------------+
                                  |
                                  v
 +- On-premises: Kubernetes cluster on hardware your organization owns --------+
 |                                                                             |
 |  +-------------------------------------------------------+  +-----------+   |
 |  | ingest.<domain>   schema validation, cleansing,       |  | access.   |   |
 |  |                   normalization, enrichment           |  | <domain>  |   |
 |  +---------------------------+---------------------------+  |           |   |
 |                              |                              | identity  |   |
 |                              v                              | provider  |   |
 |  +-------------------------------------------------------+  | (OIDC),   |   |
 |  | events.<domain>   event streaming backbone            |<>| secrets,  |   |
 |  +--------+-------------------+-------------------+------+  | policy,   |   |
 |           ^                   ^                   ^         | audit     |   |
 |           v                   v                   v         +-----------+   |
 |  +----------------+  +-----------------+  +---------------+                 |
 |  | stream.        |  | agents.         |  | lakehouse.    | +-----------+   |
 |  | <domain>       |  | <domain>        |  | <domain>      | | observe.  |   |
 |  | stream         |  | multi-agent     |  | data mesh     | | <domain>  |   |
 |  | processing,    |  | runtime, local  |  | tables,       | |           |   |
 |  | CEP pattern    |  | LLM inference   |  | object store, | | metrics,  |   |
 |  | engine,        |  | server, governed|  | batch         | | logs,     |   |
 |  | seven patterns,|  | tool gateway    |  | processing    | | traces,   |   |
 |  | all enabled    |  |                 |  |               | | dash-     |   |
 |  +--------+-------+  +--------+--------+  +-------+-------+ | boards    |   |
 |           ^                   ^                   ^      <> |           |   |
 |           v                   v                   v         |           |   |
 |  +---------------------------+  +------------------------+  |           |   |
 |  | catalog.<domain>          |  | search.<domain>        |  |           |   |
 |  | data catalog, metadata    |  | vector store, text     |  |           |   |
 |  | management, quality,      |  | search, ML model       |  |           |   |
 |  | lineage                   |  | registry               |  |           |   |
 |  +---------------------------+  +------------------------+  +-----------+   |
 |                                                                             |
 +--------------------------------------+--------------------------------------+
                                        |
              +-------------------------+-------------------------+
              v                         v                         v
           Alerts          Maintenance recommendations   Process-control adjustments
```

- Control flow: telemetry enters at the top and leaves as actions at the bottom.
- Data collection: equipment connects to DataFabrica™ AI through TelemetryConnect™ AI, which is optional to purchase but required for correct operation; approved commands return to the equipment the same way.
- Ingest: telemetry passes three stages that scale separately. The collection gateway, a TelemetryConnect™ AI capability, is the front door. The ingest domain validates, cleanses, normalizes and enriches each record. The event backbone then holds it in a durable, replayable log, so bursts are absorbed and a slow or stopped consumer does not hold up collection.
- Patterns: the stream domain ships seven CEP patterns, all enabled.
- Agents: the agents domain ships fifteen specialized AI agents; thirteen run by default, and the text and voice notification agents stay off until you enable them.
- Event backbone: DataFabrica™ AI provides it (recommended); suite products used without DataFabrica™ AI connect to your own message broker. The broker is a choice, but equipment data collection always needs TelemetryConnect™ AI.
- Consumers: stream processing, agents and the lakehouse each consume it independently.
- Scale: the gateway, the ingest services, the event backbone and each consumer scale independently; raw records are written to the lakehouse in micro-batches on a fixed interval and compacted on a schedule.
- Independence: any domain can be scaled, upgraded or replaced alone.
- Shared services: catalog and search serve all three; access and observe cut across every domain.
- Ownership: DataFabrica™ AI owns the ingest, events, stream and agents domains and the raw landing step that lands raw records into the lakehouse; its lakehouse, catalog and search domains are the built-in baseline when it is adopted alone, and when DataFabrica™ Lakehouse is installed that product provides the lakehouse and catalog domains under the same service names and DataFabrica™ AI lands raw records into it; ModellusFabrica™ AI owns the single ML model registry, which DataFabrica™ AI uses when both are installed, shipping its own only when it is adopted alone; the access domain is shared by every installed suite product; and the observe domain is served by Syntrixia® ObserveSpace™, which every installed suite product shares.
- Deployment: everything inside the on-premises cluster runs at your site.

## 2. DataFabrica™ AI Components

| Domain               | Role                             | Capability               | Service name        |
|:---------------------|:---------------------------------|:-------------------------|:--------------------|
| `ingest.<domain>`    | Validate, cleanse, normalize     | Schema validation        | `validate.ingest`   |
|                      | and enrich                       | Cleansing                | `cleanse.ingest`    |
|                      |                                  | Normalization            | `normalize.ingest`  |
|                      |                                  | Enrichment               | `enrich.ingest`     |
| `events.<domain>`    | Decouple producers and consumers | Event streaming          | `broker.events`     |
|                      |                                  | Schema registry          | `schema.events`     |
|                      |                                  | Replay and retention     | `replay.events`     |
|                      |                                  | Dead-letter handling     | `retry.events`      |
| `stream.<domain>`    | Detect patterns in real time     | Stream processing        | `jobs.stream`       |
|                      |                                  | CEP pattern engine       | `cep.stream`        |
|                      |                                  | Pattern catalog (7)      | `patterns.stream`   |
|                      |                                  | Fault-detection scoring  | `score.stream`      |
| `agents.<domain>`    | Reason and act, privately        | Multi-agent runtime      | `runtime.agents`    |
|                      |                                  | Local LLM inference      | `llm.agents`        |
|                      |                                  | Tool gateway             | `tools.agents`      |
|                      |                                  | Agent memory             | `memory.agents`     |
| `lakehouse.<domain>` | Store history, serve analytics   | Data mesh tables         | `tables.lakehouse`  |
|                      |                                  | Object store             | `objects.lakehouse` |
|                      |                                  | Batch processing         | `batch.lakehouse`   |
|                      |                                  | Federated SQL query      | `query.lakehouse`   |
| `catalog.<domain>`   | Govern the data foundation       | Data catalog             | `tables.catalog`    |
|                      |                                  | Metadata management      | `metadata.catalog`  |
|                      |                                  | Quality rules            | `quality.catalog`   |
|                      |                                  | Lineage                  | `lineage.catalog`   |
| `search.<domain>`    | Retrieve knowledge and models    | Vector store             | `vectors.search`    |
|                      |                                  | Text search              | `text.search`       |
|                      |                                  | Embedding service        | `embed.search`      |
|                      |                                  | ML model registry        | `models.search`     |
| `access.<domain>`    | Identity, secrets, policy        | Identity provider (OIDC) | `idp.access`        |
|                      |                                  | Secrets manager          | `secrets.access`    |
|                      |                                  | Policy engine            | `policy.access`     |
|                      |                                  | Audit trail              | `audit.access`      |
| `observe.<domain>`   | Watch the platform itself        | Metrics                  | `metrics.observe`   |
|                      |                                  | Logs                     | `logs.observe`      |
|                      |                                  | Traces                   | `traces.observe`    |
|                      |                                  | Dashboards               | `dash.observe`      |

- Rows: each group of four rows is one domain; the capability is on the left, the service name it is addressed by on the right.
- Naming: read as `service.domain.<domain>`, for example `cep.stream.<domain>`.
- Ingest: the four ingest services are the backbone intake. The protocol gateway in front of them belongs to TelemetryConnect™ AI, and the durable buffer behind them is the events domain (`broker.events`, `replay.events`).
- Pattern catalog: `patterns.stream` holds seven CEP patterns, all enabled.
- Agents: `runtime.agents` runs fifteen specialized AI agents; thirteen run by default, and the text and voice notification agents stay off until you enable them.
- Schema registry: addressed as `schema.events`.
- Agent tools: through `tools.agents` the agents reach sandboxed code execution, document and web collection, and natural-language SQL query.
- Agent memory: `memory.agents` is backed by the vector store, a cache and a document store.
- Model registry: `models.search` resolves to the ModellusFabrica™ AI registry when that product is installed.
- Observe: the observe domain is served by Syntrixia® ObserveSpace™.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 3. Integration Architecture

```
  Configuration sources            Controlled rollout               Running cluster
 +--------------------------+     +---------------------------+    +------------------------------+
 | Site deployment values   |--+  | Versioned configuration   |    | One namespace group per      |
 | domain name, storage     |  +->| repository, reviewed      |    | domain:                      |
 | class, replicas,         |  |  | changes                   |    |  ingest   events     stream  |
 | accelerator pool         |  |  +-------------+-------------+    |  agents   lakehouse  catalog |
 +--------------------------+  |                v                  |  search   access     observe |
 | Tenant definitions       |--+  +---------------------------+    |                              |
 | tenant id, quotas,       |  |  | Validation                |    | Per-tenant isolation:        |
 | retention, regions       |  |  | schema check, policy      |    |  namespace, storage prefix,  |
 +--------------------------+  |  | check, dry run            |    |  quota                       |
 | Pipeline definitions     |--+  +-------------+-------------+    |                              |
 | CEP patterns, schemas,   |                   v                  | Applied live:                |
 | quality rules, agent     |     +---------------------------+    |  quality rules, agent roles  |
 | roles                    |     | Packaged rollout          |--->|                              |
 +--------------------------+     | one deployment package    |    | Applied by rolling restart:  |
 | Secrets                  |     | per domain                |    |  CEP patterns, capacity,     |
 | held in the secrets      |     +---------------------------+    |  storage, network            |
 | manager, never in files  |------- secret references only ------>|                              |
 +--------------------------+                                      +------------------------------+
```

| Deployment profile | Shape                                       |
|:-------------------|:--------------------------------------------|
| Pilot              | Single site, a few servers, one accelerator |
| Production         | Highly available control plane, node pools  |
| Multi-site         | One cluster per region, replicated catalog  |

- Source: site values, tenant definitions and pipeline definitions are kept in a versioned repository.
- Rollout: changes are validated, then rolled out one domain at a time.
- Secrets: they stay in the secrets manager and are only referenced.
- Live changes: quality rules and agent roles apply live.
- Restart changes: CEP pattern and capacity changes roll through a restart; a pattern change redeploys the stream job from saved state, so matching resumes where it stopped.
- Multitenancy: each tenant definition sets its tenant id, quotas, retention and regions; in the cluster a tenant is isolated by namespace, storage prefix and quota, and the access domain applies identity and policy to every request.
- Multi-region: a multi-site deployment runs one cluster per region with a replicated catalog; a tenant's data stays in the regions its definition names.
- Scale: the same model scales from a pilot of a few servers to multi-site production.
- Sizing: workload dependent; Metrologia can advise.

## 4. License Information

DataFabrica™ AI runs with local LLM inference, so by default prompts and data stay inside your network; connectors to outside services are off until you enable them. It is built for manufacturers in semiconductor equipment and parts supply, the defense supply chain, automotive, EV and battery, medical devices, and utilities and power. Syntrixia® is source-available (not open source) under the free Metrologia Syntrixia® License-to-Use. In short (the license text controls):

- Eligibility: 100 to 3000 employees, counted together with all affiliates.
- Free of charge: no license fee; support, maintenance, updates and training only under a separate written agreement.
- On-premises only: run it on hardware you control at your own sites, never on public cloud or any third-party hosting.
- Internal use only: no selling, sublicensing, lending, hosting for others or providing it as a service.
- Modify, but share back: you may modify it for your own use and must give Metrologia your modifications.
- No disclosure: no code or other artifact may be shown to anyone without Metrologia's prior written consent.
- Protect Metrologia's IP: take concrete steps to protect its copyright, trade secrets and other IP.

Full terms and how to apply:

- [Metrologia Syntrixia® License](licenses/METROLOGIA-LICENSE.md)
- [Metrologia Syntrixia® FREE License-to-Use](licenses/METROLOGIA-FREE-LICENSE.md)
- [License request: how to apply](licenses/LICENSE-REQUEST.md)
- [Apply for the FREE License to Use](https://www.metrologia.io/apply_license.html)
- [Contact sales](https://www.metrologia.io/contact_sale.html)
