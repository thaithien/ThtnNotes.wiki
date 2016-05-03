
Let's create a new project with Maven command in Batch mode

```mvn archetype:generate -B -DgroupId=com.thien -DartifactId=PracticeSFL4J```

In pom.xml file, add dependency for SLF4J:
```xml
<dependency>
	<groupId>org.slf4j</groupId>
	<artifactId>slf4j-api</artifactId>
	<version>1.7.21</version>
</dependency>
```

Verify that `mvn clean install` command is successfully completed.
```
..
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
..
```
For easy coding, let's import this Maven project to Eclipse:
![ImportToEclipse](https://github.com/thaithien/ThienNotes/blob/master/java/ImportToEclipse.PNG)





