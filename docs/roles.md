# Roles and Maintainer Responsibilities

Access is granted through teams wherever possible, at the lowest role that lets someone do their work.

## Organization roles

| Role | Who | Notes |
| :--- | :--- | :--- |
| **Owner** | 2–3 PIs or senior faculty | Full control. Never fewer than two, to avoid lockout. |
| **Member** | Active lab members | Repository access comes from teams. |
| **Outside collaborator** | External co-authors | Added to individual repositories only, and removed when the work ends. |
| **Billing manager** | Assigned if needed | Only for paid plans or Actions overages. |

## Repository roles

| Role | Intended for | Typical permissions |
| :--- | :--- | :--- |
| **Read** | Observers, alumni, external reviewers | Read code, clone, comment on issues and pull requests |
| **Triage** | Junior students helping organize | Manage issues, pull requests, and labels without write access |
| **Write** | PhD researchers, postdocs, assigned TFG/TFM students | Push branches, open pull requests, run workflows |
| **Maintain** | Project leads and repository maintainers | Manage the repository without destructive actions |
| **Admin** | PIs, senior researchers, unit admins | Full settings, branch protection, access management |

TFG/TFM students get **Write** on their own thesis repository only.

## Repository maintainers

Every active repository names at least one maintainer in its README. The maintainer:

- **Keeps code legible:** clear structure, no dead code on `main`, and a README that matches the current behaviour.
- **Keeps results reproducible:** pinned dependencies, fixed seeds, and commands that regenerate the published tables and figures.
- **Reviews pull requests:** first feedback within 3–5 working days, at least one approval before merging, and no self-approval.
- **Handles security reports** as described in [`SECURITY.md`](../SECURITY.md), and acts on Dependabot and secret scanning alerts.
- **Looks after access:** reviews collaborators when people join or leave the project.
- **Hands over or archives:** names a successor before leaving, and asks an admin to archive the repository when work is finished.

## Repository admins

Two or three people with experience of GitHub settings and rulesets hold **Admin**. They create repositories, apply the [repository standards](REPOSITORY_STANDARDS.md), and manage team access. Deleting, transferring, or publishing a repository is an owner decision.
