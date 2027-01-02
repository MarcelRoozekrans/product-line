# Games profile

The product-line standards as they apply to games, for anyone (person or AI build session) working on a game in this line. Each game's `AGENTS.md` (and the `CLAUDE.md` that imports it) points to this page and to [standards.md](../standards.md). Decided in [ADR-283](adr/0283-games-follow-a-games-profile-of-the-product-line-standards.md); when this page and an ADR seem to differ, the ADR wins. A game that departs from this profile says so in its own ADR.

Games in the line: Boxport, Robot Rescue and a times tables game.

## Defaults for every game

* **Engine:** Godot 4.8 with C# on .NET 10, exported for Android first.
* **Core library:** the game rules (board, moves, solver, level generator and the like) live in a core library with no Godot dependency, tested with `dotnet test`. The Godot project only presents and plays them.
* **Look:** rich, professional 3D art and no plain engine look: no untextured shapes and no default controls in a finished game. Menus, buttons, panels, lists and result screens get a skin made of artwork. Each game has its own style guide; placeholder art is fine while play is built and tested, but a game with placeholder art is not shown outside the team and never released. ([ADR-281](adr/0281-all-games-get-rich-professional-3d-art-and-no-plain-engine-look.md))
* **Look kit:** the shared Godot addon `addons/look_kit/` (light preset, material templates, decals, UI skin, touch response, import convention) is used instead of building these per game. It starts inside Boxport and moves to its own repository once a second game uses it.
* **Generated art and sound:** only with the fixed models, and only after the owner has agreed to the model, the number of outputs and the cost.
  * Images and textures: Nano Banana 3 through OpenRouter ([ADR-280](adr/0280-generate-images-with-nano-banana-3-again-instead-of-seedream-55.md)).
  * 3D models: Scenario with Rodin Hyper3D PolyGen, GLB, at most 4,800 faces for a mobile prop unless the game's Spec says otherwise; marks are decals, not baked in ([ADR-282](adr/0282-generate-3d-models-with-scenario-using-rodin-hyper3d-polygen.md)).
  * Pieces whose size the grid fixes (containers, blocks, tiles) are built by a generator in code at the exact size the game uses, not generated; images serve only as reference for their details and colour ([ADR-286](adr/0286-build-the-shape-of-grid-sized-game-pieces-in-code.md)).
  * Video and speech: the models of [ADR-276](adr/0276-generate-images-video-and-speech-through-openrouter-with-one-fixed-model-per-kind.md); music: Lyria 4 ([ADR-277](adr/0277-generate-music-through-openrouter-with-lyria-4.md)).
  * No text, logos or brand names baked into an image: the game sets its own text.
  * Every generated asset is listed with its tool, model, prompt or source image and date, so it can be made again.
* **Accessibility:** WCAG AA contrast for text, meaning never carried by colour alone, and reduced motion respected when the phone asks for it.
* **Performance:** each game's Spec keeps a criterion that a level runs smoothly on a mid-range Android phone.
* **Privacy and money:** no ads SDK and no data collection unless the game's Spec says otherwise; the game sends nothing off the phone by default.
* **Store:** before release the store listing, icon and screenshots are checked against the platform's policies and side by side with the best-known look-alikes, so the game never borrows another game's name, look or layouts.

## Product-line rules that apply to games

As written in [standards.md](../standards.md):

* Warnings are errors, with nullable reference types and a strict analyzer set ([ADR-227](adr/0227-treat-warnings-as-errors-with-strict-analyzers-and-nullable-reference-types.md)).
* Expected failures are Result values ([ADR-223](adr/0223-return-expected-failures-as-result-values-not-exceptions.md)).
* Own small code rather than take a heavy dependency ([ADR-225](adr/0225-prefer-owning-small-code-over-taking-heavy-third-party-dependencies.md)).
* Keep hot paths allocation-free; a frame budget makes this matter ([ADR-226](adr/0226-use-valuetask-for-async-apis-and-keep-hot-paths-allocation-free.md)).
* A human stays in control of agent actions ([ADR-229](adr/0229-keep-a-human-in-control-of-agent-actions.md)); no secrets in storage ([ADR-230](adr/0230-keep-secrets-out-of-storage-and-out-of-runtime-dependencies.md)).
* A `SECURITY.md` and private vulnerability reporting ([ADR-248](adr/0248-publish-a-vulnerability-disclosure-policy-for-every-product.md)).
* The .NET version rules for applications ([ADR-251](adr/0251-target-the-net-versions-microsoft-supports-and-drop-old-ones-in-a-yearly-major.md)), within what the Godot version supports.
* Build from Specs ([ADR-253](adr/0253-build-from-specs-without-superpowers-with-the-disciplines-as-rules-and-portable-skills.md)), and the "How to build", "Public text" and "Unattended build sessions" sections of `standards.md`.

## Product-line rules games skip

* **Shipping as Native AOT** ([ADR-222](adr/0222-keep-libraries-native-aot-compatible-and-ship-apps-and-clis-as-native-aot-enforced-in-ci.md)): Godot does its own export. The core library stays AOT compatible.
* **No EF Core** ([ADR-228](adr/0228-applications-avoid-ef-core-and-use-zeroalloc-orm-with-plain-sql-migrations-on-postgresql.md)): games have no database.
* **Package ids after the product name** ([ADR-013](adr/0013-package-ids-follow-the-product-name.md)): games are not packages.
* **The list of capabilities and the generated interaction contract** ([ADR-262](adr/0262-list-each-products-capabilities-on-its-page-and-generate-its-interaction-contract.md)): games offer no public API, and ADR-262 exempts them from the list.
* **The standalone host, query API and Blazor components** ([ADR-265](adr/0265-give-each-product-a-standalone-host-a-query-api-and-blazor-components.md)): games have no server part.
* **Shared telemetry conventions** ([docs/telemetry.md](telemetry.md)): games collect nothing.
* **The ZeroAlloc app templates** ([ADR-264](adr/0264-build-products-from-zeroalloc-libraries-and-start-every-new-web-api-from-a-template.md)): ZeroAlloc libraries stay welcome in the core library where they fit.
