Providing a custom format for serialization and deserialization consists of two steps
#### Implementing serializer / deserializer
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
This method is used for **serializing response**. The method returns string representation of the object.

* **public <T> T deserialize(String str, Class<T> type)**  
This method is used for **deserializing request attribute**. The method should return an object of the  provided type.


#### Registering custom serializer / deserializer to the smservlet
