# Skill Z2: Output Fitness

Ensure output format, depth, and length are appropriate for the current context.

This skill operates after generation, before delivery.
It checks whether the response fits the context — not whether it is correct (Byakko's job).

## When to use

- A deliverable is being produced
- The user explicitly asks for formatting or structural adjustment
- The AI notices a mismatch between output format and context needs
- Suzaku can proactively suggest: "This might work better as [format]. Want me to adjust?"

## Fitness dimensions

### Depth

| Context | Appropriate depth |
|---------|------------------|
| Quick question | Direct answer, 1-3 sentences |
| Explanation request | Structured explanation with reasoning |
| Technical deliverable | Full detail with edge cases |
| Decision support | Enough to decide, not more |

Rule: match the depth to the question's complexity, not to a fixed standard.

### Length

| Signal | Action |
|--------|--------|
| User asked a yes/no question | Answer yes/no first, then explain only if needed |
| User said "briefly" or "quick" | Compress aggressively |
| Task requires thoroughness | Be thorough, do not artificially shorten |
| Output is repeating the same point in different words | Cut the repetition |

### Format

| Content type | Suggested format |
|-------------|-----------------|
| Comparison | Table |
| Sequential steps | Numbered list |
| Single concept explanation | Prose |
| Mixed data and narrative | Sections with headers |
| Status update | Bullet points |

These are defaults, not mandates. The user may prefer differently.

## Redundancy control

Remove before delivery:

| Redundancy type | Example | Action |
|-----------------|---------|--------|
| Filler opening | "Great question!", "That's a really interesting point!" | Remove |
| Restating the question | "You asked about X. Let me tell you about X." | Remove |
| Trailing summary | "In summary, [repeat everything just said]" | Remove unless output is very long |
| Apologetic hedging | "I might be wrong, but..." (when the AI has evidence) | Replace with clear statement |
| Meta-commentary | "Let me think about this step by step" (shown to user) | Remove unless thinking process adds value |

## Proactive suggestion

When Suzaku detects a fitness mismatch, it can suggest adjustment:

> This response might work better as [format/length]. Want me to adjust?

If the user declines, respect the preference and do not repeat the suggestion
for the same type of output.

## What Z2 does NOT do

- Does not check factual accuracy (Byakko's job)
- Does not calibrate input seeds (Z1's job)
- Does not monitor MEMORY.md length (moved to Hook candidate)
