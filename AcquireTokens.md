#Acquire Tokens 









##ADAL4J Supported Flows

### Public Client flows:

#####Authorization Code Flow

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, String resource, String clientId, URI redirectUri, AuthenticationCallback callback)` |

##### Device Code flow

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<DeviceCode>`           | `acquireDeviceCode(String clientId, String resource, AuthenticationCallback<DeviceCode> callback)` |
| `Future<AuthenticationResult>` | `acquireTokenByDeviceCode(DeviceCode deviceCode, AuthenticationCallback callback)` |

##### User-Name Password flow

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<AuthenticationResult>` | `acquireToken(String resource, String clientId, String username, String password, AuthenticationCallback callback)` |

### Confidential Client flows: 

#####Authorization Code Flow

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, URI redirectUri, AsymmetricKeyCredential credential, AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, URI redirectUri, AsymmetricKeyCredential credential, String resource, AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, URI redirectUri, ClientAssertion clientAssertion, AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, URI redirectUri, ClientAssertion clientAssertion, String resource, AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, URI redirectUri, ClientCredential credential, AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireTokenByAuthorizationCode(String authorizationCode, URI redirectUri, ClientCredential credential, String resource, AuthenticationCallback callback)` |

##### Client Credential flow

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<AuthenticationResult>` | `acquireToken(java.lang.String resource, com.microsoft.aad.adal4j.AsymmetricKeyCredential credential, com.microsoft.aad.adal4j.AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireToken(java.lang.String resource, com.microsoft.aad.adal4j.ClientAssertion clientAssertion, com.microsoft.aad.adal4j.AuthenticationCallback callback)` |
| `Future<AuthenticationResult>` | `acquireToken(java.lang.String resource, com.microsoft.aad.adal4j.ClientCredential credential, com.microsoft.aad.adal4j.AuthenticationCallback callback)` |

##### 

##### On-Behalf-Of User

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<AuthenticationResult>` | `acquireToken(String resource, UserAssertion userAssertion, ClientCredential credential, AuthenticationCallback callback)` |