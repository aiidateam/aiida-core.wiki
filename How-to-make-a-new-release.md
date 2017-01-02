Release steps
-------------
[They should be modified to conform to the new requirements]

1) Create a release branch for the mit and EPFL releases. The names should follow the pattern "release-x.x.x_mit" and "release-x.x.x_epfl" (e.g. release-0.7.0_mit & release-0.7.0_epfl). The release branches should be branched from aiida_core/develop and aiida_epfl/develop_epfl

2) Merge release-x.x.x_mit to release-x.x.x_epfl to make sure that the MIT branch is a subset of the EPFL.

3) Make sure that the tests finish without (unexpected) errors. NOTE: for the SSH transport tests to succeed, you need to have configured a password-less connection to localhost (make sure the ssh-rsa key was generated in the same machine and under the same user account!).

4) Make a typical installation with the code of both branches and ensure that there is a minimun functionality. Some fast & very simple checks are the following: a) the installation finishes properly, b) you can list a user, c) the daemon starts & stops properly.

5) Make sure that the documentation compiles without any (unexpected) warnings. Note that it is normal if some documentation pages exist only in EPFL version and when compiling the MIT version to get warning messages for not existing in the MIT version. In general, we should avoid removing links to EPFL documentation pages from MIT documentation because as soon as we merge to EPFL, the links will disappear from the EPFL version too! We should either reference not existing pages in MIT (that exist in EPFL) or have the pages in the MIT version too with a note that the functionality exists only in EPFL. It depends how much we want to hide EPFL features.

6) Make sure that there are migration scripts that ensure the smooth transition of the AiiDA database & configuration files from the previous AiiDA version to the current one (the one that is released). Test each (migration) option manually and verify that the procedure finishes without problems.

7) Document the migration procedure at the corresponding section of AiiDA documentation (Updating AiiDA from a previous version).

8) You should use the "helpers_aiida" scripts to modify the headers of the python files or each of the releases. You can use (& modify) accordingly the patch_headers_2.py.

9) Before committing the header changes, check that result is satisfactory and it has not introduced any errors. Sometimes the script doesn't behave as expected and it results to a python file with errors. The errors are small and at the header of the file but they should be corrected before the changes are pushed to the release branches.

10) You should check the changes since last version for both MIT & EPFL versions and mention the changes to the change logs. The MIT changes (that are also EPFL changes) should be written in CHANGELOG.TXT and the EPFL only changes should be written in CHANGELOG_EPFL.txt. The CHANGELOG.TXT should exist in both releases and CHANGELOG_EPFL.txt should exist only in the EPFL release.

11) The following git commands will help you find the changes between two MIT releases or the changes between two EPFL releases that are not contained in an MIT release. They are focused on the release 0.7.0 but with the necessary changes, they can be applied for other releases too.

Imagine that the hashes of the last commits of release-0.6.0_mit & release-0.7.0_mit are the following.
release-0.6.0_mit: dadd07c
release-0.7.0_mit: 6e1f579

You can get the log messages between 0.6.0 MIT & 0.7.0 MIT by typing:
git log dadd07c..6e1f579

Imagine that the hashes of the last commits of release-0.6.0_epfl & release-0.7.0_epfl are the following.
release-0.6.0_epfl: 2719b0c
release-0.7.0_epfl: ed9ebae

You can get the log messages that are in release-0.7.0_epfl and not in release-0.7.0_mit & not in release-0.6.0_epfl using the following commands:
git log ^release-0.6.0_epfl ^aiida_team/aiida_core/release-0.7.0_mit release-0.7.0_epfl
git log ^2719b0c ^aiida_team/aiida_core/release-0.7.0_mit ed9ebae

12) You should tag the releases. Don't forget to push the tags (manually) to the repository.
E.g.
git tag v0.7.0
git push origin v0.7.0

If you do a mistake, you can delete the local and remote tags using the following commands.
for local: git tag -d v0.7.0
for remote: git push --delete origin v0.7.0

13) Merge the releases to the development branches.
aiida_core/release-x.x.x_mit -> aiida_core/develop
aiida_core/release-x.x.x_mit -> aiida_core/master

aiida_epfl/release-x.x.x_epfl -> aiida_epfl/develop_epfl

aiida_core/develop -> aiida_epfl/develop_mit

14) You should check that the documentation at readthedocs compiles properly and the all the changes are reflected. More precisely, you should check that a new release tag appears in the available versions and that the "latest" version reflects the current  aiida_core/develop documentation.

If the documentation doesn't compile properly for any reason, do the necessary changes and repeat the last 3 steps (the tag should point to your corrections).

15) Prepare a tar.gz of the EPFL release. Copy the EPFL directory in a separate place, remove the .git folder and any other IDE related folder (e.g. like .idea folder of PyCharm). Remove also the compiled documentation by executing "make clean" in the doc folder. Now compress the clean folder with the EPFL release.

16) Place the compressed EPFL release to aiida_download@theossrv1:~/aiida_download/release_files. You should connect to the web interface of the download EPFL release administration (http://theossrv1.epfl.ch/aiida_download/dladmin/), you should select "Files" link from the "Downloader" list and then add a new entry for the new EPFL release. This will add an entry to the release menu found at http://theossrv1.epfl.ch/aiida_download/downloader/get/.

17) You should modify the text of the AiiDA EPFL download page to correspond to the features & version of the latest release - http://theossrv1.epfl.ch/aiida_download/downloader/. You will find the corresponding index.html file at aiida_download@theossrv1:~/aiida_download/downloader/templates.

18) You should update the text of the aiida.net download page. It should provide links to the changelog, bitbucket and a download link (via bitbucket) for the MIT release. You can update the links & text of the previous release. Don't forget to update the extra features found in the EPFL release (if they have changed) and to update the old releases list.

19) Add a new entry to the news section of aiida.net referencing the new release.

20) Send a new message on Facebook & Tweeter (AiiDA account) for the new release.