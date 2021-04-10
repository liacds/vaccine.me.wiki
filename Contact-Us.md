**Contact US**
----
  Returns json data about a single user.

* **URL**

  /contact_us

* **Method:**

  `POST`

* **Data Params**

  {
    "name": "Aliya",
    "email": "itisaliya@gmail.com",
    "message_content": "Just testing"
}

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `"Message successful"`
 
* **Error Response:**

  * **Code:** 400 BAD_REQUEST <br />
    **Content:** `{ error : "Some smtp error" }`

  OR

  * **Code:** 400BAD_REQUEST <br />
    **Content:** `{ "Param missing"}`

