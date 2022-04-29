**Follow these steps to grant your Azure AD App Registration permissions to the SharePoint Site where attendance reports will be stored:**
1. Run PowerShell with the "**Run as Administrator**" option.
1. Set the Microsoft PSGallery as trusted repository with the following command `Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted`
1. Install the PnP PowerShell module with the following command `Install-Module -Name PnP.PowerShell -AllowClobber -Force`
1. Import the module `Import-Module -Name PnP.PowerShell`
1. Connect to your SPO tenant `Connect-PnPOnline -Url <SharePointAdminURL>`
1. Grant your Azure App permission to the SPO site where attendance reports will be stored: `Grant-PnPAzureADAppSitePermission -AppId <AzureADAppID> -DisplayName <AzureADAppDisplayName> -Site <SharePointSiteURL> -Permissions Write`
1. Disconnect from the PnP Session: `Disconnect-PnPOnline`