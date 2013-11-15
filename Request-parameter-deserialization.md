If your annotated methods need parameters to be run, smservlet needs to deserialize the parameters from the request. There is no need to do anything when the parameter is String because all request parameters from both GET and POST are coming in as String as seen in the following example:
```java
@RequestMapping("data/doSomethingWithId")
public Object doSomething(@Attribute("id") String id) {
   return "I have done something with " + id;
}
```
If you, however, need a parameter which is not String (Integer, Long, Object), smservlet need to parse / deserialize values from the attributes in GET/POST request and cast the result to the types which are defined in your method's signature. In case of Integer and Long the parsing is done automatically by using Integer.valueOf() or Long.valueOf() respectively. In case of object, the format in which the data are received must be specified in the @RequestMapping annotation as seen in the following example. Please note that the JSON data representing the user will come in POST attribute called "user_json":
```java
@RequesetMapping(value="data/addUser")
public Object addUser(@Attribute(value="user_json", format=Format.JSON) User user) {
   if (user == null) throw Exception("User data not provided");
   return doSomethingWithUser(user);
}
```
#### Available formats
Currently, there are 2 formats included in the library. 
* String - no need of any deserialization because request parameters always come as string, used by default
* JSON - uses GSON library to serialize / deserialize the object. **Please note you need to reference [GSON](http://code.google.com/p/google-gson/) library in order to use this serializer / deserializer**

#### Providing custom format
Because this process is the same for both parameter deserization and [response serialization](https://github.com/mara-mfa/smservlet/wiki/Response-Serialization), it is described on a separate page.

[Custom format for serialization and deserialization](https://github.com/mara-mfa/smservlet/wiki/Custom-format-for-serialization-and-deserialization)