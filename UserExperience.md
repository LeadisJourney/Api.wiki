# UserExperience - V0.1

In order to request the API for this method, we need an authorization.     
This header is needed : Authorization       Bearer [Valid Token]    

### Send user's code

POST v0.1/api/userexperience

##### Requested

    {
      "RequestId" : "1456865464",
      "Language" : "C",
      "Code": "...",
      "Type" : "Compilation",
      "Exercise" : "ExerciseName"
    }

Language can be C or C++   
Type can be Compilation or Execution   
RequestId and Exercise are strings.   

##### Returned

    {
      "Status" : "OK",
      "Errors" : "[...][...]",
      "Warnings" : "[...][...]",
      "Result" : "..."
    }

Errors and Warnings are Collections   
Status can be OK or KO   
Result is a string