You might encounter the following problems when building the MSDN.OvaryVis Mag Article Dec18 Solution:
* Also see [MSDN.OvaryVis Mag Article Nov18 Problems](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Problems)

## OvaryVisFnApp Package Dependency issues
* ### Microsoft.Azure.ServiceBus package cannot be installed 

### FIX
The problem arises because of conflicting dependencies on other packages. This can be resolved by changing the Target Framework and setting the Azure Function Runtime to v2.0 s follows:
1. Update OvaryVisFnApp.csproj to target .NETStandard 2.0
```
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <AzureFunctionsVersion>v2</AzureFunctionsVersion>
  </PropertyGroup>
``` 
2. Specify Azure Function App Runtime 2 by executing the following command from the Portal's console where  **MSDNOvaryVisFnApp** is the name of your function app and **resMSDNOvaryVis** is the name of your resource group
```
az functionapp config appsettings set --name MSDNOvaryVisFnApp --resource-group resMSDNOvaryVis --settings 'FUNCTIONS_EXTENSION_VERSION=~2'
```
## Project build errors or warnings
* ### Redlines appear under statements in the source code

### FIX
Add appropriate using statements at the top of the source code file:

* OvaryVisFnApp Server.cs
```
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Net.Http;
using Microsoft.Extensions.Configuration;
using Microsoft.Azure.Management.ContainerInstance.Fluent.Models;
using Microsoft.Azure.Management.ResourceManager.Fluent.Core;
using Microsoft.Azure.Management.ContainerInstance.Fluent;
using Microsoft.Azure.Management.Fluent;
using Microsoft.Azure.Management.ResourceManager.Fluent.Authentication;
using Microsoft.Azure.Management.ResourceManager.Fluent;
```

* OvaryVisFnApp OvaryVisMonitor.cs
```
using System;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Azure.ServiceBus;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Host;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
```

* OvaryVisFnApp OvaryVisSubmitProc.cs
```
using System;
using System.Threading.Tasks;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Host;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;

```
*  ### OvaryVisFnApp OvaryVisSubmitProc.cs Run() AccessRights parameter 

### FIX
Remove the AccessRights parameter in Run() as using Microsoft.ServiceBus.Messaging is not contained in the versions of the packages added to the Dec18 Solution.
```
public static async Task Run([ServiceBusTrigger("dimsubmission", Connection = "AzureWebJobsServiceBus")]string myQueueItem, TraceWriter log)
{
  ...
}
```


