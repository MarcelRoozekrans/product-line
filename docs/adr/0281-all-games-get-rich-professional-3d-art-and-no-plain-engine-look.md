# ADR-281: All games get rich, professional 3D art and no plain engine look

## Status

accepted (2026-12-20). Applies to every game of the product line: Boxport, Robot Rescue and the times tables game, and every game after them.

## Context

While working on Boxport, two wishes were set for the look of the game: it must look very professional, and in the finished game nothing may look like default Godot shapes or controls; every visible surface must carry artwork. This was then widened to all games: they must all look professional and rich, in 3D, Robot Rescue included.

At that moment the games stood in different places:

* **Boxport** was already decided as 3D with a fixed camera looking almost straight down, and had a style guide for a painted wooden toy look, made with Nano Banana 3 ([ADR-280](0280-generate-images-with-nano-banana-3-again-instead-of-seedream-55.md)).
* **Robot Rescue** was built and played in 2D, in Godot 4.8 with C#, with a style guide for 2D game art.
* **The times tables game** was an idea without art.

## Decision

* Every game is made in 3D with rich, professional art: textured models, real light and shadow, and a finish that holds up next to the best puzzle games in the store.
* No plain engine look anywhere in a finished game: no untextured shapes and no default controls. Menus, buttons, panels, lists and result screens get a skin made of artwork.
* Each game keeps its own style, recorded in its own style guide; this decision sets the level, not one shared style.
* Robot Rescue moves from 2D to 3D.
* Placeholder art is allowed while the play of a Spec is being built and tested, but a game is not shown outside or released with it.

## Consequences

* A shared 3D look kit for the Godot games (light, materials, UI skin, the route from a generated image to a texture) is built, with Boxport as the first game to use it.
* Robot Rescue needs its own move to 3D: a new style guide, a game-design check and a Spec for the move. Its existing Specs keep their rules; only their visuals change.
* Making art costs more time and more generations; every generation is still named and agreed first (ADR-276, ADR-280).
* 3D costs more on older phones than 2D; each game's Spec keeps a criterion that it runs smoothly on a mid-range Android phone.
