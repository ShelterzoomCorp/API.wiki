* **URL**
https://us-central1-shelterzoom.cloudfunctions.net/api/request

* **Method:**
POST

*  **Authentication**
none

*  **Body**

      `  {`
        `"companyName" : "Test company", 
// Name of company. **Required**`
	`"companyWebsite" : "test.com", 
// Company website. **Required**`
	`"contactPhone": 123456789, 
// User phone`
	`"contactPerson": "Pavel", 
// User name`
	`"contactEmail": "email@mail.com", 
// User email. **Required **`
	`"supportRequired" : Possible values “yes”, “no”, “not sure”`
	`“sourceSystemId” : ‘test123’, 
// SourceSystemId is your Unique Identifier -- RESO OUID which is OrganizationUniqueId of the Source record provider. **Required** `
	`"noSourceSystemId" : true 
// If company doesn't have sourceSystemId this field is required`
        `}`

* **Success Response:**
 * **Code:** 200 <br />
    **Content:** `{status: 'Request successfully created'}`

* **Error Response:**
* **Code:** 500 <br />
    **Content:** `{ error : "description" }`
