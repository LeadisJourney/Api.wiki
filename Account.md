# Account - V0.1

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

### Update account

PUT api/account/:id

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

GET api/account/:id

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

DELETE api/account/:id

##### Requested

     No body

##### Returned

     No content, just HTTP 200 OK