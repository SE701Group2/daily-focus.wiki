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

# Testing 
## Unit Testing
Jest and Supertest will be used for unit testing the API endpoints

See:
https://www.rithmschool.com/courses/intermediate-node-express/api-tests-with-jest
https://jestjs.io/docs/25.x/mock-functions

Firebase instances and Firebase real-time database instances will be mocked

an example of a mocking the firebase instance is:
```
// mockFirebase.js

const mockFirebase = {
  auth: jest.fn(() => (mockAuthObject)),
  initializeApp: jest.fn(({}) => ({})) 

}

module.exports = mockFirebase;
```

To inject this mock when test scripts are ran, see the following example:

```
// signup.test.js

jest.mock('firebase', () => {
    const {mockFirebase} = require("../test_utils/mocks/mockFirebase")
    return mockFirebase
});
```

Function calls on this mock object can be tested:
```
//signup.test.js

 it("when a valid email and password is given it returns 201 and makes calls to firebase", async () => {
        const response = await request(app).post('/signup')
        .set("Accept", "application/json")
        .send(validPasswordAndEmailInput)

        expect(response.status).toBe(201);
        expect(response.body).toEqual(mockToken);

        //tests firebase method calls for creating a user
        expect(firebase.auth).toHaveBeenCalled();
        expect(firebase.auth().createUserWithEmailAndPassword)
        .toHaveBeenCalledWith(validPasswordAndEmailInput.email, validPasswordAndEmailInput.password);

        //tests database calls
        expect(database.ref).toHaveBeenCalledWith('/');
        expect(database.ref().update).toHaveBeenCalledWith({
            [mockUid] : {
                email: validPasswordAndEmailInput.email
            }
        });
    });
```

