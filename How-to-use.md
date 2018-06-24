### Downloads
Currently there are four different NuGet packages available (for different testing frameworks):  
[AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)  
[AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)  
[AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)  
[AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/)  
  
There is also a fifth NuGet package available: [AssertNet.Core](https://www.nuget.org/packages/AssertNet.Core/), which contains all implementations of the custom assertions. This package can be used for adding support to other .NET testing frameworks. More information about this will be available on the wiki.

### Usage
Grab one of the available version mentioned in the __Downloads__ section above.  
Add the following line to the test files where you intend to use _AssertNET_ depending on your version:  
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