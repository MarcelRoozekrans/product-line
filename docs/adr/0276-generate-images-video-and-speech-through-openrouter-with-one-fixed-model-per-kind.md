# ADR-276: Generate images, video and speech through OpenRouter, with one fixed model per kind

## Status

accepted (2026-12-17). The image row was superseded by [ADR-279](0279-generate-images-with-seedream-55-instead-of-nano-banana-3.md) on 2026-12-19 and restored by [ADR-280](0280-generate-images-with-nano-banana-3-again-instead-of-seedream-55.md) on 2026-12-20; video and speech stand.

## Context

Image prompts were written for the products, but there was no tool to have images made. The OpenRouter MCP server offers tens of image models, about 34 video models and about 51 speech models, all billed per use.

Choosing a model per job would make results drift between sessions and make costs hard to predict, so one fixed model per kind of generated work was asked for. The models were chosen on 2026-12-17 from what OpenRouter offered that day:

* **Images:** Nano Banana 3 ranks first for image editing and fourth for image generation in the Design Arena listed on OpenRouter. It accepts up to 14 reference images and can return a transparent background, which suits correcting a chosen image instead of generating a new one.
* **Video:** Gemini Omni 1.2 Flash is the most used and newest video model. It makes clips of up to 15 seconds from text or images.
* **Speech:** Gemini 3.8 Flash TTS ranks first for text-to-speech in the same arena.

## Decision

* Generated work (images, video, speech) is made through the OpenRouter MCP server.
* Each kind has one fixed model:

| Kind | Model | OpenRouter id |
|------|-------|---------------|
| Images | Nano Banana 3 | `google/gemini-nano-banana-3` |
| Video | Gemini Omni 1.2 Flash | `google/gemini-omni-1.2-flash` |
| Speech | Gemini 3.8 Flash TTS | `google/gemini-3.8-flash-tts` |

* Using another model for one of these kinds is a new decision that supersedes this one, not a choice made in a session.
* Every generation costs money, so a session names the model and the number of outputs before generating, and generates only after the owner agrees.

## Consequences

* Results stay consistent across sessions, and a style guide can name the model it was tuned on.
* A better model on OpenRouter does not get used automatically. Changing the model means a new ADR.
* Music is added by [ADR-277](0277-generate-music-through-openrouter-with-lyria-4.md).
* Open question: Gemini 3.8 Flash TTS has not been tested on Dutch. If it falls short, Qwen Audio 3.1 TTS Flash, which has a Dutch voice, is the fallback, through a new decision.
* Open question: the price per second of video is not in the OpenRouter API and still has to be checked on the model page.
* Speech here means text-to-speech. Sound effects are not covered: OpenRouter has no model for them.
