# Contributing

## Read first

- [context/index.md](./context/index.md): changing the issue format, repository selection, or how the skills call `gh`
- [context/verification/index.md](./context/verification/index.md): planning how a change will be verified, or verifying it

## Delivery

- **Landing**: pull request, with bypass. Maintainers push to `master` directly, since few people write here; everyone else opens a pull request.
- **History**: linear and rebased, so each commit is one complete change. GitHub does not protect `master`, and maintainers may rewrite it.
- **Required checks**: none enforced by GitHub. The `Shell` job runs on every push and pull request; a maintainer runs the same command before pushing.

## Commit messages

Conventional Commits with a scope: the part changed, such as `skills` or `format`, or `winter-github` for a cross-cutting change.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it lands. Those methods follow winter-canon's [verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which governs how a repository declares them.
