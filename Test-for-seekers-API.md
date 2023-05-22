## GET all Seekers

To retrieve the list of all employers, send a GET request to the following URL:

- **URL:** `GET` http://localhost:8081/seekers 

- **Description:** : This will return a list of all seekers registered in the system.

Example response:
```json
{
    "success": true,
    "seekers": [
        {
            "id": 1,
            "name": "seeker1",
            "email": "seeker1@yahoo.com",
            "password": "$2b$10$5DJNybjBrwx2PQrefS1xBc0/oX5P9ykcCwVKQRX676lXdxW"
        },
        {
            "id": 2,
            "name": "seeker2",
            "email": "seeker2@yahoo.com",
            "password": "$2b$10$5DJNybjBrwx2PQrefS1xBc0/oX5P9ykcCwVKQRX676lXdxW"
        },
        {
            "id": 3,
            "name": "seeker3",
            "email": "seeker3@gmail.com",
            "password": "$2b$10$278eeNT7ivRoTb243SKT2eVMhWMpNTWZMlc5.TO51VNDewMmXMBxq"
        }
    ]
}
```


## POST / **Create Seekers**
- **URL:** `POST` http://localhost:8081/seekers
- **Request body (JSON):**

  ```json
  {
    "name": "seeker Name",
    "email": "seeker@example.com",
    "password": "seekerPassword"
  } 

- **Description:** This will create an seeker with the provided name, email and password.

## Delete seeker by ID

- **URL:** `DELETE` http://localhost:8081/seekers/{{seekerid}}

- **Replace:**  `{{seekerid}}` with the ID of the seeker you want to delete.

- **Description:** This will delete the seeker with the specified ID.

## Update seeker by ID

- **URL:** `PUT` http://localhost:8081/seekers/{{seekerid}}

- **Replace:** `{{seekerid}}` with the ID of the employer you want to update.

**Request body (JSON):**
  ```json
  {
    "name": "Updated Employer Name",
    "email": "updated-email@example.com"
  } 
```
- **Description:** : This will update the seeker with the specified ID with the provided details.

## seeker change password 

- **URL** : `PUT` http://localhost:8081/seekers/changepassword/{{seekerid}}

- **Replace:** `{{seekerid}}` with the ID of the seeker you want to update his password.

- **Description:** : This will update the seeker with the specified ID with the provided details.

**Request body (JSON):**
  ```json
  {
    "password": "1234"
  }
```

##

>Please note that you need to have the server running at http://localhost:8081 to be able to send requests to it.
>>if you running the server in deferent port make sure to replace the port in url to your port and replace it in the code in `test.js` file :

```js
app.listen(8081, () =>
  console.log("🚀 Server ready at: http://localhost:8081")
);
```


