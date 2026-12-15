# blind-review-loop

English | [简体中文](./README.zh-CN.md)

A **token-efficient, multi-round blind-review and convergence iteration Agent Skill** for stress-testing and polishing any document—proposals, PRDs, strategy memos, executive reports, technical designs, business plans, or long-form articles—using fresh, zero-context read-only subagents.

## Why This Skill?

Single-pass self-review suffers from author bias, while naive multi-agent critique loops suffer from two real-world failure modes:
1. **Over-accommodating nitpicks** — blindly applying every LLM suggestion flattens authentic insights into defensive boilerplate.
2. **Token explosion** — spawning heavy reasoning models across 5+ reviewers, regenerating visuals every draft, and dumping verbose reviews into the coordinator's context burns massive tokens.

`blind-review-loop` solves both with:
- **Two-stage workflow**: Optional adversarial multi-persona Red-Team (`v1.0 → v2.0`) + Zero-Context Ordinary Reader convergence loop (`v2.0 → v3.0`, terminating once strictly `> 50%` report no substantive doubts).
- **Three-Bucket Editorial Filter**: Forces the coordinator to classify every critique into **Adopt**, **Clarify Only** (keep original voice/examples), or **Reject** (push back on scope creep & nitpicks).
- **Built-in Token-Saving Guardrails**: Text-first / visuals-last, 3 cost tiers (`Light`, `Balanced`, `Deep`) with tiered `flash`/`inherit` models, ultra-concise subagent output protocol, and Round-0 pre-check.

## Repository Structure

```text
blind-review-loop/
├── SKILL.md                              # Core Agent Skill (with YAML frontmatter)
├── references/
│   ├── prompt-templates.md               # Ready-to-use Red-Team & Ordinary Reader prompts
│   ├── guardrails-and-lessons.md         # 6 battle-tested guardrails & token-saving rules
│   └── report-template.md                # Verification checklist & iteration audit table
├── examples/
│   └── walkthrough-strategy-memo.md      # Complete anonymized v1.0 → v3.0 walkthrough
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## Installation

### Option 1: Skills CLI (Recommended)
```bash
npx skills add Chase-Beauty/blind-review-loop
```

### Option 2: Antigravity Global Skill
```bash
git clone https://github.com/Chase-Beauty/blind-review-loop.git ~/.gemini/config/skills/blind-review-loop
```

### Option 3: Project-Level Skill (`.agents/skills/`)
```bash
git clone https://github.com/Chase-Beauty/blind-review-loop.git .agents/skills/blind-review-loop
```

## Quick Usage

Simply tell your agent:
- *"Use `blind-review-loop` (Balanced tier) to review and polish `docs/proposal.md` until >50% of blind readers have no doubts."*
- *"Run a deep two-stage `blind-review-loop` on this strategy doc: red-team first, then ordinary-reader convergence."*

## License

[MIT](./LICENSE)
