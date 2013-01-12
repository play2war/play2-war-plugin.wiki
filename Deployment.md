**Play framework 2.0.x applications must be deployed at root context.**
Deployment in a sub-context is a known limitation which is fixed for Play 2.1 (still in development).

The best way to deploy at root context is to include a configuration file into the WAR file to indicate to your application server where to deploy the application.
But Play2War doesn't support file inclusion yet (see [#4](/dlecan/play2-war-plugin/issues/4)).

## Tomcat 7 : how to deploy at root context ?

Rename the generated war *ROOT.war* before deployment.

## Jetty 8/9 : how to deploy at root context ?

Rename the generated war *ROOT.war* before deployment.

## JBoss 7.0.x

### Extra configuration

If you plan to use Java and EBean persistence model (not JPA), you must add extra configuration below to integrate Play runtime with JBoss VFS (Virtual File Sytem).

In your `APP_HOME/project/Build.scala` file, add:

```scala
val appDependencies = Seq(
  // ... Actual dependencies
  "com.dlecan.reflections" % "jboss7-vfs-integration" % "1.0.3" // add this after your others dependencies
)
```

### How to deploy at root context ?

In ``standalone/configuration/standalone.xml``, comment the ``subsystem`` named ``urn:jboss:domain:pojo:1.0``.

Then follow explanations for JBoss 7.1.x below.

## JBoss 7.1.x : how to deploy at root context ?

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

## Upload or deploy your WAR file

Upload or deploy your WAR file to your favorite Application Server if compatible (see <a href="#server-compatibility">Compatibility matrix above</a>).

## WAR publishing (Artifactory, Nexus, ...)

Play2war follows SBT rules, so built WAR can be published in a standard way (see [SBT Publish](https://github.com/harrah/xsbt/wiki/Publishing)).
## Next step

Read the [FAQ](FAQ).