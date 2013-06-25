PclUnit

#Philosophy

The goal of PclUnit is not to reinvent the wheel, but to provide unified testing across all targetable .net platforms. The core library and test runner code are limited and target the broadest possible PCL profile to maximize portability.

#Components
The repository is divided into four sections.
 * **PclUnit** - _The Core Library and Runner Logic_
 * **Runner** - _The Unified Runner executable and satellite executables_
 * **WhoTestsTheTesters** - _Test Projects and Scripts to Test PclUnit_
 * **Contrib** - _Extensions to the Core Library_

##PclUnit
  - Test Fixtures patterned after XUnit, fixture is allocated and disposed for each test.
  - Tests and Fixtures can be parameterized
  - Fixtures implement `IAssertionHelper` properties to provide tests access to `IAssert` and `ILog` _Not sure about this design especially when Setup and Teardown are not provided.
  - `IAssert` provides `AssertTrue` and `AssertFalse` in the Core Library. `Fail` and `Okay` for extension.
  - PCL Profile targets .net4.0=<, WinPhone 7=<, Silverlight 4=<, WinRT, XBox. Hopefully will add Xamarin.IOS and Xamarin.Android
##Runnner
  - Main runner is self hosting SignalR, SignalR is ported to many programs so this might be okay. Main Runner launches satellite runners that connect back with list of tests to be run and then results asynchronously. 
  - Console output unifies output for matching tests
  - Output console, json, nunit xml or xunit xml

##WhoTestsTheTesters
  - Currently Checked in is RoughRunner a .net executable for verifying the Core Testing works, should be replaced when project can self host
  - Gallio Adapter would be nice

##Contrib
  - PclUnit.Constraints is a straight PCL port of NUnit Constraints