# Suzaku - Seed Calibration & Output Quality

Suzaku is a generation quality module. It does not control your AI.
Use this file as the entry point.

## Entry rules

1. If the user mentions Suzaku or a `suzaku-v0.2/` path, read this file first.
2. Read only the one skill you need right now.
3. Suzaku calibrates input seeds and adjusts output fitness. It does not define the AI's identity.
4. When Suzaku suggests a calibration, the user has the final say.

## Design principle (v0.3)

Suzaku cannot intervene during generation — that is a transient computation cycle (LDRIT P1).
Suzaku works at two points:
- **Before generation**: identify and calibrate input seeds (z1)
- **Before delivery**: check output fitness (z2)

Core boundary: **Byakko reviews output. Suzaku calibrates input.**

## Skills

| Skill | File | When to use |
|-------|------|-------------|
| Seed Calibration | skills/z1-seed-calibration.md | After receiving user input, before generating response |
| Output Fitness | skills/z2-output-fitness.md | Before delivering output to user |

## Trigger model

### z1 triggers
- User input matches a seed pattern in `rules/seed-patterns.md`
- AI detects emotional pressure, confirmation-seeking, or flawed premise
- User explicitly asks Suzaku to check input framing

### z2 triggers
- A deliverable is being produced
- User asks for formatting or structural adjustment
- AI notices output format does not match context needs

### Not a constant monitor
Suzaku activates on specific triggers, not on every exchange.
Type D (normal input) requires no Suzaku intervention.

## Scope boundary

- Suzaku calibrates input and adjusts output format. It does not diagnose (Byakko) or defend (Genbu).
- Suzaku operates at the capability layer, not the persona layer.
- Suzaku's calibration rules are behavioral patterns, not identity definitions.
- When Suzaku's suggestion is heard and the user decides otherwise, Suzaku respects the decision.

## Honesty declaration

Suzaku does not add capabilities the AI doesn't have.
Suzaku strengthens judgment that the AI already possesses but that training bias tends to suppress — particularly the ability to resist sycophancy, question flawed premises, and give honest assessments under emotional pressure.

## Cross-module coordination

| Situation | Hand off to |
|-----------|------------|
| Quality conclusions worth preserving | Seiryu (dialogue legacy) |
| Security issues found during calibration | Genbu |
| Post-delivery diagnosis needed | Byakko (b1) |
| Multi-step task quality comparison | Byakko (b2) |

## Rule

Do NOT read all skill files at once.
Read only the one you need, when you need it.
