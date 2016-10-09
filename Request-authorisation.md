*Note: this functionality is implemented from version 1.2.3*

Similarly to the [response handling](Response-Handling), smservlet offers a simple mechanism by which the requests can be protected. This is done by so called security handlers. If no security handler is defined, the path is considered to be accessible by anonymous user (no security required).

The security handlers can be specified in both `@SelfMapped` (on the servlet level) and `@RequestMapping` (on the method level) annotations by providing `securityHandler` property. 

If `securityHandler` is specified both on the servlet and method levels, the method (specified in @RequestMapping takes precedence)

## Custom security handler
To implement custom security handler, you need to create a class which implements `SecurityHandler` interface. 
This interface consists of 2 methods.
* checkAuthentication - the method returns true / false based on whether the authorisation condition has been met
* getUserContext - returns extra information about the user.

The following example checks if the userId parameter is available in the URL and if yes, the request is authorised.

```java
public class ExampleSecurityHandler implements SecurityHandler {
    @Override
    public boolean checkAuthentication(HttpServletRequest httpServletRequest) {
        String userId = (String)httpServletRequest.getParameter("userId");
        return userId != null;
    }

    @Override
    public UserContext getUserContext(HttpServletRequest httpServletRequest) {
        UserContext userContext = new UserContext();
        userContext.setUserId(httpServletRequest.getParameter("userId"));
        userContext.setUserName(httpServletRequest.getParameter("userName"));
        return userContext;
    }
}
```

Once you have implemented your custom security handler, you have to define it either on the SelfMapped servlet level or method level (or both). You simply provide the securityHandler property either to the `@SelfMapped` or `@RequestMapping` annotations. 

####Example 1 - class level
```java
@SelfMapped(securityHandler = ExampleSecurityHandler.class)
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping(value = "data/doSomething", securityHandler = ExampleSecurityHandler.class)
  public Object doSomething() {
     ...
  }
}
```
####Example 2 - method level
```java
@SelfMapped
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping(value="data/doSomething", securityHandler = ExampleSecurityHandler.class)
  public Object doSomething() {
     ...
  }
}
```

If you need to obtain the information about the user (the very same information created by `getUserContext` method in your security handler, add a parameter with type `UserContext` into your method's signature, as seen in the following example:

#### Obtaining user information in the method
```java
@SelfMapped
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping(value="data/doSomething", securityHandler = ExampleSecurityHandler.class)
  public Object doSomething(UserContext userContext) {
     return "We have identified user " + userContext.getUserId() + " called " + userContext.getUserName();
  }
}


```
## Unprotected methods in protected servlet
If you decide to protect the whole servlet (in `@SelfMapped` annotation), but you want a particular methods to be accessible by anonymous, you can achieve this by setting securityHandler property to `AnonymousSecurityHandler` as seen in the following example:

####Example 1 - method with anonymous access in protected servlet
```java
@SelfMapped(securityHandler = ExampleSecurityHandler.class)
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping(value = "data/doSomethingUnprotected", securityHandler = AnonymousSecurityHandler.class)
  public Object doSomething() {
     ...
  }
}
```

