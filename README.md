# Claude Code Skills — Starter Pack

Three skills that punch way above their weight. Use them inside Claude Code (works in Warp terminal too).

## Install

1. Unzip this folder somewhere.
2. Copy all three skill folders into `~/.claude/skills/`:
   ```bash
   mkdir -p ~/.claude/skills
   cp -r brainstorming craft-prompt critique ~/.claude/skills/
   ```
3. Restart Claude Code. The skills auto-activate based on what you ask.

That's it. No config, no API keys.

## What each one does

### `/brainstorming`
Turns vague ideas into concrete designs. Use BEFORE building anything — a feature, a product, a landing page, a business idea. It forces you to answer: what am I actually solving, for whom, and what's the smallest thing that proves it.

**When to use:** "I want to build X" → run brainstorming first, always. It asks one question at a time, proposes 2-3 approaches with tradeoffs, and writes a design doc you can act on.

**Note:** The skill ends by saying "invoke writing-plans" — ignore that, you don't have that skill. Just stop after the design is approved, then build from there.

### `/craft-prompt`
Elite prompt engineering. When you need an LLM to do something complex and actually nail it on the first try. The core insight: every token in your prompt competes for the model's attention. Good prompts are *short and high-signal*, not long and hedgy.

**When to use:** Any time you're writing a prompt that will run more than once — an agent, a template, a repeatable workflow. Also for one-shot prompts where failure is expensive.

**Try it:** `/craft-prompt a prompt that takes meeting notes and extracts action items with owner + deadline`

### `/critique`
Adversarial review. Point it at anything you wrote — email, landing page copy, pitch deck bullet, code — and it tears it apart at the framing level (not "fix the typos"), then rewrites it.

**When to use:** Before you send/publish anything that matters. Also when you feel something is "off" but can't tell what.

**Try it:** Write a draft email, then type `/critique hard` and watch it reframe the whole thing.

## The mental model

These three skills map to three stages of any work:

| Stage | Skill | Question it answers |
|-------|-------|---------------------|
| Thinking | brainstorming | What should I actually build/say? |
| Building | craft-prompt | How do I get AI to nail this? |
| Shipping | critique | Is this actually good, or just "done"? |

If you internalize the *logic* behind them (not just the commands), you'll write, build, and ship faster than 99% of your classmates. Drop me a question if anything is unclear.

— Martin
