# Decisions

Append-only. Newest at the bottom. To change a decision, add a new entry that
supersedes the old one, and note that in the old entry.

## D1: Work on branch development for onboarding (2026-12-04)

- **Decision:** Onboarding work (agent documentation, review findings and any
  later fixes) happens on the `development` branch, decided by the human.
- **Alternatives:** Working directly on `main`; a separate feature branch per
  milestone.
- **Why:** Keeps `main` matching the released version 1.0.0 while the project
  is reviewed, and fits the human's habit of squash-merging into `main`.
- **Revisit if:** The human wants per-milestone branches, or the onboarding
  work is merged and finished.
