**Play framework 2.0.x applications must be deployed at root context.**
Deployment in a subcontext is a known limitation which is fixed for Play 2.1 (still in development).

## Subcontext deployment



## Root context deployment

The proper way to deploy at root context is to include a configuration file into the WAR file to indicate to your application server where to deploy the application. Please refer to your application server documentation.

But you can also deploy at root context without extra configuration files.

### Tomcat 7, Jetty 8/9

Rename the generated war *ROOT.war* before deployment.

### JBoss 7.0.x

In ``standalone/configuration/standalone.xml``, comment the ``subsystem`` named ``urn:jboss:domain:pojo:1.0``.

Then follow explanations for JBoss 7.1.x below.

### JBoss 7.1.x

First, disable default welcome page in ``standalone/configuration/standalone.xml`` by changing ``enable-welcome-root="true"`` to ``enable-welcome-root="false"``:

```xml
<subsystem xmlns="urn:jboss:domain:web:1.0" default-virtual-server="default-host">
  <connector name="http" scheme="http" protocol="HTTP/1.1" socket-binding="http"/>
  <virtual-server name="default-host" enable-welcome-root="true">
    <alias name="localhost" />
    <alias name="example.com" />
  </virtual-server>
</subsystem>
```

Then rename the generated war *ROOT.war* before deployment.

### Upload or deploy your WAR file

Upload or deploy your WAR file to your favorite Application Server if compatible (see <a href="#server-compatibility">Compatibility matrix above</a>).

### WAR publishing (Artifactory, Nexus, ...)

Play2war follows SBT rules, so built WAR can be published in a standard way (see [SBT Publish](https://github.com/harrah/xsbt/wiki/Publishing)).

### Next step

Read the [FAQ](FAQ).