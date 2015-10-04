## Goals ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system for task management, inspired by the [Trello](http://www.trello.com) application. 
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain

* A _board_ represents a project or similar activity, and is composed by a set of tasks. 
Each board has an unique name and a description.
The name comes from the analogy with a physical board, containing pinned cards describing tasks. 

* Each board is divided into a sequence of _lists_, which correspond to columns on a physical board.
Each list represents a phase in the execution of a task (e.g. "to do", "doing" and "done").
The relative position of a list in a board can change, however a list always belongs to the same board.
A list has a name, which must be unique in the board.

* Each list contains a sequence of cards. A _card_ represents a task and is always associated to the same board.
A card must always be inside a list, except if it is archived.
A card can be moved between lists of the same board.
Each card is characterized at least by: a name, a description, the creation date and the task's conclusion date.

## Management application

On the first phase, the interaction with the information system is done via commands for a console application. 
Each application execution performs one and only one command, presenting the command result on the standard output.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `cards` or `cards/123`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=LS&description=software+laboratory`).

## Phase 1 requirements

For phase 1, the management application must support the following commands.

* `POST /boards` - creates a new board, given the following parameters
    * `name` - unique name for the board.
    * `description` - board description.  

  This command returns the board unique identifier.

* `GET /boards` - returns a list with all available boards.

* `GET /boards/{bid}` - returns the detailed information for the board identified by `bid`.

* `POST /boards/{bid}/lists` - creates a new list on the `bid` board, given the following parameters
    * `name` - list name.
    * `index` (optional) - relative position of the list in the board. If absent, the list is added to the end.

  This command returns the list unique identifier.

* `GET /boards/{bid}/lists` - returns the lists present in the `bid` board.

* `GET /boards/{bid}/lists/{lid}` - returns detailed information for the `lid` list, present in the `bid` board.

* `POST /boards/{bid}/lists/{lid}/cards` - creates a new card in the `lid` list, contained in the `bid` board, given the following parameters
    * `name` - the task name.
    * `description` - the task description.
    * `index` (optional) - relative position of the card on the list. If absent, the card is added to the end
    * `dueDate` (opcional) - the task's conclusion date.

  This command returns the card unique identifier.

* `GET /boards/{bid}/cards` - returns the set of all cards in the `bid` board.

* `GET /boards/{bid}/lists/{lid}/cards` - returns the sequence of cards in the `lid` list, present in the `bid` board.

* `GET /boards/{bid}/cards/{cid}` - returns the detailed information for the `cid` card, present in the `bid` board.

* `PATCH /boards/{bid}/cards/{cid}` - moves the `cid` card information, given the following parameters
    * `lix` (optional) - the destination list index.
    * `lid` (optional, exclusive with `lix`) - the destination list identifier.
    * `cix` - the new index for the card in the destination list.

* `GET /stats/boards/mostcards` - returns a list of boards, descending sorted by the number of contained cards.

Additional requirements:
* All sequences cannot have empty indexes. 
    * E.g. a list with 2 cards cannot have a card moved to index 3.
    * E.g. if the first card of a list is removed, then all the remaining cards are moved back one position. 

* If a card is moved into index `i` and that index is already occupied, then all cards in indexes greater or equal than `i` are moved forwards one position to make space for the new card.

## Non-functional requirements

The following non-functional requirements will be highly valued.

* Readability.
* Testability, including on machines not belonging to the development team.

## Delivery date

The project must be delivery until October 24 (end of week 5), via the creation of a 0.1.0 tag on the GitHub repository. 
