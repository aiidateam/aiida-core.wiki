**Please note:** This is a working draft and subject to change.

## Roadmap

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
   * scheduled **Mid July 2019**

 * v1.0: [bug fixes](https://github.com/aiidateam/aiida_core/milestone/7)
   * ~~scheduled **End July 2019**~~ hard limit: **1st of November 2019**; exact day in October to be decided before MARVEL review in September
   * features
     * enable migration of AiiDA export files from v0.3 to v0.4
   * steps for release
     * notify developers
       * include link to wiki page with main backward-incompatible changes
     * notify users
       * Be clear about terms: "Legacy workflows" (`verdi workflow`), vs "New workflows" (`verdi work`)
   * Improved DB performance
     * Faster SQLA implementation (setting extras/adding to groups)
     * Django with jsonb fields