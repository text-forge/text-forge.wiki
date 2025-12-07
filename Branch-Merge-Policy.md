# Text Forge Branch Merge Policy

This policy outlines the workflow for merging feature branches into the main repository, ensuring a clean history and a traceable branch graph.

## Goals

- **Maintain a clear and readable history:** Each feature branch results in a single, final commit on its branch, which is then merged into Main.
- **Preserve the branch graph:** Visualize feature development in the Git history.
- **Provide a transparent process for all contributors and maintainers.**

## Contributor Workflow

1. **Create a Pull Request (PR) as a Draft.**
2. **Iteratively update the PR with changes.**
3. **When ready, mark the PR as Ready for Review.**
4. **CodeRabbit validation (title and summary):** Before leaving Draft, ensure CodeRabbit has approved and commented on the PR title and description. The final PR title/description must be endorsed by CodeRabbit.  
5. **Ensure PR description and commits meet the standard commit message policy:** Each commit on the feature branch should be aggregated into a single final commit on that branch before merging.
6. **Rebase the feature branch to produce a clean history on the branch** using an interactive rebase against Main, but ensure the feature branch ends with a single commit:
  ```bash
  git rebase -i Main
  ```
7. **Requester to maintainer:** Request a maintainer to merge the branch.

> [!Note]
> The default integration branch is **Main**.

## Maintainer Merge Process

After the contributor rebases commits and requests a merge, the maintainer merges the feature branch into Main using a merge commit:

```bash
git checkout Main
git merge --no-ff feature-branch
```

This preserves the feature branch history within the branch graph, while ensuring Main has a single final commit per feature.

> [!Important]
> Use `#XXXX: PR Title (contributor)` template for merge commits.

## Optional: Feature Branch Deletion (Contributor)

After merging, contributors may delete the local and remote feature branch:

```bash
git branch -d feature-branch
git push origin --delete feature-branch
```

## Official Text Forge Policy

- Each Pull Request must eventually produce a single, final commit on **Main**.
- Merging requires a merge commit using the `--no-ff` option.

This ensures a clean, navigable history and a clear development path.

## Additional Notes

- The final commit on the feature branch should have a clear, standardized message describing the feature or fix.
- Direct squash merges are acceptable for minor fixes; however, the above policy is mandatory for main features.
- Commit messages should follow your repository’s standard template and any CI checks should pass before merging.  
- CI checks: Only automated checks run by CodeRabbit are considered in the CI review process.

Following this policy helps Text Forge maintain a clean, transparent, and well-structured Git history.

If you’d like, I can tailor this to your repository naming conventions (e.g., Main vs. master, feature branches naming schemes) or convert it to a more compact or more verbose wiki page.