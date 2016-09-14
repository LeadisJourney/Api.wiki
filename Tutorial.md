# Tutorial - V0.1

### Get All Tutorials

GET v0.1/api/tutorials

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
