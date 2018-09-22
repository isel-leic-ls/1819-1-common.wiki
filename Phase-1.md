## Goals ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to manage _project issues_ and associated information. 
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain

* A _project_ is a long-running development activity, such as "LS Project" or "AVE Project".
It is characterized by:
  * An unique name.
  * A short description. 

* An _issue_ is a task that needs to be done in the context of a project, such as adding a new functionality, resolve an issue, add a test, create a final release.
An _issue_ always exists in the context of a project.
It is characterized by:
  * An unique identifier.
  * A name.
  * A short description.
  * A status, which can be `open` or `closed`.
  * A creation date and an optional close date.
  * A set of labels, such as `defect`, `new-functionality`, or `exploration`. 
 
* An issue has a sequence of _issue comments_, ordered in chronological order. 
A comment is characterized by a short text.
A comment cannot be added to a closed issue.

See [Mastering Issues](https://guides.github.com/features/issues/) for a more detailed introduction to the concept of issues.

## Management application

On the first phase, the interaction with the information system is done via **commands** for a console application. 
Each application execution performs _one and only one_ command, presenting the command result on the standard output, and exiting afterwards.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `/projects` or `/projects/456`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=add+logging&description=add+proper+logging+to+phase2`).

Example: `POST /projects/123/issues name=add+logging&description=add+proper+logging+to+phase2` 

## Phase 1 requirements

For phase 1, the management application must support the following commands.

### Project management

* `POST /projects` - creates a new project, given the following parameters
  * `name` - the project's name.     
  * `description` - the project's description.         

  This command returns the project identifier.

* `GET /projects` - returns a list with all projects.
This list can be sorted using the following parameters:
  * `sort` - `creation-date`, `issue-count`, `open-issue-count`, `closed-issue-count`
  * `direction` - `asc`, or `desc`.  

* `GET /projects/{pid}` - returns the detailed information for the project identified by `pid` (e.g. `GET /projects/123`.

### Issue management

* `POST /projects/{pid}/issues` - creates a new issue, given the following parameters
  * `name` - the issue's name.     
  * `description` - the issue's description.

	This command returns the issue unique identifier.

* `GET /projects/{pid}/issues` - returns a list with all issues for project `pid`.
This list can be filtered and sorted using the following parameters:
  * `state` - `open`, `closed`, or `all`.
  * `sort` - `created`, `updated`, or `comments`
  * `direction` - `asc`, or `desc`.  

* `GET /projects/{pid}/issues/{iid}` - returns the detailed information for issue `iid` in project `pid`, including its comments.

* `POST /projects/{pid}/issues/{iid}/comments` - creates a new comment, given the following parameters
  * `text` - the comments's text.

* `POST /projects/{pid}/issues/{iid}/close` - closes the issue `iid` in project `pid`.

* `POST /projects/{pid}/issues/{iid}/open` - opens the issue `iid` in project `pid`.


## Non-functional requirements

The following non-functional requirements will be highly valued.

* Readability.
* Testability, including on machines not belonging to the development team.

## Report

The phase 1 delivery must include a technical report, present in the repository's wiki, with the following minimum content:
* Data conceptual model, using an entity-relationship diagram and additional information.
* Data SQL schema.
* High-level software architecture, describing how a command is processed, including:
  * How methods and paths are mapped into commands.
  * How are commands validated (e.g. the value for a search command belongs to its domain).
  * How are errors handled and communicated to the application user.
  * How are resources, such as JDBC connections, guaranteed to be closed after usage.

## Delivery date

The project must be delivery until October 13 (end of week 5), via the creation of a 0.1.0 tag on the GitHub repository.