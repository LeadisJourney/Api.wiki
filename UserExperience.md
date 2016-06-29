# UserExperience - V0.1

### Send user's code

POST v0.1/api/userexperience

##### Requested

    {
      "RequestId" : "1456865464",
      "Language" : "C",
      "Code": "...",
      "Type" : "Compilation"
    }

Language can be C or C++   
Type can be Compilation or Execution   
RequestId is a string.   

##### Returned

    {
      "Status" : "OK",
      "Errors" : "[...][...]",
      "Warnings" : "[...][...]',
      "Result" : "..."
    }

Errors and Warnings are Collections   
Status can be OK or KO   
Result is a string