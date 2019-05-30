[[Home]] > [[Assertions]] > [[Object assertions]] > **Boolean assertions**

### Introduction
This page will contain documentation for all assertions made about booleans. These assertions extend the assertions found at the [[Object assertions]] page.

### Requirements
Using these assertions requires the following package to be installed in your project: [AssertNet](https://www.nuget.org/packages/AssertNet/)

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

<details><summary>IsFalse()</summary><p>

###### Description
Checks if a boolean value is false.

###### Examples

```cs
bool isOn = false;
AssertThat(isOn).isFalse();
```
</p></details>