### Why use brokers on Xamarin.iOS and Xamarin.Android applications?
On Android and iOS, brokers enable:
- Single Sign On (SSO). Your users won't need to sign-in to each application
- Device identification (by accessing the device certificate which was created on the device when it was workplace joined)
- Application identification verification (is it really outlook which calls me?). The way it works is when an application calls the broker, it passes its redirect url, and the broker verifies it: 
	- On iOS, the redirect URL is, for instance, ``ms-word://com.msft.com``, the broker parses and gets the appId (after the //) and verifies it's the same as the appId of the calling app, which it knows (by the OS).
	- On Android the redirect URLs have the following shape ``msauth://com.msft.word/<base64URL encoded hash>``. 

To enable one of these features, the application developers need to set the ``UseBroker`` Boolean to true in the platform parameters. They also need to implement a delegate to react to the broker calling back the application as described in [Platform parameters properties specific to brokers on Android and iOS](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-interactively---Public-client-application-flows#property-specific-to-mobile-platforms-relative-to-the-brokers)

Things are slightly different on iOS and Android. here are the details:

### Brokered Authentication for iOS
If your Xamarin.iOS app requires conditional access or certificate authentication (currently in preview) support, you must set up your AuthenticationContext and redirectURI to be able to talk to the [Microsoft Authenticator](https://itunes.apple.com/us/app/microsoft-authenticator/id983156458) app. Make sure that your Redirect URI and application's bundle id is all in lower case.

#### Enable Broker support on your AuthenticationContext
Broker support is enabled on a per-authentication-context basis. It is disabled by default. You must set the ``useBroker`` flag to true in the ``PlatformParameters`` constructor if you wish ADAL.NET to call the broker:

```C#
public PlatformParameters(UIViewController callerViewController, bool useBroker)
```

#### Update AppDelegate to ensure that the broker calls back ADAL.NET
When ADAL.NET calls the broker, it will call back to your application, through the ``OpenUrl`` method of AppDelegate. Since ADAL waits for the token from the broker, your application needs to cooperate to call ADAL.NET back. You will do this by updating the AppDelegate.cs file to override the method below. 
```C#
public override bool OpenUrl(UIApplication application, NSUrl url, string sourceApplication, NSObject annotation)
{            
	if (AuthenticationContinuationHelper.IsBrokerResponse(sourceApplication))
    {
		AuthenticationContinuationHelper.SetBrokerContinuationEventArgs(url);    
    }
	
    return true;
}
```
This method is invoked every time the application is launched and is used as an opportunity to process the response from the Broker and complete the authentication process initiated by ADAL.Net.

#### Register a URL Scheme
ADAL.Net uses URLs to invoke the broker and then return back to your app. To finish that round trip you need to register a URL scheme for your app. We recommend making the URL scheme fairly unique to minimize the chances of another app using the same URL scheme.
```
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLName</key>
        <string>com.mycompany.myapp</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>mytestiosapp</string>
        </array>
    </dict>
</array>
```

#### LSApplicationQueriesSchemes
ADAL uses –canOpenURL: to check if the broker is installed on the device. In iOS 9, Apple locked down what schemes an application can query for. You will need to add “msauth” to the LSApplicationQueriesSchemes section of your info.plist file.

```
<key>LSApplicationQueriesSchemes</key>
<array>
     <string>msauth</string>
</array>
````

#### Register your Redirect URI in the application portal
This adds extra requirements on your redirect URI. Your redirect URI must be in the proper form.
```
<app-scheme>://<your.bundle.id>
ex: mytestiosapp://com.mycompany.myapp
```

This Redirect URI needs to be registered on the app registration portal (https://portal.azure.com) as a valid redirect URI for your application. Additionally a second "msauth" form needs to be registered to handle certificate authentication in Azure Authenticator.

```
msauth://code/<broker-redirect-uri-in-url-encoded-form>
AND
msauth://code/<broker-redirect-uri-in-url-encoded-form>/
ex: msauth://code/mytestiosapp%3A%2F%2Fcom.mycompany.myapp and msauth://code/mytestiosapp%3A%2F%2Fcom.mycompany.myapp/  
```

### Brokered Authentication for Android
If your Xamarin.Android app or your app users requires conditional access or certificate authentication support, you must set up your AuthenticationContext and redirectURI to be able to talk to the [Microsoft Authenticator](https://play.google.com/store/apps/details?id=com.azure.authenticator) app OR the [Company Portal](https://play.google.com/store/apps/details?id=com.microsoft.windowsintune.companyportal) app. Both are brokers on Android. Make sure that your Redirect URI and application's bundle id is all in lower case.

#### Enable support for Broker on Your AuthencationContext
Leveraging a broker is enabled on a per-authentication-context basis. It is disabled by default. You must set the ``useBroker`` flag to true in ``PlatformParameters`` constructor if you wish ADAL to call to broker:

```C#
public PlatformParameters(Activity callerActivity, bool useBroker)
public PlatformParameters(Activity callerActivity, bool useBroker, PromptBehavior promptBehavior)
```

#### Update the application manifest
If you target Android versions lower than 23, calling app requires having the following permissions declared in the application manifest(http://developer.android.com/reference/android/accounts/AccountManager.html):
- GET_ACCOUNTS
- USE_CREDENTIALS
- MANAGE_ACCOUNTS

If your application targets Android 23 or above, the USE_CREDENTIALS and MANAGE_ACCOUNTS permissions have been deprecated and GET_ACCOUNTS is under protection level "dangerous". Your app is responsible for requesting the runtime permission for GET_ACCOUNTS. You can reference Runtime permission request for API 23.

#### Register a Redirect URI for your application
ADAL uses URLs to invoke the broker and then return back to your app. To finish that round trip you need to register a URL scheme for your app. We recommend making the URL scheme fairly unique to minimize the chances of another app using the same URL scheme.
You can call the ``generateRedirectUriForBroker.ps1`` script (requires updates from the developer to fill in values and details about the app) to compute the redirect uri.

This Redirect URI needs to be registered on the app registration portal (https://portal.azure.com) as a valid redirect URI for your application.

#### Update MainActivity.cs to call back ADAL.NET
When ADAL.NET calls the broker, it will call back your application, through the ``OnActivityResult`` method of your Android application MainActivity class. Since ADAL waits for the token from the broker, your application needs to cooperate to call ADAL.NET back. You will do this by updating the MainActivity.cs file to the override method below. 
```C#
protected override void OnActivityResult(int requestCode, Result resultCode, Intent data)
{
    base.OnActivityResult(requestCode, resultCode, data);
	AuthenticationAgentContinuationHelper.SetAuthenticationAgentContinuationEventArgs(requestCode, resultCode, data);
}
```
This method is invoked when the activity receives a callback from the webview or the broker application. This code snippet is required to complete the authentication process initiated by ADAL.NET