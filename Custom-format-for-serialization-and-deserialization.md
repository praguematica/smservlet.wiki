Providing a custom format for serialization and deserialization consists of two steps
#### Step 1 - Implementing serializer / deserializer
To create custom serializer / deserializer you need to create class which implements `com.dvwsolutions.urlmapping.serializers` interface. This interface consists of 3 methods
* **public String type()**  
This method returns a string representation of the format. This is used in @Attribute annotation as the **format** value. For example, if we want to create xml serializer and this method returns "xml", the method signature will look like the following:
```java
@RequestMapping("data/doSomething")
public Object doSomething(@Attribute(value="xml_in", format="xml") User user) {
   // do something
}
```
* **public Object serialize(Object obj)**  
This method is used for [serializing response](https://github.com/mara-mfa/smservlet/wiki/Response-Serialization). The method returns string representation of the object.

* **public <T> T deserialize(String str, Class<T> type)**  
This method is used for [deserializing request attributes](https://github.com/mara-mfa/smservlet/wiki/Request-parameter-deserialization). The method should return an object of the  provided type.

##### Example:
The following example shows how to implement custom serializer / deserializer. For the sake of simplicity we will use xstream to do the actual job, so if you want to use this serializer, don't forget to reference xstream library in your project.

```java
public class XmlSerializer implements Serializer {
  private xstream = new XStream();
  public Object serialize(Object obj) throws MappingProcessorException {
    return xstream.toXML(obj);
  }

  public <T> T deserialize(String str, Class<T> type) {
    return type.cast(xstream.fromXML(xml));
  }

  public String type() {
    return "xml";
  }
}
```
#### Step 2 - registering custom serializer / deserializer to the smservlet
Now when we have custom serializer / deserializer ready, we need to let smservlet know about its existance. The list of available formats is held the mapping processor object which is part of every smservlet. To add custom format, we need to run the following, preferably in the init() method of the servlet:
```java
mappingProcessor.registerSerializer(new XmlSerializer());
```
Now we should be able to use our own serializer / deserializer as seen in the following example:
```java
public class ExampleServlet extends SelfMappedServlet {
  @Override
  public void init() throws ServletException {
    super.init();
    mappingProcessor.registerSerializer(new XmlSerializer());
  }

  @RequestMapping(value="data/getUser/{id}", responseFormat="xml")
  public Object getUser(@PathVariable("id") String id) {
    User user = getUserFromSomewhere(id);
    return user;
  }
}
```
