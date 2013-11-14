#### Throwing Exceptions
If there is an exception thrown anywhere during the execution of the annotated method, smservlet creates a special object called MappingProcessorError. This object contains both message as well as details about the exception. This object is then serialized using the standard serialization settings. At the end, smservlet calls Response Handler's fault method, providing both serialized and unserialized info about the exception. (details how to implement custom response handler are [described here](https://github.com/mara-mfa/smservlet/wiki/Response-Handling)). If there is no custom handler specified, the HTTP Response Code returned by the default handler is always 500 - Internal Server Error.

However, there is an easier way to tell smservlet to return different HTTP Response code different from #200. For example, sometimes we want to return 403 (Forbidden) or 404 (Not found). In order to do this, you must throw MappingProcessorException. One of the constructor parameters is an Enum MappingProcessorExceptionType. See the type paired with the HTTP respose code below:
* MappingProcessorExceptionType.UNAUTHORIZED = 401
* MappingProcessorExceptionType.NOT_FOUND = 404

The following examples shows how to return HTTP 404 error:
```java
@RequestMapping("data/doSomething")
public Object doSomething() {
   throw new MappingProcessorException(MappingProcessorExceptionType.NOT_FOUND, "Damn, can't find it");
}
```

