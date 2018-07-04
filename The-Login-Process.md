# Outline
1. Client posts username and password to /accounts/login/
2. Server replies with either a 400 or 200.
3. If it is 400 then the user has incorrectly entered their details.
4. If it is 200 then an authentication key will have been returned by the path content-->auth in the JSON object.
5. Every time the user then interacts with the API, they pass this authentication key in the HTTP header 'Authorization' and the server certifies that the user is meant to be connected to the server.

# Implementations
## JavaScript Implementation
First, include both the login.js and jquery-3.2.1.min.js in the web page by referencing them in the head section with script tags.

Then, call the function 'performLogin(username, password, base, callback)'. The breakdown of the parameters is below:

Parameter | Type | Description
----------|------|------------
username | String | Set by the user
password | String | Set by the user
base | String | By default, make this equal to 'http://localhost/sixthserver/api'
callback | Function | This is where the program actually begins once the login process is complete

The callback is necessary because the login runs parallel to the rest of the code. The performLogin function will by default halt this until the login is complete. It simply needs to be a function that will begin once the login is finished.

After 2 seconds of attempting to connect, the connection will timeout. Either an additional callback can be used or this can be ignored for now.