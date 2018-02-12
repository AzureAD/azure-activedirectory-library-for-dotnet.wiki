ADAL.NET applications can acquire a Token by calling ``AcquireTokenAsync``. There are several overrides of this method:
- They don't take the same parameters to express what is (or are) the Web API(s) for which the token is requested. ADAL is about the Azure AD v1 endpoint, and therefore gets tokens for a resource
- They have ways of controlling what UI will be presented to the user.
- They are .NET async methods, which return a Task<AuthenticationResult>

The code snippet below shows a simple acquisition of a token

```CSharp
  var ac = new AuthenticationContext("https://login.microsoftonline.com/<tenantId>");
  AuthenticationResult result;
  result = await ac.AcquireTokenAsync("<clientId>",
                                      "https://resourceUrl",
                                      new Uri("https://ClientReplyUrl"),
                                      new PlatformParameters(PromptBehavior.Auto));

```

### Interactive overrides of AcquireTokenAsync in ADAL.NET
Acquiring a token interactively in ADAL.NET is done by calling certain overrides of AcquireTokenAsync (the ones starting with the resource and then ClientId). 

> There is small difficulty in ADAL.NET: there are other overrides of AcquireTokenAsync which are not interactive, but rather confidential client flows (such as the on-behalf-of flow used for Web APIs to call another Web API in the name of the user). The non-interactive overrides of AcquireTokenAsync are masked in the picture below to really highlight this important information
 
![image](https://user-images.githubusercontent.com/13203188/36096273-f9a2ea5c-0ff5-11e8-81a7-058114a3ed60.png)

Acquiring a token interactively with ADAL.NET requires to pass:
- The ``resource`` for which you want an access token. Here you can pass either the Resource URI of a Web API, or the clientId of the target Web API. Both work, but it's important to realize that the token will contain the resource as requested (audience), and therefore the form to use is the one accepted by the Web API.
- The ``clientId`` parameter is the clientId/applicationId of the public client application.
- The ``redirectUri`` is the redirect Uri of the public client application. This is the address to return upon receiving a response from the STS. Note that Windows desktop applications this can be anything (for example http://MyApp). For Android, iOS and UWP applications, this has a special format so that it's unique and the broker (Company Portal, Microsoft Authenticator) can call the application back. 
- ``parameters`` of type ``PlatformParameters`` is the ADAL.NET way of expressing what kind of interaction needs to happen with the user. Note that PlatformParameters is different depending on the platforms (See below).
- ``userId`` is optional. It's set from the DisplayableId of a user. It's a hint helping the STS pre-populate the username field in the authentication form. This does not prevent the end user to edit the username field and authenticate as a different user, though. The default is UserIdentifier.Any.
- ``extraQueryParameters`` (optional) enables application developers to provide extra parameters to the STS endpoints. This can be hints, or a kind of extension point for parameters not exposed directly through the API. This is a comma separated string of keys/values separated themselves by an ampersand: ``"key1=value1&key2=value2"``.
- Note that ADAL.NET also checks if a specific environment variable exists (``ExtraQueryParameter``) and if it does it adds additional query parameter to each query to the STS endpoint. 
- ``Claims`` (optional) is used in the very specific scenario of **conditional access**. 
  - The idea is that a previous call was successfully made to ``AcquireTokenAsync``, and the access token from the ``AuthenticationResult`` was used to access a Web API, but this Web API realized that it needed more claims about the user, that is more evidence of his/her identity (for instance it needed the user to do two factor authentication). At that moment, ADAL.NET throws an ``AdalClaimChallengeException``, which contains a ``Claims`` property. The client application must then call again AcquireTokenAsync passing as a ``Claim`` parameter the value of the Claims property from the AdalClaimChallengeException. 
  - This scenario is explained in details in the [Conditional Access](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-conditional-access-developer) article. 
  - There is also a sample in github illustrating it for ADAL.NET: [https://github.com/Azure-Samples/active-directory-dotnet-webapi-onbehalfof-ca](https://github.com/Azure-Samples/active-directory-dotnet-webapi-onbehalfof-ca) 
  > Note that the override of AcquireTokenAsync taking a claim parameter does not even try to hit the cache, it's necessarily interactive. The reason is the token in the cache does not have the right claims (otherwise an AdalClaimChallengeException would not have been thrown), so there is no need looking at the cache

### Controlling the interactivity with the user with PlatformParameters
The interactive overrides of AcquireTokenAsync take an instance of PlatformParameter. This is a class which is different depending on the platforms, it's used to control the interaction of ADAL.NET with the user, and also, in the platform supporting it with the broker.

#### Properties (or PlatformParameter's constructors parameters) common to most platforms 
Except for .NET Core, which does not provide any user interaction, the parameters are the following:
- ``PromptBehavior``: It's an enumeration. It's the only parameter which is common to all the platforms, even if not all the constants are defined in all the platforms. Its values are:
	- ``Auto``: the user is prompted for credentials only when needed. 
		- If a token already exists in the cache, no dialog is presented at all. 
		- If no token exists in the cache, but the user is known, or a session cookie is available in the web browser control used for the interaction, the dialog flashes but disappear immediately.
		- If no token exists in the cache and the user is not known, the dialog is presented for the user to log-in
	- ``Always``: the user is always prompted for credentials, even if a token exists in the cache, and if a user has a session. This is useful when the application wants to give the user an opportunity to sign-in with a different identity without giving any hint of previous identities. Note that the sign-in dialog is presented with the email and phone field completely blank