# API Endpoints

The Krios API provides various endpoints that allow you to access HR data and perform operations. This page lists the available endpoints along with their descriptions, request formats, and response formats.

Base URL: 
* `https://kz-krios-apim-prod.azure-api.net` - Prod
* `https://kz-krios-apim-dev.azure-api.net` - Sandbox

Swagger Documentation: [Krios API Swagger](https://kz-krios-apim-prod.developer.azure-api.net/apis)

## Endpoints

### `/api/DataLoad/{tenantId}/json` - POST

Uploads HR data to Krios for the specified tenant.

- **Parameters:**
  - `tenantId` (path) - The ID of the tenant. *(required)*

- **Request Body:**
  - Supported content types: `application/json`, `text/json`, `application/*+json`, `text/csv`
  - Schema: See the `KriosData` schema in the [Swagger Documentation](https://kz-krios-apim-prod.developer.azure-api.net/apis) for details.

- **Responses:**
  - `200`: Success

### `/api/Subscription` - GET

Retrieves subscription information.

- **Responses:**
  - `200`: Success
    - Content Types: `text/plain`, `application/json`, `text/json`
    - Schema: See the `Subscription` schema in the [Swagger Documentation](https://kz-krios-apim-prod.developer.azure-api.net/apis) for details.

### `/api/Tenant` - GET

Retrieves tenant information.

- **Responses:**
  - `200`: Success
    - Content Types: `text/plain`, `application/json`, `text/json`
    - Schema: See the `Tenant` schema in the [Swagger Documentation](https://kz-krios-apim-prod.developer.azure-api.net/apis) for details.

### `/User/ShowUserClaims` - GET

Retrieves the user claims for the logged-in user.

- **Responses:**
  - `200`: Success

### `/User` - GET

Retrieves information about the logged-in user.

- **Responses:**
  - `200`: Success
    - Content Types: `text/plain`, `application/json`, `text/json`
    - Schema: See the `HrData` schema in the [Swagger Documentation](https://kz-krios-apim-prod.developer.azure-api.net/apis) for details.

For more details about each endpoint, including request parameters and additional schemas, refer to the [Swagger Documentation](https://kz-krios-apim-prod.developer.azure-api.net/apis).

If you have any questions or need further assistance, please reach out to our support team through the links provided in the [Support](Support) section.

