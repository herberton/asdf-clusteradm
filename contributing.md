# Contributing

Testing Locally:

```shell
asdf plugin test <plugin-name> <plugin-url> [--asdf-tool-version <version>] [--asdf-plugin-gitref <git-ref>] [test-command*]

asdf plugin test clusteradm https://github.com/herberton/asdf-clusteradm.git "clusteradm version"
```

Tests are automatically run in GitHub Actions on push and PR.

## Release automation

The Release workflow uses `GITHUB_TOKEN` to create release pull requests.
In the repository's **Settings > Actions > General > Workflow permissions**,
enable **Allow GitHub Actions to create and approve pull requests** and save.
This repository-wide setting is separate from the write permissions in the workflow.
If the option is unavailable, an organization or enterprise administrator may
need to change the applicable policy.

After enabling it, rerun the failed Release workflow or push to `main` and
confirm that release-please creates its release pull request. Pull requests
created with `GITHUB_TOKEN` do not automatically trigger other workflows.
