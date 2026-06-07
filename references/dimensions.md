# Dimension Selection

Use dimensions to discover what matters, not to interrogate the user. Only ask for dimensions that materially change the result.

## Selection Rule

Classify each possible dimension:

- Required: the task likely fails without it.
- High-impact: the result changes meaningfully if clarified.
- Optional: useful only if the user cares.

Ask about required and high-impact dimensions first. Fill optional dimensions with defaults or omit them.

## Visual Image Prompts

Common dimensions:

- Subject: main person, object, creature, product, or place.
- Action or state: what the subject is doing or how it appears.
- Setting: location, era, environment, weather, time of day.
- Composition: scale, viewpoint, framing, foreground/background, contrast.
- Style carrier: medium, materials, rendering style, visual references, not just mood words.
- Light and color: direction, contrast, palette, texture.
- Mood: emotional target, grounded in visible choices.
- Constraints: must include, must avoid, brand/product requirements, aspect ratio when supported.

Translate vague words into carriers:

- Epic: huge scale, low angle, tiny subject against vast environment, dramatic sky, strong light beams.
- Premium: restrained palette, clean composition, high-quality materials, intentional negative space.
- Cute: rounded shapes, soft colors, expressive proportions, friendly posture.
- Mysterious: partial occlusion, low-key light, fog, silhouette, limited palette.

## Video Generation Prompts

Common dimensions:

- Subject: who or what appears.
- Action: what changes over time.
- Scene: where the action happens.
- Camera: shot size, movement, angle, pace.
- Temporal structure: start state, transition, end state.
- Motion quality: slow, smooth, handheld, energetic, still, looping.
- Visual style: realistic footage, animation, commercial, documentary, product demo.
- Constraints: duration, aspect ratio, no text, no extra people, no scene cuts, no deformation, when supported.

For models that respond better to direct description, write what should be seen in sequence instead of stacking cinematic jargon.

## Writing and Marketing Prompts

Common dimensions:

- Audience: who reads it and what they already know.
- Goal: inform, persuade, sell, explain, compare, reassure, entertain.
- Channel: email, landing page, ad, social post, memo, script, document.
- Voice: plain, warm, expert, direct, playful, formal, restrained.
- Structure: headline, bullets, sections, CTA, examples, constraints.
- Evidence: facts, claims, sources, examples, proof points.
- Boundaries: banned phrases, compliance, claims to avoid, length.

Ground abstract words:

- Professional: direct, specific, avoids hype, supports claims.
- Friendly: short sentences, warm transitions, avoids corporate stiffness.
- Premium: fewer claims, stronger specifics, restrained adjectives.

## Coding and Agent Prompts

Common dimensions:

- Goal: what behavior, bug fix, feature, refactor, or artifact is required.
- Context: repository, files, current behavior, target behavior.
- Scope: what to change and what not to change.
- Architecture decision: data model, interfaces, state ownership, persistence, dependency policy.
- Execution: inspect first, edit files, run tests, produce summary.
- Acceptance: tests, build, user-visible behavior, edge cases.

Replace vague instructions:

- "Keep code clean" -> follow existing project structure and style, keep changes focused, avoid unrelated refactors.
- "Make it production-ready" -> define error handling, tests, logging, config, validation, permissions, or rollback expectations.
- "Good UX" -> define main flow, loading states, empty states, error states, keyboard/mobile behavior.

## Game and Simulation Prompts

Watch for hidden expert decisions:

- Entity model: simple classes, inheritance, component-based/ECS, data-driven definitions, or hybrid.
- Content definition: hardcoded behavior, JSON/config data, editor-authored data, procedural generation.
- World model: grid/tilemap, free movement, physics world, rooms, graph, open world.
- Rule ownership: centralized systems, per-entity scripts, event bus, state machines.
- Progression: levels, waves, quests, unlocks, economy, save data.
- Tooling: level editor, debug overlay, content schema, test fixtures.

Plain-language options for entity definitions:

- Simple classes: fastest for a small demo; harder to scale when many entity types appear.
- Inheritance: familiar, but deep hierarchies become rigid.
- Component-based/ECS: flexible for many behaviors; more setup and discipline.
- Data-driven: easy to add enemies/items/skills through config; needs a clear schema.
- Hybrid: simple runtime code plus data-driven content; often best for small-to-medium games.

## Product and Planning Prompts

Common dimensions:

- Target user and job-to-be-done.
- Core workflow and smallest valuable version.
- Data/entities and ownership.
- Permissions and privacy.
- Integration points.
- Success criteria and non-goals.
- Risks, assumptions, and open decisions.

When users are non-expert, present tradeoffs instead of asking for jargon.
