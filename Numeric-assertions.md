[[Home]] > [[Assertions]] > [[Object assertions]] > **Numeric assertions**

### Introduction
This page will contain documentation for all assertions made about numbers. These assertions extend the assertions found at the [[Object assertions]] page.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
<details><summary>IsGreaterThan(double)</summary><p>

###### Description
Checks if a numeric value is greater than a given double.

###### Examples

```cs
AssertThat(5).IsGreaterThan(3); // passes.
AssertThat(5).IsGreaterThan(5); // fails.
```
</p></details>

<details><summary>IsGreaterThanOrEqualTo(double)</summary><p>

###### Description
Checks if a numeric value is greater than or equal to a given double.

###### Examples

```cs
AssertThat(42)
	.IsGreaterThanOrEqualTo(13)  // passes.
	.IsGreaterThanOrEqualTo(42)  // passes.
	.IsGreaterThanOrEqualTo(50); // fails.
```
</p></details>

<details><summary>IsLesserThan(double)</summary><p>

###### Description
Checks if a numeric value is lesser than a given double.

###### Examples

```cs
AssertThat(2).IsLesserThan(3); // passes.
AssertThat(2).IsLesserThan(2); // fails.
```
</p></details>

<details><summary>IsLesserThanOrEqualTo(double)</summary><p>

###### Description
Checks if a numeric value is lesser than or equal to a given double.

###### Examples

```cs
AssertThat(13)
	.IsLesserThanOrEqualTo(42)  // passes.
	.IsLesserThanOrEqualTo(13)  // passes.
	.IsLesserThanOrEqualTo(10); // fails.
```
</p></details>

<details><summary>IsZero()</summary><p>

###### Description
Checks if a numeric value is equal to 0.

###### Examples

```cs
AssertThat(0).IsZero();   // passes.
AssertThat(435).IsZero(); // fails.
```
</p></details>

<details><summary>IsPositive()</summary><p>

###### Description
Checks if a numeric value is greater than 0.

###### Examples

```cs
AssertThat(33).IsPositive(); // passes.
AssertThat(0).IsPositive();  // fails.
```
</p></details>

<details><summary>IsPositiveOrZero()</summary><p>

###### Description
Checks if a numeric value is greater than or equal to 0.

###### Examples

```cs
AssertThat(33).IsPositiveOrZero();  // passes.
AssertThat(0).IsPositiveOrZero();   // passes.
AssertThat(-33).IsPositiveOrZero(); // fails.
```
</p></details>

<details><summary>IsNegative()</summary><p>

###### Description
Checks if a numeric value is lesser than 0.

###### Examples

```cs
AssertThat(-1).IsNegative(); // passes.
AssertThat(0).IsNegative();  // fails.
```
</p></details>

<details><summary>IsNegativeOrZero()</summary><p>

###### Description
Checks if a numeric value is lesser than or equal to 0.

###### Examples

```cs
AssertThat(-2).IsNegativeOrZero(); // passes.
AssertThat(0).IsNegativeOrZero();  // passes.
AssertThat(1).IsNegativeOrZero();  // fails.
```
</p></details>

<details><summary>IsInRange(double, double)</summary><p>

###### Description
Checks if a numeric value is within a given range. The range given is inclusive.

###### Examples

```cs
AssertThat(5).IsInRange(0, 10);  // passes.
AssertThat(0).IsInRange(0, 10);  // passes.
AssertThat(10).IsInRange(0, 10); // passes.
AssertThat(11).IsInRange(0, 10); // fails.
```
</p></details>

<details><summary>IsNotInRange(double, double)</summary><p>

###### Description
Checks if a numeric value is not within a given range. The range given is inclusive.

###### Examples

```cs
AssertThat(11).IsNotInRange(0, 10); // passes.
AssertThat(-1).IsNotInRange(0, 10); // passes.
AssertThat(5).IsNotInRange(0, 10);  // fails.
AssertThat(0).IsNotInRange(0, 10);  // fails.
AssertThat(10).IsNotInRange(0, 10); // fails.
```
</p></details>

<details><summary>IsEqualTo(double, double)</summary><p>

###### Description
Checks if a numeric value is equal to another numeric value given a certain margin.

###### Examples

```cs
AssertThat(12).IsEqualTo(10, 2); // passes.
AssertThat(12).IsEqualTo(10, 1); // fails.
```
</p></details>