## Instantiating an Application

### Pre-requisites

Before instantiating your app with MSAL Go,
1. Understand the types of Client applications available- [Public Client and Confidential Client applications](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-client-applications).
1. You'll need to [register](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app) the application with Azure AD. You will therefore know:
    - Its `clientID` (a string representing a GUID)
    - The identity provider  URL (named the instance) and the sign-in audience for your application. These two parameters are collectively known as the authority.
    - Possibly the `TenantID` in the case you are writing a line of business application (just for your organization, also named single-tenant application)
    - In case it's a confidential client app, its application secret (`clientSecret` string) or certificate
    - For web apps, you'll have also set the `redirectUri` where the identity provider will contact back your application with the security tokens.

### Instantiating a Public Client application
```go
publicClientApp, err := msalgo.CreatePublicClientApplication(clientID, authority)
```

### Instantiating a Confidential Client application
To instantiate a confidential client application, you will need a client secret, certificate or assertion JWT. You will need to create a client credential using these.

1. **Instantiating with client secret**
```go
credential, err := msalgo.CreateClientCredentialFromSecret(clientSecret)
```

2. **Instantiating with certificate**
```go
file, err := os.Open(keyFile)
if err != nil {
    log.Fatal(err)
}
defer file.Close()
key, err := ioutil.ReadAll(file)
if err != nil {
    log.Fatal(err)
}
credential, err  := msalgo.CreateClientCredentialFromCertificate(thumbprint, key)
```

3. **Instantiating with assertion JWT**
```go
credential, err := msalgo.CreateClientCredentialFromAssertion(assertion)
```

After creating these client credentials, you can pass them in to create a `ConfidentialClientApplication`.
```go
confidentialClientApp, err := msalgo.CreateConfidentialClientApplication(
		clientID, authority, credential)
```