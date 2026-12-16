# DISCRYPT `.github`

Organization-wide defaults for [DISCRYPT-Research-Group](https://github.com/DISCRYPT-Research-Group). This repository must stay **public** for the defaults to apply.

| Path | Purpose | Used by other repositories |
| :--- | :--- | :--- |
| `profile/README.md` | Organization landing page | Shown on the org page |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md` | Community health files | Automatically, unless the repository has its own |
| `PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/` | Pull request template and issue forms | Automatically, unless the repository has its own |
| `workflow-templates/` | Starter GitHub Actions | Added from a repository's **Actions → New workflow** page |
| `docs/` | Lab guides and standards | Linked |
| `docs/templates/` | README, citation, and ignore files to copy | Copied by hand |

`LICENSE`, `CITATION.cff`, `.gitignore`, `CODEOWNERS`, labels, and branch rules are **not** inherited. Each repository needs its own.

## Guides

- [GitHub guide](docs/GITHUB_GUIDE.md): setup and daily workflow. Start here if you are new.
- [Repository standards](docs/REPOSITORY_STANDARDS.md): naming, structure, README, licensing, labels, branch rules.
- [Data and reproducibility](docs/DATA_AND_REPRODUCIBILITY.md): secrets, personal data, large files, anonymous review, DOIs.
- [Roles](docs/roles.md): repository roles and maintainer responsibilities.

## Changing this repository

Changes here affect every repository in the organization. Open a pull request following [`CONTRIBUTING.md`](CONTRIBUTING.md); `@DISCRYPT-Research-Group/admins` reviews it.

Issue forms set labels, and GitHub only applies a label that already exists in the repository where the issue is opened. If you add a label to a form, add it to the [label list](docs/REPOSITORY_STANDARDS.md#labels) too.
