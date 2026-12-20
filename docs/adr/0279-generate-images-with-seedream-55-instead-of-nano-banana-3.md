# ADR-279: Generate images with Seedream 5.5 instead of Nano Banana 3

## Status

superseded by [ADR-280](0280-generate-images-with-nano-banana-3-again-instead-of-seedream-55.md) on 2026-12-20. Was accepted on 2026-12-19. Superseded the image row of [ADR-276](0276-generate-images-video-and-speech-through-openrouter-with-one-fixed-model-per-kind.md); the rest of ADR-276 stands.

## Context

ADR-276 fixed Nano Banana 3 as the one image model. On 2026-12-19 three mood images for a puzzle game were requested with it, and all three were refused by OpenRouter: Nano Banana 3 is billed per token, and the maximum cost OpenRouter reserves per request was higher than the remaining credit of about $2.35. A hand-drawn fallback was not good enough, and Seedream was asked for.

On 2026-12-19 OpenRouter listed Seedream 5.5, 5.0 Pro, 5.0 Flash, 5.0 Lite and 4.5. Seedream 5.5 is the newest; it takes text and images as input and is listed at $0.008 per image plus image tokens, a predictable price per image.

## Decision

* Images are generated with Seedream 5.5 (`bytedance-seed/seedream-5-5`) through the OpenRouter MCP server.
* Video, speech and music keep the models of ADR-276 and ADR-277.
* As before, a session names the model and the number of outputs and generates only after the owner agrees. Another image model is a new decision.

## Consequences

* The cost per image is predictable and low, so a small credit balance no longer blocks a few test images.
* Whether Seedream 5.5 returns a transparent background, and how many reference images it takes, was still to be checked.
