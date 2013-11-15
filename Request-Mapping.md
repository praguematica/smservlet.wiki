If you want your method to be recognized by SMServlet, you need to annotate it using @RequestMapping annotation. @RequestMapping has the following parameters:

**@RequestMapping** has 3 properties
* **value**  
Contains the expected URL pattern. For example `data/getAllPersons`.<BR>
If the url pattern contains path variables as well, corresponding method parameters need to be declared in the method signature. For exapmle: <br>
```java
@RequestMapping("data/getPerson/{id}")
public Object getPerson(@Attribute("id") String id) {
   // url data/getPerson/23 sets id to 23
}
```
```java
@RequestMapping("data/{entity}/{action}/{id}")
public Object getEntity(@Attribute("type") String type, @Attribute("action") String action, @Attribute("id") Integer id) {
   // url data/user/get/12 results in 
   // entity = "user", action="get", id="12"
}
```
**If there are multiple matches for the same pattern, only first successful match is used**.  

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
