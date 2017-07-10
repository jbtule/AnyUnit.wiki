***

#Philosophy

The goal of AnyUnit is not to reinvent the wheel, but to provide unified testing across all targetable .net platforms. The core library and test runner code are limited and target the broadest possible PCL profile to maximize portability.

#Components
The repository is divided into four sections.
 * **AnyUnit** - _The Core Library and Runner Logic_
 * **Runner** - _The Unified Runner executable and satellite executables_
 * **WhoTestsTheTesters** - _Test Projects and Scripts to Test AnyUnit_
 * **Contrib** - _Extensions to the Core Library_

##AnyUnit
  - Test Fixtures patterned after XUnit, fixture is allocated and disposed for each test.
  - Tests and Fixtures can be parameterized
  - Tests can return a bool (true for pass, false for fail), which makes describing an example based parameterized test and fscheck random property test at the same time doable.
  - Fixtures implement `IAssertionHelper` properties to provide tests access to `IAssert` and `ILog` _Not sure about this design especially when Setup and Teardown are not provided.
  - `IAssert` provides `AssertTrue`, `AssertFalse`, `Ignore` in the Core Library. `Fail` and `Okay` are provide for more complex assertion extension methods.
  - PCL Profile136 targets .net4.0=<, WinPhone, Silverlight 5, WinRT 8, Xamarin.IOs and Xamarin.Andriod.
  - .Net Standard 1.3 targets .net 4.6, Xamarin.IOS 10.0, Xamarin.Andriod 7.0, Universal Windows Platform 10.

##Runnner
  - The current design is that that Main runner is self hosting Nancy console runner, platform runners just need to send Http posts & gets back. Main Runner launches satellite runners that connect back with list of tests to be run and then runs the tests and results return asynchronously. 
  - Console output unifies output for matching tests so that it's easier to read. Should be doable because we have the full list of tests.
  - Output console, json, with extension of possibley nunit xml or xunit xml
  - See More [[anyunit-runner.exe]]

##WhoTestsTheTesters
  - The most basic test runner is RoughRunner. It's a .net executable for verifying the Core Testing works. Rough runner uses naming conventions to determine if the test results are correct or invalid.
  - ConventionTestProcessor runs through the json test output
  - Gallio Adapter would be nice, especially a basic .net 4.0 one during development as we could use existing test runners.
  - Continuous Integration,
     - Travis-CI is setup to test Mono on Mac OS X.
     - Appveyor-CI it runs Windows server 2012 with a full suite dev of tools.

##Contrib
  - AnyUnit.Constraints is a straight PCL port of NUnit Constraints that just removes features not present in the PCL Profile136, .net Standard 1.3
  - AnyUnit.Style.Xunit is a port of Xunit assertions and uses the extensibility of the AnyUnit test runner to do discovery of [Fact] more like xunit. Because AnyUnit injects it's assertion provider into each fixture, xunit style tests should inherit from TestsClass (which is available in the real xunit framework) or add IAssertionHelper to an existing base class.
  - AnyUnit.Style.FsUnit is a port of FsUnit, depends on AnyUnit Constraints, targets Profile47, .net Standard 1.6