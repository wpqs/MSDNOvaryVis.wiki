## Problem
The version of Visual Studio 2017 used to create the Azure Function for the December article only supported .NET 4.7 so you had to manually edit the .csproj file to target .NET Core. 

## Fix
Updating to VS2017 v15.9.3 will allow you to target .NET Core when you use the tooling to create your Azure Function. During the creation of a New Azure Function Project a dialog box prompts to specify the type of trigger (none, blob, service bus, etc) and your storage account. This dialog also allows you to target .NET Core in the dropdown list at the top left of the dialog. 