# Lifecycle evidence

Use this directory to record what happened during the DataSentinel AI challenge. Keep one Markdown record per working session at `evidence/NN-stage/session-NNN.md`, numbered within each stage starting at `001`. Link to repository-relative files, test reports, or reviewed screenshots when they substantiate a claim.

## Stage map

Understand is the confirmed starting stage. The remaining names are provisional pending confirmation of the challenge’s terminology. Create each stage directory when there is a record to add.

| Stage directory | Evidence to record |
| --- | --- |
| `01-understand` | Original request, problem statement, constraints, repository baseline, assumptions, and open questions. |
| `02-plan` | MVP scope, milestones, acceptance criteria, and trade-offs against the time budget. |
| `03-design` | Data flow, interfaces, detection and explanation design, and reasons for key choices. |
| `04-build` | Implemented changes, linked files, commands run, and observed outcomes or blockers. |
| `05-test` | Dataset provenance or fixture generation, test commands, expected behavior, actual results, and gaps. |
| `06-review` | Review findings, dispositions, follow-up changes, and recorded human feedback. |
| `07-release` | Release checks, authorized publication or deployment, demo instructions, and the observed result. |
| `08-reflect` | Outcomes against acceptance criteria, lessons, known limitations, and follow-up work. |

## Session record

- Capture the prompt, objective, constraints, assumptions, and decisions. Use a marked redaction for any sensitive material in a prompt or output.
- Record actions and artifacts produced. For each verification step, capture the command or procedure and observed result. Mark checks as passed, failed, skipped, or blocked as applicable, with reasons for skipped or blocked checks.
- Record unresolved questions and the next proposed step. Keep plans and expected outcomes separate from actions taken and results observed.
- Include fields for model, reasoning effort, and human review. Leave unavailable values and pending human review fields blank for the owner to fill in.
- Use only public or synthetic datasets. Omit confidential employer code, customer data, credentials, and sensitive output from all records and linked artifacts.

The [first Understand session](01-understand/session-001.md) records the project kickoff and repository baseline.
