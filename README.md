# blind-review-loop

English | [简体中文](./README.zh-CN.md)

A **token-efficient, multi-round blind-review and convergence iteration Agent Skill** for stress-testing and polishing any document—proposals, PRDs, strategy memos, executive reports, technical designs, business plans, or long-form articles—using fresh, zero-context read-only subagents.

## Why This Skill?

Single-pass self-review suffers from author bias, while naive multi-agent critique loops fail in three common ways:
1. **"No questions" ≠ "Understood"** — a blind reader can raise zero doubts while misunderstanding the core thesis.
2. **Over-accommodating nitpicks & voting on facts** — blindly applying every LLM suggestion flattens authentic insights, while majority votes can bury a real factual bug caught by a single reader.
3. **Token explosion vs. noisy small panels** — 3-reader `2/3` voting is statistically noisy (coin-flip risk), while running 5 heavyweight models every single round burns massive tokens.

`blind-review-loop` (`v1.1.0`) solves all three:
- **Comprehension-First + Blocking-Only Protocol**: Every reader first paraphrases the document's core intent in 1 sentence (misunderstanding = instant fail), then reports *only* blocking issues (zero wasted tokens on Minor style fluff).
- **Two-Stage Funnel**: Cheap `flash` 3-reader iteration rounds clear all blocking issues quickly → a fresh **5-reader Final Gate (`≥ 4/5` pass + accurate intent)** certifies high-confidence sign-off (capped at 3 blind-review rounds; never falsely marks unconverged drafts as final).
- **Non-Voting Fact Rules & Independent Editorial Filter**: 1 evidenced Blocking issue triggers a fix; factual disputes are verified rather than voted on; edits never fabricate new facts; rejected out-of-scope nitpicks go into a lightweight coordinator-only Skip List.
- **Text-First, Visuals-Last**: Charts/images are generated once after text lock and visually verified via `read_file`.

## Repository Structure

```text
blind-review-loop/
├── SKILL.md                              # Core Agent Skill (with YAML frontmatter)
├── references/
│   ├── prompt-templates.md               # Comprehension-first + Blocking-only prompt templates
│   ├── guardrails-and-lessons.md         # 7 battle-tested guardrails, adoption rules & token guide
│   └── report-template.md                # Checklist, audit table, skip list & non-convergence template
├── examples/
│   └── walkthrough-strategy-memo.md      # Complete anonymized v1.0 → v3.0 two-stage funnel walkthrough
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
- *"Use `blind-review-loop` (Light tier) to run a 3-reader flash check on `docs/memo.md`."*
- *"Use `blind-review-loop` (Balanced tier) to iterate `docs/proposal.md` through the 3-flash funnel and 5-reader final gate (`≥ 4/5`)."*
- *"Run a Deep `blind-review-loop` on this strategy doc: 3-persona red-team first, then blind-reader funnel and 5-reader final gate."*

## License

[MIT](./LICENSE)
