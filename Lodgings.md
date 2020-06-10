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