# Fn Documentation Plan 2018

## Fn Documentation Scope
Here is a brief overview of the **documentation assets** we will create for our documentation. Each asset has a brief definition/description to explain how it differs from other asses.

### Tutorials [/tutorials](https://github.com/fnproject/tutorials)
> **Description:** Tutorials are learning guides that show how to accomplish specific tasks. They are designed to be concise and only show the steps necessary to complete a task. They are not designed to be comprehensive guides to all possible commands.

#### Kinds of tutorials
* Beginner Tutorials
    * Current Quickstart Hello world tutorials: Go, Java, Node.js, Python, Ruby
    * Other beginner level tutorials: Async, Docker
* Intermediate to Advanced Tutorials
    * Database
    * Flow
    * Grafana/Prometheus

### Docs (/docs)
Our core docs are provide guides to specific topics about Fn. These guides are designed to be more comprehensive and detailed.

#### Developer Guide - (Concepts)
> **Description:** Guides and information on developing applications for Fn.

#### Operators Guide
> **Description:** Guides and information on operating an Fn implementation.

#### CLI Reference Guide
> **Description:** Reference information for each Fn command. Each reference points to a CLI how-to which provides usage examples of each command. The reference card generation is automated.

#### CLI How-to Guide
> **Description:** Examples of Fn CLI commands and command combinations.

#### API Guide
> **Description:** A reference guides showing all the REST API calls for Fn server.

### Examples (/examples) - Code examples from community
>Description: Examples are detailed code samples that provide some sort of guidance on how the code was developed. Guidance could be a simple overview of the code in the README.md or detailed comments in the code. To be an example there should be some content that helps other developers understand the code.

### Videos (YouTube)
> **Description:** Links to public talks about Fn made by the Fn team.

### MOOCs (TBD)
> **Description:** Free online classes where lectures are provided as short videos and labs are self paced. Thus the whole class can be taken at the learners pace. Normally broken up into weeks with 2 to 3 hours of content per week.


# Fn Current and Planned Documentation
This section links to our current and planned documentation. This section is temporary. Once content is moved to the new /docs repository, it will be removed.

## Developer Guide
### Getting Started
* [Introduction to Fn (New)
    * Brief conceptual overview with sample use cases
* [Quickstart](https://github.com/fnproject/fn#quickstart)
* [Function file](https://github.com/fnproject/fn/blob/master/docs/developers/func-file.md)
* [FDKs](https://github.com/fnproject/fn/blob/master/docs/developers/fdks.md)
* [Config Vars for Functions](https://github.com/fnproject/fn/blob/master/docs/developers/configs.md)
* [Hot functions](https://github.com/fnproject/fn/blob/master/docs/developers/hot-functions.md)
* [Testing functions](https://github.com/fnproject/fn/blob/master/docs/developers/testing.md)
* [Applications - groups of functions](https://github.com/fnproject/fn/blob/master/docs/developers/apps.md)
* [Async functions](https://github.com/fnproject/fn/blob/master/docs/developers/async.md)
* [FAQ](https://github.com/fnproject/fn/blob/master/docs/faq.md)

### Examples and Tutorials
* [Examples](https://github.com/fnproject/fn/blob/master/examples)
* [Getting Started Series](https://github.com/fnproject/fn/blob/master/examples/tutorial)
* [Tutorials](https://github.com/fnproject/tutorials)

### Advanced

* [API Reference](http://petstore.swagger.io/?url=https://raw.githubusercontent.com/fnproject/fn/master/docs/swagger.yml)
* [API Clients](https://github.com/fnproject/fn/blob/master/docs/developers/clients.md)
* [Open Function Format](https://github.com/fnproject/fn/blob/master/docs/developers/function-format.md)
* [Packaging functions](https://github.com/fnproject/fn/blob/master/docs/developers/packaging.md)
* [CLI Source](https://github.com/fnproject/cli/)

## Operator Guide
If you are operating Fn, this section is for you.

### Getting Started
* [Running in Production](https://github.com/fnproject/fn/blob/master/docs/operating/production.md)
* [Logging](https://github.com/fnproject/fn/blob/master/docs/operating/logging.md)
* [Message Queues](https://github.com/fnproject/fn/blob/master/docs/operating/mqs/README.md)
* [Metrics](https://github.com/fnproject/fn/blob/master/docs/operating/metrics.md)
* [Operating on Windows](https://github.com/fnproject/fn/blob/master/docs/operating/windows.md)
* [Runtime Options](https://github.com/fnproject/fn/blob/master/docs/operating/options.md)
* [User Interface](https://github.com/fnproject/fn/blob/master/docs/operating/ui.md)
* [Private Registries](https://github.com/fnproject/fn/blob/master/docs/operating/private_registries.md)

### Advanced
* [Extending Fn](https://github.com/fnproject/fn/blob/master/docs/operating/extending.md)
* [Kubernetes Helm Chart for Fn](https://github.com/fnproject/fn-helm/)
* [Setting up development environment with Docker compose](https://github.com/fnproject/fn/blob/master/docs/operating/compose.md)
* [Docker Configuration](https://github.com/fnproject/fn/blob/master/docs/operating/docker.md)

## For Contributors
If you are working on the Fn Project, want to work on it or are creating extensions, this section is for you.

* [Writing Extensions](https://github.com/fnproject/fn/blob/master/docs/contributors/extensions.md)
* [Using Annotations](https://github.com/fnproject/fn/blob/master/docs/contributors/annotations.md)

## CLI Docs
* Reference Guide (new)
* How-to Guides (new)


### Links: [Docs for Similar Tools](Docs-for-Similar-Tools)