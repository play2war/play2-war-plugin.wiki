# Changelog
## v0.5 (not released yet)
### Core
* Debug logs of HTTP headers has been improved
* Multi-part forms now work with Java too (already work with Scala)

### Plugin
* `war` task as now an alias of standard `package` task. You can now build your war file with standard `play package`
* Fat WAR: thanks to a better dependency configuration, WAR files are now half as big as before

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