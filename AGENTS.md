# DataSentinel AI working agreements

## Scope and workflow

- Build a Python-first MVP that detects data quality issues and data drift and produces AI incident explanations grounded in recorded monitoring evidence.
- Plan for one developer, 30 days, and roughly two hours per day. Prioritize a working, tested end-to-end flow and keep changes small enough to review in one session.
- Inspect the repository before editing, preserve existing work, and record decisions and verification in [the evidence log](evidence/README.md).
- Stage 1 is Understand. Limit this stage to repository inspection, requirements, and documentation. Application implementation and dependency installation must wait until the owner authorizes work beyond this stage.

## Public repository and privacy

- Use public or synthetic datasets only. Record the source and license or terms for public data, or the generation method for synthetic data.
- Keep confidential employer code, customer data, credentials, and sensitive logs out of the repository, prompts, and evidence artifacts. Review excerpts and screenshots for sensitive content before sharing.
- Ground incident explanations in recorded checks and measurements. Label uncertainty and distinguish observed changes from proposed causes.

## Verification and approval

- For application changes, run relevant tests and verify the affected workflow through its normal entry point. Cover detection, stable inputs, and expected failure paths with reproducible fixtures as the MVP develops.
- For documentation changes, review content, paths, and relative links. Record checks actually performed, their outcomes, and any checks skipped or blocked.
- Obtain explicit owner approval before expanding MVP scope, creating paid resources, deploying, publishing artifacts externally, or taking destructive actions. Commit or push only when explicitly authorized.
- Leave human review fields for the owner to complete.
