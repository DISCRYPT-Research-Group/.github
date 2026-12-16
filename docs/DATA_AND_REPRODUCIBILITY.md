# Data and Reproducibility

## Never commit

- Credentials: passwords, API tokens, private keys, wallet seeds, `.env` files
- Personal data, or data about human subjects, including pseudonymized data that could be linked back to a person
- Deanonymization results or datasets covered by a data-use agreement

This applies to private repositories too, because Git keeps history and access changes over time. If it happens, follow [the steps in the GitHub guide](GITHUB_GUIDE.md#5-if-you-commit-a-secret).

Store CI credentials as GitHub Actions secrets and give each one the narrowest scope that works. Blockchain addresses and IP addresses can be personal data under the GDPR, so ask your supervisor or the UAB data protection office before collecting or publishing them.

## Where files belong

| Content | Location |
| :--- | :--- |
| Code, configs, small text fixtures | Git |
| Binary files that change with the code (figures, small models) | Git LFS |
| Large datasets or checkpoints that need versions | DVC, with storage outside GitHub |
| Public data that supports a paper | Zenodo, linked by DOI |
| Personal, restricted, or contract-bound data | UAB institutional storage, never GitHub or Zenodo |

GitHub rejects files over 100 MB. Check the current Git LFS quota and Zenodo size limit before you rely on them. For data kept outside Git, commit a download script and checksums.

## Reproducible results

- Pin dependencies and state the OS, language version, and hardware you used.
- Fix and record random seeds. Say so where results still vary, for example on a GPU.
- Provide one command per table or figure, with its expected runtime and output.
- Tag the exact commit used for the paper.

## Double-blind review

Read the venue's anonymity rules first; they take priority over this section.

1. Keep the DISCRYPT repository **private** until the review period allows otherwise.
2. Share the code through [Anonymous GitHub](https://anonymous.4open.science), or through a separate staging repository with **fresh Git history** on an account that does not identify you.
3. Remove identifying details: author names, emails, and ORCIDs; `CITATION.cff`, `LICENSE` copyright lines, and funding text; usernames and home-folder paths in code, notebook outputs, and logs; metadata in PDFs and images; links to the DISCRYPT organization, website, or Zenodo.
4. Open the anonymous link in a private browser window and search it for each author's name, `UAB`, and `DISCRYPT`.
5. Do not create a Zenodo record before acceptance, because it names the authors.
6. After acceptance, restore the author details and publish under DISCRYPT.

## Releases and DOIs

Zenodo archives a GitHub release and gives it a DOI.

1. **Once per repository:** someone with admin access signs in to [Zenodo's GitHub page](https://zenodo.org/account/settings/github/) and turns the repository on. Private repositories are not supported, and releases made earlier are not archived.
2. Update `version` and `date-released` in `CITATION.cff`, and update `CHANGELOG.md`.
3. Check that the `CITATION.cff` check passes on `main`. Zenodo archives a release as soon as it is published, so mistakes found later need a new release.
4. Publish a release with a [Semantic Versioning](https://semver.org/) tag such as `v1.0.0`.
5. Add the DOI badge to the README. Use the **concept DOI** to refer to all versions, and the version DOI in the paper.
