# Authentication

To authenticate against the Krios API and access protected resources, you need to follow these steps:

1. **Install Application through Azure Portal:**
   - Access the [Azure Portal](https://portal.azure.com).
   - Follow the instructions provided in the Krios documentation to install the application. Make sure to complete all necessary configurations during the installation process.

2. **Create an Application in your Azure AD to upload data to Krios:**
   - Navigate to the [Azure Active Directory (AD) portal](https://portal.azure.com).
   - Create a new application in your Azure AD.
      - Supported accounts should be "This organizational Directory Only"
      - No platform config needed
      - Create a secret and or certificate to be used for authentication later
   - Take note of the application's client ID or any other required credentials for future reference.

3. **Grant the application the Krios.DataLoad permission under Krios API in Azure AD:**
   - In the Azure AD portal, navigate to the Krios API.
   - Navigate to "API Permissions"
   - Select "Add a Permission"
   - Locate the "Krios.DataLoad" permission and grant it to the application created in the previous step.
   - Grand Admin consent for your application.
   - Save the changes and ensure the application has the necessary permissions to interact with the Krios API.

4. **Authenticate using Azure AD with your new application:**
   - Use the Azure AD authentication method with your new application to obtain an access token.
   - The access token can be used in the "Authorization" header of your API requests to authenticate and authorize access to protected resources.
   - Refer to the authentication documentation provided by Azure AD for the specific steps to authenticate using your chosen programming language or platform.

Sample PowerShell code for authenticating using Azure AD with your new application:

```powershell
$accessToken = Get-MsalToken -TenantId $tenant -ClientId $clientId -Scopes $Scope -ClientSecret $secretString -AzureCloudInstance AzurePublic

$headers = @{
    "Authorization" = "Bearer " + $accessToken.AccessToken
    "Api-Version"   = "v1"
}
```

Replace $tenant, $clientId, $Scope, and $secretString with the appropriate values for your application and Azure AD configuration.

# Next Steps
After successfully authenticating and obtaining an access token, you can use it to make authenticated requests to the Krios API by including the access token in the "Authorization" header of your API requests.

If you have any questions or need further assistance, please reach out to our support team through the links provided in the [Support](Support) section.