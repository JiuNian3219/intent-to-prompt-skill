---
name: intent-to-prompt
description: Clarify a user's vague, partial, or expert-hidden intent and translate it into prompts that a target AI or AI coding tool can execute reliably. Use when the user wants prompt help, prompt translation, prompt optimization, AI image/video/code/writing prompts, target-model adaptation, Claude Code/Codex/Cursor prompts, or help turning fuzzy ideas into concrete AI instructions.
---

# Intent To Prompt

## Overview

Turn the user's real intent into the most effective expression for the target AI and execution environment. Prefer concrete, model-supported, verifiable instructions over decorative prompt language.

## Core Principles

- Preserve the user's actual goal. Improve expression without replacing the idea.
- Treat abstract words as clues, not final prompt content. Translate them into concrete carriers.
- Prefer live evidence for fast-changing AI behavior. Search current sources when model/version support, prompting style, parameters, or tool behavior could have changed.
- Use target-AI and execution-environment adapters, but keep their weight bounded. They shape delivery; they do not redefine the user's outcome.
- Ask only high-impact questions. Do not ask for every possible dimension.
- Before final output, audit and revise the prompt.

## Workflow

1. Identify the intended outcome.
   - Determine task type, target artifact, target AI if named, execution environment if named, and user constraints.
   - Separate explicit intent, implied intent, missing high-impact information, and hidden expert decisions.

2. Decide whether live research is required.
   - Search the web when the request depends on current AI model behavior, version-specific features, supported controls, API/platform syntax, or recent best practices.
   - Prefer official docs, product pages, model cards, developer docs, and recent primary-source examples.
   - If evidence is weak or conflicting, state uncertainty and use conservative prompt wording.

3. Classify clarity.
   - `clear`: the user has a concrete idea and enough key dimensions. Do not over-question; organize, adapt, and audit.
   - `partial`: the user has a direction but lacks high-impact details. Ask 1-3 targeted questions or offer defaults.
   - `vague`: the user has a feeling, goal, or broad wish. Offer understandable directions before drafting the final prompt.
   - `expert-hidden`: the user sounds clear, but the task contains technical or domain decisions they may not know matter. Explain the decision in plain language and offer practical choices.

4. Mine and complete intent.
   - Extract what the user already knows but has not said cleanly.
   - Surface decisions the user has not considered but that materially affect output.
   - Translate professional concepts into plain choices.
   - Use `references/dimensions.md` when choosing what matters for visual, video, coding, writing, product, or game prompts.

5. Ask or assume.
   - Ask at most 1-3 questions when answers materially change the result.
   - Use multiple-choice options for non-expert users.
   - If the user wants speed or does not answer, proceed with explicit reasonable assumptions.
   - Avoid asking for technical terms when an example, contrast, or plain-language option works better.

6. Adapt to target AI and environment.
   - Use `references/adapters.md` when a target AI, model version, platform, coding agent, workflow tool, or API matters.
   - Adapt wording to what the target AI likely understands and supports.
   - Adapt execution instructions to the host environment, such as Codex, Claude Code, Cursor, ChatGPT web, API calls, or visual-generation UIs.
   - Do not overweight environment-specific prompt style. It should affect execution format, tool usage, output shape, and verification, not the user's creative or product intent.

7. Draft the prompt.
   - Use direct, concrete, target-appropriate wording.
   - Include enough context, constraints, and success criteria for the target AI to act.
   - For abstract desires such as "epic", "premium", "clean", or "professional", add concrete carriers that produce that effect.
   - Remove unsupported controls and empty prompt folklore.

8. Audit and revise before showing the final prompt.
   - Use `references/audit.md` for the mandatory prompt-lint pass.
   - Use `references/anti-patterns.md` when the draft contains vague quality words, role inflation, unsupported controls, contradictions, or empty instructions.
   - Revise failed checks before presenting the final answer.

## Output Pattern

Default to a compact answer:

- Intent understood
- Assumptions or choices used
- Final prompt
- Short note on target-AI/environment adaptation

If the user is still clarifying, output:

- What is clear
- What matters next
- 1-3 plain-language questions or choices

If the user asks for detailed reasoning, include a visible audit:

- Intent fidelity
- Dimension completeness
- Model fit
- Environment fit
- Removed or rewritten weak instructions

## Reference Loading

- Read `references/dimensions.md` when deciding which dimensions or hidden decisions to extract.
- Read `references/adapters.md` when target AI, model version, platform, coding agent, or API behavior matters.
- Read `references/audit.md` before finalizing any non-trivial prompt.
- Read `references/anti-patterns.md` when the prompt contains vague, decorative, contradictory, or unsupported instructions.

## Hard Rules

- Do not simply translate every prompt into English unless the target AI or user request calls for it.
- Do not use advanced-sounding words as a substitute for concrete descriptions.
- Do not leave generic instructions such as "keep code clean", "make it professional", or "high quality" without operational criteria.
- Do not invent model parameters or controls. Verify current support when it matters.
- Do not expose a long questionnaire when a few choices or reasonable defaults can move the user forward.
