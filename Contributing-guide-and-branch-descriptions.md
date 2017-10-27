## Contributing How-To
When you want to contribute a feature or a bug fix to `aiida_core` follow this checklist:
1. Make sure your bug fix or feature has a **corresponding GitHub issue**. [If this is not the case, be sure to open one first](https://github.com/aiidateam/aiida_core/issues)
2. Determine if it is a **bug fix or a feature**. Bug fixes should go into the next patch release and features should go into develop. If you are not sure where to put it, choose the patch release. _Example_: if the current version is `v0.9.1`, bug fixes should go in the `release_v0.9.2` patch release branch and features go in the `develop` branch.
3. **Check out** the correct branch locally:
```
    git checkout release_vX.Y.Z
    git pull origin release_vX.Y.Z
```
4. Create a **new issue branch**. Be sure to follow the naming convention: the branch name starts with `issue` followed by the corresponding issue number `XXX` and a short descriptive name of the issue, all separated by underscores.
```
    git checkout -b issue_XXX_short_description_of_issue
```
5. Add your changes and **commit** them to your issue branch.
6. When all commits are in place, **push** your local branch to your fork
```
    git push fork issue_XXX_short_description_of_issue
```
7. Create a **pull request** on GitHub from the branch in your fork to the correct release branch of `aiidateam/aiida_core`

## Branch descriptions
* **master**: this contains the latest stable release. This is the branch that users should use.

* **develop**: the main development branch.  Pull requests from forks/branches should be made into this branch which will be checked by Travis-CI as a condition of merging.

* **release_v0.10.0rc2**: the next release will be `v0.10.0` and this is the current release candidate

* **workflows**: updating workflows engine to use plumpy and apricotpy