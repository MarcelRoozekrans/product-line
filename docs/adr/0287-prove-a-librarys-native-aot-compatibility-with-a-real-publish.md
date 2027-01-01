# ADR-287: Prove a library's Native AOT compatibility with a real publish

## Status

accepted (2027-01-01). Amends [ADR-222](0222-keep-libraries-native-aot-compatible-and-ship-apps-and-clis-as-native-aot-enforced-in-ci.md) for libraries.

## Context

ADR-222 accepts a zero-warning AOT and trimming analysis as enough for libraries. The [ZeroAlloc guide](https://github.com/ZeroAlloc-Net/.github/blob/main/AGENTS.md) already asks for more: a smoke app that publishes and runs every package. Two cases show why. In ZeroAlloc.Mediator, a suppressed warning hid that two behaviours threw under Native AOT (Mediator#283). ZeroAlloc.EventSourcing.Kafka crashed on its first client once a smoke app ran it, although a sweep had reported no breaks.

## Decision

* Every library package that claims AOT compatibility is exercised by a smoke app that CI publishes with Native AOT and then runs.
* The zero-warning analysis stays required. It is no longer sufficient on its own.
* The smoke app calls each package's main path. An adapter runs against its real service where CI can start one. Otherwise it is publish-only, and the repository says so.
* A package without a smoke run has unknown AOT status, and its documentation does not claim compatibility.
* `IsAotCompatible` on its own only means that the package's own code passes the analysis. A package that cannot run natively may keep the mark if its repository says so and its documentation does not claim Native AOT support.
* An existing library complies at its next release.
* Applications and CLIs keep the rule of ADR-222. Exceptions already recorded in product ADRs stay valid.

## Consequences

* Breaks hidden by a suppression or by reflection in a dependency show up before a release.
* CI takes longer, and libraries without a smoke app need one.
