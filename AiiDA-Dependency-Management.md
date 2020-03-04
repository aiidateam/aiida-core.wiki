# AiiDA Dependency Management

## About

This page contains guidelines, concrete procedures, and any other information relevant to the management of dependencies for the `aiida-core` package and plugins.

## General information

The dependencies for the `aiida-core` package must be managed according to [AEP 002](https://github.com/aiidateam/AEP/tree/master/002_dependency_management).

Dependency Manager (DM):
- As of 2020-02: [@csadorf](https://github.com/csadorf)

## Specification of AiiDA core depedencies

The dependencies for the aiida-core package are specified in the [setup.json](https://github.com/aiidateam/aiida-core/blob/develop/setup.json) file are divided into `install_requires` and `extras_require` categories with various sub-categories.

Furthermore, dependencies are also specified in

 - `environment.yml`: to create a conda environment
 - `docs/requirements_for_rtd.txt`: for building documentation
 - `pyproject.toml`: to specify requirements for building the package
 - `requirements.txt`: An automatically updated file, that contains a complete Python environment, that is tested to work.

The specification of a dependency within the `setup.json` is to be considered authoritative.

In addition to above mentioned files, the DM must also be concerned with the modification of the following files:

 - `setup.py`: Indirectly specifies install dependencies sourced from `setup.json`
 - `util/dependency_management.py`: Utility script used for dependency management related tasks.
 - `.github/workflows/dm.yml`: Specifies the DM-related CI workflow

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

To update dependencies, modify the affected entries in `setup.json` and then update all dependent files with
```
./util/dependency_management.py generate-all
```

For packages that are named differently between PyPI and conda-forge, you might need to add an entry to the `SETUPTOOLS_CONDA_MAPPINGS` variable within the same script. Pushing a modification to these files will automatically trigger the dependency-management workflow for GitHub actions, which executes extended tests regarding the validity and feasibility of the update (see also the next section).

## Continuous Integration

Every commit to the develop branch is tested to check whether valid environment can be created with the specifications in `setup.json` and PyPI and `environment.yml` and conda.
The workflow is defined in the `.github/workflows/dm.yml` file.

This workflow is also triggered whenever any of the dm-related files are modified (see above).


Every commit to aiida-core is tested to check whether a conda-environment can be created with the shipped `environment.yml` file ([link](https://github.com/aiidateam/aiida-core/blob/develop/.github/workflows/conda.sh)).

## Problematic dependencies

This is a list of dependencies that might be problematic for some reason.

- `sqlalchemy-utils`: not available through *conda-forge*
- `tornado`: old major version <5 required, causing issues for example in the context of AiiDA lab