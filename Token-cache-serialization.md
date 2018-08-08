### ADAL.NET provides the token cache serialization on most platforms

It's relatively expensive to get an access token, because it requires an HTTP request to the token endpoint. Therefore, it's good to cache tokens whenever possible. ADAL.NET provides a default implementation for public client applications, in most platforms. It does not provide a default implementation for Web App / Web APIs, and for desktop applications.

#### Token cache serialization is provided by default on UWP, Xamarin.iOS and Xamarin.Android
In ADAL.NET a token cache is provided by default. The serialization is provided by default by the ADAL for a certain number of platforms where a secure storage is available for a user as part of the platform. This is the case of UWP, Xamarin.iOS and Xamarin.Android.

##### On iOS you need to enable KeyChain Groups

On iOS, you will need to enable keychain groups in the `Entitlements.plist` file to the custom entitlements, in order for tokens to be persisted in the key chain.

Also, ensure the iOS bundle identifier matches the keyvault entitlement. When signing a certificate, make sure XCode uses the same Apple Id.

You might need to include the app identifier prefix in the key chain groups in `Entitlements.plist`. The app identifier prefix is created when you register an application with Apple and have a profile created with them.

![app identifier prefix screenshot](app-identifier-prefix.png)

##### Enable token cache sharing across iOS applications

#### A custom serialization is needed on .NET Framework and .NET Core
In the case of .NET Framework and .NET core, libraries also provide a default cache but this only lasts for the duration of the application. To understand why, remember that ADAL .NET desktop/core applications can be Web applications or Web API, which might use some specific caches mechanisms like databases, a Redis cache, etc .... To have a persistent token cache application in .NET Desktop or Core developers need to customize the serialization. The way to do it is different for public client applications and confidential client applications.

### Custom token cache serialization in ADAL.NET public client applications
The types participating in the Token cache customization in ADAL.NET are:
- ``TokenCache``
- ``TokenCache.TokenCacheNotification`` and ``TokenCacheNotificationArgs`` which are a delegate (and its associated event arg) that represents the signature of methods which will react to cache events (``AfterAccess``, ``BeforeAccess``, and ``BeforeWrite``)
- ``TokenCacheItem`` which represents the information about items in the token cache.

![image](https://user-images.githubusercontent.com/13203188/36143735-35f8aee0-10ac-11e8-8abc-1d73e9bdfdf1.png)

When application developers using ADAL.NET want to implement a custom serialization, they will inherit from ``TokenCache`` and set at least the ``BeforeAccess`` (to deserialize the cache from its persistent storage) and ``AfterAccess`` (to serialize the cache to its persistent storage)
Below is an example of a secure implementation of cache serialization for a desktop public client application

```CSharp
using Microsoft.IdentityModel.Clients.ActiveDirectory;
using System.IO;
using System.Security.Cryptography;

// Please install the nuget package System.Security.Cryptography.ProtectedData
namespace cache.example
{
    // This is a simple persistent cache implementation for a desktop application.
    // It uses DPAPI for storing tokens in a local file.
    class EncryptedFileCache : TokenCache
    {
        private static readonly object fileLock = new object();
        private string cacheFilePath;

        // Initializes the cache against a local file.
        // If the file is already present, it loads its content in the ADAL cache
        public EncryptedFileCache(string filePath = @".\TokenCache.dat")
        {
            cacheFilePath = filePath;
            this.AfterAccess = AfterAccessNotification;
            this.BeforeAccess = BeforeAccessNotification;
            lock (fileLock)
            {
                this.Deserialize(File.Exists(cacheFilePath) ?
                     ProtectedData.Unprotect(File.ReadAllBytes(cacheFilePath), null,
                                             DataProtectionScope.CurrentUser)
                                                            : null);
            }
        }

        // Empties the persistent store.
        public override void Clear()
        {
            base.Clear();
            File.Delete(cacheFilePath);
        }

        // Triggered right before ADAL needs to access the cache.
        // Reload the cache from the persistent store in case it changed since the last access.
        void BeforeAccessNotification(TokenCacheNotificationArgs args)
        {
            lock (fileLock)
            {
                this.Deserialize(File.Exists(cacheFilePath) ?
                                 ProtectedData.Unprotect(File.ReadAllBytes(cacheFilePath), null,
                                                         DataProtectionScope.CurrentUser)
                                                            : null);
            }
        }

        // Triggered right after ADAL accessed the cache.
        void AfterAccessNotification(TokenCacheNotificationArgs args)
        {
            // if the access operation resulted in a cache update
            if (this.HasStateChanged)
            {
                lock (fileLock)
                {
                    // reflect changes in the persistent store
                    File.WriteAllBytes(cacheFilePath, ProtectedData.Protect(this.Serialize(),
                                       null, DataProtectionScope.CurrentUser));
                    // once the write operation took place, restore the HasStateChanged bit to false
                    this.HasStateChanged = false;
                }
            }
        }
    }
}


```

### Custom token cache serialization in Web applications / Web API

The default default token cache implementation in ADAL.NET is intended for native client apps, and is not suitable for web apps:
- It is a static instance, and not thread safe.
- It doesn't scale to large numbers of users, because tokens from all users go into the same dictionary.
- It can't be shared across web servers in a farm.

Instead, you should implement a custom token cache that derives from the ADAL TokenCache class but is suitable for a server environment and provides the desirable level of isolation between tokens for different users.

#### The ASP.NET Web App cache

ASP.NET Web applications may want to persist tokens to a database. This can be tricky because of the extra concern of encryption. You have an example of a production ready cache when you create a new ASP.NET application with Visual Studio, setting the authentication to "work & school account", and checking the "directory read" checkbox. The resulting project will have some code for the cache.

For more details, see  the DbTokenCache class in [TodoListService/DAL/DbTokenCache.cs](https://github.com/Azure-Samples/active-directory-dotnet-webapi-onbehalfof/blob/master/TodoListService/DAL/DbTokenCache.cs) in the [active-directory-dotnet-webapi-onbehalfof](https://github.com/Azure-Samples/active-directory-dotnet-webapi-onbehalfof) sample on GitHub

#### More advanced scenarios

You might also want read Azure / Architecture / [Manage Identity in Multitenant Applications](https://docs.microsoft.com/en-us/azure/architecture/multitenant-identity/) / [Cache access tokens](https://docs.microsoft.com/en-us/azure/architecture/multitenant-identity/token-cache) which discusses Encrypting cached tokens and a distributed token cache implementation.

## Some of the samples illustrating token cache serialization
Sample | Platform | Description
------ | -------- | -----------
[active-directory-dotnet-native-desktop](https://GitHub.com/azure-samples/active-directory-dotnet-native-desktop) | Desktop (WPF) -> ASP.NET | A .NET 4.5 WPF application that authenticates a user and calls web API using Azure AD and OAuth 2.0 access tokens. **This is a client side file cache** ![](https://github.com/Azure-Samples/active-directory-dotnet-native-desktop/blob/master/ReadmeFiles/topology.png)
[active-directory-dotnet-webapi-onbehalfof](https://github.com/Azure-Samples/active-directory-dotnet-webapi-onbehalfof) | Desktop (WPF), SPA (JavaScript), Web API (ASP.NET MVC) | A .NET 4.5 MVC Web API protected by Azure AD that receives tokens from a client and uses ADAL to get tokens for calling the Microsoft Graph.  Shows a **database cache on the service side** ![](https://github.com/Azure-Samples/active-directory-dotnet-webapi-onbehalfof/blob/master/ReadmeFiles/Topology.png)
