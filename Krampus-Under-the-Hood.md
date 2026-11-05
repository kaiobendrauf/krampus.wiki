# Sync Protocol

San†a's sync protocol is documented [here](https://northpole.dev/features/sync/). There are four stages to the sync: preflight, event upload, rule download and postflight. Here we describe how this protocol is implemented by Krampus, in order to summarise what exactly Krampus does during each stage of the sync.

> [!WARNING]
> If the rules and hostconfigs in the database do not have any targets they will **never** be sent to a machine. When using `krampusctl` to update the database, a default target of `all` is added to each rule and hostconfig if no target is given. If you populate the database without `krampusctl`, make sure that this default target is populated manually.

## Preflight

During the preflight, the client checks in with the server to tell the server:

- That this client is starting a sync
- Information about the client and summaries of what rules are on the client
- What sync the client expects to perform

In its response, the client optionally expects information from the server about the client's expected configuration, if any of these configurations differ from Santa’s defaults.

Krampus ignores most of the data in the preflight request, apart from looking at `request_clean_sync`, `primary_user` and `primary_user_groups`. The first of these keys allows Krampus to respect the clients wish for a clean sync, meaning Krampus will send all rules, not just new rules. The last two keys are used to determine the hostconfigs and rules that target the current machine.

During the preflight Krampus does the following:

1. Looks for a relevant hostconfig (one that targets the current machine) in its database. This will be sent to the client. Krampus searches first for a hostconfig that targets the machine id, if none is found it searches for one that targets the primary user, then one of the primary user groups and lastly one that targets all machines. This way the hostconfig with the narrowest scope is applied.
2. Looks whether it has saved any data about this machine’s status in it’s database.
3. Decides the sync type.
    1. If the client has requested a clean sync, one will be performed. 
    2. If it has been a long time since the last clean sync, one will be performed. What is considered “too long” is defined as a random time between the environment variables `MIN_CLEAN_SYNC_DAYS` and `MAX_CLEAN_SYNC_DAYS`.
    3. If any rules have been deleted since the last clean sync, a clean sync will be performed, as Santa only removes rules from its cache during a clean sync.
    4. If for any of the above reasons a clean sync is chosen, the sync type will be `CLEAN_ALL` if this is specified in the hostconfig. Otherwise the sync type will be `CLEAN`.
    5. If no reason for a clean sync is found, Krampus checks if a recommended sync type is found in the hostconfig. If so, this is used. Otherwise the sync type is chosen to be `NORMAL`.
4. Adds the chosen sync type to both the response to the client (the hostconfig retrieved earlier).
5. Updates its own records of that machine with the chosen sync type, `primary_user` and `primary_user_groups`.

## Event Upload

The event upload is handled entirely by the modular event handler, rather than by Krampus itself. 

Included in the initial release for Krampus are event handlers for Pub/Sub, and webhooks.

However no event handler is required to be used, in which case the event data is simply ignored.

## Rule Download

The rule download first takes the batch size, which defaults to 50 (and can be set with the environment variable `BATCH_SIZE`). 
Then it fetches the sync type (collected from during the preflight) from the database. 
With these two variables, the correct rules are retrieved from the database, parsing and returning a cursor if needed. 
This is done by the database module, which has one method to read from the rules database (for a `CLEAN` or `CLEAN_ALL` sync), and another to read new rules (for any other sync type).

Then the for each rule, Krampus determines whether this rule targets this machine based on it’s machine id, `primary_user`, and `primary_user_groups`.

Krampus returns these rules in batches (note that this may not match the batch size as rules may not target the current machine), along with a cursor if there are more rules left to send. 
If the client receives a cursor, it requests another batch of rules starting at the cursor, and Krampus returns the next batch.
This loop will continue until Krampus has no more rules to send.

Throughout the rule download stage, the number of rules sent to the client is recorded and stored in Krampus’ records for that machine. This is used for the postflight.

## Postflight

In the postflight request, the client sends some data about the sync. 
Krampus checks that the right number of rules were received and processed by the client. 
Only then does it count the sync as fully complete, meaning those rules will not be sent again until a clean sync.


# Python Modules

To keep Krampus flexible for different environments and workflows, code concerning authentication, the database, and event handling are written as Python modules. 
Which authentication, database, or event handler you want Krampus to use can be selected using environment variables. 
Each type of module has several required functions. 
These are the ones Krampus itself will use. 
For instance the Firestore database and MySQL database modules both have the same required functions with the same function names, same inputs, and same expected outputs. 
This allows Krampus to work seamlessly with whichever database is selected.

## Databases

The most important Python module for Krampus is the database module. 
This is where all of the rules Krampus is syncing is stored, as well as the host configurations and any other data Krampus needs. 
Currently three database modules are included in Krampus: Firestore, Postgres, and MySQL. 
The database modules have several required functions. 
These are the ones Krampus itself will use to interact with the database. The required functions are listed below.

```python
def setup():
    # Sets up the database object, checking that environment variables 'MYSQL_HOST', 'DB_NAME', MYSQL_USER, and MYSQL_PW are found

def add(collection: str, data: dict) -> tuple[int, str]:
    '''
    Adds one row of data to the database. 
    For the "rules" collection, the datetime a rule is added is tracked.
    All rows for all collections are given a 'row_id' if one is not provided.

    Parameters:
        collection: name of the collection to add data to
        data: data for that row in the collection

    Returns:
        int: http status code reflecting the success of the attempted action
        str: description of action taken
    '''

def block_sync() -> tuple[int, str]:
    '''
    Blocks the sync while the database is edited.

    Returns:
        int: http status code reflecting the success of the attempted action
        str: description of action taken
    '''

def delete(collection: str, data: dict, multiple: bool=False) -> tuple[int, str]:
    '''
    Deletes data from the database that matches data given. For the "rules" collection, the datetime of the last delete action is stored 

    Parameters:
        collection: name of the collection to add data to
        data: data to be deleted, rows that contain all key value pairs in this dictionary will be deleted
        multiple: whether multiple rows should be deleted if data matches multiple rows
                  when set to False, no data is deleted if multiple matches are found

    Returns:
        int: http status code reflecting the success of the attempted action
        str: description of action taken
    '''

def edit_fields(collection: str, data: dict) -> tuple[int, str]:
    '''
    Edits specified fields in row. 
    Assumes data contains 'row_id' and that the row at 'row_id' exists.
    For the "rules" collection the datetime a rule is added / edited is tracked.

    Parameters:
        collection: name of the collection to edit
        data: new data for that row in the collection, MUST include key 'row_id'.

    Returns:
        int: http status code reflecting the success of the attempted action
        str: description of action taken
    '''

def edit_row(collection: str, data: dict) -> tuple[int, str]:
    '''
    Edits specified row in collection.
    Assumes data contains 'row_id' and that the row at 'row_id' exists.
    For the "rules" collection the datetime a rule is added / edited is tracked.

    Parameters:
        collection: name of the collection to edit
        data: new data for that row in the collection, MUST include key 'id'.

    Returns:
        int: http status code reflecting the success of the attempted action
        str: description of action taken
    '''

def get_last_rule_delete() -> datetime:
    # Gets the datetime the last delete action is stored, returns time of database creation if no deletion has ever occurred

def is_sync_blocked() -> bool:
    '''
    Check whether the sync is blocked

    Returns:
        bool: whether the sync is blocked
    '''
    
def lookup(collection: str, data: dict) -> list:
    '''
    Returns all rows in the collection matching the given data

    Parameters:
        collection: name of the collection to read from
        data: every key value pair in data should exist in all returned rows

    Returns:
        list: list of dicts, where every dict reflects one row in the database matching the given data
    '''
    
def lookup_by_id(collection: str, row_id: str) -> dict | None:
    '''
    Returns the row in the collection matching the row id

    Parameters:
        collection: name of the collection to read from
        row_id: id of row to return

    Returns:
        dict: dict containing data at the given row id
              returns None if no such row is found
    '''

def lookup_hostconfig_by_target(target: str) -> list:
    '''
    Returns all hostconfigs in the collection that apply to a given target

    Parameters:
        target: the target of the hostconfig

    Returns:
        list: list of dicts, where every dict reflects one row in the database matching the given data
    '''

def read(collection: str, limit: int, cursor = None) -> dict:
    '''
    Reads multiple rows of data from one collection, optionally starting at some cursor

    Parameters:
        collection: name of the collection to read from
        limit: how many rows of data to read
        cursor: optional cursor so that only data after cursor is read (type determined by database)

    Returns:
        dict: dict containing list of data (key="data") and optionally a cursor (key="cursor") if there is more data to read
    '''

def read_new_rules(date: datetime, limit: int, cursor = None) -> dict:
    '''
    Reads multiple rows of data from the rules collection that were edited after the given time point

    Parameters:
        date: datetime to read after (not inclusive)
        limit: how many rows of data to read
        cursor: optional cursor so that only data after cursor is read (type determined by database)

    Returns:
        dict: dict containing list of rules (key='rules') and optionally a cursor (key='cursor') if there is more data to read
    '''

def unblock_sync() -> tuple[int, str]:
    '''
    Unblocks the sync, as the database is no longer being edited.

    Returns:
        int: http status code reflecting the success of the attempted action
        str: description of action taken
    '''
```

## Event Handlers

During the sync, Krampus receives event data. The event handler modules handle this data somehow, most likely by sending it elsewhere. Currently Pub/Sub and Webhooks have been added as event handlers. The required methods for an event handler are listed below.

```python
def send_events(data: list):
    # Sends events onwards to be processed

def setup():
    # Sets up event handling and checks any relevant environment variables
```

## Authentication

Authentication modules authenticate requests coming to Krampus in some way. Currently both JWT and header authentication are implemented, with advice for using Krampus being to handle authentication before the request reaches Krampus. The required methods for an authentication module are listed below.

```python
def auth_ctl(request):
    # Given a request, returns True if the ctl request can be authenticated

def auth_sync(request, machine_id: str=None):
    # Given a request and optionally a machine_id, returns True if the sync request can be authenticated

def register(request) -> tuple[dict, int]:
    '''
    If applicable and the request is able to authenticate returns information needed for further authentication (eg a token)

    Parameters:
        request: flask request object

    Returns:
        dict: dict containing the needed information or description of action taken under 'msg' key
        int: http status code reflecting the success of the attempted action
    '''

def setup(is_ctl: bool):
    # Sets up authentication for either krampusctl or the syncs, based on the is_ctl variable
```