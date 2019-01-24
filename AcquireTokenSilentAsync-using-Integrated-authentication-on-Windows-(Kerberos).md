## Integrated Windows Authentication

If your desktop or mobile application runs on Windows, and on a machine connected to a Windows domain - AD or AAD joined - it is possible to use the Integrated Windows Authentication (IWA) to acquire a token silently. No UI is required when using the application.

### Constraints

- IWA is for apps written for .NET Framework and UWP platforms
- IWA does NOT bypass MFA (multi factor authentication). If MFA is configured, IWA might fail if an MFA challenge is required, because MFA requires user interaction. 

This method relies on an a protocol exposed by Active Directory (AD). If a user was created in Azure Active Directory  without AD backing ("**managed**" user), this method will fail. Users created in AD and backed by AAD ("**federated**" users) can benefit from this non-interactive method of authentication.

# Code

The code is really simple. You need to instantiate a ``UserCredential``, and use the corresponding override of ``AcquireTokenAsync``:
```CSharp
result = await context.AcquireTokenAsync(resource, clientId, new UserCredential());

```

Note that, sometimes, policies set by the administrators on machines do not enable the logged-in user to be looked-up. In that case you should use the constructor of ``UserCredential` passing the upn of the user as a parameter, instead of the default, parameterless constructor. This is also the case of users that are "Work And School" joined. 

```CSharp
result = await context.AcquireTokenAsync(resource, clientId,
                                         new UserCredential("john@contoso.com"));

```

![image](https://user-images.githubusercontent.com/13203188/36141983-090a3836-10a7-11e8-8ddd-a5343aef54cd.png)


> Note that this method is not available as part of the ``AuthenticationContext`` class, but as an ``AcquireTokenAsync`` extension method of the ``AuthenticationContextIntegratedAuthExtensions`` class. This extension method takes as a parameter, in addition to the resource and clientId of the public client application, an instance of ``UserCredential``.

### Samples illustrating the windows integrated authentication
Sample  | Description
------- | -----------
[active-directory-dotnet-native-headless](https://github.com/azure-samples/active-directory-dotnet-native-headless) | A windows desktop program that demonstrates non-interactive authentication to Azure AD using a username & password and optionaly windows integrated authentication. ![](https://github.com/Azure-Samples/active-directory-dotnet-native-headless/blob/master/ReadmeFiles/Topology.png)