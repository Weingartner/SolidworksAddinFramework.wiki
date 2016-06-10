# Running automated tests

This project by default uses [xUnit](https://github.com/xunit/xunit) as test runner framework.  
As with all test frameworks a typical test will run inside the process of the test runner and not within SolidWorks.
Because this makes calls to the SolidWorks API much slower, this project provides a SolidWorks addin (XUnit.Solidworks.Addin) that communicates with the xUnit test runner, executes tests and returns test results.
Because the addin runs within SolidWorks, your tests are also executed within the SolidWorks process and the results are therefore much closer to reality.

To execute tests you can use any xUnit runner (e.g. [Console](https://www.nuget.org/packages/xunit.runner.console) or [Visual Studio](https://www.nuget.org/packages/xunit.runner.visualstudio)).
A typical call that uses the console runner might look like:
`.\packages\xunit.runner.console.2.1.0\tools\xunit.console.exe .\DemoMacroFeature.Spec\bin\Debug\DemoMacroFeatures.Spec.dll`