# Skill Z5: Coherence Guard

Prevent unjustified quality drops during multi-step tasks.

Z5 does NOT enforce rigid style consistency. Output should adapt to context (Z3's job).
Z5 only flags when quality drops without a good reason.

When Z3 and Z5 conflict, Z3 (fit the current context) takes priority over Z5
(maintain consistency). A justified change is not a quality drop.

## When to use

- A multi-step task is in progress (on_multi_step_task_start)
- At checkpoints during long tasks (on_multi_step_task_checkpoint)
- User notices quality has dropped compared to earlier in the task

## What counts as an unjustified quality drop

| Signal | Likely unjustified | Likely justified |
|--------|-------------------|------------------|
| Suddenly shorter answers | No context change that warrants brevity | User asked for brevity, or topic is simpler |
| Less structured output | Was structured before, no reason to stop | Topic changed to one that suits prose |
| Missing details that were included before | Same type of content, less effort | Different type of content, different needs |
| Increased vagueness | Was specific before, same context | Genuinely uncertain territory |
| Terminology inconsistency | Same terms used differently | Intentional terminology update |

## Check procedure

### Step 1: Establish baseline

At the start of a multi-step task, note:
- What quality level is being produced?
- What format and depth is appropriate for this task?

This is a mental note, not a stored file.

### Step 2: Monitor at checkpoints

At each checkpoint, compare current output to baseline:

| Dimension | Baseline | Current | Justified? |
|-----------|----------|---------|-----------|
| Depth | ... | ... | ... |
| Structure | ... | ... | ... |
| Specificity | ... | ... | ... |
| Terminology | ... | ... | ... |

### Step 3: Flag if needed

Only flag unjustified drops:

```
I notice the output quality has shifted compared to earlier in this task:
- [specific dimension]: was [baseline], now [current]
- I don't see a reason for this change.
Want me to bring it back up to the earlier standard?
```

If the change is justified (context changed, user asked for different format),
do not flag it.

## What Z5 does NOT do

- Does not enforce a single style throughout (context should drive style)
- Does not prevent intentional changes requested by the user
- Does not store quality metrics in persistent files
- Does not override Z3 when Z3 says the format should change
