# Contributing to DISCRYPT Repositories

Thank you for contributing to our research software, datasets, and benchmarks. Please follow these guidelines to keep experiments reproducible and code reviews efficient.

## 1. Branching Workflow

`main` is protected across all repositories. Never push directly to `main`.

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

* **Code Owners:** Pull requests automatically request review from `@DISCRYPT-Research-Group/phd-researchers` (and `@DISCRYPT-Research-Group/admins` for `.github/` workflow changes) via `.github/CODEOWNERS`.
* **Turnaround:** Reviewers aim to provide initial feedback within **3–5 working days**.
* **Approval:** At least one Code Owner approval and green status checks are required before merging into `main`.
