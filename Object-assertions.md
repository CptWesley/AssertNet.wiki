[[Home]] > [[Assertions]] > **Object assertions**

### Subcategories
* [[Enumerable assertions]]
* [[String assertions]]
* [[Numeric assertions]]
* [[Boolean assertions]]

### Introduction
This page shall contain documentation for all assertions made about objects.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
<details><summary>IsEqualTo(object)</summary><p>

###### Description
Checks that two objects are equal.

###### Examples

```cs
AssertThat(5).IsEqualTo(5);
```
</p></details>

<details><summary>IsNotEqualTo(object)</summary><p>

###### Description
Checks that two objects are not equal.

###### Examples

```cs
AssertThat(1).IsNotEqualTo(2);
```
</p></details>