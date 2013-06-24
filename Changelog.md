# Changelog

## v1.0
### Core
* Enhancements
 * Allow to filter out dependencies from WAR ([#159](/dlecan/play2-war-plugin/issues/159))
 * Servlet 2.5: throw an exception on lock timeout ([#152](/dlecan/play2-war-plugin/issues/152))
 * Servlet 2.5: lock timeout is now 60s (as for Servlet 3.0) ([#151](/dlecan/play2-war-plugin/issues/151))
 * Sub-context deployment: [`application.context` is now optional](https://github.com/dlecan/play2-war-plugin/wiki/Deployment) ([#145](/dlecan/play2-war-plugin/issues/145))

* Bugs
 * Servlet 2.5: deadlock fix ([#147](/dlecan/play2-war-plugin/issues/147))

### Plugin
* Enhancements
 * Jar-exploded mode: main project's artifact can be exploded into `WEB-INF/classes` ([#150](/dlecan/play2-war-plugin/issues/150))
 * Allow to disable warning when a `web.xml` file is found in Servlet 3.0 context ([#66](/dlecan/play2-war-plugin/issues/66))

## v0.9
* Play2War is compatible with Play 2.1.0
* Play2War is compatible with Play 2.1.1
* Play2War is compatible with Java 7 only on Java 7-compliant application servers (eg.: Jetty 9)

### Core
 * Bugs
  * Java actions can be executed concurrently ([#136](/dlecan/play2-war-plugin/issues/136))
  * Flash cookie is removed after next request ([#139](/dlecan/play2-war-plugin/issues/139))
  * Fix sometimes upload hangs ([#141](/dlecan/play2-war-plugin/issues/141))

### Plugin
 * Enhancements
  * War file name can be overriden and configured ([#134](/dlecan/play2-war-plugin/issues/134))

## v0.9-RC2
* Play2War is available on [Maven Central](http://search.maven.org/#search|ga|1|com.github.play2war)
* Play2War is compatible with Play 2.1-RC2 ([#122](/dlecan/play2-war-plugin/issues/122))

### Core
 * Bugs
  * Fix logging issue on JBoss 7 ([#101](/dlecan/play2-war-plugin/issues/101))

## v0.9-RC1
* Play2War is compatible with Play 2.1-RC1 ([#106](/dlecan/play2-war-plugin/issues/106))

### Core
 * Enhancements
  * By default, hidden files and folders located in `MY_PROJECT/war` are now also embedded in WAR package ([#114](/dlecan/play2-war-plugin/issues/114))
  * Play2War is now compatible with Play 2.1-RC1 ([#106](/dlecan/play2-war-plugin/issues/106))
  * Play 2.0.x and 2.1.x can now run on Jetty 9 (tested with Jetty 9.0-M2) ([#94](/dlecan/play2-war-plugin/issues/94))

## v0.8.1
### Core
 * Enhancements
  * Servlet 2.5 synctimeout value is now a configuration parameter ([#103](/dlecan/play2-war-plugin/issues/103))
  * Query strings are now extracted from `HttpServletRequest#getQueryString()` instead of `HttpServletRequest#getParameterMap()` to be more compliant with Servlet specification (`getParameterMap` and `getInputstream` shouldn't be used together) ([#104](/dlecan/play2-war-plugin/issues/104))

## v0.8
### Core
 * Enhancements
  * Servlet 3.0 asynctimeout value is now a configuration parameter ([#81](/dlecan/play2-war-plugin/issues/81))
  * Timeout and error events with async servlet requests are now catched ([#82](/dlecan/play2-war-plugin/issues/82))
  * Conflict between Play logger and JBoss is now fixed ([#54](/dlecan/play2-war-plugin/issues/54))
 * Bugs
  * Ebean now works with more than one model class on JBoss 7 ([#86](/dlecan/play2-war-plugin/issues/86))

### Plugin
 * Bugs
  * [Servlet 2.5] `web.xml` namespace declaration was wrong ([#97](/dlecan/play2-war-plugin/issues/97))

## v0.7.4
### Core
 * Bugs
  * Enumerator/iteratee are now stopped when client connection is lost (timeout, exception, ...) ([#89](/dlecan/play2-war-plugin/issues/89))

## v0.7.3
### Core
 * Bugs
  * [Because of Tomcat APR bug](http://serverfault.com/questions/419529/tomcat-asynctimeout-and-apr-connector), fix aynctimeout to infinite ([#75](/dlecan/play2-war-plugin/issues/75))

## v0.7.2
### Core
 * Enhancements and bug fixes from Play HTTP core have been reported (mainly "remote address support ") ([#77](/dlecan/play2-war-plugin/issues/77))
 * Bugs
  * Fix regression introduced with [#72](/dlecan/play2-war-plugin/issues/72) ([#78](/dlecan/play2-war-plugin/issues/78))
  * Fix OutOfMemoryError with big file uploads and timeout limit ([#75](/dlecan/play2-war-plugin/issues/75))

## v0.7.1
### Core
 * Bugs
   * Uri should include query string, thanks to [@takezoe](/takezoe) ([#72](/dlecan/play2-war-plugin/issues/72))

### Plugin
 * Enhancements
   * Allow custom manifest in war/ subdirectory, thanks to [@samspycher](/samspycher) ([#71](/dlecan/play2-war-plugin/issues/71))

## v0.7
### Core
* Enhancements
  * Allow deployment on servlet 2.5 containers, thanks to [@takezoe](/takezoe) ([#1](/dlecan/play2-war-plugin/issues/1))

### Plugin
* Enhancements
  * Allow deployment on servlet 2.5 containers, thanks to [@takezoe](/takezoe) ([#1](/dlecan/play2-war-plugin/issues/1), [#4](/dlecan/play2-war-plugin/issues/4) and [#5](/dlecan/play2-war-plugin/issues/5))

## v0.6
### Core
* Enhancements
  * Upgrade to Play 2.0.2 ([#56](/dlecan/play2-war-plugin/issues/56))

### Plugin
* Enhancements
  * upgrade to Play 2.0.2 ([#56](/dlecan/play2-war-plugin/issues/56))

## v0.5
### Core
* Bugs
  * Multi-part forms now work with Java too (already work with Scala) ([#49](/dlecan/play2-war-plugin/issues/49))
* Enhancements
  * Debug logs of HTTP headers have been improved ([#50](/dlecan/play2-war-plugin/issues/50))

### Plugin
* Bugs
  * Thanks to a better dependency configuration, WAR files are now half as big as before ([#48](/dlecan/play2-war-plugin/issues/48))
* Enhancements
  * `war` task as now an alias of standard `package` task. You can now build your war file with standard `play package` command ([#44](/dlecan/play2-war-plugin/issues/44))
  * WAR file can now be published with `play publish-local` or `play publish` ([#53](/dlecan/play2-war-plugin/issues/53))
  * Artifact names in WAR file now follow Maven standard layout: `groupId.artifactId-version[-classifier].extension`.

## v0.4
### Core
* Play ChunkedResult are now handled. See [demo](http://servlet30.play-war.cloudbees.net/).

AsyncContext timeout has been disabled (set to -1) to allow ChunkedResult use.

* Improvements with Play SimpleResult
* Integration tests are now running on Tomcat 7 and Jetty 8
### Plugin

## v0.3.2
### Plugin
* Duplicated entries in WAR file

## v0.3.1
### Plugin
* Now compatiblity with Play 2.0.1