# `Rescue Ready`

## Link to Live Site
https://rescueready.onrender.com/

## Database Schema Design
<a href="https://dbdiagram.io/d/CAPSTONE-PROJECT-6500fbcd02bd1c4a5e73f0c2" target="_blank">Database Schema</a>

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

Returns the information about the all users in an array of dictionaries.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/api/users/'
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    
    "users": [
        {
            "email": "demo@aa.io",
            "id": 1,
            "username": "Demo"
        }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/auth/login'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demo@aa.io",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "email": "demo@aa.io",
    "id": 1,
    "username": "Demo"
}

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/auth/signup'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "username": "von123456",
   "email": "vonessex@aa.io",
   "password": "password"
    }

    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "email": "vonessex@aa.io",
    "id": 12,
    "username": "von123456"
      }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```
## Flashcards

### Get all Flashcards

Returns all the flashcards in the database.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/api/flashcards/'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "flashcards": [
        {
            "answer": "administer supplemental oxygen",
            "flashcardSetId": 3,
            "id": 1,
            "question": "You arrive to find a 48 year old male complaining that his chest feels heavy. The patient is awake and talking to you. During 
                         your assessment, you note that his skin is pale, cool, and clammy. Your first step is to:",
            "topicId": 2,
            "userId": 1
        },
        {
            "answer": "inferior/superior vena cavae, right atrium, right ventricle, lungs, left ventricle, aorta",
            "flashcardSetId": 3,
            "id": 2,
            "question": "What is the correct folow of blood through the heart and lungs?",
            "topicId": 2,
            "userId": 1
        },
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```
### Get all Flashcards owned by the Current User

Returns all the flashcards owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/flashcards/my-flashcards'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "my_flashcards": [
        {
            "answer": "administer supplemental oxygen",
            "flashcardSetId": 3,
            "id": 1,
            "question": "You arrive to find a 48 year old male complaining that his chest feels heavy. The patient is awake and talking to you. During your assessment, you note that his skin is pale, cool, and clammy. Your first step is to:",
            "topicId": 2,
            "userId": 1
        },
        {
            "answer": "inferior/superior vena cavae, right atrium, right ventricle, lungs, left ventricle, aorta",
            "flashcardSetId": 3,
            "id": 2,
            "question": "What is the correct folow of blood through the heart and lungs?",
            "topicId": 2,
            "userId": 1
        }
    ]
}
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Get details of a Flashcard from an id

Returns the details of a flashcard specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/api/flashcards/:flashcardId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
    "answer": "inferior/superior vena cavae, right atrium, right ventricle, lungs, left ventricle, aorta",
    "flashcardSetId": 3,
    "id": 2,
    "question": "What is the correct folow of blood through the heart and lungs?",
    "topicId": 2,
    "userId": 1
}
      ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```
### Create a Flashcard

Creates and returns a new flashcard.

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/flashcards/'
  * Headers:
    * Content-Type: application/json
  * Body:

       ```json
    {
    "topicId": 3,
    "question": "What are you NOT supposed to do during the treatment of an impaled object?",
    "answer": "Remove to accomodate the transportation of the patient"
}

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
    "answer": "Remove to accomodate the transportation of the patient",
    "flashcardSetId": null,
    "id": 26,
    "question": "What are you NOT supposed to do during the treatment of an impaled object?",
    "topicId": 3,
    "userId": 1
}   ```



* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Edit a Flashcard

Updates and returns an existing flashcard.

* Require Authentication: true
* Require proper authorization: flashcard must belong to the current user
* Request
  * Method: PUT
  * URL: '/api/flashcards/:flashcardId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "question": "You arrive to find a 48 year old male complaining that his chest feels heavy. The patient is awake and talking to you. During your assessment, you note that his skin is pale, cool, and clammy. Your first step is to:",
    "answer": "Stabilize the patient and prepare for immediate transport"
     }

    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,    ```json
     {
    "answer": "Stabilize the patient and prepare for immediate transport",
    "flashcardSetId": 3,
    "id": 1,
    "question": "You arrive to find a 48 year old male complaining that his chest feels heavy. The patient is awake and talking to you. During your assessment, you note that his skin is pale, cool, and clammy. Your first step is to:",
    "topicId": 2,
    "userId": 1
       }   ```



* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```
### Delete a Project

Deletes an existing flashcard.

* Require Authentication: true
* Require proper authorization: Flashcard must belong to the current user
* Request
  * Method: DELETE
  * URL: '/flashcards/:flashcardId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

