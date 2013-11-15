Response handler can be set on both class and method levels as seen in the following examples:
#### Example 1 - class level
```java
@SelfMapped(responseHandler=CustomResponseHandler.class)
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping("data/doSomething")
  public Object doSomething() {
     ...
  }

}
```
#### Example 2 - method level
```java
@SelfMapped
public class ExampleServlet extends SelfMappedServlet {
  @RequestMapping(value="data/doSomething", responseHandler=CustomResponseHandler.class)
  public Object doSomething() {
     ...
  }
}
```
