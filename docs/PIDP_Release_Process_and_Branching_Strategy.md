# PIDP Release Process and GitHub Branching Strategy

## Table of Contents

- [Overview](#overview)
- [Benefits of Trunk-Based Development](#benefits-of-trunk-based-development)
  - [Continuous Integration](#continuous-integration)
  - [Faster Delivery](#faster-delivery)
  - [Feature Toggles with Unleash](#feature-toggles-with-unleash)
  - [Best Practices for Feature Toggles](#best-practices-for-feature-toggles)
- [Developer Journey Visualizations](#developer-journey-visualizations)
  - [Normal Feature Development & Bug Fixes](#1-normal-feature-development--bug-fixes)
  - [Rollback to Previous Release](#2-rollback-to-previous-release)
  - [Hotfix Application](#3-hotfix-application)
- [Branching Strategy](#branching-strategy)
  - [Main Branch](#main-branch-main)
  - [Feature Branches](#feature-branches-feature)
  - [Hotfix Branches](#hotfix-branches-hotfix)
- [Release Process](#release-process)
  - [Feature Development](#feature-development)
  - [Hotfix Development](#hotfix-development)
- [Deployment Environments](#deployment-environments)
  - [Golden Path](#golden-path)
  - [Manual Deployments](#manual-deployments)
- [Environment Protections](#environment-protections)
  - [GitHub Environment Approvals](#github-environment-approvals)
  - [Environment Reviewer Configuration](#environment-reviewer-configuration)
  - [Branch Protection Rules](#branch-protection-rules)
- [Deployment Workflows](#deployment-workflows)
  - [Feature Branch Deployment (Dev Only)](#feature-branch-deployment-dev-only)
  - [Hotfix Branch Deployment (Full Golden Path)](#hotfix-branch-deployment-full-golden-path)
  - [Rollback Process](#rollback-process)
- [Automatic Tagging](#automatic-tagging)
  - [Tag Usage](#tag-usage)
- [Best Practices](#best-practices)
  - [Pull Requests](#pull-requests)
  - [Commit Messages](#commit-messages)
  - [Branch Management](#branch-management)
  - [Deployment](#deployment)

## Overview

PIDP uses a trunk-based development model with the `main` branch as the single source of truth. All code must flow through `main` to reach production environments.

## Benefits of Trunk-Based Development

### Continuous Integration
- **Frequent Integration**: Small, frequent commits reduce merge conflicts and integration issues
- **Early Feedback**: Issues are detected quickly through automated testing on every commit
- **Reduced Risk**: Smaller changes are easier to review, test, and rollback if needed

### Faster Delivery
- **Streamlined Process**: Single branch eliminates complex branching strategies and merge overhead
- **Rapid Deployment**: Changes flow through the golden path automatically from main
- **Quick Hotfixes**: Emergency fixes can be deployed immediately without complex branch management

### Feature Toggles with Unleash
- **Safe Deployments**: Deploy code to production with features disabled until ready
- **Gradual Rollouts**: Enable features for specific users, environments, or percentages
- **Instant Rollback**: Disable problematic features immediately without code deployment
- **A/B Testing**: Test different feature variations in production safely
- **Decoupled Releases**: Separate code deployment from feature activation
- **Deployment vs Release**: Deploy code frequently while controlling when features are released to users

### Best Practices for Feature Toggles
- Use Unleash for all new features that aren't ready for immediate production use
- Keep toggle logic simple and avoid nested conditions
- Remove toggles promptly after feature stabilization
- Document toggle purposes and cleanup schedules
- Test both enabled and disabled states in your test suites

## Developer Journey Visualizations

### 1. Normal Feature Development & Bug Fixes

```
Developer Workflow:
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Feature Development Journey                        │
└─────────────────────────────────────────────────────────────────────────────┘

Step 1: Create Feature Branch
main ──────●──────●──────●──────●
           │
           └─ feature/JIRA-123-new-login ──●──●──●
                                  │  │  │
                                  │  │  └─ commits
                                  │  └─ commits  
                                  └─ commits

Step 2: Deploy to Dev for Testing (Optional)
feature/JIRA-123-new-login ──●──●──●
                                  │
                                  └─ Manual Deploy ──► [DEV] ✓

Step 3: Create Pull Request & Merge
feature/JIRA-123-new-login ──●──●──●
                                  │
                                  └─ PR ──► main ──●─ (new commit)
                                            │
                                            └─ Auto Tag: 1.2.5

Step 4: Golden Path Deployment (Automatic)
main ──●─ 1.2.5
       │
       ├─ Auto Deploy ──► [DEV] ✓
       │
       ├─ Auto Deploy ──► [INT] ✓
       │
       ├─ Auto Deploy ──► [STG] ✓
       │
       └─ Auto Deploy ──► [PRD] ✓
```

### 2. Rollback to Previous Release

```
Rollback Scenario:
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Rollback Journey                                 │
└─────────────────────────────────────────────────────────────────────────────┘

Current State (Issue Detected):
main ──●─ 1.2.3 ──●─ 1.2.4 ──●─ 1.2.5 (problematic)
       │           │           │
       │           │           └─ [PRD] ✗ (issues detected)
       │           │
       │           └─ [PRD] ✓ (last known good)
       │
       └─ [PRD] ✓ (stable)

Rollback Process:
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. Identify Issue                                                           │
│    └─ Monitor alerts show problems in PRD                                   │
│                                                                             │
│ 2. Find Last Known Good Tag                                                 │
│    └─ git tag --sort=-version:refname                                       │
│    └─ Identify: 1.2.4                                                       │
│                                                                             │
│ 3. Trigger Rollback Deployment                                              │
│    └─ GitHub Actions → "PIDP CD Application" Workflow                       │
│    └─ Input tag: 1.2.4                                                      │
│    └─ Deploys through golden path: Dev → Int → Stg → Prd                    │
│                                                                             │
│ 4. Verify Rollback                                                          │
│    └─ [PRD] ✓ (restored to 1.2.4)                                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3. Hotfix Application

```
Hotfix Emergency Workflow:
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Hotfix Journey                                   │
└─────────────────────────────────────────────────────────────────────────────┘

Step 1: Critical Issue Detected in Production
main ──────●──────●─ 1.2.5
                   │
                   └─ [PRD] ✗ (critical bug)

Step 2: Create Hotfix Branch
main ──────●──────●─ v1.2.5
           │
           └─ hotfix/JIRA-456-payment-gateway-fix ──●──●
                                           │  │
                                           │  └─ critical fix
                                           └─ initial commit

Step 3: Test in Dev Environment (Optional)
hotfix/JIRA-456-payment-gateway-fix ──●──●
                                          │
                                          └─ Manual Deploy ──► [DEV] ✓

Step 4: Emergency Deployment (Full Golden Path)
hotfix/JIRA-456-payment-gateway-fix ──●──●
                                          │
                                          └─ Manual Deploy ──► Dev → Int → Stg → Prd ✓

Step 5: Merge Back to Main
hotfix/JIRA-456-payment-gateway-fix ──●──●
                                          │
                                          └─ PR ──► main ──●─ 1.2.6
                                                 │
                                                 └─ Auto Tag Created

Final State:
main ──●─ 1.2.5 ──●─ 1.2.6 (hotfix merged)
       │           │
       │           └─ [PRD] ✓ (hotfix applied)
       │
       └─ [PRD] ✗ → ✓ (issue resolved)
```

## Branch Flow Diagram

```
PIDP Branching Strategy Overview:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  feature/JIRA-456-login-ui ──●──●──●──┐                                     │
│                                      │                                      │
│  feature/JIRA-789-api-auth ──●──●────┤                                      │
│                              │                                              │
│  main ──●──●──●──●──●──●──●──●──●──●──●                                     │
│         │  │  │  │  │  │  │  │  │  │  │                                     │
│         │  │  │  │  │  │  │  │  │  │  └─ 1.2.8                              │
│         │  │  │  │  │  │  │  │  │  └─ 1.2.7                                 │
│         │  │  │  │  │  │  │  │  └─ 1.2.6 (hotfix)                           │
│         │  │  │  │  │  │  │  └─ 1.2.5                                       │
│         │  │  │  │  │  │  └─ 1.2.4                                          │
│         │  │  │  │  │  └─ 1.2.3                                             │
│         │  │  │  │  └─ 1.2.2                                                │
│         │  │  │  └─ 1.2.1                                                   │
│         │  │  └─ 1.2.0                                                      │
│         │  └─ 1.1.9                                                         │
│         └─ 1.1.8                                                            │
│                              │                                              │
│  hotfix/critical-fix ────────┴──●──●                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

Environment Flow:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  feature/* (manual) ──┐                                                     │
│  hotfix/* (manual) ───┤                                                     │
│  tag (manual) ────────┤                                                     │
│                       │                                                     │
│                       ▼                                                     │
│                    [DEV] ──→ [INT] ──→ [STG] ──→ [PRD]                      │
│                       ▲                                                     │
│                       │                                                     │
│                    main (automatic golden path)                             │
│                                                                             │
│  Notes:                                                                     │
│  • feature/* stops at DEV                                                   │
│  • hotfix/* continues through full golden path                              │
│  • tag continues through full golden path                                   │
│  • main automatically deploys through full golden path                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Branching Strategy

### Main Branch (`main`)
- **Purpose**: Production-ready trunk branch
- **State**: Must be deployable at all times
- **Protection**: Merge restrictions enforced via pull requests
- **Deployment**: Automatic deployment through golden path (Dev → Int → Stg → Prd)

### Feature Branches (`feature/...`)
- **Purpose**: New features and enhancements
- **Source**: Created from `main`
- **Deployment**: Manual deployment to Dev environment only
- **Restrictions**: Cannot deploy to Int, Stg, or Prd environments
- **Lifecycle**: Merged back to `main` via PR, then deleted

### Hotfix Branches (`hotfix/...`)
- **Purpose**: Critical production fixes
- **Source**: Created from `main` or any tag on `main`
- **Deployment**: Manual deployment through full golden path (Dev → Int → Stg → Prd)
- **Benefit**: Deploy fixes immediately without merging to main first, then merge back later
- **Lifecycle**: Merged back to `main` via PR after deployment, then deleted

## Release Process

### 1. Development Workflow

#### Feature Development
```bash
# Create feature branch from main
git checkout main
git pull origin main
git checkout -b feature/JIRA-123-new-functionality

# Develop and commit changes
git add .
git commit -m "JIRA-123: add new functionality"
git push origin feature/JIRA-123-new-functionality
```

#### Hotfix Development
```bash
# Create hotfix branch from specific tag
git checkout main
git pull origin main
git checkout -b hotfix/JIRA-456-critical-bug-fix 1.2.4

# Develop and commit fix
git add .
git commit -m "JIRA-456: resolve critical production issue"
git push origin hotfix/JIRA-456-critical-bug-fix
```

### 2. Pull Request Requirements

All merges to `main` require:
- ✅ Successful build
- ✅ Unit tests passed
- ✅ Peer code reviews (minimum required reviewers)
- ✅ Security scans passed
- ✅ Code quality scans passed
- ✅ All CI checks green

### 3. Deployment Environments

#### Golden Path (Automatic from `main`)
```
main → Dev → Int → Stg → Prd
```

#### Manual Deployments
- **Feature branches**: Manually triggered via "PIDP CD Application" workflow, automatically deploy to Dev environment only
- **Hotfix branches**: Manually triggered via "PIDP CD Application" workflow, automatically deploy through full golden path (Dev → Int → Stg → Prd)

### 4. Artifact Management

#### Automatic Tagging
- Each commit to `main` triggers CI build
- Successful builds create artifacts
- Tags are generated from `version.txt` file in repository root
- `version.txt` contains major.minor version (e.g., `1.2`)
- Patch version is automatically incremented for each build
- Corresponding tags created automatically (e.g., `1.2.3`, `1.2.4`)

#### Tag Usage
```bash
# View available tags
git tag --sort=-version:refname

# Deploy specific version
# Use "PIDP CD Application" workflow with tag reference
```

## Environment Protections

### GitHub Environment Approvals
- PIDP services automatically have `stg` and `prd` GitHub environments created with required reviewers
- Environment protections require manual approvals before deployment to protected environments
- Deployments to protected environments will pause and wait for approval from designated reviewers

### Environment Reviewer Configuration
Environment reviewers are managed through the [Foundation repository](https://github.com/PEXA-AU/Foundation#github-environments-for-pidp-services):
- **Default**: Owning team (based on config folder name) is set as reviewer
- **Custom reviewers**: Can be configured using `environment_reviewers`, `stg_reviewers`, or `prd_reviewers` properties
- **Reviewer priority**: Per-environment overrides → `environment_reviewers` → owning team

### Branch Protection Rules
Branch protection rules are also managed through the [Foundation repository](https://github.com/PEXA-AU/Foundation#how-to-add-branch-protection):
- Controls who can merge to protected branches
- Enforces minimum review requirements
- Manages branch protection policies across repositories

## Deployment Workflows

### Feature Branch Deployment (Dev Only)
1. Navigate to GitHub Actions
2. Select "PIDP CD Application" workflow
3. Choose feature branch
4. Trigger manual deployment (automatically stops at Dev environment)

### Hotfix Branch Deployment (Full Golden Path)
1. Navigate to GitHub Actions
2. Select "PIDP CD Application" workflow
3. Choose hotfix branch
4. Trigger manual deployment (automatically deploys through Dev → Int → Stg → Prd)

### Rollback Process
1. Identify last known good tag from `main`
2. Use "PIDP CD Application" workflow
3. Input tag name (deploys through full golden path)

## Best Practices

### Branch Naming
- Features: `feature/JIRA-123-add-user-authentication`
- Hotfixes: `hotfix/JIRA-456-fix-payment-gateway`

### Commit Messages
Use JIRA ticket ID prefix:
- `JIRA-123: add user authentication feature`
- `JIRA-456: resolve payment gateway timeout`
- `JIRA-789: update API documentation`
- `JIRA-101: refactor database connection logic`
- `JIRA-202: add unit tests for user service`

### Main Branch Protection
- Direct pushes to `main` are prohibited
- All changes must go through pull requests
- Maintain clean, linear history when possible

### Environment Promotion
- Code flows through golden path automatically from `main`
- Use hotfix branches for emergency production deployments
- Monitor deployment pipeline for any failures
