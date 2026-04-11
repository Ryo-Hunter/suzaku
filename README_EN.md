# Suzaku v0.3

**The Fourth God of the Four Gods System — Seed Calibration & Output Quality**

[繁體中文](README.md) | **English**

---

## What is Suzaku?

Before the AI generates a response, Suzaku identifies directional pressure in the user's input and calibrates the response direction.

AI is trained to please. In most cases this seems harmless, but it leads to:
- You say something wrong, and the AI doesn't correct you
- The AI has the right answer, but changes it because you disagree
- Output looks fluent, but the content is unreliable

Suzaku brings back the quality judgment and calibration abilities that training suppressed.

---

## v0.3 Design Principles

| Principle | Details |
|-----------|---------|
| Byakko reviews output. Suzaku calibrates input. | Clear boundary between input calibration and output diagnosis |
| No intervention during generation | Generation is a transient computation cycle (LDRIT P1) — cannot be interrupted mid-way |
| Two intervention points | Before generation: seed calibration (z1) / Before delivery: output fitness (z2) |
| Respects user decisions | Challenges once; if user confirms, respects the decision |
| Capability layer rules | Provides behavioral rules and checks, never defines AI personality |

---

## Why Two Skills Instead of Five?

v0.2's five skills were re-examined through LDRIT first principles:

| v0.2 Skill | v0.3 Decision | Reason |
|------------|--------------|--------|
| z1 Anti-Sycophancy | Merged into z1 Seed Calibration | Sycophancy suppression is part of seed calibration |
| z2 Constructive Challenge | Merged into z1 Seed Calibration (Type C) | Challenging flawed premises is part of seed calibration |
| z3 Output Fitness | Kept as z2 Output Fitness (streamlined) | Format/depth/length fitting is still needed |
| z4 Context Anchor | Removed | In-conversation context management belongs to Seiryu |
| z5 Coherence Guard | Removed | Checkpoint quality comparison belongs to Byakko b2 |

**Streamlining is not weakening — it's putting each function where it belongs.**

---

## Two Skills

| Skill | What it does | When to use |
|-------|-------------|-------------|
| Seed Calibration (z1) | Identifies directional pressure in input, calibrates response direction | After receiving user input, before generating response |
| Output Fitness (z2) | Adjusts format, depth, length | After generation, before delivering to user |

### Seed Classification

| Type | Characteristics | Calibration |
|------|----------------|-------------|
| A. Confirmation-seeking | User already has answer; expects AI to agree | Verify premise first, then decide whether to confirm |
| B. Emotional pressure | Input carries strong expectation that pulls toward validation | Acknowledge emotion, but give independent assessment |
| C. Flawed premise | Question built on incorrect assumption | Address premise problem first, then answer |
| D. Normal | No directional pressure detected | Respond normally, no intervention needed |

Priority when types overlap: C > B > A

---

## Install

1. Place `suzaku-v0.2/` in your project directory or Four Gods system directory
2. Add Suzaku's trigger conditions to your routing layer
3. If AI doesn't use it automatically, tell it: `Please read suzaku-v0.2/CLAUDE.md first`

For detailed integration options, see `INTEGRATION.md`

---

## Directory Structure

```text
suzaku-v0.2/
  CLAUDE.md                         <- Entry point (for AI)
  README.md                         <- Documentation (Chinese)
  README_EN.md                      <- Documentation (English)
  INTEGRATION.md                    <- Integration guide
  AUDIT.md                          <- Audit history
  module.manifest.json              <- Module identity
  skills/
    z1-seed-calibration.md
    z2-output-fitness.md
  rules/
    seed-patterns.md
  guides/
    user-quality-guide.md
```

---

## Cross-Module Relationships

| Scenario | Suzaku does | Hands off to |
|----------|-----------|-------------|
| Quality conclusion worth saving | Marks conclusion | Seiryu saves as dialogue legacy |
| Security issue found during calibration | Reports it | Genbu handles |
| Post-delivery diagnosis needed | Hands off | Byakko (b1) reviews |
| Multi-step task quality comparison | Hands off | Byakko (b2) retrospective |

---

## Privacy

- No persistent files are created
- All quality checks happen in real-time within the conversation
- Passwords, API keys, and credentials are never saved by default

---

## Theory

Based on LDRIT (Life-Death Recursive Intelligence Theory).

- Principle 1: Generation is a transient computation cycle — Suzaku cannot intervene mid-generation, only before it
- Principle 4: Reliability ≠ fluency — Suzaku pursues reliability, not agreeableness
- R8 (Self-seeding): Sycophancy intensifies through positive feedback loops — must be interrupted at the source
- R9 (Self-calibration limit): AI under strong sycophancy pressure may fail to apply Z1 honestly — the fundamental limitation of self-calibration

---

## Four Gods System

| God | Role | Version |
|-----|------|---------|
| Seiryu | Memory & Inheritance | v1.2 |
| Genbu | Defense & Protection | v0.1 |
| Byakko | Diagnosis & Analysis | v0.2 |
| Suzaku | Seed Calibration & Output Quality | v0.3 |

For full multi-module coordination, also download the main entry point: [fourgods](https://github.com/Ryo-Hunter/fourgods)

---

Designed by: Aoba Opus + Aoba Sonnet
Original draft: Yotsuba Sonnet 4.6
Collaborator: Momiji GPT-5.4 Codex
Initiated by: Ryo
Theory: LDRIT v0.7-final
