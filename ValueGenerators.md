# Attribute Value Generators

There are several different recipes for generating target values, best explained by demonstration:

Set to a specific value:
```
   - !LiteralAttribute
      attribute: objectClass
      values: 
      - user
      - top
      - person
      - organizationalPerson
```
Copy a value from the source attribute
```
   - !CopyAttribute
      attribute: sn
      source: surname
```
Generate something random
```
   - !RandomAttribute
      attribute: userPassword
      conditions:
      - CREATE
      length: 12
      characters:
      - abcde
      - ABCDE
      - 12345
```
Use Regex to process values from the source:
```
   - !RegexAttribute
      attribute: sAMAccountName
      sources: 
      - employeeID
      - firstname
      - surname
      pattern: s/(\w+):(\w)\w*:(\w).+/$1$2$3/
```