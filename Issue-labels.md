## Issue labelling system

### topic labels

An issue can have one or multiple topic/* labels. They describe which part of `aiida_core` is concerned (most likely concerned). Topic label names should be self-explanatory.

### Priority labels

#### priority/critical

This label should be attached to any issue that must be resolved before a release can be made. While typically this applies to bugs that could crash aiida during normal operation, it can apply to anything that makes aiida unusable (very slow commandline, incorrect / misleading documentation, ...)

#### priority/important

Labels an issue as more important than others, still not critical for the upcoming release.

#### priority/quality-of-life

This means an issue is not critical to the usability, stability and correctness of `aiida_core`, yet it would help with development (better diagnostics, automated development tasks, etc)

Example:
* Better error messages during test fails (-> less time spent in the debugger)

#### priority/nice to have

A feature request that is granted but not prioritized

### type labels

#### type/bug

This label is for issues that describe a bug in `aiida_core`. A bug is when a part of `aiida_core` behaves not according to documentation and / or common sense. Missing features are not bugs. Well documented but unintuitive behaviour is not a bug (intuition is subjective).

Examples:
* an uncaught exception leads to abortion of a `verdi command`
* executing a function / command leads to the wrong result (according to documentation)

#### type/question

This label is applied if the issue only contains questions about `aiida_core` which do not imply any changes to the code. The poster should be pointed to the mailing list, the question should be answered in both the mailing list as well as the issue. Then, the issues should be closed.

#### type/task

Unclear, everything that is not a task is a question or a wontfix, no?

#### type/feature request

A requested feature or enhancement of a feature. Something which is not critical to the core responsibilities of `aiida_core` but would improve usability or support new usecases.
This label implies that it has not been decided wether this feature will be implemented.

#### type/feature (suggested rename to type/accepted feature)

An accepted feature request. An issue with this label should ideally have a priority label and be assigned to a milestone.

### Additional labels (these might lose the `type/`prefix)

#### type/trivial (suggested: not a type, maybe rename to "good first issue"?)

For issues that are very simple to solve and require next to no familiarization with the code.

#### type/help wanted

The current assignee requires help to solve this issue.

#### type/RequiresDiscussion (suggested renaming to "requires discussion" as it is not a type per se)

For issues that require a team internal discussion about how to proceed on them.

### Labels to be used before closing an issue

#### type/wontfix
An issue upon which no further action will be taken (must have a reason in the issue comments).
Issues should be then closed.

#### type/duplicate

This label indicates that the core problem of the issue is already recorded in another one. 
Please close all but one, refer to the main one in all duplicates.
#### type/invalid

To mark issues that are not a valid report. Close the issue while marking - no open issues should have this label.

### Deprecated labels

#### type/enhancement [deprecated]
A feature request that can be implemented by altering an existing feature.
Deprecated, do not use.

#### type/proposal [deprecated]
A feature request that requires new functionality to be designed and developed.
Deprecated, use `type/feature request` and `type/feature` instead.