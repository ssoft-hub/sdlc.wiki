# Branching and workflow

## Branches

| Branch | Holds | Reached by |
|---|---|---|
| `main` | released versions; the default branch, so `claude plugin marketplace add ssoft-hub/sdlc` installs from it | a pull request from `dev` at a release, tagged with the version |
| `dev` | integration: everything done and not yet released | a pull request from a feature branch, after review and CI |
| feature | one issue, named `<user>/<type>/SDLC-<n>/<subject>` | branched from `dev` |

No commit lands on `main` or `dev` directly. Because `dev` is not the default branch, a
`Closes #n` in a pull request into `dev` does not close the issue: the issue is closed by
hand once the pull request merges into `dev`.

## The cycle of one skill

| Step | Produces | Approved by |
|---|---|---|
| 1. Case table | the situations the skill covers, in the standard's terms, each an outcome with its clause | the user |
| 2. Text | the skill in the [process skill form](Process-skill-form) | - |
| 3. Review | the skill alone, read whole, at most three passes | - |
| 4. Eval cases | prompts and rubrics judged by outcome, known answers with fixed verdicts | the user |
| 5. Judge check | every known answer judged as its fixture states | - |
| 6. Measurement | runs with the skill and without it; a case both pass stays as a regression check | - |
| 7. Pull request | into `dev` | the user's review |
| 8. Merge | the skill in `dev` | the user's word |

A skill that absorbs content of an old skill names that old skill in its pull request; the
old one is retired in [ssoft-hub/ai](https://github.com/ssoft-hub/ai) only when the plugin
replaces that configuration.

## Order

Stage 1 is built top-down along the [skill tree](Skill-tree): the life cycle, then the
technical management processes, then the technical processes in life cycle order, each
process before its practices and each practice before its language and tool skills.
