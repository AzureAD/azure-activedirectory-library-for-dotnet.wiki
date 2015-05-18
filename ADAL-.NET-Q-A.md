# The Scope of ADAL 

### Q: What is the main functionality of ADAL? 

A: Acquiring token from a Security Token Service (STS) for a client application. 

### Q: What is ADAL .NET? 

A: ADAL is available for many programming languages and platforms. ADAL .NET is a library which is based on .NET platforms and can be used in any application that supports .NET libraries.  

## Q: What platforms does each version of ADAL .NET support? 

A: ADAL .NET v1 only supports Windows desktop applications. ADAL .NET v2 supports desktop applications, Windows 8 store, Windows Phone 8.1 store, .NET Core CLR and Windows Phone 8.1 Silverlight. ADAL .NET v3 supports all the platforms of v2 except Silverlight. It also supports Xamarin and Xamarin Forms for developing iOS and Android applications. 

## Q: What standard protocols does ADAL follow for token acquisition? 

A: ADAL is implementing a custom version of the OAuth2 protocol. Also, for some specific scenarios, it may internally use other protocols (e.g. WS-Trust). 

## Q: Is ADAL a general library for token acquisition using OAuth2 protocol? 

A: No. ADAL is a client library for Azure Active Directory (AAD) and Active Directory Federation Services (ADFS). There are some custom notions such as “resource” required by ADAL which are considered extensions to the general OAuth2 protocol spec and not supported by other STS’s. 

## Q: What STS’s does each version of ADAL support? 

A: ADAL .NET v1 supports ACS (Access Control Service) and basic functionality of AAD. ADAL .NET v2 and v3 support AAD and ADFS 3.0, but note that ADFS does not offer all the functionality of AAD, so ADAL support for ADFS is currently limited to interactive scenarios for public (native) clients. ADAL also supports federation between AAD and ADFS which enables AAD login for ADFS users and Windows Integrated Authentication (WIA) for AAD via ADFS. 