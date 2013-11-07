Creating a new servlet by extending smservlet allows user to easily map incoming http requests to servlet's methods by using annotations. The mapping itself is inspired by Spring MVC @RequestMapping. The motivation is to have such mechanism without having to use whole spring mvc.

Simple example:
```java
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping("data/getUser/{id}")
  public Object getUser(@PathVariable("id") String id) {
    // do something
  }
}
```

Smservlet contains a deserialization mechanism which automaticaly grabs the data from the request and deserialize them to the java object, for example, to map the request with url `data/addUser` which contains POST variable called `user` and this variable contains data in the JSON format, use the following:
```java
@RequestMapping("data/addUser")
public Object addUser(@Attribute(value="user", format=Format.JSON) User user) {
  // do something
}
```
Similarly, you can specify the output format of the result. The following example shows how to return results in JSON format.
```java
@RequestMapping(value="data/getUser/{id}", responseFormat=Format.JSON)
public Object getUser(@PathVariable("id") String id) {
   User user = getUserByIdFromSomewhere(id); // get user details from somewhere
   return user;
```
Content type can be specified as well:
```java
@RequestMapping(value="data/getUser/{id}", responseFormat=Format.JSON, contentType="application/json")
public Object getUser(@PathVariable("id") String id) {
   User user = getUserByIdFromSomewhere(id);
   return user;
}
```
Smsservlet consists of the following:
* Request Mapping
* Request parameter deserialization
* Response serialization
* Response handling

