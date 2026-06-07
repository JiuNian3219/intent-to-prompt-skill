# Prompt Audit

Audit every non-trivial prompt before presenting it. The goal is not polish; the goal is reliability.

## Core Test

Every instruction should either:

- Change the likely output in a meaningful way, or
- Be verifiable after the output is produced.

If it does neither, delete it or rewrite it.

## Checklist

1. Intent fidelity
   - Does the prompt preserve the user's actual goal?
   - Did it add a style, domain, or scope the user did not ask for?

2. Dimension completeness
   - Are required and high-impact dimensions present for this task type?
   - Are optional dimensions omitted or handled by assumptions?

3. Abstract grounding
   - Are vague terms translated into concrete carriers?
   - Examples: "epic" -> scale/view/light; "clean code" -> scope/style/tests; "premium" -> materials/composition/restraint.

4. Model fit
   - Does the prompt use controls and wording the target AI likely supports?
   - Has current support been checked when the model/version is important?

5. Environment fit
   - Does the prompt match the execution environment?
   - For coding agents, does it ask for project inspection, file edits, and verification when appropriate?

6. Actionability
   - Can the AI act on each sentence?
   - Are success criteria concrete enough?

7. Contradictions
   - Remove conflicts such as "minimal but highly detailed", "no dependencies but use a new framework", or "photorealistic anime".

8. Noise and duplication
   - Remove repeated instructions, empty praise, role inflation, and prompt folklore.

9. Constraint load
   - Keep negative prompts and restrictions focused.
   - Too many weak constraints can drown the main intent.

10. Standalone sufficiency
   - Can the target AI produce the intended result from this prompt without guessing too much?

## Rewrite Patterns

```text
Keep code clean
-> Follow the existing project structure and naming style; keep changes scoped; avoid unrelated refactors.

Make it professional
-> Use a direct, restrained tone for [audience/channel]; avoid hype; support claims with specifics.

Make the image epic
-> Use huge scale, low-angle composition, dramatic sky, strong directional light, and a small subject facing a vast environment.

High quality
-> Define resolution/format when supported, acceptance criteria, edge cases, or visible quality markers.

Good user experience
-> Include loading, empty, error, and success states for the main user flow.

Production-ready
-> Include validation, error handling, tests, configuration, and observability requirements relevant to the task.
```

## Visible Audit Output

Only show the audit when useful or requested. A compact version is enough:

```text
Audit:
- Preserved intent: yes
- Filled missing dimensions: scene and camera motion
- Removed weak instructions: "cinematic", "high quality"
- Model fit: conservative wording because current support was not fully verified
```
