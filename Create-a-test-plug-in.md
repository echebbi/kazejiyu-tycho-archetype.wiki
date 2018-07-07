## Create a test plug-in

### Location

All the test plug-ins should be located under the `tests/` folder. This is a convention making easier for a newcomer to understand project's architecture.

Hence, adding a `fr.kazejiyu.foo.core.tests` plugin-in to the project would result in the following tree structure:

```
.
└───tests
    │   pom.xml
    └───fr.kazejiyu.foo.core.tests
        │   .classpath
        │   .project
        │   build.properties
        │   pom.xml
        ├───.settings
        │       org.eclipse.jdt.core.prefs
        ├───META-INF
        │       MANIFEST.MF
``` 

### Add to Maven build

In order to be taken into account by Maven, the plug-in must be added as a sub-module of the _tests_ module. To this end, the _tests/pom.xml_ must be enhanced with a `<module>` tag as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	
	<groupId>fr.kazejiyu.foo</groupId>
	<artifactId>fr.kazejiyu.foo.tests</artifactId>
	<packaging>pom</packaging>
	
        ...
        
        <modules>
                <module>fr.kazejiyu.foo.core.tests</module>
        </modules>    
</project>
```

Moreover, a _pom.xml_ must be added to the `fr.kazejiyu.foo.core.tests` folder ; its aim is to indicate to Tycho that the plug-in holds tests. This file looks like:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>fr.kazejiyu.piou</groupId>
	<artifactId>fr.kazejiyu.piou.core.tests</artifactId>
	<packaging>eclipse-test-plugin</packaging>

	<parent>
		<groupId>fr.kazejiyu.foo</groupId>
		<artifactId>fr.kazejiyu.foo.tests</artifactId>
		<version>1.0.0-SNAPSHOT</version>
	</parent>
</project>
```

> **Note**: the important thing here is the _eclipse-test-plugin_ packaging.

### Execute the tests

The tests can be executed with `mvn verify`.

> **/!\ Caution**: don't forget to add the `org.junit` plug-in and its dependencies to the target platform, otherwise the Maven build will fail. JUnit plug-ins can be found in the [Orbit repository](http://download.eclipse.org/tools/orbit/downloads/).