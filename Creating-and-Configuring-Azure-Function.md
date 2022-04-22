**Follow these steps to create and deploy your Azure Function**
### Creating the Azure Function
1. Open the [Microsoft Azure Portal](https://portal.azure.com) and sign in using an account in the Tenant Global Admins group.
1. From the Azure portal, select the "Function App" service and click the "Create" button
1. Select your Azure subscription, create a new resource group if you do not already have one, give your function app a name, select PowerShell Core for the Runtime stack, choose version 7.0, and select your Region.
1. Click "Next: Hosting"
1. On the Hosting screen, select your existing storage account, or create a new one if needed. Choose Windows for the Operating System, and Consumption for the Plan type.
1. Click "Review + Create" unless you would like to add custom tags, and once you have reviewed the information click "Create"
1. It should not take more than a few minutes to create the resources, then you can click "Go to resource"

***

### Configuring the Azure Function App
1. On the left under "Settings", click on "Configuration", then the "General settings" tab
1. Change the Platform setting to 64 Bit, then clickk on the "Application Settings" tab
1. This is where the function app stores environment variables, and from here we can add more by clicking "New application setting". Add or set the following values, using your own tenant information:
     * TenantId = _YourTenantId_
     * AppId = _ClientIdofYourAzureAppRegistration_
     * ReportInDays = _NumberofDays_
     * OrganizerUPN = _CommaSeparatedListOfUPNs_
     * SPOFolder = _SharePointFoldertoStoreAttendanceReports_
     * SPOSiteURL = _URLofSharePointSite_
     * CertificateThumbprint = _ThumbprintofAzureAppRegistrationCertificate_
     * WEBSITE_LOAD_CERTIFICATES = _ThumbprintofAzureAppRegistrationCertificate_
1. Next, click "Save", and then click "App files" on the left


***

### Configuring the Azure Function


***

### Initial PowerShell Module Installation


***

### Uploading PowerShell Script

