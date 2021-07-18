In this repo the follwing branch structure is used.

```
               dependency
               update path
                |-------|
                             develop path
                     |-----------------------------|

main    ----------------&-------------------------&------
                       /                         /
dev     ---------d---&--------------------------&--------
                  \ / \                        /
vA.B.C             #   #-------------&--------&
                        \           / \      /
issX                     *----*----*   *----*
```

# Legend

`&`: Merge commits

`d`: Commits from dependabot

`#`: Commits to update info.xml

`*`: Normal commits

# Branch description 

## `main`

In `main` there are only merge commits from `dev` if the code was successfully tested there. The merges are only allowed via PRs.

## `dev`

There are two types of commits in `dev`. Only signed commits are allowed here.

The first type are commits from dependabot if there are new versions of dependencies available.

The second type are merge commits from version branches. Since only signed commits are allowed, version branches should merged to `dev` via PRs.

## `vA.B.C`

Version branches ensure that the version of the app (determined by the file info.xml) corresponds to the version of the release.

Version branches can be generated after a commit from dependabot to update the app version with the new dependencies. In this case the branch is quite simple: There is only the update of info.xml and a merge to dev to test the code under the update dependencies. This is the dependancy update path.

If there are code changes of the repo there is a more complex version branch that can (even should) lead to issue branches. This is called the develop path.

The version `A.B.C` is chosen via [semantic versioning](https://semver.org/). So version branches from dependabot updates only changes the part `C`, whereas version branches which comes from the develop path can change all parts of the version tag.

## `issX`

Issue branches are linked to issues of the repo. The resolve enhancement issues or fixes bug issues. `X` is the number of the corresponding issue.

Issue branches should also be merged to version branches via PRs.