## Login as Employer

**To log in as an employer, you need to send a POST request to the following URL:**

- **URL:** `POST` http://localhost:8081/employer/login

- **Description:** : This allows employers to log in if they have an existing account.

- **Request body (JSON):**

  ```json
  {
    "email": "employer@example.com",
    "password": "employerPassword"
  }
- **Response if the email and password are correct.** 
  ```json
    {
    "success": true,
    "user": {
        "id": 4,
        "name": "employername",
        "email": "employer@example.com",
        "password": "$2b$10$LsiDcq5NK/f1sIvSr5FFSO67Jko8K6FXqyWcAp9FyXVjO6jxzpKrS"
    }
**Please note that the password is encrypted, ensuring secure authentication.**


- **Response if the email and password are not correct**
  ```json
   {
    "success": false,
    "error": "Wrong in username or password"
   }
## Login as Seeker

*To log in as a seeker, you need to send a POST request to the following URL:*

- **URL:** `POST` http://localhost:8081/seeker/login

- **Description:** : This allows seekers to log in if they have an existing account.

- **Request body (JSON):**

  ```json
  {
    "email": "seeker@example.com",
    "password": "seekerPassword"
  }
- **Response if the email and password are correct.** 
  ```json
    {
    "success": true,
    "user": {
        "id": 4,
        "name": "seekername",
        "email": "seeker@example.com",
        "password": "$2b$10$LsiDcq5NK/f1sIvSr5FFSO67Jko8K6FXqyWcAp9FyXVjO6jxzpKrS"
    }
**Please note that the password is encrypted, ensuring secure authentication.**


- **Response if the email and password are not correct**
  ```json
   {
    "success": false,
    "error": "Wrong in username or password"
   }




##

>Please note that you need to have the server running at http://localhost:8081 to be able to send requests to it.
>>if you running the server in deferent port make sure to replace the port in url to your port and replace it in the code in `test.js` file :

```js
app.listen(8081, () =>
  console.log("🚀 Server ready at: http://localhost:8081")
);
```
