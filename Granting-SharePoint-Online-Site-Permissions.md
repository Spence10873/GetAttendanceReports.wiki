**Follow these steps to grant your Azure AD App Registration permissions to the SharePoint Site where attendance reports will be stored:**
1. Run PowerShell with the "**Run as Administrator**" option.
1. Set the Microsoft PSGallery as trusted repository with the following command `Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted`
1. Install the PnP PowerShell module with the following command `Install-Module -Name PnP.PowerShell -AllowClobber -Force`
1. Run **Add-AppRegistrationSitePermissions.ps1**, inputting the information as requested