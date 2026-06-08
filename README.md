# PIDP Workflows - Reusable workflows for the PEXA applications deployed to EKS

This repository contains the reusable workflows for the PEXA applications deployed to EKS.

## Table of Contents

- [Workflows](#workflows)
  - [1. Build Kotlin Application](#1-build-kotlin-application)
  - [2. Build Python Application](#2-build-python-application)
  - [3. Dependabot AutoMerge](#3-dependabot-automerge)
  - [4. Dependabot Auto-Merge All PR's with Successful Status Check](#4-dependabot-auto-merge-all-prs-with-successful-status-check)
  - [5. Runtime Image Auto-Patch](#5-runtime-image-auto-patch)

## Workflows

### 1. [Build Kotlin Application](./.github/workflows/build-jvm-gradle.yaml)

This workflow encompases the necessary steps required to build your kotlin application into a container.
This step will do the following:

- IaC Scanning via Bridgecrew
- Build the application - including running tests via gradle
- Static Code Analysis via SonarQube
- Build the container image as a Multi-Arch image
- Scan the image for vulnerabilities via Prisma
- Push the image to ECR

This workflow requires no inputs but can be have the following optional inputs:

- `ecr-registry` - To override the default ECR registry where the image will be pushed
- `push-image` - To only run the build step without pushing the image to ECR, typically used in CI to validate that the build will pass with container scanning.
- `yaml-path` - The path to your pidp.yaml file

Example usage:

```yaml
build:
    uses: PEXA-AU/pidp-workflows/.github/workflows/build-jvm-gradle.yaml@v1
    secrets: inherit # This will pass all repository/organisation secrets to the build workflow
```

### 2. [Build Python Application](./.github/workflows/build-python.yaml)

This workflow builds Python applications into container images with testing, security scanning, and quality gates.

Steps:
- Validate pidp.yaml configuration
- Run tests via pytest with coverage
- Lint with flake8 and format check with black
- Static code analysis via SonarQube
- Build container image for Lambda
- Push image to ECR

Optional inputs:
- `ecr-registry` - Override default ECR registry
- `push-image` - Build only without pushing (default: true)
- `yaml-path` - Path to pidp.yaml (default: ./pidp.yaml)
- `ecr-role` - ECR role ARN to assume

Requirements:
- Makefile with targets: `install`, `test`, `lint`, `format`, `validate-handler`, `coverage`
- Python version in Dockerfile must match workflow PYTHON_VERSION

Example usage:

```yaml
build:
    uses: PEXA-AU/pidp-workflows/.github/workflows/build-python.yaml@v3
    secrets: inherit
    with:
      push-image: true
```

See [pidp-lambda-python-smokescreen](https://github.com/PEXA-AU/pidp-lambda-python-smokescreen) for reference implementation.

### 3. [Dependabot AutoMerge](./.github/workflows/dependabot-auto-merge.yml)

This workflow is designed to automate the merging of pull requests created by Dependabot, a tool that helps keep dependencies up to date.

The workflow described above has five steps, and it will only execute them for pull requests opened by the user "dependabot[bot]":

1. **Dependabot metadata**: In this step, the workflow gathers information about the pull request that Dependabot opened. The following steps will use this information to decide whether or not it should enable auto-merge. A workflow summary will also be generated to provide a better UX for our engineers to view insights into the dependency upgrade(s)

2. **Label pull request for patch and minor updates**: This step will check if the pull request is updating a patch or minor version of the dependency. If so, we will attach a label of dependabot-auto-merge. Don't forget that the label used in this step must already exist in the repository, or this command will fail.

3. **Label pull request if major updates**: This step will check if the pull request is updating a major version of a dependency. If so, we will attach a label of requires-manual-review  As per the flow diagram above, you will need to manually test these changes and refactor the code if needs be to resolve any breaking changes. Again, don't forget that the label used in this step must already exist in the repository, or this command will fail.

4. **Comment on pull request if major**: This step will decorate the PR with a comment if the highest dependency change of the PR is a major.

5. **Enable auto-merge for patch and minor updates for dependabot PRs**: previously, we had to click on a button to enable auto-merge for a specific pull request. In this step, the workflow will do it for us by calling the mutation operation on the graphQL API.

Overall, this workflow helps streamline the process of managing dependency updates by automating the retrieval of metadata and providing clear information about the changes being made.

```yaml
on: pull_request_target
permissions:
  pull-requests: write
  contents: write
dependabotAutoMerge:
    uses: PEXA-AU/pidp-workflows/.github/workflows/dependabot-auto-merge.yaml@v0.1
    secrets: inherit # This will pass all repository/organisation secrets to the build workflow
```

### 4. [Dependabot Auto-Merge All PR's with Successful Status Check](./.github/workflows/dependabot-auto-merge-pr.yaml)

This workflow is designed to automatically find and merge Dependabot PRs that have all status checks passing. Unlike the previous Dependabot auto-merge workflow that runs on PR events, this workflow can be scheduled to run periodically to check all open Dependabot PRs.

#### Key Features:

- Works with any number of status checks with any names
- Handles patch, minor, and major version updates differently
- Properly handles cancelled status checks (treats them as failing)
- Skips PRs with no status checks
- Adds appropriate labels to PRs based on update type

#### Inputs:

- `auto_merge_patch_minor` (default: true) - Whether to auto-merge patch and minor updates
- `auto_merge_major` (default: false) - Whether to auto-merge major updates

#### How It Works:

1. Finds all open Dependabot PRs in the repository
2. For each PR:
   - Verifies it's from Dependabot
   - Determines the update type (patch, minor, major) by comparing version numbers
   - Checks if all status checks are passing
   - Auto-merges if conditions are met based on update type and configuration

#### When to Use:

Use this workflow when you want to:
- Automatically merge Dependabot PRs on a schedule rather than on PR creation
- Have more control over which types of updates are auto-merged
- Ensure all CI checks have completed successfully before merging

#### Example Usage:

Create a scheduler workflow in your repository:

```yaml
name: Dependabot Auto-Merge Scheduler

on:
  schedule:
    # Run twice daily at 00:00 and 12:00 UTC
    - cron: '0 0,12 * * *'
  workflow_dispatch:
    # Allow manual triggering

permissions:
  pull-requests: write
  contents: write
  repository-projects: write

jobs:
  auto-merge-dependabot-prs:
    name: Auto-merge Dependabot PRs
    uses: PEXA-AU/pidp-workflows/.github/workflows/dependabot-auto-merge-pr.yaml@main
    with:
      auto_merge_patch_minor: true
      auto_merge_major: false
    secrets: inherit
```

**Note:** Ensure that the `dependabot-auto-merge` and `requires-manual-review` labels exist in your repository before using this workflow.

### 5. [Runtime Image Auto-Patch](./.github/workflows/check-golden-image.yaml)

Automated detection and patching of application runtime images when Docker Hardened Images (DHI) golden images are updated with security patches and improvements.

#### Overview

When Docker updates golden container images (`pexagroup/dhi-eclipse-temurin`, `pexagroup/dhi-node`, `pexagroup/dhi-python`) with security patches, applications using these images need to be rebuilt. This automation:

- **Detects** when golden images are updated by comparing image digests
- **Patches** application runtime images automatically by triggering rebuilds via PR
- **Tracks** golden image versions in GitHub Variables
- **Enabled by default** - No configuration needed unless you want to customize or disable

#### Key Features

- **Automatic detection**: Scheduled checks compare current golden image digest with stored digest
- **PR-based workflow**: Creates PR with automated approvals and auto-merge
- **Customizable schedule**: Default is weekly (Monday 2 AM), but can be adjusted per service
- **Zero manual intervention**: Fully automated from detection to deployment
- **Clean git history**: Uses GitHub Variables for digest tracking, minimal commits

#### Documentation

For complete documentation including setup instructions, architecture details, and FAQ, see:
- [Runtime Image Auto-Patch Guide](./docs/runtime-image-auto-patch.md)
- [Update Golden Image Schedule](https://github.com/PEXA-AU/pidp-templater/blob/main/docs/UPDATE_GOLDEN_IMAGE_SCHEDULE.md) - Self-service schedule updates

