## Build configuration

### Servlet container target version
* Key: `Play2WarKeys.servletVersion`
* Expected value: `String`, in `["2.5", "3.0"]`
* Default value: `3.0`

### Target WAR file name
* Key: `Play2WarKeys.targetName`
* Expected value: `Option[String]`
* Default value: `$projectsName-$projectsVersion.war`

Destination folder cannot be configured (`YOUR_PROJECT/target`).

## Runtime configuration

All theses keys have to be added in `YOUR_APP/conf/application.conf` file.

    key = value

<a name="servlet3xasynctimeout">
### Servlet 3.x asynchronous timeout in milliseconds
* Key: `servlet30.asynctimeout`
* Expected value: milliseconds as integer (a timeout value of zero or less indicates no timeout)
* Default value: `-1`

<a name="servlet25synctimeout">
### Servlet 2.5 synchronous timeout in milliseconds
* Key: `servlet25.synctimeout`
* Expected value: milliseconds as integer (a timeout value of zero or less indicates no timeout)
* Default value: `60` (`10` for P2W >= 0.9)