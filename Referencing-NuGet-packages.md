When installing NuGet packages to a project, NuGet referes to them by a path like this:

    ..\packages\<package-id>\lib\<target-framework>\<name>.dll`

Because this repository should work when included as a submodule this path might be wrong when projects are included from a different VS solution. To fix this, paths to NuGet packages should begin with `$(SolutionDir)`, i.e.:

    `$(SolutionDir)\packages\<package-id>\lib\<target-framework>\<name>.dll`.

This ensures that NuGet packages are looked up in the packages folder of the current solution instead of the solution they were originally added in.

To automate this there is a [VS extension](https://visualstudiogallery.msdn.microsoft.com/578fac4c-892f-4f36-a5b7-381e6b1854aa) (2015 only) that automatically rewrites paths to NuGet packages.