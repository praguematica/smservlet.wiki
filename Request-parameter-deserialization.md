If your annotated methods need parameters to be run, smservlet needs to deserialize the parameters from the request. There is no need of anything when the parameter is String because all request parameters from both GET and POST are coming in as String as seen in the following example:
```java
@RequestMapping("data/doSomethingWithId")
public Object doSomething(@Attribute("id") String id) {
   return "I have done something with " + id;
}
```
If you, however, need a parameter which is not String (Integer, Long, Object), smservlet need to parse / serialize values from the attributes in GET/POST request to the types which are defined in your method's signature. In case of Integer and Long the parsing is done automatically by using Integer.valueOf() or Long.valueOf() respectively. In case of object, the format must be specified in the @RequestMapping annotation as seen in the following example. Please note that the JSON data representing the user will come in POST attribute called "user_json":
```java
@RequesetMapping(value="data/addUser")
public Object addUser(@Attribute(value="user_json", format=Format.JSON) User user) {
   if (user == null) throw Exception("User data not provided");
   return doSomethingWithUser(user);
}
```


If you want to map the request to your annotated method, you want smservlet to automaticaly populate parameters for your method.
By default, all parameters of annotated methods are provided as string.
```java
@RequestMapping(value="data/doSomething")
public Object doSomething(@Attribute("param_name") String param) {
  //
}
```


If you want smservlet to deserialize the object which is incoming in the request, you need to specify 
#### Available formats
Currently, there are 2 formats included in the library. 
* String - no need of any deserialization because request parameters always come as string
* JSON - uses GSON library to serialize / deserialize the object



#### Custom Formats