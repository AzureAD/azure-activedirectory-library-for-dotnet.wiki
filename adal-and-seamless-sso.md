## What is Azure Active Directory Seamless Single Sign-On?
Azure Active Directory Seamless Single Sign-On (Azure AD Seamless SSO) automatically signs users in when they are on their corporate devices connected to your corporate network. When enabled, users don't need to type in their passwords to sign in to Azure AD, and usually, even type in their usernames. This feature provides your users easy access to your cloud-based applications **without needing any additional on-premises components**
More details are available in the [Azure Active Directory Seamless Single Sign-On](https://docs.microsoft.com/en-us/azure/active-directory/connect/active-directory-aadconnect-sso) article

## Which versions of ADAL work with Azure ADD Seamless SSO?
- The override to use in Adal to benefit from Seamless SSO is the [Windows Integrated Authentication(AcquireTokenSilentAsync-using-Integrated-authentication-on-Windows-(Kerberos)), username/password (on .NET Framework), or the [interactive flow](Acquiring-tokens-interactively---Public-client-application-flows)
- Seamless SSO works with versions of ADAL later than 3.18.
