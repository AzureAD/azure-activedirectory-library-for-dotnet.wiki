Welcome to the ADAL.NET wiki!

### Getting started
- Why use [ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-supports-multiple-application-architectures,-and-multiple-platforms) ? for which application architectures, target OS?
- Pre-requisite: [Register your application](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Pre-requisite:-Register-your-application-with-Azure-Active-Directory) with Azure Active Directory
- Instantiate a [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationContext:-the-connection-to-Azure-AD): a connection to Azure AD
- What you get [AuthenticationResult](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationResult-and-UserInfo) and [UserInfo](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationResult-and-UserInfo#userinfo)
- [Use an acquired token](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Using-the-acquired-token-to-call-a-protected-Web-API) to call a protected Web API
- Acquiring tokens in **Public client applications** (Desktop/Mobile apps)
  - [Acquiring Tokens interactively](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows) in public client application flow
    - Controlling the interactivity with the user with [PlatformParameters](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#controlling-the-interactivity-with-the-user-with-platformparameters)
      - [Properties common to all platforms](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#properties-or-platformparameters-constructors-parameters-common-to-most-platforms)
      - [Property specific to mobile platforms relative to the brokers](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#property-specific-to-mobile-platforms-relative-to-the-brokers)
      - [Properties specific to iOS to fine grain control the UX](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#properties-of-platformparameter-specific-to-ios-to-fine-grain-control-the-ux)
      - [Properties specific to WinRT and UWP (Corporate network)](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#properties-of-platformparameter-specific-to-winrt-and-uwp-corporate-network)
  - Web Browser in ADAL.NET
  - AcquireTokenSilentAsync using the cache (and refreshing silently)
  - AcquireTokenSilentAsync using Windows Integrated Authentication on Windows (Kerberos)
  - [Device Code Flow](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Device-profile-for-devices-without-web-browsers) for devices without a Web browser
  - Acquiring a token with username and password (not recommended)

- Acquiring tokens in **[Confidential client application flows](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Confidential-client-applications-flows)** (Web Apps, Web APIs, daemon apps)
  - [Client credentials](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows)
    - [with application secret](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#client-credentials-with-application-secret-in-adalnet)
    - [with certificate](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#client-credentials-with-certificate-in-adalnet)
  - [Client assertion](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#clientassertion-in-adalnet)
  - Getting tokens on behalf of a user (Service to service calls)
  - Getting tokens by authorization code (Web Sites)

- Exceptions in ADAL.NET

### Advanced topcs
- Applications using Broker on iOS and Android (Xamarin)
- Token Cache serialization (.NET Desktop | .NET Core)
- [Logging in ADAL.NET](Logging-in-ADAL.Net)
- Users and Users management
- Telemetry

### Samples

### FAQ
- [Q&A](ADAL-.NET-Q-&-A)
- [About non_https_redirect_failed Exceptions](Understanding-'non_https_redirect_failed'-AdalServiceException)

