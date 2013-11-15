Response handler can be set on both class and method levels as seen in the following examples:
##### Example 1 - class level
```java
@SelfMapped(responseHandler=DefaultHandler.class)
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping("data/doSomething")
  public Object doSomething() {
     ...
  }
}
```
##### Example 2 - method level
```java
@SelfMapped
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping(value="data/doSomething", responseHandler=DefaultHandler.class)
  public Object doSomething() {
     ...
  }
}
```
#### Available response handlers
There are already included some of the most frequent types of response handlers.
* **DefaultHandler**  
This handler is used in most of the standard cases. It simply sends the serialized result to the output stream.
* **FileAttachmentHandler**  
This handler is used when there is a need to download the result as an attachment. This handler is a little different as it uses a few more extra properties from the annotation. It also not intened to be used on the class level because there are no properties like fileName in the @SelfMapped annotation. However, if you don't need to specify the filename using annotation, you still can use it and generate the filename on fly. See [File Downloading](File-Downloading) for more details.

#### Implementation of custom Response Handler
To implement custom response handling, the interface `com.dvwsolutions.urlmapping.handlers.ResponseHandler` must be implemented. The interface contains the following two methods
```java 
public void result(HttpServletResponse response, Object result, RequestMapping requestMapping)
```
and
```java
public void fault(HttpServletResponse response, Object errContents, MappingProcessorError err)
```

where
* **HttpServletResponse response**  
Standard HttpServletResponse object provided by the servlet. In most cases, the output stream provided by this object is used print out the results.

* **Object result**  
Object containing the result returned by the mapped methods. If there was a format set, the data are coming in already serialized.

* **RequestMapping requestMapping**  
Object which represents the annotation [@RequestMapping](https://github.com/mara-mfa/smservlet/wiki/2.-Request-Mapping). You can access the properties set by this annotation.

* **Object errContents**  
This object usually contains the error message thrown by an exception.

* **MappingProcessorError err**  
This object contains details of the error. It has two properties.  
String message - error message  
Throwable throwable - details of an exception

##### Example of custom ResponseHandler
To illustrate the possibilities of the custom handler, see the source code of the default response handler contained in the library.  

```java
public class CustomResponseHandler implements ResponseHandler {
  public void fault(HttpServletResponse response, Object errContents, MappingProcessorError err) {
    try {
      response.setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
      response.getWriter().println(errContents);
    } catch (IOException e1) {
      e1.printStackTrace();
    }
  }

  public void result(HttpServletResponse response, Object result, RequestMapping requestMapping) throws MappingProcessorException {
    try {
      response.setContentType(requestMapping.contentType());
      response.getWriter().print(result);
    } catch (IOException e) {
      e.printStackTrace();
    }
  }
}
```

```java
public class CustomResponseHandler implements ResponseHandler {
  public void fault(HttpServletResponse response, Object errContents, MappingProcessorError err) {
    try {
      response.setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
      response.getWriter().println(errContents);
    } catch (IOException e1) {
      e1.printStackTrace();
    }
  }

  public void result(HttpServletResponse response, Object result, RequestMapping requestMapping) throws MappingProcessorException {
    try {
      response.setContentType(requestMapping.contentType());
      response.getWriter().print(result);
    } catch (IOException e) {
      e.printStackTrace();
    }
  }
}
```