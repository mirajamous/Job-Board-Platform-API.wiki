## GET All applications

To retrieve the list of all Applications, send a GET request to the following URL:

- **URL:** `GET` http://localhost:8081/Application

- **Description:** : This will return a list of all Application registered in the system.

- Example of response :
```json
[
    {
        "id": 1 ,
        "seekerId": 2,
        "jobListingId": 2 ,
        "resume": "cv file ",
        "coverLetter": "cover letter file",
        "submittedAt": "2023-05-22T22:45:46.830Z"
    }
]
```


## POST / **Create Application**
- **URL:** `POST` http://localhost:8081/seeker/Application/{{seekerId}}/{{joblistingId}}

- **Replace:**  `{{seekerId}}` with the ID of the seeker that apply to application ,and **Replace:**  `{{joblistingId}}` with the job id you want to apply on it.

- **Request body (data-format):** select data-format to send CV and Coverletter

|key         |    value          |
|------------|-------------------|
|resume      |  CV.pbf           |
|CoverLetter | CoverLetter.pdf   |
 

- **Description:** This will create an Application with the provided information.

## Delete Application by ID

- **URL:** `DELETE` http://localhost:8081/seeker/Application/{{applicationid}}

- **Replace:**  `{{applicationid}}` with the ID of the Application you want to delete.

- **Description:** This will delete the Application with the specified ID.



## Edit Application by ID

- **URL:** `PUT` http://localhost:8081/seeker/Application/{{applicationid}}

- **Replace:** `{{applicationid}}` with the ID of the application you want to update.

**Request body(data-format):** select data-format to send CV and Coverletter you want to update : 

|key         |    value                |
|------------|-------------------------|
|resume      |  updateCV.pbf           |
|CoverLetter | updateCoverLetter.pdf   |


- **Description:** : This will update the application with the provided information.


##

>Please note that you need to have the server running at http://localhost:8081 to be able to send requests to it.
>>if you running the server in deferent port make sure to replace the port in url to your port and replace it in the code in `test.js` file :

```js
app.listen(8081, () =>
  console.log("🚀 Server ready at: http://localhost:8081")
);
```




