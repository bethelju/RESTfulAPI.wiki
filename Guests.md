### Create a new guest
_POST /guests_  
Request:  JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
f_name | String | First Name | Yes  
l_name | String | Second Name | Yes  
dietary_restrictions | String | Description of dietary restrictions | Yes  

Request Body Example:  

    `{`  
        `f_name: "Bob",`  
        `l_name: "Belcher",`  
        `dietary_restrictions: "Vegetarian"`  
    `}`  
Response:  
Empty if success  
JSON if failure 
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 400 Bad Request | If request is missing property
***
### Get a specific guest
_GET /guests/:id_  
Request: URL     
Response: JSON
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 404 Not Found | The specified guest was not found  
  
Response Example:  

    `{`  
        `"carrier": {`  
            `"id": "5745753746046976",`  
            `"self": "https://restfulapi-278600.wl.r.appspot.com/lodgings/5745753746046976"`  
        `},`  
        `"dietary_restrictions": "Meat-only",`  
        `"l_name": "Belcher",`  
        `"f_name": "Bob",`  
        `"id": "5640638045356032",`  
        `"self": "https://restfulapi-278600.wl.r.appspot.com/guests/5640638045356032"`  
    `}`  
***
### Get all guests
_GET /guests_  
Request: URL  
Response: JSON
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A  

Response Example:
  
    `{`  
        `"results": [`  
            `{`  
                `"carrier": {`  
                    `"id": "5745753746046976",`  
                    `"self": "https://restfulapi-278600.wl.r.appspot.com/lodgings/5745753746046976"`  
                `},`  
                `"dietary_restrictions": "Meat-only",`  
                `"l_name": "Belcher",`  
                `"f_name": "Bob",`  
                `"id": "5640638045356032",`  
                `"self": "https://restfulapi-278600.wl.r.appspot.com/guests/5640638045356032"`  
            `},`  
            `{`  
                `"carrier": null,`  
                `"l_name": "Kim",`  
                `"f_name": "Charlie",`  
                `"id": "6196328497414144",`  
                `"self": "https://restfulapi-278600.wl.r.appspot.com/guests/6196328497414144"`  
            `}`  
        `]`  
    `}`  
***
### Delete a specific guest
_DELETE /guests/:id_  
Request: URL  
Response:   
Empty if Success  
JSON if Failure  
Outcome | Status Code | Notes
------- | -------|-----------
Success | 204 No Content | N/A
Failure | 404 Not Found | The specified guest was not found  
***
### Edit a specific guest (Completely) 
_PUT /guests/:id_  
Request: JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
f_name | String | First Name | Yes  
l_name | String | Second Name | Yes  
dietary_restrictions | String | Description of dietary restrictions | Yes  

Request Body Example:  

    `{`  
        `f_name: "Tina",`  
        `l_name: "Belcher",`  
        `dietary_restrictions: "Carnivore Diet"`  
    `}`  
Response:  
Empty if success  
JSON if failure 
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 400 Bad Request | If request is missing property
***
### Edit a specific guest (Partially) 
_PATCH /guests/:id_  
Request: JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
f_name | String | First Name | No  
l_name | String | Second Name | No  
dietary_restrictions | String | Description of dietary restrictions | No  

Request Body Example:  

    `{`  
        `f_name: "Louise",`   
    `}`  
Response:  
Empty if success  
JSON if failure 
Outcome | Status Code | Notes
------- | -------|-----------
Success | 201 Created | N/A
Failure | 400 Bad Request | If all properties missing  