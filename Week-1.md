## Lecture
* [PPT Deck](https://github.com/ChristianLinenko/Salesforce201/blob/master/Week%201/Lecture%20-%20Week%201.pptx)
* [Source Code](https://github.com/ChristianLinenko/Salesforce201/tree/master/Week%201/src)

## Homework
Requirement: I need cases routed to a queue based on the Type selected on the case. 
Technical solution: When a case is created or updated and the type matches a value in the Case Routing Table, assign the record owner to the Queue.

**Create a new custom object table called Case Routing.**
* Fields Needed
* Name (auto number)
* Type (Picklist, needs to match Case.Type)
* Queue Name (String 255)

**Create a case trigger.**
* Query the Case Routing table you just created.
* Query Queues by developer name based on the info you get from the Case Routing record you just returned.
* Check the cases from trigger context, and if the record is brand new, or the type has changed, update the OwnerId field to match what's in the Case Routing table.

**Developer Requirements**
* No business logic in trigger (call a helper/utilities class).
* Has to be unit tested 90% or higher (separate class)

