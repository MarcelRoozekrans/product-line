# ZeroAlloc building blocks

Products in the line are built from the [ZeroAlloc libraries](https://github.com/ZeroAlloc-Net) as much as possible, and a new web API or app starts from a ZeroAlloc template ([ADR-264](adr/0264-build-products-from-zeroalloc-libraries-and-start-every-new-web-api-from-a-template.md)). When a library below fits the job and a product does not use it, the pull request says why.

This page says which library to use for which need. The [organization profile](https://github.com/ZeroAlloc-Net) describes each library, and each repository's README shows how to use it. For work on the libraries themselves, follow the [ZeroAlloc guide](https://github.com/ZeroAlloc-Net/.github/blob/main/AGENTS.md) as well: allocation gates, benchmarks, the AOT smoke per package and the Roslyn floor for generators.

## Start from a template

```sh
dotnet new install ZeroAlloc.Templates
dotnet new za-clean -o MyApp            # Clean Architecture, four layered projects
dotnet new za-vertical-slice -o MyApp   # one project, one folder per use case
```

Both are Web APIs wired with Mediator, Validation, Authorization, Mapping, ValueObjects, Inject, Results, Serialisation and ORM; `za-clean` adds Rest, Resilience and Telemetry. Pick on team comfort, not capability. [ZeroAlloc.Templates](https://github.com/ZeroAlloc-Net/ZeroAlloc.Templates) has the details.

There is no template yet for other kinds of app, such as a Blazor app with Flux. Until there is, start from the nearest template and record the missing one as work for ZeroAlloc.Templates.

## Which library for which need

| Need | Library |
| --- | --- |
| Commands, queries and notifications, with pipeline behaviors | [ZeroAlloc.Mediator](https://github.com/ZeroAlloc-Net/ZeroAlloc.Mediator) |
| Dependency injection, wired at compile time | [ZeroAlloc.Inject](https://github.com/ZeroAlloc-Net/ZeroAlloc.Inject) |
| Expected failures as values | [ZeroAlloc.Results](https://github.com/ZeroAlloc-Net/ZeroAlloc.Results) |
| Validating requests and models | [ZeroAlloc.Validation](https://github.com/ZeroAlloc-Net/ZeroAlloc.Validation) |
| Authorization policies on requests | [ZeroAlloc.Authorization](https://github.com/ZeroAlloc-Net/ZeroAlloc.Authorization) |
| Value objects and typed ids | [ZeroAlloc.ValueObjects](https://github.com/ZeroAlloc-Net/ZeroAlloc.ValueObjects) |
| Mapping between commands, domain and DTOs | [ZeroAlloc.Mapping](https://github.com/ZeroAlloc-Net/ZeroAlloc.Mapping) |
| Reusable query criteria | [ZeroAlloc.Specification](https://github.com/ZeroAlloc-Net/ZeroAlloc.Specification) |
| Data access with plain SQL and migrations | [ZeroAlloc.ORM](https://github.com/ZeroAlloc-Net/ZeroAlloc.ORM), on [AdoNet.Async](https://github.com/MarcelRoozekrans/AdoNet.Async) |
| Serialization (System.Text.Json, MessagePack, MemoryPack) | [ZeroAlloc.Serialisation](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation) |
| Calling an HTTP API | [ZeroAlloc.Rest](https://github.com/ZeroAlloc-Net/ZeroAlloc.Rest) |
| Retries, timeouts, rate limits and circuit breakers | [ZeroAlloc.Resilience](https://github.com/ZeroAlloc-Net/ZeroAlloc.Resilience) |
| Caching the results of an interface | [ZeroAlloc.Cache](https://github.com/ZeroAlloc-Net/ZeroAlloc.Cache) |
| Traces and metrics on an interface | [ZeroAlloc.Telemetry](https://github.com/ZeroAlloc-Net/ZeroAlloc.Telemetry), with the [telemetry conventions](telemetry.md) |
| Sending messages reliably with a database change | [ZeroAlloc.Outbox](https://github.com/ZeroAlloc-Net/ZeroAlloc.Outbox) |
| Background and recurring jobs | [ZeroAlloc.Scheduling](https://github.com/ZeroAlloc-Net/ZeroAlloc.Scheduling) |
| Long-running processes with compensation | [ZeroAlloc.Saga](https://github.com/ZeroAlloc-Net/ZeroAlloc.Saga) |
| State machines | [ZeroAlloc.StateMachine](https://github.com/ZeroAlloc-Net/ZeroAlloc.StateMachine) |
| Event sourcing | [ZeroAlloc.EventSourcing](https://github.com/ZeroAlloc-Net/ZeroAlloc.EventSourcing) |
| Async events between components | [ZeroAlloc.AsyncEvents](https://github.com/ZeroAlloc-Net/ZeroAlloc.AsyncEvents) |
| Property and collection change notification | [ZeroAlloc.Notify](https://github.com/ZeroAlloc-Net/ZeroAlloc.Notify) |
| UI state in Blazor | [ZeroAlloc.Flux](https://github.com/ZeroAlloc-Net/ZeroAlloc.Flux) |
| Pooled collections on hot paths | [ZeroAlloc.Collections](https://github.com/ZeroAlloc-Net/ZeroAlloc.Collections) |

## For the build and the tests

| Need | Library |
| --- | --- |
| Allocation and AOT problems found at build time | [ZeroAlloc.Analyzers](https://github.com/ZeroAlloc-Net/ZeroAlloc.Analyzers) |
| Allocation budgets and snapshot tests | [ZeroAlloc.TestHelpers](https://github.com/ZeroAlloc-Net/ZeroAlloc.TestHelpers) |
| Pipeline behaviors in your own source generator | [ZeroAlloc.Pipeline](https://github.com/ZeroAlloc-Net/ZeroAlloc.Pipeline) |
