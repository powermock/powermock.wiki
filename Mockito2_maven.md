## Maven setup for the Mockito2 API with JUnit ##

**Note that Mockito2 support is currently experimental**

Mockito 2 has a lot of changes and one of major change it's that Mockito uses ByteBuddy instead Cglib for creating proxies. PowerMock still uses Cglib. Another issue that PowerMock uses internal classes which have been changed. PowerMOck team was trying to support Mockito 2 and manage all changes, but right now PowerMock works only with Mockito 2.0.42-beta.

Add the following to your pom.xml if you're using JUnit 4.4 or above:

```xml
<properties>
    <powermock.version>1.6.5</powermock.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-module-junit4</artifactId>
      <version>${powermock.version}</version>
      <scope>test</scope>
   </dependency>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-api-mockito2</artifactId>
      <version>${powermock.version}</version>
      <scope>test</scope>
   </dependency>
</dependencies>
```

Add the following to your pom.xml if you're using JUnit 4.0-4.3:

```xml
<properties>
    <powermock.version>1.6.5</powermock.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-module-junit4-legacy</artifactId>
      <version>${powermock.version}</version>
      <scope>test</scope>
   </dependency>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-api-mockito2</artifactId>
      <version>${powermock.version}</version>
      <scope>test</scope>
   </dependency>
</dependencies>
```

Add the following to your pom.xml if you're using JUnit 3:

```xml
<properties>
    <powermock.version>1.6.5</powermock.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-module-junit3</artifactId>
      <version>${powermock.version}</version>
      <scope>test</scope>
   </dependency>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-api-mockito2</artifactId>
      <version>${powermock.version}</version>
      <scope>test</scope>
   </dependency>
</dependencies>
```