# Using ADAL.NET with a proxy

If you use an application leveraging ADAL.NET and this application sits behind a proxy, you might wonder how to set the values for this proxy

ADAL.NET does not propose any API to set a proxy, however you can use the system level API: the HttpClients used by ADAL.NET are able to use it.


```CSharp
#using using System.Net;
...
{
 // Set the proxy
 IWebProxy proxy = new WebProxy("http://proxyserver:80", true);
 WebRequest.DefaultWebProxy = proxy;

 // Use ADAL.NET
}
```

Note:

- WebRequest.DefaultWebProxy is not available on .Net Core https://github.com/dotnet/corefx/issues/7037. For dot net core, the HttpClientHandler will have set Proxy to null, meaning that the default platform proxy will be used. 
