If you want your method to be recognized by SMServlet, you need to annotate it using @RequestMapping annotation. @RequestMapping has the following parameters:

**@RequestMapping** has 3 properties
* **value**  
Contains the expected URL pattern. For example `data/getAllPersons`.<BR>
If the url pattern contains path variables as well, corresponding method parameters need to be declared in the method signature. For exapmle: <br>
```java
@RequestMapping("data/getPerson/{id}")
public Object getPerson(@PathVariable("id") String id) {
   // url data/getPerson/23 sets id to 23
}
```
```java
@RequestMapping("data/{entity}/{action}/{id}")
public Object getEntity(@PathVariable("type") String type, @PathVariable("action") String action, @PathVariable("id") Integer id) {
   // url data/user/get/12 results in 
   // entity = "user", action="get", id="12"
}
```
If there are multiple matches (more methods match), **only first method is used**.  

* **responseHandler**  
Specifies the response handler class.  
See [Response handling](Response-Handling) for more details.
* **responseFormat**  
Contains the format which should the response be serialized to. SMServlet currently contains only two formats, `Format.JSON` and `Format.STRING`. However, there is a simple mechanism which allows you to implement your own formats.  
See [response serialization](https://github.com/mara-mfa/smservlet/wiki/Response-Serialization) for more details.
* **contentType**  
contains content-type. Defaulted to "text/plain"
* **fileName**  
If the handler is set to FileAttachmentHandler, this sets the content-disposition header of the http response (filename which is downloaded)

* **encoding**  
Response handler uses this value to set response character encoding (`response.setCharacterEncoding()`). Default is set to UTF-8
