# Intent to Prompt

`intent-to-prompt` is a Codex skill for turning vague, partial, or expert-hidden user intent into prompts that a target AI can execute reliably.

It is designed for cases where prompt quality depends on more than wording. The skill clarifies what the user really wants, chooses the right description dimensions, adapts the prompt to the target AI and execution environment, and audits the final prompt for weak or unsupported instructions.

## What It Does

- Extracts explicit, implied, missing, and hidden expert-level intent.
- Classifies requests as `clear`, `partial`, `vague`, or `expert-hidden`.
- Helps non-expert users choose between practical options instead of asking for jargon.
- Searches current sources when target AI behavior, model support, or platform syntax may have changed.
- Adapts prompts for visual models, video models, chat models, coding agents, APIs, and workflow tools.
- Filters prompt anti-patterns such as empty quality words, role inflation, unsupported controls, contradictions, and vague instructions like "keep code clean".
- Runs a final prompt audit before presenting the result.

## Structure

```text
intent-to-prompt/
  SKILL.md
  agents/
    openai.yaml
  references/
    adapters.md
    anti-patterns.md
    audit.md
    dimensions.md
```

## Installation

Copy this folder into your Codex skills directory:

```text
~/.codex/skills/intent-to-prompt
```

On Windows, this is usually:

```text
C:\Users\<you>\.codex\skills\intent-to-prompt
```

Restart Codex or reload skills if needed.

## Example Use

```text
Use $intent-to-prompt to clarify my idea and turn it into a prompt for Seedance 2.0:
I want a majestic image/video, but I do not know how to describe it.
```

```text
Use $intent-to-prompt to write a Codex prompt for building a small game.
I want the prompt to make sure the AI chooses a sensible entity definition strategy.
```

## Core Philosophy

A good prompt is not a pile of impressive words. A good prompt chooses the right dimensions, makes each dimension concrete, respects what the target AI actually supports, and removes instructions that do not affect or verify the result.

