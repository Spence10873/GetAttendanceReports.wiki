**To grant the Azure AD App Registration permissions to view meeting information on behalf of the organizer, follow these steps:**
1. Run PowerShell with the "**Run as Administrator**" option
1. Set the Microsoft PSGallery as trusted repository with the following command **Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted**
1. Install the MicrosoftTeams PowerShell module with **Install-Module MicrosoftTeams -AllowClobber -Force**
1. Connect to Microsoft Teams with your admin account using **Connect-MicrosoftTeams**
1. Create a new application access policy with **NewCsApplicationAccessPolicy -Identity "GraphAttendanceReportAccessPolicy" -AppIds _YourAzureAppId_ -Description "This policy will allow the AttendanceReport Azure app to access specified users' online meetings"**
1. Grant the policy to the meeting organizer with **Grant-CsApplicationAccessPolicy -PolicyName "GraphAttendanceReportAccessPolicy -Identity _OrganizerId_**
1. Repeat step 6 for each subsequent organizer you would like to get attendance reports from