# Phase 4

## Introduction

This document describes the requirements for the fourth and final phase of the Software Laboratory project.

## Requirements

### Using PostgreSQL

Use the [PostgreSQL](https://www.postgresql.org) Relational Database Management System, instead of SQL Server.
* Install PostgreSQL on the development machines (or use a docker image).
* Obtain and use a [JDBC driver](https://jdbc.postgresql.org) for PostgreSQL.
* Change both the DDL and DML statements to use the PostgreSQL dialect.
* Use the `JDBC_DATABASE_URL` environment variable to configure the PostgreSQL [connection settings](https://jdbc.postgresql.org/documentation/80/connect.html).

### Hosting on Heroku

Host the application on the [Heroku](https://www.heroku.com/).
* Create an [Heroku](https://www.heroku.com) free account. Heroku is an example of a Platform-as-a-Service (PaaS) provider.
* Install the [Heroku CLI (Command Line Interface)](https://devcenter.heroku.com/articles/heroku-cli) on all the development machines.
* On the Heroku web site, create a new [application](https://dashboard.heroku.com/apps)
  * The name should follow the following structure:`isel-ls-1819-1-g<número-do-grupo>`.
  * Select the "Europe" region.
* On the application home page, provision the "Heroku Postgres" add-on using the "Hobby Dev - Free" plan.
  * The `JDBC_DATABASE_URL` environment variable will be automatically added to Java the execution environment.
* Change the `build.gradle` file to include the `application` plug-in, define the startup class, and define the `stage` task.
* Create the `settings.gradle` file with the project name.
* Create the `Procfile` file with the Heroku project name and the activation string.
* On the command line, do `heroku login`.
* On the command line, inside the project root folder, do `heroku git:remote -a isel-ls-1819-1-gXX`. This will create a Git remote pointing to the Heroku repository.

### Logging

Add logging of any relevant event information into the developed application.
Use the [Simple Logging Facade for Java (SLF4J)](http://www.slf4j.org/manual.html), configured with the binding for the [Simple](http://www.slf4j.org/apidocs/org/slf4j/impl/SimpleLogger.html) implementation.
See [TimeServlet.java](https://github.com/isel-leic-ls/1718-1-common/blob/master/src/main/java/pt/isel/ls/http/TimeServlet.java) for an example.

### Resource creation via the HTTP interface

The main goal for this requirement is to add support for the commands with `POST` method in the HTTP interface.
For that, the representations for the following resources should be augmented with HTML forms:

* `/projects` - form to add a new project. 
* `/projects/{pid}/issues` - form to add a new issue.
* `/projects/{pid}/issues/{iid}/comments` - form to add a new comment.
* `/projects/{pid}/issues/{iid}/close` - form to close an issue.
* `/projects/{pid}/issues/{iid}/open` - form to open an issue.
* `/projects/{pid}/labels` - form to add a label to a project.
* `/projects/{pid}/issues/{iid}/labels` - form to add a label to an issue.

Each one of these forms must, when submitted, send a POST request to the associated resource. 
For instance:
* The representation returned on a `GET /projects` request should contain a form with the fields `name` and `description`.
* This form, when submitted, must send a `POST` request to `/projects` containing these fields in the body.
* If the `POST` request is successful, i.e. a new author was created, its response should be a `303 See Other` with the `Location` header pointing to the created project (e.g. `/projects/some-id`).

### Parameterised queries

The `/projects/{pid}/search` must present a form accepting all the query options, instead of containing a list with all the expanded options.

### Dependency management

For this last phase, the project should stop relying on locally stored *vendor* JARs and use the Gradle supported [dependency management](dependency_management) system.

### Delivery

The completed project must be delivery until January 5 ~~December 22~~ (end of week 15), via the creation of a 1.0.0 tag on the GitHub repository.
