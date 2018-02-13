On Android and iOS, brokers enable:
- SSO
- Device identification (by accessing the device certificate which was created on the device when it was workplace joint)
- Application identification verification (is it really outlook which calls me). The way it works is when an application calls the broker, it passes its redirect url, and the broker verifies it: 
	- On iOS, the redirect URL is for instance ``ms-word://com.msft.com``, the broker parses and gets the appId (after the //) and verifies it's the same as the appId of the calling app, which it knows (by the OS)
	- On Android the redirect URLs have the following shape ``msauth://com.msft.word/<base64URL encoded hash>``. 

To enable one of these features, the application developers need to set the ``UseBroker`` Boolean to true in the platform parameters. They also need to implement a delegate to react to the broker calling back the application as described in [Platform parameters properties specific to brokers on Android and iOS](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#property-specific-to-mobile-platforms-relative-to-the-brokers)