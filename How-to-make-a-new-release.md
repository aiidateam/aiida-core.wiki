Release steps
-------------
[They should be modified to conform to the new requirements]

1) Create a release branch from develop named release-major.minor.patch[rcX]. Breaking backwards compatitbility requires changing the major version number, for pre-releases use rcX, where X is the number of the release candidate. Create a milestone on github with the same name.

2) Decide which feature branches will be merged into the release branch and make sure all issues which should be fixed in the release are assigned to the release's milestone.

3) Each feature branch needs to be brought into mergeable state (no conflicts with develop). Then the developer of each branch creates a pull request and once the PR is reviewed and passes tests it can be merged.

4) Make sure documentation is up to date with all the new feature branches.

5) Make sure that there are migration scripts that ensure the smooth transition of the AiiDA database & configuration files from the previous AiiDA version to the current one (the one that is released). Test each (migration) option manually and verify that the procedure finishes without problems.

6) Document the migration procedure at the corresponding section of AiiDA documentation (Updating AiiDA from a previous version).

7) Update the changelog file.

8) Merge the release branch into master & develop, tag the release.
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

9) Merge the releases to the development branches.

   ```bash
   aiida_core/release-x.x.x_mit -> aiida_core/develop
   aiida_core/release-x.x.x_mit -> aiida_core/master

   aiida_epfl/release-x.x.x_epfl -> aiida_epfl/develop_epfl

   aiida_core/develop -> aiida_epfl/develop_mit
   ```

10) delete feature- and bugfix branches which are merged and not used anymore

11) use twine (from PyPA) to upload the new version to the PYPI

12) Prepare a tar.gz of the EPFL release. Copy the EPFL directory in a separate place, remove the .git folder and any other IDE related folder (e.g. like .idea folder of PyCharm). Remove also the compiled documentation by executing "make clean" in the doc folder. Now compress the clean folder with the EPFL release.

13) Place the compressed EPFL release to aiida_download@theossrv1:~/aiida_download/release_files. You should connect to the web interface of the download EPFL release administration (http://theossrv1.epfl.ch/aiida_download/dladmin/), you should select "Files" link from the "Downloader" list and then add a new entry for the new EPFL release. This will add an entry to the release menu found at http://theossrv1.epfl.ch/aiida_download/downloader/get/.

14) You should modify the text of the AiiDA EPFL download page to correspond to the features & version of the latest release - http://theossrv1.epfl.ch/aiida_download/downloader/. You will find the corresponding index.html file at aiida_download@theossrv1:~/aiida_download/downloader/templates.

15) You should update the text of the aiida.net download page. It should provide links to the changelog, bitbucket and a download link (via bitbucket) for the MIT release. You can update the links & text of the previous release. Don't forget to update the extra features found in the EPFL release (if they have changed) and to update the old releases list.

16) Add a new entry to the news section of aiida.net referencing the new release.

27) Send a new message on Facebook & Tweeter (AiiDA account) for the new release.