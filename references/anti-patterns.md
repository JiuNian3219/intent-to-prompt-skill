# Anti-Patterns

Use this file when a draft prompt sounds impressive but may not control the result.

## Empty Quality Words

Words like "high quality", "professional", "clean", "premium", "epic", "beautiful", and "advanced" are weak when isolated.

Do not delete the user's feeling. Translate it into concrete criteria or visible carriers.

## Role Inflation

Weak:

```text
You are the world's best engineer/designer/director.
```

Better:

```text
Use existing project patterns, keep changes scoped, handle error states, and run relevant tests.
```

## Prompt Folklore

Avoid defaulting to phrases such as:

- masterpiece
- ultra detailed
- cinematic
- award-winning
- trending on artstation
- think step by step
- do your best

Use them only when the target AI is known to respond well and they are paired with concrete instructions.

## Unsupported Controls

Do not invent model controls for:

- seed
- camera path
- timeline
- character consistency
- negative prompt syntax
- aspect ratio
- duration
- reference image weight
- tool/function calls

Verify support when these controls matter.

## Contradictory Constraints

Watch for conflicts:

- Minimal and extremely detailed.
- Photorealistic and anime-stylized.
- No new dependencies and use a new framework.
- One-shot answer and extensive multi-round discovery.
- Fast demo and enterprise-grade architecture.

Resolve the conflict or present a choice.

## Over-Questioning

Do not ask every dimension. Ask the smallest set that changes the result.

Weak:

```text
What subject, style, lighting, composition, lens, texture, aspect ratio, mood, palette, era, and camera angle do you want?
```

Better:

```text
When you say "epic", do you mean huge natural landscape, war/army scale, mythic temple/light, or a small person facing a vast world?
```

## Stealing the User's Intent

Do not replace a user's idea with a more fashionable one.

If the user asks for a clean perfume ad, do not turn it into neon cyberpunk unless they choose that direction.

## Fake Specificity

Specific words are not always useful. A long list of camera lenses, render engines, or art movements can reduce reliability if the model does not support or understand them.

Prefer specifics that map to visible output or verifiable execution.

## Environment Mismatch

Do not prompt a coding agent as if it were a chat-only model.

Weak for Codex/Claude Code:

```text
Give me the code for this feature.
```

Better:

```text
Inspect the repository, implement the feature in the relevant files, run the available checks, and summarize the changes.
```
