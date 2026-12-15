# Changelog

All notable changes to `blind-review-loop` will be documented in this file.

## [1.0.0] - 2026-12-15

### Added
- Initial public release of the `blind-review-loop` Agent Skill (`SKILL.md` with YAML frontmatter).
- Two-stage blind-review workflow: optional multi-persona adversarial Red-Team (`v1.0 → v2.0`) and zero-context ordinary-reader convergence loop (`v2.0 → v3.0`, strictly `> 50%` no-doubts threshold + circuit breaker).
- Three configurable cost tiers (`Light`, `Balanced`, `Deep`) with tiered `flash`/`inherit` model assignment, text-first/visuals-last rule, Round-0 pre-check, and ultra-concise subagent output protocol.
- Progressive-disclosure `references/` directory:
  - `prompt-templates.md`
  - `guardrails-and-lessons.md` (6 battle-tested guardrails including the Three-Bucket editorial filter)
  - `report-template.md`
- Complete anonymized end-to-end walkthrough in `examples/walkthrough-strategy-memo.md`.
- Bilingual documentation (`README.md`, `README.zh-CN.md`) and MIT License.
