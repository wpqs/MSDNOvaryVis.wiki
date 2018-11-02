The following problems have been report by people building the MSDN.OvaryVis Mag Article Nov18 Project:

## Project doesn't build
### Redlines appear under statements in the source code

### FIX
Add appropriate using statements at the top of the source code file:

* OvaryVisWebApp Startup.cs
  * using Microsoft.Azure.ServiceBus;
* OvaryVisWebApp HomeController.cs
  * using Microsoft.Azure.ServiceBus;
  * using System.Text;
* OvaryVisFnApp OvaryVisSubmitProc.cs
  * using Microsoft.EntityFrameworkCore;
  * using Microsoft.Extensions.Configuration;
  * using System.Threading.Tasks;

_Note: Putting the mouse cursor over a redline shows a popup menu with option "Show Potential Fixes" which can be selected to propose appropriate using statements to correct the problem_ 

## OvaryVisFnApp Project doesn't build: AddEnvironmentVariables not a method of ConfigurationBuilder

### FIX

1. Open Package Manager Console
2. Install-Package Microsoft.Extensions.Configuration.EnvironmentalVariables -version 2.1.1 -project OvaryVisFnApp 

## Creating Azure Function OvaryVisSubmitProc: An additional parameter appears in the function Run() signature

### FIX
* Nothing to worry about. You are just using a later version of the tooling

## Building Azure Function App Warning message: Cannot find AzureWebJobsServiceBus in local.settings.json

### FIX
* Add the following to local.settings.json as additional items in the Values section where CCC is the shared access key from Service Bus Shared Access Policy Blade:
  * "AzureWebJobsServiceBus": "Endpoint=sb://msdnovaryvis.servicebus.windows.net/; SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=CCC",
  * "AzureServiceBusQueueName": "dimsubmission"

_Note: You only need this change if you want to run your Azure Function on your local PC_

## Running OvaryVisWebApp on your PC: Exception the argument namespaceConnectionString is null

### FIX
* Add the following to local.settings.json as additional items in the Values section where CCC is the shared access key from Service Bus Shared Access Policy Blade:
  * "AzureWebJobsServiceBus": "Endpoint=sb://msdnovaryvis.servicebus.windows.net/; SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=CCC",
  * "QueueName": "dimsubmission"

_Note: You only need this change if you want to run your Azure Function on your local PC_ 

## Publishing Azure Function App fails: File cannot be overwritten as being used by a process

* Stop your Azure Function App before publishing by running the following command from the Portal as described in the article:
  * az functionapp stop --name MSDNOvaryVisFnApp --resource-group resMSDNOvaryVis 

_Note: Sometimes you need to wait for a while before attempting to publish again._

## Creating Azure Resources: Can't find Service Bus Shared Access Policy Blade

### FIX
1. In Azure Portal's search bar type the name of resource group you created (resMSDNOvaryVis) to open your Resource Group Blade
2. Select the Service Bus Namespace you created (MSDNOvaryVisSBQ) to open its overview blade
3. Click 'Shared Access Policies' in the left hand vertical menu to open the blade
4. Click 'RootManageSharedAccessKey' in the list to open a further page 
5. Click the copy symbol next to 'Primary Connection String' and then paste the value as needed 

## Publishing the Azure Function App: Dialog box appears prompting you to update to the latest runtime

### FIX

* Click YES to upgrade to the latest version of the runtime ~1

_Note: Further details given in [Azure Functions Runtime Issues](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Azure-Function-Runtime-Issues)_


## Testing the Azure Function App from Azure Portal: When you press run the Status code isn't 202 - Accepted  

### FIX
 
* See [Azure Functions Runtime Issues](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Azure-Function-Runtime-Issues)


## Testing the Azure Function App from Azure Portal: When you press run nothing appears in the log window 

### FIX
 
* See [Azure Functions Runtime Issues](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Azure-Function-Runtime-Issues)

## Testing the Azure Function App from Azure Portal: When you press run the log window reports an exception due to missing a dependency - System.ComponentModel.Annotation v4.2.0.0  

### FIX
 
* See [Azure Functions Runtime Issues](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Azure-Function-Runtime-Issues)

