# Exercice - V0.1   
   
In order to request the API for these methods, we need an authorization.     
This header is needed : Authorization       Bearer [Valid Token]    


### Create an exercice

POST v0.1/api/exercice

##### Requested

    {
	"title" : "Premier exercice",
	"position" : "1",
	"sources" :[
      {
        "type": "Text",
        "content": "Je suis une source exercice TEST"
      }
    ]
    }    
If the position is " 1 ", it means that this is the first exercice the user will resolve.   

##### Returned
   
    200 OK
    
### Get All Exercices

GET v0.1/api/exercice

##### Requested

    No body   

##### Returned
    [
      {
        "id": 1,
        "title": "Je suis le premier exercice",
        "position": 1,
        "sources": []
       },
      {
        "id": 2,
        "title": "Deuxieme exercice",
        "position": 2,
        "sources": []
      }
    ]


### Get By Id

GET v0.1/api/exercice/"id"

##### Requested

    No body   

##### Returned

    {
      "id": 1,
      "title": "Je suis le premier exercice",
      "position": 1,
      "sources": []
    }

### Update an exercice     

PUT/v0.1/api/exercice/"id"    

#### Requested

    {
      "title" : "...",   
      "position" : "1",   
      "sources": [    
                  {    
                     "type" : "Text",   
                     "content" : "Lorem Ipsum"   
                  }       
                  ]    
    }     


### Delete an exercice    

DELETE/v0.1/api/exercice/"id"    

#### Requested

     No body 

##### Returned
   
    200 OK