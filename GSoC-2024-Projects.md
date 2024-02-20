## What is AiiDA <img src="https://aiida.readthedocs.io/projects/aiida-core/en/latest/_images/aiida-icon.svg" alt="AiiDA" height="20"/> ?

[AiiDA](https://www.aiida.net) is a python framework for managing computational science workflows, with roots in computational *materials* science.
It helps researchers manage large numbers of simulations (10k, 100k, 1M, ...) and complex workflows involving multiple executables. At the same time, it records the provenance of the entire simulation pipeline with the aim to make it fully reproducible.

AiiDA is used in research projects at universities, research institutes and companies (see [SciPy 2020 talk](https://www.youtube.com/watch?v=9RxkHR113O0), [SciPy 2022 talk](https://www.youtube.com/watch?v=jfMJWL_9_Bk), [publications](https://www.aiida.net/science/), and [testimonials](https://www.aiida.net/testimonials/)).

## Why work on AiiDA?

 * Help accelerate the transition to open (computational) science
 * Help fix the [reproducibility crisis](https://doi.org/10.1038/533452a). Computational science is a good place to start.
 * Work with a team of computational scientists (mostly physics backgrounds) who are passionate about both science and coding.  
 * We have an active [Discourse community](https://aiida.discourse.group/) & biweekly developer meetings.

A background in materials science is not needed, but a basic interest in materials science topics will make things easier for you.

## Getting started

To be considered as a GSoC student, we ask you to make a small pull request to `aiida-core`, or any active repositories in [aiidateam](https://github.com/aiidateam) and [aiidalab](https://github.com/aiidalab) organizations - could be a simple bug fix, improving the documentation, etc. See e.g. (for `aiida-core`) [![GitHub issues by-label](https://img.shields.io/github/issues/aiidateam/aiida-core/good%20first%20issue)](https://github.com/aiidateam/aiida-core/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

Say hi on our [GSOC 2024 discussions page](). (TODO: link will be available when the idea list published)


## Project 1 - Explore the AiiDA node graph in the browser

**level** *intermediate*

**Expected Size** 350h

AiiDA automatically stores entities in its database and links them forming a directed graph. This directed graph automatically tracks the provenance of all data produced by calculations or returned by workflows. This project's plan is to develop an intuitive tool for browsing AiiDA graphs in the React framework. We can use an open-source library for node graph (e.g. [Rete](https://rete.js.org/#/docs), [react-flow](https://reactflow.dev/) or similar) or build it from scratch. The node graph viewer will communicate with AiiDA with the [REST API](https://github.com/aiidateam/aiida-restapi).

The result of this project should replace the existing [AiiDA Provenance Browser](https://github.com/materialscloud-org/aiida-explorer), that is powering the [Materials Cloud Explore sections](https://www.materialscloud.org/explore/mc3d/details/a95f38cc-ee40-484a-8f1a-ca33303edf18?nodeType=NODE). The current solution is built on a deprecated framework (AngularJS) and has some drawbacks that should be improved upon, including:
* the graph browser does not easily distinguish input and output nodes ([example](https://www.materialscloud.org/explore/mc3d/details/a95f38cc-ee40-484a-8f1a-ca33303edf18?nodeType=NODE)), one solution here is to keep inputs on one side, and outputs on other side of the selected node;
* the graph browser should visualize all the connecting nodes (currently the maximum number shown is 10, [example](https://www.materialscloud.org/explore/mc3d/details/a95f38cc-ee40-484a-8f1a-ca33303edf18?nodeType=NODE));
* when the user selects a new node, the page redirects to a new page, thus losing the smooth transition from one node to another. The new implementation should just update all the UI components when selecting a new node in the graph browser, instead of redirecting to a new page.

### Expected outcomes

An AiiDA node graph viewer
- that is built with React (and ideally published to the npm repository as a Component);
- allows the user to explore the AiiDA provenance dynamically, e.g. forward and backward along the provenance graph;
- shows input and output nodes of a selected node;
- allows the preview of the node.

### Skills

REST API, HTML, Javascript, React.

### Mentors

- Xing Wang [@superstar54](https://github.com/superstar54)
- Kristjan Eimre [@eimrek](https://github.com/eimrek)

<!--

## Project 2 - Training an LLM to generate a queries from natural language prompts 

**level** *advanced*

**Expected Size** 350h

One of the most powerful aspects of using AiiDA to run your workflows is that the automatically generated provenance can be used to flexibly query for the data that the user is interested in.
However, using the `QueryBuilder` tool designed for this purpose can be somewhat challenging to learn and even be time consuming for experienced users.

This project aims to train a large language model (LLM) that allows users to easily request the query they are interested in by expressing their desired data in a few sentences.
Existing LLM's such as ChatGPT already do a fair job at this, but the produced code is still often incorrect and outdated.
Generating a diverse dataset of query prompts and corresponding Python code, and using this data to train a dedicated LLM will hopefully make the produced queries more accurate, creating a powerful tool for users to extract the results they are interested in.

### Expected outcomes

At the end of the project, we aim to have a lightweight tool that can generate a correct `QueryBuilder` instance from a user prompt.
This will require:

- A database that maps natural language prompts to the corresponding queries, which can be easily and incrementally expanded. 
- LLM trained on this database that converts prompts into a `QueryBuilder` instance.
- A user-friendly interface for that can be installed locally in the form of a Python package and optionally an online tool integrated with the Materials Cloud.

### Skills

We expect you to be familiar with object-oriented programming in **Python**.
You need to have experience in natural language processing and know how to **train a model** from scratch.

### Note

This project poses an exciting challenge for both students and mentors. 
While the AiiDA team may not have extensive experience with LLM, we eagerly anticipate students bringing their knowledge to the table. 
We are ready to provide expertise for the actual queries and more, making this collaboration a dynamic and enriching opportunity.

### Mentors

 - Marnik Bercx [@mbercx](https://github.com/mbercx)
 - Jusong Yu [@unkcpz](https://github.com/unkcpz)
 - Edan bainglass [@edan-bainglass](https://github.com/edan-bainglass)

-->

## Project N - Your Idea Here

If you're already familiar with AiiDA and have your own idea on how to improve it, we're happy to consider it (you may also want to check
the [development roadmap](https://github.com/aiidateam/aiida-core/wiki/AiiDA-release-roadmap#roadmap) for further interesting project ideas).
In this case, please think about the steps you would take to attack the problem and contact us in advance so that we can draw up a rough work plan.

## Mentorship

The mentors for GSOC 2024 are
<!--
 - Marnik Bercx [@mbercx](https://github.com/mbercx)
 - Jusong Yu [@unkcpz](https://github.com/unkcpz)
 - Edan bainglass [@edan-bainglass](https://github.com/edan-bainglass)
-->
 - Kristjan Eimre [@eimrek](https://github.com/eimrek)
 - Xing Wang [@superstar54](https://github.com/superstar54)

Please use the [GSOC 2024 discussion thread]() [TODO: will available once the idea list published] to say hi and ask any questions you may have.

## GSoC 2024 related info

- The [timeline](https://summerofcode.withgoogle.com/programs/2024)