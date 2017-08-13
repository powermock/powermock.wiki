# PowerMock Configuration #

```
   Feature avaliable since PowerMock 1.7.0
```

As of version of 1.7.0 it's possible to globally configure PowerMock. This configuration is applied to all test classes that in the classpath. You may enable the configuration by creating by adding this file to the classpath:

```
org/powermock/extensions/configuration.properties
```
    
## Global @PowerMockIgnore ##

By default PowerMock loads all classes with its [MockClassLoader](http://www.javadoc.io/doc/org.powermock/powermock-core/1.7.1). The classloader loads and modified all classes except:
* system classes. They are deferred to system classloader
* classes located in packages that are specified as ignored.

Before 1.7.0 the only one way to ignore a package was to use the [@PowerMockIgnore](http://www.javadoc.io/doc/org.powermock/powermock-core/1.7.1) annotation:

```java
 @PowerMockIgnore("org.myproject.*")
 @PrepareForTest(MyClass.class)
 @RunWith(PowerMockRunner.class)
 public class MyTest {
 ...
 }
```

In [some cases](FAQ) the only way to avoid certain classloading related issues is to use `@PowerMockIgnore` and this used to imply that `@PowerMockIgnore` was copied and pasted in many tests.

But since PowerMock 1.7.0 you can specify packages to ignore using the configuration file:

```properties
powermock.global-ignore="org.myproject.*"
```

Multiple packages/classes can be specified using comma:    

```properties
powermock.global-ignore="org.myproject.*","org.3rdpatproject.SomeClass"
```

[Example](https://github.com/powermock/powermock-examples-maven/tree/master/global-ignore) of using PowerMock Configuration for global `@PowerMockIgnore`.

## Mockito mock-maker-inline ##
  
PowerMock can delegate calls to another `MockMaker`, these tests are run without PowerMock. This can be configured by adding the following property to configuration file:
 
```properties
mockito.mock-maker-class=mock-maker-inline
``` 

[Example](https://github.com/powermock/powermock-examples-maven/tree/master/mockito2) of using Mockito `mock-maker-inline` with PowerMock
