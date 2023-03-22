#### Scheme:
- api/v1/

---

#### Auth:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| auth/login    | GET | `{email, auth_data}`           | 200 `{auth_data, username}` | 404 `{message}` | login
| auth/register | GET | `{email, auth_data, username}` | 200 `{auth_data}`           | 409 `{message}` | register, add user to database

#### Event:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| *event | GET  | `{email, auth_data}`                    | 200 `{events}`   | 4XX `{message}` | get list of user events
| *event | POST | `{email, auth_data, name, describtion}` | 200 `{id_event}` | 4XX `{message}` | add event to database
| | | | | | |
| *event/:id_event | GET    | `{email, auth_data}`                    | 200 `{name, description}` | 4XX `{message}` | get event
| *event/:id_event | DELETE | `{email, auth_data}`                    | 200 `{}`                  | 4XX `{message}` | delete event
| *event/:id_event | PUT    | `{email, auth_data, name, description}` | 200 `{}`                  | 4XX `{message}` | change event
| | | | | | |
| *event/:id_event/user | GET    | `{email, auth_data}`             | 200 `{users}` | 404 `{message}` | get user emails in event
| *event/:id_event/user | POST   | `{email, auth_data, user_email}` | 200 `{}`      | 404 `{message}` | add user to event
| *event/:id_event/user | DELETE | `{email, auth_data, user_email}` | 200 `{}`      | 404 `{message}` | delete user from event
| | | | | | |
| event/finish | POST | id_event, email, auth_data | 200 {} or 404 {message} | finish event, send summary email to every user, archive event

#### User:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| user/:email | GET  | `{email, auth_data}`               | 200 `{}` | 404 `{message}` | get user friends
| user/:email | POST | `{email, auth_data, friend_email}` | 200 `{}` | 404 `{message}` | add friend

#### TODO Expenses:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| expense/add | POST | `{id_event, email, auth_data, name, amount, type, description}` | 200 {} | 4XX {message} | add expenses to the event, add date before add to database
| expense/delete | POST | `{id_event, email, auth_data}` | 200 {} | 4XX {message} | delete expenses to the event

---

### Error message:
- f.e. {message: "Wrong event name! {wrongEventName}"}

---

### ***:
- * - new required
- {example1, example2} - response type JSON with fields example1, example2