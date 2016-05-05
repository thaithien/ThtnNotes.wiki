

Add the following XML snippet to *pom.xml* for integrating PowerMock Mockito API with Junit:
```xml
<properties>
  <powermock.version>1.5.1</powermock.version>
</propeties>

<dependencies>
  <dependency>
    <groupId>org.powermock</groupId>
    <artifactId>powermock-module-junit4</artifactId>
    <version>${powermock.version}</version>
    <scope>test</scope>
  </dependency>

  <dependency>
    <groupId>org.powermock</groupId>
    <artifactId>powermock-api-mockito</artifactId>
    <version>${powermock.version}</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

- [x] Done
- [ ] TODO: How to in Gradle Build