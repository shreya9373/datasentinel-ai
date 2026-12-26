# Stage 1 · Understand · Session 001

- **Session ID** `01-understand/session-001`
- **Date** 2026-12-26 (local time, UTC+05:30). The local date and file timestamps were checked with PowerShell.
- **Lifecycle stage** Stage 1 — Understand
- **Model** To be filled by developer
- **Reasoning effort** To be filled by developer

## Exact user prompts

### 1. Repository kickoff and evidence setup

````markdown
```text
You are my software engineering assistant for the
Build with Codex One-Month Challenge.

Project: DataSentinel AI

Objective:
Build a lightweight ML monitoring platform that detects
data quality issues and data drift, and provides
evidence-grounded AI incident explanations.

Constraints:
- Solo developer.
- 30-day development window.
- Approximately 2 hours per day.
- Python-first implementation.
- Public GitHub repository.
- Public or synthetic datasets only.
- No confidential employer code, customer data,
  or credentials.
- Prioritize a working, tested MVP.

We are currently in Stage 1: Understand.

Do not implement application functionality or install
dependencies yet.

First inspect the repository.

Create the following files:

1. AGENTS.md
   Include concise project-wide working agreements,
   scope boundaries, privacy requirements, testing
   expectations and approval requirements.

2. evidence/README.md
   Define how we will record evidence for all eight
   lifecycle stages.

3. evidence/01-understand/session-001.md
   Record this prompt, the task objective, constraints,
   assumptions and actual actions performed.
   Leave model, reasoning effort and human review
   fields for me to fill in.

Do not invent evidence or claim tests were executed
if they were not.

Do not commit or push changes.

After completing the task, report:
- Files created
- Decisions made
- Assumptions
- Unresolved questions
- Recommended next step
```
````

### 2. Problem and product research

````markdown
```text
We are continuing Stage 1: Understand.

Read the applicable AGENTS.md instructions.

Act as an ML systems engineer and product researcher.

Investigate the real-world problem DataSentinel AI
is intended to solve.

Research the following:

1. Why deployed ML systems require data monitoring.
2. Common data quality and data drift failure scenarios.
3. Target users and their pain points.
4. Existing solutions, including:
   - Evidently AI
   - WhyLabs
   - NannyML
   - Great Expectations
5. Features and limitations of existing solutions.
6. Potential differentiation for DataSentinel AI.
7. A feasible MVP for a solo developer with 60 hours.
8. Measurable success criteria.
9. Technical risks and mitigation strategies.
10. Suitable public or synthetic evaluation datasets.

Use primary documentation when internet access is
available. Include source URLs for verified claims.

If internet access is unavailable, clearly mark
unverified claims and research tasks for human review.

Distinguish facts, assumptions and proposed decisions.

Do not exaggerate the limitations of competitors.

Save the findings in:
evidence/01-understand/problem-analysis.md

Do not write application code, install dependencies,
commit or push changes.

Summarize the most important findings and decisions
that require my approval.
```
````

### 3. Evidence pack session record

````markdown
```text
Document the work performed in this Codex session for
the Build with Codex One-Month Challenge evidence pack.

Create or update:
evidence/01-understand/session-001.md

Include:
1. Session ID and date.
2. Lifecycle stage.
3. Objective of the session.
4. Exact user prompts.
5. Codex capabilities actually used.
6. Model and reasoning effort, if verifiable.
7. Files created or modified.
8. Commands executed and their results.
9. Decisions and trade-offs.
10. Errors encountered and how they were resolved.
11. Verification performed.
12. Pending tasks.
13. Human review section.

Leave unverifiable information as "To be filled
by developer".

Do not fabricate any evidence, test results,
model information or human approvals.

Do not commit or push changes.
```
````

## Session objective and constraints

Inspect the repository, establish project-wide working agreements and a lifecycle evidence workflow, and research the problem DataSentinel AI would solve. Leave a source-backed problem analysis and a record of what Codex actually did. The project is Python-first, targets a public GitHub repository, and is budgeted for one developer over 30 days at roughly two hours per day. Use public or synthetic data and exclude confidential employer code, customer data, and credentials. Stage 1 work covered inspection, research, documentation, and verification.

## Codex capabilities used

- **Repository inspection** through PowerShell, Git, and ripgrep for file discovery, contents, status, and commit history.
- **Web research** through searches, page opens, and in-page searches. Consulted primary documentation, project repositories, Google's production research, and the UCI dataset catalog. Source URLs are in the [problem analysis](problem-analysis.md).
- **Workspace editing** through `apply_patch` to create and revise Markdown files.
- **Documentation verification** through PowerShell checks for file paths, links, whitespace, structure, and the proposed hour total.

## Files created or modified

| File | Work performed |
| --- | --- |
| [AGENTS.md](../../AGENTS.md) | Created project agreements for scope, privacy, verification, and approval. |
| [evidence/README.md](../README.md) | Created a guide for recording evidence across eight lifecycle stages. |
| [problem-analysis.md](problem-analysis.md) | Created and refined the source-backed research, competitor comparison, and proposed MVP and evaluation plan. |
| `evidence/01-understand/session-001.md` | Created the kickoff record, added verification results, and expanded it to cover this session's three requests. |

## Commands and observed results

Compound PowerShell checks are described by the commands and procedures they used. Web actions and file patches are listed separately from shell commands.

| Work | Commands or tool actions actually used | Observed result |
| --- | --- | --- |
| Inspect the initial repository | `git status --short --branch`, `git log -5 --oneline`, `Get-ChildItem -Force`, `rg --files --hidden -g '!.git' -g '!*lock*'`, `Get-ChildItem -LiteralPath .. -Filter AGENTS.md -Force` | Clean `main` tracking `origin/main`, with one local commit, `b7b0201` (`Initial commit`). The root inventory contained `.git` and the three starter files. The parent-directory check returned no `AGENTS.md`. |
| Read the starter files | `Get-Content -LiteralPath README.md`, `Get-Content -LiteralPath LICENSE -TotalCount 12`, `Get-Content -LiteralPath .gitignore`, `git ls-files` | The README described the monitoring project, the license header identified MIT, and `.gitignore` contained Python-oriented rules. Git listed only `.gitignore`, `LICENSE`, and `README.md`. |
| Create and verify the kickoff documents | `apply_patch`, then a PowerShell loop using `Get-Content`, `Resolve-Path`, `Test-Path`, and a trailing-whitespace regex. Rechecked with `Select-String`, `git status --short --untracked-files=all`, and `git log -1 --oneline`. | The three requested files existed. Their relative links resolved, no trailing whitespace was reported, and only those files appeared as untracked. HEAD remained `b7b0201`. |
| Confirm instructions and locate research files | `Get-Content -Raw -LiteralPath AGENTS.md`, `Get-Content -Raw -LiteralPath evidence/README.md`, `git status --short --branch --untracked-files=all`, `rg --files -g AGENTS.md -g problem-analysis.md -g session-001.md` | Located the working agreements and session record. `problem-analysis.md` did not exist before the research. The three kickoff files were still untracked. |
| Research the problem and competing tools | Web searches, `open`, and `find` through the web tool | Access to primary sources succeeded. Verified documented capabilities of Evidently AI, WhyLabs, NannyML, and GX Core, checked vendor lifecycle announcements, and confirmed UCI Bike Sharing's dataset fields and CC BY 4.0 license. |
| Create and verify the analysis | `apply_patch`, `Get-Content -Raw -Encoding UTF8`, regex extraction of source URLs, `Measure-Object -Sum`, `Select-String`, `git status --short --untracked-files=all`, `git log -1 --oneline` | Reviewed the ten research topics, inspected extracted sources, found no trailing whitespace, and confirmed six budget allocations totaling 60 hours. Git listed the four session documents as untracked and HEAD remained `b7b0201`. |
| Verify the record date and current files | `Get-Date -Format 'yyyy-MM-dd zzz'`, `Get-Item -LiteralPath` for the four evidence and agreement files, `Get-Content -Raw -Encoding UTF8`, `git status --short --branch --untracked-files=all`, `git log -1 --oneline` | Local date was `2026-12-26 +05:30`. File timestamps showed the documents were created on the same local date. The evidence guide displayed correctly under UTF-8. All four files were present and untracked. |
| Update and check this record | `apply_patch`, then PowerShell checks for required headings, three intact prompt blocks, relative links, and whitespace, followed by `git status --short --branch --untracked-files=all` and `git log -1 --oneline`. | See the verification section below. |

## Decisions and trade-offs

- Use numbered Markdown evidence records. Stage names and order after Understand remain provisional pending confirmation of the challenge terminology.
- Treat the repository README as the initial product summary. The research separates verified documentation from assumptions about user demand, effort, and release targets. The competitor comparison describes documented features and trade-offs. Products were not exercised directly.
- Propose one Python CLI for one reference/current CSV pair, with deterministic quality checks, numeric and categorical drift checks, and a JSON evidence file that backs a Markdown incident brief. A small batch workflow leaves room for verification within the 60-hour ceiling. Streaming, dashboards, and model performance estimation remain outside the proposed MVP.
- Propose seeded synthetic fixtures for controlled incidents and UCI Bike Sharing for a realistic replay. An optional AI backend would work from validated finding IDs and aggregate evidence, with an offline brief available through the deterministic renderer. These are proposals pending owner approval.

## Errors and resolution

- A PowerShell read without an explicit encoding displayed the curly apostrophe in the evidence guide incorrectly. Reading with `-Encoding UTF8` displayed the correct text. No file change was needed.
- The web lookup for the phrase `running locally` in the WhyLabs platform README returned no match. Used the project's published source, documented components, and company announcement to describe the release. Current hosted availability, support, and deployment parity were left unverified.

## Verification

- **Passed during kickoff** — the three initial files existed, their relative links resolved, and the whitespace check passed.
- **Passed during research** — the document covered the ten requested topics, cited primary sources, and the six budget allocations summed to 60 hours.
- **Passed during evidence update** — checked section coverage, compared the three prompt transcriptions with the user messages, validated relative links, and checked trailing whitespace. Git showed the four documentation files as untracked, with HEAD at `b7b0201`.
- **Skipped** — application tests, competitor runs, dataset replay, benchmarks, and user interviews. The repository contained no application or test suite at inspection, and the research was based on documentation. No application code was written, dependencies installed, or datasets downloaded. No commits or pushes were made.

## Pending tasks

- Confirm the challenge's official stage names and order for stages 2–8.
- Review the proposed target user, batch CLI scope, 60-hour allocation, datasets, and measurable release gates.
- Confirm an explanation backend and any applicable processing or spend approval. Decide whether fallback-only delivery is acceptable if an AI-assisted run is blocked.
- After scope approval, turn the proposed criteria into a test plan with predeclared synthetic injections, seed partitions, and expected evidence outputs.

## Human review

- **Reviewer** To be filled by developer
- **Review date** To be filled by developer
- **Review outcome or approval** To be filled by developer
- **Comments or corrections** To be filled by developer
