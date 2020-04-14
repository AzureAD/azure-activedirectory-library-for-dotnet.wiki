There are three types of client secrets in ADAL.NET:
- Application secrets
- Certificates
- Optimized client assertions

### Client Credentials with application secret in ADAL.NET
The client credential flow with an application secret (a kind of password) in ADAL.NET is well described in the following sample: [https://github.com/Azure-Samples/active-directory-dotnet-daemon](https://github.com/Azure-Samples/active-directory-dotnet-daemon) 
During the registration of a the confidential client application with AAD, a client secret is generated (a kind of application password). When the client wants to acquire a token in its own name it will:
-  instantiate a ``ClientCredential`` class, passing both the ``ClientId`` of the application and the client secret (in clear or as a ``SecureClientSecret`` which is built from a .NET secure string). See code [here](https://github.com/Azure-Samples/active-directory-dotnet-daemon/blob/master/TodoListDaemon/Program.cs):
  ```CSharp
  clientCredential = new ClientCredential(clientId, appKey);
  ```

  ![image](https://user-images.githubusercontent.com/13203188/36100273-fc7fb952-1005-11e8-8fa6-4d704268a3f8.png)

  > On the .NET Framework 4.5 platform, the ``ISecureClientSecret`` interface is implemented by the ``SecureClientSecret`` class which can be built from a ``SecureString``. However SecureString is not available on the other platforms, and therefore, on these platforms no implementation of the interface is provided:

  ![image](https://user-images.githubusercontent.com/13203188/36100289-05aeaf92-1006-11e8-893c-718a2f6140b2.png)

- Call the override of AcquireTokenAsync taking as parameters the ``resourceId`` and a ``ClientCredential`` instance like in [this](https://github.com/Azure-Samples/active-directory-dotnet-daemon/blob/master/TodoListDaemon/Program.cs) sample.
```CSharp
AuthenticationContext authenticationContext =
  new AuthenticationContext("https://login.microsoftonline.com/<tenantId>");
   AuthenticationResult result = 
      await authenticationContext.AcquireTokenAsync("https://resourceUrl",
                                                    clientCredential);
```

This API benefits from the cache automatically, so no need to call AcquireTokenSilent first 

### Client Credentials with certificate in ADAL.NET
Using the client credential flow with certificate in ADAL.NET is well described the following sample: [https://github.com/Azure-Samples/active-directory-dotnet-daemon-certificate-credential](https://github.com/Azure-Samples/active-directory-dotnet-daemon-certificate-credential).
This time, when the application is registered with AzureAD, it uploads the public key of a certificate. When it wants to acquire a token, the client application will instantiate the ``ClientAssertionCertificate`` class instead of a ``ClientCredential`` instance, and pass it to the override of AcquireTokenAsync which takes a ``IClientAssertionCertificate`` as a second parameter, after the resource.
The steps are:
- Instanciate a ``ClientAssertionCertificate`` passing the application Id and a X509Certificate2. For more details, see the code [here](https://github.com/Azure-Samples/active-directory-dotnet-daemon-certificate-credential/blob/master/TodoListDaemonWithCert/Program.cs)
```CSharp
certCred = new ClientAssertionCertificate(clientId, cert);
```
![image](https://user-images.githubusercontent.com/13203188/36100725-87b31e28-1007-11e8-8b53-e451fb684824.png)

- Call AcquireTokenAsync passing the client assertion certificate instance. For more details, see the code [here](https://github.com/Azure-Samples/active-directory-dotnet-daemon-certificate-credential/blob/master/TodoListDaemonWithCert/Program.cs)
```CSharp
AuthenticationContext authenticationContext =
  new AuthenticationContext("https://login.microsoftonline.com/<tenantId>");
   AuthenticationResult result = 
      await authenticationContext.AcquireTokenAsync("https://resourceUrl",
                                                    certCred);
```

### ClientAssertion in ADAL.NET
There is another way for an application to prove its identity, providing a client assertion, using the ``ClientAssertion`` class. And there are overrides of AcquireTokenAsync taking client assertions. One might wonder why have the ClientAssertion class whereas the ``ClientCredentials`` class already exists for application secret and the ClientAssertionCertificate is used for the certificate case. 

![image](https://user-images.githubusercontent.com/13203188/36100770-a9c96148-1007-11e8-9d71-24118b755a85.png)

This is actually because:
- Cryptographic operations are very expensive, and when using ``ClientAssertionCertificate``, they need to happen each time there is a call to AzureAD. 
- Also, some developers don't feel comfortable passing a certificate to ADAL.NET. Therefore, they have the possibility of creating a client assertion themselves, and passing it to ADAL.NET

Here is an example of how one would craft a signed assertion is shown below

```CSharp
        //Using .NET Framework 4.7.2
        private static IDictionary<string, string> GetClaims(string authority, string clientID)
        {
            //Audience is concatenated with the token endpoint "https://login.microsoftonline.com/common" + "/oauth2/token"
            string aud = authority + "/oauth2/token";
            const uint JwtToAadLifetimeInSeconds = 60 * 10; // Ten minutes
            DateTime validFrom = DateTime.UtcNow;
            var nbf = ConvertToTimeT(validFrom);
            var exp = ConvertToTimeT(validFrom + TimeSpan.FromSeconds(JwtToAadLifetimeInSeconds));

            return new Dictionary<string, string>()
           {
                { "aud", aud },
                { "exp", exp.ToString() },
                { "iss", clientID },
                { "jti", Guid.NewGuid().ToString() },
                { "nbf", nbf.ToString() },
                { "sub", clientID }
            };
        }

        string Encode(byte[] arg)
        {
            char Base64PadCharacter = '=';
            char Base64Character62 = '+';
            char Base64Character63 = '/';
            char Base64UrlCharacter62 = '-';
            char Base64UrlCharacter63 = '_';
            string s = Convert.ToBase64String(arg);
            s = s.Split(Base64PadCharacter)[0]; // RemoveAccount any trailing padding
            s = s.Replace(Base64Character62, Base64UrlCharacter62); // 62nd char of encoding
            s = s.Replace(Base64Character63, Base64UrlCharacter63); // 63rd char of encoding
            return s;
        }

        string GetSignedClientAssertion(X509Certificate2 certificate, string authority, string clientID)
        {
            string signedClientAssertion = "";
            RSACng rsa = certificate.GetRSAPrivateKey() as RSACng;

            //alg represents the desired signing algorithm, which is SHA-256 in this case
            //kid represents the certificate thumbprint
            var header = new Dictionary<string, string>()
            { 
              { "alg", "RS256"},
              { "kid", Encode(certificate.GetCertHash()) }
            };

            string token = Encode(Encoding.UTF8.GetBytes(JObject.FromObject(header).ToString())) + "." + Encode(Encoding.UTF8.GetBytes(JObject.FromObject(GetClaims(authority, clientID)).ToString()));
            string signature = Encode(rsa.SignData(Encoding.UTF8.GetBytes(token), HashAlgorithmName.SHA256, System.Security.Cryptography.RSASignaturePadding.Pkcs1));
            signedClientAssertion = string.Concat(token, ".", signature);
            return signedClientAssertion;
        }
		
	private static async Task<string> GetAccessTokenAsync(string resource, string authority, string clientId, X509Certificate2 clientCertificate)
        {
	     X509Certificate2 cert = new X509Certificate2(@"C:\Git\TestCert.pfx", "", X509KeyStorageFlags.EphemeralKeySet);
	     var assertion = GetSignedClientAssertion(cert, authority, clientID);
	     var result = await new AuthenticationContext(authority)
                                    .AcquireTokenAsync(resource, new ClientAssertion(clientID, assertion));
			
	     return result.AccessToken;
	}
```

In order to reduce the amount of overhead needed to perform this authentication, it is recommended to cache the assertion for the duration of the expiration time. The value of `JwtToAadLifetimeInSeconds` above can be adjusted to the desired expiration time of the assertion. It is in milliseconds and is set to 10 minutes which is what MSAL.NET uses internally by default. 

## Samples illustrating acquiring tokens with the Client Credential flow
Sample | Platform | Description 
------ | -------- | -----------
[active-directory-dotnet-daemon](https://github.com/azure-samples/active-directory-dotnet-daemon) | Desktop (Console) | A Windows console application that calls a web API using its app identity (instead of a user's identity) to get access tokens in an unattended job or process. ![](https://github.com/Azure-Samples/active-directory-dotnet-daemon/blob/master/ReadmeFiles/Topology.png)
[active-directory-dotnet-daemon-certificate-credential](https://github.com/azure-samples/active-directory-dotnet-daemon-certificate-credential) | Desktop (Console) | A .NET 4.5 daemon application that uses a certificate to authenticate with Azure AD and get OAuth 2.0 access tokens. ![](https://github.com/Azure-Samples/active-directory-dotnet-daemon-certificate-credential/blob/master/ReadmeFiles/Topology.png)
[active-directory-dotnetcore-daemon-certificate-credential](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-certificate-credential) | .NET Core 2.0 desktop (Console) | The same as the previous sample, but as a .NET Core 2.0 app (and not a .NET Framework app). ![](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-certificate-credential/blob/master/ReadmeFiles/Topology.png)
