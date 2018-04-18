ADAL4J proposes 2 exception classes:
- `AuthenticationException` is used directly for exceptions which are local to the library
- `AdalClaimsChallengeException` is an exception thrown by the service in case a resource requires more claims from the user (for instance 2-factors authentication).