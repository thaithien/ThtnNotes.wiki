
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

In main method, add some code below:

```java
	public static void main(String[] args) {
		System.out.println("Hello World!");
		Logger logger = LoggerFactory.getLogger(App.class);
		logger.debug("Debug log here");
		logger.info("Info log here");
		logger.error("Error log here");

	}
```

Now if we run the project (Ctrl+F11 in eclipse), some errors are raised:
```shell
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
```
It tell us that we don't config SLF4J yet.  
![NULL SLF4J](https://github.com/thaithien/ThienNotes/blob/master/java/SLF4J_Chart.PNG)


Refs
http://www.java2blog.com/2016/05/log4j-properties-file-example.html

Credits:  
[6 minute SLF4J tutorial for the beginner (2013-06)](https://www.youtube.com/watch?v=tMLEbGJ2z7I)


