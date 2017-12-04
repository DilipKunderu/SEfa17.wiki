## Back end API Description

## Table of Contents
1. [Lease POST API](#sublease-add-api)
1. [Sublease GET ALL API](#sublease-get-all-api)
1. [Sublease DELETE ALL API](#sublease-delete-all-api)
1. [Sublease GET API with id](#sublease-get-api-with-id)
1. [Sublease DELETE API with id](#sublease-delete-api-with-id)
1. [Sublease GET GEOSEARCH API](#sublease-get-geosearch-api)
1. [Sublease POST lease information](#sublease-post-lease-information)
1. [Sublease POST leasemetadata information](#sublease-post-leasemetadata-information)
1. [Sublease GET leasemetadata](#sublease-get-leasemetadata)
1. [Sublease GET multiple filters](#sublease-get-multiple-filters)
1. [Sublease GET lease data posted between dates](#sublease-get-lease-data-posted-between-dates)
1. [Sublease GET lease data posted with rents in the given range](#sublease-get-lease-data-posted-with-rents-in-the-given-range)
1. [Send email API](#send-email-api)

## Lease POST API

  This API is used to post about a new apartment.

* **URL**

  `http:// IP Address:3000/lease`

* **Method:**
  
     `POST`
  
* **Data Params**

    `{
	"title": "sample apartment",
	"owner": "saptarshi",
        "email": "ssaptarshii@ufl.edu",
	"location": "gainesville, Florida, USA",
	"zipcode": 32608,
	"description": "brief description about the apartment",
        "rent" : 500,
	"geolocation" : {
            "lat" : 40.12,
            "lon" : -71.34
         },
         "startdate":"2017-11",
         "enddate" : "2018-05",
         "images" : [array of images],
         "bathrooms": 1,
	 "bedrooms": 2,
	 "roomtype": "private room"
	 "internet": false,
	 "airconditioning": true,
	 "washer_dryer": true,
	 "free_parking_on_premises": true,
         "wheelchair_accessible": true,
	 "pool": true,
	 "gym": true,		
	}
}`

* **Response Codes**

  * **Success Code:** 200 <br />
  * **Error Codes:** 401 UNAUTHORIZED, 400 BAD REQUEST 
   
* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/lease`

## Sublease GET ALL API

  This API is used to get all the listings information present in the DB.

* **URL**

  `http:// IP Address:3000/lease`

* **Method:**
  
     `GET`
 
* **Success Response:** 200
 
* **Error Response:** 401 UNAUTHORIZED, 404 NOT FOUND

* **Sample Call:**

    `curl http://127.0.0.1:3000/lease`


## Sublease GET API with id

  This API is used to get a specific listing information, if it is present in the DB corresponding to a particular id.

* **URL**

  `http:// IP Address:3000/get_id?id=some id`

   **Sample URL**: `http://localhost:3000/get_id?id=5a1f83f70a5f41aec23cd831000003`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `id`

* **Response Codes:**

  * **Success Code:** 200 <br />
   
  * **Error Code:** 404 NOT FOUND

* **Sample Call:**

    `curl http://127.0.0.1:3000/get_id?id=12345cf234`


## Sublease DELETE API with id

  This API is used to delete the listing present in the DB corresponding to a particular id.

* **URL**

  `http:// IP Address:3000/delete_id?id=someid"`

* **Method:**
  
     `DELETE`
  
*  **URL Params**

   `id`

* **Response Codes:**

  * **Success Code:** 200 <br />
   
  * **Error Code:** 404 NOT FOUND

* **Sample Call:**

    `curl -X "DELETE" http://127.0.0.1:3000/delete_id?id=12334cf2`

	
## Sublease GET lease data posted between dates

  This API is used to get lease data posted between two dates.

* **URL**

  `http:// IP Address:3000/date`

  **Sample URL**:`http://localhost:3000/date?min=2017-10&max=2018-05`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `min date, max date`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Lease data obtained between min date and max date. `
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Not found" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/date?min=2017-10&max=2018-05`

## Sublease GET lease data posted with rents in the given range

  This API is used to get lease data with rent ranging between minimum and the maximum price value given.

* **URL**

  `http:// IP Address:3000/price`

   **Sample URL**:`http://localhost:3000/price?min=500&max=600`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `min price, max price`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Lease data obtained ranging between minimum rent and maximum rent provided. `
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Not found" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/price?min=400&max=1000`

## Send email API

  This API is used to send email to the owner.

* **URL**

  `http:// IP Address:3000/sendemail`

* **Method:**
  
     `POST`
  
* **Data Params**

    `{
	"to": "receipient_emailidsample_username",
	"subject": "email_subject",
	"text": "email_content"
	}`

* **Response Code:**

  * **Success Code:** 200 
 
  * **Error Codes:** 401 UNAUTHORIZED, 400 BAD REQUEST, 404 NOT FOUND

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data> http://127.0.0.1:3000/sendemail`

## Signup API

  This API is used to sign up a new user.

* **URL**

  `http:// IP Address:3000/signup`

* **Method:**
  
     `POST`
  
* **Data Params**

    `{
	"username": "sample_username",
	"email": "sample_email",
	"password": "sample_password"
	}`

* **Response Codes:**

  * **Success Code:** 200 <br />
    
  * **Error Codes:** 401 UNAUTHORIZED, 400 BAD REQUEST , 404 NOT FOUND  <br />
  
* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/signup`

## Login API

  This API is used for logging in an existing user.

* **URL**

  `http:// IP Address:3000/login`

* **Method:**
  
     `POST`
  
* **Data Params**

    `{
                "username" : "sample_username",
		"password" : "sample_password"
     }`

* **Response Codes:**

  * **Success Code:** 200 <br />

  * **Error Codes:** 401 UNAUTHORIZED,  400 BAD REQUEST, 404 NOT FOUND <br />
  
* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/login`
