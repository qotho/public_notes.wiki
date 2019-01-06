## Release Plugin

```
# Skip the deployment during "release:perform"
mvn release:perform -Darguments="-Dmaven.deploy.skip=true"
```

### Show the actual pom settings
```
mvn help:effective-pom
```

### Dependency plugin to manage dependencies
```
mvn dependency:tree
mvn dependency:analyze
```
### Download all dependencies for going offline
The following downloads all dependencies to local repository directory named "repos".
Shell Script:
```
# Download all dependencies to allow going offline
mvn dependency:go-offline -Dmaven.repo.local=./repos

# Download source attachments for all dependencies
mvn dependency:sources -Dmaven.repo.local=./repos

# Download Javadocs for all dependencies
mvn dependency:resolve -Dclassifier=javadoc -Dmaven.repo.local=./repos
```
Windows Batch Script:
```
REM Download all dependencies to allow going offline
CALL mvn dependency:go-offline -Dmaven.repo.local=.\repos

REM Download source attachments for all dependencies
CALL mvn dependency:sources -Dmaven.repo.local=.\repos

REM Download Javadocs for all dependencies
CALL mvn dependency:resolve -Dclassifier=javadoc -Dmaven.repo.local=.\repos
```
### Only download source for specific dependency groups
Use the "includeGroupIds" property:
```
mvn dependency:sources -DincludeGroupIds=ezbake,gov.ic,gov.cia,orion
```

If you want to copy them to a directory, you can use the "dependency:copy-dependencies" plugin, or just use the local repository property (maven.repo.local) shown before:
```
mvn dependency:copy-dependencies -Dclassifier=sources -DfailOnMissingClassifierArtifact=false -DoutputDirectory=E:\temp\dae-src -DincludeGroupIds=ezbake,gov.ic,gov.cia,orion
```
### Settings to always download source and Javadocs
In your settings.xml file (~/.m2/settings.xml), add a section with the properties below. Make sure the activeProfiles includes the new profile.
```
<profiles>
    <profile>
        <id>downloadSources</id>
        <properties>
            <downloadSources>true</downloadSources>
            <downloadJavadocs>true</downloadJavadocs>
        </properties>
    </profile>
</profiles>

<activeProfiles>
    <activeProfile>downloadSources</activeProfile>
</activeProfiles>
```
### Offline build
```
mvn -o install
```






