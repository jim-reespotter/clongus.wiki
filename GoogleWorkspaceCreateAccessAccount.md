# Creating an access account in Google Workspace

An access account can perform actions as the registered user (vs an impersonation account, which can perform specific actions as other users)

## Steps:

### 1 - create a project in Google Cloud Console:

- Browse to https://console.cloud.google.com/welcome, log in (this doesn't need to be as a user in your Google domain, it can be anyone)
- create a new project:
![image](https://user-images.githubusercontent.com/29272986/219970730-6eccfac7-79a6-46c2-857a-531072b36f88.png)
- enable APIs: Admin SDK, Google Calendar and Groups Settings APIs:
![image](https://user-images.githubusercontent.com/29272986/219970985-048dabcb-03cd-4e4a-affe-87d2cc66cb97.png)
- configure the consent screen - internal or external (test):
![image](https://user-images.githubusercontent.com/29272986/219971723-98804f19-b71f-4aad-87ee-879ef6ebe46d.png)
![image](https://user-images.githubusercontent.com/29272986/219971737-919fa78e-1149-4ba8-a4c9-d7fe1377ccd8.png)
![image](https://user-images.githubusercontent.com/29272986/219971754-26302354-3765-474f-8709-3cf95c5311ef.png)

- under credentials, create credentials - OAuth Client ID:
  - application type = web application
![image](https://user-images.githubusercontent.com/29272986/219971827-0afb5431-edba-496f-b0b7-a2e4e8ddbe41.png)

This will give you a Client ID and a Client secret - save these in your RestConnection:
```
- connection: &GoogleWorkspace
    !RestConnection
    name: GoogleWorkspace
    serviceEndpoint: https://admin.googleapis.com/
    authUrl: https://accounts.google.com/o/oauth2/auth
    tokenUrl: https://accounts.google.com/o/oauth2/token
    requestParameters:
      domain: sebet.org.uk
    credential:
      !OAuth2
      clientId: 317776775064-4685uk53e5d6hiv2r4c51l7o8ntsp225.apps.googleusercontent.com
      secret: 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
      refreshToken: 
```

You now need a refreshToken - use POSTMan:

Scopes:
```
https://www.googleapis.com/auth/admin.directory.group
https://www.googleapis.com/auth/apps.groups.settings
https://www.googleapis.com/auth/admin.directory.user
https://www.googleapis.com/auth/admin.directory.orgunit
https://www.googleapis.com/auth/calendar
```



From: https://www.ibm.com/docs/en/app-connect/cloud?topic=gmail-connecting-google-application-by-providing-credentials-app-connect-use-basic-oauth#topicID1__consentscreen

![image](https://user-images.githubusercontent.com/29272986/219978764-58d69c92-1fa5-4149-86e8-feec9aa1fae6.png)
