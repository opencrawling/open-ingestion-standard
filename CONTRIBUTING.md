# Community Specification Contribution Policy 1.0

This document provides the contribution policy for specifications and other documents developed using the Community Specification process in a repository (each a “Working Group”).  Additional or alternate contribution policies may be adopted and documented by the Working Group.

## 1.	Contribution Guidelines.

This Working Group accepts contributions via pull requests. The following section outlines the process for merging contributions to the specification

**1.1.	Issues.**  Issues are used as the primary method for tracking anything to do with this specification Working Group.

**1.1.1.	Issue Types.**  There are three types of issues (each with their own corresponding label):

**1.1.1.1.	Discussion.** These are support or functionality inquiries that we want to have a record of for future reference. Depending on the discussion, these can turn into "Spec Change" issues.

**1.1.1.2.	Proposal.** Used for items that propose a new ideas or functionality that require a larger discussion. This allows for feedback from others before a specification change is actually written. All issues that are proposals should both have a label and an issue title of "Proposal: [the rest of the title]." A proposal can become a "Spec Change" and does not require a milestone.

**1.1.1.3.	Spec Change:** These track specific spec changes and ideas until they are complete. They can evolve from "Proposal" and "Discussion" items, or can be submitted individually depending on the size. Each spec change should be placed into a milestone.

## 2.	Issue Lifecycle.

The issue lifecycle is mainly driven by the Maintainer. All issue types follow the same general lifecycle. Differences are noted below.

**2.1.	Issue Creation.**

**2.2.	Triage.**

o	The Editor in charge of triaging will apply the proper labels for the issue. This includes labels for priority, type, and metadata.

o	(If needed) Clean up the title to succinctly and clearly state the issue. Also ensure that proposals are prefaced with "Proposal".

**2.3.	Discussion.**

o	"Spec Change" issues should be connected to the pull request that resolves it.

o	Whoever is working on a "Spec Change" issue should either assign the issue to themselves or make a comment in the issue saying that they are taking it.

o	"Proposal" and "Discussion" issues should stay open until resolved.

**2.4.	Issue Closure.**

## 3.	How to Contribute a Patch.

The Working Group uses pull requests to track changes. To submit a change to the specification:

**3.1	Fork the Repo, modify the Specification to Address the Issue.**

**3.2.	Submit a Pull Request.**

## 4.	Pull Request Workflow.

The next section contains more information on the workflow followed for Pull Requests.

**4.1.	Pull Request Creation.**

o	We welcome pull requests that are currently in progress. They are a great way to keep track of important work that is in-flight, but useful for others to see. If a pull request is a work in progress, it should be prefaced with "WIP: [title]". You should also add the wip label Once the pull request is ready for review, remove "WIP" from the title and label.

o	It is preferred, but not required, to have a pull request tied to a specific issue. There can be circumstances where if it is a quick fix then an issue might be overkill. The details provided in the pull request description would suffice in this case.

**4.2.	Triage**

o	The Editor in charge of triaging will apply the proper labels for the issue. This should include at least a size label, a milestone, and awaiting review once all labels are applied.

**4.3.	Reviewing/Discussion.**

o	All reviews will be completed using the review tool.

o	A "Comment" review should be used when there are questions about the spec that should be answered, but that don't involve spec changes. This type of review does not count as approval.

o	A "Changes Requested" review indicates that changes to the spec need to be made before they will be merged.

o	Reviewers should update labels as needed (such as needs rebase).

o	When a review is approved, the reviewer should add LGTM as a comment.

o	Final approval is required by a designated Editor. Merging is blocked without this final approval. Editors will factor reviews from all other reviewers into their approval process.

**4.4.	Responsive.** Pull request owner should try to be responsive to comments by answering questions or changing text. Once all comments have been addressed, the pull request is ready to be merged.

**4.5.	Merge or Close.**

o	A pull request should stay open until a Maintainer has marked the pull request as approved.

o	Pull requests can be closed by the author without merging.

o	Pull requests may be closed by a Maintainer if the decision is made that it is not going to be merged.

---

## OIS Contribution Addendum

### Legal Agreement & Licensing

**Submitting a Pull Request or other Contribution to this repository constitutes your agreement to [CONTRIBUTOR_LICENSE_AGREEMENT.md](CONTRIBUTOR_LICENSE_AGREEMENT.md) and [COMMUNITY_SPECIFICATION_LICENSE.md](COMMUNITY_SPECIFICATION_LICENSE.md)** (for specifications and normative text), as well as the **Apache License, Version 2.0** ([LICENSE](LICENSE), for JSON Schemas, Protobuf definitions, examples, and tooling) as detailed in [LICENSE.md](LICENSE.md).

Before contributing, please verify that:
1. Your contribution falls within [SCOPE.md](SCOPE.md).
2. You have legal authority (including employer authorization, if applicable) to make the grants set forth in [CONTRIBUTOR_LICENSE_AGREEMENT.md](CONTRIBUTOR_LICENSE_AGREEMENT.md).
3. You abide by the [Code of Conduct](CODE_OF_CONDUCT.md).

### OIS RFC & Specification Change Workflow

For normative changes to OIS contracts, schemas, or conformance rules:
1. Open a **Request for Comments (RFC)** issue using the [RFC issue template](.github/ISSUE_TEMPLATE/rfc.md) (`Proposal: ...` or `RFC-NNN: ...`).
2. Gather community feedback and resolve open design questions before or alongside submitting a Pull Request.
3. Update relevant schemas (`schemas/`), Protobuf definitions (`proto/`, when applicable), examples (`examples/`), and specification documentation together.
4. Complete the Pull Request checklist in [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md).

### Local Schema Validation

Before opening a Pull Request, run the schema validation checks against all examples (matching `.github/workflows/validate-schemas.yml`):

```bash
# Python (matches CI workflow)
pip install jsonschema pyyaml
python3 -c "
import glob, json, yaml, jsonschema

doc_schema = json.load(open('schemas/document.schema.json'))
for doc_path in sorted(glob.glob('examples/sample-document*.json')):
    jsonschema.validate(json.load(open(doc_path)), doc_schema)
    print(f'Validated document payload: {doc_path}')

job_schema = json.load(open('schemas/job.schema.json'))
for job_path in sorted(glob.glob('examples/sample-job*.json')):
    jsonschema.validate(json.load(open(job_path)), job_schema)
    print(f'Validated JSON job payload: {job_path}')

for job_yaml_path in sorted(glob.glob('examples/sample-job*.yaml')):
    jsonschema.validate(yaml.safe_load(open(job_yaml_path)), job_schema)
    print(f'Validated YAML job payload: {job_yaml_path}')
"
```

Alternatively, validate individual files with Node.js `ajv-cli`:

```bash
npm install -g ajv-cli
ajv validate -s schemas/document.schema.json -d examples/sample-document.json
ajv validate -s schemas/job.schema.json -d examples/sample-job.yaml
ajv validate -s schemas/job.schema.json -d examples/sample-job.json
```
