All theses keys have to be added in `YOUR_APP/conf/application.conf` file.

    key = value

### Servlet 3.x asynchronous timeout in seconds
* Key: `servlet30.asynctimeout`
* Expected value: seconds as integer (a timeout value of zero or less indicates no timeout)
* Default value: `-1`

### Servlet 2.5 synchronous timeout in seconds
* Key: `servlet25.synctimeout`
* Expected value: seconds as integer (a timeout value of zero or less indicates no timeout)
* Default value: `10`