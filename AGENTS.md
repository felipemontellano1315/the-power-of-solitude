# AGENTS.md

Rules for any AI agent (or person) changing this repo. This repo follows CATS discipline.

1. **Workplan first** for substantive work (>100 lines, security-sensitive, new integration, schema change):
   copy `docs/workplans/_template.md` to `docs/workplans/YYYY-MM-DD-<slug>.md`, fill it in, commit it
   before the code, and complete its Post-implementation section when the work lands.
2. **Smallest complete change** (Ponytail): no speculative abstractions, no new dependency when the
   standard library or an existing one does the job. Review the diff before opening a PR.
3. **Branch + PR.** Every change goes through a PR: no direct pushes to the default branch, no
   force-push. Merging your own PR is fine once you have reviewed the diff and any CI is green.
4. **Small commits**, one logical change each; update this file and the README in the same commit
   when behavior or workflow changes.
5. **No secrets in the repo**: no `.env`, keys or tokens committed, printed or logged.
