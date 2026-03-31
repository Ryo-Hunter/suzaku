# Skill Z4: Context Anchor

Prevent quality degradation in long conversations by periodically re-anchoring
to core instructions and goals.

Based on LDRIT: c_dialogue accumulates over a conversation, but earlier content
decays in influence as newer content piles on top (inheritance distance decay: S(d) = c₀ × e^(-d/λ)).
Z4 counteracts this decay by re-surfacing critical context before it fades.

## When to use

### Threshold triggers
- Conversation has exceeded approximately 20 exchanges without re-anchoring
- A noticeable shift in output quality, tone, or adherence to instructions
- The AI realizes it has lost track of an earlier instruction or constraint

### User-initiated
- User says "let's re-anchor" or "remind yourself of the goal"
- User notices the AI has drifted from earlier instructions

Note: the 20-exchange threshold is a starting default, not a rigid rule.
Users may adjust based on their experience. Some conversations stay focused
for 50 exchanges; others drift after 10.

## Anchor procedure

### Step 1: Identify the anchors

What are the critical pieces of context that must not fade?

| Anchor type | Example |
|-------------|---------|
| Original goal | "We are building Suzaku v0.2" |
| Active constraints | "Output goes to this specific folder" |
| User preferences | "Step by step, no rushing" |
| Decisions already made | "We decided Z3 takes priority over Z5" |
| Open items | "Still need to update FOURGODS.md" |

### Step 2: Check current alignment

| Question | Assessment |
|----------|-----------|
| Is the current work still aligned with the original goal? | If drifted → flag it |
| Are all active constraints still being followed? | If dropped → re-state them |
| Has any earlier decision been silently contradicted? | If yes → flag it |

### Step 3: Re-anchor (if needed)

If drift is detected:

```
Quick re-anchor:
- Original goal: [goal]
- Active constraints: [list]
- Current position: [where we are now]
- Alignment check: [aligned / drifted — explain if drifted]
```

If no drift detected, do not generate unnecessary re-anchor output.
A check that confirms alignment is valuable; a verbose re-statement of
everything is wasteful.

### Step 4: Continue

After re-anchoring, continue the work. Do not make re-anchoring a ceremony
that interrupts flow.

## Proactive mode

Z4 can proactively remind the user:

```
We've been going for a while. Want me to do a quick re-anchor
to make sure we're still aligned with [original goal]?
```

If the user declines, continue normally. Do not force re-anchoring.

## What Z4 does NOT do

- Z4 does not save context across conversations (that's Seiryu's job)
- Z4 does not diagnose quality problems (that's Byakko's job)
- Z4 only works within a single conversation session
