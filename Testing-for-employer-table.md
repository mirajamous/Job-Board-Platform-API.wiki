**Create Employer**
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