<!--
Copyright © 2026 the original author or authors (piergiorgio@apache.org)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Open Ingestion Standard (OIS) Roadmap 🗺️

This document outlines the strategic phases, releases, and milestones planned for the development and adoption of the **Open Ingestion Standard (OIS)**. 

Our ultimate goal is to establish a secure, vendor-neutral, and decoupled specification for enterprise data routing into modern vector databases, open analytical lakehouse table formats (Apache Iceberg, Delta Lake), cloud object stores, and AI architectures.

---

## 📅 Roadmap Overview

```mermaid
timeline
    title OIS Specification Roadmap
    Phase 1 : Community Spec 1.0 Governance : OIS v1.0 Core Contract (JSON Schema & Protobuf) : RFC Process & Validation
    Phase 2 : Multi-language SDKs (Java, Python, TS, Go) : CLI Tools & Conformance Harness : W3C Community Group Transition
    Phase 3 : AI Framework & MCP Integrations : Open Lakehouse & ECM Bridging : Future Formal SDO Track
```

---

## 🛠️ Phase 1: Community Specification 1.0 Governance & OIS v1.0 Core Contract (Short-Term)
**Focus:** Establish lightweight, vendor-neutral Git-native governance and finalize the focused OIS v1.0 core contract (canonical document envelope & tombstones, provenance metadata, Zero-Trust `ALLOW`/`DENY` ACL semantics & revocation, and machine-readable JSON Schema + Protobuf bindings).

- [x] **Adopt Community Specification 1.0 Governance**
  - Adopt the Joint Development Foundation / Linux Foundation **Community Specification 1.0** framework ([COMMUNITY_SPECIFICATION_LICENSE.md](COMMUNITY_SPECIFICATION_LICENSE.md), [CONTRIBUTOR_LICENSE_AGREEMENT.md](CONTRIBUTOR_LICENSE_AGREEMENT.md), [SCOPE.md](SCOPE.md), [GOVERNANCE.md](GOVERNANCE.md), [CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE.md](LICENSE.md), [NOTICES.md](NOTICES.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)).
  - Establish clean dual-artifact licensing (CSL 1.0 for normative specifications; Apache License 2.0 for schemas, Protobuf definitions, examples, and validation tooling) and clear separation from independent implementations such as OpenCrawling (an Apache 2.0 reference implementation pursuing the Apache Incubator track).
- [x] **Release OIS 1.0.0-RC1 (Release Candidate)**
  - Finalize core validation constraints in [document.schema.json](schemas/document.schema.json) and [job.schema.json](schemas/job.schema.json), establishing standard extensions for CMIS repositories, BPMN 2.0 workflow engines (including real-time `bpmn:transitionEvent` notifications), pre-embedding governance (`ois:governance`), and delegated multi-agent provenance (`ois:provenance`).
  - Standardize the Claim Check lifecycle (`claimCheckUri`), cryptographic binary integrity (`sha256`), and the persistent `<key>.ois.json` Cloud/Lakehouse Sidecar format (`sidecarUri`).
  - Formalize normative `FAIL_CLOSED` `ALLOW`/`DENY` ACL evaluation semantics, permission revocation, and Relationship-Based Access Control (`relationships` / ReBAC) tuple mappings.
- [x] **Multi-Valued Metadata, Tombstones & Per-Step Provenance Amendments**
  - Standardize multi-valued declared metadata properties (strings and `date-time` properties accepting either a single scalar or an array of values via `anyOf`) to faithfully represent real-world enterprise content management (ECM) metadata (e.g., CMIS multi-valued properties, multi-author documents) without lossy concatenation.
  - Formalize normative schema definitions for streaming tombstones and explicit document lifecycle deletion events (`sample-document-delete.json`).
  - Standardize per-step processing provenance (`ois:provenance.steps[]`) capturing step type, provider/engine/model identifiers, `modelChecksum`, SPDX `licenses`, `external` egress flag, confidence, and governance/review decisions.
- [ ] **Protocol Buffers (Protobuf) Contract Bindings (`proto/`)**
  - Publish normative `.proto` definitions aligned 1:1 with the OIS v1.0 canonical document envelope, provenance metadata, and Zero-Trust ACL/revocation semantics for high-throughput gRPC and event-streaming implementations.
- [ ] **Lakehouse Columnar Mapping Conventions**
  - Define formal mapping conventions from OIS document metadata and Zero-Trust access control lists into columnar Parquet/Iceberg (and Amazon S3 Tables) schema definitions and table partition specs.
- [x] **Establish RFC (Request for Comments) Workflows**
  - Establish a formal RFC issue template ([.github/ISSUE_TEMPLATE/rfc.md](.github/ISSUE_TEMPLATE/rfc.md)) and Pull Request legal/validation checklist ([.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md)).
- [ ] **Publish Initial Core RFCs**
  - Publish **RFC-001 (Security Identity & ReBAC Mapping)**: Discuss representation standards for Active Directory nested groups, OAuth 2.0 RFC 8693 delegated agent identities (`onBehalfOf` / `actorAgent`), and CNCF OpenFGA / Google Zanzibar relationship tuples.
  - Publish **RFC-002 (Open Lakehouse Table Format & Streaming Producer Semantics)**: Specify standardized streaming ingestion into Apache Iceberg and Delta Lake tables, including row-level Zero-Trust security columns, audit hash chains, and compaction lifecycle.
  - Publish **RFC-003 (Multi-Valued ECM Property Serialization & Protobuf/gRPC Push Boundaries)**: Standardize conventions for multi-valued arrays, nested schemas, and gRPC Push streaming boundaries.
- [ ] **Public Schema Registries & CI Automation**
  - Host versioned JSON schema files at static, accessible endpoints for automated IDE/CI integrations.
  - Expand automated schema testing using standard validator libraries in GitHub workflows, supporting cross-repository conformance suites (`ois-conformance`).

---

## ⚙️ Phase 2: Tooling, SDKs & Conformance Testing (Medium-Term)
**Focus:** Make it easy to adopt OIS across diverse ecosystems by providing ready-to-use client libraries, validation tools, and verifiable compliance suites.

- [ ] **CLI Validation & Inspection Tools**
  - Develop lightweight, cross-platform CLI validation tools (such as standalone `ois-validator` and runtime CLI integration via `oc schema validate`) to quickly validate streaming document payloads, `<key>.ois.json` sidecar files, and job configuration files against OIS schemas.
  - Support pre-crawl discovery and schema dry-run inspection in terminal environments.
- [ ] **Standard SDK Libraries**
  - [x] **OIS Java Client SDK**: Reference enterprise SDK (`oc-java-client-sdk`) for Java/Spring environments, providing typed builders for OIS document envelopes, RFC 8693 token exchange, gRPC streaming push clients, and Platform API v1 helpers.
  - [x] **OIS Python SDK**: Reference Python SDK (`opencrawling-sdk`) for RAG and Agentic Ingestion pipelines with OIS ingest models, governance hook helpers, W3C tracing, and full Platform API v1 parity.
  - [x] **OIS TypeScript SDK**: Reference TypeScript SDK (`@opencrawling/sdk`) for Node.js/web backends, serverless functions, and Model Context Protocol (MCP) agent workflows.
  - [ ] **OIS Go SDK**: Target high-performance cloud-native microservices and edge migration connector agents.
- [ ] **Conformance Test Suite**
  - [x] **Reference Sidecar & Tombstone Conformance**: Automated CI conformance validation (`OisSidecarConformanceTest` in OpenCrawling) verifying Apache Ozone, AWS S3, and FileSystem `.ois.json` sidecars, tombstones, governance blocks, and `ois:provenance.steps` directly against the canonical OIS schema.
  - [ ] **Standalone Vendor-Neutral Conformance Harness**: Package a standalone test harness to certify that third-party repository crawlers, output connectors, and lakehouse consumers are strictly OIS-compliant.

---

## 🌐 Phase 3: Ecosystem Adoption, W3C Community Group & Long-Term Standardization
**Focus:** Drive wide-scale industry adoption, integrate with modern AI agentic protocols, transition OIS to a W3C Community Group, and keep the door open for future formal SDO standardization.

- [ ] **W3C Community Group Formation (Planned Institutional Next Step)**
  - Gather 5+ initial supporters and submit the **Open Ingestion Standard (OIS) W3C Community Group** proposal (see [docs/w3c-community-group-proposal.md](docs/w3c-community-group-proposal.md)) for zero-cost, vendor-neutral standardization under W3C's Royalty-Free patent policy (W3C CLA / Final Specification Agreement), aligning with W3C agentic web initiatives and Apache Software Foundation licensing compatibility.
  - **Single Legal Regime:** Execute a clean, consensus-approved transition of the specification text from Community Specification 1.0 to W3C's legal regime upon group formation rather than mixing specification licenses simultaneously.
- [ ] **AI Framework & Model Context Protocol (MCP) Integrations**
  - Build community-supported loaders and **Model Context Protocol (MCP)** tool contracts (e.g., `oc-mcp-server`) for AI orchestrators like **Spring AI**, **LlamaIndex**, **LangChain**, and **Haystack** to natively process OIS payloads, invoke pre-crawl discovery tools, and query `<key>.ois.json` lakehouse sidecars under Zero-Trust ACL filtering.
- [ ] **Open Lakehouse & Enterprise Cloud ECM Bridging**
  - Partner with open-source ingestion platforms (such as OpenCrawling and Apache ManifoldCF), distributed object stores (such as Apache Ozone), and open table engines (such as **Apache Iceberg** and **OLake**) to support zero-loss ECM-to-Lakehouse migrations and standardized OIS streaming ingestion pipelines.
  - Provide reference OIS bridging for enterprise Cloud ECM systems (Hyland Content Innovation Cloud, Microsoft SharePoint Online, Alfresco Cloud, OpenText Documentum, IBM FileNet).
- [ ] **Future Formal Standards Body Track (OASIS Track Currently Paused)**
  - The previously drafted **OASIS Open Ingestion Standard (OIS) Technical Committee** track ([OASIS-PROPOSAL.md](OASIS-PROPOSAL.md) and [OASIS-CHARTER.txt](OASIS-CHARTER.txt)) is currently paused to avoid premature membership fees and heavyweight committee overhead. The door remains open for future formal standardization (e.g., W3C Working Group or OASIS TC) once broad multi-vendor adoption and organizational backing mature.

---

## 🤝 Contributing
We welcome help on all phases of this roadmap. If you are interested in working on schema refinements, Protobuf bindings, SDKs, or integrations, please review [SCOPE.md](SCOPE.md), [GOVERNANCE.md](GOVERNANCE.md), [CONTRIBUTING.md](CONTRIBUTING.md), and [MANIFESTO.md](MANIFESTO.md), or open an RFC issue on GitHub!
