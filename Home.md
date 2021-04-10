**View a list of all organizations**
----
 For the home page

* **URL**

  /medorganizations

* **Method:**
  
  <_The request type_>

  `GET` 

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[
    {
        "pk": 1,
        "name": "test",
        "address": "kabanabat",
        "has_type_1": true,
        "has_type_2": true,
        "phone_number": 1,
        "schedule_weekday": "Mon-Friday",
        "schedule_time": "9:00-18:00",
        "twogis_link": "http://vk.com",
        "website": "http://vk.com"
    }
]`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`


