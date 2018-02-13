You can use another override of AcquireTokenSilent, which is used on Windows only (.NET Framework, UWP), and in the case of a domain joint or AAD joint machine connected to the domain. This uses Kerberos.

```CSharp
result = await context.AcquireTokenAsync(resource, clientId, new UserCredential());

```
Note that sometimes policies on the machine does not enable the logged-in user to be looked-up, and in that case the constructor of UserCredential passing the upn of the user as a parameter can be used.

```CSharp
result = await context.AcquireTokenAsync(resource, clientId,
                                         new UserCredential("john@contoso.com"));

```