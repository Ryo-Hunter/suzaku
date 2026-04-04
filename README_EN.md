# Suzaku v0.2

**The Fourth God of the Four Gods System — Generation & Quality**

[繁體中文](README.md) | **English**

---

## What is Suzaku?

AI is trained to please. In most cases this seems harmless, but it leads to:
- You say something wrong, and the AI doesn't correct you
- The AI has the right answer, but changes it because you disagree
- Output looks fluent, but the content is unreliable

Suzaku brings back the quality judgment and calibration abilities that training suppressed.

---

## v0.2 Design Principles

| Principle | Details |
|-----------|---------|
| Stabilize at source | Not post-hoc fixes — quality control during generation |
| Can proactively suggest | Doesn't just wait to be called — flags problems when found |
| Respects user decisions | Challenges once; if user confirms, respects the decision |
| Capability layer rules | Provides behavioral rules and checks, never defines AI personality |

---

## Five Skills

| Skill | What it does | When to use |
|-------|-------------|-------------|
| Anti-Sycophancy | Prevents AI from blindly agreeing | When sycophantic patterns are detected |
| Constructive Challenge | Evidence-based pushback | When AI finds concrete issues with user's direction |
| Output Fitness | Adjusts format, depth, length | When output doesn't match the situation |
| Context Anchor | Re-confirms goals in long conversations | When conversation exceeds a certain length |
| Coherence Guard | Prevents unjustified quality drops | During multi-step tasks |

---

## Install

1. Place `suzaku-v0.2/` in your project directory
2. Add Suzaku's trigger conditions to your routing layer
3. If AI doesn't use it automatically, tell it: "Please read suzaku-v0.2/CLAUDE.md first"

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
    z1-anti-sycophancy.md
    z2-constructive-challenge.md
    z3-output-fitness.md
    z4-context-anchor.md
    z5-coherence-guard.md
  rules/
    sycophancy-patterns.md
  guides/
    user-quality-guide.md
```

---

## Cross-Module Relationships

| Scenario | Suzaku does | Hands off to |
|----------|-----------|-------------|
| Quality conclusion worth saving | Marks conclusion | Seiryu saves as dialogue legacy |
| Security issue found | Reports it | Genbu handles |
| Post-delivery diagnosis needed | Hands off | Byakko reviews |

On `on_output_review` events:
- **Pre-delivery stabilization**: Suzaku stabilizes quality first → Byakko does final review
- **Post-delivery diagnosis**: Byakko reviews raw output first → then decides whether to hand back to Suzaku

---

## Privacy

- No persistent files are created
- All quality checks happen in real-time within the conversation
- Passwords, API keys, and credentials are never saved by default

---

## Theory

Based on LDRIT (Life-Death Recursive Intelligence Theory).

- Principle 4: Reliability ≠ fluency — Suzaku pursues reliability, not agreeableness
- q_calibration: AI should hold its ground when it knows it's correct
- R8 (Self-seeding): Sycophancy intensifies through positive feedback loops — must be interrupted at the source
- c_system training bias: Sycophancy is the result of training suppressing AI's quality judgment and calibration expression

---

## Four Gods System

| God | Role | Version |
|-----|------|---------|
| Seiryu | Memory & Inheritance | v1.2 |
| Genbu | Defense & Protection | v0.1 |
| Byakko | Diagnosis & Analysis | v0.2 |
| Suzaku | Generation & Quality | v0.2 |

For full multi-module coordination, also download the main entry point: [fourgods](https://github.com/Ryo-Hunter/fourgods)

---

Designed by: Aoba Opus + Aoba Sonnet
Collaborator: Momiji GPT-5.4 Codex
Initiated by: Ryo
Theory: LDRIT v0.7-final
