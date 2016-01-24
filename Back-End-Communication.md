# Back-End Communication

The word Back-End means, in our project, the association of the API, the Compilation part and the Execution part.
We have choose to put in place a HTTP communication.

POST ce/status

##### Requested

    {
      "UsedId" : "242134566467",
      "RequestId" : "134355533",
      "Code": "int main() {...}",
      "Language": "C",
      "Type": "Syntaxe"
    }

Language can be "C" or "C++".   
Type can be "Syntaxe" or "CE".   

##### Returned

    {
      "Status" : "OK",
      "Errors" : ["I'm an error", "Another one"],
      "Warnings" : ["I'm a warning", "Me Too"],
      "Result" : "..."
    }

Errors and Warnings are collections, can be empty.
Status can be OK or KO.