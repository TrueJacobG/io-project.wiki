#### Auth:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| auth/login    | POST | `{email, auth_data}`           | 200 `{token, username, email}` | 404 `{message}` | login
| auth/register | POST | `{email, auth_data, username}` | 200 `{token}`           | 409 `{message}` | register, add user to database

#### Event:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| event | GET  |  | 200 `{my_events, invited_events}` | 4XX `{message}` | get list of user events (open)
| event/archived | GET  |  | 200 `{archived_events}` | 4XX `{message}` | get list of user events (closed)
| event  | POST |  | 200 `{id_event}`                                   | 4XX `{message}` | 
| | | | | | |
| event/:id_event | GET    |                       | 200 `{name, description, users}` | 4XX `{message}` | get event
| event/:id_event | DELETE |                       | 200 `{}`                         | 4XX `{message}` | delete event
| event/:id_event | PUT    | `{name, description}` | 200 `{}`                         | 4XX `{message}` | change event
| | | | | | |
| event/:id_event/user | POST   | `{user_email}` | 200 `{username}` | 404 `{message}` | add user to event
| event/:id_event/user | DELETE | `{user_email}` | 200 `{}` | 404 `{message}` | delete user from event
| | | | | | |
| event/:id_event/expense | GET    |                                   | 200 `{expenses: expense[]}` | 4XX `{message}` | get event expenses
| event/:id_event/expense | POST   | `{name, description, type, cash, users}` | 200 `{id_expense, author, date}` | 4XX `{message}` | add expense to event
| event/:id_event/expense | DELETE | `{id_expense}`                    | 200 `{}`           | 4XX `{message}` | delete expense, only event owner can delete expenses
| event/:id_event/expense  | PUT   | `{id_expense, name, description, type, cash}` | 200 `{} | 4XX `{message}` | edit expense, only event owner can
| | | | | | |
| event/:id_event/finish | GET |  | 200 `{}` | 404 `{message}` | finish event, send summary email to every user, archive event
| | | | | | |
| event/:id_event/summary | GET    | | 200 `{userCash}`| 404 `{message}` | gets summary data from event
| event/:id_event/summary | POST   | `{fromEmail, toEmail}` | 200 `{}`| 404 `{message}` | user refunded money

#### User:
| Link | Request Type | Body | Return | Error Response | Info |
| :---: | :---: | :---: | :---: | :---: | :---: |
| user/:email | GET  |                  | 200 `{}` | 404 `{message}` | get user friends
| user/:email | POST | `{friend_email}` | 200 `{}` | 404 `{message}` | add friend

---

#### Scheme:
- api/v1/

---

### Error message:
- f.e. {message: "Wrong event name! {wrongEventName}"}

---

### ***:
- * - new required
- {example1, example2} - response type JSON with fields example1, example2
- headers = {Authorization}
- expense[] -> {id_expense, name, description, type, cost, author, date, users}[]
- users == [{email, value}]
- userCash = kto komu, nie pamietam dokladnego formatu

- event id - GET - users == [{username, email}]