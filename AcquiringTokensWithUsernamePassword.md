# Acquiring Tokens with username and password



For historical reasons, ADAL4J supports in some platforms the user name and password flow. In general Microsoft does not advice customers to use it as it's less secure than the other flows, and it is not compatible with conditional access.



For more information about why you want to avoid using this grant, you can, for instance read the following article which explains [why Microsoft is working to make passwords a thing of the past](https://news.microsoft.com/features/whats-solution-growing-problem-passwords-says-microsoft/).



##### User-Name Password flow API

| Returns                        | Method                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `Future<AuthenticationResult>` | `acquireToken(String resource, String clientId, String username, String password, AuthenticationCallback callback)` |

### 