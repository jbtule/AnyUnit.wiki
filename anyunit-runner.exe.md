anyunit-runner.exe runs tests in aggregate by launching satellite runners that connect back via signalr.

```
Expected usage: pclunit-runner.exe runconfig <options>  configFile
<options> available:
  -o, --output=VALUE         Results File Output
      --noerror              Only return error code if the test runner has 
                               error
      --showsats             Show windows for satellite processes
      --teamcity             Team City results to Std out.
      --include=VALUE        Include only specified assemblies, fixtures, 
                               tests or categories by uniquename
      --exclude=VALUE        Exclude specified assemblies, fixtures, tests or 
                               categories by uniquename
```

An example config file looks like this.

```
# Run PCL tests
---
config:
  assemblies:
    - BasicTests\bin\Debug\BasicTests.dll
    - ConstraintsTests\bin\Debug\ConstraintsTests.dll
  platforms:
    - id: net40-x86
    - id: net40-x64 
    - id: net45-x86
    - id: net45-x64
    - id: sl50-x86
      assemblies:
        - SilverlightTests\bin\Debug\SilverlightTests.dll
    - id: sl50-x64
      assemblies:
        - SilverlightTests\bin\Debug\SilverlightTests.dll
```

In the config file you specify the assemblies with your PCL unit tests (path relative to this config file), the platforms you want to test against. Platform specific unit tests can also be included.

The ids are referenced from the app level default config (satellites.yml) that points to satellite runners.

```
- path: net40-x86\net-40-x86-full.exe
  id: net40-x86

- path: net40-x64\net-40-x64-full.exe
  id: net40-x64

- path: net45-x86\net-45-x86-full.exe
  id: net45-x86

- path: net45-x64\net-45-x64-full.exe
  id: net45-x64

- path: sl50-x86\sl-50-x86.exe
  id: sl50-x86

- path: sl50-x64\sl-50-x64.exe
  id: sl50-x64
```

A satellite runner exe or script takes the following arguments

```
runner.exe sat <hidden|show> <id> <url> <tempdir> <assemblypaths...>
```
and should terminate when tests are complete.

Also satellites support
```
runner.exe run <assemblypaths...>
```
For manual running of tests.