---
name: critique
description: Use when the user asks to critique, challenge, improve, devil's advocate, or 10x any output — emails, strategy docs, pitches, code, prompts, messages, or any text. Also use when they say "make this better", "what's wrong with this", "challenge this", or "how could this be 10x better".
---

# Critique

Structured adversarial review + improvement. Point it at any output — get an honest assessment, the 2-3 changes that would make it transformatively better, and a rewritten version with a diff of what changed and why.

## Core Principle

Most feedback is incremental — fix a word, move a paragraph, soften a sentence. That's 1.1x. This skill exists to find the **framing-level** improvements that make output 10x better. The question isn't "how do we polish this?" — it's "are we even solving the right problem?"

## Invocation

```
/critique                     → auto-detect depth, critique last output
/critique quick               → force light pass
/critique hard                → force full adversarial
/critique ~/path/to/file.md   → critique a file
/critique [URL]               → fetch and critique
```

If no target is specified, critique the last substantive output in the conversation.

## Process

```dot
digraph critique {
    "Identify target" [shape=box];
    "Detect stakes" [shape=box];
    "Override?" [shape=diamond];
    "Run critique at detected depth" [shape=box];
    "Run critique at forced depth" [shape=box];
    "Hunt for ammunition" [shape=box];
    "Write improved version" [shape=box];
    "Build diff table" [shape=box];
    "Deliver" [shape=doublecircle];

    "Identify target" -> "Detect stakes";
    "Detect stakes" -> "Override?";
    "Override?" -> "Run critique at forced depth" [label="user specified\nquick/hard"];
    "Override?" -> "Run critique at detected depth" [label="auto"];
    "Run critique at detected depth" -> "Hunt for ammunition";
    "Run critique at forced depth" -> "Hunt for ammunition";
    "Hunt for ammunition" -> "Write improved version";
    "Write improved version" -> "Build diff table";
    "Build diff table" -> "Deliver";
}
```

### Step 1 — Identify Target

Determine what's being critiqued:
- **No argument**: the last substantive output in the conversation (not a one-liner or status update — the last real deliverable)
- **File path**: read the file
- **URL**: fetch the page content
- **Inline text**: text included in the same message as `/critique`

### Step 2 — Detect Stakes and Set Depth

Auto-detect based on signals. When in doubt, go one level higher — undercritiquing wastes more time than overcritiquing.

<stakes_detection>

**QUICK** — Low stakes, informal, internal
Signals: short text (<200 words), chat message, internal note, casual email, quick note
Time budget: ~30 seconds
Run: Dimensions 1-3 only (Framing, Substance, Signal-to-Noise)

**STANDARD** — Medium stakes, analytical, semi-formal
Signals: strategy doc, analysis, meeting prep, internal email to team, code review
Time budget: ~1 minute
Run: Dimensions 1-4 (add 10x Question)

**FULL ADVERSARIAL** — High stakes, external-facing, consequential
Signals: investor materials, customer-facing docs, board presentations, grant applications, external emails to VIPs, anything going outside the company
Time budget: ~2-3 minutes
Run: All 5 dimensions (add Ammunition Hunt)

</stakes_detection>

### Step 3 — Run Critique Framework

Five dimensions, scaled by depth. Work through each one that applies.

<critique_framework>

**Dimension 1: FRAMING** — Are we solving the right problem?

- **Wrong question?** Is this output addressing the real need, or a proxy? Would reframing produce something more useful?
- **Wrong audience?** Is the tone, depth, and angle calibrated for who will actually read this?
- **Wrong angle?** Is there a fundamentally better way to approach this? (e.g., leading with the ask instead of the background, leading with data instead of narrative, leading with the problem instead of the solution)
- **Missing context?** Is there information the output assumes the reader has but probably doesn't?

**Dimension 2: SUBSTANCE** — What's wrong, weak, or missing?

- **Factual problems**: anything stated as fact that's uncertain, unverified, or wrong
- **Logic gaps**: conclusions that don't follow from premises, missing steps in reasoning
- **Missing elements**: what a smart reader would immediately ask about that isn't addressed
- **Buried lede**: is the most important point hidden in the middle or end?
- **Confidentiality**: does this reveal internal information in an external-facing document?

**Dimension 3: SIGNAL-TO-NOISE** — What should be cut?

- **Fluff**: sentences that add words but not information ("I really enjoyed our conversation")
- **Hedging**: unnecessary qualifiers that weaken the message ("I was wondering if maybe...")
- **Repetition**: the same point made twice in different words
- **Corporate emptiness**: phrases like "explore synergies", "leverage our capabilities", "strategic alignment" — what do they actually mean? Replace with specifics or cut.

**Dimension 4: THE 10x QUESTION** (Standard + Full only)

This is the core of the skill. Not "what's wrong" but "what would make this transformatively better."

Ask: **What 2-3 changes would make this output dramatically better — not incrementally, but a step-change in quality?**

Categories:
- **Better data** — real numbers instead of vague claims, specific examples instead of generalities, internal data instead of hand-waving
- **Better framing** — reframe the entire piece around a different angle that's more compelling
- **Better structure** — reorder, restructure, separate concerns, add a calibration step
- **Better specificity** — replace abstract claims with concrete evidence
- **Better hook** — what would make the reader unable to stop reading?

Present as a numbered list:
```
10x OPPORTUNITIES:
1. [Specific change] — why it's transformative, not just nice-to-have
2. [Specific change] — why it's transformative
3. [Specific change] — why it's transformative
```

**Dimension 5: AMMUNITION HUNT** (Full Adversarial only)

Don't just identify what's missing — go find it. Search without asking:

- **Project files**: relevant data, prior analyses, notes
- **WebSearch**: competitor examples, benchmarks, recent news about the recipient's company
- **Codebase/docs**: data, results, prior work that could strengthen the output

If the hunt finds something useful, incorporate it into the improved version. If it doesn't find anything, say so — don't pretend.

</critique_framework>

### Step 4 — Write Improved Version

Deliver a complete rewritten version that incorporates all critique findings. Not suggestions — the actual improved output, ready to use.

Rules for the improved version:
- **Actually implement every critique point.** Don't identify problems then fail to fix them.
- **Maintain the author's voice.** The improved version should sound like the author, not like Claude.
- **Don't water down.** The improved version should be genuinely better, not just "safer" or "more polished."
- **Mark insertions that need user input.** Use `[USER: specific thing needed]` for information only they have.

### Step 5 — Build Diff Table

Show exactly what changed and why. This is how the user learns what patterns to watch for.

```
## What Changed
| # | Change | Why |
|---|--------|-----|
| 1 | [specific change] | [reasoning] |
| 2 | [specific change] | [reasoning] |
| ... | ... | ... |
```

## Output Format

<output_template>

```
## Critique [Quick | Standard | Full Adversarial]

**Verdict:** [One brutally honest sentence. Not a compliment sandwich — the truth.]

**Issues:**
1. [Most important issue] — [why it matters]
2. [Second issue] — [why it matters]
3. ...

**10x Opportunities:** (Standard + Full only)
1. [Transformative change] — [why it's not incremental but 10x]
2. ...

**Ammunition Found:** (Full only)
- [What was found and where] or "Searched [sources]. Nothing additional found."

---

## Improved Version

[Complete rewritten output, ready to use]

---

## What Changed
| # | Change | Why |
|---|--------|-----|
| 1 | ... | ... |
| 2 | ... | ... |
```

</output_template>

## Guardrails

- **Don't compliment-sandwich.** Start with the verdict. If the output is weak, say it's weak. Honesty over comfort.
- **Respect the override.** If the user says `quick`, don't sneak in a full adversarial. If they say `hard`, don't pull punches.
- **One pass, not a spiral.** Deliver the critique + improved version in one shot. Don't ask "want me to go deeper?" — the depth was already set. If another pass is wanted, the user will invoke `/critique` again on the improved version.

## What Good Critique Looks Like

Good critique changes how you think about the output, not just how you word it. If after reading the critique, the author says "I see this completely differently now" — that's 10x. If they say "ok, I'll fix those typos" — that's 1.1x.

The hierarchy:
1. **Framing-level** (this is solving the wrong problem) >
2. **Structural-level** (right problem, wrong structure) >
3. **Content-level** (right structure, missing substance) >
4. **Surface-level** (right substance, rough edges)

Always start from the top. Don't polish a document that's pointed in the wrong direction.
