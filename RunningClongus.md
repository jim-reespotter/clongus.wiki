# Running Clongus

Clongus was built against Java 11, so you will need a J11RE installed.

You will also need jar files for any JDBC drivers you require on the classpath (ie in current directory or %JAVA_HOME%/lib ?)

Sample run command:
```java.exe -jar clongus.jar connections.yml queries.yml task_employee_create_delete.yml --commit --loglevel TRACE```

What this does:
- concatenates the 3 .yml files, reads them in as one. This is useful because you can use YAML references across files, set permissions on connections (that contains secrets) and manage changes to your config more easily.
- -- commit - actually make changes (but with prompts) - without this, Clongus will do the calculations but terminate before committing.
- loglevel TRACE - will explain what every step of the process is doing