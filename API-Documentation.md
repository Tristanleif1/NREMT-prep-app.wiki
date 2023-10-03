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
        ```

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
      "id": 1,   
     {
    "answer": "Stabilize the patient and prepare for immediate transport",
    "flashcardSetId": 3,
    "id": 1,
    "question": "You arrive to find a 48 year old male complaining that his chest feels heavy. The patient is awake and talking to you. During your assessment, you note that his skin is pale, cool, and clammy. Your first step is to:",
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
### Delete a Flashcard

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

## Flashcard Sets

### Get all Flashcard sets

Returns all the flashcard sets in the database.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/api/flashcard-sets/'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "flashcard_sets": [
        {
            "flashcards": [
                {
                    "answer": "contractions are 5 minutes apart",
                    "flashcardSetId": 1,
                    "id": 9,
                    "question": "Which of the following is NOT an imminent sign that birthing is going to occur",
                    "topicId": 4,
                    "userId": 3
                },
                {
                    "answer": "faster heart rates and respiration and lower average blood pressure",
                    "flashcardSetId": 1,
                    "id": 17,
                    "question": "What are differences in vital signs in pediatric population?",
                    "topicId": 1,
                    "userId": 3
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
### Create a Flashcard Set

Creates and returns a new flashcard set.

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/flashcard-sets/'
  * Headers:
    * Content-Type: application/json
  * Body:

       ```json
    {
    "title": "Heart & Circulation,
    "userId": 2
}
           ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "flashcards": [],
    "id": 6,
    "title": "Heart & Circulation",
    "userId": 4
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

### Get details of a FlashcardSet from an id

Returns the details of a flashcardSet specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/api/flashcard-sets/:flashcardSetId'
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
            "answer": "contractions are 5 minutes apart",
            "flashcardSetId": 1,
            "id": 9,
            "question": "Which of the following is NOT an imminent sign that birthing is going to occur",
            "topicId": 4,
            "userId": 3
        },
        {
            "answer": "faster heart rates and respiration and lower average blood pressure",
            "flashcardSetId": 1,
            "id": 17,
            "question": "What are differences in vital signs in pediatric population?",
            "topicId": 1,
            "userId": 3
        },
        {
            "answer": "palpate the brachial artery in the upper arm",
            "flashcardSetId": 1,
            "id": 18,
            "question": "Where would you check a pulse in a pediatric patient",
            "topicId": 2,
            "userId": 3
        },
        {
            "answer": "Secure the airway, administer 02, and transport to the hospital",
            "flashcardSetId": 1,
            "id": 24,
            "question": "What is the treatment of AMS in pediatric population?",
            "topicId": 1,
            "userId": 3
        }
    ],
    "id": 1,
    "title": "Pediatrics",
    "userId": 3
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
### Get all Flashcard Sets owned by the Current User

Returns all the flashcard sets owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/flashcard-sets/my-sets'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "my_flashcardSets": [
        {
            "flashcards": [
                {
                    "answer": "Remove to accomodate the transportation of the patient",
                    "flashcardSetId": 2,
                    "id": 4,
                    "question": "What are you NOT supposed to do during the treatment of an impaled object?",
                    "topicId": 5,
                    "userId": 4
                },
                {
                    "answer": "sinoatriual node",
                    "flashcardSetId": 2,
                    "id": 5,
                    "question": "The electrical impulse generated in the right atrium is called the ____?",
                    "topicId": 2,
                    "userId": 4
                },
                {
                    "answer": "avulsion",
                    "flashcardSetId": 2,
                    "id": 6,
                    "question": "You are treating a patient that has been involved in a motor vehicle accident. You can lift a flap of skin on the patient's head. This type of injury is referred to as: ____",
                    "topicId": 5,
                    "userId": 4
                },
                {
                    "answer": "heat stroke",
                    "flashcardSetId": 2,
                    "id": 7,
                    "question": "Which kind of heat emergency is considered a true emergency?",
                    "topicId": 3,
                    "userId": 2
                },
                {
                    "answer": "Large, muscular individual",
                    "flashcardSetId": 2,
                    "id": 10,
                    "question": "Which patient characteristic does NOT represent a potential for violence?",
                    "topicId": 3,
                    "userId": 4
                },
                {
                    "answer": "talk the patient down by reassuring the patient",
                    "flashcardSetId": 2,
                    "id": 12,
                    "question": "A 29 year old male has taken LSD. The patient appears very anxious and in a panic state. He is showing signs of 
                                paranoia. You should:",
                    "topicId": 3,
                    "userId": 4
                },
                {
                    "answer": "death",
                    "flashcardSetId": 2,
                    "id": 13,
                    "question": "What is the most serious side effect of alcohol consumption?",
                    "topicId": 3,
                    "userId": 4
                },
                {
                    "answer": "not a significant mechanism of injury",
                    "flashcardSetId": 2,
                    "id": 14,
                    "question": "You arrive on the scene of an acident where a 16 year old male fell approximately 12 feet. This is considered___: ",
                    "topicId": 3,
                    "userId": 4
                },
                {
                    "answer": "Oversight of the patient-care aspects of an EMS system by the Medical Director",
                    "flashcardSetId": 2,
                    "id": 15,
                    "question": "What is Medical Direction?",
                    "topicId": 3,
                    "userId": 4
                },
                {
                    "answer": "What EMT's are allowed or trained to do",
                    "flashcardSetId": 2,
                    "id": 16,
                    "question": "What is Scope of Practice?",
                    "topicId": 3,
                    "userId": 4
                }
            ],
            "id": 2,
            "title": "General Questions",
            "userId": 4
        },
        {
            "flashcards": [],
            "id": 6,
            "title": "New Flashcard Set through Postman",
            "userId": 4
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
### Edit a Flashcard Set

Updates and returns an existing flashcard set.

* Require Authentication: true
* Require proper authorization: flashcard set must belong to the current user
* Request
  * Method: PUT
  * URL: '/api/flashcard-sets/:flashcardId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
  {
    "flashcards": [
        {
            "answer": "Remove to accomodate the transportation of the patient via edit",
            "flashcardSetId": 2,
            "id": 4,
            "question": "What are you NOT supposed to do during the treatment of an impaled object?",
            "topicId": 5,
            "userId": 4
           },
        {
            "answer": "sinoatriual node",
            "flashcardSetId": 2,
            "id": 5,
            "question": "The electrical impulse generated in the right atrium is called the ____ edited?",
            "topicId": 2,
            "userId": 4
        }
     ],
    "id": 2,
    "title": "General Questions",
    "userId": 4
}


    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
    "flashcards": [
        {
            "answer": "Remove to accomodate the transportation of the patient via edit",
            "flashcardSetId": 2,
            "id": 4,
            "question": "What are you NOT supposed to do during the treatment of an impaled object?",
            "topicId": 5,
            "userId": 4
        },
        {
            "answer": "sinoatriual node",
            "flashcardSetId": 2,
            "id": 5,
            "question": "The electrical impulse generated in the right atrium is called the ____ edited?",
            "topicId": 2,
            "userId": 4
        }
    ],
    "id": 2,
    "title": "General Questions",
    "userId": 4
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
### Delete a Flashcard Set

Deletes an existing flashcard.

* Require Authentication: true
* Require proper authorization: Flashcard Set must belong to the current user
* Request
  * Method: DELETE
  * URL: '/flashcard-sets/:flashcardSetId'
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


