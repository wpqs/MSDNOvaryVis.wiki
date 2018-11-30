# Package Dependencies
When you use NuGet Package Manager (NPM) to add a package to your project not only should the core library be added, but also so should all the libraries it depends upon. Furthermore the versions of these dependent libraries should all be compatible with the version of the core library and should not create any conflicts with libraries from other packages already in your project. Therefore after a properly constructed package has been successfully added by NPM, the code should execute without any problems. Unfortunately, not all packages are properly constructed. 

The libraries added to the various projects in MSDN.OvaryVis have been tested so you shouldn't encounter any problems when running the solutions so long as you use the same versions of packages specified in the project files listed below. However, you should be aware that the library versions specified by OvaryVisFnApp.csproj in the Mag Article Nov18 only run without error due to a fix-up method called **RedirectAssembly()** added to the [Run method of OvaryVisSubmitProc](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Nov18/MSDNOvaryVis/OvaryVisFnApp/OvaryVisSubmitProc.cs) method. The problem seems to be the EntityFrameworkCore SqlServer package v2.1.2 which without this code throws an exception when any of the Entity Framework methods are run - see [missing a dependency: System.ComponentModel.Annotation v4.2.0.0](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Problems#testing-the-azure-function-app-from-azure-portal). I am grateful to [Igne B on Stackoverflow](https://stackoverflow.com/questions/50342416/azure-function-ef-core-cant-load-componentmodel-annotations-4-2-0-0/50770897#50770897) for providing this fix. However, it is not required if you are building the Solution described in the Dec article as this targets .NetStandard 2.0.  

You are welcome to use later versions of the packages in your project. However, you should be aware that this might involve some trial and error before you finally get everything to run correctly.

## Project Files
### MSDN.OvaryVis Mag Article Dec18 
Using Azure Containers to Provide an On-Demand R Server
* [OvaryVisWebApp.csproj](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Dec18/MSDNOvaryVis/OvaryVisWebApp/OvaryVisWebApp.csproj)
* [OvaryVisFnApp.csproj](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Dec18/MSDNOvaryVis/OvaryVisFnApp/OvaryVisFnApp.csproj)
### MSDN.OvaryVis Mag Article Nov18
Website Background Processing with Azure Service Bus Queues
* [OvaryVisWebApp.csproj](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Nov18/MSDNOvaryVis/OvaryVisWebApp/OvaryVisWebApp.csproj)
* [OvaryVisFnApp.csproj](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Nov18/MSDNOvaryVis/OvaryVisFnApp/OvaryVisFnApp.csproj)
### MSDN.OvaryVis BaseProject
AspNet Core 2.1 WebApp with SQL Server
* [OvaryVisWebApp.csproj](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20BaseProject/MSDNOvaryVis/OvaryVisWebApp/OvaryVisWebApp.csproj)




