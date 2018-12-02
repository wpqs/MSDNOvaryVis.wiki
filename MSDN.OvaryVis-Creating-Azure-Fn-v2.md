## Problem
The version of Visual Studio 2017 used to create the Azure Function for the December article only supported .NET 4.7 so you had to manually edit the [.csproj file](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Dec18/MSDNOvaryVis/OvaryVisFnApp/OvaryVisFnApp.csproj) to target .NET Core. 

## Fix
Updating Visual Studio to v15.9.3 allows you to target .NET Core when you use the tooling to create your Azure Function.
* During the creation of a New Azure Function Project a dialog box prompts to specify the type of trigger (none, blob, service bus, etc) and your storage account. This dialog also allows you to target .NET Core from the dropdown list at the top left of the dialog. 