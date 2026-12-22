# Governance

## Roles

- **Maintainer.** David Johnnes is the single maintainer of the project and of every plugin
  repository. The maintainer writes and merges all changes, cuts releases, publishes
  packages and acts as Community Moderator under the [code of conduct](CODE_OF_CONDUCT.md).
- **Outside contributions.** None are accepted, whether pull requests, patches or
  help with maintenance. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Community.** Anyone may report a bug through a repository's bug report form and may ask
  questions in the project's [Discussions](SUPPORT.md). Both are best effort.

## Decisions

The maintainer makes every decision. Bug reports are read by the maintainer; a confirmed bug is fixed by the maintainer.

## How a plugin becomes stable

A plugin moves through these stages; its README states the current one.

| Stage | Meaning |
| --- | --- |
| Design phase | No data model yet |
| Alpha (0.x) | Models and API may change between releases |
| Beta (0.x) | Data model frozen apart from additions; migrations kept |
| Stable (1.0+) | Semantic versioning; breaking changes only in a major release |
