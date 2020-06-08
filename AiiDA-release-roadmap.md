## Where to look for information

For information on upcoming AiiDA releases and features in the pipeline consult the following resources:

 * [GitHub milestones](https://github.com/aiidateam/aiida-core/milestones): We use milestones to collect issues we plan to *resolve in specific upcoming releases* of `aiida-core`.
 * [GitHub projects](https://github.com/aiidateam/aiida-core/projects): We use GitHub projects to group issues by topic where appropriate. Projects may be tackled in focussed AiiDA coding days, or they may extend over longer periods of time.
 * [Google Summer of Code projects](https://github.com/aiidateam/aiida-core/wiki/GSoC-2020-Projects): Projects listed here are considered to be suitable for newcomers. Help is always welcome!
 * Proposed new features:
   * [GitHub issues](https://github.com/aiidateam/aiida-core/issues): Issues with [`type/feature request`](https://github.com/aiidateam/aiida-core/issues?q=is%3Aissue+is%3Aopen+label%3A%22type%2Ffeature+request%22) or [`type/enhancement`](https://github.com/aiidateam/aiida-core/issues?q=is%3Aissue+is%3Aopen+label%3Atype%2Fenhancement) 
   * [AiiDA Enhancement Proposals (AEPs)](https://github.com/aiidateam/AEP): AEPs are the preferred vehicle for proposing the implementation of substantial new features and design choices
   * [Development roadmap](https://docs.google.com/document/d/1Fh1EB2j9JiHelrc9IQC2kRMaQpekfiw6KUqi0LTNHxU/edit#): A loose collection of ideas for new features - anybody can comment. See also the [report of the 2020 AiiDA hackathon](http://www.aiida.net/wp-content/uploads/2020/02/Bologna-hackathon-report.pdf).

Please note: All of these resources are working drafts and subject to change.

## Compatibility timeline for aiida-core
 * **DEADLINE 2020-Jul-1st**: Security and bug fix releases on aiida-core 1.0.x with Python 2.7 support are discontinued.
 * **DEADLINE 2020-Sep-13th**: [Python 3.5 reaches end of life](https://www.python.org/dev/peps/pep-0478/) and is no longer supported by aiida-core.
 * **DEADLINE 2021-Dec-23rd**: [Python 3.6 reaches end of life](https://www.python.org/dev/peps/pep-0478/) and is no longer supported by aiida-core.


## Release log

 * **2020-May-1st**: Security and bug fix releases on aiida-core 0.12.x are discontinued.
 * **2020-Mar-3rd**: AiiDA [v1.2.1](https://github.com/aiidateam/aiida-core/milestone/26) release making daemon process slots configurable (+three bug fixes)
 * **2020-Apr-15th**: AiiDA [v1.2.0](https://github.com/aiidateam/aiida-core/milestone/24) release introducing more flexible groups, including a virtual folder hierarchy
 * **2020-Mar-3rd**: AiiDA [v1.1.1](https://github.com/aiidateam/aiida-core/milestone/19) release with fixes of caching mechanism and introduction of BaseRestartWorkChain
 * **2020-Feb-12th**: AiiDA [v1.1.0](https://github.com/aiidateam/aiida-core/milestone/17) release with faster export, tests via pytest, relaxed version constraints, etc.
 * **2020-Jan-1st**: The support for Python 2.7 is officially discontinued.
   *Important* security and bug fixes are released on aiida-core 1.0.x with Python 2.7 support.
 * **2019-Dec-2nd**: [v1.0.1](https://github.com/aiidateam/aiida-core/milestone/22) bugfix release
 * **2019-Dec-1st**: The development of new features with support for Python 2.7 is discontinued.
 * **2019-Oct-31st**: [v1.0](https://github.com/aiidateam/aiida_core/milestone/7) stable release with [major improvements](https://github.com/aiidateam/aiida-core/blob/develop/CHANGELOG.md)
 * **2019-Aug-29th**: v1.0.0b6: bug fixes
 * **2019-Jul-16th**: v1.0.0b5: bug fixes
 * **2019-Jun-24th**: v1.0.0b4: bug fixes including two major ones
 * **2019-May-15th**: v1.0.0b3: bug fixes & usability improvements for the AiiDA workflow tutorial
 * **2019-Apr-9th**: v1.0.0b2: updates & usability improvements from the plugin migration workshop
 * **2019-Mar-12th**: v1.0.0b1
     * [Stable new workflow engine](https://github.com/aiidateam/aiida_core/projects/1)
     * [finalize names of links, class hierarchy, etc.](https://github.com/aiidateam/aiida_core/projects/10)
     * rename classes, start differentiating new link types (e.g. get_inputs), database migrations, test
     * documentate breaking changes
     * [management of new link types](https://github.com/aiidateam/aiida_core/issues/301)
     * import/export: all link types are exported, add missing info (extras, logs, comments, …)
already in aiida 0.7) vs. "New workflow engine" (`verdi work`, only slight syntax changes)
   * Coding week Nov 12th-16th focussed on renaming nodes & migrations
   * Coding week Dec 3rd-7th focussed on fixing issues & documentation
   * **After this release, the API of AiiDA 1.0 should remain stable** (changes only when problems are discovered). This enables plugin authors to start migrating plugins.
 * **2018-Nov-5th**: v1.0.0a4: [python3 migration](https://github.com/aiidateam/aiida_core/projects/6)
 * **2018-Oct-16th**: v1.0.0a3: [Migration of verdi to click](https://github.com/aiidateam/aiida_core/projects/3)
   * Few remaining critical blocking issues that need to be fixed before release
 














