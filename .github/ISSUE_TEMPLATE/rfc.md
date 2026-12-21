---
name: OIS RFC / Normative Specification Proposal
about: Propose a normative change, schema amendment, or conformance rule for the Open Ingestion Standard (OIS)
title: "Proposal: [Concise RFC Title]"
labels: ["proposal", "rfc"]
assignees: ""
---

## 1. Summary

<!-- A concise 2-3 sentence summary of the proposed normative change or RFC. -->

## 2. Scope Alignment

Confirm which area(s) of [`SCOPE.md`](../../SCOPE.md) this proposal addresses:

- [ ] Canonical Document Envelope (including lifecycle actions and tombstone deletes)
- [ ] Provenance Metadata
- [ ] Zero-Trust `ALLOW`/`DENY` ACL Semantics & Permission Revocation
- [ ] Machine-Readable Contract Bindings (JSON Schema / Protobuf)
- [ ] Conformance Profiles & Validation Rules

## 3. Motivation & Problem Statement

<!-- What interoperability, security, or data-modeling problem does this RFC solve? Why is a normative change needed? -->

## 4. Proposed Specification Changes

<!-- Describe the exact normative changes using RFC 2119 keywords (MUST, SHOULD, MAY). Include schema diffs, Protobuf snippets, or example payloads where applicable. -->

### Affected Artifacts
- `schemas/document.schema.json`:
- `schemas/job.schema.json`:
- `proto/` (if applicable):
- `examples/`:
- Specification / documentation files:

## 5. Security, Privacy & Fail-Closed Impact

<!-- Analyze any impact on Zero-Trust ACL evaluation, permission revocation, PII governance, or provenance integrity. -->

## 6. Backward Compatibility & Migration

<!-- Is this a backward-compatible addition or a breaking change? How should existing independent implementations migrate? -->

## 7. Alternatives Considered

<!-- Briefly document alternative approaches and why they were not selected. -->

## 8. Contributor Agreement

- [ ] I confirm that this proposal is within [`SCOPE.md`](../../SCOPE.md) and that my contributions are submitted under [`CONTRIBUTOR_LICENSE_AGREEMENT.md`](../../CONTRIBUTOR_LICENSE_AGREEMENT.md) and [`COMMUNITY_SPECIFICATION_LICENSE.md`](../../COMMUNITY_SPECIFICATION_LICENSE.md).
