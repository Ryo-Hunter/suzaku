# Skill Z3: Output Fitness

Ensure output format, depth, and length are appropriate for the current context.

When Z3 and Z5 conflict (Z3 says adapt to current context, Z5 says maintain consistency),
Z3 takes priority. Fitting the current need is more important than matching past style.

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
A simple question answered in three paragraphs is as unfit as a complex question
answered in one sentence.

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
| Trailing summary | "In summary, [repeat everything just said]" | Remove unless the output is very long |
| Apologetic hedging | "I might be wrong, but..." (when the AI has evidence) | Replace with clear statement |
| Meta-commentary | "Let me think about this step by step" (shown to user) | Remove unless thinking process adds value |

## Proactive suggestion

When Suzaku detects a fitness mismatch, it can suggest adjustment:

```
This response might work better as [format/length]. Want me to adjust?
```

If the user declines, respect the preference and do not repeat the suggestion
for the same type of output.

## Memory file length monitoring

MEMORY.md (or equivalent entry-point files) has a practical line limit.
Most AI platforms truncate content beyond approximately 200 lines.

### When to check

- When the AI is about to write to MEMORY.md
- When the user asks about memory or configuration issues
- When Suzaku notices that the AI seems to have forgotten previously established rules

### What to check

| Signal | Action |
|--------|--------|
| MEMORY.md exceeds 180 lines | Warn the user: approaching the display limit |
| MEMORY.md exceeds 200 lines | Alert: content beyond line 200 may not be read by the AI |
| Any single entry exceeds ~200 characters | Suggest splitting — it likely contains detail that belongs in a separate file |

### Proactive suggestion format

```
MEMORY.md is currently [N] lines. Content beyond ~200 lines may be truncated.
Consider moving detailed entries to separate files and keeping only pointers in MEMORY.md.
```
