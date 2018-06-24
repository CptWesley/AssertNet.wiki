[[Home]] > [[Getting started]] > **Your first assertion**

### Introduction
This page will describe how you can write your first assertions.

### Downloads
Start of by making sure you have read [[Installation]] page.

### Usage
Depending on the package selected add one of the following line to the top of your file:  
For xUnit:  
```cs
using static AssertNet.Xunit.Assertions;
```  
For NUnit:  
```cs
using static AssertNet.NUnit.Assertions;
```  
For MSTest:  
```cs
using static AssertNet.MSTest.Assertions;
```  
For Moq:  
```cs
using static AssertNet.Moq.Assertions;
```  
Start writing your new assertions:
```cs
AssertThat(3).IsEqualTo(3);
AssertThat(() => DoWackyStuff()).ThrowsException<EvilException>().HasMessage("Something bad went wrong.");
AssertThat("Hello world!").StartsWith("Hello");
AssertThat(new int[] { 1, 2, 3 }).HasSize(3).ContainsExactlyInAnyOrder(2, 3, 1);
AssertThat(someMock).HasInvoked(x => x.SomeStubbedFunction()).Once();
```
**Continue reading:** [[Assertions]]