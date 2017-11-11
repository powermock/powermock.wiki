# Using PowerMock with Mockito #

## Contents
1. [Introduction](#introduction)
1. [Supported Versions](#supported-versions)
1. [Maven Configuration](#maven-configuration)
1. [Usage](#usage)
    1. [Mocking static methods](#mocking-static-method)
        1. [Verifying Behavior](#how-to-verify-behavior)
        1. [Argument Matchers](#how-to-use-argument-matchers)
        1. [Verifying exact number of calls](#how-to-verify-exact-number-of-calls)
        1. [Stub void static method to throw exception](#how-to-stub-void-static-method-to-throw-exception)
        1. [Full example for mocking, stubbing & verifying static method](#a-full-example-for-mocking-stubbing--verifying-static-method)
    1. [Partial Mocking](#partial-mocking)
        1. [Verifying Behavior](#how-to-verify-behavior-1)
        1. [Verifying Private Behavior](#how-to-verify-private-behavior)
        1. [Mock construction of new objects](#how-to-mock-construction-of-new-objects)
        1. [Verifying construction of new objects](#how-to-verify-construction-of-new-objects)
        1. [Using Argument Matchers](#use-argument-matchers-1)
        1. [Spying](#a-full-example-of-spying)
        1. [Partial mocking of a private method](#a-full-example-of-partial-mocking-of-a-private-method)
1. [Mockito Inline Mock Maker](#mockito-mock-maker-inline)
1. [Further Information](#further-information)
1. [Mockito 1.7](Mockito-Usage-Legacy)

## Introduction ##
Basically, PowerMock provides a class called "PowerMockito" for creating mock/object/class and initiating verification, and expectations, everything else you can still use Mockito to setup and verify expectation (e.g. times(), anyInt()).

All usages require `@RunWith(PowerMockRunner.class)` and `@PrepareForTest` annotated at class level.

## Supported versions ##

**Note that Mockito2 support is currently experimental**

PowerMock version 1.7.0 and upper has experimental support of Mockito 2.

A lot of issues are not resolved still. PowerMock uses internal Mockito API, but at least it possible to use both mocking framework together. 

PowerMock team working on full Mockito 2 with Mockito team. ([#726](https://github.com/powermock/powermock/issues/726), [#mockito/1110](https://github.com/mockito/mockito/issues/1110))  


<table>
<tr><th align='left'> <b><u>Mockito</u></b></th><th align='left'><b><u>PowerMock</u></b></th></tr>
<tr><td>2.8.0-2.8.9</td><td>1.7.x</td></tr>
<tr><td>2.7.5</td><td>1.7.0RC4</td></tr>
<tr><td>2.4.0</td><td>1.7.0RC2</td></tr>
<tr><td>2.0.0-beta - 2.0.42-beta</td><td>1.6.5-1.7.0RC</td></tr>
<tr><td>1.10.8 - 1.10.x</td><td>1.6.2 - 2.0</td></tr>
<tr><td>1.9.5-rc1 - 1.9.5</td><td>1.5.0 - 1.5.6</td></tr>
<tr><td>1.9.0-rc1 & 1.9.0</td><td>1.4.10 - 1.4.12</td></tr>
<tr><td>1.8.5</td><td>1.3.9 - 1.4.9</td></tr>
<tr><td>1.8.4</td><td>1.3.7 & 1.3.8</td></tr>
<tr><td>1.8.3</td><td>1.3.6</td></tr>
<tr><td>1.8.1 & 1.8.2</td><td>1.3.5</td></tr>
<tr><td>1.8 </td><td>1.3</td></tr>
<tr><td>1.7 </td><td>1.2.5</td></tr>
</table>

## Maven Configuration ##

### JUnit ###
  * [Mockito JUnit Maven setup](Mockito-Maven)
  * [Mockito2 JUnit Maven setup](Mockito-2-Maven)
  
### TestNG ###
  * [Mockito TestNG Maven setup](Mockito-2-Maven#TestNG)
  * [Mockito2 TestNG Maven setup](Mockito-2-Maven#TestNG)
  

## Usage ##
In the examples below we don't use static imports for the method in the Mockito or PowerMockito API for better understanding of where the methods are located. However we strongly encourage you to statically import the methods in your real test cases for improved readability.

Notes: Mockito team added ability to mock [mocking of final classes/methods](https://github.com/mockito/mockito/wiki/What%27s-new-in-Mockito-2#mock-the-unmockable-opt-in-mocking-of-final-classesmethods) in  Mockito 2.1.0. PowerMock support this feature since PowerMock 1.7.0 (tested with Mockito 2.8.9). The feature can be enable with using [PowerMock Configuration](#mockito-mock-maker-inline). If you use Mockito 2, it is recommended to use Mockito for mocking final methods/classes. 

### Mocking Static Method ###
How to mock and stub:
1. Add `@PrepareForTest` at class level.
  
  ```java
  @PrepareForTest(Static.class) // Static.class contains static methods
  ```
1. Call `PowerMockito.mockStatic()` to mock a static class (use `PowerMockito.spy(class)` to mock a specific method):
  
  ```java
  PowerMockito.mockStatic(Static.class);
  ```
1. Just use Mockito.when() to setup your expectation:
  
  ```java
  Mockito.when(Static.firstStaticMethod(param)).thenReturn(value);
  ```

Note: If you need to mock classes loaded by the java system/bootstrap classloader (those defined in the java.lang or java.net etc) you need to use [this](MockSystem.md) approach.

#### How to verify behavior ####
Verification of a static method is done in two steps.
  1. First call `PowerMockito.verifyStatic(Static.class) `to start verifying behavior and then
  1. Call the static method of the `Static.class` to verify.
For example:

```java
PowerMockito.verifyStatic(Static.class); // 1
Static.firstStaticMethod(param); // 2
```

Important: You need to call `verifyStatic(Static.class)` per method verification.

#### How to use argument matchers ####
Mockito matchers are may still applied to a PowerMock mock.  For example, using custom argument matchers per mocked static method:

```java
PowerMockito.verifyStatic(Static.class);
Static.thirdStaticMethod(Mockito.anyInt());
```

#### How to verify exact number of calls ####
You can still use Mockito.VerificationMode (e.g Mockito.times(x)) with `PowerMockito.verifyStatic(Static.class, Mockito.times(2))`:

```java
PowerMockito.verifyStatic(Static.class, Mockito.times(1));
```

#### How to stub void static method to throw exception ####
If not private do:

```java
PowerMockito.doThrow(new ArrayStoreException("Mock error")).when(StaticService.class);
StaticService.executeMethod();
```
Note that you can do the same for final classes/methods:

```java
PowerMockito.doThrow(new ArrayStoreException("Mock error")).when(myFinalMock).myFinalMethod();
```
For private methods use PowerMockito.when, e.g.:

```java
when(tested, "methodToExpect", argument).thenReturn(myReturnValue);
```

#### A full example for mocking, stubbing & verifying static method ####
```java
@RunWith(PowerMockRunner.class)
@PrepareForTest(Static.class)
public class YourTestCase {
    @Test
    public void testMethodThatCallsStaticMethod() {
        // mock all the static methods in a class called "Static"
        PowerMockito.mockStatic(Static.class);
        // use Mockito to set up your expectation
        Mockito.when(Static.firstStaticMethod(param)).thenReturn(value);
        Mockito.when(Static.secondStaticMethod()).thenReturn(123);

        // execute your test
        classCallStaticMethodObj.execute();

        // Different from Mockito, always use PowerMockito.verifyStatic(Class) first
        // to start verifying behavior
        PowerMockito.verifyStatic(Static.class, Mockito.times(2));
        // IMPORTANT:  Call the static method you want to verify
        Static.firstStaticMethod(param);


        // IMPORTANT: You need to call verifyStatic(Class) per method verification, 
        // so call verifyStatic(Class) again
        PowerMockito.verifyStatic(Static.class); // default times is once
        // Again call the static method which is being verified 
        Static.secondStaticMethod();

        // Again, remember to call verifyStatic(Class)
        PowerMockito.verifyStatic(Static.class, Mockito.never());
        // And again call the static method. 
        Static.thirdStaticMethod();
    }
}
```

### Partial Mocking ###
You can use PowerMockito to partially mock a method using PowerMockito.spy. Be careful (the following is taken from the Mockito docs and applies to PowerMockito as well):

Sometimes it's impossible to use the standard `when(..)` method for stubbing spies. Example:

```java
List list = new LinkedList();
List spy = spy(list);
//Impossible: real method is called so spy.get(0) throws IndexOutOfBoundsException (the list is yet empty)
when(spy.get(0)).thenReturn("foo");

//You have to use doReturn() for stubbing
doReturn("foo").when(spy).get(0);
```

### How to verify behavior ###

Just use Mockito.vertify() for standard verification:

```java
Mockito.verify(mockObj, times(2)).methodToMock();
```

### How to verify private behavior ###
Use PowerMockito.verifyPrivate(), e.g.

```java
verifyPrivate(tested).invoke("privateMethodName", argument1);
```

This also works for private static methods.

### How to mock construction of new objects ###
Use PowerMockito.whenNew, e.g.

```java
whenNew(MyClass.class).withNoArguments().thenThrow(new IOException("error message"));
```
Note that you must prepare the class _creating_ the new instance of `MyClass` for test, not the `MyClass` itself. E.g. if the class doing `new MyClass()` is called X then you'd have to do `@PrepareForTest(X.class)` in order for `whenNew` to work:

```java
@RunWith(PowerMockRunner.class)
@PrepareForTest(X.class)
public class XTest {
        @Test
        public void test() {
                whenNew(MyClass.class).withNoArguments().thenThrow(new IOException("error message"));

                X x = new X();
                x.y(); // y is the method doing "new MyClass()"
               
                ..
        }
}
```

### How to verify construction of new objects ###
Use PowerMockito.verifyNew, e.g.

```java
verifyNew(MyClass.class).withNoArguments();
```

### How to use argument matchers ###
Mockito matchers are may still applied to a PowerMock mock:

```java
Mockito.verify(mockObj).methodToMock(Mockito.anyInt());  
```


### A full example of spying ###
```java
@RunWith(PowerMockRunner.class)
// We prepare PartialMockClass for test because it's final or we need to mock private or static methods
@PrepareForTest(PartialMockClass.class)
public class YourTestCase {
    @Test
    public void spyingWithPowerMock() {        
        PartialMockClass classUnderTest = PowerMockito.spy(new PartialMockClass());

        // use Mockito to set up your expectation
        Mockito.when(classUnderTest.methodToMock()).thenReturn(value);

        // execute your test
        classUnderTest.execute();

        // Use Mockito.verify() to verify result
        Mockito.verify(mockObj, times(2)).methodToMock();
    }
}
```

### A full example of partial mocking of a private method ###
(Available in PowerMock version 1.3.6+)

```java
@RunWith(PowerMockRunner.class)
// We prepare PartialMockClass for test because it's final or we need to mock private or static methods
@PrepareForTest(PartialMockClass.class)
public class YourTestCase {
    @Test
    public void privatePartialMockingWithPowerMock() {        
        PartialMockClass classUnderTest = PowerMockito.spy(new PartialMockClass());

        // use PowerMockito to set up your expectation
        PowerMockito.doReturn(value).when(classUnderTest, "methodToMock", "parameter1");

        // execute your test
        classUnderTest.execute();

        // Use PowerMockito.verify() to verify result
        PowerMockito.verifyPrivate(classUnderTest, times(2)).invoke("methodToMock", "parameter1");
    }
}
```

## Mockito mock-maker-inline ##

```
Feature available as of PowerMock 1.7.0
```

The Mockito team added the support for [mocking of final classes/methods](https://github.com/mockito/mockito/wiki/What%27s-new-in-Mockito-2#mock-the-unmockable-opt-in-mocking-of-final-classesmethods) in Mockito 2.1.0. This feature can be enabled in PowerMock by adding the following file 
`src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker` containing a single line: 

```
mock-maker-inline
```

PowerMock implements its own `MockMaker` which leads to incompatibility with Mockito `mock-maker-inline`, even if PowerMock is just added as a dependency and not used. If two `org.mockito.plugins.MockMaker` exist in path then any only one can be used, which one is undetermined.
  
PowerMock can however delegate calls to another `MockMaker`, and for then tests are run without PowerMock. 
Since PowerMock 1.7.0 this can be configured with using the [PowerMock Configuration](PowerMock-Configuration).
 
The `MockMaker` can be configured by creating the file `org/powermock/extensions/configuration.properties` and setting:
 
```properties
mockito.mock-maker-class=mock-maker-inline
``` 

Example of using Mockito `mock-maker-inline` with PowerMock:
https://github.com/powermock/powermock-examples-maven/tree/master/mockito2

## Further information ##
Have a look at the [source](https://github.com/powermock/powermock/tree/master/tests/mockito/junit4/src/test/java/samples/powermockito/junit4) in GitHub for examples. Also read the PowerMockito related [blog](http://blog.jayway.com/2009/10/28/untestable-code-with-mockito-and-powermock/) at the [Jayway team blog](http://blog.jayway.com/).