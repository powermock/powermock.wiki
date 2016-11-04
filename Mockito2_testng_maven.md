## Maven setup for the Mockito 2 API with TestNG ##

**Note that Mockito2 support is currently experimental**

Mockito 2 is in beta stage and is changing very quickly, thus we cannot guarantee that PowerMock will work with any other version of Mockito other than 2.0.42-beta.

Add the following to your pom.xml

```xml
<properties>
    <powermock.version>1.6.6</powermock.version>
</properties>
<dependencies>
   <dependency>
      <groupId>org.powermock</groupId>
      <artifactId>powermock-module-testng</artifactId>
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