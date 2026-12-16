# Contributing to DISCRYPT Repositories

Thank you for contributing to our research software, datasets, and benchmarks. Please follow these guidelines to keep experiments reproducible and code reviews efficient.

## 1. Branching Workflow

Treat `main` as protected in every repository, including those where GitHub does not enforce it yet. Never push directly to `main`.

1. Sync your local `main` branch (`git checkout main && git pull origin main`).
2. Create a descriptive branch from `main`:
   * `feat/<short-topic>` — new protocol feature, module, or baseline
   * `fix/<short-topic>` — bug fix or dependency patch
   * `exp/<experiment-id>` — new experimental pipeline or parameter sweep
   * `thesis/<student-slug>` — TFG/TFM student development branch
   * `docs/<short-topic>` — documentation, README, or `CITATION.cff` updates

## 2. Commit Conventions

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <imperative summary>
```

Common types: `feat`, `fix`, `exp`, `refactor`, `test`, `docs`, `ci`, `chore`.

Examples:

* `feat(zkp): add Groth16 verifier benchmark harness`
* `exp(fl): log non-IID Dirichlet alpha=0.1 baseline results`
* `fix(parser): handle taproot witness outputs in block decoder`

## 3. Pull Request Submission

1. Open an issue first (or link an existing issue with `Closes #<number>` in the PR description).
2. Ensure all automated CI checks (linting, unit tests, documentation builds) pass.
3. Verify that no private keys, API tokens, institutional credentials, or raw restricted datasets are staged.
4. Keep PRs focused—separate refactoring from new experimental logic whenever possible.

## 4. Review Expectations

* **Code Owners:** Each repository defines its own `.github/CODEOWNERS` (it is not inherited from this repository). Research repositories normally list `@DISCRYPT-Research-Group/researchers`, plus `@DISCRYPT-Research-Group/admins` for `.github/` workflow changes.
* **Turnaround:** Reviewers aim to provide initial feedback within **3–5 working days**.
* **Approval:** At least one Code Owner approval and green status checks are required before merging into `main`.
* **Merging:** Use **Squash and merge** with a Conventional Commits title, then delete the branch.

## 5. Further Reading

* [GitHub guide](https://github.com/DISCRYPT-Research-Group/.github/blob/main/docs/GITHUB_GUIDE.md): account setup and the day-to-day workflow
* [Repository standards](https://github.com/DISCRYPT-Research-Group/.github/blob/main/docs/REPOSITORY_STANDARDS.md): naming, structure, README, licensing, labels
* [Data and reproducibility](https://github.com/DISCRYPT-Research-Group/.github/blob/main/docs/DATA_AND_REPRODUCIBILITY.md): secrets, personal data, large files, anonymous review, DOIs
* [Roles](https://github.com/DISCRYPT-Research-Group/.github/blob/main/docs/roles.md): who can do what, and what maintainers are responsible for
