# Azure Function Runtime (RT) Issues

Azure Functions are currently leading edge technology, so be prepared for a few issues when you use them. The following tips may help you resolve some of your problems.

* Azure Function Apps can target both .NetStandard v2.0 and .NETFramework v4.6 by setting appropriate values in the project file OvaryVisFnApp.csproj. 
```
   <TargetFramework>netstandard2.0</TargetFramework>
   <TargetFramework>net461</TargetFramework> 
```
* The implementation of the Nov18 article targeted .NETFramework v4.6. However, for the Dec18 article you need to update your Azure Function App to run using .NetStandard v2.0. This is due to some package dependency issues associated with adding support for ServiceBus messaging.

* In the Nov18 article I specified the RT version as 2.0.12050.0. Unfortunately it's now no longer supported. Therefore I suggest you use the latest version of the version 1 RT instead. You can do this by visiting the application settings page for your Azure Function App and setting
```
FUNCTIONS_EXTENSION_VERSION = ~1 
```

* The Dec18 article requires a number of changes due to [package dependency problems](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Dec18-Problems#microsoftazureservicebus-package-cannot-be-installed) so you should change to the latest version of the RT v2 as follows:
```
FUNCTIONS_EXTENSION_VERSION = ~2 
```

* You can find out more about Azure Function App RT [releases](https://github.com/Azure/azure-functions-host/releases) in the [azure functions host wiki](https://github.com/Azure/azure-functions-host/wiki/Function-Runtime-Versioning) and in [Microsoft Docs](https://docs.microsoft.com/en-us/azure/azure-functions/set-runtime-version). 

* The latest version of the Visual Studio tooling for Azure Functions insists on you having FUNCTIONS_EXTENSION_VERSION set as ~1 (or ~2, etc) before allowing you to publish. If it's not set like this, then you can't publish! In earlier versions of the tooling you were simply advised to update your runtime after publishing. 

* You can find the RT version used for your Azure Function in the Function App Settings page of the Azure Portal. At time of writing the current RT version for the MSDNOvaryVisFnApp installed in my Function App is Runtime version: 1.0.11959.0. However, the Azure team might update the RT tomorrow so my code would then run on a different version, potentially breaking it. I raised this point in the Nov 18 article.

* I encountered some problems after changing my RT settings. These problems went away after I deleted the Azure Function App from the portal (delete button in overview page) and recreated it. The commands are given in the file [AzureResCmds.txt](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Nov18/AzureResCmds.txt) for the Nov 2018 article or in the file [AzureResCmds.txt](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Dec18/AzureResCmds.txt) for the Dec 2018 article. I also applied all the settings and the database connection string afterwards. If you are having problems during testing you might want to do the same.


