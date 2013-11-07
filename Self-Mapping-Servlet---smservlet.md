Creating a new servlet by extending smservlet allows user to easily map incoming http requests to servlet's methods by using annotations. The mapping itself is inspired by Spring MVC @RequestMapping. The motivation is to have such mechanism without having to use whole spring mvc.

Smsservlet consists of the following:
* Request Mapping
* Request parameter deserialization
* Response serialization
* Response handling


Exapmle:
```java
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping("data/addContact/{id}")
  public Object addContact(@PathVariable("id") String id, @Attribute(type="json", value="contact") Contact c) {
    // do something with Contact object and personId 
  }
}
