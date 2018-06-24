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
#### IsEqualTo(object)
Checks that two objects are equal.
###### Examples
```cs
AssertThat(5).IsEqualTo(5);
```

#### IsNotEqualTo(object)
Checks that two objects are not equal.
###### Examples
```cs
AssertThat(5).IsNotEqualTo(3);
```