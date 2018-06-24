[[Home]] > [[Assertions]] > **Exception assertions**

### Introduction
This page will contain documentation for all assertions made about invocations.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
#### Invocations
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
AssertThat(() => ExecuteMethod()).DoesNotThrowException(typeof(ArgumentException));
AssertThat(() => ExecuteMethod()).DoesNotThrowException<ArgumentException>();
AssertThat(() => throw new ArgumentException(string.Empty)).DoesNotThrowException<Exception>(); // fails.
```
</p></details>

<details><summary>DoesNotThrowExactlyException(T)</summary><p>

###### Description
Checks if an action does not throw an exception of exactly the given type.

###### Examples

```cs
AssertThat(() => throw new ArgumentException(string.Empty)).DoesNotThrowExactlyException(typeof(Exception)); // passes.
AssertThat(() => throw new ArgumentException(string.Empty)).DoesNotThrowExactlyException<Exception>();       // passes.
```
</p></details>

<details><summary>ThrowsException()</summary><p>

###### Description
Checks if an action does not throw an exception.

###### Examples

```cs
AssertThat(() => ExecuteMethod()).DoesNotThrowException();
```
</p></details>

<details><summary>ThrowsException(T)</summary><p>

###### Description
Checks if an action does throws an exception of the given type. This can also be subclass of the given type.

###### Examples

```cs
AssertThat(() => ExecuteMethod()).ThrowsException(typeof(ArgumentException));
AssertThat(() => ExecuteMethod()).ThrowsException<ArgumentException>();
AssertThat(() => throw new ArgumentException(string.Empty)).ThrowsException<Exception>(); // passes.
```
</p></details>

<details><summary>ThrowsExactlyException(T)</summary><p>

###### Description
Checks if an action does throws an exception of exactly the given type. This might **not** be a subclass of the given type.

###### Examples

```cs
AssertThat(() => throw new Exception()).ThrowsExactlyException(typeof(Exception));               // passes.
AssertThat(() => throw new Exception()).ThrowsExactlyException<Exception>();                     // passes.
AssertThat(() => throw new ArgumentException(string.Empty)).ThrowsExactlyException<Exception>(); // fails.
```
</p></details>

#### Exceptions
<details><summary>WithMessage(string)</summary><p>

###### Description
Checks if an exception has exactly the given message.

###### Examples

```cs
AssertThat(() => throw new Exception("hi")).ThrowsException().WithMessage("hi"); // passes.
AssertThat(() => throw new Exception()).ThrowsException().WithMessage("hi");     // fails.
```
</p></details>

<details><summary>WithMessageContaining(string)</summary><p>

###### Description
Checks if an exception has a message which contains the given substring.

###### Examples

```cs
AssertThat(() => throw new Exception("Hello world!")).ThrowsException().WithMessageContaining("world"); // passes.
```
</p></details>

<details><summary>WithNoInnerException()</summary><p>

###### Description
Checks if an exception has no inner exception.

###### Examples

```cs
AssertThat(() => throw new Exception()).ThrowsException().WithNoInnerException();                    // passes.
AssertThat(() => throw new Exception("", new Exception())).ThrowsException().WithNoInnerException(); // fails.
```
</p></details>

<details><summary>WithInnerException()</summary><p>

###### Description
Checks if an exception has an inner exception and continues asserting about the inner exception.

###### Examples

```cs
AssertThat(() => throw new Exception("", new Exception())).ThrowsException().WithInnerException(); // passes.
AssertThat(() => throw new Exception()).ThrowsException().WithInnerException();                  // fails.
```
</p></details>