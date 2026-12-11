# Contributing

These rules apply to every repository in this organization unless the repository has its own `CONTRIBUTING.md`.

## Sign off your commits

Every commit needs a `Signed-off-by` trailer from its author, which certifies the [Developer Certificate of Origin](https://developercertificate.org/). The DCO check fails a pull request that has a commit without one.

```shell
git commit --signoff
```

To sign off commits you already made:

```shell
git rebase --signoff main
```

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/), such as `docs: describe the review rules`.

## Pull requests

Pull requests need passing checks and an approval from a code owner before they merge. Code owners are named in `.github/CODEOWNERS`.

## New projects

To suggest a project, open an issue in the [community repository](https://github.com/ai-openshell-community/community/issues).
