# Creating a new release

Creating a new release consists of the following steps:
1. [Prepare release branch](#preparing-the-release-branch)
1. [Final updates and checks](#final-updates-and-checks)
1. [Merge](#merging)
1. [Dependent repositories and announcements](#dependent-repositories-and-announcements)

In the following, we assume that the latest release was `v0.8.1`.
Furthermore, we assume the following naming conventions for remotes:

* `origin`: remote pointing to `aiidateam/aiida_core`
* `fork`: remote pointing to personal fork, e.g. `sphuber/aiida_core`

Check how your remotes are configured with `git remote -v`

## Preparing the release branch

### Deciding the type of release
We use [semantic versioning](https://semver.org/), i.e. version labels have the form `v<major>.<minor>.<patch>`

* Patch release: `v0.8.1` to `v0.8.2`, only bug fixes
* Minor release: `v0.8.1` to `v0.9.0`, bug fixes and new features that maintain backwards compatibility
* Major release: `v0.8.1` to `v1.0.0`, bug fixes and new features that break backwards compatibility

### Creating the release branch
We use the [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) branching model. In short: since the last release, new features and bug fixes will have been merged into the `develop` branch through pull requests.

#### Patch release
Branch off the new release branch from the latest release tag.

    git checkout tags/v0.8.1 -b release_v0.8.2

**Note:** Usually, this branch will already exist and you can skip this step!

If `develop` holds bug fixes that need to go in this patch release, we need to cherry pick the corresponding pull requests and apply them to the release branch.

A patch file describes the changes to the repository as a result of a set of commits. For each pull request, Github provides a URL to download the corresponding patch file, e.g. for pull request 624:

    https://patch-diff.githubusercontent.com/raw/aiidateam/aiida_core/pull/624.patch

Piping the patch file to `git am`:

    curl https://patch-diff.githubusercontent.com/raw/aiidateam/aiida_core/pull/624.patch | git am

applies the changes introduced by pull request `624` to our current checked out branch and automatically creates a new commit. 

Do this for all the pull requests that need to go in this patch release. Make sure to start at the oldest pull requests and applying the most recent pull request last in order to minimize the chances of merge conflicts.

#### Major or minor release
For major and minor releases, we assume that all the changes in the current `develop` branch have to be included in the release. As such, branch off the new release branch directly from `develop`:

    git fetch origin  # just making sure we are up to date
    git checkout origin/develop -b release_v0.9.0

If `develop` contains changes that cannot be included in the release, you'll need to take a different approach. One option is to follow the approach outlined above for the patch release, i.e. cherry-picking individual pull requests.

### Pushing the release branch to Github
Once you've prepared the release branch locally, push it to Github

    git push origin release_v0.9.0

Then, protect it from untested merges: On Github, navigate to `Settings` => `Branches` and select your branch. Check the boxes that require any pull requests to pass the tests. 
From this point onwards, any further bug fixes or features for the release need to be made via a pull request to the release branch.

## Final updates and checks

### Updating changelog and authors

Go through the pull requests and updating the `CHANGELOG.md` file with all significant changes made.

**Note:** Save yourself some work by using the script `API_clients/github_pr_for_release.py` from the private [`aiida_helpers`](https://github.com/aiidateam/aiida_helpers) repository.
Open the script, read the header, change the few variables at the top of the file, and then run it in order to produce a MarkDown-formatted list of issues with links etc, where the content is the title and body of the PR.
All that remains is to go through the list and clean it up.

#### Bugfix release
Check pull requests merged into the release branch (filter by `is:pr base:release_v0.8.2`)

#### Minor/major release
Check pull requests merged into `develop`, since the release branch of the last *minor* (not bugfix) release was branched off:
  1. Find out, when last release was branched off  
     ``git show --summary `git merge-base release_v0.8.0 develop` ``  
     or, if that doesn't work: `git show v0.8.0`
  1. Use date to filter pull requests: `is:pr merged:>2017-10-18 base:develop`

NOTE: the above filter on `base:` is not fully correct:  it will not show PRs that merged in a branch during the PR, and for which that branch was merged later into `develop`. Rather, use the script inside the `aiida_helpers` repository, described a few lines above.

If a pull request introduces or changes functionality, it should be documented.
If documentation is missing, ask the author of the pull request to provide it.

Note: This can take time, but it's a straightforward task, where you can easily ask for help from others.

### Updating authors
In order to update the `AUTHORS.txt`, check for authors on `Insights` => `Contributors` and select the appropriate time window.

### Migration scripts
If the layout of the database or of configuration files changed, a release needs to include corresponding migration scripts.

Make sure these scripts are included and documented, and manually test the scripts.

### Finalize branch: helper scripts & version number

Check out the release branch in your repository and make sure you have loaded a virtual environment with python 2.7.

    git clone git@github.com:aiidateam/aiida_helpers
    python aiida_helpers/helpers/clean_old_headers.py -b <release_branch_name> -d <aiida_core_path>/docs -- <aiida_core_path>
    python aiida_helpers/helpers/add_copyright_notice.py -b <release_branch_name> -d <aiida_core_path>/docs -- <aiida_core_path>

**Note:** We explicitly exclude the `docs` directory as it contains a lot of small python files with code snippets and we do not want them to contain the copyright notice.
**Note:** If no new files were added, it is possible that these scripts do not result in any code changes.

Finally, update the source code version in `aiida/__init__.py` by hand. 
Commit and push -- your branch is now ready to be released!

## Merging

### Merge release branch into master
Now that the release branch is ready, merge it back into master via a pull request:
Make sure the `release_v0.9.0` branch in your fork is up to date, go to Github and create a pull request to the `master` branch of the official repository named `Release version v0.9.0`
(Note: you can also create the PR from the `release_v0.9.0` branch of the official repository, if you have access to it).

After the pull request has been approved and merged, pull the changes into your local master branch, tag the final merge commit and push it to the remote:

    git pull origin master
    git tag -a v0.9.0 -m 'v0.9.0'
    git push --tags origin master

If you accidentally tagged the wrong commit, you can delete the local and remote tags using the following commands.

    git tag -d v0.9.0
    git push --delete origin v0.9.0

### Merge master back into develop
We now need to merge master back into develop, however, **do not do this directly through a pull request from master to develop**. This is because there is a branch protection on develop that prevents pull requests from branches which are not up to date (this would mean that you would first have to merge develop into master). Instead, create a new temporary branch from master, into which you merge develop and then create a pull request from this new branch back into develop. In the following example we assume that the remote pointing to the main repository is labeled `origin`, otherwise replace it with the appropriate label.

    git checkout master
    git checkout -b merge_v0.9.0_into_develop
    git pull origin develop
    git push origin merge_v0.9.0_into_develop

After this, create a pull request from the newly created branch into develop. When the pull request is merged delete the release and the merging branch. Note that you may have to remove the branch protection from the release branch first on Github.

    git push origin :release_v0.9.0
    git push origin :merge_v0.9.0_into_develop

With the release tag created, the new release can be built and uploaded to the package repository.

## Dependent repositories and announcements
1. PyPI build: There is an automatic travis hook that should deploy your latest version to PyPI. Nothing to be done! For reference, the old instructions are included [below](#manual-pypi-deployment)
1. Update dependent repositories:
   * [aiida-docker-base](https://github.com/aiidateam/aiida-docker-base)
   * [aiida-docker-stack](https://github.com/aiidateam/aiida-docker-stack)
   * [aiida_docker_compose](https://github.com/aiidateam/aiida_docker_compose)
   * [aiidalab-metapkg](https://github.com/aiidalab/aiidalab-metapkg) (also has travis hook for PyPI deployment)
   * [aiidalab-registry](https://github.com/aiidalab/aiidalab-registry) **Just for aiida-1.0:** edit `plugins.json` to point back to master branch, and remove version from `pip_url`
1. Update [aiida.net](http://www.aiida.net/wp-admin/)
   * Download page: provide links to the changelog, github and a download link (via github) pointing to the release tag. Update the list of previous releases.
   * Add a news entry referencing the new release.
1. Announcements 
   * Send a new message on Mailinglist
   * Facebook
   * Twitter


## Manual PyPI deployment

To ensure we build from a clean repository, clone a new copy of the repository and checkout the latest release

    git clone git@github.com:aiidateam/aiida_core release
    cd release
    git checkout tags/v0.9.0 -b v0.9.0

Create a new virtual environment to run the build in. For example if you have the `virtualenvwrapper`:

    mkvirtualenv aiida_release
    pip install --upgrade twine wheel  # need `wheel >= 0.31` and `twine >= 1.11.0`

Then, create the build and upload it:

    python setup.py sdist bdist_wheel
    twine upload dist/*

Verify that the release build was successfully uploaded by installing it in a fresh virtual environment

    mkvirtualenv aiida_test_release
    pip install aiida-core

Now we have to update the `aiida-metapkg` repository to correctly reference the new version of `aiida_core`. Clone a fresh copy of the repository

    git clone git@github.com:aiidateam/aiida-metapkg

Update the version numbers of the `aiida_core` dependency and of the package itself in `setup.json` and commit the changes. Then push the changes to the `master` branch of the `origin` remote. This should be possible without a pull request as there should be no branch protection.

Now we repeat the same steps as just completed for `aiida_core` to create the build and upload it to PyPi. Again make sure that you use a fresh cloned copy of the repository and a fresh virtual environment to assure there are no old files lingering around.

    mkvirtualenv aiida_metapkg_release
    pip install twine
    python setup.py sdist bdist_wheel
    twine upload dist/*

Finally, to verify that everything worked, create a fresh virtual environment and test the installation.

    mkvirtualenv aiida_metapkg
    pip install aiida

The output should reference the new released version of AiiDA.
