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
AssertThat(mock).HasInvoked(x => x.GetInt()).Exactly(2); // fails.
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
AssertThat(mock).HasAssigned(x => x.Val = 3).Exactly(2); // fails.
```
</p></details>

<details><summary>HasNotPerformedOtherInvocations()</summary><p>

###### Description
Checks that no other invocations or assignments have been performed besides the ones already checked.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Object.Val = 368;
AssertThat(mock)
    .HasAssigned(x => x.Val = 368).Once()
    .HasNotPerformedOtherInvocations(); // passes.
```
</p></details>

#### Invocations
<details><summary>Never()</summary><p>

###### Description
Checks if a method has never been invoked.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
AssertThat(mock).HasInvoked(x => x.GetInt()).Never(); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Never(); // fails.
```
</p></details>

<details><summary>Once()</summary><p>

###### Description
Checks if a method has been invoked only once.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Once(); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Once(); // fails.
```
</p></details>

<details><summary>AtLeastOnce()</summary><p>

###### Description
Checks if a method has been invoked at least once.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtLeastOnce(); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtLeastOnce(); // passes.
```
</p></details>

<details><summary>AtMostOnce()</summary><p>

###### Description
Checks if a method has been invoked at most once.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMostOnce(); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMostOnce(); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMostOnce(); // fails.
```
</p></details>

<details><summary>AtLeast(int)</summary><p>

###### Description
Checks if a method has been invoked at least the given amount of times.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
mock.Object.GetInt();
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtLeast(2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtLeast(2); // passes.
```
</p></details>

<details><summary>AtMost(int)</summary><p>

###### Description
Checks if a method has been invoked at most the given amount of times.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMost(2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMost(2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMost(2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).AtMost(2); // fails.
```
</p></details>

<details><summary>Exactly(int)</summary><p>

###### Description
Checks if a method has been invoked at the given amount of times.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
mock.Object.GetInt();
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Exactly(2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Exactly(2); // fails.
```
</p></details>

<details><summary>Between(int, int)</summary><p>

###### Description
Checks if the invocation count of a method is between 2 given values.

###### Examples
```cs
Mock<IMockable> mock = new Mock<IMockable>();
mock.Setup(x => x.GetInt()).Returns(42);
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Between(1, 2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Between(1, 2); // passes.
mock.Object.GetInt();
AssertThat(mock).HasInvoked(x => x.GetInt()).Between(1, 2); // fails.
```
</p></details>