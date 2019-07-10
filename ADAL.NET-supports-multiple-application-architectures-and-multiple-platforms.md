## Scope of ADAL.NET
### Why use ADAL.NET ?
ADAL.NET V3 ([Active Directory Authentication Library for .NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet)) enables developers of .NET applications to **acquire [tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#security-token) in order to call secured Web APIs**. These Web APIs can be the Microsoft Graph, or 3rd party Web APIs. 

### ADAL.NET Supports multiple application architectures
It supports all the possible application topologies  except the [User-agent based client](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#user-agent-based-client) (which is only supported in JavaScript):
- [native client](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#native-client)  (mobile/desktop applications) calling a Web API in the name of the user, 
- daemons/services or [web clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#web-client)  (Web Apps/ Web APIs) calling a Web API in the name of a user, or without a user. 

### ADAL.NET Supports multiple platforms
ADAL.NET supports several platforms:
- .NET Framework,
- [.NET Core](https://www.microsoft.com/net/learn/get-started/windows), 
- [Xamarin](https://www.xamarin.com/) Android, 
- Xamarin iOS,
- [UWP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide), 
- Windows 8.1 (WinRT). The last version of ADAL supporting Windows 8.1 and Windows Phone 8.1 is ADAL 3.19.8. Support for these platform was dropped in ADAL 4.x

> Important

Not all the authentication features are available in all platforms, mostly because:
- they would not make sense in those platforms (for instance iOS and Android applications don't support confidential client flows as these platforms cannot guarantee that application secrets would be safe), 
- or because of limitations of the platform itself (for instance .NET Core does not provide UI, and therefore acquisition of tokens requiring user interaction through a Web browser is not possible in .NET Core). 

Most of the pages in the wiki describe the most complete platform (.NET Framework), but, topic by topic, it also occasionally calls out differences between platforms.

## ADAL.NET is about acquiring tokens, not protecting an API
ADAL.NET is used to acquire tokens. It's not used to protect a Web API. If you are interested in protecting a Web API with Azure AD, you might want to check out:
- [Azure Active Directory with ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/azure-active-directory/). Note that some of these examples present Web Apps which also call a Web API with ADAL.Net
- [Developing ASP.NET Apps with Azure Active Directory](https://docs.microsoft.com/en-us/aspnet/identity/overview/getting-started/developing-aspnet-apps-with-windows-azure-active-directory#create-an-aspnet-application)
- The [IdentityModel extensions for .Net](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet) open source library providing middleware used by ASP.NET and ASP.NET Core to protect APIs

### Protecting the app itself with Intune

Your mobile app (written in Xamarin.iOS or Xamarin.Android) can have app protection policies applied to it, so that it can be [managed by Intune](https://docs.microsoft.com/en-gb/intune/app-sdk) and recognized by Intune as a managed app. The [Intune SDK](https://docs.microsoft.com/en-gb/intune/app-sdk-get-started) is separate from ADAL, and it talks to AAD on its own.

