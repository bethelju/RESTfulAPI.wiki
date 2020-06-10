Note: A user must have a valid JWT token to make calls to lodging endpoints. Additionally, they can only directly view and manipulate lodgings that they've created themselves
### Create a Lodging
_POST /lodgings_  
Request: JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
name | String | The name of the lodging | Yes  
type | String | The type of lodging | Yes  
size | Integer | Sq. foot size of lodging | Yes 

Request Example:

    {
	  "name": "Hotel California",
	  "type": "A lovely place",
	  "size": 800
    }   

Response:  
Empty if success  
JSON if failure 
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 400 Bad Request | If request is missing property
***
### Get a specific lodging
_GET /lodgings/:id_  
Request: URL     
Response: JSON
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 404 Not Found | The specified lodging was not found 

Response Example:  

    {
        "name": "Hotel California",
        "guests": [
            "5714080711049216"
        ],
        "size": 800,
        "type": "A lovely place",
        "owner": "102468076144995389221",
        "id": "5739956077068288",
        "self": "https://restfulapi-278600.wl.r.appspot.com/lodgings/5739956077068288"
    } 
***
### Get all lodgings
_GET /lodgings_  
Request: URL  
Response: JSON
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A  

Response Example:

    {
        "results": [
            {
                "owner": "102468076144995389221",
                "name": "Magic Treehouse",
                "guests": [],
                "size": 150,
                "type": "Treehouse",
                "id": "5681556802764800",
                "self": "https://restfulapi-278600.wl.r.appspot.com/lodgings/5681556802764800"
            },
            {
                "name": "Hotel California",
                "guests": [
                    "5640638045356032"
                ],
                "size": 800,
                "type": "A lovely place",
                "owner": "102468076144995389221",
                "id": "5745753746046976",
                "self": "https://restfulapi-278600.wl.r.appspot.com/lodgings/5745753746046976"
            }
        ]
    }
***
### Delete a specific lodging
_DELETE /lodgings/:id_  
Request: URL  
Response:   
Empty if Success  
JSON if Failure  
Outcome | Status Code | Notes
------- | -------|-----------
Success | 204 No Content | N/A
Failure | 404 Not Found | The specified lodging was not found  
***
### Edit a specific lodging (Completely) 
_PUT /lodgings/:id_  
Request: JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
name | String | The name of lodging | Yes  
type | String | The type of lodging | Yes  
size | Integer | Sq. foot size of lodging | Yes  

Request Body Example:  

    {  
        name: "Hearst Castle",  
        type: "Castle",  
        size: 68500  
    }  
Response:  
Empty if success  
JSON if failure 
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 400 Bad Request | If request is missing property
***
### Edit a specific lodging (Partially) 
_PATCH /lodgings/:id_  
Request: JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
name | String | The name of lodging | Yes  
type | String | The type of lodging | Yes  
size | Integer | Sq. foot size of lodging | Yes  

Request Body Example:  

    {    
        size: 68501  
    }  
Response:  
Empty if success  
JSON if failure 
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 400 Bad Request | Request has no valid properties
***
### Place a Guest in a Lodging
_PUT lodgings/:id/guests/:id_  
Request: URL  
Response:   
Empty if success  
JSON if failure
Outcome | Status Code | Notes
------- | -------|-----------
Success | 204 No Content | N/A
Failure | 404 Not found | No matching lodging or guest  
***  
### Remove a Guest from a Lodging
_DELETE lodgings/:id/guests/:id_  
Request: URL  
Response:   
Empty if success  
JSON if failure
Outcome | Status Code | Notes
------- | -------|-----------
Success | 204 No Content | N/A
Failure | 404 Not found | No matching lodging or guest  