# Using PowerMock with EasyMock #

http://www.easymock.org/

EasyMock provides MockObjects for interfaces by generating them on the fly using Java's Dynamic Proxy mechanism.

## Extension ##

PowerMock extends EasyMock with static mocking and setting expectations on constructors.

## Supported versions ##
<table>
<blockquote><tr><th align='left'> <b><u>EasyMock</u></b></th><th align='left'><b><u>PowerMock</u></b></th></tr>
<tr><td>3.4</td><td>1.6.3+</td></tr>
<tr><td>3.3</td><td>Supported in 1.6.0 if you depend on cglib-nodep 2.2.2</td></tr>
<tr><td>3.0 - 3.2</td><td>1.3.9 - 1.6.0</td></tr>
<tr><td>2.5.x</td><td>1.3.7 & 1.3.8</td></tr>
<tr><td>2.4.x or older</td><td>1.3.6</td></tr>
</table>

## Maven Configuration ##

### JUnit ###
  * [EasyMock JUnit Maven setup](EasyMock-Maven)

### TestNG ###
  * [EasyMock TestNG Maven setup](EasyMock-Maven)

## Usage ## 
* [Mock Static](MockStatic)
* [Mock Final](MockFinal)
* [Mock Private](MockPrivate)
* [Mock New](MockConstructor)
* [Mock Partial](MockPartial)
* [Replay and verify all](ReplayAllAndVerifyAll)