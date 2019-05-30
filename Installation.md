[[Home]] > [[Getting started]] > **Installation**

### Introduction
This page will describe all available packages.

### Packages
[AssertNet](https://www.nuget.org/packages/AssertNet/)  
[AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/)  
[AssertNet.Core](https://www.nuget.org/packages/AssertNet.Core/)  
  
### Use cases
##### Testing frameworks
Since version 2.0.0 we merged all seperate framework specific packages into one package: [AssertNet](https://www.nuget.org/packages/AssertNet/). Use this package if you simply want to write assertions.

##### Moq
Currently we support 1 mocking framework: Moq. If you want to write AssertNET assertions for Moq you should use the [AssertNet.Moq](https://www.nuget.org/packages/AssertNet.Moq/) package.
##### Extension
If you want to add your own assertions which can directly be used using AssertNET syntax (`AssertThat`) or want to add support to another testing framework, you will need the [AssertNet.Core](https://www.nuget.org/packages/AssertNet.Core/) package. Consider reading [[Custom assertions]] or [[Support new framework]].

### Installation
If you have decided which package(s) you need, you can install them manually into your project or through Visual Studio by clicking _Project > Manage NuGet Packages... > Browse_ and searching for _AssertNet_ and installing your desired package.

**Continue reading:** [[Your first assertion]]