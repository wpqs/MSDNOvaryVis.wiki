The following problems have been report by people building the MSDN.OvaryVis BaseProject:


## Project doesn't build, redlines appear under statements in the source code

* Startup.cs: UseSqlServer in services.AddDbContext line 
  * add using Microsoft.EntityFrameworkCore; at the top of the file 