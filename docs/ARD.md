# NodeTasks Agent Requirement Document

**Decision in one line:** Make evaluation tasks searchable and reusable while carrying the exact provenance and scoring limits into every bundle.

**Evidence and status:** Code and repository evidence at [source baseline](https://github.com/HomenShum/NodeTasks/tree/3b77d4d2eb2a715af1513a7b69ce70d84aba13d4). This is a design and verification document, not release acceptance or approval. Items under proposed gates are not outcomes.

## 1. Business problem, current workflow and alternatives

Evaluators otherwise hunt through upstream project scripts or copy task names into private spreadsheets and lose the source and verifier expectations. Use a simple curated list for a single suite. Use NodeTasks when cross-suite discovery, export or entrypoint validation justify an index. No measured reduction in evaluator time is asserted.

## 2. Scope, triggers and platform

Build a generated catalog from curated and vendored NodeRoom source metadata; expose search through CLI, static browser, Streamlit and packaged bundles. The validator hashes artifacts, schemas and the vendored source tree; proof checks the committed receipt. Local catalog Q&A is deterministic; optional endpoint mode sends bounded catalog questions to a trusted operator-configured host.

### System context (current)

```mermaid
flowchart LR
  N["Curated tasks and vendored NodeRoom provenance"] --> C["Generated audited catalog"]
  C --> B["CLI, static browser, Streamlit"]
  C --> P["Deterministic corpus receipt"]
  B --> E["Evaluator selects bundle"]
  B -.-> H["Optional trusted NodeAgent host"]
```

### Execution flow (current)

```mermaid
flowchart TD
  G["Generate catalog or read committed snapshot"] --> H["Check source and artifact hashes"]
  H --> S["Search and choose saved view"]
  S --> D["Inspect provenance and scorer expectations"]
  D --> E["Download task bundle"]
  E --> X["Run only in separately authorized external harness"]
```

## 3. Guardrails, human review and governance

Corpus and receipt authority are local to NodeTasks; vendored copies do not own NodeRoom or NodeAgent behavior. The explorer does not execute a task. Mark local proxy, product-path completion and official semantic score separately. Keep direct endpoint mode on trusted developer instances; a shared deployment requires an operator-enforced endpoint policy. Synthetic finance fixtures are not decision inputs.

```mermaid
flowchart LR
  R["Task report"] --> P["Product-path receipt, if available"]
  R --> O{"Official upstream verifier outcome present?"}
  O -->|Yes| S["Report upstream score with provenance"]
  O -->|No| U["No official score claim"]
```

## 4. Evaluation and acceptance

| Gate | Expected observable evidence |
| --- | --- |
| Corpus integrity | Receipt matches canonical inputs, source tree, schema and semantic boundaries. |
| First-use | Start from a clean checkout/export; verify ranked search, bundle, cited provenance and local Q&A. |
| Scoring | Negative case cannot turn proxy completion into official scoring; runtime proof belongs to the harness that actually ran. |

Local replay/checks for reviewers (run in isolation):

```sh
npm run doctor
npm run check
npm run proof
npm run search -- graph nodeagent --limit 5
```

**Evidence limitations:** Committed corpus proof establishes deterministic integrity and no official-score claims. Handoff records first-use evidence with stated deployment and shared-CI limits.

## 5. Ownership, rollout, risks and timeline

Corpus maintainer owns provenance and release receipt; upstream projects own task execution/contracts; evaluator owns approved harness and score. Start offline, opt into an endpoint only after data/access review, and switch back to local catalog mode if unsafe or unavailable.

## 6. Evidence map

- [NodeKit corpus declaration](../nodekit.yaml)
- [Receipt validator](../scripts/validate-catalog.mjs)
- [CLI search](../scripts/search-tasks.mjs)
- [Generated proof receipt](../proof/corpus-receipt.json)
- [Optional endpoint contract](NODEAGENT_BRIDGE.md)
- [First-use handoff](../HANDOFF.md)

Method reference: [Anthropic's agent delivery playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), adapted to the repository's actual role and evidence.
