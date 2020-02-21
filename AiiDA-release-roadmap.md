**Please note:** This is a working draft and subject to change.

## Roadmap for aiida-core
 * **DEADLINE 2020-May-1st**: Security and bug fix releases on aiida-core 0.12.x are discontinued.
 * **DEADLINE 2020-Jul-1st**: Security and bug fix releases on aiida-core 1.0.x with Python 2.7 support are discontinued.
 * **DEADLINE 2020-Sep-13th**: [Python 3.5 reaches end of life](https://www.python.org/dev/peps/pep-0478/) and is no longer supported by aiida-core.
 * **DEADLINE 2021-Dec-23rd**: [Python 3.6 reaches end of life](https://www.python.org/dev/peps/pep-0478/) and is no longer supported by aiida-core.

## GitHub milestones for future releases

 * [v1.0.2](https://github.com/aiidateam/aiida-core/milestone/23): critical bug fixes that need to be backported for python 2 support
 * [v1.2.0](https://github.com/aiidateam/aiida-core/milestone/17): second feature release for v1.x
 * [next major release](https://github.com/aiidateam/aiida-core/milestone/18): 
   * multiple repositories per profile?
   * file repository on object store?

## Release log

 * **2018-Oct-16th**: v1.0.0a3: [Migration of verdi to click](https://github.com/aiidateam/aiida_core/projects/3)
   * Few remaining critical blocking issues that need to be fixed before release

 * **2018-Nov-5th**: v1.0.0a4: [python3 migration](https://github.com/aiidateam/aiida_core/projects/6)
 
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

 * **2019-Apr-9th**: v1.0.0b2: updates & usability improvements from the plugin migration workshop

 * **2019-May-15th**: v1.0.0b3: bug fixes & usability improvements for the AiiDA workflow tutorial

 * **2019-Jun-24th**: v1.0.0b4: bug fixes including two major ones

 * **2019-Jul-16th**: v1.0.0b5: bug fixes

 * **2019-Aug-29th**: v1.0.0b6: bug fixes

 * **2019-Oct-31st**: [v1.0](https://github.com/aiidateam/aiida_core/milestone/7) stable release with [major improvements](https://github.com/aiidateam/aiida-core/blob/develop/CHANGELOG.md)
 * **2019-Dec-1st**: The development of new features with support for Python 2.7 is discontinued.
 * **2019-Dec-2nd**: [v1.0.1](https://github.com/aiidateam/aiida-core/milestone/22) bugfix release
 * **2020-Jan-1st**: The support for Python 2.7 is officially discontinued.
   *Important* security and bug fixes are released on aiida-core 1.0.x with Python 2.7 support.
 * **2020-Feb-12th**: AiiDA [v1.1.0](https://github.com/aiidateam/aiida-core/milestone/17) release with faster export, tests via pytest, relaxed version constraints, etc.