# ADR-286: Build the shape of grid-sized game pieces in code

## Status

accepted (2026-12-21). Narrows [ADR-282](0282-generate-3d-models-with-scenario-using-rodin-hyper3d-polygen.md): pieces whose size the grid fixes no longer come from Rodin.

## Context

Boxport needed models for its 2-tile and 3-tile containers. Each container must fill its tiles exactly: 1.86 by 0.75 by 0.40 tiles for the 2-tile one, 2.86 long for the 3-tile one. Four rounds of images from the image model came back at about 1.5 to 1 every time, even with the sizes in the prompt and a drawn guide image. Rodin, built from those images, kept their proportions. Rodin given an exact-size block as input kept the size but rebuilt the mesh and lost the ribs, doors and lock bars. A generator in code built both containers at the exact size, with all details, in about 1,100 to 1,300 triangles.

## Decision

* A game piece whose size the grid fixes gets its shape from a generator in code, at the exact size the game builds with.
* Images and models from generators serve as reference for details and colour, not as the mesh.
* Free-form props that the grid does not fix, such as seagulls, cars, boats and cranes, may still be made with Rodin from images ([ADR-282](0282-generate-3d-models-with-scenario-using-rodin-hyper3d-polygen.md)), within the level triangle budget.

## Consequences

* Sizes match the game by construction, and a test can check them against the game's constants.
* Changing a size or a detail means changing code and running the generator again, with no generation cost.
* Detail is limited to what can be built from boxes and bevels; surface detail comes from the material.
* Every model, generated or built, stays within the per-model limit of [ADR-282](0282-generate-3d-models-with-scenario-using-rodin-hyper3d-polygen.md) (at most 4,800 faces for a mobile prop, unless the game's Spec says otherwise) and within the level budget in the game's README.
* Image generation stays useful for reference sheets and for props.
