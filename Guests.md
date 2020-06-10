**Create a new Guest**  
_GET /guests_  
Request:  
JSON  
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
Success | 201 Created  
Failure | 400 Bad Request | If request is missing property

**Get a specific guest**
_GET /guests_  
Request:  
JSON  
Name | Type | Description | Required?  
-----|------|-------------|----------  
f_name | String | First Name | Yes  
l_name | String | Second Name | Yes  
dietary_restrictions | String | Description of dietary restrictions | Yes  
