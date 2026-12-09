# CareCue

Final project for the AI4Devs course (LIDR). Public repository: never add real client names, real patient data or secrets.

CareCue adds HIPAA guidance and process guidance inside HubSpot for healthcare organizations (Chrome extension + admin panel + API + database).

## Workflow: spec-driven development with Spec Kit
1. `/speckit-constitution` → `.specify/memory/constitution.md` (project principles; binding).
2. `/speckit-specify` → `specs/<NNN-feature>/spec.md` (what and why, no tech).
3. `/speckit-clarify` → resolve ambiguities and scope cuts in the spec.
4. `/speckit-plan` → `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`.
5. `/speckit-tasks` → `tasks.md`; `/speckit-analyze` for consistency before coding.
6. `/speckit-implement` → code, test first.
Never write code that is not traced to a task in `tasks.md`. When a spec artifact changes, update the matching `readme.md` section.

## Course deliverables
- `readme.md` (course template, in Spanish) is filled from the spec artifacts: product (spec), architecture/data model/API (plan, data-model, contracts), user stories (spec), tickets (tasks).
- `prompts.md` (Spanish): log each key prompt and the human corrections made to the AI output, by section.
- Delivery = branch + course form, no PR: `feature/entrega-1-lmam`, `feature/entrega-2-lmam`, `final-project-lmam`, each from the latest work.

## Rules
- Text typed into HubSpot records is analysed only in the browser. Never send that text or HubSpot record values to the server; never store or log them. Admin configuration written in CareCue (notes, messages, playbooks) may be stored but must not contain health data; the admin site warns before saving.
- All data is synthetic (seed, fixtures, screenshots, video).
- Docs in Spanish; code, comments and commits in English.
- Use only test credentials; `.env` is never committed, `.env.example` keeps empty values.
