# ddev-pr-builds

Unsigned builds of [ddev/ddev](https://github.com/ddev/ddev) pull requests. After each successful PR build, the `pr-artifacts-comment.yml` workflow in ddev/ddev publishes the build as the assets of the `pr-<number>` release here, and links to it from the PR.

Download a PR's build with:

```bash
ddev utility download-ddev --pr <number>
```

This needs no GitHub token. See [Testing a PR](https://docs.ddev.com/en/stable/developers/building-contributing/#testing-a-pr).

Each asset name ends with the short SHA of its commit, such as `ddev-linux-amd64-abc1234.zip`. `checksums.txt` lists the current assets and their SHA-256 sums. The release notes give the full commit SHA and the workflow run.

These builds come from the PR's own code and nobody has reviewed them. Only run builds of PRs you trust.

The `cleanup.yml` workflow deletes a PR's release 14 days after the PR is closed.

This repository holds no code. Please report issues and send pull requests to [ddev/ddev](https://github.com/ddev/ddev).
