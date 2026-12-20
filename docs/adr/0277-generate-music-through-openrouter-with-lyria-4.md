# ADR-277: Generate music through OpenRouter with Lyria 4

## Status

accepted (2026-12-17)

## Context

[ADR-276](0276-generate-images-video-and-speech-through-openrouter-with-one-fixed-model-per-kind.md) fixes one OpenRouter model each for images, video and speech, and leaves music out. Games such as Robot Rescue need music, and so a fixed model for it.

On 2026-12-17 OpenRouter offered three music models, all from Google:

* **Lyria 4:** full songs of 45 seconds to 5 minutes, about $0.10 per song, newest.
* **Lyria 3 Pro Preview:** full songs, about $0.08 per song, a preview.
* **Lyria 3 Clip Preview:** clips of 30 seconds, about $0.04 per clip, a preview.

## Decision

* Music is generated through the OpenRouter MCP server with **Lyria 4** (`google/lyria-4`).
* This adds a fourth kind to ADR-276, under the same rules: using another model for music is a new decision, and a session names the model and the number of outputs before generating, and generates only after the owner agrees.

## Consequences

* Short loops for a game can come from a full song, but cutting them is other work. Open question: whether Lyria 3 Clip is worth a separate decision for short loops, once a game needs them.
* Sound effects are still not covered: OpenRouter has no model for them.
