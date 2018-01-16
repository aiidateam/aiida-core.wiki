# Creating a new release

Creating a new release consists of the following steps:
1. Prepare release branch
1. Push release branch to Github, protect it and apply final changes
1. Merge release branch into master, tag merge commit and delete release branch
1. Merge master back into develop
1. Create new build from the release and upload it to PyPi
1. Update other dependent repositories to reference new release

The following sections provide more detail. 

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
We use the [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) branching model.

In short: since the last release, new features and bug fixes will have been merged into the `develop` branch through pull requests.

#### Patch release
Branch off the new release branch from the latest release tag.

    git checkout tags/v0.8.1 -b release_v0.8.2

If `develop` holds bug fixes that need to go in this patch release, we need to cherry pick the corresponding pull requests and apply them to the release branch.

A patch file describes the changes to the repository as a result of a set of commits. For each pull request, Github provides a URL to download the corresponding patch file, e.g. for pull request 624:

    https://patch-diff.githubusercontent.com/raw/aiidateam/aiida_core/pull/624.patch

Piping the patch file to `git am`:

    curl https://patch-diff.githubusercontent.com/raw/aiidateam/aiida_core/pull/624.patch | git am

applies the changes introduced by pull request `624` to our current checked out branch and automatically creates a new commit. Do this for all the pull requests that need to go in this patch release. Make sure to start at the oldest pull requests and applying the most recent pull request last in order to minimize the chances of merge conflicts.

#### Major or minor release
For major and minor releases, we assume that all the changes in the current `develop` branch have to be included in the release. As such, branch off the new release branch directly from `develop`:

    git fetch origin  # just making sure we are up to date
    git checkout origin/develop -b release_v0.9.0

If `develop` contains changes that cannot be included in the release, you'll need to take a different approach. One option is to follow the approach outlined above for the patch release, i.e. cherry-picking individual pull requests.

## Pushing the release branch to Github
Once you have created the release branch locally with all the changes that need to be released, push the branch to Github

    git push origin release_v0.9.0

After that is done, it has to be protected from any untested merges. To do so, go in the Github `settings` tab of the repository and find the tab labeled `branches`. Select the release branch you just uploaded and check the check boxes that require any pull requests to pass the tests. Any final bug fixes or features have to be brought into a mergeable state by the developer and a pull request into the release branch has to be created. After the pull request is reviewed and the tests have passed, the pull request can be merged.

## Finalizing the release branch
After all features and bugs have been merged into the release branch, check the items of the following list and make sure they have all been done:

* Include migration scripts for database and configuration files, include documentation and manually test the scripts
* Check that the documentation is updated to reflect the changes
* Update the list of contributors in the `AUTHORS.txt` (for detailed instructions see [here]())
* Update the changes in the `CHANGELOG.md` (for detailed instructions see [here]())

## Final commit
When the release branch is fully ready, we just need to run some helper scripts, up the version number and save those changes in the final version bump commit. Check out the release branch in your repository and make sure you have loaded a virtual environment with python 2.7. Then execute the following steps:

* Clone the `aiida_helpers` repository from the `aiidateam` Github account.

    ```
    git clone git@github.com:aiidateam/aiida_helpers
    ```

* Run the following scripts from the `helpers` folder of the `aiida_helpers` repository

    ```
    python clean_old_headers.py -b <release_branch_name> <aiida_core_path>
    python add_copyright_notice.py -b <release_branch_name> <aiida_core_path>
    ```

  where `<release_branch_name>` is the name 

* Update the source code version in `aiida/__init__.py`

Commit the changes and push it to the release branch. The release branch is now fully ready to be released.

## Merging back into master and tagging the release
Now that the release branch is ready, we can merge it back into master and tag it. That is to say tag the final merge commit of the release branch into the master branch. Since the master branch is probably protected from direct updates, we have to go through a pull request. One way to do this is the following. Make sure you have the master and release branch checked out locally and that they are both fully up to date:

    git checkout release_v0.9.0
    git pull origin release_v0.9.0
    git checkout master
    git pull origin master

Then while on the master branch, merge the release branch and push it to your forked repository:

    git merge release_v0.9.0
    git push fork master

Now go to Github and create a pull request from `fork:master` into `origin:master` named `Release version v0.9.0`. After that is approved and merged pull the merge commit to your local master branch, tag it and push it to the remote:

    git pull origin master
    git tag -a v0.9.0 -m 'v0.9.0'
    git push --tags origin master

If you accidentally tagged the wrong commit, you can delete the local and remote tags using the following commands.

    git tag -d v0.9.0
    git push --delete origin v0.9.0

We now need to merge master back into develop, however, **do not do this directly through a pull request from master to develop**. This is because there is a branch protection on develop that prevents pull requests from branches which are not up to date (this would mean that you would first have to merge develop into master). Instead, create a new temporary branch from master, into which you merge develop and then create a pull request from this new branch back into develop. In the following example we assume that the remote pointing to the main repository is labeled `origin`, otherwise replace it with the appropriate label.

    git checkout master
    git checkout -b merge_v0.9.0_into_develop
    git pull origin develop
    git push origin merge_v0.9.0_into_develop

After this, create a pull request from the newly created branch into develop. When the pull request is merged delete the release and the merging branch. Note that you may have to remove the branch protection from the release branch first on Github.

    git push origin :release_v0.9.0
    git push origin :merge_v0.9.0_into_develop

With the release tag created, the new release can be built and uploaded to the package repository.

## Building the release and uploading to PyPi
To ensure we build from a clean repository, clone a new copy of the repository and checkout the latest release

    git clone git@github.com:aiidateam/aiida_core release
    cd release
    git checkout tags/v0.9.0 -b v0.9.0

Create a new virtual environment to run the build in. For example if you have the `virtualenvwrapper`:

    mkvirtualenv aiida_release

Create the build

    python setup.py sdist bdist_wheel

Make sure you have `twine` installed in your virtual environment and upload the build

    pip install twine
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

## Update other dependent repositories
1. Update the repositories for docker ([aiida_core_base-docker](https://github.com/aiidateam/aiida_core_base-docker), [aiida_docker_compose](https://github.com/aiidateam/aiida_docker_compose)) tagging them properly both on GitHub and on DockerHub
2. You should update the text of the aiida.net download page. It should provide links to the changelog, github and a download link (via github) pointing to the release tag. You can update the links & text of the previous release. Don't forget to update the old releases list.
3. Add a new entry to the news section of aiida.net referencing the new release.
4. Send a new message on Mailinglist, Facebook & Twitter (AiiDA account) for the new release.