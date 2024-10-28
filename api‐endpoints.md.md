A detailed api-endpoints.md file for your API documentation that includes sections for User Equipment (UE) Management, Session Management, and Subscription Management.

# API Endpoints

This document outlines the API endpoints available for interacting with the Open5GS platform. Each section provides information on the endpoint's purpose, request methods, parameters, and example responses.

## User Equipment (UE) Management

### 1. Register User Equipment

**Endpoint:** `/api/v1/ue/register`  
**Method:** `POST`  
**Description:** Registers a new User Equipment (UE) on the network.

**Request Body:**

```json
{
    "imsi": "123456789012345",
    "imei": "359123456789012",
    "msisdn": "1234567890",
    "authentication": {
        "type": "aka",
        "key": "your_auth_key"
    }
}

Response:

	•	Status Code: 201 Created
	•	Response Body:

{
    "message": "User Equipment registered successfully",
    "ue_id": "ue123456"
}

2. Deregister User Equipment

Endpoint: /api/v1/ue/deregister/{ue_id}
Method: DELETE
Description: Deregisters a User Equipment from the network.

Path Parameters:

	•	ue_id: The unique identifier of the User Equipment.

Response:

	•	Status Code: 204 No Content

Session Management

1. Create Session

Endpoint: /api/v1/session/create
Method: POST
Description: Creates a new session for the registered User Equipment.

Request Body:

{
    "ue_id": "ue123456",
    "apn": "internet",
    "session_type": "default",
    "pdn_type": "ipv4"
}

Response:

	•	Status Code: 201 Created
	•	Response Body:

{
    "session_id": "session123456",
    "message": "Session created successfully"
}

2. Delete Session

Endpoint: /api/v1/session/delete/{session_id}
Method: DELETE
Description: Deletes an existing session.

Path Parameters:

	•	session_id: The unique identifier of the session.

Response:

	•	Status Code: 204 No Content

Subscription Management

1. Retrieve Subscription Information

Endpoint: /api/v1/subscription/{ue_id}
Method: GET
Description: Retrieves subscription details for a specific User Equipment.

Path Parameters:

	•	ue_id: The unique identifier of the User Equipment.

Response:

	•	Status Code: 200 OK
	•	Response Body:

{
    "ue_id": "ue123456",
    "subscription": {
        "msisdn": "1234567890",
        "data_limit": "10GB",
        "expiration_date": "2024-12-31"
    }
}

2. Update Subscription

Endpoint: /api/v1/subscription/update
Method: PUT
Description: Updates the subscription details for a User Equipment.

Request Body:

{
    "ue_id": "ue123456",
    "data_limit": "20GB"
}

Response:

	•	Status Code: 200 OK
	•	Response Body:

{
    "message": "Subscription updated successfully"
}

Conclusion

The above API endpoints provide essential functionality for managing User Equipment, sessions, and subscriptions within the Open5GS framework. Each endpoint is designed for ease of use and integration, allowing developers to efficiently implement telecommunications services.

For further details or support, please refer to our [Support](https://github.com/JoftheV/open5gs/wiki/_new#) section or contact the development team.

This `api-endpoints.md` file gives a structured overview of key API endpoints, including their descriptions, request formats, and responses. If you need any modifications or additional details, feel free to ask!