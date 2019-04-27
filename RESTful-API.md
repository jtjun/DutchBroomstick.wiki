# [Users](Model#user)

## Create User

* **Request:** POST /users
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
