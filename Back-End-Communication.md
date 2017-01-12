# Back-End Communication - V0.1

The word Back-End means, in our project, the association of the API, the Compilation part and the Execution part.
We have choose to put in place a HTTP communication.

POST v0.1/ce/status

##### Requested

    {
      "UserId" : "242134566467",
      "RequestId" : "134355533",
      "Code": "int main() {...}",
      "Language": "C",
      "Type": "Compilation"
      "Exercise" "laMeilleure"
    }

Language can be "C" or "CPP".   
Type can be "Compilation" or "Execution".   
Exercise is the name of the exercise.   

##### Returned

    {
      "Status" : "OK",
      "Errors" : ["I'm an error", "Another one"],
      "Warnings" : ["I'm a warning", "Me Too"],
      "Result" : "..."
      "Graphic" : "Information needed by the graphic side"
    }

Errors and Warnings are collections, can be empty.
Status can be OK or KO.