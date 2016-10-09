# Account - V0.1

In order to request the API for these methods, we need an authorization. (exepting for Create and Login)        
This header is needed : Authorization       Bearer [Valid Token]    

### Create account

POST v0.1/api/account

##### Requested

    {
      "Pseudo" : "Utilisateur",
      "Password": "motdepasse",
      "Email": "user@example.com",
      "Name": "Smith",
      "FirstName": "John"
    }

##### Returned

    No content, just HTTP 200 OK

### LogIn

POST v0.1/api/account/login

##### Requested

    {
      "Email": "user@example.com",
      "Password": "motdepasse"
    }

##### Returned

    {
      "Token" : "eyJhbGciOiJodHRw[...]XNzIjoiaHR0cDovL2xlYWRpc2pvdXJuZXkuZnIiLCJhdWQiOiJub29icyJ9
                 knc9LELhEmudoFCxh5XY1e1l6dQUb8fC5dV6kWbHH61_j-IecS2KT4suhjFH8hHECE6tG",
      "Id" : "1"   
    }

### Update account

PUT v0.1/api/account/:id

##### Requested

    {
      "Email": "user@example.com",
      "FirstName": "John",
      "Name": "Smith",
      "Password": "motdepasse",
    }

##### Returned

    No content, just HTTP 200 OK


### Get account by Id

GET v0.1/api/account/:id

##### Requested

     No body

##### Returned

    {
      "Email": "user@example.com",
      "Name": "Smith",
      "FirstName": "John",
      "Pseudo": "Utilisateur"
    }

### Desactivate account

DELETE v0.1/api/account/:id

##### Requested

     No body

##### Returned

     No content, just HTTP 200 OK