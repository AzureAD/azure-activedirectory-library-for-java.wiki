ADAL4J proposes 2 exception classes:
- `AuthenticationException` is used directly for exceptions which are local to the library
- `AdalClaimsChallengeException` is an exception thrown by the service in case a resource requires more claims from the user (for instance 2-factor authentication).

#### Handling AdalClaimChallengeException
You can read about conditional access [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-conditional-access-developer) and see the [Java web application sample](https://github.com/AzureAD/azure-activedirectory-library-for-java/tree/dev/src/samples/web-app-samples-for-adal4j) to see how to handle an `AdalClaimsChallengeException`.
