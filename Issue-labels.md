## Issue labelling system

### topic labels

An issue can have one or multiple topic/* labels. They describe which part of `aiida_core` is concerned (most likely concerned). Topic label names should be self-explanatory.

### type labels

Type labels categorize issues in different types, which have to be handled differently.

#### type/bug

This label is for issues that describe a bug in `aiida_core`. A bug is when a part of `aiida_core` behaves not according to documentation and / or common sense. Missing features are not bugs. Well documented but unintuitive behaviour is not a bug (intuition is subjective).

Examples:
* an uncaught exception leads to abortion of a `verdi command`
* executing a function / command leads to the wrong result (according to documentation)

#### type/critical-blocking (suggested to be changed into priority/critical)

This label should be attached to any issue that must be resolved before a release can be made . While typically this applies to bugs that could crash aiida during normal operation, it can apply to anything that makes aiida unusable (very slow commandline, incorrect / misleading documentation, ...)

#### type/duplicate (suggested for removal, close duplicates instead?)

This label indicates that the core problem of the issue is already recorded in another one. 

#### type/enhancement [deprecated]

A feature request that can be implemented by altering an existing feature.

#### type/proposal [deprecated]

A feature request that requires new functionality to be designed and developed.

#### type/help wanted

The current assignee requires help to solve this issue.

#### type/important (suggested to be changed into priority/important)

Labels an issue as more important than others? (Giovanni, please specify)

#### type/invalid (suggested for removal, close invalid issues instead)

It is unclear what this label is for.

#### type/quality-of-life (suggested change into priority/quality-of-life)

This means an issue is not critical to the usability, stability and correctness of `aiida_core`, yet it would help with development (better diagnostics, automated development tasks, etc)

Example:
* Better error messages during test fails (-> less time spent in the debugger)

#### type/question

This label is applied if the issue only contains questions about `aiida_core` which do not imply any changes to the code. The poster should be pointed to the mailing list, the question should be answered in both the mailing list as well as the issue.

#### type/RequiresDiscussion (suggested renaming to "requires discussion" as it is not a type per se)

For issues that require a team internal discussion about how to proceed on them.

#### type/task (please clarify)

Unclear, everything that is not a task is a question or a wontfix, no?

#### type/trivial (suggested: not a type, maybe rename to "good first issue"?)

For issues that are very simple to solve and require next to no familiarization with the code.

#### type/wontfix

An issue upon which no further action will be taken (must have a reason in the issue comments).

#### type/feature request (suggested new)

A requested feature or enhancement of a feature. Something which is not critical to the core responsibilities of `aiida_core` but would improve usability or support new usecases.
This label implies that it has not been decided wether this feature will be implemented.

#### type/feature (suggested new)

An accepted feature request. An issue with this label should ideally have a priority label and be assigned to a milestone.

#### priority/nice to have (suggested new)

A feature request that is granted but not prioritized
