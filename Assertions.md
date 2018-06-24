[[Home]] > **Assertions**

### Subcategories
* [[Object assertions]]
  * [[Enumerable assertions]]
  * [[String assertions]]
  * [[Numeric assertions]]
  * [[Boolean assertions]]
* [[Invocation assertions]]
* [[Mock assertions]]

### Introduction
This page describes how you can write assertions using AssertNET.

### Chaining
It is good to know that **most** AssertNET conditions can be chained. This means you can for example write assertions like this:
```cs
AssertThat(4)
	.IsLesserThan(10)
	.IsGreaterThan(0)
	.IsInRange(0, 10);
```
This is also true for the [AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/) package:
```cs
AssertThat(someMock)
	.HasInvoked(x => x.Stub1()).Once()
	.HasInvoked(x => x.Stub2()).Never();
```

### Custom messages
It is possible to supply **optional** custom failure messages with the following syntax:
```cs
AssertThat(4)
	.IsLesserThan(10, "Smaller than 10 assertion.")
	.IsGreaterThan(0, "Greater than 0 assertion.")
	.IsInRange(0, 10, "In range 0-10 assertion.");
```