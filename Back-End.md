# High-level architecture:
A node JS Express server will be used alongside real-time database on Google Firebase.

# Data Model
Data will be stored in a JSON format:

```
{
	“user_id1” : {
		“email” : ______,
		“todolist” : [
			{
				“entry_id” : ____,
				“title” : ____,
				“date” : ____,
				“time” : ____,
				“description” : ____,
				“ticked” : True/False,
                                   },
			{
				“entry_id” : ____,
				“title” : ____,
				“date” : ____,
				“time” : ____,
				“description” : ____,
				“ticked” : True/False,
                                   },
		]
	},
	“user_id2” : {
		“email” : ______,
		“todolist” : [
			{
				“entry_id” : ____,
				“title” : ____,
				“date” : ____,
				“time” : ____,
				“description” : ____,
				“ticked” : True/False,
                                   },
		]
	},
	.
	.
	.
}

```
Reading and writing to database


https://firebase.google.com/docs/database/web/read-and-write

# Authentication
Authentication will be done by Google Firebase which will identify the user based on a token.

https://firebase.google.com/docs/auth

# API endpoints
## Signing up an user
* Method: POST
* URI: /signup
* Request payload: user representation
  
> ```
>  {
>    email:
>    password:
>  }
>  ```
* Response payload: bearer token for the user
> ```
> {
>    token : xxxx
> }
>  
> ```
* Response code: 
 > * 201 if user is able to be created successfully
 > * 400 if email or password (must be at least 6 characters) is not in valid form or if a user with this email address already exists.

## User Logging in
* Method: POST
* URI: /login
* Request payload: user representation
  
> ```
>  {
>    email:
>    password:
>  }
>  ```
* Response payload: bearer token for the user
> ```
> {
>    token : xxxx
> }
>  
> ```
* Response code: 
 > * 200 if user is able to successfully login
 > * 401 if either email/ password does not match whats stored in firebase


