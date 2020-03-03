# AiiDA Dependency Management

## About

This page contains guidelines, concrete procedures, and any other information relevant to the management of dependencies for the `aiida-core` package and plugins.

## General information

The dependencies for the `aiida-core` package must be managed according to [AEP 002](https://github.com/aiidateam/AEP/tree/master/002_dependency_management).

Dependency Manager (DM):
- As of 2020-02: [@csadorf](https://github.com/csadorf)

## Specification of AiiDA core depedencies

The dependencies for the aiida-core package are specified in the [setup.json](https://github.com/aiidateam/aiida-core/blob/develop/setup.json) file are divided into `install_requires` and `extras_require` categories with various sub-categories.

## Adding new dependencies

To add a new dependency for the aiida-core package as part of a related change, make sure that the dependency adheres to the following requirements:

The newly introduced dependency
- [ ] is needed to close a non-trivial feature gap that could not be resolved easily otherwise,
- [ ] supports all Python versions supported by aiida-core (as specified in [setup.json](https://github.com/aiidateam/aiida-core/blob/develop/setup.json)),
- [ ] is available on [PyPI](https://pypi.org/) **and** [conda-forge](https://conda-forge.org/) [1],
- [ ] appears to be within a stable development stage, e.g., has reached a version 1.0 for projects that follow semantic versioning.

[1] In case that a dependency is not yet available through aforementioned channels, but is considered critical enough to be included anyways, the following steps can be taken:
1. For lightweight dependencies, consider to vendor the package if permissible by license.
2. Create request to current maintainer to make the dependency available.
3. Maintain the PyPI project and conda-forge recipes ourselves.

## Updating dependencies

The procedure for updating dependencies is described [here](Updating-aiida-dependencies), however the page should be considered as *outdated* at the moment.
The revised procedure will be published in this section.

## Continuous Integration

Every commit to aiida-core is tested to check whether a conda-environment can be created with the shipped `environment.yml` file ([link](https://github.com/aiidateam/aiida-core/blob/develop/.github/workflows/conda.sh)).

## Problematic dependencies

This is a list of dependencies that might be problematic for some reason.

- `sqlalchemy-utils`: not available through *conda-forge*
- `tornado`: old major version <5 required, causing issues for example in the context of AiiDA lab