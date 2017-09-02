Creating a new release
----------------------
First decide what kind of a release has to be created. The version number of any release adheres to the format `vM.m.p` where `M` is the major version number, `m` is the minor version number and `p` is the patch version. If the new release only includes bug fixes, a patch release is required, which means upping the patch number, i.e. going from `v0.9.0` to `v0.9.1`. If new features are added that do not break backwards compatibility, the release ups the minor version, i.e. `v0.9.0` to `v0.10.0`. Finally, if backwards compatibility is broken, the major version number has to be upped resulting in `v0.9.0` becoming `v1.0.0`.

Creating a path release branch
------------------------------



Release steps
-------------
[They should be modified to conform to the new requirements]

1) Create a release branch from develop named release-major.minor.patch[rcX]. Breaking backwards compatibility requires changing the major version number, for pre-releases use rcX, where X is the number of the release candidate. Create a milestone on github with the same name.

1) Go in the github settings of the repository under the tab branches and activate protection for the newly created release branch (this makes sure that merges can happen only after the tests have passed).

2) Decide which feature branches will be merged into the release branch and make sure all issues which should be fixed in the release are assigned to the release's milestone.

3) Each feature branch needs to be brought into mergeable state (no conflicts with develop). Then the developer of each branch creates a pull request and once the PR is reviewed and passes tests it can be merged.

4) Make sure documentation is up to date with all the new feature branches.

4) Update the contributors list!!!

5) Make sure that there are migration scripts that ensure the smooth transition of the AiiDA database & configuration files from the previous AiiDA version to the current one (the one that is released). Test each (migration) option manually and verify that the procedure finishes without problems.

6) Document the migration procedure at the corresponding section of AiiDA documentation (Updating AiiDA from a previous version).

7) Update needed files:

   a) Update the changelog file. 

   b) Check the headers using 

   ```bash
   # These scripts are in the private `helpers_aiida` repository, in the `helpers` folder
   # 
   ./clean_old_headers.py <aiida_core_path> # on a clean branch
   # will remove headers and add encoding notice
   ./add_copyright_notice.py <aiida-core_path>
   ```
   c) Update the source code version in `aiida/__init__.py`.
   
   d) Mention the correct version/release at `docs/source/conf.py`

8) Merge the release branch into master and tag the release, that is to say tag the final merge commit of the release branch into the master branch.
   E.g.

   ```bash
   git tag v0.7.0
   git push origin v0.7.0
   ```

   If you do a mistake, you can delete the local and remote tags using the following commands.

   ```bash
   for local: git tag -d v0.7.0
   for remote: git push --delete origin v0.7.0
   ```

9) We now need to merge master back into develop, however, **do not do this directly through a pull request from master to develop**. This is because there is a branch protection on develop that prevents pull requests from branches which are not up to date (this would mean that you would first have to merge develop into master). Instead, create a new temporary branch from master, into which you merge develop and then create a pull request from this new branch back into develop. In the following example we assume that the remote pointing to the main repository is labeled `origin`, otherwise replace it with the appropriate label.

    ```bash
    git checkout origin/master
    git checkout -b merge-vX.Y.Z-into-develop
    git pull origin develop
    git push origin merge-vX.Y.Z-into-develop
    ```

   After this, create a pull request from the newly created branch into develop.
    
9) delete feature- and bugfix branches which are merged and not used anymore

10) use twine (from PyPA) to upload the new version to the PYPI (see below)

14) bump the version of the aiida metapackage [aiida-metapkg](https://github.com/aiidateam/aiida-metapkg) and release that on PYPI (see below)

16) Update the repositories for docker ([aiida_core_base-docker](https://github.com/aiidateam/aiida_core_base-docker), [aiida_docker_compose](https://github.com/aiidateam/aiida_docker_compose)) tagging them properly both on GitHub and on DockerHub

11) You should update the text of the aiida.net download page. It should provide links to the changelog, github and a download link (via github) pointing to the release tag. You can update the links & text of the previous release. Don't forget to update the old releases list.

12) Add a new entry to the news section of aiida.net referencing the new release.

13) Send a new message on Mailinglist, Facebook & Twitter (AiiDA account) for the new release.

15) [OLD] for 0.8: retire aiida-epfl pages, or decide if we need to do something for plugins


Update pip
----------
1) clear the `build/`, `dist` folders if present

2) git fetch && git checkout vX.X.X

3) (in the virtualenv with recent pip, setuptools, ...): `python setup.py sdist bdist_wheel`

4) register project version (in case of doubt: use first test PyPi):

   `twine register dist/aiida-core-X.X.X.tar.gz`

   `twine register dist/aiida_core-X.X.X-py2-none-any.whl`

[Spyros: Registration of new versions seems to fail since it is no longer supported (at least by the CLI). Moreover, it doesn't seem to be needed.]

5) upload the package

   `twine upload dist/*`

6) test (in fresh virtualenv): `pip install aiida-core`

7) checkout the AiiDA meta package (to  allow for `pip install aiida`): https://github.com/aiidateam/aiida-metapkg

8) Update the version number in the `setup.py`; commit your changes 

9) Push your changes

10) clear the `build/`, `dist` folders if present

11) (in the virtualenv with recent pip, setuptools, ...): `python setup.py sdist bdist_wheel`

12) register project version (in case of doubt: use first test PyPi):

   `twine register dist/aiida-X.X.X.tar.gz`

   `twine register dist/aiida-X.X.X-py2-none-any.whl`

[Spyros: Registration of new versions seems to fail since it is no longer supported (at least by the CLI). Moreover, it doesn't seem to be needed.]

13) upload the package

   `twine upload dist/*`

14) test (in fresh virtualenv): `pip install aiida`