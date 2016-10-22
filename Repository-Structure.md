**This folder and file structure fit my needs.**

```
<ProjectName>
    [bin]
    Build   
        Build.ps1 (Build-Solution, Build-Package, etc.)
    [Packages]
    Src
        <ProjectName>
            Package
                Package.ico
            <ProjectName>.nuspec
            <ProjectName>.proj
        <ProjectName>.Items
            CADictionary.xml
            CA.ruleset      
            CA.Tests.ruleset
        <ProjectName>.Samples
        <ProjectName>.Tests
        <ProjectName>.sln
        NuGet.config
    .gitignore
    LICENSE
    README.md
```

[bin] and [Packages] folders are generated during project build.
NuGet.config I need to redirect nuget package download to [Packages] folder.
