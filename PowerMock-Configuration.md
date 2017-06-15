# PowerMock Configuration #

```
   Feature avaliable since PowerMock 1.7.0
```

Since version PowerMock 1.7.0 is possible to configure PowerMock behaviour. The configuration is applied for all test classes that in the same classpath. You may enable PowerMock Configuration by creating file:
```
    org/powermock/extensions/configuration.properties
```
    
## Global @PowerMockIgnore ##

By default PowerMock loads all classes with [MockClassLoader](http://www.javadoc.io/doc/org.powermock/powermock-core/1.7.0). The classloader loads and modified all classes except:
* system classes. They are deferred to system classloader
* classes that locate in packages that specified as packages to ignore.

Before PowerMock 1.7.0 was only one way to specify package that should be ignore: put annotation [@PowerMockIgnore](http://www.javadoc.io/doc/org.powermock/powermock-core/1.7.0)

```java
 @PowerMockIgnore("org.myproject.*")
 @PrepareForTest(MyClass.class)
 @RunWith(PowerMockRunner.class)
 public class MyTest {
 ...
 }
```

In [some cases](FAQ) using `@PowerMockIgnore` it is only way to avoid exception. Then same  `@PowerMockIgnore` is copy-pasted to many test classes.
Since PowerMock 1.7.0 package to ignore can be specified with using configuration file.  

```properties
powermock.global-ignore="org.myproject.*"
```

Multiply package/classes can be specified with using comma.    

```properties
powermock.global-ignore="org.myproject.*","org.3rdpatproject.SomeClass"
```

[Example](https://github.com/powermock/powermock-examples-maven/tree/master/global-ignore) of using PowerMock Configuration for global `@PowerMockIgnore`.

## Mockito mock-maker-inline ##
  
PowerMock can delegate calls to another `MockMaker`, then test is run without PowerMock. It can be configured by adding property to configuration file:
 
```properties
mockito.mock-maker-class=mock-maker-inline
``` 

[Example](https://github.com/powermock/powermock-examples-maven/tree/master/mockito2) of using Mockito `mock-maker-inline` with PowerMock
