# AiiDA Dependency Management

## About

This page contains guidelines, concrete procedures, and any other information relevant to the management of dependencies for the `aiida-core` package and plugins.

_THIS PAGE IS WORK-IN-PROGRESS!_

## General information

The dependencies for the `aiida-core` package must be managed according to [AEP 002](https://github.com/aiidateam/AEP/tree/master/002_dependency_management).

Dependency Manager (DM):
- As of 2020-02: [@csadorf](https://github.com/csadorf)

## Specification of AiiDA core depedencies

The dependencies for the aiida-core package are specified in the [setup.json](https://github.com/aiidateam/aiida-core/blob/develop/setup.json) file are divided into `install_requires` and `extras_require` categories with various sub-categories.

## Updating dependencies

The procedure for updating requirements is currently described [here](Updating-aiida-dependencies).