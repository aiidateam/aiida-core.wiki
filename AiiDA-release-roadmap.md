**Please note:** This is a working draft and subject to change.

## Roadmap for aiida-core

 * [v1.0](https://github.com/aiidateam/aiida_core/milestone/7): stable release with [major improvements](https://github.com/aiidateam/aiida-core/blob/develop/CHANGELOG.md)
   * released **October 31st 2019**

 * January 2020: drop python2 support
 
 * May 1st 2020: end of life for aiida-core 0.12.x

 * [v1.0.1](https://github.com/aiidateam/aiida-core/milestone/22): database schema reset

 * [v1.1.0](https://github.com/aiidateam/aiida-core/milestone/17): first feature release for v1.x

 * [v2.0.0](https://github.com/aiidateam/aiida-core/milestone/18): next major release
   * multiple repositories per profile?
   * object store repositories?


## Historic

#### 1.0 pre-releases

 * v1.0.0a3: [Migration of verdi to click](https://github.com/aiidateam/aiida_core/projects/3)
   * Few remaining critical blocking issues that need to be fixed before release
   * **Released October 16th, 2018**
 
 * v1.0.0a4: [python3 migration](https://github.com/aiidateam/aiida_core/projects/6)
   * **Released November 5th, 2018**
 
 * v1.0.0a5: [Stable new workflow engine](https://github.com/aiidateam/aiida_core/projects/1)
   * Completed in `provenance_redesign`, **will be released in v1.0.0b1**
 
 * v1.0.0b1: [finalize names of links, class hierarchy, etc.](https://github.com/aiidateam/aiida_core/projects/10)
   * released **March 12th, 2019**
   * work included:
     * finalize names of links, class hierarchy, etc.
     * rename classes, start differentiating new link types (e.g. get_inputs), database migrations, test
     * documentate breaking changes
     * [management of new link types](https://github.com/aiidateam/aiida_core/issues/301)
     * import/export: all link types are exported, add missing info (extras, logs, comments, …)
already in aiida 0.7) vs. "New workflow engine" (`verdi work`, only slight syntax changes)
   * Coding week Nov 12th-16th focussed on renaming nodes & migrations
   * Coding week Dec 3rd-7th focussed on fixing issues & documentation
   * **After this release, the API of AiiDA 1.0 should remain stable** (changes only when problems are discovered). This enables plugin authors to start migrating plugins.

 * v1.0.0b2: updates & usability improvements from the plugin migration workshop
   * released **April 9th, 2019**

 * v1.0.0b3: bug fixes & usability improvements for the AiiDA workflow tutorial
   * released **May 15th, 2019**

 * v1.0.0b4: bug fixes including two major ones
   * released **June 24th, 2019**

 * v1.0.0b5: bug fixes
   * released **July 16th 2019**

 * v1.0.0b6: bug fixes
   * released **August 29th 2019**

 * v1.0: [bug fixes](https://github.com/aiidateam/aiida_core/milestone/7)
   * released **October 31st 2019**