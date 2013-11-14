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
This method is used for serializing response. The method returns string representation of the object.

* **public <T> T deserialize(String str, Class<T> type)**  
This method is used for deserializing request attribute. The method should return an object of the  provided type.

##### Example:
The following example shows how to implement custom serializer / deserializer. For the sake of simplicity we will use xstream to do the actual job, so if you want to use this serializer, don't forget to reference xstream library in your project.

```java
public class SerializerJsonImpl implements Serializer {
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

#### Step 2 - Registering custom serializer / deserializer to the smservlet