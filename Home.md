ADAL.NET (Microsoft.IdentityModel.Clients.ActiveDirectory) is an authentication library which enables you to acquire tokens from Azure AD and ADFS, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). ADAL.NET is available on several .NET platforms (Desktop, Universal Windows Platform, Xamarin Android, Xamarin iOS, and .NET Core).  

- [Roadmap](#roadmap)
- [Conceptual Documentation](#conceptual-documentation)
- [FAQ](#faq)

## Roadmap
Innovation now happens in MSAL.NET. See also [MSAL.NET roadmap](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Home#Roadmap)




 Date | Release | Blog post| Main features
------| ------- | ---------| ---------
*Future*   | *ADAL 5.x* | | *Act on community's, partners and customers feedback*, *Migration guide from ADAL to MSAL 3.x*
 ** | 5.x+ | | [See release details here](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases)
February 14th 2020 | ADAL 5.2.7 | see [5.2.7 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.7) | [Release notes](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.7) for details
January 16th 2020 | ADAL 5.2.6 | see [5.2.6 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.6) | [Release notes](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.6) for details
December 12th 2019 | ADAL 5.2.5 | see [5.2.5 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.5) | [Release notes](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.5) for details
November 6th 2019 | ADAL 5.2.4 | See [5.2.4 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.4) | Improvements to iOS 13 with broker support)
October 14th 2019 | ADAL 5.2.3 | See [5.2.3 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.2.3) | Bug fixes for [1666](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1666)
August 8th 2019 | ADAL 5.1.1 | See [5.1.1 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.1.1) | Bug fixes for [1627](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1627), [1622](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1622), and [1636](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/pull/1636)
June 13th 2019 | ADAL 5.1.0 | See [5.1.0 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.1.0) | Bug fixes for [1606](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1606), [1604](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1604), [1610](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1610), and [1599](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1599).
May 3rd 2019 | ADAL 5.0.5 | See [5.0.5 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.0.5) | Bug fix [for documentation - 1593](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1593)
Apr 19th 2019 | ADAL 5.03-preview | See [5.0.3-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/5.0.3-preview) | Bug fix [1580](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1580) - enabling sso in UWP and [1575](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1575) to propagate custom Httpclient exceptions.
Apr 4th 2019 | ADAL 5.0.2-preview | See [5.0.2-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v5.0.2-preview) | Bug fix [1571](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1571) - deadlock with the cache in advanced desktop scenarios
Apr 1st 2019 | ADAL 5.0.1-preview | See [5.0.1-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v5.0.1-preview) | Bug fixes, exception serialization, cancellation for Device Code Flow, Adding and HttpClientFactory parameter to the constructor, publication of symbols to the Microsoft symbol Server
Mar 7th 2019   | ADAL 5.0.0-preview | See [5.0.0-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v5.0.0-preview) | Enhancements includes support for MSALv3 Cache (which is also or will soon be supported by other libraries such as Python and Java) as well as enabling users to bring their own browser as part of the Auth Code retrieval. The [MSAL v3 notes](https://aka.ms/msal-net-3x) talks in more details about these two additions.
Feb 8th 2019   | ADAL 4.5.1 | See [4.5.1 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v4.5.1) and [4.5.0 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v4.5.0) | Bug fixes (Co-existence of ADAL 4 and MSAL 2.6, Xamarin Version update, Http timeout caused NullReferenceException, various updates for Broker scenarios, improved logging)
Nov 20th 2018   | ADAL 4.4.1 | See [4.4.0 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v4.4.0) and [4.4.1 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v4.4.1) | Bug fixes (around the token cache in advanced scenarios, consistency between platforms, and stability in specific scenarios)
Oct 19th 2018   | ADAL 4.3.0 | See [4.3.0 release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v4.3.0) | **General availability of ADAL 4.x** See [Changes in ADAL.NET from 3.x to 4.x](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Changes-adalnet-4.0)
Oct 17th 2018   | ADAL 4.2.0-preview | See [4.2.0-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/ADAL-v4.2.0) | Bug fixes on top of ADAL 4.0, improvement of error messages
Aug 28th, 2018 | ADAL v4.0.0-preview | [Blog post about ADAL.NET 4.0.0-preview and MSAL.NET 2.0.0-preview](adalnet4-0-preview) | Common cache format for ADAL.NET and MSAL.NET so that you can upgrade your applications to MSAL.NET and keep the SSO state. See [Changes in ADAL.NET from 3.x to 4.x](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Changes-adalnet-4.0)
Jun 16th, 2018 | ADAL v3.19.8 | See [releases](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases) | bug fixes, with UWP, .NET Core logs, iOS 11.3 resource leak, PKAuth update, keeping spaces in SAML tokens for better interop with federated IDPs 
Jan 30th, 2018 | ADAL v3.19.1 | [Blog post about ADAL.NET 3.19.4 and MSAL.1.1.2-preview](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/adalnet_3_19#adalnet-3194-and-msal-112-preview-released) | Simplified Azure AD certificate Rollup, fixes SSO issues with brokers, [compliance with GDPR](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Logging-in-ADAL.Net#new-way-of-logging-controlling-pii-adalnet--318) 
October 11th, 2017 | ADAL v3.17.0 | [Adal.NET 3.17 released](https://azure.microsoft.com/en-us/blog/adal-net-3-17-0-released-2/) | Support for conditional access, help customers not using the APIs that don't make sense depending on the platform. Support for PromptBehavior.SelectAccount and full support for certificates on .NET 4.7
July 11th, 2017 | ADAL v3.14.1 | [Adal.NET 3.14.1 released](https://azure.microsoft.com/en-us/blog/adal-net-3-14-1-released/) | Support of ClientAssertionCertificate in .NET Core platform

For previous, or intermediate releases, see [releases](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases). See also [Semantic versioning - API change management](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Semantic-versioning.-API-change-management) to understand changes in ADAL.NET public API and [ADAL release cadence](Adal-release-cadence) to understand when ADAL.NET is released

## Conceptual documentation
### Introduction
1. Why use [ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-supports-multiple-application-architectures-and-multiple-platforms) ? for which application architectures? and which target OS?
1. Pre-requisite: [Register your application](Pre-requisite-Register-your-application-with-Azure-Active-Directory) with Azure Active Directory
1. Instantiate a [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationContext-the-connection-to-Azure-AD): a connection to Azure AD
1. [Acquire a token](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-a-token-return-AuthenticationResult-and-possibly-UserInfo) for a user or the application itself. This returns an [AuthenticationResult](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquring-a-token-return-AuthenticationResult-and-possibly-UserInfo#authenticationresult-properties-in-adalnet) itself providing the [UserInfo](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquring-a-token-return-AuthenticationResult-and-possibly-UserInfo#userinfo) if the token is for a user.
1. [Use an access token](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Using-the-acquired-token-to-call-a-protected-Web-API) to call a protected Web API
1. Follow [best practices for a robust enterprise ready application](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Follow-best-practices-for-a-robust-enterprise-ready-application)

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
  - Acquiring tokens [on behalf of a user](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Service-to-service-calls-on-behalf-of-the-user) (Service to service calls)
  - Acquiring a token for the signed-in user by [authorization code](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-with-authorization-codes-on-web-apps) (in Web Apps)

### Handling exceptions and errors in ADAL.NET
  - [Exception types](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Exceptions-in-ADAL.NET)
  - Best practices on handling ADAL.NET exceptions

### Advanced topics - Enterprise ready applications
1. Special case of applications [using Broker on iOS and Android](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/leveraging-brokers-on-Android-and-iOS) (Xamarin iOS and Android)
1. Implementing a custom [Token Cache serialization](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Token-cache-serialization) (.NET Desktop | .NET Core)
1. Troubleshooting an application using [Logging](Logging-in-ADAL.Net)
1. Users and [User management](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/User-management)

## Samples

Articles of a given topic in the conceptual documentation contains links (at the bottom of the page) to relevant samples for the topic

See also [Azure AD V1.0 samples by scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-code-samples). All the .NET | ASP.NET | .NET Core | ASP.NET Core samples which acquire tokens leverage ADAL.NET

## FAQ
- How ADAL.NET uses a browser for [interactive authentication](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-uses-an-embedded-web-browser)
- [Q&A](ADAL-.NET-Q-&-A)
- [About non_https_redirect_failed Exceptions](Understanding-'non_https_redirect_failed'-AdalServiceException)
- [Which version of ADAL work with Azure Active Directory Seamless Single Sign-On](adal-and-seamless-sso)
