#### Scheme:
- api/v1/

---

#### Auth:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| auth/login | POST | email, password_data | 200 or 404 | used to login
| auth/register | POST | email, password_data | 200 or 409 | used to register


#### User:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| user/:email | GET | - | 200 or 404 | check if user with that email exists in data base