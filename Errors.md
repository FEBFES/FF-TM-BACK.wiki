# Error codes

Below are the error codes that will be in the response

## NOT_FOUND

Usually it's used for entity, when entity not found. 

JSON:

* status: string
* entity: string
* fieldName: string
* value: string
* message: string

The following entities currently exist: 
1. File
2. Project
3. Refresh token
4. Role
5. Task column
6. Task
7. Task type
8. User

Example: 

```
{
   "status": "NOT_FOUND"
   "entity": "User"
   "fieldName": "id"
   "value": "4"
   "message": "User with id=4 not found"
}
```

## ENTITY_ALREADY_EXISTS

Now this error code is used only when registering a user. If entity already exists in database, this error occurs

JSON:

* status: string
* entity: string
* fieldName: string
* value: string
* message: string

Example: 

```
{
   "status": "ENTITY_ALREADY_EXISTS"
   "entity": "User"
   "fieldName": "email"
   "value": "some_email@email.com"
   "message": "User with email=some_email@email.com already exists"
}
```

List of entities can be found in **NOT_FOUND** error code description




--- COMMENTARIY FROM CEO OF THE F/F ---
```
{
   "status": "ENTITY_ALREADY_EXISTS",
   "errorType": "AUTH",
   "statusCode": "228",
   "structure": {
     "entity": "User"
     "fieldName": "email"
     "value": "some_email@email.com"
     "message": "User with email=some_email@email.com already exists"
   }
}
```

```
{
   "status": "ENTITY_ALREADY_EXISTS",
   "errorType": "RIGHTS",
   "statusCode": 403,
   "structure": {
     "message": "Forbidden (member rights)"
   }
}
```

Ваня, когда будешь делать структуры в обстракциях(errorType) (авторизация, регистрация), то проверь чтобы в рамках одной обстракции была одна структура создания ошибки ('{user} with {email} already exist')