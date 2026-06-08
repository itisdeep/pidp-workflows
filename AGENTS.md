# AGENTS.md

## Project Overview

PIDP Workflows is a collection of reusable GitHub Actions workflows for PEXA applications deployed to EKS (Elastic Kubernetes Service). This repository provides standardized CI/CD workflows for building, testing, scanning, and deploying containerized applications.

**Key Technologies:**

- GitHub Actions (reusable workflows)
- YAML workflow definitions
- Docker/Container builds (multi-arch support)
- AWS ECR (Elastic Container Registry)
- Security scanning (Bridgecrew/Checkov, Prisma/Twistlock)
- Static analysis (SonarQube)
- Semantic versioning

**Repository Type:** Infrastructure/DevOps - contains no application code, only workflow definitions.

## Repository Structure

```
.github/
├── workflows/           # Reusable workflow definitions
│   ├── build-jvm-gradle.yaml       # Kotlin/JVM application builds
│   ├── build-jvm-library-gradle.yaml
│   ├── build-jvm-library-maven.yaml
│   ├── build-node.yaml             # Node.js builds
│   ├── build-python.yaml           # Python/Lambda builds
│   ├── build-external-artifact.yaml
│   ├── dependabot-auto-merge.yaml  # Dependabot automation
│   ├── dependabot-auto-merge-pr.yaml
│   ├── service-cd.yaml             # Continuous deployment
│   ├── service-deploy.yaml
│   └── release.yaml                # Release automation
├── prompts/             # AI assistant prompts
├── actionlint.yaml      # Workflow linting config
├── dependabot.yml       # Dependabot configuration
├── release.yml          # Release changelog config
├── CODEOWNERS           # Code ownership
└── pull_request_template.md
docs/
└── workflow-diagrams.md # Mermaid diagrams of workflows
```

## Development Workflow

### Working with Workflows

1. All workflow files are located in `.github/workflows/`
2. Workflows use `workflow_call` trigger for reusability
3. Each workflow defines inputs, outputs, and secrets it requires
4. Workflows run on self-hosted runners with label `build` or `deploy`

### Making Changes

1. Clone the repository
2. Create a feature branch from `main`
3. Edit workflow YAML files in `.github/workflows/`
4. Validate syntax using actionlint (see Testing section)
5. Submit a pull request

### Version Management

- Current version tracked in `version.txt` (currently v4.0)
- Releases are created automatically on merge to `main`
- Semantic versioning with `v` prefix (e.g., `v4.0`)
- Major and minor version tags are maintained (e.g., `v4`, `v4.0`)

## Testing Instructions

### Validate Workflow Syntax

Use [actionlint](https://github.com/rhysd/actionlint) to validate workflow files:

```bash
# Install actionlint (macOS)
brew install actionlint

# Validate all workflows
actionlint

# Validate specific workflow
actionlint .github/workflows/build-jvm-gradle.yaml
```

The repository includes `.github/actionlint.yaml` configuration for self-hosted runner labels.

### Manual Testing

Since these are reusable workflows, they must be tested by:

1. Creating a test repository that calls the workflow
2. Using the branch reference: `PEXA-AU/pidp-workflows/.github/workflows/<workflow>.yaml@<branch>`
3. Running the calling workflow and verifying results

### Workflow Validation Checklist

- [ ] YAML syntax is valid
- [ ] All required inputs have defaults or are documented
- [ ] Secrets are properly referenced (not hardcoded)
- [ ] Job dependencies (`needs`) are correctly configured
- [ ] Outputs are properly defined and passed between jobs
- [ ] Runner labels match available self-hosted runners

## Code Style Guidelines

### YAML Formatting

- Use 2-space indentation
- Use double quotes for strings containing variables or special characters
- Use single quotes for simple strings
- Add comments for complex logic or non-obvious configurations

### Workflow Naming Conventions

- File names: lowercase with hyphens (e.g., `build-jvm-gradle.yaml`)
- Workflow names: Title case with "PIDP" prefix (e.g., `PIDP Build JVM Gradle Reusable Workflow`)
- Job names: Descriptive, title case (e.g., `Build, test and scan application`)
- Step names: Descriptive action phrases (e.g., `Checkout Repo`, `Run SonarQube scan`)

### Input/Output Conventions

```yaml
inputs:
  ecr-registry:
    type: string
    description: "Clear description of the input"
    default: "default-value-if-applicable"
```

### Secrets Handling

- Never hardcode secrets in workflows
- Use `secrets: inherit` in calling workflows
- Reference organization secrets via `${{ secrets.SECRET_NAME }}`
- Reference variables via `${{ vars.VARIABLE_NAME }}`

## Available Workflows

### Build Workflows

| Workflow                         | Purpose                                    |
| -------------------------------- | ------------------------------------------ |
| `build-jvm-gradle.yaml`          | Build Kotlin/JVM applications with Gradle  |
| `build-jvm-library-gradle.yaml`  | Build and publish JVM libraries (Gradle)   |
| `build-jvm-library-maven.yaml`   | Build and publish JVM libraries (Maven)    |
| `build-node.yaml`                | Build Node.js applications                 |
| `build-python.yaml`              | Build Python Lambda applications           |
| `build-external-artifact.yaml`   | Build external artifacts                   |

### Deployment Workflows

| Workflow              | Purpose                          |
| --------------------- | -------------------------------- |
| `service-cd.yaml`     | Continuous deployment pipeline   |
| `service-deploy.yaml` | Service deployment to EKS        |

### Utility Workflows

| Workflow                        | Purpose                              |
| ------------------------------- | ------------------------------------ |
| `dependabot-auto-merge.yaml`    | Auto-merge Dependabot PRs on events  |
| `dependabot-auto-merge-pr.yaml` | Scheduled Dependabot PR auto-merge   |
| `release.yaml`                  | Automated semantic versioning        |

## Pull Request Guidelines

### Title Format

Use PR type prefix: `[Type] Brief description`

Types: Feature, Bug Fix, Documentation, Refactor, CI, Chore

### Required Checks

- Ensure actionlint passes: `actionlint`
- Verify workflow syntax is valid
- Test workflow changes in a consuming repository if possible

### PR Template Checklist

The repository includes a PR template at `.github/pull_request_template.md` with:

- PR type selection
- Description section
- Related tickets/documents
- Test confirmation

### Code Ownership

All files are owned by `@PEXA-AU/platform-engineering` (see `.github/CODEOWNERS`).

## Common Workflow Patterns

### Calling a Reusable Workflow

```yaml
jobs:
  build:
    uses: PEXA-AU/pidp-workflows/.github/workflows/build-jvm-gradle.yaml@v4
    secrets: inherit
    with:
      push-image: true
```

### Standard Job Dependencies

```yaml
jobs:
  validation:
    # Runs first - validates configuration
  build:
    needs: [validation]
    # Depends on validation output
  push:
    needs: [validation, build, integrationTest]
    # Runs after all checks pass
```

### Multi-Architecture Builds

Workflows build multi-arch images (linux/amd64, linux/arm64) except for Lambda which uses arm64 only.

## Debugging and Troubleshooting

### Common Issues

1. **Workflow not triggering**: Verify `workflow_call` inputs match what caller provides
2. **Secret not found**: Ensure `secrets: inherit` is set in calling workflow
3. **Runner not available**: Check runner labels match (`build`, `deploy`, `non-prod`)
4. **ECR push fails**: Verify IAM role permissions and ECR registry URL

### Viewing Workflow Runs

- Check the Actions tab in consuming repositories
- Review job logs for detailed step output
- Use `${{ toJson(needs.job.outputs) }}` to debug outputs

### Self-Hosted Runner Labels

- `build` - For build jobs
- `deploy` - For deployment jobs
- `non-prod` - For non-production environments

## Release Process

1. Merge changes to `main` branch
2. Release workflow automatically runs
3. Version is generated from `version.txt` base + commit history
4. GitHub release is created with changelog
5. Version tags are updated (`vX`, `vX.Y`, `vX.Y.Z`)

### Changelog Categories

Releases categorize changes by labels:

- **Breaking Changes**: `Semver-Major`, `breaking-change`
- **New Features**: `Semver-Minor`, `enhancement`
- **Other Changes**: Everything else

## Additional Resources

- [Workflow Diagrams](docs/workflow-diagrams.md) - Visual representations of workflow flows
- [Contributing Guide](CONTRIBUTING.md) - Guidelines for contributing
- [Code of Conduct](CODE_OF_CONDUCT.md) - Community standards
