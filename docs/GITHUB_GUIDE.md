# DISCRYPT GitHub Guide

How to get set up and contribute to a DISCRYPT repository.

## 1. Set up your account

1. **Turn on two-factor authentication** under [Settings → Password and authentication](https://github.com/settings/security). Prefer a passkey or authenticator app to SMS, and store your recovery codes safely.
2. **Accept the organization invitation**, then ask your supervisor which teams you should join.
3. **Set your Git identity.** Commits are public once a repository is public, so you may prefer the `noreply` address shown under [Settings → Emails](https://github.com/settings/emails).

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your-address@example.org"
   ```

## 2. Add an SSH key

```bash
ssh-keygen -t ed25519 -C "your-address@example.org"
```

Set a passphrase when asked. Copy the **public** key (`~/.ssh/id_ed25519.pub`) to [Settings → SSH and GPG keys](https://github.com/settings/keys), then check it:

```bash
ssh -T git@github.com
```

Never share or commit the private key (the file without `.pub`). Use one key per device so you can revoke a lost one.

## 3. Start a repository

Check the [repository standards](REPOSITORY_STANDARDS.md) for the name, structure, and license, then ask an admin to create the repository. If a DISCRYPT template repository fits your project, choose **Use this template**. Otherwise copy the files in [`docs/templates/`](templates/).

New repositories start **private**.

## 4. Make a change

1. Open or pick an issue.
2. Create a branch from an up-to-date `main`:

   ```bash
   git switch main
   git pull
   git switch -c feat/short-topic
   ```

3. Commit using [Conventional Commits](https://www.conventionalcommits.org/). Review what you stage, and avoid `git add .` in folders that hold data or credentials.

   ```bash
   git diff
   git add src/module.py tests/test_module.py
   git commit -m "feat(zkp): add verifier benchmark"
   git push -u origin feat/short-topic
   ```

4. Open a pull request, fill in the template, and link the issue with `Closes #<number>`. Use a **draft** pull request for early feedback.
5. Address the review, then **Squash and merge**. Delete the branch.

Branch prefixes and review expectations are in [`CONTRIBUTING.md`](../CONTRIBUTING.md).

## 5. If you commit a secret

1. **Revoke or rotate it immediately.** Deleting the file or rewriting history does not make it safe again.
2. Tell the repository maintainer and an organization owner, or write to [info@discrypt.cat](mailto:info@discrypt.cat).
3. Clean the history together with the maintainer once the secret no longer works.

Treat personal or restricted data pushed by mistake the same way, and report it at once: there may be legal deadlines for handling it.

## 6. Where to go next

- [Data and reproducibility](DATA_AND_REPRODUCIBILITY.md) before adding a dataset, submitting to a double-blind venue, or making a release
- [Roles](roles.md) if you maintain a repository
- [`SUPPORT.md`](../SUPPORT.md) if you are stuck
