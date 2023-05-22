# Job Listing API Testing



## Get all job listings

- **URL**: `GET` http://localhost:8081/joblistings
- **Request**: No request body or parameters required.
- **Description**: This will retrieve all job listings.


Example response:
```json
{
  "success": true,
  "jobListings": [
    {
      "id": 1,
      "title": "Software Engineer",
      "description": "We are seeking a skilled Software Engineer...",
      "requirements": "Bachelor's degree in Computer Science...",
      "salary": "100,000",
      "location": "New York"
    },
    {
      "id": 2,
      "title": "Data Analyst",
      "description": "We are looking for a Data Analyst to join our team...",
      "requirements": "Bachelor's degree in Statistics or related field...",
      "salary": "70,000",
      "location": "San Francisco"
    },
   
  ]
}
```

## Get job listings by title or location

- **URL**: `GET` http://localhost:8081/joblistings/search
- **Add request to body** , make sure to add an existing title or location or salary.

-**Request body (JSON)**
```json
{
    "title": "Data Analyst",
    "salary": "60000",
    "location": "New York"
}
```

- **Description**: This will retrieve job listings that contain the specified title or location.

## Create job listings

- **URL**: `POST` http://localhost:8081/joblistings
- **Request body (JSON)**:
  ```json
  [
    {
      "title": "Job Title 1",
      "description": "Job description 1",
      "requirements": "Job requirements 1",
      "salary": "Salary 1",
      "location": "Location 1"
    },
    {
      "title": "Job Title 2",
      "description": "Job description 2",
      "requirements": "Job requirements 2",
      "salary": "Salary 2",
      "location": "Location 2"
    }
  ]

- **Description**: This will create multiple job listings with the provided details.

## Delete job listing by ID

- **URL**: `DELETE` http://localhost:8081/joblistings/{{joblistingID}}
- **Replace `{{joblistingID}}`** with the ID of the job listing you want to delete.

- **Description**: This will delete the job listing with the specified ID.

## Update job listing by ID

- **URL**: `PUT` http://localhost:8081/joblistings/{{joblistingID}}
- **Replace `{{joblistingID}}`** with the ID of the job listing you want to update.
- **Request body (JSON)** :

```json
{
  "title": "Updated Job Title",
  "description": "Updated Job description",
  "requirements": "Updated Job requirements",
  "salary": "Updated Salary",
  "location": "Updated Location"
}
```

- **Description**: This will update the job listing with the specified ID with the provided details.

##

>Please note that you need to have the server running at http://localhost:8081 to be able to send requests to it.
>>if you running the server in deferent port make sure to replace the port in url to your port and replace it in the code in `test.js` file :

```js
app.listen(8081, () =>
  console.log("🚀 Server ready at: http://localhost:8081")
);
```
