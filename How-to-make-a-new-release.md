# Creating a new release

In the following, we assume that the latest release was `v0.8.1`.
Furthermore, we assume the following naming conventions for remotes:

* `origin`: remote pointing to `aiidateam/aiida-core`
* `fork`: remote pointing to personal fork, e.g. `sphuber/aiida_core`

Check how your remotes are configured with `git remote -v`


## Branching strategy
As of v2.0, we have a very simple branching strategy.
The main branch is called `main` and all development happens directly on that branch through pull requests.


## Procedure

Creating a new release consists of the following steps:

1. [Deciding the type of release](#1-deciding-the-type-of-release)
1. [Creating the release branch](#2-creating-the-release-branch)
1. [Cherry-picking commits](#3-cherry-picking-commits)
1. [Adding the release commit](#4-adding-the-release-commit)
1. [Merging main into release branch](#5-merging-main-into-release-branch)
1. [Create and merge pull request](#7-create-and-merge-pull-request)
1. [Creating the tag and release](#7-creating-the-tag-and-release)
1. [Communication and dependent packages](#8-communication-and-dependent-packages)

### 1. Deciding the type of release
We use [semantic versioning](https://semver.org/), i.e. version labels have the form `v<major>.<minor>.<patch>`

* Major release: `v0.8.1` to `v1.0.0`, bug fixes and new features that break backwards compatibility
* Minor release: `v0.8.1` to `v0.9.0`, bug fixes and new features that maintain backwards compatibility
* Patch release: `v0.8.1` to `v0.8.2`, only bug fixes

### 2. Creating the release branch
The exact release procedure depends on what type of release needs to be created and the current state of `main`.

* Major release: in this case, the current state of `main` likely represents the state of the code to be released.
  The branch can be created directly from the `HEAD` of `main`:

        git checkout origin/main -b release/1.0.0

* Minor release: if the state of `main` does not contain any breaking changes that should require a major version increase, the branch can be created directly from the `HEAD` of `main`:

        git checkout origin/main -b release/1.0.0

  If `main` contains changes that should not be released, the release branch should instead be created from the latest relevant release:

        git checkout tags/v0.8.1 -b release/0.9.0

  Now the commits that should be released should be [cherry-picked](#cherry-picking-commits) from `main` onto the release branch.

* Patch release: if the state of `main` does not contain any breaking changes that should require a major version increase, or include features that would require a minor version, the branch can be created directly from the `HEAD` of `main`:

        git checkout origin/main -b release/1.0.0

  If `main` contains changes that should not be released, the release branch should instead be created from the latest relevant release:

        git checkout tags/v0.8.1 -b release/0.8.2

  Now the commits that should be released should be [cherry-picked](#cherry-picking-commits) from `main` onto the release branch.

### 3. Cherry-picking commits

If the release cannot be made directly off of `main` because it contains commits that should not be released, the commits that are to be released should be cherry-picked onto the release branch.
This is done using the `git cherry-pick` command.
Find the hashes of all commits that are to be released and apply the following procedure for each of them on the release branch:

1. `git cherry-pick <HASH>`
1. `git commit --amend` and add `"Cherry-pick: <HASH>"` to the end of the commit message

Once done, you can check with `git log` that all relevant commits have now been added to the release branch.

### 4. Adding the release commit

The final commit on the release branch should be the release commit.
This should contain the following changes:

* Update the `__version__` attribute in `aiida/__init__.py` to the correct release version
* Update `CHANGELOG.md` with the changes.
  For small releases this can simply be a list of the added commits, divided in relevant categories.
  Usually using the commit title suffices, but try to add additional clarification where useful.
  For larger releases, an initial summary or more high-level descriptions can be useful.
  **Tip**: To automatically obtain the summaries of the included commits to include in the updated the `CHANGELOG.md`, you can use a bash function:
  ```shell
  git log --pretty="- %s [[%h]]([https://github.com/$1/commit/%H)"](https://github.com/$1/commit/%H)%22) $(git describe --tags --abbrev=0)..HEAD
  ```
* Update the `AUTHORS.txt` if there were new contributors.

When the changes are complete, commit the changes using the title `Release v0.8.2`.
Then push the release branch to the `origin` remote

### 5. Merging `main` into release branch

The `main` branch should now be merged into the release branch, to make sure it is up to date and there are no merge conflicts.
To do so, checkout the release branch and run:

    git merge main

Resolve any merge conflicts, which should at least include the change of the version number, stored in the `__version__` attribute of `aiida/__init__.py`.
You should keep the most recent version number, which is not the one that corresponds to the most recent release in time, but the highest version number.
For example, if you have `v2.1.0` and `v2.0.256`, one should keep `v2.1.0` even if `v2.0.256` has a later release date.
Make sure to add the `.post0` suffix to the version number in the merge commit.
See [this comment section](#post-release-suffix) for details on why this is necessary.

The version should look like the following

    __version__ = 'v2.1.0.post0'

### 6. Create and merge pull request

Once the release branch is ready, create a pull request on Github to merge the release branch into main.
Once the PR has been reviewed and approved, it should be merged using a **merge commit**.
It is **crucial** that the branch is **not rebased nor squashed**.

### 7. Creating the tag and release

Determine the hash of the release commit (the one created in step [4. Adding the merge commit](#4-adding-the-merge-commit), not the merge commit) and create a tag for it:

    git tag -a v0.8.2 <HASH> -m 'Release `v0.8.2`'

Push the tag to the remote:

    git push --tags

The creation of the tag should automatically trigger the `release.yml` workflow.
This will run the tests and, if successful, will deploy the code to PyPI.

If the tag corresponds to the most recent version, we also want to make a "release" through the [Github interface](https://github.com/aiidateam/aiida-core/releases/new).
For "Choose a tag" type the new version number.
The release title should be set to `AiiDA v0.8.2` and the body can be set to:

    See [CHANGELOG.md](https://github.com/aiidateam/aiida-core/blob/v0.8.2/CHANGELOG.md) 

### 8. Communication and dependent packages

1. Announcements 
   * [AiiDA website](https://github.com/aiidateam/aiida-website)
   * [Mailing list](https://groups.google.com/g/aiidausers/)
   * Facebook
   * Twitter
1. Dependent packages
    * [`aiida-core-feedstock`](https://github.com/conda-forge/aiida-core-feedstock): a PR should automatically be created.


## Comments

### Post release suffix
We have adopted the policy to always use the `.post0` suffix for the `__version__` attribute in `aiida/__init__.py` on the `main` branch.
This will warn users that are (accidentally) running of the `main` branch in order to prevent they perform production runs with a non-released version:
```
Warning: You are currently using a post release development version of AiiDA: 2.0.0.post0
Warning: Be aware that this is not recommended for production and is not officially supported.
Warning: Databases used with this version may not be compatible with future releases of AiiDA
Warning: as you might not be able to automatically migrate your data.
```
This works because every time [`Manager.load_profile`](https://github.com/aiidateam/aiida-core/blob/8fa2d4e1744715a27d0b34285094861b62196ad8/aiida/manage/manager.py#L96) is called, it calls [`Manager.check_version`](https://github.com/aiidateam/aiida-core/blob/8fa2d4e1744715a27d0b34285094861b62196ad8/aiida/manage/manager.py#L448) which checks the version attribute of the current installation, and if it is a post-release (i.e. the version attribute has the post release qualifier), the warning is displayed.
The choice for using the post-release identifier is a bit arbitrary, but we chose it because it is [PEP440](https://peps.python.org/pep-0440/) compliant which allow us to reliably use the version parsing functionality of the [`packaging` library](https://packaging.pypa.io).