Welcome to the ADAL.NET wiki!

### Getting started
1. Why use [ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-supports-multiple-application-architectures,-and-multiple-platforms) ? for which application architectures? and which target OS?
1. Pre-requisite: [Register your application](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Pre-requisite:-Register-your-application-with-Azure-Active-Directory) with Azure Active Directory
1. Instantiate a [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationContext:-the-connection-to-Azure-AD): a connection to Azure AD
1. [Acquire a token](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquring-a-token-return-AuthenticationResult-and-possibly-UserInfo) for a user or the application itself. This returns an [AuthenticationResult](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquring-a-token-return-AuthenticationResult-and-possibly-UserInfo#authenticationresult-properties-in-adalnet) itself providing the [UserInfo](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquring-a-token-return-AuthenticationResult-and-possibly-UserInfo#userinfo) if the token is for a user.
1. [Use an access token](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Using-the-acquired-token-to-call-a-protected-Web-API) to call a protected Web API
1. Follow best practices for a robust enterprise ready application

### Details on all the ways to acquire tokens
#### Acquiring tokens in **Public client applications** (Desktop/Mobile apps)
  - [Acquiring Tokens interactively](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows) in public client applications
    - Controlling the interactivity with the user: [PlatformParameters](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#controlling-the-interactivity-with-the-user-with-platformparameters)
      - Properties [common to all platforms](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#properties-or-platformparameters-constructors-parameters-common-to-most-platforms)
      - Property specific to mobile platforms [relative to the brokers](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#property-specific-to-mobile-platforms-relative-to-the-brokers)
      - Properties specific to [iOS to fine grain control the UX](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#properties-of-platformparameter-specific-to-ios-to-fine-grain-control-the-ux)
      - Properties specific to [WinRT and UWP to use Corporate networks](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#properties-of-platformparameter-specific-to-winrt-and-uwp-corporate-network)

  - Acquiring token without user interaction
    - [AcquireTokenSilentAsync using the token cache](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AcquireTokenSilentAsync-using-a-cached-token) (and refreshing silently)
    - AcquireTokenSilentAsync  [using Windows Integrated Authentication on Windows](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AcquireTokenSilentAsync-using-Integrated-authentication-on-Windows-(Kerberos)) (Kerberos)
    - Acquiring a token [with username and password](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-with-username-and-password) (only for .NET Framework, and not recommended)
  - Leverage [Device Code Flow](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Device-profile-for-devices-without-web-browsers) to acquire tokens on devices without a Web browser

#### Acquiring tokens in [Confidential client application flows](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Confidential-client-applications-flows) (Web Apps, Web APIs, daemon apps)
  - Acquiring a token without a user (in the name of the application) with [Client credentials](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows)
    - with [application secret](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#client-credentials-with-application-secret-in-adalnet)
    - with [certificate](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#client-credentials-with-certificate-in-adalnet)
    - Acquiring a token with a [Client assertion](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#clientassertion-in-adalnet)
  - Acquiring tokens [on behalf of a user](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki) (Service to service calls)
  - Acquiring a token for the signed-in user by [authorization code](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-with-authorization-codes-on-web-apps) (in Web Apps)

### Handling exceptions and errors in ADAL.NET
  - [Exception types](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Exceptions-in-ADAL.NET)
  - Best practices on handling ADAL.NET exceptions

### Advanced topics - Enterprise ready applications
1. Special case of applications [using Broker on iOS and Android](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/leveraging-brokers-on-Android-and-iOS) (Xamarin iOS and Android)
1. Implementing a custom [Token Cache serialization](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Token-cache-serialization) (.NET Desktop | .NET Core)
1. Troubleshooting an application using [Logging](Logging-in-ADAL.Net)
1. Users and [User management](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/User-management)

### Samples

### FAQ
- [Q&A](ADAL-.NET-Q-&-A)
- [About non_https_redirect_failed Exceptions](Understanding-'non_https_redirect_failed'-AdalServiceException)
- For interactive authentication, ADAL.NET uses an [embedded browser](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-uses-an-embedded-web-browser)

