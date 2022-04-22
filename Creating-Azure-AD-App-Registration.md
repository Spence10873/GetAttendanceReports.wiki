**An Azure AD App Registration is needed to access the attendance reports via Microsoft Graph, and also to copy the reports to a SharePoint Online Site. Follow these steps to create the App Registration and grant permissions.**
1. Open the [Microsoft Azure Portal](https://portal.azure.com) and sign in using an account in the Tenant Global Admins group.
1. From the Azure portal, select the "Azure Active Directory" section and choose the option "App registrations".
1. In the "App registrations" tab you will find the list of Azure AD applications registered in your tenant. Click the "New registration" button in the upper left part of the blade. Next, provide a name for your application and click on "Register" at the bottom of the blade.
1. Now click on "API permissions" in the left menu bar, and click on the "Add a permission" button. A new blade will appear.
1. Select the SharePoint API, then choose "Application permissions".
1. Under Sites, choose "Sites.Selected", then click "Add permissions".
1. Now click "Add a permission" again, choosing the Microsoft Graph API this time, and selecting "Application permissions" again.
1. Select the following permissions: Calendars > Calendars.Read, OnlineMeetingArtifact > OnlineMeetingArtifact.Read.All, OnlineMeetings > OnlineMeetings.Read.All, User > User.Read.All
1. Click Add permissions
1. Now in the "Configured permissions" screen click on one of the new permissions and click "Grant admin consent for <tenant>", and approve the confirmation prompt.