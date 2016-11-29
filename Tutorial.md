# Tutorial - V0.1

In order to request the API for these methods, we need an authorization.     
This header is needed : Authorization       Bearer [Valid Token]    

### Get All Tutorials

GET v0.1/api/tutorial

##### Requested

    No body   

##### Returned

    [{
      "id": "151651658",
      "title": "First tuto !",
      "sources": [ 
                  { 
                     "type" : "Text",
                     "content" : "Lorem Ipsum"
                  }
                  ]
    },
    {
      "id": "15444944948",
      "title": "Second tuto !",
      "sources": [ 
                  { 
                     "type" : "Text",
                     "content" : "Lorem Ipsum"
                  }
                  ]
    }]     

Type can be Text, Video or Image.    
In the last cases, the content will be a link.    
Each tutorial can have many sources.    

### Get By Id

GET v0.1/api/tutorial/"id"

##### Requested

    No body   

##### Returned

    {
      "id": "1",
      "title": "First tuto !",
      "sources": [ 
                  { 
                     "type" : "Text",
                     "content" : "Lorem Ipsum"
                  }
                  ]
    }

### Create a tutorial

POST v0.1/api/tutorial

##### Requested

    {
      "title": "First tuto !",
      "exerciceId" : "1",
      "sources": [ 
                  { 
                     "type" : "Text",
                     "content" : "Lorem Ipsum"
                  }
                  ]
    }    
    
ExerciceId is the ID of the exercice in relation with this tutorial.   

##### Returned
   
    200 OK
    
### Update a tutorial     

PUT/v0.1/api/tutorial/"id"    

#### Requested

    {
      "title" : "...",   
      "exerciceid" : "1",   
      "sources": [    
                  {    
                     "type" : "Text",   
                     "content" : "Lorem Ipsum"   
                  }       
                  ]    
    }     

##### Returned
   
    200 OK

### Delete a tutorial     

DELETE/v0.1/api/tutorial/"id"    

#### Requested

     No body 

##### Returned
   
    200 OK