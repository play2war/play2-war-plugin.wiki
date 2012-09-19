#FAQ

## Which Play2 HTTP features are available on Servlet containers ?
See [feature matrix](https://github.com/dlecan/play2-war-plugin/blob/develop/README.md#features).

## Which servlet containers are compatible with the plugin ?
See [server compatibility matrix](https://github.com/dlecan/play2-war-plugin/blob/develop/README.md#server-compatibility).

## How to deploy Play 2.0 applications on JBoss 7 @Cloudbees ? <a name="jboss7-deployment-at-cloudbees">

After each deployment of you application, you need to run this :

    bees app:update my-app disableProxyBuffering=true
## How to set POST and GET data to use UTF-8 encoding? <a name="utf-8-encoding">

Add this in your `web.xml` (must be located in `APP_HOME/war/WEB-INF`):

```xml
...
    <filter>
        <filter-name>encodingFilter</filter-name>
        <filter-class>org.apache.catalina.filters.SetCharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>utf-8</param-value>
        </init-param>
        <async-supported>true</async-supported>
    </filter>

    <filter-mapping>
      <filter-name>encodingFilter</filter-name>
      <url-pattern>/*</url-pattern>
    </filter-mapping>
...
```