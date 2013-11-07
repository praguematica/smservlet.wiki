Mapping a request to the servlet method is done by annotating method with @RequestMapping.

**@RequestMapping** has 3 properties
* **value**  
Contains the expected URL pattern. The pattern can contain variables which are then resolved by using @Attribute annotation.  
Examples:
`/data/getAllPersons`, `/data/getPerson/{id}`, `/data/{entity}/{action}/{id}`
* **responseHandler**  
Specifies the response handler class.  
This class must inherrit from `com.dvwsolutions.urlmapping.handlers.ResponseHandler` interface.  
See [Response handling customization](#responseHandling) for more details.
* **responseFormat**  
contains the string representation of the format to which the results is serialized into.  
Examples: `Format.JSON`, `Format.STRING`, `"custom_format"`
* **contentType**  
contains content-type. Defaulted to "text/plain"
* **fileName**  
If the handler is set to FileAttachmentHandler, this sets the content-disposition header of the http response (filename which is downloaded)
