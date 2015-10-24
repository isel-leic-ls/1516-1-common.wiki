## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters


~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:plain/text|accept-language:en-gb
~~~

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `plain/text`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).
* `application/json` - [Javascript Object Notation (JSON)](http://json.org/).

An usage example is `GET /boards accept:text/html`

If the `accept` header is absent, then the `text/html` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

### Interactive operation ###

If the application is called with empty arguments, then it should enter into an _interactive mode_.
In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. 
This repetition is stopped by the execution of a command with `EXIT` method.

### Tags ###

A _tag_ represents a card characteristic (e.g. `feature`, `error`, the project name, such as `ls` or `mpd`).
Each tag is characterized by
* an unique name;
* a description;
* an unique color.

The application should support the following additional commands

* `POST /tags` - creates a new tag and returns its identifier, given the following parameters
    * `name` - the tag unique name;
    * `description` - the tag description;
    * `color` - the tag color.

* `GET /tags` - returns the list of tags.

* `GET /tags/{tid} - returns the details for the `tid` tags, namely all the cards associated with this tag.

* `POST /board/{bid}/cards/{cid}/tags` - associates a tag to the `cid` card on the `bid` board, given
    * `tid` - the tag unique identifier.

* `DELETE /board/{bid}/cards/{cid}/tags/{tid}` - removes the association between the `tid` tag and the `cid` card belonging to the `bid` board.

All the commands that present detailed information about a card should also present the associated cards, namely the ones described in phase 1.

### Additional commands ###

* `OPTION /` - presents a list of available commands and their characteristics.

* `EXIT /` - ends the application.

## Delivery date ##

The phase 2 must be delivered until November 21 (end of week 8), via the creation of a 0.2.0 tag on the GitHub repository.