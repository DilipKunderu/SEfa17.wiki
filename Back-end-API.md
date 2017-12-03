## Back end API Description

## Table of Contents
1. [Sublease ADD API](#sublease-add-api)
1. [Sublease GET ALL API](#sublease-get-all-api)
1. [Sublease DELETE ALL API](#sublease-delete-all-api)
1. [Sublease GET API with id](#sublease-get-api-with-id)
1. [Sublease DELETE API with id](#sublease-delete-api-with-id)
1. [Sublease GET GEOSEARCH API](#sublease-get-geosearch-api)
1. [User Sign up API](#user-sign-up-api)
1. [User Login API](#user-login-api)
1. [Sublease POST lease information](#sublease-post-lease-information)
1. [Sublease POST leasemetadata information](#sublease-post-leasemetadata-information)
1. [Sublease GET leasemetadata](#sublease-get-leasemetadata)
1. [Sublease GET multiple filters](#sublease-get-multiple-filters)
1. [Sublease GET lease data posted between dates](#sublease-get-lease-data-posted-between-dates)
1. [Sublease GET lease data posted with rents in the given range](#sublease-get-lease-data-posted-with-rents-in-the-given-range)
1. [Send email API](#send-email-api)

## Sublease ADD API

  This API is used to add or post new sublease information.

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
    **Content:** 
   `{ 
     "_index": "housing",
     "_type": "lease",
     "_id": "5a24298a0d50dcaec23c4c29000002",
     "_version": 1,
     "result": "created",
     "_shards": {
         "total": 2,
         "successful": 1,
         "failed": 0
    },
    "created": true
 }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "JSON Invalid" }`

* **Sample Call:**

    `curl -H "Content-Type: application/json" -X POST -d '<your json data>' http://127.0.0.1:3000/add`


## Sublease GET ALL API

  This API is used to get all the listings information present in the DB.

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
    **Content:** `{
    "took": 478,
    "timed_out": false,
    "_shards": {
        "total": 5,
        "successful": 5,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": 9,
        "max_score": 1,
        "hits": [
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a136ca404ef29aec23c101d000005",
                "_score": 1,
                "_source": {}
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a136943015683aec23c101d000002",
                "_score": 1,
                "_source": {
                    "owner": "",
                    "zipcode": "",
                    "description": "",
                    "roomtype": "",
                    "bathrooms": "",
                    "bedrooms": "",
                    "airconditioning": false,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a136c310c9f7faec23c101d000004",
                "_score": 1,
                "_source": {
                    "owner": "",
                    "zipcode": "",
                    "description": "",
                    "roomtype": "",
                    "bathrooms": "",
                    "bedrooms": "",
                    "airconditioning": false,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a21d4ac0c264daec23cc42c000002",
                "_score": 1,
                "_source": {
                    "owner": "abc",
                    "location": "fefefwef",
                    "zipcode": "342342354",
                    "description": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "roomtype": "edfsef",
                    "bathrooms": "fef,efwef",
                    "bedrooms": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "airconditioning": true,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a1f8412005925aec23cd831000004",
                "_score": 1,
                "_source": {
                    "owner": "abc",
                    "location": "fefefwef",
                    "zipcode": "342342354",
                    "description": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "roomtype": "edfsef",
                    "bathrooms": "fef,efwef",
                    "bedrooms": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "airconditioning": true,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a21b33d016250aec23c281d000003",
                "_score": 1,
                "_source": {
                    "owner": "abc",
                    "location": "fefefwef",
                    "zipcode": "342342354",
                    "description": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "roomtype": "edfsef",
                    "bathrooms": "fef,efwef",
                    "bedrooms": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "airconditioning": true,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a24298a0d50dcaec23c4c29000002",
                "_score": 1,
                "_source": {
                    "owner": "abc",
                    "location": "fefefwef",
                    "zipcode": "342342354",
                    "description": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "roomtype": "edfsef",
                    "bathrooms": "fef,efwef",
                    "bedrooms": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "airconditioning": true,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a1369bb090694aec23c101d000003",
                "_score": 1,
                "_source": {
                    "owner": "",
                    "zipcode": "",
                    "description": "",
                    "roomtype": "",
                    "bathrooms": "",
                    "bedrooms": "",
                    "airconditioning": false,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            },
            {
                "_index": "housing",
                "_type": "lease",
                "_id": "5a21b40c0df5eaaec23c9013000003",
                "_score": 1,
                "_source": {
                    "owner": "abc",
                    "location": "fefefwef",
                    "zipcode": "342342354",
                    "description": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "roomtype": "edfsef",
                    "bathrooms": "fef,efwef",
                    "bedrooms": "ikabefoiuiuhoawefd oihoef oihwdoa wsfdo i",
                    "airconditioning": true,
                    "washer_dryer": true,
                    "wheelchair_accessible": true,
                    "pool": true,
                    "gym": true
                }
            }
        ]
    }
}`
 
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



## Sublease DELETE ALL API

  This API is used to delete all the listings present in the DB.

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


## Sublease GET API with id

  This API is used to get a specific listing information, if it is present in the DB corresponding to a particular id.

* **URL**

  `http:// IP Address:3000/get_id?id=some id`

   **Sample URL**: `http://localhost:3000/get_id?id=5a1f83f70a5f41aec23cd831000003`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `id`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ information about the element with specific id }]`

    **Sample Response**:`{
       "_index": "housing",
       "_type": "leasemetadata",
       "_id": "5a1f83f70a5f41aec23cd831000003",
       "_version": 1,
       "found": true,
       "_source": {
          "searchid": "1239",
          "title": "first lease app",
          "rent": "502",
          "geolocation": {
              "lat": "40",
              "lon": "79"
          },
          "images": []
      }
}`
   
 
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


## Sublease DELETE API with id

  This API is used to delete the listing present in the DB corresponding to a particular id.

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
    **Content:** `[Deleted]`
 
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


## Sublease GET GEOSEARCH API

  This API is used to get all the listings present in the DB within the radius of the latitude and longitude search points.

* **URL**

  `http:// IP Address:3000/geosearch?lat=some latitude&lon=some longitude`
  
   **Sample URL**: `http://localhost:3000/geosearch?lat=40&lon=79`

* **Method:**
  
     `GET`
  
*  **URL Params**

   `latitude and longitude`

* **Data Params**

    `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ Array of search results }`
    
    **Sample Response** : `[
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f83f70a5f41aec23cd831000003",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b3360c372eaec23c281d000002",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b4120deadcaec23c9013000004",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f843d05ad3eaec23cd831000006",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b3ff01b571aec23c9013000002",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b33e018d5caec23c281d000004",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f842c0e0ce5aec23cd831000005",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    }
]`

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

## User Sign-up API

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

## User Login API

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

## Sublease POST lease information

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
    **Content:** `Added[object Object]`
 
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

## Sublease POST leasemetadata information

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

	
## Sublease GET leasemetadata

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

    **Sample Response**: `[
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f83f70a5f41aec23cd831000003",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a243110030bd8aec23c4c29000004",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f832704d0ffaec23cd831000002",
        "_score": 1,
        "_source": {
            "owner": "Saptarshi",
            "email": "saptarshi@email",
            "title": "Sd",
            "zipcode": "SX",
            "description": "SC",
            "rent": "34",
            "geolocation": {
                "lat": "51.39463590658568",
                "lon": "7.82249428331852"
            },
            "startdate": "2017-10",
            "enddate": "2017-10",
            "images": [],
            "roomtype": "Apartment",
            "bathrooms": "",
            "bedrooms": "",
            "internet": "1",
            "airconditioning": "0",
            "washer_dryer": "1",
            "private_bathroom": "0",
            "wheelchair_accessible": "0",
            "pool": "0",
            "gym": "0"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b3360c372eaec23c281d000002",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b4120deadcaec23c9013000004",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f843d05ad3eaec23cd831000006",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f7dd20ebe47aec23cc813000004",
        "_score": 1,
        "_source": {
            "owner": "Saptarshi",
            "email": "saptarshi@email",
            "title": "Meghana",
            "zipcode": "ma",
            "description": "dasd",
            "rent": "12",
            "geolocation": {
                "lat": "52.59859905534223",
                "lon": "11.382750570774078"
            },
            "startdate": "2017-10",
            "enddate": "2017-10",
            "images": [],
            "roomtype": "Apartment",
            "bathrooms": "",
            "bedrooms": "",
            "internet": "1",
            "airconditioning": "0",
            "washer_dryer": "1",
            "private_bathroom": "0",
            "wheelchair_accessible": "0",
            "pool": "0",
            "gym": "0"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b3ff01b571aec23c9013000002",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b33e018d5caec23c281d000004",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f842c0e0ce5aec23cd831000005",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    }
]`

 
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



## Sublease GET multiple filters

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

    **Sample Response**:`[
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f832704d0ffaec23cd831000002",
        "_score": 2,
        "_source": {
            "owner": "Saptarshi",
            "email": "saptarshi@email",
            "title": "Sd",
            "zipcode": "SX",
            "description": "SC",
            "rent": "34",
            "geolocation": {
                "lat": "51.39463590658568",
                "lon": "7.82249428331852"
            },
            "startdate": "2017-10",
            "enddate": "2017-10",
            "images": [],
            "roomtype": "Apartment",
            "bathrooms": "",
            "bedrooms": "",
            "internet": "1",
            "airconditioning": "0",
            "washer_dryer": "1",
            "private_bathroom": "0",
            "wheelchair_accessible": "0",
            "pool": "0",
            "gym": "0"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b4120deadcaec23c9013000004",
        "_score": 2,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f843d05ad3eaec23cd831000006",
        "_score": 2,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f7dd20ebe47aec23cc813000004",
        "_score": 2,
        "_source": {
            "owner": "Saptarshi",
            "email": "saptarshi@email",
            "title": "Meghana",
            "zipcode": "ma",
            "description": "dasd",
            "rent": "12",
            "geolocation": {
                "lat": "52.59859905534223",
                "lon": "11.382750570774078"
            },
            "startdate": "2017-10",
            "enddate": "2017-10",
            "images": [],
            "roomtype": "Apartment",
            "bathrooms": "",
            "bedrooms": "",
            "internet": "1",
            "airconditioning": "0",
            "washer_dryer": "1",
            "private_bathroom": "0",
            "wheelchair_accessible": "0",
            "pool": "0",
            "gym": "0"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b33e018d5caec23c281d000004",
        "_score": 2,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f842c0e0ce5aec23cd831000005",
        "_score": 2,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a24305a052c3eaec23c4c29000003",
        "_score": 2,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    }
]`
 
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

    **Sample Response**:`[
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f83f70a5f41aec23cd831000003",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a243110030bd8aec23c4c29000004",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b3360c372eaec23c281d000002",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b4120deadcaec23c9013000004",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f843d05ad3eaec23cd831000006",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b3ff01b571aec23c9013000002",
        "_score": 1,
        "_source": {
            "searchid": "1239",
            "title": "first lease app",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "images": []
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a21b33e018d5caec23c281d000004",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a1f842c0e0ce5aec23cd831000005",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    },
    {
        "_index": "housing",
        "_type": "leasemetadata",
        "_id": "5a24305a052c3eaec23c4c29000003",
        "_score": 1,
        "_source": {
            "owner": "sapt",
            "email": "ssaptarshii@ufl.edu",
            "title": "first lease house",
            "zipcode": "32608",
            "description": "new house in midtown",
            "rent": "502",
            "geolocation": {
                "lat": "40",
                "lon": "79"
            },
            "startdate": "2017-10",
            "enddate": "2018-05",
            "images": [],
            "roomtype": "Studio",
            "bathrooms": "3",
            "bedrooms": "3",
            "internet": "true",
            "airconditioning": "true",
            "washer_dryer": "false",
            "private_bathroom": "true",
            "wheelchair_accessible": "true",
            "pool": "false",
            "gym": "false"
        }
    }
]`
 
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

