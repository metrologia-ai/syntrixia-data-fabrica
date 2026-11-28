# Syntrixia® DataFabrica™ AI

Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.

## 0. Solution Overview

Syntrixia® DataFabrica™ AI is the agentic data-processing layer of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own plant. It takes raw equipment and device telemetry over standard industrial protocols, cleanses and normalizes it, detects failure patterns as they form with a library of 32 built-in Complex Event Processing (CEP) patterns plus fault-detection models, and turns what it finds into alerts, maintenance recommendations and process-control adjustments, coordinated by fifteen specialized AI agents over a governed data foundation of data catalog, metadata management, quality rules and lineage. It is bundled as nine functional domains, each a group of services on a Kubernetes cluster addressed by a domain-style name such as `ingest.<domain>`.

## 1. DataFabrica™ AI Architecture

```mermaid
flowchart TB
    SRC["Equipment and tools, sensors and IoT, servers and storage, network devices, power assets"]
    subgraph SITE["On-premises Kubernetes cluster on hardware your organization owns"]
        ING["ingest.#lt;domain#gt;<br/>protocol gateways, validation, normalization"]
        EVT["events.#lt;domain#gt;<br/>event streaming backbone"]
        STR["stream.#lt;domain#gt;<br/>stream processing, CEP pattern engine, 32 built-in patterns"]
        AGT["agents.#lt;domain#gt;<br/>multi-agent runtime, local LLM inference server, governed tool gateway"]
        LKH["lakehouse.#lt;domain#gt;<br/>data mesh tables, object store, batch processing"]
        CAT["catalog.#lt;domain#gt;<br/>data catalog, metadata management, quality, lineage"]
        SRH["search.#lt;domain#gt;<br/>vector store, text search, model registry"]
        ACC["access.#lt;domain#gt;<br/>identity provider (OIDC), secrets, policy, audit"]
        OBS["observe.#lt;domain#gt;<br/>metrics, logs, traces, dashboards"]
    end
    OUT["Alerts, maintenance recommendations, process-control adjustments"]
    SRC --> ING --> EVT
    EVT <--> STR
    EVT <--> AGT
    EVT <--> LKH
    STR <--> CAT
    AGT <--> CAT
    LKH <--> CAT
    STR <--> SRH
    AGT <--> SRH
    LKH <--> SRH
    ACC -.- EVT
    OBS -.- EVT
    STR --> OUT
    AGT --> OUT
    LKH --> OUT
```

- Control flow: telemetry enters at the top and leaves as actions at the bottom.
- Ingest: gateways normalize device data onto the event backbone.
- Consumers: stream processing, agents and the lakehouse each consume it independently.
- Independence: any domain can be scaled, upgraded or replaced alone.
- Shared services: catalog and search serve all three; access and observe cut across every domain.
- Deployment: everything inside the on-premises cluster runs at your site.

## 2. DataFabrica™ AI Components

| Domain                | Capability                                | Service names                                                         |
|:----------------------|:------------------------------------------|:----------------------------------------------------------------------|
| `ingest.<domain>`     | Receive, validate, normalize              | gateway.ingest, validate.ingest, normalize.ingest, buffer.ingest      |
| `events.<domain>`     | Decouple producers and consumers          | broker.events, schema.events, replay.events, retry.events             |
| `stream.<domain>`     | Detect patterns in real time              | jobs.stream, cep.stream, patterns.stream, score.stream                |
| `agents.<domain>`     | Reason and act, privately                 | runtime.agents, llm.agents, tools.agents, memory.agents               |
| `lakehouse.<domain>`  | Store history, serve analytics            | tables.lakehouse, objects.lakehouse, batch.lakehouse, query.lakehouse |
| `catalog.<domain>`    | Govern the data foundation                | tables.catalog, metadata.catalog, quality.catalog, lineage.catalog    |
| `search.<domain>`     | Retrieve knowledge and models             | vectors.search, text.search, embed.search, models.search              |
| `access.<domain>`     | Identity, secrets, policy                 | idp.access, secrets.access, policy.access, audit.access               |
| `observe.<domain>`    | Watch the platform itself                 | metrics.observe, logs.observe, traces.observe, dash.observe           |

- Cards: each row is one domain.
- Rows: the capability on the left, the service name it is addressed by on the right.
- Naming: read as `service.domain.<domain>`, for example `cep.stream.<domain>`.
- Schema registry: addressed as `schema.events`.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 4. Integration Architecture

```mermaid
flowchart LR
    subgraph BOUNDARY["Network boundary: no data path to any outside service"]
        direction LR
        EQ["Equipment and tools<br/>Sensors and IoT devices<br/>Servers and storage<br/>Network and power assets"]
        TC["TelemetryConnect™ AI<br/>collect, connect (optional suite product)"]
        DF["DataFabrica™ AI (this product)<br/>detect, transform, act"]
        DL["DataFabricaLakehouse™<br/>govern, store"]
        MF["ModellusFabrica™ AI<br/>model, predict"]
        EL["EqpLife Ontology™<br/>equipment knowledge graph"]
        ENT["Corporate identity directory (OIDC)<br/>Equipment maintenance management<br/>Manufacturing execution, process control<br/>Notification channels<br/>Reporting and analytics tools"]
        EQ --> TC --> DF
        EQ -->|"direct: OPC UA, MQTT, SECS/GEM, Redfish, SNMP"| DF
        DF <--> DL
        DF <--> MF
        DF <--> EL
        DF --> ENT
    end
```

- Inputs: DataFabrica™ AI connects directly to plant equipment or receives telemetry from TelemetryConnect™ AI.
- Suite: it feeds DataFabricaLakehouse™ and ModellusFabrica™ AI; each suite product can be adopted alone.
- Equipment context: EqpLife Ontology™ is the semiconductor equipment knowledge graph, modelling equipment down to subsystems, components and sensors and how faults propagate.
- Enterprise: systems connect through single sign-on, work-order, process-control, notification and SQL interfaces.
- Boundary: every connection stays inside your network boundary.

## 6. License Information

<!-- BEGIN COMMON LICENSE SECTION -->

This Syntrixia® product is available under the free Metrologia License to Use. In short (the license text controls):

- Eligibility: 100 to 600 employees, counted together with all affiliates.
- On-premises only: run it on hardware you own and control at your own sites; no public cloud or third-party hosting.
- Internal use only: no resale, sublicensing, hosting for others or providing it as a service.
- No disclosure: no code or other artifact may be shown to anyone without Metrologia's prior written consent.
- Modifications: you may modify it for your own use and must share your modifications with Metrologia.
- Everything else: the general license governs all other use, including consulting and support.

Full terms and how to apply:

- [METROLOGIA-FREE-LICENSE.md](licenses/METROLOGIA-FREE-LICENSE.md)
- [METROLOGIA-LICENSE.md](licenses/METROLOGIA-LICENSE.md)
- [LICENSE-REQUEST.md](licenses/LICENSE-REQUEST.md)
- [Apply for the FREE License to Use](https://www.metrologia.io/apply_license.html)
- [Contact sales](https://www.metrologia.io/contact_sale.html)

<!-- END COMMON LICENSE SECTION -->
