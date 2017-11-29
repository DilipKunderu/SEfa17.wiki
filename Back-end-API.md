## Backend API Description

# Table of Contents
1. [Apartment/House sublease ADD API](#add)
1. [Apartment/House sublease GET ALL API](#get-all)
1. [Apartment/House sublease DELETE ALL API](#delete-all)
1. [Apartment/House sublease GET API with id](#get-id)
1. [Apartment/House sublease DELETE API with id](#delete-id)
1. [Apartment/House sublease GET GEOSEARCH API](#geosearch)
1. [User Sign-up API](#sign-up)
1. [User Login API](#login)
1. [Apartment/House sublease POST lease information](#lease-info)
1. [Apartment/House sublease POST leasemetadata information](#leasemetadata)
1. [Apartment/House sublease GET leasemetadata](#get-leasemetadata)
1. [Apartment/House sublease GET multiple filters](#get-multiple-filters)
1. [Apartment/House sublease GET lease data posted between dates](#lease-between-dates)
1. [Apartment/House sublease GET lease data posted with rents in the given range](#lease-rent-range)
1. [Apartment/House sublease send email API](#send-email)

**1) Apartment/House sublease ADD API**
----
  This API is used to add or post new sublease apartments.

* **URL**

  `http:// IP Address:3000/add`

* **Method:**
  
     `POST`
  
*  **URL Params**

   `None`

* **Data Params**

    `{
	"title": "some title",
	"owner": "saptarshi",
	"location": "gainesville, Florida, USA",
	"zipcode": 32608,
	"description": "brief description about the apartment",
	"geolocation" : {
            "lat" : 40.12,
            "lon" : -71.34
    },
	"details": {
		"accomodates": 1,
		"bathrooms": 1,
		"bathroomtype": "private",
		"bedrooms": 2,
		"studio": false,
		"beds": 2,
		"petfriendly": true,
		"propertytype": "private",
		"roomtype": "private room"
	},
	"amenities": {
		"kitchen": true,
		"internet": false,
		"tv": true,
		"essentials": false,
		"shampoo": true,
		"heating": false,
		"airconditioning": true,
		"washer": true,
		"dryer": true,
		"free_parking_on_premises": true,
		"free_parking_on_street": false,
		"paid_parking_off_premises": false,
		"wireless_internet": true,
		"cable_tv": true,
		"family_or_kid_friendly": true,
		"suitable_for_events": false,
		"smoking_allowed": false,
		"wheelchair_accessible": true,
		"elevator": true,
		"indoor_fireplace": false,
		"buzzer_or_wireless_intercom": false,
		"doorman": false,
		"pool": true,
		"hottub": true,
		"gym": true,
		"hangers": true,
		"laptop_friendly_workspace": true,
		"private_entrance": false,
		"window_guards": false,
		"bathtub": true
	},
	"house_roles": ["No smoking",
		"No parties or events",
		"Check in time is 12PM (noon) - 5PM"
	]
}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : the identifier of the newly listed apartment }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "JSON Invalid" }`

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/add`


**2) Apartment/House sublease GET ALL API**
----
  This API is used to get all the apartments present in the DB.

* **URL**

  `http:// IP Address:3000/get`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `None`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ id : the identifier of the newly listed apartment }] -> [id1, id2, id3]`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Invalid Request" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/get`



**3) Apartment/House sublease DELETE ALL API**
----
  This API is used to delete all the apartments present in the DB.

* **URL**

  `http:// IP Address:3000/delete`

* **Method:**
  
     `DELETE`
  
*  **URL Params**

   `None`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ true }]`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Invalid Request" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl -X "DELETE" http://127.0.0.1:3000/delete`


**4) Apartment/House sublease GET API with id**
----
  This API is used to get a specific apartment, if it is present in the DB corresponding to a particular id.

* **URL**

  `http:// IP Address:3000/get_id?id=some id`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `id`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ information about the element with specific id }] `
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Invalid Request with non-existing id" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/get_id?id=12345cf234`


**5) Apartment/House sublease DELETE API with id**
----
  This API is used to delete the apartments present in the DB corresponding to a particular id.

* **URL**

  `http:// IP Address:3000/delete_id?id=someid"`

* **Method:**
  
     `DELETE`
  
*  **URL Params**

   `id`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ id : the identifier of the newly listed apartment }] -> [id1, id2, id3]`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Invalid Request" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl -X "DELETE" http://127.0.0.1:3000/delete_id?id=12334cf2`


**6) Apartment/House sublease GET GEOSEARCH API**
----
  This API is used to get all the apartments present in the DB within the radius of the lat and lon search points.

* **URL**

  `http:// IP Address:3000/geosearch?lat=some latitude&lon=some longitude`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `latitude and longitude``

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ Array of search results }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Invalid Request" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/geosearch?lat=40.12&lon=-12.30`

**7) User Sign-up API**
----
  This API is used to sign up a new user.

* **URL**

  `http:// IP Address:3000/signup`

* **Method:**
  
     `POST`
  
*  **URL Params**

   `None`

* **Data Params**

    `{
	"username": "sample_username",
	"email": "sample_email",
	"password": "sample_password"
	}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Signed up`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Not Signed up" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "NOT FOUND" }`

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/signup`

**8) User Login API**
----
  This API is used for logging in an existing user.

* **URL**

  `http:// IP Address:3000/login?username=sapt`

* **Method:**
  
     `POST`
  
*  **URL Params**

   `username`

* **Data Params**

    `{
		"password" : "sample_password"
    }`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Success`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Failure" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "NOT FOUND" }`

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/login?username=sapt`

**9) Apartment/House sublease POST lease information**
----
  This API is used for inserting lease information in the database.

* **URL**

  `http:// IP Address:3000/lease`

* **Method:**
  
     `POST`
  
*  **URL Params**

   `NONE`

* **Data Params**

    `{
	"owner": "saptarshi",
	"email": "some email",
	"title": "some title",
	"zipcode": 32608,
	"description": "brief description about the apartment",
	"rent": 500,
	"geolocation" : {
            "lat" : 40.12,
            "lon" : -71.34
    },
	"startdate": 12/3/2017,
	"enddate": 12/3/2018,
	"images": "a.jpeg",
	"roomtype": "private room",
	"bathrooms": 1,
	"bedrooms": 2,
	"internet": false,
	"airconditioning": true,
	"washer_dryer": true,
	"free_parking_on_premises": true,
	"private_bathroom": false,
	"wheelchair_accessible": true,
	"pool": true,
	"gym": true
}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Added and the entire content as result`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Not added" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "NOT FOUND" }`

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/lease`

**10) Apartment/House sublease POST leasemetadata information**
----
  This API is used for inserting leasemetadata information such as image files , rent, location etc. in the database.

* **URL**

  `http:// IP Address:3000/leasemetadata`

* **Method:**
  
     `POST`
  
*  **URL Params**

   `NONE`

* **Data Params**

    `{
	"searchid" : xyz,
	"title": "some title",
	"rent": 500,
	"geolocation" : {
            "lat" : 40.12,
            "lon" : -71.34
    },
	"startdate": 12/3/2017,
	"enddate": 12/3/2018,
	"images": "a.jpeg"
}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Added and the entire content as result`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Not added" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "NOT FOUND" }`

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/leasemetadata`

	
**11) Apartment/House sublease GET leasemetadata**
----
  This API is used to get content of type leasemetadata.

* **URL**

  `http:// IP Address:3000/leasemetadata`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `NONE`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ Meta data of all the leases present in the database}] `
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Cannot obtain data" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No entry found in DB" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/leasemetadata`



**12) Apartment/House sublease GET multiple filters**
----
  This API is used to get lease data after applying multiple filters.

* **URL**

  `http:// IP Address:3000/mulfilters`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `NONE`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Lease data obtained after applying multiple filters. `
 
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

    `curl http://127.0.0.1:3000/mulfilters`

	
**13) Apartment/House sublease GET lease data posted between dates**
----
  This API is used to get lease data posted between two dates.

* **URL**

  `http:// IP Address:3000/date`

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

**14) Apartment/House sublease GET lease data posted with rents in the given range**
----
  This API is used to get lease data with rent ranging between minimum and the maximum price value given.

* **URL**

  `http:// IP Address:3000/price`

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

**15) Apartment/House sublease send email API**
----
  This API is used to send email to the owner.

* **URL**

  `http:// IP Address:3000/sendemail`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `sender email id, subject, email body`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `message sent`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Message not sent" }`


  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "error" }`

* **Sample Call:**

    `curl http://127.0.0.1:3000/sendemail?to=sampleuser@gmail.com&subject=samplesubject&text=samplebody`

