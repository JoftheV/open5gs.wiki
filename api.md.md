# Open5GS Advanced API Documentation

The Open5GS API provides a powerful interface for interacting with the Open5GS core network elements. This document outlines advanced API features, including authentication, resource management, and example requests and responses.

## Table of Contents

- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
  - [User Equipment (UE) Management](#user-equipment-ue-management)
  - [Session Management](#session-management)
  - [Subscription Management](#subscription-management)
- [Response Codes](#response-codes)
- [Examples](#examples)
  - [Registering a User Equipment](#registering-a-user-equipment)
  - [Creating a Session](#creating-a-session)
  - [Retrieving Subscription Information](#retrieving-subscription-information)
- [Rate Limiting](#rate-limiting)
- [Conclusion](#conclusion)

## Authentication

All API requests require authentication using a Bearer token. To obtain a token, you must authenticate with the Open5GS OAuth2 provider.

### Token Request Example

```http
POST /oauth/token HTTP/1.1
Host: <your-open5gs-server>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=<your-client-id>&client_secret=<your-client-secret>

Response Example

{
    "access_token": "your-access-token",
    "token_type": "Bearer",
    "expires_in": 3600
}

API Endpoints

User Equipment (UE) Management

	•	Endpoint: /api/ue
	•	Method: POST
	•	Description: Register a new UE in the network.

Request Example

POST /api/ue HTTP/1.1
Authorization: Bearer <your-access-token>
Content-Type: application/json

{
    "imsi": "123456789012345",
    "imei": "354789123456789",
    "msisdn": "1234567890"
}

Response Example

{
    "status": "success",
    "message": "User Equipment registered successfully."
}

Session Management

	•	Endpoint: /api/sessions
	•	Method: POST
	•	Description: Create a data session for a registered UE.

Request Example

POST /api/sessions HTTP/1.1
Authorization: Bearer <your-access-token>
Content-Type: application/json

{
    "imsi": "123456789012345",
    "apn": "internet",
    "session_id": "session123",
    "qos": {
        "priority_level": 9,
        "preemption_capability": true
    }
}

Response Example

{
    "status": "success",
    "session_id": "session123",
    "message": "Session created successfully."
}

Subscription Management

	•	Endpoint: /api/subscriptions
	•	Method: GET
	•	Description: Retrieve subscription details for a specific UE.

Request Example

GET /api/subscriptions?imsi=123456789012345 HTTP/1.1
Authorization: Bearer <your-access-token>

Response Example

{
    "status": "success",
    "subscription": {
        "imsi": "123456789012345",
        "msisdn": "1234567890",
        "status": "active",
        "service_plan": "unlimited"
    }
}

Response Codes

Code	Description
200	OK
201	Created
400	Bad Request
401	Unauthorized
404	Not Found
500	Internal Server Error

Examples

Registering a User Equipment

To register a new UE, use the /api/ue endpoint with the necessary information about the UE, such as IMSI, IMEI, and MSISDN.

Creating a Session

To create a new data session for a registered UE, send a POST request to the /api/sessions endpoint with the relevant session details.

Retrieving Subscription Information

You can retrieve a UE’s subscription details using the /api/subscriptions endpoint with the IMSI as a query parameter.

Rate Limiting

The API implements rate limiting to ensure fair use and prevent abuse. Each client can make a maximum of 100 requests per minute. If the limit is exceeded, a 429 Too Many Requests response will be returned.

Conclusion

This documentation covers the advanced API features of Open5GS, allowing you to manage user equipment, sessions, and subscriptions effectively. Ensure that you have the necessary authentication tokens and permissions to access these endpoints.

For further details and updates, refer to the official [Open5GS Documentation](https://open5gs.org/docs/).

### Steps to Finalize the `api.md` File

1. **Create the File**: If you haven't created it yet, create a new file named `api.md` in your Open5GS wiki directory.

2. **Copy the Final Content**: Paste the finalized content above into the `api.md` file.

3. **Commit Your Changes**: Use the following commands to add, commit, and push your changes to the repository:

   ```bash
   git add api.md
   git commit -m "Add advanced API documentation for Open5GS"
   git push origin main

	4.	Review on GitHub: After pushing, visit your GitHub wiki page to confirm that the api.md file displays correctly.