# Repository Standards

What every DISCRYPT repository should look like. Items marked **Proposed** are working defaults that the group leads have not confirmed yet.

## Naming

Use lowercase `kebab-case`, and describe the topic rather than the person: `fedprox-inference-eval`, `btc-quantum-canaries`. Prefix thesis repositories with `tfg-` or `tfm-`. **Proposed**

## Visibility

Repositories are private during active research and become public when the paper is accepted or the tool is released. **Proposed**

Before making one public, an owner confirms that:

- [ ] the whole Git history, not only the latest commit, is free of secrets and restricted data
- [ ] all co-authors agree, and no double-blind review is in progress
- [ ] `README.md`, `LICENSE`, and `CITATION.cff` are complete

## License

| Content | Default | Status |
| :--- | :--- | :--- |
| Libraries and tools | MIT or Apache-2.0 | **Proposed** |
| Tools that should stay copyleft | GPL-3.0 | **Proposed** |
| Data and documentation | CC-BY-4.0 | **Proposed** |

Check UAB, technology transfer, and funder rules before choosing. Code copied from or linked to other projects can also restrict the choice. Public code without a `LICENSE` is not open source: nobody else has permission to reuse it.

## Structure

```text
project/
├── README.md
├── LICENSE
├── CITATION.cff
├── CONTRIBUTING.md       # only to override the org default
├── CHANGELOG.md
├── .gitignore
├── environment.yml       # or requirements.txt, pyproject.toml, Dockerfile
├── data/                 # raw/ and processed/; never commit raw data
├── src/
├── experiments/          # scripts and configs that reproduce paper results
├── notebooks/
├── results/
├── docs/
├── tests/
└── .github/
    ├── CODEOWNERS
    └── workflows/
```

Leave out folders you do not need. Start from these files:

- [`README_TEMPLATE.md`](templates/README_TEMPLATE.md) → `README.md`
- [`CITATION.cff`](templates/CITATION.cff) → `CITATION.cff`
- [`gitignore.template`](templates/gitignore.template) → `.gitignore`

## README checklist

- [ ] Title, one-line summary, badges, and link to the paper
- [ ] Research and security disclaimer
- [ ] Overview and directory structure
- [ ] Authors, maintainers, and contact
- [ ] Requirements (OS, language versions, hardware) and installation
- [ ] Commands that reproduce each table and figure, with expected runtime and output
- [ ] Data source, access, license, and location
- [ ] BibTeX citation that matches `CITATION.cff`
- [ ] Funding and acknowledgments
- [ ] Project status and license

## Branches and merging

- `main` plus short-lived branches: `feat/`, `fix/`, `exp/`, `thesis/`, `docs/`.
- Changes reach `main` through a pull request with at least one approval and passing CI, where CI is configured.
- **Squash and merge** only, with automatic branch deletion.
- No force pushes to `main`, and `main` cannot be deleted.

## Labels

| Label | Use |
| :--- | :--- |
| `bug` | Something is broken or wrong |
| `enhancement` | New feature or improvement |
| `experiment` | Experiment, benchmark, or ablation |
| `data` | Dataset access or processing |
| `documentation` | Documentation changes |
| `question` | Question about setup, usage, or a paper |
| `triage` | New report that nobody has assessed yet |
| `good first issue` | Suitable for newcomers |
| `help wanted` | Extra help is welcome |
| `blocked` | Waiting on something else |

## Topics

Give every public repository 3–5 topics, for example `cryptography`, `post-quantum`, `zero-knowledge`, `federated-learning`, `blockchain`, `reproducibility`.
