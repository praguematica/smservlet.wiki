Similarly to the [request parameter desrialization](https://github.com/mara-mfa/smservlet/wiki/Request-parameter-deserialization), SMServlet provides easy way to format the response to suit your needs. By default, anything what comes out the annotated method is send to the output stream as String. Simple example follows.
```java
@RequestMapping("data/doSomething")
public Object doSomething() {
   return "Hello World"
}
```
That is fine for method which return String or Numbers but it may be insufficient when we need to return more complex objects, such as some user's details for example. For these cases, smservlet must know what is the format in which the data should be sent back to the client. The following example illustrates the situation when we need to return data in JSON format:
```java
@RequestMapping(value="data/getUserDetails", format=Format.JSON)
public Object getUserDetails(@Attribute("id") String userId) {
   User user = getUserFromSomewhere(userId);
   return user;
}
```
#### Available formats
Currently, there are 2 formats included in the library. 
* String - no need of any deserialization because request parameters always come as string
* JSON - uses GSON library to serialize / deserialize the object. **Please note you need to reference [GSON](http://code.google.com/p/google-gson/) library in order to use this serializer / deserializer**

#### Providing custom format
Because this process is the same for both parameter deserization and [request parameter deserialization](https://github.com/mara-mfa/smservlet/wiki/Request-parameter-deserialization), it is described on a separate page.

[Custom format for serialization and deserialization](https://github.com/mara-mfa/smservlet/wiki/Custom-format-for-serialization-and-deserialization)
