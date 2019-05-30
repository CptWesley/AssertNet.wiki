[[Home]] > [[Assertions]] > [[Object assertions]] > **Enumerable assertions**

### Introduction
This page will contain documentation for all assertions made about enumerables. These assertions extend the assertions found at the [[Object assertions]] page.

### Requirements
Using these assertions requires the following package to be installed in your project: [AssertNet](https://www.nuget.org/packages/AssertNet/)

### Assertions
<details><summary>IsEmpty()</summary><p>

###### Description
Checks if an enumerable is empty.

###### Examples

```cs
AssertThat(new int[] { }).IsEmpty();   // passes.
AssertThat(new int[] { 1 }).IsEmpty(); // fails.
```
</p></details>

**WIP**