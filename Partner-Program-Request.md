_This is an alternative process to the regular submission using ShelterZoom website._

* **URL**
https://us-central1-shelterzoom.cloudfunctions.net/api/request

* **Method:**
POST

*  **Authentication**
none

*  **Body**

      `  {` <br />
        `"companyName" : "Test company",` <br />
// Name of company. **Required**<br />
	`"companyWebsite" : "test.com",` <br />
// Company website. **Required**<br />
	`"contactPhone": 123456789,` <br />
// User phone<br />
	`"contactPerson": "Pavel",` <br />
// User name<br />
	`"contactEmail": "email@mail.com",` <br /> 
// User email. **Required** <br />
	`"supportRequired" : Possible values “yes”, “no”, “not sure”` <br />
	`“sourceSystemId” : ‘test123’,` <br />
// SourceSystemId is your Unique Identifier - RESO OUID which is OrganizationUniqueId of the Source record provider.  **Required** <br />
	`"noSourceSystemId" : true`<br /> 
// If company doesn't have sourceSystemId this field is required <br />
        `}`<br />

* **Success Response:**
 * **Code:** 200 <br />
    **Content:** `{status: 'Request successfully created'}`

* **Error Response:**
* **Code:** 500 <br />
    **Content:** `{ error : "description" }`
