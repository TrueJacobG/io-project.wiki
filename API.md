#### Scheme:
- api/v1/

---

#### Auth:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| auth/login | POST | email, password_data | 200 or 404 | used to login
| auth/register | POST | name, surname, email, password_data | 200 or 409 | used to register, add user to database


#### User:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| user/:email | GET | - | 200 (name, surname) or 404 | check if user with that email exists in data base
# TODO - delete

#### Event:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| event/add | POST | name, describtion | 200 (id_event) or 500 | add event to database
| event/add/user | POST | id_event, email, new_user_email | 200 or 404 | add event to database
# TODO - delete event
# TODO - delete user from event
# TODO - finish event, pay off debts etc.

#### Expenses:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| expenses/add | POST | id_event, email, name, amount, type, describtion | 200 or 500 | add expenses to the event
# TODO - delete expenses
# TODO - sum expenses
