[[Home]] > [[Getting started]] > **Installation**

### Introduction
This page will describe all available packages.

### Packages
[AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)  
[AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)  
[AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)  
[AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/)  
[AssertNet.Core](https://www.nuget.org/packages/AssertNet.Core/)  
  
### Use cases
##### Testing frameworks
There exist 3 packages dedicated to bringing support for AssertNET assertions to testing frameworks, these are: [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/), [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/) and [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/). Use one of these if you simply want to write tests using AssertNET.
##### Moq
Currently we support 1 mocking framework: Moq. If you want to write AssertNET assertions for Moq you should use the [AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/) package.
##### Extension
If you want to add your own assertions which can directly be used using AssertNET syntax (`AssertThat`) or want to add support to another testing framework, you will need the [AssertNet.Core](https://www.nuget.org/packages/AssertNet.Core/) package. Consider reading [[Custom assertions]] or [[Support new framework]].

### Installation
If you have decided which package(s) you need, you can install them manually into your project or through Visual Studio by clicking _Project > Manage NuGet Packages... > Browse_ and searching for _AssertNet_ and installing your desired package.

**Continue reading:** [[Your first assertion]]