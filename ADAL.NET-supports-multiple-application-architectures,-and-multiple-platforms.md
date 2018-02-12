ADAL.NET V3 ([Active Directory Authentication Library for .NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet)) enables developers of .NET applications to **acquire [tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#security-token) in order to call secured Web APIs**. These Web APIs can be the Microsoft Graph, or 3rd party Web APIs. It supports all the possible application topologies  except the *User-agent based client* (which is only supported in JavaScript):
- [native client](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#native-client)  (mobile/desktop) calling a Web API in the name of the user, 
- daemons/services or [web clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#web-client)  (Web Apps/API) calling a Web API in the name of a user, or without a user. 

ADAL.NET supports several platforms (.NET Framework, [.NET Core](https://www.microsoft.com/net/learn/get-started/windows), [Xamarin](https://www.xamarin.com/) Android, Xamarin iOS, [UWP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide), WinRT). 

> Important

Not all the authentication features are available in all platforms, mostly because:
- they would not make sense in those platforms (for instance iOS and Android applications don't support confidential client flows as these platforms cannot guarantee that applications secrets would be safe), 
- or because of limitations of the platform itself (for instance .NET Core does not provide UI, and therefore acquisition of tokens requiring user interaction through a Web browser is not possible in .NET Core). 

Most of the pages in the wiki are about the most complete platform (.NET Framework), but, topic by topic, it also occasionally calls out differences between platforms.