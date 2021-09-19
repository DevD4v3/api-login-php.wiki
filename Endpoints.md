## Endpoints
| Verb             | Path                 | Action                                        | Role     |
|------------------|----------------------|-----------------------------------------------|----------|
| GET              | /api/v1/user         | Get the user's own information                | user     |
| PUT              | /api/v1/user         | Update the user's own information             | user     |
| DELETE           | /api/v1/user         | Delete the user's own information             | user     |
| POST             | /api/v1/login        | Send credentials for authentication           | user     |
| POST             | /api/v1/users        | Create a new user account                     | user     |
| GET              | /api/v1/users        | Get a list of all registered users            | admin    |
| GET              | /api/v1/users/{name} | Get the information of a user by name         | admin    |
| PUT              | /api/v1/users/{name} | Update a specific user's information by name  | admin    |
| DELETE           | /api/v1/users/{name} | Delete a specific user by name                | admin    |

## Sign up
To **create a user account** you should use this start line:
```
POST - /api/v1/users
```
And you must also add this **body** in the HTTP request:
```json
{
    "username": "example",
    "password": "1234",
    "full_name": "Example",
    "last_name": "test",
    "email": "example@hotmail.com",
    "phone": "0998994875"
}
```
The server should give a response like this:
```json
{
    "status": 201,
    "data": {
        "user_id": 1,
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJpYXQiOjE2MzE2NDI1ODAsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdCIsIm5iZiI6MTYzMTY0MjU4MCwiZXhwIjoxNjMxNjQyOTQwLCJkYXRhIjp7InJvbGVfaWQiOjIsInVzZXJuYW1lIjoidGVzdCIsImZ1bGxfbmFtZSI6InRlc3QiLCJsYXN0X25hbWUiOiJ0ZXN0cyIsImVtYWlsIjoidGVzdCIsInBob25lIjoiMDk5ODk5NDg3NSIsImlkIjo0LCJyb2xlX25hbWUiOiJ1c2VyIn19.142Vuzcc-_36VCSOVpzY8xnUQreLUiJeHdZNMUBiIoSJdYjmUcqWe7DXpMlh6SjUtrhaihbx2HaqORJNYOw7HQ"
    },
    "message": "You have successfully registered!"
}
```

## Login

After **sign up**, you may want to **login** in later, so you should use this start line:
```
POST - /api/v1/login
```
And you must also add this **body** in the HTTP request:
```json
{
    "username": "example",
    "password": "1234"
}
```
The server should give a response like this:
```json
{
    "status": 200,
    "data": {
        "id": 1,
        "role_id": 1,
        "username": "example",
        "full_name": "Example",
        "last_name": "test",
        "email": "example@hotmail.com",
        "phone": "0998994875",
        "role_name": "user",
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJpYXQiOjE2MzE2NDMwNDQsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdCIsIm5iZiI6MTYzMTY0MzA0NCwiZXhwIjoxNjMxNjQzNDA0LCJkYXRhIjp7ImlkIjo0LCJyb2xlX2lkIjoyLCJ1c2VybmFtZSI6InRlc3QiLCJwYXNzd29yZCI6IiQyeSQxMCRueHpCbGpRVFZqaElcLy5FaUJnQ2R6LnBtaWZNT2ouaUpGcWIxbU96bkZHRmVCa3RZS3o2Q2EiLCJmdWxsX25hbWUiOiJ0ZXN0IiwibGFzdF9uYW1lIjoidGVzdHMiLCJlbWFpbCI6InRlc3QiLCJwaG9uZSI6IjA5OTg5OTQ4NzUiLCJyb2xlX25hbWUiOiJhZG1pbiJ9fQ.bAEaGsPFlfAC_AaWZZS46bpapvWbgtoOINJ4OuLXlFE6XfLap0vr4ParY0WhtSTcn4A5c5YTS-aedi_N-wQMhw"
    },
    "message": "You have successfully logged in!"
}
```