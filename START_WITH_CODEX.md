# First Codex session

Create a GitHub repository (private initially recommended while licensing and product strategy are undecided), place these files at its root, commit them, then open the repository in Codex. Do not initialize a competing README if uploading this one.

Paste this prompt:

> Read AGENTS.md, README.md, ROADMAP.md and all design documents. Treat this repo as my learning-first AI engineering project. My goals are to become a strong Applied AI/Forward Deployed Engineer, build a standout evidence-based portfolio and potentially sell a product to real short-term rental hosts. I do not want to write code manually; I want to understand and defend every meaningful decision. Begin with Phase 0 only. Explain the project scope and architecture back to me, identify inconsistencies or assumptions, propose the smallest next increment and its acceptance tests, and ask for approval before implementation. Do not build the whole app or choose unverified model IDs. Teach me the concepts, alternatives and trade-offs, then implement agreed increments and test them. Update the learning log and ADRs after each milestone.

## Session restart prompt
> Read AGENTS.md and docs/learning/progress.md, inspect the current git diff and tests, summarize the last verified milestone and unresolved decisions, and propose the next smallest step. Do not assume prior work succeeded.

## Working agreements
Use a separate branch for each milestone if useful. Keep commits small. Review generated diffs, run tests, and keep main stable. The owner decides when to proceed. No paid services, public deployment or customer contact without approval.
