# ADR-283: Games follow a games profile of the product-line standards

## Status

accepted (2026-12-20)

## Context

The product line started as .NET libraries, servers and agent tools. Its shared rules live in this repository: [standards.md](../../standards.md) and the cross-product ADRs, which every product's `AGENTS.md` points to. Since December 2026 the line also holds games: Robot Rescue, Boxport and a times tables game, all built in Godot with C#.

Several standards do not fit a game. Godot does its own export, so a game cannot ship as Native AOT; a game is not a NuGet package, has no public API to snapshot, no server part, and collects no data. Other rules fit a game well, such as warnings as errors, Result values and allocation-free hot paths.

The decisions that matter most for games, the generation models in [ADR-276](0276-generate-images-video-and-speech-through-openrouter-with-one-fixed-model-per-kind.md), [ADR-277](0277-generate-music-through-openrouter-with-lyria-4.md) and [ADR-280](0280-generate-images-with-nano-banana-3-again-instead-of-seedream-55.md), rich 3D art in [ADR-281](0281-all-games-get-rich-professional-3d-art-and-no-plain-engine-look.md) and 3D models in [ADR-282](0282-generate-3d-models-with-scenario-using-rodin-hyper3d-polygen.md), were not yet in this repository, so a build session for a game started without them.

## Decision

* Games are part of the product line and follow a games profile of the standards, written in [docs/games.md](../games.md). `standards.md` and the README link to it; each game's `AGENTS.md` points to both.
* **Rules that apply to games as to every product:** warnings as errors with nullable reference types (ADR-227); Result values for expected failures (ADR-223); owning small code over heavy dependencies (ADR-225); allocation-free hot paths (ADR-226); a human in control of agent actions (ADR-229); no secrets in storage (ADR-230); a `SECURITY.md` and private reporting (ADR-248); the version rules for .NET (ADR-251); building from Specs (ADR-253); the "how to build", "public text" and "unattended build sessions" sections of `standards.md`.
* **Rules games skip:** shipping as Native AOT (ADR-222: Godot does its own export, while the core library stays AOT compatible); the EF Core rule (ADR-228: no database); package ids after the product name (ADR-013: games are no packages); the generated interaction contract (ADR-262); the standalone host, query API and Blazor components (ADR-265); the shared telemetry conventions, because games collect nothing; the ZeroAlloc app templates (ADR-264: ZeroAlloc libraries stay welcome in the core where they fit).
* **Defaults for every game:** Godot 4.8 with C# on .NET 10; the game rules in a core library with no Godot dependency, tested with `dotnet test`; rich 3D art and no plain engine look (ADR-281), through the shared look kit; generations only with the fixed models (ADR-276, ADR-277, ADR-280, ADR-282) and only after the owner agrees; accessibility: WCAG AA contrast, meaning never in colour alone, reduced motion respected; no ads SDK and no data collection unless a game's Spec says otherwise; the store listing checked against platform policy and look-alikes before release.
* A game that needs to depart from the profile says so in its own ADR.

## Consequences

* A build session for any game reads one page and knows the engine, the art level, the generation rules and which general rules apply.
* Each game repository needs an `AGENTS.md` and `CLAUDE.md` that point to `standards.md` and `docs/games.md`; Boxport gets them first, Robot Rescue next.
* The engine choice, first made in Robot Rescue's own ADRs 275 and 278, now holds for every game through this profile; those ADRs stay with Robot Rescue as its history.
* Open question: whether ADR-266, one top-level type per file, and ADR-009, magic-link sign-in as a separate OIDC provider, belong in this repository too.
