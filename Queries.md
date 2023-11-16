# Queries

Queries generate collections of entities from the above connections. They provide definitions for parsing incoming data and/or generating changes to be applied to the target connection. The following queries are currently available:

### Properties common to all queries:
- name:
- description:
- !Type (required)

## Connection related queries:

### CsvQuery 
Read only access to CSV files

Example:
```
- query: &HREmployees
    !CsvQuery
    name: HR_Employees
    description: CSV file of employees
    connection: *HRFiles                        ## this is a reference to connection &HRFiles defined earlier...
    filename: employees.csv
    headers: no
    fields:
    - name: employeeID
      type: caseInsensitiveString
    - name: firstname
      type: caseSensitiveString
    - name: surname
      type: caseSensitiveString
    - name: startDate
      type: date
    - name: endDate
      type: date
    - name: department
    - name: role
```

Parameters:
- connection: the FileConnection defining where this file is (required)
- filename: the name of the CSV file (relative tot he path defined in the connection)
- headers: (default: false) - whether to skip the first row because it contains column headers
- quote: (default ")
- delimiter: (default: ",")

### FileReadQuery
Parses a file into Entities based on regex patterns

Example:
```
      !FileReadQuery
      name: FileRead
      connection: *HRFiles
      filename: newDepartments.csv
      pattern: (.*)
      fields:
      - name: name
```

Parameters:
- connection: the FileConnection defining the directory path (required)
- filename: the file to read (required)
- pattern: the Regex pattern defining capture groups that will be used to extract values (required)
- fields: a list of names for the keys to assign the value values to, in order (required)

### FileWriteQuery 
Generates a file from entities based on regex recipes

Example:
```
    write:
      !FileWriteQuery
      name: FileWrite
      connection: *HRFiles
      filename: depts.ps
      append: false
      fields:
      - name: name
      createPattern: the new group is $1
```

Parameters:
- connection: the FileConnection defining the directory path (required)
- filename: the file to read (required)
- append: (default: false, overwrite any existing file) - whether to append or overwrite any existing file
- fields: list of names of attribute names in order to be used in createPattern (required)
- createPattern: regex substitution pattern - $1 will be replaced by the value of the first named attributes (required)

### LdapObjectQuery
Returns entities for LDAP objects found

Example:
```
- query: &ADEmployees
    !LdapObjectQuery
    ## LDAP lookup
    name: AD_users_employees
    description: Read-write access to manage users in employee OU
    connection: *LDAP_RP
    subOU: OU=test employees,OU=testingStuff
    filter: (objectClass=user)
    scope: SUBTREE
```

Parameters:
- connection: an LdapConnection (required)
- subOU: the OU relative to the rootDN (in the connection) to search from (optional?)
- filter: (default (objectclass=*)) an ldap filter to apply
- scope: one of SUBTREE (default?), ONE, BASE 

### LdapAttributeQuery
Returns an entity for each value of a specifi property of an Ldap object

Example:
```
- query: &GroupMembers
    !LdapAttributeQuery
    name: group members
    connection: *LDAP_RP
    ou: OU=departments,OU=groups,OU=testingStuff
    attribute: member
```

Parameters:
- connection: an LdapConnection (required)
- subOU: the OU relative to the rootDN (in the connection) to search from (optional?)
- filter: (default (objectclass=*)) an ldap filter to apply
- scope: one of SUBTREE (default?), ONE, BASE 
- attribute: the attribute for which to create each entity (1 per value) (required)

### SQLQuery
Returns entities from rows from a specified SQL table

Example:
```
- query: &SQLCalendars
    !SQLQuery
    name: SQL Calendars
    description: table of calendars
    connection: *MariaDB
    table: calendars
    primaryKeyFields:
    - id
```

### JsonQuery
Returns entities representing json objects

Example:
```
- query: &GoogleGroups
    !JsonQuery
    name: Google groups
    connection: *GoogleWorkspace
    subContext: admin/directory/v1/groups
    subElement: groups
```

## Non connection based queries:

## MatchQuery
Returns entities for each match found between 2 subqueries (see matches in tasks)

Example:
```
- query: &UsersByGroup
    !MatchQuery
    source: 
      query: *HREmployees
    target: 
      query: *ADEmployees
    matchers:
    - !RegexMatcher
      name: match employeeid
      sourceSignature:
        attributes: 
        - employeeID
      targetSignature:  
        attributes: 
        - employeeID
```

## ReadQriteQuery
Reads entities in from one query, writes changes to another query

Example:
```
- query: &PowershellDepartments
    !ReadWriteQuery
    name: readWriteQuery
    read:
      !FileReadQuery
      name: FileRead
      connection: *HRFiles
      filename: newDepartments.csv
      pattern: (.*)
      fields:
      - name: name
    write:
      !FileWriteQuery
      name: FileWrite
      connection: *HRFiles
      filename: depts.ps
      append: false
      fields:
      - name: name
      createPattern: the new group is $1
```
