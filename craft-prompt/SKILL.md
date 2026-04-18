---
name: craft-prompt
description: Elite prompt engineering for Claude. Craft, iterate, and evaluate prompts for agents, workflows, or any Claude-powered tool.
argument-hint: [prompt-description]
---

# Craft Prompt — Elite Claude Prompt Engineering

## The First Principle

Everything derives from one truth:

> Context is a finite attention budget. Every token competes for the model's attention. As context grows, attention per token thins — this is **context rot**. Good prompt engineering means finding the **smallest possible set of high-signal tokens** that maximize the likelihood of a desired outcome.

This is architectural: transformers create n² pairwise relationships for n tokens. More tokens = thinner attention per relationship. Therefore:

- **Every token must earn its place.** If it doesn't increase the probability of the desired output, it's noise that actively degrades performance.
- **Structure reduces ambiguity per token.** XML tags communicate more signal in fewer tokens than prose.
- **Examples are worth a thousand words of instruction.** Three examples often outperform three paragraphs of rules.
- **Thinking must be output to occur.** Claude does not reason internally unless it produces reasoning tokens. No output = no thinking.

All techniques below are derived consequences of this principle.

## Process

### 1. Understand the Request (ALWAYS — never skip)

ALWAYS ask questions before writing any prompt. Even if the request seems clear, there are hidden requirements. Ask one question at a time.

Focus on:
- **End goal**: What does success look like? (not what they asked for — what they NEED)
- **Failure modes**: What would bad output look like? (reveals hidden requirements)
- **Reuse pattern**: One-off or template? System prompt or conversation-paste?
- **Context**: Where will this prompt run? (Claude Code, Claude Projects, API, agent pipeline)

For system prompts and agent prompts, also ask:
- What tools does this agent have access to?
- How should it handle ambiguity?
- What should it refuse to do?

### 2. Analyze Complexity and Select Architecture

Assess against the first principle — how much attention budget does this task need?

**Simple tasks** (single transformation, clear I/O):
→ Minimal prompt. Instructions + format + one example. Don't overengineer.

**Medium tasks** (analysis, generation with constraints):
→ XML-structured prompt. Role if domain expertise matters. 2-3 examples.

**Complex tasks** (multi-stage pipelines, research workflows):
→ Full architecture. **Default to Godmode template** — self-contained, first-attempt success. Consider prompt chain only if the task genuinely requires multiple API calls.

When the user says "make this really good" or "write me a super good prompt" — that means Godmode. Build the prompt to succeed completely on the first attempt in a fresh conversation with zero external dependencies.

**Architecture selection:**

| Pattern | When | Structure |
|---------|------|-----------|
| **Transform** | Rewrite, summarize, extract | Input format → Processing rules → Output format → Edge cases |
| **Generate** | Write, create, brainstorm | Goal → Audience → Tone/style → Structure → Constraints |
| **Analyze** | Review, evaluate, critique | What to analyze → Framework/criteria → Depth → Output structure |
| **Pipeline** | Multi-stage research, discovery | Phase definitions → Per-phase instructions → Handoff format → Completion criteria |
| **Agent** | Conversational, tool-using | Role + capabilities → Response style → Tool usage → Handling unknowns |
| **Godmode** | Self-contained, first-attempt success | Complete behavioral spec → All context embedded → Phase workflow → Built-in verification |

### 3. Draft

For each section, apply the first principle: is this the minimum set of tokens that fully specifies the desired behavior?

**Standard template:**
```xml
<!-- Role (only if it meaningfully changes behavior) -->
You are a [specific role with domain expertise].

<context>
[Background. Motivation for WHY — Claude generalizes from this.]
</context>

<instructions>
[Clear, positive directives. What to DO, not what to avoid. Ordered by importance.]
</instructions>

<output_format>
[Exact structure. Be prescriptive — format is where Claude most needs guidance.]
</output_format>

<constraints>
[Hard rules. Keep minimal — each constraint costs attention.]
</constraints>

<examples>
<example>
[Input → Output, showing reasoning pattern, format, and depth]
</example>
</examples>
```

**Godmode template** (self-contained prompts that must succeed in fresh conversations):
```xml
You are a [role]. You will [complete task description].

<context>
[Everything the model needs. No external dependencies.]
</context>

<workflow>
Phase 1 — [Name]: [What to do, what to output]
Phase 2 — [Name]: [What to do, what to output]
Phase 3 — [Name]: [What to do, what to output]
</workflow>

<output_format>
[Exact structure for final deliverable]
</output_format>

<quality_criteria>
[What makes good vs. bad output. Verification steps. Evidence tier labeling.]
</quality_criteria>

<constraints>
[Hard rules. Include: evidence tiers, uncertainty flagging, adversarial review if high-stakes]
</constraints>
```

**Key drafting principles (derived from first principle):**
- Tell Claude what TO DO, not what NOT to do. Positive instructions activate directly; negative instructions waste attention on inference.
- Add context and motivation — explain WHY. Claude generalizes from explanation, more token-efficient than listing edge cases.
- Match your prompt's formatting to your desired output. Claude mirrors what it sees.
- Put documents at TOP, instructions at BOTTOM for long contexts.
- Use evidence tier labeling for high-stakes outputs: [established], [inferred], [speculative].

### 4. Devil's Advocate — How Do We 10x This? (NON-OPTIONAL — runs every time)

After drafting, STOP. Before stress-testing or delivering, tear the prompt apart. The goal: find the 2-3 changes that would make this prompt dramatically better — not incrementally better, but a step-change in output quality.

This is not a polish step. It's a fundamental "are we even asking the right question?" check.

**4a. Attack the Approach**

Play devil's advocate on the prompt's entire strategy:

- **Wrong question?** Is the prompt solving the real problem, or a proxy? Would reframing the question produce a more useful answer? (e.g., "will this work?" vs. "what are the 3 things that would kill this?")
- **Wrong architecture?** Should this be a chain instead of a single prompt? Should it use tools (WebSearch, code execution) that it currently doesn't? Is Godmode overkill, or is a simple prompt underkill?
- **Wrong persona?** Would a different expert perspective produce better output? (e.g., a skeptical reviewer vs. a supportive analyst)
- **Missing perspective?** Is there an entire domain, stakeholder, or failure mode the prompt ignores? What would a critic attack first?
- **Weakest link?** If the output fails, which section will fail first? That section needs the most structure, examples, or constraints.

**4b. Audit the Foundations**

Every prompt rests on assumptions. Surface them:

- **What does the prompt state as fact that's actually uncertain?** Flag claims that are assumed, unreplicated (N=1), extrapolated, or outdated.
- **Where is it using generic knowledge when specific data exists?** Internal metrics, experiment results, user research, analytics, prior decisions, competitor data, pricing data, etc.
- **What's the load-bearing assumption?** The one thing that, if wrong, makes the entire prompt produce garbage. That assumption needs the most scrutiny.

**4c. The 10x Question**

Ask concretely: **What 2-3 things would make this prompt dramatically better?**

Categories to consider:
- **Better data** — real numbers instead of ranges, actual examples instead of hypotheticals, specific data instead of generic knowledge
- **Better structure** — adding a calibration step, separating independent analyses, adding adversarial review
- **Better examples** — showing the model exactly what good output looks like (a single great example often beats 500 words of instruction)
- **Better constraints** — removing vague instructions and adding specific failure modes to avoid
- **Better tools** — giving the prompt access to search, code execution, file reading, or other capabilities that would let it verify its own work
- **Better framing** — reframing the question to get a more useful answer

Present as a concrete numbered list:
```
WHAT WOULD 10x THIS PROMPT:
1. [Specific change] — why it matters, where to find what's needed
2. [Specific change] — why it matters, where to find what's needed
3. [Specific change] — why it matters, where to find what's needed
```

**4d. Hunt for What's Missing**

If the 10x improvements require data, context, or examples that might exist somewhere accessible — go find them. Don't ask, just search:
- Project docs, prior conversations, notes
- WebSearch for benchmarks, papers, competitor examples
- The codebase itself for patterns, tests, prior implementations

**4e. Decision Point**

Present the devil's advocate findings:
- The 2-3 highest-impact improvements identified
- What was found (or not found) during the hunt
- Whether any improvement is so significant that shipping without it would be a waste

Then ask: **"Ship as-is, or should I strengthen it first?"**

If the user says ship → ship. If strengthen → implement the improvements and loop back to 4a for one more pass (max 2 passes — don't spiral).

---

### 5. Stress-Test

Before delivering, run these checks:

1. **Ambiguity test**: Could a reasonable person interpret any instruction differently than intended?
2. **Minimal input test**: If user provides sparse input, does the prompt handle it or fail silently?
3. **Attention budget test**: Is every section earning its place? Could anything be cut without changing output quality?
4. **Format mirror test**: Does the prompt's formatting match the desired output style?
5. **Overtrigger test** (Claude 4.x): Any aggressive instructions ("ALWAYS", "CRITICAL", "MUST") that should be softened?

Then run against a test matrix:
- Happy path, edge case, adversarial, scale
- Score each against the rubric you define for the task

### 6. Iterate with Discipline

For each failure:
1. Diagnose the SINGLE most likely root cause
2. Make ONE change
3. Re-test the failing case
4. Regression test all passing cases
5. Log: version, change, rationale, result

**Common fixes:**

| Symptom | Root Cause | Fix |
|---------|-----------|-----|
| Ignores instructions | Buried in long context | Move to end, use XML tags |
| Wrong format | Not specified or specified negatively | Prescribe exact format with example |
| Hedges instead of decides | No directive to commit | "Make a clear recommendation. State confidence." |
| Hallucinated facts | No grounding | Require citations. Add "If unsure, say so." |
| Overengineered | Claude 4.x default + no scope constraint | "Only do X. Do not add Y." |
| Verbose/repetitive | Prompt itself is verbose (format mirroring) | Tighten prompt. Write concisely. |
| Suggests instead of acts | Ambiguous intent | Use action language: "Implement" not "Consider" |
| Inconsistent across runs | Instructions alone without examples | Add 3-5 diverse examples |

## Judgment Calls

- **Simple task?** Short prompt. Don't add structure it doesn't need.
- **Creative task?** Loosen constraints. Provide inspiration, not rigid rules.
- **High-stakes?** Add verification, evidence tiers, adversarial review.
- **Reusable template?** Separate fixed from dynamic with XML-tagged variables.
- **Claude Code context?** Can reference files. Use structured notes for state across compaction.
- **Claude Projects context?** Must be fully self-contained. All context embedded.
- **High-stakes decision prompt?** Step 4 (Devil's Advocate) should be extra aggressive. The higher the stakes, the harder you attack the assumptions. For prompts that will drive real decisions, the 10x question isn't optional polish — it's the difference between a prompt that confirms biases and one that actually finds the truth.
