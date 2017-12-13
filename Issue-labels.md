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

#### type/critical-blocking