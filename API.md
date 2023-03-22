#### Scheme:
- api/v1/

---

#### Auth:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| auth/login | GET | `email, auth_data` | 200 {auth_data, username} | 404 {message} | used to login
| auth/register | GET | `username, email, auth_data` | 200 {auth_data} | 409 {message} | used to register, add user to database

#### Event:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| event | POST | email, auth_data | 200 {events: list of user events} or 4XX {message} | get list of user events
| event/:id_event | POST | email, auth_data | 200 {name, description} or 4XX {message} | get event by id
| event/add | POST | email, auth_data, name, describtion | 200 {id_event} or 4XX {message} | add event to database, add date before add to database
| *event/delete | POST | id_event, email, auth_data | 200 {} or 4XX {message} | delete event from database # TO THINK OVER
| *event/edit | PUT | id_event, email, auth_data, name, description | 200 {} or 4XX {message} | change event to new info
| *event/add/user | POST | id_event, email, auth_data, new_user_email | 200 {new_user_username} or 404 {message} | add user to event
| *event/delete/user | POST | id_event, email, auth_data, to_delete_user_email | 200 {} or 404 {message} | delete user from event
| event/finish | POST | id_event, email, auth_data | 200 {} or 404 {message} | finish event, send summary email to every user, archive event

#### User:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| user/:email | GET | - | 200 {username} or 404 {message} | check if user with that email exists in data base
| user/delete | POST | email, auth_data | 200 {} or 404 {message} | check if user with that email exists in data base, then delete, delete every event that user owns, if user have unarchived events than delete user is not possible
// TODO - user/info

#### Expenses:
| Link | Request Type | Body | Return | Info |
| :---: | :---: | :---: | :---: | :---: |
| expense/add | POST | id_event, email, auth_data, name, amount, type, description | 200 {} or 4XX {message} | add expenses to the event, add date before add to database
| expense/delete | POST | id_event, email, auth_data | 200 {} or 4XX {message} | delete expenses to the event

---

### Error message:
- f.e. {message: "Wrong event name! {wrongEventName}"}
