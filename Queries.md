# Queries

Queries generate collections of entities from the above connections. They provide definitions for parsing incoming data and/or generating changes to be applied to the target connection. The following queries are currently available:

## Connection related queries:

### CsvQuery 
Read only access to CSV files

### FileReadQuery
Parses a file into Entities based on regex patterns

### FileWriteQuery 
Generates a file from entities based on regex recipes

### LdapObjectQuery
Returns entities for LDAP objects found

### LdapAttributequery
Returns an entity for each value of a specifi property of an Ldap object

### SQLQuery
Returns entities from rows from a specified SQL table

### JsonQuery
Returns entities representing json objects

## Non connection based queries:

## MatchQuery
Returns entities for each match found between 2 subqueries (see matches in tasks)

## ReadQriteQuery
Reads entities in from one query, writes changes to another query
