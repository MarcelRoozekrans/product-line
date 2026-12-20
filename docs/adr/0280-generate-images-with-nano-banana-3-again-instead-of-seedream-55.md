# ADR-280: Generate images with Nano Banana 3 again instead of Seedream 5.5

## Status

accepted (2026-12-20). Supersedes [ADR-279](0279-generate-images-with-seedream-55-instead-of-nano-banana-3.md); the image row of [ADR-276](0276-generate-images-video-and-speech-through-openrouter-with-one-fixed-model-per-kind.md) applies again.

## Context

ADR-279 moved image generation to Seedream 5.5 on 2026-12-19, because Nano Banana 3 requests were refused while the OpenRouter credit was about $2.35. On 2026-12-20 the credit was about $27, so that obstacle was gone.

A very professional look was asked for the game Boxport. The same three proof renders were made with both models at 2K (a gameplay board, the win moment, a store image), about $0.29 in total:

* **Gameplay board:** Nano Banana 3 produced a real, playable puzzle: containers of 2 and 3 tiles with free tiles between them, the target container in the right row, the exit and ship in the right place. Seedream filled the board completely and used 1-tile blocks, so nothing could move.
* **Win moment:** Seedream had more character but added a forklift and a crane that do not belong; Nano Banana 3 was calmer and kept to the prompt.
* **Store image:** Seedream had the stronger composition; both models used small cubes instead of 2 and 3 tile containers.

Nano Banana 3 follows the rules of the game more faithfully, which matters most for a puzzle game.

## Decision

* Images are generated with Nano Banana 3 (`google/gemini-nano-banana-3`) through the OpenRouter MCP server.
* Video, speech and music keep the models of ADR-276 and ADR-277.
* As before, a session names the model and the number of outputs and generates only after the owner agrees. Another image model is a new decision.

## Consequences

* Nano Banana 3 is billed per token, about $0.06 to $0.08 per 2K image in the proof round, more than Seedream 5.5 at $0.02 to $0.035. OpenRouter reserves a maximum cost per request, so a low credit balance can block requests again.
* Prompts written for Seedream are kept as history; new prompts are written for Nano Banana 3.
