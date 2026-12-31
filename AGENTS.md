# Takatuf

A way for people who trust each other to share idle GPUs through private, invite-only clusters. **Design stage: there is no code yet**, only the published design, which is open for feedback. `README.md` is the entry point and links every design document.

This repo is public. Everything committed is public: no secrets, personal email addresses or private notes.

## Where things are

- `docs/objectives.md`: goals, non-goals and the success criteria for the first version
- `docs/architecture.md`, `docs/clusters.md`, `docs/devices-and-jobs.md`, `docs/security.md`: the proposed design
- `docs/decisions.md`: the main choices, why, and what would change them
- `docs/roadmap.md`: steps, each with a test that must pass before the next one starts
- `docs/open-questions.md`: questions 1 to 12, each linked to the GitHub issue with the same number

## Rules

- Don't start on code until step 0 of the roadmap (feedback on the design) is done or Fahad says so.
- The documents overlap on purpose, so a design change must reach all of them. Search `README.md` and `docs/` for the old claim, including diagrams, tables and the example YAML.
- When feedback changes a decision, record it in `docs/decisions.md`. When it settles an open question, update `docs/open-questions.md` and the linked issue.
- Headings are link targets (for example `open-questions.md#7-do-we-need-credits`). If you rename or renumber one, fix every link to it.
- Mark what is untested as untested, and link a source for claims about other products. Never make the security model sound stronger than it is: owners can read any job that runs on their machine.
- Write in plain English, as "we", with British spelling.
- Post on GitHub issues only when Fahad asks.

## Tasks

Public design discussion happens in GitHub issues. Internal work is tracked in beads (`bd ready`), which stays on this machine: never add a Dolt remote or commit `.beads/issues.jsonl`, because either would publish it.
