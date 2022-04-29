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
1. Change the drop down, to select "requirements.psd1" instead of "host.json"
1. Copy all contents from the "requirements.psd1" file in this repo, and overwrite the contents of your existing "requirements.psd1" file
1. Click "Save", then click "TLS/SSL settings" on the left
1. Click the "Private Key Certificates (.pfx)" tab, and click "Upload Certificate"
1. Navigate to your .pfx file, and enter the password, then click "Upload"
1. Click "Overview" on the left, then "Restart" near the top



***

### Deploying and Configuring the Azure Function
1. Click "Functions" on the left, then click "Create"
1. Use the "Timer trigger" template, and specify the name and [schedule](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=in-process&pivots=programming-language-csharp#ncrontab-expressions) of your function. This should correlate to the ReportInDays value you specified, so if you want attendance reports for the previous 7 days, the function should execute once every 7 days.
1. Once your Azure Function has been deployed, click on "Code + Test" on the left
1. Click "Test/Run", and then "Run" in the bottom right. The first time the function runs, it will install all dependent PowerShell Modules, which can take a few minutes.
1. Once all modules are installed, the rest of the sample script will execute and you should see "PowerShell timer trigger function ran!"
1. Copy all contents of "Get-OnlineMeetingAttendanceReports.ps1" and paste them in, replacing the contents of run.ps1, then click "Save"


