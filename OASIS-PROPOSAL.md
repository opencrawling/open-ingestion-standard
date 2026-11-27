# Proposal for the OASIS Open Ingestion Standard (OIS) Technical Committee

## Section 1: TC Charter

### 1.a. TC Name
OASIS Open Ingestion Standard (OIS) Technical Committee
Short name / TC Abbreviation: OIS TC

---

### 1.b. Statement of Purpose
The purpose of the Open Ingestion Standard (OIS) Technical Committee is to define, govern and standardize an open, secure, decoupled and vendor-neutral specification for enterprise data ingestion and cloud content migration into downstream search engines, vector databases, cloud/lakehouse object storage, open lakehouse table formats (such as Apache Iceberg and Delta Lake), and Large Language Model (LLM) Retrieval-Augmented Generation (RAG) and Multi-Agent architectures.

#### Background and Problem Statement
In modern enterprise AI and cloud lakehouse architectures, the primary operational bottleneck has shifted from model intelligence to governed data logistics and zero-trust security preservation. Extracting structured and unstructured information from enterprise repositories (such as Microsoft SharePoint, Amazon S3, relational databases, CMIS-compliant repositories, cloud enterprise content platforms like Hyland Content Innovation Cloud and Alfresco, BPMN 2.0 workflow engines, and streaming push sources via gRPC) and routing it to vector stores, cloud object stores (such as Apache Ozone and Amazon S3), open analytical lakehouse tables (such as Apache Iceberg) and autonomous AI agents remains brittle, insecure and locked into proprietary formats.

Three persistent challenges exist across enterprise ingestion and migration pipelines:
1. The Security Gap, ACL Leaks and Unredacted PII: Standard vector ingestion and cloud migration pipelines routinely discard source document access permissions (Access Control Lists, Windows Active Directory SIDs, OAuth scopes or Relationship-Based Access Control tuples) and embed raw text without in-flight governance. Chunks of documents are vectorized or migrated without Fail-Closed permission boundaries or pre-embedding PII redaction, exposing restricted enterprise knowledge to unauthorized users during LLM retrieval and multi-agent tool execution.
2. Proprietary Ingestion/Migration Schemas and Vendor Lock-In: Ingestion pipelines, legacy-to-cloud content migrations and crawler jobs rely on bespoke, non-interoperable configurations. There is no open standard representation for streaming document payloads, persistent object-storage metadata sidecars (`<key>.ois.json`), structured lakehouse table columns, identity mappings or scheduled and agent-triggered job declarations, forcing organizations to build proprietary connectors for each target platform.
3. Monolithic Scaling Bottlenecks and Ungoverned Agentic Orchestration: Tight coupling of repository scanning, text extraction, governance filtering, embedding generation and target writing creates brittle architectures that fail under enterprise workloads, while autonomous AI agents lack a standardized, identity-bounded contract to discover repositories and trigger scoped ingestion or migration jobs on behalf of human users.

The OIS Technical Committee will standardize schemas and protocols that address these challenges by guaranteeing that Fail-Closed access control and pre-embedding governance metadata are preserved from source to index, lakehouse table or object store, schemas are open and extensible (in flight, as persistent `<key>.ois.json` sidecar envelopes, and as queryable lakehouse table schemas) and pipelines scale efficiently via decoupled asynchronous architectures (incorporating the Claim Check pattern and delegated multi-agent provenance).

---

### 1.c. Business Benefits
The Open Ingestion Standard provides distinct, quantifiable benefits to multiple classes of enterprise stakeholders:

1. Enterprise Organizations and Security/Data Leadership (CISOs, CIOs, CDOs, Security Architects):
   - Eliminates security breaches caused by AI access-control leaks and unredacted embeddings. Preserving source repository ACLs and ReBAC tuples under normative Fail-Closed semantics, enforcing pre-embedding PII redaction (`ALLOW`, `REDACT`, `DROP`) and tracking delegated multi-agent identity (`OAuth 2.0 RFC 8693`) prevents data spillage and satisfies regulatory governance requirements (e.g., EU AI Act, DORA, GDPR, HIPAA, SOC 2, ISO 27001).
   - Enables a "Migrate Now, AI Later" and "Lakehouse-First" strategy for enterprise content modernization: organizations can migrate documents to cloud/lakehouse object storage alongside standardized `<key>.ois.json` sidecar files with cryptographic `SHA-256` verification, or stream directly into open analytical lakehouse tables (e.g., Apache Iceberg Parquet tables), preserving 100% of source metadata, Zero-Trust ACLs and lineage for future AI and analytical workloads.

2. Enterprise Content Management (ECM) and Workflow/BPM Vendors:
   - Eliminates the unsustainable development cost of building and maintaining custom ingestion and migration connectors for every emerging vector database, cloud object store, lakehouse table or LLM framework.
   - A single, standardized OIS output payload allows ECM and BPM platforms to expose documents, metadata and real-time workflow execution transitions natively to the entire AI and lakehouse ecosystem.

3. Vector Database, Enterprise Search, Cloud Object Storage and Open Lakehouse Table Providers:
   - Enables vector databases, search engines, distributed object stores (e.g., Apache Ozone, S3-compatible storage) and open table format engines (e.g., Apache Iceberg, Delta Lake) to offer out-of-the-box, fine-grained pre- and post-filtering based on standardized security SIDs, ReBAC tuples, lakehouse ACL columns, and `.ois.json` sidecars without building source-specific connector stacks.
   - Broadens market adoption by providing a universal ingestion and sidecar interface for enterprise content sources.

4. Data Integration Frameworks and Open-Source Projects (ETL, Crawlers, AI & Agent Frameworks):
   - Establishes an open interoperability contract that cleanly decouples repository scanning, text extraction, pre-embedding governance, embedding calculation and vector, object, or lakehouse table persistence.
   - Adopters can independently scale workers, adopt the Claim Check and Sidecar patterns to eliminate message queue bloat and allow autonomous agents to trigger scoped, auditable jobs across disparate platforms.

5. System Integrators and IT Adopters:
   - Reduces integration complexity and time-to-market for enterprise GenAI and cloud migration deployments, preventing lock-in to proprietary pipelines and enabling seamless portability across cloud and on-premises environments.

---

### 1.d. Scope
The Technical Committee will focus on defining, maintaining and enhancing schemas, protocol specifications and architectural guidelines governing the lifecycle of data ingestion and content migration for enterprise search, cloud object storage, open lakehouse tables, RAG and multi-agent platforms.

#### In-Scope Technical Work:
1. Unified Document Payload, Persistent Sidecar and Lakehouse Table Schema: Defining and maintaining a standardized JSON Schema (`document.schema.json`) representing extracted text, cryptographic binary checksums (`sha256`), structured and unstructured metadata envelopes (accommodating both scalar primitives and multi-valued arrays for enterprise ECM properties, alongside provenance and governance audit records), document lifecycle states (including `UPSERT` and `DELETE` tombstones) and security structures—applicable as an in-flight streaming message, as a persistent `<key>.ois.json` sidecar file stored alongside raw binaries in object storage, and as structured records in open lakehouse tables (e.g., Apache Iceberg Parquet tables).
2. Zero-Trust Fail-Closed Security, ReBAC and Delegated Agent Identity: Specifying normative `FAIL_CLOSED` security evaluation semantics (where absent or empty permission blocks default to deny-all, explicit `deny` overrides `read`/`write` and effective access is the intersection of repository, folder and document permissions), mapping source identity descriptors (e.g., Active Directory Windows SIDs, OAuth claims, CMIS ACLs, BPMN process assignees/candidates) and Relationship-Based Access Control (ReBAC / Zanzibar / OpenFGA) tuples, and recording delegated multi-agent identity (`onBehalfOf` and `actorAgent` per OAuth 2.0 Token Exchange RFC 8693).
3. Unified Job Configuration, Agentic Triggers and Pre-Embedding Governance Schema: Standardizing a platform-agnostic configuration schema (`job.schema.json` in JSON/YAML) declaring crawler connectors, scheduled cron execution, event-driven or autonomous agent-triggered (`AGENTIC` / `ON_DEMAND`) execution modes (including dry-run pre-crawl discovery, scoped path/query overrides, idempotency keys and optional four-eyes approval states), in-flight pre-embedding PII governance gates (`ALLOW`, `REDACT`, `DROP`), metadata transformations, chunking parameters, embedding provider endpoints and vector, lakehouse table, or object-storage target writers.
4. Decoupled Architecture, Claim Check Protocol, Cloud Sidecar and Open Lakehouse Conventions: Specifying standard mechanisms for asynchronous message brokers (e.g., Apache Kafka) to exchange lightweight metadata envelopes (`claimCheckUri`) while delegating large binary payloads to shared storage, as well as standardizing the persistent `<key>.ois.json` sidecar convention (`sidecarUri`) in cloud/lakehouse object storage and mappings to open columnar table formats (e.g., Apache Iceberg schemas with Zero-Trust ACL columns) so AI agents and analytical engines (such as DuckDB, Trino, and Apache Spark) can query and filter metadata under Zero-Trust ACLs without downloading raw binaries.
5. CMIS and BPMN 2.0 Standard Mappings and Real-Time Transition Events: Formalizing normative extensions mapping OASIS CMIS metadata (`cmis:*`) and BPMN 2.0 process variables, active task states (`bpmn:*`) and event-driven workflow transition notifications (`bpmn:transitionEvent`) to support real-time context indexing and immediate ACL mutation or tombstone revocation.

#### Out-of-Scope Technical Work:
1. Implementing, maintaining, or certifying specific crawler runtimes, connector implementations, MCP agent servers, or vector/object database writers (which are left to external implementations, such as the independent OpenCrawling open-source project).
2. Standardizing vector database internal storage algorithms, indexing structures (e.g., HNSW, IVF), vector distance metrics, or internal ReBAC evaluation engine mechanics.
3. Standardizing LLM model architectures, weights, training datasets, proprietary PII detection algorithms, or prompt engineering syntax.

---

### 1.e. Deliverables
The Technical Committee intends to produce the following deliverables:

1. OIS Document Payload and Sidecar Specification (Version 1.0): An OASIS Committee Specification defining the JSON Schema for streaming document payloads, persistent `<key>.ois.json` sidecar envelopes, and mappings to open analytical table formats (such as Apache Iceberg), including `SHA-256` binary integrity, `ois:provenance` and `ois:governance` metadata, lifecycle actions (`UPSERT`/`DELETE`), normative `FAIL_CLOSED` security semantics, ReBAC relationship tuples and identity mappings for Active Directory, CMIS and BPMN 2.0.
2. OIS Job Configuration Specification (Version 1.0): An OASIS Committee Specification defining the JSON/YAML configuration schema for scheduled, event-driven and agent-triggered (`AGENTIC`) crawler and migration pipelines, pre-embedding PII governance gates, transformation, chunking, embedding generation and vector, lakehouse table, or object-storage routing.
3. OIS Architecture and Integration Guide: An OASIS Committee Note / White Paper defining architectural recommendations, reference topologies for the Claim Check, Persistent Sidecar (`<key>.ois.json`), and Open Lakehouse Table (Apache Iceberg) patterns, stateful delta crawling, real-time BPMN transition events, deletion tombstones, delegated multi-agent identity (`RFC 8693`), Fail-Closed search-time ACL/ReBAC filtering, and tamper-evident audit ledgers.

#### Projected Schedule:
- Months 1–3: TC formation, initial meeting, ingestion of initial contributions and establishment of drafting repository.
- Months 4–6: Working drafts and RFC reviews for the Document Payload Schema and Job Configuration Schema.
- Months 7–9: Publication of Committee Specification Drafts (CSD) and public review period.
- Months 10–12: Committee Specification (CS) approval and preparation for submission as an OASIS Standard.

---

### 1.f. IPR Mode
The Technical Committee will operate under the Non-Assertion Mode as defined in the OASIS Intellectual Property Rights (IPR) Policy.

---

### 1.g. Audience
The deliverables are targeted towards:
- Enterprise Software Architects, Security Engineers and Chief Information Security Officers (CISOs) designing secure enterprise RAG and LLM systems.
- Vector Database, Enterprise Search, and Lakehouse Providers seeking standardized access control envelopes.
- Ingestion, Crawler and Connector Framework Developers (e.g., Apache ManifoldCF, LangChain, LlamaIndex).
- Enterprise Content Management (ECM) and Business Process Management (BPM) Platform Vendors wanting native AI indexing.
- Data Integration Specialists and Platform Engineers building decoupled, high-throughput data pipelines.

---

### 1.h. Language
The Technical Committee will conduct its business and draft all deliverables in English.

---

### References (for Section 1)
- Open Ingestion Standard Manifesto:
  https://github.com/opencrawling/open-ingestion-standard/blob/master/MANIFESTO.md
- Open Ingestion Standard Architecture White Paper:
  https://github.com/opencrawling/open-ingestion-standard/blob/master/ois-whitepaper.md
- OIS Document Payload Schema:
  https://github.com/opencrawling/open-ingestion-standard/blob/master/schemas/document.schema.json
- OIS Job Configuration Schema:
  https://github.com/opencrawling/open-ingestion-standard/blob/master/schemas/job.schema.json
- OIS Payload Validation Examples:
  https://github.com/opencrawling/open-ingestion-standard/tree/master/examples
- OpenCrawling Reference Implementation Codebase:
  https://gitlab.com/opencrawling-group/opencrawling (An independent open-source reference implementation of the Open Ingestion Standard providing enterprise connector runtimes, Claim Check handling, cloud sidecar migration, open lakehouse table output via Apache Iceberg, and secure context retrieval via Model Context Protocol).

---

## Section 2: Additional Information

### 2.a. Identification of Similar Work
The Technical Committee has identified the following related initiatives and established standards and distinguishes its scope and synergies as follows:

1. OASIS Content Management Interoperability Services (CMIS) TC:
   CMIS is an established OASIS Standard defining domain models and web service interfaces for enterprise content management (ECM) repositories. The OIS TC does not define repository access APIs; rather, it directly builds upon CMIS by standardizing how CMIS metadata properties (`cmis:*`) and repository ACLs are extracted, structured into JSON envelopes and delivered either to AI/vector systems, open lakehouse tables (Apache Iceberg) or to cloud/lakehouse object storage as persistent `<key>.ois.json` sidecar files without losing access control semantics.

2. OASIS Data Provenance Standard TC:
   The Data Provenance Standard TC focuses on defining provenance, authenticity and usage-rights metadata for training data and AI-generated outputs. OIS operates at the data-in-motion logistics, cloud migration and runtime ingestion layer between source repositories, object stores and vector databases. OIS complements the Data Provenance Standard by carrying provenance envelopes (`ois:provenance`, including OAuth 2.0 RFC 8693 delegated agent identity `onBehalfOf` / `actorAgent`) and cryptographic binary checksums (`sha256`) through the ingestion and migration pipeline.

3. Coalition for Secure AI (CoSAI) and Model Context Protocol (MCP):
   CoSAI addresses overarching AI system security, Model Context Protocol (MCP, an open protocol for AI agents) security and agentic design security patterns. OIS aligns directly with CoSAI and the MCP ecosystem by providing the data-tier standard that enforces normative `FAIL_CLOSED` ACL/ReBAC preservation, in-flight pre-embedding PII governance (`ois:governance`) and delegated identity boundaries (`RFC 8693`) when autonomous agents discover repositories, query `.ois.json` sidecars or execute secure context retrieval tools via MCP servers.

4. OASIS eXtensible Access Control Markup Language (XACML) / ACAL TC and ReBAC (OpenFGA / Zanzibar):
   XACML provides fine-grained attribute-based access control (ABAC) and authorization architectures, while OpenFGA (CNCF) provides relationship-based access control (ReBAC). OIS does not develop policy evaluation engines; instead, OIS standardizes how security metadata (Active Directory SIDs, OAuth tokens, CMIS permissions and ReBAC relationship tuples `user:relation@object`) is structured within document payloads, `.ois.json` sidecars, and lakehouse tables under `FAIL_CLOSED` rules, allowing downstream systems to evaluate permissions against XACML/ACAL policy enforcement points or ReBAC engines (e.g., OpenFGA).

---

### 2.b. First TC Meeting
The first meeting of the TC is proposed to be held on Wednesday, January 13, 2027, at 16:00 UTC (virtual teleconference).
[Alternative date: Wednesday, December 16, 2026, at 16:00 UTC, subject to the Call for Participation date].
The meeting will be held virtually via teleconference.

---

### 2.c. Ongoing Meeting Schedule
The TC will meet bi-weekly on Wednesdays at 16:00 UTC via teleconference. Meeting hosting will rotate among member organizations or be facilitated by the TC Convener.

---

### 2.d. TC Proposers
The following eligible OASIS persons propose the formation of the OIS Technical Committee:

1. Piergiorgio Lucidi, piergiorgio@apache.org, OpenCrawling / The Apache Software Foundation [OASIS Member / Organizational Member 1]
2. Michael Cizmar, michael@michaelcizmar.com, MC+A [OASIS Member / Organizational Member 1 or 2]
3. Luis Cabaceira, luis.cabaceira@texter.ai, Texter Technologies [OASIS Member / Organizational Member 2]
4. [Proposer 4 Name], [Email Address], [OASIS Membership Affiliation / Organizational Member]
5. [Proposer 5 Name], [Email Address], [OASIS Membership Affiliation / Organizational Member]

---

### 2.e. Primary Representatives' Support
Statements of support from the Primary Representatives of the participating OASIS Organizational Members:

- Statement of Support from Organizational Member 1:
  "I, [Name of Primary Representative], [Email Address], as OASIS primary representative for [OASIS Organizational Member 1 Name], confirm our support for this proposed Charter and endorse our participant(s) listed above as named co-proposer(s)."

- Statement of Support from Organizational Member 2:
  "I, [Name of Primary Representative], [Email Address], as OASIS primary representative for [OASIS Organizational Member 2 Name], confirm our support for this proposed Charter and endorse our participant(s) listed above as named co-proposer(s)."

---

### 2.f. TC Convener
Piergiorgio Lucidi, piergiorgio@apache.org, OpenCrawling Initiative.

---

### 2.g. Anticipated Contributions
The Technical Committee will begin its work using the following initial specifications and schemas contributed by the Open Ingestion Standard initiative:

1. Open Ingestion Standard Manifesto:
   https://github.com/opencrawling/open-ingestion-standard/blob/master/MANIFESTO.md
2. Open Ingestion Standard Architecture White Paper:
   https://github.com/opencrawling/open-ingestion-standard/blob/master/ois-whitepaper.md
3. OIS Document Payload Schema (JSON Schema):
   https://github.com/opencrawling/open-ingestion-standard/blob/master/schemas/document.schema.json
4. OIS Job Configuration Schema (JSON Schema):
   https://github.com/opencrawling/open-ingestion-standard/blob/master/schemas/job.schema.json
5. Payload Validation Examples (CMIS and BPMN 2.0 mapping samples):
   https://github.com/opencrawling/open-ingestion-standard/tree/master/examples

---

### 2.h. FAQ Document
A FAQ document will be prepared and published in conjunction with the proposal announcement and Call for Participation on the TC workspace.

---

### 2.i. Work Product Titles and Acronyms
The Technical Committee expects to produce the following work products:

1. Open Ingestion Standard (OIS) Document Payload Specification (OIS-Payload)
2. Open Ingestion Standard (OIS) Job Configuration Specification (OIS-JobConfig)
3. Open Ingestion Standard (OIS) Architecture and Integration Guide (OIS-ArchGuide)
