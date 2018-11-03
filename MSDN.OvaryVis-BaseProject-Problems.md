The following problems have been report by people building the MSDN.OvaryVis BaseProject:


## Project doesn't build
* ### Redlines appear under statements in the source code

### FIX
Add appropriate using statements at the top of the source code file:
* Startup.cs: 
```
  using Microsoft.EntityFrameworkCore;
  using OvaryVisWebApp.Data;
```
* ApplicationDbContext.cs:
``` 
  using Microsoft.EntityFrameworkCore;
  using OvaryVisWebApp.Models;
```
* HomeController.cs
```
  using OvaryVisWebApp.Data;
  using Microsoft.EntityFrameworkCore;
```

_Note: Putting the mouse cursor over a redline shows a popup menu with option "Show Potential Fixes" which can be selected to propose appropriate using statements to correct the problem_ 

## Creating Azure Resources
* ### Can't find SQL Server Firewall Blade

### FIX
1. In Azure Portal's search bar type the name of resource group you created (resMSDNOvaryVis) to open your Resource Group Blade
2. Select the SQL Server you created (msdnovaryvisdbsvr) to open its overview blade
3. Click 'Show Firewall Settings' to open the 'Firewalls and Virtual Networks' blade
4. The IP address of your PC is shown near the top of the page 

## Testing
* ### error: access to database not permitted

### FIX
* Check that your PC's current IP address is listed in the Server Firewall Rules (see above)

_Note: Your PC's IP address can change, so you need to update the firewall rules regularly_




 
  