*Note: this functionality is implemented from version 1.2.3*

Similarly to the [response handling](Response-Handling), smservlet offers a simple mechanism by which the requests can be protected. This is done by so called security handlers. If no security handler is defined, the path is considered to be accessible by anonymous user (no security required).

The security handlers can be specified in both `@SelfMapped` (on the servlet level) and `@RequestMapping` (on the method level) annotations by providing `securityHandler` property. 

If `securityHandler` is specified both on the servlet and method levels, the method (specified in @RequestMapping takes precedence)