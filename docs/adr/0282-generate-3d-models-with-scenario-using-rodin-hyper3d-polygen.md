# ADR-282: Generate 3D models with Scenario, using Rodin Hyper3D PolyGen

## Status

accepted (2026-12-20). Adds a new kind of generated work, 3D models, next to images, video, speech and music ([ADR-276](0276-generate-images-video-and-speech-through-openrouter-with-one-fixed-model-per-kind.md), [ADR-277](0277-generate-music-through-openrouter-with-lyria-4.md), [ADR-280](0280-generate-images-with-nano-banana-3-again-instead-of-seedream-55.md)).

## Context

[ADR-281](0281-all-games-get-rich-professional-3d-art-and-no-plain-engine-look.md) made rich 3D art the level for every game. Nano Banana 3 makes images, not 3D models. Three routes were weighed: modelling by hand in Blender, buying ready-made packs, or generating models from an image. Scenario was chosen to try: it offers many image-to-3D models with PBR textures and exports GLB, which Godot imports directly.

Scenario was connected through its MCP server on a paid Starter plan, after the free plan refused the first job. Scenario's own recommendation for a light, textured mobile prop was Rodin Hyper3D PolyGen. The test: one clean image of a Boxport container made with Nano Banana 3, about $0.07, turned by Rodin PolyGen into a 3D model for 60 units: about 4,000 triangles, a colour and a metal-roughness texture, GLB. The shape held up well (ribbed sides, corner fittings, doors, rounded edges); the roof mark came out blurred, the colour darker, the wood grain was lost, and there was no normal map.

The terms were checked on 2026-12-20; this is not legal advice. Scenario's terms say the user owns the generated assets and may use them commercially, and Scenario's page on model licences says Rodin / Hyper3D outputs can be used commercially without restrictions. Without a signed agreement, Scenario may use uploaded content and aggregated usage data to improve its models, which is acceptable for game art that holds no personal data.

## Decision

* 3D models for the games are generated with Scenario, with Rodin Hyper3D PolyGen (`model_rodin-hyper3d-polygen`) as the fixed model: raw triangles, PBR material, GLB output, at most 4,800 faces for mobile props unless a game's Spec says otherwise.
* The source image for a model is made with Nano Banana 3 (ADR-280): one isolated object on a plain background, in the game's style guide; multi-view images for objects whose back matters.
* Small marks and fine print are not baked into a model: they are placed in Godot as decals, so they stay sharp and one model serves several marks.
* Material finish (the exact colour, wood grain, normal detail) may be added in Godot's materials, with textures from Nano Banana 3.
* As before, a session names the model, the number of outputs and the cost in units, and generates only after the owner agrees. Another 3D model is a new decision.

## Consequences

* A paid Scenario plan is needed; its monthly units limit how many models can be made per month.
* Every model is reviewed against the game's style guide before use, and checked for fit with the game's design.
* Scenario hosts other 3D models with other licences. Some of them, for example Hunyuan 3D, may have regional limits for the EU in their own licence; they are not used without checking their licence first.
* Scenario's licence pages are not dated; they are checked again before a game is released.
