**Only open PRs that merge to dev. PRs will be refused and closed if they merge to a different branch!**

In this repo the following branch structure is used.

```
main  --------------------------------------&-------------&----
                                           /             /
dev   ----X-------------X---X--------X----#--------X----#------
           \           / \ / \      /      \      /
            *----*----*   *   *----*        *----*
              issue (issX) or dependabot branches
```

# Legend

`*`: Normal commits

`X`: Merge commits via PR (Squash issue branches and merge)

`#`: App version update commit via Github Actions

`&`: Merge dev into main via fast-forward after app version update

# Branch description 

## main

The [release-cycle](https://github.com/patrick1990/postmag-nc/blob/main/.github/workflows/release-cycle.yml) Github Action workflow runs the app tests. On success it updates the [changelog](https://github.com/patrick1990/postmag-nc/blob/main/CHANGELOG.md) and app version in [appinfo/info.xml](https://github.com/patrick1990/postmag-nc/blob/main/appinfo/info.xml) automatically and merges `dev` into `main` via fast-forward.

This way there is only successful tested code in `main`.

**Commits to main are only allowed via the release-cycle workflow!**

The app version update follows [semantic versioning](https://semver.org/).

## dev

`dev` holds the current development status. Direct commits are not allowed, only commits via PRs are feasible.

## issue (issX) or dependabot branches

Dependabot and issue branches are derived from `dev`. Rebasing can be used to avoid complex histories like parallel issue branches.

Issue branches should be named like the following format to connect the branch to the issue in the Github issue tracker:

```
iss<number of issue>
```
### PRs to dev

Dependabot and issue branches are merged into `dev` via a PR. The Github Action workflow [run-app-tests](https://github.com/patrick1990/postmag-nc/blob/main/.github/workflows/run-app-tests.yml) run the app tests on PRs to avoid merging of broken code.

The PRs have to be labeled at least with one of the labels configured in [semantic_labels.json](https://github.com/patrick1990/postmag-nc/blob/main/.github/config/semantic_labels.json). The labels enable the release-cycle workflow to automatically update the app version based on semantic versioning.

|label|description|
|-----|-----------|
|dependencies|Dependency updates via Dependabot.|
|bug|The PR fixes a bug.|
|feature|New feature compatible to the current api.|
|major|Major new feature (for instance incompatible api changes).|

Before the branches are merged they should be squashed. The commit titles should be of the following format (This is the default format of commit titles if one squashes and merges a PR via Github.):

```
<some message that describes the feature> (#<number of the PR>)
```