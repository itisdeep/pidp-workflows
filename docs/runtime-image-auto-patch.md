# Runtime Image Auto-Patch

Automated detection and patching of application runtime images when Docker Hardened Images (DHI) golden images are updated with security patches and improvements.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [GitHub Apps](#github-apps)
- [How to Enable Runtime Image Automated Patching](#how-to-enable-runtime-image-automated-patching)
- [FAQ](#faq)

## Overview

When Docker updates our golden container images (`pexagroup/dhi-eclipse-temurin`, `pexagroup/dhi-node`, `pexagroup/dhi-python`) with security patches and improvements, applications using these images as their runtime base need to be rebuilt to incorporate the updates.

This automation:
- **Detects** when golden images are updated by comparing image digests
- **Patches** application runtime images automatically by triggering rebuilds
- **Allows** developers to customize check schedules per service
- **Tracks** golden image versions in GitHub Variables (PIDP_GOLDEN_IMAGE_DIGEST)

The term "runtime image patching" reflects that we're updating the runtime base image that applications run on, incorporating security patches and improvements from the golden images.

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│  1. Scheduled Check (configurable in workflow file)         │
│     Default: Every Monday at 2 AM                           │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  2. Extract Golden Image from Dockerfile                    │
│     FROM pexagroup/dhi-eclipse-temurin:21_pidp              │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  3. Fetch Latest Digest from Docker Hub                     │
│     docker buildx imagetools inspect <image>                │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  4. Compare with Stored Digest                              │
│     GitHub Variable: PIDP_GOLDEN_IMAGE_DIGEST               │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
              ┌──────┴──────┐
              │   Changed?  │
              └──────┬──────┘
                     │
         ┌───────────┴───────────┐
         │                       │
         ▼                       ▼
    ┌────────┐            ┌──────────┐
    │   No   │            │   Yes    │
    │  Skip  │            │ Rebuild  │
    └────────┘            └─────┬────┘
                                │
                                ▼
                    ┌───────────────────────────┐
                    │ 5. Create Branch          │
                    │    runtime-image-         │
                    │    automated-patching     │
                    │ 6. Create Trigger File    │
                    │    .github/runtime-image- │
                    │    patching-trigger       │
                    │ 7. Commit & Push          │
                    └───────────┬───────────────┘
                                │
                                ▼
                    ┌───────────────────────────┐
                    │ 8. Create PR              │
                    │ 9. Provide 2 Approvals    │
                    │ 10. Enable Auto-Merge     │
                    └───────────┬───────────────┘
                                │
                                ▼
                    ┌───────────────────────────┐
                    │ 11. CI Runs on Branch     │
                    │     (Status Checks)       │
                    └───────────┬───────────────┘
                                │
                                ▼
                    ┌───────────────────────────┐
                    │ 12. PR Auto-Merges        │
                    │ (After Status Checks Pass)│
                    └───────────┬───────────────┘
                                │
                                ▼
                    ┌───────────────────────────┐
                    │ 13. CI Runs on Main       │
                    │     Updates GH Variable   │
                    └───────────┬───────────────┘
                                │
                                ▼
                    ┌───────────────────────────┐
                    │ 14. CD Triggered          │
                    │     (deploy.automatic)    │
                    └───────────────────────────┘
```

## Architecture

### Workflow Components

1. **check-golden-image.yaml** (Reusable workflow in pidp-workflows)
   - Validates `runtime.patch.automatic` configuration in pidp.yaml
   - Calls `get-golden-image-digest.yaml` to extract image and fetch digest
   - Compares with stored digest in GitHub Variable
   - Creates PR with trigger file if digest changed
   - Provides 2 automated approvals using GitHub Apps
   - Enables auto-merge on the PR

2. **get-golden-image-digest.yaml** (Reusable workflow in pidp-workflows)
   - Extracts golden image from Dockerfile
   - Fetches latest digest from Docker Hub using `docker buildx imagetools inspect`
   - Returns golden image reference and digest as outputs

3. **update-golden-image-digest.yaml** (Reusable workflow in pidp-workflows)
   - Updates the `PIDP_GOLDEN_IMAGE_DIGEST` GitHub Variable
   - Uses PIDP-CommitPush GitHub App for authentication
   - Called by build workflows after successful builds on main branch

4. **golden-image-check.yaml** (Application-specific workflow)
   - Defines schedule (customizable per service)
   - Calls `check-golden-image.yaml` reusable workflow
   - Provides manual trigger interface via workflow_dispatch

5. **build-*.yaml** (Build workflows: JVM Gradle, Node.js, Python)
   - Calls `get-golden-image-digest.yaml` after successful build (main branch only)
   - Calls `update-golden-image-digest.yaml` to update the stored digest
   - Ensures digest variable stays in sync with actual built image
   - Triggers CD workflow after successful CI completion (controlled by `deploy.automatic` in pidp.yaml)

6. **GitHub Repository Variable** (Digest storage)
   - Stores current golden image digest
   - Variable name: `PIDP_GOLDEN_IMAGE_DIGEST`
   - Updated automatically by CI after successful builds on main branch
   - Used by check workflow to detect golden image updates

7. **.github/runtime-image-patching-trigger** (Trigger file)
   - Dummy file with timestamp
   - Committed in PR to trigger CI/CD pipeline
   - Minimal git noise (only one file per update)

## GitHub Apps

This automation uses three GitHub Apps with specific permissions:

**PIDP-CommitPush**
- Purpose: Commits trigger file, creates PR, and updates GitHub Variable
- Required permissions:
  - Contents: Read & Write
  - Pull Requests: Read & Write
  - Variables: Read & Write (additional permission for updating digest variable)

**PIDP-Auto-Merge**
- Purpose: Provides first approval of the PR
- Required permissions:
  - Contents: Read & Write
  - Pull Requests: Read & Write

**PIDP-Auto-Merge-Alt**
- Purpose: Provides second approval of the PR
- Required permissions:
  - Contents: Read & Write
  - Pull Requests: Read & Write

**Why three separate apps?**

Branch protection rules require 2 approving reviews from different reviewers. GitHub treats each app as a separate reviewer, so we need two distinct apps to provide the required approvals. The third app (PIDP-CommitPush) is used for creating the PR and updating variables, keeping these operations separate from the approval process for better security and audit trail.

## How to Enable Runtime Image Automated Patching

Runtime image auto-patch is **enabled by default**. If not specified in `pidp.yaml`, the configuration defaults to `automatic: true`.

### Prerequisites

- Service uses `pexagroup/dhi-*` golden image
- Working CI/CD pipeline exists

### Setup Overview

1. **Add the golden-image-check workflow file** (~2 minutes) - Use pidp-templater to distribute the workflow, then merge the PR
2. **Modify the schedule of the automation (Optional)** (~1 minute) - Use pidp-templater to customize the schedule, then merge the PR
3. **Configure pidp.yaml (Optional)** (~1 minute) - Explicitly enable or disable the feature if needed
4. **Verify Setup** (~2 minutes) - Test the workflow and confirm it's working

### Step 1: Add the golden-image-check workflow file using pidp-templater

Use the [pidp-templater distribute workflows feature](https://github.com/PEXA-AU/pidp-templater#distribute-workflows-to-pidp-services) to add the workflow file to your service repository, then merge the PR created by this.

This will automatically create a PR in your service repository with the `golden-image-check.yml` workflow file and potentially other workflows (to keep them up-to-date).

### Step 2: Modify the schedule of the automation (Optional)

Use the [pidp-templater update golden image check schedule feature](https://github.com/PEXA-AU/pidp-templater/blob/main/docs/UPDATE_GOLDEN_IMAGE_SCHEDULE.md) to customize the schedule, then merge the PR created by this.

The default schedule is every Monday at 2 AM AEST/3 AM AEDT (Sunday 4 PM UTC).

📚 **[Update Golden Image Schedule Documentation](https://github.com/PEXA-AU/pidp-templater/blob/main/docs/UPDATE_GOLDEN_IMAGE_SCHEDULE.md)**

### Step 3: Configure pidp.yaml (Optional)

Since runtime image auto-patch is enabled by default, you only need to add configuration if you want to:

**Explicitly enable it:**
```yaml
runtime:
  patch:
    automatic: true
```

**Disable it:**
```yaml
runtime:
  patch:
    automatic: false
```

### Step 4: Verify Setup

1. Go to your repository on GitHub
2. Navigate to **Actions** tab
3. Look for "Golden Image Update Check" workflow
4. Click **Run workflow** to test manually
5. After the first successful CI run on main branch:
   - The `PIDP_GOLDEN_IMAGE_DIGEST` variable will be automatically created (if it doesn't exist)
   - Or updated with the actual digest (if it already exists)
6. Verify the variable in **Settings** → **Secrets and variables** → **Actions** → **Variables**

## FAQ

### Q: What are the different scenarios when the workflow runs?

**A:** The workflow handles several scenarios automatically:

**Configuration Check:**
- `runtime.patch.automatic: true` → Proceeds with golden image check
- `runtime.patch.automatic: false` → Skips check entirely
- `runtime.patch.automatic` not set → Defaults to `true`, proceeds with check
- `pidp.yaml` missing → Proceeds with check (assumes manual trigger)

**Digest Comparison:**
- Variable exists + digests match → No action needed (golden image up to date)
- Variable exists + digests differ → Triggers rebuild (golden image updated)
- Variable missing → Triggers rebuild (first-time setup or manual deletion)

**Variable Update (after CI build):**
- Variable exists → Updates it with new digest
- Variable doesn't exist → Creates it automatically with digest
- Other errors → Fails workflow with error message

### Q: Will this rebuild my application on every schedule?

**A:** No. The workflow only triggers a rebuild if the golden image digest has changed. If the golden image is unchanged, the workflow completes without triggering CI/CD.

### Q: Can I disable this temporarily?

**A:** Yes. Set `automatic: false` in your `pidp.yaml`:

```yaml
runtime:
  patch:
    automatic: false
```

Or disable the workflow in GitHub:
1. Go to **Actions** tab
2. Select "PIDP Check Golden Image Updates"
3. Click **⋯** (three dots)
4. Select **Disable workflow**

### Q: Why isn't the schedule in pidp.yaml?

**A:** GitHub Actions does not support dynamic cron schedules from configuration files. The schedule must be defined in the workflow file's `on.schedule.cron` field. To update the schedule, use the self-service workflow in pidp-templater.

📚 **[Update Golden Image Schedule Documentation](https://github.com/PEXA-AU/pidp-templater/blob/main/docs/UPDATE_GOLDEN_IMAGE_SCHEDULE.md)**

### Q: How do I know when a rebuild was triggered?

**A:** Check:
- GitHub Actions workflow runs (CI and CD tabs)
- Git commit history for "chore: trigger runtime image automatic patching" commits
- GitHub Variable value (shows current digest)
- Slack notifications (if configured)
- Argo CD deployment history

After CI completes successfully on main branch, the CD workflow will be triggered automatically (unless `deploy.automatic` is set to `false` in pidp.yaml).

### Q: What happens if the workflow fails?

**A:** The workflow will:
- Log the error in GitHub Actions
- Not update the trigger file
- Not trigger a rebuild
- Retry on the next scheduled run
- GitHub Variable remains unchanged

### Q: How is the digest tracked?

**A:** The digest is stored in a GitHub Repository Variable (`PIDP_GOLDEN_IMAGE_DIGEST`). This keeps git history clean while maintaining accurate tracking. The CI workflow automatically creates (if missing) or updates this variable after every successful build on the main branch.

### Q: How does this interact with Dependabot?

**A:** This is complementary to Dependabot:
- **Dependabot**: Updates Dockerfile FROM statements when new image tags are released
- **Runtime Image Auto-Patch**: Rebuilds when the same tag gets updated (e.g., security patches)

Both should be enabled for comprehensive golden image management.

### Q: Can I customize which CI workflow is triggered?

**A:** The CI workflow is triggered automatically when the PR merges to main. Ensure your `ci.yaml` has `on: push:` configured. The workflow uses a PR-based approach with automated approvals and auto-merge to respect branch protection rules.

After CI completes successfully, the CD workflow will be triggered automatically via `workflow_run` event (unless `deploy.automatic: false` is set in pidp.yaml). This ensures the patched runtime image is deployed to your environments.

### Q: Can I prevent automatic deployment after runtime image patching?

**A:** Yes. Set `deploy.automatic: false` in your `pidp.yaml`:

```yaml
deploy:
  automatic: false
```

This will:
- Still rebuild the application when golden images are updated
- Skip automatic deployment after CI completes
- Allow manual deployment via workflow_dispatch when you're ready

This is useful if you want to control deployment timing or require additional validation before deploying patched images.

### Q: Does this support multi-architecture images?

**A:** Yes. The workflow uses `docker buildx imagetools inspect` which works with multi-arch manifests. The digest represents the entire manifest list across all platforms (amd64, arm64, etc.).

### Q: Why use GitHub Variables instead of a file in git?

**A:** GitHub Variables provide:
- Clean git history (only trigger commits, no digest commits)
- No loop issues (variable updates don't trigger workflows)
- Easy viewing in GitHub UI
- Automatic updates by CI after every build

## Related Documentation

- [PIDP Workflows](../README.md)
- [Docker Hardened Images Customizations](../../pidp-dhi-customisations/README.md)
- [PIDP Validate Action](../../pidp-validate-action/README.md)
- [Runtime Image Auto-Patch Schema Configuration](../../pidp-validate-action/docs/RUNTIME-IMAGE-AUTO-PATCH.md)
