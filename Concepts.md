# Concepts

There are a number of key concepts (with some subconcepts) that you need to understand to configure and run Clongus successfully:

## Sources and targets
Clongus will update a target system based on a recipe and the state of a source system. The source system is read only and will never be changed.
If you do want to push changes both ways, run separate tasks to do this. Each task should be kept simple, do one thing. You can build complex behaviours using several simple operations.

## Entity
An entity is a ‘thing’ - it can represent a user account record of some kind, a group, a service, an event - anything you can represent in a collection of attributes (key-value pairs). The keys will always be string, the values can be anything - Strings are popular, also numbers, binary and dates in various formats. Values can also be collections (such as ordered or unordered sets) of these data types.
Entities are created by queries to model data records pulled from datasources, they provide a standard model for processing within the tasks.
A simple example of an Entity would be a user - they have eg firstName:= John, lastName:= Smith, DoB:= 1994-04-20.

## Connection
A connection represents an external data source. Currently, the following connectors exist:
- [FileConnection](https://github.com/jim-reespotter/clongus/wiki/Connections#fileconnection) (a file on a local filesystem)
- [LdapConnection](https://github.com/jim-reespotter/clongus/wiki/Connections#ldapconnection) (generic to a Ldap service)
- [SQLConnection](https://github.com/jim-reespotter/clongus/wiki/Connections#sqlconnection) (uses JDBC)
- [RestConnection](https://github.com/jim-reespotter/clongus/wiki/Connections#restconnection) (a REST webservice)

## Query
Queries generate collections of entities from the above connections. They provide definitions for parsing incoming data and/or generating changes to be applied to the target connection. The following queries are currently available:
#### Connection related queries:
- [CsvQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#csvquery) (reads CSV files)
- [FileReadQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#filereadquery) (parses a file into Entities based on regex patterns)
- [FileWriteQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#ldapobjectquery) (generates a file from entities based on regex recipes)
- [LdapObjectQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#ldapobjectquery) (returns entities for LDAP object found)
- [LdapAttributequery](https://github.com/jim-reespotter/clongus/wiki/Queries#ldapattributequery) (returns an entity for each value of the a property of an Ldap object)
- [SQLQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#sqlquery) (returns entities from rows from a SQL table)
- [JsonQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#jsonquery) (returns entities representing json objects)
#### Non connection based queries:
- [MatchQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#matchquery) (returns entities for each match found between 2 subqueries - see matches in tasks)
- [ReadQriteQuery](https://github.com/jim-reespotter/clongus/wiki/Queries#readqritequery) (reads entities in from one query, writes changes to another query)

## Task
The task defines the process of reading in entities, generating and committing changes according to a recipe. Each change will only contain any new attribute values in the target that are not set to the stated value.

There are 2 broad types of task:
### SimpleTask
A Simple task runs once for each invocation. Use cases for this include ensuring user accounts exist in a target directory service for each employee of a specific type in an HR system.

It comprises the following steps:
- Read entities in from the source and target systems
- Match source and target entities to produce 3 sets of entities:
  - entities to add (exist in source, not in target)
  - entities to update (exist in source and target)
  - entities to remove (only exist in target)
- Filter the above sets (you may only want to apply changes to some entities)
- Define changes. There are various value generator recipes that will produce values (these values can optionally be generated from attribute values from the source entity).
- Apply changes. by default, Clongus will prompt before applying each change.

### ForEachTask
A ForEachTask will run an initial query to generate a list of constraints, then run a SimpleTask for each constraint. A use case for this is relationship mapping - for example ensuring everyone in a department is a member of a group in Ldap.
