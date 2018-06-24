[[Home]] > [[Assertions]] > **Mock assertions**

### Introduction
This page will contain documentation for all assertions made about mocks.

### Requirements
Using these assertions requires the [AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/) package to be installed into your project.

### Assertions
#### Mocks
<details><summary>HasInvoked(Expression)</summary><p>

###### Description
Creates an assertion to check if a method has been invoked on a mock.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
AssertThat(mock).HasInvoked(x => x.GetInt()).Never(); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Once(); // passes.
AssertThat(mock).HasInvoked(x => x.GetInt()).Times(2); // fails.
```
</p></details>

<details><summary>HasAssigned(Action)</summary><p>

###### Description
Creates an assertion to check if a field has been set on a mock.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
AssertThat(mock).HasAssigned(x => x.Val = 3).Never(); // passes.
mock.Object.Val = 3;
AssertThat(mock).HasAssigned(x => x.Val = 3).Once(); // passes.
AssertThat(mock).HasAssigned(x => x.Val = 3).Times(2); // fails.
```
</p></details>

#### Invocations