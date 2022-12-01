# Matchers

Matching is used in SimpleTasks and MatchQueries to associate entities in source and target datasets. A use case here is to match users in an HR system with those in an Ldap service using employee ID.

You can define a series of matching rules - each one is run in turn on the remaining unmatched entities, growing the collection of matched entities.

A matcher defines 2 recipes (one for source entities, one for target entities). Each of these will produce a ‘signature’ for that entity. A matcher will also define a condition under which 2 signatures match. In a situation of any ambiguity (a source entity signature does not match exactly 1 target entity signature and vice versa), this is not considered a match.
An example of a string based attribute match is:

## Attribute value matcher
This will use the values of the given attributes as signatures 

Example:
```
   - !AttributeValueMatcher
      name: Match employee IDs
      sourceSignature:
        attributeName: payrollNumber
      targetSignature:
        attributeName: employeeID 
```

Parameters:
- caseSensitive (default: true) - whether the match is case sensitive

Signature parameters:
- attributeName: the name of the attribute to use
- caseSensitive: (again? (default: true)

# Regex Matcher
You can also use more complex regex patterns to generate signatures:

Example:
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

Signature parameters:
- attributes: list of attributes to concatenate
- delimiter: (default: ':') - a delimiter string to put between each value in the concatenation
- pattern: a regex substitution to generate the signature (default: /(.*)/$1/)
- case sensitive: (default: true) - whether this signature is case sensitive