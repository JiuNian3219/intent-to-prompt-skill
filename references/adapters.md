# Target AI and Environment Adapters

Use adapters to shape expression around real capabilities. They should not override the user's desired outcome.

## Evidence Policy

Search current sources when any of these matter:

- Target AI version, supported parameters, limits, modalities, or prompt syntax.
- Recent model changes or newly released features.
- Tool-specific behavior in Codex, Claude Code, Cursor, ComfyUI, Runway, Seedance, Sora, Midjourney, or similar platforms.
- User asks for "latest", "best current", "what works now", or a named model/version.

Prefer:

1. Official documentation, release notes, model pages, developer docs.
2. Primary examples from the vendor.
3. Recent credible user tests only when official docs are incomplete.

If sources conflict or are weak, say so and use conservative wording.

## Adapter Record

When model-specific behavior matters, keep this mental record:

```text
target:
version:
source_status: live_verified | cached_reference | inferred | unknown
confidence: high | medium | low
supported_controls:
risky_or_unsupported_controls:
prompting_style:
environment:
```

## Weighting

Use this priority order:

1. User's intended result and constraints.
2. Real capabilities and limits of the target AI.
3. Domain requirements of the task.
4. Execution environment conventions.
5. Personal style preferences.

The execution environment affects how the work is requested, verified, and delivered. It should not rewrite the creative, product, or technical goal.

## Visual/Video Model Guidance

For each named visual or video model, verify current support before relying on model-specific controls.

Conservative default for direct video models:

- Describe subject, action, scene, camera movement, and temporal sequence plainly.
- Prefer visible facts over abstract style stacking.
- Keep negative constraints short and important.
- Avoid unsupported camera, seed, timeline, character-consistency, or editing controls unless verified.

For image models with strong style-token behavior:

- Use style, medium, material, and composition terms when the model is known to respond to them.
- Still ground abstract style words in visible details.
- Avoid long conflicting style lists.

## Chat and Reasoning Models

For ChatGPT, Claude, Gemini, or similar chat models:

- Provide role only when it changes behavior.
- Give task, context, constraints, output format, and acceptance criteria.
- Avoid empty role inflation such as "world-class expert" unless paired with concrete standards.
- Ask for structured output when the result will be reused.

## Coding Agents and IDE Agents

For Codex, Claude Code, Cursor, and similar tools:

- Tell the agent whether to inspect, modify, test, or only propose.
- Include repository context, scope boundaries, and files/modules if known.
- Prefer "use existing project patterns" over broad style commands.
- Include verification commands when known; otherwise ask the agent to discover and run relevant checks.
- Ask for a concise change summary and test status.
- Avoid prompts that only request a code snippet when the environment can edit files directly.

Useful pattern:

```text
Inspect the current project first. Implement [goal] using existing patterns. Keep changes scoped to [area]. Do not introduce new dependencies unless necessary. After editing, run the relevant tests/build if available and summarize changed files plus verification results.
```

## Web Chat or API Environments

For web chat:

- Ask for explanation, code blocks, or structured output because the model cannot directly change files.
- Include all needed context in the prompt.

For API calls:

- Specify response schema, determinism needs, tool/function availability, safety constraints, and retry behavior when relevant.
- Avoid relying on hidden conversation context.

## Workflow Tools

For ComfyUI, image/video pipelines, or automation tools:

- Convert intent into fields the workflow actually exposes.
- Do not write free-form controls that the workflow cannot use.
- Separate creative prompt text from parameters such as size, seed, steps, sampler, duration, or aspect ratio.
