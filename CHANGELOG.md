# actions-ecr

## 2.1.0

### Minor Changes

- 76626e5: Adding flag to suppress pr comments to reduce comment spam

## 2.0.0

### Major Changes

- a8601be: ### What the change is:
  Updates the push action to tag images with `latest`, or `latest-PR-<PR_NUMBER>` for pull requests, and removes the `branch-<BRANCH_NAME>` and `lifecycle-<BRANCH_NAME>-<BUILD_NUMBER>` tags. The PR comment now references latest instead of branch name. Also fixes a type in the dryRun input parameter.
  
  ### Why the change was made:
  This change was made to avoid tagging images with `branch-main` when a PR is raised from the `main` branch into a feature branch currently behind `main`. It also simplifies the tagging by removing no longer needed tags such as `lifecycle-...`.
  
  ### How a consumer should update their code
  They should remove any reference to tags that will no longer be supported and instead use the `latest` tag if they want to pull the most recently created image for the `main` branch (or any other default branch). They will also need to change the `dryRyn` parameter to `dryRun`.

### Patch Changes

- 9aa12c0: Add a `dryRun` option to guardian/actions-ecr/push, allowing you to test the action before commiting to publishing images to ECR.

## 1.1.0

### Minor Changes

- b790e0e: Add app of pushed image to PR comment header.

## 1.0.3

### Patch Changes

- 5b180d7: - Enable retries for GitHub API REST invocations. Retry 3 times before giving up.
  - Make sure that the ``actions/github-script@`` action does not fail when a comment fails to post in the PR, but instead logs the error and continues the workflow.

## 1.0.2

### Patch Changes

- 9384e5b: Return the top-level image index digest after pushing a multi-architecture image.

## 1.0.1

### Patch Changes

- 3e8ab3f: Correctly observe `githubRepository` input.

## 1.0.0

### Major Changes

- 2b4b0f0: Rename `appName` input to `app`.
- 7a64ea5: Make `appName` a required input.
  
  Previously, `appName` was optional and defaulted to the GitHub repository name.
  Setting `appName` as required makes it explicit which image is being pushed/pulled.
- 51a3cfc: Rename `guardian/actions-ecr` to `guardian/actions-ecr/push`.
  
  Please update your GitHub workflows:
  
  ```yaml
  # Before
  - uses: guardian/actions-publish-image@v0.0.13
    with:
      roleArn: ${{ secrets.GU_ARTIFACTS_ROLE_ARN }}
      githubToken: ${{ secrets.GITHUB_TOKEN }}
  
  # Now
  - uses: guardian/actions-ecr/push@v1.0.0
    with:
      roleArn: ${{ secrets.GU_ARTIFACTS_ROLE_ARN }}
      githubToken: ${{ secrets.GITHUB_TOKEN }}
  ```

### Minor Changes

- 974780d: Add Action to pull image from AWS ECR.

## 0.0.13

### Patch Changes

- 43eb054: Another test release following major version bump of changesets dependencies.

## 0.0.12

### Patch Changes

- 5b1e4fa: Test release following major version bump of changesets dependencies.

## 0.0.11

### Patch Changes

- cb32ffa: Test release following major version bump of changesets dependencies.

## 0.0.10

### Patch Changes

- 7d126ce: Initial release with changesets.
