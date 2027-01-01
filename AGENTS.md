# AP-HP FormBuilder

Angular web application to create and edit FHIR R4 Questionnaires, derived from the NLM FormBuilder. The product is in maintenance: make fixes only, and ask before adding a feature.

Edit this file, not `CLAUDE.md` or `GEMINI.md`: they only import it.

## Layout

- `src/app/`: the Angular application. `src/app/services/` holds the services.
- `src/environments/`: configuration, including the FHIR server URL.
- `cypress/`: end-to-end tests. Unit tests are the `*.spec.ts` files.

Keep the notices in `LICENSE.md` and `NOTICE.md`: they cover the NLM and UCUM material.

## Checks

```sh
npm run lint
npm run unit-test
npm run build
```

`npm test` also runs Cypress. Every push to `main` deploys the public demo.

## Git and commits

- Create a branch from `main` and open a pull request. Never push to `main`, force-push or merge a pull request: a maintainer merges it.
- Use [Conventional Commits](https://www.conventionalcommits.org/), with a header of 100 characters at most.
- Sign off every commit with `git commit -s` (DCO).
- Check `git status --short` before editing and preserve unrelated changes. For parallel tickets, follow the [worktree guide](docs/agents/worktrees.md).

## Skills

The [Matt Pocock skills](.agents/skills/) are vendored in this checkout. If your tool does not discover them, open `.agents/skills/<name>/SKILL.md` when a skill is requested and resolve its supporting files from that folder. The skills are written for Claude Code; read them this way:

- "the Skill tool", or `/<name>`: open `.agents/skills/<name>/SKILL.md` and follow it.
- A sub-agent: if your tool has none, do its brief yourself, one sub-agent after another, and keep each report separate.
- `/clear` or a fresh session: drop what you no longer need, or start a new session.

Don't edit `.agents/`, `.claude/skills/` or `skills-lock.json` by hand: `scripts/sync-skills.py` manages them, and CI fails on any drift. See [docs/agents/skills.md](docs/agents/skills.md).

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues on `aphp/formbuilder` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root, created when first needed. See `docs/agents/domain.md`.
