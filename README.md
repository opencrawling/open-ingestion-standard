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

# Open Ingestion Standard (OIS) 🌐

An open specification, community manifesto, and schema standard for secure, decoupled, and vendor-neutral enterprise data ingestion pipelines.

---

## 📖 Overview

The **Open Ingestion Standard (OIS)** solves the challenge of moving data from enterprise source systems (such as SharePoint, S3 buckets, relational databases, CMIS repositories, cloud enterprise content platforms, BPMN 2.0 workflow engines, and streaming push protocols) to downstream **Vector Databases / RAG architectures**, **Cloud / Lakehouse Object Storage & Archive File Systems** (such as Apache Ozone, AWS S3, and NFS/SMB trees), and **Open Lakehouse Table Formats** (such as Apache Iceberg and Amazon S3 Tables).

OIS defines a focused **v1.0 Core Contract** (see [SCOPE.md](SCOPE.md)):
1. **Canonical Document Envelope & Lifecycle (`schemas/document.schema.json`)**: A standard data contract for extracted text, `SHA-256` binary checksums, lossless multi-valued metadata (`cmis:*`, `bpmn:*`), document lifecycle actions (`UPSERT`, `DELETE`), and tombstone deletes — usable as an in-flight streaming message, as a persistent `<key>.ois.json` sidecar file, or as structured lakehouse table records.
2. **Provenance Metadata**: Source lineage, delegated multi-agent identity (`OAuth 2.0 RFC 8693`), and per-step processing provenance (`ois:provenance.steps[]`) alongside in-flight pre-embedding governance records (`ois:governance`).
3. **Zero-Trust `ALLOW`/`DENY` ACL Semantics & Permission Revocation**: Normative Fail-Closed Access Control Lists, explicit `DENY` precedence, Relationship-Based Access Control (ReBAC) tuples, and immediate permission revocation via tombstone deletes.
4. **Machine-Readable Contract Bindings & Conformance**: Normative JSON Schema definitions (`schemas/document.schema.json`, `schemas/job.schema.json`), planned/initial Protocol Buffers (Protobuf) bindings (`proto/`), and conformance validation rules for independent implementations.
5. **[MANIFESTO.md](MANIFESTO.md) & [ois-whitepaper.md](ois-whitepaper.md)**: Architectural principles, design rationale, and reference designs.

---

## 📂 Repository Structure

* **`MANIFESTO.md`**: Core values and engineering principles.
* **`ROADMAP.md`**: Strategic phases, milestones, RFCs, and standardization path.
* **`ois-whitepaper.md`**: Comprehensive architectural white paper for OIS.
* **Governance & Legal (`Community Specification 1.0`)**:
  * **`SCOPE.md`**: Legal outer bounds of the OIS Working Group patent commitment.
  * **`GOVERNANCE.md`** & **`MAINTAINERS.md`**: Consensus-based due process governance, roles, and roster.
  * **`CONTRIBUTING.md`** & **`CONTRIBUTOR_LICENSE_AGREEMENT.md`**: RFC/PR workflow and Contributor License Agreement.
  * **`LICENSE.md`**, **`COMMUNITY_SPECIFICATION_LICENSE.md`**, **`LICENSE`**, **`NOTICE`**, & **`NOTICES.md`**: Dual-artifact licensing (CSL 1.0 for specs; Apache-2.0 for schemas/code/examples) and Working Group notices.
  * **`CODE_OF_CONDUCT.md`**: Contributor Covenant Code of Conduct.
* **`docs/w3c-community-group-proposal.md`**: Draft proposal for the planned OIS W3C Community Group.
* **`OASIS-PROPOSAL.md` / `OASIS-CHARTER.txt`**: Historical draft charter for the currently paused OASIS Technical Committee track (retained for future reference).
* **`schemas/`**: Formal JSON Schema definitions.
  * **`document.schema.json`**: Schema validation rules for streaming document payloads and persistent `<key>.ois.json` sidecar envelopes.
  * **`job.schema.json`**: Schema validation rules for scheduled, event-driven, and agent-triggered ingestion/migration job configurations.
* **`examples/`**: Payload examples.
  * **`sample-document.json`**: Complete OIS document payload showing nested ACL SIDs.
  * **`sample-document-cmis.json`**: OIS document payload with `cmis:*` repository properties and ACLs.
  * **`sample-document-bpmn2.json`**: OIS document payload with `bpmn:*` process instance state and active task permissions.
  * **`sample-document-sidecar-migration.json`**: Persistent `<key>.ois.json` cloud migration sidecar with `sha256` checksum, `ois:provenance` (`RFC 8693` delegated agent identity and per-step `steps[]` provenance), `ois:governance` PII redaction record, and ReBAC `relationships`.
  * **`sample-document-delete.json`**: OIS document tombstone payload (`action: "DELETE"`).
  * **`sample-job.json` / `sample-job.yaml`**: Complete OIS scheduled job configuration file.
  * **`sample-job-cmis.json` / `sample-job-cmis.yaml`**: CMIS repository crawling job configuration.
  * **`sample-job-bpmn2.json` / `sample-job-bpmn2.yaml`**: BPMN 2.0 workflow instance crawling job configuration.
  * **`sample-job-agentic-migration.json`**: Agent-triggered (`AGENTIC`) CMIS-to-Ozone migration job with four-eyes approval, pre-embedding PII redaction, and `.ois.json` sidecar output.

---

## 🚀 Getting Started

### Validating Payload Files
You can validate your document payloads and job configurations against the OIS schemas using any JSON Schema validator (such as `ajv` for Node.js, `jsonschema` for Python, or `everit-org/json-schema` for Java).

#### Using Node.js (AJV CLI):
```bash
# Install AJV validator globally
npm install -g ajv-cli

# Validate a document payload against the OIS schema
ajv validate -s schemas/document.schema.json -d examples/sample-document.json

# Validate a job configuration (YAML) against the OIS schema
ajv validate -s schemas/job.schema.json -d examples/sample-job.yaml

# Validate a job configuration (JSON) against the OIS schema
ajv validate -s schemas/job.schema.json -d examples/sample-job.json
```

---

## 🏛️ Open Governance & Standardization Path

OIS is a vendor-neutral open specification governed independently of any single runtime or vendor:

- **Phase 1 (Active): Community Specification 1.0** — OIS operates today under the lightweight, Git-native **[Community Specification 1.0](COMMUNITY_SPECIFICATION_LICENSE.md)** framework (Joint Development Foundation / Linux Foundation), providing Royalty-Free copyright and patent grants scoped by [SCOPE.md](SCOPE.md), consensus-based due process in [GOVERNANCE.md](GOVERNANCE.md), and dual-artifact licensing in [LICENSE.md](LICENSE.md) (CSL 1.0 for specifications; Apache License 2.0 for schemas, Protobuf definitions, examples, and tooling). See [NOTICES.md](NOTICES.md) for license acceptance, withdrawals, and patent exclusion notices.
- **Phase 2 (Planned Next Step): W3C Community Group** — As multi-organization participation grows, OIS plans to form a dedicated **W3C Community Group** (see draft proposal in [docs/w3c-community-group-proposal.md](docs/w3c-community-group-proposal.md)), offering zero membership fees, W3C Royalty-Free patent commitments (W3C CLA / Final Specification Agreement), alignment with W3C agentic web work, and compatibility with Apache Software Foundation licensing policies.
- **Single Legal Regime:** OIS maintains a single legal regime at any given time. Today, OIS operates strictly under Community Specification 1.0; upon formation of the W3C Community Group, contributors will align on a clean, coordinated transition of the specification text to W3C's legal regime rather than mixing specification licenses simultaneously.
- **Formal SDO Track (Paused):** The previously drafted OASIS Technical Committee track ([OASIS-PROPOSAL.md](OASIS-PROPOSAL.md) / [OASIS-CHARTER.txt](OASIS-CHARTER.txt)) is currently paused, while keeping the door open for future formal standardization once industry adoption and organizational backing mature.

---

## 🏗️ Reference Implementation

**[OpenCrawling](https://gitlab.com/opencrawling-group/opencrawling)** (an independent **Apache License 2.0** project pursuing the Apache Incubator track; documentation in the [OpenCrawling Wiki](https://gitlab.com/opencrawling-group/opencrawling/-/wikis/home)) serves as an open-source reference implementation of OIS. OIS itself is a vendor-neutral open specification welcoming independent implementations across any language, runtime, or ecosystem.

---

## 🤝 How to Contribute

We welcome standard designers, platform developers, and enterprise search/AI vendors to participate under [GOVERNANCE.md](GOVERNANCE.md) and [CONTRIBUTING.md](CONTRIBUTING.md):
1. Review [SCOPE.md](SCOPE.md), [MANIFESTO.md](MANIFESTO.md), and [LICENSE.md](LICENSE.md).
2. Read the schema definitions in the `schemas/` folder.
3. Open a **Request for Comments (RFC)** issue (using `.github/ISSUE_TEMPLATE/rfc.md`) or submit a Pull Request (which constitutes agreement to [CONTRIBUTOR_LICENSE_AGREEMENT.md](CONTRIBUTOR_LICENSE_AGREEMENT.md)).

---

## 📬 Contact & Support

Join our [Slack Community](https://join.slack.com/t/opencrawling/shared_invite/zt-43r2anb6q-YLoBsOrxCCcBWU5Up3P1rw) to discuss standard specifications, request schema enhancements, or talk with the maintainers.

For general inquiries, community feedback, or partner inquiries, please email us at [info@opencrawling.org](mailto:info@opencrawling.org).

