# Contributing to Textor projects

Each project's own `CONTRIBUTING.md` comes first. This file covers what every Textor repo shares.

## Sign off your commits

Textor takes contributions under the [Developer Certificate of Origin](https://developercertificate.org) (DCO), not a contributor license agreement. Sign off each commit to say you wrote it, or have the right to submit it, under the repo's license:

```sh
git commit -s -m "fix: describe the change"
```

That adds a `Signed-off-by: Your Name <you@example.com>` line. The email must match the commit's author. If an AI agent wrote the commit, you sign it off, because you answer for it.

The `dco` check fails a pull request that has a commit without a sign-off. Fix it with `git rebase --signoff origin/main`, then push with `--force-with-lease`.

## Licenses

Your work stays under the license of the folder it lands in. Services are AGPL-3.0, libraries, SDKs and apps are Apache 2.0, and writing is CC BY 4.0. Each repo's `LICENSE` file says which.

## Commits

Use lowercase [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `docs:`.
