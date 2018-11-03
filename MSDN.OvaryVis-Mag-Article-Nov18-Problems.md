You might encounter the following problems when building the MSDN.OvaryVis Mag Article Nov18 Solution:
* Also see [MSDN.OvaryVis BaseProject Problems](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-BaseProject-Problems)

## Adding Azure Function - Service Bus Queue Trigger
* ### Access rights list box appears in dialog box

### FIX
Access rights were not set by the tooling used to create the original function for the article. However, you should select 'listen' if prompted for access rights.

_Note: the Connection string setting value given in this dialog box is the name of the Azure Function App application setting variable (AzureWebJobsServiceBus), not its value. However the queue name in this dialog box is the actual value  (dimsubmission) rather than the name of the application setting variable (AzureServiceBusQueueName)._

## Project build errors or warnings
* ### Redlines appear under statements in the source code

### FIX
Add appropriate using statements at the top of the source code file:

* OvaryVisWebApp Startup.cs
```
  using Microsoft.Azure.ServiceBus;
```
* OvaryVisWebApp HomeController.cs
```
  using Microsoft.Azure.ServiceBus;
  using System.Text;
```
* OvaryVisFnApp OvaryVisSubmitProc.cs
```
  using Microsoft.EntityFrameworkCore;
  using Microsoft.Extensions.Configuration;
  using System.Threading.Tasks;
  using System.Linq;         //only needed for FunctionsAssemblyResolver   
  using System.Reflection;   //only needed for FunctionsAssemblyResolver   
```

_Note: Putting the mouse cursor over a redline shows a popup menu with option "Show Potential Fixes" which can be selected to propose appropriate using statements to correct the problem_ 

* ### AddEnvironmentVariables not a method of ConfigurationBuilder

### FIX

* Open Package Manager Console and run the command
```
Install-Package Microsoft.Extensions.Configuration.EnvironmentVariables -version 2.1.1 -project OvaryVisFnApp 
```

* ### Cannot find AzureWebJobsServiceBus in local.settings.json

### FIX
* Add the following to the OvaryVisWebApp's localsettings.json additional items in the Values section where MMM is the Primary Connection String from the Service Bus Shared Access Policy Blade (see below):
```
{
    "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "DefaultEndpointsProtocol=https;AccountName=msdnovaryvisstorageac;AccountKey=FFF;BlobEndpoint=https://msdnovaryvisstorageac.blob.core.windows.net/;TableEndpoint=https://msdnovaryvisstorageac.table.core.windows.net/;QueueEndpoint=https://msdnovaryvisstorageac.queue.core.windows.net/;FileEndpoint=https://msdnovaryvisstorageac.file.core.windows.net/",
    "AzureWebJobsDashboard": "DefaultEndpointsProtocol=https;AccountName=msdnovaryvisstorageac;AccountKey=FFF;BlobEndpoint=https://msdnovaryvisstorageac.blob.core.windows.net/;TableEndpoint=https://msdnovaryvisstorageac.table.core.windows.net/;QueueEndpoint=https://msdnovaryvisstorageac.queue.core.windows.net/;FileEndpoint=https://msdnovaryvisstorageac.file.core.windows.net/",
    "AzureWebJobsServiceBus": "MMM",
    "AzureServiceBusQueueName": "dimsubmission"
  }
}
```
  * _Note 1: You only need this change if you want to run your Azure Function on your local PC_
  * _Note 2: FFF is the Storage Account Key as copied from OvaryVisFnApp Azure application settings_

## Creating Azure Resources
* ### Can't find Service Bus Shared Access Policy Blade

### FIX
1. In Azure Portal's search bar type the name of resource group you created (resMSDNOvaryVis) to open your Resource Group Blade
2. Select the Service Bus Namespace you created (MSDNOvaryVisSBQ) to open its overview blade
3. Click 'Shared Access Policies' in the left hand vertical menu to open the blade
4. Click 'RootManageSharedAccessKey' in the list to open a further page 
5. Click the copy symbol next to 'Primary Connection String' and then paste the value as needed 

## Publishing the Azure Function App
* ### File cannot be overwritten as being used by a process

### FIX

* Stop your Azure Function App before publishing by running the following command from the Portal as described in the article:
```
   az functionapp stop --name MSDNOvaryVisFnApp --resource-group resMSDNOvaryVis
 ```

_Note: Sometimes you need to wait for a while before attempting to publish again._

* ### Dialog box appears prompting you to update to the latest runtime

### FIX

* Click YES to upgrade to the latest version of the runtime ~1

_Note: Further details given in [Azure Function Runtime Issues](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Azure-Function-Runtime-Issues)_

## Testing the Azure Function App from Azure Portal
* ### Unexpected behaviour when you press Run
  * the Status code isn't 202 - Accepted
  * nothing appears in the log window
  * log window reports an exception due to missing a dependency: System.ComponentModel.Annotation v4.2.0.0  

### FIX
 
* See [Azure Functions Runtime Issues](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Azure-Function-Runtime-Issues)

## Running OvaryVisWebApp on your PC
* ### Exception the argument namespaceConnectionString is null
* ### UnauthorizedException: InvalidSignature: The token has an invalid signature.
* ### ArgumentException: Value for the connection string parameter name 'MMM' was not found.

### FIX
* Add the following to the OvaryVisFnApp's appsettingss.json as an additional AzureWebJobsServiceBus section where MMM is the Primary Connection String from the Service Bus Shared Access Policy Blade (see above):

```
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=Msdn.OvaryVisDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "OvaryVisServiceBus": {
    "Connection": "MMM",
    "QueueName": "dimsubmission"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

_Note: You only need this change if you want to run your Azure Function on your local PC_ 

