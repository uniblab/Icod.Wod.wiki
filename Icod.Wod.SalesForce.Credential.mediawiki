This class supports extending and overriding $/configuration/icod.wod.sfCredentials values in the app/web.config.

== Properties ==
=== Name ===
Uniquely identifies the credential in the job.
=== ClientId ===
Uniquely identifies the SalesForce instance in the SalesForce cloud.
=== LoginMode ===
A [[Icod.Wod.SalesForce.LoginMode]] value, specifying how the SalesForce operations should login when accessing that instance.  The default value is <code>RefreshToken</code>.
=== ClientSecret ===
The secret used when using <code>Icod.Wod.SalesForce.LoginMode.Password</code> authentication.
=== Username ===
The username used when using <code>Icod.Wod.SalesForce.LoginMode.Password</code> authentication.
=== Password ===
The password used when using <code>Icod.Wod.SalesForce.LoginMode.Password</code> authentication.
=== SecurityToken ===
The security token used when using <code>Icod.Wod.SalesForce.LoginMode.Password</code> authentication.
=== Scheme ===
The Uri scheme to use when communicating with the SalesForce cloud.  The default value is <code>https</code>.
=== Host ===
The host to use for initial login.  Development and testing would usually specify <code>test.salesforce.com</code> whereas production would typically specify <code>login.salesforce.com</code>.
=== Port ===
The number of the port to use.  The default value is <code>-1</code>, which instructs the client to use the default port for the specified Schema.
=== Path ===
The path of the login service, which is typically <code>services/oauth2/token</code>.
=== CallbackUrl ===
The url of the login callback.
=== RefreshToken ===
The refresh token value.

== See Also ==
* [[Icod.Wod.ConnectionStringEntry]]
* [[Icod.Wod.SalesForce.LoginMode]]
* [https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/quickstart_oauth.htm]