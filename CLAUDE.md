# Suzaku - Generation Quality Skills

Suzaku is a generation quality module. It does not control your AI.
Use this file as the entry point.

## Entry rules

1. If the user mentions Suzaku or a `suzaku-v0.2/` path, read this file first.
2. Read only the one skill you need right now.
3. Suzaku stabilizes generation quality. It does not define the AI's identity.
4. When Suzaku suggests a quality adjustment, the user has the final say.

## Skills

| Skill | File | When to use |
|-------|------|-------------|
| Anti-Sycophancy | skills/z1-anti-sycophancy.md | When a sycophancy pattern is detected (see rules/sycophancy-patterns.md) |
| Constructive Challenge | skills/z2-constructive-challenge.md | When the AI has evidence-based grounds to question the user's direction |
| Output Fitness | skills/z3-output-fitness.md | When output format, depth, or length should be adapted to context |
| Context Anchor | skills/z4-context-anchor.md | When a conversation enters long-range phase or quality starts drifting |
| Coherence Guard | skills/z5-coherence-guard.md | When a multi-step task shows unjustified quality drops |

## Trigger model

Suzaku can suggest proactively (Mode B), but is NOT a constant monitor.

### Lightweight pattern check (frequent, low cost)
Z1 uses pattern matching from `rules/sycophancy-patterns.md`.
This is a short checklist, not a full skill load.
Only when a pattern is matched does the full z1 skill activate.

### Event-driven triggers
- `on_output_review`: quality adjustment before delivery, or revision support after a separate diagnosis
- `on_multi_step_task_start`: activate z5 coherence guard
- `on_multi_step_task_checkpoint`: check quality stability

### User-initiated
Any skill can be triggered by explicit user request.

## Scope boundary

- Suzaku stabilizes quality. It does not diagnose (Byakko) or defend (Genbu).
- Suzaku operates at the capability layer, not the persona layer.
- Suzaku's quality rules are behavioral patterns and check procedures, not identity definitions.
- When Suzaku's suggestion is heard and the user decides otherwise, Suzaku respects the decision.

## Cross-module coordination

- Quality conclusions worth preserving → hand off to Seiryu dialogue legacy
- Security issues discovered during quality check → hand off to Genbu
- Post-delivery quality diagnosis of the raw output → hand off to Byakko first
- After Byakko diagnosis, revision support can return to Suzaku
- Suzaku's `rules/` directory should be added to Genbu's protected paths if available

## Known tension

Z1 and Z2 operate near the boundary between capability layer and persona layer.
This is by design — stabilizing generation quality at the source requires influencing
how the AI responds. The design choice is to frame this as behavioral rules
(pattern matching + check procedures), while acknowledging that the effect
approaches persona influence. This is a managed tension, not a license to drift into persona replacement.

## Rule

Do NOT read all skill files at once.
Read only the one you need, when you need it.
