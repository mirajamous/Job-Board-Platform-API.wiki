## GET Employers

To retrieve the list of all employers, send a GET request to the following URL:

- **URL:** `GET` http://localhost:8081/employer

- **Description:** : This will return a list of all employers registered in the system.

Example response:
```json
{
    "success": true,
    "employers": [
        {
            "id": 1,
            "name": "employer1",
            "email": "employer1@yahoo.com",
            "password": "$2b$10$5DJNybjBrwx2PQrefS1xBc0/oX5P9ykcCwVKQRX676lXdxW"
        },
        {
            "id": 2,
            "name": "employer2",
            "email": "employer2@yahoo.com",
            "password": "$2b$10$5DJNybjBrwx2PQrefS1xBc0/oX5P9ykcCwVKQRX676lXdxW"
        },
        {
            "id": 3,
            "name": "employer3",
            "email": "employer3@gmail.com",
            "password": "$2b$10$278eeNT7ivRoTb243SKT2eVMhWMpNTWZMlc5.TO51VNDewMmXMBxq"
        }
    ]
}
```


## POST / **Create Employer**
- **URL:** `POST` http://localhost:8081/employer
- **Request body (JSON):**

  ```json
  {
    "name": "Employer Name",
    "email": "employer@example.com",
    "password": "employerPassword"
  } 

- **Description:** This will create an employer with the provided name, email and password.

## Delete Employer by ID

- **URL:** `DELETE` http://localhost:8081/employer/{{employerid}}

- **Replace:**  `{{employerid}}` with the ID of the employer you want to delete.

- **Description:** This will delete the employer with the specified ID.

## Update Employer by ID

- **URL:** `PUT` http://localhost:8081/employer/{{employerid}}

- **Replace:** `{{employerid}}` with the ID of the employer you want to update.

**Request body (JSON):**
  ```json
  {
    "name": "Updated Employer Name",
    "email": "updated-email@example.com"
  } 
```
- **Description:** : This will update the employer with the specified ID with the provided details.

## Employer change password 

- **URL** : `PUT` http://localhost:8081/employer/changepassword/{{employerid}}

- **Replace:** `{{employerid}}` with the ID of the employer you want to update his password.

- **Description:** : This will update the employer with the specified ID with the provided details.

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
