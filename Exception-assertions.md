[[Home]] > [[Assertions]] > **Exception assertions**

### Introduction
This page will contain documentation for all assertions made about invocations.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
<details><summary>DoesNotThrowException()</summary><p>

###### Description
Checks if an action does not throw an exception.

###### Examples

```cs
AssertThat(() => ExecuteMethod()).DoesNotThrowException();
```
</p></details>

<details><summary>DoesNotThrowException(T)</summary><p>

###### Description
Checks if an action does not throw an exception of the given type.

###### Examples

```cs
AssertThat(() => ExecuteMethod()).DoesNotThrowException(typeof(ArgumentException)); // passes.
AssertThat(() => ExecuteMethod()).DoesNotThrowException<ArgumentException>();       // passes.
AssertThat(() => throw new ArgumentException()).DoesNotThrowException<Exception>(); // fails.
```
</p></details>

<details><summary>DoesNotThrowExactlyException(T)</summary><p>

###### Description
Checks if an action does not throw an exception of exactly the given type.

###### Examples

```cs
AssertThat(() => throw new ArgumentException()).DoesNotThrowExactlyException(typeof(Exception)); // passes.
AssertThat(() => throw new ArgumentException()).DoesNotThrowExactlyException<Exception>();       // passes.
```
</p></details>
