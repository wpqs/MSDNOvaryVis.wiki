# Azure Function Runtime (RT) Issues

Azure Functions are currently leading edge technology, so be prepared for a few issues when you use them. The following tips may help you resolve some of your problems.

* In the Nov18 article I specified the RT version as 2.0.12050.0. Although this worked fine when I first created the function, it's now no longer supported. Therefore I suggest you use the latest version of the version 1 RT instead. You can do this by visiting the application settings page for your Azure Function App and setting
``
FUNCTIONS_EXTENSION_VERSION = ~1 
``
The Azure Function RT v2.0 is scheduled to enter production early next year, so hopefully these issues will soon be addressed.

* The latest version of the Visual Studio tooling for Azure Functions insists on you having FUNCTIONS_EXTENSION_VERSION set as ~1 (or ~2, etc) before allowing you to publish. If its not set like this, then you can't publish. In earlier versions of the tooling you were simply advised to update your runtime after publishing. 

* You can find the RT version used for your Azure Function in the Function App Settings page of the Azure Portal. At time of writing the current RT version for the MSDNOvaryVisFnApp installed in my Function App is Runtime version: 1.0.11959.0. However, the Azure team might update the RT tomorrow so my code would then run on a different version, potentially breaking it. I raised this point in the Nov 18 article.

* I encountered some problems after changing my RT settings. These problems went away after I deleted the Azure Function App from the portal (delete button in overview page) and recreated it using the command given in [AzureResCmds.txt](https://github.com/wpqs/MSDNOvaryVis/blob/master/MSDN.OvaryVis%20Mag%20Article%20Nov18/AzureResCmds.txt), remembering  to apply all the settings and the database connection string afterwards. If you are having problems during testing you might want to do the same.


