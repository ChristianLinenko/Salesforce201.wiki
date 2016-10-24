## Lecture
[PPT Deck](https://github.com/ChristianLinenko/Salesforce201/blob/master/Week%201/Lecture%20-%20Week%201.pptx)

## Homework
Requirement: I need cases routed to a queue based on the Type selected on the case. 
Technical solution: When a case is created or updated and the type matches a value in the Case Routing Table, assign the record owner to the Queue.

1: Create a new custom object table called Case Routing.
1a: Fields Needed
1b: Name (auto number)
1c: Type (String 255, unique)
1d: Queue Name (String 255, unique)
2: Create a case trigger.
2a: Query the Case Routing table you just created.
2b: Query Queues by developer name based on the info you get from the Case Routing record you just returned.
2c: Check the cases from trigger context, and if the record is brand new, or the type has changed, update the OwnerId field to match what's in the Case Routing table.

Developer Requirements
1: No business logic in trigger (call a helper/utilities class).
2: Has to be unit tested 90% or higher.

