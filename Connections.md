# Connections

A connection represents an external data source. Currently, the follwing types of Connections exist:

## Parameters common to all Connections:
- name: an user readable name for the connection
- description: user readable description
- a type (eg !FileConnection)

## FileConnection
Defines a file on a local filesystem

Example:
```
- connection: &HRFiles
    !FileConnection
    name: HR_files
    description: file location for HR files
    path: configs/
```
Parameters:
- !FileConnection - identifies this as a FileConnection
- path - the directory path (relative to the current directory) - required parameter

## LdapConnection
Defines a connection to an LDAP service

Example:
```
- connection: &LDAP_RP
    !LdapConnection
    name: AD_LDAP
    description: Connection to resspotter.home DC
    url: ldaps://192.168.0.3
    cert: xxx
    credential:
      username: CN=sta_ldap,OU=testingStuff,DC=pies,DC=mash
      password: Password991
    baseDN: DC=pies,DC=mash
```
Parameters:
- url: the url of the LDAP service (required)
- cert: (currently ignored, cert not checked. Aargh)
- credential: (optional)
  - username: Ldap username, can be DN or realmed, depends on LDAP implementation (required)
  - password: required
- baseDN: baseDN to which this connection will have access (required)

## SQLConnection
Defines a connection to a SQL database
Example:
```
- connection: &MariaDB
    !SQLConnection
    name: SQL calendar database
    description: Database of calendars, events, subscriptions
    url: jdbc:mariadb://localhost:3306/sta
    credential:
      username: sta
      password: sta
```

Parameters:
- url: database URL (uses JDBC). You will need the driver Jar on your classpath. (required)
- credential:
  - username: (required)
  - password: (required)

## RestConnection
Defines a connection to a (currently only OAuth2) REST service

Example:
```
- connection: &GoogleWorkspace
    !RestConnection
    name: GoogleWorkspace
    serviceEndpoint: https://admin.googleapis.com/
    authUrl: https://accounts.google.com/o/oauth2/auth
    tokenUrl: https://accounts.google.com/o/oauth2/token
    credential:
      !OAuth2
      clientId: 8105341<REDACTED>2t566hd.apps.googleusercontent.com
      secret: GO<REDACTED>0J07qSvwsl7z
      refreshToken: 1//03p<REDACTED>98PiImBjYMEoPn0GmH_pY70g0
    requestParameters:
      domain: thing.org.uk
```

Parameters:
- serviceEndpoint: (required)
- authUrl: (required)
- tokenURL: (required)
- credential: (currently needs to be !OAuth2)
  - clientId: (required)
  - secert: (required)
  - refreshToken: (required)
- requestParameters: extra parameters that will be added to any request urls (optional)

[How to get a refresh token for Google Workspace](GoogleWorkspaceRefreshToken)