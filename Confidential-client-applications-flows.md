Confidential client applications have specific flows to acquire tokens:
- Acquire token for the application itself (client credential), and not for a user.
- In the case of Web Apps or Web APIs calling another Web API in the name of the user, using the On Behalf Of flow (and still identifying the application itself with client credentials) to acquire a token based on some User assertion (SAML for instance, or a JWT token)
- For Web apps, acquire tokens by authorization code after getting the authorization request URL.