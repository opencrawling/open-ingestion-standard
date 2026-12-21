# W3C Community Group Proposal: Open Ingestion Standard (OIS)

> **Status:** Draft — Ready for supporter sign-off (requires 5+ W3C account holders from independent organizations/individuals to launch on [w3.org/community](https://www.w3.org/community/)).
>
> **Single Legal Regime Note:** The Open Ingestion Standard (OIS) currently operates under **Community Specification 1.0** ([COMMUNITY_SPECIFICATION_LICENSE.md](../COMMUNITY_SPECIFICATION_LICENSE.md)). Upon approval and formation of this W3C Community Group, OIS Working Group participants will align on a clean, consensus-approved transition of the specification text to the W3C Community Contributor License Agreement (CLA) / Final Specification Agreement (FSA) legal regime, maintaining a single legal regime at all times.

---

## Group Name

**Open Ingestion Standard (OIS) Community Group**

## Short Description / Mission

The mission of the **Open Ingestion Standard (OIS) Community Group** is to develop and maintain a vendor-neutral, Royalty-Free open specification for secure, decoupled enterprise data ingestion and content migration into AI Retrieval-Augmented Generation (RAG) systems, multi-agent platforms, search engines, cloud object stores, and open analytical lakehouses.

OIS addresses the critical interoperability and security gap in modern AI data pipelines: preserving source-system Zero-Trust Access Control Lists (ACLs), permission revocation, and verifiable processing provenance from enterprise repositories to downstream indexes and storage targets without vendor lock-in.

## Scope

Aligned with [`SCOPE.md`](../SCOPE.md), the Community Group focuses on the **OIS v1.0 Core Contract**:

### In Scope
1. **Canonical Document Envelope:** Normative data model and wire/sidecar representations for ingested documents, including extracted content, cryptographic integrity metadata (`sha256`), extensible multi-valued metadata envelopes, document lifecycle actions (`UPSERT`, `DELETE`), and tombstone deletes.
2. **Provenance Metadata:** Normative structures for source lineage, delegated multi-agent identity attribution (e.g., OAuth 2.0 RFC 8693), in-flight governance audit metadata, and per-step processing provenance records.
3. **Zero-Trust `ALLOW`/`DENY` ACL Semantics & Permission Revocation:** Normative Fail-Closed access control semantics, explicit `DENY` precedence, Relationship-Based Access Control (ReBAC) tuple representations, and permission revocation propagation.
4. **Machine-Readable Contract Bindings:** Normative JSON Schema (`schemas/`) and Protocol Buffers (`proto/`) definitions expressing the OIS data contracts.
5. **Conformance Profiles & Validation Rules:** Normative conformance requirements and validation test profiles for verifying interoperability across independent implementations.

### Out of Scope
- Specific ingestion runtime engines, crawlers, connectors, UIs, or orchestration frameworks (e.g., OpenCrawling, Apache ManifoldCF, proprietary vendor connectors).
- Storage-engine internals, vector indexing algorithms, LLM inference serving protocols, or machine learning model training formats.

## Planned Deliverables

1. **OIS v1.0 Core Specification (W3C Community Group Report):** Normative specification covering the canonical document envelope, provenance metadata, and Zero-Trust `ALLOW`/`DENY` ACL and revocation semantics.
2. **Machine-Readable Contract Bindings:** Versioned JSON Schema and Protocol Buffers (`.proto`) definitions accompanied by canonical example payloads.
3. **OIS Conformance Profile & Validation Suite:** Machine-verifiable conformance criteria enabling independent open-source and commercial runtimes to certify OIS compliance.

## Dependencies & Liaisons

The OIS Community Group intends to coordinate and maintain technical alignment with:
- **W3C Agentic Web & AI Initiatives:** W3C AI Agent Protocol / WebAgents Community Groups and related W3C provenance/trust efforts (including W3C PROV and Verifiable Credentials where applicable).
- **Apache Software Foundation (ASF) Ecosystem:** Independent Apache-licensed implementations and adjacent data/content projects (e.g., OpenCrawling pursuing the Apache Incubator, Apache Tika, Apache Iceberg, Apache Ozone, Apache ManifoldCF), benefiting from W3C's Royalty-Free licensing compatibility with Apache License 2.0.
- **Enterprise Content & Security Standards:** Alignment with OASIS CMIS, OMG BPMN 2.0, OAuth 2.0 (RFC 8693), and CNCF OpenFGA / Zanzibar ReBAC models.

## Licensing & Patent Policy

- **Specifications:** Developed under the standard **W3C Community Contributor License Agreement (CLA)** and **W3C Final Specification Agreement (FSA)** (Royalty-Free patent policy, zero W3C membership fees required).
- **Schemas, Protobuf Definitions, Examples & Validation Tooling:** Licensed under **Apache License, Version 2.0** (`Apache-2.0`).

## Initial Supporters (3 of 5 Required Confirmed)

To launch a W3C Community Group, at least five (5) individuals with W3C accounts must support the proposal. W3C account handles will be collected and verified for all supporters prior to formal submission on [w3.org/community](https://www.w3.org/community/).

| # | Name | Role / Status | GitHub Handle | W3C Account Handle |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Piergiorgio Lucidi** | Initial Proposer / Editor | [@OpenPj](https://github.com/OpenPj) | *TBD (before submission)* |
| 2 | **Luis Cabaceira** | Confirmed Initial Supporter | *TBD* | *TBD (before submission)* |
| 3 | **Michael Cizmar** | Confirmed Initial Supporter | *TBD* | *TBD (before submission)* |
| 4 | *Open Slot — Supporter 4 (TBD)* | *Seeking additional supporter* | *TBD* | *TBD (before submission)* |
| 5 | *Open Slot — Supporter 5 (TBD)* | *Seeking additional supporter* | *TBD* | *TBD (before submission)* |
| 6+ | *Additional Supporters Welcome* | *Optional (encouraged for balance)* | *TBD* | *TBD (before submission)* |
