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
Authentication will be done by Google Firebase which will identify the user.

https://firebase.google.com/docs/auth

# Expected Deliverables and Tasks
API endpoints for signing up using email and password , logging in, and CRUD operations for To-do list tasks.
