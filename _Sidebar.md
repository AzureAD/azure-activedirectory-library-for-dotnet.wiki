### Getting started with ADAL.NET
- [Home](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki)
- [Why use ADAL.NET?](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-supports-multiple-application-architectures-and-multiple-platforms)
- [Register your app with AAD](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Pre-requisite-Register-your-application-with-Azure-Active-Directory)
- [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationContext-the-connection-to-Azure-AD)
- [Acquiring Tokens](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-a-token-return-AuthenticationResult-and-possibly-UserInfo)
- [Calling a protected API](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Using-the-acquired-token-to-call-a-protected-Web-API)

#### Desktop/Mobile apps

- [Acquiring a token interactively](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows)
  - [PlatformParameters](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#controlling-the-interactivity-with-the-user-with-platformparameters)
- Acquiring tokens silently
  - [Leveraging the token cache](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AcquireTokenSilentAsync-using-a-cached-token)
  - Using [Windows Integrated Authentication](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AcquireTokenSilentAsync-using-Integrated-authentication-on-Windows-(Kerberos))
  - Using [Username/password](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-with-username-and-password)
- Using [Device Code Flow](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Device-profile-for-devices-without-web-browsers)
- Using [Embedded Webview and System Browser in ADAL.NET and MSAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Webviews)

#### Web apps/Web APIs/daemon apps

- With no user
  - [Client credentials](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows)
  - [Client assertion](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#clientassertion-in-adalnet)
- In the name of a user
  - [on behalf of](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Service-to-service-calls-on-behalf-of-the-user) (Service to service calls)
  - by [authorization code](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-with-authorization-codes-on-web-apps) (Web Apps)
- Use [async controller actions](./use-async-controller-actions)

### Advanced topics

- [Exception types](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Exceptions-in-ADAL.NET)
- [using Broker on iOS and Android](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/leveraging-brokers-on-Android-and-iOS)
    - [Brokered auth on iOS 13](Brokered-Auth-on-iOS-13)
- [Logging](Logging-in-ADAL.Net)
- [Token Cache serialization](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Token-cache-serialization)
- [User management](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/User-management)
- [Using ADAL with a proxy](with-proxy)
- [Authentication context in multi-tenant scenarios](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationContext-the-connection-to-Azure-AD#case-when-the-authority-is-not-known-in-advance)
- [Troubleshooting MFA in a WebApp or Web API](./troubleshooting-mfa)
- [Provide your own HttpClient](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Providing-an-HttpClient)
- [iOS Keychain Access](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/iOS-Keychain-Access)

### News

- [ADAL 4.3 GA](Changes-adalnet-4.0) **New**
- [Releases](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases)
- [iOS12 Security Advisory](https://github.com/AzureAd/azure-activedirectory-library-for-dotnet/wiki/iOS12)

### Contribute

- [Overview](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Contributing-overview)
- [ADAL.NET Build & Run](ADAL-.NET-Build-&-Run)
- [ADAL.NET and MSAL.NET Prerequisites](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Pre-requisites-to-build-ADAL.NET-and-MSAL.NET)
- [Understanding multi-targetting and netstandard](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Understanding-multi-targetting-and-NetStandard)
- [Understanding code sharing](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Sharing-Code)
- [Understanding strong naming](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Strong-Naming)

### FAQ

- [embedded browser](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-uses-an-embedded-web-browser)
- [Q&A](ADAL-.NET-Q-&-A)
- [About non_https_redirect_failed Exceptions](Understanding-'non_https_redirect_failed'-AdalServiceException)

### Other resources

- [ADAL.NET reference documentation](https://docs.microsoft.com/active-directory/adal/microsoft.identitymodel.clients.activedirectory)
- [Azure AD Developer guide](https://aka.ms/aaddev)

### Log messages

- [Cache persistence errors](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/net-cache-persistence-errors)