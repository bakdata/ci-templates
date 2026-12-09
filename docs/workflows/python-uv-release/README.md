# Description of python-uv-release reusable Workflow

This workflow will bump the version of your Python project, create a Git tag, and make a release of your project on GitHub. Moreover, this workflow allows you to add a CHANGELOG.md automatically if you wish to do so.
The release is built from the commit that triggered the caller workflow (`github.sha`) and pushed to its branch (`github.ref_name`). This allows releasing from branches other than the default branch, e.g. a hotfix branch. The push fails if the branch moved in the meantime.
In the following, you will first find the necessary prerequisites to set up the workflow. Next, you will find the
documentation of the input, secret, and output parameters. In the end, you find a small example of how to use this
workflow.

## Prerequisites

Your Python project needs to be set up with uv and contain a `pyproject.toml` file to use this workflow.
By default, the uv and Python versions are read from a `.tool-versions` file in the repository root (e.g. `uv 0.13.4` and `python 3.14`), which is also read by [mise](https://mise.jdx.dev). Alternatively, set `version-file`, `uv-version` and `python-version` explicitly.

## Dependencies

This workflow is built from multiple composite actions listed below:

- [setup-uv](https://github.com/astral-sh/setup-uv)
- [bump-version](https://github.com/bakdata/ci-templates/tree/main/actions/bump-version)
- [tag-and-release](https://github.com/bakdata/ci-templates/tree/main/actions/tag-and-release)
- [commit-and-push](https://github.com/bakdata/ci-templates/tree/main/actions/commit-and-push)
- [changelog-generate](https://github.com/bakdata/ci-templates/tree/main/actions/changelog-generate)

## Calling the workflow

```yaml
name: Call this reusable workflow

on:
  push:
    branches: [main]

jobs:
  call-workflow-passing-data:
    uses: bakdata/ci-templates/.github/workflows/python-uv-release.yaml@main
    with:
      release-type: patch # (Required)
      version-file: .tool-versions # (Optional) Default value is `.tool-versions`. The `uv` and `python` entries of this file select the versions to install
      python-version: 3.11 # (Optional) Overrides the Python version from `version-file`. In this case uv is installed with Python 3.11
      uv-version: "0.5.11" # (Optional) Overrides the uv version from `version-file`. In this case uv version 0.5.11 is installed
      working-directory: "./my-awesome-python-project" # (Optional) Default value is the root directory of your repository. In this case all the files to the given path are published
      changelog: false # (Optional) Default to true.
      changelog-config: ./my-changelog-config.json # (Optional) Set only if changelog is set to true. More information about it here https://github.com/bakdata/ci-templates/tree/main/actions/changelog-generate
      changelog-env: | # (Optional) Environment variables for git-cliff, one `KEY=VALUE` per line. Can be read in the changelog template with `get_env`
        MY_VAR=my-value
    secrets:
      github-email: ${{ secrets.GH_EMAIL }}
      github-username: ${{ secrets.GH_USERNAME }}
      github-token: ${{ secrets.GH_TOKEN }}

  use-output-of-workflow:
    runs-on: ubuntu-latest
    needs: call-workflow-passing-data
    steps:
      - run: echo Bumped Version from ${{ needs.call-workflow-passing-data.outputs.old-version }} to ${{ needs.call-workflow-passing-data.outputs.release-version }}
```

## References

### Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

| INPUT             | TYPE    | REQUIRED | DEFAULT            | DESCRIPTION                                                                   |
| ----------------- | ------- | -------- | ------------------ | ----------------------------------------------------------------------------- |
| bump-dev          | boolean | false    | `false`            | Bump to the next dev version after release.                                   |
| changelog         | boolean | false    | `true`             | Create changelog for release.                                                 |
| changelog-config  | string  | false    |                    | Changelog config path.                                                        |
| changelog-env     | string  | false    |                    | Environment variables for the changelog generation, one `KEY=VALUE` per line. |
| changelog-file    | string  | false    | `"CHANGELOG.md"`   | Path to the changelog file in the GitHub repository                           |
| python-version    | string  | false    |                    | Python version for setting up uv. Overrides `version-file`.                   |
| release-type      | string  | true     |                    | Scope of the release (major, minor or patch).                                 |
| uv-version        | string  | false    |                    | The uv version to be installed. Overrides `version-file`.                     |
| version-file      | string  | false    | `".tool-versions"` | File to read the uv and Python versions from.                                 |
| working-directory | string  | false    | `"."`              | Working directory containing `.bumpversion.cfg`. (Default is .)               |

<!-- AUTO-DOC-INPUT:END -->

### Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->

| OUTPUT          | VALUE                                           | DESCRIPTION                                      |
| --------------- | ----------------------------------------------- | ------------------------------------------------ |
| old-version     | `"${{ jobs.release.outputs.old-version }}"`     | The old version in your `.bumpversion.cfg` file. |
| release-version | `"${{ jobs.release.outputs.release-version }}"` | The bumped version.                              |

<!-- AUTO-DOC-OUTPUT:END -->

### Secrets

<!-- AUTO-DOC-SECRETS:START - Do not remove or modify this section -->

| SECRET          | REQUIRED | DESCRIPTION                                     |
| --------------- | -------- | ----------------------------------------------- |
| github-email    | true     | The GitHub email for committing the changes.    |
| github-token    | true     | The GitHub token for committing the changes.    |
| github-username | true     | The GitHub username for committing the changes. |

<!-- AUTO-DOC-SECRETS:END -->
