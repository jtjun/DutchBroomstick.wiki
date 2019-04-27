# [Users](Model#user)

## Create User

* **Request:** POST /users/
  - **Headers**
  - **URL Params**
  - **Data Params**
    - `username` : **필수.**
    - `password` : **필수.**
    - `default_nickname`
    - `default_account`

* **Response:**
  - **Success**
    - **Code:** 201 Created
    - **Content:**
    ```json
    {
      "id": 1,
      "username": "Username",
      "default_nickname": "",
      "default_account": ""
    }
    ```

  - **Error**
    - **Code:** 400 Bad Request
    - **Content:**
    ```json
    { "<field_name>" : ["<error_message>"] }
    ```


## Get User Auth Token

* **Request:** POST /token/
  - **Headers**
  - **URL Params**
  - **Data Params**
    - `username` : **필수.**
    - `password` : **필수.**

* **Response:**
  - **Success**
    - **Code:** 200 OK
    - **Content:**
    ```json
    {
      "token": "[TOKEN]"
    }
    ```

  - **Error**
    - **Code:** 400 Bad Request
    - **Content:**
    ```json
    {
      "non_field_errors": [
        "Unable to log in with provided credentials."
      ]
    }
    ```

    OR

    - **Code:** 403 Forbidden
    - **Content:**
    ```json
    {
      "detail": "You do not have permission to perform this action."
    }
    ```


## Get User Info

* **Request:** GET /users/:username/
  - **Headers**
    - **Authorization** : `Token [AUTH_TOKEN]`
  - **URL Params**
  - **Data Params**

* **Response:**
  - **Success**
    - **Code:** 200 OK
    - **Content:**
    ```json
    {
      "id": 1,
      "username": "Username",
      "default_nickname": "",
      "default_account": ""
    }
    ```

  - **Error**
    - **Code:** 401 Unauthorized
    - **Content:**
    ```json
    {
      "detail": "Authentication credentials were not provided."
    }
    ```

    OR

    - **Code:** 403 Forbidden
    - **Content:**
    ```json
    {
      "detail": "You do not have permission to perform this action."
    }
    ```
