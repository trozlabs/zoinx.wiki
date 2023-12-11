Zoinx security is role based tooled from OAuth standards. The default OAuth is via Azure and has needed environment variables in place making it simple to implement. We will add needed OAuth providers as they are requested.

Security is enabled and applied via middleware before the request makes it to the endpoint controller.

Most systems need another way to execute special command but also admin capabilities if the OAuth provider is down. This is where basic local authentication is available.

<a name="oauth"></a>
### OAuth
Gatekeeper is the internal Zoinx class that enables OAuth to be enabled and applied. When a JWT is verified by the issuer, the application caches verified credentials and set to expire by the time-to-live (ttl) from the provider.

Zoinx application will not auto refresh tokens. It is the client's responsibility to send valid tokens and Zoinx will enforce.

<a name="basic"></a>
### Basic Auth
When using the npx installer, it will ask for a username and password to automatically create the login and assign the username as a Route Role. Basic Auth is not cached and will only work for a single request. This means the name and password has to be sent as a basic auth header each time which in turn slows down the response time.

It is possible to have multiple local accounts but the fewer, the better. To create a local account after the project is up and running. Run the ZoinxCli and then execute the following command.
```bash
create local acct --{"username":"yourSpecialUser", "password":"12345678"}
```
When creating a local account in this manner, password rules are not enforced. Using the above password, while foolish and not recommended, is possible.
