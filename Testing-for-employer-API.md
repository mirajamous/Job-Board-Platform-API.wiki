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
      "name": "Employer 1",
      "email": "employer1@example.com"
    },
    {
      "id": 2,
      "name": "Employer 2",
      "email": "employer2@example.com"
    },
    
  ]
}
```


## POST / **Create Employer**
- **URL:** `POST` http://localhost:8081/employer
- **Request body (JSON):**

  ```json
  {
    "name": "Employer Name",
    "email": "employer@example.com"
  } 

- **Description:** This will create an employer with the provided name and email.

## Delete Employer by ID

**URL:** `DELETE` http://localhost:8081/employer/{id}

Replace `{id}` with the ID of the employer you want to delete.

**Description:** This will delete the employer with the specified ID.

## Update Employer by ID

- **URL:** `PUT` http://localhost:8081/employer/{id}

- Replace `{id}` with the ID of the employer you want to update.

**Request body (JSON):**
  ```json
  {
    "name": "Updated Employer Name",
    "email": "updated-email@example.com"
  } 
```
- **Description:** : This will update the employer with the specified ID with the provided details.

##

>Please note that you need to have the server running at http://localhost:8081 to be able to send requests to it.
>>if you running the server in deferent port make sure to replace the port in url to your port and replace it in the code in `test.js` file :

```js
app.listen(8081, () =>
  console.log("🚀 Server ready at: http://localhost:8081")
);
```
