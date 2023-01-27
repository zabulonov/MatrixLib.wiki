
Installing the library is very simple and convenient. It is distributed using the NuGet package manager.

You can install the library directly from your IDE if it supports it. To do this, just go to the package manager and enter the "MatrixLib" or "Zabulonov.MatrixLib" in the search. Next, look for a package with an icon from the movie with Keanu Reeves.

<img width="893" alt="Screenshot 2023-01-28 at 00 54 33" src="https://user-images.githubusercontent.com/83907630/215210222-d2c4e8ed-0a19-4280-a7fa-a063e147773e.png">

***

You can also install the library using the console, in various ways:

Just don't forget to enter the latest version of the library. At the time of writing the wiki, the latest 1.0.2

### Using .NET CLI

`dotnet add package Zabulonov.MatrixLib --version 1.0.2`

### Using Package Manager

`NuGet\Install-Package Zabulonov.MatrixLib -Version 1.0.2`

This command is intended to be used within the Package Manager Console in Visual Studio, as it uses the NuGet module's version of [Install-Package](https://docs.microsoft.com/nuget/reference/ps-reference/ps-ref-install-package).

### Using PackageReference

`<PackageReference Include="Zabulonov.MatrixLib" Version="1.0.2" />`

For projects that support [PackageReference](https://docs.microsoft.com/nuget/consume-packages/package-references-in-project-files), copy this XML node into the project file to reference the package.

### Using Script & Interactive

`#r "nuget: Zabulonov.MatrixLib, 1.0.2"`

 #r directive can be used in F# Interactive, C# scripting and .NET Interactive. Copy this into the interactive tool or source code of the script to reference the package.

***

# That's all !

You added this library to the current project.

Congratulations :)