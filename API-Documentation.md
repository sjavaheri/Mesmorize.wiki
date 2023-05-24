Behold: our API documentation! 📚  Click on each endpoint to see more information. All API documenation follows the following format: 

## Class Name 🏛️ 

<details> 
<summary> <b> GET/POST/PUT/DELETE: </b> /pathToEndpoint </summary>

#### Description
Description of what endpoint does

#### Parameters
```type parameter```  description of parameter

#### Return Values
```json
{ 
"id": "String",
"message": "String",
"additionalContact": "String",
"status": "Status" 
} 
```
</details>

## Account 🔒 

<details> 
<summary> <b> POST: </b> /api/account </summary>

#### Description
Allows a user to create an account. Must be logged in with an account with Authority 'Server' to access it.

#### Parameters
```AccoutDto``` the account DTO object

#### Return Values
An account Dto object
```json
{
    "username": "String",
    "password": "String",
    "firstname": "String",
    "lastname": "String"
}
```
</details>

## Item 📖 

<details> 
<summary> <b> POST: </b> /api/item </summary>

#### Description
Allows users to create an item they are trying to memorize / have already memorized

#### Parameters
```Item```  An item DTO, with only certain fields necessary

```json
{
    "name": "String",
    "words": "String",
    "itemType": "ItemType",
    "favorite": boolean,
    "learnt": boolean,
    "themeIds": list,
    "source": SourceDTO { 
        "id": "String",
        "title": "String",
        "description": "String",
        "author": "String"
    }
}
```

#### Return Values
An item DTO
```json
{
    "name": "String",
    "words": "String",
    "dateCreated": "Date",
    "dateLastRevised" : "Date",
    "itemType": "ItemType",
    "favorite": boolean,
    "learnt": boolean,
    "username": "String",
    "themeIds": list,
    "practiceSessions": null,
    "source": SourceDTO { 
        "id": "String",
        "title": "String",
        "description": "String",
        "author": "String"
    }
}


```
</details>

<details> 
<summary> <b> GET: </b> /api/item </summary>

#### Description
Allows users to get all the items associated with their account, and filter them appropriately

#### Parameters
```Filter```  A FilterDTO, with no feilds necessary ( all nullable ). Returns the items associated with the account that sent the request.

```json
{
    "name": "String",
    "itemType": "String",
    "themeName": "String",
    "words": "String",
    "favorite": boolean
}
```

#### Return Values
An Array list of item DTOs
```json
{
    "name": "String",
    "words": "String",
    "dateCreated": "Date",
    "dateLastRevised" : "Date",
    "itemType": "ItemType",
    "favorite": boolean,
    "learnt": boolean,
    "username": "String",
    "themeIds": list,
    "practiceSessions": null,
    "source": SourceDTO { 
        "id": "String",
        "title": "String",
        "description": "String",
        "author": "String"
    }
}


```
</details>

## Login 🌀 

<details> 
<summary> <b> POST: </b> /api/login </summary>

#### Description
Returns a valid JWT token if the user is properly authenticated

#### Parameters
```AccountDTO``` An account DTO containing the accounts username and password only
```json
{
    "username": "String",
    "password": "String",
    "firstname": "String",
    "lastname": "String"
}
```


#### Return Values
A valid JWT token
</details>

<details> 
<summary> <b> GET: </b> /api/login </summary>

#### Description
Returns an account DTO if the token the user has is valid

#### Parameters
```AccountDTO``` An account DTO containing the account's information
```json
{
    "username": "String",
    "password": null,
    "firstname": "String",
    "lastname": "String"
}
```


#### Return Values
A valid JWT token
</details>

## Theme 🌻 

<details> 
<summary> <b> POST: </b> /api/theme?name="String" </summary>

#### Description
Creates a theme associated to the account sending the request

#### Parameters
```name``` a url parameter, the name of the string

#### Return Values

A response entity with a String confirmation message of creation

</details>
