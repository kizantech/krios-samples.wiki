# Sample Code - Sending a JSON Payload to the /api/DataLoad/{tenantId}/json Endpoint

To send a JSON payload to the `/api/DataLoad/{tenantId}/json` endpoint of the Krios API, you can use the following code snippet as an example. This code demonstrates how to format the payload and make a POST request to the endpoint.

```python
import requests
import json

# Set the base URL of the Krios API
base_url = "https://kz-krios-apim-prod.azure-api.net"

# Set the endpoint URL
endpoint = "/api/DataLoad/{tenantId}/json"  # Replace {tenantId} with the actual tenant ID

# Set the headers for the request
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <access_token>",  # Replace <access_token> with the actual access token
    "Api-Version": "v1"
}

# Set the JSON payload
payload = [
    {
        "userPrincipalName": "user@company.com",
        "ptoBalance": 12.6,
        ...
    },
    {
        "userPrincipalName": "user2@company.com",
        "ptoBalance": 0.6,
        ...
    },
    ...
]

# Convert the payload to JSON string
payload_json = json.dumps(payload)

# Make the POST request
response = requests.post(base_url + endpoint, data=payload_json, headers=headers)

# Check the response status code
if response.status_code == 200:
    print("Data successfully loaded.")
else:
    print("An error occurred while loading the data.")
```
Make sure to replace <access_token> with the actual access token obtained through the authentication process. Also, replace {tenantId} with the specific tenant ID of the target tenant.

# Next Steps
Feel free to modify the code snippet according to your programming language and platform requirements. Test it with your own JSON payload and make adjustments as needed. If you encounter any issues or need further assistance, please reach out to our support team through the links provided in the [Support](Support) section.
