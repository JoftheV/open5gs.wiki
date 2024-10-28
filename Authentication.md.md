# Authentication

Authentication is essential for securing access to the API and ensuring that only authorized users can interact with it. This document outlines the available methods for authentication, along with examples of how to implement them.

## Authentication Methods

### 1. API Key Authentication

API keys are a simple way to authenticate your requests. Each client application must include a unique API key in the request headers. This method is suitable for less sensitive operations.

**How to Use:**

- Obtain your API key from the developer portal.
- Include the key in the `Authorization` header of your HTTP requests.

**Example:**

```http
GET /api/v1/resource HTTP/1.1
Host: api.example.com
Authorization: Api-Key your_api_key

2. OAuth 2.0 Authentication

For enhanced security, the API supports OAuth 2.0. This method involves obtaining a token after user authentication, which must be included in subsequent requests.

Steps to Implement OAuth 2.0:

	1.	Obtain an Access Token:
	•	Redirect users to the authorization server to log in.
	•	After successful login, the server will redirect back with an authorization code.
	•	Exchange the authorization code for an access token by sending a POST request to the token endpoint.

Token Request Example:

POST /oauth/token HTTP/1.1
Host: api.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=your_authorization_code&redirect_uri=your_redirect_uri&client_id=your_client_id&client_secret=your_client_secret

	2.	Use the Access Token:
	•	Include the token in the Authorization header of your API requests.

Example:

GET /api/v1/resource HTTP/1.1
Host: api.example.com
Authorization: Bearer your_access_token

3. Refresh Tokens

If you are using OAuth 2.0, access tokens may expire after a certain period. You can use refresh tokens to obtain a new access token without requiring the user to log in again.

Token Refresh Example:

POST /oauth/token HTTP/1.1
Host: api.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=your_refresh_token&client_id=your_client_id&client_secret=your_client_secret

Best Practices

	•	Keep API Keys Confidential: Do not expose your API keys in client-side code or public repositories.
	•	Use HTTPS: Always make requests over HTTPS to secure your credentials during transmission.
	•	Limit Token Lifetimes: Set short expiration times for access tokens and use refresh tokens for long-lived sessions.

Error Handling

If authentication fails, the API will return a 401 Unauthorized status code. Be sure to check the response body for more details about the error.

Example of an Unauthorized Response:

{
    "error": "invalid_token",
    "error_description": "The access token expired"
}

Conclusion

Choosing the right authentication method is crucial for securing your API. For most use cases, OAuth 2.0 is recommended due to its flexibility and security features. For simpler applications, API keys may suffice. Ensure you follow best practices to maintain the integrity of your application’s security.

For further assistance, please refer to our [Support](https://github.com/JoftheV/open5gs/wiki/_new#) section or contact the development team.

This file covers all necessary aspects of authentication for your API, including methods, usage examples, best practices, and error handling. If you need any adjustments or additional details, let me know!