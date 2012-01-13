[Enhancer](Enhancer) will be able to generate various types of audit columns that are maintained automatically and cannot be altered by the session user.

- Created By User
- Created Timestamp
- Created By IP Address
- Modified By User
- Modified Timestamp
- Modified By IP Address

The *Created* columns will be set automatically on INSERT, and will be set to the OLD value on an update so they cannot be altered by the session user.

The *Modified * columns will be set automatically on INSERT and UPDATE so they cannot be set by the session user.

The *User* columns will use a function to get the name of the user to insert. By default this function will return *SESSION_USER*, but the developer can override this function (or use a different function) as required; for example to return the user's application login for a web application that uses the a single database user to connect to the database.

The *IP Address* columns will use a function to get the IP Address to insert. By default this function will return *inet_client_addr()*, but the developer can override this function (or use a different function) as required; for example to return the end users' IP address as reported by the web server for a web application behind a reverse proxy.