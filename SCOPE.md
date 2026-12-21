# Scope

This document defines the Scope of the **Open Ingestion Standard (OIS)** Working Group pursuant to Section 9.13 of the [Community Specification License 1.0](COMMUNITY_SPECIFICATION_LICENSE.md). This Scope establishes the legal outer bounds of each Contributor's and Licensee's patent commitment.

## In Scope (OIS v1.0 Core Contract)

The following technical artifacts and normative specifications are within the Scope of the Open Ingestion Standard (OIS) Working Group:

1. **Canonical Document Envelope:** Normative data model and wire/sidecar representations for ingested documents, including extracted content, cryptographic integrity metadata, extensible metadata envelopes, document lifecycle actions (`UPSERT`, `DELETE`), and tombstone deletes.
2. **Provenance Metadata:** Normative structures for source lineage, delegated identity attribution, and per-step processing provenance records attached to ingested documents.
3. **Zero-Trust Access Control Semantics & Permission Revocation:** Normative `ALLOW` / `DENY` Access Control List (ACL) semantics, fail-closed evaluation rules, relationship-based access control (ReBAC) representations, and permission revocation propagation across downstream targets.
4. **Machine-Readable Contract Bindings:** Normative JSON Schema definitions (`schemas/`) and Protocol Buffers (Protobuf) definitions (`proto/`) expressing the OIS data contracts.
5. **Conformance Profiles & Validation Rules:** Normative conformance requirements, validation rules, and test profiles used to verify interoperability across independent implementations of OIS.

## Out of Scope

The following items are explicitly outside the Scope of the Open Ingestion Standard (OIS) Working Group and are not covered by patent commitments under the Community Specification License 1.0:

1. **Runtime Engines, Connectors, UIs, and Orchestration Frameworks:** Specific ingestion runtimes, crawlers, repository or target connectors, user interfaces, or pipeline orchestration frameworks (including, without limitation, OpenCrawling, Apache ManifoldCF, or proprietary vendor connectors).
2. **Storage-Engine Internals, LLM Inference Protocols, and Model Training Formats:** Internal storage formats or indexing algorithms of vector databases, search engines, object stores, or lakehouse engines; Large Language Model (LLM) inference serving protocols; and machine learning model weights or training dataset formats.

---

Any changes of Scope are not retroactive.
