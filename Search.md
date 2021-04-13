**Search organizations**
----
  Returns json data about a single user.

* **URL**

  medorganizations/search

* **Method:**

  `POST`

* **Data Params**

  {
    "type": "II тип",
    "search_query": "секрет",
    "in_stock": "в наличии"
}

* allowed "type" values: "II тип", "I тип"

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[
    {
        "pk": 3,
        "name": "первая",
        "address": "кабанбат",
        "has_type_1": false,
        "has_type_2": true,
        "phone_number": "87012346050",
        "schedule_weekday": "пн-пят",
        "schedule_time": "11-19",
        "twogis_link": "http://vk.com",
        "website": "http://google.com"
    }
]`
 
* **Error Response:**

  * **Code:** 400 BAD_REQUEST <br />
    **Content:** `{ error : "Some django error" }`


