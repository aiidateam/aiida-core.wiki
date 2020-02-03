## Getting started with <img src="https://github.com/aiidateam/aiida-core/blob/develop/docs/source/images/AiiDA_transparent_logo.png" alt="AiiDA" height="20"/>

[AiiDA](https://arxiv.org/abs/1504.01163) is a workflow manager for computational science, with roots in computational *materials* science.
It helps researchers manage large numbers of simulations (1k, 10k, 100k, ...) and complex workflows involving multiple executables. At the same time, it records the provenance of the entire simulation pipeline with the aim to make it fully reproducible.

AiiDA is used in research projects at universities, research institutes and companies (examples of recent works using AiiDA are [[1]](https://www.nature.com/articles/s41565-017-0035-5)  [[2]](https://pubs.acs.org/doi/10.1021/acscentsci.9b00619) [[3]](https://www.nature.com/articles/s41565-019-0577-9)).

To be considered as a GSoC student, we ask you to make a small pull request to aiida-core - could be a simple bug fix, improving the documentation, etc. See e.g. [![GitHub issues by-label](https://img.shields.io/github/issues/aiidateam/aiida-core/good%20first%20issue)](https://github.com/aiidateam/aiida-core/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

## Why work on AiiDA?

 * Help accelerate the transition to open (computational) science
 * Contribute to fixing the [reproducibility crisis](https://doi.org/10.1038/533452a). Computational science is a good place to start.
 * Work with a team of computational scientists (mostly physicists) who are passionate about both science and coding

A background in materials science is not required, but a basic interest in materials science topics will make things easier for you.

## Project 1 - Title

**Level:** *intermediate*

Description (2-5 sentences)

### Expected outcomes

### Skills


## Project 2 - Unified ORM API for bulk-object creation

**Level:** *intermediate*

Description:
AiiDA has her own front-end Object Relational Mapper (ORM) to map python objects to the corresponding database records and wraps around two other ORM libraries, Django and SqlAlchemy. This ORM allows users to create new objects, such as nodes in the provenance graph through the python API. The export/import functionality in AiiDA, which allows to export (parts) of a provenance graph and import it in another database, currently facilitates the sharing of data between users. The import functionality requires the creation of a lot of new objects in the database at once.

### Expected outcomes
This project will
1. make the import implementation backend ORM independent by passing through AiiDA's front-end ORM
2. implement bulk insertion functionality in that ORM to make the importing of data as efficient as possible

### Skills
This project will require the participant to work with the ORM of AiiDA so an understanding of Object Relational Mapper's is important. AiiDA's ORM is implemented with two different libraries, Django and SqlAlchemy, so previous experience with those is desirable but not required. Finally, AiiDA uses PostgreSQL as the Relational Database Management System (RDBMS), therefore knowledge and previous experience with PostgreSQL and/or SQL in general is important

## Project N - Your Idea Here

If you're already familiar with AiiDA and have your own idea on how to improve it, we're happy to consider it.
In this case, please think about the steps of how you would go about attacking the problem so that we can draw up a rough work plan.

## Mentorship

Available co-mentors are

 - Leopold Talirz [@ltalirz](https://github.com/ltalirz)
 - Sebastiaan Huber [@sphuber](https://github.com/sphuber)

We have an active [Slack workspace](https://aiidateam.slack.com/) & biweekly developer meetings.