**View full details of the**
----
 For the page of the organization

* **URL**

  /medorganizations/<pk>
pk - is the id field of the given organization

* **Method:**
  
  <_The request type_>

  `GET` 

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
    "id": 1,
    "name": "test",
    "address": "kabanabat",
    "has_type_1": true,
    "has_type_2": true,
    "schedule_weekday": "Mon-Friday",
    "schedule_time": "9:00-18:00",
    "phone_number": 1,
    "website": "http://vk.com",
    "twogis_link": "http://vk.com",
    "rayon": "Medeuskiy",
    "photo": "/media/Screenshot_from_2021-03-31_20-23-43.png",
    "documents_needed": "ID"
}`
 
* **Error Response:**

  * **Code:** 400  <br />
  * **Contents: ** {"medical organization not exist"}

* **Example URL: http://127.0.0.1:8000/medorganizations/2
