Before using ADAL.NET you will have to [register you applications](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#application-registration) with Azure AD. 

Azure AD currently supports several kinds of applications, depending on the type of users they target:
- Azure AD v1.0 applications, let users sign-in with their work and school account, use ADAL.NET and need to be registered in the Azure portal ([https://portal.azure.com](https://portal.azure.com/)). If you are not familiar with v1.0 application registration, you might want to follow the following tutorial: [Integrate Azure AD into a Windows Desktop WPF App](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-devquickstarts-dotnet). Reading the following article will also be valuable: [Integrating applications with Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications)

- Azure AD v2.0 application lets users sign-in with their work and school accounts or their personal accounts. Use [MSAL.NET](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet), which is a different library, currently in Preview, if that's what you want to do

The picture below shows in which case you want to use ADAL.NET: when you want the users of the application to sign-in with Azure AD (work and school accounts), or Active Directory FederationServices ([ADFS](https://docs.microsoft.com/en-us/windows-server/identity/active-directory-federation-services))

![image](https://user-images.githubusercontent.com/13203188/36092844-130ebef6-0fe9-11e8-9b38-c54fba3305f6.png)

Note that the application registration is different depending on if you are registering a public client application (Mobile / Desktop app), or a Confidential client application (Web App / Web API / daemon application). For instance:
- See [Integrate Azure AD into a Windows Desktop WPF App](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-devquickstarts-dotnet) for a desktop application
- See [Add sign-in with Microsoft to an ASP.NET web app](https://docs.microsoft.com/en-us/azure/active-directory/develop/guidedsetups/active-directory-aspnetwebapp-v1) for a Web Application


***
Previous topic: Why use [ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL.NET-supports-multiple-application-architectures,-and-multiple-platforms) ? for which application architectures? target OS?

Next topic: [Register your application](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Pre-requisite:-Register-your-application-with-Azure-Active-Directory) with Azure Active Directory
