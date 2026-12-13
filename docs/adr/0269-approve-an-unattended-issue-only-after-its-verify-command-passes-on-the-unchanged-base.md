# ADR-269: Approve an unattended issue only after its Verify command passes on the unchanged base

## Status

accepted (2026-12-13)

## Context

An issue that an unattended build session takes on is groomed by a person into a fixed form: goal, acceptance, non-goals, area, constraints, one Verify command and a base. A person then approves it for a run. The session solves the issue and must make Verify pass before it opens a pull request.

Nothing ran Verify before approval. When Verify was already red on the unchanged base, for example because the build image lacked a tool that existing tests call, the session spent a full solve and then stopped on Verify. The failure had nothing to do with the issue, and the person learned about it only after the run.

A Verify command that names a test project or path the issue itself creates cannot pass before the work is done, so it cannot be checked up front either.

A second cause of stopped runs, an acceptance line that contradicts existing code outside the area, cannot be found by running a command. It needs a reader, and is not part of this decision.

## Decision

* Verify must pass on the unchanged base before a person approves the issue: any non-zero exit or a timeout means the issue is not ready.
* Verify names a project or test suite that exists on the base; the tests the session adds for the issue land inside it.
* The check runs in the same environment as the session: the same image, resources and network rules, not on a developer machine.
* The check is read-only. It writes nothing to the issue; approving stays a person's action (ADR-229).
* For an ordered chain of issues, only the next issue's Verify decides. A later issue runs on a base the earlier ones will change, so a red Verify there is reported as advisory; its form is still checked.

## Consequences

* A red base is found before any solve is spent, and the fix (the image, the tests, or the Verify line) happens before approval.
* Grooming is slower by one check run per issue.
* Issues whose only meaningful check is a new test project need a Verify on an existing suite or solution that the new project joins.
* An acceptance line that contradicts code outside the area still stops a run after the solve; checking that is separate work.
