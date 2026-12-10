# ADR-265: Give each product a standalone host, a query API and Blazor components

## Status

accepted (2026-12-06)

## Context

A dashboard is wanted for the LLM proxy, and the same for every product that has a server part or keeps data. The proxy must work inside Themis.NET and also on its own.

Earlier decisions already point this way:

* [ADR-008](0008-products-integrate-seamlessly-and-stay-usable-on-their-own.md): products integrate through one identity, configuration in git, optional co-hosting, shared telemetry and one way of wiring in .NET, and each stays usable on its own. Its open point is the mechanism for hosting one product's server part inside another.
* ADR-110 (not published yet): cost and token measurement belongs in the LLM proxy, and Themis.NET only shows the results.
* [ADR-262](0262-list-each-products-capabilities-on-its-page-and-generate-its-interaction-contract.md): every product gets a generated interaction contract, including an OpenAPI document for HTTP endpoints.

What is missing is one shape for how a product exposes its data to people.

## Decision

Every product that has a server part or keeps data gets this shape. Packages (libraries) are not covered.

1. **Standalone host.** The product runs on its own, with its configuration in git.
2. **Query API.** The product offers an HTTP API for reading its data, described by OpenAPI and with a versioned contract. The contract is versioned per product, not across the line.
3. **Blazor components.** The product ships a component library for its dashboard. The components use only the query API, never the product's internals.
4. **Sign-in through OIDC.** People sign in through the organization's identity provider, and MagicLink.NET where there is none ([ADR-008](0008-products-integrate-seamlessly-and-stay-usable-on-their-own.md)).
5. **OpenTelemetry.** The product records its events and measurements through OpenTelemetry. OpenTelemetry is an export route, not the route the dashboard queries.
6. **Optional co-hosting.** Another product, such as Themis.NET, can host the server part and the components through one registration method.
7. **No reference to Themis.NET.** A product never references Themis.NET. The `product-line` job of ci-baseline gains a rule that checks this in every repository that calls `baseline.yml`, reporting first like its other rules; see Consequences ([ADR-263](0263-enforce-the-product-line-standards-centrally-not-per-repository.md)).
8. **Visibility as in Themis.NET.** The product follows [ADR-239](0239-show-peoples-activity-per-team-by-default-and-names-only-after-a-dpia.md): people's activity is shown per team without names by default. It uses the three roles of Themis.NET (developer, team lead, administrator), which come from the identity provider's groups. A person always sees their own activity.

The LLM proxy is the first product to apply it. It stores its usage data in PostgreSQL and runs as several containers by default. The performance cost of that must be as small as possible; the proxy's Spec measures it and sets the limit from the numbers, and if the cost is too high the proxy runs as one process.

The components are built on a shared UI kit, which is a product of its own, named Pinax and licensed MIT. An AG-UI agent layer is not part of the first version of the kit and can be added later.

## Consequences

* Each product gets a Spec that applies the shape to it, the LLM proxy first.
* The query API needs a versioning approach that lets a dashboard and a host of different ages work together.
* ci-baseline's `product-line` job gains a rule that reports a package or project reference to Themis.NET outside the Themis.NET repository.
* ADR-008's open point on the hosting mechanism is narrowed to one registration method; the details are worked out in the first Spec.

## Open questions

* What a finance role sees (a separate role, outside the three default roles), for example only costs, without sessions or prompts. Decided in the Spec of the product concerned.
* The limit on the performance cost of several containers. Set after the first measurement: added latency at p50 and p99, time to first token when streaming, and throughput.
