**Url for request:**
‘https://us-central1-shelterzoom.cloudfunctions.net/api’

**Authorization:** 
`Bearer authorization via header with special token (see "Getting API Key section": "a10dd8d6-5cfd-47fa-83fd-00b1d2a34123")`

**Content-Type:**
`application/x-www-form-urlencoded or application/json`

**Endpoint:**
‘property’

# Create property

**Request type:**
`POST`

**Body:**

{<br />
**SourceSystemID :** ‘Source system ID, required’,<br />
**PropertyUniversalID :** ‘Global property id, required’,<br />
**UnparsedAddress :** ‘Property unparsed address, required’,<br />
**InternetAddressDisplayYN :** ‘Boolean flag’<br />
**Country :** ‘Country name’,<br />
**City :** ‘City name’,<br />
**PostalCode :** ‘Property postal code’,<br />
**StateOrProvince :** ‘Postal abbreviation for the state or province’,<br />
**StreetName :** ‘Street name’,<br />
**StreetNumber  :** ‘Street number (string)’,<br />
**StreetNumberNumeric :** ‘Street number (numeric)’,<br />
**StreetSuffix  :** ‘Street suffix’,<br />
**StreetSuffixModifier :** ‘Unique street suffix’,<br />
**StreetDirPrefix :** ‘The direction indicator’,<br />
**StreetDirSuffix :** ‘The direction indicator’,<br />
**StreetAdditionalInfo :** ‘’,<br />
**PropertyPhoto :** ‘Link to property photo’,<br />
**ListAgentKey :** ‘Listing agent unique key’,<br />
**ListAgentFullName :** ‘The full name of the listing agent’,<br />
**ListAgentMobilePhone :** ‘North American 10 digit phone numbers should be in the format of ###-###-#### (separated by hyphens). Other conventions should use the common local standard. International numbers should be preceded by a plus symbol.’,<br />
**ListAgentEmail :** ‘Listing agent email’,<br />
**CoListAgentKey :** ‘Co-listing agent unique key’,<br />
**CoListAgentFullName :** ‘The full name of the co-listing agent’,<br />
**CoListAgentMobilePhone :** ‘North American 10 digit phone numbers should be in the format of ###-###-#### (separated by hyphens). Other conventions should use the common local standard. International numbers should be preceded by a plus symbol.’,<br />
**CoListAgentEmail :** ‘Co-listing agent email’,<br />
**ListAgentMlsId :** ‘The local, well-known identifier for the member. This value may not be unique, specifically in the case of aggregation systems, this value should be the identifier from the original system.’,<br />
**ListOfficeKey :** ‘Listing office unique key’,<br />
**ListOfficeAOR :** ‘The Office's Board or Association of REALTORS’,<br />
**ListOfficeAORkey :** ‘A system unique identifier. Specifically, in aggregation systems, the OfficeAORkey is the system unique identifier from the system that the record was retrieved. This may be identical to the related xxxId. This is a foreign key relating to the AOR's member management system in which the record was originated”,<br />
**ListOfficeName :** ‘The name of the listing office’,<br />
**ListOfficeMlsId :** ‘The local, well-known identifier. This value may not be unique, specifically in the case of aggregation systems, this value should be the identifier from the original system.’,<br />
**ListOfficePhone :** ‘North American 10 digit phone numbers should be in the format of ###-###-#### (separated by hyphens). Other conventions should use the common local standard. International numbers should be preceded by a plus symbol.’,<br />
**ListOfficeEmail :** ‘The email address of the Listing Office’,<br />
**ListOfficeCity :** ‘The city of the listing office’,<br />
**ListOfficePostalCode :** ‘The postal code of the office’,<br />
**ListOfficeStateOrProvince :** ‘The state or province in which the office is located’,<br />
**ListOfficeAddress1 :** ‘The street number, direction, name and suffix of the listing office’,<br />
**ListOfficeAddress2 :** ‘The unit/suite number of the office’,<br />
**ListOfficeBrokerKey :** ‘The MemberKey of the responsible/owning broker. This is a foreign key relating to the Member resource's MemberKey.’,<br />
**ListBrokerFullName :** ‘The full name of the listing broker’,<br />
**ListBrokerMobilePhone :** ‘North American 10 digit phone numbers should be in the format of ###-###-#### (separated by hyphens). Other conventions should use the common local standard. International numbers should be preceded by a plus symbol.’,<br />
**ListBrokerEmail :** ‘Listing broker email’,<br />
**OwnerName :** ‘Name of the owner of the property being sold.’,<br />
**OwnerAddress :** ‘Address of the owner of the property being sold.’,<br />
**OwnerPhone :** ‘Mobile phone of the owner of the property being sold.’,<br />
**OwnerEmail :** ‘Email of the owner of the property being sold.’,<br />
**BuyerOfficeKey :** ‘A system unique identifier. Specifically, in aggregation systems, the Key is the system unique identifier from the system that the record was just retrieved. This may be identical to the related xxxId identifier, but the key is guaranteed unique for this record set.  This is a foreign key relating to the Office resource's OfficeKey.’,<br />
**BuyerOfficeAOR :** ‘The Buyer's Office's Board or Association of REALTORS.’,<br />
**BuyerOfficeAORkey :** ‘A system unique identifier. Specifically, in aggregation systems, the OfficeAORkey is the system unique identifier from the system that the record was retrieved. This may be identical to the related xxxId.  This is a foreign key relating to the AOR's member management system in which the record was originated.’,<br />
**BuyerOfficeName :** ‘The legal name of the brokerage representing the buyer.’,<br />
**BuyerOfficeMlsId :** ‘The local, well-known identifier. This value may not be unique, specifically in the case of aggregation systems, this value should be the identifier from the original system.’,<br />
**BuyerOfficePhone :** ‘North American 10 digit phone numbers should be in the format of ###-###-#### (separated by hyphens).  Other conventions should use the common local standard.  International numbers should be preceded by a plus symbol.’,<br />
**BuyerOfficeEmail :** ‘The email address of the Buyer's Office.’,<br />
**BuyerOfficeCity :** ‘The city of the office.’,<br />
**BuyerOfficePostalCode :** ‘The postal code of the office.’,<br />
**BuyerOfficeStateOrProvince :** ‘The state or province in which the office is located.’,<br />
**BuyerOfficeAddress1 :** ‘The street number, direction, name and suffix of the office.’,<br />
**BuyerOfficeAddress2 :** ‘The unit/suite number of the office.’,<br />
**BuyerAgentKey :** ‘Listing agent unique key’,<br />
**BuyerAgentFullName :** ‘The full name of the buyer's agent. (First Middle Last)’,<br />
**BuyerAgentMlsId :** ‘The local, well-known identifier. This value may not be unique, specifically in the case of aggregation systems, this value should be the identifier from the original system.’,<br />
**BuyerAgentMobilePhone :** ‘North American 10 digit phone numbers should be in the format of ###-###-#### (separated by hyphens). Other conventions should use the common local standard. International numbers should be preceded by a plus symbol.’,<br />
**BuyerAgentEmail :** ‘The email address of the Buyer's Agent.’,<br />
**ListingId :** ‘MLS Number, Listing Number’<br />
}

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{status : "Property successfully added"}`
 
* **Error Response:**

  * **Code:** 500 <br />
    **Content:** `{ error : "description" }`


# Update property

**Request type:**
`PUT`

**Body:** 
`Same as when creating property`

**Response:**

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{status : "Property successfully updated"}`
 
* **Error Response:**

  * **Code:** 500 <br />
    **Content:** `{ error : "description" }`

# Create or update properties

**Endpoint:** 
‘properties’

**Request type:** 
`POST`

**Body:**

{<br />
 **SourceSystemID :** ‘Source system ID’, required,<br />
 **properties :** ‘Non empty array, which contains **property**’, required,<br />
}

**Property :** 

{<br />
 **PropertyUniversalID :** ‘Global property id’, required,<br />
 **UnparsedAddress :** ‘Property unparsed address’, required,<br />
 …<br />
 //Other fields are optional. Full list of supported fields defined at Create property section<br />
}

**Response : **

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{created: [‘id1’, ‘id2’, ...], updated : [‘id3’, ‘id4’, ...], errors : [{PropertyUniversalID : ‘id5, error : ‘Error description’’}, ...]}`
 
* **Error Response:**

  * **Code:** 500 <br />
    **Content:** `{ error : "description" }`

# Get property

**Request type:**
`GET`

**Body:**

{<br />
	SourceSystemID : ‘Source system ID, required’,<br />
	PropertyUniversalID : ‘Global property id, required’,<br />
}<br />

**Response:**
  * **Code:** 200 <br />
    **Content:** `{status : "Property object"}`
 
* **Error Response:**

  * **Code:** 500 <br />
    **Content:** `{ error : "description" }`

# Delete property

**Request type:**
`DELETE`

**Body:**
 
{<br />
	SourceSystemID : ‘Source system ID, required’,<br />
	PropertyUniversalID : ‘Global property id, required’,<br />
}<br />

**Response:**
  * **Code:** 200 <br />
    **Content:** `{status : "Property successfully removed"}`
 
* **Error Response:**

  * **Code:** 500 <br />
    **Content:** `{ error : "description" }`
