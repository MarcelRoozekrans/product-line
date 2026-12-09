# ADR-264: Build products from ZeroAlloc libraries, and start every new web API from a template

## Status

accepted (2026-12-06). Extends [ADR-220](0220-prefer-zeroalloc-libraries-where-they-fit.md).

## Context

ADR-220 says a build prefers a ZeroAlloc library where one fits, and says why in the pull request when it does not use one. On 2026-12-06 this repository said almost nothing about which ZeroAlloc libraries exist: `standards.md` named only ZeroAlloc.Results and ZeroAlloc.ORM, and the README linked the organization. A build session that reads the repository, as unattended sessions do, has to guess what exists, so "where one fits" cannot be applied.

What exists: 27 ZeroAlloc libraries, listed with one line each in the [organization profile](https://github.com/ZeroAlloc-Net), and the `dotnet new` templates of ZeroAlloc.Templates: `za-clean` (Clean Architecture) and `za-vertical-slice`, Web APIs already wired with nine to twelve ZeroAlloc libraries.

The ZeroAlloc-specific rules (allocation gates, benchmarks, the AOT smoke per package, the Roslyn floor for generators) live in the [ZeroAlloc guide](https://github.com/ZeroAlloc-Net/.github/blob/main/AGENTS.md). This repository and that guide did not point to each other.

## Decision

* Products are built from ZeroAlloc libraries as much as possible: they are the default building blocks, not an option to consider. The exception of ADR-220 stays: when a ZeroAlloc library exists for the job and is not used, the pull request says why.
* Every new web API or app starts from the ZeroAlloc template for its kind, today `dotnet new za-clean` or `dotnet new za-vertical-slice` for a Web API, unless an ADR of the product says why not. Where no template exists for the kind yet, the app starts from the nearest one and the missing template is recorded as work for ZeroAlloc.Templates.
* More templates follow, such as a Blazor template with ZeroAlloc.Flux, each shaped as its own Spec.
* This repository holds a catalog, [docs/zeroalloc.md](../zeroalloc.md): per need the library to use, and the templates. It links to the organization profile for details instead of copying them.
* The product-line standards and the ZeroAlloc guide point to each other.

## Consequences

* A build session finds the right library by need instead of by name, and a new product starts with the wiring the templates already prove.
* The catalog needs upkeep when a library is added or renamed; it stays short by linking to the organization profile.
* A product that cannot use a template, for example one built on OpenIddict like MagicLink.NET, records why in its own ADR.

## Open questions

* Does an existing product that did not start from a template move toward one, or does the rule apply only to new products?
* Which templates come next, besides Blazor with Flux?
