ADAL4J(com.microsoft.aad.adal4j) enables developers of applications running on the Java virtual machine to acquire [tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#security-token) in order to call secured Web APIs. These Web APIs can be the [Microsoft Graph](https://graph.microsoft.io), or 3rd party Web APIs.


### ADAL4J supports multiple application architectures

- [Native clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#native-client) (mobile/desktop applications) authentication and calling a Web API in the name of the user. Acquiring tokens for native clients falls under public client flows which do not have an application secret since they cannot be stored securely on native clients.
- [Web clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#web-client) (Web Apps/Web APIs/Daemons) authentication and calling a Web API in the name of a user, or without a user.  Acquiring tokens for web clients and services falls under the confidential client flows which require application credentials.
