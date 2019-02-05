# Setting up a Development Environment

### Package Requirements

### Working Locally 

Installing the following modules will assist with working and testing the application locally. 

```
// Web framework for node.js
npm install --save express 

// Object data modeling library for MongoDB and Node.js - manages relationship with data
npm install --save mongoose

// HTTP request logger middleware for node.js
npm install --save morgan 

// Not required but useful - automatically restarts node app changes are made in the file
npm install --save nodemon 
```

Launch the back-end locally with:
```
nodemon server.js
```

### Testing with Postman
Test GET and POST requests with Postman.

GET Request: Retrieve all test data
http://localhost:3000/selectionSort

POST Request: Populate the database with test data
```
{
    "date": "2020",
    "time": "1600",
    "userSelected":"Aspirin",
    "userNotSelected":"Tramadol"
}
```




