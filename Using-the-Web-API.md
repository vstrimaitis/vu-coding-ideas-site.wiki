# Using the Web API
This page describes the usage of the web API.
Some things to be noted:
* All IDs are of the GUID format (for example `430f1043-9250-4e4e-8f77-2aef475988a4`)
* A rating can be either `1` or `-1` only
* A password must fulfill the following requirements:
    - Is between 8 and 64 (inclusive) characters long
    - Contains at least one number
    - Contains at least one lowercase letter
    - Contains at least one uppercase letter
    - Contains at least one special character
* A user's proficiency in a programming language (user's skill) can be between `1` and `5`, inclusive.

## Usage

### Programming languages
* Get all programming languages: **`GET /api/ProgrammingLanguage`**
* Get a specific programming language: **`GET /api/ProgrammingLanguage/{languageId}`**
* Add a programming language: **`POST /api/ProgrammingLanguage`**. JSON body:
    - `{"Name": "Language name"}`
* Update a programming language: **`PUT /api/ProgrammingLanguage`**. JSON body:
    - `{"Id": "Id of the language to update", "Name": "New language name"}`
* Delete a programming language: **`DELETE /api/ProgrammingLanguage/{id}`**

### Posts
* Get all posts in a specified page: **`GET /api/Post/InPage/{pageNumber}`**
* Get information about a specific post: **`GET /api/Post/{id}`**
* Add a post: **`POST /api/Post`**. JSON body:
    - `{"AuthorId": "User's id", "PublishDate": "2016-12-05T00:00:00", "Title": "Some title", "Content": "Some content"}`
* Update a post: **`PUT /api/Post`**. JSON body:
    - `{"Id":"post's id", "Title": "New title", "Content": "New content"}`
* Delete a post: **`DELETE /api/Post/{id}`**

### Comments
* Get all comments under a specific post in some page: **`GET /api/Comment/{postId}/{pageNumber}`**
* Add a new comment: **`POST /api/Comment`**. JSON body:
    - `{"AuthorId": "User's id", "PublishDate": "2016-12-05T00:00:00", "Content": "some content", "PostId": "Post's id"}`
* Update a comment: **`PUT /api/Comment`**. JSON body:
    - `{"Id": "Comment's id", "Content": "new content"}`
* Delete a comment: **`DELETE /api/Comment/{id}`**

### Ratings
* Get the total rating of an entity: **`GET /api/Rating/{entityId}`**
* Get the rating from a specific user on a specific entity: **`GET /api/Rating/{entityId}/{userId}`**
* Add a new rating: **`POST /api/Rating`**. JSON body:
    - `{"EntityId": "post or comment's id", "UserId": "user's id", "Rating": 1}`
* Update a rating: **`PUT /api/Rating`**. JSON body:
    - `{"EntityId": "post or comment's id", "UserId": "user's id", "Rating": -1}`
* Delete a rating: **`DELETE /api/Rating/{entityId}/{userId}`**

### Saved posts
* Get all saved posts of a specific user in a specific page: **`GET /api/Saved/{userId}/{pageNumber}`**
* Save a post: **`POST /api/Saved`**. JSON body:
    - `{"UserId": "user's id", "PostId": "post's id"}`
* Unsave a post: **`DELETE /api/Saved/{userId}/{postId}`**

### Users
* Get all information about a specific user: **`GET /api/User/{id}`**
* Get a user's id: **`GET /api/User/Validate/{login}/{password}`**
    - The `login` can be either the user's email or the username
* Get most active posters (the user's with the most posts under their belt): **`GET /api/User/MostActivePosters/{howMany}`**
* Add a new user: **`POST /api/User`**. JSON body:
    - `{ "DateOfBirth": "2000-01-01", "Email": "some@email.com", "Username": "someUsername", "Password": "Some_password1", "FirstName": "First", "LastName": "Last"}`
    - The following properties can be omitted:
        * `DateOfBirth`
        * `Username`
        * `FirstName`
        * `LastName`
* Update a user's information: **`PUT /api/User`**. JSON body:
    - `{ "Id": "user's id", "DateOfBirth": "2000-01-02", "Email": "other@email.com", "Username": "otherUsername", "Password": "Other_password1", "FirstName": "OtherFirst", "LastName": "OtherLast"}`
    - Only the `Id` property is required - others can be supplied as needed
* Delete a user: **`DELETE /api/User/{id}`**

### User skills
* Add a new skill: **`POST /api/Skill`**. JSON body:
    - `{ "UserId": "user's id", "LanguageId": "programming language's id", "Proficiency": 2 }`
* Update a skill: **`PUT /api/Skill`**. JSON body:
    - `{ "UserId": "user's id", "LanguageId": "programming language's id", "Proficiency": 4 }`
* Delete a skill: **`DELETE /api/Skill/{userId}/{languageId}`**