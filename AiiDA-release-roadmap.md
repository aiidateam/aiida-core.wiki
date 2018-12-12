**Please note:** This is a working draft and subject to change.

## Roadmap

 * v1.0.0a3: [Migration of verdi to click](https://github.com/aiidateam/aiida_core/projects/3)
   * Few remaining critical blocking issues that need to be fixed before release
   * **Released October 16th, 2018**
 
 * v1.0.0a4: [python3 migration](https://github.com/aiidateam/aiida_core/projects/6)
   * **Released November 5th, 2018**
 
 * v1.0.0a5: [Stable new workflow engine](https://github.com/aiidateam/aiida_core/projects/1)
   * Inform mailing list about new workflow engine
   * Be clear about terms: "Legacy workflows" (`verdi workflow`), vs "New workflows" (`verdi work`, introduced already in aiida 0.7) vs. "New workflow engine" (`verdi work`, only slight syntax changes)
   * work continues in `provenance_redesign`
 
  * v1.0.0a6: sqla & import/export improvements
    * evaluate performance of json binary fields in django 1.11 (bulk operations: adding nodes to group, setting extras on nodes) & how much the codebase would need to change
    * Faster SQLA implementation (setting extras/adding to groups)
    * import/export: all link types are exported, add missing info (extras, logs, comments, …)
    * work continues in `provenance_redesign`

 * v1.0.0b1: [management of new link types](https://github.com/aiidateam/aiida_core/issues/301)
    * November 12th: finalize names of links, class hierarchy, etc.
    * rename classes, start differentiating new link types (e.g. get_inputs), database migrations, test & documentation
    * after this release, the API of AiiDA 1.0 should remain stable (changes only when problems are discovered)
    * Coding week Nov 12th-16th focussed on renaming nodes & migrations
    * Coding week Dec 3rd-7th focussed on fixing issues & documentation
    * release scheduled for end of 2018
## Details

As of August 2018, there are two major projects blocking the 1.0 release of aiida-core:
[The management of link types](https://github.com/aiidateam/aiida_core/issues/301) and [the migration of the verdi command line interface to click](https://github.com/aiidateam/aiida_core/projects/3).

The migration of verdi to click is nearing completion, while the link types project is more complex. 
Given that much of current aiida development is happening in the `develop` branch, it becomes ever more important to provide a pre-release from `develop` that is understood to be good for regular use and can be tested by plugin developers.

Besides these two projects, there are a number of issues related to the new workflow engine that are likely to occur in everyday use and will leave the database in a state that is confusing to the user, without the tools to inspect or solve it. These have now been collected in [a project](https://github.com/aiidateam/aiida_core/projects/1) and will be fixed as soon as possible, and made available in alpha releases in order to get the enormous amount of work that has gone into `develop` into the hands of AiiDA users.

Other alpha releases will fix some other crucial problems and desirable improvements:
 * Fix the issue with inefficient implementation of groups and extras in SqlAlchemy
 * Improve the current export format at least to be able to export/import basic missing things: logs, extras, comments and anything missing

Addressing the management of link types will allow to release the first beta v1.0.0b1.