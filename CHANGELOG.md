# Changelog

All notable changes to `blind-review-loop` will be documented in this file.

## [1.1.0] - 2026-12-16

### Added
- **Comprehension-First Gate ("No questions" ≠ "Understood")**: Every blind reader must first paraphrase the document's core intent in 1 sentence (≤ 50 chars); intent mismatch counts as an immediate fail even with zero blocking questions.
- **Two-Stage Funnel Architecture**: Cheap 3-reader `flash` iteration rounds clear all blocking issues quickly, followed by a fresh 5-reader Final Gate (`≥ 4/5` pass + accurate intent) for Balanced/Deep tiers; Light tier requires `3/3` unanimous pass to avoid `2/3` coin-flip noise.
- **Non-Voting Fact & Tiered Adoption Rules**: Blocking issues with evidence are fixed from 1 reader; factual disputes are independently verified (never voted on); edits strictly prohibit fabricating new facts or distorting author intent; optional background explanations require `≥ 2` readers on the same root cause.
- **Lightweight Coordinator-Only Skip List & Explicit Non-Convergence Report**: Hard cap tightened to 3 blind-review rounds; unconverged drafts report remaining unresolved blockers transparently instead of being silently labeled final.

### Changed
- **Blocking-Only Output Schema**: Removed Minor/style suggestions from reader prompts to cut unnecessary output and coordinator-context tokens by ~50%.
- Updated `SKILL.md`, `references/` templates/guardrails/reports, `examples/walkthrough-strategy-memo.md`, and bilingual READMEs to align with `v1.1.0`.

## [1.0.0] - 2026-12-15

### Added
- Initial public release of the `blind-review-loop` Agent Skill (`SKILL.md` with YAML frontmatter).
- Two-stage blind-review workflow: optional multi-persona adversarial Red-Team (`v1.0 → v2.0`) and zero-context ordinary-reader convergence loop (`v2.0 → v3.0`, strictly `> 50%` no-doubts threshold with circuit breaker).
- Three configurable cost tiers (`Light`, `Balanced`, `Deep`) with tiered `flash`/`inherit` model assignment, text-first/visuals-last rule, Round-0 pre-check, and ultra-concise subagent output protocol.
- Progressive-disclosure `references/` directory, anonymized walkthrough in `examples/`, bilingual READMEs, and MIT License.
