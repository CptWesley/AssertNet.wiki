[[Home]] > [[Assertions]] > [[Object assertions]] > **Boolean assertions**

### Introduction
This page will contain documentation for all assertions made about booleans. These assertions extend the assertions found at the [[Object assertions]] page.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
<details><summary>IsTrue()</summary><p>

###### Description
Checks if a boolean value is true.

###### Examples

```cs
bool isOn = true;
AssertThat(isOn).IsTrue();
```
</p></details>

### Assertions
<details><summary>IsFalse()</summary><p>

###### Description
Checks if a boolean value is false.

###### Examples

```cs
bool isOn = false;
AssertThat(isOn).isFalse();
```
</p></details>