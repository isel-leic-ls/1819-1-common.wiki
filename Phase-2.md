## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters.

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters.


~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:text/plain|file-name:projects.html
~~~

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).

An usage example is `GET /projects accept:text/html`

If the `accept` header is absent, then the `text/html` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

### Interactive operation ###

If the application is called with empty arguments, then it should enter into an _interactive mode_.
In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. 
This repetition is stopped by the execution of a command with `EXIT` method.

###  Command changes ###

* New command `POST /projects/{pid}/labels` - adds a new label **usage** to the project identified by `pid`, given the following parameters:
  * `name` - the label name (e.g. `new-feature`).
  * `color` - the label color (e.g. `red`).

* New command `GET /projects/{pid}/labels` - shows the labels that can be used in the project identified by `pid`.

* The creation of an issue can also include a `label` parameter with a list of labels, which can appear multiple times (e.g. `label=new-feature&label=urgent`).
The labels must belong to the project's allowed labels.

* New command `POST /projects/{pid}/issues/{iid}/labels` - adds a label to the issue `iid`, given the following parameters
  * `name` - the label name (can occur multiple times). The labels must belong to the project's allowed labels.

* New command `DELETE /projects/{pid}/issues/{iid}/labels/{label-name}` - removes `label-name` from the `iid` issue.

* The `GET /projects/{pid}/issues` command should accept a new `label` filter parameter. E.g. `GET /projects/123/issues label=new-feature&state=open&label=urgent&sort=created` shows all project `123` open issues that have the label `new-feature` **and** the label `urgent`, sorted by creation date.

* The `GET /projects/{pid}/issues/{iid}` command should also return the labels for the `iid` issue.

* New command `GET /projects/{pid}/labels/{label-name}` - shows all issues with the label {label-name}.

* New command `OPTION /` - presents a list of available commands and their characteristics.

* New command `GET /time` - presents the current time.

* New command `EXIT /` - ends the application.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (2 November), via the creation of a 0.2.0 tag on the GitHub repository.