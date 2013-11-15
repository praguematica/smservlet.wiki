There are two different ways how to handle the attachments.
#### By using annotations
For downloading files, there is an appropriate ResponseHandler called **FileAttachmentHandler** part of the library. In addition to this handler, there is another parameter called **fileName**
Example:
```java
@RequestMapping("data/getUser/{id}", responseHandler=FileAttachmentHandler.class, fileName="user-details.txt", content-type="text/plain")
public Object getUser(@Attribute(value="id") String id) {
   User user = getUserByIdFromSomewhere(id);
   return user;
}
```
#### Programatically
If you need a bit of more control, for example, when you need to generate the filename based on the data, you can achieve this by returning **FileAttachment** object. See the following example:
```java
@RequestMapping("data/getUser/{id}", responseHandler=FileAttachmentHandler.class)
public Object getUser(@Attribute(value="id") String id) {
   User user = getUserByIdFromSomewhere(id);
   byte[] contents = user.getBytes();
   return new FileAttachment("text-plain", "user-details-" + id, contents);
}
```
