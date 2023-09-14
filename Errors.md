# Error codes

Below are the error codes that will be in the response

Common JSON:

* status: string
* message: string
* statusCode: int
* errorType: string
* error: obj

### Entities:
1. File
2. Project
3. Refresh token
4. Role
5. Task column
6. Task
7. Task type
8. User

### Error types:
1. AUTH
2. PROJECT


### AUTH type error obj fields:
* entity: string
* fieldName: string
* value: string

## NOT_FOUND - 404

Usually it's used for entity - when entity not found. 

### Example: 

```
{
   "statusCode": 404,
   "status": "NOT_FOUND",
   "errorType": "AUTH",
   "message": "User with id=4 not found",
   "error": {
       "entity": "User",
       "fieldName": "id",
       "value": "4"
   }
}
```

## ENTITY_ALREADY_EXISTS - 409

Now this error code is used only when registering a user. If entity already exists in database, this error occurs

### Example: 

```
{
   "statusCode": 409,
   "status": "ENTITY_ALREADY_EXISTS",
   "errorType": "AUTH",
   "message": "User with email=some_email@email.com already exists",
   "error": {
       "entity": "User",
       "fieldName": "email",
       "value": "some_email@email.com"
   }
}
```

List of entities can be found in **NOT_FOUND** error code description


## ARGUMENT_NOT_VALID - 422

For example, project name can't be null

### Example: 

```
{
   "statusCode": 422,
   "status": "ARGUMENT_NOT_VALID",
   "errorType": "PROJECT",
   "message": "[Invalid Name: Empty name]",
   "error": {
       "reason": "[Invalid Name: Empty name]"
   }
}
```

## TOKEN_EXPIRED - 401

```
{
   "statusCode": 401,
   "status": "TOKEN_EXPIRED",
   "errorType": "TOKEN",
   "message": "Failed for [token]: Access token has expired. Please make a new authenticate request"
}
```

## PROJECT_OWNER - 409

```
{
   "statusCode": 409,
   "status": "PROJECT_OWNER",
   "errorType": "PROJECT",
   "message": "You cannot perform any actions with the owner in this project"
}
```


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