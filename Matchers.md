# Matchers

Matching is used in SimpleTasks and MatchQueries to associate entities in source and target datasets. A use case here is to match users in an HR system with those in an Ldap service using employee ID.
You can define a series of matching rules - each one is run in turn on the remaining unmatched entities, growing the collection of matched entities.
A matcher defines 2 recipes (one for source entities, one for target entities). Each of these will produce a ‘signature’ for that entity. A matcher will also define a condition under which 2 signatures match. In a situation of any ambiguity (a source entity signature does not match exactly 1 target entity signature and vice versa), this is not considered a match.
An example of a string based attribute match is:

```
   - !AttributeValueMatcher
      name: Match employee IDs
      sourceSignature:
        attributeName: payrollNumber
      targetSignature:
        attributeName: employeeID 
```
You can also use more complex regex patterns, eg:
```
   - !RegexMatcher
      name: Match first and last name
      sourceSignature:
        attributes:
        - firstname
        - surname
      targetSignature:
        attributes:
          - givenName
          - sn
```