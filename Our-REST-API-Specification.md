A big problem for REST APIs is its lack of standard specification. If you put 10 developers in a room and ask them what a REST API is, they are bound to all disagree on something. In order for developers at Hack4Impact to easily pick up, develop, or utilize APIs that are developed by Hack4Impact, we have made a REST API specification for all REST APIs developed inside of Hack4Impact. 

# Specification
This specification is not meant to be a stringent one. It's more a specific guideline in parts where standardization would provide more clarity and allow for greater developer velocity cross-team. Our [Inspiration](https://medium.com/@shazow/how-i-design-json-api-responses-71900f00f2db).

## HTTP header functions
- **GET** -- Read a specific resource (by an identifier) or a collection of resources. Do not use a payload for this and it must not change any resource. 
- **POST** -- Create a new resource. Also a catch-all function for operations that don't fit into the other functions.
- **PUT** -- Update a specific resource (by an identifier) or a collection of resources. 

- **DELETE** -- Delete a specific resource by an identifier.

## Sensible Resource Names
Creating good resource names will allow frontend developers and yourself easily navigate the API. 
1. Use plural nouns, everything as lowercase, and use `_` or `-` to for spaces
```
Good: /users
Bad: /user
```
2. Do not use query-string parameters for queries. Only use them for filtering
```
Good: /users/1
Bad: /users?id=1
```
3. Keep URLs as short as possible
4. Create URLs that follow the hierarchy of the resources. Ex: get the email of the User with id=1
```
/users/1/email
```

## Response JSON format
Always use JSON as your response since Javascript parses it real fast. **ALL** your responses should look like this: 
```Javascript
{
  "code": 200, 
  "message": "", 
  "result": {}, 
  "success": true
}
```
where `results` should hold a dictionary of your data that you want to send. 

**Status Codes**

Your status codes should be shown in the attribute `code` and in the HTTP Response Header. Here are some main ones:
- **200** -- OK
- **400** -- Bad Request - identifier doesn't point to any resource, forbidden, missing data, etc.
- **500** -- Internal Server Error - server screwed up

**Message**

Messages are made for developers. Make these messages concise but specific to the error they ran into. You may use Exception Errors

**`Success` attribute**

This will be a boolean that will show `success` whenever the status code is 200 to 320.


### Flask Boilerplate 
Flask boilerplate will include a utility helper function to create responses. Look at the code in `/api/utils.py` for more information on how to use it and how it works. 
