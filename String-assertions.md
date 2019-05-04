[[Home]] > [[Assertions]] > [[Object assertions]] > **String assertions**

### Introduction
This page will contain documentation for all assertions made about strings. These assertions extend the assertions found at the [[Object assertions]] page.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
<details><summary>IsEqualToIgnoringCase(string)</summary><p>

###### Description
Checks if a string is equal to a different string when ignoring cases.

###### Examples

```cs
AssertThat("Hello world!").IsEqualToIgnoringCase("hello world!"); // passes.
AssertThat("Hello world!").IsEqualToIgnoringCase("hello mars!");   // fails.
```
</p></details>

<details><summary>IsNotEqualToIgnoringCase(string)</summary><p>

###### Description
Checks if a string is not equal to a different string when ignoring cases.

###### Examples

```cs
AssertThat("Hello world!").IsNotEqualToIgnoringCase("hello mars!"); // passes.
AssertThat("Hello world!").IsNotEqualToIgnoringCase("hello world!");   // fails.
```
</p></details>

<details><summary>Contains(string)</summary><p>

###### Description
Checks if a string contains a given substring.

###### Examples

```cs
AssertThat("Hello world!").Contains("world"); // passes.
AssertThat("Hello world!").Contains("Bye");   // fails.
```
</p></details>

<details><summary>DoesNotContain(string)</summary><p>

###### Description
Checks if a string does not contain a given substring.

###### Examples

```cs
AssertThat("Hello world!").DoesNotContain("Bye");   // passes.
AssertThat("Hello world!").DoesNotContain("world"); // fails.
```
</p></details>

<details><summary>ContainsIgnorningCase(string)</summary><p>

###### Description
Checks if a string contains a given substring in a case-insensitive manner.

###### Examples

```cs
AssertThat("Hello world!").ContainsIgnorningCase("World"); // passes.
AssertThat("Hello world!").Contains("World"); // fails.
```
</p></details>

<details><summary>DoesNotContainIgnorningCase(string)</summary><p>

###### Description
Checks if a string does not contain a given substring in a case-insensitive manner.

###### Examples

```cs
AssertThat("Hello world!").DoesNotContain("World");              // passes.
AssertThat("Hello world!").DoesNotContainIgnorningCase("World"); // fails.
```
</p></details>

<details><summary>ContainsPattern(string)</summary><p>

###### Description
Checks if a string contains a given pattern.

###### Examples

```cs
AssertThat("Hello world!").ContainsPattern(@".+");     // passes.
AssertThat("Hello world!").ContainsPattern(@"[0-9]+"); // fails.
```
</p></details>

<details><summary>DoesNotContainPattern(string)</summary><p>

###### Description
Checks if a string does not contain a given pattern.

###### Examples

```cs
AssertThat("Hello world!").DoesNotContainPattern(@"[0-9]+"); // passes.
AssertThat("Hello world!").DoesNotContainPattern(@".+");     // fails.
```
</p></details>

<details><summary>StartsWith(string)</summary><p>

###### Description
Checks if a string starts with a given substring.

###### Examples

```cs
AssertThat("Hello world!").StartsWith("Hello"); // passes.
AssertThat("Hello world!").StartsWith("world"); // fails.
```
</p></details>

<details><summary>DoesNotStartWith(string)</summary><p>

###### Description
Checks if a string does not start with a given substring.

###### Examples

```cs
AssertThat("Hello world!").DoesNotStartWith("fbjnd"); // passes.
AssertThat("Hello world!").DoesNotStartWith("Hello"); // fails.
```
</p></details>

<details><summary>StartsWithIgnoringCase(string)</summary><p>

###### Description
Checks if a string starts with a given substring in a case-insensitive manner.

###### Examples

```cs
AssertThat("Hello world!").StartsWithIgnoringCase("hello"); // passes.
AssertThat("Hello world!").StartsWith("hello");             // fails.
```
</p></details>

<details><summary>DoesNotStartWithIgnoringCase(string)</summary><p>

###### Description
Checks if a string does not start with a given substring in a case-insensitive manner.

###### Examples

```cs
AssertThat("Hello world!").DoesNotStartWith("hello");             // passes.
AssertThat("Hello world!").DoesNotStartWithIgnoringCase("hello"); // fails.
```
</p></details>

<details><summary>EndsWith(string)</summary><p>

###### Description
Checks if a string ends with a given substring.

###### Examples

```cs
AssertThat("Hello world!").EndsWith("world!"); // passes.
AssertThat("Hello world!").EndsWith("Hello");  // fails.
```
</p></details>

<details><summary>DoesNotEndWith(string)</summary><p>

###### Description
Checks if a string does not end with a given substring.

###### Examples

```cs
AssertThat("Hello world!").DoesNotEndWith("Hello");  // passes.
AssertThat("Hello world!").DoesNotEndWith("world!"); // fails.
```
</p></details>

<details><summary>EndsWithIgnoringCase(string)</summary><p>

###### Description
Checks if a string ends with a given substring in a case-insensitive manner.

###### Examples

```cs
AssertThat("Hello world!").EndsWithIgnoringCase("World!"); // passes.
AssertThat("Hello world!").EndsWith("World!");             // fails.
```
</p></details>

<details><summary>DoesNotEndWithIgnoringCase(string)</summary><p>

###### Description
Checks if a string does not end with a given substring in a case-insensitive manner.

###### Examples

```cs
AssertThat("Hello world!").DoesNotEndWith("World!");             // passes.
AssertThat("Hello world!").DoesNotEndWithIgnoringCase("World!"); // fails.
```
</p></details>

<details><summary>IsEmpty()</summary><p>

###### Description
Checks if a string does not contain any characters.

###### Examples

```cs
AssertThat("").IsEmpty();             // passes.
AssertThat("Hello world!").IsEmpty(); // fails.
```
</p></details>

<details><summary>IsNotEmpty()</summary><p>

###### Description
Checks if a string contains any characters.

###### Examples

```cs
AssertThat("Hello world!").IsNotEmpty(); // passes.
AssertThat("").IsNotEmpty();             // fails.
```
</p></details>

<details><summary>IsNullOrEmpty()</summary><p>

###### Description
Checks if a string is either null or empty.

###### Examples

```cs
string str = null;
AssertThat(str).IsNullOrEmpty(); // passes.
AssertThat("").IsNullOrEmpty();  // passes.
AssertThat("a").IsNullOrEmpty(); // fails.
```
</p></details>

<details><summary>IsNotNullOrEmpty()</summary><p>

###### Description
Checks if a string is not null and not empty.

###### Examples

```cs
string str = null;
AssertThat("a").IsNotNullOrEmpty(); // passes.
AssertThat(str).IsNotNullOrEmpty(); // fails.
AssertThat("").IsNotNullOrEmpty();  // fails.
```
</p></details>

<details><summary>HasSize(int)</summary><p>

###### Description
Checks if a string has exactly the given length.

###### Examples

```cs
AssertThat("b").HasSize(1); // passes.
AssertThat("b").HasSize(1); // fails.
```
</p></details>

<details><summary>HasAtLeastSize(int)</summary><p>

###### Description
Checks if a string has at least the given length.

###### Examples

```cs
AssertThat("cd").HasAtLeastSize(2); // passes.
AssertThat("e").HasAtLeastSize(2);  // fails.
```
</p></details>

<details><summary>HasAtMostSize(int)</summary><p>

###### Description
Checks if a string has at most the given length.

###### Examples

```cs
AssertThat("fgh").HasAtMostSize(4);    // passes.
AssertThat("ijklm").HasAtMostSize(4);  // fails.
```
</p></details>