# Collection of the tests

## Login
- Register new user
- Login user with correct email and password
- Try to login user with wrong email address
- Try to login user with wrong password
## Register
- Register new user using correct data format
- Try to register without username
- Try to register without email address
- Try to register without password
- Try to register using already used existing email address
## Events
- Get existing events with user token
- Get all expenses
- Add member to event
- Delete member from event
- Get particular event by id ( wrong id and right id )
- Get archived events
- Get finish of event
- Get summary of event
- Post summary ( when user paid money to other user )
- Put event ( change name and desc of existing event )
## Expense
- Get all expense from event
- Post expense to event ( with right data )
- Post expense to event ( wrong data like bad email or no name/desc/value )
- Put expense ( change name/desc of expense )
- Delete expense from event
