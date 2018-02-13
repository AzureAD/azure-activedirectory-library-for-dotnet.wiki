There are several ways of acquiring a token. They are detailed in the next pages. Some require user interactions through a web browser (on public client applications). Some don't require user interactions. In general the way to acquire a token is different depending on if the application is a public client application (Desktop / Mobile) or a confidential client application (Web App, Web API, daemon application like a windows service)

In all cases, methods to acquire tokens return an ``AuthenticationResult`` (or in the case of the async methods a ``Task<AuthenticationResult>``.

### AuthenticationResult properties in ADAL.NET 
In ADAL.NET, AuthenticationResult exposes:
- ``AccessToken`` for the Web API to access to. This is a string, usually a base64 encoded JWT but the client should never look inside the access token. The format isn't guaranteed to remain stable and it can be encrypted for the resource. People writing code depending on access token content on the client is one of the biggest sources of errors and client logic breaks 
- ``IdToken`` for the user (this is a JWT)
- ``ExpiresOn`` tells the date/time when the token expires
- ``TenantId`` contains the tenant in which the user was found. Note that in the case of guest users (Azure AD B2B scenarios), the TenantId is the guest tenant, not the unique tenant
When the token is delivered in the name of a user, ``AuthenticationResult`` also contains information about this user. For confidential client flows where tokens are requested with no user (for the application), this User information is null.
- The ``AccessTokenType`` (usually "Bearer" for Azure AD tokens)
- The ``Authority`` which has delivered the token
- The ``ExtendedLifeTimeToken`` boolean is used in resiliency scenarios (See the constructor of Construction of an AuthenticationContext for more details)

![image](https://user-images.githubusercontent.com/13203188/36094503-da76035a-0fee-11e8-915d-7a0be9f02546.png)

### UserInfo
In ADAL.NET, the information about the user is exposed through the ``UserInfo`` class which exposes:
- The displayable id for the user (this can be an email address)
- The user's family name
- The user's given name (which can be an email address)
- The identity provider holding the user identity. This is the STS associated with the authority containing the user (for instance https://sts.windows.net/*<usersHomeTenantId>*/). Note that in the case when the user is a user of the tenant, the *usersHomeTenantId* part of the IdentityProvider will be the TenantId. If the user is a guest user of the tenant, the *usersHomeTenantId* will be the home tenant id of the user.
- A Uri related to the authority enabling the user to change his password. This can be null
- The password expiration date for the user. This can be null
- A unique ID (this is usually a GUID) for the user in the identity provider.

The AuthenticationResult in ADAL.NET does not expose the resource for which the token was issued.