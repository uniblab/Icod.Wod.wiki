An enumeration of two distinct values, specifying how the SalesForce client should perform login operations.

== Values ==
; RefreshToken
: The OAuth 2.0 refresh token flow renews access tokens issued by the OAuth 2.0 web server flow or the OAuth 2.0 user-agent flow.
; Password
: The username-password flow generates access tokens as Salesforce Session IDs that can’t be introspected. This flow doesn’t support scopes or refresh tokens. Salesforce communities don’t support the OAuth 2.0 username-password flow.


== See Also ==
* [[Icod.Wod.SalesForce.Credential]]
* [https://help.salesforce.com/articleView?id=remoteaccess_oauth_refresh_token_flow.htm&type=5]
* [https://help.salesforce.com/articleView?id=remoteaccess_oauth_username_password_flow.htm&type=5]