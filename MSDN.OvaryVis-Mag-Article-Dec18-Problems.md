You might encounter the following problems when building the MSDN.OvaryVis Mag Article Dec18 Solution:
* Also see [MSDN.OvaryVis Mag Article Nov18 Problems](https://github.com/wpqs/MSDNOvaryVis/wiki/MSDN.OvaryVis-Mag-Article-Nov18-Problems)

# Not yet available
* Scheduled to be published 1st Dec 2018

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
Remove the AccessRights parameter as using Microsoft.ServiceBus.Messaging is not contained in the versions of the packages added to the Dec18 Solution.