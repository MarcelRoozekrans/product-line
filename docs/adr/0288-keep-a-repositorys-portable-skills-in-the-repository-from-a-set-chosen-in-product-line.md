# ADR-288: Keep a repository's portable skills in the repository, from a set chosen in product-line

## Status

accepted (2027-01-02)

## Context

[ADR-253](0253-build-from-specs-without-superpowers-with-the-disciplines-as-rules-and-portable-skills.md) makes the build disciplines rules for everyone and portable skills in superpowers-extensions. [ADR-254](0254-one-portable-skill-format-and-pack-manifest-for-every-product-that-consumes-skills.md) sets the format. Neither says how a repository gets its skills.

* Today the skills come from Claude Code plugins that are installed on a machine for every project. A repository cannot choose, and its build depends on the machine.
* A plugin set in a repository's `.claude/settings.json` works in Claude Code only, and a cloud session does not add a marketplace that a repository names ([plugin loading](https://code.claude.com/docs/en/plugins/loading.md), read 2027-01-01).
* Skills are an open format. Several guides from 2026 report that Codex, Cursor, Gemini CLI, GitHub Copilot and OpenCode read `.agents/skills/` in a repository ([overview](https://agentscamp.com/guides/skills/agent-skills-open-standard)); this was not checked in each tool. Claude Code documents `.claude/skills/`, where an entry may be a symlink ([skills](https://code.claude.com/docs/en/skills.md)).
* The open-source installer [`skills`](https://github.com/vercel-labs/skills) (MIT) was tried on 2027-01-02, version 1.13.1, with one skill from a release tag of superpowers-extensions. It put the skill in `.agents/skills/`, linked it in `.claude/skills/`, recorded the tag, the commit and a hash in `skills-lock.json`, and its `check` command failed after a manual edit.

Options:

| Option | For | Against |
|--------|-----|---------|
| A bundle plugin per kind of repository | One line per repository | Claude Code only, and not in cloud sessions |
| Skills in the repository | Every tool, cloud sessions and outside contributors get the same version | Copies in many repositories, so updates need pull requests |
| Wait for Themis.NET | Made for this | It does not distribute skills yet |

## Decision

* **product-line chooses.** It names the set of skills, and the release they come from, in one file. There is one set to start with, for every product that builds from Specs: the disciplines of ADR-253.
* **The repository holds the skills.** They are committed in `.agents/skills/<name>/`, with a symlink in `.claude/skills/<name>` for Claude Code and the lock file next to them.
* **The `skills` installer puts them there**, in a version that product-line pins. There is no sync script of our own.
* **A copy is never edited.** A change is made in superpowers-extensions and arrives with a release. A check in ci-baseline fails when a copy differs from the lock file. It reports first, as in [ADR-263](0263-enforce-the-product-line-standards-centrally-not-per-repository.md).
* **Updates arrive as a pull request** that moves the repository to a newer release, never by themselves. The agent that maintains the repositories opens it, once per release of the skills.
* **A repository may add skills of its own** in the same folder. They are not in the lock file, and an update leaves them alone.
* **The rules in `standards.md` stay the base.** A tool that reads no skills still gets them through `AGENTS.md`.
* **What only one tool can do stays an add-on for that tool**, such as the hooks of `unattended`. A build may not need it to follow the standards.
* **Themis.NET can take this over later**: it reads the same packs.
* **Angelia.NET goes first.** The other products follow after one milestone there.
* **Games get a set of their own later**, when a second game skill is portable.

## Consequences

* A person or an agent that clones a repository has the same skills, whatever the tool, the model or the machine.
* A repository no longer depends on what is installed on a machine. Plugins installed there for every project still load next to the repository's skills, so that list has to shrink to what every project needs.
* Each release of a used skill means one small pull request per repository.
* A tool that reads both folders may show a skill twice. This is checked for each supported tool before the first rollout.
* Symlinks need attention on Windows, where git may check them out as text files.
* A skill works differently with each model, so the same text does not mean the same result. Each portable skill is tested with models of more than one maker before it enters the set.
* `skills` is a third-party package that runs with the rights of whoever starts it. Its version is pinned, and it runs only for an update and in the check.
