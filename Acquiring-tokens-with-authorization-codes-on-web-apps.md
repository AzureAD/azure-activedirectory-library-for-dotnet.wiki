When users login to Web applications (web sites) using Open Id connect, the web application receives an authorization code which it can redeem to acquire a token for Web APIs.

#### Getting tokens by authorization code in ADAL.NET
![image](https://user-images.githubusercontent.com/13203188/36143017-25d1c3a0-10aa-11e8-8731-8346464b7739.png)

This is illustrated in several samples, for instance [active-directory-dotnet-webapp-webapi-openidconnect](https://github.com/Azure-Samples/active-directory-dotnet-webapp-webapi-openidconnect) sample.

```CSharp
  private async Task OnAuthorizationCodeReceived(AuthorizationCodeReceivedNotification context)
  {
   var code = context.Code;

   ClientCredential credential = new ClientCredential(clientId, appKey);
   string userObjectID = context.AuthenticationTicket.Identity.FindFirst("http://schemas.microsoft.com/identity/claims/objectidentifier").Value;
   AuthenticationContext authContext = new AuthenticationContext(Authority, 
                                                   new NaiveSessionCache(userObjectID));
   Uri uri = new Uri(HttpContext.Current.Request.Url.GetLeftPart(UriPartial.Path));

   AuthenticationResult result = await authContext.AcquireTokenByAuthorizationCodeAsync(code,
                                                            uri, credential, graphResourceId);
  }

```
See details in [Startup.Auth.cs#L94-L104](https://github.com/Azure-Samples/active-directory-dotnet-webapp-webapi-openidconnect/blob/master/TodoListWebApp/App_Start/Startup.Auth.cs) 