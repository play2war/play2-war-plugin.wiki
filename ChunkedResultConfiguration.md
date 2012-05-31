# Application server configuration for Play ChunkedResult

## Tomcat 7
By default, Tomcat HTTP 1.1 connector doesn't work well with Play CunkedResult. Connection between browser and server is lost after 30-40 seconds :(

So you need to use the ``org.apache.coyote.http11.Http11NioProtocol`` connector in order to use Play ChunkedResult

In ``conf/server.xml``, configure the following instructions:
```xml
...
<Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol" .../>
...
```
APR connector has not been tested.

## Jetty 8
It doesn't work well.
Connection between browser and server is lost after 60-70 seconds.

## JBoss 7.0.x and 7.x
It doesn't work well, neither with standard HTTP 1.1 connector nor with APR connector.
Connection between browser and server is lost after 60-70 seconds.

## Other servlet containers

Testers needed :)