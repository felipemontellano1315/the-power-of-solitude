# Workplan: SHORT-SLUG

> Use this template for substantive PRs (>100 LOC, schema migrations,
> security-sensitive changes, new external integrations). Trivial fixes
> (typos, tightening, hotfixes) don't need a workplan.
>
> Inspired by the baseline-repos workplan-first pattern. File a workplan
> here BEFORE the code change, then update it with actual files changed +
> verification results + commit SHA after the work is done. The slug in
> the filename and the commit message link them.

## Intent (1-3 sentences)

What problem does this solve. Why now. Who asked.

## Scope

What files / modules / services will change. What's out of scope (call it out
explicitly to prevent scope creep).

## Risk + reversibility

- **Tier (0-3)**: 0 = local reversible, 1 = local irreversible, 2 = remote/user-visible, 3 = external/permanent
- **Rollback plan**: how to undo if the change goes wrong post-deploy
- **Blast radius**: what breaks if this code path fails

## Security considerations

- Security controls touched (auth, input validation, data handling), if relevant
- Secrets handled (none allowed unless explicitly justified)
- New attack surface introduced
- Permission implications (does anything get newly exposed?)

## Verification plan

- Tests or checks to run
- Manual smoke tests
- What "done" looks like (concrete observable behavior)

## Open questions

Things the owner should weigh in on before merging.

---

## Post-implementation (fill in after PR lands)

- **Commit SHA**:
- **Files actually changed**:
- **Verification results**:
- **Surprises encountered**:
- **Follow-ups for next session**:
