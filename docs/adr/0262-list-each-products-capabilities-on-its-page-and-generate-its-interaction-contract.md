# ADR-262: List each product's capabilities on its page, and generate its interaction contract

## Status

accepted (2026-12-06), amended 2027-01-02: games are exempt.

## Context

The question was whether the products should get functional and technical specifications, possibly with an interaction contract, so it is clearer what each application can do.

What exists on 2026-12-06:

* **Functional:** nearly every product has small Specs, one per capability, each with goal, scope and acceptance criteria.
* **Technical:** the "how" lives in each repository (docs, `docs/specs/`, `docs/adr/`), and the ADRs record the reasons. The repository is the source for the "how" of existing software.
* **Missing:** a single place per product that says what it can do, and a description of what a product offers to the outside (public API, HTTP endpoints, CLI commands, MCP tools, configuration). Today a reader has to open many Specs to see the whole.
* For libraries, [ADR-252](0252-check-every-releases-public-api-against-the-last-release-so-the-version-follows-the-api.md) already compares the public API with the last release. That check compares each package with its last release on nuget.org; the repository holds only suppression files for accepted breaks, not a readable list of the API.

Options considered:

1. A separate functional and a separate technical specification per product, with a hand-written contract. Rejected: it duplicates the Specs and the repository, and a hand-written contract drifts from the code.
2. Only a list of capabilities per product. Gives the overview, but not what a product offers to the outside.
3. A list of capabilities per product, plus an interaction contract generated from code and kept in the repository. Chosen.

## Decision

* Every product's overview lists what the product can do, one line per capability, each pointing to its Spec. It is an index, not a second description: the Specs stay the source.
* No separate technical specification is written. The repository stays the source for the "how".
* Every product gets an **interaction contract**: a description of what it offers to the outside, generated from the code and kept in its repository, so it cannot drift from what was built.
* The contract lives in the repository only, in `docs/contract/`, one file per kind of interface.
* CI regenerates the contract and fails the pull request when the committed contract differs from the generated one, so a change to what a product offers is always visible in review. The version still follows ADR-252.
* The public API of a library is recorded as a readable snapshot per package, generated with PublicApiGenerator: `docs/contract/public-api.<package>.cs`. It documents the API and only has to be current; package validation under ADR-252 stays the gate for breaking changes. PublicApiAnalyzers is not used, because its Shipped and Unshipped files would be a second baseline next to package validation.
* The other kinds follow the existing standards: OpenAPI for HTTP endpoints (`openapi.json`), the OIDC discovery document for an identity provider (`openid-configuration.json`) and the `tools/list` result for an MCP server (`mcp-tools.json`). A product only has the files for the interfaces it offers.
* Where no standard exists, CLI commands are recorded as a snapshot of their help output (`cli.txt`) and configuration as a JSON Schema (`configuration.schema.json`).
* `docs/contract/README.md` is the human view: generated from the files next to it by one small script, with fixed headings in this order (Packages, Endpoints, Sign-in, MCP tools, CLI and configuration), each linking to its file for detail. A product leaves out the headings it has no interface for. The standard files stay the source; no own format replaces them, so their tooling keeps working.
* MagicLink.NET is the pilot: it is built, released and fully specified.
* Amended 2027-01-02: games are exempt. A game needs no list of capabilities and no interaction contract. [ADR-283](0283-games-follow-a-games-profile-of-the-product-line-standards.md) already left out the contract; this adds the list.

## Consequences

* A reader sees in one place what a product can do, and finds the details through the Specs.
* The list of capabilities needs upkeep when a Spec is added or split.
* Each repository needs a step that produces the contract, which makes it a build artefact rather than prose.
* After the pilot, the remaining products follow.

## Open questions

* Does the list of capabilities also cover products without Specs yet, by reconstruction from the repository?
