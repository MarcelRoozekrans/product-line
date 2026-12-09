# ADR-263: Enforce the product-line standards centrally, not per repository

## Status

accepted (2026-12-06)

## Context

On 2026-12-06 the 35 repositories of the line (8 products and 27 ZeroAlloc libraries) were read against [standards.md](../../standards.md). Warnings as errors, nullable reference types, no EF Core in applications and the supported target frameworks hold everywhere. The gaps:

* **AI signatures:** the `commit-hygiene` check of ci-baseline's `conventions.yml` is turned on in no product repository. 16 repositories carry AI co-author trailers in their last 30 commits; most predate the rule of 2026-11-21, but one squash merge on 2026-12-05 still added one.
* **Package validation ([ADR-252](0252-check-every-releases-public-api-against-the-last-release-so-the-version-follows-the-api.md)):** MagicLink.NET, Minos.NET, Mnemosyne.NET and Rag.NET validate in MSBuild, and 25 ZeroAlloc libraries through the shared `api-compat.yml` workflow of `ZeroAlloc-Net/.github` (the other two ship an analyzer bundle and templates). Missing in AI.Sentinel, Daedalus.NET, Thalos.NET and Ariadne.NET.
* **The ZeroAlloc libraries:** all 27 have an `AGENTS.md`, none points to `standards.md`, and only 2 have a `CLAUDE.md`.
* **Security policy ([ADR-248](0248-publish-a-vulnerability-disclosure-policy-for-every-product.md)):** missing in Daedalus.NET and in 26 of 27 ZeroAlloc repositories, and no account has a default one.
* **Native AOT ([ADR-222](0222-keep-libraries-native-aot-compatible-and-ship-apps-and-clis-as-native-aot-enforced-in-ci.md)):** Rag.NET claims no AOT compatibility and has no ADR that says why.
* **Reviews:** no repository has its own `.coderabbit.yaml`, so all use the central CodeRabbit configuration. A repository on central configuration does not read its own guideline files, so CodeRabbit never saw `AGENTS.md`, `CLAUDE.md` or the product-line standards.

All 35 repositories already call `ci-baseline/.github/workflows/baseline.yml@v1`, a moving major tag. Fixing each gap per repository means dozens of pull requests that drift apart again.

## Decision

The standards are enforced from four central places, so a change in one place reaches every repository:

* **ci-baseline.** `baseline.yml` gains a `product-line` job: commit hygiene on the commits a pull request adds, and a conformance check of the rules a build can check. `AGENTS.md` points to `standards.md`, a security policy exists (own or account default), package validation is configured (in MSBuild or through `api-compat.yml`), libraries set `IsAotCompatible`, and `docs/contract/` holds its generated README where it exists ([ADR-262](0262-list-each-products-capabilities-on-its-page-and-generate-its-interaction-contract.md); the product's own CI checks that the contract is current). It ships as a minor release of v1, so every caller gets it without a change of its own. The job **reports first**, in the run summary and as warnings, and a later release makes it fail after a clean-up round.
* **CodeRabbit.** Both central configurations (`MarcelRoozekrans/coderabbit`, `ZeroAlloc-Net/coderabbit`) load `standards.md` and the ADRs from this repository as code guidelines, through CodeRabbit's cross-repository references. CI checks the rules a build can check; CodeRabbit applies the rules that guide judgment.
* **Default community health files.** One `SECURITY.md` in `ZeroAlloc-Net/.github` and one in `MarcelRoozekrans/.github` serve as the default for every public repository without its own. Private vulnerability reporting is turned on for the ZeroAlloc-Net organization as a whole, and per repository for personal repositories. This amends [ADR-248](0248-publish-a-vulnerability-disclosure-policy-for-every-product.md): the account default counts as the repository's `SECURITY.md`, because GitHub shows it in every repository without its own. A repository still adds its own when its policy differs.
* **Per repository** remains only what cannot be central: the pointer in `AGENTS.md`, the package validation wiring, Rag.NET's AOT position and the interaction contract of [ADR-262](0262-list-each-products-capabilities-on-its-page-and-generate-its-interaction-contract.md). The conformance job lists the first three; a build session closes them. The conformance job cannot tell a product without a contract from a repository that needs none, so after the MagicLink.NET pilot each remaining product gets an issue in its own repository for its contract, closed when `docs/contract/` and the CI check that keeps it current are merged.

## Consequences

* Every repository follows one standard without its own pull request for each rule; a new repository is covered once it calls `baseline.yml`.
* Changing ci-baseline now affects all 35 repositories at once, so its own tests and the report-first start matter.
* Until the conformance job fails, a gap stays visible but does not block.
* Distributing `AGENTS.md` itself is a task Themis.NET may take over later; until then the conformance job enforces the pointer.

## Open questions

* Does Rag.NET aim for Native AOT, or does it record in its own ADR why not?
* When does the conformance job switch from reporting to failing? Before it does, a library with an exception recorded under [ADR-222](0222-keep-libraries-native-aot-compatible-and-ship-apps-and-clis-as-native-aot-enforced-in-ci.md) needs a way to pass the `aot` rule; while the job only reports, such a library still shows as a finding.
