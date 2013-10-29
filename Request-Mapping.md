Mapping a request to the servlet method is done by annotating method with @RequestMapping.

**@RequestMapping** has 3 properties
* **value**  
Contains the expected URL pattern. The pattern can contain variables which are then resolved by using @Attribute annotation.  
Examples:  
/data/getAllPersons  
/data/getPerson/{id}
/data/{entity}/{action}/{id}
* **responseHandler**  
Contains the handler class which inherrits from ResponseHandler interface. See [ResponseHandling](#responseHandling) for more details
* **responseFormat**  
contains the string representation of the format to which the results is serialized into

